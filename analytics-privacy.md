---
layout: default
title: Analytics privacy
permalink: /analytics-privacy/
description: "How Avinash Gosavi measures article and NetConfig activity, how optional Google Analytics works and how to change your choices."
---

<div class="post-content" markdown="1">

# Analytics privacy

I use daily counts to learn which articles are useful and whether people try [NetConfig](/netconfig/). You can read, explore and download files with analytics blocked. Turn on Global Privacy Control or Do Not Track before loading a page to skip these counters. Offline copies send no analytics.

## Exclude this browser

You can turn off both counters for [this blog](/analytics-settings.html) and the [research log](https://slm.aag1091.com/analytics-settings.html). Choose **Exclude my visits** on each site. Each stores a yes/no preference in this browser. Repeat this on other devices or after clearing site data. Existing counts stay in the reports.

## Optional Google Analytics

I also use Google Analytics 4 on www.avinashgosavi.com and slm.aag1091.com to compare visits and activity with my independent counts. Each site asks separately. **Allow** loads the Google tag and permits analytics cookies. **Decline** keeps Google Analytics off. You can change your choice using Google Analytics settings at the bottom of the page. If your browser sends Global Privacy Control or Do Not Track, both systems stay off and the prompt stays hidden.

The choice is stored in local storage on that site. If you allow Google Analytics, Google can process cookie identifiers, device and browser information, network requests, page views and activity. I request a 90-day cookie lifetime and disable Google signals and ad personalization in the tag. I send page paths without query strings or fragments in the configured page view. Google Analytics may also measure interactions automatically. Turning it off stops future measurement on this site and clears its Google Analytics cookies. Past reports remain.

The optional tag also counts engagement, file clicks, browser receipts and outbound clicks after consent. Google Analytics can group events into users and sessions. The independent counts below have no visitor IDs and include visits without Google Analytics consent, so totals will differ.

## What the independent counter counts

- **Opens** count a visible page load on articles, the NetConfig benchmark, the research log or the four-model dashboard. Reloading can count again.
- **Engagement** means at least 20 seconds visible plus a keyboard, pointer, touch or wheel interaction. On the dashboard, using a button or changing a selection counts instead. No text, key values, pointer coordinates or choices are sent.
- **Likely automation** counts visible loads separately when the browser identifies itself as a crawler or automated tool. The classification happens in the browser. Other opens without engagement remain unclassified. Bots without JavaScript can be missed.
- **Files** count clicks on selected NetConfig files. For ordinary CSV and ZIP downloads handled by the page, I also count when the browser receives the file. Text previews and modified clicks only count as clicks. I cannot tell whether a file was saved, opened or used.
- **Outbound clicks** count links to NetConfig resources on GitHub and Hugging Face by category. I cannot see what happens after you leave.

## How independent counts are stored

The browser sends a fixed page label or resource category and an event type to a Google Apps Script counter. It omits credentials, referrers, URL parameters and fragments. The counter stores totals by Pacific calendar day in a private project. On the first accepted event of a new day it removes totals older than the 45-day window. If collection stops, the last totals remain until cleanup resumes.

The independent counter uses no analytics cookies, visitor IDs, device fingerprints or session recordings. Its report contains no IP addresses, raw user agents or individual browsing histories. Hosting providers still process ordinary network requests, including IP addresses, to serve pages and handle events. See the [Google privacy policy](https://policies.google.com/privacy) and [GitHub privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

Counts are approximate. A page can be left open, a bot can mimic interaction and a reader can block the counter. A visit across midnight can put the open and engagement on different days.

</div>
