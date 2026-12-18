---
title: "JavaScript Troubleshooting - Two Silent Failures in One HTML File"
date: 2026-12-18
draft: false
tags: ["javascript", "dom", "debugging", "base64", "frontend"]
categories: ["Web Development"]
description: "A single-file HTML prototype for a flight-data dashboard had two unrelated bugs that both failed without an error: a blank image and a dead progress bar. Neither symptom pointed at its actual cause."
showToc: true
---

A single-file HTML prototype for a flight-data dashboard had two bugs reported on the same day. An embedded aircraft image had stopped rendering, and the playback progress bar had stopped responding to clicks and drags. Neither one threw a visible error, and in both cases the symptom was nowhere near the cause.

## A base64 string missing one character

The dashboard showed blank space where the aircraft image should have been. CSS sizing looked fine - the box was there, just empty - so the first thing to rule out was layout. I rendered the page in headless Edge before and after the change that introduced the regression, which confirmed the box really was empty, not just mis-sized or clipped.

With layout ruled out, the next step was to stop guessing and compare data: pull the embedded `data:image/...;base64,` string out of the broken file and diff it character-for-character against the same image in the last known-good version.

```text
// Before (broken)  ...AAOY...
// After  (working) ...AA/oY...
```

One `/` was missing, and everything after that point in the string had shifted by one character. A single dropped character desynchronizes the rest of a base64 stream, so the decoder has nothing to recover from - the browser just renders nothing, with no console error to point at the problem. The fix was to copy the intact string back from the earlier version everywhere it was used.

## A click handler that threw before it ever ran

The second report was that a viewer couldn't drag the playback bar at all. My first instinct was to go read the seek logic in the real application this prototype was modeling - wrong move, since the bug was in the standalone prototype, not the production seek path. Reproducing the drag with synthetic mouse events in a headless browser showed playback wasn't starting in the first place, so the bar wasn't ignoring input - it was never getting initialized.

The cause was a leftover reference. A status hint element under the progress bar had been deleted from the markup in an earlier cleanup pass, but the setup script still looked it up by id and tried to toggle its visibility when the playback page opened:

```js
// Before: the element no longer exists, so this throws and aborts setup
$("follow-note").hidden = !isFollowing;

// After: the lookup and its now-unused CSS rule are both removed
```

`$("follow-note")` returned `null`, and setting `.hidden` on `null` threw immediately. That exception happened early enough in the initialization function that nothing after it ran - including the code that starts the playback clock. The bar looked frozen because, from the page's point of view, playback had never started.

## Outcome and takeaways

Both fixes were small once found - restore one string, delete one dead lookup - but neither failure produced anything to search for. A corrupted inline asset and a dead DOM reference both fail by doing nothing, not by complaining.

- When an embedded image renders blank, diff the encoded string against a known-good copy before touching CSS. Decoding failures are silent; they don't throw, they just produce nothing to draw.
- Before deleting a DOM element, grep the script for its id. A lookup against a removed element throws and can abort unrelated setup code that runs later in the same function.
- A UI that looks frozen rather than broken is often one exception into an initialization routine. Check the console and reproduce with scripted input before going back to read feature code that was never actually reached.
