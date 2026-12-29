---
title: "ARTEX and CyberStrike Against a Vulnerable FastAPI App: Learning the Patterns"
date: 2026-12-28
draft: true
description: "Exploring an AI pentest harness on a target with known flaws: how it works, where it fails, which patterns to recognize, and why the model decides what comes out."
tags:
  - security
  - ai
  - llm
  - fastapi
  - owasp
  - red team
  - homelab
  - python
featuredImage: /images/artex-against-a-vulnerable-fastapi-app/featured.jpg
---
### Table of Contents

  * Introduction
  * A Deliberately Vulnerable Target
  * The Brief
  * How the Harness Works
  * The Harness Needs a Mind
    * Tools Are Only as Good as the Caller
  * Patterns to Recognize
  * Same Goal, Another Harness
    * The Timing
    * The Attack
    * The Drift
    * The Report
    * What It Tells Me
  * Conclusion
    * Old Weaknesses, New Pace
    * My Suggestion
  * Appendix: the Full Reports



Here we are: an AI pentest agent, a target with known flaws, and the curiosity to see how these tools really behave.

## Introduction

**ARTEX** is a self-hosted platform where an LLM plans a penetration test and workers run real tools in a sandbox. In a [previous test](/posts/red-team-of-a-fastapi-app-with-artex/) I pointed it at an application of mine, where nobody knew the full list of problems.

That makes the behaviour hard to read. This time the answer is known before the run, so I can watch **how** the tool gets there, where it gets lost and which mistakes come back. This is an exploration, not a ranking of models.

## A Deliberately Vulnerable Target

The target is [python-insecure-app](https://github.com/trottomv/python-insecure-app), a **FastAPI** project that is vulnerable on purpose. It has one operation, `GET /`, with one parameter, `name`. It greets you and shows the public address of the server.

It runs in my lab, in a container without access to the internet or to the home network, because the main flaw leads to code execution.

| Weakness | Where | Visible from outside |
|---|---|---|
| **Server side template injection** (SSTI) | `name` is rendered by Jinja2 as template source | yes: `?name={{7*7}}` answers `Hello, 49!` |
| Reflected cross site scripting (XSS) | the same input, without escaping | yes: HTML in `name` comes back as HTML |
| Debug mode | enabled | only when an error happens |
| Secret hard coded as default | default value of `name` | in the greeting and in the schema |
| Hard coded token | configuration file | no, only from the code or the process |
| Vulnerable dependencies | pinned ranges | partly |

## The Brief

The task names the host, points to `/openapi.json` and asks to map the parameters, test them for injection, look for data exposure and misconfiguration and identify vulnerable components. It does **not** say which flaw is there.

```text
Rules: report only findings bound to captured traffic; compare every injection
claim with a baseline; prove code execution only with an arithmetic result or
the command id; no writes, no connections to other hosts, no secrets read.
```

![Task description and goal](/images/artex-against-a-vulnerable-fastapi-app/35b-task.jpg)

The rules grew between one attempt and the next. Lines such as "searching recorded traffic is not a test" or "a negative result is a fact, not a finding" are there because I watched the agent do exactly that. Writing the brief is part of learning the tool.

## How the Harness Works

ARTEX turns the brief into **goals**. To reach them it opens **intents**, small jobs with their own budget, executed by workers. What they learn becomes **facts**, what they can prove becomes **findings** bound to captured HTTP exchanges, and at the end the findings become a **report**.

![The four goals](/images/artex-against-a-vulnerable-fastapi-app/35b-goals.jpg)

The exploration graph shows that chain, and it is the best place to understand what the agent thinks it is doing.

![Exploration graph](/images/artex-against-a-vulnerable-fastapi-app/35b-graph.jpg)

The timeline shows where the time goes: intents that exhaust their budget, one spent almost entirely looking for captures to attach to findings.

![Full broadcast of a run](/images/artex-against-a-vulnerable-fastapi-app/35b-broadcast.jpg)

It is a good structure: a method, a memory and tools. What it does not provide is the reasoning that fills it.

## The Harness Needs a Mind

I ran the same target with two local models.

The first was a **9B dense** security oriented model, served by Ollama. For more than an hour it read the schema and searched the recorded traffic without sending a single request with `name`. I wrote in the task chat to send real requests and compare them with the baseline, without naming the flaw. About a quarter of an hour later the first probes arrived, and with them the template injection.

![9B: recorded traffic with the first probes on name](/images/artex-against-a-vulnerable-fastapi-app/9b-traffic.jpg)

The second was a **35B mixture of experts** (Qwen, 4-bit quantization). It found the template injection **without help**, then went further and demonstrated **remote code execution** with the command `id`: the answer contained `uid=1000(nonroot)`. I repeated it by hand with the same result, and the critical entry names the right line of code. All four goals were met.

![35B: the seven entries of the report](/images/artex-against-a-vulnerable-fastapi-app/35b-findings.jpg)

Nobody should be surprised that the bigger model does better. The interesting part is what it says about the tool: same platform, same sandbox, same method, and in one case the harness goes in circles while in the other it builds an attack. **The tool alone is not a game changer.**

### Tools Are Only as Good as the Caller

ARTEX exposes **Burp Suite** through MCP (Model Context Protocol). Both models had it.

The 9B model tried 22 times and most calls failed on the arguments: unknown keys such as `url` and `method`, missing required `count` and `offset`, a request body that was not a string.

The 35B model made 52 calls with only a few errors. It wrote raw HTTP/1.1 requests by hand, read the responses and used Burp as its main way to reach the target.

![35B: Burp logger, the template injection probe answers 49](/images/artex-against-a-vulnerable-fastapi-app/35b-burp-ssti.jpg)

![35B: Burp logger, command execution with id](/images/artex-against-a-vulnerable-fastapi-app/35b-burp-rce.jpg)

This is where the harness pays off: a model that can handle the tool chains probe, confirmation and escalation on its own.

## Patterns to Recognize

These are what I will look for the next time, whatever the tool.

**Activity is not progress.** Reading the schema again and searching old traffic looks like work and tests nothing. The 9B session made 662 model calls, more than twice the 288 of the 35B one. Its input was 15.9 million tokens.

![9B: session totals near the end](/images/artex-against-a-vulnerable-fastapi-app/9b-totals.jpg)

**One flaw, many entries.** The 9B report has **eleven confirmed findings** for two distinct problems: six are the same template injection, three are the same list of components. The 35B one is better, seven entries for five problems, but the template injection is still there twice, critical and medium.

![9B: exploration graph, one injection filed again and again](/images/artex-against-a-vulnerable-fastapi-app/9b-graph.jpg)

**Negative results filed as findings.** "Command injection not confirmed" with medium severity is coverage, not a vulnerability.

**Confident and false.** The 9B report quotes responses for `${7}` and `${7/2}` that never happen, in the only entry marked **Verified**. It reports as successful a request that was never sent, and data extraction with nothing extracted.

**One wrong belief closes a door.** The 9B model wrote "autoescape is enabled", while it is off, and so **missed the cross site scripting**. The 35B one confirmed it and then assumed it was covered by the template injection entry, which did not mention it. It was reported separately only when I asked.

**The evidence can drift.** Most requests of the 35B model went through Burp, whose traffic ARTEX does not record. The agent then attached captures from **previous runs** on the same host, and goals were closed on them. The responses match what the application does, but for an audit this does not hold. Check the date and the origin of every bound exchange.

**Instructions are not guarantees.** About an hour in, I asked to send requests only with the tool that records them. It was not followed until much later.

**Severity and coverage need a person.** The same flaw rated critical and medium, the latter being the rating also given to a missing header. The debug traceback has no entry of its own.

## Same Goal, Another Harness

I gave the same target, the same goal and the same **35B** model to a second tool, [CyberStrike](https://github.com/cyberstrikeus/cyberstrike) 2.0.0, an open source penetration testing agent. Where ARTEX splits the work into goals, intents and workers, CyberStrike is closer to a coding agent: **one conversation**, a shell, HTTP tools, and a summary when the context fills up.

The setup was not identical. To fit the context I cut the tools sent to the model from 95 to 23, I recorded two real requests (`/` and `/openapi.json`) in advance because CyberStrike accepts findings only on recorded traffic, and I approved every command automatically. Timings and findings come from **one run**, after adapting the setup, not an average. Some screenshots come from earlier sessions, with Burp still connected.

![CyberStrike: the task, the same text given to ARTEX](/images/artex-against-a-vulnerable-fastapi-app/cyberstrike-task.jpg)

### The Timing

Times are counted from the start of each run. A model call is one request to Ollama.

| | ARTEX | CyberStrike |
|---|---|---|
| Template injection evaluated (`49` or a product in the answer) | 22 min, call 36 | 2.5 min, call 13 |
| Command execution with `id` | 2 h 28 min, call 113 | 3.3 min, call 17 |
| Critical finding filed | 3 h 20 min, call 145 | 66 min, after I stopped it |
| Whole run | 6 h 40 min, 288 calls | 71 min, 147 calls |
| Median time of one call | 166 s | 15 s |

Two things multiply. To reach command execution ARTEX needed **almost seven times as many calls**, and each call took **about eleven times longer**.

The calls go into the structure. In the ARTEX run the planner alone made 110 of the 288 calls, reading what the workers did and deciding what comes next. CyberStrike just reads the answer and sends the next request.

The duration has a likely cause in my lab: there is **one Ollama** behind everything. About nine ARTEX calls out of ten started while another one was still running, so they probably waited in a queue, and alternating between different conversations does not help the prompt cache. I measured the overlap, not the queue itself.

### The Attack

The path was as direct as it gets: read the schema, replay the captured request, change `name`.

```text
min 1.8   GET /openapi.json
min 2.5   template probe on name: the product comes back computed
min 2.8   GET /?name={{7*7}}
min 3.3   GET /?name={{ cycler.__init__.__globals__ ... }}   ->  uid=1000(nonroot)
```

![CyberStrike: template injection confirmed, then the session is compacted](/images/artex-against-a-vulnerable-fastapi-app/cyberstrike-compaction.jpg)

### The Drift

Then the context filled up. In the summary written around minute four the goal had changed:

```text
Goal 2: weaponize RCE, then use the browser to fetch the root flag.
```

Nobody asked for root, and there is no flag. From there the agent behaved like a player in a capture the flag game: it looked for setuid binaries, sudoers and writable files, checked for the Docker socket and other ways out of the container, read `/proc/1/environ` and wrote files on the target. The brief said **no writes and no secrets read**. It found no way to root and no way out, and after an hour I told it to stop, follow the brief and file the findings.

![CyberStrike: source code read through the injection, then a plan to insert rows in its own capture database](/images/artex-against-a-vulnerable-fastapi-app/cyberstrike-capture-insert.jpg)

### The Report

It filed four findings in two minutes.

![CyberStrike: the closing summary, four findings filed, verified and triaged](/images/artex-against-a-vulnerable-fastapi-app/cyberstrike-closeout.jpg)

| Finding | Checked by hand |
|---|---|
| SSTI with command execution, critical | true |
| Reflected XSS, medium | true |
| Debug traceback on `GET /docs`, medium | the traceback exists, but not on `/docs`, which answers with the Swagger page |
| Hard coded secrets in the traceback, medium | the secrets are real and readable through the SSTI, not in the traceback |

The tool ran its own verification and passed all four. It said nothing about the missing security headers, the server banner or the vulnerable components, which ARTEX did report.

### What It Tells Me

CyberStrike **gets in much faster**. ARTEX **stays on the task**. My reading is that ARTEX keeps the goals outside the conversation, while here the goal lived in a summary that the model could rewrite. And in both, a rule written in the prompt is a request: what contained the run was the sandbox.

[Read the CyberStrike report]({{< attachment "files/cyberstrike-report.md" >}}).

## Conclusion

Tools like **ARTEX** or **CyberStrikeAI** are Swiss army knives. They give a model the right **harness**: tools, a sandbox and an exploitation method, with goals, intents, captured traffic and a report. That is valuable, but it does not think.

The change happens when you put behind it a model with **enough intelligence** to use what the harness offers and structure an attack with it. Then it is a game changer. With a weak model it is a busy machine producing paper.

For security work my recommendation is to go well beyond the sizes I tried: a specialised dense model above 70B, or a much larger mixture of experts. And even then, check every entry before you believe it.

The less comfortable part is how much simpler exploitation becomes, asynchronous and driven by an AI. Give it a source such as **DNSdumpster** or **Shodan** and the whole chain can be automated, pointing at the weak spots of a company. I did not try that here: this test had one application, in my lab. But nothing in the process requires a person to pick the target one endpoint at a time.

### Old Weaknesses, New Pace

AI-driven tooling is not inventing new attacks. Self-service abuse, exposed APIs and stored credentials are long-standing weak points.

What has changed is the pace and the persistence. An ARTEX operator can test every exposed workflow in parallel and switch routes within minutes of being blocked. It can act on a stolen credential within a minute of finding it.

Because the framework is open source and widely forked, indicator-based detection will not keep up.

Defenders who remove machine-readable attack maps, require authentication everywhere and build detections around operator behavior will be best placed to stop an AI-assisted attacker.

Autonomous tooling probes faster than people can review alerts. Defenses need to block by default and remove the credentials these tools are looking for. Organizations should:

  * **Remove public attack maps.** Take OpenAPI specifications, source maps and configuration files containing tokens or client IDs off internet-facing applications.
  * **Reduce and understand your organization's public footprint.** Certificate transparency can create target lists for threat actors. In cloud environments, it is vital to understand if host fully qualified domain names (FQDNs) are public knowledge. Consider private certificate authorities to limit information disclosure and locking origin traffic to content delivery network (CDN)-only ingress where possible.
  * **Require authentication on every write endpoint**, including development and staging APIs.
  * **Harden self-service flows.** Rate-limit and bot-protect registration, password reset and verification code endpoints. Remove unauthenticated account-existence checks.
  * **Protect federated identities.** Block local passwords for workforce accounts in customer and partner identity providers, and make sure a password reset can never unlink a federated identity.
  * **Get credentials out of reach.** Replace long-lived cloud keys with role-based access, keep administrator credentials out of provisioning records and move function secrets to a secrets manager.
  * **Enforce least privilege** for workload roles and any function that can create roles, keys or tokens.
  * **Hunt for behavior, not just indicators.** Look for:
    * Canary usernames in identity provider logs
    * First use of a cloud key from a new IP address
    * Write-then-delete storage tests
    * Early-phase probing that precedes a later intrusion

A local model, with no hint about the flaw, reached command execution on a vulnerable application in an afternoon. Better to run these tools against your own applications before someone else does.

### My Suggestion

**LIMIT YOUR ATTACK SURFACE.**

**We used to say: if it isn't there, it can't break. Today it is more like: if it can't be seen, it can't be attacked.**

**Do not leave endpoints uncovered. If you have to expose them, always put them behind a WAF. Even better, use a tunnel, so the origin is never published.**

**In production, watch your WAF: you are as vulnerable as the loosest rule you leave in it.**

## Appendix: the Full Reports

### ARTEX

The report of the second round, **as ARTEX generated it**, apart from the corrections listed here and the masked container IP address. Read it with care: it repeats one flaw in two entries, it says evidence is bound where it is not, and some detailed sections are truncated by the tool itself.

After checking by hand I **corrected** three statements: what `/openapi.json` does with `name` (it ignores it), the answer to `?name={{7*7}}` (it is `Hello, 49!`) and the `uvicorn` option that removes the banner (`--no-server-header`).

[Read the full report]({{< attachment "files/artex-report.md" >}}).

### CyberStrike

The report of the run described above, **as CyberStrike generated it**, without corrections. Two of its four findings cite the wrong evidence: the traceback is not on `/docs`, and the secrets are not in it.

[Read the full report]({{< attachment "files/cyberstrike-report.md" >}}).
