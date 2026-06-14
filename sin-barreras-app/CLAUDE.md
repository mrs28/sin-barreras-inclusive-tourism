# CLAUDE.md

Follow **all** conventions defined in [`AGENTS.md`](./AGENTS.md) (at the project root): context,
stack, architecture, secret handling, WCAG 2.2 AA accessibility, and the curated performance subset.

Priority when generating or editing code in this project:
1. **Accessibility** (the 7 design-system rules + semantic HTML/ARIA).
2. **Security** (no API keys in the client; nothing sensitive in `NEXT_PUBLIC_*`).
3. Performance (only the listed subset; the rest is premature optimization for this MVP).

Language: developer-facing text (commits, comments, docs) in **English**; product/UI copy shown to
users stays in **Spanish**.
