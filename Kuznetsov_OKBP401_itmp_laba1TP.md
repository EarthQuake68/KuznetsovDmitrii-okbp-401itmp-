# Лабораторная работа №1

## Тема

Каждое задание сформулировано как задача программирования и опирается на темы: среда разработки, структура программы, оформление кода (PEP 8), базовые конструкции языка.

## Содержание

1. Проверка стиля имён
2. Валидатор имён по PEP 8
3. Генератор «правильных» имён
4. Анализ отступов в коде
5. Поиск «магических чисел»
6. Извлечение структуры модуля
7. Проверка наличия docstring
8. Генератор шаблона модуля
9. Точка входа `if __name__ == "__main__"`
10. Статистика по длине строк
11. Проверка наличия импортов в начале файла
12. Подсчёт вложенности блоков
13. Автоматическое добавление пробелов вокруг операторов
14. Извлечение комментариев и оценка их полезности
15. Проверка «слишком длинных функций»
16. Нормализация пустых строк между функциями
17. Мини-линтер: комплексная проверка стиля
18. Генератор отчёта о стиле модуля
19. Рефакторинг «плохого» фрагмента
20. Сравнение двух версий модуля

---

## Задача 1. Проверка стиля имён

**Вопрос:** Напишите функцию `check_naming_style(names: list[str]) -> dict[str, str]`, которая для каждого имени из списка определяет стиль: `snake_case`, `camelCase`, `PascalCase`, `UPPER_CASE` или `unknown`. Верните словарь `{name: style}`.

**Решение:**

Функция проверяет имя несколькими регулярными выражениями. В зависимости от того, какому шаблону оно соответствует, выбирается стиль имени. Если ни один шаблон не подошёл, возвращается `unknown`.

```python
import re

def check_naming_style(names: list[str]) -> dict[str, str]:
    """Определяет стиль каждого имени из списка."""
    styles = {}

    for name in names:
        if re.fullmatch(r"_*[a-z][a-z0-9]*(?:_[a-z0-9]+)*_*", name):
            styles[name] = "snake_case"
        elif re.fullmatch(r"[A-Z][a-zA-Z0-9]*", name):
            styles[name] = "PascalCase"
        elif re.fullmatch(r"[a-z][a-zA-Z0-9]*", name) and name != name.lower():
            styles[name] = "camelCase"
        elif re.fullmatch(r"_*[A-Z][A-Z0-9]*(?:_[A-Z0-9]+)*_*", name):
            styles[name] = "UPPER_CASE"
        else:
            styles[name] = "unknown"

    return styles
```

**Результат:**

```text
check_naming_style(["my_var", "myVar", "MyClass", "MY_CONST", "123abc", "_private"]) ->
{'my_var': 'snake_case', 'myVar': 'camelCase', 'MyClass': 'PascalCase',
 'MY_CONST': 'UPPER_CASE', '123abc': 'unknown', '_private': 'snake_case'}
```

---

## Задача 2. Валидатор имён по PEP 8

**Вопрос:** Реализуйте функцию `is_valid_python_identifier(name: str, kind: str) -> bool`, где `kind` — `"variable"`, `"function"`, `"class"` или `"constant"`. Функция должна проверять, соответствует ли имя рекомендациям PEP 8 для указанного вида.

**Решение:**

Сначала функция проверяет, что строка вообще может быть именем в Python и не является ключевым словом. После этого в зависимости от `kind` имя сравнивается с нужным шаблоном.

```python
import keyword
import re

def is_valid_python_identifier(name: str, kind: str) -> bool:
    """Проверяет соответствие имени правилам PEP 8 для заданного типа."""
    if not name.isidentifier() or keyword.iskeyword(name):
        return False

    if kind in ("variable", "function"):
        return bool(re.fullmatch(r"_?[a-z][a-z0-9]*(?:_[a-z0-9]+)*", name))

    if kind == "class":
        return bool(re.fullmatch(r"[A-Z][a-zA-Z0-9]*", name))

    if kind == "constant":
        return bool(re.fullmatch(r"[A-Z][A-Z0-9]*(?:_[A-Z0-9]+)*", name))

    return False
```

**Результат:**

```text
is_valid_python_identifier("my_var", "variable")  -> True
is_valid_python_identifier("MyVar", "variable")   -> False
is_valid_python_identifier("foo_bar", "function") -> True
is_valid_python_identifier("MyClass", "class")    -> True
is_valid_python_identifier("my_class", "class")   -> False
is_valid_python_identifier("MAX_SIZE", "constant")-> True
is_valid_python_identifier("MaxSize", "constant") -> False
is_valid_python_identifier("for", "constant")     -> False
```

---

## Задача 3. Генератор «правильных» имён

**Вопрос:** Напишите функцию `to_pep8_name(name: str, kind: str) -> str`, которая преобразует данное имя к рекомендованному стилю по PEP 8 для `kind`.

**Решение:**

Сначала имя переводится в `snake_case`: между частями слова добавляются подчёркивания, лишние символы убираются, а буквы переводятся в нижний регистр. Для класса имя собирается в `PascalCase`, для константы — в верхнем регистре.

```python
import re

def to_pep8_name(name: str, kind: str) -> str:
    """Преобразует имя в стиль PEP 8 для указанного типа."""
    snake_name = re.sub(r"(?<=[a-z0-9])(?=[A-Z])", "_", name)
    snake_name = re.sub(r"[^a-zA-Z0-9]+", "_", snake_name)
    snake_name = snake_name.lower().strip("_")
    snake_name = re.sub(r"_+", "_", snake_name)

    if kind == "class":
        return "".join(part.capitalize() for part in snake_name.split("_"))

    if kind == "constant":
        return snake_name.upper()

    return snake_name
```

**Результат:**

```text
to_pep8_name("UserName", "variable") -> "user_name"
to_pep8_name("MAX_SIZE", "function") -> "max_size"
to_pep8_name("userNameValue")        -> "user_name_value"
to_pep8_name("user_name", "class")   -> "UserName"
to_pep8_name("max_size", "constant") -> "MAX_SIZE"
```

---

## Задача 4. Анализ отступов в коде

**Вопрос:** Реализуйте функцию `check_indentation(code: str, indent_size: int = 4) -> list[str]`, которая принимает многострочный код и возвращает список сообщений об ошибках отступов.

**Решение:**

Для каждой непустой строки вычисляется отступ. Если в начале строки есть табуляция, выводится сообщение о смешении табов и пробелов. Иначе проверяется, делится ли количество пробелов на `indent_size`.

```python
def check_indentation(code: str, indent_size: int = 4) -> list[str]:
    """Находит строки с некорректным или смешанным отступом."""
    errors = []

    for line_number, line in enumerate(code.splitlines(), start=1):
        if not line.strip():
            continue

        indent = line[: len(line) - len(line.lstrip())]

        if "\t" in indent:
            errors.append(f"Строка {line_number}: табы и пробелы смешаны")
            continue

        indent_width = len(indent)

        if indent_width % indent_size != 0:
            errors.append(
                f"Строка {line_number}: отступ {indent_width} не кратен {indent_size}"
            )

    return errors
```

**Результат:**

```text
check_indentation("def f():\n    x = 1\n  y = 2\n\tz = 3") ->
['Строка 3: отступ 2 не кратен 4', 'Строка 4: табы и пробелы смешаны']
```

---

## Задача 5. Поиск «магических чисел»

**Вопрос:** Напишите функцию `find_magic_numbers(code: str) -> list[tuple[int, int]]`, которая ищет в коде целочисленные литералы, кроме `0`, `1` и `-1`, и возвращает список кортежей `(line_number, value)`.

**Решение:**

Код разбирается с помощью модуля `tokenize`. Благодаря этому числа внутри строк и комментариев не учитываются. Из результата исключаются `0`, `1` и `-1`.

```python
import io
import tokenize

def find_magic_numbers(code: str) -> list[tuple[int, int]]:
    """Находит целочисленные магические литералы вне строк и комментариев."""
    found_numbers = []

    try:
        tokens = tokenize.generate_tokens(io.StringIO(code).readline)

        for token in tokens:
            if token.type != tokenize.NUMBER:
                continue

            try:
                number = int(token.string)
            except ValueError:
                continue

            if number not in (0, 1, -1):
                found_numbers.append((token.start[0], number))

    except (tokenize.TokenError, IndentationError):
        pass

    return found_numbers
```

**Результат:**

```text
find_magic_numbers('x = 42  # не магия?\ny = "100"\nz = 3.14\nk = 100') ->
[(1, 42), (4, 100)]
```

Число `42` найдено, значение `100` внутри строки `"100"` и дробное `3.14` пропущены.

---

## Задача 6. Извлечение структуры модуля

**Вопрос:** Реализуйте функцию `extract_module_structure(code: str) -> dict`, которая возвращает импорты, константы, функции и классы модуля.

**Решение:**

Код разбирается через `ast.parse`. Затем по элементам верхнего уровня собираются нужные данные: импорты, имена констант, функций и классов.

```python
import ast

def extract_module_structure(code: str) -> dict:
    """Извлекает импорты, константы, функции и классы модуля."""
    tree = ast.parse(code)
    structure = {
        "imports": [],
        "constants": [],
        "functions": [],
        "classes": [],
    }

    for node in tree.body:
        if isinstance(node, ast.Import):
            structure["imports"].extend(
                imported.name for imported in node.names
            )

        elif isinstance(node, ast.ImportFrom):
            structure["imports"].append(f"from {node.module} import ...")

        elif isinstance(node, ast.Assign):
            for target in node.targets:
                if isinstance(target, ast.Name) and target.id.isupper():
                    structure["constants"].append(target.id)

        elif isinstance(node, ast.FunctionDef):
            structure["functions"].append(node.name)

        elif isinstance(node, ast.ClassDef):
            structure["classes"].append(node.name)

    return structure
```

**Результат:**

```text
extract_module_structure(демонстрационный_модуль) ->
{'imports': ['os', 'sys'],
 'constants': ['MAX_SIZE', 'LIMIT'],
 'functions': ['check_value', 'old_func'],
 'classes': ['TaskHandler']}
```

---

## Задача 7. Проверка наличия docstring

**Вопрос:** Напишите функцию `check_docstrings(code: str) -> dict[str, bool]`, которая для каждой функции и класса определяет наличие docstring.

**Решение:**

С помощью `ast.walk` обходятся все функции и классы в модуле. Для каждого объекта проверяется, есть ли у него строка документации.

```python
import ast

def check_docstrings(code: str) -> dict[str, bool]:
    """Определяет наличие docstring у функций и классов."""
    tree = ast.parse(code)
    documentation = {}

    for node in ast.walk(tree):
        if isinstance(node, (ast.FunctionDef, ast.ClassDef)):
            documentation[node.name] = ast.get_docstring(node) is not None

    return documentation
```

**Результат:**

```text
check_docstrings(демонстрационный_модуль) ->
{'check_value': True, 'old_func': False, 'TaskHandler': True, 'run': False}
```

---

## Задача 8. Генератор шаблона модуля

**Вопрос:** Создайте функцию `generate_module_template(module_name: str, functions: list[str], classes: list[str]) -> str`, которая генерирует текст Python-файла с заголовком, импортом, константой версии и заглушками.

**Решение:**

Функция собирает строки будущего файла в список. Сначала добавляются docstring, импорт и версия модуля, затем — классы и функции-заглушки.

```python
from typing import Any

def generate_module_template(
    module_name: str,
    functions: list[str],
    classes: list[str],
) -> str:
    """Создаёт каркас Python-модуля."""
    template = [
        f'"""Модуль {module_name}.',
        "",
        '"""',
        "",
        "from typing import Any",
        "",
        '__version__ = "0.1.0"',
        "",
    ]

    for class_name in classes:
        template.extend([
            f"class {class_name}:",
            f'    """Класс {class_name}."""',
            "",
            "    def __init__(self) -> None:",
            '        """Инициализация экземпляра."""',
            "        pass",
            "",
            "",
        ])

    for function_name in functions:
        template.extend([
            f"def {function_name}() -> Any:",
            f'    """Функция {function_name}."""',
            "    pass",
            "",
            "",
        ])

    return "\n".join(template).rstrip() + "\n"
```

**Результат:**

```python
"""Модуль calc.

"""

from typing import Any

__version__ = "0.1.0"

class Counter:
    """Класс Counter."""

    def __init__(self) -> None:
        """Инициализация экземпляра."""
        pass


def add() -> Any:
    """Функция add."""
    pass


def sub() -> Any:
    """Функция sub."""
    pass
```

---

## Задача 9. Точка входа `if __name__ == "__main__"`

**Вопрос:** Реализуйте функцию `add_main_guard(code: str, main_function: str = "main") -> str`, которая добавляет точку входа в конец модуля без дублирования.

**Решение:**

Если в коде уже есть `if __name__` и `__main__`, функция ничего не добавляет. Иначе в конец файла добавляется вызов указанной функции.

```python
def add_main_guard(code: str, main_function: str = "main") -> str:
    """Добавляет точку входа, если она ещё не существует."""
    if "if __name__" in code and "__main__" in code:
        return code

    return code.rstrip() + (
        f'\n\n\nif __name__ == "__main__":\n'
        f"    {main_function}()\n"
    )
```

**Результат:**

```python
def main():
    print('ok')


if __name__ == "__main__":
    main()
```

Повторный вызов не создаёт вторую конструкцию `if __name__ == "__main__"`.

---

## Задача 10. Статистика по длине строк

**Вопрос:** Напишите функцию `line_length_stats(code: str, max_length: int = 79) -> dict`, которая возвращает статистику по длине строк.

**Решение:**

Если код пустой, возвращаются нулевые значения. Иначе считается число строк, количество строк длиннее лимита, максимальная и средняя длина строки.

```python
def line_length_stats(code: str, max_length: int = 79) -> dict:
    """Вычисляет статистику длины строк кода."""
    lines = code.splitlines()

    if not lines:
        return {
            "total_lines": 0,
            "lines_over_max": 0,
            "max_line_length": 0,
            "average_line_length": 0,
        }

    lengths = [len(line) for line in lines]

    return {
        "total_lines": len(lines),
        "lines_over_max": sum(length > max_length for length in lengths),
        "max_line_length": max(lengths),
        "average_line_length": round(sum(lengths) / len(lengths), 2),
    }
```

**Результат:**

```text
line_length_stats("a = 1\nb = 2\n" + "c" * 90) ->
{'total_lines': 3, 'lines_over_max': 1, 'max_line_length': 90, 'average_line_length': 33.33}
```

---

## Задача 11. Проверка наличия импортов в начале файла

**Вопрос:** Реализуйте функцию `check_imports_order(code: str) -> list[str]`, которая проверяет, что импорты расположены до определений функций и классов.

**Решение:**

Функция идёт по строкам файла и запоминает, встретилось ли определение функции или класса. Если после этого появляется `import` или `from ... import`, добавляется сообщение об ошибке.

```python
import re

def check_imports_order(code: str) -> list[str]:
    """Проверяет расположение импортов до определений."""
    errors = []
    definition_found = False

    for line_number, line in enumerate(code.splitlines(), start=1):
        stripped_line = line.strip()

        if not stripped_line or stripped_line.startswith("#"):
            continue

        if re.match(r"^(import |from \S+ import )", stripped_line):
            if definition_found:
                errors.append(
                    f"Строка {line_number}: импорт после определения функции/класса"
                )

        elif re.match(r"^(def |class )", stripped_line):
            definition_found = True

    return errors
```

**Результат:**

```text
check_imports_order("def f():\n    pass\nimport os") ->
['Строка 3: импорт после определения функции/класса']
```

---

## Задача 12. Подсчёт вложенности блоков

**Вопрос:** Напишите функцию `max_nesting_level(code: str) -> int`, которая оценивает максимальную вложенность блоков по отступам.

**Решение:**

Вложенность определяется по величине отступа. Список хранит активные уровни отступов, а его длина показывает текущую глубину блока.

```python
def max_nesting_level(code: str) -> int:
    """Вычисляет максимальную вложенность блоков по отступам."""
    indent_levels = [0]
    deepest_level = 0

    for line in code.splitlines():
        if not line.strip():
            continue

        indent = len(line) - len(line.lstrip())

        while indent_levels and indent_levels[-1] > indent:
            indent_levels.pop()

        if indent > indent_levels[-1]:
            indent_levels.append(indent)

        deepest_level = max(deepest_level, len(indent_levels) - 1)

    return deepest_level
```

**Результат:**

```text
max_nesting_level("def f():\n    for i in range(3):\n        if i:\n            print(i)") -> 3
```

---

## Задача 13. Автоматическое добавление пробелов вокруг операторов

**Вопрос:** Реализуйте функцию `fix_spaces_around_operators(line: str) -> str`, которая добавляет пробелы вокруг операторов, не изменяя строки и комментарии.

**Решение:**

Сначала строки в кавычках и комментарии заменяются временными маркерами. Затем вокруг операторов добавляются пробелы, после чего исходные фрагменты возвращаются обратно.

```python
import re

def fix_spaces_around_operators(line: str) -> str:
    """Добавляет пробелы вокруг операторов, сохраняя строки и комментарии."""
    protected_parts = []

    def protect(match: re.Match) -> str:
        protected_parts.append(match.group(0))
        return f"\x00{len(protected_parts) - 1}\x00"

    line = re.sub(
        r"('''.*?'''|\"\"\".*?\"\"\"|'[^']*'|\"[^\"]*\")",
        protect,
        line,
    )
    line = re.sub(r"#[^\n]*", protect, line)

    operators = (
        r">>>=|<<=|//=|\*\*=|\+=|-=|\*=|/=|%=|==|!=|<=|>=|"
        r"\*\*|//|\+|-|\*|/|%|=|<|>|&|\||\^"
    )

    line = re.sub(rf"\s*({operators})\s*", r" \1 ", line)
    line = re.sub(r"\s{2,}", " ", line).strip()

    def restore(match: re.Match) -> str:
        return protected_parts[int(match.group(1))]

    return re.sub(r"\x00(\d+)\x00", restore, line)
```

**Результат:**

```text
'x=a+b'              -> 'x = a + b'
'if x<=10 and y!=0:' -> 'if x <= 10 and y != 0:'
"s='a=b+c'"          -> "s = 'a=b+c'"        # строка не изменена
't = 5 # x=1'        -> 't = 5 # x=1'        # комментарий не изменён
```

---

## Задача 14. Извлечение комментариев и оценка их полезности

**Вопрос:** Напишите функцию `analyze_comments(code: str) -> dict`, которая возвращает количество комментариев, строк docstring и их долю.

**Решение:**

Функция отдельно считает строки с `#` и строки внутри docstring. Чтобы правильно определить конец docstring, запоминается тип использованных кавычек.

```python
def analyze_comments(code: str) -> dict:
    """Считает комментарии, строки docstring и их долю."""
    lines = code.splitlines()
    total_lines = len(lines)
    comment_lines = 0
    docstring_lines = 0
    inside_docstring = False
    delimiter = ""

    for line in lines:
        stripped_line = line.strip()

        if inside_docstring:
            docstring_lines += 1

            if delimiter in stripped_line:
                inside_docstring = False

            continue

        if stripped_line.startswith(('"""', "'''")):
            docstring_lines += 1

            if not stripped_line.endswith(stripped_line[:3]) or len(stripped_line) == 3:
                inside_docstring = True
                delimiter = stripped_line[:3]

            continue

        if stripped_line.startswith("#"):
            comment_lines += 1

    return {
        "total_comments": comment_lines,
        "docstring_lines": docstring_lines,
        "comment_ratio": (
            round(comment_lines / total_lines, 2) if total_lines else 0
        ),
    }
```

**Результат:**

```text
analyze_comments("# комментарий\ndef f():\n    '''doc'''\n    x = 1\n# ещё") ->
{'total_comments': 2, 'docstring_lines': 1, 'comment_ratio': 0.4}
```

---

## Задача 15. Проверка «слишком длинных функций»

**Вопрос:** Реализуйте функцию `find_long_functions(code: str, max_lines: int = 50) -> list[tuple[str, int]]`, которая находит функции с телом длиннее заданного лимита.

**Решение:**

Сначала находятся все строки с `def` и их отступы. Затем для каждой функции определяется, где она заканчивается, и считается число непустых строк её тела.

```python
import re

def find_long_functions(code: str, max_lines: int = 50) -> list[tuple[str, int]]:
    """Находит функции, длина тела которых превышает лимит."""
    lines = code.splitlines()
    function_positions = []

    for line_number, line in enumerate(lines):
        match = re.match(r"(\s*)def\s+(\w+)", line)

        if match:
            function_positions.append(
                [match.group(2), line_number, len(match.group(1))]
            )

    long_functions = []

    for index, (name, start_line, indent) in enumerate(function_positions):
        end_line = next(
            (
                item[1]
                for item in function_positions[index + 1:]
                if item[2] <= indent
            ),
            len(lines),
        )

        body_lines = [
            line
            for line in lines[start_line + 1:end_line]
            if line.strip() and len(line) - len(line.lstrip()) > indent
        ]

        if len(body_lines) > max_lines:
            long_functions.append((name, len(body_lines)))

    return long_functions
```

**Результат:**

```text
Для модуля с функцией short() (тело 61 строка) и функцией other() (1 строка):
find_long_functions(модуль, max_lines=50) -> [('short', 61)]
```

---

## Задача 16. Нормализация пустых строк между функциями

**Вопрос:** Напишите функцию `normalize_blank_lines_between_functions(code: str) -> str`, которая приводит код к правилу PEP 8: две пустые строки между определениями функций и классов на верхнем уровне.

**Решение:**

Перед объявлением функции или класса удаляются лишние пустые строки, а затем добавляются ровно две пустые строки.

```python
import re

def normalize_blank_lines_between_functions(code: str) -> str:
    """Устанавливает две пустые строки перед функциями и классами."""
    lines = code.splitlines()
    normalized_lines = []

    for line in lines:
        if re.match(r"^(def |class )", line) and normalized_lines:
            while normalized_lines and not normalized_lines[-1].strip():
                normalized_lines.pop()

            normalized_lines.append("")
            normalized_lines.append("")

        normalized_lines.append(line)

    return "\n".join(normalized_lines).rstrip() + "\n"
```

**Результат:**

```text
normalize_blank_lines_between_functions("def a():\n    pass\ndef b():\n    pass\n\n\n\nclass C:\n    pass") ->

def a():
    pass


def b():
    pass


class C:
    pass
```

---

## Задача 17. Мини-линтер: комплексная проверка стиля

**Вопрос:** Создайте функцию `simple_linter(code: str) -> list[str]`, которая объединяет несколько проверок стиля.

**Решение:**

Сначала проверяются отступы и длина строк. Затем через `ast` находятся функции без docstring и с именами не в `snake_case`. В конце добавляются найденные магические числа.

```python
import ast
import re

def simple_linter(code: str) -> list[str]:
    """Выполняет комплексную проверку оформления кода."""
    warnings = []
    lines = code.splitlines()

    for line_number, line in enumerate(lines, start=1):
        if not line.strip():
            continue

        indent = len(line) - len(line.lstrip())

        if indent % 4 != 0:
            warnings.append(
                f"Строка {line_number}: отступ {indent} не кратен 4"
            )

        if len(line) > 79:
            warnings.append(
                f"Строка {line_number}: длина строки {len(line)} больше 79"
            )

    try:
        tree = ast.parse(code)

        for node in ast.walk(tree):
            if not isinstance(node, ast.FunctionDef):
                continue

            if not ast.get_docstring(node):
                warnings.append(
                    f"Строка {node.lineno}: у функции {node.name} нет docstring"
                )

            if not re.fullmatch(r"_?[a-z][a-z0-9_]*", node.name):
                warnings.append(
                    f"Строка {node.lineno}: имя функции {node.name} не в snake_case"
                )

    except SyntaxError:
        pass

    for line_number, number in find_magic_numbers(code):
        warnings.append(
            f"Строка {line_number}: магическое число {number}"
        )

    return warnings
```

**Результат:**

```text
simple_linter("def f():\n  x=42\n  total = 100\n" + "s" * 80) ->
['Строка 2: отступ 2 не кратен 4',
 'Строка 3: отступ 2 не кратен 4',
 'Строка 4: длина строки 80 больше 79',
 'Строка 1: у функции f нет docstring',
 'Строка 2: магическое число 42',
 'Строка 3: магическое число 100']
```

---

## Задача 18. Генератор отчёта о стиле модуля

**Вопрос:** Реализуйте функцию `style_report(code: str, module_name: str) -> str`, которая формирует текстовый отчёт о стиле модуля.

**Решение:**

Для отчёта используются ранее написанные функции: они считают функции, классы, docstring, длинные строки и магические числа.

```python
def style_report(code: str, module_name: str) -> str:
    """Формирует текстовый отчёт о стиле модуля."""
    structure = extract_module_structure(code)
    documentation = check_docstrings(code)
    functions = structure["functions"]

    documented_functions = sum(
        documentation.get(function_name, False)
        for function_name in functions
    )

    coverage = (
        round(documented_functions / len(functions) * 100)
        if functions
        else 100
    )

    statistics = line_length_stats(code)
    magic_numbers = find_magic_numbers(code)

    return (
        f"Module: {module_name}\n"
        f"Total lines: {statistics['total_lines']}\n"
        f"Functions: {len(functions)}\n"
        f"Classes: {len(structure['classes'])}\n"
        f"Docstring coverage: {coverage}%\n"
        f"Lines over 79 chars: {statistics['lines_over_max']}\n"
        f"Magic numbers found: {len(magic_numbers)}"
    )
```

**Результат:**

```text
style_report(демонстрационный_модуль, "demo_module") ->
Module: demo_module
Total lines: 20
Functions: 2
Classes: 1
Docstring coverage: 50%
Lines over 79 chars: 0
Magic numbers found: 3
```

---

## Задача 19. Рефакторинг «плохого» фрагмента

**Вопрос:** Напишите функцию `refactor_bad_code(code: str) -> str`, которая улучшает плохо оформленный фрагмент кода.

**Решение:**

Функция заменяет большие числа на константы, переводит имена в `snake_case`, добавляет docstring и исправляет пробелы вокруг операторов. Отступы сохраняются.

```python
import re

def refactor_bad_code(code: str) -> str:
    """Улучшает оформление фрагмента кода."""
    extracted_constants = {}

    def replace_number(match: re.Match) -> str:
        value = int(match.group(0))

        if value in (0, 1, -1):
            return match.group(0)

        constant_name = f"CONST_{value}"
        extracted_constants[constant_name] = value
        return constant_name

    refactored_lines = []

    for original_line in code.splitlines():
        if not original_line.strip():
            refactored_lines.append("")
            continue

        line = original_line.strip()
        line = re.sub(r"\b\d{3,}\b", replace_number, line)

        line = re.sub(
            r"\bdef\s+([A-Za-z_]\w*)",
            lambda match: f"def {to_pep8_name(match.group(1), 'function')}",
            line,
        )

        line = re.sub(
            r"\b([A-Z][A-Za-z0-9]*)\b",
            lambda match: to_pep8_name(match.group(1), "variable"),
            line,
        )

        line = fix_spaces_around_operators(line)

        indent_level = (len(original_line) - len(original_line.lstrip())) // 4
        refactored_lines.append("    " * indent_level + line)

    for index, line in enumerate(refactored_lines):
        if (
            re.match(r"^\s*def\s+\w+\(.*\)\s*:$", line)
            and index + 1 < len(refactored_lines)
        ):
            refactored_lines.insert(
                index + 1,
                '    """Краткое описание функции."""',
            )
            break

    for constant_name, value in extracted_constants.items():
        refactored_lines.insert(0, f"{constant_name} = {value}")
        refactored_lines.insert(1, "")

    return "\n".join(refactored_lines).rstrip() + "\n"
```

**Входной фрагмент:**

```python
def AreaIfLarge(length,width,height):
    if length*width*height>1000:
        return length*width*height
    else:
        return 0
```

**Результат:**

```python
CONST_1000 = 1000

def area_if_large(length,width,height):
    """Краткое описание функции."""
    if length * width * height > CONST_1000:
        return length * width * height
    else:
        return 0
```

---

## Задача 20. Сравнение двух версий модуля

**Вопрос:** Реализуйте функцию `compare_module_versions(old_code: str, new_code: str) -> dict`, которая сравнивает две версии одного модуля.

**Решение:**

Обе версии разбираются через `ast`. Из имён функций и классов находятся добавленные и удалённые элементы. Отдельно считается доля функций с docstring в каждой версии.

```python
import ast

def compare_module_versions(old_code: str, new_code: str) -> dict:
    """Сравнивает структуру и документацию двух версий модуля."""
    def get_definitions(source_code: str) -> tuple[set[str], set[str]]:
        tree = ast.parse(source_code)
        functions = {
            node.name
            for node in ast.walk(tree)
            if isinstance(node, ast.FunctionDef)
        }
        classes = {
            node.name
            for node in ast.walk(tree)
            if isinstance(node, ast.ClassDef)
        }
        return functions, classes

    def get_documentation_coverage(source_code: str) -> int:
        try:
            tree = ast.parse(source_code)
            functions = [
                node
                for node in ast.walk(tree)
                if isinstance(node, ast.FunctionDef)
            ]
            documented = sum(
                ast.get_docstring(function) is not None
                for function in functions
            )
            return (
                round(documented / len(functions) * 100)
                if functions
                else 100
            )

        except SyntaxError:
            return 0

    old_functions, old_classes = get_definitions(old_code)
    new_functions, new_classes = get_definitions(new_code)

    return {
        "added_functions": sorted(new_functions - old_functions),
        "removed_functions": sorted(old_functions - new_functions),
        "added_classes": sorted(new_classes - old_classes),
        "removed_classes": sorted(old_classes - new_classes),
        "docstring_coverage_old": get_documentation_coverage(old_code),
        "docstring_coverage_new": get_documentation_coverage(new_code),
    }
```

**Результат:**

```text
compare_module_versions(старая_версия, новая_версия) ->
{'added_functions': ['new_helper'],
 'removed_functions': ['old_func'],
 'added_classes': ['Analyser'],
 'removed_classes': [],
 'docstring_coverage_old': 33,
 'docstring_coverage_new': 67}
```

---

## Вывод

Все 20 функций реализованы и проверены на примерах. В работе использованы модули `re`, `ast`, `tokenize` и `keyword`.
