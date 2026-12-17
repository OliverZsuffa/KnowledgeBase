# System Architecture

## Overview

KnowledgeBase is a local first application that connects existing tools and turns university materials into a structured, searchable learning system.

It consists of five cooperating parts:

1. **Desktop application:** manages courses, imports, processing jobs, storage and configuration.
2. **Processing backend:** extracts content, identifies relevant topics and coordinates AI tasks.
3. **Knowledge base:** stores consolidated topic explanations and source references, primarily as Obsidian compatible Markdown.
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
Knowledge base and affected presentation updates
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

SQLite stores application metadata, source records, relationships, job state and cost records. This includes stable topic identifiers and explicit relationships between topics, including optional links across courses. Course content remains independent: cross course relationships connect topic pages but do not merge their content or make one course dependent on another. Course search is restricted to the currently selected course. Cross course topic relationships remain navigable references, but ordinary search does not return results from other courses. Search is local and conventional in the initial implementation, without AI powered or conversational answers. The live database should remain on local storage rather than inside a synchronised OneDrive folder. Markdown knowledge pages remain portable and editable in Obsidian. Original sources and bulky data are kept separate from permanent learning resources.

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

## Open decisions

The exact integrations with Obsidian and existing file viewers, source acquisition methods, physical database schema, archive formats, presentation export format and deployment details will be decided during implementation. The logical data model and ownership rules are defined below.


## Continuous, incremental knowledge updates

The knowledge base is maintained continuously and autonomously as material arrives. The system should record useful information from each processed source rather than waiting for all lectures or documents about a topic to be collected. Routine additions, clarifications, source links, topic relationships and updates to AI maintained content happen automatically, without per change approval.

A passing mention of a concept is recorded in its original context and associated with a lightweight topic record. A full standalone topic page is created when enough substantive material is available, such as a dedicated lecture, several meaningful explanations or an explicit user request. When that page is created, earlier mentions are linked to it.

Later lectures, tutorials, exercises and personal solutions are matched to existing topics. Relevant new details are added to the existing pages automatically, avoiding duplicate pages and repeated explanations. Every addition retains its precise source provenance.

The system maintains a change history and supports rollback. User authored passages are protected from automatic overwriting. Safe parts of a task should continue even if another part is uncertain. Only exceptional high impact cases, such as destructive changes, ambiguous topic merges or changes that would overwrite user authored content, should interrupt automation. Minor ambiguities and ordinary source disagreements should be recorded with uncertainty rather than sent to the user for approval.


## Logical data model

The application should use a small set of stable, linked entities. SQLite is the authoritative index for identifiers, metadata, relationships, processing state and change history. Markdown files and archived files remain independently accessible content, not opaque blobs embedded in the database.

The core entities are:

- **Semester:** an organisational period containing courses.
- **Course:** an independent academic context within a semester.
- **Source:** an original or acquired resource, such as a PDF, recording, presentation, paper, website or video. A source has one stable identifier and may be associated with more than one course.
- **Source segment:** a precisely located part of a source, such as a page, slide, timestamp, heading or exercise. Segments retain their source identifier and location metadata.
- **Topic:** a concept record that belongs to exactly one course. It may begin as a lightweight record when a concept is merely mentioned, before a full knowledge page is justified.
- **Knowledge page:** the canonical Markdown explanation for a topic, stored in the Obsidian vault. Each established topic has its own page. User authored content and AI maintained content must remain distinguishable and protected.
- **Exercise:** an imported or generated question, with its solution, explanation, provenance, topic links and origin clearly identified.
- **Presentation:** a generated learning resource that can draw on multiple topics and exercises and can be exported independently.
- **Processing job:** a resumable task such as extraction, transcription, research, topic matching, knowledge maintenance or presentation generation.
- **Change record:** an auditable record of a modification, including the affected entity, time, reason, supporting sources, processing or model version and rollback information.
- **Topic relationship:** an explicit link between two topic identifiers, optionally with a reason and confidence. This includes cross course connections.

### Ownership and relationship rules

- A topic belongs to exactly one course. Its explanation, examples, exercises, source references and personal notes remain specific to that course.
- A source may be associated with multiple courses. Store and archive the source once, then create separate course associations. Do not duplicate the original file merely because it is relevant to another course.
- A source segment may be linked to multiple topics, including topics in different courses. Each link records its own context and relevance.
- A course may contain many topics, sources, exercises and presentations. A presentation may reference multiple topics, and an exercise may test multiple topics where appropriate.
- Cross course topic relationships are references only. They never merge topic pages, copy knowledge between courses or synchronise user edits.
- All durable relationships use stable identifiers, not titles or filesystem paths. Renaming or moving a page or source must not invalidate its relationships.
- Source provenance remains attached to each sourced addition or claim wherever practical. The source catalogue resolves stable source identifiers to their current local or archived location.

This is a logical model, not a commitment to a particular set of SQL tables. The physical schema should be designed during implementation while preserving these ownership and integrity rules.


## AI services and cost controls

AI orchestration is a replaceable backend service. It uses provider adapters and a central model router to select an appropriate configured model for each task. Users can supply their own API keys for supported providers. Credentials are stored securely through operating system credential storage and are never included in source files, logs or exported presentations.

The router considers task requirements, model capabilities, quality needs, provider availability, estimated cost and the active user's spending preferences. It selects the lowest cost model that is suitable, while allowing manual overrides and provider preferences. Local extraction, transcription, indexing, search and presentation rendering should remain local wherever practical.

Usage is recorded per task and attributed to the user profile that initiated it. Each profile has a configurable monthly target, warning threshold and maximum spend. The default policy warns at the target, pauses new billable cloud tasks at the maximum and requires explicit user authorisation to increase the limit or permit additional spending. Local work continues while cloud tasks are paused.

See [AI Architecture and Cost Management](ai-architecture.md) for provider support, model routing, batching, caching, credentials, usage tracking and budget behaviour.

## Course scope, explanatory additions and source conflicts

Knowledge maintenance must stay within the scope established by university course materials. Slides, lectures, tutorials, assignments and other official course sources define the material to be covered. AI may make that material easier to understand by supplying missing intermediate steps, clarifying terminology, explaining reasoning and adding focused examples. These additions must directly support the covered content and remain clearly distinguishable from university supplied explanations.

Routine knowledge maintenance must not automatically expand into adjacent theory, advanced variants, unrelated applications or separate prerequisite topic pages. Broader exploration belongs to the separately triggered research and enrichment workflow, not ordinary course synthesis.

Conflicting source statements must be preserved with precise provenance and flagged for the user's manual resolution. The system must not silently decide which source is correct. The exception is an unambiguous explicit correction by the lecturer. In that case, the system may automatically update AI maintained knowledge to reflect the correction, while retaining the original statement, the correcting source location and a reversible change record. A different explanation or an apparent disagreement without explicit corrective intent remains an unresolved contradiction and must be flagged.

