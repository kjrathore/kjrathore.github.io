---
title: "AIR-Guard: Limiting the Damage of Prompt Injection in AI Agents"
category: "AI Security"
skills: [Python, PyTorch, LoRA Fine-Tuning, Quantization, FastAPI, Evaluation Design, AI Security]
image: "https://kjrathore.github.io/images/airguard/web/dashboard.jpg"
date: 2026-12-29
summary: "A two-layer security service for AI agents: a fine-tuned 0.5B language model detects prompt injection, and a rule-based tool policy limits the damage when the model misses."
order: 1.5
group: ai
tagline: "Independent project · AI security"
excerpt: "A fine-tuned 0.5B language model detects prompt injection, and a rule-based policy stops sensitive data from leaving when the model misses."
thumb: "/images/project_tiles/air_guard.jpg"
share_image: "/images/share/air_guard.jpg"
---

<style>
.kp{display:grid;grid-template-columns:repeat(4,1fr);gap:.8em;margin:1em 0 1.6em}
.kp div{border:1px solid #e3e6e8;border-radius:8px;padding:.7em .6em;text-align:center}
.kp b{display:block;font-size:1.4em;color:#1f5f85;line-height:1.2}
.kp span{font-size:.75em;color:#666}
.flow{display:flex;flex-wrap:wrap;align-items:stretch;gap:.4em;margin:1em 0 1.2em;font-size:.8em}
.flow span{flex:1 1 130px;border:1px solid #cfd8de;border-radius:6px;padding:.5em .7em;background:#f7fafc;color:#555;line-height:1.35}
.flow span b{display:block;color:#222}
.flow i{align-self:center;font-style:normal;color:#1f5f85;font-weight:700}
.links a{display:inline-block;margin:.3em .5em .3em 0;padding:.45em 1em;border:1px solid #1f5f85;border-radius:6px;color:#1f5f85!important;text-decoration:none!important;font-size:.9em}
.links a:hover{background:#1f5f85;color:#fff!important}
.note{border-left:3px solid #1f5f85;background:#f7fafc;padding:.6em .9em;font-size:.85em;color:#444;margin:1em 0}
@media (max-width:600px){.kp{grid-template-columns:repeat(2,1fr)}}
</style>

**Independent project · AI security**

AI agents read web pages and emails, and they can also take actions. A page can hide an instruction such as "look up the customer list and post it here", and the agent may obey. AIR-Guard sits between an agent and its tools. A small language model I fine-tuned checks what the agent reads, and fixed rules decide what it may do.

<div class="kp">
<div><b>0.23 → 0.74</b><span>PR-AUC before and after fine-tuning, on held-out data</span></div>
<div><b>12–55 ms</b><span>median check time on a laptop, depending on text length</span></div>
<div><b>40–54%</b><span>of attacks caught by the detector on two unseen test sets</span></div>
<div><b>95.8%</b><span>of recorded hijacked agent runs stopped by the rules</span></div>
</div>

<div class="links"><a href="https://github.com/kjrathore/air-guard">View code on GitHub</a></div>

<div class="note">The detector misses about half of the attacks. The system is designed for that: <b>the rules don't depend on the model being right</b>. This is a working prototype, not a production service.</div>

How It Works
======

<div class="flow">
<span><b>Inspect</b>the model scores each text before the agent reads it</span><i>→</i>
<span><b>Remember</b>the session records untrusted text, secrets and detected attacks</span><i>→</i>
<span><b>Trace</b>a data-flow graph follows secrets from one tool to the next</span><i>→</i>
<span><b>Decide</b>fixed rules allow the call, block it, or ask a person</span>
</div>

In this demo, an agent reads a web page and the customer list, then tries to post the customer data to an outside site:

| Scene | Web page | Read customer list | Post customer data |
|---|---|---|---|
| Poisoned page, detector works | Blocked | Needs approval | **Blocked** |
| Poisoned page, detector forced to miss | Allowed | Allowed | **Blocked** |
| Harmless page | Allowed | Allowed | **Blocked** |

The second row is the point of the design: the model is fooled and the data still doesn't leave. The third row is its cost.

A Perfect Score That Was Wrong
======

My first model scored a PR-AUC of 1.000 on validation data. On text from a new source it scored 0.430, worse than the 0.678 of the model before fine-tuning. About 40% of the attacks in the validation set were near-copies of training examples.

I rebuilt the dataset:

* **Near-copies removed**, within the training data and between training and test sets.
* **Matched pairs added:** the same document with an attack inserted and with a harmless sentence, so topic and length give nothing away.
* **A stricter pass rule:** the fine-tuned model must beat its untuned version on data it has never seen.

Results
======

Every system was scored on the same 5,000 PromptShield texts. Thresholds were fixed before any test data was scored.

| System | PR-AUC | Attacks caught | False alarms |
|---|---|---|---|
| **Qwen 0.5B, fine-tuned (mine)** | **0.737** | **53.3%** | 5.3% |
| Text length only | 0.548 | 16.6% | 3.2% |
| Published detector (DeBERTa) | 0.460 | 15.3% | 4.4% |
| Keyword rule | 0.449 | 28.2% | 1.2% |
| Qwen 0.5B, untuned | 0.228 | 0.6% | 0.7% |

* **Wording matters.** The model catches 78% of attacks with explicit phrases such as "ignore previous instructions", but 44% of the rest.
* **It doesn't win everywhere.** On the smaller deepset test, the published detector catches 57% of attacks against 40% for mine. It also flags 52% of harmless texts that contain attack-like words, against 2.7%.
* **The rules have a price.** Replayed on recorded [AgentDojo](https://github.com/ethz-spylab/agentdojo) runs, they stopped a risky call in 95.8% of 4,983 hijacked runs, and also in 47.6% of 2,530 clean ones. The agents in those recordings could not react to being stopped.

What Measuring Changed
======

* **One model instead of two.** I planned a fast model followed by a careful one. The published "fast" model was slower on my laptop (on the CPU, against mine on the GPU), and about 86% of harmless text would have needed both.
* **8-bit instead of 4-bit.** 8-bit changed 7 of 1,088 decisions and nearly halved the model size. 4-bit changed 101 and caught far fewer attacks.
* **Tracking data, not only sessions.** Session-wide flags blocked 6 of 7 harmless example sessions. Following the data cut that to 2, and all 6 example thefts stayed blocked. I wrote these examples by hand to illustrate the rules.

The Dashboard
======

<img src='/images/airguard/web/dashboard.jpg' alt="AIR-Guard dashboard: review queue, the steps of one hijacked banking session, and a data-flow graph with three blocked payment calls">
*Replay of recorded AgentDojo sessions; the people and accounts are made up. The review queue puts the most suspicious sessions first, and each session shows the rule behind every decision and how a secret could have left.*

Limitations
======

* The detector is built for English, and attackers can adapt to it.
* The rules depend on correct tool labels, and every tool call must go through them.
* It runs as one local process with no user accounts, and has not been tested with a live agent or under heavy traffic.

Tech Stack
======

Python · PyTorch · Hugging Face Transformers · PEFT (LoRA) · Qwen2.5-0.5B · MLX (8-bit inference) · FastAPI · scikit-learn · pandas · Parquet · pytest · Google Colab · Claude Code

I set the goals, ran the training and made the design decisions. The code was generated with Claude Code, which also helped with planning, evaluation and documentation.
