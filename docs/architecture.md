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

SQLite stores application metadata, source records, relationships, job state and cost records. This includes stable topic identifiers and explicit relationships between topics, including optional links across courses. Course content remains independent: cross course relationships connect topic pages but do not merge their content or make one course dependent on another. Course search and synthesis are scoped to one course by default, with cross course discovery available when requested. The live database should remain on local storage rather than inside a synchronised OneDrive folder. Markdown knowledge pages remain portable and editable in Obsidian. Original sources and bulky data are kept separate from permanent learning resources.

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

The exact integrations with Obsidian and existing file viewers, source acquisition methods, data schemas, archive formats, presentation export format and deployment details will be decided during implementation.


## Continuous, incremental knowledge updates

The knowledge base is maintained continuously and autonomously as material arrives. The system should record useful information from each processed source rather than waiting for all lectures or documents about a topic to be collected. Routine additions, clarifications, source links, topic relationships and updates to AI maintained content happen automatically, without per change approval.

A passing mention of a concept is recorded in its original context and associated with a lightweight topic record. A full standalone topic page is created when enough substantive material is available, such as a dedicated lecture, several meaningful explanations or an explicit user request. When that page is created, earlier mentions are linked to it.

Later lectures, tutorials, exercises and personal solutions are matched to existing topics. Relevant new details are added to the existing pages automatically, avoiding duplicate pages and repeated explanations. Every addition retains its precise source provenance.

The system maintains a change history and supports rollback. User authored passages are protected from automatic overwriting. Safe parts of a task should continue even if another part is uncertain. Only exceptional high impact cases, such as destructive changes, ambiguous topic merges or changes that would overwrite user authored content, should interrupt automation. Minor ambiguities and ordinary source disagreements should be recorded with uncertainty rather than sent to the user for approval.
