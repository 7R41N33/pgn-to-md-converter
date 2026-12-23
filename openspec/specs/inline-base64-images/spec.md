# inline-base64-images Specification

## Purpose
TBD - created by archiving change wrap-inline-images-markdown. Update Purpose after archive.
## Requirements
### Requirement: Inline images are wrapped in Markdown image syntax
When `--inline-images` is enabled, the system SHALL emit every generated base64 diagram as a Markdown image using the format `![](data:image/png;base64,<CODE>)`, where `<CODE>` is the base64-encoded PNG data.

#### Scenario: FEN in move text
- **WHEN** a chapter contains a FEN string in move text or as a chapter-level FEN and `--inline-images` is set
- **THEN** the output contains `![](data:image/png;base64,<CODE>)` in place of the FEN
- **THEN** no bare `data:image/png;base64,<CODE>` URI appears outside `![](...)`

#### Scenario: Inline FEN markers
- **WHEN** a chapter contains an inline `@@StartFEN@@...@@EndFEN@@` marker with a non-starting FEN and `--inline-images` is set
- **THEN** the emitted diagram is wrapped as `![](data:image/png;base64,<CODE>)`

#### Scenario: Exam mode FEN
- **WHEN** `--exam` and `--inline-images` are both set and a chapter has a non-starting FEN
- **THEN** the chapter outputs only the wrapped image `![](data:image/png;base64,<CODE>)` without a `**FEN:**` prefix

#### Scenario: Inline images disabled
- **WHEN** `--inline-images` is not set
- **THEN** no base64 data URI or Markdown image is emitted and FEN strings use the existing `**FEN:** \`...\`` formatting (or bare FEN in exam mode without the prefix)

