# Application Interface

## Purpose

The application has two primary jobs:

1. **Import new material quickly.** The user drops in a file, identifies the course and material type, and the system processes it.
2. **Find and extend knowledge quickly.** The user navigates through a course, searches for a concept or asks the system to research and create additional learning resources.

This is not a university planner. Scheduling information may be used internally to coordinate processing, but the interface should not present a timetable, daily agenda or productivity dashboard.

The application should connect existing tools rather than rebuild them. Obsidian remains the knowledge editor, existing programs handle PDFs and recordings, and the browser displays interactive presentations. The exact integration methods are technical decisions for implementation.

## Main layout

Use one compact desktop window with:

- A narrow navigation sidebar.
- A main content area.
- Global search, accessible from anywhere.
- A consistent import action, available from anywhere.

Main navigation:

1. **Home:** quick import, global search and recently opened information.
2. **Courses:** browse course materials, knowledge and presentations.
3. **Processing:** inspect ongoing work and resolve problems.
4. **Settings:** configure storage, integrations, AI providers and automation.

Do not add a planner, calendar, daily agenda, productivity dashboard, statistics section or separate notifications centre.

## 1. Home

Home is a practical starting point, not a metrics dashboard.

It should contain:

- Global search across knowledge and indexed source material.
- A clear file drop area or import action.
- A compact list of courses.
- Recently opened courses, notes and source materials.

Avoid charts, upcoming lecture lists, productivity scores, token counts and decorative content.

## 2. Importing material

Import should be fast.

1. The user drops one or more files into the application or uses the import action.
2. The application inspects the files and suggests their type.
3. The user assigns a course.
4. The user confirms the material type, such as lecture slides, recording, homework sheet, tutorial material or personal solution.
5. The user selects a teaching week or date when useful.
6. The application registers the files and starts background processing.

Suggestions may use filenames, folders, contents and previous imports. Uncertain assignments must be easy to correct. For batches, shared metadata should be assignable to all files.

Do not force a long wizard. Ask only for information that is genuinely missing.

After import, show confirmation and let processing continue in the background. Failed files need a clear explanation and direct retry action.

## 3. Courses

Opening a course should provide direct access to:

- **Knowledge:** consolidated topic pages, normally opened in Obsidian.
- **Materials:** original lecture slides, recordings, homework, tutorial files and personal solutions.
- **Presentations:** generated interactive learning presentations.
- **Course search:** search restricted to this course.

Materials should be organised by teaching week and type where useful. Selecting a source should open it in an appropriate existing application, at the relevant page or timestamp where possible. Selecting a knowledge topic opens its Obsidian note. Selecting a presentation opens it in the browser.

## 4. Extend knowledge and create learning resources

These actions should be available from a course or topic. They should feel like natural ways to work with the knowledge base, not a separate AI playground.

The user can make requests in ordinary language, for example:

- Research B trees and find useful videos, papers and explanations.
- Add an interactive B tree visualisation to the presentation.
- Explain how a spanning tree algorithm builds a spanning tree, with a step by step interactive graph.
- Generate mock exercises for a particular topic.

### External research

The system searches for relevant resources and evaluates their usefulness. It should download papers and other resources when a legitimate download is available. Websites should be archived or their relevant content extracted when technically and legally permitted. Videos should be registered as linked sources, with transcripts or captions and timestamps when accessible.

Every acquired resource enters the same source catalogue and processing pipeline as ordinary course material. It is extracted, indexed, connected to topics and made searchable. Preserve the original URL, source metadata, access date, local archived copy and precise page or section references where available.

External sources must be clearly labelled as supplementary research, not official university material. Never bypass paywalls, access controls or copyright restrictions.

### Interactive learning content

The system should create functional learning components, not just animated illustrations. Examples include a B tree where the learner can search, insert and delete keys and observe splits or merges, and a graph where the learner can step through DFS or Prim's algorithm and see how a spanning tree is constructed.

Interactive elements should be included by default whenever they materially improve understanding. The user should not need to request every useful interaction individually. Presentations should generally be comprehensive, with detailed explanations, examples, visualisations and practice, while keeping individual slides readable.

### Practice exercises

The user can request mock exercises, quizzes or exam style practice. Generated exercises should include solutions and explanations, ideally revealed only when requested. They must be distinguishable from official assignments and tutorial sheets.

### Review and integration

Before changing the knowledge base or an existing presentation, show the proposed additions and where they will go. The user should be able to inspect the result and choose **Keep** or **Discard**.

Keep integrates the accepted content into the relevant knowledge pages, source index and presentations. Discard leaves existing content unchanged. Never silently overwrite personal edits or replace existing material.

## 5. Search and information navigation

Search is a core feature, not just filename lookup.

For a query such as GROUP BY, results may include:

- A passage in a lecture slide PDF.
- A timestamped explanation in a lecture recording.
- A section in an Obsidian topic page.
- A relevant homework exercise.
- An external paper or website.
- A generated interactive presentation.

Each result should show course, source, source type, relevant excerpt, exact location and a direct open action.

Results must distinguish original university material, supplementary external sources, consolidated knowledge and AI generated learning content.

Open results as close as possible to the relevant location:

- PDF at the matching page.
- Recording at the matching timestamp.
- Obsidian note at the relevant heading or passage where supported.
- Presentation at the relevant slide or interactive component.
- External resource at the relevant online or archived location.

Search should support exact keyword matching and, eventually, semantic matches.

## 6. Processing

Processing is a supporting section. It answers whether material is being processed, whether it completed and whether something failed.

Show a compact list of running, waiting and failed jobs. Provide actions to inspect, retry or open resulting knowledge. Distinguish intentional waiting from failure. Detailed logs and model usage can be shown inside job details.

## 7. Settings

Settings contain:

- AI providers, models and credentials.
- Budget limits and cost warnings.
- Storage locations for original files, extracted data and the knowledge base.
- Integrations with existing applications.
- Optional folder monitoring and automatic startup.
- Basic application preferences.

Use sensible defaults and keep technical configuration out of normal workflows.

## Interaction and visual principles

- Open quickly and restore useful context.
- Keep search and import accessible everywhere.
- Keep common workflows short.
- Use clear labels and compact lists.
- Avoid excessive cards, nested menus and decorative dashboards.
- Do not use confirmation dialogs for routine non-destructive actions.
- Preserve context when navigating back.
- Keep the interface responsive during background processing.
- Make failures visible and actionable.

The application should feel like a fast desktop search and file management tool, not a planner, project management suite or AI showcase.

## Initial implementation scope

Prioritise:

1. Import files, assign course and type, and process them.
2. Browse courses and open original materials, Obsidian knowledge and presentations using existing applications.
3. Search concepts and navigate to exact source locations.
4. Research and acquire external sources through the normal material pipeline.
5. Review proposed knowledge additions with Keep or Discard.
6. Generate rich interactive presentations and practice exercises.
7. Inspect processing and configure the application.

The application itself should remain small and focused while the underlying knowledge system becomes capable.
