---
title: "Next.js Troubleshooting - 27 Intervals, One Off by a Sample, and a Window That Wasn't There"
date: 2026-12-01
draft: false
tags: ["nextjs", "nestjs", "server-side-rendering", "floating-point", "data-migration"]
categories: ["Web Development"]
description: "Porting a flight-replay viewer's load-factor graph and FEM overlay into Next.js and NestJS passed every type check and lint rule, but still hid a floating-point tie in the ported numeric code and a server-side rendering crash from a module that starts a 3D engine on import."
showToc: true
---

I ported three features from a plain JavaScript flight-replay viewer into a Next.js and NestJS application: a bottom graph of Nz (vertical load factor, in g), a colored overlay on the aircraft model driven by finite element method (FEM) load cases, and the server-side preprocessing behind both. Type checks and lint were clean. The user who asked for it still couldn't see the new bottom bar.

## Checking a ported algorithm against the original, not just the types

The preprocessing step finds the time intervals where a smoothed Nz signal crosses fixed g thresholds (2.3g and 2.5g in this dataset). I ran the original Python version and the new TypeScript port on the same raw recordings and diffed the intervals instead of trusting that a faithful-looking rewrite behaves the same. On the first file, Python found 27 intervals; one of the TypeScript ones started a sample early - 0.125 seconds, at the dataset's sample rate.

The mismatches weren't random. Every one of them landed on a sample where the moving average sat exactly on the threshold, 2.3g or 2.5g on the nose. That's a floating-point tie, not a logic bug: whichever side of `>=` vs `>` the comparison rounds to on an exact tie, Python's and TypeScript's floating-point arithmetic don't have to agree on which side "exactly equal" actually falls. A unit test built from hand-picked numbers would very likely never happen to land on one of these exact ties. Running both implementations against the same real recordings did. I replaced the one-off comparison script with a permanent test that keeps checking it.

## A legend component that ran its 3D engine on the server

The first version of the port was committed after `tsc` and lint passed, but before anyone had actually loaded the page. When the user reported that nothing new had shown up, loading it myself turned up two server-rendered routes failing with HTTP 500 and `window is not defined`.

The cause was a legend component that statically imported a module responsible for initializing the 3D rendering engine. That module runs its setup code the moment it's imported - which is fine in the browser, and fatal during server-side rendering, where there's no `window` to initialize against. A static `import` at the top of a file runs at module-load time regardless of which environment loads the module; Next.js happily loads it during SSR too.

```ts
// Before: runs the module's top-level code during server rendering too
import { loadFemData } from "./femShading";

// After: the import - and the engine-initializing code inside it - only runs in the browser
useEffect(() => {
  import("./femShading").then(({ loadFemData }) => loadFemData());
}, []);
```

Moving the import into a `useEffect` means it only ever executes client-side, after mount. Loading the real page - not just a passing `tsc` - is what actually surfaced this; there's no type-level distinction between "runs during SSR" and "runs in the browser" for a module that behaves identically either way until it executes.

There was a smaller design gap alongside the crash: the play, speed, and time-slider controls were still tucked into a side panel that only appeared once a flight was selected, rather than living in the always-visible bottom bar next to the new graph. I moved them into that bar and checked the result in a headless browser against real flight data - which confirms the bar renders and the controls respond, not that the layout reads well on a real screen, since I don't have visual review in this workflow.

## Backfilling old data without re-importing it

Flights that had already been imported before this change were missing the new graph and FEM-interval data, since that metadata hadn't existed yet at import time. Re-importing everything wasn't necessary - only that derived metadata was missing - so a one-off script recomputed it from each flight's already-stored raw recordings and rewrote just the report JSON.

Before writing anything, a dry run checked, for all 18 existing flights, that the recomputed chunk count, start time, and duration matched what was already stored, and that takeoff and landing events came out unchanged. Only after that passed did the script write the new graph and interval data - no new chunks, no other database changes.

## Takeaways

- When porting numeric code between languages, diff the output against the original on real data, not synthetic test cases. Exact threshold ties are the kind of edge case hand-picked test inputs tend to miss entirely.
- A module that runs environment-dependent setup code at import time will run that code in every environment that imports it, including the server during SSR. Defer the import - not just the call - to where the environment is actually guaranteed.
- Before backfilling derived fields over existing records, dry-run it and verify the fields that are supposed to stay untouched, not only the ones you're about to write.
