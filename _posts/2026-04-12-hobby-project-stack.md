---
layout: post
title: "What Should You Actually Use to Build Your Next Hobby Project?"
permalink: /post/hobby-project-stack/
read_time: 9
tags: ["Tutorials", "Infrastructure"]
image: /assets/og/hobby-project-stack.png
description: "The stack I chose for daylog, what I paid at the time, and which decisions I'd make again."
---

I built **daylog** so I could speak a diary entry into my phone and find it later by searching for what I meant. It's also where I got to try [vaultmem](https://pypi.org/project/vaultmem/) in a real app.

I had two goals. Keep the monthly bill at zero and get from my laptop to a URL I could open on my phone in under ten minutes.

Here's what worked for me. The prices are a snapshot of my setup. If you're starting today, check the current plans, especially [Fly's pricing](https://docs.fly.io/about/pricing).

---

## The constraints that shaped every decision

1. **Zero fixed cost** — I'm not charging for this. It needs to run on free tiers or scale-to-zero infrastructure.
2. **Phone-first** — I needed a real URL on day one, testable on mobile, installable as a PWA.
3. **Keep transcription under my control.** In this first version I ran Whisper on my own server. The optional daily summary is a separate call to Groq.
4. **Deploy from laptop** — No CI/CD setup in the first week. Just push and it works.

---

## The architecture at a glance

Before diving into each choice, here's how all the pieces connect:

{% include diagrams/daylog-stack-architecture.html %}

Rails is the public entry point. It checks the JWT before forwarding a request to the vault service over Fly's private network. I didn't need to give the vault its own public URL.

---

## The stack, and why

### Frontend: Cloudflare Pages

**Chose:** Cloudflare Pages
**Also considered:** Vercel, Netlify, GitHub Pages

I wanted a quick way to deploy a static Vite build. These were the features I used on Cloudflare Pages.
- Unlimited requests
- 500 builds/month
- Global CDN
- Custom domains with auto-SSL

But the real reason I chose it over Vercel: **Cloudflare's ecosystem**. If you ever need edge functions, object storage (R2), or KV, they're right there in the same platform. Vercel's free tier is also generous, but it optimises for Next.js specifically — if you're not using Next.js (I'm using Vite + React), Cloudflare has less lock-in.

> **My pick for your next hobby frontend:** Cloudflare Pages, unless you're building a Next.js app — then Vercel.

---

### Backend: Fly.io

**Chose:** Fly.io
**Also considered:** Railway, Render, Heroku (lol)

I needed a place to run two long-lived processes, Rails and the vault service. Here's what mattered to me.

- **Persistent volumes** (I use this for encrypted vault files)
- **Private networking** between apps using `.internal` DNS
- **Deploy from Docker** — no magic, no platform-specific config

My Rails API reaches the vault at `http://daylog-vault-service.internal:8000`. That private address was the main reason I picked Fly.

I liked Railway's UI. For daylog I cared more about how the two services would talk to each other and where the vault files would live.

I also wanted to avoid waiting for a sleeping web service to wake up every time I opened my diary.

> **My pick:** Fly.io if you need persistent state, private networking between services, or Docker deploys. Railway if you want a nicer UI and don't need volumes.

---

### Database: Neon Postgres

**Chose:** Neon
**Also considered:** Supabase, Railway Postgres, PlanetScale

Neon gave me Postgres with compute that could scale down while I wasn't using the app.

The branch feature is genuinely underrated. You can spin up a copy of your database for a feature branch, test a migration, and delete it — all from the CLI.

I'd look at Supabase if I wanted authentication and file storage alongside Postgres.

> **My pick:** Neon for pure SQL, Supabase if you also need auth/file storage out of the box.

---

### Cache / Ephemeral State: Upstash Redis

**Chose:** Upstash Redis
**Also considered:** Railway Redis, Render Redis

I use Redis for one thing, a lock to keep two instances of the vault service from opening the same vault at once.

> **My pick:** Upstash Redis for anything ephemeral, rate-limiting, locking, or session state in a hobby project.

---

### AI / ML: Whisper on CPU, on your own server

This is where daylog gets opinionated.

A hosted transcription API would have been cheap for a few minutes of audio a day.

I still didn't want to send diary recordings to another provider. In this version I ran Whisper on the vault service VM.

The practical setup:
- **faster-whisper** (Python, CTranslate2 backend) — 2-4x faster than the original openai-whisper package
- **tiny model with int8 quantization** — fits in memory, transcribes a 5-second chunk in ~2-3 seconds on a shared CPU
- **Model baked into the Docker image** — no cold download on VM restart

The tradeoff: it's slower than the API (3-5s per chunk vs instant), and `tiny` makes occasional errors. For a private diary that's fine. For a customer-facing product, you'd probably use the API. (The streaming setup itself is written up in [Live Audio Transcription on a $0 Server Using Whisper](/post/live-audio-transcription-whisper/).)

---

### Encrypted Storage: vaultmem

This is the part I want to highlight because it's why daylog exists at all.

[vaultmem](https://pypi.org/project/vaultmem/) is a Python SDK that gives you an **encrypted, embeddable memory vault** for AI applications. You give it a passphrase and it gives you a session where you can store text atoms, media blobs, and run semantic search — all encrypted at rest.

For daylog, this means:
- Your diary entries are encrypted on the server with a key derived from your passphrase
- The service can read entries in memory while the vault is unlocked
- The vault is a single `.vmem` file on a Fly volume — no database schema, no migrations
- [Semantic search](/post/agent-memory-glossary/#semantic-search) ("what did I write about three weeks ago?") works out of the box

The SDK handles key derivation, encryption, [embeddings](/post/agent-memory-glossary/#embedding), and writing changes to disk. Here's what the app code looks like.

```python
session = vault.open(user_id, passphrase)
session.add("Had a great meeting with the team today")
session.flush()
```

And you get encrypted storage with semantic search for free. (How the encryption and the encrypted search index work is in [the daylog security post](/post/daylog-security-architecture/); the library itself is explained in [VaultMem Part 1](/post/vaultmem-encrypted-memory-for-ai-agents/).)

This is what makes the whole stack work at hobby scale — instead of a Postgres schema for diary entries + a vector database for search + an encryption layer + blob storage for audio, you have one SDK and one file.

---

## What everything costs

Here's what I paid for this setup at the time.

| Service | What I use it for | Monthly cost |
|---|---|---|
| Cloudflare Pages | Web app hosting | **$0** |
| Fly.io | Rails API + vault service | **$0** (2 VMs, free tier) |
| Neon | Postgres (users, sessions) | **$0** (free tier) |
| Upstash | Redis (vault locks) | **$0** (free tier) |
| **Total** | | **$0** |

If you're budgeting for your own version, start with the machines, storage, and outbound traffic. Fly's older free allowances don't apply to every account.

---

## My opinionated guide for your next hobby project

**Static site / frontend only:**
I'd use Cloudflare Pages again.

**Full-stack app, no persistent state:**
Cloudflare Pages (frontend) + Cloudflare Workers (API). Everything runs at the edge, free tier is very generous.

**Full-stack app with a database:**
I'd start with Cloudflare Pages, Fly.io, and Neon, then price out the sizes I actually need.

**Need auth out of the box:**
I'd use Supabase for both the database and sign-in, or keep Neon and add Clerk.

**Need background jobs or scheduled tasks:**
I'd run a separate worker on Fly.io or use Upstash QStash for scheduled requests.

**AI features:**
Start with the API (OpenAI, Anthropic, Together, Replicate). Only run models yourself when you have a specific reason. CPU inference on Fly is possible (I'm doing it) but it's slow — GPU machines are still expensive even at hobby scale.

**Encrypted, private AI memory:**
I'd start with VaultMem and decide where I'm comfortable unlocking the data.

---

## The one thing I'd do differently

I'd set up a simple CI/CD pipeline earlier. Deploying from the terminal (`fly deploy --local-only`, `wrangler pages deploy`) is fine for the first week, but it gets old fast. GitHub Actions + Fly + Cloudflare deploy actions take maybe 30 minutes to set up and remove a lot of friction.

---

## What's next for daylog

I've since switched the phone demo to browser speech recognition. The [Whisper write-up](/post/live-audio-transcription-whisper/) covers what I learned from running transcription myself.

You can [try daylog](https://daylog-ds3.pages.dev) with the sample entries.

