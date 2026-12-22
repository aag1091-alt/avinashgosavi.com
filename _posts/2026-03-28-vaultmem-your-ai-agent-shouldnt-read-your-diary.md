---
layout: post
title: "Your AI Agent Shouldn't Be Able to Read Your Diary"
permalink: /post/vaultmem-your-ai-agent-shouldnt-read-your-diary/
date: 2026-03-28
read_time: 4
tags: ["Agent memory", "Privacy"]
image: /assets/og/vaultmem-your-ai-agent-shouldnt-read-your-diary.png
description: "A plain-language case for AI memory the platform can't read: if your assistant remembers your life, who else gets to see it?"
---

Say you keep a diary and use an AI assistant to look back through it. You ask when your migraines got worse. It remembers a conversation about a medication change months ago.

That's useful. But who else can read that entry?

It depends on where the diary is unlocked and who has the key.

---

## The problem isn't the AI. It's where the memory lives.

If I build an app that saves your entries as plain text in my database, I can read them. Encrypting that database still leaves me with access if my server has the key.

I wanted to be able to store a backup for you without being able to open it myself.

That's why I built **[VaultMem](https://github.com/aag1091-alt/vaultmem-sdk)**, a Python library for storing and searching encrypted memories.

---

## A real-world example: the health companion

Say you're building a personal health AI — the kind of agent a person with a chronic condition might use to track symptoms, medications, and how they're feeling day to day.

Here's how a simple version might work.

- User tells agent "my migraines have been worse since I started the new medication"
- Agent stores that in a database you control
- You — the developer — can query that database
- Anyone who gets a copy of that plaintext database can read the same entry

Here's how I'd set it up with VaultMem on Alice's device.

```python
from vaultmem import VaultSession, LocalEmbedder

with VaultSession.open("./alice_vault", passphrase="alice_secret",
                        embedder=LocalEmbedder()) as s:
    s.add("Migraines worse since starting new medication on March 15th")
    s.add("Blood pressure 120/80 at checkup — within normal range")
    s.add("Feeling anxious about the scan results, haven't slept well")

    results = s.search("recent health concerns", top_k=3)
```

Alice unlocks her diary on her device. My storage server gets an encrypted copy. If her assistant sends an entry to a hosted model, that provider can still see what she sends. That's a separate decision.

{% include diagrams/vaultmem-who-can-read.html %}

The same principle applies to a therapist AI, a relationship coach, a financial planner, a personal journal. Anywhere the content is deeply personal and the user has good reason not to trust a third party with it.

---

## What it does

<div style="text-align:center; margin: 2rem 0;">
  <picture>
    <source type="image/webp" sizes="(max-width: 42rem) 100vw, 42rem" srcset="{{ '/assets/images/vaultmem-explainer-720.webp' | relative_url }} 720w, {{ '/assets/images/vaultmem-explainer-1400.webp' | relative_url }} 1400w">
    <img width="1400" height="746" loading="lazy" decoding="async" src="{{ '/assets/images/vaultmem-explainer.jpg' | relative_url }}" alt="VaultMem: your memories stay yours" style="width:100%; max-width:860px; border-radius:12px; box-shadow: 0 2px 16px rgba(0,0,0,0.08);"/>
  </picture>
</div>

The library handles the full memory lifecycle — not just encryption:

- **Four memory types** auto-classified from content: [episodic](/post/agent-memory-glossary/#episodic-memory) (events), [semantic](/post/agent-memory-glossary/#semantic-memory) (facts), [persona](/post/agent-memory-glossary/#persona-memory) (preferences), [procedural](/post/agent-memory-glossary/#procedural-memory) (how-tos)
- **Smart retrieval** that surfaces recurring habits and patterns above one-off mentions — so "my morning coffee" surfaces a pattern summary, not just the last time you mentioned coffee
- **Time-aware search** — ask "what was I doing last summer?" and it searches by when events actually happened, not when you typed them in
- **Multi-modal** — photos, voice notes, PDFs ingested as encrypted memory atoms with EXIF dates and GPS stripped from metadata
- **Portable** — the `.vmem` format is open and self-describing; your vault can move between apps
- **Production backends** — S3 for storage, Postgres for indexing, [HNSW](/post/paper-tldr-hnsw/) for fast search at scale

Three core dependencies. No mandatory cloud service. No phone-home.

---

## It's early — and I'd love feedback

This is a work in progress. The library is usable and the core is solid, but I'm still building toward the vision.

**Try the interactive demo** (no install needed): [vaultmem-demo.streamlit.app](https://vaultmem-demo.streamlit.app)

Try asking about the 36 sample memories. You can compare what the app retrieves with the encrypted bytes it saves. Keep your own diary entries out of the hosted demo.

**Install the SDK:**
```bash
pip install vaultmem
```

**Read the technical writeups:**
- [Part 1 — the encryption model, memory types, and retrieval](/post/vaultmem-encrypted-memory-for-ai-agents/)
- [Part 2 — multi-modal, temporal search, and production backends](/post/vaultmem-part-2-multimodal-temporal-backends/)
- [Part 3 — hiding PII from your LLM provider](/post/vaultmem-part-3-pii-sanitizer/)

**The research:** VaultMem implements Layer 1 of the [Memory-as-Asset framework](https://arxiv.org/abs/2603.14212) — a formal model for user-owned AI memory ([plain-language TL;DR](/post/paper-tldr-memory-as-asset/)). The preprint is on [Zenodo](https://doi.org/10.5281/zenodo.19154079).

---

If you're building an AI agent and want to give your users memory that's genuinely theirs — or if you have thoughts on where this should go — I'd love to hear from you.
