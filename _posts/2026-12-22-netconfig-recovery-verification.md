---
layout: post
date: 2026-12-22 08:00:00 -0800
title: "NetConfig and the outage a self-ping couldn't clear"
permalink: /post/netconfig-recovery-verification/
description: "Avinash Gosavi (aag1091) reviews 432 NetConfig decisions across four open models. Why did a tablet pinging itself count as evidence of recovery?"
tags: ["AI", "Networking", "Open source"]
---

Two vendors at a night market are trying to take orders. Their tablets have been fighting over the same IP address. You've picked the right fix. Before you leave, one tablet can ping itself. Would you close the ticket?

My model would have picked that check. I moved the answers around three times. It picked the self-ping every time.

I'm Avinash Gosavi (aag1091). I built [NetConfig OpenEnv](/netconfig/) to put small models in front of the kinds of decisions a network administrator makes on a shift. The question I found most revealing was **what would convince you the fix worked?**

## A one-decision lead hid a weakness

NetConfig Qwen3-4B picked the right answer 86 times out of 108. Qwen2.5-1.5B Instruct got 85. Split those scores by stage and you can see where the smaller model earned its keep.

| Model | Diagnose | Respond | Verify | Total |
|---|---:|---:|---:|---:|
| NetConfig Qwen3-4B | 31 | 30 | 25 | 86 |
| Qwen2.5-1.5B Instruct | 31 | 26 | 28 | 85 |
| Qwen3-4B | 26 | 25 | 19 | 70 |
| SmolLM2-360M Instruct | 12 | 10 | 9 | 31 |

Each stage had 36 decisions. On recovery verification, NetConfig scored **69.4%** against **77.8%** for Qwen 1.5B. I matched each incident and answer order. Both models got 20 right. Qwen alone got eight right, NetConfig alone got five right, and both missed three.

Ten of NetConfig's eleven verification misses came after it had selected the right diagnosis and response. I went back through the [paired decisions](/assets/netconfig/recovery-audit.csv) to see which checks it was willing to accept.

## Four places I would keep the ticket open

**Night market.** A self-ping can succeed without a packet ever reaching the ordering service. Qwen picked the stronger test every time. Keep both tablets online together, verify they have distinct addresses and complete a test order on each. If you only test one tablet at a time, you can miss the conflict that started the incident.

**Festival grounds.** Both models wanted a fresh guest device to get a DHCP lease. NetConfig then checked an existing staff tablet on a separate network. Staff had service all along. Qwen picked the guest opening the ordering page in all three versions. Those two incidents account for six of Qwen's eight unique wins.

**Riverside arena.** The live stream and replay traffic were competing for bandwidth. Twice, NetConfig picked replay progress and a sync deadline. The missing measurement was whether the live queue stopped dropping packets under load. Qwen got the pair twice and missed it once. With the answer order changed, each model passed where the other failed.

**City museum.** Neither model passed any version. NetConfig kept checking the backup path. Qwen kept looking at an old count of CRC errors. Imagine a repaired link showing 147 errors before the test and 147 afterward. The useful number is the difference, zero. I'd also keep a display session running over the repaired link to check the service people actually use.

## A question to ask before closing

> Could this check pass while the person who reported the problem still can't do their job?

If the answer is yes, keep the check if it helps diagnosis, then ask for the missing evidence. I'd like an agent to name the affected user, reproduce the original conditions and record a successful task. If it can't get that evidence, it should say what's missing. I've written an [operator checklist](/assets/netconfig/recovery-checklist.txt) for that review. Its effect on scores is still untested.

## What these 432 decisions can tell us

I used 12 synthetic incidents with three stages each and three answer orders per stage. That's 36 distinct questions per model, repeated across orders. Each model chose from a fixed list. The exercise continued after mistakes and scored a multi-select answer only when the entire set matched. The models never changed a router or ran a live test. These records show what they selected. They don't tell us why.

I wouldn't pick a production agent based on a one-answer lead. I'd start by asking which mistakes would send me back to the same site tomorrow.

[Try the incidents and compare all four models](/netconfig/) or [share your own results on GitHub](https://github.com/aag1091-alt/netconfig-openenv/issues/1). If you work on a help desk, I'd especially like to hear about a check that passed while the original complaint was still reproducible. Please use a fictional example and leave out customer details.
