---
layout: post
title: "How daylog searches an encrypted diary"
permalink: /post/daylog-security-architecture/
read_time: 8
tags: ["Privacy", "Local-first"]
image: /assets/og/daylog-security-architecture.png
description: "How daylog encrypts entries and search vectors on disk, what the vault service reads in memory, and what happens when you request a summary."
---

daylog is a voice diary. You open it, tap the mic, say what's on your mind, and it saves. You can search your entries semantically — type "frustrated" and it surfaces the day you wrote *"couldn't make progress, everything felt blocked"* even though that exact word never appears.

The part I had to think through was the search index. I could encrypt every diary entry and still leave a second, searchable copy of its meaning on disk. Here's how I handled that in daylog.

---

## How your words travel

The diagram traces a single entry from your mouth to disk, and back to your eyes.

{% include diagrams/daylog-entry-path.html %}

HTTPS protects the entry on its way to the server. The vault service needs the text to build a search vector, then encrypts both together before saving them. That means I still have to trust the server while the vault is open.

---

## What vaultmem actually does

The vault service uses [vaultmem](/post/vaultmem-encrypted-memory-for-ai-agents/) — a library I built for giving AI agents a private, searchable long-term memory. In daylog it does three things every time you save an entry:

**1. Classifies the entry automatically.**

Every entry is run through a fast, rule-based classifier (no LLM involved) that assigns a memory type:

- **EPISODIC** — a time-anchored personal experience. *"Yesterday I went for a run."* Has a temporal marker + first-person reference.
- **PERSONA** — a habitual trait or preference. *"I usually start work before 8am."* Has a frequency word + first-person framing.
- **PROCEDURAL** — a how-to or sequence. *"First compile, then run tests."* Has sequential markers.
- **SEMANTIC** — a timeless fact. Everything else.

Most diary entries classify as EPISODIC. The type determines how the memory is weighted and how it ages — episodic memories have a natural recency decay, semantic ones don't.

**2. Embeds the entry as a 384-dimensional vector.**

Before the entry is encrypted, it is run through `sentence-transformers/all-MiniLM-L6-v2` — a 22M parameter model running locally inside the vault container. The model converts your text into a 384-float vector that captures the semantic meaning of what you wrote. (`sentence-transformers` is the library that came out of the [Sentence-BERT paper](/post/paper-tldr-sentence-bert/).)

*"went for a run today"* → `[0.312, -0.087, 0.441, ..., 0.198]` (384 values)

This vector is how search finds relevant entries later. It is stored alongside the text.

**3. Encrypts text + vector together and writes to disk.**

The entry object — text, classification, timestamp, and embedding vector — is serialised to JSON, compressed with zlib, and encrypted with AES-256-GCM using the master encryption key (MEK). The result is appended to a `.vmem` file on disk as `IV + length + ciphertext + GCM tag`.

**The embedding is encrypted too.** There isn't a separate plaintext index sitting next to the diary.

---

## How search works end to end

When you type "frustrated" into the search bar:

**1. The vault service embeds your query.**

"frustrated" → `[0.289, -0.041, 0.509, ...]` (the same 384-dim model, same vector space as your stored entries).

**2. It decrypts all stored embeddings from disk.**

Every `.vmem` entry is decrypted in RAM. The vault service now holds a matrix of shape `(N entries) × 384`.

**3. It runs a batched dot product.**

Since both vectors are unit-normalised, dot product = cosine similarity. One matrix multiply gives a relevance score for every entry simultaneously.

**4. It filters, ranks, and returns.**

Entries with score below 0.3 are dropped. The rest are sorted and the top 8 returned — with their decrypted text.

The decrypted entries exist only in RAM during this step. They are never written back to disk.

**Why this finds meaning, not just keywords.**

Two sentences with similar meaning will have similar vectors even if they share no words. "couldn't make any progress today, everything felt blocked" scores ~0.62 against "frustrated" because the model has learned that these concepts occupy the same region of the vector space.

This is the same reason "angry" might surface an entry about a deploy failing at midnight, or "energised" might surface one about a flow state — the words you actually wrote don't have to match the words you search for.

---

## The memory hierarchy

vaultmem stores entries at three granularity levels:

- **ATOM** — a single diary entry. This is what you write.
- **COMPOSITE** — an auto-generated aggregation of related atoms. A weekly summary, or a cluster of entries about the same topic. Not yet used in daylog but the foundation is there.
- **AFFINITY** — a detected standing pattern. If the vault notices you mention sleep problems every week, it could surface that as a persistent affinity. This is where it starts to feel less like a diary and more like a memory that knows you.

For now, daylog searches the individual entries. The other two levels describe what I'd like it to find once I start generating summaries and patterns.

---

## The one trade-off: AI summarise

When you tap **Summarise this day**, the browser's already-decrypted entries for that day are sent to [Groq](https://groq.com) (Llama 3.3 70B) via the Rails API. What Groq receives:

```
09:10 AM: Went for a run today.
08:30 PM: Good session, finally fixed that bug.
```

I send the time and text for that day. The app leaves out account details, but anything you wrote in the entry, including names, goes with it. The summary is displayed without being saved to the vault.

Adding, browsing, and searching entries use the vault service. I only send the day's entries to Groq when you ask for a summary.

If you'd rather keep those entries off Groq, you can skip the summary and still search your diary.

---

## Data at rest

| Where | What | Status |
|---|---|---|
| Fly.io volume (`/data/vaults/`) | `.vmem` — text + embedding vectors, all encrypted | AES-256-GCM |
| Postgres (Neon) | email, bcrypt password hash | Passwords hashed; DB encrypted at rest |
| Browser sessionStorage | session_id, derived passphrase | Cleared on tab close |
| Browser localStorage | auth JWT | Cleared on sign out |
| Vault service RAM | MEK, decrypted atoms during active session | Never written to disk |

---

## The short version

- **Voice input** uses browser speech recognition. [Where the audio is processed](https://developer.mozilla.org/en-US/docs/Web/API/SpeechRecognition) depends on the browser and its settings.
- **Saving**: entry is classified, embedded, then encrypted. Text and search vector hit disk together, both as ciphertext.
- **Searching**: vault decrypts embeddings in RAM, runs cosine similarity, returns matching plaintext. No external API.
- **Summarising**: sends that day's entries to Groq. Optional, explicit, one day at a time.

The trade-off is how much work each search takes. I decrypt the vectors in memory and compare the query with every entry. That's fine for my diary. A much bigger vault would make me revisit that choice.

---

## Try it yourself

The app is live. You can log in with the demo account and poke around — all entries are pre-seeded across the last two months.

**[daylog-ds3.pages.dev](https://daylog-ds3.pages.dev)**

```
email:    demo@daylog.app
password: demo1234
```

Things worth trying:

- **Search** (bottom nav → Search tab): type `frustrated`, `flow state`, `couldn't sleep`, or `good run` — these find entries by meaning, not exact words
- **Summarise**: navigate to any day that has entries, scroll past the list, tap **Summarize this day** — it reads everything you logged that day and reflects back themes and mood
- **Voice**: tap the mic, say something, watch the live transcription appear word by word

*The rest of the stack (hosting, transcription, costs) is in [my hobby project stack](/post/hobby-project-stack/), and the open-source Whisper transcription service I extracted from daylog has [its own post](/post/live-audio-transcription-whisper/). [Episodic](/post/agent-memory-glossary/#episodic-memory), [semantic](/post/agent-memory-glossary/#semantic-memory), [procedural](/post/agent-memory-glossary/#procedural-memory) and [persona](/post/agent-memory-glossary/#persona-memory) memory, [embeddings](/post/agent-memory-glossary/#embedding), [semantic search](/post/agent-memory-glossary/#semantic-search) and [decay](/post/agent-memory-glossary/#decay) each get a short definition in the [agent memory glossary](/post/agent-memory-glossary/).*
