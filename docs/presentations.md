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

The presentation should distinguish university material, external research and AI generated explanations.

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

When a topic changes, only affected presentation content should need to be regenerated. Generated presentations are outputs and must be reproducible from the underlying knowledge and presentation specification.

## Practice material

The system should generate mock exercises on request and include suitable practice by default where it supports the learning goals. Exercises should have solutions and explanations, ideally revealed only when requested.

Generated exercises must be labelled as practice material and kept distinct from official assignments and tutorial sheets. Where an exercise is based on a particular course concept, retain links to the relevant knowledge page and original sources.

## Sources and navigation

Cite sources throughout the slides, not only on a final bibliography slide. Relevant explanations, diagrams, claims and exercises should link to the original source or supporting resource. Links should open the local archived copy when available and retain a link to the original online source.

Slides should also link back to the relevant Obsidian topic pages. Source references should be as precise as possible, including page, section, slide or timestamp.

## Access

Presentations should run locally in a standard browser and link back to the relevant Obsidian notes and original sources.
