# Developer Plans

How to build what the requirement documents describe. Milestone order and acceptance criteria stay in the [Implementation Plan](../implementation-plan.md); these files say which code to write.

| File | Content |
|---|---|
| [Decisions](decisions.md) | Technology choices and why |
| [M0 Foundation](m0-foundation.md) | Storage, graph, CLI, Markdown round trip |
| [M1 PDF slice](m1-pdf-slice.md) | Import, extraction, search, UI |
| [M2 Knowledge](m2-knowledge.md) | Topics, Obsidian notes, history, rollback |
| [M3 to M6](m3-m6-later.md) | Modules and interfaces; detail each before starting it |

Do tasks in order. One task is one pull request.

## Layout

```text
pyproject.toml
src/knowledgebase/
  __main__.py        starts the GUI
  cli.py             `kb` commands
  app.py             composition root: builds and connects services
  config.py          paths and settings
  domain/model.py    enums, dataclasses, edge rules, ID functions
  storage/           db.py, migrations/, graph.py, files.py, search_index.py, maintenance.py
  jobs.py            queue and worker
  ingest/            importer.py, pdf.py
  knowledge/         blocks.py, vault.py, topics.py
  integrations/      opener.py, secrets.py
  ui/                one module per screen or dialog
tests/               mirrors src/; fixtures/ holds generators and sample files
```

Create a module only when its first task needs it.

## Layering

```text
ui, cli  ->  app  ->  jobs, ingest, knowledge  ->  storage  ->  domain
```

- Imports point right only. Enforce with `import-linter`.
- SQL exists only in `storage/`.
- Only `ui/` imports PySide6.
- `integrations/` is used by `ui`, `cli` and `app`, and imports only `domain` and `config`.

## Code rules

- Type hints everywhere; `mypy --strict` passes.
- Data is a frozen `dataclass`; logic is a plain function unless it holds state.
- No interface, base class or plugin system until a second implementation exists.
- One source of truth: enums and edge rules live in `domain/model.py`.
- Keep modules under about 300 lines; split by responsibility.
- Raise specific exceptions. Catch only where the error can be handled or shown.
- Every write is safe to repeat.
- Log IDs and counts, never document text, secrets or full private paths.
- Comments explain why, not what.

## Setup and checks

Keep the virtual environment outside this OneDrive folder.

```powershell
python -m venv $env:LOCALAPPDATA\KnowledgeBase-dev\venv
& $env:LOCALAPPDATA\KnowledgeBase-dev\venv\Scripts\Activate.ps1
pip install -e .[dev]
```

Run before every pull request:

```powershell
ruff format --check .
ruff check .
mypy src
lint-imports
pytest
```

## Done means

- The task's **Done when** list is covered by tests, or by a written manual check for UI and external programs.
- All checks above pass.
- A changed decision is updated in [decisions.md](decisions.md).
