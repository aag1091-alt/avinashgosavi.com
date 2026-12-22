---
layout: post
date: 2026-12-21 12:30:00 -0800
title: "Training a model with Tinker"
permalink: /post/training-a-model-with-tinker/
description: "How I actually train and publish the NetConfig model on Thinking Machines' Tinker — no GPU of my own, $0 on the free tier, LoRA on Inkling 2 Mini — with the real training recipe, the publish steps, a starter repo, and the honest limits."
tags: ["AI", "Networking", "Open source"]
image: /assets/og/training-a-model-with-tinker.png
---

I trained NetConfig from my laptop. A Python script ran on my machine, and [Tinker](https://tinker-docs.thinkingmachines.ai/tinker/sdk-cheatsheet/index.md) ran the model on GPUs at Thinking Machines Lab. The runs I describe here cost me **$0** on the free tier.

The surprise came when I more than doubled the training set. The model trained on 105,406 records still held its own against one trained on 239,132. I’ll walk through how I trained, tested, and published both, building on the [original plan](/post/building-a-purpose-built-small-model-the-prework/) and the [YANG dataset](/post/teaching-a-small-model-the-yang-schema-and-benchmarking-it/).

## The pipeline, in one picture

{% include diagrams/netconfig-publish-pipeline.html %}

Training is step three. I spent most of my time on the steps around it, checking the labels before each run and comparing the results afterward.

## What Tinker actually is

{% include diagrams/netconfig-tinker-loop.html %}

Three ideas make Tinker different from the "rent a GPU and SSH in" route I described in the prework post:

- **The model lives on their side.** The base model stays resident on Tinker's GPUs. Your code sends tokenised batches over an API and gets back loss and gradients. There is no CUDA to install, no driver to match, no machine to keep alive.
- **You write the loop.** Tinker is not a one-click "upload CSV, get model" product. It gives you training primitives — `forward_backward`, `optim_step`, `save_state` — and you orchestrate them. That sounds like more work; in practice the [Tinker Cookbook](https://github.com/thinking-machines-lab/tinker-cookbook) has a supervised fine-tuning recipe that does the loop for you, and its [first SFT tutorial](https://tinker-docs.thinkingmachines.ai/tutorials/basics/first-sft/index.md) is a good place to start.
- **You train a LoRA adapter, not the whole model.** The base model stays frozen. Only a small set of adapter weights learns — in our case rank 32, about 1.48 GB of adapter on top of the base. That is what makes a run cheap, fast to download, and easy to publish: you are shipping the adapter, not a 50 GB model.

Our base model is [Inkling 2 Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini), Thinking Machines' open model (26.4B parameters total, 3.4B active per token — it's a mixture-of-experts model). On Tinker's free tier it is available under a specific model ID, `thinkingmachines/Inkling-2-Mini:peft:65536:free`. Every run in this project uses only that free ID. There is no paid fallback in our training scripts: if the free ID were rejected, the run would stop. The $10 balance I deposited when I opened the account is still $10.

## Step 1: Make data the model can learn from — and prove every label

No teacher model is involved in this project, and no bigger model writes the answers. The supervision comes from the schema itself:

- [pyang](https://github.com/mbj4668/pyang) extracts facts from the native YANG modules for IOS XE 26.2.1 (Catalyst 9300 family) — every path, type, and range the device defines.
- Training records are generated from those facts across five task families: path-meaning, instance-validity, state reconstruction, typed edits, and range satisfiability.
- Every verdict is computed by [yangson](https://github.com/CZ-NIC/yangson), which validates each instance against the schema library. If yangson can't prove it, the record doesn't go in.

The final corpus, finished on Dec 16, is **239,139 train records / 15,570 dev / 50,297 held-out**, with zero verification errors and 97.6% coverage of the schema's normalised paths. The dashboards are public: the [coverage map](https://aag1091-alt.github.io/netconfig-slm/) and the [build log](https://slm.aag1091.com/).

The file Tinker consumes is ordinary chat-format JSONL — one conversation per line:

```json
{"messages": [
  {"role": "user", "content": "Is this instance valid for /native/interface/GigabitEthernet? …"},
  {"role": "assistant", "content": "Valid. …"}
]}
```

That's it. If your problem can be expressed as prompt → checked answer, your dataset can look exactly like this. (The example above is shortened; the real records carry the full instance and the full verdict.)

## Step 2: Freeze a snapshot

Before any run, I freeze the exact records it will train on, hash the file, and check overlap against the dev set, the held-out sets, and both benchmarks. Zero overlap is a hard rule: a benchmark you've trained on proves nothing. Each published checkpoint names the snapshot it came from, so anyone can tell what it saw.

## Step 3: Train — the recipe we actually run

This is the whole recipe, simplified only by removing checkpoint-pruning and resume bookkeeping. The real scripts are in the [project repo](https://github.com/aag1091-alt/netconfig-slm) (look for the `yang-learn/tinker-*` folders):

```python
from tinker_cookbook.renderers import TrainOnWhat
from tinker_cookbook.supervised import train
from tinker_cookbook.supervised.data import FromConversationFileBuilder
from tinker_cookbook.supervised.types import ChatDatasetBuilderCommonConfig

common = ChatDatasetBuilderCommonConfig(
    model_name_for_tokenizer="thinkingmachines/Inkling-2-Mini",
    renderer_name="tml_v0",
    max_length=4096,
    batch_size=32,
    train_on_what=TrainOnWhat.ALL_ASSISTANT_MESSAGES,  # loss on answers only
)

dataset = FromConversationFileBuilder(
    file_path="train.jsonl",   # the frozen snapshot from step 2
    common_config=common,
    test_size=0,
)

config = train.Config(
    model_name="thinkingmachines/Inkling-2-Mini:peft:65536:free",  # free tier only
    dataset_builder=dataset,
    learning_rate=5.4e-4,
    lr_schedule="linear",
    num_epochs=1,
    lora_rank=32,
    save_every=250,
)

import asyncio
asyncio.run(train.main(config))
```

The settings, and why:

| Setting | Value | Why |
| --- | --- | --- |
| Base model | Inkling 2 Mini, free PEFT ID | $0, and no paid fallback in the script |
| LoRA rank / alpha | 32 / 32, all-linear | Big enough for a narrow schema job; small enough to ship |
| Batch size | 32 | The cookbook's working point for this model |
| Learning rate | 5.4e-4, linear decay | The cookbook's recommended rate for this base (`get_lr`) |
| Epochs | 1 | One pass. More passes on the same mixture did not help |
| Max length | 4,096 | Our records render at ~600 tokens at p99; this is headroom |
| Loss | Assistant messages only | The model learns to produce answers, not to imitate questions |

Under the hood, the cookbook loop is just the two Tinker primitives, repeated per batch. If you want to write your own loop instead — for a custom loss, or reinforcement learning later — it looks like this (simplified from the [Tinker SDK cheatsheet](https://tinker-docs.thinkingmachines.ai/tinker/sdk-cheatsheet/index.md)):

```python
import tinker
from tinker import types

service = tinker.ServiceClient()  # reads TINKER_API_KEY from the environment
training = service.create_lora_training_client(
    base_model="thinkingmachines/Inkling-2-Mini", rank=32
).result()

# ... tokenise each example into a Datum, with loss weights
#     0.0 on prompt tokens and 1.0 on completion tokens ...

for batch in batches:
    training.forward_backward(batch, "cross_entropy").result()
    training.optim_step(types.AdamParams(learning_rate=5.4e-4)).result()

checkpoint_path = training.save_state("netconfig-v1").result().path
# -> tinker://.../weights/final
```

That's the "anyone can do this" part, honestly stated: the training code is about a page. The months of work in this project are in the dataset and the graders around that page.

In one pass over 105,406 records, v71’s loss fell from 4.01 to 0.096. I then trained v143 on 141,884 records, v270 on 195,635, and v371 on 239,132. None clearly beat v71 across the full benchmark suite. With the larger, naturally distributed dataset, the model actually got worse at following the required output format. That’s why I kept v71 as the default.

## Step 4: Bench before you publish

Training finishing is not a result. Every checkpoint gets graded before it gets published, on the same frozen tests, mechanically — no human judgement in the loop:

- **Bench v1** — my frozen 217-item set. v71: **206/217 (94.9%)**, vs 77.4% for the earlier Qwen3-4B model and 3.2% for the untuned base (a format failure, not a knowledge failure).
- **[NetConfEval](https://aliireza.github.io/files/netconfeval-conext24.pdf)** — the external CoNEXT 2024 benchmark, checked for zero overlap first. Translation 0.982 and conflict-flag accuracy 0.971 for the fine-tuned model, up from 0.909 / 0.458 for the base.

Checkpoints that regress on part of the suite still get published — but labelled **experimental**, with the regression on the card. v71 stays the recommended default until something beats it across the board. Publishing a checkpoint is not endorsing it.

## Step 5: Download the adapter

A finished Tinker checkpoint exports as a completely standard PEFT adapter:

- `adapter_model.safetensors` — 1,484,522,693 bytes, 434 tensors
- `adapter_config.json` — rank 32 / alpha 32, target modules all-linear

One small patch is needed: the exported config's `base_model_name_or_path` can be empty, so set it to `thinkingmachines/Inkling-2-Mini` (the same patch Tinker's own push-to-Hugging-Face helper applies). Then anyone's PEFT tooling can load it — there is nothing Tinker-specific left in the artefact.

## Step 6: Publish on Hugging Face

Publishing is an upload plus a model card. Later checkpoints go in as subfolders of the same repo, never as new repos:

```python
from huggingface_hub import HfApi

HfApi().upload_folder(
    folder_path="adapter/",                      # the files from step 5
    path_in_repo="checkpoints/v-next",           # v71 lives at the repo root
    repo_id="aag1091/netconfig-yang-inkling-2-mini",
    repo_type="model",
)
```

The model is public, Apache 2.0, here: **[aag1091/netconfig-yang-inkling-2-mini](https://huggingface.co/aag1091/netconfig-yang-inkling-2-mini)**.

The model card matters as much as the upload. Ours carries: the exact snapshot and recipe, the bench scores, and the caveat in plain words — *schema-valid is not device-accepted*. These scores grade whether a config obeys the rules on paper, not what a live switch does when the config lands. A card that hides that is marketing, not engineering.

## Step 7: Let people actually try it

A model page nobody runs is a claim nobody can check. So there are two public demos:

- **[netconfig-tinker-demo](https://github.com/aag1091-alt/netconfig-tinker-demo)** — the minimal starter from this post: the training script above, a tiny sample dataset, the publish script, and a sampling snippet. Clone it, put in your own JSONL, and the shape of the whole workflow is in front of you.
- **[netconfig-demo](https://github.com/aag1091-alt/netconfig-demo)** — the real-world test harness for the published checkpoints: it samples a checkpoint on Tinker's free tier, applies its typed edits with deterministic code, and grades the *outcome* — format, applies, intent, preservation, and a fresh yangson validation of the post-edit state. Its README is blunt about its own limits, including that the Batfish rung reports "not run" when Batfish doesn't answer, rather than faking a result.

The related write-up of the method — prediction heads and small models for on-device tasks — is also published as a preprint: [Training Small Language Models for On-Device Tasks with Schema-Guided Synthetic Data](https://zenodo.org/records/25432034) (DOI: 10.5281/zenodo.25432034).

## If you want to do this yourself

The checklist is short:

1. **Get a Tinker account and an API key**, and set `TINKER_API_KEY`. Start with the free model IDs — check what your account offers before assuming any cost.
2. **Install the tools:** `pip install tinker tinker-cookbook`.
3. **Make a small, checked dataset first.** Our early checkpoint trained on just 320 records and already scored 42.4% (from a 3.2% base). A smoke run on a few hundred records tells you whether your format and recipe work, for $0, before you generate anything at scale.
4. **Freeze a test set you never train on.** Do this before the first run, not after the first good score.
5. **Train one epoch, bench, and only then decide** whether more data, a different mixture, or a different rank is actually the lever.
6. **Publish the adapter with its scores and its caveats.** Subfolders for later checkpoints; one repo, one card, kept honest.

You do not need: a GPU, a Kubernetes cluster, a teacher model, or a budget. You do need: data you can verify, and the discipline to bench before you publish.

## The honest caveats

- **The free tier is rate-limited.** Runs pause and throttle; that's expected, not an error. Periodic checkpoints also expire (ours were set to 30 days), so download anything you care about.
- **The adapter is not a standalone model.** It loads on top of the public Inkling 2 Mini base — and that base is large in bf16 (~53 GB), so local serving wants 32 GB+ RAM-class hardware. That's exactly why the demo samples the hosted checkpoints on Tinker instead.
- **Schema-valid is not device-accepted** — repeated here because it's the caveat that matters most for networking. Closing that gap, with real device readback, is later work.
- **The mix of examples mattered.** Before adding more records, I’d check which tasks those records represent and which failures they might fix.

## What's next

I want the model to propose a small, typed change plan that code can validate before it reaches a device. Now I’m testing how small that model can be. Could a 270M or 135M model run on the device itself? One 135M adapter found a way to avoid making a bad change. It asked for clarification on every single case.

If you try this recipe, I’d love to hear which examples made the biggest difference in your runs.
