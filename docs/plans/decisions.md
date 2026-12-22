# Architecture Decisions

To change a decision, edit its row and state why.

| # | Area | Decision | Reason and consequence |
|---|---|---|---|
| 1 | Language and UI | Python 3.12, PySide6, Windows 10 22H2 and 11 | Extraction libraries are Python, so no second runtime. |
| 2 | Graph store | Property graph in SQLite: `node` and `edge` tables with JSON properties | Mature ACID, constraints, backup, no server. Traversal is a bounded recursive CTE. Graph, jobs, history and search share one transaction. |
| 3 | Graph access | `GraphRepository` class, hand-written SQL, no ORM | Its public methods are the engine boundary; tests target them. |
| 4 | Migrations | Numbered `.sql` files tracked by `PRAGMA user_version` | Forward only; back up before migrating. |
| 5 | Jobs | `job` table and one in-process worker thread | No queue library. Untrusted parsing runs in a child process. |
| 6 | Search | SQLite FTS5, English and German Snowball stems, RapidFuzz typo expansion | Derived data, rebuildable. |
| 7 | Markdown identity | Page: `kb_id` in frontmatter. Block: Obsidian `^kb-<id>` marker | Survives renames and moves. Patch blocks in place; never regenerate a whole page. |
| 8 | External edits | `watchdog` plus an explicit resync, both calling one `sync_file` | One reconciliation path. |
| 9 | Opening sources | PDF: SumatraPDF if configured, else Edge `#page=N`. Audio and video: VLC `--start-time`. Notes: `obsidian://` | Reuses installed tools; no viewer to build. |
| 10 | Links from notes | `knowledgebase://open?segment=<id>` handled by `kb open` | Links never contain file paths, so archiving does not break them. |
| 11 | PDF extraction | PyMuPDF (AGPL-3.0) | Fine for personal or open source use. Replace before any closed source distribution; only `ingest/pdf.py` imports it. |
| 12 | Credentials | `keyring` (Windows Credential Manager) | Nothing secret in settings, database or logs. |
| 13 | Presentations | Validated JSON spec rendered to static Reveal.js with local scripts | Works offline from a folder. Detailed at M6. |
| 14 | Packaging and updates | PyInstaller one-folder build; update by installing a new build | No auto-updater yet. |
| 15 | Archive format | Plain files plus `manifest.json` with SHA-256 | Readable without the app. |

## Storage locations

Default root is `%LOCALAPPDATA%\KnowledgeBase` (override: `KB_DATA_DIR`):

```text
db\kb.sqlite
sources\<first 2 hash chars>\<sha256>.<ext>   read-only originals
derived\<sha256>\                              regenerable extraction output
logs\
```

The vault and backup folders are user chosen and may be in OneDrive. The data root must not: refuse to start if it lies under `%OneDrive%`, `%OneDriveCommercial%` or `%OneDriveConsumer%`.
