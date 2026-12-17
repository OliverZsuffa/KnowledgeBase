# Interactive Presentations

## Purpose

Presentations provide a visual learning interface on top of the knowledge base. They are intended for studying and understanding material, not simply reproducing lecture slides.

By default, presentations should be comprehensive and pedagogically rich. They should cover the relevant material in depth while keeping each screen readable. Do not optimise for the fewest slides at the expense of useful explanations, examples or practice.

## Content

Depending on the topic, a presentation may include:

- Concept explanations, definitions and terminology
- Diagrams and process visualisations
- Formulas, derivations and worked examples
- Comparisons, edge cases and common misconceptions
- Interactive models and simulations
- Step by step algorithm demonstrations
- Exercises, quizzes and solutions
- Links to external videos, papers and other resources
- References to original lecture slides, pages and recording timestamps
- Links to the corresponding knowledge base pages

The presentation should distinguish university material, external research and AI generated explanations. Supplementary research may add relevant depth beyond the lecture, but it must remain focused on the topic and visibly labelled as supplementary rather than official course content. Research enrichment updates the existing topic presentation where useful. It does not automatically create standalone supplementary presentations, extra exercises or separate learning resources.

## Interactive by default

Interactive elements should be included proactively whenever they materially improve understanding. They are not an optional decoration or an advanced extra. The system should look for opportunities to let the learner manipulate an example, change inputs, step through an algorithm, inspect intermediate states and receive feedback.

Examples include:

- **B trees:** interactive search, insertion and deletion. Show node contents, traversal, splitting, merging, borrowing and tree restructuring step by step.
- **Spanning tree algorithms:** let the learner step through an algorithm such as DFS or Prim's algorithm on a graph, observe selected edges, visited vertices and the resulting spanning tree.
- **SQL:** editable queries or structured exercises with result feedback.
- **Other algorithms:** interactive state, step controls and visual explanations of why each operation happens.

These examples should be included in the initial product capability, not postponed as a distant optional feature.

Not every slide needs an interaction. Choose interactions based on learning value and topic suitability. Provide a clear explanation alongside the interactive model so it remains useful without interaction.

## Generation

Presentations are generated from structured content derived from the knowledge base. AI should produce a validated intermediate representation rather than directly generating arbitrary HTML.

A renderer then turns that representation into browser based slides. Reveal.js is the current proposed presentation framework.

Interactive components should use reusable, testable implementations with structured data and behaviour specifications. A presentation should be reproducible from its content, component versions and configuration.

## Updating

When a topic changes, the system should automatically identify affected presentation content and update it where the change is relevant. This includes relevant additions from deliberately requested external research. Only affected parts should need to be regenerated. Preserve the distinction between official course material, supplementary research and AI generated explanations in the updated slides. Do not add unrelated advanced material or duplicate content already explained adequately. Generated presentations are outputs and must be reproducible from the underlying knowledge and presentation specification. Record the update in the change history. Do not interrupt the user for routine presentation refreshes.

## Practice material

Exercise generation is user initiated only. The system must not automatically generate exercises when new material arrives. When requested, it should use existing assignments, tutorial exercises and past exams to learn the course's question style and assessment expectations, while using lecture slides and consolidated course knowledge to determine the concepts and methods that may be tested. Generated questions should resemble actual course exercises without copying them and must stay within the material covered so far, unless the user explicitly requests otherwise.

Every generated exercise set and mock exam must have a separate question file and solution file. Store both in a dedicated `Exercises` folder organised by semester, course and, where useful, topic or assessment type. Keep this folder separate from canonical Obsidian topic notes. Users must be able to edit generated files, and manual edits must be protected from automatic replacement or regeneration.

See [Exercises and Assessments](exercises-and-assessments.md) for the full requirements.

## Sources and navigation

Cite sources throughout the slides, not only on a final bibliography slide. Relevant explanations, diagrams, claims and exercises should link to the original source or supporting resource. Links should open the local archived copy when available and retain a link to the original online source.

Slides should also link back to the relevant Obsidian topic pages. Source references should be as precise as possible, including page, section, slide or timestamp.

A presentation must not depend on its original source files to explain the topic or run its interactions. References to local source files are supplementary. When a presentation is exported for another person, local file paths and links into the author's private vault must not be exposed as if they were accessible to the recipient.

## Standalone export and sharing

Every presentation should be exportable independently of the desktop application. The recipient must be able to open and use the exported presentation without installing KnowledgeBase, Obsidian, a local backend or any other special software. A standard modern web browser is sufficient.

The preferred export is a portable web package containing all files required for the presentation to run:

- HTML entry point and presentation content
- JavaScript and CSS
- Reusable interactive component code
- Images, diagrams, fonts and other required assets
- Any small data files needed by the interactions
- A concise readme with opening instructions, if needed

The package should be shareable as a folder or ZIP file. It should ideally work offline after download, without requiring a server or external service. If a browser security restriction means a particular feature cannot work directly from a local file, the export should provide a simple static hosting option and explain it clearly. Do not make a cloud account or the KnowledgeBase application mandatory.

The same export should be suitable for publication through ordinary static web hosting. The application should be able to generate a shareable package for a single presentation without exposing the entire knowledge base.

Export requirements:

- Preserve all interactive features and responsive presentation layout.
- Include all assets needed for offline use whenever licensing permits.
- Keep source citations and original online links.
- Clearly identify references that require the author's archive or are not available to the recipient.
- Replace private local paths and Obsidian vault links with safe, meaningful alternatives or omit them from the shared version.
- Never include API keys, credentials, private database content or unrelated personal data.
- Respect copyright and licence restrictions. Do not bundle third party material unless redistribution is permitted.
- Make the exported package independent of the installed versions of the desktop application and its local database.

The authoring project and exported package are separate. Updating a presentation in KnowledgeBase should allow a new export to be generated, without requiring recipients to install or update the application.

## Access

During normal use, presentations should run locally in a standard browser and link back to the relevant Obsidian notes and original sources. Shared exports must remain independently usable without those local integrations.
