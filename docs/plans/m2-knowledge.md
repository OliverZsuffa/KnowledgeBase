# M2: Obsidian Knowledge Graph

Acceptance criteria: [Implementation Plan, milestone 2](../implementation-plan.md#milestone-2-obsidian-knowledge-graph). Behaviour: [Knowledge Base](../knowledge-base.md).

No AI in this milestone. Statements are quoted excerpts chosen by the user, mention bullets, and the user's own text. Builds on [blocks and vault](m0-foundation.md#06-markdown-round-trip).

## 2.1 Topics and statements

`knowledge/topics.py`:

```python
def create_page(ctx, topic_id) -> Path
def add_excerpt(ctx, topic_id, segment_id, text: str, section: str) -> str   # statement ID
def link(ctx, src_topic, dst_topic, kind: EdgeKind, reason: str) -> None
def merge(ctx, keep_id, remove_id) -> None    # user initiated; same course only
def rename(ctx, topic_id, title) -> None      # old title becomes an alias
```

- Statement props: `text` (the Markdown block), `origin`, `author` (`ai`, `user`, `imported`), `section`, `removed_by_user`.
- `add_excerpt` requires `text` to occur in the segment, ignoring whitespace. It writes `about` and `supports`.
- A candidate becomes `maturity = page` only through `create_page` (later also by synthesis).
- A cross-course `link` is allowed only between topics and never copies content.

## 2.2 Page format

Path: `<vault>\<semester>\<course>\<title>.md`. Sanitise Windows-reserved characters and names, and add a suffix on collision.

```markdown
---
kb_id: 3f2a...
kb_course: 91bc...
---
# B-Trees

## Mentions

- Mentioned in Lecture 2 ([p. 14](knowledgebase://open?segment=...))

^kb-7c1e...

## Explanations

> A B-tree keeps all leaves at the same depth.
> ([Lecture 4, p. 23](knowledgebase://open?segment=...)) ^kb-a904...
```

- One function, `render_statement(body, sources) -> str`, builds a new statement's `text` with its citations.
- All writes are `BlockOp`s through `Vault.apply`.
- Before changing a statement, `sync_file` its page. If `author = user`, leave it and create a new statement under `## Additions`.
- Related topics are Obsidian wikilinks in one block `^kb-links`, rendered from edges. It is not a statement; its `expected` text is the render before the change.
- Never write provenance text outside managed blocks.

## 2.3 Watching and resync

- Locate pages by `kb_id`: `Vault.index()` scans frontmatter; cache path and modification time in memory.
- `watchdog` observes the vault, debounces 2 s per file and queues `sync_file` on the job thread. Ignore the app's own writes by hash.
- Scan changed files at startup; provide `kb sync` and a "Resync" button.
- Never follow links that leave the vault. A duplicate `kb_id` is reported and neither file is written.

## 2.4 History and rollback

In `storage/graph.py`:

```python
def history(entity_id: str | None, limit: int) -> list[ChangeSummary]
def rollback(change_id: str) -> str          # returns the new change ID
```

- Rollback refuses if any touched entity's current revision differs from `after_revision`, and names the newer change.
- It applies `before` rows in reverse `seq` order as a new change, so it can itself be undone.
- Markdown: build `BlockOp`s from the touched statements (`expected` = current text, `text` = old text) and pass them to `Vault.apply`. `sync_file` the pages first, so a user edit counts as a newer change.
- Destructive actions (merge, delete, rollback) ask for confirmation in the UI.

## 2.5 UI

| Module | Content |
|---|---|
| `ui/courses.py` | Add Knowledge tab: topics with maturity; create page; open in Obsidian |
| `ui/search.py` | "Add to topic" on a hit; knowledge results above source matches |
| `ui/topic.py` | Sources, typed links, backlinks, history with Undo |

`integrations/opener.py`: `open_note(path, block_id=None)` via `obsidian://open?vault=…&file=…%23%5Ekb-…`, URL encoded. Verify block navigation manually.

Index statements with `search_index.put`; a `Hit` gains a `kind` to separate knowledge from sources.

## Done when

- Renaming or moving a note in Obsidian keeps its topic.
- `segment -> supports -> statement -> about -> topic` returns version and page.
- An edited block survives refresh, later `add_excerpt` and rollback.
- A deleted block is not re-created.
- Rollback restores graph and Markdown; a conflicting rollback changes nothing.
- `kb check` reports missing mirrors and marker or hash mismatches.
