---
layout: post
title: "I Fell in Love with Coding Again"
permalink: /post/i-fell-in-love-with-coding-again/
read_time: 3
tags: ["Craft"]
image: /assets/og/i-fell-in-love-with-coding-again.png
description: "Why working with LLMs made coding fun for me again — talking through ideas, validating them fast, and two examples that made it click."
---

I didn't expect to say this, but I fell in love with coding again.

I kept hearing people say that LLMs had taken the fun out of coding. I get it. Sometimes it feels like you're directing someone else. But lately I've been having a blast talking through an idea with Codex CLI and trying it out while it's still fresh in my head.

Two very different projects brought that home for me.

**1) Triaging a Wrong Alert**

We had an alert that kept firing after a system re‑sync. The root cause turned out to be stale state left behind from an earlier lifecycle step. The first pass through logs and code didn't reveal that. I asked the LLM where the alert is triggered, then narrowed it with follow‑ups: "What data drives this alert?" and "Where else could that state be cached or persisted?"

That pointed me to an initial fix (cleanup at the source). But the deeper issue was that the same state was also stored elsewhere. With more focused questions, the LLM helped me track those paths and add the cleanup there too.

*I knew what the system was supposed to forget after a re-sync. Once I asked where else we kept that state, the fix was straightforward.*

**2) Rebuilding a Legacy UI From Figma**

I plugged Figma MCP into Codex CLI and asked it to build a modernized UI. With broad instructions, it "worked," but it missed a lot of visual and interaction details. I tried to patch it piecemeal and it wasn't great. I reset and changed my approach.

I built a mental model of each component and broke the work into steps. I asked it to implement one component at a time, then added hooks and actions for each piece. That was the turning point. The final output was so good I surprised myself. It still took a couple of days, but I never felt stuck. I mostly worked via the CLI and used the IDE to review diffs.

## What's Changed for Me

I used other tools (and even vibe‑coded a few personal apps) but it didn't feel the same. What brought back the energy was using LLMs for the stuff I used to procrastinate: creating Jira tickets with proper details, writing commit messages, updating branches, automating the repetitive chores. That work now happens faster and more consistently, and I can focus on the actual problem. That makes me happy.

It also doesn't really matter which tool you use — Codex, Claude, or anything else — go with what fits your workflow and what your company can support. I use Codex at work and Cursor for personal projects.

## A Simple Workflow That Helped Me

1. Know the system and ask precise questions.
2. Break tasks into steps and validate each step.
3. Use automation for the boring, high‑friction parts.

A couple of days working on a UI, mostly in a terminal, and I never felt stuck. That's the part I didn't expect.

*You can read the follow-up on turning that workflow into repeatable [Codex Skills]({% post_url 2026-02-17-codex-skills %}), and a later post on the same shift — chores I used to put off, now just done — in [Doing the Right Thing, Fast]({% post_url 2026-04-25-doing-the-right-thing-fast %}). For reviewing the tests an LLM writes, see [Are These AI-Generated Tests Good?]({% post_url 2026-02-28-reviewing-ai-generated-tests-istqb-framework %}).*
