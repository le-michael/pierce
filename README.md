# Pierce

**Pierce** is a generic, language-agnostic agentic dev loop for AI coding agents. It takes a task from idea to pull request: plan, review the plan, implement, verify, review the code, and open the PR, looping back whenever a step finds problems.

## How It Works

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "ui-monospace, SFMono-Regular, Menlo, Consolas, monospace", "fontSize": "13px", "lineColor": "#8c959f", "edgeLabelBackground": "#eaeef2"}, "themeCSS": ".node rect { filter: drop-shadow(5px 5px 0 #8c959f); } .edgeLabel { font-weight: bold; color: #3d444d; line-height: 1.8; }", "flowchart": {"curve": "linear", "nodeSpacing": 50, "rankSpacing": 40}}}%%
flowchart TD
    Task["TASK<br/>(you)"] --> Plan["PLAN<br/>(pierce-planner)"]
    Plan --> PlanReview["PLAN REVIEW<br/>(pierce-plan-reviewer)"]
    PlanReview --> Approve["APPROVAL — OPTIONAL<br/>(you)"]
    Approve --> Implement["IMPLEMENT<br/>(pierce-implementer)"]
    Implement --> Verify["VERIFY<br/>(pierce-verifier)"]
    Verify --> Review["CODE REVIEW<br/>(pierce-review-lead)"]
    Review --> PR["OPEN PR<br/>(pierce)"]

    PlanReview -. "#nbsp;#nbsp;changes requested#nbsp;#nbsp;" .-> Plan
    Approve -. "#nbsp;#nbsp;changes requested#nbsp;#nbsp;" .-> Plan
    Verify -. "#nbsp;#nbsp;checks failed#nbsp;#nbsp;" .-> Implement
    Review -. "#nbsp;#nbsp;changes requested#nbsp;#nbsp;" .-> Implement

    classDef step fill:#ffffff,stroke:#3d444d,stroke-width:2px,color:#3d444d,font-weight:bold
    classDef endpoint fill:#3d444d,stroke:#3d444d,stroke-width:2px,color:#ffffff,font-weight:bold
    class Plan,PlanReview,Approve,Implement,Verify,Review step
    class Task,PR endpoint
```

1. **Plan:** Reads the repo and turns the task into a concrete, scoped plan. Asks you questions when requirements are ambiguous.
2. **Plan Review:** A senior-level reviewer checks the plan for gaps, risks, and over-engineering. Skipped for small, low-risk changes.
3. **Your Approval:** You sign off on the plan before any code is written. This step is optional: ask Pierce to run autonomously and it skips approval. Trivial changes skip it automatically.
4. **Implement:** Writes the code, tests, and doc updates, running independent pieces in parallel.
5. **Verify:** Independently runs the repo's formatters, linters, build, and tests.
6. **Code Review:** Reviewers check correctness, security, test quality, readability, and scope.
7. **Open PR:** Pushes the branch, opens the PR, and reports back to you.
8. **End-of-Stack Simplify & Dedupe (multi-PR stacks):** After the final PR of a multi-PR stack opens, runs a cumulative **Simplify & Dedupe** sweep (`pierce-review-lead`) to trim cross-PR duplication, tighten control flow, and minimize unnecessary diff churn—cutting a final `refactor:` cleanup PR only when actionable wins are found.

Each loop has a retry limit and escalates to a stronger model when it gets stuck.

## Principles

- **Grounded in your repo:** Follows `AGENTS.md`, existing patterns, and the CI commands you already use.
- **Pragmatic, never lazy:** Prefers the simplest complete solution, with no over-engineering and no half-measures.
- **Readable, behavioural tests:** Tests go through public APIs, follow DAMP over DRY, and reuse shared test helpers.
- **You stay in control:** Asks before guessing, and pauses for your approval before writing code unless you opt into autonomous mode.

## Agents

| Agent | Role |
|---|---|
| `pierce` | Orchestrates the loop |
| `pierce-planner` | Plans and clarifies requirements |
| `pierce-plan-reviewer` | Reviews plans |
| `pierce-implementer` | Writes code and tests |
| `pierce-verifier` | Runs checks and tests |
| `pierce-review-lead` | Leads code review and Simplify & Dedupe diff-reviewability audits |
| `pierce-review-correctness` | Reviews correctness, security, and test behaviour |
| `pierce-review-quality` | Reviews scope, readability, docs, and test readability |

## Installation

Ask your agent to install it:

```text
Install the Pierce plugin from https://github.com/le-michael/pierce
```

## Usage

Start a session with the `pierce` agent and describe your task. You can also invoke **Simplify & Dedupe** standalone on any existing branch, commit range, or PR stack to tighten logic, remove duplication, and minimize unnecessary diff churn before review.

**Antigravity:**

```bash
agy --agent pierce
```

Or switch to **pierce** inside an active session via `/agents`.

## License

Licensed under the [Apache License 2.0](LICENSE).
