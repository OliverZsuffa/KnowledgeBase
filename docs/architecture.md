# System Architecture

## Overview

KnowledgeBase is a local first application that connects existing tools and turns university materials into a structured, searchable learning system.

It consists of five cooperating parts:

1. **Desktop application:** manages courses, imports, processing jobs, storage and configuration.
2. **Processing backend:** extracts content, identifies relevant topics and coordinates AI tasks.
3. **Knowledge base:** stores structured knowledge, entities, statements, provenance and relationships in a local property graph, with an Obsidian-compatible Markdown projection for reading and authoring.
4. **Learning interfaces:** existing applications for source files and Obsidian, plus a browser for interactive presentations.
5. **Content enrichment:** external research, supplementary sources, interactive learning components and generated practice exercises.

The application should connect and organise existing tools rather than recreate their core functionality. The exact integration methods remain an implementation decision.

## Application and backend structure

The initial implementation should run as one desktop application. The user should not need to install, configure or operate a separate local server.

Internally, the processing backend must remain separate from the desktop interface through clear module boundaries and APIs. Importing, extraction, transcription, research, AI orchestration, indexing, review and presentation generation should not depend on the desktop UI. This keeps the backend testable and allows the interface to be replaced or a separate worker service to be introduced later.

Initially, processing jobs can run while the application is open. If jobs must continue after the interface closes, a later implementation can add a background worker or Windows service without redesigning the processing pipeline.

## Data flow

```text
University material or requested external research
      |
      v
Source registration and active storage
      |
      v
Local extraction and metadata
      |
      v
Topic matching, retrieval and provenance
      |
      v
Automatic topic matching and knowledge maintenance
      |
      v
Change history, validation and exception handling
      |
      v
Graph updates and Markdown projection
      |
      v
Obsidian, existing source applications and browser slides
      |
      v
Semester finalisation and verified archival
```

The orchestration application coordinates this flow. Individual stages should be replaceable without redesigning the entire system.

## Local first approach

Routine tasks should run locally where practical:

- File monitoring and hashing
- PDF, PowerPoint and document extraction
- Audio transcription where performance and accuracy are sufficient
- Metadata management and search
- Presentation rendering

Cloud AI should be reserved for tasks that benefit from language model reasoning, such as consolidating explanations, researching supplementary material and generating exercises or interactive component specifications.

## Storage principles

Storage is organised around the lifecycle of a semester, with a deliberate separation between permanent knowledge and the large source material from which it was derived.

- **Active semester data:** original files, recordings, full transcripts, extraction outputs and temporary processing data are stored locally for fast access while the semester is active.
- **Permanent knowledge library:** compact, useful results remain on the laptop, including interactive presentations and their required assets, Obsidian topic pages, exercises, essential diagrams, source metadata, stable source identifiers and precise provenance.
- **Semester archives:** large original files and bulky derived data are moved to an external drive, OneDrive or another configured archive location after semester finalisation and verification.
- **Disposable processing data:** caches, temporary files and reproducible intermediate outputs may be deleted when no longer needed.

The permanent knowledge library must remain usable without any semester archive connected. Presentations must contain the explanations, diagrams, exercises and interactive assets needed to work independently. Source links are supplementary. If an original source is archived offline, the application should explain that it must be restored or the archive connected to open it.

An embedded property graph database is the authoritative store for structured knowledge and its relationships. It runs in-process as part of the desktop application: the user must not install or operate a separate graph server. It stores stable topic identifiers, courses, source records and versions, source segments, knowledge statements, exercises, presentations, provenance, processing dependencies and change lineage.

Markdown files are the human-facing projection of topic prose and remain editable in Obsidian. Generated and imported statements are mirrored into the graph with stable block identifiers so a statement can be traced independently of headings or filenames. User edits are ingested back into the graph without discarding manual ownership. The application must provide a recovery path to rebuild graph relationships from durable Markdown markers and an export to portable graph interchange data.

The graph and Markdown must not be treated as independently editable truth without reconciliation. A file watcher and an explicit resynchronisation command detect external changes. All writes use a durable mutation journal: persist the intended graph transaction, apply it, update the Markdown projection, and mark the mutation complete. On restart, incomplete mutations are validated and resumed or rolled back rather than silently duplicated.

An optional local full-text index accelerates keyword search. It is derived data and is rebuildable from the graph, extracted source text and Markdown projections. A separate relational store may hold implementation concerns such as queued jobs and cost aggregates only if the selected graph engine cannot handle them cleanly. Durable source and knowledge relationships must not be split into an unrelated relational model.

Course content remains independent: cross-course relationships connect topic nodes but do not merge their content or make one course dependent on another. Ordinary search starts in the currently selected course and can be explicitly expanded to related courses. All search is local in the initial implementation and does not require an AI model. Live databases and writable indexes must remain on local storage, not inside a synchronised OneDrive folder. Original sources and bulky data remain outside the graph.

Every source receives a stable identifier. References must resolve through the source catalogue rather than depending on hard coded absolute file paths. Moving a source into an archive must not break its references in notes or presentations.

Archiving must be non destructive until the destination copy has been verified. The system should create a manifest, verify file integrity using hashes and only then remove the local copies selected for archival. It must support restoring an individual source as well as an entire semester.

See [Storage and Archiving](storage-and-archiving.md) for the lifecycle and detailed requirements.

## Shareability and independent presentation access

Shareability is a product requirement. A person receiving a presentation should be able to open and use it without installing KnowledgeBase or having access to the user's local database, Obsidian vault, original files or processing backend.

The application should be able to export a presentation as a portable browser based package. The package should include the presentation, all required scripts, styles, images, fonts and interactive component assets. It should run in a standard modern browser, ideally offline after download, and should not require a connection to the KnowledgeBase application or its backend.

A presentation may be shared as a folder or ZIP archive, or published through ordinary static web hosting. The recipient should not need a special account or application. Sharing one presentation must not require sharing the entire knowledge library.

The export process must identify dependencies that cannot be bundled, such as external video links or original lecture files. It should preserve useful online references, but must not expose private local paths or assume the recipient can access files on the author's computer. Where an original source cannot be shared, the presentation should still teach the topic independently and make the limitation clear.

The export should preserve interactive behaviour, responsive layout, accessibility and source citations. It should not include API keys, private credentials, internal database contents or unrelated personal material. The desktop application remains the authoring and management environment, while the exported presentation is an independent deliverable.

See [Interactive Presentations](presentations.md) for export and portability requirements.

## Reliability

Processing should be resumable. Each stage records its status and errors so a failed job does not require restarting the entire pipeline. Reprocessing should be safe and should not create duplicate sources or notes.

Archive operations must also be resumable and safe to retry. An interrupted or failed copy must never cause the only remaining copy of a source to be deleted.

## Technology decisions

The desktop framework, graph store, job mechanism, search index, Obsidian synchronisation and presentation format are recorded in [Architecture Decisions](plans/decisions.md). The graph store is a property graph held in SQLite node and edge tables. Any replacement must be embeddable on Windows without a user-managed service, support ACID transactions, bounded graph queries, schema constraints or equivalent integrity checks, consistent backups, and an export format independent of the engine.

The graph store is intentionally separate from the logical model. The implementation must access it through a repository interface so engine-specific query syntax does not spread through application and pipeline modules. Migration and integrity tooling are required from the first schema version.


## Continuous, incremental knowledge updates

The knowledge base is maintained continuously and autonomously as material arrives. The system should record useful information from each processed source rather than waiting for all lectures or documents about a topic to be collected. Routine additions, clarifications, source links, topic relationships and updates to AI maintained content happen automatically, without per change approval.

A passing mention of a concept is recorded in its original context and associated with a lightweight topic record. A full standalone topic page is created when enough substantive material is available, such as a dedicated lecture, several meaningful explanations or an explicit user request. When that page is created, earlier mentions are linked to it.

Later lectures, tutorials, exercises and personal solutions are matched to existing topics. Relevant new details are added to the existing pages automatically, avoiding duplicate pages and repeated explanations. Every addition retains its precise source provenance.

The system maintains a change history and supports rollback. User authored passages are protected from automatic overwriting. Safe parts of a task should continue even if another part is uncertain. Only exceptional high impact cases, such as destructive changes, ambiguous topic merges or changes that would overwrite user authored content, should interrupt automation. Minor ambiguities and ordinary source disagreements should be recorded with uncertainty rather than sent to the user for approval.


## Logical data model

The application should use a small set of stable, linked property graph entities. The graph is authoritative for identifiers, structured knowledge, relationships, provenance, source versions, processing dependencies and change lineage. Markdown files remain the portable human-authored prose projection; original files remain unchanged.

The core entities are:

- **Semester:** an organisational period containing courses.
- **Course:** an independent academic context within a semester.
- **Source:** an original or acquired resource, such as a PDF, recording, presentation, paper, website or video. A source has one stable identifier and may be associated with more than one course.
- **Source segment:** a precisely located part of a source, such as a page, slide, timestamp, heading or exercise. Segments retain their source identifier and location metadata.
- **Topic:** a concept record that belongs to exactly one course. It may begin as a lightweight record when a concept is merely mentioned, before a full knowledge page is justified.
- **Knowledge statement:** a traceable explanation, definition, fact, formula, example, correction or uncertainty. It records content, origin, confidence where applicable, and its stable block identifier in Markdown.
- **Knowledge page:** the canonical human-facing Markdown projection for a topic, stored in the Obsidian vault. Its structured identity and traceable statements are represented in the graph. User-authored content and AI-maintained content remain distinguishable and protected.
- **Exercise:** an imported or generated question, with its solution, explanation, provenance, topic links and origin clearly identified.
- **Presentation:** a generated learning resource that can draw on multiple topics and exercises and can be exported independently.
- **Processing job:** a resumable task such as extraction, transcription, research, topic matching, knowledge maintenance or presentation generation.
- **Change record:** an auditable record of a modification, including the affected entity, time, reason, supporting sources, processing or model version and rollback information.
- **Topic relationship:** a typed edge between topics, such as `PREREQUISITE_OF`, `RELATED_TO`, `CONTRADICTS` or `REFINES`, with a reason, source and confidence where applicable. Relationship types must not collapse all connections into an undifferentiated link.

### Ownership and relationship rules

- A topic belongs to exactly one course. Its explanation, examples, exercises, source references and personal notes remain specific to that course.
- A source may be associated with multiple courses. Store and archive the source once, then create separate course associations. Do not duplicate the original file merely because it is relevant to another course.
- A source segment may be linked to multiple topics, including topics in different courses. Each link records its own context and relevance.
- A course may contain many topics, sources, exercises and presentations. A presentation may reference multiple topics, and an exercise may test multiple topics where appropriate.
- Cross course topic relationships are references only. They never merge topic pages, copy knowledge between courses or synchronise user edits.
- All durable relationships use stable identifiers, not titles or filesystem paths. Renaming or moving a page or source must not invalidate its relationships.
- Source provenance remains attached to each sourced addition or claim wherever practical. The source catalogue resolves stable source identifiers to their current local or archived location.
- Every knowledge statement points to one or more supporting source segments or is explicitly marked `derived`, `user-authored` or `unverified`.
- Edges carry creation time, origin, revision and, where applicable, confidence. A new claim does not silently replace contradictory evidence.
- Graph constraints must reject dangling nodes, duplicate stable identifiers, invalid course ownership and a knowledge statement without a recognised origin.

The physical property graph schema must be versioned and migration tested before it is used by the application. The logical model is the minimum contract; implementation may add technical nodes and edges without changing these ownership and integrity rules.

## Graph-specific quality and recovery

The graph query layer must:

- Bound traversal depth and result count for interactive requests.
- Use indexes on stable identifiers and commonly traversed labels.
- Keep ordinary course queries scoped to one course unless the user expands scope.
- Separate graph expansion from ranked full-text matching.
- Provide consistency checks for orphaned nodes, broken provenance, duplicate identity records and missing Markdown mirrors.
- Produce a versioned portable export containing nodes, edges, properties and stable identifiers.
- Restore from a verified backup into an empty store, followed by integrity and Markdown reconciliation checks.

The graph is not a backup of original source files, and the Markdown vault is not a backup of the graph. Both are included in the permanent-library backup policy.


## AI services and cost controls

AI orchestration is a replaceable backend service. It uses provider adapters and a central model router to select an appropriate configured model for each task. Users can supply their own API keys for supported providers. Credentials are stored securely through operating system credential storage and are never included in source files, logs or exported presentations.

The router considers task requirements, model capabilities, quality needs, provider availability, estimated cost and the active user's spending preferences. It selects the lowest cost model that is suitable, while allowing manual overrides and provider preferences. Local extraction, transcription, indexing, search and presentation rendering should remain local wherever practical.

Usage is recorded per task and attributed to the user profile that initiated it. Each profile has a configurable monthly target, warning threshold and maximum spend. The default policy warns at the target, pauses new billable cloud tasks at the maximum and requires explicit user authorisation to increase the limit or permit additional spending. Local work continues while cloud tasks are paused.

See [AI Architecture and Cost Management](ai-architecture.md) for provider support, model routing, batching, caching, credentials, usage tracking and budget behaviour.

## Course scope, explanatory additions and source conflicts

Knowledge maintenance must stay within the scope established by university course materials. Slides, lectures, tutorials, assignments and other official course sources define the material to be covered. AI may make that material easier to understand by supplying missing intermediate steps, clarifying terminology, explaining reasoning and adding focused examples. These additions must directly support the covered content and remain clearly distinguishable from university supplied explanations.

Routine knowledge maintenance must not automatically expand into adjacent theory, advanced variants, unrelated applications or separate prerequisite topic pages. Broader exploration belongs to the separately triggered research and enrichment workflow, not ordinary course synthesis.

Conflicting source statements must be preserved with precise provenance and flagged for the user's manual resolution. The system must not silently decide which source is correct. The exception is an unambiguous explicit correction by the lecturer. In that case, the system may automatically update AI maintained knowledge to reflect the correction, while retaining the original statement, the correcting source location and a reversible change record. A different explanation or an apparent disagreement without explicit corrective intent remains an unresolved contradiction and must be flagged.

Implementation milestones, non-functional targets and release gates are defined in [Implementation Plan](implementation-plan.md).

