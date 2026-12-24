---
title: "PDF Processing Troubleshooting - An Encrypted Upload, a Lying Retry Loop, and an instanceof That Never Matched"
date: 2026-12-22
draft: false
tags: ["pdf-lib", "qpdf", "nodejs", "pdf-encryption", "error-handling"]
categories: ["Backend"]
description: "A PDF conversion job stayed 'in progress' for 30 minutes before failing. The real cause was an encrypted upload, but getting there meant untangling a mislabeled time zone and a caught error class that could never match."
showToc: true
---

A document pipeline I maintain turns an uploaded file into one controlled PDF: a cover page and a revision-history page get rendered separately, then merged with the uploaded body using [pdf-lib](https://github.com/Hopding/pdf-lib). A scheduler polls every 60 seconds to see if the render job has finished; after 30 minutes without success it gives up and marks the job failed. One job sat "in progress" for over twenty minutes while the render service itself reported it as done ages ago - and the handoff notes I started from nearly pointed me the wrong way twice before the real bug showed up.

## Check the clock before trusting the timeline

The notes I inherited were written on a different server than the one the scheduler runs on, and they'd already ruled out the render service - it reported both jobs finished. They listed creation times like "13:55 UTC." The box in front of me had a UTC clock reading 05:21. The events had, on paper, happened in the future.

The notes also had raw Unix timestamps buried in them - file IDs built from epoch milliseconds, an `expires=` query parameter on the result URLs. Converting those settled it: every "UTC" timestamp in the notes was actually Korean Standard Time, UTC+9. That's not a rounding error, it's a different number entirely. The notes said the result files had nine hours of shelf life left. They actually had nine minutes, and the job's own 30-minute timeout was four minutes from firing. When the notes and the epoch values disagree, believe the epoch values - they can't be transcribed wrong.

## Ruling out the obvious

With the clock sorted, the deployment checklist went fast, and every item passed:

- pm2 showed the process online with no recent restarts.
- The startup log confirmed the scheduler was enabled on this host.
- The deployed bundle was current, built seconds before the process last started.

Which left exactly one possibility: the scheduler was running, and failing quietly.

## The log already said what was wrong

Grepping the application log for the job ID turned up the same two-line warning once a minute, starting a couple of minutes after the job was created:

```
[WARN] Could not check PDF conversion result, will retry next cycle: ...
  - Input document to `PDFDocument.load` is encrypted.
    You can use `PDFDocument.load(..., { ignoreEncryption: true })` ...
```

It was right there the whole time. The problem was how the scheduler's error handling treated it:

```js
} catch (error) {
  // Failures reported by the render service are final; network errors etc. are retried next cycle.
  if (error instanceof RenderServiceError) return { status: 'FAILED', reason: error.message };
  logger.warn(`Could not check PDF conversion result, will retry next cycle: ...`);
}
```

Anything that wasn't explicitly a render-service failure got treated as a transient network hiccup and retried. An input problem that fails identically every single time got retried thirty times before the job finally timed out. From outside, that looks exactly like "still converting."

## Confirming it with qpdf

The render service's own output was never going to come back encrypted, so the suspect was the uploaded body PDF. `qpdf` answered it without touching the file:

```
$ qpdf --show-encryption body.pdf
R = 6
User password =
extract for any purpose: not allowed
print high resolution: not allowed
modify anything: not allowed
file encryption method: AESv3
```

This is a common flavor of "protected" PDF: AES-256 with an empty user password and an owner password that restricts printing, editing, and page extraction. Every viewer opens it with no prompt, because there's nothing to prompt for. pdf-lib, which can't decrypt anything, refuses it outright.

## The suggested fix doesn't fix anything

pdf-lib's own error message points at `ignoreEncryption: true`, which is a trap. That flag doesn't decrypt the file - it just stops pdf-lib from throwing on load. The content streams stay AES-encrypted underneath, and pages copied out of that document come back blank or corrupt. The app's log already had "Invalid object ref" warnings from pdf-lib choking on the encrypted objects it had been told to ignore.

The actual fix is to decrypt first and merge second. `qpdf` was already a dependency, already used elsewhere in the same module to *add* encryption for outgoing documents, and since the user password is empty, `qpdf --decrypt` needs no password supplied at all.

## The change

Before, every merge input went straight into pdf-lib:

```js
// Before
async function mergePdfBuffers(buffers) {
  const out = await PDFDocument.create();
  for (const buffer of buffers) {
    const src = await PDFDocument.load(buffer, PDF_LOAD_OPTIONS);
    const pages = await out.copyPages(src, src.getPageIndices());
    for (const page of pages) out.addPage(page);
  }
  return Buffer.from(await out.save(PDF_SAVE_OPTIONS));
}
```

Encrypted inputs now take a detour through `qpdf`; unencrypted ones follow the exact same path as before and never spawn a process:

```js
// After
/* pdf-lib can't decrypt, so only encrypted PDFs get unlocked with qpdf and re-read.
   This only works for an empty user password - an owner-restricted upload, not a
   password-locked one. */
async function loadPdfForCopy(buffer) {
  const doc = await PDFDocument.load(buffer, { ...PDF_LOAD_OPTIONS, ignoreEncryption: true });
  if (!doc.isEncrypted) return doc;
  return PDFDocument.load(await runQpdfOnBuffer(buffer, ['--decrypt'], 'decrypt'), PDF_LOAD_OPTIONS);
}

async function mergePdfBuffers(buffers) {
  const out = await PDFDocument.create();
  for (const buffer of buffers) {
    const src = await loadPdfForCopy(buffer);
    // ...unchanged
  }
}
```

The existing `qpdf` runner had the encryption arguments hardcoded into it. Splitting it into a generic runner plus thin wrappers meant encrypt and decrypt could share the process-spawning and temp-file cleanup:

```js
// Before
function runQpdfEncrypt({ ownerPassword, allowPrinting }, inPath, outPath) {
  const args = ['--warning-exit-0', '--encrypt', '', ownerPassword, '256', /* ... */ '--', inPath, outPath];
  // spawn qpdf, collect stderr, reject with "qpdf encryption failed: ..."
}

// After
function runQpdf(options, label, inPath, outPath) {
  const args = ['--warning-exit-0', ...options, inPath, outPath];
  // same spawn logic; the error message names the operation via `label`
}

function encryptPdf(pdfBuffer, { ownerPassword, allowPrinting }) {
  const options = ['--encrypt', '', ownerPassword, '256', `--print=${allowPrinting ? 'full' : 'none'}`, '--modify=none', '--extract=n', '--'];
  return runQpdfOnBuffer(pdfBuffer, options, 'encrypt');
}
```

## The second bug, hiding behind the first

My first attempt at the fix caught the specific pdf-lib error class:

```js
} catch (error) {
  if (!(error instanceof EncryptedPDFError)) throw error;
  // decrypt and retry...
}
```

It never caught. The same "is encrypted" error kept coming through the `catch` block untouched. A quick probe in a REPL showed why: the thrown object's constructor was plain `Error`, and `error instanceof EncryptedPDFError` was `false` even though the error clearly *was* one. pdf-lib ships compiled to ES5, and when TypeScript compiles a subclass of a built-in like `Error` down to ES5, the subclass loses its place in the prototype chain unless the build explicitly calls `Object.setPrototypeOf` to restore it. `EncryptedPDFError` is exported and importable. Nothing thrown by the library will ever actually be an `instanceof` it.

Matching on `error.message` would have worked and would have been just as wrong - it breaks the moment the library rewords that string. I went with `doc.isEncrypted` instead, a documented public property rather than a class identity, which is why the fix above loads with `ignoreEncryption: true` first and checks that flag rather than catching anything. The tradeoff is that an encrypted file gets parsed twice - once to discover it's encrypted, once after decryption - which costs nothing worth worrying about on something that only happens for the occasional protected upload.

## What I verified, and what I didn't

A new test encrypts a generated PDF the same way the real upload was encrypted - AES-256, empty user password, printing disabled - merges it with a plain PDF, and expects four pages out. It fails against the `instanceof` version and passes against the `isEncrypted` version. The rest of the suite still passes.

I also ran the real 10-page file that triggered this, unmodified, through the fixed path: it merged with a placeholder cover into an 11-page PDF, unencrypted, roughly the original size, clean under `qpdf --check`. I didn't eyeball every page for rendering correctness. The stuck job itself had already been marked failed minutes before I restarted the service, so it still needs to be resubmitted - that end-to-end run hasn't happened yet.

Two things are still open. First, a policy question: decrypting silently drops the uploader's print/edit restrictions from the final merged document. For a system whose whole point is controlled documents, rejecting protected uploads with a clear error might be the more honest behavior than quietly stripping their restrictions - the code now makes merging them possible, it doesn't say it should happen. Second, the retry classifier still treats every non-service error as transient, so any other input-shaped failure will burn its full 30 minutes before giving up, and the print-stamping path loads PDFs the same way and will hit the identical wall the first time someone uploads a protected file there.

## Takeaways

- Reconcile a handoff timeline against raw epoch values before acting on it. A mislabeled time zone turned "nine hours of slack" into "nine minutes," and the epoch values in file IDs and URL parameters can't lie the way a typed-in label can.
- A retry loop needs to tell temporary failures from permanent ones. If it can't, a deterministic failure just looks like slowness, forever, until something external times it out.
- "Protected" doesn't mean password-protected. A PDF with an empty user password and owner restrictions opens with no prompt in every viewer and still breaks a library that can't decrypt - check with `qpdf --show-encryption` instead of guessing from how the file behaves in a viewer.
- A library's own error hint isn't automatically the fix. `ignoreEncryption: true` sounds like it solves the problem; it only agrees to stop checking.
- Don't catch a library's error classes with `instanceof` if that library ships compiled to ES5 - subclassed built-ins can lose their prototype chain in the build. Match on a documented property instead, and write the failing test first; it's what caught this one.
