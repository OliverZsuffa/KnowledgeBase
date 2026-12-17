# System Architecture

## Overview

KnowledgeBase is a local first application that turns university materials into a structured, searchable learning system.

It consists of four cooperating parts:

1. **Orchestration application:** manages courses, files, schedules, processing jobs and costs.
2. **Processing pipeline:** extracts content, identifies relevant topics and coordinates AI tasks.
3. **Knowledge base:** stores consolidated topic explanations and source references.
4. **Learning interfaces:** Obsidian for notes and a browser for interactive presentations.
5. **Learning content enrichment:** external resource discovery, supplementary research, interactive learning components and generated practice exercises.

## Data flow

```text
Course materials
      |
      v
File intake and original archive
      |
      v
Local extraction and metadata
      |
      v
Topic matching and retrieval
      |
      v
AI synthesis and proposed updates
      |
      v
Knowledge base review and update
      |
      v
Supplementary research and generated learning content
      |
      v
Knowledge base and presentation updates
      |
      v
Presentation generation
      |
      v
Obsidian and browser
```

The orchestration application coordinates this flow. Individual stages should be replaceable without redesigning the entire system.

## Local first approach

Routine tasks should run locally where practical:

- File monitoring and hashing
- PDF, PowerPoint and document extraction
- Audio transcription where performance and accuracy are sufficient
- Metadata management and search
- Presentation rendering

Cloud AI should be reserved for tasks that benefit from language model reasoning, such as consolidating explanations, resolving topic relationships, researching supplementary material and generating exercises or interactive component specifications. External research must retain source links and be clearly distinguished from university material.

## Storage principles

- Original materials are immutable.
- Extracted text and transcripts are derived data.
- Knowledge pages are editable Markdown files.
- SQLite stores application metadata, job state, relationships and cost records.
- Generated presentations are rebuildable outputs.
- Every derived claim should retain references to its source material.

## Reliability

Processing should be resumable. Each stage records its status and errors so a failed job does not require restarting the entire pipeline. Reprocessing should be safe and should not create duplicate sources or notes.

## Open decisions

Technology choices, exact folder structure, data schemas and deployment details will be documented as they are decided.
