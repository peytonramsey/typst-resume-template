# template.typ

A single-file resume template written in [Typst](https://typst.app), no LaTeX or build pipeline required.

## What it does

- Sets page size, margins, and text defaults once at the top (`#set page`, `#set text`, `#set par`, `#set list`) instead of via package configuration.
- Defines two small functions:
  - `rule()` — a full-width horizontal line.
  - `section(title)` — a bold section heading with consistent spacing and a rule underneath. Called once per section (`SKILLS`, `EXPERIENCE`, `PROJECTS`, `EDUCATION`) instead of repeating the same spacing/rule markup by hand.
- Uses `#h(1fr)` to right-align dates against job titles and headings on the same line, without tables or manual tab stops.
- Everything else is plain Typst markup (`*bold*`, `_italic_`, `-` lists, `#link(...)`) mixed directly with function calls — no separate templating layer.

## Why Typst

- **No preamble.** A comparable pandoc/LaTeX résumé needs 100+ lines of package boilerplate before any content starts. This file has ~20 lines of setup, all of it resume-relevant.
- **Real functions, not copy-paste.** `section()` is defined once and reused; LaTeX equivalents typically repeat `\vspace{}` + `\rule{}` at every section.
- **Fast, single-binary compiler.** `typst compile template.typ resume.pdf` — no TeX distribution, no multi-pass compilation.
- **Readable source.** Layout logic (spacing, alignment, rules) and content live in the same file with no mode-switching, so the diff between two résumé versions is just the content that changed.

## Usage

Replace the placeholder name, contact info, skills, and entries with your own, then compile:

```
typst compile template.typ resume.pdf
```