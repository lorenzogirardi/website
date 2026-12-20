---
title: "Are We Ready for Agentic Development?"
date: 2026-12-20
draft: true
description: "A vision for agentic development: agents that maintain and evolve an app, infrastructure they can read, and metrics that decide. What works today."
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
featuredImage: /images/are-we-ready-for-agentic-development/featured.jpg
images:
  - /images/are-we-ready-for-agentic-development/featured.jpg
---
### Table of Contents

  * The vision
    * Everything I built so far, put together
  * Today: an app that never stops changing
    * The flow
    * The agents
  * Examples from the work already done
  * What the history says
  * Release: we stopped reading the code
  * The app is half of it: the infrastructure
    * The whole picture
    * The method: documentation the agent can operate on
    * Working from the laptop
    * Asana: the backlog that both can edit
  * The next environment: nightly
    * Step 1: nightly AI environment on a stable base
    * Step 2: mirror production into nightly
    * Step 3: canary in production
    * Gates, and six ways a run can lie
  * Quality metrics
    * The five layers
    * A scorecard that decides
    * Low volume, real confidence
    * Promotion is earned
  * Later: closing the loop
  * The part that is not technical
  * Conclusion
  * Reflections



Here we are. I have written about agents reviewing pull requests, about a loop that repairs its own failures, about documentation that an AI can operate from. Time to put it all on one table.

## The vision

Are we ready for **agentic development**?

The question is not "can a model write a function". It can. The question is whether an application can live like this:

- it is **always up to date**, without anybody planning an upgrade sprint
- it **accepts new features** as fast as you can describe them
- it is **released** without a person reading the diff
- the **platform under it** changes with the same method
- **numbers**, not opinions, decide whether a release was good

In this picture people stop being the step in the middle. They write the intent at the start, design the checks, and judge the results.

### Everything I built so far, put together

I did not start from zero. Over the last months I wrote about one piece at a time: an agent here, a pipeline there, a cost report. This post puts them on the same table, because only together do they answer the question.

{{< mermaid >}}
flowchart LR
    W[Why it matters] --> V[The vision]
    B[Agents that build and review] --> V
    O[Agents that run IT] --> V
    C[What it costs] --> V
    V --> Q[Are we ready?]
{{< /mermaid >}}

| Theme | Post | What it brings |
|---|---|---|
| **Why it matters** | [AI Agentic Development Changes Who Builds Software](/posts/ai-agentic-development-changes-who-builds-software-and-thats-an-infrastructure-problem/) | more builders, and an infrastructure problem |
|  | [AI Makes Developers Faster. Does It Make the Team Faster?](/posts/ai-makes-developers-faster-does-it-make-the-team-faster/) | the process has to change, not only the tools |
|  | [The Safe Zone](/posts/the-safe-zone-where-ai-actually-belongs-in-business-processes/) | where AI belongs in a business process |
| **Agents that build and review** | [Autopsy of an Agentic Loop](/posts/autopsy-of-an-agentic-loop/) | a team of agents, measured call by call |
|  | [MAGI](/posts/magi-a-risk-reduction-system-inside-an-agentic-loop/) | several agents deciding, to reduce risk |
|  | [Git on AI Steroids](/posts/github-agentic-workflows-git-on-ai-steroids/) | review, CI triage and security workflows |
|  | [Your CI Pipeline Speaks Too Many Languages](/posts/your-ci-pipeline-speaks-too-many-languages-heres-the-translator/) | AI that explains tool output and never blocks |
|  | [From Contract to Promise](/posts/from-contract-to-promise/) | platform rules turned into skills |
| **Agents that run IT** | [Active Documentation](/posts/active-documentation-multi-site-homelab-ai-reads-docs-not-code/) | a multi-site homelab operated from its docs |
|  | [Patch Once, Rebuild Everywhere](/posts/patch-once-rebuild-everywhere-a-distroless-base-image-pipeline/) | base images that patch themselves |
|  | [Who Is Your AI Agent Acting For?](/posts/who-is-your-ai-agent-acting-for-rfc-8693-on-behalf-of-delegation/) | identity and delegation for agents |
| **What it costs** | [What AI Actually Costs](/posts/what-ai-actually-costs-27-sessions-of-real-data/) | 27 sessions of billing data |
|  | [Claude Code Talking Like a Caveman](/posts/i-made-claude-code-talk-like-a-caveman-for-61-days-then-did-the-math/) | saving tokens, measured |

### What can be in it

{{< mermaid >}}
flowchart LR
    I[Intent - a person describes a change] --> B[Build - agents write and review]
    D[Dependencies - bots propose updates] --> B
    B --> P[Prove - ephemeral environment]
    P --> R[Release - GitOps]
    R --> O[Observe - metrics and alerts]
    O -->|evidence| I
    O -->|evidence| B
    K[Knowledge - docs as code] --> B
    K --> O
{{< /mermaid >}}

| Building block | What it gives | Where I am |
|---|---|---|
| AI on the laptop | features as pull requests | today |
| Agent pipeline | review, repair, certify, merge | today |
| Ephemeral environment | proof that the change runs | today |
| GitOps release | the merge is the deploy | today |
| Infrastructure as readable knowledge | changes that do not depend on memory | today |
| AI investigator on the cluster | "why is this broken" in plain words | today |
| Nightly environment | proof that the **product** still works | next |
| Canary and mirrored traffic | objective verdict on real behaviour | next |
| Production signals that open changes | the loop closes by itself | later |

My short answer: we are ready for the first half, and we know what the second half looks like.

{{< mermaid >}}
flowchart LR
    subgraph NOW[Today]
        A1[AI on the laptop] --> A2[Agent pipeline] --> A3[Ephemeral env] --> A4[GitOps release]
    end
    subgraph NEXT[Next]
        B1[Nightly env] --> B2[Real or realistic traffic] --> B3[Quality scorecard]
    end
    subgraph LATER[Later]
        C1[Production signals open changes]
    end
    NOW --> NEXT --> LATER
{{< /mermaid >}}

## Today: an app that never stops changing

The application is [`pytbak`](https://github.com/lorenzogirardi/flask-test-api), a FastAPI service I use as a test and debug backend: PostgreSQL, Redis, an MCP endpoint, Prometheus metrics, a Helm chart. Small, but with real dependencies that move every week.

It has two sources of change. Me, with new features, using **Claude Code on the laptop**. And [Renovate](https://docs.renovatebot.com/), with a constant stream of version bumps. Both arrive the same way: as a pull request.

### The flow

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

1. **A pull request is opened.** Its title and description are the specification.
2. **`PR Checks`** runs with no model: lint and unit tests, integration against real PostgreSQL and Redis, the image of this PR deployed in a throwaway [kind](https://kind.sigs.k8s.io/) cluster, lint of the CI files. Security tools inform, they do not block.
3. **`Agent Change`** runs in parallel: the agents read the code, finish the work, add tests, align documents, and push to the PR branch.
4. **If the checks fail**, `Agent CI Failure` reads the real logs and decides whether the code or the test is wrong.
5. **Certification**: the agents sign the exact commit. A new push cancels it.
6. **`Agent Merge`** merges only when certification and checks sit on the same commit.
7. **`Python application`** builds and publishes the image, writes the new tag into the Helm values and tests the published image again.
8. **Argo CD** rolls out the new tag.
9. **If `main` goes red**, `Agent Main Guard` goes back to the last green state.

Every change ends **merged**, **abandoned** (with the reason) or **reverted**. There is no fourth state called "waiting for someone".

{{< mermaid >}}
stateDiagram-v2
    [*] --> Open
    Open --> Certified
    Open --> Abandoned
    Certified --> Merged
    Certified --> Open : new push
    Merged --> Reverted : main goes red
    Merged --> [*]
    Abandoned --> [*]
    Reverted --> [*]
{{< /mermaid >}}


Two workflows watch the watchers, without a model: `Pipeline Health` looks for work nobody picked up, `Pipeline Canary` plants a known bug every night and checks that the agents fix it for the right reason.

### The agents

The pipeline roles live in one shared repository, [`ci-shared`](https://github.com/lorenzogirardi/ci-shared), so any project can reuse them. They run on a cheap model (`deepseek/deepseek-v4.1-flash` through OpenRouter).

| Role | Job |
|---|---|
| Claude Code (laptop) | writes the feature, runs the tests, opens the PR |
| Architect | writes the brief: what must change, what must be tested. Checks it at the end |
| Developer | does what the brief asks |
| Second developer | accepts or sends back |
| Failure adjudicator | on a red test, says if the code or the test is wrong |
| QA | adds the missing tests, cannot weaken existing ones |
| SRE and Security | read what the tools reported, leave notes |
| Documentation reviewer | keeps the documents true |
| Release notes writer | summarises the merged PR |

The design rule: **the model proposes, the code decides**. The guard rails are plain Python and permissions, not prompts. The full mechanism is in [Autopsy of an Agentic Loop](/posts/autopsy-of-an-agentic-loop/).

## Examples from the work already done

Visions are cheap. These already happened.

### 1. A feature from the laptop

[PR #462](https://github.com/lorenzogirardi/flask-test-api/pull/462): one user's wrong password was locking out everybody on the debug endpoints. I described it, Claude Code wrote the fix, the agents added tests and documentation.

{{< mermaid >}}
sequenceDiagram
    participant Me
    participant CC as Claude Code
    participant PR as Pull request
    participant AG as Agents
    participant M as main
    Me->>CC: the lockout hits everybody
    CC->>PR: branch and description, 11 39
    PR->>AG: brief, review, security note, docs
    AG->>PR: 2 commits
    AG->>M: certified and merged, 11 46
    M->>M: image built and tested, 11 50
{{< /mermaid >}}

Seven minutes from PR to `main`, $0.13 of model calls.

### 2. A dependency bump that went wrong first

[PR #526](https://github.com/lorenzogirardi/flask-test-api/pull/526), proposed by Renovate at 03:41. A test fails, the agents take a wrong turn and put the old version back, the architect sees that its brief was not done and sends the work back.

{{< mermaid >}}
gantt
    title PR 526 from proposal to cluster, UTC
    dateFormat HH:mm:ss
    axisFormat %H:%M
    section Checks
    First run, red        :crit, 03:41:28, 03:45:03
    Second run, green     :active, 03:48:01, 03:51:17
    section Agents
    Repair and send back  :03:45:05, 03:48:06
    Review and certify    :03:48:01, 03:48:45
    section Release
    Merge                 :milestone, 03:52:07, 0m
    Build and publish     :03:52:10, 03:56:11
    Argo CD sync          :milestone, 03:56:22, 0m
{{< /mermaid >}}

Fifteen minutes, $0.09, and I was asleep. The point is not that agents never make mistakes. It is that the system notices and corrects without calling me.

Its sibling [PR #527](https://github.com/lorenzogirardi/flask-test-api/pull/527), opened in the same minute, was green at the first pass and merged in under four minutes.

### 3. A new Python version, repaired in under eight minutes

Renovate proposes Python 3.15. Tests and integration suite pass, the image does not build: a library had no ready package for the new version and the slim image has no compiler.

{{< mermaid >}}
flowchart LR
    A[Renovate bumps Python] --> B[image job red]
    B --> C[Architect reads the log]
    C --> D[One unpinned extra needs a compiler]
    D --> E[One line changed]
    E --> F[Green and merged in 7 min 37 s]
{{< /mermaid >}}

The easy answer was "go back to 3.14". The architect read in the same log that the other libraries were fine, and removed only the extra that broke. 57 seconds of model time, $0.17. The full autopsy is [here](/posts/autopsy-of-an-agentic-loop/).

### 4. A second pair of eyes on a risky feature

In an earlier version of the pipeline, a reviewer agent looked at a PR that added a hidden proxy endpoint. It flagged an unauthenticated SSRF path and a blocklist that did not resolve DNS, and it ran the test suite to check its own claims. It was also wrong in one detail, which is why I wrote that [a finding is a challenge, not a verdict](/posts/github-agentic-workflows-git-on-ai-steroids/).

### 5. A base image that patches itself

The same app, three images, same code:

{{< mermaid >}}
xychart-beta
    title "Vulnerabilities in the pytbak image"
    x-axis ["left alone", "updated by hand", "rebuilt base pipeline"]
    y-axis "findings" 0 --> 900
    bar [842, 444, 82]
{{< /mermaid >}}

The manual update is a good afternoon. The pipeline is what you still have in six months, because the base is rebuilt every week and a bot proposes the new tag. [Full story](/posts/patch-once-rebuild-everywhere-a-distroless-base-image-pipeline/).

### 6. A night watchman for the pipeline

Every night the canary plants a bug and an untested function, then checks that the agents repair the code (not the test) and add the missing test. It failed for the first eight nights of November, while the pipeline was still changing, then once on the 22nd, and it has been green on the recorded nights since. A pipeline made of models needs its own test.

## What the history says

These are not estimates. They come from the pull requests and the agents' reports on this repository.

{{< mermaid >}}
xychart-beta
    title "Pull requests opened per month, December up to the 20th"
    x-axis ["Aug", "Sep", "Oct", "Nov", "Dec"]
    y-axis "pull requests" 0 --> 250
    bar [49, 31, 222, 93, 59]
{{< /mermaid >}}

October is the month the pipeline was being built, with most of its test pull requests. Since the 1st of November, **106 pull requests were merged**, 96 of them dependency bumps and 10 mine.

{{< mermaid >}}
xychart-beta
    title "Time from PR to merge, merged since 1 November"
    x-axis ["under 5 min", "5 to 10", "10 to 60", "over 60"]
    y-axis "pull requests" 0 --> 100
    bar [93, 8, 4, 1]
{{< /mermaid >}}
{{< mermaid >}}
pie showData
    title Commits the agents had to add
    "none" : 94
    "one" : 6
    "two" : 4
    "three" : 2
{{< /mermaid >}}

**89% of the merged changes** needed no intervention: reviewed, certified, merged. The other 12 were finished or repaired by the agents.

{{< mermaid >}}
xychart-beta
    title "Model cost per merged PR, USD"
    x-axis ["under 0.02", "0.02 to 0.05", "0.05 to 0.10", "0.10 to 0.20", "over 0.20"]
    y-axis "pull requests" 0 --> 50
    bar [2, 17, 37, 40, 10]
{{< /mermaid >}}

Median **$0.10**, the most expensive **$0.38**, all 106 together **$11.41**.

And the machinery behind it:

{{< mermaid >}}
pie showData
    title Workflow runs, 1 November to 20 December
    "Agent Merge" : 479
    "Pipeline Health" : 476
    "Agent Change" : 319
    "Agent CI Failure" : 221
    "PR Checks" : 213
    "Build and guard" : 216
    "Changelog and release notes" : 212
    "Canary and dependency graph" : 112
{{< /mermaid >}}

**2,248 runs**, about 20 per merged PR. A clean change costs 13, one with a repair round 18. Most are guards that look, find nothing to do and stop. CI is no longer "one build per commit": it is a small system that runs all the time.

## Release: we stopped reading the code

This is the uncomfortable sentence. In this flow **nobody reads the code**. What replaces the reading is a set of coarse estimators:

- it passes the tests
- it becomes an image
- the image starts with real backends and passes the integration suite
- once deployed, it is healthy and the metrics say so

None of them proves the code is elegant. Together they answer the question that matters: **does the app work?**

The piece that makes this acceptable is the **ephemeral environment**. Every PR gets its own cluster, built from zero, with the app and its real backends. It is tested, it produces evidence for the agents, then it disappears. No shared state, no "it was broken before me", and ten changes can be proven at the same time.

{{< mermaid >}}
flowchart LR
    PR[PR commit] --> IMG[Build the real image]
    IMG --> K[New kind cluster]
    K --> DEP[App plus PostgreSQL plus Redis]
    DEP --> T[Integration suite]
    T --> EV[Evidence for the agents]
    EV --> X[Cluster destroyed]
{{< /mermaid >}}

The release itself is GitOps. The pipeline writes the new tag in git, Argo CD syncs it, with self-heal on. **A merge is production.** A rollback is a revert.

{{< mermaid >}}
sequenceDiagram
    participant CI as Pipeline
    participant G as git main
    participant A as Argo CD
    participant K as k3s
    participant O as Metrics and alerts
    participant P as Person or investigator
    CI->>G: new image tag
    A->>G: poll every 3 minutes
    A->>K: sync and rolling update
    K->>O: metrics
    O->>P: alert when unhealthy or out of sync
{{< /mermaid >}}

This is what Argo CD shows for the app: everything that runs, including the autoscaler, the network policy and the route, comes from git.

![Argo CD application tree for pytbak, healthy and synced to main](/images/are-we-ready-for-agentic-development/argocd-application-tree.jpg)

The last sync in that picture is the `ddtrace` bump of example 2. And the release path is monitored like any other service:

![Grafana dashboard of Argo CD with sync status, health and sync operations over twelve days](/images/are-we-ready-for-agentic-development/grafana-argocd-dashboard.jpg)

One application, synced and healthy for the whole period, every spike in "sync operations" being a release that nobody typed.

## The app is half of it: the infrastructure

The plan for agentic development has two halves. One is the application and its pipeline, described above. The other is the platform under it. An app that evolves by itself is not useful if that platform lives in somebody's head: if agents have to help change it, it must be **readable**.

### The whole picture

{{< mermaid >}}
flowchart TD
    I[Intent - a person decides what changes]
    subgraph APP[Application half]
        A1[Agents write and review] --> A2[Pipeline and ephemeral env] --> A3[Argo CD releases]
    end
    subgraph INF[Infrastructure half]
        P1[Agent reads the documentation] --> P2[Plan, verify, rollback] --> P3[Change and docs updated]
    end
    I --> A1
    I --> P1
    P3 -->|platform the app runs on| A2
    A3 --> N[Nightly env - next]
    P3 -.later.-> N
    N --> Q[Quality metrics]
    Q --> I
{{< /mermaid >}}

| | Application | Infrastructure |
|---|---|---|
| Who starts a change | a person, or a bot | a person |
| What the agent reads | code and tests | documentation and the live system |
| Gate | pipeline and ephemeral environment | plan, verification, rollback, person |
| Release | Argo CD from git | applied step by step from the laptop |
| Record | pull request | project, decision record, reference |
| Autonomy today | merges on its own | acts only when asked |

### The method: documentation the agent can operate on

I described this method in detail in [Active Documentation](/posts/active-documentation-multi-site-homelab-ai-reads-docs-not-code/): layout, templates, runbooks, status file, migrations. Here is the part that matters for the plan.

My infrastructure lives in a private repository: several sites, k3s clusters, a VPN overlay, monitoring, backups. I operate it with Claude Code, and an in-cluster investigator reads it when something breaks. The method is very specific, because "write docs" is not a method.

**Two axes.** Infrastructure is looked up by thing ("what runs on this host?") and used by intent ("how do I replace this certificate?"). So directories follow the thing, and each file declares its kind, borrowed from [Diátaxis](https://diataxis.fr/):

| Kind | Answers |
|---|---|
| reference | what is it, exactly: versions, ports, commands |
| explanation | why is it like this: flows, topology, decisions |
| how-to | how do I do it: steps, verify, rollback |
| project | what changed, when, with which result |

The tutorial quadrant is missing on purpose: there are no students here, only operators.

{{< mermaid >}}
flowchart LR
    D[Decision record] --> P[Project - plan, verify, rollback]
    P --> C[Change on the live system]
    C --> R[Reference updated]
    C --> H[Runbook for next time]
    R --> M[Generated map]
    H --> M
    M --> AI[Person or agent finds it]
    AI --> D
{{< /mermaid >}}

**How each kind of change is handled:**

| Change | Path |
|---|---|
| Upgrade | project with phases, verify and rollback, then update the reference |
| New component | decision record, project, reference, runbook for the next time |
| Topology | explanation (flows) and reference updated in the same commit |
| Daily operation | runbook |
| Open work | a task in the backlog, see below |

Three rules keep it true: one fact lives in one place, documentation changes in the same commit as the infrastructure, and a generated map indexes everything so an agent reads only what it needs.

Argo CD is the example. Introducing it produced a decision record with the rejected alternatives, a project plan, a reference page, a runbook to onboard the next app, a dashboard, alerts and a read-only account for the investigator. In one day, and six months from now nobody has to guess.

The method shows on real changes, all recorded as projects in the repository:

| Change | What the record shows |
|---|---|
| Network plugin replaced on a single-node cluster | about 9 minutes of outage, 63 of 63 post-change tests passed, lessons written down |
| Cilium upgraded two minor versions | three hops, backup first, checks after each one |
| API gateway removed | measured first: zero requests on its proxy port in nine hours of logs |
| LLM gateway replaced with [Bifrost](/posts/replacing-litellm-and-langfuse-with-bifrost/) | cutover and decommission the same day, behaviour differences listed |
| Log shipper replaced on seven hosts | old one kept installed but disabled, for rollback |

The boundary is explicit too: agents merge **application** code without me. They do not change my network without me. Autonomy is granted per layer, not all at once.

The base images that keep rebuilding under the app are in [Patch Once, Rebuild Everywhere](/posts/patch-once-rebuild-everywhere-a-distroless-base-image-pipeline/).

### Working from the laptop

The pipeline handles the application. The infrastructure is operated differently: I sit at the laptop, open Claude Code inside the repository and say what I want. "Move the log shipper to Alloy", "why is this host unreachable", "upgrade the network plugin".

{{< mermaid >}}
sequenceDiagram
    participant Me
    participant CC as Claude Code
    participant R as Infra repo
    participant H as Hosts and clusters
    participant A as Asana
    Me->>CC: what I want to change
    CC->>R: read the rules, the map, the few files needed
    CC->>H: look at the live system first
    CC->>Me: plan, verify and rollback
    Me->>CC: go
    CC->>H: apply, one step at a time
    CC->>R: update docs in the same commit
    CC->>A: close or open tasks
    R->>R: CI checks the map and scans for secrets
{{< /mermaid >}}

What the laptop gives to the agent, and what it keeps:

| Piece | What it does |
|---|---|
| `CLAUDE.md` in the repo | the contract: role, style, where each new document goes, how to close work |
| `MAP.md` | the index, so it reads three files and not three hundred |
| `kubectl`, `helm`, `gh`, `curl` | the same tools I would use |
| An [SSH MCP server](https://github.com/haxorthematrix/claude-remote-agent) | commands on remote hosts, with a confirmation level per host and blocked commands |
| Command audit on the hosts | a second record that does not trust the agent's own log |
| Pre-approved command list | routine reads run, the rest asks |

The result is a repository with a readable history. Of its 300 commits, 289 carry Claude as co-author. Most messages say what changed **and how it was verified**.

![Commit history of the infrastructure repository with descriptive, verified changes](/images/are-we-ready-for-agentic-development/infrastructure-commits.jpg)

The red cross in that list is part of the method: a check failed, it is visible, and the next commit deals with it.

### Asana: the backlog that both can edit

Documentation says how things are. It is a bad place for what still has to be done: a TODO buried in a host file is never read again. So open work has its own place, and it has to work for two different readers. I want a board. The agent wants a file.

{{< mermaid >}}
flowchart LR
    ME[Me in the browser] --> B[Asana board]
    AG[Claude Code on the laptop] --> F[tasks.json in git]
    B <--> S[Sync script - three way merge]
    F <--> S
    S -->|both changed| C[Conflict - nothing written]
{{< /mermaid >}}

How we use it:

- **Two-way, field by field.** Changed only in git, it is pushed. Changed only in Asana, it is pulled and committed. Changed on both sides, it stops and asks.
- **Plan before apply.** The script first shows what it would do, then does it.
- **Born with the document.** A new risk or TODO found while working becomes a task in the same commit, with priority, risk, site and a link to the document.
- **Closed with evidence.** The agent marks it done, the note starts with the closing date and says what was verified, and the task is assigned to the agent's own user.
- **Columns that mean something**: backlog, ready, doing, blocked, done.

![Asana timeline of the infrastructure project, with one ready task, one blocked and many done](/images/are-we-ready-for-agentic-development/asana-timeline.jpg)

The timeline is also the memory of a day: most of that column of cards on the 7th of December is the Argo CD introduction, from the decision to the dashboard.

![Asana dashboard with 78 tasks, 64 completed, 14 open and none overdue](/images/are-we-ready-for-agentic-development/asana-dashboard.jpg)

78 tasks, 64 done, 14 open, none overdue. The interesting curve is the last one: the total grows while the work gets done, because working on a system is how you discover what is wrong with it. An agent that only closes tasks and never opens one is not looking.

## The next environment: nightly

An ephemeral cluster proves the change runs. It does not prove the **product** still behaves, with real services upstream and downstream. When a bad release costs money, that is the missing step, and it is the most important piece of this whole vision.

There are three ways to put AI-built code in front of something that looks like reality. They are not alternatives. They are **three steps**, in this order.

{{< mermaid >}}
flowchart LR
    S1[Step 1 - nightly AI env on a stable non production base] --> S2[Step 2 - same env fed by a mirror of production traffic]
    S2 --> S3[Step 3 - canary in production with a small share of users]
{{< /mermaid >}}

| | Step 1: nightly plus stable | Step 2: mirror | Step 3: production canary |
|---|---|---|---|
| Where the new code runs | nightly, not production | nightly, not production | **production** |
| Traffic | generated and replayed | copy of real read requests | real users |
| Risk for users | none | none, the answer is thrown away | real, limited by the share |
| What it proves | it works with its neighbours | it behaves on real inputs | **the product still works** |
| What it cannot prove | realism | business effect | nothing about writes it must not touch |

### Step 1: a nightly AI environment on a stable base

Two environments, side by side, and production is not one of them. **Stable** is a non-production copy of the whole chain that nobody experiments on. **Nightly** is where agents deploy. Nightly is an overlay, not a copy: it hosts only the stages that changed and borrows everything else from stable.

{{< mermaid >}}
flowchart TD
    subgraph NIGHTLY[Nightly AI environment]
        B2[B new]
        D2[D new]
    end
    subgraph STABLE[Stable environment - non production]
        A[A] 
        C[C]
        E[E]
        DB[(Test data)]
    end
    T[Test traffic] --> A
    A --> B2
    B2 --> C
    C --> D2
    D2 --> E
    E --> DB
    PROD[Production - not involved]
{{< /mermaid >}}

The same request, sent twice, gives the comparison: once through the stable chain only, once through the new stages.

{{< mermaid >}}
sequenceDiagram
    participant T as Tester agent
    participant G as Gateway
    participant S as Stable stages
    participant N as New stages
    T->>G: request
    G->>S: baseline path
    S-->>T: answer 1
    T->>G: same request, override B and D
    G->>N: B new and D new, the rest stable
    N-->>T: answer 2
    T->>T: diff, latency, errors, traces
{{< /mermaid >}}

Something outside the services must decide, at every hop, which version to call:

| Lever | Decides per | Good for | Cost |
|---|---|---|---|
| Config values per environment | deployment | first step, no code change | one wiring is one deploy |
| Request header at the internal gateway | request | many combinations in one run | every service must forward it |
| Feature flag | user, tenant, percent | canary and kill switch | code must branch |

One source of truth per hop, or nobody can say where a request went. I would start with a long-lived nightly namespace reset every night by Argo CD, and move to one ephemeral environment per run later.

Traffic at this step is **produced**: scenarios written by the tester agent, a load generator, a golden set of inputs with approved outputs.

#### A night, hour by hour

{{< mermaid >}}
gantt
    title One nightly run, example times
    dateFormat HH:mm
    axisFormat %H:%M
    section Platform
    Reset to the stable baseline   :00:30, 30m
    section Agents
    Plan from the backlog          :01:00, 15m
    Build and open PRs             :01:15, 105m
    Deploy the new stages          :03:00, 30m
    Independent testing            :03:30, 90m
    Fix or reject                  :05:00, 60m
    Report and promotion PRs       :06:00, 30m
    section People
    Read the report and decide     :08:30, 30m
{{< /mermaid >}}
{{< mermaid >}}
flowchart LR
    PL[Planner] --> BU[Builder] --> DE[Deploy] --> TE[Tester] --> G{Green}
    G -->|yes| PM[Release manager - promotion PR]
    G -->|no, retries left| FX[Fixer] --> DE
    G -->|no, budget spent| RJ[Reject and remove the override]
{{< /mermaid >}}

A stage that stays red is removed from the path, so one bad change never blocks the others. Every run has a hard budget in tokens, compute and time.


### Step 2: mirror production into nightly

Generated traffic only finds what somebody imagined. The next step keeps the same two environments and changes the source of the requests: a **sampled copy of production reads**. Production answers the user as always. The copy goes to nightly and its answer never reaches anybody.

{{< mermaid >}}
flowchart TD
    U[User] --> P[Production]
    P --> U
    P -.sampled copy, reads only.-> SAN[Sanitise inside production]
    SAN --> RP[Replayer]
    RP --> BASE[Stable chain]
    RP --> NEW[Nightly chain with new stages]
    BASE --> DIFF[Paired diff and metrics]
    NEW --> DIFF
    DIFF --> SC[Scorecard]
{{< /mermaid >}}

One detail matters. The new version is **not** compared with what production answered: the data underneath is different, and every difference would be noise. The same copied request goes to stable and to nightly, and those two answers are compared.

{{< mermaid >}}
sequenceDiagram
    participant U as User
    participant P as Production
    participant R as Recorder
    participant S as Stable
    participant N as Nightly
    U->>P: request
    P-->>U: answer, unchanged
    P-)R: copy, fire and forget
    R->>R: strip identifiers, scan for personal data
    R->>S: replay
    R->>N: replay
    S-->>R: answer 1
    N-->>R: answer 2
    R->>R: compare and store the difference
{{< /mermaid >}}

- **Start with access logs.** Method and path of read requests are enough for a first realistic set, with nothing new on the production path.
- **Then mirror one read route** at a low rate. Replay at night, amplified if needed, so a failed run can be repeated on the same input.
- **Never mirror** payments, personal data or anything with a real side effect. Those stay with synthetic scenarios and stubs.
- **Tag the copies** so they do not pollute analytics, caches and dashboards.

### Step 3: canary in production

The first two steps say the new version behaves. Neither says the **product** still works, because nobody used the answer. Only real users can say that, so the last step is a small share of production.

{{< mermaid >}}
flowchart TD
    OK[Green in steps 1 and 2] --> H{Human decision}
    H -->|go| GW[Production gateway]
    GW -->|99 percent| V1[Current version]
    GW -->|1 percent sticky cohort| V2[AI built version]
    V1 --> M[Compare metrics]
    V2 --> M
    M -->|within limits| UP[5, 25, 100 percent]
    M -->|limit broken| RB[Automatic rollback to 0]
{{< /mermaid >}}
{{< mermaid >}}
sequenceDiagram
    participant R as Release manager agent
    participant H as Person
    participant GW as Gateway
    participant M as Metrics
    R->>H: report from nightly and mirror
    H->>GW: approve 1 percent
    loop every few minutes
        M->>GW: compare canary with current
    end
    M->>GW: error rate over the limit, weight 0
    M->>H: rolled back, evidence attached
{{< /mermaid >}}

The rules are written before the first request:

- a **sticky** cohort, internal users first, so nobody jumps between versions
- a risk budget in numbers: share of traffic, duration, limits that trigger rollback
- rollback without a person, on error rate, latency and one business metric
- only backward-compatible data changes, and no irreversible actions

Where traffic is low, 1% of almost nothing gives no signal. A longer window, a larger internal cohort or a feature flag per tenant work better than a percentage.

How big is the work? My estimate, for a team that already runs Kubernetes and GitOps:

| Step | Content | Effort |
|---|---|---|
| 1, skeleton | one new stage next to stable, header routing, one contract test, a cron job | 2 to 3 weeks |
| 1, complete | all stages, agent roles, replay and diff, scorecard | 6 to 8 weeks |
| 2 and 3 | mirror, sanitising recorder, progressive canary with rollback | 3 to 4 months in total |

### Gates, and six ways a run can lie

Cheapest first, and **the builder never grades its own work**.

{{< mermaid >}}
flowchart TD
    G1[1 unit, lint, types] --> G2[2 contracts at the seams]
    G2 --> G3[3 mixed path end to end]
    G3 --> G4[4 replay and paired diff]
    G4 --> G5[5 agent evals on a golden set]
    G5 --> G6[6 cost, latency, security against baseline]
    G6 --> OK[Promotion PR]
{{< /mermaid >}}

The tester has its own identity and cannot edit the code. The tests that gate promotion live where the builder cannot change them. A model used as a judge is a signal, never the only gate.

A test that passes for the wrong reason is worse than one that fails. These are the traps to design against:

| The lie | What a weak setup reports | What makes it visible |
|---|---|---|
| A service drops the routing header | green, the old version answered | the trace must show a span from every new stage |
| The new stage is down, silent fallback | all 200 | no fallback: the request fails |
| The routing header arrives from the internet | nothing | strip it at the edge |
| Mirrored traffic carries personal data | a great realistic corpus | sanitise before it leaves production, scan before writing |
| The builder edits the tests that judge it | green | protected path, separate identity |
| The new stage writes to shared data | green, and a real email sent | read-only roles, stubs, default-deny network |

## Quality metrics

This is the heart of it. Without objective indicators the speed cannot be sustained: either you read everything again, and you are back to human speed, or you ship blind.

Each step measures something the previous one cannot:

| Layer | Step 1 | Step 2 | Step 3 |
|---|---|---|---|
| Code | yes | | |
| Behaviour | on generated inputs | on real inputs | |
| Runtime | indicative | under realistic load | real |
| Product | no | no | **yes** |
| Agents | yes | yes | yes |

### The five layers

{{< mermaid >}}
flowchart BT
    L1[1 Code - does it build and pass] --> L2[2 Behaviour - same answers as before]
    L2 --> L3[3 Runtime - latency, errors, resources]
    L3 --> L4[4 Product - business numbers]
    L4 --> L5[5 Agents - how good is the worker]
{{< /mermaid >}}

| Layer | Metric | How it is measured | Starting gate |
|---|---|---|---|
| Code | tests, contracts, changed lines covered | CI | all green, coverage not lower |
| Behaviour | share of replayed requests with a different answer | paired diff | zero unexplained differences |
| Behaviour | contract violations between stages | contract tests | zero |
| Runtime | error rate | metrics, new against stable | not worse than stable |
| Runtime | p95 latency | same | within 10% |
| Runtime | memory, CPU, restarts | same | within 20%, no restarts |
| Product | one business number per flow (search with results, cart added) | product events | no significant drop |
| Product | degraded or fallback answers | application metrics | not higher |
| Agents | changes certified without repair | agents' reports | trend up |
| Agents | abandoned and reverted changes | pipeline labels | trend down |
| Agents | cost and tool calls per change | model billing and traces | within budget |

The thresholds are a starting proposal, not a law. The important part is that they are **written before the run**, so nobody negotiates them after seeing the result.

Watch cost per task and tool calls closely: with agent-built systems a regression often shows up there first.

### A scorecard that decides

{{< mermaid >}}
flowchart TD
    RUN[Run finished] --> H{Any hard gate red}
    H -->|yes| NO[Reject]
    H -->|no| S{Runtime and product within limits}
    S -->|no| NO
    S -->|yes| E{Enough coverage of the changed paths}
    E -->|no| HU[Human review, not enough evidence]
    E -->|yes| YES[Promote]
{{< /mermaid >}}

Note the third answer. **"Not enough evidence" is not green.** A change that no test and no request ever touched has not passed, it has only not failed. The report must say what was **not** exercised.

### Low volume, real confidence

Two techniques make small numbers useful.

**Paired comparison**: send the same request to the old and the new version and diff the two answers. It removes most of the noise, so you need far fewer samples than with two separate groups.

**Know what zero failures means.** If n independent requests show no failure, you can say with about 95% confidence that the failure rate is below 3 divided by n:

{{< mermaid >}}
xychart-beta
    title "Highest failure rate still possible after zero failures, percent"
    x-axis ["100 requests", "300", "1000", "3000"]
    y-axis "percent" 0 --> 3.5
    bar [3, 1, 0.3, 0.1]
{{< /mermaid >}}

So a report should not say "green". It should say "a failure rate above 0.3% is ruled out on these paths, and these other paths were not touched".

### Promotion is earned

The three steps are also the ladder of autonomy. A stage climbs after a record of clean nights, thirty for example, and goes back down at the first escaped defect.

{{< mermaid >}}
flowchart LR
    L0[L0 report only] --> L1[L1 automatic PR to stable]
    L1 --> L2[L2 automatic merge to stable]
    L2 --> L3[L3 automatic canary start]
    L3 -.human decision.-> P[Full production]
{{< /mermaid >}}

I would start at L1. Full production stays a human decision until the record says otherwise.

## Later: closing the loop

Once the metrics are trusted, they stop being only a gate and become a source of work:

- an alert fires, the investigator explains it, and the explanation opens a pull request
- a slow endpoint becomes a task with its own evidence attached
- cost per request goes up, and the agents are asked why
- a platform upgrade is proposed, tried at night, and arrives in the morning with a verdict

{{< mermaid >}}
sequenceDiagram
    participant O as Metrics
    participant I as Investigator
    participant PR as Pull request
    participant N as Nightly
    participant H as Person
    O->>I: p95 is up on one route
    I->>PR: cause, evidence, proposed change
    PR->>N: deploy and replay
    N->>H: verdict and numbers
    H->>PR: accept or reject
{{< /mermaid >}}

Today I have the pieces separated: an investigator that reads the cluster and the docs, and a pipeline that accepts pull requests. Nothing connects them automatically, and I would not connect them before the nightly environment exists.

## The part that is not technical

The pipeline was the easier part. The harder part is what happens in your head.

**You stop being the reviewer.** Your work moves to writing intent that cannot be misread, and to building checks that notice when the result is wrong.

**Trust facts, not prose.** A model will write a confident summary of anything. What counts is what a check measured.

**Decide the success indicators before you start**, or "it feels faster" will be the only one.

| KPI | What it tells you | Where I start from |
|---|---|---|
| Lead time, request to running | the speed you gained | 3.5 min to merge, about 15 to the cluster in one measured case |
| Changes needing no intervention | how well intent and checks work | 89% |
| Change failure rate | what the speed costs | 0 automatic reverts, to be completed with escaped defects |
| Time to restore | whether autonomy can be widened | not measured yet |
| Abandoned changes | where agents cannot work yet | 5 labelled since the pipeline started |
| Cost per merged change | whether it scales | $0.10 median |
| Changes exercised by a check | how much of the green is real | not measured yet |

Two rows say "not measured". That is the honest starting point, and the nightly environment is what fills them.

And a developer who is 50% faster does not make a team 50% faster if the change then waits three days for a meeting. I wrote about that in [AI Makes Developers Faster. Does It Make the Team Faster?](/posts/ai-makes-developers-faster-does-it-make-the-team-faster/)

## Conclusion

Are we ready? **It can be done now.** An application is being kept up to date and receiving features through agents, with cents of model cost and minutes of lead time. It will get easier: better models, better tooling, less plumbing to write yourself.

But the model is not what makes it possible. These do:

- an ephemeral environment for every change
- deterministic gates, and an automatic way back
- infrastructure written down so that a person and an agent can both change it
- objective indicators, from a stable environment with real or realistic traffic

The first three exist today. The fourth is the next job, and it is where the real work is.

## Reflections

**What is still missing?** The product-level proof: a nightly environment, traffic, automatic rollback on metrics. And this is one small app, in a homelab, with one owner. No team, no compliance, no customers. It says the model **can** work, not what it costs to make an organisation accept it.

If I had to give one piece of advice: do not start from the agent. Start from the question "how would I know that this release is broken, without reading it?". When you can answer that, you are ready.

For the earlier chapters: [Git on AI Steroids](/posts/github-agentic-workflows-git-on-ai-steroids/) on the first workflows, [MAGI](/posts/magi-a-risk-reduction-system-inside-an-agentic-loop/) on reducing risk inside the loop, and [AI Agentic Development Changes Who Builds Software](/posts/ai-agentic-development-changes-who-builds-software-and-thats-an-infrastructure-problem/) on the platform question.
