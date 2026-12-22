---
layout: default
title: Analytics privacy
permalink: /analytics-privacy/
description: "What Avinash Gosavi counts on articles and NetConfig, how to opt out, and why anonymous activity counts cannot identify individual readers."
---

<div class="post-content" markdown="1">

# Analytics privacy

I use daily counts to learn which articles are useful and whether people try [NetConfig](/netconfig/). You can read, explore and download files with analytics blocked. Turn on Global Privacy Control or Do Not Track before loading a page to skip these counters. Offline copies send no analytics.

## What counts

- **Opens** count a visible page load on articles, the NetConfig benchmark, the research log or the four-model dashboard. Reloading can count again.
- **Engagement** means at least 20 seconds visible plus a keyboard, pointer, touch or wheel interaction. On the dashboard, using a button or changing a selection counts instead. No text, key values, pointer coordinates or choices are sent.
- **Likely automation** counts visible loads separately when the browser identifies itself as a crawler or automated tool. The classification happens in the browser. Other opens without engagement remain unclassified. Bots without JavaScript can be missed.
- **Files** count clicks on selected NetConfig files. For ordinary CSV and ZIP downloads handled by the page, I also count when the browser receives the file. Text previews and modified clicks only count as clicks. I cannot tell whether a file was saved, opened or used.
- **Outbound clicks** count links to NetConfig resources on GitHub and Hugging Face by category. I cannot see what happens after you leave.

## How data is handled

The browser sends a fixed page label or resource category and an event type to a Google Apps Script counter. It omits credentials, referrers, URL parameters and fragments. The counter stores totals by Pacific calendar day in a private project. On the first accepted event of a new day it removes totals older than the 45-day window. If collection stops, the last totals remain until cleanup resumes.

I use no analytics cookies, visitor IDs, device fingerprints or session recordings. My report contains no IP addresses, raw user agents or individual browsing histories. Hosting providers still process ordinary network requests, including IP addresses, to serve pages and handle events. See the [Google privacy policy](https://policies.google.com/privacy) and [GitHub privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

Counts are approximate. A page can be left open, a bot can mimic interaction and a reader can block the counter. A visit across midnight can put the open and engagement on different days.

</div>
