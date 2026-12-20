---
title: "Are We Ready for Agentic Development?"
date: 2026-12-20
draft: true
description: "Agentic development on a real app: every PR, pipeline run and deploy, the infrastructure around it, the numbers, and what is still missing."
tags:
  - ai
  - agentic
  - automation
  - ci
  - gitops
  - kubernetes
  - github actions
  - observability
  - devsecops
  - code review
  - homelab
---
### Table of Contents

  * The question
  * The example: an app that never stops changing
    * The whole flow
    * The agents
    * Three endings, no queue
  * Two real nights
    * A change written on the laptop
    * A dependency bump that went wrong first
  * How many runs does one change cost?
  * Release: we stopped reading the code
    * The ephemeral environment
    * Argo CD, and the gap I found while writing this
  * The app is half of it: the infrastructure
  * The numbers
  * What is missing: a nightly environment
    * Traffic, canary and mirror
    * Checking the proposal against what I run today
  * The part that is not technical
  * Conclusion
  * Reflections



Here we are. I have written about agents reviewing pull requests, about a loop that repairs its own failures, about documentation that an AI can operate from. Time to put it all on one table.

## The question

Are we ready for **agentic development**?

Not "can a model write a function". It can. The question is whether an application can be **maintained and evolved** by agents: kept up to date every night, accepting new features during the day, released to a running cluster, without a person reading the diff.

My short answer is yes, with conditions. The rest of this post is the evidence, including the parts that are not flattering.

Two ways of using AI are in play, and they are different jobs:

- **On the laptop**: I describe a change, Claude Code writes it on a branch and opens a pull request.
- **In the pipeline**: a set of agents reviews, repairs, certifies and merges every pull request, mine and the dependency bot's.

## The example: an app that never stops changing

The application is [`pytbak`](https://github.com/lorenzogirardi/flask-test-api), a FastAPI service I use as a test and debug backend. PostgreSQL, Redis, an in-memory fallback, an MCP endpoint, Prometheus metrics, a Helm chart. About 2,500 lines of application code and as many of tests: small, but with real dependencies that move every week.

It has two sources of change. Me, with new features. [Renovate](https://docs.renovatebot.com/), with a constant stream of version bumps.

### The whole flow

{{< mermaid >}}
flowchart TD
    L[Claude Code on the laptop] -->|pull request| PR[Pull request]
    R[Renovate] -->|pull request| PR
    PR --> CHK[PR Checks - tests, integration, image in kind]
    PR --> AGT[Agent Change - review and fix]
    CHK -->|red| FIX[Agent CI Failure - repair]
    FIX -->|new commit| CHK
    CHK -->|green| GATE[Agent Merge]
    AGT -->|certified at sha| GATE
    GATE -->|squash merge| MAIN[main]
    MAIN --> BUILD[Build, image push, scans, tag bump]
    BUILD --> KIND[k8s-check in kind]
    BUILD -->|new tag in git| ARGO[Argo CD auto sync]
    ARGO --> LIVE[pytbak on the k3s cluster]
    KIND -->|red| GUARD[Agent Main Guard - revert]
    GUARD --> MAIN
{{< /mermaid >}}

Step by step:

1. **A pull request is opened.** Its title and description are the specification. There is no issue tracker step and no ticket grooming: the text of the PR is the only statement of intent the agents get.
2. **`PR Checks` starts**, with no model involved. Four jobs: `checks` (dependency resolution, lint, unit tests, a smoke test on the running app), `integration` (the suite against real PostgreSQL and Redis), `image` (the container built from this PR, deployed into a throwaway [kind](https://kind.sigs.k8s.io/) cluster and tested), `workflows` (lint of the CI files). A fifth job, `awareness`, runs Checkov and TruffleHog: it informs and never blocks.
3. **`Agent Change` starts at the same time.** The agents read the code, do the work the change still needs, add tests and fix documents. Their commits go to the PR branch, so the checks run again.
4. **If the checks fail**, `Agent CI Failure` takes over with the real logs. It gives each failing test a verdict: is the code wrong, or the test?
5. **Certification.** The agents comment `Certified at <sha>`. A new push changes the sha and the certification is gone.
6. **`Agent Merge`** squash-merges only when the certification and the four required checks sit on the same commit.
7. **`Python application`** runs on `main`: build, multi-arch image push, Trivy, SBOM, Checkov, a commit that writes the new image tag into the Helm values, then `k8s-check` in another kind cluster.
8. **Argo CD** sees the new tag in git and rolls it out.
9. **If `main` goes red**, `Agent Main Guard` reverts to the last green state.

### The agents

All the pipeline roles live in one shared repository, [`ci-shared`](https://github.com/lorenzogirardi/ci-shared), and use a cheap model (`deepseek/deepseek-v4.1-flash` through OpenRouter).

| Role | Job | Can write? |
|---|---|---|
| Claude Code (laptop) | writes the feature, runs the tests, opens the PR | my branch |
| Architect (brief) | reads the code and writes what must change and what must be tested | no |
| Developer | does what the brief asks | yes, never the workflows |
| Second developer | accepts or sends back, three rounds at most | no |
| Failure adjudicator | decides `code_defect`, `test_defect`, `environment` or `preexisting` | no |
| QA | adds the missing tests, cannot weaken existing ones | tests only |
| SRE and Security | read what the tools reported, leave notes | no |
| Documentation reviewer | aligns the documents to the diff | docs only |
| Architect (close) | checks that the brief was done, sends it back once if not | no |
| Release notes writer | summarises the merged PR | a comment |

The rule that makes this work is boring: **the model proposes, the code decides**. A `test_defect` verdict counts only if the model can quote, word for word, the sentence of the PR that asks for the new behaviour. A change that deletes a test or adds `skip` is refused by plain Python, not by a prompt. The step that runs the agents has no write token.

I described the engine in detail in [Autopsy of an Agentic Loop](/posts/autopsy-of-an-agentic-loop/).

### Three endings, no queue

Every change ends in one of three ways, and none of them waits for me:

| End | When |
|---|---|
| **Merged** | certified and green on the same commit |
| **Abandoned** | checks could not be made to pass, label `agent-abandoned` with the reason |
| **Reverted** | merged, then `main` failed: back to the last green state |

A circuit breaker stops automatic merging after 3 reverts in 24 hours.

Two more workflows watch the watchers, again without a model. `Pipeline Health` looks for commits nobody built and pull requests nobody is working on. `Pipeline Canary` opens, every night, a pull request with a planted bug and a function without tests, then verifies that the agents fixed the right thing for the right reason. It is never merged.

## Two real nights

### A change written on the laptop

[PR #462](https://github.com/lorenzogirardi/flask-test-api/pull/462): failed logins on the debug endpoints were rate limited by the proxy address, so one person's wrong password locked out everybody. I described it, Claude Code wrote the fix and opened the PR.

| Time (UTC) | What happened |
|---|---|
| 11:39 | PR opened, checks and agents start |
| 11:39 to 11:43 | brief, review, security note, documentation: the agents push 2 commits |
| 11:45 | checks green on the new commit |
| 11:46 | merged |
| 11:50 | image built, deployed in kind, integration suite green |

Seven minutes from PR to `main`, $0.13 of model calls.

Not everything went well, and the agent's own report says so. QA wrote a test for the MCP endpoint that kept failing, and after two attempts it was **removed** and the change went on with the tests it had. That is written in the PR comment. It is also written in a place nobody is obliged to read.

### A dependency bump that went wrong first

At 03:41 on a Saturday, Renovate opened two pull requests. [PR #527](https://github.com/lorenzogirardi/flask-test-api/pull/527) (`mcp` 2.3.0 to 2.4.0) was green at the first pass and merged in under 4 minutes.

[PR #526](https://github.com/lorenzogirardi/flask-test-api/pull/526) (`ddtrace` 4.17.3 to 4.18.0) is the interesting one:

1. Checks red: a test pins the old version.
2. The architect says: the test constant must move with the pin.
3. The adjudicator says the test is right and the code is wrong, because nothing in the PR text could be quoted as intent.
4. The developer obeys and **puts the old version back**. Checks green. A version bump that bumps nothing.
5. The architect, closing, sees that its brief was not done and sends it back.
6. New pin restored, test constant updated, green.
7. Certified, merged at 03:52, running in the cluster at 03:56.

Fifteen minutes, one wrong turn, $0.09, and I was asleep.

Then the SRE role added a line that is worth more than the merge:

> the image contains no ddtrace package at all, so the bump being reviewed is not actually exercised in the running container

The file belongs to the old Flask version of the app and does not reach the image. The pipeline was green, correct and irrelevant.

## How many runs does one change cost?

For the clean one, #527:

| Phase | Runs |
|---|---|
| before the merge | PR Checks, Agent Change, Agent CI Failure (skipped), Pipeline Health, Agent Merge |
| after the merge | Python application, Changelog, AI Release Notes, Agent Change, Agent Merge, Pipeline Health, Agent Main Guard (skipped), dependency graph |

**13 runs.** For #526, with one repair round, **18**. Only a few of them call a model: the rest are guards that look, decide they have nothing to do, and stop.

Across the repository, GitHub counts **6,376 workflow runs**. Since the 1st of November:

| Workflow | Runs (1 Nov to 20 Dec) |
|---|---|
| Agent Merge | 479 |
| Pipeline Health | 476 |
| Agent Change | 319 |
| Agent CI Failure (mostly skipped) | 221 |
| PR Checks | 213 |
| Agent Main Guard (mostly skipped) | 108 |
| Python application | 108 |
| Changelog | 106 |
| AI Release Notes | 106 |
| Dependency graph | 60 |
| Pipeline Canary | 52 |
| **Total** | **2,248** |

That is about 20 runs for every merged pull request. If you think of CI as "one build per commit", this is a different animal: it is a small system that runs continuously, and it needs its own monitoring.

## Release: we stopped reading the code

This is the uncomfortable sentence. In this flow **nobody reads the code**. What replaces the reading is a set of coarse estimators:

- it installs, lints and passes the tests
- it becomes an image
- the image starts with real backends and passes the integration suite
- it is certified on exactly that commit
- once deployed, it is healthy and the metrics say so

None of them proves the code is good. Together they answer the question I care about for this app: **does it work?**

### The ephemeral environment

This is the piece I would not do without. A unit test cannot see that a new FastAPI version makes every request return 500 because of a middleware. It happened here, and it happened on `main`, because at the time nothing was built before the merge.

Now every PR builds the real image, creates a kind cluster, deploys the app with PostgreSQL and Redis, runs the integration suite against it and collects pod status and logs as evidence for the agents. Then the cluster disappears with the runner. No shared state, no "it was broken before me".

### Argo CD, and the gap I found while writing this

The release is GitOps. The pipeline commits the new tag into `helm/pytbak/values.yaml`, Argo CD polls the repository every three minutes and syncs, with self-heal on and prune off. **A merge in the app repository is production.**

{{< mermaid >}}
sequenceDiagram
    participant CI as Python application
    participant G as git main
    participant A as Argo CD
    participant K as k3s cluster
    CI->>G: commit new image tag, 03:56:11
    CI->>CI: k8s-check starts, 03:56:18
    A->>G: poll
    A->>K: sync new tag, 03:56:22
    CI->>CI: k8s-check ends, 03:58:01
{{< /mermaid >}}

Look at the times. Argo CD deployed the new version **99 seconds before** the post-merge cluster test finished. The tag is committed by a job that runs before `k8s-check`, so that test is not a gate: it is a late alarm.

The real gate is the `image` job of the pull request, which tested the same change before the merge. That is good enough for a debug backend. It is not what the diagram in my head said, and I only saw it by putting the Argo CD history next to the job timestamps.

A second gap, same family: both kind clusters use a plain manifest written for the tests, **not the Helm chart** that Argo CD deploys. The chart gets static checks and text tests, but it is never installed before it reaches the cluster.

Both are fixable (move the tag bump after `k8s-check`, install the chart in kind). Both were invisible while everything was green.

## The app is half of it: the infrastructure

An app that deploys itself is not useful if the cluster around it is a mystery. And that is the usual state: the knowledge is in somebody's head and in a shell history.

My infrastructure lives in a private repository: five sites, k3s clusters, a VPN overlay, monitoring, backups. It is operated by me with Claude Code, and read by an in-cluster troubleshooting agent. The method is very specific, because "write docs" is not a method.

**Two axes.** Infrastructure is looked up by thing ("what runs on this host?") and used by intent ("how do I replace this certificate?"). So the directory follows the thing, and each file declares its kind, borrowed from [Diátaxis](https://diataxis.fr/):

| Kind | Answers | Rule |
|---|---|---|
| reference | what is it, exactly | facts only: addresses, ports, versions, commands |
| explanation | why is it like this | reasoning, traffic flows, decision records |
| how-to | how do I do it | steps, verify, rollback, no dates |
| project | what changed, when, with which result | has a start and an end |

The tutorial quadrant is missing on purpose: there are no students here, only operators.

**Rules that keep it true:**

- one fact lives in one place, everything else links to it
- documentation changes **in the same commit** as the infrastructure
- a generated `MAP.md` indexes every file with a summary and line numbers, so an agent opens only what it needs, and CI fails if it is stale
- every decision gets a short ADR (ten so far), and says "not recorded" when the reason is unknown
- open work is a JSON file in the repo, synced two ways with an Asana board, so people and agents edit the same backlog

**How a change travels.** Upgrades, migrations and new components follow one shape: decision record, project file with phases, verify and rollback for each phase, then the facts move into the reference and the reusable steps into a runbook.

Argo CD itself is the example. In one day it got a decision record with the rejected alternatives, a project with the facts checked on the live cluster, a reference page, an onboarding runbook for the next app, a dashboard, four alerts and a read-only account for the troubleshooting agent. Six months from now neither me nor an agent has to guess why it is configured that way.

One boundary is written down too: Argo CD manages **the application only**. Networking, certificates, identity and Argo CD itself are not in auto-sync, because a bad sync there removes the tool you need to fix it. Agents merge code without me. They do not change my network without me.

The longer story of this method is in [Active Documentation](/posts/active-documentation-multi-site-homelab-ai-reads-docs-not-code/), and the base images that keep being rebuilt under the app are in [Patch Once, Rebuild Everywhere](/posts/patch-once-rebuild-everywhere-a-distroless-base-image-pipeline/).

## The numbers

Since the 1st of November, on this repository:

| Indicator | Value |
|---|---|
| Pull requests opened | 152 |
| of which canary, closed by design | 44 |
| Merged | 106 (96 Renovate, 10 mine) |
| Median time from PR to merge | 3.5 minutes |
| 90th percentile | 6.3 minutes |
| Automatic reverts | 0 (one red cluster test on 19 November, re-run once by the guard and green) |
| Model cost per PR, sampled | $0.04 to $0.13 |
| Nightly canary | red 1 to 8 November, one red on the 22nd, green on the other recorded nights |

Read it honestly. **Most of the autonomous volume is maintenance.** Ten feature or pipeline changes of mine against 96 version bumps. That is still the point: maintenance is the work that never gets done, and now it gets done the same night.

And "0 reverts" means `main` never went red in a way the guard reacts to. It does not mean there are no defects. It means no check saw one.

## What is missing: a nightly environment

For a test backend, merge-is-production is fine. For a system where a bad release costs money, it is not. Unit tests and an ephemeral cluster tell you the change does not explode. They do not tell you the **product** still behaves, with real neighbours upstream and downstream.

What I think is needed is a **nightly** environment: a place where AI-built versions are deployed continuously, next to stable services, and judged on metrics. I worked through the options on paper for a multi-stage system (stages A to F, each calling the next). The shape that survives:

- **Overlay, not a copy.** Nightly hosts only the stages that changed. A request walks the stable, production-like environment and is routed to a new version only where one exists.
- **A stable baseline around it.** If upstream and downstream move too, a red result tells you nothing.
- **The builder never grades its own work.** Contract tests at the seams, mixed-path end to end, replay and diff, cost and security checks, run by an identity that cannot edit the code.
- **No silent fallback.** If the new stage is down, the test fails. It does not quietly pass against the old one.
- **Autonomy is a ladder.** Report only, then automatic PR, then automatic merge to qa, one stage at a time, earned by a record of clean nights. Production stays a human decision.

{{< mermaid >}}
flowchart LR
    T[Sampled and sanitised traffic] --> RP[Replayer]
    RP --> BASE[Stable stage]
    RP --> NEW[AI built stage]
    BASE --> DIFF[Paired diff and metrics]
    NEW --> DIFF
    DIFF -->|green| PROM[Promotion PR]
    DIFF -->|red| REJ[Fix or reject]
{{< /mermaid >}}

### Traffic, canary and mirror

Without objective indicators the speed cannot be sustained. You either read everything again, and you are back to human speed, or you ship blind. Indicators need traffic.

- **Canary with a risk budget.** Where volume and reversibility allow it: a sticky cohort, automatic rollback on error rate, latency and one business metric. No payments, no destructive migrations.
- **Mirror production, sampled.** Copy a slice of real read requests, strip identifiers before they leave production, throw away the answers for the user, compare them offline.
- **Generate traffic when there is none.** 1% of almost nothing is nothing. Replay a recorded set, amplified, and compare **the same request** on old and new. Paired comparison needs far fewer samples than two separate groups.

Watch cost per task and tool calls too. With agent-built systems a regression often shows up there first.

### Checking the proposal against what I run today

| Requirement for nightly | `pytbak` today |
|---|---|
| Ephemeral environment per change | yes, in kind |
| Same deployment artifact as production | image yes, Helm chart no |
| Gate before deploy | on the PR yes, after merge no |
| Verifier independent from the builder | partly: separate roles and hard rules, same model and same blind spots |
| Protected tests | they cannot be weakened or deleted by an agent |
| Stable upstream and downstream | not needed here, needed for a real platform |
| Traffic for comparison | missing |
| Automatic rollback on metrics | missing, only on a red pipeline |

So this does not prove the nightly design. It shows that the lower half works and names exactly what the upper half has to add.

## The part that is not technical

The pipeline was the easier part. The harder part is what happens in your head.

**You stop being the reviewer.** Your work moves to writing intent that cannot be misread, and to building checks that notice when the result is wrong. In this flow a vague PR description is a bug: the agents will "fix" code that was right.

**The audit trail can lie to you.** GitHub says I merged PR #526. I did not: the agents push with my token. The release notes of that PR then concluded, confidently, that the merge "was performed manually". Two plausible statements, both false. Trust facts produced by checks, treat prose produced by models as prose.

**Green is not the goal.** A bump that reverts itself, and a bump that never reaches the image, were both on their way to a green check.

**Decide the success indicators before you start**, or "it feels faster" will be the only one. I would start with:

| KPI | What it tells you |
|---|---|
| Lead time, request to running | the speed you actually gained |
| Change failure rate and reverts | what the speed costs |
| Time to restore | whether autonomy is safe to widen |
| Abandoned changes | where the agents cannot work |
| Cost per merged change | whether it scales |
| Canary pass rate | whether the pipeline itself still works |
| Changes exercised by at least one check | how much of the green is real |

The last one is the one I do not measure yet, and the one `ddtrace` taught me to want.

One more: a developer who is 50% faster does not make a team 50% faster if the change then waits three days for a meeting. I wrote about that in [AI Makes Developers Faster. Does It Make the Team Faster?](/posts/ai-makes-developers-faster-does-it-make-the-team-faster/)

## Conclusion

Are we ready? **It can be done, now.** An application is being kept up to date and receiving features through agents, from a laptop and from a pipeline, with cents of model cost and minutes of lead time. It will get easier: better models, better tooling, less plumbing to write yourself.

But the model is not what makes it possible. These do:

- an ephemeral environment that runs the real artifact before the merge
- deterministic gates, and an automatic way back
- infrastructure written down so that a person and an agent can both change it
- objective indicators, from a stable environment with real or realistic traffic

The first three I have, with holes. The fourth is the next job.

## Reflections

**What is still missing?**

- The post-merge cluster test must come before the tag bump.
- The Helm chart must be installed in the ephemeral cluster. Even the two test environments disagree today: one runs PostgreSQL 19, the other PostgreSQL 18.
- Notes from SRE and security oblige nobody. The best finding of that night is a comment in a closed PR.
- One model for every role. A second developer with the same model shares the same blind spots. I looked at this from another angle in [MAGI](/posts/magi-a-risk-reduction-system-inside-an-agentic-loop/).
- This is one small app, in a homelab, with one owner. No team, no compliance, no customers. Everything here says it **can** work, nothing here says what it costs to make an organisation accept it.

If I had to give one piece of advice: do not start from the agent. Start from the question "how would I know that this release is broken, without reading it?". When you can answer that, you are ready.

For the earlier chapters: [Git on AI Steroids](/posts/github-agentic-workflows-git-on-ai-steroids/) on the first workflows, and [AI Agentic Development Changes Who Builds Software](/posts/ai-agentic-development-changes-who-builds-software-and-thats-an-infrastructure-problem/) on the platform question.
