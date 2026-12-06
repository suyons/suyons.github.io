---
title: "NCP Troubleshooting - Writing a Manual Uncovered Months of Failed Backups"
date: 2026-12-06
draft: false
tags: ["ncp", "backup", "disaster-recovery", "mysql", "documentation"]
categories: ["Infrastructure"]
description: "Writing the backup chapter of an administrator manual for a client's LIMS meant checking the real backup console first. The schedule was configured correctly. Every job behind it had been failing for three months."
showToc: true
---

I was writing the backup and recovery chapter of an administrator manual for a client's laboratory information management system, running in a GMP-regulated environment where "we have backups" isn't a casual claim - it's something an auditor can ask to see evidence of. Before writing a word about the recovery procedure, I wanted to check the actual backup console instead of trusting the existing manual.

## Look at the evidence, not the schedule

The old manual described a daily early-morning incremental backup and a fixed retention period, and the operator confirmed that schedule from memory. Both statements were true as configuration. To get screenshots for the new manual, the operator logged into the cloud console directly, and the whole session stayed read-only - no backup triggered, no restore started, no setting changed.

The job history told a different story:

| Month | Jobs | Succeeded | Failed |
|---|---|---|---|
| First | 35 | 0 | 35 |
| Second | 35 | 0 | 35 |
| Third (first four days) | 4 | 0 | 4 |

Both the daily incremental and the weekly full backup had been failing, every single run, for just over two months. The restore screen's list of restore points was empty, and so was its file browser. A schedule that fires on time and a job that actually completes are two different claims, and the console only confirms the first one unless you go look at the job results.

## Report before writing

Writing a restore procedure at that point would have documented a safety net that might not exist. So the chapter stopped and the finding went to the operator instead of into the manual. The failed jobs had still transferred some data before erroring out, so partial recovery wasn't impossible to rule out entirely, but with 14-day retention and no successful job in over two months, the safe working assumption was that no usable restore point existed.

What I recommended instead of a restore procedure:

- Take a manual database dump and copy it off the server immediately, so there's at least one known-good point to fall back to while the backup service itself is being fixed.
- Open a support ticket with the cloud provider, including the specific error codes from the failed jobs - the console showed failures, not why.
- Check whether any other backup mechanism exists outside this service, in case something else was quietly covering the gap.
- Confirm an actual successful job - not just a scheduled one - before writing the restore chapter for real.

## Outcome and what's still unverified

The root cause of the failures was still open when the session ended - I don't know yet whether it's a quota issue, a permissions change, a configuration drift, or something on the provider's side, and I haven't seen the actual error codes from the job history to narrow it down. Whether any of the partially-transferred data from the failed jobs is recoverable is also unconfirmed; that would need the provider's support to answer, not anything visible from the console.

## Takeaways

- A configured schedule is not a backup. The console can confirm a job *ran* on schedule without ever confirming one *succeeded* - check the job results, not just the cron-equivalent.
- In a regulated environment, "we have backups" is a claim that needs evidence behind it, not operator memory of what was set up once.
- Set an alert on backup job failure. The alternative is someone finding out by accident, months later, while writing unrelated documentation - which is a bad way to learn your retention window has already run out on every failed job.
- Read-only inspection is worth the discipline even under time pressure. Confirming the problem didn't require risking a live backup or restore operation on a system already in a bad state.
