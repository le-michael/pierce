# Pierce

**Pierce** is a generic, language-agnostic Antigravity agent (`agy --agent pierce`) for orchestrating a full end-to-end software development flow—from requirements discovery and planning through hierarchical reviews, implementation, independent verification, and pull request delivery.

## Development Flow

```mermaid
flowchart TD
    Start(["Task / Feature"]) --> Plan["1. Plan & Clarify (Grill-Me)"]
    Plan --> PlanReview{"2. Plan Review Loop (6 specialists)"}
    Plan -- "Trivial (skip review & approval)" --> Implement
    PlanReview -- "BLOCKING" --> Plan
    PlanReview -- "LGTM" --> Approve{"3. User Plan Approval"}
    Approve -- "Changes" --> Plan
    Approve -- "Approved" --> Implement["4. Implement on Feature Branch"]
    Implement --> PRReview{"5. PR Review Loop (Solo or 5 specialists)"}
    PRReview -- "BLOCKING" --> Implement
    PRReview -- "LGTM" --> Verify{"6. Independent Verification"}
    Verify -- "FAIL" --> Implement
    Verify -- "PASS" --> PR(["7. Open PR & Notify User"])
```

## High-Level Flow

1. **Plan & Clarify (`pierce-planner`)** — Inspects the repository (`AGENTS.md`, existing code, tests) to scope either a multi-PR requirements stack or a single-PR implementation plan. Pauses in **Grill-Me** mode whenever material product or design ambiguities need user clarification.
2. **Plan Review Loop (`pierce-plan-review-lead`)** — Invoked at the orchestrator's discretion (default on for non-trivial work). Spawns 6 parallel specialist reviewers (`requirements`, `design`, `complexity`, `testing`, `docs`, `readability`) and iterates with `pierce-planner` (up to 3 cycles) until `LGTM`.
3. **User Plan Approval (`pierce`)** — Publishes the approved plan as a reviewable artifact and pauses for your sign-off before any code is written. Genuinely trivial, mechanical changes where Plan Review is skipped also skip User Plan Approval (with a 1-line rationale, unless approval on every plan is requested).
4. **Implement (`pierce-implementer`)** — Implements code, tests, and documentation strictly within the approved plan on a clean feature branch.
5. **PR Review Loop (`pierce-review-lead`)** — Always runs with adaptive 2-tier triage: handles strictly trivial, non-logic changes via a direct solo review or spawns all 5 parallel specialist code reviewers (`correctness`, `complexity`, `testing`, `readability`, `docs`) for all substantive or uncertain changes, iterating with `pierce-implementer` (up to 3 cycles) until `LGTM`.
6. **Independent Verification (`pierce-verifier`)** — Strictly read-only on source code; executes every Global and PR-specific PASS criterion command (formatting, linting, build, tests) and must return `PASS`.
7. **Open PR & Notify (`pierce`)** — Pushes the feature branch, opens the PR following repo conventions, and notifies you for review before advancing to the next PR.

## Usage

```bash
agy --agent pierce
```

Or switch to **pierce** inside an active Antigravity CLI session via `/agents`.

## License

Licensed under the [Apache License 2.0](LICENSE).
