# Application Interface

## Purpose

The application has two primary jobs:

1. **Import new material quickly.** The user drops in a file, identifies the course and what the material is, and the system takes care of processing it.
2. **Find existing information quickly.** The user navigates through a course or searches for a concept and is taken directly to the relevant information, whether it is in an original file, a recording, an Obsidian note or another generated resource.

This is not a university planner. It should not manage the user's day, remind them when lectures start or present a timetable as its main purpose. Scheduling information may still be used internally to coordinate processing, but it should not dominate the interface.

The application should be quick to launch, quick to understand and quick to use. Every screen element and feature must have a clear purpose.

## Main layout

Use one compact desktop window with three stable elements:

- A narrow navigation sidebar on the left.
- A main content area.
- A prominent search field, accessible from anywhere in the application.

The main navigation should contain:

1. **Home**: quick access to importing material, searching and recently opened courses or information.
2. **Courses**: browse courses and their associated material and knowledge.
3. **Processing**: inspect ongoing work and resolve problems.
4. **Settings**: configure storage, AI providers and automation.

Search should be available globally rather than hidden inside a separate section. Import should also be possible from anywhere, ideally through a consistent action and drag and drop.

Do not add a planner, calendar, daily agenda, productivity dashboard, statistics section or separate notifications centre.

## 1. Home

Home should be a practical starting point, not a dashboard full of metrics.

It should contain:

**Global search**

A prominent search field where the user can enter a topic, phrase, formula or keyword, such as GROUP BY. Search should cover course knowledge and indexed source material.

**Quick import**

A clear drop area or import action. The user can drag files directly into the window. The application then asks for the information it cannot reliably determine, such as course, material type or teaching week.

**Courses**

A compact list of courses for direct navigation. This is a shortcut, not a statistics overview.

**Recently opened**

A short list of recently opened courses, notes or source materials. Its purpose is to make it easy to continue previous work. It should not become a detailed activity feed.

The most important actions on Home should be immediately visible. Avoid charts, upcoming lecture lists, productivity scores, token counts and decorative content.

## 2. Importing material

Import must be one of the fastest and simplest workflows in the application.

### Basic workflow

1. The user drags one or more files into the application, or uses the import action.
2. The application inspects the files and attempts to identify their type.
3. The user assigns the material to a course.
4. The user identifies or confirms the material type, for example lecture slides, lecture recording, homework sheet, tutorial material or personal solution.
5. The user selects a teaching week or date when this is useful.
6. The application confirms the import and starts the appropriate background processing.

The application may suggest course, type and week based on filename, folder, file contents and previous imports. Suggestions must be easy to confirm or correct. Do not silently make uncertain assignments.

When several files are imported together, the user should be able to assign shared information to the whole group and change individual files only when necessary.

Do not force the user through a long wizard. Ask only for information that is missing and genuinely needed. Reasonable defaults and remembered choices should reduce repeated input.

### After import

The user should receive a clear confirmation that the files were added. Processing can continue in the background. The user does not need to remain on an import screen or watch every extraction step.

If a file fails, explain which file failed and why, and provide a direct retry or inspection action.

## 3. Courses

Courses are the main way to browse and navigate the knowledge collection.

The course overview should be a simple list of courses, with a search or filter if the list becomes large. Avoid showing irrelevant scheduling information or performance statistics.

Opening a course should provide direct access to:

- **Knowledge**: the consolidated topic pages, normally opened in Obsidian.
- **Materials**: original lecture slides, recordings, homework sheets, tutorial files and personal solutions.
- **Presentations**: generated interactive learning presentations.
- **Course search**: search restricted to this course.

The exact arrangement can be implemented as tabs or a simple course navigation area. Do not create additional subsections unless they solve a real navigation problem.

Materials should be organised in a way that reflects how the course is taught, usually by teaching week and material type. The user must also be able to search across all weeks.

Selecting an original source should open it in an appropriate viewer or external application. Where possible, open it at the relevant page or timestamp rather than merely opening the file at the beginning.

Selecting a knowledge topic should open the corresponding Obsidian note. Selecting a presentation should open it in the browser.

### Enriching and creating learning material

The application must also let the user actively expand a course's learning resources. This should be available from the relevant course or topic, not hidden in a separate AI playground.

The user may request actions such as:

- **Research a topic:** find useful external explanations, articles and videos for a topic such as B trees. Present candidate resources with a short explanation of their relevance and quality. The user can choose what to include. Extract useful knowledge into the relevant topic page, retaining links and clear external-source attribution.
- **Create an interactive learning element:** request a visualisation or interactive model, such as a B tree where the user can insert and delete keys and observe node splits. Add it to the relevant presentation or topic resource.
- **Generate practice exercises:** create mock exercises for a topic, with configurable difficulty and question types. Include solutions and explanations, and keep generated exercises distinguishable from official university assignments.

These actions should use the existing course knowledge and source material as context. The user should be able to describe the desired result in ordinary language. The system should clarify only genuinely necessary details, show what it plans to add and where, and preserve source references. Generated or externally sourced content must never be presented as official course material.

The application should make it easy to review, accept, edit or discard proposed additions. It should not silently rewrite the user's notes or replace existing material.

## 4. Search and information navigation

Search is one of the application's core features. It must do more than find filenames.

For a query such as GROUP BY, results may include:

- A passage in a lecture slide PDF.
- A timestamped explanation in a lecture recording.
- A section in an Obsidian topic page.
- A relevant homework exercise.
- A generated presentation explaining the concept.

### Search results

Each result should show:

- The course and source name.
- The type of result, such as slide, recording, knowledge note or exercise.
- A short relevant excerpt or context.
- Its exact location, such as PDF page, slide number, recording timestamp or note heading.
- A direct action to open it.

Results should be grouped or clearly labelled by source type so the user can distinguish original course material from consolidated notes and generated learning content.

Relevance should matter more than simply matching a word. Search should eventually support related terminology and semantic matches, while retaining ordinary keyword search for exact expressions such as GROUP BY.

### Opening results

The application should navigate as close as possible to the actual information:

- PDF: open the original document at the matching page.
- Recording: open or play from the matching timestamp.
- Obsidian: open the relevant note, ideally at the matching heading or passage.
- Presentation: open the relevant presentation or slide.
- Exercise: open the original sheet at the relevant exercise.

If precise navigation is not supported by the target application, open the closest available location and display the source reference clearly.

Search must preserve provenance. A generated explanation should not appear to be an original lecturer statement. The result should make clear whether information comes from a source file, a consolidated knowledge note or generated material.

## 5. Processing

Processing is a supporting section, not the main purpose of the application.

It exists so the user can answer:
- Is my new material being processed?
- Has processing completed?
- Did something fail?
- Does anything require my intervention?

Show a compact list of running, waiting and failed jobs. Completed jobs may be available through recent history, but should not dominate the screen.

For each job, show the relevant course and material, current stage and meaningful status. Provide direct actions to inspect details, retry a failure or open the resulting knowledge.

The application must distinguish intentional waiting from errors. For example, a synthesis job waiting for additional tutorial material is not a failed job.

Do not turn this section into an analytics dashboard. Detailed technical logs and model usage can be available inside a job's details when needed.

## 6. Settings

Settings contain configuration that should rarely need to be changed:

- AI providers, models and credentials.
- Budget limits and cost warnings.
- Storage locations for original files, extracted data and the knowledge base.
- Optional folder monitoring and automatic startup.
- Basic application preferences.

Use sensible defaults. Do not expose technical configuration during normal importing or searching.

## Interaction and visual principles

- The application should open quickly and restore the last useful context where appropriate.
- Search and import should be accessible from anywhere.
- Common workflows should require as few steps as reasonably possible.
- Use clear text labels. Do not make the user guess what an icon means.
- Keep lists compact and scannable.
- Avoid excessive cards, nested menus, decorative graphics, charts and animations.
- Do not use popups or confirmation dialogs for routine non-destructive actions.
- Preserve the user's place when navigating back from a source or course.
- The interface must remain responsive while processing runs in the background.
- Make failures visible and actionable, without generating unnecessary notifications.

The visual style should be restrained, readable and functional. The application should feel like a fast desktop search and file management tool, not a calendar, project management suite or AI demonstration.

## Scope discipline

The first useful version should focus on these workflows:

1. Import a file, assign it to a course and material type, and start processing.
2. Browse a course and open its original materials, Obsidian knowledge and presentations.
3. Search for a concept and jump to the exact relevant source location.
4. Inspect processing status and resolve failures.
5. Configure the application.

Do not add a feature simply because it is technically possible. Before adding anything, identify the concrete user problem it solves and why an existing screen or simpler interaction cannot solve it.

The application should remain small and focused even as the underlying knowledge system becomes more capable.
