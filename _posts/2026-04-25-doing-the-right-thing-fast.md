---
layout: post
title: "Doing the Right Thing, Fast"
permalink: /post/doing-the-right-thing-fast/
read_time: 3
tags: ["Engineering at work", "AI tools"]
image: /assets/og/doing-the-right-thing-fast.png
description: "Cleaning up after deprecating the first Catalyst Cloud Monitoring: splitting it into focused work streams and shipping it all in two weeks with AI help."
---

We recently deprecated the initial version of Cisco Catalyst Cloud Monitoring. That means the code that drove it — onboarding flows, device-specific paths, integrations that only existed for those devices — needed to go.

I know how this usually goes. You open a file to delete one thing and find three other places that depend on it. There's a feature to ship, so the cleanup waits. Six months later you're still working around code you meant to delete.

This time was different.

## What We Actually Did

I split the cleanup into 20-25 focused work streams. A few people helped with specific areas, but most of it was mine. Over two weeks, every stream went through the same cycle: identify what to remove, make the change, review it carefully, test, and move on.

{% include diagrams/right-thing-fast-cycle.html %}

I used the Meraki developer tools team's **jira-to-PR skill** to get each ticket ready for review. That saved time on every pass.

That work is now fully deployed to production. No errors. The legacy load is gone.

## Where Codex Fit In

Codex handled the mechanical side of each stream — finding the right call sites, generating the deletions, updating the ripple effects across the codebase. I've been here since inception, so I know this code well. That matters. A new person would have needed more time to build the mental model before they could trust what was being removed. My 4.5 years gave me the confidence to move fast without second-guessing.

I went through every diff in VS Code. When a deletion surprised me, I asked Codex to explain it in plain English, then checked that explanation against the code.

## The Shift I Keep Coming Back To

What I used to put off, I now just do.

I still had to decide what was safe to remove, review each change, and test it by hand. The difference was how little time I spent finding the same pattern in yet another file.

I'm writing less code than I used to. But I'm seeing more of my intentions land exactly as I wanted them to. That's a trade I'll take every time.

---

*Read about how I approach repeatable workflows in Codex: [Codex Skills: Baking Your Workflow Into the Tool]({% post_url 2026-02-17-codex-skills %})*

*Related: [Are These AI-Generated Tests Good?]({% post_url 2026-02-28-reviewing-ai-generated-tests-istqb-framework %}) — a repeatable way to review the tests an LLM writes.*
