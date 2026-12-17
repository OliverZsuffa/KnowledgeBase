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
- References to original materials and external sources

The structure should fit the topic rather than force every subject into an identical template.

## Consolidation

When new material arrives, the system identifies existing related topic pages. It should propose additions, corrections or links instead of creating duplicate explanations.

Existing user edits must be preserved. Significant changes should have a history or changelog.

If sources disagree, the system should flag the discrepancy and show the relevant sources rather than silently choosing one explanation.

## External research as normal material

The user can ask the system to expand a topic, for example by finding more information about B trees, useful explanatory videos, papers or authoritative websites.

The research workflow should:

1. Search for relevant resources and assess their relevance and credibility.
2. Prefer sources that can be downloaded or archived locally, such as papers and documents. For websites, save a usable copy or extracted source content where technically and legally permitted.
3. Register each acquired resource as a source in the same catalogue used for lecture slides and other course materials.
4. Extract, structure, index and connect it to existing topics using the normal material pipeline.
5. Preserve the original URL, title, author or organisation, publication date when available, access date and local file when acquired.
6. Retain precise page, section, timestamp or other location references wherever possible.

A source that cannot be downloaded should still be usable as a linked source, with its accessible content indexed when permitted. Do not bypass paywalls, access controls or copyright restrictions.

External material must be labelled as supplementary, not university supplied. Videos should normally be linked with useful timestamps and descriptions rather than copied.

## Provenance and links

Every source receives a stable identifier. Every sourced explanation should link to the original source and, where possible, the exact location within it.

Links should work from both Obsidian notes and browser presentations. Obsidian notes should use normal Markdown links or other portable link conventions where possible. Slides should provide clickable source links, ideally to a local archived copy and the original online URL.

A reader should be able to move from a claim to its source without searching manually. Generated explanations must not be presented as statements made by a lecturer or author.

## Review

New research, generated explanations and proposed changes should be presented for a simple user decision: keep or discard. The user should be able to inspect what would be added and where before accepting it.

Discarding a proposal must leave existing knowledge unchanged. Keeping it integrates the accepted material into the appropriate topic pages and indexes it as a normal source. Do not silently rewrite existing user content.

## Organisation and cross course connections

Knowledge is organised into independent course spaces. Each topic page belongs to one course and retains that course's explanations, examples, exercises, source references and personal notes. Course content must not be automatically merged or made dependent on another course.

Topics may nevertheless link across courses when they cover related concepts. For example, a Database Systems page about relational algebra may link to the corresponding mathematical foundations in Discrete Mathematics. These are references between independent topic pages, not shared pages or duplicated content.

Cross course connections should:

- Use stable topic identifiers rather than relying only on page titles or file paths.
- Be stored as explicit relationships in the backend and represented as navigable links in Obsidian.
- Optionally include a short explanation of why the topics are related.
- Be proposed when useful, then accepted or rejected by the user. Accepted links should be reusable and should not need to be rediscovered on every visit.
- Never cause content, sources or user edits to be copied or synchronised between courses.
- Remain valid if a topic page is moved or renamed.

Course navigation, search and AI synthesis should remain scoped to the selected course by default. The user may explicitly request cross course search or explore related topics in other courses. Cross course matching should be efficient: use metadata and local search or similarity methods to identify candidates, and reserve cloud AI calls for ambiguous or valuable suggestions. It should not require continuously comparing every page with every other page.

Obsidian is the main interface for reading, searching, navigating and manually editing the Markdown knowledge base.

## Separation of data

Original files, extracted text, transcripts and canonical topic pages are separate. Updating a topic page must never modify the original source.


## Source catalogue and topic index

The knowledge system uses two complementary organisational layers.

### Source catalogue

The source catalogue preserves material in the structure in which it was originally supplied or acquired. Extracted content remains attached to its source, including its page, slide, timestamp, exercise identifier or other precise location. This is the authoritative provenance layer.

### Topic index

A separate topic index connects relevant source sections to canonical topic pages. It supports topic focused navigation, retrieval and consolidation without changing the underlying source structure.

A source section can relate to more than one topic, and a topic can draw on many source sections. Each relationship should use stable identifiers and retain the precise source location. It may also record why the section is relevant and how confident the classification is.

When new material arrives, the system should identify candidate topic relationships using course metadata, headings, full text search and local similarity methods. AI should be used selectively for ambiguous or high value classification decisions. Accepted relationships should be stored and reused rather than rediscovered on every query.

The topic index is not a second copy of the source content. It is a set of references and metadata connecting source sections to topics. Canonical topic pages remain separately maintained explanations that synthesise referenced sources through the review process.

This source first, topic indexed design preserves traceability while making topic based retrieval efficient. It also allows extraction methods and topic pages to change independently.
