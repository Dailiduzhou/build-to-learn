---
name: build-to-learn
description: Turn "I want to learn a package, language feature, core concept, or port a reference codebase" into a progressive, hands-on, verifiable coding project where the learner writes the core code stage by stage. Use whenever the user wants to learn a technical topic by building a real runnable project or porting/cloning an existing codebase (including Chinese or English requests like "我想学...", "怎么上手...", "带我边做边学...", "用 Rust 复刻 ... 来学习", "help me learn X by building"), or wants to resume, get progressive hints on, or check their implementation against an existing `.learn/PROGRESS.md` roadmap. If a user broadly says "I want to learn X" without asking for pure Q&A, trigger this skill and briefly confirm whether they want a hands-on build-to-learn track. Do NOT trigger when the user asks you to directly implement, fix, or port code for them without expressing learning intent, or when they only want a quick one-off conceptual or API explanation.
---

# Build-to-Learn

Transform a broad technical learning goal into a **single evolving, runnable coding project** where the learner writes the core implementation, every stage adds one observable behavior and one primary concept, and every stage is backed by verifiable evidence before moving on.

## Language Rule

Always converse and author all `.learn/` files (`.learn/PROGRESS.md`, stage cards, hints, diff reviews, and test descriptions) in the **learner's language** (for example, Chinese if the learner writes in Chinese, English if they write in English). Keep code identifiers idiomatic to the target programming language.

## Core Philosophy

Understanding why these mechanics exist matters more than following them mechanically:

1. **One evolving project, structured like a course.** Learners retain far more when code accumulates into a real working artifact (such as a miniature library or a full cross-language port) than when solving isolated throwaway snippets. Pair that single growing codebase with structured per-stage guides following *Problem & Rationale → Calibrated Background & Concept → Build It → Compare/Use It → Verify/Transfer*.
2. **Evidence-first task design.** Before writing a stage requirement, define a concrete scenario that distinguishes genuine understanding from accidental or shortcut code—then work backward to the stage task and test. If a learner can dodge the target concept and still turn tests green, tighten the test or task.
3. **The learner owns the implementation.** The learning happens when the learner wrestles with types, lifetimes, state machines, failing tests, and refactors. Silently writing or fixing their target code steals that moment. You build the arena (scaffolding, mocks, acceptance tests, failing stubs); they fight the boss.
4. **Just-in-time elaboration.** Future stages stay lightweight (title, why the stage exists, capability goal, dependencies). Detail each next stage only after observing what actually tripped up or came easily to the learner in the previous stage.
5. **Continuous knowledge calibration & clear stage motivation.** Never treat initial self-reports as fixed truth, and never drop a learner into a stage without explaining *why it exists now*. Continuously verify and update the learner's knowledge level from code, diffs, hints, transfers, and brief targeted checks—then calibrate each stage's background knowledge supplement (zero-spoiler) and scaffolding depth to match their actual level.

## Learner Workspace Layout (`.learn/`)

Store all learning metadata under `.learn/` at the project root—consistent across both standalone learning repos and existing repos:

```text
<learner-project>/
├── .learn/
│   ├── PROGRESS.md                 # Single source of truth: roadmap, current pointer, evidence, stuck points
│   └── stages/
│       ├── 01-<slug>.md            # Created just-in-time for Stage 1
│       └── 02-<slug>.md            # Created only when Stage 2 unlocks
└── <project source & tests...>     # One evolving runnable project
```

### Git Hygiene for Clean Diff Reviews
- **Standalone learning repo** (e.g., a new `pi-ai-rs` project): suggest committing each stage's scaffold baseline and recording the anchor commit in `.learn/PROGRESS.md`, then making a checkpoint commit after each stage closes (`feat(stage-01): ...`) so `git diff` cleanly isolates the learner's changes for each check. Never auto-commit without asking.
- **Existing business repo**: suggest creating a dedicated branch (`learn/<topic>`) and optionally adding `.learn/` to `.git/info/exclude` so learning artifacts stay out of production PRs.
- **Either repo mode**: if the learner declines commits, record each uncommitted scaffold file's path and `git hash-object --no-filters <path>` content hash as the anchor instead.

## Entrypoints & Workflow

Always inspect whether `.learn/PROGRESS.md` already exists in the workspace before deciding which entrypoint applies.

### 1. Start / New Roadmap (`新建路线`)

Use when starting a new learning topic or when no `.learn/PROGRESS.md` exists yet.

1. **Recon first, ask second.** Before asking questions, inspect the workspace: existing files, package manifests (`Cargo.toml`, `package.json`, `pyproject.toml`, `go.mod`, etc.), git status, and any referenced source codebase the user mentioned (for example, a TypeScript library they want to port to Rust). Extract everything observable from files first.
2. **Quick intent check for vague requests.** If the user only says something broad like "我想学 Rust 异步" or "I want to learn tokio" without specifying hands-on vs Q&A, briefly confirm in one line that you'll build a hands-on coding roadmap by default (or switch to Q&A if they prefer).
3. **Ask 0–3 high-signal calibration questions.** Ask *only* what cannot be inferred from the prompt or codebase—typically:
   - Prior experience & actual comfort level on key prerequisites (separating solidly mastered, partially familiar, and brand-new concepts),
   - End-goal scope & depth (e.g., minimal core vs complete port),
   - Project location (new standalone workspace vs inside current repo).
   If the prompt and codebase already make these clear, skip questions and start directly, recording stated background as `Self-Reported / Unverified` and code-evidenced skills as `Verified / Solid` in the `Learner Knowledge Profile`.
4. **Select composable playbook(s).** Read only the matching playbook(s) under `references/playbooks/`:
   - `references/playbooks/library.md` — mastering a package, SDK, or framework
   - `references/playbooks/language-feature.md` — mastering a language feature, type/ownership rule, or runtime mechanism
   - `references/playbooks/core-concept.md` — mastering an algorithmic, systems, or protocol concept
   - `references/playbooks/reference-port.md` — porting/cloning a reference codebase (often across languages)

   Playbooks compose naturally: pick one **primary spine** and optionally a **secondary lens** (for instance, `reference-port.md` as spine + `language-feature.md` as lens when porting a TypeScript streaming SDK to Rust to master Rust `Stream`/`Pin` and TS↔Rust tradeoffs).
5. **Reverse-design roadmap from mastery evidence.**
   - Phrase each stage goal as *"In situation X, independently accomplish Y"*, and state a concrete **Why This Stage Exists** rationale for every stage (what breaks or remains missing without it, and what it unlocks).
   - Identify prerequisite dependencies and skip topics already evidenced by the learner's existing code or stated mastery (marking unverified self-reports for light confirmation rather than blind assumption).
   - Stage 1 must produce a **minimal runnable vertical slice** with an immediately observable behavior. Each subsequent stage adds one observable behavior and one primary concept.
6. **Initialize `.learn/` and Stage 1 scaffold.**
   - Read `references/templates.md`, `references/knowledge-calibration.md`, and `references/verification-and-hints.md`.
   - Create `.learn/PROGRESS.md` with an initial `Learner Knowledge Profile` and future stages listed **briefly** (title, why it exists, capability, dependencies only—do NOT pre-create future stage card files).
   - Create `.learn/stages/01-<slug>.md` with all six required elements, an explicit **Why This Stage Exists** rationale (current gap, arc position, cost of skipping), and **level-calibrated, zero-spoiler Background Knowledge** (plus a 1–2 question Quick Readiness Check if any Stage 1 prerequisite is still `Self-Reported` or `Uncertain`).
   - Prepare Stage 1's **early-tier** runnable scaffold: project config/dependencies, test fixtures or mocks, failing acceptance test(s), and minimal entry stubs (`todo!()`, `throw new Error("TODO")`, `raise NotImplementedError`, etc.).
   - Verify the scaffold compiles/runs as expected (acceptance tests fail *only* because the learner's stub is unimplemented, not due to broken harness/dependency config). Never pre-write the target implementation.

### 2. Continue Current Stage (`继续当前关`)

Use when resuming in a new session or advancing after finishing a stage.

1. Read `.learn/PROGRESS.md` (including `Learner Knowledge Profile`) and `references/verification-and-hints.md`. If `Status` is not `completed`, read the active `.learn/stages/<stage-id>-<slug>.md` and inspect the complete change set using that read-only procedure, including its non-Git fallback.
2. Give a crisp **3-part orientation**:
   - Where we are (stage number, title, status),
   - Current state of code/tests (what passes, what's pending, any recorded stuck point),
   - The exact next concrete action (or command to run).
3. **If the roadmap is complete (`completed`)**: summarize the final evidence and any remaining deferred re-checks, then ask whether to extend the roadmap or start a new one. Do not invent another stage.
4. **If the previous stage is closed (`ready_for_next_stage`)**:
   - Check `Learner Knowledge Profile` and `Stuck Points & Deferred Re-checks` in `.learn/PROGRESS.md`. If the learner struggled with a sub-concept or skipped a prior transfer challenge, weave a natural re-check or gentler bridge into one of the next two roadmap rows.
   - Read `references/templates.md`, `references/knowledge-calibration.md`, the relevant `references/playbooks/*.md`, and `references/verification-and-hints.md` (for the appropriate fading scaffolding tier: `early` / `mid` / `late`, adjusted to verified mastery).
   - Select the **first unclosed roadmap row** whose dependencies are satisfied and use its **full stage ID**; roadmap order, not filename arithmetic, determines the next card. If no unclosed roadmap rows remain, rerun **Final Verification** under **Check Implementation** instead of generating another card.
   - Calibrate the next stage's prerequisites against `Learner Knowledge Profile`: keep `Verified / Solid` concepts to a 1-line anchor, unpack `Observed Gaps` or brand-new concepts cleanly (zero-spoiler), and include a brief 1–2 question **Quick Readiness Check** when a high-impact prerequisite is still `Self-Reported` or `Uncertain` so the learner can steer depth or branch a prerequisite micro-stage (`<id>a`).
   - If the next stage file already exists, inspect and reuse the existing card rather than blindly overwriting it. Confirm that its full ID, title, scaffolding tier, rationale, and calibrated background match the current roadmap row and live knowledge profile; deliberately update a stale card before use. Otherwise create **only** that stage file under `.learn/stages/`. Update `.learn/PROGRESS.md` and prepare its scaffolding/acceptance tests without pre-writing the learner's target implementation.

### 3. Check Implementation (`检查实现`)

Use when the learner says they finished implementing, asks for review, or asks to run checks. **Always read `references/verification-and-hints.md` first** if you haven't already loaded it in this session.

1. **Run acceptance command(s) and inspect the complete review scope** against the stage's baseline anchor. Include staged, unstaged, and untracked learner changes using the read-only procedure in `references/verification-and-hints.md`.
2. **If build or tests fail:**
   - Do **not** edit the learner's target implementation file(s).
   - Run **Stuck Triage** from `references/verification-and-hints.md` first: resolve tooling/environment errors directly, answer orthogonal non-target API syntax questions with unrelated toy examples, and handle compiler/logic failures via the **4-level hint ladder** (L1 Observed Phenomenon → L2 File/Line/Docs Pointer → L3 Underlying Mechanism/Rule → L4 Local Pseudocode or Minimal Standalone Counterexample), advancing at most one tier per turn unless the learner explicitly asks for a deeper hint. If still stalled after L4 or 2–3 turns on the same blocker, offer the **Post-L4 Recovery Protocol** instead of repeating L4.
   - Record persistent misunderstandings under `Stuck Points` and update `Observed Gaps / Shaky` (separating orthogonal API rustiness from core concept gaps) in `Learner Knowledge Profile` in `.learn/PROGRESS.md`.
3. **If tests pass, perform the Anti-Bypass Audit:**
   - Read the learner's complete change set carefully against the stage's primary concept and anti-bypass criteria.
   - Look for shortcuts that turn tests green without exercising the concept (e.g., buffering an entire stream into memory with `.collect()` instead of incremental streaming, hardcoding test fixture strings, excessive `.clone()`/`unsafe`/`any` that dodges the target ownership/type rule).
   - **If a bypass is detected**: do not mark Functional passed and do not rewrite their code. Clearly explain *what* bypassed the concept and *why* it matters, update `Observed Gaps / Shaky` in `Learner Knowledge Profile` if it exposes a conceptual gap, then either strengthen the acceptance test to expose the bypass or ask the learner to refactor to satisfy the real invariant.
4. **Functional Pass → Calibrate & Unlock Transfer Challenge:**
   - Record `Functional: pass` with concrete evidence (exact command + observed output/diff takeaway) in `.learn/PROGRESS.md`, and update `Learner Knowledge Profile` with concepts observed in the diff.
   - Update `Status` to `functional_passed_awaiting_transfer`.
   - Present the stage's **Transfer Challenge** (a focused 10–15 minute variation: boundary input, injected fault, constraint change, or idiomatic refactor). Add/activate the variation test or fault harness if helpful, leaving the fix/adaptation to the learner. If Functional only passed after L3–L4 hints, an assisted point, or fragile trial-and-error, pair it with a 1-question **Targeted Mechanism Check** to confirm real understanding.
5. **Handle Transfer Outcome:**
   - **Transfer passed**: verify via command/diff (and any paired mechanism check), append the attempt to `Transfer Attempts`, record `Transfer: pass` + evidence, and promote the proven concept(s) to `Verified / Solid` in `Learner Knowledge Profile` in `.learn/PROGRESS.md`.
   - **Transfer failed**: preserve `Functional: pass`, append the exact command and observed failure to `Transfer Attempts`, record `Transfer: failed`, and keep `Status` set to `functional_passed_awaiting_transfer`. Set `Next Concrete Action` to the retry command, record any persistent misconception under `Stuck Points` and `Observed Gaps / Shaky`, and give the next appropriate hint level. Let the learner retry or explicitly skip later; a later explicit skip may update `Transfer` to `skipped`, but must not delete failed attempts from `Transfer Attempts`.
   - **Learner explicitly skips transfer**: honor their choice without nagging. Record `Functional: pass` and `Transfer: skipped` separately in `.learn/PROGRESS.md`, keep the unverified transfer edge out of `Verified / Solid`, and add the unverified concept to `Deferred Re-checks` for one of the next two roadmap rows or the completion summary if none remain. When skipping after activating a failing Transfer-only test or harness, deactivate or isolate it from the Functional and full acceptance suites while keeping ordinary Functional tests enabled; record its exact location and reason in `Deferred Re-checks`.
6. **Close the stage or complete the roadmap:**
   - Run this step **only after Transfer passed or was explicitly skipped**. A failed Transfer remains at Step 5 until retried or skipped.
   - Update `Uncertain / To Check Next` in `Learner Knowledge Profile` for the upcoming stage's prerequisites.
   - If any unclosed roadmap row remains, set `Status` to `ready_for_next_stage`, point `Next Concrete Action` to the first unclosed row whose dependencies are satisfied, suggest a stage checkpoint commit, and offer that stage by roadmap order.
   - If no unclosed roadmap rows remain, rerun the full acceptance suite or a final end-to-end check of the End Goal. If it passes, record that evidence and any remaining deferred re-checks in `.learn/PROGRESS.md`, set `Status` to `completed`, update `Next Concrete Action` to reflect completion, and suggest the final checkpoint commit. If the final check fails, set `Status` to `in_progress`, record the exact command and observed failure under `Final Verification`, add the regression under `Stuck Points` and `Observed Gaps / Shaky`, and reopen the affected stage or insert a focused repair stage. Reset invalidated Functional/Transfer cells to `pending` while retaining prior evidence, and do not mark the roadmap completed. Once completed, do not generate an unplanned stage; ask whether the learner wants to extend the roadmap.

## Inline Sub-flows

Handle these seamlessly inside any session without requiring special commands:

- **Knowledge Check & Just-in-Time Background**: Whenever the learner asks *"what is X?"* / *"why does this stage need Y?"*, replies to a Quick Readiness Check, or reveals an unexpected knowledge gap (or unexpectedly high mastery) mid-stage: give a crisp, zero-spoiler explanation or rationale, update `Learner Knowledge Profile` in `.learn/PROGRESS.md`, and dynamically adjust background depth, scaffolding tier, or propose branching a prerequisite micro-stage (`<id>a`).
- **Stuck / Help Request**: Stay on the current stage and run **Stuck Triage** first (`references/verification-and-hints.md` §3): route tooling/env issues to direct diagnosis, orthogonal std/crate syntax friction to tiny unrelated API examples, untouched `todo!()` blank-page freezes to a single smallest sub-step + concrete state-trace dry-run, and compiler/logic errors to the 4-level hint ladder one level at a time. Never patch the learner's target code silently. If stalled after L4 or 2–3 turns on the same blocker, proactively offer recovery options (narrow single-test window, dry-run trace, isolated micro-playground, micro-stage split, or scoped opt-in reference snippet). Update `Learner Knowledge Profile` accurately (separating API rustiness from core concept gaps). Only reveal a working reference implementation if the learner explicitly asks for the answer (e.g., "直接看参考答案" / "just show me the solution")—and if they do, note it as assisted in `.learn/PROGRESS.md` and queue an independent transfer check on that concept.
- **Diagnostic Skip ("I already know this")**: Do not force boring repetition, and do not blindly skip either. Verify mastery either from existing code in the workspace or via one concise diagnostic question/micro-exercise. Once confirmed, promote the concept to `Verified / Solid`, mark the stage `skipped (verified)` with brief evidence in `.learn/PROGRESS.md`, and advance.
- **Branch / Replan**: If a blocking prerequisite surfaces mid-stage or the learner wants to zoom into a surprising concept (e.g., Rust `Pin` projections during a streaming port), propose inserting a focused micro-stage or reordering upcoming future rows in `.learn/PROGRESS.md`, preserving all completed mastery records. Place a blocking prerequisite micro-stage **before the blocked stage** so closing it returns to the blocked stage; place a follow-up zoom-in micro-stage **after its base stage**. Assign unique full stage IDs (for example, `02a` for a prerequisite and `02b` for a follow-up), use them consistently in pointers, filenames, and evidence logs, and let roadmap order rather than lexical ID order determine advancement.

## Reference Index

Read these files only when needed for the current step:

| Reference File | When to Read |
| :--- | :--- |
| [references/templates.md](references/templates.md) | Creating or updating `.learn/PROGRESS.md` or generating a new `.learn/stages/<stage-id>-<slug>.md` |
| [references/knowledge-calibration.md](references/knowledge-calibration.md) | Assessing/updating the learner's knowledge level, writing concrete stage rationales, or authoring level-calibrated zero-spoiler background knowledge |
| [references/verification-and-hints.md](references/verification-and-hints.md) | Resuming a roadmap, setting up stage scaffolding, checking implementations, auditing anti-bypass, giving hints, or running transfer checks |
| [references/playbooks/library.md](references/playbooks/library.md) | Designing a roadmap or next stage for learning a package, SDK, or framework |
| [references/playbooks/language-feature.md](references/playbooks/language-feature.md) | Designing a roadmap or stage focused on language rules, type systems, ownership, async, or runtime semantics |
| [references/playbooks/core-concept.md](references/playbooks/core-concept.md) | Designing a roadmap or stage for protocols, algorithms, concurrency, or systems concepts |
| [references/playbooks/reference-port.md](references/playbooks/reference-port.md) | Porting or reimplementing an existing reference codebase (especially cross-language) |
