---
title: "Automation Reliability - A Failed Script Edit Published a Duplicate Blog Post"
date: 2026-12-06
draft: false
tags: ["automation", "idempotency", "python", "browser-automation", "ci-safety"]
categories: ["DevOps"]
description: "A browser-driving script that published to a company blog chained an edit step to the publish step in one command. The edit failed silently, the publish step ran anyway with stale content, and an already-published article went out a second time."
showToc: true
---

I'd automated publishing to a company blog with a script that drives a browser: fill in the title and body, hit publish, confirm the result. The first post worked. For the second, the script needed small edits - different title, different body, same shape - so I sent the edit and the live run as one command, the way you'd chain two steps that obviously belong together.

## What went wrong

The edit failed partway through - a selector or a string replacement didn't match, I don't remember which - and the script file was left exactly as it was for the first article. The run step didn't know that. It only knew it had a `publish` flag, so it went ahead:

```bash
# Before: the publish runs whether or not the edit worked
python edit_script.py
python publish_post.py publish
```

The result was the first article, title and body identical, published a second time, this time without tags because that part of the edit never landed either. Two commands, one of which quietly didn't do its job, and nothing in between checked that the first had actually succeeded before the second treated its output as ready.

Search engines can flag near-identical pages on the same domain as duplicate content, which is bad for both copies, not just the new one. Deleting a live post is permanent, and I didn't want an automated script making that call, so I reported the duplicate to the blog owner instead of deleting it myself. They removed it.

## The fix: stop trusting the chain, then stop needing to

The immediate fix was procedural - split every step that used to be bundled:

1. Edit the file with a tool that fails loudly if the edit doesn't apply, instead of one that silently leaves the file unchanged.
2. Parse-check the edited script before running it.
3. Run a preview mode that fills in the editor without publishing, so the content can be read back before it's live.
4. Only then, as its own separate command, publish.

That removes the specific mistake, but it still depends on whoever runs the script remembering to go through all four steps every time. The actual fix was to stop relying on that and make the irreversible step check the world before it acts:

```python
# After: irreversible actions check the world first
if mode == "publish" and draft_title in published_titles_from_rss():
    raise SystemExit(f"already published: {draft_title}")
```

The blog's own public RSS feed already lists every live title. Reading it costs one HTTP request and adds a guard that doesn't care why the title would be a duplicate - a bad edit, a retry after a timeout, running the wrong file twice. Any of those now hit the same exit instead of a second live copy.

## Outcome and what's still unverified

The second article went out correctly on retry, with category, tags, and link cards confirmed on the logged-out page. Two more posts went out after that without a preview run, at the owner's request, and the RSS guard reported no repeated titles for any of them. I haven't tried to break the guard on purpose - it compares exact title strings, so a draft retitled between runs would slip past it, and I don't know how it behaves if the RSS feed itself is slow or briefly unavailable at publish time.

## Takeaways

- Never chain a step that might fail silently to a step that can't be undone, unless the second step strictly depends on the first succeeding - and if it does, use `&&`, not two independent commands that happen to run back to back.
- A tool that fails loudly on a bad edit is worth more here than a smarter retry: the bug was a silent no-op, not an error anyone saw.
- Better than disciplined operators is a publish step that refuses to repeat itself. Checking the blog's own public feed before publishing is cheap and doesn't depend on anyone remembering the procedure.
- Don't let an automated script delete a live page on your behalf just because it noticed the problem. The script can refuse to make a mistake; letting the owner undo one already in production is a different kind of action and deserves a human in the loop.
