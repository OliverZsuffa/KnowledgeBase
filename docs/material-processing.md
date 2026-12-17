# Material Processing

## Purpose

The system must reliably process the materials used in university courses and turn them into searchable, connected knowledge.

The main input types are:

1. Lecture slides, usually PDF files exported from LaTeX.
2. Lecture recordings, supplied as MP3 audio or video files.
3. Homework sheets, usually PDFs.
4. The user's own handwritten solutions, exported from OneNote as PDFs.

These formats contain different kinds of information. The system must use an appropriate extraction method for each type instead of treating every file as plain text.

The original file is always preserved. Processing creates derived data that can be inspected, corrected and regenerated.

## Common processing stages

Every imported file follows the same high level workflow:

1. **Register**: identify the file, course, teaching week, type, filename and import date. Calculate a file hash so unchanged files are not processed again.
2. **Inspect**: detect the actual format, page or duration count, whether text is selectable, and whether images or handwriting are present.
3. **Extract**: run the format specific extraction process described below.
4. **Structure**: convert the result into a common representation containing text, sections, equations, images, timestamps and source locations where applicable.
5. **Check**: identify missing, unreadable or uncertain content. Do not silently treat failed extraction as complete.
6. **Index**: make extracted content searchable and connect it to its original source.
7. **Use in synthesis**: make the extracted material available for topic consolidation and presentation generation.

The application should display a clear status for each stage. A file can be imported but not yet extracted, or extracted but still awaiting synthesis. These states must not be confused.

## 1. Lecture slides

### Input

PDF files, commonly generated from LaTeX. Most text and equations should therefore be digitally embedded, but slides can also contain screenshots, diagrams, photographs or other images.

### Processing

1. Read the PDF's embedded text directly. Avoid OCR for text that is already available digitally.
2. Preserve page numbers, reading order, headings, lists and text positions where useful.
3. Extract equations and mathematical notation without flattening them into ambiguous plain text. Preserve the original textual representation where possible.
4. Render pages to images when needed to inspect layout, diagrams, screenshots or other visual information.
5. Extract embedded images where this is reliable. Keep a link to the page on which each image appeared.
6. Use visual recognition for diagrams or images whose meaning is not available from text extraction alone.
7. Associate every extracted item with its PDF page number.

The system should not automatically send every page image to a cloud model. First use the embedded text and document structure. Visual analysis should focus on pages where images, diagrams or layout carry additional information.

### Result

A structured representation of the lecture, containing page level text, equations, headings, relevant images and source references.

## 2. Lecture recordings

### Input

- MP3 audio recorded by the user.
- Video recordings supplied by the university or another source.

### Processing

1. Detect whether the file contains audio, video or both.
2. For video, extract the audio track for transcription. Keep the original video unchanged.
3. Transcribe speech using a speech recognition model. Local transcription should be preferred when quality and processing time are acceptable. Cloud transcription can be used when necessary.
4. Store timestamps for transcript segments so a passage can be traced back to the recording.
5. Preserve speaker changes when the transcription system can identify them reliably. Do not invent speaker identities.
6. Detect uncertain or unintelligible passages and mark them rather than guessing.
7. For video, inspect visual content separately when it adds information that speech transcription cannot capture. This may include slides shown by the lecturer, demonstrations, diagrams or written calculations.
8. Avoid analysing every video frame. Use a sensible sampling strategy, for example detecting scene changes or selecting frames around relevant transcript segments.
9. Link any selected video frame to its timestamp.

### Result

A timestamped transcript, optionally accompanied by selected video frames and descriptions of relevant visual content. The transcript must link back to the original recording.

A recording should remain useful even if video analysis is unavailable. Audio transcription is the primary path; visual analysis is an additional capability.

## 3. Homework sheets

### Input

PDF files containing exercise questions. These may contain digitally embedded text, mathematical notation, diagrams or scanned pages.

### Processing

1. Attempt direct text extraction first.
2. Preserve exercise numbering, subquestions, headings and instructions.
3. Preserve mathematical expressions in a form that can be understood and reused.
4. Render pages containing diagrams, plots, tables or other visual information.
5. Use OCR for scanned pages where embedded text is unavailable.
6. Use visual recognition when a diagram or layout is essential to understanding an exercise.
7. Associate every exercise and subquestion with its PDF page and original numbering.

### Result

A structured list of exercises and subquestions, including their text, equations, relevant diagrams and exact page references.

The system should retain the original numbering. It must not silently renumber exercises when combining material from different sheets.

## 4. Handwritten solutions from OneNote

### Input

The user writes solutions by hand in OneNote and exports them as PDF files.

These PDFs may contain handwriting, mathematical notation, sketches, diagrams and mixed handwritten and typed content.

### Processing

1. Import the exported PDF and preserve the original.
2. Render its pages as images. Handwriting recognition should operate on the visual page, not rely on ordinary PDF text extraction.
3. Recognise handwritten text, mathematical expressions and symbols.
4. Analyse diagrams, tables, calculations and page layout where relevant.
5. Preserve the relationship between each recognised passage and its page location.
6. Mark uncertain recognition explicitly. Mathematical symbols and handwritten notation are especially prone to recognition errors.
7. Make the page image available next to the recognised content so the user or a later AI step can verify it.
8. Where possible, associate a solution with the corresponding homework sheet and exercise number. If the match is uncertain, suggest a match rather than assigning it automatically.

### Accuracy requirements

Handwriting recognition must not be treated as guaranteed. The system must distinguish between confidently recognised content and uncertain content.

For important mathematical work, the original page image is the authoritative source. A recognised formula must never silently replace the handwritten original.

If recognition quality is insufficient, the system should still retain the PDF, report the limitation and allow manual review. It should not block all other processing.

### Result

Searchable recognised text and equations, page images, diagrams and references to the original PDF. Where possible, solutions are linked to their corresponding exercises.

## Common representation and provenance

All extraction methods should produce data that can be used by the same downstream knowledge pipeline.

The common representation should support:

- Text and headings.
- Mathematical expressions.
- Images and diagrams.
- Tables and structured lists.
- Transcript segments with timestamps.
- PDF page and slide references.
- Exercise and subquestion identifiers.
- Recognition confidence or uncertainty.
- Links to the original file.

Every extracted item must retain its source identity and location. Examples:

- Lecture slide: course, file, PDF page 12.
- Recording: course, file, timestamp 00:34:18.
- Homework: course, file, exercise 3b, page 2.
- Handwritten solution: course, file, page 4, relevant exercise if known.

The exact storage format for this common representation is a later technical decision. The important requirement is that downstream processing does not lose source references or uncertainty information.

## Quality and failure handling

Processing should be transparent and recoverable.

- Keep originals immutable.
- Store extraction results separately from original files.
- Record which extraction method and model were used.
- Make processing safe to retry without creating duplicate content.
- Mark partially processed files as partial.
- Report unreadable pages, missing audio, failed video extraction and uncertain handwriting recognition.
- Allow a failed stage to be retried without repeating successful stages unnecessarily.
- Never fabricate missing text, equations, timestamps or source references.

A file with some unreadable pages should still contribute its successfully extracted pages. The application should report exactly what could not be processed.

## Processing priorities

The initial implementation should focus on the four input types above.

Recommended implementation order:

1. Digitally generated PDFs, covering lecture slides and homework sheets.
2. MP3 transcription with timestamps.
3. Video audio extraction and transcription.
4. Handwritten PDF recognition with page image verification.
5. Selective visual analysis of slide images and video frames.

This order establishes the core pipeline before adding the more difficult visual recognition tasks.

## Design constraints

- Prefer local extraction when it provides sufficient quality.
- Use cloud AI selectively for tasks that need stronger visual understanding or synthesis.
- Do not upload entire files to a cloud model when local extraction can provide the required information.
- Keep processing time and API cost visible at the job level.
- Preserve enough information to regenerate derived content when extraction methods improve.
- Treat uncertain recognition as uncertainty, not as fact.
