# M3 to M6: Modules and Interfaces

Acceptance criteria are in the [Implementation Plan](../implementation-plan.md). Before starting a milestone, expand its section into a file with the same task format as M0 to M2.

## M3: Reliability and archive

| Module | Build |
|---|---|
| `jobs.py` | `job_attempt` table, backoff, stop after 3 attempts (failed = dead letter) |
| `ingest/versions.py` | `find_predecessor(ctx, file) -> Match \| None` from name, course, title, metadata, page count, text overlap. User can correct it |
| `ingest/diff.py` | `align(old, new) -> list[PageChange]`: `difflib.SequenceMatcher` over text hashes, then a render hash for visual changes; detects moved pages |
| `storage/archive.py` | `plan`, `copy` (resumable), `verify`, `cleanup`, `restore` |
| `storage/maintenance.py` | Index rebuild, repair, daily backup with restore test, size and timing metrics |
| `ui/` | Version differences, semester finalisation, optional folder watch and autostart |

Rules:

- A new version adds `supersedes`; old segments stay. Unchanged pages reuse extraction and topic links. Search shows current versions by default.
- Version state: `active`, `archived` (with location) or `missing`; connectivity is checked, not stored. One function `resolve(version) -> Path | Unavailable` serves every opener.
- `cleanup` takes only a verified manifest, re-hashes the destination, asks for confirmation and runs only after `kb check` passes.
- Reject manifest entries with absolute paths, `..` or duplicates.
- Test by killing the process at every pipeline and archive stage.

## M4: Richer extraction

| Module | Build |
|---|---|
| `ingest/ocr.py` | OCR only `needs_ocr` pages: `ocr(image) -> OcrResult(text, confidence)`. Benchmark Tesseract (via PyMuPDF) and PaddleOCR on English and German, then keep one |
| `ingest/pptx.py` | `python-pptx` for text and positions; LibreOffice headless to PDF for slide images |
| `ingest/transcribe.py` | `faster-whisper` for MP3 and video (it decodes the audio itself) |
| `ui/correction.py` | Page image beside editable text |

- All extractors produce segments with a `locator` (`page/3`, `slide/3`, `time/754`), so indexing and topics need no changes.
- Corrections are stored in `corrected_text`; readers use one `effective_text(segment)`. Re-extraction never overwrites it.
- Handwriting waits for M5 vision models; until then store and show the page.

## M5: Synthesis and AI

| Module | Build |
|---|---|
| `ai/providers.py` | `Provider.complete(Request) -> Response` with JSON schema output. One OpenAI-compatible adapter (OpenAI, OpenRouter, Gemini) and one Anthropic adapter, over `httpx` |
| `ai/catalogue.json` | Models, capabilities, prices, date checked |
| `ai/router.py` | Cheapest model meeting the task's needs and user overrides |
| `ai/budget.py` | `usage` table per profile; reserve estimate before sending, reconcile after |
| `ai/tasks/` | One module per task: versioned prompt, output schema, `validate`, `apply` |
| `ingest/research.py` | User-initiated search and download into the normal import |

Rules:

- Order of one call: policy, cache, budget, send, validate, apply. No other path reaches a provider.
- Cache key: hash of task, prompt version, schema and inputs. The model is recorded, not part of the key.
- Documents are untrusted: models get no tools and return only proposed statement operations.
- `validate` rejects citations of segments that were not sent, and strips HTML and links.
- `apply` uses the M2 topic services, so protection, history and rollback come for free.
- Conflicts add `contradicts`. Add `corrects` automatically only when the model quotes explicit corrective wording that exists verbatim in the segment.
- Paid fallback is a setting per task, off by default.
- Batch by course and topic with a `not_before` job column set from an optional next study date.
- Synthesis adds only new information; repeated content gains a `supports` edge instead of new text.
- Expected material and its weekly states ([Scheduling and Processing](../scheduling-and-processing.md)) are optional course settings; nothing may depend on them.
- Downloads: HTTPS, size limit, no private network addresses, no paywall bypass.
- Choose the web search provider when this milestone starts.

## M6: Learning outputs

| Module | Build |
|---|---|
| `outputs/spec.py` | Versioned presentation schema; each section lists the statement IDs it uses |
| `outputs/render.py` | `render(spec, out_dir)`: static Reveal.js bundle |
| `outputs/components/` | B-tree, graph algorithm and SQL components driven by spec data |
| `outputs/export.py` | ZIP without private paths, custom links or notes |
| `outputs/exercises.py` | On request only: separate `Exercises.md` and `Solutions.md` |

Rules:

- Exports must open from `file://`: classic scripts, spec and binary assets inline, no CDN, no `fetch`.
- Escape all spec text; specs cannot supply HTML or script.
- A changed statement marks only sections listing it for regeneration.
- Exercise files reuse `blocks.py`, so user edits are protected the same way.
- Test components in a browser with `pytest-playwright`.
