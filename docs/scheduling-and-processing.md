# Scheduling and Processing

## Objective

Prepare useful, up to date learning material before each planned study session while avoiding unnecessary repeated processing and API costs.

Scheduling may consider both when material becomes available and when the user intends to study. It is an internal processing policy, not a planner feature. No timetable, daily agenda, deadline dashboard or study-session management interface is required.

Study dates and material arrival estimates are optional hints. A user may leave them unconfigured, in which case immediate intake and on-demand processing remain fully functional. Scheduling must never be required to import, search or review material.

## Course configuration

Each course may define:

- Lecture and tutorial timetable
- Expected weekly material types
- Expected publication or arrival times, where known
- Planned study sessions
- Homework and project deadlines
- Exam date
- Processing preferences and urgency rules

Expected material may include lecture slides, recordings, tutorial slides, assignments, solutions and supplementary documents.

## Material completeness

The application tracks expected material for each course and teaching week.

Each item has a state such as:

- Expected
- Received
- Extracted
- Processed
- Missing or delayed
- Not applicable

The system must distinguish material that has not been published yet from material that is overdue.

## Processing strategy

Processing has two levels:

**Immediate local intake**

As soon as a file arrives, catalogue it, identify duplicates, extract its contents and store metadata. This makes new material searchable without immediately spending cloud API tokens.

**Scheduled synthesis**

Bundle related material and run cloud AI tasks at a suitable time before the next study session. The system should wait for relevant material when it is expected to arrive in time.

## Scheduling rules

1. Identify the next planned study session for a course.
2. Determine which new or changed materials are relevant to that session.
3. Check when expected materials are likely to become available.
4. Estimate the time required for processing.
5. Schedule synthesis early enough to finish before the study session.
6. If material is delayed or the deadline is approaching, process the available material and flag what is missing.
7. Recalculate jobs when study sessions or material arrival estimates change.

The user can always request immediate processing, regardless of the schedule.

## Example

A mathematics lecture takes place on Monday, tutorial material arrives on Wednesday and the next study session is Sunday afternoon.

The system extracts the Monday lecture material locally, waits for the tutorial material, then bundles the relevant lecture, tutorial and homework content for synthesis before Sunday's study session.

If the study session moves to Saturday, the processing schedule is recalculated. If tutorial material has not arrived by the processing deadline, the system proceeds with available material and marks the tutorial content as missing.

## Cost management

- Avoid processing unchanged files again.
- Retrieve only relevant existing knowledge and source context.
- Update only affected topics.
- Use cheaper models for routine classification and stronger models for complex synthesis.
- Track costs per job and course.
- Enforce a configurable spending limit.

## User controls

Provide automatic, scheduled, manual and urgent processing modes. The user should be able to inspect why a job was scheduled and which materials it will include.


For provider configuration, API key security, automatic model selection, caching, usage records and hybrid budget enforcement, see [AI Architecture and Cost Management](ai-architecture.md).
