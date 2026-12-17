# System Architecture

## Overview

KnowledgeBase is a local first application that connects existing tools and turns university materials into a structured, searchable learning system.

It consists of five cooperating parts:

1. **Orchestration application:** manages courses, imports, processing jobs and configuration.
2. **Processing pipeline:** extracts content, identifies relevant topics and coordinates AI tasks.
3. **Knowledge base:** stores consolidated topic explanations and source references, primarily as Obsidian compatible Markdown.
4. **Learning interfaces:** existing applications for source files and Obsidian, plus a browser for interactive presentations.
5. **Content enrichment:** external research, supplementary sources, interactive learning components and generated practice exercises.

The application should connect and organise existing tools rather than recreate their core functionality. The exact integration methods remain an implementation decision.

## Data flow

```text
University material or requested external research
      |
      v
Source acquisition and original archive
      |
      v
Local extraction and metadata
      |
      v
Topic matching, retrieval and provenance
      |
      v
Proposed knowledge updates and generated resources
      |
      v
User review: keep or discard
      |
      v
Knowledge base and presentation updates
      |
      v
Obsidian, existing source applications and browser slides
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

- Original university materials and acquired external sources are preserved.
- Extracted text and transcripts are derived data.
- Knowledge pages are editable Markdown files.
- SQLite stores application metadata, source records, relationships, job state and cost records.
- Generated presentations are rebuildable outputs.
- Every factual claim should retain references to the most precise available source location.
- External sources and AI generated content must be distinguishable from official course material.

## Reliability

Processing should be resumable. Each stage records its status and errors so a failed job does not require restarting the entire pipeline. Reprocessing should be safe and should not create duplicate sources or notes.

## Open decisions

The exact integrations with Obsidian and existing file viewers, source acquisition methods, data schemas and deployment details will be decided during implementation.
