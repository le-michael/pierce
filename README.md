# Pierce

**Pierce** is a generic, language-agnostic Antigravity agent (`agy --agent pierce`) for orchestrating a full end-to-end software development flow—from requirements discovery and planning through hierarchical plan review, implementation, independent verification, hierarchical PR review, and pull request delivery.

## Development Flow

```mermaid
flowchart TD
    Start(["Task / Feature"]) --> Plan["1. Plan & Clarify (Grill-Me)"]
    Plan --> PlanReview{"2. Plan Review Loop (6 specialists)"}
    Plan -- "Trivial (skip review & approval)" --> Implement
    PlanReview -- "BLOCKING" --> Plan
    PlanReview -- "LGTM" --> Approve{"3. User Plan Approval"}
    Approve -- "Changes" --> Plan
    Approve -- "Approved" --> Implement["4. Implement on Feature Branch (Fast Waves on flash / flash_lite, Escalating to inherit / pro on Blockers)"]
    Implement --> Verify{"5. Independent Verification (pro)"}
    Verify -- "FAIL" --> Implement
    Verify -- "PASS" --> PRReview{"6. PR Review Loop (Solo or 5 specialists, inherit)"}
    PRReview -- "BLOCKING" --> Implement
    PRReview -- "LGTM" --> PR(["7. Open PR & Notify User"])
```

## High-Level Flow

1. **Plan & Clarify (`pierce-planner`)** — Runs on a high-thinking model (`inherit`) to inspect the repository (`AGENTS.md`, existing code, tests) and partition multi-file implementation plans into disjoint **Execution Waves** for parallel implementation. Pauses in **Grill-Me** mode whenever material product or design ambiguities need user clarification.
2. **Plan Review Loop (`pierce-plan-review-lead`)** — Invoked at the orchestrator's discretion (default on for non-trivial work). Spawns 6 parallel specialist reviewers (`requirements`, `design`, `complexity`, `testing`, `docs`, `readability`) and iterates with `pierce-planner` (up to 3 cycles) until `LGTM`.
3. **User Plan Approval (`pierce`)** — Publishes the approved plan as a reviewable artifact and pauses for your sign-off before any code is written. Genuinely trivial, mechanical changes where Plan Review is skipped also skip User Plan Approval (with a 1-line rationale, unless approval on every plan is requested).
4. **Implement (`pierce-implementer`)** — Executes fast-first parallel wave implementation across disjoint `Owned Files` starting on `Model: 'flash'` (**Gemini Hydrogen** preferred for the `'flash'` tier) or `'flash_lite'` for mechanical slices, followed by a sequential Final Integration Pass (and auto-escalating stalled or substantive failures to a fresh high-thinking `'inherit'`/`'pro'` worker).
5. **Independent Verification (`pierce-verifier`)** — Runs first on `Model: 'pro'` before PR review (strictly read-only on source code); executes every Global and PR-specific PASS criterion command (formatting, linting, build, tests). Any `FAIL` routes fixes to a high-thinking (`inherit`/`pro`) Single-Stream implementer (up to 3 cycles) while `pierce-verifier` stays pinned on `Model: 'pro'` until `PASS`.
6. **PR Review Loop (`pierce-review-lead`)** — Always runs on `Model: 'inherit'` (with 5 parallel child reviewers on `inherit`) after verification passes, using adaptive 2-tier triage (`Solo` for strictly trivial, non-logic changes or `Full Panel (5/5)` across `correctness`, `complexity`, `testing`, `readability`, `docs` for substantive or uncertain changes). Substantive Round 1 `BLOCKING` defects or Round 2+ stalls escalate fixes to a fresh high-thinking (`inherit`/`pro`) Single-Stream implementer; every file-modifying review-fix edit must re-pass `pierce-verifier` (`pro`) before re-review, iterating (up to 3 cycles) until `LGTM`.
7. **Open PR & Notify (`pierce`)** — Pushes the feature branch, opens the PR following repo conventions, and notifies you for review before advancing to the next PR.

## Usage

```bash
agy --agent pierce
```

Or switch to **pierce** inside an active Antigravity CLI session via `/agents`.

## License

Licensed under the [Apache License 2.0](LICENSE).
