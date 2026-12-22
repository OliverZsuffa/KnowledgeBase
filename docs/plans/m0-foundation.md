# M0: Executable Foundation

Acceptance criteria: [Implementation Plan, milestone 0](../implementation-plan.md#milestone-0-executable-foundation). Entity meanings: [logical data model](../architecture.md#logical-data-model).

## 0.1 Project skeleton

- `pyproject.toml`: `requires-python = ">=3.12"`, script `kb = knowledgebase.cli:main`.
- Runtime dependencies are added by the task that first imports them. Dev: `pytest`, `ruff`, `mypy`, `import-linter`.
- Configure ruff, mypy strict and the [layer contract](README.md#layering). Ignore build output in `.gitignore`.
- `config.py`: frozen `Paths` and `Settings` dataclasses; `load_settings()` and `save_settings()` using `settings.json` in the data root. Apply the OneDrive guard from [decisions](decisions.md#storage-locations).
- Logging: rotating file handler in `logs\`, 5 files of 1 MB.

**Done when:** all checks run green; a data root under OneDrive is refused.

## 0.2 Domain model

`domain/model.py`:

```python
class NodeKind(StrEnum): SEMESTER, COURSE, SOURCE, VERSION, SEGMENT, EXTRACTION, TOPIC, STATEMENT, EXERCISE, PRESENTATION
class EdgeKind(StrEnum): IN_SEMESTER, IN_COURSE, VERSION_OF, PART_OF, EXTRACTED, MENTIONS, ABOUT, SUPPORTS,
                         PREREQUISITE_OF, RELATED_TO, CONTRADICTS, REFINES, CORRECTS, SUPERSEDES

@dataclass(frozen=True)
class Node: id: str; kind: NodeKind; props: Mapping[str, JsonValue]; course_id: str | None = None

@dataclass(frozen=True)
class Edge: kind: EdgeKind; src: str; dst: str; origin: str; confidence: float | None = None; props: ...

EDGE_RULES: dict[EdgeKind, frozenset[tuple[NodeKind, NodeKind]]]
```

Members are written uppercase here; `StrEnum` with `auto()` stores them lowercase.

| Edge | From -> to |
|---|---|
| `in_semester` | course -> semester |
| `in_course` | source -> course (props: `material_type`, `week`, `date`) |
| `version_of` | version -> source |
| `supersedes` | version -> version |
| `part_of` | segment -> version |
| `extracted` | extraction -> version |
| `mentions` | segment -> topic |
| `about` | statement -> topic |
| `supports` | segment -> statement |
| `corrects` | statement -> statement |
| `prerequisite_of`, `related_to`, `refines` | topic -> topic |
| `contradicts` | topic -> topic, statement -> statement |

ID functions, all returning strings:

| Entity | ID | Why |
|---|---|---|
| Version | `ver-<sha256>` | Same bytes, same node |
| Segment | `uuid5(version_id, locator)`; locator like `page/7` | Retries create no duplicates |
| Edge | `uuid5(kind, src, dst)` | Re-adding is a no-op |
| Everything else | `uuid4().hex` | Independent of titles and paths |

**Done when:** tests show deterministic IDs are stable.

## 0.3 Database and migrations

`storage/db.py`:

- `connect(path) -> Database`: `sqlite3.connect(path, autocommit=True)`; set `foreign_keys=ON`, `journal_mode=WAL`, `synchronous=FULL`, `busy_timeout=5000`. One connection per thread.
- `Database.transaction()`: context manager running `BEGIN IMMEDIATE`, then commit or rollback.
- `migrate(db)`: apply each file with a number above `user_version`, as one script `BEGIN; <file>; PRAGMA user_version=N; COMMIT;`. Refuse a database newer than the code.

`storage/migrations/0001_init.sql`:

```sql
CREATE TABLE node (
    id         TEXT PRIMARY KEY,
    kind       TEXT NOT NULL,
    course_id  TEXT REFERENCES node(id),
    props      TEXT NOT NULL DEFAULT '{}' CHECK (json_valid(props)),
    revision   INTEGER NOT NULL DEFAULT 1,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    CHECK (kind NOT IN ('topic', 'statement', 'exercise') OR course_id IS NOT NULL),
    CHECK (kind <> 'statement' OR
           coalesce(props ->> 'origin', '') IN ('sourced', 'derived', 'user', 'unverified'))
) STRICT;
CREATE INDEX node_kind ON node(kind, course_id);

CREATE TABLE edge (
    id         TEXT PRIMARY KEY,
    kind       TEXT NOT NULL,
    src        TEXT NOT NULL REFERENCES node(id),
    dst        TEXT NOT NULL REFERENCES node(id),
    origin     TEXT NOT NULL,
    confidence REAL CHECK (confidence BETWEEN 0 AND 1),
    props      TEXT NOT NULL DEFAULT '{}' CHECK (json_valid(props)),
    revision   INTEGER NOT NULL DEFAULT 1,
    created_at TEXT NOT NULL,
    UNIQUE (kind, src, dst)
) STRICT;
CREATE INDEX edge_src ON edge(src, kind);
CREATE INDEX edge_dst ON edge(dst, kind);

CREATE TABLE change (
    id     TEXT PRIMARY KEY,
    at     TEXT NOT NULL,
    actor  TEXT NOT NULL,
    reason TEXT NOT NULL
) STRICT;

CREATE TABLE change_item (
    change_id      TEXT NOT NULL REFERENCES change(id),
    seq            INTEGER NOT NULL,
    tbl            TEXT NOT NULL CHECK (tbl IN ('node', 'edge')),
    entity_id      TEXT NOT NULL,
    before         TEXT,     -- NULL: entity was created
    after_revision INTEGER,  -- NULL: entity was deleted
    PRIMARY KEY (change_id, seq)
) STRICT;

CREATE TABLE file_write (
    id        INTEGER PRIMARY KEY,
    change_id TEXT NOT NULL REFERENCES change(id),
    path      TEXT NOT NULL,  -- relative to the vault
    patch     TEXT NOT NULL CHECK (json_valid(patch)),
    done      INTEGER NOT NULL DEFAULT 0
) STRICT;

CREATE TABLE job (
    id         INTEGER PRIMARY KEY,
    kind       TEXT NOT NULL,
    subject_id TEXT NOT NULL REFERENCES node(id) ON DELETE CASCADE,
    state      TEXT NOT NULL DEFAULT 'queued'
               CHECK (state IN ('queued', 'running', 'done', 'failed')),
    attempts   INTEGER NOT NULL DEFAULT 0,
    error      TEXT,
    updated_at TEXT NOT NULL,
    UNIQUE (kind, subject_id)
) STRICT;
```

**Done when:** a new and an already migrated database both open; a failing migration leaves the version unchanged; each `CHECK` and foreign key rejects a bad row.

## 0.4 Graph repository

`storage/graph.py`. Reads are methods; all writes go through `change`, so history cannot be skipped.

```python
class GraphRepository:
    def get(self, node_id: str) -> Node | None
    def find(self, kind: NodeKind, *, course_id: str | None = None, limit: int = 100, **props) -> list[Node]
    def neighbors(self, node_id: str, kind: EdgeKind, direction: Direction, limit: int = 100) -> list[Node]
    def traverse(self, start: str, kinds: Set[EdgeKind], direction: Direction, max_depth: int, limit: int) -> list[tuple[str, int]]

    @contextmanager
    def change(self, reason: str, actor: str) -> Iterator[Change]

class Change:
    id: str
    def put_node(self, node: Node) -> None   # insert or update
    def put_edge(self, edge: Edge) -> None   # checks EDGE_RULES
    def delete(self, entity_id: str) -> None
```

- `change` wraps one transaction; a change with no effective writes leaves no row.
- A `put` identical to the stored row does nothing.
- Each real write stores the previous row in `change_item` and increments `revision`.
- `traverse` uses a recursive CTE with `UNION`, `walk.depth < :max_depth` and `LIMIT`. There is no unbounded variant.

**Done when:** repeated puts create no history; invalid edge endpoints raise; a traversal over a cycle terminates within depth; an exception inside `change` leaves nothing behind.

## 0.5 Fixture and maintenance commands

- `tests/fixtures/graph.py`: seeded generator for 2 semesters, several courses, at least 1,000 segments and 5,000 edges, written through `change`.
- `storage/files.py`: `sha256(path)`, `atomic_write(path, data)` (temporary file, flush, `os.replace`), `store_original(path) -> (sha256, stored_path)`.
- `storage/maintenance.py` with matching `kb` commands:

| Command | Behaviour |
|---|---|
| `kb backup <dir>` | SQLite backup API, zip of the vault, `manifest.json` with hashes |
| `kb restore <dir>` | Verify hashes, restore into an empty data root and vault only, then `check` |
| `kb export <dir>` | `nodes.jsonl`, `edges.jsonl` sorted by ID, `manifest.json` with schema version, counts, hashes |
| `kb check` | Non-zero exit and a list of problems |
| `kb load-fixture` | Refuses a non-empty database |

`check` is a list of small functions `(Context) -> list[Problem]`, so later milestones only append. M0 checks: `integrity_check`, `foreign_key_check`, edge rules, unknown kinds, `sourced` statement without `supports`, statement and topic course mismatch, pending `file_write`.

**Done when:** backup then restore yields byte-identical export files; each check has a failing example; a process killed inside a transaction leaves a clean database (test with a subprocess and `os._exit`).

## 0.6 Markdown round trip

`knowledge/blocks.py`, pure functions, no file access:

```python
@dataclass(frozen=True)
class Block: id: str | None; text: str; start: int; end: int   # text excludes the marker; start, end are lines

@dataclass(frozen=True)
class BlockOp:
    block_id: str
    section: str
    expected: str | None   # None: block is new
    text: str | None       # None: remove the block

def parse(page: str) -> ParsedPage                       # frontmatter and blocks
def patch(page: str, ops: Sequence[BlockOp]) -> PatchResult   # new text and conflicts
```

- A block ends at a blank line, except inside frontmatter, code fences and `$$` math. A heading is its own block.
- A marker is `^kb-<id>` at the end of a paragraph, or alone after a blank line for lists, tables, quotes, callouts, fences and math.
- One statement is exactly one block; `patch` rejects text that would split.
- Untouched lines and line endings stay byte-identical. Text comparison ignores trailing whitespace and CRLF.

`patch` is idempotent and never overwrites a user's edit:

| Block in the page | Action |
|---|---|
| Already equals `text` (or is gone, when `text` is `None`) | Nothing |
| Equals `expected` | Replace or remove |
| Absent and `expected` is `None` | Insert at the end of `section` |
| Anything else | Leave it; report a conflict |

`knowledge/vault.py`:

```python
class Vault:
    def apply(self, change: Change, path: PurePath, ops: Sequence[BlockOp], header: str | None = None) -> None
    def flush(self) -> list[Conflict]
    def sync_file(self, path: PurePath) -> SyncResult
```

- `apply` records a `file_write` in the same transaction as the graph change. `header` creates a new page.
- `flush` runs after commit and at startup: read, `patch`, re-check that the file did not change meanwhile, `atomic_write`, mark done.
- A statement's `text` prop is its block without the marker, so no separate hash is stored.
- Pages without `kb_id` in frontmatter are ignored.

`sync_file` ignores frontmatter and headings, then compares blocks with statements:

| Found | Result |
|---|---|
| Marked, same text | Nothing |
| Marked, changed text | Update statement, `author = user` |
| Unmarked | Statement with `origin = user`, `author = user`, ID `uuid5(topic_id, text)`; delete it when the text disappears. The file is not modified |
| Unknown or duplicated marker | Treat as unmarked and report it |
| Marked statement missing from the page | Set `removed_by_user`; never insert it again |

A missing file is reported by `check`; it is not treated as deleting every block.

**Done when:** property tests show an empty patch is byte-identical and applying a patch twice equals once; each table row has a test; killing the process between commit and `flush` recovers on restart.

## 0.7 Startup, secrets, packaging

- `integrations/secrets.py`: `get`, `set`, `delete` over `keyring`.
- `app.py`: load settings, migrate, `flush`, reset `running` jobs to `queued`.
- `__main__.py`: empty main window; `kb diagnostics <zip>` bundles versions, `check` output and logs.
- PyInstaller spec; call `multiprocessing.freeze_support()` first in both entry points.
- Record baseline timings for fixture load, traversal, backup and startup in `docs/plans/baselines.md`, then set targets.

**Done when:** the packaged build starts on a machine without Python and passes `kb check`.
