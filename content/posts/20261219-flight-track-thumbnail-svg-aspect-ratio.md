---
title: "SVG Rendering Architecture - One Flight Track, Three Preview Shapes"
date: 2026-12-19
draft: false
tags: ["svg", "web-performance", "architecture", "dashboard"]
categories: ["Web Development"]
description: "A flight-replay dashboard needed small previews of each flight's track in three UI slots with three different aspect ratios. Building a flexible image pipeline for all three turned out to be solving the wrong problem - the shapes didn't need to differ."
showToc: true
---

A flight replay application needed small previews of each flight's track in three places: the dashboard, a hover popup in the flight picker, and the flight list page. The open question was whether to generate image files while preprocessing flight data, or draw the preview on demand each time it's needed - and hovering through a list can push that rate above 10 requests a second.

## Preprocess, but keep it vector

Drawing on demand means reading every sample of a flight's track on each hover, which is wasted work repeated at a rate that scales with how fast someone scrolls a list. A file generated once during preprocessing is a static asset a web server can serve and a browser can cache, so the request rate stops being the thing that matters.

SVG beats a raster format like PNG here because a flight track is just a path - a few kilobytes of vector data stays sharp at any size the UI asks for, where a raster image would need a size decided up front or a separate file per size.

Map tiles stay out of the per-flight file, though. Rendering OpenStreetMap tiles into a static image on the server runs straight into OSM's tile usage policy, which isn't built for generating one baked-in map image per flight at request volume. Whatever shows a basemap behind the track has to come from somewhere else.

## The aspect ratio problem

The three preview slots turned out to have three different shapes: roughly 3.7:1, 1.9:1, and 1.6:1. A single pre-rendered image with a map baked in can't fill all three without either cropping the track or leaving empty bands on the sides. Producing three separate images per flight would work, but it means reprocessing every flight again whenever a layout changes - and locks a design decision about box shapes into a batch job that's expensive to rerun.

The fix was mostly to stop needing three shapes. The widest slot, on the dashboard, got dropped entirely - there's already a large map with the full track sitting right next to it, so a second wide strip of the same flight was redundant. That left two slots close enough in shape to share one ratio instead of two:

```css
/* Before: two slightly different shapes */
.track-preview svg { aspect-ratio: 284 / 180; }
.side .mini-map    { aspect-ratio: 284 / 150; }

/* After: one shape, so one image per flight */
.track-preview svg,
.side .mini-map    { aspect-ratio: 16 / 9; }
```

One shape means one SVG per flight instead of a small matrix of shape variants, and no decision about which variant a given UI context needs.

## The large map is a different case

The dashboard's main map doesn't get the same treatment, and for good reason: it resizes with the window, draws start and end labels on the track, and has to keep the track clear of a button overlaid on top of it. A pre-rendered image can't adapt to any of that, so the browser draws it client-side from the same simplified track data used for the small previews.

A second option considered here was a WebGL viewer running in 2D mode, which would add zoom and pan the plain approach doesn't have. Plain SVG - a handful of map tiles placed as `<image>` elements with the track drawn as a `<polyline>` on top - gives up both, but starts rendering instantly with no viewer library to load. For a dashboard where the map is secondary to the data around it, and where "shows up fast" matters more than "pans smoothly," plain SVG won.

## Outcome and takeaways

This is a design decision, not yet built into the real application - it's reflected in a UI wireframe and was checked by reviewing headless browser screenshots of that wireframe, not by shipping the actual preprocessing pipeline or the client-side map renderer. The one-shape conclusion doesn't depend on the implementation to hold, though: it's a property of what the three UI slots actually needed, not of how the code ends up being written.

- Before designing a flexible image pipeline to serve several differently shaped slots, check whether the slots actually need to differ. Here, removing one redundant slot and nudging two close ratios together turned a three-shape problem into a one-shape one.
- A static asset's main advantage over rendering on demand is that request volume stops mattering - cheap to generate once, free to cache afterward. That trade only pays off if the thing being generated doesn't need to change per request, like a window resize or an overlay button would force.
- A simpler renderer that starts instantly can beat a more capable one that has to load first, if the UI context cares more about responsiveness than about the extra capability.
