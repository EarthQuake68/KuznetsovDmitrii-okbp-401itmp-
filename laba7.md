# Практическая работа № 7

> Тема: работа с файлами, ZIP-пакетами и контрольными суммами SHA-256.

---

## Задание 1. Поиск и сортировка файлов

**Условие.** Реализуйте рекурсивный поиск файлов, фильтрацию по шаблону имени и минимальному размеру. Отсортируйте результат по имени, затем по относительному пути.

**Решение.** Функция обходит каталог вместе с вложенными папками, оставляет только файлы, подходящие по имени и размеру, и возвращает список словарей, упорядоченный по паре (имя, относительный путь).

```python
import csv
import fnmatch
import hashlib
import json
from datetime import datetime, timezone
from pathlib import Path
from typing import Optional
from zipfile import ZipFile, ZIP_DEFLATED, BadZipFile

# Рабочие каталоги проекта
ROOT = Path(__file__).resolve().parent
WORK = ROOT / "workspace"
DATA = WORK / "data"
OUTBOX = WORK / "outbox"
INBOX = WORK / "inbox"


def scan_files(folder: Path, pattern: str = "*", min_size: int = 0) -> list[dict]:
    """Рекурсивно найти файлы по шаблону имени и минимальному размеру."""
    found = []

    for entry in folder.rglob("*"):
        if not entry.is_file():
            continue

        stat = entry.stat()
        matches_name = fnmatch.fnmatch(entry.name, pattern)
        big_enough = stat.st_size >= min_size
        if not (matches_name and big_enough):
            continue

        found.append({
            "name": entry.name,
            "relative_path": str(entry.relative_to(folder)),
            "size_bytes": stat.st_size,
            "modified": datetime.fromtimestamp(stat.st_mtime).isoformat(timespec="seconds"),
        })

    # Сначала по имени, при совпадении имён — по относительному пути
    found.sort(key=lambda row: (row["name"], row["relative_path"]))
    return found
```

---

## Задание 2. Вычисление SHA-256

**Условие.** Вычислите SHA-256 бинарного файла, читая его последовательно блоками по 4096 байт.

**Решение.** Файл открывается в режиме `rb`, а хеш обновляется после каждого прочитанного блока. Так большой файл не загружается в память целиком.

```python
BLOCK_SIZE = 4096


def sha256_file(path: Path) -> str:
    """Вернуть SHA-256 бинарного файла, читая его блоками по 4096 байт."""
    digest = hashlib.sha256()

    with path.open("rb") as stream:
        block = stream.read(BLOCK_SIZE)
        while block:
            digest.update(block)
            block = stream.read(BLOCK_SIZE)

    return digest.hexdigest()
```

---

## Задание 3. Создание ZIP-пакета

**Условие.** Создайте ZIP с `manifest.json` и файлом `files/<имя_файла>`. Укажите отправителя, адресата, имя, размер, время создания и SHA-256.

**Решение.** В пакет попадают два элемента: манифест с метаданными и сам файл в подпапке `files/`. Существующий пакет не перезаписывается.

```python
def create_package(source: Path, sender: str, recipient: str, outbox: Path = OUTBOX) -> Path:
    """Собрать ZIP-пакет: manifest.json + files/<имя_файла>."""
    source = Path(source)

    if not source.is_file():
        raise FileNotFoundError(source)
    if not sender.isidentifier() or not recipient.isidentifier():
        raise ValueError("Используйте имя из букв, цифр и _; первый символ — не цифра")

    outbox.mkdir(parents=True, exist_ok=True)

    manifest = {
        "version": 1,
        "sender": sender,
        "recipient": recipient,
        "filename": source.name,
        "size_bytes": source.stat().st_size,
        "created_utc": datetime.now(timezone.utc).isoformat(timespec="seconds"),
        "sha256": sha256_file(source),
    }

    package_path = outbox / f"{sender}__{recipient}__{source.stem}.zip"
    if package_path.exists():
        raise FileExistsError("Пакет с таким именем существует: " + str(package_path))

    manifest_text = json.dumps(manifest, ensure_ascii=False, indent=2)
    with ZipFile(package_path, "w", compression=ZIP_DEFLATED) as zf:
        zf.writestr("manifest.json", manifest_text)
        zf.write(source, arcname="files/" + source.name)

    return package_path
```

---

## Задание 4. Безопасный приём файла

**Условие.** До сохранения проверьте имя файла, адресата, размер и SHA-256. При ошибке отклоните пакет; существующие файлы не перезаписывайте.

**Решение.** Все проверки выполняются до записи на диск. Файл создаётся в режиме `xb`, поэтому уже существующий файл не будет затёрт.

```python
# Имена устройств Windows, которые нельзя использовать как имя файла
WINDOWS_RESERVED = {"CON", "PRN", "AUX", "NUL", "CONIN$", "CONOUT$"}
WINDOWS_RESERVED.update(f"COM{n}" for n in range(1, 10))
WINDOWS_RESERVED.update(f"LPT{n}" for n in range(1, 10))

HEX_DIGITS = "0123456789abcdef"


def receive_package(package: Path, inbox: Path = INBOX, recipient: Optional[str] = None) -> Path:
    """Проверить пакет до записи на диск; существующий файл не перезаписывать."""
    inbox.mkdir(parents=True, exist_ok=True)

    try:
        with ZipFile(package, "r") as zf:
            # --- 1. Манифест и версия ---
            manifest = json.loads(zf.read("manifest.json").decode("utf-8"))
            if not isinstance(manifest, dict) or manifest.get("version") != 1:
                raise ValueError("Неверный манифест или неподдерживаемая версия")

            # --- 2. Имя файла ---
            filename = manifest["filename"]
            bad_name = (
                not isinstance(filename, str)
                or not filename
                or filename in (".", "..")
                or Path(filename).name != filename
                or any(ch in filename for ch in '<>:"/\\|?*')
                or any(ord(ch) < 32 for ch in filename)
                or filename.endswith((".", " "))
            )
            if bad_name:
                raise ValueError("Небезопасное имя файла в манифесте")

            # Запрещаем специальные имена устройств Windows, включая CON.txt
            if filename.split(".")[0].upper() in WINDOWS_RESERVED:
                raise ValueError("Имя файла зарезервировано системой")

            # --- 3. Отправитель и адресат ---
            for key in ("sender", "recipient"):
                value = manifest[key]
                if not isinstance(value, str) or not value.isidentifier():
                    raise ValueError("Некорректное имя команды")
            if recipient is not None and manifest["recipient"] != recipient:
                raise ValueError("Пакет предназначен другой команде")

            # --- 4. Размер и контрольная сумма в манифесте ---
            declared_size = manifest["size_bytes"]
            if type(declared_size) is not int or declared_size < 0:
                raise ValueError("Некорректный размер в манифесте")

            declared_hash = manifest["sha256"]
            hash_is_valid = (
                isinstance(declared_hash, str)
                and len(declared_hash) == 64
                and all(ch in HEX_DIGITS for ch in declared_hash)
            )
            if not hash_is_valid:
                raise ValueError("Некорректная контрольная сумма в манифесте")

            # --- 5. Структура ZIP ---
            entries = zf.namelist()
            if entries.count("manifest.json") != 1 or entries.count("files/" + filename) != 1:
                raise ValueError("Отсутствующие или повторяющиеся записи ZIP")

            # --- 6. Сверка содержимого ---
            payload = zf.read("files/" + filename)
            if len(payload) != declared_size:
                raise ValueError("Размер файла не совпадает с манифестом")
            if hashlib.sha256(payload).hexdigest() != declared_hash:
                raise ValueError("SHA-256 не совпадает: файл повреждён или изменён")

    except (BadZipFile, KeyError, TypeError, UnicodeError, json.JSONDecodeError, RuntimeError) as error:
        raise ValueError("Некорректный ZIP-пакет или манифест") from error

    # Режим "xb" не даст перезаписать уже существующий файл
    target = inbox / filename
    with target.open("xb") as out:
        out.write(payload)

    return target
```

---

## Задание 5. CSV-отчёт

**Условие.** Сохраните результаты поиска файлов в `report.csv` с помощью `csv.DictWriter`.

**Решение.** Отчёт записывается в кодировке `utf-8-sig`, чтобы кириллица корректно открывалась в Excel.

```python
REPORT_COLUMNS = ["name", "relative_path", "size_bytes", "modified"]


def save_report(items: list[dict], path: Path) -> None:
    """Необязательное усложнение: сохранить CSV-отчёт для второй команды."""
    path.parent.mkdir(parents=True, exist_ok=True)

    with path.open("w", encoding="utf-8-sig", newline="") as csv_file:
        writer = csv.DictWriter(csv_file, fieldnames=REPORT_COLUMNS)
        writer.writeheader()
        writer.writerows(items)
```

---

## Задание 6. Обмен между компьютерами

**Условие.** Передайте файл партнёру, примите ответный пакет и проверьте целостность полученного файла.

**Ход работы.** Моя команда — `team_A`, команда однокурсницы — `team_B`. Пакеты переданы через Telegram.

**Шаг 1. Отправка.** Исходящий пакет создан из учебного файла `notes.txt`:

```powershell
.\.venv\Scripts\python.exe file_exchange_starter.py pack --file notes.txt --sender team_A --recipient team_B
```

Готовый пакет: `workspace/outbox/team_A__team_B__notes.zip`.

**Шаг 2. Ответ партнёра.** Однокурсница приняла пакет как `team_B`, затем создала ответ из `reply.txt` и передала файл `team_B__team_A__reply.zip`.

**Шаг 3. Приём.** На моём компьютере выполнена команда:

```powershell
.\.venv\Scripts\python.exe file_exchange_starter.py receive --package workspace/transfer/team_B__team_A__reply.zip --recipient team_A
```

Результат:

```text
Принято: workspace/inbox/reply.txt
```

**Шаг 4. Проверка целостности:**

```powershell
.\.venv\Scripts\python.exe -c "from pathlib import Path; from file_exchange_starter import sha256_file; print(sha256_file(Path('workspace/inbox/reply.txt')))"
```

| Файл | Размер, байт | SHA-256 |
|---|---:|---|
| Исходный `notes.txt` | 84 | `d2bc5eb722d041779bee8ea7f2e268af16fe51a89d89ef8f9946c03243d99777` |
| Принятый `reply.txt` | 100 | `409c55ddf3e9372c5836eef5631be464adf4db0a3ce519fb19e11d6d8395e85e` |

Содержимое принятого `reply.txt` совпадает с записью в ответном ZIP; его размер и SHA-256 совпадают с манифестом.

---

## Задание 7. Проверка повреждённого пакета

**Условие.** Создайте повреждённую копию ZIP и убедитесь, что она отклоняется без сохранения файла.

**Решение.** Скрипт `tamper_demo.py` изменяет один байт содержимого, сохраняя исходный пакет и манифест.

```powershell
.\.venv\Scripts\python.exe tamper_demo.py workspace/outbox/team_A__team_B__notes.zip
.\.venv\Scripts\python.exe file_exchange_starter.py receive --package workspace/outbox/corrupted_team_A__team_B__notes.zip --recipient team_B
```

Результат проверки:

```text
ValueError: SHA-256 не совпадает: файл повреждён или изменён
```

Повреждённый файл не сохранён. Отказ также проверен отдельно во временном каталоге: после проверки он остался пустым.

---

## Задание 8. Самопроверка

**Условие.** Запустите автоматические тесты и зафиксируйте результат.

**Решение.**

```powershell
.\.venv\Scripts\python.exe -m unittest discover -v
```

```text
test_csv_unicode_round_trip_and_empty_report ... ok
test_existing_inbox_file_is_not_overwritten ... ok
test_existing_outbox_package_is_not_overwritten ... ok
test_hash_multiple_chunks_and_empty_file ... ok
test_invalid_manifest_and_zip ... ok
test_minimum_size_and_sort_ties ... ok
test_missing_entry_and_unsupported_version ... ok
test_round_trip_binary_unicode_and_manifest ... ok
test_unsafe_names ... ok
test_wrong_hash_with_correct_size ... ok
test_wrong_recipient ... ok
test_wrong_size ... ok
test_01_scan_pattern ... ok
test_02_sha256 ... ok
test_03_exchange ... ok
test_04_corrupted_file_is_rejected ... ok
test_05_csv_report ... ok

Ran 17 tests
OK
```

---

## Вопросы для защиты

### Вопрос 9. Чем бинарный файл отличается от текстового на уровне Python?

В режиме `rb` читаются байты (`bytes`). В текстовом режиме Python декодирует байты выбранной кодировкой и возвращает строки (`str`).

### Вопрос 10. Какие проблемы решает инструкция `with`?

Она закрывает файл или архив при выходе из блока, в том числе при исключении.

### Вопрос 11. Почему режим `w` опасен для существующего файла? Какой режим защищает от перезаписи?

Режим `w` очищает существующий файл при открытии. Режим `xb` создаёт новый двоичный файл и выдаёт `FileExistsError`, если имя уже занято.

### Вопрос 12. Чем отличается шаблон `*.txt` от реальной проверки формата?

Шаблон проверяет только имя файла. Расширение `.txt` не гарантирует, что содержимое является текстом нужной кодировки.

### Вопрос 13. Почему нельзя сразу сохранять содержимое полученного ZIP?

Сначала нужно проверить безопасное имя, адресата, размер и SHA-256, чтобы не сохранить повреждённые данные или файл по опасному пути.

### Вопрос 14. Подтверждает ли хеш личность отправителя?

Нет. Хеш позволяет сравнить содержимое с контрольной суммой, но злоумышленник может заменить и файл, и хеш. Для подтверждения автора нужна цифровая подпись или другой механизм проверки подлинности.

### Вопрос 15. Как работает последовательный обход?

`Path.rglob("*")` перебирает объекты каталога и вложенных каталогов. `is_file()` оставляет файлы, `fnmatch` проверяет имя, `st_size` — размер; затем записи сортируются по имени и относительному пути.
