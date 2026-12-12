---
title: "Session Security - The Row a Failed Login Doesn't Get"
date: 2026-12-11
draft: false
tags: ["authentication", "session-management", "database-design", "postgres"]
categories: ["Security"]
description: "Adding permanent login history to a login-token design looked like one extra column. It turned into two tables, because a failed login never gets a token to attach that column to."
showToc: true
---

A multi-tenant flight-data platform I'm designing login for needed one more requirement on top of "log the user in": keep a permanent record of every login attempt, success or failure, with the reason it ended. The obvious move was to add `is_success` and `exit_reason` columns to the login token table. That lasted about five minutes, because a failed login never creates a token. There's no row to add the columns to.

## A token is secret state, a login record is history

The token table already existed for active logins: a random key the server looks up on every request, with an expiry. It behaves like a cache entry - short-lived, secret, and only created on success.

A login record needs to behave like an audit log: permanent, created on *every* attempt including the ones that fail, and never deleted. Those are two different lifetimes wearing the same name, and trying to store both in one table forces one of them to be fake - either failed logins get a token-shaped row that was never really a token, or successful logins don't get a permanent record until someone remembers to write one on logout.

```text
Before
  login_session (in memory)      one row per active login

After
  login_token    (in memory)     secret key, expiry, FK to the attempt that created it
  login_attempt  (database)      is_success, exit_reason, ip_address, created_at, logout_at
```

The attempt table has no foreign key to the user table. Someone typing a username that doesn't exist is exactly the case this table exists to record, and that attempt still needs a row even though there's no matching user to point to.

## One column, two kinds of ending

`exit_reason` covers both failure modes (`wrong_password`, `unknown_user`) and the ways a successful session later ends (`user_logout`, `token_expired`). That's a wider column than a typical "reason" field, but splitting it into a failure-reason column and a separate end-reason column would mean every query that wants "how did this attempt resolve" has to check two columns and know which one is populated depending on `is_success`. One column, one `NULL`-until-resolved state, one place to look.

## Picking an attempt key without a race

The attempt's identifying key is a UTC timestamp plus three random letters - readable enough to eyeball in a log, random enough to avoid collisions across two attempts in the same millisecond. "Avoid" isn't "prevent," though, and the fix matters: insert the row and let a duplicate-key error trigger a retry with a fresh suffix, rather than checking whether the key is already taken and then inserting. Check-then-insert leaves a gap between the check and the insert where two concurrent login attempts can both see the key as free and then both try to claim it. Insert-and-retry doesn't have that gap, because the database's own uniqueness constraint is the thing deciding, not a query you ran a moment earlier.

## Restarts need their own exit reason

Tokens live in memory, so a server restart drops every active login without any of the normal logout paths running. Without a specific reason for that, an attempt left with an empty `exit_reason` is ambiguous - still logged in, or lost in a restart? The fix is a startup step that closes every attempt still marked open with `exit_reason = server_restart`. It's a small amount of code for a state that otherwise silently looks identical to "still active."

## Changing the duplicate-login rule along the way

The same pass also flipped how a second admin login is handled. It used to be refused outright if a token already existed. Now the newer login wins and the older token gets deleted. The reason is operational: a PC that crashes mid-session used to leave the account locked out until that stale token expired on its own, with no way for the admin to get back in sooner. The trade-off is that the first session now gets silently kicked the moment someone logs in a second time, with no warning shown on the screen that just lost its session - that's a real gap, and the fix for it (a visible "signed out elsewhere" notice, pushed to the losing session) isn't built yet.

## Outcome

This is schema and design work - the login feature itself isn't implemented yet, so none of this has run against real traffic. The split holds up on paper: the token table stays small and ephemeral, the attempt table grows forever and never needs to be fast, and neither one is forced to pretend to be the other.

## Takeaways

- If an event can happen without producing a success, don't store its history on the record that only success creates. Give the history its own table instead.
- A single status-reason column that covers both "why it failed" and "why it ended" is simpler than two columns that are each only sometimes populated.
- For a key that has to be collision-free under concurrency, insert and retry on a duplicate-key error. Checking availability first and inserting second always leaves a race window.
- In-memory state needs an explicit reason code for "the process restarted," or every record left open by a crash is indistinguishable from one that's still legitimately active.
