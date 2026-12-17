# Orchestration Application

## Purpose

The orchestration application is the control centre of KnowledgeBase. It is the main place to add materials, configure courses, manage schedules and monitor automated processing.

The initial target is a Windows application running locally.

## Main sections

### Dashboard

Shows the current state of the system:

- Today's lectures and planned study sessions
- Upcoming deadlines and exams
- Files awaiting processing
- Current and queued jobs
- Recently updated knowledge pages
- Errors and API spending

### Courses and schedule

Each course stores its timetable, expected materials, study sessions, deadlines and processing preferences.

### Materials

Allows files to be added to the relevant course and week. It should show original files, extracted content, processing status and missing expected materials.

### Processing

Shows the processing queue, job details, progress, errors, model usage and estimated or actual costs. Users can pause, retry, prioritise or manually start jobs.

### Settings

Contains AI provider configuration, API keys, spending limits, storage locations and application preferences. Secrets must not be stored in the repository or plain text configuration files.

## Background operation

The application should be able to monitor configured folders and process newly added files without requiring the dashboard to remain open. It should start automatically with Windows if enabled.

## User control

Automation must remain transparent. The user can inspect proposed knowledge updates, override scheduling decisions and trigger urgent processing.

## Initial scope

Start with course management, file intake, a visible processing queue and basic status reporting. More advanced dashboard features can follow once the processing pipeline exists.
