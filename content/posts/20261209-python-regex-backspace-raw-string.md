---
title: "Python Troubleshooting - A Regex That Was Right Everywhere Except in the File"
date: 2026-12-09
draft: false
tags: ["python", "regex", "debugging", "code-generation"]
categories: ["Backend"]
description: "A regex that matched fine in a REPL test replaced nothing when it ran against the real file. The pattern was never wrong - a non-raw string had already turned \\b into a backspace byte before the regex ever saw it."
showToc: true
---

I needed to rewrite every font declaration in a generated Word document - `<w:rFonts .../>` elements inside the file's XML - to point at one typeface. The plan was a small post-processing step: load the XML, run a regex substitution, save it back. It ran without errors and changed nothing.

## A pattern that worked everywhere I tested it

I typed the same pattern into a throwaway Python shell against a sample string cut from the file, and it matched. That ruled out the regex itself, so I went looking in the wrong places next - whitespace differences between the XML as written and as re-serialized, whether the zip extraction step was mangling bytes. Both checked out fine.

What had actually produced the file on disk was a separate, one-off script - a patch script I'd written to inject the font-rewriting code into the converter's source file for me, by building the replacement as a string and writing it with `open(...).write(...)`. The bug was in that script, not in the regex and not in the target file.

```python
# the patch script's own source - this is what actually ran
new_code = 'text = re.sub("<w:rFonts\b[^>]*/>", fonts, text)'
```

In an ordinary Python string, `\b` is not two characters, backslash and `b`. It's one: a backspace, byte `0x08`. The patch script wrote that single byte straight into the converter's source file. The converter then compiled and ran a regex whose pattern argument contained a literal backspace instead of a word-boundary assertion - which can't match anything meaningful in a tag like `<w:rFonts`, so the substitution silently did nothing.

## Finding it

Diffing the generated code against what I thought I'd written looked identical in a normal editor, because most editors render a backspace as nothing, or as an invisible control character. What showed it was `cat -A`, which prints a visible marker for control characters:

```
$ cat -A converter.py | grep rFonts
text = re.sub("<w:rFonts^H[^>]*/>", fonts, text)$
```

`^H` is `cat -A`'s notation for byte `0x08`. The moment I saw that, the failure made sense: I had been testing the regex I intended to write, not the regex that was actually sitting in the file.

## The fix

```python
# before: an ordinary string, so \b becomes byte 0x08
new_code = 'text = re.sub("<w:rFonts\b[^>]*/>", fonts, text)'

# after: a raw string keeps the backslash as two characters
new_code = r'text = re.sub(r"<w:rFonts\b[^>]*/>", fonts, text)'
```

Two separate fixes, both needed. The patch script's own string literal has to be raw, so it doesn't eat the backslash while building the replacement text. The code it writes also has to build a raw string, because the regex pattern hits the same problem one layer down, once it's sitting in a real `.py` file being imported and run.

## Takeaways

- A regex that matches in a REPL test only proves the pattern is right. It says nothing about whether the bytes you think are in a file are the bytes actually there.
- When "this should work" doesn't, inspect the actual bytes before re-deriving the logic from scratch. `cat -A` (or `od -c`, or any hex-aware viewer) shows what a normal text view hides.
- Code that writes code is still code. Any string literal holding a regex pattern, a shell command, or another snippet of source needs the same escaping care the target language would need - twice, if two layers are involved.
