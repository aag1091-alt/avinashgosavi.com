---
layout: post
title: "AI History Blog Generator"
permalink: /post/ai-history-blog-generator/
read_time: 5
tags: ["Agents"]
image: /assets/og/ai-history-blog-generator.png
description: "Building an agent that turns any historical topic into a Jekyll blog, milestone by milestone, using local models through Ollama."
---

I wanted to read about the history of AI a little at a time. Pick a year, see what happened, find out who was involved, and follow the next interesting thread.

I was already playing with Ollama, so I tried having a local model write up one milestone at a time. Somewhere along the way I thought, wait, what happens if I give it the Golden Gate Bridge instead? That's how I ended up with [AI History Blog Generator](https://github.com/aag1091-alt/AI-History-Blog-Generator).

**Live examples:**
- Default (AI history): [aag1091-alt.github.io/AI-History-Blog](https://aag1091-alt.github.io/AI-History-Blog/)
- Custom topic (Golden Gate Bridge history): [aag1091-alt.github.io/Golden-Gate-History](https://aag1091-alt.github.io/Golden-Gate-History/)

---

## What It Does

Give it a topic — "the history of jazz music", "the history of the Golden Gate Bridge", anything — and it will:

1. Ask Claude to define **eras** and **categories** for the topic (only once, on first run)
2. Pick the next interesting milestone not yet covered
3. Research it via Wikipedia and arXiv
4. Write a full blog post and self-critique it
5. Fetch a relevant Wikimedia image (with NSFW filtering)
6. Generate a **person profile page** for everyone mentioned in the post
7. Commit and push everything to GitHub Pages
8. Repeat — indefinitely if you want

It tracks everything in a `state.json` file so you can stop it mid-run, restart later, and it picks up exactly where it left off.

---

## How the Pipeline Works

Each post goes through a four-stage LangGraph pipeline:

{% include diagrams/ai-history-pipeline.html %}

**Milestone selection** uses Claude (or OpenAI as fallback) via API — this is the "thinking" layer that picks what to write about. **Post writing** is entirely local via Ollama, so you're not paying per token for every paragraph.

Before writing, the agent checks `state.json` for the same slug. It also skips a milestone if more than 40% of its keywords overlap with another entry from the same year.

---

## Models Used

| Task | Model |
|---|---|
| Milestone selection | Claude (Anthropic API) → OpenAI → Claude CLI |
| Post writing | Ollama — `qwen2.5:14b` (configurable) |
| Critique & structured validation | Ollama with Pydantic output |

The writing model is fully swappable via `.env`. The critique node uses Pydantic models to enforce structured JSON output so there's no fragile text parsing — if the model doesn't return valid JSON, it retries.

Here's how the models I tested compare on RAM footprint and post quality:

| Model | RAM | RAM usage | Post quality |
|---|---|---|---|
| `llama3.2:3b` | ~2 GB | ▓▓░░░░░░░░ | ▓▓▓░░░░░░░ |
| `mistral:7b` | ~4 GB | ▓▓▓░░░░░░░ | ▓▓▓▓▓░░░░░ |
| `qwen2.5:7b` | ~5 GB | ▓▓▓▓░░░░░░ | ▓▓▓▓▓▓░░░░ |
| `qwen2.5:14b` ✦ | ~9 GB | ▓▓▓▓▓░░░░░ | ▓▓▓▓▓▓▓▓░░ |
| `llama3.3:70b` | ~43 GB | ▓▓▓▓▓▓▓▓▓░ | ▓▓▓▓▓▓▓▓▓░ |

✦ default

`qwen2.5:14b` is the sweet spot for most machines — the quality jump from 7b is noticeable in post structure and factual coherence, and 9 GB fits comfortably on a laptop with 16 GB RAM. `llama3.2:3b` works if you're just testing the pipeline; `llama3.3:70b` produces the best output but needs a well-specced machine or a dedicated GPU box.

---

## Try It Yourself

I run [Ollama](https://ollama.com) locally and use an Anthropic API key for planning and milestone selection. The longer job, writing each post, runs on my machine.

```bash
# 1. Clone and install
git clone https://github.com/aag1091-alt/AI-History-Blog-Generator.git
cd AI-History-Blog-Generator
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# 2. Configure
cp .env.example .env
# Set ANTHROPIC_API_KEY and OLLAMA_MODEL in .env

# 3. Create a blog for any topic
python -m generate --new \
  --topic "the history of jazz music" \
  --dir ~/projects/jazz-blog \
  --github-url https://github.com/you/jazz-blog

# 4. Push to GitHub and enable GitHub Pages in repo settings
cd ~/projects/jazz-blog && git push -u origin main

# 5. Generate posts
python -m generate          # one post
python -m generate --daemon # run forever (Ctrl+C to stop)
python -m generate --status # check progress
```

The `--new` command clones a Jekyll template (layouts, CSS, dark/light theme, era pages, person profiles, live search) from the [template branch](https://github.com/aag1091-alt/AI-History-Blog/tree/template) and wires it up for your topic. From there, every `python -m generate` run adds a new post and pushes it live.

---

## What Surprised Me

My favorite part to build was the rewrite loop. Early drafts sometimes left out dates, referred to people without naming them, or made up Wikipedia URLs. The critique step returns a list of issues in a format I validate with Pydantic. Most drafts needed at most one rewrite in my tests. I still wouldn't trust a date or a link without checking the source.

The other thing that exceeded my expectations was the image pipeline. Wikimedia Commons has an enormous archive, and the relevance filtering (matching image title keywords against the milestone title) produces surprisingly good results. The NSFW filter — checking filenames, metadata restrictions, and category labels — has never let anything through in my testing.

What started as wanting a casual way to browse AI history turned into something I keep finding new uses for. If you have a topic you've always wanted a proper reference for, this is a pretty fast way to build one.

---

*Related: [Building Your Website with Jekyll and GitHub Pages]({% post_url 2026-02-21-building-your-website-with-jekyll-and-github-pages %}) walks through the Jekyll + GitHub Pages setup the generated blogs are published with, and [/uses](/uses/) lists the home server I run local models on with Ollama.*
