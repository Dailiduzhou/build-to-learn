# build-to-learn

English | [简体中文](./README.zh-CN.md)

An agent skill that turns *"I want to learn a package, language feature, core concept, or port a reference codebase"* into a **progressive, hands-on, verifiable coding project** where the learner writes the core code stage by stage.

## Install

Install with [vercel-labs/skills](https://github.com/vercel-labs/skills):

```bash
npx skills add Dailiduzhou/build-to-learn
```

## How It Works

- **One evolving runnable project**: Every stage adds one observable behavior and one primary concept to the same codebase, paired with just-in-time stage docs under `.learn/stages/` and a single progress tracker at `.learn/PROGRESS.md`.
- **Clear stage rationale & calibrated background knowledge**: Every stage explains *why it exists right now* (the concrete gap, arc position, and cost of skipping) and supplies zero-spoiler prerequisite background scaled to what the learner actually knows.
- **Continuous knowledge calibration**: Tracks a living `Learner Knowledge Profile` (`Verified / Solid`, `Self-Reported`, `Observed Gaps`, `Uncertain`) updated from workspace code, diffs, hints, transfers, and brief targeted checks—adapting background depth, scaffolding tier, diagnostic skips, and prerequisite micro-stages dynamically.
- **4 composable playbooks**: Supports learning a **library/package**, **language feature**, **core concept**, or **porting a reference codebase** (including cross-language ports with explicit source-vs-target language comparisons).
- **Dual-axis fading scaffolding & stuck triage**: Fades design/structural scaffolding across stages while allowing profile-driven orthogonal API cheat-sheets (never writing your target logic). When stuck, triages by root cause (tooling, blank-page freeze, orthogonal API syntax, compiler/logic error, or concept gap), steps through a 4-level hint ladder (`L1 → L4`), and offers structured recovery options (narrow test window, concrete dry-run trace, isolated micro-playground, or micro-stage split) if stalled past L4.
- **Dual-gate verification**: Checking a stage runs tests **and** audits the complete change set, including staged, unstaged, and untracked files, to catch concept bypasses, then unlocks a short Transfer Challenge (recorded separately from Functional acceptance; failed attempts remain visible and explicit skips create deferred re-checks).

## Usage Examples

- **Start a roadmap**: *"I'm familiar with TypeScript and basic Rust ownership. Help me learn Rust `Stream`/`Pin`/`Poll` by porting `~/code/pi/packages/ai` step by step—don't write the core code for me."*
- **Check your implementation**: *"I finished Stage 1 and `cargo test` passes—please check my implementation."*
- **Get unstuck**: *"I'm stuck on an `Unpin` compiler error in Stage 2, give me a hint without rewriting my code."*
- **Resume later**: *"Continue my learning progress from `.learn/PROGRESS.md`."*

## Repository Structure

```text
.
├── SKILL.md                              # Core workflow, entrypoints, and guardrails
└── references/
    ├── templates.md                      # .learn/PROGRESS.md and stage card templates
    ├── knowledge-calibration.md          # Continuous knowledge calibration, stage rationale, and calibrated background guide
    ├── verification-and-hints.md         # Fading scaffolding, anti-bypass audit, 4-level hints, transfer protocol
    └── playbooks/
        ├── library.md                    # Package / SDK / framework learning arc
        ├── language-feature.md           # Type system, ownership, async, runtime semantics
        ├── core-concept.md               # Protocols, algorithms, systems mechanisms
        └── reference-port.md             # Vertical-slice porting & cross-language lens
```

## License

See [LICENSE](./LICENSE).
