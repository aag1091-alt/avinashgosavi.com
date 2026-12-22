---
layout: post
title: "Attractor: Building a Memory Engine Inspired by How the Brain Works"
permalink: /post/attractor-memory-engine/
read_time: 7
tags: ["Agent memory", "Research"]
image: /assets/og/attractor-memory-engine.png
description: "Why I built Attractor to search by topic and session as well as meaning, and what I want to try with Hopfield networks."
---

If I ask “Why did we change the way we handle auth?”, I probably have a particular refactor in mind. A search for similar text might find every conversation we've ever had about login.

I wanted to give the search a little more context. That's how I started building **Attractor**.

## The Problem with How Machines Remember

When you search a database, you give it a key and it returns a value. When you search a vector database, you give it a query and it returns the closest vectors by distance (usually via an approximate index like [HNSW](/post/paper-tldr-hnsw/)). Both are useful. But neither captures something important about how biological memory works — **context**.

Think about how you remember things. You don't retrieve memories by key. You retrieve them by *partial cues* — a smell, a phrase, a situation. And the retrieval is shaped by context: what you were doing, who you were with, what problem you were trying to solve. Two memories with identical content mean different things depending on when and why they were formed.

For an agent, the missing cue might be as simple as which project I was working on.

## Hopfield Networks — The Intriguing Part

In 1982, John Hopfield described a type of recurrent neural network that stores memories as **energy minima** [[1]](#references). The idea is elegant: each memory is a stable state — a basin of attraction — in an energy landscape. When you give the network a partial or noisy input, it doesn't search for the closest match. It *converges* — like a ball rolling downhill — toward a stable state. Sometimes it settles on the wrong one.

This is called **content-addressable memory**. You don't need the exact key. You need something close enough to fall into the right basin.

{% include diagrams/attractor-energy-landscape.html %}

The name Attractor comes directly from this. In dynamical systems, an attractor is a state that a system converges to over time. Hopfield memories are attractors. Retrieval is the process of finding which attractor your input belongs to.

What I like about that model is the idea of filling in a pattern from a fragment. It's a useful analogy for the kind of search I want.

In 2020, researchers showed that a modern Hopfield update can be written as the attention operation used in transformers [[2]](#references). That's what got me interested in trying it for retrieval.

## What I Built — Phase 1

Attractor is a standalone memory service. Right now it's Phase 1: a working foundation that stores memories with context and retrieves them by meaning.

{% include diagrams/attractor-architecture.html %}

**The data model** is built around something I call a `ContextFrame` — the situational state at the time a memory was formed:

```python
class ContextFrame(BaseModel):
    topic: str | None      # what was being discussed
    entities: list[str]    # who or what was involved
    task: str | None       # what was being done
    session_id: str | None # which session it came from
```

I use those fields when I search. I can narrow the results to a topic or session and then rank the matching memories by meaning.

**The storage layer** uses PostgreSQL with pgvector [[3]](#references). Each memory stores its content, context frame, tags, timestamps, access count, and a 384-dimensional embedding from a sentence-transformers model [[4]](#references). The embedding enables semantic search — retrieving by meaning rather than exact words.

**The API** is simple:

```
POST /memories          — store a memory with context
GET  /memories/:id      — retrieve by ID
POST /memories/search   — search by content + context filters
DELETE /memories/:id    — remove a memory
```

**The CLI** wraps the service:

```bash
attractor start    # starts the service on port 7747
attractor connect  # verifies it's running
```

I originally called the project *loci*, after the memory palace technique [[5]](#references). The name changed. The service still listens on port 7747.

## A Concrete Example

Here's what makes it different from a plain vector search. Say you store these two memories:

```
"auth tokens should never be stored in localStorage"
  context: { topic: "security review", task: "reviewing PR #42" }

"switched from JWT to session tokens — stateless was causing issues"
  context: { topic: "auth refactor", task: "architecture decision" }
```

Now you search: `"why did we change the auth approach"` with `context_filter: { topic: "auth refactor" }`.

{% include diagrams/attractor-context-filtering.html %}

The second memory surfaces — not because the words match, but because:
1. The embedding is semantically close to the query
2. The context filter narrows to the right topic

Without the context filter, both memories are relevant. With it, you get the one that was formed in the right situation. That's the difference.

## The Roadmap

Phase 1 is the foundation. The more interesting work is ahead:

**Phase 2 — Association graph**: Memories aren't just points in a vector space. They're nodes in a graph with typed edges — `supports`, `contradicts`, `caused_by`, `followed_by`. Retrieval triggers spreading activation: surface the memory you asked for, and the ones connected to it.

**Phase 3 — Decay and consolidation**: Not all memories are equally important. The `access_count` field is already tracking how often each memory is retrieved. Phase 3 uses this to implement decay — memories that are never accessed fade, memories that are frequently retrieved strengthen. This mirrors how biological memory consolidation works [[6]](#references).

**Phase 4 — Hopfield retrieval**: Replace vector similarity with a proper Hopfield weight matrix. Retrieval becomes pattern completion — give the network a partial cue and it converges to the full memory. This is the step that moves from "semantic search with context" to something genuinely brain-inspired.

## Isn't This Already Being Done?

Yes. Pinecone, Weaviate, and Qdrant already combine vector search with metadata filters. LangChain and LlamaIndex also have memory tools for agents.

What I'm curious about is how the results change when some memories fade and a partial cue can bring back a whole pattern.

I'm building **memlog** on top of Attractor so I can test this with my own daily notes and decisions. I'll run the same questions against plain vector search and see which version finds the note I was looking for.

## Why This Matters for AI Agents

An agent can retrieve five conversations about authentication and still miss the one where we decided to change it.

That's the test I care about. Can it find the decision and the reason we made it?

Phase 1 is live. `pip install attractor-engine` — start storing memories with context, retrieve by meaning.

---

## References

1. Hopfield, J.J. (1982). [Neural networks and physical systems with emergent collective computational abilities](https://www.pnas.org/doi/10.1073/pnas.79.8.2554). *Proceedings of the National Academy of Sciences*, 79(8), 2554–2558. Plain-language summary: [Paper TL;DR](/post/paper-tldr-hopfield-1982/).

2. Ramsauer, H., Schäfl, B., Lehner, J., et al. (2020). [Hopfield Networks is All You Need](https://arxiv.org/abs/2008.02217). *arXiv:2008.02217*. *(Shows modern Hopfield networks have exponential capacity and that transformer attention is a Hopfield update.)* Plain-language summary: [Paper TL;DR](/post/paper-tldr-hopfield-networks-is-all-you-need/).

3. pgvector. (2021). [Open-source vector similarity search for Postgres](https://github.com/pgvector/pgvector). GitHub.

4. Reimers, N. & Gurevych, I. (2019). [Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks](https://arxiv.org/abs/1908.10084). *arXiv:1908.10084*. Plain-language summary: [Paper TL;DR](/post/paper-tldr-sentence-bert/).

5. Yates, F.A. (1966). *The Art of Memory*. University of Chicago Press. *(The definitive account of the method of loci — the memory palace technique.)*

6. McClelland, J.L., McNaughton, B.L., & O'Reilly, R.C. (1995). [Why there are complementary learning systems in the hippocampus and neocortex](https://doi.org/10.1037/0033-295X.102.3.419). *Psychological Review*, 102(3), 419–457. *(The foundational paper on memory consolidation and why some memories strengthen while others decay.)* Plain-language summary: [Paper TL;DR](/post/paper-tldr-complementary-learning-systems/).

---

*Source: [github.com/aag1091-alt/attractor](https://github.com/aag1091-alt/attractor)*

*Context frames, consolidation, decay and associative memory are each defined in a sentence or two in the [agent memory glossary](/post/agent-memory-glossary/).*
