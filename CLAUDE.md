# CLAUDE.md

- Each project gets its own top-level directory (e.g. `running-effort/`).
- Raw data lives in `data/`, which is gitignored. Never commit it.
- Manage dependencies with `uv add`; run commands with `uv run`.
- Planning docs go in `local-notes/` inside the relevant project directory (e.g. `running-effort/local-notes/`). It is gitignored; never commit it. When asked to start a planning doc, create an `.md` file there; its structure depends on its purpose.
