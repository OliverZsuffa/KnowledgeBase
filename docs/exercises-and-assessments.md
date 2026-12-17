# Exercises and Assessments

## Purpose

Generate additional practice material and realistic mock exams from the actual content and assessment style of each university course. Exercise generation is initiated only when the user explicitly requests it. Importing new lectures, slides, assignments or solutions must never trigger automatic exercise generation.

## Grounding in course material

Generation must use both existing assessment material and the course's teaching material.

- **Existing exercises, assignments, tutorial sheets and past exams** provide examples of the lecturer's question formats, wording, structure, difficulty, expected depth, reasoning requirements and, where available, point distributions.
- **Lecture slides and the consolidated course knowledge** define the concepts, methods, terminology and level of detail that generated questions may test.

The system should use these inputs together. Generated exercises should resemble the style and expectations of the actual course without simply copying existing questions. They must test material that has been covered in the course. Do not introduce concepts or methods that have not yet been taught, unless the user explicitly asks for material beyond the current course scope.

For mock exams, use the available assessment material to approximate the course's format, breadth, difficulty, time constraints and point distribution where the evidence supports doing so. Do not invent a lecturer's exam conventions when there are no examples to establish them.

## User initiated generation

The user may request, for example:

- Additional exercises for a particular topic.
- A mixed practice set covering selected topics.
- A mock exam covering the material taught so far.
- A mock exam with a specified difficulty or time limit.

Do not generate exercises or mock exams in the background or automatically when new course material arrives. The system may update its understanding of the course and available assessment examples as materials are imported, but it must wait for an explicit request before creating practice material.

## Separate exercise and solution files

Every generated exercise set must have a corresponding separate solution file.

- The exercise file contains the questions without revealing the answers.
- The solution file contains complete solutions, including reasoning, intermediate steps, calculations and explanations where applicable.
- Mock exams follow the same separation. Include point allocations and grading guidance when these can be grounded in course examples or are specified by the user.

The files should be clearly linked to one another. Solutions must not be embedded in the question file in a way that spoils the exercise.

## Storage and organisation

Generated exercises and mock exams belong in a dedicated `Exercises` folder, separate from the canonical Obsidian topic pages and ordinary course notes. Organise the folder by semester and course, then by topic or assessment type where useful.

Example:

```text
Exercises/
  Semester 1/
    Database Systems/
      SQL/
        Exercises.md
        Solutions.md
      B-Trees/
        Exercises.md
        Solutions.md
      Mock Exams/
        Mock Exam 01.md
        Mock Exam 01 Solutions.md
```

This is an illustrative structure. The application should avoid creating unnecessary folders for small amounts of material.

Generated practice material must be clearly labelled as AI generated practice, not official university assignments or exams. Retain links to relevant course topic pages and precise source references to the slides, exercises or exams that informed the generated questions.

## Editing and protection

The user must be able to edit generated exercise and solution files directly. Once the user manually changes a generated file or passage, those edits become user authored content and must be protected from automatic replacement or regeneration.

Future generation should create new material or update only unedited AI maintained sections. It must not silently overwrite the user's corrections, annotations, solutions or other manual changes. Preserve version history and support recovery of earlier versions.

## Quality and validation

Generated questions must be answerable from the stated course scope and available information. Check that questions are unambiguous, internally consistent and solvable. Check solutions against the questions, calculations and relevant course methods. Preserve the lecturer's terminology where appropriate.

If source exercises use a particular convention or notation, follow it consistently. If the available examples conflict or do not establish a convention, avoid presenting an unsupported assumption as an official course rule.
