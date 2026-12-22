# M1: PDF-to-Graph Vertical Slice

Acceptance criteria: [Implementation Plan, milestone 1](../implementation-plan.md#milestone-1-pdf-to-graph-vertical-slice). Screens: [Application Interface](../orchestration-app.md).

## 1.1 Courses

- `ingest/importer.py`: `create_course(semester_name, course_name) -> Node`. Reuses a semester with the same name.

## 1.2 Import

```python
@dataclass(frozen=True)
class ImportRequest: path: Path; course_id: str; material_type: MaterialType; week: int | None; date: date | None

def import_file(ctx, request) -> ImportResult      # ImportResult(source_id, version_id, duplicate)
def suggest_material_type(filename: str) -> MaterialType | None   # ordered regex table
```

`MaterialType`: lecture slides, recording, homework, tutorial, personal solution, other.

Steps:

1. Reject anything that is not a PDF by content (`%PDF-` header) or exceeds `max_file_mb` (default 500).
2. Hash. If `ver-<hash>` exists, add only the missing `in_course` edge and import record.
3. Otherwise `store_original` and mark it read-only.
4. In one `change`: source (`title`, `supplied_by = university`), version (`sha256`, `ext`, `size`, `imports`), `version_of`, `in_course`.
5. Enqueue `extract_pdf`.

`imports` is a list of `{filename, course_id, at}`, unique by filename and course. Never store the original folder path. A stored file without a node is reused on retry.

**Done when:** importing twice changes nothing; the same file in a second course adds one edge and no extraction.

## 1.3 Job runner

`jobs.py`:

```python
Handler = Callable[[Context, str], None]    # (context, subject_id)

class JobRunner:
    def __init__(self, ctx, handlers: Mapping[str, Handler])
    def enqueue(self, kind: str, subject_id: str) -> None   # upsert to queued
    def retry(self, job_id: int) -> None
    def run_next(self) -> bool
    def start(self) -> None
    def stop(self) -> None
```

- One stage is one job; a handler enqueues the next stage. Retry therefore repeats only the failed stage.
- Stages: `extract_pdf` -> `link_topics` -> `index_version`.
- Finishing a job updates it only if still `running`, so a re-queue during execution is not lost.
- Exceptions set `failed` with a short message without document text.
- Handlers are idempotent; a `running` job is re-queued at startup.
- `run_next` makes tests synchronous; `start` loops it in a thread with its own connection.

**Done when:** a handler that fails once succeeds on retry without rerunning earlier stages.

## 1.4 PDF extraction

`ingest/pdf.py` (the only PyMuPDF import):

```python
@dataclass(frozen=True)
class Page: number: int; text: str; title: str | None; blocks: list[TextBlock]; needs_ocr: bool; error: str | None

def extract(path: Path, max_pages: int) -> list[Page]                  # pure, runs in a child process
def extract_isolated(path, max_pages, timeout_s) -> list[Page]         # spawn pool of 1; terminate on timeout
def handle_extract(ctx, version_id) -> None
```

- Reject encrypted files and more than `max_pages` (default 3,000). Default timeout 600 s.
- Per page: `page.get_text("blocks", sort=True)`; check multi-column fixtures for reading order.
- A failing page records `error` and extraction continues. A page with images and no text sets `needs_ocr`.
- `title` is the largest-font line in the top third.
- Layout blocks go to `derived\<sha256>\page-0001.json`, not the graph.

The handler writes, in one `change`:

- an `extraction` node (`method`, library version, `status`: complete or partial, problem pages) and `extracted` edge;
- a `segment` per page (`locator`, `page`, `title`, `text`, flags) with `part_of`;

then enqueues `link_topics`.

`knowledge/topics.py: handle_link_topics(ctx, version_id)` creates candidates for every course of the source: normalise the page title (trim, drop `(cont.)` and `(2/3)`, case-fold for matching); skip generic titles such as agenda, outline, summary, questions. Reuse a topic whose title or alias matches, else create one with `maturity = candidate` and ID `uuid5(course_id, normalised title)`. Never overwrite an existing topic. Add `mentions`, then enqueue `index_version`. Importing a known file into a new course enqueues `link_topics` again.

**Done when:** fixtures for digital, German, multi-column, encrypted, image-only and corrupt-page PDFs give the expected status; re-running creates no changes.

## 1.5 Search

Add dependencies `snowballstemmer`, `rapidfuzz`. Migration `0002_search.sql`:

```sql
CREATE TABLE search_doc (
    rowid     INTEGER PRIMARY KEY,
    entity_id TEXT NOT NULL UNIQUE REFERENCES node(id) ON DELETE CASCADE
) STRICT;

CREATE VIRTUAL TABLE search_fts USING fts5(
    title, body, stem_en, stem_de, tokenize = 'unicode61 remove_diacritics 2'
);
CREATE VIRTUAL TABLE search_vocab USING fts5vocab(search_fts, 'row');
CREATE TRIGGER search_doc_delete AFTER DELETE ON search_doc BEGIN
    DELETE FROM search_fts WHERE rowid = old.rowid;
END;

CREATE VIEW entity_course AS
    SELECT id AS entity_id, course_id FROM node WHERE course_id IS NOT NULL
    UNION ALL
    SELECT p.src, c.dst
    FROM edge p
    JOIN edge v ON v.kind = 'version_of' AND v.src = p.dst
    JOIN edge c ON c.kind = 'in_course' AND c.src = v.dst
    WHERE p.kind = 'part_of';
```

`storage/search_index.py`:

```python
def put(db, entity_id: str, title: str, body: str) -> None   # replace
def rebuild(db) -> None                                      # also `kb rebuild-index`
def search(db, query: str, course_id: str | None, types: Set[MaterialType], limit=50) -> list[Hit]

@dataclass(frozen=True)
class Hit: entity_id: str; source_id: str; version_id: str; page: int; title: str; excerpt: str; material_type: MaterialType
```

- Never pass raw input to `MATCH`: tokenise with `\w+` and quote every token; allow a prefix on the last one.
- A token matches itself or its English or German stem. A token absent from `search_vocab` expands to at most 3 RapidFuzz matches (score 80 or higher).
- Rank `bm25(search_fts, 8, 4, 1, 1)`, newest first on ties.
- `course_id=None` means all courses and is only used when the user chooses it.
- `index_version` calls `put` for each segment, with the source title.

**Done when:** tests cover plural, German umlaut, one typo, quotes and operators in input, course isolation and type filter; rebuilding gives identical results.

## 1.6 Opening sources

`integrations/opener.py`:

```python
def pdf_command(path: Path, page: int, settings: Settings) -> list[str]
def open_segment(ctx, segment_id: str) -> None
```

- Order: SumatraPDF `-page N`, Edge with `path.as_uri() + f"#page={N}"`, `os.startfile` with a message naming the page.
- Start processes with an argument list, never `shell=True`.
- `kb open knowledgebase://open?segment=<id>`: accept only that shape and a UUID ID. Register the protocol under `HKCU` from Settings.
- A missing file shows where the source should be.

**Done when:** command building is unit tested; a manual check opens page 7 in Edge and SumatraPDF.

## 1.7 User interface

Add PySide6. Views call services from `app.py` and hold no business logic.

| Module | Content |
|---|---|
| `ui/main_window.py` | Sidebar (Home, Courses, Processing, Settings), `Ctrl+K` search, `Ctrl+O` import, file drop |
| `ui/home.py` | Search box, drop area, courses, last 10 opened (kept in settings) |
| `ui/import_dialog.py` | One form: files, course, type (suggested), week, date; shared values for a batch |
| `ui/courses.py` | Course list, materials grouped by week and type, open on double click |
| `ui/search.py` | Scope selector (current course by default), type filter, hits with excerpt and page |
| `ui/processing.py` | Current stage per file: queued, running, failed, partial; error detail and Retry |
| `ui/inspect.py` | Read-only view of a node's properties and neighbours |
| `ui/settings.py` | Folders, PDF viewer, protocol registration |

- Never block the UI thread: run imports on `QThreadPool`; refresh job state with a 500 ms `QTimer`.
- Show document text as plain text only.

**Done when:** one `pytest-qt` test imports a fixture, processes it, searches and opens the hit (opener faked); the window stays responsive while a large PDF is processed.
