# Storage and Archiving

## Purpose

The system must preserve the knowledge gained from a semester without requiring the laptop to retain all of the large material used to create it.

The intended long term result is a compact, usable knowledge library containing interactive presentations and their assets, consolidated Obsidian notes, exercises and the metadata needed to navigate and cite the original sources. Large recordings, original PDFs and bulky intermediate data should be archived after the semester and removed from the laptop only after the archive has been verified.

This is a core architectural requirement, not merely a manual file cleanup procedure.

## Storage tiers

### 1. Active semester storage

Location: the laptop's local storage.

While a semester is active, keep the material needed for importing, processing, studying and revisiting sources readily accessible:

- Original lecture recordings and videos
- Original lecture slides, PDFs and documents
- Homework sheets, tutorial material and handwritten solutions
- Full transcripts and detailed extraction outputs
- Temporary processing files and caches
- Current knowledge pages and generated presentations

The system should make it possible to work with the semester without depending on an external drive or cloud sync being available.

### 2. Permanent knowledge library

Location: the laptop's local storage.

This is the compact collection retained across semesters. It should include:

- Interactive presentations and all assets required to run them
- Consolidated Obsidian topic pages
- Generated exercises, solutions and explanations
- Essential diagrams or visual material incorporated into the knowledge
- Stable source identifiers and source metadata
- Precise provenance, such as course, semester, document, page, slide, exercise, heading or recording timestamp
- Original URLs and bibliographic details for external sources
- Compact text snippets or other small index data where they materially improve search and navigation
- The database and indexes needed to browse and search the permanent library

The permanent library must be self sufficient for ordinary learning and revision. For example, a B tree presentation from an earlier semester must still open and provide its explanations, visualisations, interactive operations and exercises even when the original lecture recording and PDF are offline.

Do not retain large original recordings, full transcripts or entire source documents locally merely because a presentation cites them. Keep only the compact information required for the retained learning experience and source navigation.

### 3. Semester archive

Location: a user selected external hard drive, OneDrive folder or another supported storage location.

The archive contains the large or reconstructable source material that is no longer needed on the laptop every day:

- Original audio and video recordings
- Original lecture slides, PDFs and documents
- Homework sheets, tutorial documents and handwritten solution exports
- Full transcripts and detailed extraction outputs
- Downloaded research documents and website snapshots where retention is permitted
- Other bulky source and processing files selected for archival

The archive should preserve enough information to identify and recover the original material. A manifest should record stable source identifiers, relative archive paths, file hashes, file sizes, source metadata and relevant licence or usage information when available.

The archive is a source repository, not a dependency for opening permanent presentations.

## Semester finalisation

The application should provide an explicit semester finalisation workflow.

1. **Check completeness.** Identify sources that have not been processed, unresolved high impact exceptions that require user attention, and presentations or knowledge pages that are incomplete. Show unresolved items rather than silently ignoring them.
2. **Finish knowledge consolidation.** Update the relevant topic pages and learning resources. Routine knowledge updates happen automatically. The user is interrupted only for exceptional high impact cases, such as destructive changes or changes that would overwrite user authored content.
3. **Check independence.** Verify that permanent presentations include the assets and content they need to function without original source files. Check that Obsidian notes and presentations use stable source identifiers rather than paths tied to active storage.
4. **Prepare the archive.** Collect the selected original files and bulky derived data. Create a manifest and calculate or verify file hashes.
5. **Copy to the destination.** Copy the archive to the configured external drive or cloud folder. The operation should be resumable.
6. **Verify the archive.** Confirm that the expected files exist and their hashes match. A successful upload or copy notification alone is not sufficient.
7. **Clean local storage.** Only after successful verification, remove the archived files and disposable intermediate data from the laptop. Retain the permanent knowledge library and the source catalogue.
8. **Record the result.** Mark the semester as archived and record the archive location, verification status and date.

The user must be able to inspect what will be archived and what will be deleted before confirming the cleanup. The system must never delete the only known copy of a source.

## Source references after archiving

Every source receives a stable identifier that does not change when the file moves.

Notes and presentations should refer to that identifier. The source catalogue resolves it to the current storage state and location.

For each source, the application should know whether it is:

- Available in active local storage
- Available in a connected archive
- Archived at a known but currently disconnected location
- Missing or not yet archived

A source reference should retain its original context even when the source is offline. For example, a presentation can still show that a statement came from Database Systems, WS 2026/27, Lecture 4, PDF page 23. If the archive is unavailable, the application should explain how to restore or connect it rather than presenting a broken or misleading link.

For external research, preserve the original URL and available bibliographic metadata independently of the local archived copy. The URL should remain available even if the local file is offline or later removed.

## Restoring archived material

The user should be able to restore either an entire semester or an individual source.

When a user follows a reference to an offline source, the application should show its archive location and offer a practical route to connect the drive or restore the file. Once restored, the source should resolve through the same stable identifier. Restoring a source must not create a duplicate catalogue entry.

The permanent presentations and knowledge pages should not need restoration.

## External drive and OneDrive considerations

Both external drives and cloud storage should be supported as archive destinations.

- External drives are suitable for large semester archives and offline long term storage.
- OneDrive can provide an additional copy and access when the archive is synchronised and available.
- The user should be able to choose the destination and change it for future semesters.
- The application should detect when a known external archive becomes available, where the operating system permits it.
- Large uploads should be resumable and verified.
- A cloud sync folder should not be treated as a reliable live database location.

Keep the active graph database, operational databases and indexes on local storage. Do not place a live database inside a OneDrive synchronised directory, because concurrent synchronisation can create conflicts and corruption. Use an application-managed, quiesced backup for synchronised storage. Archive packages, Markdown exports and ordinary files are more suitable for synchronisation.

A single external hard drive should not be treated as a complete backup strategy. The user may choose to maintain a second copy, for example in OneDrive or on another drive.

## Data categories and cleanup policy

| Data | After semester finalisation |
|---|---|
| Interactive presentations and required assets | Keep locally |
| Consolidated Obsidian pages | Keep locally |
| Generated exercises and solutions | Keep locally |
| Source identifiers and metadata | Keep locally |
| Graph database and graph export | Keep locally and include in backups |
| Compact search index and useful excerpts | Keep locally |
| Original recordings and videos | Archive, then remove locally |
| Original PDFs and documents | Archive, then remove locally |
| Full transcripts | Archive, then remove locally unless a compact excerpt is needed |
| Detailed OCR and extraction output | Archive or regenerate when needed |
| Temporary files and caches | Delete when safe |
| Processing logs | Retain only compact diagnostic or audit information where useful |

The cleanup policy should be explicit and configurable. It must not delete user authored knowledge pages, presentation source files or assets required by a presentation.

## Design requirements

- The permanent knowledge library must work without semester archives being connected.
- Presentations must be self contained for ordinary learning and revision.
- Source references must survive file moves and archive disconnection.
- Archive operations must be verifiable, resumable and safe to retry.
- Local deletion must happen only after successful archive verification and user confirmation.
- Individual sources and complete semesters must be restorable.
- The active graph database must remain local and must have verified backup and portable export procedures.
- The system must distinguish original sources, compact permanent knowledge and disposable intermediate data.
- Archive formats and manifests should be documented and stable enough to support future migration.


## Source identity and course associations

A source has one stable identifier regardless of how many courses use it or where its file is stored. The source catalogue should keep the source record and original file once, then associate that source with every relevant course. Do not create duplicate source records or archive copies merely to make a source available in another course.

A source segment inherits the identity of its parent source and adds a precise location, such as a page, slide, timestamp, heading or exercise identifier. The same segment may be referenced by multiple topics, including topics in different courses. These are explicit relationships, not copied source content.

Topics remain course specific. Each topic belongs to exactly one course and retains its own knowledge page, explanations, exercises and personal notes. Cross course connections link independent topic identifiers without merging their content. All source and topic references must use stable identifiers rather than filesystem paths or display names, so moving or renaming files does not break the catalogue.


## Source versions and replacement detection

A source has one stable identity across successive versions. When a newly imported file appears to be an updated copy of an existing source, the application should automatically associate it with that source and create a new immutable version rather than registering an unrelated duplicate.

Replacement detection should combine signals such as filename, course association, title, document metadata, page or slide count and content similarity. A matching filename alone is not sufficient. The system should favour a likely version match, while allowing the user to correct a mistaken association. A genuinely different document remains a separate source even if its filename is identical.

Each version retains its own file, hash, import time and extraction results. The catalogue identifies the current version while preserving access to earlier versions. Existing knowledge and citations must retain the exact version and page or slide from which they were derived. Updating a source must not silently rewrite historical provenance.

A source can therefore have one stable source identifier and multiple immutable file versions. Course associations belong to the source identity and are inherited by its versions unless explicitly changed.

## Updating knowledge from revised documents

A new version must be compared with the previous version at page or slide level. The comparison should identify unchanged, modified, added, deleted and moved pages, even when page numbers shift because material was inserted or removed. Page matching must therefore use content and visual similarity as well as page position.

Only changed or newly added content should normally require extraction, indexing and knowledge synthesis. Unchanged pages should reuse their existing extraction and topic associations. Deletions and moved pages must update the current version's structure and references without erasing historical version data.

The system should trace changed pages to the source segments, topics, knowledge page passages and presentations that depend on them. It should update only affected AI maintained content and relevant learning resources. User authored passages remain protected. When a change removes or contradicts earlier information, preserve the historical source and record the reason for the current knowledge update.

The version comparison result and resulting updates must be recorded in the change history, including old and new version identifiers, affected page mappings, affected topics, processing methods and any uncertainty. The user should be able to inspect the differences and roll back knowledge changes without losing either source version.

A new version should never trigger a full reprocessing of a large document by default. Full reprocessing remains available when extraction methods change, comparison quality is inadequate or the user explicitly requests it.
