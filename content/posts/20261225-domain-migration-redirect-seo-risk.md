---
title: "Domain Migration - The Evidence That Talked Me Out of My Own Plan"
date: 2026-12-25
draft: false
tags: ["seo", "domain-migration", "http-redirects", "dns", "dmarc"]
categories: ["Web Development"]
description: "Moving a company site to its newer domain looked like a one-day redirect job. A study of over a thousand domain moves, reporting a median 304-day recovery for search traffic, is what talked me out of recommending it."
showToc: true
---

A company owned two nearly identical domains: an older one that served its website and held its search rankings, and a newer one that only redirected to it. New hires would soon get email addresses on the newer domain, and a website redesign was already in progress, so moving the site over at the same time seemed like the obvious move. The question was whether that could be done without losing the rankings. The domain names below are placeholders.

## Why running two sites was the wrong soft landing

The first idea was to keep the old site on the old domain and launch the redesign on the new one - a staged rollout that feels gentle. It isn't: both sites would carry the same company name and the same products, so they'd compete for the same searches and leave visitors guessing which one was current. That ruled out any plan with both domains live at once, which left four real options: redesign first and move later, move first and redesign later, do both on the same day, or don't move at all.

## What a move would actually involve

The core of a migration is a permanent redirect from every old page to the same path on the new domain:

```text
https://www.old-example.com/products/lims/
  -> 301 ->
https://www.new-example.com/products/lims/
```

The risk lives in the details around that one rule:

- **The existing redirect points the wrong way.** Browsers cache a 301 (permanent redirect) aggressively. After a domain swap, a returning visitor whose browser cached the *old* redirect could bounce between the two domains. Switching that redirect to a 302 (temporary) well ahead of the move lowers that risk.
- **A wildcard redirect catches too much.** Internal tools lived on subdomains of the old domain. Only the bare domain and `www` should redirect - a wildcard would have dragged those tools along for no reason.
- **A blind find-and-replace breaks email links.** The old domain appeared in roughly 300 website URLs, but also in contact email addresses that had to keep working on the old domain regardless of where the site lived.
- **Automation can publish things early.** A nightly job deployed the entire development branch whenever a new blog post appeared on it. Merging the redesign early, before the domain move was actually ready, would have published it overnight by accident.

## The evidence changed my answer

Google's and Naver's own migration guides (Naver is a major Korean search engine) agree on the mechanics: one-to-one 301 redirects, canonical tags on the new URLs, a fresh sitemap submitted for the new domain. Google states explicitly that a 301 doesn't lose PageRank, its measure of link value. Its own example for combining a redesign with a domain move is to move the domain first and change the layout afterward - the reverse of the order I'd been about to recommend.

Then I went looking for something that shows a redirect doesn't hurt *current* rankings during the transition, and found nothing that promises that. Both search engines warn of temporary fluctuations instead. [A study of 1,052 domain moves](https://salt.agency/?p=18880405) reported a median of 304 days to regain prior search traffic. About 27% recovered within 90 days; 13.9% hadn't fully recovered after three years. The study covers sites of every size, so it isn't a forecast for a small one - but it made my own earlier estimate of a four-to-eight-week settling period look far too optimistic.

## Outcome and what else turned up

The site owner weighed the risk against the reward and chose not to move. The redesign will launch on the old domain; the new domain keeps redirecting and becomes the email domain, nothing more. The decision, the rejected options, and the evidence behind them are now written down next to the project, so the same debate doesn't restart from zero in six months.

Checking the email side while I was there turned up something unrelated but worth fixing regardless: neither domain had a DMARC record, and the one Microsoft 365 tenant name I checked had no DKIM record either. Both help a receiving mail server trust that a message actually came from who it claims to - they should be in place before anyone starts using addresses on the new domain, migration or not.

## Takeaways

- **"No link value lost" isn't "no ranking lost."** PageRank is one signal among several; a migration can still cost you rankings even if none of it technically leaks away.
- **Search for evidence against your own plan, not just for it.** The number that actually settled this - a median 304-day recovery - only turned up once I went looking for something that would prove the move was safe and couldn't find it.
- **One failed search doesn't mean the document is missing.** I first reported that Naver had no migration guide. Its own sitemap listed one; I'd just searched the wrong way.
- **Email and website domains are separate decisions.** New hires needing addresses on the newer domain doesn't, by itself, force the website to move there too.
- **Write down the decision not to act.** Otherwise the same question gets re-litigated from scratch next quarter.
