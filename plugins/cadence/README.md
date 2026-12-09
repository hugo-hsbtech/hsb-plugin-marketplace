# Cadence

**A plan → ship pipeline for dependency-aware, parallel development cycles.**

Cadence takes a pile of tasks, works out which ones can safely run at the same time,
and drives each one to a merged pull request — one dedicated agent, one branch, one PR
per task. It never pushes to `main`, and it never merges the plan PR into `main` — that
gate is always yours. A **task** PR it will merge, but only on your terms: an approving
review from you is the authorization, and only while that approval still stands and
still describes the code (see [Approval-authorized auto-merge](#approval-authorized-auto-merge)).

| | |
|---|---|
| **Plugin** | `cadence` (in the `hsb` marketplace) |
| **Install** | `/plugin install cadence@hsb` |
| **Commands** | `/cadence:plan` (schedule), `/cadence:ship` (execute), `/cadence:report` (evidence report) |
| **Skills** | `cadence-planner`, `cadence-executor` |
| **Requires** | Claude Code · `gh` CLI (authed) · **the `superpowers` plugin (hard requirement)** |
| **Optional** | [`graphifyy`](https://github.com/Graphify-Labs/graphify) — local code knowledge graph that makes analysis cheaper and dependency detection deterministic |

---

## Contents

- [Why Cadence](#why-cadence)
- [Mental model](#mental-model)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [Core concepts](#core-concepts)
- [Worked example](#worked-example) — a real dependency graph, its waves, and its PRs
- [`/cadence:plan`](#cadenceplan)
- [`/cadence:ship`](#cadenceship)
- [Execution model](#execution-model)
- [Task lifecycle](#task-lifecycle)
- [Draft, readiness, and merging](#draft-readiness-and-merging) — including [approval-authorized auto-merge](#approval-authorized-auto-merge)
- [When you merge, the others don't break](#when-you-merge-the-others-dont-break)
- [What the plan PR shows you](#what-the-plan-pr-shows-you)
- [Which PR is which task](#which-pr-is-which-task)
- [The cycle report](#the-cycle-report--evidence-of-how-the-run-actually-went) — evidence of how the run actually went
- [Open decisions](#open-decisions--questions-you-can-actually-answer) — questions you can actually answer
- [Anatomy of a Cadence PR](#anatomy-of-a-cadence-pr)
- [Models & complexity](#models--complexity)
- [Reviews: judge before you act](#reviews-judge-before-you-act)
- [Red-team security stage](#red-team-security-stage-opt-in) — opt-in, off by default
- [State model](#state-model)
- [Safety invariants](#safety-invariants)
- [Tracker integration](#tracker-integration)
- [FAQ](#faq)
- [Glossary](#glossary)

---

## Why Cadence

Batch a handful of tasks onto one branch and you get merge conflicts, a PR nobody can
review, and no idea what depended on what. Run them one at a time and you waste the
parallelism that independent tasks give you for free.

Cadence sits in the middle. It reads the *actual* codebase to learn what each task
touches, derives the real dependency graph from those touch sets (not just from what you
declared), and schedules the work into **waves** of tasks that are safe to run
concurrently. Then it executes every task in its own isolated worktree and opens a
focused PR whose base branch encodes its dependencies — so review stays small and the
history stays legible.

Two skills, one hand-off:

- **`cadence-planner`** decides *what can run in parallel*. Plan-only.
- **`cadence-executor`** *makes it happen*, then babysits every PR — answering reviews,
  fixing CI, keeping each branch current as you merge things under it — until it lands. You review; it merges a task PR
  once you've approved it, and hands you the final merge into `main`.

---

## Mental model

```mermaid
flowchart LR
  A["Task list<br/>Linear / Jira / markdown"] --> P["/cadence:plan<br/>(cadence-planner)"]
  P --> D["cycle-plan doc<br/>docs/plans/proposed/…"]
  D --> S["/cadence:ship<br/>(cadence-executor)"]
  S --> R["one PR per task<br/>→ integration → main"]
  R --> A(["you review + approve"])
  A --> M["task PRs land in integration<br/>(you, or Cadence on your approval)"]
  M --> H(["you merge the plan PR → main"])
```

The hand-off is a **file**, not memory. The planner writes a cycle-plan doc and records
a `Slug` and `Task-id` in its metadata header; the executor reads those from the
content. You can inspect, edit, or version the plan before a single line of code is
written.

---

## Requirements

Cadence does not work alone. The executor's preflight gate checks these before a
single task is dispatched:

| Dependency | Status | Why | If missing |
|---|---|---|---|
| **`superpowers` plugin** | **Required** | Per-task agents run `superpowers:*` skills end to end — worktrees, brainstorming, writing-plans, TDD, verification, receiving-code-review | The run **stops at preflight** with install instructions. Install it first — a run without it fails midway in confusing ways |
| **`gh` CLI, authenticated** | Required | All PR creation, replies, and thread resolution go through `gh` | The run stops at preflight (`gh auth login`) |
| **Tracker MCP server** (Linear/Jira/…) | Required *only for linked runs* | Status mirroring needs write access | The run stops at preflight for linked plans; unlinked plans don't need it |
| **`graphifyy`** | Optional | Local tree-sitter code knowledge graph — spec/planner analysis queries it (`graphify query/path/explain`) instead of exploring files, at zero LLM cost | Nothing breaks — analysis falls back to reading files. Install: `uv tool install graphifyy` |
| **[`claude-red`](https://github.com/SnailSploit/Claude-Red)** | Required *only when the [red-team stage](#red-team-security-stage-opt-in) is on* | The red-team agent loads its app-vulnerability skills (`web`, `api`, `auth`, `crypto`, `supply-chain`, `cicd`) to audit each task's PR diff | When the stage is enabled and the skills are missing, the run **stops at preflight** with install instructions. When the stage is off (the default), it is never checked |

---

## Quick start

```
/plugin marketplace add hugo-hsbtech/hsb-plugin-marketplace
/plugin install cadence@hsb
/plugin install superpowers   # required — from the superpowers marketplace
uv tool install graphifyy     # optional — cheaper, deterministic code analysis
```

Plan a cycle from a task list:

```
/cadence:plan
- Add reply-correlation matcher
- Wire matcher into the inbound pipeline (depends on the matcher)
- Add a metrics dashboard
```

Cadence analyzes the repo, writes a wave schedule to
`docs/plans/proposed/<timestamp>-<slug>.md`, and stops. Review it, then ship:

```
/cadence:ship docs/plans/proposed/20260706-1200-<slug>.md
```

From here it runs autonomously — opening branches and PRs, marking them ready when they
are, answering review comments, fixing CI, syncing branches as you merge under them — and re-arms itself
on a scheduled loop until everything has landed. Approve a task PR and it merges that one
for you; the final merge into `main` is yours. Every turn ends with what (if anything)
needs you.

---

## Core concepts

**Touch set** — for each task, the files and surfaces it *creates*, *edits*, *reads*,
and *shares* with other tasks. Computed by fanning out `Explore` subagents over the real
codebase, not guessed from the task title.

**Dependency graph** — edges come from three sources: dependencies you *declared*,
*producer→consumer* links (task B reads a file task A creates), and *write-write
conflicts* (two tasks edit the same surface). When two tasks would collide, Cadence
serializes them rather than gamble.

**Wave** — a topological level of the graph: every task in a wave is independent of the
others in that wave, so the whole wave can run at once. Wave *N* can start once wave
*N-1*'s branches exist.

**Integration branch** — `cadence/<slug>-integration`, cut from `main`. It holds the
plan docs and is the convergence point every task ultimately lands on. It opens as a
**draft plan PR → `main`**, which the human merges **last**.

**Stacked PRs** — a task's PR base encodes its dependency:

- **0 blockers** → base = the integration branch.
- **exactly 1 blocker** → base = that blocker's branch (a *stacked* PR).
- **2+ blockers** → the task **branches off a join branch** built for it (integration
  with every one of its blockers' branches merged in), so it compiles and tests against
  their code — but its **PR targets integration, never the join**. Cross-blocker
  conflicts are resolved in the join, once. When the blockers land, the join is simply
  deleted.

  > **Nothing ever merges into a join.** A join merges nowhere, so work merged *into* one
  > is stranded off integration — the source branch is auto-deleted, the work disappears
  > from the cycle, and a rescue PR has to be invented to carry it across. That's why the
  > PR targets integration from the start. Its diff temporarily shows the unmerged
  > blockers' files too; that's declared in the body ("34 files — 8 this task's, 26 from
  > #35, not yet merged") and shrinks by itself as each blocker lands.

**Branches are published at spec start** — and this, more than anything else, is what
decides how fast a cycle runs. A task agent pushes its branch **the moment its worktree
exists, empty, before writing a line of code**, then keeps pushing commits as it builds.

> **Why it matters.** A task's branch existing is what makes its dependents
> dispatchable. When branches were pushed only at PR-creation, a dependent had to wait
> out its blocker's entire build *and* its lint/test gate *and* its self-review *and*
> its PR body before it could begin — so a chain of tasks ran strictly end to end. That
> is the same freeze as gating on merges; it just had a friendlier name
> (`waiting-for-blocker-branch`). Observed live, mid-cycle: *"Merged (9): T1–T9 ·
> Implementing: T10 · Pending (6): T11–T16 … the tail is serial by design."* Six tasks
> idle behind one, waiting on a branch that already existed in a worktree and simply
> hadn't been pushed.
>
> An empty branch is inert — identical to its base, no PR, nobody reviewing it — and it
> costs one ref. Publishing it means a dependent can cut its worktree the instant its
> **sequencing gate** clears (below), instead of waiting for a branch to appear. It is
> not, on its own, permission to start early.

Branches are never force-pushed — a dependent may already be based on what was pushed.

**Sequencing — a dependent follows its blocker's decisions, then its code.** Publishing
a branch early removes a *mechanical* wait; it does not mean a dependent starts building
immediately. A dependency edge exists because one task needs what another **decides and
builds**, so running them concurrently doesn't make the second faster — it makes it
guess. Two gates:

| The dependent's… | waits until every blocker is… | because it needs… |
|---|---|---|
| **spec** | `specified` — its `handoff.contract` is written | the decided interface, not a prediction |
| **implement** | `open` — its PR is up, gate green, self-reviewed | the real code to build and test against |

Both clear on another **agent's** progress, never on a human's merge — that is the
difference between sequence and a freeze. Tasks with no edge between them still run
fully parallel; the gate is per edge, not per wave.

**The handoff — how knowledge crosses agent contexts.** A task agent is spawned fresh,
does one step, and dies. Its dependents' agents never share its context, and the
planner's brief is a *prediction* written before any of the code existed. So every task
writes a **handoff** into its own state file: `contract` at the end of spec (the exact
surfaces it will produce — names, signatures, routes, entities, migrations — plus its
decisions and anything differing from the brief), and `delivered` when its PR opens
(what actually shipped, drift from its own contract, and the gotchas a consumer would
otherwise rediscover). The orchestrator pastes every blocker's handoff verbatim into the
dependent's brief, and **the handoff outranks the brief** where they disagree. A surface
that's missing or different at implement time is a reported `contract.mismatch`, never
something to stub around.

**Flow, don't gate** — a task starts the moment the branches it depends on *exist*, not
when their PRs *merge*. Work never freezes waiting on a human to click merge;
dependencies are expressed by PR base, and base syncs carry changes forward as bases
advance. Every tick a **flow audit** classifies why each unfinished task isn't moving,
and anything held up "waiting for a merge" is treated as a defect to fix on the spot —
by building or refreshing a join, rebasing, or re-targeting the PR.

**Prep bundle** — one task carrying several small, **same-class** scopes, so trivial work
doesn't each cost a worktree, an Opus-tier spec agent, a PR, a CI run and one of your
merge clicks. The planner proposes them; you see them in the plan doc before shipping.
Classes never mix:

| Class | Contains | Review bar |
|---|---|---|
| `docs` | documentation, comments, changelog, lint/formatting — **no behavior change** | light; the gate is enough |
| `config` | config, scaffolding, dependency pins, CI tweaks — no product logic | normal |
| `schema` | **migrations only**, bundled with each other → one revision chain instead of competing `down_revision`s | full; never skipped |

Mixing classes would silently raise the whole PR to the riskiest item's level — a doc
typo dragged through a careful review, or a migration slipped through a cursory one. So
a migration never rides along with docs. Bundles are capped (~5 scopes, ~15 files), every
scope keeps its own requirement ids, the PR carries **one labeled section per scope**
(what/why/how-to-test/rollback), and it says plainly that the scopes **revert as a set**.
They're scheduled early, so they merge first and give the rest of the cycle a clean base.

**Open decision** — a question the run genuinely cannot settle from the code, the plan,
or repo convention: product intent, a policy tradeoff, ambiguous acceptance criteria, an
irreversible choice. Rather than burying a guess in the decision log, Cadence posts it on
the PR as a numbered question with real options and a provisional default, pins it at the
top of the PR body, keeps the PR in draft while it's blocking, and repeats it in every
run summary with the link where you answer it. Everything it *can* decide, it decides.

**Draft** means *not reviewable yet* — an agent is still working, the gate or CI is red,
the self-review hasn't run, the body isn't written, or a blocking decision is open. It
does **not** mean "not mergeable yet": a stacked PR is reviewable, and says
`Stacked on #N — merge after it` in its body. Cadence un-drafts a PR itself the moment
the readiness checklist passes, and never asks you whether it should.

---

## Worked example

Take a cycle of eleven tasks with this dependency graph:

```mermaid
graph LR
  T0 --> T1a
  T0 --> T1b
  T1a --> T2a
  T1a --> T2b
  T2b --> T2c
  T2a --> T3a
  T2a --> T3b
  T2b --> T3b
  T3a --> T3c
  T3b --> T3c
  T3a --> T4a
  T4a --> T4b
```

### It levels into waves

Each wave is a set of tasks with no dependency on each other — they run concurrently:

| Wave | Tasks | Runs after |
|---|---|---|
| 1 | `T0` | — |
| 2 | `T1a`, `T1b` | T0 |
| 3 | `T2a`, `T2b` | T1a |
| 4 | `T2c`, `T3a`, `T3b` | T2a / T2b |
| 5 | `T3c`, `T4a` | T3a / T3b |
| 6 | `T4b` | T4a |

**Critical path:** `T0 → T1a → T2a → T3a → T4a → T4b` (six deep) — the shortest possible
wall-clock even with unlimited parallelism.

### Each task's PR base is derived from its blockers

This is *how a PR is created* in Cadence — the base branch is not a choice, it falls out
of the graph:

| Task | Blockers | PR base | Kind |
|---|---|---|---|
| `T0`  | —          | `cadence/<slug>-integration` | root |
| `T1a` | T0         | `T0`'s branch                | stacked |
| `T1b` | T0         | `T0`'s branch                | stacked |
| `T2a` | T1a        | `T1a`'s branch               | stacked |
| `T2b` | T1a        | `T1a`'s branch               | stacked |
| `T2c` | T2b        | `T2b`'s branch               | stacked |
| `T3a` | T2a        | `T2a`'s branch               | stacked |
| `T3b` | T2a, T2b   | `cadence/<slug>-t3b-join` (= integration + T2a + T2b) | join |
| `T3c` | T3a, T3b   | `cadence/<slug>-t3c-join` (= integration + T3a + T3b) | join |
| `T4a` | T3a        | `T3a`'s branch               | stacked |
| `T4b` | T4a        | `T4a`'s branch               | stacked |

### Which produces this branch/PR topology

Every arrow is *"this PR targets that base."* The plan PR is drawn dashed; the human
merges it into `main` last.

```mermaid
graph RL
  main([main])
  integ["cadence/&lt;slug&gt;-integration"]
  integ -. "plan PR (draft, merged LAST)" .-> main

  T0["T0"] --> integ
  T1a["T1a"] --> T0
  T1b["T1b"] --> T0
  T2a["T2a"] --> T1a
  T2b["T2b"] --> T1a
  T2c["T2c"] --> T2b
  T3a["T3a"] --> T2a
  J3b["t3b-join = integ + T2a + T2b"] --> integ
  T3b["T3b (2+ blockers)"] --> J3b
  J3c["t3c-join = integ + T3a + T3b"] --> integ
  T3c["T3c (2+ blockers)"] --> J3c
  T4a["T4a"] --> T3a
  T4b["T4b"] --> T4a
```

A join branch is plumbing, not a deliverable: it never gets a PR of its own, and it is
deleted once its blockers have all landed in integration (at which point that task's PR
is re-targeted straight at integration).

```mermaid
stateDiagram-v2
  [*] --> Built: all blockers' BRANCHES exist<br/>(merged or not) — cut integration,<br/>merge each blocker in, push
  Built --> Refreshed: a blocker's branch advanced
  Refreshed --> Built: task branch syncs with the refreshed join
  Built --> Retired: every blocker has merged into integration<br/>→ the join carries nothing unique
  Retired --> [*]: PR re-targeted to integration,<br/>join branch deleted
  note right of Built
    Cross-blocker conflicts are resolved
    here, once — and explained in the PR body.
  end note
```

Each task PR lands in integration as it goes green — merged by you, or by Cadence once
you've approved it — and then **you** merge the single plan PR into `main` at the end.

---

## `/cadence:plan`

Turn tasks into a wave schedule. **Plan-only** — it never implements or dispatches.

```
/cadence:plan <task list | Linear key | Jira key | path to plan doc>
```

**Input resolution:**

- *Empty* → prompts you for tasks.
- *Linear key* (e.g. `ABC-1234`) → fetches the issue, its sub-issues, and blocker links.
- *Jira key* (e.g. `PROJ-123`) → fetches the issue, sub-tasks, and link relations.
- *File path* → reads that plan doc.
- *Otherwise* → parses free-text / markdown.

**What it does:**

1. Normalizes tasks to stable IDs (`T1`, `T2`, …) with summaries and declared deps.
2. Deep codebase analysis — parallel `Explore` subagents compute each task's touch
   set. With `graphifyy` installed, the graph is refreshed once and subagents query
   it first (`graphify query/path/explain`) — deterministic dependency evidence at
   zero LLM cost, instead of exploratory file reading.
3. Builds the dependency graph (declared + producer→consumer + write-write conflict);
   graphify import/call edges, when present, are the preferred evidence.
4. Levels tasks into waves by topological sort; computes the critical path.
5. **Appends the exit-gate task** — the last task of every cycle, depending on all the
   others (see below).
6. Emits the cycle plan to `docs/plans/proposed/<YYYYMMDD-HHMM>-<slug>-<task-id>.md`
   (`<task-id>` = the source tracker key, or `cycle` for free-text), recording
   `Slug` / `Task-id` / timestamp in the metadata header.

Then it stops and presents the schedule. When in doubt about a conflict, it serializes.

**The exit gate — every cycle's last task, emitted by default.** Each task in a cycle is
verified against *its own base*. Nothing verifies the **union**: the interaction between
tasks built in parallel, and the suites that don't run per-PR at all. That is a
structural hole in per-PR CI, not a discipline problem — one cycle merged a migration
that failed on **any fresh database**, because the only suite that would have caught it
runs on a manual workflow input and was invisible to every task's gate.

So the plan's final task depends on **every** other task and:

- runs the repo's complete gate on the assembled cycle — lint, typecheck, unit,
  **integration**, **e2e / real-service legs**, plus any codegen or contract-drift check;
- proves the cycle's own end-to-end promise through **production code paths**, not mocks;
- owns the cycle-level acceptance criteria that no single task owns;
- touches **tests and harness only** — if proving the chain needs a production change,
  that's a finding to report for re-planning, because an exit gate that edits what it
  audits has stopped being a gate;
- states plainly what it *cannot* prove locally (an emulator that enforces nothing is a
  plumbing proof, not an enforcement proof — and saying so is the point).

If your source plan already ends with an equivalent verification phase, the planner
adopts it rather than adding a second one.

---

## `/cadence:ship`

Execute a cycle plan end to end.

```
/cadence:ship <path to a cycle-plan .md>   # empty → uses the plan in context, or run /cadence:plan first
```

It runs as a **thin top orchestrator** that delegates each task to its own agent. It does
not implement, monitor, or fix anything itself — it only schedules, gates, and re-arms.

1. **Preflight gate (blocking).** Verifies the **superpowers plugin is installed**
   (hard stop with install instructions if not), detects optional `graphifyy`,
   then verifies `gh` auth + account, the target repo, and any required MCP servers
   (the tracker's server must have write access if tasks are linked). Fails loud and
   stops if something's missing — nothing dispatches until the gate passes. The gate
   is re-verified only before dispatching *new* build work; pure monitor ticks skip
   the ceremony.
2. **Opens the run.** Creates the integration branch *as a worktree*, sweeps the plan/
   design docs off `main` and commits them there (leaving `main` clean), and opens the
   draft plan PR → `main`.
3. **Ticks.** Each wake-up it first runs **change detection** — one batched read-only
   GraphQL call over all the cycle's PRs, diffed against a stored snapshot — then a
   **flow audit** (why is each unfinished task not moving? anything "waiting for a
   merge" gets converted on the spot), then spawns exactly one agent per *idle active*
   task **that has something to do** and re-arms an **adaptive** `ScheduleWakeup` loop.
   A fully quiet tick costs one API call and zero agent spawns. It ends only when the
   plan PR is merged and every task is `done` / `failed`.
4. **Reports honestly, every turn.** Each PR's real state (draft *and why*, awaiting
   review, awaiting your decision, approved, merged) plus a **"needs you"** list —
   every open decision with the link where you answer it, any review loop parked after
   3 rounds, any failed task, and the plan PR once it's ready. If nothing needs you, it
   says so in one line.

---

## Execution model

Two levels, and agents are **re-spawned every tick** rather than kept alive — monitoring a
cycle can span days, and an agent lives only one turn. Continuity lives in the durable
worktree + task file, not in a long-running process.

```mermaid
flowchart TD
  W(["wake-up"]) --> CD["change detection<br/>ONE batched read-only GraphQL<br/>over every open PR, diffed vs snapshot"]
  CD --> FA["flow audit<br/>why is each unfinished task not advancing?"]
  FA --> Q{"held because another<br/>PR hasn't merged?"}
  Q -->|"yes — a defect"| CONV["convert it NOW<br/>build/refresh join · base-sync · re-target"]
  Q -->|no| G{"idle (agentInFlight = false)<br/>and something to do?"}
  CONV --> G
  G -->|"no — agent owns it,<br/>or parked on a human"| SKIP["skip"]
  G -->|yes| SP["spawn ONE agent for its next phase"]
  SP --> A1["spec<br/>(fuses into implement<br/>for trivial only)"]
  SP --> A2["implement"]
  SP --> A3["monitor<br/>(delta · readiness/merge guards ·<br/>base advanced · decision reminder)"]
  SP --> A4["cleanup"]
  A1 & A2 & A3 & A4 --> RPT
  SKIP --> RPT["turn report<br/>per-PR true state + 'needs you' list"]
  RPT --> RE["re-arm ScheduleWakeup<br/>adaptive: 180s hot → 30 min quiet"]
  RE -.-> W
```

**Idle-gating** is the core rule: act on a task only when it has no agent mid-flight. A
task whose agent is `specifying` / `implementing` / `fixing` is skipped so you never tick
a PR mid-round-trip. Only a settled `open` PR gets a monitor tick.

**Change detection** keeps quiet monitoring nearly free: each tick starts with one
batched read-only GraphQL call over all the cycle's open PRs (head SHA, `updatedAt`,
review decision, CI rollup, merge state), diffed against a snapshot in `run.json`. A
PR with no delta spawns **no** agent. And the wake-up interval itself **backs off**
— 180s while anything is hot, doubling per quiet tick up to 30 minutes while
everything is parked on humans; any activity snaps it back to 180s. Together these
cut multi-day monitoring cost by an order of magnitude versus fixed-interval,
always-spawn polling.

**Flow audit** is the anti-freeze check. Every tick, each unfinished task is labelled
with *why* it isn't advancing: dispatchable, agent in flight, awaiting human review,
awaiting a human decision, blocked by a failed dependency, or waiting for a blocker's
branch to appear. Those are all legitimate. **"Waiting for a merge" is not** — it's
treated as a defect and fixed the same tick by building or refreshing a join branch,
rebasing, or re-targeting the PR. A task stuck on the same non-dispatchable reason for
three consecutive ticks is recorded and surfaced, so a stalled cycle says so instead of
quietly sleeping.

Each per-task agent owns one durable git worktree and one descriptive branch
(`cadence/<slug>-t<id>-<task-slug>`), and is the **sole writer** of its own task file. It
advances its task exactly one step per tick and does all its own `gh` work.

---

## Task lifecycle

```mermaid
stateDiagram-v2
  [*] --> pending
  pending --> specifying: spec agent (Opus/high)
  specifying --> specified: complexity = low/medium/high
  specifying --> open: fused fast path — trivial only<br/>(same agent implements + opens PR)
  specified --> implementing: implement agent
  implementing --> open: PR opened
  open --> fixing: review / CI / conflict
  fixing --> open: fix pushed + verified reply
  open --> merged: you merge — or Cadence does,<br/>on your intact approval
  merged --> done: cleanup (worktree + branch removed)
  pending --> failed
  specifying --> failed
  implementing --> failed
  done --> [*]
  failed --> [*]
```

`specifying` / `implementing` / `fixing` are *in-flight* states — the orchestrator skips
them. `specified` and `open` are *settled, idle* states — the next tick acts.

`open` covers both draft and ready-for-review: the draft flag is re-evaluated against
the readiness checklist on every tick, and the PR un-drafts itself the moment it passes.

---

## Draft, readiness, and merging

**Cadence decides its own draft state. It will never ask you whether to mark PRs ready
for review** — that's a mechanical checklist, not a judgment call, and asking it (or
worse, reporting a cycle as "ready for review" while every PR sits in draft) is treated
as a bug.

A PR is a draft only while a reviewer would be wasting their time on it:

| Draft because… | Clears when… |
|---|---|
| an agent still has work in flight | the agent returns |
| local gate is red, **or CI isn't terminal-and-green on this exact head SHA** | every check reports on this SHA and passes |
| the complexity-scaled self-review hasn't run | it runs (`trivial` doesn't need one) |
| an **open blocking decision** is unanswered | you answer it |
| the PR body isn't written to standard | it is |

> **"No failing check" is not the CI test, and the difference matters.** An empty or
> not-yet-created check set has no failing check either, and *queued* is not *failing* —
> so that wording un-drafted two PRs in production onto code nothing had verified. The
> test is positive: checks reported on **this** head SHA, non-empty, all terminal, none
> failed. Otherwise the PR stays draft (`draftReason: ci_pending`) and the next tick
> un-drafts it once CI is genuinely done. A repo confirmed to have no CI at all is the
> only exemption, and it has to be confirmed rather than assumed.

Being **stacked on an unmerged base is not on that list** — a stacked PR is perfectly
reviewable, and merging it puts its code into its blocker's branch, which is exactly
where it belongs. The stacking is stated in words (`Stacked on #123 — merge after it`),
not hidden behind a draft flag.

```mermaid
stateDiagram-v2
  [*] --> Draft: PR opened
  Draft --> Ready: checklist passes
  Ready --> Draft: regressed
  Ready --> Approved: a HUMAN approves
  Draft --> Approved: approved while still draft
  Approved --> Ready: dismissed, superseded,<br/>or gone STALE
  Approved --> AwaitingBase: base = a parent's open PR,<br/>or a join branch
  AwaitingBase --> Approved: base landed / join retired
  Approved --> Merged: all guards hold →<br/>authorization posted, then merged
  Merged --> [*]: cleanup
```

*Regressed* = new in-flight work, a new blocking decision, or CI turning red — the PR
goes back to draft with a one-line comment saying which. *Stale* = the head changed in
substance since the approved commit; see the guards below.

### Approval-authorized auto-merge

Once you approve a task PR, waiting for you to also click **Merge** just parks finished
work. So your approval *is* the authorization: the task's own agent merges the PR into
its base — but only if every one of these still holds at merge time, re-checked in the
same tick:

| Guard | Why |
|---|---|
| a **human** approval exists | a bot approval never authorizes a merge on its own |
| the approval still stands | not dismissed, no later `CHANGES_REQUESTED` |
| **the approval still describes the code** | head is identical to the approved SHA, or differs only by a base-sync merge or a comment/doc/formatting-only edit — any logic, test, config, dependency, migration, or CI change makes it **stale** (and when in doubt, it's stale) |
| no open decision — blocking or not | you haven't been asked something that's still unanswered |
| every comment answered, every fixed thread resolved | nothing left hanging |
| CI fully green, cleanly mergeable | no failing/pending checks, no conflicts |
| it's a **task** PR | the plan PR → `main` is **never** auto-merged |
| its base is landable | merging a stacked PR into a parent branch whose PR is still open would smuggle unreviewed commits into that parent — so an approved stacked PR waits for its base to land (its dependents keep building on it meanwhile), and a join-based PR is re-targeted to integration first |

Before merging it posts the authorization on the PR — who approved, at which SHA, what
changed since, which guards passed — so the merge is auditable from the PR itself. If a
guard fails it doesn't merge and doesn't go quiet: it comments with the exact guard that
failed and re-requests review where that's the fix.

Set `approvalMergePolicy: "off"` in the run state (or just say so when you ship) if you'd
rather click the button yourself. Either way, **the plan PR into `main` is always yours.**

---

## When you merge, the others don't break

Merging a PR mid-cycle is the moment most likely to leave the rest conflicted, stale, and
showing a diff that has nothing to do with their scope. Cadence treats that as its job,
not yours:

- **It watches base branches, not just PRs.** When you merge, the *dependents'* PRs don't
  change at all — their `updatedAt` never moves — but their base ref does. Cadence
  snapshots every base ref's head, so a merge is a delta for every PR sitting on it.
- **A merge fans out in the same tick.** Every open dependent is brought current at once,
  in parallel — not one per wake-up over the next half hour. Any base move also resets
  the backoff: a merge you just made is never followed by a 30-minute silence.
- **`UNKNOWN` mergeability is treated as unresolved, not as "no news".** GitHub computes
  mergeability lazily and answers `UNKNOWN` right after a base moves; comparing
  `UNKNOWN` to `UNKNOWN` reads as "nothing changed", which is exactly how a conflicted PR
  used to sit unnoticed. It's now re-queried until it resolves, and settled locally with
  a dry-run merge if GitHub keeps stalling.
- **Conflicted PRs are top priority.** `DIRTY` / `BEHIND` / `CONFLICTING` gets an agent
  every tick until it's clean, ahead of everything else, and the PR goes back to draft
  meanwhile — a conflicted PR is not reviewable, and offering it for review wastes your
  time.
- **It merges the base in; it never force-pushes your open PR.** Your inline review
  comments stay anchored and your approval isn't dismissed by a rewrite.

### Why the diff didn't match the scope

The usual cause is a **squash-merged parent**. You squash-merge a stacked PR; GitHub
deletes its branch and silently re-targets the child at the grandparent — but the child's
branch still carries the parent's *original* commits. The same change now exists twice:
git conflicts, and the PR shows the parent's files as if they were the child's. A 3-file
task suddenly looks like a 40-file review.

Cadence handles that explicitly. It detects the silent re-target, resolves those
collisions **in the base's favour** (the parent's work already landed; the branch's copy
is a stale duplicate), and then **checks the scope**: `git diff origin/<base>...HEAD
--name-only` must contain only files this task legitimately touches. Foreign paths mean
the resolution went wrong — it's fixed and re-checked before anyone is asked to review.
The PR body states its scope **in words** ("touches `libs/storage/**` and its
registration; nothing else"), so a mismatch against GitHub's live file list is visible
immediately — and a diff that legitimately reaches further has to explain itself. The
count itself stays out of the prose: GitHub renders it live, and a number written into a
description is wrong one commit later.

---

## What the plan PR shows you

The integration branch's **plan PR** is the cycle's home page. Its body opens with the
plan itself, rendered as Mermaid — because a list of rows can't show you dependencies:

1. **Waves + dependencies** — what runs in parallel and what's waiting on what.
2. **Branch topology** — where each task's PR is based, so stacks and joins are visible.

Below them sits the **task → PR map** (`Task | What it does | PR | Base`), one row added
as each PR opens. GitHub renders each referenced PR's live state next to it, so that
single page answers "what is this cycle, and where is it?" without anything being
re-edited as work moves.

The diagrams are **structure, not status** — drawn once from the plan, redrawn only if
the plan itself changes (a task added, dropped, or re-based). Node labels follow the same
rule as everywhere else: task id + what it does + PR number, never a bare `T3`.

---

## Which PR is which task

A cycle opens five to a dozen PRs at once, so the task→PR mapping is stamped onto every
surface where a PR shows up — you should never have to ask:

- **The first line of every PR body** (both body sizes) is an identity header:
  ```
  **T2 · Wire the matcher into the inbound pipeline** — cycle `reply-followups` · plan PR #1200 · ABC-1234 · base: stacked on #1206 (adds the matcher) — merge after it
  ```
  Task id *and* what it does in plain words, the cycle, a link to the plan PR, the
  tracker key, and what it's based on. Land cold on any PR and you know what it is.
- **The plan PR carries the cycle map** — a table with one row per task, added when its
  PR opens. GitHub renders each referenced PR's live state beside it, so that one table
  answers "where is the cycle?" without the description ever being rewritten.
- **Every message Cadence writes** follows one rule: a task id never appears without its
  PR number and a plain description, and a PR number never appears without what it does.
  `T3` alone is meaningless; `#1208 (backfill existing correlations)` isn't.

Turn summaries render as a table — PR, task, what it does, real state — for the same
reason.

---

## The cycle report — evidence of how the run actually went

When a cycle ends, Cadence writes **`<runDir>/report.md`**: one self-contained file you
can read, paste into a chat, or hand to whoever maintains the tooling. Ask for it any
time mid-run with **`/cadence:report`** (it's marked `IN FLIGHT`).

It is built from **append-only event logs written as things happen** — `events/run.jsonl`
for the orchestrator and `events/<id>.jsonl` per task — because a run spans days and
sessions and nothing reliable can be reconstructed at the end. What it contains:

| Section | What's in it |
|---|---|
| **Outcome** | tasks planned/merged/failed, PRs merged (auto vs. by you), what needed you, what it cost |
| **Tasks** | per task: PR, complexity, outcome, spec→PR and PR→merged durations, review rounds, decisions |
| **What needed you** | every human touchpoint with **how long it waited** — decisions, approvals, parked reviewers |
| **What went wrong** | defects with evidence, **Cadence's own included**: stalls, `waiting-for-merge` conversions, re-drafts after a PR was marked ready, review loops parked at 3 rounds, model escalations, blocked auto-merge guards, decisions that shipped unresolved |
| **What went well** | fused fast paths, joins that unblocked early starts, one-round reviews, clean auto-merges |
| **Flow health / Cost** | joins, base syncs, conflicts, conflict latency, scope-check failures, stalls, re-drafts · agent spawns by kind and model, ticks, quiet ticks |
| **Timeline** | the merged event log, chronological, with quiet stretches collapsed |
| **Feedback for the maintainer** | a copy-pasteable block: what worked, what hurt, what was missing — with links |

Two rules keep it useful: **every claim anchors to a PR, comment URL, SHA, or timestamp**
(an unlogged metric reads `not captured` — never an estimate), and **it doesn't flatter
the run**. An empty "what went wrong" after a messy cycle is a broken report, not a clean
one. The file lives under `.cadence/`, which is gitignored — it's yours, not the repo's.

### Where the files are, and when you'll hear about it

You never have to hunt for any of it:

- **At run open**, Cadence prints the lot once — the run directory (absolute), the plan
  doc, the integration branch and plan PR, and the report path.
- **Every turn afterwards** carries a one-line footer:
  ```
  Run: /path/to/repo/.cadence/cycles/20260706-1200-a1b2c3-<slug>-cycle · report: …/report.md (/cadence:report to refresh) · plan: docs/plans/proposed/… · integration: cadence/<slug>-integration (plan PR #1200)
  ```
  It says the report path even before the file exists — so you know it's one command
  away rather than something that only appears at the end.
- **Whenever the report is written or refreshed**, the path is printed again, and the
  final summary *leads* with it.

**Notifications are deliberately rare.** If your session has desktop/phone notifications
available, Cadence sends **at most one per turn**, and only when something genuinely
warrants pulling you back:

| Notified | Not notified |
|---|---|
| the cycle finished (with the report path) | a PR opened |
| a **new** blocking decision needs your answer | CI went green |
| the plan PR is ready for your merge | a review was answered |
| a task failed | a base was synced, a quiet tick passed |

Each item notifies **once, on the transition** — a decision that's been waiting since
yesterday doesn't ping you every 30 minutes; it just stays in the "needs you" list.

### Closing the loop: the report is how Cadence evolves

The report isn't just a post-mortem for your team — it's the input that improves the
plugin. After a cycle, bring it to a Claude Code session in the
[marketplace repo](https://github.com/hugo-hsbtech/hsb-plugin-marketplace) — paste the
report, hand over the file, or point at the run dir:

```
/cadence:report                      # in your project — renders <runDir>/report.md
# then, in the marketplace repo:
"here's the report from my last cycle"  + paste it (or give the path)
```

What happens then is **an interactive session, not a silent patch**:

1. **Findings are extracted from your evidence** — each one traced from the symptom to
   the exact rule in the plugin that produced it, and classed as a behavior defect, a
   missing capability, a documentation gap, or *not the plugin's fault* (said plainly).
2. **You're asked what to do** — which findings to take this round, which approach where
   there's more than one sensible fix, and explicit confirmation before anything touches
   a safety invariant (merge policy, draft semantics, `main` safety). A report never
   silently rewrites how Cadence behaves.
3. **The plan is shown before the edits happen**, so you can redirect it cheaply.
4. **Changes are applied, versioned, and tagged**, and the round is recorded in
   `docs/feedback/<date>-<slug>.md` — including **what was deliberately not changed and
   why**, so your next cycle's report is directly comparable to this one.
5. **You get a per-finding answer**: fixed (and where), declined (and the reasoning), or
   deferred (and what evidence would settle it next time).

That's the loop this whole reporting system exists for: run a cycle → collect evidence →
decide together what to change → ship a new version → run the next cycle against it.

---

## Open decisions — questions you can actually answer

Cadence is autonomous about *process* and honest about *intent*. Anything it can settle
from the code, the plan, or repo convention it settles itself, records in the PR's
decision log with a roll-back note, and moves on.

But some questions can't be settled that way: which behavior you actually want, a policy
or business tradeoff, contradictory acceptance criteria, an irreversible migration, a
security tradeoff. Those used to become a quiet default buried in a log — and sometimes
shipped with the question never really asked. Now each one becomes an **open decision**:

1. It keeps building with a provisional default, so nothing stalls.
2. It posts the question on the PR — numbered `D1`, `D2`, with 2–4 concrete options,
   what's in effect right now, the blast radius, and how to answer (`reply D1: B`).
3. It pins the question at the top of the PR body, linked to that comment.
4. It requests your review so it lands in your queue, and comments on the linked issue.
5. If it's **blocking**, the PR stays a draft and cannot be auto-merged until answered.
6. It repeats in the **"needs you"** list of every run summary, with the answer link.

```mermaid
sequenceDiagram
  autonumber
  participant A as task agent
  participant PR as its PR
  participant S as run summary
  participant You as you

  A->>A: hits a choice it can't settle on the merits
  A->>A: keeps building with a provisional default
  A->>PR: posts D1 — options, default in effect,<br/>blast radius, how to answer
  A->>PR: pins it atop the body · requests your review
  Note over PR: blocking → PR stays draft,<br/>auto-merge disqualified
  A->>S: adds D1 to the "needs you" list (with link)
  S-->>You: every turn, until answered
  You->>PR: "D1: B"
  A->>A: implements B if it differs from the default
  A->>PR: replies with the commit SHA · resolves the thread ·<br/>strikes the line in the body
  A->>A: re-runs readiness → un-drafts if D1 was the last blocker
```

When you answer — even tersely — it implements your answer if it differs from the
default, replies with the commit, resolves the thread, strikes the line from the PR body,
and re-runs the readiness checklist (clearing the last blocking decision is usually what
makes a PR ready). One reminder is posted if a blocking decision goes stale; after that
it lives in the summary rather than nagging the PR.

If you merge a PR anyway with a decision still open, it isn't lost: Cadence comments on
the merged PR naming the default that therefore shipped and how to change it, and carries
it into the final run summary as a follow-up.

---

## Anatomy of a Cadence PR

Every PR is written **for a human who has not been following the cycle** — didactic,
self-contained, and sized to the task's complexity.

A real high-complexity Cadence PR — note the embedded architecture diagram, the numbered
**UAT** with exact commands, and the **Decision log** capturing each autonomous choice:

![Example of a Cadence-generated PR body: architecture diagram, UAT checklist, and decision log](assets/example-pr.jpeg)

A rich task gets the full body:

- **⚠️ Open decisions** — *first, whenever any exist*: each numbered question, what's in
  effect meanwhile, and a link to the comment where you answer it. The only section kept
  up to date after the PR opens.
- **What & why** — plain-language summary of the change and its purpose.
- **Architecture** — one or more **Mermaid diagrams** of the data/flow the change adds.
- **UAT** — a numbered checklist of acceptance tests with the *exact* commands to run
  (lint, type-check, targeted tests, file-existence assertions) and the expected result.
- **Decision log** — every non-trivial autonomous choice as
  `{decision, chosen, alternatives, why, howToRollback}`.
- **Verification** — the gate that was actually run, with output.

```mermaid
flowchart TD
  PR["Cadence PR body"] --> OD["⚠️ Open decisions (if any)"]
  PR --> W["What & why"]
  PR --> M["Mermaid architecture diagram(s)"]
  PR --> U["UAT — numbered, runnable checks"]
  PR --> DL["Decision log"]
  PR --> V["Verification (gate output)"]
```

**Durable, not volatile.** A PR body is written once and read for days, so it never
restates what GitHub already renders live and the next commit invalidates — no file
counts, no "42 tests passing", no "CI green", no review or merge state. It carries
*intent*: what changed and why, scope **in words**, the commands to verify (not their
results), decisions and how to roll them back, risks. Events with their reasons are
welcome, because history doesn't rot ("#37 merged into the base and renamed the tables;
the conflict was resolved keeping both intents"), as are self-expiring conditions ("built
on #35; until it merges, its files appear in this diff too"). The test applied to every
sentence: *would one more commit make this wrong?* If yes it becomes a comment —
timestamped, reading as an event — not part of the description. The one section kept
deliberately current is **⚠️ Open decisions**.

**Scaled to complexity:** a `trivial` / `low` one-file change gets a few sentences — no
Mermaid, no full template. Only `high` (and rich `medium`) tasks get the full treatment
above. Siblings are always referenced by **PR number + one-line description**, never a
bare task id. A PR opens as a **draft** while it isn't reviewable yet (agent in flight,
red gate/CI, self-review not run, unwritten body, unanswered blocking decision) and
un-drafts itself as soon as that clears — see
[Draft, readiness, and merging](#draft-readiness-and-merging).

---

## Models & complexity

The model is chosen by **what the agent is doing**, and each task's `complexity` is an
*output of the spec phase* — not assigned up front.

| Phase | What it does | Model + effort |
|---|---|---|
| **spec** | verifies + extends the plan's brief, *decides `complexity`*; **implements in the same invocation when `trivial`** | **Opus, high** — always |
| **implement** — `high` | TDD build of the most complex tasks | Opus, medium |
| **implement** — `medium` | TDD build of lighter tasks | Sonnet |
| **implement** — `low` | TDD build of a small, well-understood change — **always its own agent** | Sonnet, low |
| **implement** — `trivial` | absorbed by the fused spec agent; spawned separately only to resume an interrupted run | Sonnet, low |
| **monitor / fix / cleanup** | read PR state, reply, small fixes, teardown | Sonnet, low |

> *Think on Opus, do routine work on Sonnet.* Analysis is never run on a cheap model; the
> whole cycle is never parked on Opus "to be safe."

Two efficiency rules shape the spec phase. It **consumes the planner's context brief**
(touch set + requirements, already produced by Opus-tier analysis) — verifying it
against current code rather than re-deriving it, using graphify queries when the graph
exists, and escalating to sub-agents only on real drift. And when it lands on
`trivial`, it **fuses straight into implementation** — one agent spawn instead of two,
for a change too small to be worth re-spawning over.

> **Why fusing stops at `trivial`.** One invocation is one model, and spec always runs
> on Opus/high — so anything fused is *implemented* on Opus whatever its complexity
> says. While `low` fused too, the cheapest tasks in a cycle ran on the most expensive
> model while `medium` ran on Sonnet: the cost curve inverted, and cycles ran nearly
> all-Opus in practice. `low` now stops at `specified` and gets its own Sonnet/low
> implement agent, so the tier in the table above is the tier you actually pay for.

**Complexity tiers** — `high | medium | low | trivial`. `trivial` means *no logic or
behavior change* (a typo, a lint/format fix, a comment/doc edit).

**Pre-push self-review gate.** After the green lint/format/tests gate and *before* the PR
is pushed, the implement agent reviews its own **branch diff** (never the whole repo),
scaled to complexity:

| complexity | pre-push review |
|---|---|
| `trivial` | **skipped** — the gate is the whole bar (keep quick fixes quick) |
| `low` / `medium` | `/code-review low` |
| `high` | `/code-review high` |

Findings are judged, not blindly obeyed; real ones are fixed and the gate re-run. The
self-review runs **exactly once** — after fixes, only the lint/format/tests gate is
re-run, never a second `/code-review`. (A review at this depth almost always finds
*something* new, so re-reviewing after every fix would loop forever and the task would
never open its PR.)

---

## Reviews: judge before you act

Cadence treats every review comment, CI failure, and conflict as a *suggestion to
evaluate on the merits* — never a command:

- **Agree** → make the change.
- **Better alternative** → do it differently, and say why.
- **Wrong / out of scope** → decline, with a reasoned reply.
- **Ambiguous** → ask.

**No silent fixes.** Every change made in response to a comment/CI/conflict must get a
real, *verified-posted* `gh` reply (URL captured) before it counts as handled. Agreed-and-
fixed items also resolve their thread and re-request the reviewer. This is separate from
the pre-push self-review above — that one runs before the PR exists.

**Bounded fix rounds (review convergence).** An automated reviewer re-reviews every push
and usually finds *something* new each time, so fix → re-request → new review could churn
forever. Cadence caps it at **3 fix rounds per reviewer** (tracked per task in
`reviewerFixRounds`): after that, the agent stops re-requesting that reviewer, posts one
summary comment (what was fixed, what was declined and why), and parks the remaining
findings for the human — the PR goes quiet and the adaptive backoff takes over. The cap
is per reviewer (humans and other reviewers are unaffected) and never blocks fixing
genuinely broken code — red CI, conflicts, and real bugs are always fixed.

---

## Red-team security stage (opt-in)

**Off by default.** When you turn it on, Cadence adds one more per-task agent that
runs a **static security audit of each task's own PR diff** and routes what it finds
into the same review-and-fix loop every other comment goes through. It never runs your
code, never touches a third-party system, and never pushes to the branch — it audits
the code the cycle is building and posts findings.

**Turning it on.** The planner records the choice in the cycle-plan header:

```
**Red-team:** on        # whole cycle (default is off)
```

and any single task can override the cycle default in its per-task brief
(`redteam: true` / `redteam: false`). When the stage is on for a run, the executor's
preflight gate additionally requires the [`claude-red`](https://github.com/SnailSploit/Claude-Red)
skills to be installed (see [Requirements](#requirements)); when it is off, nothing
changes and no new dependency is checked.

**What it does, per task.** Once a task's PR is open and ready (not draft) on the
integration base, a red-team agent — **Opus, high effort** — reads the diff with
`gh pr diff`, matches each surface to the relevant `claude-red` skill (SQL → injection,
outbound fetch → SSRF, a new endpoint → broken-auth / mass-assignment, tokens →
JWT/OAuth, deserialization, templating → SSTI, file paths / object ids → traversal /
IDOR, crypto, CI/CD config, dependency manifests → supply-chain), and traces each
untrusted input to its sink to decide whether an attacker-reachable weakness is
*introduced by this diff*. It posts **exactly one `COMMENT`-type review** — because
Cadence and the PR share one GitHub identity, it structurally cannot `APPROVE` or
`REQUEST_CHANGES` its own PR — with each finding as an inline thread carrying severity,
vuln class, the attack path, a remediation, and the diff line it cites. It runs once
per task head and re-audits only when later commits add in-scope logic.

**How findings gate the merge.** A `high` or `critical` finding blocks the task's
auto-merge until its thread is either **fixed and resolved** (the task agent judges it,
patches, replies with proof, resolves the thread — same discipline as any review
comment) or **dismissed with a reason** (a reply explaining why it is a false positive,
then resolving on that stated basis). `medium` and `low` findings are advisory and
never block. Nothing is ever resolved silently.

**What it is not.** This is a static diff audit, not a penetration test. The cycle
report's **Security** section says so in as many words, so a clean run is never read as
a security guarantee.

---

## State model

Run state lives under `.cadence/cycles/<YYYYMMDD-HHMM>-<6char-hash>-<slug>-cycle/`. Add
`.cadence/` to the target repo's `.gitignore` — cycle state is never committed. It's a
*directory*, not one file, because parallel agents would clobber shared JSON. Ownership is
strict:

| File | Sole writer | Holds |
|---|---|---|
| `run.json` | the **orchestrator** | roster, wave schedule, preflight gate, integration/plan-PR pointers, `prTitlePattern`, `modelPolicy`, `agentInFlight` flags, `prSnapshot` (change-detection baselines), `monitorBackoff` (adaptive interval), `approvalMergePolicy`, `attention` (what needs you), `stalls`, `unresolvedDecisions` |
| `events/run.jsonl` · `events/<id>.jsonl` | the orchestrator · each task agent | append-only evidence logs the cycle report is rendered from |
| `report.md` | rendered on demand | the cycle report — outcome, what needed you, what went wrong, cost, timeline |
| `tasks/<id>.json` | that **task's agent** | its status, branch (+ `joinBranch` when it has 2+ blockers), worktree, PR number, `isDraft`/`draftReason`, `pendingDecisions`, `approvals` (with the approved SHA), `autoMerge`, `answeredComments` (with `replyUrl` proof), and `decisionLog` |

Full schema and field notes:
[`skills/cadence-executor/references/execution-state.md`](skills/cadence-executor/references/execution-state.md).

---

## Safety invariants

These never bend:

- **Never pushes or commits to `main`.** All work is on per-task branches and the
  integration branch.
- **Never merges the plan PR into `main`.** That gate is always yours — there is no
  policy, approval, or setting that hands it over.
- **Merges a task PR only on a live human authorization.** Either your approving review
  with every guard intact (approval not superseded, not stale against the code, no open
  decision, all comments answered, CI green, cleanly mergeable), or an explicit scoped
  grant you gave the run. Never a bot approval alone, and never to end a disagreement.
- **Never merges silently.** Every auto-merge posts its authorization on the PR first —
  who approved, at which SHA, what changed since, which guards passed.
- **Never ships a pending question silently.** Anything it can't settle becomes an open
  decision: posted answerably on the PR, blocking readiness and auto-merge, and repeated
  in every run summary until you answer it.
- **One agent and one PR per task.** Tasks are never combined onto a shared branch/PR.
- **Never freezes on a merge.** Dependencies are expressed by PR base — stacked, joined,
  or integration — and the flow audit converts any "waiting for a merge" every tick.
- **The plan PR merges last**, into `main`, by a human.
- **Monitoring uses only the in-session `ScheduleWakeup` loop** — never cron or any
  external/paid scheduler. The loop is adaptive (backs off while quiet) but never
  stops while a PR is open.
- **The orchestrator's own GitHub access is read-only change detection.** All triage,
  replies, pushes, and judgments happen inside per-task agents.

---

## Tracker integration

When tasks carry Linear / Jira / GitHub Issue keys, Cadence mirrors status into the
tracker as it runs — `In Progress` when a task starts, `In Review` when its PR opens,
`Done` on merge, `Blocked` if its gate can't go green. The tracker's MCP server is
*required* (with write access) for a linked run and is checked at the preflight gate.

---

## FAQ

**Does it merge anything for me?** A **task** PR, yes — but only after *you* approve it,
and only while that approval still stands and still describes the code (see
[the guards](#approval-authorized-auto-merge)). The **plan PR into `main` is never
merged for you**, under any setting. Prefer clicking every button yourself? Set
`approvalMergePolicy: "off"`.

**I upgraded Cadence mid-run — did the rules change under my cycle?** No. A run pins its
policy at open: `run.json` records the version it started under and an explicit merge
policy, and a re-entering `/cadence:ship` honours *that*, not whatever the newly-installed
version defaults to. A cycle that began under "merges are human-only" stays human-only
until **you** say otherwise — you'll see a one-line note about the version skew, and can
opt in with "adopt the new policy". What *does* apply immediately is everything
mechanical — better conflict detection, cheaper ticks, richer reports — because none of
it changes something you were told. If you're ever unsure which policy a run is on, the
run-open announcement stated it, and `run.json.approvalMergePolicy` is the answer.

**I approved a PR, then it pushed a commit — will it still merge?** Only if that commit
was a base-sync merge or a comment/doc/formatting-only edit. Any change to logic, tests,
config, dependencies, migrations, or CI makes your approval **stale**: it won't merge,
it says so on the PR, and it re-requests your review. When it can't tell, it treats the
approval as stale.

**What if two tasks touch the same file?** The planner detects the write-write conflict
from the touch sets and serializes them across waves instead of running them in parallel.

**A blocker's PR isn't merged yet — is its dependent stuck?** No. Dependents start as
soon as the blocker's *branch* exists: one blocker → the dependent stacks its PR on that
branch; several blockers → it builds a **join branch** carrying all of them and works on
top of that. Both merge their bases in as those advance. Cadence flows, it doesn't gate on merges
— and the per-tick flow audit treats "waiting for a merge" as a defect to fix, not a
state to sit in.

**Everything is a draft and nothing is reviewable — why?** That shouldn't happen any
more. Draft now means *not reviewable yet* (agent working, red CI, self-review not run,
unwritten body, unanswered blocking decision) — being stacked on an unmerged base no
longer keeps a PR hidden. Each PR un-drafts itself the moment its checklist passes, and
the run summary always reports each PR's real state instead of a blanket "ready".

**Will it ask me to mark PRs ready for review?** No. That's its call, from a fixed
checklist, and asking you would be a bug. What it *will* ask — asynchronously, on the PR
— is a genuine **open decision** it can't settle: a product or policy question, with
options and a default already in effect, plus the link where you answer it. Those show
up in the "needs you" list of every summary.

**Where did my plan docs go?** Onto the integration branch. When the run opens, Cadence
sweeps the cycle's generated docs off your `main` working tree and commits them on the
integration branch, leaving `main` clean.

**Can I edit the plan before shipping?** Yes — that's the point of the file hand-off.
Edit the cycle-plan doc, then run `/cadence:ship` on it.

**It stopped at preflight.** A required precondition failed — most often the
**superpowers plugin isn't installed**, `gh` auth is missing/wrong-account, or a
linked tracker's MCP server is unauthenticated. Fix exactly what it named and re-run
`/cadence:ship <plan>`.

**Do I need graphifyy?** No — it's optional. With it, planner and spec analysis query
a local code graph (cheaper, deterministic dependency evidence); without it, they read
files the classic way. Install with `uv tool install graphifyy` if you want faster,
cheaper cycles.

**Why did the wake-ups slow down overnight?** By design. The monitor loop backs off
(180s → up to 30 min) while nothing changes, and quiet ticks spawn no agents — that's
what keeps a multi-day cycle affordable. Any comment, CI result, push, or merge snaps
it back to 180s on the next tick.

---

## Glossary

| Term | Meaning |
|---|---|
| **Touch set** | files a task creates / edits / reads / shares, from real codebase analysis |
| **Wave** | a topological level — tasks safe to run concurrently |
| **Critical path** | the longest dependency chain; the floor on wall-clock time |
| **Integration branch** | `cadence/<slug>-integration`; the convergence point + plan-doc home |
| **Plan PR** | the draft PR from the integration branch → `main`, merged last by a human |
| **Stacked PR** | a task PR based on its single blocker's branch |
| **Join branch** | `cadence/<slug>-t<id>-join` — integration + every blocker's branch, the synthetic base that lets a multi-blocker task start immediately; retired once its blockers land |
| **Flow audit** | the per-tick check that no task is stalled "waiting for a merge" |
| **Open decision** | a question only a human can answer, posted answerably on the PR; blocks readiness and auto-merge until resolved |
| **Readiness checklist** | the six conditions that decide draft vs. ready — Cadence's call, never a question to the user |
| **Approval-authorized auto-merge** | a human approval on a task PR authorizes its agent to merge it, while every guard still holds |
| **Identity header** | the first line of every PR body: task id + what it does + cycle + plan PR + base |
| **Cycle report** | `<runDir>/report.md` — the run's evidence file; `/cadence:report` renders it any time |
| **Base sync** | merging an advanced base into a task branch (never a rebase, never a force-push on an open PR) |
| **Scope check** | `git diff origin/<base>...HEAD` after a sync must show only this task's files |
| **Prep bundle** | one task holding several small same-class scopes (`docs` / `config` / `schema`), so trivial work costs one PR instead of five |
| **Idle-gating** | acting on a task only when it has no agent in flight |
| **Complexity** | `high / medium / low / trivial`; set by the spec phase; drives model + review depth |
| **Change detection** | one batched read-only GraphQL snapshot per tick; no delta → no agent spawned |
| **Fused fast path** | a spec agent that finds `trivial` implements + opens the PR in the same invocation (only `trivial` — fusing anything larger forfeits its model tier) |
| **Quiet tick** | a tick with no deltas, spawns, or in-flight agents; doubles the wake-up interval (max 30 min) |

---

*Part of the [`hsb`](../../README.md) marketplace. This document is the deep-dive
reference for Cadence; the skill files under `skills/` are the source of truth for
behavior.*
