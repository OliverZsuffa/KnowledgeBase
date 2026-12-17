# Material Processing

## Purpose

The system must reliably process university materials and acquired external resources, turning them into searchable, connected knowledge.

Common university inputs are:

1. Lecture slides, usually PDF files exported from LaTeX.
2. Lecture recordings, supplied as MP3 audio or video files.
3. Homework sheets, usually PDFs.
4. The user's own handwritten solutions, exported from OneNote as PDFs.
5. PowerPoint presentations, used occasionally.

Additional inputs may include research papers, books or reports where permitted, saved web pages, articles, documentation and video links.

PDF is the primary document format and should receive the most complete extraction and quality assurance. PowerPoint must also be supported, but can initially receive a narrower implementation. The system should use format appropriate extraction rather than treating every file as plain text.

Original files and acquired source copies are preserved. Processing creates derived data that can be inspected, corrected and regenerated.

## Common processing stages

Every imported or acquired source follows the same high level workflow:

1. **Register:** identify the source, course or topic, source type, title, origin and import date. Calculate a file hash for local files so unchanged files are not processed again.
2. **Inspect:** detect the actual format, page or duration count, whether text is selectable, and whether images or handwriting are present.
3. **Extract:** run the format specific extraction process.
4. **Structure:** convert the result into a common representation containing text, sections, equations, images, timestamps and source locations where applicable.
5. **Check:** identify missing, unreadable or uncertain content. Do not silently treat failed extraction as complete.
6. **Index:** make extracted content searchable and connect it to its original source.
7. **Use in synthesis:** make the extracted material available for topic consolidation and presentation generation.

The application should display a clear status for each stage. A source can be registered but not yet extracted, or extracted but still awaiting synthesis. These states must not be confused.

## Source versioning and changed documents

When an imported source changes, retain each distinct version as an immutable source version rather than replacing the previous file. Record its hash, import time, available version metadata and relationship to the preceding version.

Compare new versions at the most useful structural level, such as PDF pages, PowerPoint slides or transcript segments. Identify added, removed and changed content, and preserve the mapping to the exact version and source location. For large documents, process unchanged sections from existing extraction results and reprocess only changed or newly added sections where reliable comparison is possible.

A new version must not silently erase the provenance of knowledge derived from an earlier version. Knowledge additions and corrections must point to the source version that supports them. If a changed page invalidates or supersedes an earlier statement, preserve the earlier evidence and record the relationship to the new version.

Keep previous versions available for inspection and source navigation. Storage policies may later allow older versions to be moved to an archive, but must not silently discard them as part of ordinary reprocessing.

## Duplicate detection and content overlap

Duplicate handling must distinguish identical files from documents that contain overlapping or repeated information. A matching filename or similar wording is not sufficient reason to discard a source.

### Exact file duplicates

Calculate a cryptographic hash when a file is registered. If the hash matches an already registered file, treat it as an exact duplicate and skip extraction and downstream content processing because the file bytes are identical.

Do not discard the new import event entirely. Retain its import metadata and associate the additional origin, location or course context with the existing source record as appropriate. Store the file itself only once. This preserves where the file was encountered without creating duplicate source content or repeating expensive processing.

### Semantically overlapping documents

Files that differ in wording, layout, format or presentation must still be inspected and processed. Compare their extracted information with existing source material and the canonical knowledge base.

If a document expresses information already covered elsewhere, but adds no new facts, explanations, examples, qualifications or other meaningful detail, do not add redundant material to the knowledge pages. Retain the document as a source with its own provenance and make its relevant source locations discoverable.

If a document contains both repeated and new information, integrate only the genuinely new or materially improved content. Preserve precise references to the new source locations. Do not duplicate information merely because it is phrased differently.

Content comparison must consider meaning and context, not just matching text. Similar wording can express different assumptions or conclusions, while different wording can communicate the same information. Do not discard potentially meaningful differences, corrections, examples or qualifications as duplicates. When the distinction is uncertain, preserve the source and flag the uncertain relationship rather than silently losing information.

The objective is to inspect every distinct source, retain its provenance and extract all relevant information, while keeping the canonical knowledge base free of redundant additions.

## PDF extraction: primary document pipeline

PDF is the primary document format. It is used for lecture slides, homework sheets, handwritten solutions and many external papers. The extraction pipeline should distinguish digitally generated PDFs from scanned or image based PDFs.

### Digital PDFs

Use **PyMuPDF** as the initial extraction foundation. It can extract text and structural information, inspect images and render pages. The pipeline should:

- Extract embedded text directly, avoiding OCR when reliable text is available.
- Preserve page numbers and associate every extracted element with its original page.
- Retain text blocks, words and their bounding boxes where useful.
- Reconstruct reading order carefully, especially for multi column pages and complex layouts.
- Identify headings, paragraphs, lists and other structural elements where possible.
- Extract images and retain their page locations.
- Preserve mathematical notation and equations as extracted text when reliable.
- Render the original page or relevant region when diagrams, equations, tables or layout carry information that text extraction cannot preserve.

Plain text extraction alone is not sufficient. It can lose reading order, spatial relationships and visual meaning. The system should retain layout information and access to the original page so that uncertain or visually complex content can be checked.

### Scanned and image based PDFs

First inspect whether a page contains usable embedded text. Apply OCR only to pages that need it, rather than OCR processing every page indiscriminately.

The initial options are:

- **PyMuPDF OCR integration** for a straightforward extension of the PDF pipeline.
- **PaddleOCR** as an alternative for more advanced layout analysis, including recognition of headings, paragraphs, tables, formulas, images and reading order.
- **OCRmyPDF** may be useful for producing a searchable PDF with an OCR text layer, while retaining the page appearance.

The implementation should benchmark representative university documents before selecting a final OCR configuration. It should compare recognition quality, layout preservation, processing time and language support. German and English must both be supported.

OCR output is a recognition result, not an unquestionable source of truth. Mark low confidence or uncertain passages and keep the original page image available for verification.

### Extraction fallback and paid AI safeguard

Extraction should be resilient without creating unexpected API costs. If the intended extraction method fails or produces unusable results, the system should attempt configured free or local alternatives where appropriate. For PDFs, these may include OCR engines, rendering affected pages and analysing the rendered images with locally available tools.

Paid AI visual or document analysis is an optional final fallback, not an automatic consequence of extraction failure. Provide a clear setting for each relevant processing task that controls whether paid AI may be used as a fallback. For example, the user may enable paid AI fallback for PDF extraction while leaving it disabled for other tasks.

When paid fallback is disabled, the system must not send the affected content to a paid API, even if all configured free alternatives fail. It should retain successful extraction results, mark only the unresolved pages or regions, explain which methods were attempted and why they failed, and allow the user to request another attempt later.

When paid fallback is enabled, use it only after the configured free or local methods have been attempted and found insufficient. Apply the normal provider authorisation and spending limits, identify the provider and expected cost before the request, and never bypass a hard spending limit. Do not silently switch to an unconfigured provider or paid service.

The user should be able to configure which free alternatives are available as well as whether paid AI fallback is permitted. Disabling paid fallback must not disable free or local recovery methods.

### PDF page representation

Each page should retain enough information to support both search and later visual interpretation:

- Original source identifier and page number.
- Extracted text and structural blocks.
- Text or block coordinates where available.
- Extracted images and their page locations.
- Rendered page image or a reproducible way to render it.
- OCR status and confidence where applicable.
- Warnings for missing, unreadable or uncertain content.

Do not flatten an entire PDF into one large text string. Page level structure and source locations are essential for precise citations and navigation.

## PowerPoint extraction: secondary supported format

PowerPoint files must be supported, although PDF remains the primary target for extraction quality and implementation effort.

Use **python-pptx** as the initial tool for PPTX files. Extract:

- Slide titles and text.
- Text boxes and their positions.
- Slide numbers and basic structure.
- Images and embedded media where accessible.
- Shape and grouping information where useful.

Text extraction cannot fully represent every visual relationship on a slide. Render slides to images when necessary, especially when diagrams, spatial layout, screenshots or visual annotations carry information that is not represented in extracted text.

Every extracted item must retain its slide number and source reference. The system should not assume that a PowerPoint slide and a PDF page have identical structures, but both should map into the same general content representation.

Older PPT files are not part of the initial priority unless real course material requires them.

## Other university material

### Lecture recordings

1. Detect whether the file contains audio, video or both.
2. Extract the audio track from video while preserving the original.
3. Transcribe speech and store timestamps for transcript segments.
4. Preserve speaker changes only when reliable. Do not invent identities.
5. Mark uncertain or unintelligible passages rather than guessing.
6. For video, inspect relevant visual content such as lecturer slides, demonstrations or written calculations.
7. Use scene changes or selected frames rather than analysing every frame.
8. Link selected frames to their timestamps.

Audio transcription is the primary path. Video analysis is an additional capability.

### Homework sheets

1. Attempt direct PDF text extraction first.
2. Preserve exercise numbering, subquestions and instructions.
3. Preserve mathematical expressions.
4. Render pages containing diagrams, plots, tables or other visual information.
5. Use OCR for scanned pages.
6. Associate each exercise and subquestion with its page and original numbering.

### Handwritten solutions from OneNote

1. Preserve the exported PDF and render its pages as images.
2. Recognise handwritten text, mathematical expressions and symbols from the page images.
3. Analyse diagrams, tables, calculations and layout where relevant.
4. Preserve page locations and mark uncertain recognition.
5. Keep the original page image available for verification.
6. Link a solution to its corresponding exercise when the match is reliable. Otherwise suggest a match for review.

The original page image remains authoritative. Recognition must never silently replace the handwritten original.

## Common representation and provenance

PDFs, PowerPoint files and other source types use different extraction methods, but their results must enter the same downstream knowledge pipeline.

The common representation should support:

- Text and headings.
- Mathematical expressions.
- Images and diagrams.
- Tables and structured lists.
- Transcript segments with timestamps.
- PDF page and PowerPoint slide references.
- Exercise and subquestion identifiers.
- Element positions and layout information where available.
- Recognition confidence or uncertainty.
- Stable source identifiers and original links.
- Local archived file references where available.

A content item should retain its source identity, precise location and content type. For example, a paragraph extracted from a PDF should point to its page, while text extracted from PowerPoint should point to its slide. A reader must be able to open the original source from the knowledge base or a generated presentation.

The common representation should not erase format specific information. It should provide a shared interface for downstream processing while retaining the original extraction details needed for verification and future reprocessing.

## External research sources

External research should enter the same source catalogue and processing pipeline as university material. The goal is to make a downloaded paper or saved article behave like another course document: searchable, connected to topics and directly citable.

For each resource, preserve available metadata:

- Original URL and title.
- Author, publisher or organisation.
- Publication date, if available.
- Date accessed or downloaded.
- Local archived file and file hash, if acquired.
- Usage or licence information when available.
- Exact page, section, paragraph or timestamp references.

Prefer downloading papers, reports and documents when a legitimate download is available. For websites, save a local snapshot or extract relevant content where technically and legally permitted. If downloading is unavailable or not permitted, retain the original link and process accessible content without bypassing restrictions.

Videos should be registered as linked sources. Extract transcripts or captions when legitimately accessible, preserve timestamps and link to the original video. Do not assume the video itself can or should be downloaded.

External sources must be labelled as supplementary research. Preserve the difference between the original source, extracted content and AI generated synthesis.

### Research evaluation and integration

External research is a user initiated workflow for a specified topic or question. Its purpose is to improve existing course knowledge pages and relevant interactive presentations. It is not intended to create a separate resource library or to produce standalone supplementary learning materials. Do not automatically generate extra exercises, standalone presentations or other separate resources as part of research enrichment.

The research process should assess both credibility and relevance before using a source. Prioritise official university material and academic publications. Also consider reputable textbooks, established educational institutions, authoritative technical documentation and high quality educational videos or articles. Evaluate author expertise, publisher or institution, publication date, supporting evidence and citations, technical accuracy, relevance to the requested topic and whether the source is primary or secondary. Search ranking and popularity are not reliable quality signals. Prefer primary sources for consequential factual or technical claims where practical.

Use multiple independent sources to corroborate consequential claims when practical. Do not require artificial corroboration for every narrow technical fact when one authoritative source is sufficient. Distinguish differences in terminology, assumptions, scope or version from genuine contradictions. When credible sources genuinely disagree, preserve both positions with exact references, explain the disagreement and represent the uncertainty. Do not silently choose a preferred claim or imply consensus without evidence.

Research may extend beyond the material explicitly covered in lectures when doing so helps explain the existing topic. Keep additions focused and proportionate, such as clearer explanations, alternative examples, relevant technical detail or useful background. Exclude tangential theory, unrelated applications and advanced material that does not materially improve understanding. Clearly label all such additions as supplementary, preserving the boundary between official course content and researched explanations.

Integrate only findings that add meaningful value and are not already adequately covered. Update the relevant existing topic pages and affected presentation sections, rather than creating duplicate topic pages or separate resources. Retain the source identity, original URL, author or organisation, publication date and access date when available, local archived copy where permitted, and precise page, section, paragraph or timestamp references. Protect user authored content and record every change with its supporting sources so it can be inspected and rolled back.

## Manual correction of extracted content

Users must be able to inspect problematic source pages or regions alongside the extracted result, see why extraction was considered uncertain or unsuccessful, and correct the recognised content themselves. They may also request another attempt using a different configured extraction method.

A manual correction is a persistent, authoritative correction to the derived extraction result for that specific source version and location. Save it separately from both the immutable original source and the machine generated extraction output. Retain the original extraction, the corrected version, the source page or region, the user correction timestamp and the relevant processing history.

Future indexing, synthesis, search and other downstream processing must use the corrected result by default. A later automatic retry, re-extraction, OCR run or model update must never silently overwrite a manual correction. If a new extraction produces a potentially better result, preserve it as a separate candidate and let the user compare or explicitly replace the existing correction.

Manual corrections must remain associated with the exact source version and location. If a new version of a document is imported, do not automatically apply an old correction to a page that merely appears similar. The system may suggest carrying it forward when page matching is sufficiently reliable, but should preserve the original correction and require confirmation where the match or meaning is uncertain.

Record corrections in the change history and make them reversible. The original source file and original machine extraction must remain available for audit and comparison.

## Quality and failure handling

- Keep original university files and acquired source copies unchanged.
- Store extraction results separately from original sources.
- Record which extraction method and model were used.
- Make processing safe to retry without creating duplicate content.
- Mark partially processed sources as partial.
- Report unreadable pages, missing audio and uncertain recognition.
- Allow a failed stage to be retried without repeating successful stages unnecessarily.
- Never fabricate missing text, equations, timestamps or source references.
- Respect copyright, licences, paywalls and access controls.

A source with some unreadable content should still contribute its successfully extracted portions. Report exactly what could not be processed.

## Processing priorities

Recommended implementation order:

1. Digitally generated PDFs, covering lecture slides and homework sheets.
2. Scanned PDF detection and selective OCR.
3. PowerPoint PPTX extraction and slide rendering where needed.
4. MP3 transcription with timestamps.
5. Video audio extraction and transcription.
6. External PDF and paper acquisition and processing.
7. Handwritten PDF recognition with page image verification.
8. Selective visual analysis of slide images and video frames.
9. Website and other external source extraction.

## Design constraints

- Prioritise PDF extraction quality and precise page level provenance.
- Support PowerPoint without allowing its less frequent use to delay the PDF pipeline.
- Prefer local extraction when it provides sufficient quality.
- Use cloud AI selectively for tasks that need stronger reasoning, visual understanding or synthesis.
- Do not upload entire files to a cloud model when local extraction can provide the required information.
- Keep processing time and API cost visible at the job level.
- Preserve enough information to regenerate derived content when extraction methods improve.
- Treat uncertain recognition as uncertainty, not as fact.


## Source first storage and topic indexing

The original source structure is the authoritative record of where information came from. Extracted content must remain organised by its source, retaining document identity, page or slide, timestamp, structural location and extraction metadata.

A separate topic index connects extracted content to the concepts it discusses. This index is a navigational and retrieval layer, not a replacement for the source record.

The two layers serve different purposes:

- **Source layer:** preserves the original organisation of each document or recording and provides reliable provenance.
- **Topic layer:** records which source sections are relevant to which course topics, enabling topic focused search, synthesis and navigation.

A source section may be associated with multiple topics, and a topic may reference sections from many sources. These associations should retain the exact source locations and may include a relevance explanation or confidence value.

Topic associations should be updated when new material is imported or when topic structure changes. Use metadata, headings, full text search and local similarity methods to find candidate topics. Use AI selectively when classification is ambiguous or when a decision has meaningful downstream impact.

Do not move, rewrite or duplicate original extracted source content into topic pages merely to create these relationships. Canonical topic pages are separately maintained knowledge documents, built from referenced source material through the review workflow.

This separation allows source extraction to be repeated or improved without losing topic relationships, and allows topic pages to evolve without changing the source record.


## Incremental comparison of source versions

Large lecture documents may be revised repeatedly during a semester. For example, a lecturer may maintain one large PDF containing hundreds of slides and occasionally upload a corrected version. The system must not treat every upload as an entirely new document or reprocess every page unnecessarily.

When a new file is likely to be a revision, compare it with the latest known version of the same source. Keep both files as immutable versions under one stable source identity. Detect likely replacements automatically using multiple signals, including filename, course, title, document metadata, page count and content similarity. The user must be able to correct a mistaken match.

### Page and slide matching

The comparison must work even when pages have been inserted, deleted, reordered or moved. Page number alone is not a reliable identity. Use a combination of:

- Extracted text and structural content fingerprints.
- Visual page fingerprints or perceptual image similarity, to detect layout, diagram and image changes that text comparison would miss.
- Page dimensions and layout information.
- Sequence alignment across neighbouring pages, to identify moved or inserted sections and avoid incorrectly matching repeated or nearly identical slides.

Classify pages or matched page regions as unchanged, modified, added, deleted or moved. Where useful, identify which text blocks, images, equations or diagram regions changed within a page. Comparison confidence should be retained, and uncertain matches should not be treated as certain facts.

### Selective reprocessing

Reuse extraction results and topic associations for unchanged pages. Extract or visually analyse only new and modified pages, plus any neighbouring context genuinely needed to interpret them. Update page mappings for moved content without needlessly reprocessing its content.

A deleted page should disappear from the current version's page structure, but remain accessible in the older version. A moved page should retain its content identity while its current page location changes. Citations must identify the exact source version and page location, so a reference to an earlier version remains accurate.

### Propagating changes into knowledge

For each changed, added or deleted page, find the affected source segments, topic associations, knowledge page passages, exercises and presentations. Reconsider only those dependent items. Unchanged parts of the source and unrelated topics must not be sent through full synthesis again.

Update AI maintained knowledge automatically, retaining source provenance and recording what changed and why. Protect manually authored passages. If a revised slide contradicts an earlier slide, preserve both version histories and make the current explanation clear about which version it follows. Do not silently erase the historical information.

Record the version comparison, page mapping, changed regions, confidence, processing methods and downstream updates in the change history. Support rollback of derived knowledge changes while retaining all original source versions.

A full re-extraction or reprocessing remains possible when extraction software changes, the comparison is unreliable or the user requests it. It is not the default response to an ordinary revised upload.

## Interpreting explanations, contradictions and corrections

Extracted course material must be interpreted within the scope of the actual course. The official slides, lecture explanations, tutorials, assignments and other university supplied materials define what belongs in course knowledge. AI may add intermediate reasoning steps, clarify terminology, explain why a method works and provide focused examples, but these additions must directly support understanding of the covered material. They must not automatically introduce adjacent theory, advanced variants, unrelated applications or substantial prerequisite content.

Keep AI explanatory additions distinguishable from content explicitly supplied by the university. Do not create separate prerequisite topic pages or expand course coverage automatically. A user can deliberately request broader research through the separate research and enrichment workflow.

When sources appear to contradict one another, retain both source statements and their precise locations, then flag the discrepancy for manual resolution. The system must not choose a winner or silently rewrite the knowledge page.

An unmistakable lecturer correction is different from an unresolved contradiction. If the lecturer explicitly identifies an earlier statement as wrong and supplies the correction, automatically update the AI maintained explanation. Preserve links to both the original statement and the correction, and record the change in the audit history. If the lecturer's intent or the corrected content is ambiguous, do not apply an automatic correction. Flag it as an ordinary contradiction for the user to resolve.

