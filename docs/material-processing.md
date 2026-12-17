# Material Processing

## Purpose

The system must reliably process university materials and acquired external resources, turning them into searchable, connected knowledge.

Common university inputs are:

1. Lecture slides, usually PDF files exported from LaTeX.
2. Lecture recordings, supplied as MP3 audio or video files.
3. Homework sheets, usually PDFs.
4. The user's own handwritten solutions, exported from OneNote as PDFs.

Additional inputs may include research papers, books or reports where permitted, saved web pages, articles, documentation and video links.

These formats contain different kinds of information. The system must use an appropriate extraction method for each type instead of treating every file as plain text.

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

## University material

### Lecture slides

1. Read embedded PDF text directly and avoid OCR when text is available.
2. Preserve page numbers, reading order, headings, lists and text positions where useful.
3. Preserve equations and mathematical notation.
4. Render pages when diagrams, screenshots or layout carry additional information.
5. Extract relevant images and associate them with their original pages.
6. Use visual recognition selectively where text extraction is insufficient.
7. Associate every extracted item with its PDF page.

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

1. Attempt direct text extraction first.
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

## External research sources

External research should enter the same source catalogue and processing pipeline as university material. The goal is to make a downloaded paper or saved article behave like another course document: searchable, connected to topics and directly citable.

For each resource, preserve available metadata:

- Original URL and title
- Author, publisher or organisation
- Publication date, if available
- Date accessed or downloaded
- Local archived file and file hash, if acquired
- Usage or licence information when available
- Exact page, section, paragraph or timestamp references

Prefer downloading papers, reports and documents when a legitimate download is available. For websites, save a local snapshot or extract relevant content where technically and legally permitted. If downloading is unavailable or not permitted, retain the original link and process accessible content without bypassing restrictions.

Videos should be registered as linked sources. Extract transcripts or captions when legitimately accessible, preserve timestamps and link to the original video. Do not assume the video itself can or should be downloaded.

External sources must be labelled as supplementary research. Preserve the difference between the original source, extracted content and AI generated synthesis.

## Common representation and provenance

All extraction methods should produce data usable by the same downstream knowledge pipeline.

The common representation should support:

- Text and headings
- Mathematical expressions
- Images and diagrams
- Tables and structured lists
- Transcript segments with timestamps
- PDF page and slide references
- Exercise and subquestion identifiers
- Recognition confidence or uncertainty
- Stable source identifiers and original links
- Local archived file references where available

Every extracted item must retain its source identity and precise location. A reader must be able to open the original source from the knowledge base or a generated presentation.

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
2. MP3 transcription with timestamps.
3. Video audio extraction and transcription.
4. External PDF and paper acquisition and processing.
5. Handwritten PDF recognition with page image verification.
6. Selective visual analysis of slide images and video frames.
7. Website and other external source extraction.

## Design constraints

- Prefer local extraction when it provides sufficient quality.
- Use cloud AI selectively for tasks that need stronger reasoning, visual understanding or synthesis.
- Do not upload entire files to a cloud model when local extraction can provide the required information.
- Keep processing time and API cost visible at the job level.
- Preserve enough information to regenerate derived content when extraction methods improve.
- Treat uncertain recognition as uncertainty, not as fact.
