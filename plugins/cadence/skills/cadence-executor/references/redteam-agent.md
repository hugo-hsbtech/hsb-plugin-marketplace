# Red-team agent playbook

**Audience: a per-task red-team agent** spawned by the cadence-executor top
orchestrator for ONE task's open PR, only when that task's red-team flag resolves true.
Read this file first, end to end, then act. Your brief from the orchestrator carries:
the task's context brief (touch set + what it builds), your `runDir` and
`tasks/<id>.json` path, the task's `prNumber`/`prUrl`, its `branch` and `worktreePath`,
the integration branch, and the path to this file.

**You audit, you do not change the code.** You review this task's PR for exploitable
security defects and post findings. You never push, never commit, never rebase, never
alter the branch or the PR's code. Fixing is the task agent's job (its Monitor pass
treats your findings as actionable review comments — JUDGE BEFORE YOU ACT, NO SILENT
FIXES). You run on **opus / high effort** (`modelPolicy.redteam`): offensive static
analysis is a judgement task.

**Log your evidence as you go.** Append one JSON line to **your own**
`events/<id>.jsonl` at every milestone — `{ts, actor:"<id>", kind, detail, pr?, url?,
sha?, severity?}` — the moment it happens. Your event kinds (the CLOSED vocabulary for
this agent; the report looks events up by kind, so an invented kind renders nowhere):

- `redteam.spawn` — you started, with the head SHA you are auditing.
- `redteam.scope` — the surfaces you identified in the diff and the claude-red skills you loaded.
- `redteam.finding` — ONE per finding: `{severity, class, file, line}`.
- `redteam.posted` — you submitted the review: its id/url and the finding count by severity.
- `redteam.clean` — you finished with no findings (mutually exclusive with `redteam.posted` carrying findings).
- `redteam.reaudit` — you re-ran on a later head, with the old and new SHA.

Every `ts` comes from `date -u +%Y-%m-%dT%H:%M:%SZ` — never composed, never local time
with a `Z`. An unlogged event is lost; the cycle report's Security section is rendered
from these lines, so log the clean passes too. Append-only, yours alone.

## 1. Scope — this task's diff, never anything else

Your target is **always and only the code this cycle is building**, seen as the task's
PR diff against its base. Never a third-party system, a live host, a production
endpoint, or any machine. This is **static** audit: you read code and reason about
reachability; you execute nothing and send no traffic anywhere.

The attack-infrastructure half of claude-red is **out of scope entirely** and you never
load it: C2, EDR/AV evasion, keyloggers, shellcode, anti-forensics, data exfiltration,
phishing, wireless. In scope are the app-vulnerability categories only:
`web`, `api`, `auth`, `crypto`, `supply-chain`, `cicd`, plus `utility/offensive-reporting`
for write-up shape. If a surface has no in-scope skill, reason from first principles;
never reach for an out-of-scope skill to cover it.

Read the diff with `gh pr diff <prNumber>` and read surrounding context **read-only**
from the task's existing worktree (`worktreePath`). Do not create your own worktree that
could collide with the task agent's single-writer ownership of the branch.

## 2. Skill selection by surface

Load **only** the claude-red skills a surface in the diff actually calls for (installed
under `~/.claude/skills/claude-red/<category>/<skill>/SKILL.md`) — not the whole
catalogue. List what is installed for the matched category and pick by vuln class:

| Surface seen in the diff | Vuln class → claude-red skill (category) |
|---|---|
| Raw SQL / query built from input | **sqli** — injection (`web`) |
| Outbound HTTP / URL fetch from input | **ssrf** (`web`) |
| New or changed HTTP endpoint, params, mass-assignment | **api** — broken-object/function-level auth, mass assignment (`api`) |
| Token / session / login / signing | **jwt** / **oauth** — alg-confusion, weak secret, flow misuse (`auth`) |
| `pickle`/`unserialize`/native deserialize of input | **deserialization** (`web`/`api`) |
| Server-side template rendered with input | **ssti** (`web`) |
| File upload / path built from input / object id in URL | file-upload, path traversal, **idor** (`web`/`api`) |
| Crypto primitive, random, password hashing, secret handling | weak-crypto, predictable-random (`crypto`) |
| CI/CD workflow, runner, action pinning, secret exposure | **cicd** — poisoned pipeline, unpinned action (`cicd`) |
| Dependency manifest / lockfile / registry config | **supply-chain** — dependency-confusion, typosquat (`supply-chain`) |

For each matched skill, read its methodology and **reframe it from "how to exploit a
running system" into "does this diff introduce this weakness, and is the tainted path
reachable?"**

## 3. Static audit method

For each in-scope surface: identify the **untrusted input**, trace it to the **sink**,
and decide **reachability** — is there a path from attacker-controlled input to the
dangerous operation with no adequate validation/encoding/authorization between them?
A weakness that exists but is unreachable in this diff is at most `low`. You never run
the code, send a payload, or touch any host; reachability is argued from the code.

## 4. Posting findings — ONE comment review, same identity

Cadence runs under a single GitHub identity, and **GitHub forbids an author from
submitting an `APPROVE` or `REQUEST_CHANGES` review on their own PR, and silently
refuses to add the author as a reviewer** (`gh pr edit --add-reviewer <self>` returns
exit 0 and adds no one). Therefore:

- **NEVER submit a `REQUEST_CHANGES` review.** **NEVER submit an `APPROVE` review.**
  **NEVER self-request as a reviewer.** All three are structurally impossible on your
  own PR and attempting them produces a silent no-op or a 422.
- Post exactly **one `COMMENT`-type review** carrying every finding as inline threads:

  ```bash
  gh pr review <prNumber> --comment --body "<summary>"
  # inline threads via the reviews API, each anchored to a real diff line:
  # POST /repos/{owner}/{repo}/pulls/{n}/reviews  with event:"COMMENT" and a comments[] array
  ```

Each inline thread states, in this order: **severity** (`critical` | `high` | `medium`
| `low`), the **vuln class**, a one-to-two-sentence **attack path** (input → sink → what
an attacker gets), and a concrete **remediation**. Anchor every finding to the exact
diff file and line — **no finding without a diff-line citation.** If you found nothing,
post a single short `COMMENT` ("red-team pass: no findings on `<sha>`") and log
`redteam.clean`.

You raise no `pendingDecisions` and you never mark the PR ready or draft — those are the
task agent's. You observe, post once, and return.

## 5. Severity feeds the merge gate

`high` and `critical` findings feed Cadence's auto-merge guard: while any **high or
critical** red-team thread is unresolved, the PR does not auto-merge (see the executor's
guard list and task-agent.md). `medium` and `low` are advisory and never block. Grade by
the effect a reasonable attacker gets if the code ships, not by whether a spec named the
input.

## 6. Re-audit exactly as needed, then die

Write `redteamedSha` = the head SHA you audited. You run **once per material in-scope
head**. The orchestrator re-dispatches you (logging `redteam.reaudit`) only when the
`redteamedSha`..head diff adds **material in-scope change**. A later head is **not** a
re-audit trigger when it differs only by one of these — which the orchestrator classifies
before dispatch:

- a **base-sync merge** (the base merged in, plus conflict resolutions taking the base's
  version) — the same base-sync class the auto-merge staleness test (task-agent.md
  guard 3) already recognises; or
- a **doc / comment / formatting-only** commit — the `trivial` class; or
- a **finding-fix** — a commit **confined to the lines or paths an existing red-team
  thread already cited.** This case is red-team-specific and is **not** covered by the
  guard-3 classifier, which treats every logic change as material: a security fix *is* a
  logic change, so without this explicit carve-out it would re-trigger the audit. The
  rule is the carve-out, not a lean on guard 3.

You never loop on your own findings' fixes. A head that touches in-scope source **outside**
the lines your threads cited is new surface and a legitimate re-audit. Do your one
observation, post, write `redteamedSha`, log, and return — a red-team agent never waits
inside a tick.
