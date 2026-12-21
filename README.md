# QnQ — минималистичный язык программирования, транслируемый в C11

**Русский** · [English](README.en.md)

**QnQ** — статически типизированный язык программирования с лаконичным синтаксисом в духе Python. Компилятор написан на Python, транслирует программу в C11 и собирает её через GCC в обычный исполняемый файл. Виртуальной машины и интерпретатора в рантайме нет.

Текущая версия — **2.2**. Она расширяет язык для self-hosting: логические операторы с short-circuit, `Break;`/`Continue;`, аргументы командной строки, `Exit` и новые строковые и файловые встроенные функции. Синтаксис 2.0/2.1 не ломается.

## Возможности

- **Статическая типизация:** `number`, `decimal`, `text`, `void` и массивы; ошибки типов и областей видимости ловятся до запуска.
- **Чистый синтаксис:** блоки по отступам, `Set`/`SetTo;`, `Tell;`/`Ask;`, `If`/`OrIf`/`Or`, `Repeat`, `func`/`Return;`, вызовы через `Run;`.
- **Компиляция в C11:** сгенерированный код собирается с `gcc -std=c11 -Wall -Wextra` без предупреждений.
- **Строки и файлы:** встроенные функции для разбора строк, чтения/записи файлов и стандартного вывода.
- **Стандартная библиотека:** `stdlib.qnq` с математическими функциями и утилитами.
- **Self-hosting:** прототип компилятора [`selfhost/qnqc.qnq`](selfhost/qnqc.qnq), написанный на самом QnQ.
- **VS Code:** локальное расширение подсветки [`QnQ-Lang-Ext`](QnQ-Lang-Ext/readme.md) версии 2.2.0.

### Что нового в 2.2

- Логические операторы `&&`, `||`, `!` с short-circuit.
- `Break;` и `Continue;` внутри `Repeat`.
- Аргументы командной строки: `ArgCount[]` и `Arg[N]`.
- Завершение программы: `Exit[код]`.
- Строковые функции: `Trim`, `Replace`, `StartsWith`, `EndsWith`, `ToLower`, `ToUpper`, `ParseDecimal`.
- Файловые функции: `OpenAppend`, `Seek`, `FileSize`, `Exists`, `ReadAll`.

Полная история изменений — в [CHANGELOG.md](CHANGELOG.md).

## Требования

- **Python 3.9+** — для компилятора; внешних Python-зависимостей нет.
- **GCC (C11)** — для сборки исполняемых файлов. На Windows удобнее MinGW-w64; `gcc` должен быть в `PATH`.
- Опционально: **VS Code** и расширение **Code Runner** для запуска в один клик.

## Быстрый старт

```bash
git clone https://github.com/SypherOne-WAIC/QnQ-Language.git
cd QnQ-Language

python --version
gcc --version
python qnq_compiler.py --version    # QnQ 2.2
python qnq_compiler.py examples/hello.qnq --run
```

Первая программа (`main.qnq`):

```qnq
Tell; "Как тебя зовут?"
Set ""; Name
Ask; Name

Set "Привет, " + Name + "!"; Greeting
Tell; Greeting

Set 0; Sum
Set 1; I
Repeat I <= 5; do
    SetTo; Sum = Sum + I
    SetTo; I = I + 1
Tell; "Сумма чисел от 1 до 5: " + Sum
```

```bash
python qnq_compiler.py main.qnq --run
```

Рядом с исходником будут созданы `main.c` и исполняемый файл `main.exe` (Windows) или `main` (Linux/macOS).

## Готовые сборки

Последние релизы: [github.com/SypherOne-WAIC/QnQ-Language/releases](https://github.com/SypherOne-WAIC/QnQ-Language/releases/latest).

| Ассет | Что внутри | Требования |
|---|---|---|
| `qnq-compiler-2.2.0-win64.zip` | портативный компилятор для Windows x64: встроенный Python, `qnq.exe`, `qnq/`, `stdlib.qnq`, `examples/` | только `gcc` в `PATH` |
| `qnq-compiler-2.2.0.zip` | исходная сборка: `qnq_compiler.py`, `qnq/`, `stdlib.qnq`, `examples/`, `tests/`, `docs/` | Python 3.9+ и `gcc` |
| `SHA256SUMS.txt` | контрольные суммы архивов | — |

```bat
qnq.exe --version
qnq.exe examples\hello.qnq --run
```

Без `gcc` компилятор всё равно умеет генерировать C-код (`qnq.exe main.qnq -q` → `main.c`).

## Командная строка

```text
python qnq_compiler.py <файл.qnq> [-o OUT.c] [--compile] [--run] [-q] [--version]
```

| Аргумент | Назначение |
|---|---|
| `<файл.qnq>` | исходный файл QnQ |
| `-o OUT.c` | путь к сгенерированному C-файлу |
| `--compile` | собрать C-файл в исполняемый файл через `gcc` |
| `--run` | собрать и сразу запустить; подразумевает `--compile` |
| `-q`, `--quiet` | не печатать сгенерированный C-код |
| `--version` | показать версию компилятора |

Сгенерированный `.c` сохраняется всегда. Ошибки и предупреждения печатаются в stderr в формате `файл:строка: ошибка: текст`.

## Примеры

В каталоге [`examples/`](examples/) собраны готовые программы:

- [`hello.qnq`](examples/hello.qnq) — минимальная программа;
- [`calculator.qnq`](examples/calculator.qnq) — интерактивный калькулятор;
- [`stdlib_demo.qnq`](examples/stdlib_demo.qnq) — работа со `stdlib.qnq`;
- [`arrays.qnq`](examples/arrays.qnq) — массивы, индексы и циклы;
- [`strings.qnq`](examples/strings.qnq) и [`strings_ops.qnq`](examples/strings_ops.qnq) — строки и строковые встроенные функции;
- [`files.qnq`](examples/files.qnq) — запись и чтение файла;
- [`logic.qnq`](examples/logic.qnq) — логика 2.2 и `Break;`/`Continue;`;
- [`args.qnq`](examples/args.qnq) — аргументы командной строки.

Запуск любого примера:

```bash
python qnq_compiler.py examples/logic.qnq --run
```

## Документация

- [docs/v2.0-spec.md](docs/v2.0-spec.md) — синтаксис и правила языка 2.0.
- [docs/v2.1-spec.md](docs/v2.1-spec.md) — встроенные функции, массивы заданного размера и буферные `text`-массивы.
- [docs/v2.2-spec.md](docs/v2.2-spec.md) — логика, управление циклом, аргументы и новые встроенные функции.
- [CHANGELOG.md](CHANGELOG.md) — история версий и обратная совместимость.
- [selfhost/README.md](selfhost/README.md) — self-hosted компилятор, поддерживаемое подмножество и bootstrap-план.
- [tests/README.md](tests/README.md) — регрессионный набор тестов и правила его запуска.
- [QnQ-Lang-Ext/readme.md](QnQ-Lang-Ext/readme.md) — локальное расширение подсветки для VS Code.

## Структура репозитория

```text
QnQ-Language/
├── qnq_compiler.py        # CLI-компилятор
├── qnq/                   # лексер, парсер, анализатор, кодогенератор C11
├── stdlib.qnq             # стандартная библиотека
├── examples/              # примеры программ
├── docs/                  # спецификации версий
├── selfhost/              # прототип self-hosted компилятора
├── tests/                 # регрессионные тесты
├── QnQ-Lang-Ext/          # расширение подсветки для VS Code
├── README.md              # этот файл
├── README.en.md           # English README
├── CHANGELOG.md
└── LICENSE
```

## Ограничения

- **Строки — фиксированный буфер `char[256]`:** слишком длинные значения обрезаются с предупреждением. `text`-массивы — это независимые буферы по 256 байт.
- **Статические буферы:** строковые встроенные функции и строковый `Return;` возвращают указатель на статический буфер; одновременно можно использовать только один такой результат.
- **Нет динамической памяти:** массивы фиксированного размера, нет списков, словарей, структур и указателей.
- **Параметры `as list` без проверки границ:** размер массива-параметра неизвестен, корректность индекса обеспечивает программа.
- **Нет C-интеропа:** `Connect;` подключает только `.qnq`-файлы; произвольные функции C недоступны.
- **Файлы:** одновременно можно открыть до 16 файлов; операций с каталогами, удаления и переименования нет.
- **Аргументы командной строки только для чтения:** `ArgCount[]`/`Arg[N]` доступны в собранной программе; `qnq_compiler.py --run` аргументы не передаёт.
- **Self-hosting — прототип:** `qnqc.qnq` поддерживает подмножество языка, описанное в [selfhost/README.md](selfhost/README.md).

## Миграция 1.x → 2.0

| Было (1.x) | Стало (2.0+) |
|---|---|
| `Local <выражение> for Script; X` | `Set <выражение>; X` |
| `Set; X = ...` | `SetTo; X = ...` |
| `Listen; X` | `Ask; X` |
| `Run: F[...]` | `Run; F[...]` |
| `Loop ...; do` | `Repeat ...; do` |
| `Len; X` | `Length; X` |
| `Include; "file.qnq"` | `Connect; "file.qnq"` |
| `as int/double/str/Array` | `as number/decimal/text/list` |

Старые программы нужно перевести на синтаксис 2.0; компилятор подсказывает замену для каждой устаревшей конструкции.

## Лицензия

Проект распространяется под лицензией **GNU GPL v3.0** — см. [LICENSE](LICENSE).
