# Scaffolding, Verification, Anti-Bypass & Hint Protocol

Read this file when preparing stage scaffolds, checking learner implementations, coaching a stuck learner, or running transfer challenges.

---

## 1. Dual-Axis Fading Scaffolding Matrix

Scaffolding reduces friction early so the learner focuses on the target concept rather than boilerplate, then fades deliberately so the learner practices real architecture and testing as mastery grows. Use the stage index as a starting point, **but adjust dynamically based on the verified `Learner Knowledge Profile`**.

Keep **Design / Structural Scaffolding** separate from **Orthogonal API / Syntax Cheat-Sheets**:
- **Axis A — Design & Structural Scaffolding (Must Fade)**: Controls how much architecture, type layout, and test structure the agent prepares. Never write step-by-step algorithm recipes or drop-in target statements inside stub doc comments—even in `early` tier, comments state the *contract and invariants*, not line-by-line implementation code.
- **Axis B — Orthogonal API / Syntax Cheat-Sheet (Profile-Driven)**: When `Learner Knowledge Profile` shows rustiness on standard-library or ecosystem APIs that are *not* the stage's primary concept (e.g., `HashMap::entry`, `u32::try_from`, `serde_json::Value` indexing), you may attach a compact 4–8 line syntax cheat-sheet using **unrelated toy data** even during `mid` stages—without downgrading Axis A or spoiling the stage's algorithm.

| Tier (Axis A) | Typical Stages | Agent Prepares (Allowed) | Learner Owns (Agent Never Writes) |
| :--- | :--- | :--- | :--- |
| **`early`** | Stages 1–2, or first contact with an unfamiliar runtime/toolchain | Project manifest & dependencies, mocks/fixtures, failing acceptance tests (split into small greenable windows when helpful), minimal file/trait/function signatures with `todo!()` / `NotImplementedError` stubs | Core logic inside the stubbed functions/types |
| **`mid`** | Middle stages (roughly 3–5) | Mocks/fixtures, black-box integration/contract tests against public entrypoints (plus optional unrelated API cheat-sheet if calibrated) | Internal module structure, helper types/enums, state transitions, and core implementation |
| **`late`** | Final / capstone / complex integration stages | High-level contract spec, shared test vectors, or external fault harness | Public & internal API design, error taxonomy, core implementation, and targeted unit tests |

**Sanity-check every scaffold before handing it over:** run the project's build/test command yourself to confirm the harness compiles and fails *strictly* because the learner's target behavior is unimplemented—not because of broken imports, missing crate features, or syntax errors in the scaffold. Silence harmless unused-field/parameter warnings on intentional early stubs (e.g., `#[allow(dead_code)]` in Rust) so the learner's test output stays clean and focused on the real failure.

---

## 2. Strict No-Spoiler Boundary

**Never edit, patch, or auto-complete the learner's target implementation files**, even when:
- the compiler throws a long, confusing error;
- tests are failing by a tiny off-by-one bug;
- the learner says "help me fix this" or "I'm stuck."

**Allowed edits during a stage:**
- Fixing genuine bugs in *Agent-authored* test harnesses, mocks, or build configuration (explain clearly that the bug was in the harness, not their code).
- Adding a new test case to expose a discovered bypass or activate a Transfer Challenge.

**Explicit Opt-In Escape Hatch:**
Only reveal a working reference implementation if the learner **explicitly asks for the answer** (e.g., "直接给我参考实现", "show me the full solution", "just write this part for me"). Even then:
1. Show the explanation alongside the snippet and confirm whether they want to type/adapt it themselves or have you apply it.
2. Record the exact sub-part under `Assisted Points` and `Deferred Re-checks` in `.learn/PROGRESS.md` so a transfer challenge or later stage checks independent recall.

---

## 3. Stuck Triage, Hint Ladder & Recovery Protocol

### 3.1 Stuck Triage First (Diagnose Before Hinting)

Not every stall belongs in the L1–L4 concept hint ladder. Before giving a hint, inspect the learner's current diff/error output (and if their file is still untouched or the symptom is vague, ask **1** quick triage question) to route by root cause:

| Stuck Mode | Typical Signal | Right Unblocking Move |
| :--- | :--- | :--- |
| **Tooling / Environment** | LSP/compiler crash (e.g., `rust-analyzer` panic), broken local toolchain, SDK/cache issue orthogonal to the stage goal | Help diagnose and fix directly—do **not** gate environment issues behind the hint ladder. |
| **Orthogonal API / Syntax** | Learner understands the logic/concept but stalls on non-target std/crate syntax (e.g., `Option::as_deref`, `u32::try_from`, JSON indexing) | Provide a crisp 1–3 line syntax example on **unrelated toy data** directly—do not drip-feed L1–L4 over non-target API spelling. Note API rustiness in `Learner Knowledge Profile` without mislabeling it as a concept gap. |
| **Blank-Page Freeze** | Target function is still untouched `todo!()` / empty; running tests only panics on `todo!()` | Do **not** waste a turn on L1 ("panicked at todo"). Pick the **single smallest sub-step/test** and walk through one 2–3 step concrete input→state dry-run together before asking them to code. |
| **Compiler / Type / Borrow Wall** | Build fails on ownership, lifetimes, `Pin`, trait bounds, or type mismatch | Enter the **4-Level Hint Ladder** (often L1+L2 when compiler output is noisy), checking whether the root cause is a language mental-model gap or syntax friction. |
| **Logic / Edge-Case Failure** | Compiles, fails specific acceptance or transfer tests | Enter the **4-Level Hint Ladder** starting at L1, narrowing to one failing test command when many tests fail at once. |
| **Concept / Requirement Confusion** | Learner asks *"why does this rule exist?"* or misunderstands protocol/domain semantics | Give a concise zero-spoiler background/rationale explanation (see `references/knowledge-calibration.md`) and update `Learner Knowledge Profile`. |

### 3.2 Four-Level Hint Ladder

For compiler, type, borrow, and logic failures, start low and escalate **at most one level per turn** unless the learner explicitly requests a stronger hint (e.g., "give me a more concrete hint"). Explain clearly so each hint builds transferable debugging instincts. Treat every hint escalation (especially L3–L4) as calibration evidence: update `Observed Gaps / Shaky` in `.learn/PROGRESS.md`'s `Learner Knowledge Profile` whenever a missing prerequisite or mental-model gap surfaces.

| Level | Name | What to Provide | What NOT to Provide |
| :--- | :--- | :--- | :--- |
| **L1** | **Observed Phenomenon** | Distill the exact compiler/runtime failure and contrast *actual* vs *expected* behavior in plain terms. | Do not diagnose the exact line fix or show replacement code. |
| **L2** | **Pointer & Clue** | Point to the exact file/line/type signature causing the mismatch, plus the relevant official doc concept or reference source line. | Do not explain the full solution structure or write code. |
| **L3** | **Mechanism & Rule** | Explain the underlying language rule, ownership/lifetime constraint, protocol state transition, or source-vs-target mental model shift (e.g., why Rust requires `Pin` for self-referential futures whereas JS/TS heap-allocates generator frames). | Do not write drop-in code for their specific file. |
| **L4** | **Local Pseudocode or Minimal Counterexample** | Sketch a 3–6 line structural pseudocode outline OR a tiny standalone toy snippet illustrating the pattern on unrelated data. | Still do not edit their file or dump the complete drop-in patch. |

### 3.3 Post-L4 & Repeated-Stall Recovery Protocol

If the learner remains stuck after **L4** or stalls for **2–3 consecutive turns** on the same blocker without explicitly asking for the answer, **stop repeating L4**. Proactively offer 2–3 concrete, momentum-preserving recovery options and let them pick:

1. **Narrow the Test Window**: Run only one smallest targeted test (e.g., `cargo test ... <single_test_name>`) so they get one fast green checkpoint before tackling edge cases.
2. **Concrete State-Trace Dry-Run**: Walk through one minimal 2–3 frame example together in a quick input → state table → output trace before touching code.
3. **Isolated Micro-Playground**: Create a tiny standalone runnable sandbox (e.g., a 20-line toy binary/crate/script on unrelated data) that demonstrates *only* the stuck mechanism (such as a toy executor/waker or tiny borrow/Pin demo) without spoiling the stage file.
4. **Scope Split / Micro-Stage**: Branch a focused prerequisite micro-stage (`<id>a`) before the blocked stage, or defer a secondary sub-goal into a follow-up micro-stage (`<id>b`).
5. **Scoped Opt-In Escape Hatch**: Explicitly ask if they want to see a working reference snippet for *only* the stuck sub-part (recorded under `Assisted Points` and `Deferred Re-checks`) so a single stubborn detail never kills overall momentum.

---

## 4. Anti-Bypass Audit (Complete Change-Set Review)

Passing tests is necessary, **never sufficient**. After acceptance tests go green, inspect the complete change set against the stage's diff anchor:

1. In a Git workspace, run `git status --short --untracked-files=all` to enumerate modified files and every untracked file, including files inside new directories. In a non-Git workspace, record that no Git diff is available, verify the recorded scaffold content hashes, and read every learner-owned file directly.
2. For a commit SHA anchor, inspect `git diff <anchor> --`, which includes staged and unstaged tracked changes. For an uncommitted scaffold anchor, inspect both `git diff` and `git diff --cached`, then recompute `git hash-object --no-filters <path>` for every recorded scaffold path. Hash mismatches in agent-owned acceptance harnesses or fixtures block `Functional: pass` until explained because the acceptance contract may have changed; hash changes in learner-owned target stubs are expected and require full-content review.
3. Read every untracked learner-owned file directly because Git diffs omit untracked content. An empty diff does not prove an empty change set. Also read any learner-owned file named by the stage card even when it is ignored or otherwise absent from status. Keep the review read-only: do not modify the index or working tree to produce a diff.

After a legitimate agent-authored harness fix or anti-bypass test addition, refresh that path's recorded uncommitted scaffold hash and note the reason in the Verified Evidence Log before rerunning the review. Learner target files retain their original anchor hashes so their expected changes remain visible.

Then verify these questions:

1. **Concept Exercised**: Did the implementation actually use the stage's primary mechanism, or did it route around it?
   - *Streaming / Async*: Did they buffer the entire payload (`.collect()`, `read_to_string()`, `await all`) before emitting events?
   - *Language Feature*: Did they dodge ownership/lifetimes/generics via blanket `.clone()`, `Box::leak`, `unsafe`, `as any`, or dynamic untyped maps when typed/borrowed handling was the point?
   - *Library / Lifecycle*: Did they open resources without cleanup/cancellation, swallow errors with `.unwrap()` / empty `catch`, or ignore backpressure/timeouts?
   - *Reference Port*: Did they hardcode fixture outputs or copy source-language anti-patterns without engaging with the target language's core abstraction?
2. **Genuine Behavior vs Hardcoding**: Would the code still work if chunk boundaries, payload order, or error timing changed?
3. **If a Bypass Is Found**:
   - Do **not** mark `Functional: pass`.
   - Do **not** fix their code for them.
   - Update `Observed Gaps / Shaky` in `Learner Knowledge Profile` if the shortcut contradicts an assumed or self-reported mastery.
   - Praise what works, then concretely explain the bypass ("Right now `parse_stream` reads the full body with `text().await` before splitting lines, so the first token cannot arrive until the HTTP response closes").
   - Either add/strengthen a targeted test that fails under the bypass (e.g., a mock stream that sends chunk 1, waits for the consumer to observe event 1, and *only then* sends chunk 2) OR state the structural refactor required, then let the learner iterate.

---

## 5. Transfer Challenge Protocol

A Transfer Challenge tests whether the learner can **apply the same concept under a changed condition** rather than having memorized one happy path.

### Good Transfer Patterns (Pick One, ~10–15 min)
1. **Boundary Perturbation**: Split an SSE frame or multi-byte UTF-8 character right across two network chunks; pass empty/malformed/out-of-order inputs.
2. **Injected Fault or Cancellation**: Drop the consumer mid-stream (verify cleanup/cancellation), inject a mid-stream HTTP/network error, or trigger a timeout.
3. **Constraint Shift**: Change a trait bound (e.g., require `Send + 'static`), swap an input source (in-memory reader → async socket), or add a new event variant.
4. **Targeted Mechanism Check** *(recommended when Functional passed after L3–L4 hints, an assisted solution, or subtle trial-and-error; optional companion otherwise, 1–2 sentences)*: Ask one sharp counterfactual ("If the caller stops polling after the second event, what happens to the underlying HTTP connection in your implementation vs TypeScript's `AsyncGenerator`?") to verify genuine understanding before promoting the concept to `Verified / Solid` in `Learner Knowledge Profile`.

### Recording Functional vs Transfer Separately
- Never block the learner indefinitely if they want to keep momentum.
- If they complete and pass the variation:
  - Record `Functional: pass` and `Transfer: pass` with concrete evidence in `.learn/PROGRESS.md`, retaining all prior `Transfer Attempts`, and promote the proven concept(s) to `Verified / Solid` in `Learner Knowledge Profile`.
- If they attempt the variation but its checks fail:
  - Preserve `Functional: pass`, append the exact command and observed failure to `Transfer Attempts`, record `Transfer: failed`, and keep the stage status `functional_passed_awaiting_transfer`.
  - Set `Next Concrete Action` to the retry command, record any persistent misconception under `Stuck Points` and `Observed Gaps / Shaky`, and use the hint ladder for the variation. The learner may retry or explicitly skip later.
- If they explicitly ask to skip the transfer challenge (e.g., "skip transfer for now, move to stage 2"):
  - Record `Functional: pass` and `Transfer: skipped` separately, whether or not a failed attempt preceded the skip; retain all prior `Transfer Attempts` unchanged, and avoid promoting the unverified transfer edge to `Verified / Solid`.
  - When skipping after activating a failing Transfer-only test or harness, deactivate or isolate it from the Functional and full acceptance suites while keeping ordinary Functional tests enabled. Record its exact location and reason in `Deferred Re-checks` so the next scaffold and final verification do not fail on an intentionally skipped variation.
  - Append a concrete item to `Deferred Re-checks` in `.learn/PROGRESS.md` describing the unverified variation.
  - When generating one of the next two roadmap rows, weave that variation naturally into the new stage's edge-case test or transfer challenge so the gap still gets closed organically. If no future row remains, preserve the item in the completion summary rather than silently dropping it.
