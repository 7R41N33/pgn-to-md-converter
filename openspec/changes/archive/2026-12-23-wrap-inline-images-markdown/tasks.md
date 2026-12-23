## 1. Implementation

- [x] 1.1 Add a shared helper in `src/builders/markdown_builder/build_markdown.go` that formats a base64 PNG as `![](data:image/png;base64,<CODE>)`
- [x] 1.2 Update `replaceFENWithImages` wrap branch to emit `![](data:image/png;base64,...)` and call it with wrapping enabled from the `--inline-images` main flow
- [x] 1.3 Wrap base64 diagrams in chapter-level FEN, inline `@@StartFEN@@` markers, and exam-mode FEN paths using the shared helper
- [x] 1.4 Build binary into `bin/` (`go build -o bin/build_markdown ./src/builders/markdown_builder`)

## 2. Tests

- [x] 2.1 Update `src/builders/markdown_builder/build_markdown_test.go` assertions that expect bare `data:image/png;base64,` to expect wrapped `![](data:image/png;base64,` output
- [x] 2.2 Add/adjust tests covering wrapped output for move-text FEN, inline FEN markers, chapter FEN, and exam mode, asserting no bare URI remains outside `![](...)`
- [x] 2.3 Add regression test confirming non-`--inline-images` output is unchanged
- [x] 2.4 Run `go test ./src/...` and ensure all tests pass

## 3. Documentation

- [x] 3.1 Update `README.md` `--inline-images` description to show `![](data:image/png;base64,...)`
- [x] 3.2 Update `AGENTS.md` `--inline-images` notes to reflect the Markdown image wrapper
