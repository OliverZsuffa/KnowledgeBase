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
- Global search entry point, accessible from anywhere.
- A consistent import action, available from anywhere.

Main navigation:

1. **Home:** quick import, search and recently opened information.
2. **Courses:** browse course materials, knowledge and presentations.
3. **Processing:** inspect ongoing work and resolve problems.
4. **Settings:** configure storage, integrations, AI providers and automation.

Do not add a planner, calendar, daily agenda, productivity dashboard, statistics section or separate notifications centre.

## 1. Home

Home is a practical starting point, not a metrics dashboard.

It should contain:

- Search entry across knowledge and indexed source material, with the current scope shown clearly.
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

### Automatic integration and change history

Knowledge maintenance should be automatic by default. Once material has been processed, the system identifies relevant topics, creates or updates topic pages, adds source references and updates affected learning resources without asking the user to approve each routine change.

The user should not have to spend time reviewing a queue of ordinary additions. Instead, the application records a concise change history that can be inspected when useful. Each entry should identify the affected topic, what changed, why it changed, the supporting source and whether the change can be reversed.

Protect user authored content. The system may update its own generated explanations, but must not silently overwrite passages the user has written or manually edited.

Only interrupt the user for exceptional cases where automatic action could cause meaningful damage, such as deleting substantial content, merging ambiguous topics, or overwriting personal writing. For ordinary uncertainty, preserve the evidence, mark the uncertainty and continue with safe parts of the task.

## 5. Search and information navigation

Search is a core feature, not just filename lookup. The initial search implementation is conventional local search. AI powered or conversational search is explicitly out of scope for this stage and may be considered later as part of a separate AI tutor or conversational learning feature.

### Search scope and matching

- Search begins in the currently selected course. Switching courses changes the default scope.
- The global search entry point may search all courses only when the user explicitly selects that scope; ordinary results do not silently include other courses.
- Graph relationships can suggest related topics in other courses, but those suggestions are presented separately from ordinary in-scope results.
- Search covers indexed Obsidian knowledge pages, interactive presentations, lecture slides, recordings and transcripts, homework, solutions, tutorial material and external research.
- All material types are included by default. The user can filter results by material type.
- Support both exact keyword matching and flexible matching for word forms, pluralisation, normalised text and minor spelling mistakes. Exact matches receive higher relevance.
- Rank primarily by relevance, using recency as a secondary factor when results are otherwise similarly relevant.
- Search runs locally and does not require an AI model or cloud request. Full-text matching uses a derived local index, while provenance and relationship navigation use bounded graph queries.

### Result layout

Present results in two clearly separated sections.

**Knowledge destinations appear first.** Show the relevant interactive presentation and the relevant Obsidian topic page, with direct navigation to the matching slide or topic section where supported. These are the consolidated learning destinations and should be more prominent than the original sources.

**Original source matches appear below.** Show individual matching passages from lecture PDFs, recordings and transcripts, homework, tutorial material, personal solutions and external resources. Each match should include a useful excerpt, source name, material type and precise location, such as a PDF page, slide number, timestamp, exercise identifier or heading.

Results must distinguish original university material, supplementary external sources, consolidated knowledge and generated learning content.

### Navigation

Open results as close as possible to the relevant location:

- PDF at the matching page.
- Recording at the matching timestamp.
- Obsidian note at the relevant heading or passage where supported.
- Interactive presentation at the relevant slide or component.
- External resource at the relevant online or archived location.

Search should remain a focused retrieval tool. It returns matching knowledge destinations and source passages rather than synthesising an AI answer.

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

The implementation is milestone based rather than treating every long-term capability as equally urgent. Prioritise:

1. Select and prove the embedded graph engine, schema, backup and Obsidian synchronisation approach.
2. Import digital PDFs, assign course and type, extract page-level text, and open exact locations.
3. Create source, segment and topic graph nodes, local full-text search, and a basic graph-inspection view.
4. Produce and reconcile Obsidian topic pages with stable statement identifiers.
5. Add resumable jobs, retries, graph consistency checks, backup and restore.
6. Expand to revised-source propagation, recording transcription and OCR only after the PDF vertical slice is reliable.
7. Add knowledge synthesis, research, presentations and exercises as separate gated milestones.

The application itself should remain small and focused while the underlying knowledge system becomes capable. See [Implementation Plan](implementation-plan.md) for acceptance gates.


### AI provider and spending settings

Users can connect their own accounts with supported AI providers by entering API keys. The provider integration must be extensible and should initially target OpenAI, Anthropic, Google Gemini and OpenRouter. Credentials are stored securely using operating system credential storage where available. The application must make clear which provider account is used and that API usage is billed by that provider.

Automatic model selection is the default. Users may set provider preferences, exclude models or override the model for a particular task. The router should select a model based on task capability, quality requirements, availability and cost.

Spending preferences are configured per user profile. The initial suggested defaults are a €10 monthly target and a €15 monthly maximum, both adjustable. The hybrid policy warns at the target and pauses new billable cloud tasks at the maximum. The user must explicitly authorise additional spending or raise the limit before billable processing resumes. Local processing and search continue while cloud tasks are paused.

Detailed usage belongs in Settings and processing job details, not on the Home screen. See [AI Architecture and Cost Management](ai-architecture.md).
