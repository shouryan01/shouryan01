# Personal skills workflow: short alignment up front, evidence-based verification at the end

Add a `skills/` folder to `shouryan01/shouryan01`. One command installs it globally for every agent (Antigravity, Claude Code, Codex, Cursor). One entry skill, `ship`, runs the whole flow and loads the other skills only when a step needs them.

## Where I disagree with the brief

I read all seven repos at their latest commit: mattpocock/skills, backnotprop/pstack (a mirror of cursor/plugins/pstack), obra/superpowers, addyosmani/agent-skills, github/spec-kit and Fission-AI/OpenSpec. Short version: **use the ideas from grill-me and pstack, but don't adopt either one wholesale.**

| | Verdict | Why |
|---|---|---|
| **grill-me** | ❌ Not as the default. ✅ Keep `grilling` as an opt-in deep mode | `grill-me` is a one-line wrapper around `grilling`, and `grilling` has **no question limit**. It stops only when "every branch of the design tree" has been visited, which is why you got 40+ questions. `grill-with-docs` also runs `domain-modeling`, which writes GLOSSARY and ADR files. That's too much overhead for side projects. On top of that, Antigravity already has a built-in `/grill-me`, so the name would clash. |
| **pstack as a whole** | ❌ Too expensive | The entry skill, `poteto-mode`, is about **12k words** with its playbooks. It hands work to `arena`, `swarm` and `interrogate`, which run several subagents in separate git worktrees. It's built for Cursor teams that run agents for hours, not for a solo developer watching cost. |
| **4 pstack skills** | ✅ Copy as-is | `tdd` (bug-fix TDD that **skips the test when it would be expensive**), `create-verification-skill` + `maintain-verification-skill` (set up once per project, then every later verification is cheap: this is pstack's real advantage), and `correct` (turns repeated mistakes into lint/type checks). None of them depend on other pstack skills. |
| **Superpowers** | ❌ Don't install. Borrow its "no claims without evidence" rule | `using-superpowers` loads at session start and says to invoke a skill if there is "even a 1% chance" one applies. That adds tokens to every turn. `brainstorming` is about 4.6k words and `subagent-driven-development` about 7.7k. |
| **Osmani agent-skills** | ❌ Don't install. Borrow ideas | Good engineering habits, but most skills are 2–3.7k words. `interview-me` asks one question at a time until it is 95% confident, which is the same fatigue problem in a slower form. |
| **spec-kit** | ❌ Too much process. Borrow 2 ideas | It's a CLI that scaffolds a constitution, spec, plan, tasks and checklists. Two ideas worth taking: **`/clarify` allows "maximum 5 questions across the whole session"**, and the **constitution**. You already have one: your `standards/` folder. |
| **OpenSpec** | ❌ Too much process | Its skills need the `openspec` CLI plus `specs/` and `changes/` folders with delta specs and archiving. That's useful for teams that maintain long-lived specs, but overkill for side projects. |

Every upstream repo is MIT-licensed, so copying is fine as long as the license notice comes along.

## How the flow works

```mermaid
flowchart TD
    U["/ship &lt;task&gt;"] --> S{"Size the task"}
    S -->|trivial| B
    S -->|bug| A1["align (light): restate + repro"]
    S -->|feature| A["align: 1 round, max 5 Qs, rest = stated assumptions"]
    S -->|new project| AD["align, offer deep mode → grilling"]
    A1 --> T{"Cheap test target?"}
    T -->|yes| TDD["tdd (pstack)"]
    T -->|no / unexplained| DB["diagnosing-bugs (Matt)"]
    A --> P["Plan in chat: acceptance checks + vertical slices"]
    AD --> STD["Read your standards → scaffold"] --> CVS["create-verification-skill (one-time)"] --> P
    P --> B["Build slice by slice, narrowest check after each"]
    TDD --> V
    DB --> V
    B --> V["verify: L1 checks → L2 acceptance → L3 drive real app → L4 fresh-eyes (big diffs)"]
    V -->|fail| B
    V -->|pass| F["Commit + report with evidence"]
    F -.->|"same correction twice"| C["correct (pstack)"]
    F -.->|"long session / pausing"| H["handoff (Matt)"]
```

**How cost stays low:**
- On the default path the agent only loads `ship`, `align` and `verify`, roughly 1.3k words in total. For comparison, `poteto-mode` alone is about 12k.
- The copied skills keep their upstream `disable-model-invocation: true`. They stay out of the agent's startup prompt, and `ship` reads them by relative path (`../<name>/SKILL.md`) only when a step calls for them. This works in any agent because it's a plain file read.
- No always-on hooks. At most one subagent per task (the fresh-eyes review), only for larger diffs, on the cheapest model that can read code.

## Open questions

> [!IMPORTANT]
> **Q1: Name of the entry skill.** I suggest `ship`. Alternatives: `go`, `dev`, `work`. Avoid `plan`, `goal`, `grill-me` and `swarm`, which are Antigravity built-ins.

> [!IMPORTANT]
> **Q2: Question budget for `align`.** I suggest **1 round of at most 5 questions, each with a recommended answer, where "yes" accepts all of them**. A second round happens only if one of your answers opens a new decision that would be costly to undo. Hard cap: 8 questions total unless you ask for deep mode. Everything else becomes a listed assumption you can veto in one reply. Would you like it tighter (3) or looser?

> [!IMPORTANT]
> **Q3: How should `standards/` reach other projects?** A global install copies only skill folders, so `ship` can't read `standards/*.md` or `DESIGN.md` in other projects as things stand.
> - **(Recommended) A:** Move them into `skills/project-standards/references/`, add a short index `SKILL.md`, and update the links in `README.md`. One copy of each file stays the source of truth.
> - B: Copy them into the skill and keep the originals. A sync script keeps the two in step, but there are two copies that can drift.
> - C: Skip it. Don't use the standards in other projects.

> [!WARNING]
> **Q4: Git workflow for this change and inside `ship`.** Your global rules require a Linear ticket ID in branch names. For this repo, should I create a Linear ticket and branch, or commit straight to `main` like the existing history? And inside `ship`, should it look up or create a Linear ticket for each task, or only use one when you give it?

## Proposed changes

### Your own skills (new)

#### [NEW] `skills/ship/SKILL.md`: the entry point (target ≤ 500 words)
```markdown
---
name: ship
description: Default entry point for any non-trivial coding task in a side project — feature, bug, refactor, or new project. Short alignment up front, small verified slices, and evidence before "done". Use for /ship or requests like "build/add/fix X".
---
# Ship
Sibling skills live at `../<name>/SKILL.md` next to this file. When a step names one, read it and follow it. Never load a skill a step doesn't need.

## 0. Size the task (silently)
| Size | Signal | Path |
|---|---|---|
| trivial | one obvious edit, no decisions | build → verify (L1 only) |
| bug | something is broken | align (light) → **tdd** if a cheap test target exists, else **diagnosing-bugs** → verify |
| feature | new or changed behavior | align → plan → build → verify |
| new project | empty repo / "start X" | align (offer deep mode) → **project-standards** → scaffold → **create-verification-skill** → feature loop |

## 1. Align → **align**
## 2. Plan (feature / new project)
In chat, ≤ 20 lines: goal (1 line), acceptance checks (each one something verify can run or observe), vertical slices, out of scope. Write `docs/plans/<slug>.md` only if the work spans sessions. Don't wait for approval unless the plan surfaced a new decision.
## 3. Build
One slice at a time: change → narrowest check → next. Smallest change that meets the goal; no speculative abstractions. A fork a 5-minute experiment can settle → run the experiment; don't ask.
## 4. Verify → **verify**. Not done until it passes.
## 5. Finish
Small commits, imperative messages; branch and PR per the user's git rules. Report: what changed, evidence table, what's unverified, assumptions taken.
- The user corrected the same mistake twice → suggest **correct**.
- Context is long or work is pausing → **handoff**.
```

#### [NEW] `skills/align/SKILL.md`: the front end with a question limit (target ≤ 400 words)
It combines four ideas: Matt's numbered rounds with a recommended answer for each question, spec-kit's 5-question cap, pstack's "settle it with an experiment instead of asking", and Osmani's "look facts up yourself".
```markdown
---
name: align
description: Reach shared understanding of a task with the fewest possible questions — one round, max 5, everything else stated as assumptions. Use before building anything non-trivial, or for /align.
---
# Align
1. **Look it up first.** Repo, README, configs, standards. Never ask the user a fact you can find.
2. **Restate** the goal and the smallest change that meets it, in 1–2 sentences.
3. **Filter questions.** Ask only decisions that are (a) the user's product/preference call, (b) expensive to reverse, and (c) not settleable by a quick experiment. Everything else becomes an assumption with a default.
4. **One message:**
   **Goal:** …
   **Questions** — reply "yes" to accept all recommendations, or answer by number:
   ❓ **Q1 – title:** question → ➡️ recommendation
   **Assumptions** (going with these unless you object): …
5. **Proceed** after the reply. A second round only if an answer opened a new irreversible decision. Hard cap 8 questions total.
**Skip** for trivial tasks or when the request already states the goal and success criteria.
**Deep mode:** if the user says "grill", or for a new project / data model / public API, offer **grilling** (`../grilling/SKILL.md`). Warn that it is open-ended and that "enough" ends it; turn whatever is still open into assumptions.
```

#### [NEW] `skills/verify/SKILL.md`: the back end that does the heavy checking (target ≤ 450 words)
It combines Superpowers' "evidence before claims", pstack's `principle-prove-it-works` and verify-app pattern, and Matt's "targeted tests often, full suite once".
```markdown
---
name: verify
description: Prove work is done with fresh evidence before claiming it — project checks, acceptance checks, driving the real app, optional fresh-eyes review. Use before saying done/fixed/passing, or for /verify.
---
# Verify
**Rule:** no "done/fixed/passing" without output from a command run this turn. Check the real artifact, not a proxy ("it compiles", a subagent's say-so). When a check fails, suspect the check before the system.

Run every layer that applies, cheapest first:
- **L1 Project checks** — discover from package.json / Makefile / README (Vite+: `vp check`, then `vp test`). Targeted test files during work; full suite once at the end.
- **L2 Acceptance** — run or observe each acceptance check from the plan. For a bug: the original repro now passes.
- **L3 Real app** (user-facing changes) — if a `verify-<app>` skill exists, drive the affected feature with it and capture evidence. If none exists and this is a feature-size UI/CLI change, *offer* **create-verification-skill** (a one-time cost that makes every later verify cheap). If the map has drifted → suggest **maintain-verification-skill**.
- **L4 Fresh eyes** (diffs ≳ 50 lines) — one read-only subagent on the cheapest capable model, given the goal, the acceptance checks, and `git diff`. It reports only defects it can demonstrate with a command. Rerun each one yourself and drop the unproven.

**Report** as a table — Check | Command | Result — plus anything not verified and why.
```

#### [NEW] `skills/project-standards/` (only if you pick Q3 = A or B)
An index `SKILL.md` ("new web project → `references/tech-stack.md`; Tauri → …; any UI → `references/web-design.md` + `DESIGN.md`") plus the standards files themselves.

---

### Upstream skills copied unchanged (whole folders, including `agents/openai.yaml` so Codex behaves too)

Each copied folder also gets the upstream `LICENSE` file, so the MIT notice travels with every install. No `SKILL.md` is modified.

| Folder | Source (pinned SHA) | Why |
|---|---|---|
| `skills/grilling/` | mattpocock/skills `b2fb441` `skills/productivity/grilling` | Opt-in deep mode. The actual content behind grill-me, without the name clash. |
| `skills/diagnosing-bugs/` (+ `scripts/hitl-loop.template.sh`) | mattpocock/skills `b2fb441` | The best of the three debugging skills: it builds a feedback loop first. Better than Superpowers' and Osmani's versions. |
| `skills/handoff/` | mattpocock/skills `b2fb441` | 181 words. Resets context cheaply and works across agents. |
| `skills/tdd/` | backnotprop/pstack `f9979ee` | Practical bug-fix TDD. Matt's `tdd` makes you confirm test seams first, which means more questions. |
| `skills/create-verification-skill/` (+ `references/feature-map-example/`) | backnotprop/pstack `f9979ee` | The core of the heavy verification step. |
| `skills/maintain-verification-skill/` | backnotprop/pstack `f9979ee` | `create-verification-skill` depends on it. |
| `skills/correct/` | backnotprop/pstack `f9979ee` | Your skills improve over time: repeated mistakes become lint/type checks. |

**Deliberately left out:** `grill-me` and `grill-with-docs`, all of `poteto-mode` and the `principle-*` skills, `arena`, `swarm` and `interrogate` (multiple worktree subagents), `show-me-your-work`, Matt's `to-spec`, `to-tickets` and `code-review` (they need `setup-matt-pocock-skills` and an issue tracker), all of Superpowers, Osmani, spec-kit and OpenSpec. Any of these can be added later with the sync script.

---

### Support files

#### [NEW] `skills/README.md`
A catalog with one line per skill, the flow diagram, install and update commands, and credits.

#### [NEW] `skills/UPSTREAM.md`
A provenance table listing skill, repo, path, commit SHA and license.

#### [NEW] `scripts/sync-skills.sh`
A manifest of `repo path dest` lines. It shallow-clones each upstream into a temp folder, re-copies the folders, updates the SHAs in `UPSTREAM.md`, and leaves the result as a normal `git diff` for you to review. It never auto-commits.

### Installing

```bash
npx skills add shouryan01/shouryan01 -g      # once, globally; pick your agents
npx skills update                             # pull later changes
```
The skills CLI finds `skills/<name>/SKILL.md` in any repo. pstack and Matt use the same mechanism. I'll check the exact flags with the CLI during execution.

## Verification plan

### Automated
- **Lint script** (`scripts/check-skills.sh`): every `SKILL.md` has frontmatter whose `name` matches its folder and a non-empty `description`. Every `../<name>/SKILL.md` and **bold skill** reference in `ship`, `align` and `verify` resolves to a folder that exists. The 3 skills I write stay within their word limits.
- **Copied without changes:** `diff -r` each copied folder against the upstream clone at the pinned SHA, ignoring the added `LICENSE`, and expect no differences.
- **Install dry run:** `npx skills add . --list` (or the CLI's equivalent) lists all 10 or 11 skills.

### Manual (for you)
1. Install globally, then in any side project run `/ship add <small feature>`. You should get **one** message with ≤ 5 numbered questions plus assumptions, and replying "yes" should be enough.
2. The run should end with a Check | Command | Result table, not "should work now".
3. Run `/ship fix <bug>` and check that it writes a failing test first (or explains why it skipped one).

---

## Review findings (fix before building)

A second pass checked this plan against the upstream files. Still open: Q1–Q4 above.

### Bugs in the plan
- **L4 can't run commands from a read-only subagent.** Read-only subagents (Antigravity `research`, Claude Code `Explore`) have no shell. Make L4 a static diff review against the goal and acceptance checks, or use a shell-capable subagent told not to edit files.
- **`grilling` and `diagnosing-bugs` don't have `disable-model-invocation: true` upstream.** Copied unchanged, they sit in every session's startup prompt and auto-trigger. `grilling` fires on any "grill" phrase, which skips `align` and brings back the open-ended interview. Decide: accept that, or have `sync-skills.sh` add the flag (the only change to upstream files).
- **`maintain-verification-skill` fans out** one subagent per feature file and assumes a PR workflow. That's acceptable because it's opt-in and periodic, but "at most one subagent per task" isn't true for it.
- **Relative loading is fragile.** `../<name>/SKILL.md` breaks if a harness injects skill text without a path, or if only some skills are installed. `ship` should fall back to invoking `<name>` as a skill.
- **README.md doesn't link to `standards/` or `DESIGN.md`**, so there are no README links to update in Q3. Moving those files would still break any outside links to their GitHub URLs.

### Workflow and cost changes
- **Don't let `ship` auto-trigger on "build/add/fix X".** It would load on almost every coding message, which is the same per-turn overhead this plan rejects in Superpowers. Make it explicit-only (`disable-model-invocation: true`) or narrow the trigger to clearly multi-step work.
- **Raise the L4 threshold** from ~50 lines to ~150–200+ lines, multi-file changes, or risky areas (auth, migrations, payments, state machines).
- **Route bugs by cause, not test cost.** Unknown cause → `diagnosing-bugs` (its Phase 5 already writes the regression test). Known cause with a cheap test target → `tdd`.
- **Add a `refactor` row** to the sizing table: behavior-preserving, verified by existing tests plus a before/after check.
- **Point UI work on existing projects to `project-standards`** (`DESIGN.md`, `web-design.md`), not only new projects.
- **Add diff hygiene to L1:** read `git diff` for dead code, leftover debug logs and changes nobody asked for.

### Upstream clones used for research
mattpocock/skills `b2fb441`, backnotprop/pstack `f9979ee`, obra/superpowers `22f0b46`, addyosmani/agent-skills `57d90c8`, github/spec-kit `09a20b1`, Fission-AI/OpenSpec `7413e41`. Re-clone on the other machine. They weren't committed.
