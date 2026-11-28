# Pierce

**Pierce** is a generic, language-agnostic Antigravity agent (`agy --agent pierce`) for orchestrating a full end-to-end software development flow—from requirements discovery and planning through risk-gated unified Staff-level plan review, implementation, independent verification, adaptive 2-specialist PR review, and pull request delivery.

## Development Flow

```mermaid
flowchart TD
    Start(["Task / Feature"]) --> Plan["1. Plan & Clarify (Grill-Me)"]
    Plan --> PlanCheck{"2. Risk-Gated Plan Review"}
    PlanCheck -- "High-risk / multi-PR" --> PlanReview["pierce-plan-reviewer (unified Staff, inherit, up to 5)"]
    PlanReview -- "BLOCKING" --> Plan
    PlanReview -- "LGTM" --> Approve{"3. User Plan Approval"}
    PlanCheck -- "Small low-risk (skip review)" --> Approve
    PlanCheck -- "Trivial (skip review & approval)" --> Implement
    Approve -- "Changes" --> Plan
    Approve -- "Approved" --> Implement["4. Implement on Feature Branch (Fast Waves on flash / flash_lite, Escalating to inherit / pro on Blockers)"]
    Implement --> Verify{"5. Independent Verification (pro, up to 3)"}
    Verify -- "FAIL" --> Implement
    Verify -- "PASS" --> PRReview["6. PR Review Loop (Solo or 2 specialists: inherit + pro, up to 5)"]
    PRReview -- "BLOCKING" --> Implement
    PRReview -- "LGTM" --> PR(["7. Open PR & Notify User"])
```

## High-Level Flow

1. **Plan & Clarify (`pierce-planner`)** — Runs on a high-thinking model (`inherit`) to inspect the repository (`AGENTS.md`, existing code, tests) and partition multi-file implementation plans into disjoint **Execution Waves** for parallel implementation. Pauses in **Grill-Me** mode whenever material product or design ambiguities need user clarification, and outputs the plan via an out-of-repo plan-path handoff.
2. **Plan Reviewer (`pierce-plan-reviewer`)** — A single unified Staff-level Plan Reviewer (`Model: 'inherit'`) executing a 5-step semi-deterministic **Scorecard** covering requirements, codebase grounding/concurrency/security, simplicity, behavioural test matrix & shared test helpers, and living docs. Risk-gated (default ON for multi-PR stacks, architectural/API/schema changes, or large multi-file PRs; skipped with a 1-line rationale for small, low-risk single-PRs). Iterates with `pierce-planner` up to **5** review-revision cycles until `LGTM`.
3. **User Plan Approval (`pierce`)** — Publishes the approved plan as a reviewable artifact and pauses for your sign-off before any code is written. Small, low-risk single-PRs that skip Plan Review **still pause at Step 3 for User Plan Approval**, while only genuinely trivial, mechanical changes skip both Plan Review and User Plan Approval (with a 1-line rationale, unless approval on every plan is requested).
4. **Implement (`pierce-implementer`)** — Executes fast-first parallel wave implementation across disjoint `Owned Files` starting on `Model: 'flash'` (**Gemini Hydrogen** preferred for the `'flash'` tier) or `'flash_lite'` for mechanical slices, followed by a sequential Final Integration Pass (and auto-escalating stalled or substantive failures to a fresh high-thinking `'inherit'`/`'pro'` worker).
5. **Independent Verification (`pierce-verifier`)** — Runs first on `Model: 'pro'` before PR review (strictly read-only on source code); executes every Global and PR-specific PASS criterion command (formatting, linting, build, tests). Any `FAIL` routes fixes to a high-thinking (`inherit`/`pro`) Single-Stream implementer (up to **3** verification-fix cycles) while `pierce-verifier` stays pinned on `Model: 'pro'` until `PASS`.
6. **PR Review Loop (`pierce-review-lead`)** — Always runs on `Model: 'inherit'` after verification passes, using semi-deterministic **Scorecards** and adaptive 2-tier triage: expanded `Solo` for small, low-risk diffs (including small localized code/prompt/test edits with zero concurrency/security/persistence/contract risk) or `Panel (2/2)` spawning `pierce-review-correctness` (`Model: 'inherit'` — correctness, security & behavioural testing) and `pierce-review-quality` (`Model: 'pro'` — scope, readability, docs & DAMP test readability), plus Round 2+ `Focused Re-Review (1/2: <specialist>)`. Substantive Round 1 `BLOCKING` defects or Round 2+ stalls escalate fixes to a fresh high-thinking (`inherit`/`pro`) Single-Stream implementer; every file-modifying review-fix edit must re-pass `pierce-verifier` (`pro`, up to 3 verification-fix cycles), iterating up to **5** review-fix cycles until `LGTM`.
7. **Open PR & Notify (`pierce`)** — Pushes the feature branch, opens the PR following repo conventions (`Summary` + `Changes`), reports PASS results, `Review Mode`, and `Impl Tier`, and notifies you before advancing to the next PR.

## Usage

```bash
agy --agent pierce
```

Or switch to **pierce** inside an active Antigravity CLI session via `/agents`.

## License

Licensed under the [Apache License 2.0](LICENSE).
