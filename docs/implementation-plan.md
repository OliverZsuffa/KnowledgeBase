# Implementation Plan

## Product objective

Deliver a local-first Windows application that turns course materials into a traceable knowledge graph, a searchable source catalogue and editable Obsidian notes. Markdown and browser presentations remain portable interfaces, not replacements for the structured graph.

The plan is deliberately milestone based. A milestone is complete only when its acceptance criteria and release gates pass.

## Architecture decisions required for milestone 0

These are recorded in [Architecture Decisions](plans/decisions.md), and the code to write is described in the [Developer Plans](plans/README.md). The decisions cover:

- The desktop application framework and supported Windows versions.
- An embedded property graph database with transactional writes and no user-managed server.
- The graph schema, query-language access layer, constraints and schema migrations.
- The durable job and retry mechanism.
- The derived full-text index.
- Obsidian file integration, stable block markers and external-edit detection.
- Opening PDF, audio and other sources at a precise location.
- Presentation content format and renderer.
- Packaging, updates, diagnostics and secure credential storage.

Validation of the graph store must use a representative fixture rather than a synthetic trivial example. It must demonstrate:

1. Import of at least 1,000 source segments and 5,000 relationships.
2. Multi-hop provenance and dependency traversal with bounded queries.
3. Transaction rollback and recovery after a simulated process interruption.
4. Consistent backup and restore into an empty store.
5. Stable engine-independent export and subsequent validation.
6. Windows packaging without a separately managed graph server.
7. Integrity checks for constraints, duplicate stable IDs and dangling relationships.

## Data authority and synchronization

| Data | Authority |
|---|---|
| Stable entities, statements, relationships and provenance | Property graph |
| Original sources and immutable versions | Immutable files plus graph metadata |
| Human-authored topic prose | Obsidian Markdown blocks with stable IDs |
| AI-maintained narrative | Graph statements projected to protected Markdown sections |
| Full-text search | Derived local index |
| Jobs, local caches and temporary extraction data | Derived or operational stores |
| Archive copies | Hash-verified files plus graph catalogue state |

Graph and Markdown writes use a durable mutation journal:

1. Validate the requested change and ownership.
2. Persist the intended mutation.
3. Commit the graph transaction.
4. Update or create the Markdown projection.
5. Verify hashes and stable IDs.
6. Mark the mutation complete.

External Markdown changes are preserved before reconciliation. Unknown or unmatchable text becomes a user-authored block and is never silently deleted. Interrupted writes are resumed or rolled back on restart. Graph and Markdown cannot be considered healthy merely because both files exist; an integrity check must validate their relationship.

## Delivery milestones

### Milestone 0: executable foundation

- Implement the selected graph repository behind a storage interface.
- Add schema version 1, constraints, migrations and a graph fixture importer.
- Add application startup, diagnostics, configuration and local credential-storage stubs.
- Add automated backup, export, restore and integrity commands.
- Prove Markdown round-trip synchronisation with user-edited content.

**Acceptance criteria:** the representative fixture passes graph integrity checks; backup and restore preserve stable IDs and typed edges; a user edit survives reconciliation and an unexpected restart; no component requires a separately managed server.

### Milestone 1: PDF-to-graph vertical slice

- Import a digital PDF and record course, material type and immutable version.
- Detect exact duplicates and create no duplicate graph entities.
- Extract page-level text with location metadata.
- Create source, source-version, segment, topic-candidate and extraction nodes and edges.
- Open the original PDF at the selected page where supported.
- Index extracted text and return course-scoped search results.
- Display job progress, explicit partial failure and stage-level retry.

**Acceptance criteria:** importing the same unchanged file twice creates one source version and is idempotent; every search result resolves to a source version and exact page; a simulated extraction failure can be retried without re-importing successful stages; the application starts and remains responsive with jobs running.

### Milestone 2: Obsidian knowledge graph

- Create stable topic nodes and typed topic relationships.
- Generate Obsidian pages from graph statements with stable IDs and provenance.
- Link statements to exact source segments.
- Import safe manual edits without overwriting AI-maintained or user-owned boundaries.
- Add a concise change history and rollback for graph and Markdown mutations.
- Add course-scoped and explicitly requested cross-course graph navigation.

**Acceptance criteria:** renaming or moving a note does not break graph identity; a source-to-statement-to-topic traversal returns precise provenance; manual edits survive graph refresh and regeneration; rollback restores the previous graph state and corresponding Markdown.

### Milestone 3: reliability and archive readiness

- Add resumable stage jobs with durable attempt history and dead-letter states.
- Add source-version comparison and selective reprocessing.
- Add graph consistency, index rebuild, repair and recovery tooling.
- Add verified archive manifests, disconnected-source states and individual restoration.
- Add scheduled and on-demand backups with restore verification.
- Add performance and disk-usage measurements.

**Acceptance criteria:** killing the application at each documented pipeline stage is recoverable; an interrupted archive never removes the only copy; restoring a source preserves stable identity; rebuilding the derived search index does not change knowledge.

### Milestone 4: richer extraction

- Add scanned PDF detection and selective OCR.
- Benchmark English and German OCR and document the measured quality.
- Add PPTX extraction and slide rendering.
- Add manual extraction corrections as authoritative graph records.
- Add MP3 transcription and timestamp navigation.
- Add video audio extraction after the audio pipeline is reliable.

### Milestone 5: synthesis and AI workflows

- Add selective cloud-assisted topic matching and bounded synthesis.
- Store generated statements, model and prompt versions, supporting source segments and review exceptions in the graph.
- Add incremental dependency traversal so only affected topics and outputs are regenerated.
- Add external research through the normal source pipeline.
- Add explicit contradiction and correction workflows.

### Milestone 6: learning outputs

- Add reusable interactive presentation components and reproducible specifications.
- Update only graph-dependent presentation sections after relevant changes.
- Add user-initiated exercises and separate solutions.
- Add independently shareable presentation packages.

## Non-functional acceptance targets

Concrete targets are set during milestone 0 after baseline measurements. The initial plan requires:

- Interactive navigation to remain responsive while background jobs run.
- Bounded graph traversals for every user-facing query.
- Search results to resolve to durable IDs, not guessed file paths.
- Startup to detect an incomplete mutation and an inconsistent graph or index.
- A repository-level integrity check to complete before archival cleanup is allowed.
- No destructive archive operation after an unverified copy or failed hash check.
- No sensitive file content in routine logs or diagnostics.
- Exported presentations and backups intended for sharing to contain no credentials or private local paths.

## Testing strategy

### Automated tests

- Unit tests for graph mappings, stable ID generation, source identity, page identity and Markdown block parsing.
- Graph repository contract tests so the engine can be replaced without changing domain logic.
- Schema migration tests from every supported schema version.
- Property-based tests for import, retries and version comparison where practical.
- Transaction and crash-recovery tests with process interruption at mutation boundaries.
- Golden fixtures for graph export, provenance paths and generated Markdown.

### Integration tests

- Real digital, scanned, mixed-language and visually complex PDFs.
- Updated documents with inserted, deleted, moved and repeated pages.
- Obsidian edits, note moves and duplicate-heading scenarios.
- Archive copy interruption, hash mismatch, disconnection and restoration.
- Search-index deletion and reconstruction.
- Provider timeout, rate limit, hard budget and disabled paid-fallback cases.

### Performance and quality tests

- Store a representative semester corpus and record import time, graph query latency, search latency, disk use and peak memory.
- Benchmark OCR and transcription before enabling them as default paths.
- Measure false source-version matches and topic-link accuracy using a labelled fixture set.
- Use measurements to decide limits and product defaults rather than hard-coding arbitrary estimates.

## Security, privacy and safety

- Treat imported documents as untrusted input: bound archive expansion, memory, dimensions, timeouts and parser resource use.
- Do not execute macros, scripts or active content from imported material.
- Store API credentials only through approved operating-system credential storage.
- Classify every AI request as local, permitted cloud processing or blocked by policy, and show the decision in job details.
- Redact API keys, access tokens and private paths from logs, crash reports and exports.
- Apply a least-privilege filesystem model and request no broader folder access than configured.
- Make external links explicit and prevent untrusted documents from causing silent network requests.
- Validate exported ZIP and archive manifests against path traversal and duplicate entries.
- Document retention periods for logs, failed attempts, temporary extraction output and diagnostic bundles.
- Require explicit user confirmation for permanent cleanup, destructive graph mutation and changes that would overwrite protected Markdown.

## Backup and recovery gates

A release may perform semester cleanup only when it can:

1. Create a quiesced graph backup and portable graph export.
2. Verify backup and export integrity.
3. Restore each into an empty environment.
4. Run graph, provenance and Markdown reconciliation checks after restore.
5. Produce a source archive manifest with paths, sizes, hashes and versions.
6. Repeatedly verify destination files by hash.
7. Restore one source without duplicating its stable identity.

## Out of scope for the early milestones

- A separate graph server or multi-device collaboration.
- Conversational tutoring or adaptive learning.
- Automatic exercise generation on import.
- Cloud-hosted search or synchronisation of live databases.
- A planner interface, calendar, daily agenda or productivity dashboard.
- A graph visualisation that competes with the main import, search and course workflows.

## Documentation and implementation sequence

Requirements documents describe intended behavior. The implementation plan controls delivery order. Technical decisions that affect data durability must be recorded as short architecture decision records before the feature is implemented, especially graph engine selection, Markdown identity, search-index technology and archive format.
