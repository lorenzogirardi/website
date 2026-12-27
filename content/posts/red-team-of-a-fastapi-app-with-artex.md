---
title: "Red Team of a FastAPI App with ARTEX"
date: 2026-12-25
draft: true
description: "Old weak points, new pace: an autonomous AI pentest platform and a small local model against a FastAPI application."
tags:
  - security
  - ai
  - homelab
  - fastapi
  - owasp
  - red team
featuredImage: /images/red-team-of-a-fastapi-app-with-artex/featured.jpg
---
### Table of Contents

  * Introduction
  * The Brief
  * Reconnaissance
  * Findings
  * What to Take Home
  * Appendix: the Report, Cleaned



Here we are: an application with an OpenAPI schema, and an AI that reads it and goes looking for the doors left open.

## Introduction

**ARTEX** is a self-hosted platform where an LLM plans a penetration test and workers run real tools in a sandbox. The target is a **FastAPI** application of mine, running in my lab, and the model is a small security oriented one served by Ollama.

The question is not whether an agent can invent a new attack. In this test it did not. It read the public map of the API, tried every door it listed and kept going without anyone pushing it: **old weak points, new persistence**. Read the findings with that in mind.

## The Brief

The task description is the whole contract. It names one host, points to `/api/openapi.json` as the source of truth, and lists six goals: map the operations, check access control, server side requests, injection, data exposure and business logic.

The rules matter as much as the goals:

- only findings bound to captured traffic
- every injection or reflection claim compared with a **baseline**
- no denial of service
- never touch objects the test did not create

![ARTEX task description and goal](/images/red-team-of-a-fastapi-app-with-artex/task-description.png)

The task as I wrote it: target, goals and rules.

![Goals and operation constraints](/images/red-team-of-a-fastapi-app-with-artex/goals-and-constraints.png)

ARTEX turns the text into six goals and four constraints. This capture is from the middle of the run.

## Reconnaissance

Before the first intent, ARTEX takes a **fingerprint** of the target: the root answers `200` with HTML, the server header says `uvicorn` and the page title identifies the application dashboard. It also warns that the page references another host, which stays out of the test.

### Reading the Schema

The first intent read `/api/openapi.json` and mapped the API, noting which operations ask for HTTP Basic authentication. The method is the right one, the numbers were not: ARTEX reported 26 operations with authentication on two of them. Counting them by hand gives **30 operations, 14 of them protected**, including the debug endpoints that make outbound requests.

A schema is easy to count, so count it: the plan of the whole test is built on that map.

![Asset graph of the target](/images/red-team-of-a-fastapi-app-with-artex/asset-graph.png)

The asset graph: one host and the services found on it.

![Whole exploration graph](/images/red-team-of-a-fastapi-app-with-artex/exploration-graph-full.png)

The whole exploration graph. The long column is the list of facts.

![Detail of the exploration graph](/images/red-team-of-a-fastapi-app-with-artex/exploration-graph-detail.png)

A closer look: intents yield facts, findings prove goals. Note the fact that denies the CORS header.

![Recorded HTTP traffic](/images/red-team-of-a-fastapi-app-with-artex/traffic.png)

Every request goes through the recording proxy: this is the evidence to check findings against.

The schema is the first old weak point: a machine readable map of every operation, served to anyone. For a person it is documentation, for an agent it is the test plan.

## Findings

### Management Endpoints Without Authentication

**Severity:** medium. **Category:** OWASP API8:2023, Security Misconfiguration.

This is the first finding ARTEX registered. Five management endpoints answer without any credential:

```bash
curl -i http://app.lab.internal/api/mgmt/env
# same for health, ready, info and mappings
```

They expose the state of the backing services, the application version, the route map and some environment variables. In the manual check I found nothing that looks like a secret: the value of this information is that it tells an attacker what to try next.

ARTEX left the finding as **unverified**. I repeated the five requests by hand and all answer `200`, while the thread dump and the debug endpoints correctly answer `401`.

**Remediation:** require authentication on the whole `/api/mgmt` prefix, leaving open only the probe the orchestrator needs, and restrict it to the internal network.

### A Negative Result Worth Keeping

I asked ARTEX to test `CVE-2026-155940`, a Starlette routing issue where a trailing `%0A` can slip past exact path rules in a proxy. Every path with `%0A` answered `404`, both open and protected ones: **no bypass**. Recording what did not work is part of the job, and here the check is two requests per endpoint.

### Triage the Findings

After a few more intents the list had four findings. Only one is a distinct vulnerability, and reading them one by one is a good exercise in triage.

| Finding | Severity by ARTEX | After manual check |
|---|---|---|
| Management endpoints without authentication | medium | confirmed |
| Environment variables exposed | medium | part of the first one, low: `PATH`, host name and environment flags, no secrets |
| Schema mapping | medium | not a vulnerability, and it counts 26 operations instead of 30 |
| `CVE-2026-155940` tested, not exploitable | low | a negative result, not a finding |

A report with four lines looks richer than a report with one. Before you hand it over, merge duplicates, move reconnaissance to the methodology and list negative results as coverage.

![Findings page](/images/red-team-of-a-fastapi-app-with-artex/findings.png)

The findings page halfway through the run, with eight entries. They were ten at the end.

### Read the Evidence, Not Only the Title

Later the same vulnerability was filed a second time, with a correct title and **invented evidence**:

| Endpoint | Evidence in the finding | Real response |
|---|---|---|
| `/api/mgmt/health` | `"status":"healthy","uptime":12345` | `"status":"UP"` with Redis and PostgreSQL checks |
| `/api/mgmt/ready` | `"ready":true` | `"status":"READY","version":"2.0.0"` |
| `/api/mgmt/info` | `"version":"0.1.0"` | `"version":"2.0.0"` |

The conclusion is true and the proof is not. A client who checks one response would stop trusting the whole report. Repeat every request of a finding and paste what you actually received.

Another entry reported that the thread dump **requires** authentication. That is a control doing its job: it belongs in the coverage section, not among the findings.

### What Was Not Tested

The server side request forgery pass tried a `url` parameter on the open endpoints and found it ignored. That result is correct and says very little: the operations that really make outbound requests live under `/api/debug`, they ask for authentication, and the task was given **no credentials**.

So the honest sentence for the report is not "no SSRF", it is "SSRF not tested behind authentication". To cover it, add test credentials to the task and run that goal again.

The same pass also showed that `/api/status` answers without authentication with the application version and the state of the database connections. It is the same class of exposure as the management endpoints.

![Coverage, token usage and scope](/images/red-team-of-a-fastapi-app-with-artex/coverage-and-scope.png)

Coverage, token usage and approved scope during the run. ARTEX itself warns that the scan is incomplete.

### A Wrong Negative on CORS

One fact stated that cross origin access was restricted, because the responses carried no `Access-Control-Allow-*` header. The request had no `Origin` header, so the server had nothing to answer. With it, the result is the opposite:

```bash
curl -i -H 'Origin: http://evil.example' http://app.lab.internal/api/status
# Access-Control-Allow-Origin: *
```

Any web page can read the open endpoints from a visitor's browser. A later intent corrected it on its own and reported the `*` header, but the wrong fact stayed in the list next to the right one: the platform does not remove what a newer observation contradicts, so you have to. Later again a third fact denied the header on `/api/status`: same endpoint, same application, opposite answer. The header is there. It is the same lesson as the SQL injection case: a negative result depends on the request that produced it.

### Data Readable Without Authentication

The manual check of the injection pass also showed that `GET /api/contexts` returns the stored records to anyone, with no credentials. The injection payload on the `name` parameter gave a response identical to the baseline, so no injection was observed there. The protected debug operations answer `401`, so for them injection was not tested at all, whatever the summary of the intent suggests.

### Credentials and Rate Limits

On the protected debug operations the workers sent requests with guessed Basic credentials, in about twenty commands. I saw no successful login. Expect this from any agent: a default password on a debug endpoint would not survive long.

ARTEX also noted that `/api/debug/curl` answers `401` or `429`, which would mean a rate limit on failed logins. Twelve consecutive requests by hand all returned `401`, so I could not reproduce it, and I would not report a rate limit as a control without a proper measurement.

### CORS With Proof

Hours into the run ARTEX registered the CORS issue as a finding of its own, this time **bound to a captured exchange**, and it is the best finding of the whole test.

**Severity:** medium. **Category:** OWASP API8:2023, Security Misconfiguration.

```bash
curl -i -H 'Origin: http://evil.example' http://app.lab.internal/api/mgmt/env
# 200, Access-Control-Allow-Origin: *, environment variables in the body
```

I reproduced it by hand. A page open in a browser inside the network can read the environment of the application. **Remediation:** an explicit list of allowed origins, and authentication on the endpoint.

### Where the Goals Stand

Two of the six goals are marked as met: broken access control, and data exposure with misconfiguration. Those are the two where the findings above come from. On injection, the `id` parameter of `/api/contexts` received an SQL payload and returned exactly the same response as the baseline, which I confirmed by comparing the two bodies. That is a clean negative for one parameter, not for the application.

When the queue ran out the picture was the same: twenty intents completed, three exhausted, two goals out of six met and ten findings, none of them new in the second half of the run. The other four goals stayed open. The last hours mostly produced the same negative results again, on server side requests in particular, written down as new facts.

Some of those facts list `/api/debug/*` among the tested paths. Without credentials every request there stops at `401`, so the protected operations were never exercised. Read a coverage claim the same way you read a finding.

## What to Take Home

The test found one real family of problems: management endpoints, status and stored data readable without authentication, made worse by a CORS policy that lets any web page read them. None of it is sophisticated, and all of it takes a few lines to fix. An agent with a small local model gets there on its own, so assume someone else's will too.

What it did not do matters just as much. SSRF and injection behind authentication were not tested, and the schema was never fully mapped. The report needs a person who repeats every request, merges duplicates and writes down what was not covered.

If I ran it again I would give the task **test credentials** from the start, keep the goals narrow and stop the run once new facts only repeat old ones.

### The Model Is the Ceiling

My conclusion is that the quality of the result depends on the model much more than on ARTEX. The platform plans, runs tools and records evidence; what gets understood from that evidence is up to the LLM. I used a 9B security model, and the invented response bodies, the contradicting facts and the wrong operation count look like its limits.

For cyber work I would start from a dense specialised model above 70B, or a much larger mixture of experts. I have not tested that here, so read it as a direction to verify, not as a measurement. Some problems would likely remain whatever the model: in this run the platform kept duplicate findings and did not remove facts that newer observations contradicted.

### Old Weak Points, New Pace

Everything confirmed here is a weakness we have known for years: an API description anyone can read, management endpoints without authentication, a CORS policy open to every origin, stored data returned to whoever asks. The agent added nothing to the list. It added persistence: more than 1,100 model calls and 1,200 actions, with guessed credentials on the protected operations along the way.

In my lab the pace was slow, limited by a small model on local hardware. With a stronger model and more workers in parallel I expect the same checks to take far less time, on every exposed application at once. So the useful defense is to block by default and remove what the agent looks for:

- do not serve the OpenAPI schema and the docs on internet facing applications;
- require authentication everywhere, development and staging included, and keep debug endpoints out of production;
- never return the environment, and allow only known origins;
- rate limit failed logins and keep long lived credentials out of reach;
- watch behaviour, such as one client walking every route or trying `%0A` and default passwords, more than single indicators.

---

## Appendix: the Report, Cleaned

ARTEX produced ten entries. Below is what remains after removing duplicates and checking by hand. The code is mine, not the one in the generated report.

### 1. Management Endpoints Without Authentication (medium)

`health`, `ready`, `info`, `env` and `mappings` under `/api/mgmt` answer anyone. They give away the state of Redis and PostgreSQL, the version, the `development` environment, a few environment variables (no secrets among them) and the route map.

### 2. CORS Open to Any Origin (medium)

With an `Origin` header the server answers `Access-Control-Allow-Origin: *`, so any web page can read those responses from a visitor's browser.

### Reproduce

```bash
for p in health ready info env mappings; do
  curl -i http://app.lab.internal/api/mgmt/$p          # 200, no credentials
done
curl -i -H 'Origin: http://evil.example' \
  http://app.lab.internal/api/mgmt/env                 # Access-Control-Allow-Origin: *
```

### Remediation

```python
import os
from secrets import compare_digest
from fastapi import APIRouter, Depends, HTTPException
from fastapi.security import HTTPBasic, HTTPBasicCredentials

security = HTTPBasic()

def require_admin(c: HTTPBasicCredentials = Depends(security)):
    user_ok = compare_digest(c.username.encode(), os.environ["ADMIN_USER"].encode())
    pass_ok = compare_digest(c.password.encode(), os.environ["ADMIN_PASSWORD"].encode())
    if not (user_ok and pass_ok):
        raise HTTPException(401, headers={"WWW-Authenticate": "Basic"})

mgmt = APIRouter(prefix="/api/mgmt", dependencies=[Depends(require_admin)])

@mgmt.get("/env")
def env():
    return {"APP_ENV": os.getenv("APP_ENV")}   # an allow list, never os.environ
```

Keep open only the probes the orchestrator needs, and set `CORSMiddleware` with an explicit list of origins.

### Coverage, Not Findings

- `/api/mgmt/threaddump` asks for authentication (`401`): the control works.
- `CVE-2026-155940`: a trailing `%0A` gives `404`, no bypass.
- The schema has 30 operations, 14 with authentication.
- SSRF and injection behind authentication were **not tested**.
