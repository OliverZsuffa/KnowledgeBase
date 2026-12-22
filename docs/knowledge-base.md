# Knowledge Base

## Purpose

The knowledge base is the central collection of consolidated course knowledge. It should provide one coherent explanation of each topic, even when that topic appears in several lectures, tutorials or documents.

Structured knowledge is stored in the local property graph, while the primary human-facing format is Markdown so the content remains portable and can be edited in Obsidian. The Markdown representation is a projection backed by stable statement and block identifiers; Obsidian is not asked to implement graph storage.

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

When new material arrives, the system identifies existing related topic pages and updates them automatically. The normal workflow must not require the user to approve routine additions, clarifications, source links, examples or topic relationships.

Existing user edits must be preserved. The system should distinguish AI maintained content from user authored content and protect manually edited passages from automatic replacement. Significant changes should be recorded in a history or changelog so they can be inspected or reversed.

If sources disagree, the system should preserve the conflicting evidence, identify the disagreement and represent the uncertainty in the knowledge page. It should not silently choose one explanation or block all other useful updates while waiting for approval.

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

Research is initiated deliberately by the user for a topic or question. Its purpose is to improve the existing course knowledge base and the relevant interactive presentations, not to create a separate collection of recommended resources. The system should integrate useful findings into existing topic pages and update affected presentation content where appropriate. It must not generate standalone supplementary resources, extra exercises or separate presentations as a side effect of research. Those remain independent capabilities that the user can request separately.

Research may go somewhat beyond what the lecturer covered when the additional depth helps explain the existing topic. This can include clearer explanations, alternative examples, relevant technical detail and useful background. Keep this depth focused on the topic. Exclude unrelated theory, tangential applications and advanced material that does not materially improve understanding. Clearly label supplementary explanations so they cannot be mistaken for official course content. Preserve the course's original scope and explanations alongside the enrichment.

The system should assess source credibility and relevance before integrating findings. Prefer official university material and academic publications, followed by reputable textbooks, established educational institutions and authoritative technical documentation. High quality educational videos and articles may also be used. Evaluate the actual source and the specific claim, not just the reputation of the hosting website. Consider author expertise, publisher or institution, publication date, evidence and citations, technical accuracy, relevance to the topic and whether the source is primary or secondary. Prefer primary sources for factual or technical claims when practical. Do not treat search ranking, popularity or confident wording as evidence of reliability.

Use more than one independent source for consequential claims when practical. A single authoritative source may be sufficient for a narrow technical fact, but the system should not manufacture consensus where evidence is limited. If sources disagree, preserve the competing claims and their precise references, describe the nature of the disagreement and avoid silently selecting one. Distinguish genuine factual disagreement from differences in terminology, assumptions, scope or version. Record uncertainty when credibility or interpretation is limited.

Integrate only information that adds meaningful explanatory value. Avoid duplicating material already covered clearly in the knowledge base. Each addition should retain its source, exact supporting location where available, access metadata and a clear indication that it is supplementary research. Update only the affected topic sections and presentation content, preserving user authored passages and recording the change for inspection and rollback.

## Provenance and links

Every source receives a stable identifier. Every sourced explanation should link to the original source and, where possible, the exact location within it.

Links should work from both Obsidian notes and browser presentations. Obsidian notes should use normal Markdown links or other portable link conventions where possible. Slides should provide clickable source links, ideally to a local archived copy and the original online URL.

A reader should be able to move from a claim to its source without searching manually. Generated explanations must not be presented as statements made by a lecturer or author.

## Autonomous maintenance and exceptions

The system should maintain the knowledge base automatically. Routine processing, topic classification, page creation, additions, clarifications, source linking and updates to AI maintained content should happen without asking the user to approve each change.

The system must keep a change history that records what changed, when, why, which source supports the change and which AI or processing version made it. Changes should be reversible. The user can inspect recent changes when useful, but should not be required to review them as part of the normal workflow.

User authored content is protected. The system should identify manually written or manually edited passages and avoid overwriting them. It may add sourced information in a separate AI maintained section or suggest a clearly separated addition without requiring routine approval.

Interrupt the automatic workflow only when proceeding could cause meaningful damage or produce a misleading result. Examples include:
- An ambiguous match where two existing topics or courses could be merged incorrectly.
- A proposed destructive action, such as deleting a topic page or removing substantial content.
- A change that would overwrite or restructure user authored material.
- A high impact contradiction that cannot be represented safely as an unresolved discrepancy.

When uncertain, preserve the available information, record the uncertainty and continue with safe parts of the task. Do not ask the user to resolve every minor ambiguity. Ordinary source disagreements should be documented with both sources and an uncertainty note, not turned into mandatory approval requests.

The user should be able to correct the system naturally, for example by editing a page, correcting a topic assignment or giving an instruction. The system should learn from that correction and avoid repeating the same mistake.

## Organisation and cross course connections

Knowledge is organised into independent course spaces. Each topic page belongs to one course and retains that course's explanations, examples, exercises, source references and personal notes. Course content must not be automatically merged or made dependent on another course.

Topics may nevertheless link across courses when they cover related concepts. For example, a Database Systems page about relational algebra may link to the corresponding mathematical foundations in Discrete Mathematics. These are references between independent topic pages, not shared pages or duplicated content.

Cross course connections should:

- Use stable topic identifiers rather than relying only on page titles or file paths.
- Be stored as explicit relationships in the backend and represented as navigable links in Obsidian.
- Optionally include a short explanation of why the topics are related.
- Be created automatically when the relationship is sufficiently clear. Ambiguous or potentially misleading links should be recorded as uncertain or held for occasional review, rather than prompting for approval on every connection.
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

The topic index is implemented in the property graph. Nodes represent topics, knowledge statements and source segments; typed edges represent support, membership, derivation, contradiction, prerequisite and related-topic relationships. The graph stores relationship semantics that ordinary Markdown links cannot express reliably.

A source section can relate to more than one topic, and a topic can draw on many source sections. Each relationship should use stable identifiers and retain the precise source location. It may also record why the section is relevant and how confident the classification is.

When new material arrives, the system should identify candidate topic relationships using course metadata, headings, full text search and local similarity methods. AI should be used selectively for ambiguous or high value classification decisions. Accepted relationships should be stored and reused rather than rediscovered on every query.

The topic index is not a second copy of the source content. It is a set of references and metadata connecting source sections to topics. Canonical topic pages remain separately maintained explanations that synthesise referenced sources through automatic maintenance, with change history and protection for user edits.

This source first, topic indexed design preserves traceability while making topic based retrieval efficient. It also allows extraction methods and topic pages to change independently.

The application keeps the graph and Markdown projection synchronised using stable identifiers and a durable mutation journal. If an external Obsidian edit cannot be matched to a known statement, it is preserved as user-authored content and flagged for reconciliation rather than discarded. A graph rebuild must regenerate machine-created Markdown without overwriting protected user-authored passages.


## Incremental knowledge building

Knowledge should be updated continuously as new material is imported. The system must not wait until an entire topic has been covered before recording useful information.

A topic can first appear as a brief mention inside material about another subject. For example, a lecture may mention B trees as a technology that could be used to implement a particular system, without explaining how B trees work.

In that situation:

1. Record the mention in the relevant existing topic page, with a concise description of the context and a precise source reference.
2. Create or update a lightweight topic record for B trees in the topic index. This records that the concept has appeared and points to the original mention.
3. Do not invent a comprehensive explanation or fill a standalone topic page with unsupported content merely because the term appeared.

When substantial material about B trees arrives, such as a dedicated lecture:

1. Create a canonical B tree topic page if one does not already exist.
2. Build its explanation from the available lecture material, preserving precise source references.
3. Connect the earlier mention to the new topic page, so the original context remains discoverable.
4. Update the topic index to reflect the new relationship.

When later material arrives, such as tutorial slides, exercises, worked solutions or another lecture, identify the relevant existing topic and propose additions to that page rather than creating duplicate topic pages. Small details should be incorporated automatically into the appropriate existing explanation or subsection, with their own source references.

This process continues throughout the semester. Topic pages are living documents that become more complete as new sources arrive. They should be expanded, refined and corrected incrementally, not recreated from scratch after every lecture.

### Topic maturity

The topic index should distinguish between a concept that has merely been mentioned and one that has enough material for a substantive topic page. A lightweight topic record can exist before a full Markdown page is justified.

The system should use the amount and nature of available material to decide when a full page is useful. A dedicated explanation, multiple substantive source sections or a user request may justify creating one. A passing mention alone normally creates a recorded relationship, not an invented explanation.

### Preserve context and provenance

A brief mention must retain the context in which it was made. When a full topic page is created later, link the earlier mention to it rather than moving or rewriting the original context.

Every added or revised explanation must retain its own source references. If new material adds detail, contradicts an earlier explanation or changes the understanding of a topic, the system should make that change explicit. It must not silently erase the earlier source or conceal a disagreement.

Incremental updates happen automatically. Existing user authored material must never be overwritten. AI maintained content can be revised as new evidence arrives, with a history of changes and the ability to reverse them. The system should continue with safe updates even when one part of a source is ambiguous.


## Course ownership and shared sources

Each topic belongs to exactly one course. Its canonical explanation, examples, exercises, source references and personal notes remain independent of other courses. A concept covered in two courses therefore has two course specific topic records and knowledge pages, even when the concepts are closely related.

Sources have a different ownership rule: one source may be relevant to multiple courses. The original file and source catalogue entry should be stored once, with separate associations to each relevant course. This avoids duplicate files while preserving course specific context.

A source segment, such as a page, slide, timestamp or exercise, may be linked to multiple topics, including topics in different courses. Each topic association is an explicit reference and may record why the segment is relevant. Linking a source or segment to another course must not copy or synchronise knowledge page content.

Use stable identifiers for semesters, courses, sources, source segments and topics. File paths and display titles may change, so they must not be used as the identity of an entity. Topic relationships and source references should continue to resolve after a page is renamed or moved.

## Course scope and explanatory boundaries

Canonical course knowledge must remain focused on material that is actually part of the university course. The slides, lectures, tutorials, assignments and other official course materials define that scope. The system must not automatically broaden a course topic into adjacent theory, advanced variants, unrelated applications or prerequisite topics merely because they could be useful.

AI may improve the explanation of the covered material. It may add missing intermediate steps, clarify terminology, explain why a stated method works, and provide focused examples that directly support understanding of the material. Such additions must remain proportionate and relevant to the specific course content. They must be distinguishable from statements and explanations explicitly supplied by the university.

Do not automatically create separate knowledge pages or substantial sections for prerequisite or related concepts that are not themselves covered in the course. If the user wants to go beyond the course, they can explicitly initiate the separate external research and enrichment workflow. That workflow must remain distinct from ordinary course knowledge maintenance.

## Contradictions and explicit corrections

When two course sources appear to contradict one another, preserve both statements with their exact source references and flag the discrepancy in the relevant knowledge page. Do not infer which statement is correct, silently reconcile the difference or overwrite one source with the other. Leave the conflict unresolved until the user explicitly states which interpretation is correct. Record the user's resolution while retaining the original source evidence and change history.

A clear, explicit correction by the lecturer is a separate case. For example, when the lecturer explicitly states that an earlier explanation, definition or result was incorrect and gives the corrected version, the system may apply that correction automatically. Update the AI maintained explanation to reflect the correction, link both the original and correcting source locations, and record the change in history. Do not erase the earlier statement or its provenance.

Only treat a statement as an automatic correction when the lecturer's intent to correct earlier material is unambiguous and the corrected content can be identified reliably. If the lecturer merely gives a different explanation, adds nuance, or appears to disagree without explicitly correcting the earlier statement, treat it as an ordinary contradiction and flag it for the user's manual resolution. Never allow an AI inference to turn an ambiguous disagreement into an automatic correction.

