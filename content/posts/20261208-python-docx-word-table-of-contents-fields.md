---
title: "OOXML Troubleshooting - python-docx Has No Table of Contents API, So I Built the Fields by Hand"
date: 2026-12-08
draft: false
tags: ["python-docx", "ooxml", "word", "docx", "table-of-contents"]
categories: ["Backend"]
description: "python-docx can write headings and bookmarks, but there is no object called a Table of Contents. Getting Word's native, clickable, updatable TOC out of it means hand-assembling bookmarks, field codes, and a content control - and accepting that the page numbers are a placeholder until Word recalculates them."
showToc: true
---

I maintain a small internal tool that converts Markdown into `.docx` using `python-docx` - headings, tables, images, bold text, nothing fancy. The next ask was: add a cover page and a table of contents, the kind you get from Word's own References > Table of Contents button, where clicking an entry jumps to the heading and there's an "Update Table" option when a page shifts. I assumed there'd be a `document.add_toc()` or similar. There isn't. `python-docx` has no concept of a table of contents at all, because a Word TOC isn't a single object - it's four separate pieces of OOXML that only look like one feature because Word's UI glues them together.

## What Word's TOC actually is

Open a `.docx` with a real TOC in a zip viewer and you'll find:

1. **Bookmarks** on every heading - a `w:bookmarkStart` / `w:bookmarkEnd` pair with a unique name, so something can point at that exact spot in the document.
2. **Hyperlinks** in the TOC paragraph that target those bookmarks by name - what makes an entry clickable.
3. **Field codes** - `PAGEREF` for each entry's page number, and one `TOC` field wrapping the whole block - encoded as three runs: a `fldChar` of type `begin`, an `instrText` run holding the actual field instruction (`PAGEREF _Toc3 \h`), and a `fldChar` of type `separate`, followed by the cached display value, then a closing `fldChar` of type `end`.
4. **A content control** - a `w:sdt` element with `docPartGallery` set to `"Table of Contents"` - wrapping all of it. This is the part that makes Word draw the gray "Update Table" tab when you click inside it. Skip this and you get a TOC that looks right until the user tries to interact with it like one.

None of this is exposed by `python-docx`. You build it with `docx.oxml.OxmlElement` directly and splice the raw XML into the tree.

## Bookmarks: give every heading an address

```python
def add_heading(document, level, text, bookmark=""):
    paragraph = document.add_paragraph(style=f"Heading {level}")
    run = paragraph.add_run(text)
    style_run(run, bold=True)
    if bookmark:
        start = OxmlElement("w:bookmarkStart")
        start.set(qn("w:id"), bookmark.removeprefix("_Toc"))
        start.set(qn("w:name"), bookmark)
        end = OxmlElement("w:bookmarkEnd")
        end.set(qn("w:id"), bookmark.removeprefix("_Toc"))
        run._r.addprevious(start)
        run._r.addnext(end)
    return paragraph
```

Each heading gets a name like `_Toc1`, `_Toc2`, assigned in document order while I'm scanning the Markdown for `#`/`##`/`###` lines. The numeric `w:id` just has to be unique per bookmark - I reused the counter from the name instead of tracking a separate ID.

## The field triad, twice

A calculated field in OOXML is never just "the result." It's begin/instruction/separate/cached-value/end, because Word needs somewhere to store the last computed value so it has something to show before you ask it to recalculate. I used the same three helper calls for two different fields:

```python
def add_field_char(paragraph, kind):
    run = paragraph.add_run()
    run._r.append(run._r.makeelement(qn("w:fldChar"), {qn("w:fldCharType"): kind}))
    return run

def add_field_instruction(paragraph, instruction):
    run = paragraph.add_run()
    instr = run._r.makeelement(qn("w:instrText"), {qn("xml:space"): "preserve"})
    instr.text = instruction
    run._r.append(instr)
    return run
```

A page-number field for one TOC entry is `begin`, instruction `" PAGEREF _Toc3 \\h "`, `separate`, a plain run with the cached page number, then `end`. The footer's page number is the same four calls with instruction `" PAGE "`. The outer `TOC` field wraps the entire entry list the same way, instruction `r'TOC \o "1-3" \h \z \u'`. It's the same primitive at three different scopes - I just hadn't recognized it as one primitive until I'd written it three times.

## The page numbers are a lie, on purpose

Here's the part I'm not going to dress up: my code doesn't know what page a heading lands on. Real pagination depends on Word's layout engine - font metrics, margins, where a table happens to break - none of which exists at the time I'm generating the file. What I actually do is walk the Markdown source and bump a counter every time I hit a manual `---` page-break marker, then cache that estimate as the field's displayed value.

That's fine, because of one setting:

```python
settings = document.settings.element
settings.append(settings.makeelement(qn("w:updateFields"), {qn("w:val"): "true"}))
```

This tells Word to prompt "this document contains fields that may refer to other files - update now?" the first time it's opened, and accepting it recalculates every `PAGEREF` and the `TOC` field against the real, rendered layout. My estimate only has to be present, not correct - it's a placeholder for the gap between "file written" and "file opened in Word," and Word's own field engine overwrites it within one click. If a reader opens the file in something that doesn't honor `w:updateFields` - I haven't tested LibreOffice or Google Docs' import against this - they'd see my rough guess as the final number, which is a real limitation worth knowing about before you ship this to a non-Word audience.

## Wrapping it so the button shows up

Getting Word to treat the block as "a TOC" rather than "a paragraph with a field in it" means wrapping it in a structured document tag with the right gallery value, then moving the already-built paragraphs inside it:

```python
sdt = parse_xml(
    f'<w:sdt {nsdecls("w")}><w:sdtPr><w:docPartObj>'
    '<w:docPartGallery w:val="Table of Contents"/>'
    '<w:docPartUnique/></w:docPartObj></w:sdtPr><w:sdtContent/></w:sdt>'
)
content = sdt.find(qn("w:sdtContent"))
heading_paragraph._p.addprevious(sdt)
content.append(heading_paragraph._p)
for paragraph in toc_entry_paragraphs:
    content.append(paragraph._p)
```

Build the paragraphs first with `document.add_paragraph()` like anything else, then reparent them into the `sdtContent` element afterward. Order matters here only in the sense that the `sdt` has to be spliced into the document tree before you start moving its future children out of wherever `add_paragraph` originally put them.

## A smaller gotcha in the same change: fonts don't travel together

Separately, I extended the inline-formatting pass to handle `` `code` `` spans, not just `**bold**`, so fenced code blocks and inline code render in a monospace font. The non-obvious part: `run.font.name = "Consolas"` in `python-docx` only sets the Latin/ASCII typeface (`w:rFonts`'s `ascii`/`hAnsi` attributes). It does not touch `eastAsia`. Mix Korean text into a run styled that way and Word falls back to whatever the document's complex-script default is for the eastAsia range - not necessarily Consolas, and in my case not guaranteed to render the Hangul correctly at all. The fix was one explicit line pinning `eastAsia` back to the body font:

```python
run.font.name = "Consolas"
run._element.rPr.find(qn("w:rFonts")).set(qn("w:eastAsia"), "Malgun Gothic")
```

`rFonts` has independent slots per script range; setting one through the high-level `font.name` API leaves the others at whatever the style inherited. Anything that mixes CJK and Latin text in the same run needs to set the ones it actually cares about, explicitly, every time.

## Takeaways

- A Word feature that looks atomic in the UI is frequently several independent OOXML primitives Word's UI happens to coordinate. Before reaching for a library method that doesn't exist, check whether the "feature" is actually a bundle you can assemble from parts the library already exposes raw access to.
- The begin/instruction/separate/value/end field pattern is one primitive, reused for anything Word computes at open-time - page numbers, TOC entries, cross-references. Learn it once.
- Don't try to compute values a layout engine owns. Write a plausible placeholder, set `w:updateFields`, and let Word's own recalculation be the source of truth - but say so explicitly if the consumer might open the file somewhere that doesn't run that recalculation.
- `rFonts` has separate slots per script. Setting a font through a convenience API can silently leave CJK text on a different, unintended typeface.
