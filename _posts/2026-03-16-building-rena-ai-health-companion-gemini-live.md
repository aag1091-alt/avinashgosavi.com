---
layout: post
title: "Building Rena — An AI Health Companion with Gemini Live, Veo 2, and Google ADK"
permalink: /post/building-rena-ai-health-companion-gemini-live/
read_time: 10
tags: ["Agents", "Voice AI"]
image: /assets/images/rena-home.jpeg
image_alt: "Home screen of the Rena app on a phone"
description: "How I built Rena for the Gemini Live Agent Challenge 2026 — a voice-first health companion using Gemini Live, Veo 2 and Google ADK."
---

I built Rena for the **Gemini Live Agent Challenge 2026** — a personal AI health companion where you never have to open a logging screen. You just talk.

> **Code:** [github.com/aag1091-alt/Rena](https://github.com/aag1091-alt/Rena) · **Demo:** [Watch on YouTube](https://www.youtube.com/watch?v=f-ZZw0CTivU)

<div class="video-embed">
  <a class="video-play" href="https://www.youtube.com/watch?v=f-ZZw0CTivU" data-embed="https://www.youtube-nocookie.com/embed/f-ZZw0CTivU" data-title="Rena demo"><svg viewBox="0 0 68 68" width="68" height="68" aria-hidden="true" focusable="false"><circle cx="34" cy="34" r="34"/><path d="M27 21.5v25L47 34z"/></svg><span>Play the Rena demo <small>loads YouTube</small></span></a>
</div>

---

## The idea

By the time I've found the right screen and tapped in everything I ate for lunch, I could have just said it out loud. That's what I wanted to do with Rena.

- *"I had salmon, rice, and sparkling water for lunch"*
- *"Add bodyweight squats to my workout plan"*
- *"Plan my meals for tomorrow — I have a long run in the morning"*

When you open Rena, she asks, *"What are you working toward?"* You might say, *"I want to feel confident at my friend's wedding in July."* That gives her a goal to keep in mind when you ask for a meal or workout plan.

---

## The app

Four tabs, each with a dedicated voice context:

- **Home** — goal countdown, daily calorie breakdown, protein/water progress, AI morning insight
- **History** — scrollable day log with macros, workouts, and a Gemini-generated daily insight
- **Plan** — workout plan + meal plan, generated through voice conversation with Rena
- **Scan** — camera or gallery scan; Rena identifies food and estimates calories per item

---

## Technologies

### AI & ML

| Technology | How it's used |
|---|---|
| **Gemini Live API** | Real-time bidirectional voice — the core of all voice interaction |
| **Gemini 2.5 Flash** (`gemini-2.5-flash-native-audio-latest`) | Agent reasoning, plan generation, day insights, coaching scripts |
| **Gemini Flash Vision** | Food photo recognition — identifies items, returns nutrition estimates |
| **Veo 2** | AI-generated exercise demonstration videos |
| **Imagen** | Vision board image generation on goal setup |
| **Google ADK** | Agent framework — tools, routing, session management |
| **Google Cloud TTS** (`en-US-Neural2-F`) | Rena's coaching voiceover for exercise videos |

### Infrastructure

| Service | Role |
|---|---|
| **Cloud Run** | Hosts the Rena agent (min 1 instance — no cold-start voice drops) |
| **Firestore** | All user data — logs, plans, goals, prompts, insights, video jobs |
| **Cloud Storage** | Exercise videos + vision board images |
| **Firebase Hosting** | PWA web companion |
| **Cloud Build** | CI/CD — GitHub push triggers build + deploy |

### Application stack

- **iOS:** SwiftUI, AVAudioEngine, URLSessionWebSocketTask
- **Web PWA:** Vanilla JS, Web Audio API + AudioWorklet, WebSocket, Service Worker
- **Backend:** Python, FastAPI, Google ADK

---

## Architecture

{% include diagrams/rena-architecture.html %}

**Voice session data flow:**

{% include diagrams/rena-voice-session.html %}

---

## The exercise video pipeline

One of the more ambitious features: AI-generated coaching videos for workout exercises, generated on demand and cached forever.

```
1. Gemini 2.5 Flash writes a coaching script
   (setup cues, movement feel, breath, safety — BLOCK_NONE filters
    so anatomical terms pass through)

2. Random trainer gender picked for visual variety

3. Veo 2 job submitted with exercise + muscles + script as direction
   "No text, subtitles, captions or overlays on screen"
   → returns job_id immediately; stored in Firestore

4. iOS/web polls every 5s for status

5. Google Cloud TTS (en-US-Neural2-F) generates coaching voiceover
   We tried matching a separate trainer voice to the video — the timing
   never lined up. The fix: use Rena's own voice throughout.
   Same voice the user has been talking to all along.

6. ffmpeg muxes Veo video + TTS audio into a single .mp4

7. Uploaded to GCS — same exercise never regenerates

8. AVQueuePlayer + AVPlayerLooper plays seamlessly on iOS
```

Exercises with AI-generated videos available today: Bodyweight Squats, Plank, Walking Lunges, Elliptical Trainer.

---

## Key challenges

### 1. Getting Gemini Live to behave inside ADK

The demo was the easy part. In a longer conversation, Gemini Live would sometimes interrupt itself, end a turn early, or go quiet right after saving a meal.

I gave each part of the app its own prompt in Firestore. That let me change one instruction, try the same conversation again, and hear the difference in seconds.

Key prompt techniques:
- **`[RENA MEMORY]` block** injected at session start — goal, today's calories, recent meals, workouts, weight trend — so Rena never has to ask what you've already told her
- Explicit post-tool-call instructions: *"after saving, tell the user what you logged in one sentence and wait"*
- `thinking_budget=0` via a monkey-patch on `Gemini.connect()` — ADK's standard config path silently dropped `thinking_config` before it reached the Live API

### 2. Real-time save indicators

When Rena calls a tool there's a gap — the user doesn't know if something is happening or if the session stalled. Before each tool runs, the backend sends `{"type": "tool_status", "message": "Logging your meal…"}` over the WebSocket. The voice overlay immediately updates in real time — users see *"Building your workout plan…"* instead of silence.

### 3. iOS audio engine continuity

`AVAudioEngine` is notoriously fragile — audio interruptions can destroy it, and restarting introduces latency. We keep the engine running continuously between sessions, routing PCM frames through an `AVAudioMixerNode` tap rather than restarting on every session open.

### 4. Veo 2 audio matching

I first tried combining a trainer's recorded instructions with a video from Veo. The voice and the movement kept getting out of sync.

I switched to the same text-to-speech voice Rena uses in the app (`en-US-Neural2-F`). That gave me a familiar voice for the coaching clips. Getting each cue to line up with the movement was a separate problem.

### 5. Timezone-aware context

*"What did I eat today?"* is hard when users are in different timezones and the server runs in UTC. We added `tz` to the WebSocket URL, cached it per session, and inject `[CURRENT_LOCAL_TIME]` into every prompt so Rena always knows the user's local date.

### 6. Prompt iteration speed

8+ contexts required dozens of prompt iterations each. The Firestore-backed system meant zero redeploys. A `seed_prompts.py` script keeps prompts in version control and syncs to Firestore on demand.

---

## Try it yourself

**iOS app:** Clone [github.com/aag1091-alt/Rena](https://github.com/aag1091-alt/Rena), open `ios/Rena/Rena.xcodeproj` in Xcode, run on a physical iPhone. The app connects to the live Cloud Run backend — no local server needed.

---

## What's next

- Push notifications for morning nudges
- Gallery scan — Rena proactively finds food photos you already took
- Pattern filling — if nothing is logged by noon, Rena asks about your usual routine
- Streak milestones with Imagen-evolved vision boards
- watchOS for passive tracking

---

## App screenshots

<div class="screens">
  <figure>
    <picture>
      <source type="image/webp" srcset="{{ '/assets/images/rena-home.webp' | relative_url }}">
      <img width="360" height="778" loading="lazy" decoding="async" src="{{ '/assets/images/rena-home.jpeg' | relative_url }}" alt="Rena home screen">
    </picture>
    <figcaption>Home</figcaption>
  </figure>
  <figure>
    <picture>
      <source type="image/webp" srcset="{{ '/assets/images/rena-history.webp' | relative_url }}">
      <img width="360" height="778" loading="lazy" decoding="async" src="{{ '/assets/images/rena-history.jpeg' | relative_url }}" alt="Rena history screen">
    </picture>
    <figcaption>History</figcaption>
  </figure>
  <figure>
    <picture>
      <source type="image/webp" srcset="{{ '/assets/images/rena-plan.webp' | relative_url }}">
      <img width="360" height="778" loading="lazy" decoding="async" src="{{ '/assets/images/rena-plan.jpeg' | relative_url }}" alt="Rena plan screen">
    </picture>
    <figcaption>Plan</figcaption>
  </figure>
  <figure>
    <picture>
      <source type="image/webp" srcset="{{ '/assets/images/rena-scan.webp' | relative_url }}">
      <img width="360" height="778" loading="lazy" decoding="async" src="{{ '/assets/images/rena-scan.jpeg' | relative_url }}" alt="Rena scan screen">
    </picture>
    <figcaption>Scan</figcaption>
  </figure>
</div>

---

*Built with Google Cloud, Gemini Live API, Veo 2, Imagen, and Google ADK for the Gemini Live Agent Challenge 2026.*

*Another take on streaming live audio from a phone: [near real-time transcription with faster-whisper on my own server]({% post_url 2026-04-12-live-audio-transcription-whisper %}).*

*Rena's need to remember users across sessions is where [VaultMem]({% post_url 2026-03-21-vaultmem-encrypted-memory-for-ai-agents %}) started — an encrypted memory library for AI agents.*
