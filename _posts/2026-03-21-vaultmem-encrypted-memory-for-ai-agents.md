---
layout: post
title: "VaultMem — Building Encrypted Memory for AI Agents"
permalink: /post/vaultmem-encrypted-memory-for-ai-agents/
series: vaultmem
series_order: 1
read_time: 8
tags: ["Agent memory", "Privacy"]
image: /assets/og/vaultmem-encrypted-memory-for-ai-agents.png
description: "How I built VaultMem to keep memories encrypted in storage and searchable in an unlocked session."
---

I wanted [Rena](/post/building-rena-ai-health-companion-gemini-live/) ([code](https://github.com/aag1091-alt/rena)) to remember what you'd told her the last time you spoke. Libraries like mem0 or Zep could handle that.

Then I started wondering why I'd need access to your health history just to store it for you. Could I make those conversations searchable on your device and keep only encrypted data on the server?

I spent the next few days building a Python library to try it out.

> **Install:** `pip install vaultmem` · **Code:** [github.com/aag1091-alt/vaultmem-sdk](https://github.com/aag1091-alt/vaultmem-sdk) · **Preprint:** [doi.org/10.5281/zenodo.19154079](https://doi.org/10.5281/zenodo.19154079)

---

## The problem

I kept coming back to one question. If someone had a copy of the database and access to every key on the server, could they read my memories?

I'd be happy to have an assistant remember how I take my coffee. I'd think a lot harder before talking through a difficult decision with it. Who holds the key changes what I'm willing to share.

---

## Where the research led

While digging into how existing systems handle memory, I stumbled on a paper: [Memory as Asset](https://arxiv.org/abs/2603.14212) by Pan, Huang & Yang (2026) ([plain-language TL;DR](/post/paper-tldr-memory-as-asset/)). It formalizes something I'd been circling around informally — that personal memory isn't just data to be stored; it's an asset that belongs to the user, with ownership, permissions, and portability as first-class concerns.

The paper defines a layered architecture. Layer 1 is personal storage: encrypted, user-owned, portable. Layer 2 is cross-session intelligence. Layer 3 is collaborative memory between agents. I started with Layer 1.

What the paper gave me more than anything was vocabulary. Before reading it, I was thinking vaguely about "storing conversations." After, I was thinking about episodic memory, semantic memory, significance decay, and granularity hierarchies. That shift changed what I built — instead of a simple key-value store with embeddings, VaultMem ended up with a proper memory model grounded in the framework. The paper became the specification.

---

## What VaultMem is

VaultMem is a Python library you can embed in an app. In the setup I had in mind, the app unlocks the vault on the user's device and the server stores the encrypted files.

The running app can read the memories it retrieves. The storage service only sees encrypted vault data as long as it never gets the key or the plaintext.

```python
from vaultmem import VaultSession, OllamaEmbedder

embedder = OllamaEmbedder("http://localhost:11434")

# Create an encrypted vault
with VaultSession.create("./vault", passphrase="s3cr3t", owner="alice",
                          embedder=embedder) as s:
    s.add("I met Bob at the AI conference yesterday")
    s.add("I prefer concise bullet-point answers")
    s.add("My go-to language for data work is Python")

# Search across sessions
with VaultSession.open("./vault", passphrase="s3cr3t",
                        embedder=embedder) as s:
    results = s.search("Bob conference")
    for r in results:
        print(f"[{r.tier}] {r.score:.3f}  {r.atom.content}")
```

Output:
```
[ATOM] 0.847  I met Bob at the AI conference yesterday
```

---

## How the encryption works

The key architecture has two layers:

```
User passphrase
  → Argon2id(passphrase, salt)      ← 64 MiB, 3 iterations
  → KEK (Key Encryption Key)         ← in RAM only; zeroed after open
  → AES-GCM-Dec(KEK, wrapped_MEK)
  → MEK (Master Encryption Key)      ← in RAM during session only
  → AES-256-GCM(memory atom)        ← to disk
```

The Master Encryption Key (MEK) is generated once at vault creation and stored only as a ciphertext wrapped with the user's passphrase-derived key. It never touches disk in plaintext. When the session closes, it's zeroed from RAM.

{% include diagrams/vaultmem-envelope-encryption.html %}

Where you run that session matters. If you unlock the vault on a server you control, that server is inside the trust boundary.

Two things I'm particularly happy with:

**Passphrase changes are O(1).** Because the MEK is wrapped separately from the data, changing a passphrase means re-wrapping one key — not re-encrypting every memory atom. A vault with 10,000 atoms changes passphrase in milliseconds.

**Per-atom tamper detection.** Each atom is encrypted with AES-256-GCM, which includes a 128-bit authentication tag. Each atom also has its UUID bound as Additional Authenticated Data, so you can't transplant a valid ciphertext from one slot to another. Any tampering is detected before the data surfaces.

---

## The memory model

The Memory-as-Asset paper defines memory as a 5-tuple: content, context, owner, permissions, versioning state. VaultMem's `MemoryObject` implements this directly.

Four memory types: **EPISODIC** (things that happened), **SEMANTIC** (facts), **PERSONA** (preferences and habits), **PROCEDURAL** (how-to knowledge). Type is assigned by a deterministic classifier — no LLM call, no network request.

The more interesting part is the granularity hierarchy:

- **ATOM** — a single memory statement. Immutable once written.
- **COMPOSITE** — a type-homogeneous grouping of related atoms.
- **AFFINITY** — a derived atom representing a recurring pattern. "User drinks coffee every morning" synthesized from twenty individual coffee mentions.

AFFINITY atoms carry a significance score:

```
σ = (1 − e^(−κ × freq)) × e^(−λ × days_since_last)
```

Frequency drives the first factor (with diminishing returns), recency drives the second. The parameters vary by data class — medical memories decay slower than general ones.

---

## Three-tier retrieval — and why it matters

The retrieval model searches AFFINITY → COMPOSITE → ATOM and then ranks the results together. I wanted to see whether that helped with questions about habits without hurting searches for specific events.

I ran a benchmark to verify this. Three topic clusters (coffee habits, Python usage, exercise routine), each with one AFFINITY atom and five ATOM-granularity memories including a deliberately tricky **decoy**: an episodic memory containing the exact query keywords, designed to fool flat cosine.

For the query *"my morning coffee habits"*, flat cosine ranks the decoy atom first (it contains the words "coffee habits" and "morning") and the AFFINITY second. Three-tier flips this — the AFFINITY's significance score (~0.92 for a well-established habit) outweighs the cosine advantage of the decoy.

{% include diagrams/vaultmem-three-tier.html %}

| Metric | Flat cosine | Three-tier | Δ |
|--------|:-----------:|:----------:|:---:|
| [MRR](/post/agent-memory-glossary/#mrr) (pattern queries) | 0.50 | **1.00** | **+0.50** |
| MRR (specific queries) | 1.00 | 1.00 | 0.00 |

In this small test the pattern came first on every habit query, and the scores on specific questions stayed the same. Eighteen handpicked memories were enough to show me how the ranking worked. I wanted a larger test before drawing a broader conclusion.

---

## The `.vmem` format

Vaults are stored as two files:

```
my_vault/
├── current.vmem      # encrypted index (48-byte self-describing header)
└── current.atoms     # append-only encrypted atom blocks
```

The 48-byte header is the only plaintext in the file. It carries the magic bytes (`VMEM`), format version, encryption algorithm, KDF, and file type — enough for any conforming implementation to decrypt the vault given the passphrase. No prior coordination with the writing implementation needed.

Atoms are append-only and immutable. Checkpoints update only the index file, atomically via `fsync` + `os.rename()`. Crash-safe.

The format is designed to be the interoperability layer for a future where encrypted memory vaults move between applications and agents — the same way a PDF can be opened by any conforming reader regardless of which app produced it.

---

## What's in the library

About 2,250 lines of Python, 39 unit tests, three core dependencies (`cryptography`, `argon2-cffi`, `numpy`). [Sentence-transformers](/post/paper-tldr-sentence-bert/) or a local Ollama instance for embeddings — or bring your own.

```python
# LocalEmbedder — no network, runs on CPU
from vaultmem import LocalEmbedder
embedder = LocalEmbedder()

# OllamaEmbedder — GPU-accelerated, localhost or Tailscale
from vaultmem import OllamaEmbedder
embedder = OllamaEmbedder("http://localhost:11434", model="all-minilm")

# Custom — implement .embed(text) -> list[float]
class MyEmbedder:
    def embed(self, text: str) -> list[float]: ...
    @property
    def dimension(self) -> int: return 384
```

---

## The research angle

I wrote up the threat model, the file format, and a comparison of ten AI memory systems in a preprint. It describes how I implemented the personal storage layer of the [Memory-as-Asset framework](https://arxiv.org/abs/2603.14212).

The preprint is live on Zenodo and I'm targeting ACM CCS 2026 for the full paper.

---

## Try it

```bash
pip install vaultmem                   # core
pip install "vaultmem[local]"          # + local embeddings (sentence-transformers)
```

The library is intentionally small — the code is the specification. If you're building an AI agent and want to give your users memory that's actually theirs, this is the starting point.

[github.com/aag1091-alt/vaultmem-sdk](https://github.com/aag1091-alt/vaultmem-sdk)

---

**Part 2** covers what was built on top of this foundation in v0.2.0 and v0.2.1: multi-modal memory ingestion, temporal search, pluggable storage backends, HNSW vector indexing ([how HNSW works](/post/paper-tldr-hnsw/)), and a query normalizer Protocol — including a live interactive demo.

[VaultMem Part 2 — Multi-Modal, Temporal Search, and Pluggable Backends →](/post/vaultmem-part-2-multimodal-temporal-backends/)

*New to terms like zero-knowledge storage, client-side encryption or episodic memory? The [agent memory glossary](/post/agent-memory-glossary/) explains them in plain language. For the non-technical case behind all of this, see [Your AI Agent Shouldn't Be Able to Read Your Diary](/post/vaultmem-your-ai-agent-shouldnt-read-your-diary/).*
