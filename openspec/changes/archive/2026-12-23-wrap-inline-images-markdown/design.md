## Context

`build_markdown` with `--inline-images` generates diagram PNGs via `fenlib.GenerateDiagramBase64` and currently emits them as bare data URIs (`data:image/png;base64,<CODE>`). Markdown renderers require image syntax to display them, so users had to run a Google Docs Apps Script (`scripts/base64_to_image.gs`) afterwards. The existing `replaceFENWithImages` helper already has a `wrapInMarkdown` parameter producing `![Position](data:image/png;base64,<CODE>)`, but callers pass `false`, and other `--inline-images` paths (chapter FEN, exam mode, inline FEN markers) bypass it.

## Goals / Non-Goals

**Goals:**
- Every diagram emitted under `--inline-images` is valid Markdown image syntax: `![](data:image/png;base64,<CODE>)`.
- Consistent behavior across all paths: move-text FEN, chapter-level FEN, inline `@@StartFEN@@` markers, exam mode.
- Existing non-`--inline-images` output and FEN rendering remain unchanged.

**Non-Goals:**
- Changing diagram appearance, board rendering, or base64 encoding.
- Altering the `--inline-images` flag name or default behavior (still off by default).
- Removing or rewriting `scripts/base64_to_image.gs`.

## Decisions

- **Use empty alt text `![](...)`.** Matches the requested format and keeps the Markdown compact; the position is already obvious from surrounding chapter context.
- **Centralize wrapping in one helper.** Introduce a small helper such as `formatInlineImage(b64 string) string` (or route all paths through `replaceFENWithImages` with wrapping enabled) to produce `![](data:image/png;base64,<b64>)`. This avoids format drift between the move-text, chapter FEN, and exam-mode code paths.
  - Alternative considered: keep `replaceFENWithImages(text, true)` with `![Position](...)`. Rejected because the requested output uses empty alt text.
- **Keep `replaceFENWithImages` signature stable** to avoid breaking exported-function callers/tests; update the `wrapInMarkdown` branch to emit `![](data:image/png;base64,...)` and have the main flow call it with `true`. For exam-mode and inline-FEN paths that construct the data URI directly, use the shared helper.
- **Keep the Google script untouched.** Its regex `data:image/[^;]+;base64,[A-Za-z0-9+/=]+` still matches the URI inside `![](...)`, so legacy workflows continue to work.

## Risks / Trade-offs

- **Large Markdown lines** → inherent to inline base64 images; wrapping in `![](...)` adds negligible size and does not change the trade-off.
- **Tests asserting bare data URIs** → update assertions in `build_markdown_test.go` to expect `![](data:image/png;base64,` and verify no bare URI remains outside the wrapper.
- **`replaceFENWithImages` called directly in tests with `wrapInMarkdown=false`** → keep that branch returning the bare URI for backward compatibility, while production `--inline-images` paths always wrap.
