---
title: "Data Visualization Architecture - The Precomputed Algorithm Nobody Needed"
date: 2026-12-09
draft: false
tags: ["typescript", "architecture", "real-time", "refactoring", "simplification"]
categories: ["Web Development"]
description: "A flight-replay viewer painted aircraft skins using stress results computed once at import time. Porting that computation into the browser so it would react to new data turned into overbuilt code before I noticed the actual requirement didn't need any of it."
showToc: true
---

A flight-replay viewer paints an aircraft's skin using finite-element stress results tied to vertical load factor (Nz, measured in g). There's one stress file per load factor - say 3g, 5g, 7g - and an admin can add or remove them. The bug report was simple: change the stress files, and flights already in the system keep showing the old colors. The importer had baked its decision in at import time, so nothing downstream of that moment could see a later change.

## The fix I almost shipped

The importer's original logic made sense for what it was built to do: smooth the whole flight's Nz series, apply hysteresis so a value hovering near a threshold doesn't flicker between two stress cases, work out the time interval for each load case across the flight, and store those intervals with the flight record.

Making that reactive to a changed file list looked, at first, like it needed to move: a new server endpoint serving the full Nz series, a port of the interval-finding algorithm into the browser, a cross-fade between neighboring intervals during playback. I wrote all of it. It worked - produced identical intervals to the original importer across every test flight I ran it against.

```ts
// before: find the precomputed interval for the current playback position,
// then blend between the two nearest ones
export function femBlend(
  intervals: FemInterval[] | undefined,
  s: number,
  mode: FemMode,
): FemBlend
```

## What the requirement actually said

Re-reading the original ask, it was one sentence: show the stress case that matches the aircraft's current Nz, using whatever stress cases are configured right now. Nothing in that sentence asked for history, smoothing, or a fade between two states. And none of it was needed, because the playback stream already carries the current Nz on every frame - there's no "whole flight" to search ahead of time, just the value arriving right now.

```ts
// after: the largest load factor at or below the current Nz
// (cases are sorted ascending, so the last one that still qualifies wins)
export function femCaseAt(
  cases: FemCaseDef[] | undefined,
  nz: number | undefined,
  mode: FemMode,
): FemCaseDef | null {
  if (mode === "off" || nz === undefined || !cases) return null;
  let found: FemCaseDef | null = null;
  for (const c of cases) if (c.loadFactor <= nz) found = c;
  return found;
}
```

I deleted the endpoint, the ported interval search, and the cross-fade logic along with it. Specifically gone: the smooth fade between two stress cases near a threshold (color now switches the instant Nz crosses it, so a value sitting right at 3g can flicker between two colors - a small hysteresis margin on the client would fix that if it turns out to matter in practice); the stress entries in the jump-to-event list; and the interval markers that used to sit on the Nz graph. All of it existed to support a search over precomputed intervals that no longer exist.

## A second, smaller fix that fell out of the same change

The stress files were named by an invented identifier that encoded the load factor - "C3" for the 3g case - shared across a JSON manifest, a filename, and a lookup in the code. It only worked because every aircraft model in the system happened to use non-overlapping identifiers; another model's 3g case would also resolve to "C3," and only a separate per-model folder kept the wrong model's stress colors from ever getting painted onto the wrong aircraft.

```jsonc
// before: an invented id has to agree across three places
{ "id": "C3", "label": "3G", "nzRef": 3.0, "nzMin": 2.5, "nzMax": 3.5, "file": "cases/C3.bin" }

// after: the lookup key is the value itself
{ "loadFactor": 3, "file": "3.0.bin" }
```

The server already stored uploads keyed by model and load factor. Using the same two keys in the browser removed the invented id entirely - there was nothing left for it to drift out of sync with.

## What's confirmed and what isn't

Type checks, lint, and a small script asserting the threshold-selection logic all pass. I have not opened this in a browser - no browser automation in this workflow - so the actual visual behavior, including whether the flicker at a threshold is as distracting as it sounds, is unverified by eye. One gap outside the code: the colors still come from static placeholder stress files, not real uploaded data, because the stress file format wasn't finalized when this shipped.

## Takeaways

- Before porting an algorithm to a new place, check whether the requirement that justified the original algorithm is still the requirement you're building for. Reproducing the old output exactly proves the port is correct - it doesn't prove the port, or the thing it ports, is still needed.
- Precomputed results go stale the moment the input they were computed from can change after the fact. If recomputing at read time is cheap - and "look up the matching entry in a short sorted list on every frame" usually is - that beats keeping a cache in sync.
- Name a data file by the keys you actually look it up with. An invented identifier is one more place for two systems' understanding of "which one is this" to quietly disagree.
