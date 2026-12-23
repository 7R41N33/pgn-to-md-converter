## Why

With `--inline-images`, `build_markdown` currently emits raw `data:image/png;base64,...` data URIs. Markdown viewers do not render a bare data URI as an image, so users must post-process the output with `scripts/base64_to_image.gs` (Google Docs script) before diagrams become visible. Wrapping the data URI in standard Markdown image syntax makes the generated Markdown immediately renderable.

## What Changes

- Wrap every base64 diagram produced by `--inline-images` in Markdown image syntax `![](data:image/png;base64,<CODE>)` instead of emitting a bare `data:image/png;base64,<CODE>` string.
- Apply the wrapper consistently to all inline-image paths: FEN embedded in move text (`replaceFENWithImages`), chapter-level FEN, inline FEN markers, and exam-mode FEN output.
- Update existing tests and documentation (README, AGENTS.md) that describe the old bare data URI format.
- No change to FEN rendering, diagram content, or non-`--inline-images` behavior.

## Capabilities

### New Capabilities
- `inline-base64-images`: Rendering of FEN diagrams as Markdown-embedded base64 images when `--inline-images` is enabled, including wrapping the data URI in `![](...)`.

### Modified Capabilities
*(none — no existing specs change)*

## Impact

- **`src/builders/markdown_builder/build_markdown.go`**: Drop or update `wrapInMarkdown` handling in `replaceFENWithImages`; wrap base64 output at all `--inline-images` call sites (moves, chapter FEN, exam mode).
- **`src/builders/markdown_builder/build_markdown_test.go`**: Update assertions expecting bare `data:image/png;base64,...` and add coverage for the wrapped output.
- **`README.md`**, **`AGENTS.md`**: Update `--inline-images` format description to show `![](data:image/png;base64,...)`.
- **`scripts/base64_to_image.gs`**: Kept for backwards compatibility; the regex already matches the data URI inside `![](...)`.
