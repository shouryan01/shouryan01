# Personal Agent Workflow & Skills Checklist

Master checklist for building the reusable skills, standards, verification loop, and long-term memory system in `shouryan01`.

Related plan: [`docs/plans/skills-plan.md`](plans/skills-plan.md)

---

## 1. Decisions & Rules

- [x] **How we build this repo:** Human-in-the-loop, one slice at a time—review and approve each slice before moving to the next.
- [x] **Core problem to solve:** Avoid 40+ abstract upfront questions that still ship buggy code, and avoid slow 1-by-1 bug ping-pong at the end. Enforce: (1) small runnable vertical slices with L1 checks after each slice, (2) batch bug-finding in `taste` (L1 + L2 + automated browser/simulator smoke pass + L4 diff review) before finishing.
- [x] **Skill naming (Cooking theme):** `cook` (entry), `prep` (short grilling), `grill` (greenfield grilling), `pantry` (tech stack), `plating` (design & palette), `taste` (verification), `recipe` (long-term memory & docs).
- [x] **Grilling policy:** Regular tasks capped at `5` questions (`+3` follow-up max) via `prep`. Greenfield projects use Matt's `grilling` skill **as-is** (renamed `grill`, uncapped, focus on boundaries/data/failure modes, stop anytime with `"enough"`).
- [x] **Design baseline:** Reuse the Anti-Slop Design Filter in [`DESIGN.md`](../DESIGN.md) / [`standards/web-design.md`](../standards/web-design.md).
- [x] **Anti-slop communication & code:** Put anti-slop rules for code comments, commit messages, and replies (~80% of `asd-100` style: concise, direct, why-not-what comments, imperative commits, no filler) in `AGENTS.md`.
- [ ] **Standards distribution:** Move `standards/*.md` and `DESIGN.md` into `skills/pantry/references/` (and `skills/plating/references/`) so global installs can read them without drifting.
- [ ] **Git / ticket workflow:** Confirm whether `shouryan01` commits go straight to `main` or use branches/Linear IDs.

---

## 2. Revisit Tech Stack Defaults (Web, Desktop, Mobile)

- [ ] **Web stack:** Review & update [`standards/tech-stack.md`](../standards/tech-stack.md).
- [ ] **Desktop stack:** Review & update [`standards/tauri-tech-stack.md`](../standards/tauri-tech-stack.md) and [`standards/web-desktop-tech-stack.md`](../standards/web-desktop-tech-stack.md).
- [ ] **Mobile stack:** Define a new `standards/mobile-tech-stack.md` from scratch.

---

## 3. Initial Grilling & Stack Approval Skills

- [ ] **Create `skills/prep/SKILL.md`:** Short initial grilling for features/bugs (1 round, max 5 questions with recommended answers, hard cap 8; remaining decisions listed as assumptions). **Must restate the user's intent in its own words** (goal, core behavior, out of scope) for confirmation before building. Route greenfield projects to `grill`.
- [ ] **Vendor `skills/grill/`:** Copy Matt's `grilling` skill as-is (renamed `grill`) for greenfield projects, and end with an **in-your-own-words intent summary** for user confirmation.
- [ ] **Create `skills/pantry/SKILL.md`:** Present the selected platform stack defaults (Web / Desktop / Mobile) for one-reply approval and record any exceptions.

---

## 4. Design Pattern & Color Palette Skill

- [ ] **Add palette selection rules to `DESIGN.md` / `standards/web-design.md`:** Document how to derive domain-fit palettes while enforcing the Anti-Slop Filter, layered surface tokens, and WCAG AAA contrast.
- [ ] **Create `skills/plating/SKILL.md`:** Takes the initial grilling brief + `DESIGN.md` rules and proposes 2–3 tailored color palettes (CSS variables) + typography pairings for approval.
- [ ] **Save approved tokens:** Write the chosen palette and typography into CSS variables and log the choice in project docs.

---

## 5. Verification Loop (Automated + Manual)

- [ ] **Create `skills/taste/SKILL.md`:**
  - **L1 Project checks & diff hygiene:** Format, lint, typecheck, unit tests + `git diff` scan.
  - **L2 Acceptance checks:** Verify every goal/acceptance item from the plan or bug repro.
  - **L3 Real app (flexible):** Automated browser/simulator testing (Playwright / Tauri / mobile simulator) **or** a concrete manual verification checklist when shipping low-volume solo work.
  - **L4 Fresh-eyes review:** Optional read-only diff review on large (~150+ line) or risky changes.
- [ ] **Keep heavy verification optional:** Make `create-verification-skill` / `maintain-verification-skill` opt-in rather than required.

---

## 6. Long-Term Memory, `AGENTS.md` & Docs

- [ ] **Create global/template `AGENTS.md`:** Include the anti-slop rules for code comments, commit messages, and replies (~80% `asd-100` rule), plus pointers to project memory.
- [ ] **Create `skills/recipe/SKILL.md`:** Standardize per-project memory (`AGENTS.md` for project rules/stack/commands + `docs/decisions.md` for stack exceptions, palette choice, and key tradeoffs).
- [ ] **Vendor `skills/handoff/SKILL.md` & `skills/correct/SKILL.md`:** Cross-session handoff notes and turning repeated mistakes into permanent rules/checks.

---

## 7. Entry Router, Supporting Skills & Packaging

- [ ] **Create `skills/cook/SKILL.md`:** Entry point that sizes the task (`trivial` / `bug` / `feature` / `refactor` / `greenfield`) and loads only needed skills.
- [ ] **Vendor `diagnosing-bugs` & `tdd`:** Copy with MIT `LICENSE` and `UPSTREAM.md` provenance.
- [ ] **Create `skills/README.md`, `skills/UPSTREAM.md`, `scripts/check-skills.sh`, `scripts/sync-skills.sh`:** Include a **Mermaid diagram** of the full skills flow in `skills/README.md`, catalog, install/update instructions, and upstream SHAs.
- [ ] **Add a cute cooking chef mascot** to `skills/README.md` (later).
- [ ] **Global install & smoke test:** `npx skills add shouryan01/shouryan01 -g` and test on a real project.
