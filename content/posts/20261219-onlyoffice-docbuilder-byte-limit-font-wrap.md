---
title: "ONLYOFFICE Troubleshooting - A 200-Byte Column and a Borrowed Font, Both Broken by Korean Text"
date: 2026-12-19
draft: false
tags: ["onlyoffice", "docbuilder", "pdf-lib", "qpdf", "nodejs"]
categories: ["Backend"]
description: "Porting a PDF conversion pipeline from a local gateway service to ONLYOFFICE DocBuilder turned up two unrelated bugs that trace back to the same blind spot: infrastructure built assuming Latin-width, single-byte text, meeting Korean text for the first time."
showToc: true
---

A document management backend used to hand Office files to a separate local gateway service to turn them into PDF. The job was to port that conversion path to ONLYOFFICE DocBuilder - the server-side document generation API inside ONLYOFFICE Document Server - following the same change already made in a sister project. The port itself went cleanly. What it exposed were two bugs that had been waiting, harmlessly, for Korean text to hit them in the right place.

## The port

Conversion requests now go to DocBuilder instead of the old gateway. A scheduled job polls every minute and merges the finished parts; a DocBuilder error, or 30 minutes without a result, marks the job failed. PDF stamping and encryption - used for controlled documents that shouldn't be freely copied or re-edited - moved to the [pdf-lib](https://github.com/Hopding/pdf-lib) library and the `qpdf` command-line tool.

That last part is a new runtime dependency the old pipeline didn't have, and it bit once already: the code merged and pushed to the TEST environment before `qpdf` was installed there, so TEST kept running the previous build until someone noticed and the pipeline was retried. A server without `qpdf` on `PATH` fails the deploy outright - install it, and restart whatever process picked up the old `PATH`, before the push that needs it, not after.

## A retry loop hidden in a byte limit

The failure path writes its reason into a column that holds 200 bytes. Korean text takes 2 bytes per character in the encoding this database uses. A long enough failure message - DocBuilder's own error text, concatenated into a sentence - overflows that column, the update to mark the job failed throws, and the job is never marked as anything. The scheduler picks the same row up again next minute, forever, each attempt ending the same way.

Nothing here crashes loudly. The symptom is a row that never leaves the queue and a log that repeats the same failure every minute without explaining why the *write* failed, as opposed to the conversion it was trying to record.

The fix truncates before the insert:

```js
// The column is varchar(200), and Korean text runs 2 bytes per character.
// Truncating to 100 characters stays inside the byte limit even if every
// character is Korean - it's a conservative bound, not an exact byte count.
const updateItems = { remark2: `PDF conversion failed. (${reason})`.slice(0, 100) };
```

The `100` isn't the real budget - a message that's entirely ASCII could run up to 200 characters safely - it's half of it, chosen because counting bytes exactly would mean walking the string character by character to classify each one, and a slightly shorter error message costs nothing. The cheap bound beats the precise one here.

## A font nobody asked for

The cover page and revision-history sheets in these spreadsheets are styled in Calibri Light, a font with no Korean glyphs. DocBuilder's conversion path doesn't fail on that - it substitutes Malgun Gothic for the Korean runs, which is the expected fallback. What wasn't expected is that Malgun Gothic is noticeably wider than Calibri Light at the same point size, and short header labels like "document number" that fit comfortably in one line under the original font wrapped onto two under the substitute, with the second line partly cut off by the row height.

Editing the templates stored in the database was the wrong place to fix it - cells that are too narrow for Malgun Gothic are exactly the right width for Calibri Light, which is still what gets used wherever the text stays Latin. The fix instead adjusts the generated workbook right before it's saved, deciding per cell whether to shrink text onto one line instead of wrapping it:

```js
const MAX_OVERFLOW = 1.3; // beyond this the text gets too small, so keep wrapping

function shouldShrinkToOneLine(text, fontSizePt, cellWidthPx) {
    if (!text || /[\r\n]/.test(text)) return false;

    // Estimate, not measurement: Korean counts as 1em, everything else as 0.6em
    const em = [...text].reduce((sum, char) => sum + (char.charCodeAt(0) > 0x7f ? 1 : 0.6), 0);
    return em * fontSizePt * 96 / 72 <= cellWidthPx * MAX_OVERFLOW;
}
```

Text that already contains an explicit line break is left alone - that wrapping was deliberate, not a symptom of font width. For everything else, the estimate decides: text that's only slightly too wide for the cell gets wrapping turned off and shrink-to-fit turned on, so it renders small but legible on one line; text that's genuinely long keeps wrapping, because shrinking it far enough to fit one line would make it unreadable. The bug was reproduced locally by forcing the substitute font on a document that used Calibri Light, then confirmed fixed by generating a document on the development server and checking the labels rendered on one line.

## Outcome and what's still open

Conversion, merging, and the revision-history layout all work on the development server. Not yet checked there: printing, attachments on approval-workflow documents, and Hancom word processor (`.hwp`) files. A 52 MB spreadsheet also hadn't finished converting after about 50 seconds when last tried - whether that's an acceptable wait, a DocBuilder timeout waiting to happen, or something that needs a size limit on the upload side is still an open question.

## Takeaways

- A missing glyph is a layout bug, not a cosmetic one. The font a renderer substitutes has its own metrics, and those can be wider or narrower than the one the template was designed around - test with the actual fallback font, not just the one named in the file.
- A database length limit counted in bytes turns an encoding choice you didn't make into a retry loop. If you can't count bytes exactly at the point you're writing, truncate conservatively rather than to the nominal character limit.
- A converter that works on your test files says nothing about your largest real one. Throw the biggest file you actually have at a new pipeline before calling the migration done.
