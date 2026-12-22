---
layout: post
date: 2026-10-18 12:00:00 -0700
title: "Paper TL;DR: LoCoMo — How Good Is Your Agent's Memory, Really?"
permalink: /post/paper-tldr-locomo-long-term-memory-benchmark/
description: "A TL;DR of the LoCoMo benchmark (Maharana et al., 2024) for very long-term conversational memory — what it tests, what it found, and how I used it on VaultMem."
series: paper-tldr
series_order: 4
tags: ["Research", "Agent memory"]
read_time: 4
image: /assets/og/paper-tldr-locomo-long-term-memory-benchmark.png
---

**Paper:** Maharana et al., [*Evaluating Very Long-Term Conversational Memory of LLM Agents*](https://arxiv.org/abs/2402.17753) (ACL 2024)

**TL;DR:** LoCoMo tests what an assistant remembers across months of conversation. Some questions need a single detail. Others need clues from several different chats.

Say I mention moving to Norfolk in one chat and starting a new job in another. If I ask whether I moved before I started the job, the assistant needs both dates.

## What's in the benchmark

Most chat benchmarks are a few turns long. LoCoMo conversations run for **dozens of sessions and hundreds of turns**, spread over simulated weeks and months. The authors generated them with LLM agents that each had a persona and a timeline of life events, then had people review and fix them so the conversations stay consistent. Some turns include shared images, too.

On top of the conversations they built three tasks: answering questions, summarizing events, and generating responses. The question-answering part is the one I care about, and its categories are what make it useful:

- **Single-hop** — one fact from one place in the history.
- **Multi-hop** — needs to connect facts from different sessions.
- **Temporal** — when did something happen, or what happened before or after.
- **Open-domain** — combine the conversation with general knowledge.
- **Adversarial** — questions about things that *never* happened, where the right answer is "that wasn't mentioned."

{% include diagrams/locomo-benchmark.html %}

## What they found

Even with long context windows or [retrieval-augmented generation](/post/paper-tldr-retrieval-augmented-generation/), models trail human performance by a wide margin. Retrieval helps, but the hard categories stay hard — especially reasoning about time and resisting the urge to make up answers to adversarial questions. Bigger context alone doesn't fix it.

## How I used it

My first test for [VaultMem](/series/#vaultmem) used 18 memories I'd written myself. It did well. I wanted to see what happened when somebody else wrote the questions. [On a sample of LoCoMo questions](/post/vaultmem-part-2-multimodal-temporal-backends/), VaultMem did best when it had to find one fact. It struggled most when it had to find several clues. If the search only turns up the move, there's no way to tell which came first.

## The takeaway for builders

1. **Test against data you didn't write.** A memory system always looks good on its author's examples.
2. **Score by category, not just overall.** "85% accurate" hides that temporal and multi-hop questions might be failing.
3. **Measure the "I don't know."** A memory that confidently invents a past is worse than one that admits a gap.

Earlier in the series: [six papers on AI memory](/post/paper-tldr-six-papers-on-memory/), [Hopfield Networks Is All You Need](/post/paper-tldr-hopfield-networks-is-all-you-need/), and [Complementary Learning Systems](/post/paper-tldr-complementary-learning-systems/). Next in the series: [Memory as Asset](/post/paper-tldr-memory-as-asset/), on who should own an agent's memory.

[*Recall@k*](/post/agent-memory-glossary/#recall-at-k) and [*MRR*](/post/agent-memory-glossary/#mrr), the usual ways to score retrieval, are explained in the [agent memory glossary](/post/agent-memory-glossary/#measuring-it).
