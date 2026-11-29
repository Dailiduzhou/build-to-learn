# Templates for `.learn/` Workspace Files

Write all generated files in the **learner's language** (translate section headings and field labels naturally into Chinese when conversing in Chinese, or keep English when conversing in English). Preserve the exact structural information below so any future session can resume cleanly with zero lost context.

---

## 1. `.learn/PROGRESS.md` Template

`.learn/PROGRESS.md` is the **single source of truth** for the roadmap overview, live learner knowledge profile, current stage pointer, mastery evidence, stuck points, and deferred re-checks. Do not create a separate `ROADMAP.md` that could drift out of sync.

```markdown
# Learning Progress: <Topic / Project Title>

## Overview
- **End Goal**: In <context/situation>, independently <concrete capability / finished project>.
- **Playbooks**: Primary: `<library | language-feature | core-concept | reference-port>` | Secondary: `<none or playbook>`
- **Learner Background**: <brief summary of starting experience and transferable skills>
- **Skipped Prerequisites**: <topics skipped + why/evidence, or "None">
- **Reference Source**: <path/URL to reference codebase, or "None">
- **Repo Mode**: `<standalone learning repo | existing repo (branch: learn/<topic>)>`

## Learner Knowledge Profile
*(Living calibration record — update whenever workspace recon, stage checks, hints, bypasses, or learner questions reveal new evidence. See `references/knowledge-calibration.md`.)*
- **Verified / Solid**: <concepts proven via workspace code, clean passing stages/transfers, or calibration checks — include brief evidence>
- **Self-Reported / Unverified**: <skills stated by the learner or inferred from prior stack, not yet confirmed in code>
- **Observed Gaps / Shaky**: <concepts where confusion, bypasses, L3–L4 hints, or assisted solutions surfaced>
- **Uncertain / To Check Next**: <upcoming prerequisites for the current or next 1–2 stages to verify before assuming>

## Current Pointer
- **Current Stage**: `01` — `<Stage Title>` ([01-<slug>.md](stages/01-<slug>.md))
- **Status**: `in_progress` <!-- in_progress | functional_passed_awaiting_transfer | ready_for_next_stage | completed -->
- **Scaffolding Tier**: `early` <!-- Design/structural axis: early | mid | late; optionally append "+ API cheat-sheet" when orthogonal API rustiness is observed -->
- **Diff Anchor**: `<commit SHA, or "uncommitted scaffold: <path>=<git hash-object --no-filters SHA>, ...">`
- **Next Concrete Action**: <one unambiguous next step + exact command to run>

## Roadmap & Mastery Log

> Future stages list only title, why the stage exists, target capability, and dependencies. Detailed stage cards are generated one at a time after the previous stage closes.

| Stage | Title | Why This Stage Exists | Target Capability ("In X, independently Y") | Dependencies | Functional | Transfer | Evidence / Card |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | <Minimal Runnable Slice> | <concrete gap / anchor reason> | <capability> | None | `pending` | `pending` | [01-<slug>.md](stages/01-<slug>.md) |
| 02 | <Next Observable Behavior> | <what breaks without this / what it unlocks> | <capability> | 01 | — | — | *(planned)* |
| 03 | <Next Concept / Edge Case> | <what breaks without this / what it unlocks> | <capability> | 02 | — | — | *(planned)* |

### Verified Evidence Log
*(Maintain one concise block per stage; update it with failed attempts and final outcomes.)*

- **Stage 01 — <Title>**
  - **Diff Anchor**: `<commit SHA or uncommitted scaffold path/content-hash list used for this stage>`.
  - **Functional**: `pending` | `pass` | `skipped (verified)` — `<current outcome + exact command/evidence when available>`.
  - **Transfer**: `pending` | `pass` | `failed` | `skipped` — `<latest variation outcome, OR reason skipped & deferred target>`.
  - **Transfer Attempts**: `<Append one exact command + observed result per failed or passed attempt; "None" if never attempted>`.
  - **Assisted Points**: `<None, or specific sub-part where solution was revealed>`.
  - **Final Verification** *(end-of-roadmap check)*: `<full-suite or end-to-end command + observed result>`. Record it on the stage where the end-of-roadmap check ran and preserve that record if a repair stage is appended.

## Stuck Points & Deferred Re-checks
- **Active Stuck Points**:
  - *(Record recurring errors, highest hint level used L1–L4, and root misconception so future stages reinforce it.)*
- **Deferred Re-checks** *(from skipped transfers or assisted solutions)*:
  - *(Example: `[From Stage 01] Handling mid-stream UTF-8 split across chunks — revisit in Stage 02/03.`)*
```

### Status & Recording Rules
- Always record **Functional** (`pending` | `pass` | `skipped (verified)`) and **Transfer** (`pending` | `pass` | `failed` | `skipped`) in **separate columns/fields**—never collapse them into a single "done" checkmark.
- Maintain `Learner Knowledge Profile` continuously: keep `Self-Reported / Unverified` separate from `Verified / Solid`, promote items only on concrete evidence (code, transfer, or calibration check), and demote/record `Observed Gaps` immediately when bypasses, L3–L4 hints, assisted solutions, or conceptual questions surface.
- Every roadmap row (including brief planned rows) must include a concrete **Why This Stage Exists** rationale rather than generic filler.
- Use Transfer `failed` only for an attempted but unsuccessful variation. Preserve `Functional: pass` and `functional_passed_awaiting_transfer` until the learner retries successfully or explicitly skips. A later explicit skip may update Transfer to `skipped`, but must never delete failed-attempt evidence from append-only Transfer Attempts.
- Preserve each stage's Diff Anchor and append-only Transfer Attempts in its Verified Evidence Log entry when advancing the Current Pointer so earlier reviews and retries remain reproducible.
- When final verification reopens a stage, reset invalidated Functional/Transfer cells in the Roadmap table to `pending` and retain all prior outcomes and evidence in the Verified Evidence Log.
- Only list a stage as `skipped (verified)` when backed by existing code evidence or a passed diagnostic check; record that evidence in the Verified Evidence Log.
- Never pre-create `.learn/stages/02-*.md`, `03-*.md`, etc. during initialization. Generate each stage card just-in-time.

---

## 2. `.learn/stages/<stage-id>-<slug>.md` Template

This template merges the 6 essential stage-card items (learning goal, new behavior, code entrypoints, learner implementation scope, acceptance command & expected output, transfer challenge) with explicit **stage rationale**, **level-calibrated background knowledge**, and the *Problem → Background & Concept → Build It → Compare/Use It → Verify/Transfer* instructional arc.

```markdown
# Stage <stage-id>: <Stage Title>

> **Scaffolding Tier**: `<early | mid | late>` | **Primary Concept**: `<one primary concept>` | **Playbook Lens**: `<e.g., reference-port + language-feature>`

## 1. Why This Stage Exists & Learning Goal
- **Current gap / failure mode**: <What concrete problem, failure mode, or missing capability exists in the project right now without this stage?>
- **Position in the arc**: <What capability from the previous stage this builds on (or why this is the right minimal starting anchor), and what upcoming stage(s) / End Goal it unlocks.>
- **Cost of skipping or shortcutting**: <What real bug, architectural trap, or conceptual blind spot occurs if this mechanism is skipped or bypassed?>
- **Learning Goal**: In <situation>, you will be able to independently <verifiable skill>.
- **Revisited from earlier stages** *(include only if pulling in a deferred re-check or stuck point)*: <brief link>

## 2. Background Knowledge & Core Concept

### Knowledge Calibration Note
- **Assumed solid**: <verified concepts kept brief here> | **Unpacked here**: <new or shaky concepts explained below>
- **Quick Readiness Check** *(include 1–2 short questions ONLY when a key prerequisite is still `Self-Reported` or `Uncertain`; omit if all prerequisites are already verified)*:
  - <e.g., "Before coding: how comfortable are you with how UTF-8 encodes multi-byte characters across byte boundaries? (Solid / Fuzzy / New — tell me if you want a deeper primer or want to skip straight ahead.)">

### Background Knowledge Supplement *(Calibrated to Learner Level — Zero-Spoiler)*
<Provide prerequisite context scaled to the learner's profile in `.learn/PROGRESS.md`:
- Compact primer (intuition, key terminology, small conceptual diagram/table on unrelated data, protocol/runtime rules, top traps) for brand-new or observed-gap concepts;
- Focused refresher (edge rules & subtle traps) for self-reported/partial concepts;
- 1-line bridge for verified concepts.
Never include drop-in solution code or step-by-step implementation recipes for this stage's target function.>

### Core Concept & Invariants
<Concise, sharp mental model of the stage's primary concept—explain the mechanics, constraints, invariants, and common misconceptions without spoiling drop-in solution calls or step-by-step algorithm pseudocode.>

### Source vs. Target Lens *(include when porting or transferring from a familiar language/framework)*
- **Reference Implementation**: `<path/to/reference/file#Lstart-Lend>`
- **How the source does it**: <idiom, runtime assumption, or abstraction in source language>
- **How the target language/runtime differs**: <ownership, typing, async/lifecycle, or error-handling shift to notice while coding>

## 3. New Observable Behavior
When this stage is complete and you run the project, what visibly changes compared to the previous stage:
- <Concrete observable behavior 1>
- <Concrete observable behavior 2 (if applicable)>

## 4. Code Entrypoints & Implementation Scope

### What You Implement (Learner Owns)
- `<path/to/target_file>` (`<symbol/function/struct>`): <exact responsibility to implement>
- **Design freedom** *(matches design scaffolding tier)*: <e.g., "Early tier: signature stub is prepared; focus on the core logic." OR "Mid tier: black-box contract test is fixed; design internal helper types/modules yourself.">
- **Orthogonal API cheat-sheet** *(optional, only when `Learner Knowledge Profile` notes std/crate API rustiness — unrelated toy examples only, never target-function step recipes)*: <e.g., concise std/crate signature pointers>

### What Is Prepared for You (Scaffold & Harness)
- `<path/to/test_file>`: failing acceptance tests defining the contract
- `<path/to/mock_or_fixture>`: deterministic inputs / mock server / fixtures
- `<config/boilerplate>`: dependencies already wired

## 5. Acceptance Command & Anti-Bypass Criteria
- **Run command**:
  ```bash
  <exact runnable test/run command>
  ```
- **Suggested narrow focus** *(optional when a stage has multiple sub-steps)*: `<single-test filter command to get the first green checkpoint quickly>`
- **Expected result**: <specific passing tests / observable output>
- **Anti-bypass invariant** *(what must be true in your code, not just test output)*:
  - <e.g., "Events must be emitted incrementally as chunks arrive—collecting the whole response body into a buffer before parsing bypasses the streaming invariant.">

## 6. Transfer Challenge *(Unlocked after Functional Pass)*
Once the acceptance command passes and diff review confirms the invariant:
- **Variation**: <one focused 10–15 min change: altered input boundary, injected failure/cancellation, new constraint, or edge-case test>
- **How it verifies transfer**: <exact test command or observable proof + optional 1-sentence mechanism question>
- *(You may complete this to earn full mastery, or explicitly ask to skip—skipping will be recorded separately and revisited in one of the next two roadmap rows or retained in the completion summary.)*

## 7. Reference Pointers *(Optional)*
- <Official docs section / RFC / reference source file path—pointers only, no spoiler answers>
```
