# Interactive Presentations

## Purpose

Presentations provide a visual learning interface on top of the knowledge base. They are intended for studying and understanding material, not simply reproducing lecture slides.

They should contain the relevant information while keeping each screen readable.

## Content

Depending on the topic, a presentation may include:

- Concept explanations and definitions
- Diagrams and process visualisations
- Formulas and derivations
- Comparisons and structured summaries
- Worked examples
- Exercises and solutions
- Links to external videos or resources
- References to original lecture slides, pages and timestamps
- Links to the corresponding knowledge base pages

The presentation should distinguish course material from supplementary explanations or external research.

## Generation

Presentations are generated from structured content derived from the knowledge base. AI should produce a validated intermediate representation rather than directly generating arbitrary HTML.

A renderer then turns that representation into browser based slides. Reveal.js is the current proposed presentation framework.

This separation allows content and presentation design to evolve independently.

## Updating

When a topic changes, only the affected presentation content should need to be regenerated. Generated presentations are outputs and must be reproducible from the underlying knowledge and presentation specification.

## Interaction

Where useful, presentations can include interactive diagrams, expandable explanations, step by step derivations and exercises with solutions. Interactions should support learning rather than add decoration.

## Access

Presentations should run locally in a standard browser and link back to the relevant Obsidian notes and original sources.
