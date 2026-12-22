# KnowledgeBase

A personal university knowledge and learning system that connects existing tools and turns course material into searchable, connected knowledge.

## Goal

Bring university materials and useful supplementary resources into one connected system. Make it easy to find information, trace it to its original source, deepen understanding and practise concepts.

## What it should do

- Import lecture recordings, slides, tutorial material, assignments, solutions, papers and personal notes.
- Research additional topics and acquire useful papers, articles and other resources where permitted.
- Process external resources through the same pipeline as ordinary course materials.
- Consolidate repeated explanations into canonical topic pages.
- Preserve original links and precise source references throughout Obsidian notes and browser presentations.
- Generate comprehensive interactive learning presentations with visualisations, algorithm walkthroughs and examples.
- Generate mock exercises, quizzes and exam practice with solutions and explanations.
- Search across all sources and knowledge, opening the exact relevant page, section or timestamp.

## Material processing

Register and extract new material as soon as it arrives. Prefer local processing where practical. Consolidate related material in batches to reduce repeated AI work and API costs. Preserve originals, provenance and extraction uncertainty.

Processing may be coordinated around material availability and study needs, but the application is not a planner and should not present a timetable or daily agenda.

## Main parts

- **Orchestration app:** fast file intake, course navigation, an explicit course/all-course search entry point, processing status and configuration.
- **Knowledge base:** a local graph database containing topics, statements, sources, provenance and relationships, with portable Markdown mirrors edited in Obsidian.
- **Source archive:** original university files and acquired external resources, with metadata and precise references.
- **Presentations:** comprehensive browser based slides with interactive models, visualisations and practice.
- **Processing pipeline:** extraction, indexing, research, synthesis and generation.

## Design principles

- Connect existing tools rather than rebuilding them.
- Keep original files and acquired source copies unchanged.
- Preserve precise source references and provenance.
- Clearly distinguish university material, external research and AI generated content.
- Never silently overwrite personal edits.
- Make routine low-risk updates automatically while preserving inspection history and user control over destructive or ambiguous changes.
- Store knowledge in portable formats where practical.
- Process locally when feasible and use cloud AI selectively.
- Track API usage and enforce a configurable spending limit.
- Keep the system modular so components and AI providers can be changed independently.

## Initial scope

The first deliverable is a usable vertical slice: import a digital PDF, create its source graph, extract page-level text, open the original at the correct page, search it, and link it to an Obsidian topic note. Later milestones add graph-based synthesis, revised-source propagation, transcription, research, interactive presentations and exercises.

See [Implementation Plan](docs/implementation-plan.md) for milestones, acceptance criteria, testing and release gates.
