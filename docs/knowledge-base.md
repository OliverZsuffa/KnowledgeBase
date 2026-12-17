# Knowledge Base

## Purpose

The knowledge base is the central collection of consolidated course knowledge. It should provide one coherent explanation of each topic, even when that topic appears in several lectures, tutorials or documents.

The primary format should be Markdown so the content remains portable and can be edited in Obsidian.

## Topic pages

A topic page may contain:

- Overview and key concepts
- Definitions and terminology
- Explanations and derivations
- Formulas and their meaning
- Examples and worked solutions
- Diagrams and relevant visualisations
- Connections to other topics and courses
- Open questions or conflicting explanations
- References to original materials

The structure should fit the topic rather than force every subject into an identical template.

## Consolidation

When new material arrives, the system identifies existing related topic pages. It should propose additions, corrections or links instead of creating duplicate explanations.

Existing user edits must be preserved. AI generated changes should be reviewable, and significant changes should have a history or changelog.

If sources disagree, the system should flag the discrepancy and show the relevant sources rather than silently choosing one explanation.

## Supplementary research and generated knowledge

The knowledge base is not limited to material supplied by the university. The user can request additional research on a topic, for example asking for a clearer explanation of B trees or useful videos demonstrating tree operations.

The system should search for relevant external resources, assess their usefulness and present them for selection. It may extract and synthesise useful explanations into the appropriate topic page, but must retain the original resource link, identify the content as supplementary and distinguish it from university material. Videos should normally be linked with useful timestamps or descriptions rather than copied into the knowledge base.

AI generated explanations, examples and exercises should also be identifiable as generated content. Proposed changes should be reviewable, and existing user edits must be preserved.

## Source tracking

Every source receives a stable identifier. References should point to the most precise available location:

- PDF page
- PowerPoint slide
- Recording timestamp
- Document section or page
- Assignment question or exercise number

A reader should be able to navigate from a knowledge claim to the original material.

## Organisation

Knowledge is organised by course but topics may link across courses. A concept should not need to be duplicated just because it is relevant in multiple subjects.

Obsidian is the main interface for reading, searching, navigating and manually editing the Markdown knowledge base.

## Separation of data

Original files, extracted text, transcripts and canonical topic pages are separate. Updating a topic page must never modify the original source.
