---
title: "Replacing LiteLLM and Langfuse with a Single Bifrost Pod"
date: 2026-12-18
draft: false
description: "Replacing LiteLLM, PostgreSQL, Redis and Langfuse with one Bifrost LLM gateway pod on k3s, and what broke: a hung llama-server, a silent model, my own outage."
tags:
  - kubernetes
  - ai
  - llm
  - llm gateway
  - homelab
  - monitoring
  - observability
  - rate-limiting
  - performance
  - self-hosted
featuredImage: /images/replacing-litellm-and-langfuse-with-bifrost/featured.jpg
---

Here we are.

Another gateway, another migration. This time it is the LLM gateway in my Milano lab, the one that sits between my clients and a small ARM box that runs Qwen on the CPU. It was **LiteLLM**, with **PostgreSQL**, **Redis** and a whole **Langfuse** stack next to it. Now it is one **Bifrost** pod with a SQLite file on a 1 Gi volume.

I did not do this because LiteLLM is bad. I did it because I looked at what I was actually using, and it was not much.

<!--more-->

## Introduction

The setup is a single-node k3s cluster called `judge`, and an inference host called `einstein`: an Orange Pi 6 Plus (CIX P1, 8 usable cores, 32 GB RAM), no GPU in the game, running `llama-server` with Qwen3.5-9B Q4_K_M. About 7 tokens per second. Slow, yes, but it is mine, and it is enough for agents that can wait.

In front of it I had a gateway. Clients talk to the gateway with a virtual key, the gateway talks to einstein. That is the whole job.

This post is the story of replacing the gateway, and of the things that broke on the way. None of them were Bifrost's fault, and none were the ones I expected.

## The Problem

Let me list what was running for one OpenAI-compatible endpoint:

| Component | What it did for me |
|---|---|
| LiteLLM | routing, virtual keys, rate limits, UI |
| PostgreSQL | LiteLLM state |
| Redis | cache (nobody was hitting it) |
| Langfuse (+ its own stores) | traces of prompts and answers |

Four things to patch, back up and monitor, for a box that answers one request every few minutes.

And what did I really use? A UI to see what is going on. Virtual keys, so that a client has a key I can revoke. Metrics, so that Grafana can draw something. And the LLM backend. That is the list. **Traces and cache were not on it.** I was not reading the prompts, and a cache on a 7 tok/s CPU box with unique prompts is decoration.

## LiteLLM alternatives: why Bifrost

The first option was the lazy one: keep LiteLLM, switch off Langfuse. But LiteLLM needs PostgreSQL for the virtual keys and the UI, so the Postgres stays. One out of four gone. Naaa.

The second one: write a 200-line proxy that checks a bearer token and forwards. It would work for a week, and then I would be maintaining a gateway.

The third one is [Bifrost](https://github.com/maximhq/bifrost): a single Go binary, OpenAI-compatible, with virtual keys, rate limits, a UI, a native `/metrics` endpoint and SQLite for its state. Naaaa on the first two. Enter the third.

## LiteLLM to Bifrost: what I kept, what I dropped

Before touching anything I wrote a parity table. This is the part I would repeat on any migration.

| Feature | Before | After |
|---|---|---|
| UI | LiteLLM UI | Bifrost UI |
| Virtual keys | Postgres | `governance.virtual_keys` in `config.json` |
| Rate limit | LiteLLM | `rl-default`: 60 req/min, 500k tokens/h |
| Metrics | LiteLLM exporter | native `/metrics` |
| Backend | einstein | einstein |
| Prompt/answer traces | Langfuse | **dropped** |
| Cache | Redis | **dropped** |
| Default `max_tokens` | `default_max_tokens: 512` | **no equivalent found** |

The last row is the uncomfortable one. LiteLLM silently injected a 512-token cap. Bifrost does not. On a 2-slot, 7 tok/s backend that matters, and I will come back to it.

## Bifrost on k3s: the architecture

{{< mermaid >}}
flowchart LR
    C[Client, Bearer sk-bf] -->|HTTP /v1/chat/completions| T[Traefik]
    T --> B[Bifrost pod, SQLite on 1Gi PVC]
    B -->|OpenAI API, timeout 600 s| E[einstein, llama-server :8080]
    VM[VictoriaMetrics] -->|scrape /metrics every 60 s| B
    G[Grafana] --> VM
{{< /mermaid >}}

Everything lives in one namespace, `stargate`: a ConfigMap, a Secret, a PVC and a Deployment.

A few choices that are worth explaining, because I got them wrong at least once:

- **Strategy `Recreate`.** SQLite on a ReadWriteOnce volume: two pods on it is a bad idea. The price is a few seconds of downtime on every rollout.
- **`allow_private_network: true` on the provider.** einstein has a private IP, and Bifrost refuses private destinations by default (`connection to private IP ... not allowed`). Sensible default. Not for my lab.
- **A custom provider with `base_provider_type: openai`.** einstein speaks the OpenAI dialect. Bifrost does not need to know it is `llama-server`.
- **`enforce_auth_on_inference: true`.** No key, no inference. A wrong key gets a 401, and so does no key.
- **`whitelisted_routes: ["/metrics"]`.** Otherwise the scraper gets a 401 too. This one was found by the test, not by reading the docs.

The config itself is a ConfigMap, with the secrets injected from environment variables:

```json
{
  "client": { "enforce_auth_on_inference": true, "whitelisted_routes": ["/metrics"], "log_retention_days": 30 },
  "providers": {
    "einstein": {
      "keys": [{ "name": "einstein", "value": "none", "models": ["Qwen3.5-9B-Q4_K_M.gguf"], "weight": 1 }],
      "network_config": {
        "base_url": "http://<einstein>:8080",
        "default_request_timeout_in_seconds": 600,
        "allow_private_network": true
      },
      "custom_provider_config": { "base_provider_type": "openai" }
    }
  },
  "config_store": { "enabled": true, "type": "sqlite", "config": { "path": "/app/data/config.db" } },
  "logs_store":   { "enabled": true, "type": "sqlite", "config": { "path": "/app/data/logs.db" } }
}
```

The admin password, the virtual key (`sk-bf-...`) and the encryption key are in a Secret that never touches the repository: the committed file only has `CHANGE_ME_*` placeholders.

## Tests First, Then the Cutover

I did not want to "try it and see". The plan had three steps: build a test script, run it against the new gateway, and only then move the traffic.

The script has 14 checks. The ones I like:

1. UI answers on `/`.
2. No key returns 401. A wrong key returns 401.
3. `/metrics` is open for the scraper (200).
4. **Inference still needs a key**, even though `/metrics` is open.
5. `Authorization: Bearer` works.
6. The model list contains `einstein/Qwen3.5-9B-Q4_K_M.gguf`.
7. A real completion has non-empty content and populated `usage`.
8. **Field parity**: what einstein returns directly must come back through the gateway. Bifrost may add empty fields, but must not drop one.

The nine gateway-only checks pass (auth, metrics, model list). The ones that need einstein are another story.

Then the cutover and the decommission: delete the `langfuse` namespace, remove LiteLLM, Postgres and Redis, keep the database dumps **outside** the repository for a while, and clean the documentation, the resource tables and the upgrade scripts of everything that no longer exists. If you leave dead workloads in your pre-upgrade checks, they will fail at the worst moment.

## What Broke on the Way

### The pod that never became ready

First deploy, `CrashLoopBackOff`. Bifrost needs 20 to 90 seconds to cold-start on my disk, and my liveness probe had no patience. A `startupProbe` on the port (30 tries, 10 seconds apart) fixed it. It is the classic one: liveness is not for starting.

### The test that was wrong

I had written a check for `reasoning_content` that failed, and I started to look at Bifrost. Wrong direction: the test was wrong. A direct call to einstein and a call through the gateway should have **the same fields**, so that is what the test should compare. Lesson: when a test fails, I first check the test.

### einstein hangs

This is the one that cost most of the afternoon.

During the tests einstein stopped answering. `systemctl` said `active`, the process was alive, `curl /health` timed out, CPU at 0%. A watchdog (cron every 5 minutes, `curl --max-time 10 /health`, restart if not `ok`) restarted it, and I made the first wrong call of the day: I assumed the watchdog was killing the server under load, and I told myself that removing it would be low risk.

I read the journal instead. Every worker thread had printed the same line:

```
iqk/fa/iqk_fa_templates.h:1157: GGML_ASSERT(S > 0) failed
```

So not a load problem. A real hang, in the flash-attention kernel of `ik_llama.cpp`, on the second or a later request of a slot, with `--parallel 2`. The watchdog restarts were **correct**. I put it back.

It is a known bug (ik_llama.cpp issue #1149), fixed upstream weeks after my build. That raised the obvious question: update the fork, or move to upstream `llama.cpp`?

This is the Bifrost LLM Logs view of that afternoon: 42 requests, **45% success**, p95 around 91 seconds. The red bars are not Bifrost. They are einstein, restarting.

![Bifrost LLM Logs: 42 requests, 2.53k tokens, p95 around 91 s, a success rate that tells the story of a bad afternoon.](/images/replacing-litellm-and-langfuse-with-bifrost/featured.jpg)

### ik_llama.cpp or llama.cpp?

I looked for benchmarks for this board and found only one same-board comparison, on a 35B MoE in a very aggressive quantization, where ik_llama.cpp wins by a lot. Not my model. So I measured, with `llama-bench` on the same GGUF, 8 threads, CPU only:

| Model | Runtime | pp64 (tok/s) | tg32 (tok/s) |
|---|---|---:|---:|
| Qwen3.5-9B Q4_K_M | ik_llama.cpp | 30.25 | 6.77 |
| Qwen3.5-9B Q4_K_M | llama.cpp | 29.43 | 7.06 |
| a 9B fine-tune, Q4_K_M | ik_llama.cpp | 29.71 | 5.85 |
| a 9B fine-tune, Q4_K_M | llama.cpp | 28.06 | 3.21 |

On the model I actually run, the two runtimes are **the same** (under 5% apart). So the decision was not about speed. It was about reliability: upstream has no assert with two slots, and I do not have to carry a fork. I tested it on a spare port with four concurrent and three consecutive requests, no assert, then moved the service.

Two other things I tried, and the data said no:

- **Pinning to the big cores.** The SoC has 8 Cortex-A720 and 4 A520. `taskset` on the A720 changed nothing: generation is limited by memory bandwidth, not by compute.
- **A "better" fine-tune** with more downloads and likes. It was 14% slower on ik and half the speed on upstream. Weights read per token decide everything on this box.

### The outage I caused

I switched the unit to the new binary and `einstein` went down for about two minutes, 13 restarts in a row. The binary could not find its shared library when started by the service user: the RUNPATH pointed to my build directory in my home, which the service user cannot read. In my test, I ran it as myself, so it worked. A one-line fix (`Environment=LD_LIBRARY_PATH=...` in the unit) and a lesson I keep relearning: **test as the user the service runs as**.

### The model that never answered

Last one. With the new runtime I sent a simple request: write an iterative Fibonacci in Python, `max_tokens: 600`. The response had `content: null`.

Qwen3.5 is a reasoning model. With ik_llama.cpp the reasoning came inline and `/no_think` worked. Upstream llama.cpp **ignores `/no_think`** and puts the reasoning in `reasoning_content`, leaving `content` empty until it finishes. The model spent all 600 tokens thinking about Fibonacci. Without a limit it was still thinking after 1800 tokens, more than four minutes, and the gateway would have cut the request at its old 300 s timeout.

Two changes:

1. **Switch reasoning off at the server**, with `--chat-template-kwargs '{"enable_thinking":false}'`. Same request: 272 tokens, `finish: stop`, about 39 seconds, a correct function with type hints and a docstring.
2. **Raise the gateway timeout** to 600 s.

The trade-off is quality on hard problems. It is a flag, so it can come back.

## The Dashboard

If it is not on a dashboard, it does not exist. Bifrost exposes `bifrost_*` metrics on `/metrics`, and the scraper takes them every 60 seconds. I built a dashboard with 21 panels following my own monitoring standard, one fixed layout for every dashboard I make:

| Row | What it answers |
|---|---|
| SUMMARY | is it up, restarts, chat requests, latency, in flight, output tokens, data age |
| APPLICATION | requests, errors by type, latency, tokens per second, gateway overhead, HTTP status |
| SYSTEM | the gateway pod: CPU and memory against their limits |
| BUSINESS | does the user get an answer: chat success, completions per hour, output tokens per key |

Every panel has a description in the form `PURPOSE | ALERT | RUNBOOK`, and there is a *data freshness* tile at the top, because the worst dashboard is the one that is quietly empty.

![Grafana dashboard for the Bifrost gateway: requests, errors by type, chat latency p50/p95/p99, tokens per second, pod CPU and memory, chat success rate.](/images/replacing-litellm-and-langfuse-with-bifrost/grafana-dashboard.jpg)

A few hours of testing on one screen: 95% chat success over 24 hours, and a gateway pod that stays well under its 512 MiB limit (235 MiB at peak).

The UI gives the rest, and it is the reason I wanted a gateway in the first place: request logs with latency, tokens and status, filterable by key, model and time. No Langfuse, no prompt storage. Thirty days of SQLite, and that is all.

## Security Considerations

- **Secrets stay out of git.** The Secret manifest in the repository has placeholders. The real values live in the cluster and in a password manager. Losing the encryption key means losing the stored data, so it is saved twice.
- **No key, no inference.** The only open route is `/metrics`, and it exposes counters, not prompts.
- **LAN only.** The hostname resolves to a private address. There is no public exposure and no VPN route.
- **Rate limit per key**: 60 req/min and 500k tokens/hour. It is not a concurrency cap: einstein has two slots, and a third concurrent request just waits.

## Conclusion

A stack of four things became one pod, and the interesting part is that the gateway was the easy part. The migration itself took a plan, a test script and an afternoon. What took the time was everything behind it: an inference server that hung, a runtime that behaves differently on a flag I had never thought about, and a model that thinks for four minutes about a function with ten lines.

If you want to repeat it, the order that worked is:

1. Write down what you actually use, not what the tool offers.
2. Build the parity table and accept what you drop.
3. Write the tests **before** the manifests.
4. Cut over, then decommission everything that is dead, including the scripts that still check it.
5. Look at the backend too. The gateway is only as good as what it forwards to.

The manual migration is a good afternoon. The test script and the dashboard are what you still have in six months.

## Reflections

This is not finished, and I would rather say so.

- **No default `max_tokens`.** LiteLLM protected me with a 512-token cap and Bifrost does not. A client that forgets the parameter can hold one of two slots for a long time. For now it is a rule for clients, not a guard in the gateway.
- **No alerts yet.** The dashboard is there, the alert rules are not.
- **No backup of the volume.** The SQLite file holds 30 days of logs and the key configuration. The configuration is in git, the logs are not, and I decided I can live with that. I would like a written reason, not a feeling.
- **Reasoning is off for everyone.** A better design is a second model, or a flag per request. On a 7 tok/s box, I am not there yet.
- **One inference host.** If einstein is down, everything is down, and the gateway can only say it politely.

Still, the pattern is the right one: fewer things in the stack, one place to look, and a watchdog you do not remove just because you misread the log.

## FAQ

**Can Bifrost replace LiteLLM?** For virtual keys, rate limits, a UI, metrics and one OpenAI-compatible backend, yes. It does not inject a default `max_tokens`, and I found no equivalent setting.

**Does Bifrost need PostgreSQL or Redis?** Not in my setup: config and logs live in two SQLite files on a 1 Gi volume, with `Recreate` as deployment strategy.

**Can Bifrost route to a llama.cpp server on a private IP?** Yes, with a custom provider (`base_provider_type: openai`) and `allow_private_network: true`.

**What do you lose without Langfuse?** Prompt and answer traces. The Bifrost UI still keeps 30 days of request logs with latency, tokens and status.

If you want the inference side of this story (the board, Armbian, llama.cpp benchmarks), read [Orange Pi 6 Plus: 45 TOPS I never got](/posts/orange-pi-6-plus-45-tops-armbian-llama-cpp/).
