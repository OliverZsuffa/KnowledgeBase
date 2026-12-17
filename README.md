# KnowledgeBase

A personal university knowledge and study management system.

## Goal

Bring all course material into one place and turn it into a connected, continuously updated knowledge base. The system should help organise learning, prepare for study sessions and make it easy to find where information originally came from.

## What it should do

- Collect lecture recordings, slides, tutorial material, assignments, solutions, papers and personal notes.
- Extract and organise new material automatically.
- Consolidate repeated explanations into canonical topic pages.
- Link every relevant explanation back to its original source, including slide, page or recording timestamp.
- Generate interactive, visual presentations from the knowledge base.
- Support search, revision, exercises and eventually an AI tutor.
- Track courses, lectures, tutorials, exams and planned study sessions.

## Scheduling and processing

Processing should be planned around both material availability and the next study session.

1. Add and catalogue files as soon as they arrive. Perform local extraction immediately where possible.
2. Track which materials are expected for each course and week.
3. Wait for relevant upcoming material when it is likely to arrive before the next study session.
4. Schedule cloud AI processing so the updated knowledge base and presentations are ready before studying.
5. Recalculate processing times when the study schedule changes.
6. If material is delayed, process what is available and clearly flag what is missing.
7. Allow manual and urgent processing at any time.

The aim is to process related material together, avoid unnecessary repeated API calls and have useful learning material ready when it is needed.

## Main parts

- **Orchestration app:** file intake, processing queue, scheduling, configuration, costs and status.
- **Knowledge base:** structured, interconnected topic pages that can be read and edited in Obsidian.
- **Presentations:** browser based interactive slides generated from the knowledge base.
- **Study planning:** course schedules, study sessions, deadlines and material completeness.

## Design principles

- Keep original files unchanged.
- Preserve precise source references and provenance.
- Do not silently overwrite personal edits or resolve conflicting explanations without flagging them.
- Store knowledge in portable formats where practical.
- Process locally when feasible and use cloud AI selectively.
- Track API usage and enforce a configurable spending limit.
- Keep the system modular so components and AI providers can be changed independently.

## Initial scope

Start with course and schedule management, file intake, document extraction, source tracking and the first version of the knowledge base. Add automated synthesis and presentation generation incrementally.
