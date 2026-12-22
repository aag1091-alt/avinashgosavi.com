---
layout: default
title: "NetConfig OpenEnv network benchmark"
permalink: /netconfig/
description: "NetConfig by Avinash Gosavi (aag1091). Test an AI agent on 12 network incidents, explore 432 decisions, download the benchmark and share results."
---
<div class="post-content" markdown="1">

# NetConfig OpenEnv

**Avinash Gosavi (aag1091)** · Independent network automation research

Can an agent tell when it's safe to close a network ticket? Take a shift at a ferry terminal, a night market or a busy arena. Diagnose the fault, choose a response and decide what evidence would prove recovery.

[Try the incident desk on Hugging Face](https://huggingface.co/spaces/aag1091/netconfig-openenv) · [Run your agent with the GitHub environment](https://github.com/aag1091-alt/netconfig-openenv) · [Share results](https://github.com/aag1091-alt/netconfig-openenv/issues/1)

## Four models, 12 incidents, 432 decisions

<div class="table-scroll" tabindex="0" role="region" aria-label="NetConfig scores by model and stage" markdown="1">

| Model | Overall | Diagnose | Respond | Verify recovery |
|---|---:|---:|---:|---:|
| NetConfig Qwen3-4B | 86/108 (79.6%) | 86.1% | 83.3% | 69.4% |
| Qwen2.5-1.5B Instruct | 85/108 (78.7%) | 86.1% | 72.2% | 77.8% |
| Qwen3-4B | 70/108 (64.8%) | 72.2% | 69.4% | 52.8% |
| SmolLM2-360M Instruct | 31/108 (28.7%) | 33.3% | 27.8% | 25.0% |

</div>

NetConfig led by one answer overall. Qwen 1.5B got three more recovery checks right. [Read the failure analysis](/post/netconfig-recovery-verification/) or [explore the interactive dashboard](https://slm.aag1091.com/incident-comparison/NetConfig-results.html).

## Reproduce the comparison

The public simulation has 36 distinct questions. Each model saw three answer orders (seeds 0, 7 and 42). The four Q4_K_M models used greedy selection constrained to answer letters. Each exact set earns one point. A miss still advances the incident. These scores measure choices in fixed scenarios. They cannot establish performance on live networks or unseen tickets.

- [All 432 decisions (CSV)](https://slm.aag1091.com/incident-comparison/NetConfig-decisions.csv)
- [Benchmark script and raw outputs (ZIP)](https://slm.aag1091.com/incident-comparison/NetConfig-benchmark.zip)
- [36 paired recovery decisions (CSV)](/assets/netconfig/recovery-audit.csv)
- [Operator checklist (text)](/assets/netconfig/recovery-checklist.txt)

## Submit a result or review a scenario

[Post in the community results thread](https://github.com/aag1091-alt/netconfig-openenv/issues/1). Include the model and revision, environment commit, prompt, tools, decoding settings, seeds and any prior exposure to the scenarios. Report each stage out of 36 and the total out of 108 for a full comparison. Label a single shift or a tool-assisted run separately. Include one missed decision and the evidence you think should count. Use synthetic data only.

## More NetConfig research

[How I built the YANG dataset](/post/teaching-a-small-model-the-yang-schema-and-benchmarking-it/) · [Research log](https://slm.aag1091.com/) · [Source on GitHub](https://github.com/aag1091-alt/netconfig-slm) · [Models by aag1091](https://huggingface.co/aag1091)

</div>
