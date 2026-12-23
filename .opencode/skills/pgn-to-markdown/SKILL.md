---
name: pgn-to-markdown
description: Convert chess PGN files from PGNs/ into formatted Markdown with bin/build_markdown. Use for whole-book PGN conversion, one chapter/section extraction, exam/solutions splits, inline diagrams, filtering by White/Black tags, and output splitting.
license: MIT
metadata:
  author: chess-pgns
  version: "1.0"
---

# PGN → Markdown

Преобразование PGN-файлов проекта в Markdown с помощью `./bin/build_markdown`.

Скилл поддерживает два режима:

- **Whole PGN** — обработка всего PGN-файла (по умолчанию).
- **Single chapter / section** — вынесение одной главы или группы секций, при необходимости с разделением на теорию, экзамен и файл проверки решений.

Оба режима используют одну и ту же утилиту; режим одной главы — это фильтрация глав перед выводом.

## 1. Определить вход и выход

1. Найти входной PGN в `PGNs/<название>/<название>.pgn`.
2. Для книги создать директорию:
   ```bash
   mkdir -p "Markdowns/<название книги>"
   ```
3. Проверить структуру PGN перед выбором флагов:
   ```bash
   grep '^\[White "' "<файл>.pgn" | sed 's/^\[White "//; s/"\]$//' | uniq -c
   ```
   Либо посчитать блоки и посмотреть порядок через Python-разбор `[Event ...]`, если нужны точные номера партий/глав.
4. Если главы заданы секциями вида `1) ...`, `1.1) ...`, `1.5) ... Test`, учитывать, что:
   - `White` используется для нумерации и названий секций;
   - `Test` в `White` означает экзаменационную секцию;
   - `:` в названии нельзя оставлять в имени файла на Windows/WSL (`/mnt/c/...`) — заменять на ` -` или удалять, а заголовок внутри Markdown не менять.

## 2. Выбрать режим

### Режим A: весь PGN

Один общий Markdown:

```bash
./bin/build_markdown \
  -src "PGNs/<книга>/<книга>.pgn" \
  -out "Markdowns/<книга>/<имя>.md" \
  --inline-images
```

Если нужны файлы по N глав:

```bash
./bin/build_markdown \
  -src "PGNs/<книга>/<книга>.pgn" \
  -out "Markdowns/<книга>/<имя>.md" \
  --inline-images \
  -split-by-chapters 10
```

Будут созданы `<имя>_1.md`, `<имя>_2.md`, ... — по N глав в каждом.

### Режим B: одна глава / секция

Сначала выписать уникальные значения `White` нужной главы. Затем применить точный или regex-фильтр:

- точное совпадение или несколько значений через `|`:
  ```bash
  -white-only "1) Weak Squares|1.1) The Role of Weak Squares|1.2) Targeting Weak Squares"
  ```
- regex для группы секций:
  ```bash
  -white-only-regex '^1\)|^1\.[1-4]\)'
  ```
  Go regexp не поддерживает lookahead, поэтому отрицательные условия (`не Test`) лучше задавать через явный список `-white-only` или через `-white-except` с точными названиями Test-секций.

Типовой шаблон «глава = теория + экзамен + проверка решений»:

```bash
# 1) Теория без Test
./bin/build_markdown \
  -src "PGNs/<книга>/<книга>.pgn" \
  -out "Markdowns/<книга>/<название главы>.md" \
  -white-only-regex '^1\)|^1\.[1-4]\)' \
  --inline-images

# 2) Экзамен: только позиции с FEN без ходов/решений
./bin/build_markdown \
  -src "PGNs/<книга>/<книга>.pgn" \
  -out "Markdowns/<книга>/<тест> (exam).md" \
  -exam "1.5) Weak Squares: Test" \
  --inline-images

# 3) Проверка решений: те же главы с полными ходами и комментариями
./bin/build_markdown \
  -src "PGNs/<книга>/<книга>.pgn" \
  -out "Markdowns/<книга>/<тест> (solutions).md" \
  -white-only "1.5) Weak Squares: Test" \
  --inline-images
```

## Важные особенности `build_markdown`

- `-src` — входной PGN (обязателен).
- `-out` — выходной Markdown (обязателен).
- `-skip N` — пропустить первые N глав (позиционный фильтр).
- `-chapters N` — обработать первые N глав после `-skip`.
- `-chapter-numbers 1,3,5` — только указанные номера глав.
- `-white-only`, `-black-only` — точное совпадение, несколько значений через `|`.
- `-white-only-regex` — один или несколько regex через `|`, Go RE2, без lookahead.
- `-white-except`, `-black-except` — исключение по точному совпадению, применяется раньше включения.
- `-exam "значение"` — только главы, где `White` или `Black` **точно** совпадает со значением. Если у главы есть FEN — выводится только позиция; если FEN нет — обычное форматирование. Принимает только одно значение, без `|` и regex.
- `--inline-images` — FEN заменяется на Markdown-изображение `![](data:image/png;base64,...)`; маркер `**FEN:**` не выводится.
- `-numbered-lists` (по умолчанию `true`), `-dash-lists` (по умолчанию `false`).
- `-split-by-chapters N` — разбиение итогового вывода после всех фильтров.

Порядок фильтрации: исключения → включения (`-white-only`, `-black-only`, regex) → `-exam` → разбиение `-split-by-chapters`.

## 3. Проверить результат

Для каждого выходного файла проверить:

- количество `##`/`###` заголовков и что заголовки соответствуют `White`/`Black`;
- количество `data:image/png;base64,` для inline-картинок;
- отсутствие сырых FEN и `**FEN:**` при `--inline-images`;
- отсутствие неожиданных глав/секций (например, `Test` не попал в теорию);
- размер файла и наличие ожидаемых ходов/комментариев в файле решений.

Пример проверки:

```bash
python3 - <<'PY'
import re, pathlib
base = pathlib.Path("Markdowns/<книга>")
for p in sorted(base.glob("*.md")):
    s = p.read_text()
    print(p.name,
          "H2=", len(re.findall(r"(?m)^## ", s)),
          "H3=", len(re.findall(r"(?m)^### ", s)),
          "images=", s.count("data:image/png;base64,"),
          "rawFEN=", len(re.findall(r"[KQRBNPkqrbnp1-8/]+ [wb] [KQkq-]+ [a-h1-8-]+ \\d+ \\d+", s)))
PY
```

## 4. Если требуется правка утилиты

- Изменения в Go-коде допустимы только вместе с тестами в той же директории (`<файл>_test.go`).
- Сборка строго в `bin/`:
  ```bash
  go build -o bin/build_markdown ./src/builders/markdown_builder
  ```
- Обязательная проверка:
  ```bash
  go test ./src/...
  ```
- Коммит делать только после подтверждения пользователя.
