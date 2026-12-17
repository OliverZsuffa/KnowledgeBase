# Application Interface

## Design goal

The application is a practical control centre for managing courses, materials, schedules and processing. It must feel calm, fast and obvious to use.

The interface must not become a collection of dashboards, statistics and decorative features. Every visible element needs a clear purpose. It must help the user understand the current state, make a decision or complete an action. If it does none of these things, it should not be included.

The default experience should answer three questions:

1. What do I need to do next?
2. Is the system processing my materials correctly?
3. Is anything missing or requiring my attention?

## Overall window

Use one main application window with a stable, simple layout.

- A narrow navigation sidebar on the left.
- A main content area showing the selected section.
- A small top bar containing the current course or page title and only relevant actions.

The sidebar remains visible while navigating. It should contain these sections:

1. **Today**: the default home screen, focused on the user's next activities and anything requiring attention.
2. **Courses**: course list, course details and schedules.
3. **Materials**: files received by the system, organised by course and week.
4. **Processing**: current and queued processing jobs, with controls and errors.
5. **Settings**: application configuration.

Do not add separate navigation sections for statistics, notifications, reports, AI tools or other speculative features. If a capability belongs naturally inside an existing section, keep it there.

## 1. Today

This is the landing page. It should be useful at a glance and should not require scrolling in normal circumstances.

### Layout

The page is organised into three compact areas:

**Next activities**

Show the next lectures, tutorials and planned study sessions in chronological order. Each entry needs only the time, course, activity type and relevant location or note if one exists. The user should be able to open the corresponding course or session.

**Needs attention**

Show only actionable issues, for example:
- Expected tutorial material has not arrived and the processing deadline is approaching.
- A file could not be extracted.
- A knowledge update is waiting for review.
- A processing job failed.

If there is nothing requiring attention, show a simple positive empty state. Do not fill the space with generic tips or artificial alerts.

**Recent activity**

Show a short list of meaningful recent events, such as files added, processing completed or knowledge pages updated. This is for answering “what happened while I was away?”, not for displaying a detailed event log.

The page should not show decorative charts, token counters, productivity scores or large collections of statistics. Costs and technical details belong in Processing or Settings unless immediate action is required.

## 2. Courses

The course overview should be a straightforward list of the user's courses for the current semester.

Each course entry should show:
- Course name.
- Next scheduled activity.
- Number of materials awaiting processing, if greater than zero.
- A clear indication if something important is missing or needs attention.

Selecting a course opens its detail page. That page contains:

**Overview**: course name, semester and relevant course information.

**Schedule**: lectures, tutorials, study sessions, deadlines and exams in one chronological view. The user can add or edit entries without navigating to a separate calendar application.

**Materials**: the files associated with this course, grouped by teaching week.

**Processing preferences**: only settings that genuinely need to vary by course, such as expected material types or processing preferences.

Avoid a complex course dashboard with multiple charts and redundant summaries. The course page should make it easy to understand what has happened in the course and what is coming next.

## 3. Materials

This section is the place to find and manage all imported source files.

### Default view

Show materials grouped by course, then by teaching week. Provide a simple search field and a small number of useful filters, such as course and processing status.

Each file row should show:
- File name.
- Course and week.
- Material type, when known.
- Processing status.
- Date added.

Selecting a file opens its details, including the original file, extracted content when available, processing history and any detected issue.

Adding files should be straightforward. The user selects a course and week, then chooses files or drops them into the application. Folder monitoring can also add files automatically.

The original file must remain accessible and unchanged. The application should make it clear whether a file is merely imported, extracted or fully processed.

Do not create a separate screen for every file type. PDFs, slides, recordings and other materials should follow the same basic interaction pattern, with type specific details shown only when useful.

## 4. Processing

This section explains what the system is currently doing and allows the user to intervene.

### Default view

Show processing jobs in a simple list, grouped into:
- Running.
- Waiting.
- Completed recently.
- Failed.

A job should show its course, the material or topic it concerns, its current stage and a useful status. Progress should be shown only when it can be estimated meaningfully. Do not use fake percentage progress.

Selecting a job opens its details, including the input materials, processing stages, result, errors and cost information where available.

The user can:
- Pause or resume processing where technically possible.
- Retry a failed job.
- Prioritise a job.
- Start processing manually.
- Open the resulting knowledge page.

The interface should distinguish between a job waiting because the schedule says to wait and a job that is stuck or failed. These are different situations and must not look like the same error.

Detailed model configuration and spending limits belong in Settings. The Processing page should show costs when they help the user understand a job or control spending, not turn into an analytics dashboard.

## 5. Settings

Settings should contain only configuration that is not part of normal daily use.

Group settings into a few clear categories:
- **AI providers**: provider connections, model selection and API credentials.
- **Budget**: spending limits and cost warnings.
- **Storage**: folders for originals, extracted data and the knowledge base.
- **Automation**: folder monitoring, automatic startup and processing behaviour.
- **General**: basic application preferences.

Sensitive credentials must be stored securely and never committed to the repository.

Use sensible defaults. The user should not need to configure every technical detail before the application becomes useful.

## Navigation and interaction principles

- Keep navigation consistent. The same action should work the same way throughout the application.
- Prefer direct actions and clear labels over icon only buttons.
- Use familiar patterns such as lists, search fields, tabs within a detail page and confirmation only for destructive actions.
- Do not hide important information behind multiple layers of menus.
- Keep common actions close to the content they affect. For example, adding a file belongs in Materials and editing a study session belongs in the course schedule.
- Preserve the user's place when returning from a detail page.
- Show useful empty states. An empty list should explain what belongs there and provide the relevant next action.
- Avoid unnecessary animations, popups, onboarding tours and confirmation dialogs.
- Make routine actions possible with as few steps as reasonably possible.

## Visual style

The visual design should be restrained and functional.

- Clear typography and readable spacing.
- A neutral background with one restrained accent colour for primary actions and important highlights.
- Consistent status colours used only when they communicate meaning, such as success, warning or failure.
- Compact lists that display the information needed to make a decision without feeling crowded.
- Clear visual hierarchy between page titles, section labels and individual items.
- Icons may support recognition, but must not replace clear text labels where meaning could be ambiguous.

Avoid gradients, decorative illustrations, excessive cards, oversized headings, unnecessary borders and colourful status badges on every item. The application should look like a reliable productivity tool, not an AI showcase.

## Behaviour and performance

The interface must remain responsive while background processing is running. Long tasks must never freeze the window.

- Load lists and details quickly.
- Update job status in the background without requiring manual refresh.
- Do not reload the entire application when one job changes.
- Keep expensive processing separate from interface operations.
- Clearly communicate when an action has started, completed or failed.
- Never imply that a task succeeded before its result is confirmed.

## Scope discipline

The first version should implement only the five main sections described above, with the essential workflows for courses, schedules, file intake and processing.

A feature should be added only when there is a specific user problem it solves. Before adding it, define:
1. What problem does this solve?
2. Who needs it and in which situation?
3. Why does it belong in the application?
4. Can the same result be achieved with an existing screen or simpler interaction?

If the benefit is unclear, leave it out. The application should grow in capability without growing in visual or operational complexity.
