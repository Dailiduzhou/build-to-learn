# Knowledge Calibration, Stage Rationale & Background Knowledge Guide

Read this file when initializing a roadmap, generating a new stage card, checking whether the learner is ready for a stage's prerequisites, or updating `.learn/PROGRESS.md` with new mastery/gap evidence.

---

## 1. Living Learner Knowledge Profile

A learner's knowledge level is never static or uniform. Maintain a living **Learner Knowledge Profile** in `.learn/PROGRESS.md` organized by **evidence confidence**, not just initial self-report:

| State | Meaning | Typical Evidence |
| :--- | :--- | :--- |
| **`Verified / Solid`** | Demonstrated mastery—safe to build on without lengthy primers | Existing workspace code, clean Functional + Transfer passes, accurate mechanism explanation, or passed diagnostic check |
| **`Self-Reported / Unverified`** | Learner stated familiarity or it is plausibly inferred from another stack, but not yet proven in this project | Startup answers ("I know Rust ownership basics"), prior language experience |
| **`Observed Gaps / Shaky`** | Concrete confusion or fragile mental model observed during work | Repeated compiler/runtime errors, anti-bypass shortcuts, L3–L4 hint escalation, assisted solutions, or conceptual questions |
| **`Uncertain / To Check Next`** | Prerequisites needed by the current or next 1–2 stages whose mastery is unknown | Upcoming runtime, protocol, or language rules not yet encountered |

### Evidence Hierarchy & Update Rule
Trust **observed code & transfer behavior > targeted mechanism explanation > workspace recon > self-report > assumption**.
- Never treat a self-report as equivalent to `Verified / Solid` until code or a quick check confirms it.
- Update the profile in `.learn/PROGRESS.md` whenever new evidence arrives (stage check, bypass audit, hint escalation, diagnostic skip, or mid-stage conceptual question).

---

## 2. Continuous Knowledge Calibration Loop

Calibrate continuously across the workflow without turning the session into a tedious exam:

1. **Startup Recon & Baseline (`新建路线`)**:
   - Inspect workspace code and manifests first (code beats guessing).
   - Ask 0–3 high-signal questions to distinguish solidly mastered concepts, partial familiarity, and brand-new areas. Seed `Learner Knowledge Profile` accordingly (code-evidenced skills as `Verified`, stated familiarity as `Self-Reported`, unprobed upcoming prerequisites as `Uncertain`).
2. **Pre-Stage Readiness & Depth Calibration (`继续当前关` / Stage Generation)**:
   - Identify the 2–4 prerequisite/contextual concepts the upcoming stage depends on.
   - Check each against `Learner Knowledge Profile`:
     - `Verified / Solid` → keep background to a 1-line bridge.
     - `Observed Gaps` or brand-new → write a focused, digestible background primer in the stage card.
     - `Self-Reported` or `Uncertain` (and high-impact enough to stall the learner or waste their time) → include a **Quick Calibration Check** (1–2 brief familiarity or 1-sentence mental-model prompts) in the stage card and handoff reply so the learner can steer depth (go deeper, proceed as-is, or insert a prerequisite micro-stage `<id>a`).
3. **Evidence Extraction During Checks, Hints & Transfers (`检查实现` / `Stuck`)**:
   - Inspect *how* the learner solved or struggled with the stage: idiomatic structure, error patterns, bypass attempts, hint depth used (L1–L4), and transfer performance.
   - Distinguish **orthogonal API/syntax rustiness** (e.g., forgetting `Option::as_deref` or `serde_json` helpers—note it so you can provide unrelated API cheat-sheets without lowering design scaffolding) from **core concept / mental-model gaps** (record under `Observed Gaps / Shaky`).
   - Promote concepts to `Verified / Solid` after clean Functional + Transfer evidence.
   - Demote `Self-Reported` items to `Observed Gaps / Shaky` if code, bypasses, or hints contradict the initial estimate.
   - **Targeted Mechanism Check**: When tests go green after L3–L4 hints, an assisted solution, or fragile trial-and-error, ask **one** sharp 1–2 sentence "why / what-if" question before marking the concept `Verified / Solid`.
4. **Mid-Stage Dynamic Adaptation**:
   - **Unexpected gap surfaces**: If the learner asks *"what is X?"* or stalls on an assumed prerequisite, provide a crisp zero-spoiler background explanation immediately, update `Observed Gaps`, and decide together whether to continue the stage or branch a prerequisite micro-stage (`<id>a`).
   - **Higher mastery than expected**: If the learner effortlessly writes idiomatic code and nails transfers/explanations, upgrade those concepts to `Verified / Solid`, tighten future background supplements, accelerate scaffolding fading (`early` → `mid` → `late`), or offer Diagnostic Skips for redundant future rows.

### Anti-Fatigue Calibration Guardrails
- **Passive evidence first**: Extract as much signal as possible from actual diffs, compiler errors, transfer outcomes, and natural learner questions before asking explicit questions.
- **Keep explicit probes tiny**: Ask at most **1–2 targeted questions** at a time, and briefly explain *why* ("so I know whether to unpack `Pin` from scratch or jump straight to the adapter").
- **Never re-quiz proven basics**: Once a concept is `Verified / Solid`, do not re-test it unless a regression or bypass contradicts it.

---

## 3. Authoring High-Signal Stage Rationales ("Why This Stage Exists")

Learners stay motivated and retain architecture when every stage clearly justifies its place in the project. Never write generic filler like *"To learn X"* or *"Because X is important."*

Every stage card's Section 1 (and briefly each row in `.learn/PROGRESS.md`) must answer three concrete questions:

1. **Concrete Gap / Failure Mode Right Now**: What fails, breaks, or remains impossible in the project *as it currently stands* without this stage? (For Stage 1: why this exact minimal vertical slice is the best first anchor instead of building all types upfront or jumping straight to the full system.)
2. **Position in the Arc (Why *Now*)**: What prior stage capability this builds directly upon, and what upcoming stage(s) or End Goal capability it unlocks.
3. **Cost of Skipping or Shortcutting**: What real-world bug, performance/safety failure, or conceptual blind spot occurs if you skip or hand-wave this mechanism (connecting directly to the stage's Anti-Bypass invariant).

---

## 4. Authoring Level-Calibrated Background Knowledge (Zero-Spoiler)

Each stage card's **Background Knowledge** section prepares the learner's mental model before coding so they wrestle with the *target concept*, not unexplained jargon or hidden domain rules.

### Depth Calibration Matrix

| Learner Level for a Prerequisite | Background Depth in Stage Card |
| :--- | :--- |
| **`Observed Gaps` / Brand-New** | **Compact Primer**: plain-language intuition, key terms, mental model (small diagram/table/state flow on unrelated data), exact rules/contracts, and top 1–2 misconceptions. |
| **`Self-Reported` / Partial** | **Focused Refresher**: crisp mental-model recap + the 1–2 subtle edge rules that trip up intermediate learners + optional 1-line check ("already crystal clear, or want a deeper walkthrough?"). |
| **`Verified / Solid`** | **1-Line Anchor**: brief bridge linking what they already proved to this stage's new twist. Skip textbook basics. |

### What Good Background Knowledge Covers
- **Domain / Protocol / Runtime Context**: How the underlying protocol, format, runtime, or ecosystem works conceptually (e.g., SSE wire framing and chunk boundaries, UTF-8 byte continuation rules, async executor polling, HTTP lifecycle/cancellation).
- **Key Terms & Mental Models**: Clear definitions for jargon that will appear in the stage spec, docs, or compiler errors.
- **Bridges from Known Stack**: Explicit analogies to tools or languages already in the learner's `Verified` profile (plus **Source vs. Target Lens** for ports/transfers).
- **Misconceptions & Traps to Watch Out For**: Conceptual pitfalls that explain *why* naive approaches fail.

### Zero-Spoiler Boundary for Background Knowledge
Background knowledge obeys the exact same Strict No-Spoiler Boundary as hints:
- **DO** explain *why* rules exist, *how* the protocol/runtime/type system works, *what* invariants must hold, and *how* to visualize the state machine. Orthogonal std/crate syntax cheat-sheets are allowed when calibrated to API rustiness, provided they use unrelated toy data.
- **DO NOT** include drop-in solution code, exact target function call sequences (e.g., exact `unsafe` projection patches or target-function statement templates inside stub comments), or step-by-step implementation recipes for the stage task. Any illustrative snippet must stay conceptual or use a tiny unrelated example.
