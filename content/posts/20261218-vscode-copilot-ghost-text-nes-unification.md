---
title: "VS Code Troubleshooting - When Ghost Text Disappears but Copilot Still Works"
date: 2026-12-18
draft: false
tags: ["vscode", "github-copilot", "debugging", "developer-tools"]
categories: ["Developer Tools"]
description: "GitHub Copilot's inline ghost-text suggestions stopped appearing in Markdown files in VS Code, on an account that otherwise looked completely healthy. The real lead was in the extension's own logs, not the obvious suspects."
showToc: true
---

GitHub Copilot's gray inline suggestion - the "ghost text" that appears as you type - had stopped showing up in Markdown files in VS Code, on a paid plan that otherwise looked healthy in every visible way. The obvious suspects all turned out innocent, and the actual lead was buried in the extension's own logs and code, not in settings.

## Ruling out the obvious

The account was signed in, the subscription showed as active, and Copilot requests were visibly succeeding elsewhere. Markdown was also explicitly enabled in user settings:

```jsonc
"github.copilot.enable": {
    "markdown": true
}
```

So this wasn't a permissions problem, and it wasn't a language filter silently excluding Markdown either. Both of those are the first things worth checking, and both checked out clean, which meant the fault was somewhere less obvious.

## What the logs didn't contain

Copilot ships two different kinds of inline help: classic ghost-text completions, and next-edit suggestions (NES), which predict and preview your next change rather than complete the current line. The extension's own logs showed a steady stream of requests - but every single one of them was a next-edit request. Across every day I checked, there wasn't one classic ghost-text completion request logged.

That distinction mattered more than it first looked like it would. Suggestions weren't coming back empty or getting rejected - the classic provider was never being asked in the first place. A feature that fails leaves a trace in the logs. A feature that's been silently switched off leaves none, and the absence itself was the actual clue.

Reading through the bundled extension code explained why: a "unification" flag, set by VS Code itself rather than by any user-facing Copilot setting, decides whether the classic ghost-text provider runs at all. The account had been placed into an experiment that routes both next-edit and ghost-text suggestions through one combined model, and while that model is active, the classic provider is disabled outright. That also means the problem was never specific to Markdown - it just stood out there, plausibly because the combined model suggests less aggressively for prose than for code. That part is a guess, not something I could verify from the logs.

## The fix

Opting back into classic ghost text takes one user setting, and the extension honors it over the experiment:

```jsonc
// Keeps classic ghost text on; the unified NES model otherwise disables it.
"github.copilot.chat.advanced.inlineEdits.unification": false
```

## Outcome and takeaways

The setting is in place, but as of writing it hadn't yet been confirmed working - that needs a window reload and some real typing in a Markdown file to watch for ghost text actually reappearing. Treat the diagnosis as well-supported, not proven: I'm confident in the mechanism because it's right there in the extension's code, but I haven't yet watched the fix work.

- When a feature goes quiet with no errors, check whether it's being *called* at all before assuming it's failing silently. A request log with nothing matching the feature you're debugging is itself the finding.
- Client-side experiment flags can override visible user settings without saying so anywhere in the UI. If a feature your settings should enable just isn't running, look for an experiment or rollout flag the extension reads internally, not another trip through your own settings file.
- A symptom narrowed to one file type doesn't mean the cause is specific to that file type. Confirm the scope before you let it bias where you look.
