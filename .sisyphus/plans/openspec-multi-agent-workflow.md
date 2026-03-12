# OpenSpec Multi-Agent Development Workflow

## TL;DR

> **Quick Summary**: Standardize this greenfield game backoffice project around a root-level `openspec/` workflow before any coding starts, so backend, frontend, review, and fix agents can collaborate against the same capability contracts, review gates, and progress ledger.
>
> **Deliverables**:
> - Root-level OpenSpec baseline (`openspec/`, `AGENTS.md`, `project.md`)
> - Shared execution ledger at `openspec/progress.md`
> - Capability-sliced change workflow with contract-first parallel FE/BE execution
> - Two-pass review and fix loop standard for every feature
> - Milestone gate definitions and atomic commit policy
>
> **Estimated Effort**: Medium
> **Parallel Execution**: YES - 3 waves
> **Critical Path**: Task 1 -> Task 5 -> Task 8 -> Task 11 -> Final Verification

---

## Context

### Original Request
Define a development workflow specification before implementation starts. The workflow must use OpenSpec to unify multi-agent development for a game backoffice project. Agents include backend dev, frontend dev, review, and fix. Every feature must be reviewed at least twice, and all agents must record their work to a shared progress file.

### Interview Summary
**Key Discussions**:
- Project scope remains based on `game-design.md`, but no implementation should start yet.
- Development workflow is milestone-driven, and each milestone must end in a runnable/verifiable state.
- OpenSpec should live at project root as `openspec/` for this project.
- Shared progress file should live at `openspec/progress.md`.
- OpenSpec changes should be sliced by feature/capability, while milestones only sequence groups of changes.
- Within a change, frontend and backend agents should work in parallel only after a contract is agreed.
- The same review agent performs review 1 and review 2, with fix work in between.
- Shared logging should use a concise template, not a heavy form.

**Research Findings**:
- Workspace is effectively greenfield: only `game-design.md` and the planning draft exist.
- OpenSpec docs indicate `init` establishes shared context files and a spec/change workflow.
- OpenSpec workflow is proposal -> tasks/spec deltas -> implementation -> archive.

### Metis Review
**Identified Gaps** (addressed):
- Review stages were too vague; this plan separates contract gating, review 1, fix loop, and review 2 responsibilities.
- Parallel FE/BE execution needed a shared contract source of truth; this plan defaults to contract-first capability artifacts before coding.
- Progress logging needed collision prevention; this plan uses append-only entries with explicit owner/status transitions.
- Atomic commit expectations were missing; this plan defines one capability concern per commit and green checks per commit.

---

## Work Objectives

### Core Objective
Create a single operating workflow that all agents follow before and during implementation, so OpenSpec becomes the source of truth for capability scope, contracts, progress, reviews, and completion gates.

### Concrete Deliverables
- A root-level OpenSpec operating structure for this project
- A documented `openspec/progress.md` append-only logging convention
- A capability-based change lifecycle for planning, execution, review, fix, and archive
- A contract-first rule set that enables backend and frontend agents to work in parallel safely
- A two-pass review policy with explicit exit criteria and escalation rules
- A milestone acceptance model tied to runnable verification commands

### Definition of Done
- [ ] Workflow baseline files and directories are defined with clear ownership and usage rules
- [ ] Every capability change has a required lifecycle from proposal through archive
- [ ] Every agent role has a bounded responsibility set and handoff rule
- [ ] `openspec/progress.md` has a required entry schema and update protocol
- [ ] Review 1, fix, and review 2 have distinct pass/fail expectations
- [ ] Milestone completion is tied to executable verification, not informal status claims

### Must Have
- OpenSpec initialized before project implementation begins
- `openspec/` used as the collaboration root for change work
- `openspec/progress.md` used as the single shared execution ledger
- Capability-level change slicing, not giant milestone-wide change folders
- Contract-first FE/BE parallel workflow
- Same review agent performing both mandatory review passes

### Must NOT Have (Guardrails)
- No coding before the capability contract, tasks, and acceptance scenarios exist
- No milestone defined only by partial code completion; every milestone must end runnable
- No mixing unrelated capabilities into one change or one commit
- No review phase that only says "looks good" without checklist evidence
- No out-of-band progress tracking that bypasses `openspec/progress.md`
- No silent contract changes after parallel FE/BE work starts

---

## Verification Strategy

> **ZERO HUMAN INTERVENTION** — workflow verification must be executable by agents using commands, file checks, and validation steps.

### Test Decision
- **Infrastructure exists**: NO
- **Automated tests**: None for the workflow baseline itself
- **Framework**: none
- **Verification mode**: executable QA and validation commands

### QA Policy
Every task in this workflow plan must define agent-executed checks such as file existence checks, `openspec validate`, generated artifact inspection, and milestone dry-run evidence.

- **Workflow docs**: Use file existence and content checks via read/search
- **OpenSpec structure**: Use CLI commands and validation output
- **Progress logging**: Use append/read verification against `openspec/progress.md`
- **Milestone dry-runs**: Use shell commands to confirm required commands and artifact paths are executable

Evidence saved to `.sisyphus/evidence/task-{N}-{scenario-slug}.{ext}`.

---

## Execution Strategy

### Parallel Execution Waves

> Maximize throughput by setting foundational rules first, then split independent workflow modules, then perform a dry-run against one sample capability.

```text
Wave 1 (Start Immediately - baseline and governance):
├── Task 1: Initialize OpenSpec root baseline [quick]
├── Task 2: Define project context and tool rules [writing]
├── Task 3: Define agent role charter [writing]
├── Task 4: Define shared progress ledger [writing]
└── Task 5: Define contract-first capability template [unspecified-high]

Wave 2 (After Wave 1 - lifecycle and control gates):
├── Task 6: Define change slicing and milestone mapping [deep]
├── Task 7: Define FE/BE parallel execution protocol [deep]
├── Task 8: Define review/fix/review gate [unspecified-high]
├── Task 9: Define atomic commit and merge policy [unspecified-high]
└── Task 10: Define milestone runnable verification standard [deep]

Wave 3 (After Wave 2 - operationalize the workflow):
├── Task 11: Create first-change template pack [writing]
├── Task 12: Dry-run the workflow on one sample capability [deep]
└── Task 13: Create operator runbook for daily multi-agent use [writing]

Wave FINAL (After ALL tasks - independent review, 4 parallel):
├── Task F1: Plan compliance audit (oracle)
├── Task F2: Workflow quality review (unspecified-high)
├── Task F3: Real workflow dry-run QA (deep)
└── Task F4: Scope fidelity check (deep)

Critical Path: Task 1 -> Task 5 -> Task 8 -> Task 12 -> F1-F4
Parallel Speedup: ~60% faster than sequential
Max Concurrent: 5
```

### Dependency Matrix

- **1**: None -> 6, 11, 13
- **2**: None -> 6, 7, 10, 13
- **3**: None -> 7, 8, 13
- **4**: None -> 8, 12, 13
- **5**: None -> 6, 7, 8, 11, 12
- **6**: 1, 2, 5 -> 12, 13
- **7**: 2, 3, 5 -> 12, 13
- **8**: 3, 4, 5 -> 12, 13
- **9**: 1, 4 -> 12, 13
- **10**: 2, 5 -> 12, 13
- **11**: 1, 5 -> 12, 13
- **12**: 4, 5, 6, 7, 8, 9, 10, 11 -> F1, F2, F3, F4
- **13**: 1, 2, 3, 4, 6, 7, 8, 9, 10, 11 -> F1, F2, F4

### Agent Dispatch Summary

- **1**: **5** - T1 `quick`, T2 `writing`, T3 `writing`, T4 `writing`, T5 `unspecified-high`
- **2**: **5** - T6 `deep`, T7 `deep`, T8 `unspecified-high`, T9 `unspecified-high`, T10 `deep`
- **3**: **3** - T11 `writing`, T12 `deep`, T13 `writing`
- **FINAL**: **4** - F1 `oracle`, F2 `unspecified-high`, F3 `deep`, F4 `deep`

---

## TODOs

> Implementation + validation = one task. Every task includes QA scenarios.

- [ ] 1. Initialize OpenSpec root baseline

  **What to do**:
  - Run `openspec init` at project root and normalize the project to use a root `openspec/` collaboration directory.
  - Ensure root-level context entrypoints exist and point all agents to the same workflow source.
  - Record the initialization event in `openspec/progress.md` as the first execution entry.

  **Must NOT do**:
  - Do not start product feature implementation.
  - Do not create tool-specific workflow files that contradict the agreed OpenSpec baseline.

  **Recommended Agent Profile**:
  - **Category**: `quick`
    - Reason: mostly setup and normalization work.
  - **Skills**: `[]`
  - **Skills Evaluated but Omitted**:
    - `git-master`: no git operation is required for the workflow baseline itself.

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1 (with Tasks 2, 3, 4, 5)
  - **Blocks**: 6, 11, 13
  - **Blocked By**: None

  **References**:
  - `game-design.md:57` - Confirms the project is front/back separated, which the root workflow must reflect.
  - `game-design.md:97` - Confirms the modular monolith direction that the workflow should preserve.
  - `https://thedocs.io/openspec/cli/init/` - Describes what `openspec init` is expected to create.
  - `https://thedocs.io/openspec/concepts/directory-structure/` - Defines the intended separation between specs and changes.

  **Acceptance Criteria**:
  - [ ] Root workflow entrypoints exist and clearly direct agents to `openspec/`.
  - [ ] `openspec/` exists with a valid baseline structure.
  - [ ] `openspec/progress.md` exists and contains an initialization entry.

  **QA Scenarios**:
  ```text
  Scenario: OpenSpec baseline exists
    Tool: Bash
    Preconditions: project root available
    Steps:
      1. Run `openspec init .`
      2. List root files and `openspec/` contents
      3. Confirm `AGENTS.md`, `project.md`, `openspec/`, and `openspec/progress.md` exist
    Expected Result: baseline files/directories exist with no missing required item
    Failure Indicators: init fails, directory mismatch, or progress file absent
    Evidence: .sisyphus/evidence/task-1-openspec-baseline.txt

  Scenario: Initialization recorded
    Tool: Bash
    Preconditions: `openspec/progress.md` exists
    Steps:
      1. Read `openspec/progress.md`
      2. Verify first entry states initialization action, agent, and timestamp
    Expected Result: append-only log begins with a valid initialization record
    Evidence: .sisyphus/evidence/task-1-progress-entry.txt
  ```

  **Commit**: YES
  - Message: `docs(workflow): initialize openspec collaboration baseline`
  - Files: `AGENTS.md`, `project.md`, `openspec/`
  - Pre-commit: `openspec validate`

- [ ] 2. Define project context and tool rules

  **What to do**:
  - Populate the project context document so every agent sees the fixed stack, product scope, non-goals, and deployment target.
  - Add explicit tool and workflow rules for this project's OpenCode/OpenSpec usage.
  - Make the document point to `game-design.md` as product scope reference and to `openspec/progress.md` as execution ledger.

  **Must NOT do**:
  - Do not duplicate the full design doc verbatim.
  - Do not put implementation tasks inside the project context file.

  **Recommended Agent Profile**:
  - **Category**: `writing`
    - Reason: this is canonical documentation and process framing.
  - **Skills**: `[]`

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1
  - **Blocks**: 6, 7, 10, 13
  - **Blocked By**: None

  **References**:
  - `game-design.md:21` - Defines the project goals that should become stable context.
  - `game-design.md:34` - Defines in-scope and out-of-scope boundaries that agents must not violate.
  - `game-design.md:695` - Locks the chosen stack for future agents.
  - `.sisyphus/drafts/game-backoffice-project.md:1` - Captures the agreed workflow and MVP decisions from the interview.

  **Acceptance Criteria**:
  - [ ] Project context file names the fixed stack, MVP scope, and explicit non-goals.
  - [ ] Tool rules mention capability slicing, two-pass review, and root `openspec/progress.md` usage.
  - [ ] Context links back to `game-design.md` and the workflow ledger.

  **QA Scenarios**:
  ```text
  Scenario: Project context covers required decisions
    Tool: Bash
    Preconditions: context files written
    Steps:
      1. Read `project.md`
      2. Search for stack, MVP scope, non-goals, and deployment target
      3. Search for `openspec/progress.md` usage guidance
    Expected Result: all required workflow decisions are present in one place
    Failure Indicators: missing scope boundaries or missing progress-log reference
    Evidence: .sisyphus/evidence/task-2-project-context.txt

  Scenario: Tool rules do not contradict agreed process
    Tool: Bash
    Preconditions: agent rule files exist
    Steps:
      1. Read `AGENTS.md`
      2. Verify it requires contract-first, two-pass review, and no implementation before spec readiness
    Expected Result: agent instructions align with agreed workflow
    Evidence: .sisyphus/evidence/task-2-agent-rules.txt
  ```

  **Commit**: YES
  - Message: `docs(workflow): define project context and agent rules`
  - Files: `project.md`, `AGENTS.md`
  - Pre-commit: `openspec validate`

- [ ] 3. Define agent role charter

  **What to do**:
  - Write a clear role charter for backend dev, frontend dev, review, and fix agents.
  - Define inputs, outputs, and forbidden behaviors for each role.
  - Specify handoff rules so agents know when they can claim or release a capability change.

  **Must NOT do**:
  - Do not let review or fix roles become feature owners.
  - Do not create role overlap that causes duplicate ownership of the same task.

  **Recommended Agent Profile**:
  - **Category**: `writing`
    - Reason: role contracts must be explicit and easy to audit.
  - **Skills**: `[]`

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1
  - **Blocks**: 7, 8, 13
  - **Blocked By**: None

  **References**:
  - `.sisyphus/drafts/game-backoffice-project.md:1` - Contains the user-approved four-agent model and review policy.
  - `https://thedocs.io/openspec/concepts/workflow/` - Provides the high-level stage model the roles must fit into.

  **Acceptance Criteria**:
  - [ ] Each role has a scope, entry condition, exit condition, and forbidden action list.
  - [ ] Review role explicitly distinguishes review 1 from review 2.
  - [ ] Fix role is limited to defect closure, not opportunistic refactors.

  **QA Scenarios**:
  ```text
  Scenario: Role charter is complete
    Tool: Bash
    Preconditions: role charter file exists
    Steps:
      1. Read the role section
      2. Confirm all four agents are listed
      3. Confirm each role has inputs, outputs, handoff, and prohibited actions
    Expected Result: no role is ambiguous or missing controls
    Failure Indicators: role overlap or missing handoff guidance
    Evidence: .sisyphus/evidence/task-3-role-charter.txt

  Scenario: Review stages are distinct
    Tool: Bash
    Preconditions: role charter file exists
    Steps:
      1. Search for `review 1` and `review 2`
      2. Compare listed objectives and pass/fail rules
    Expected Result: the two review passes are not duplicates
    Evidence: .sisyphus/evidence/task-3-review-stages.txt
  ```

  **Commit**: YES
  - Message: `docs(workflow): define multi-agent role charter`
  - Files: `openspec/` workflow docs
  - Pre-commit: `openspec validate`

- [ ] 4. Define shared progress ledger

  **What to do**:
  - Create the concise append-only schema for `openspec/progress.md`.
  - Require the minimum fields: timestamp, change-id, agent, stage, action, result, blocked-by/issue, next-step.
  - Define the update protocol so the acting agent appends one new line on every state transition and never rewrites history.

  **Must NOT do**:
  - Do not allow free-form logging with missing ownership or next-step data.
  - Do not allow agents to use separate private progress files.

  **Recommended Agent Profile**:
  - **Category**: `writing`
    - Reason: this is a process artifact used by every agent.
  - **Skills**: `[]`

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1
  - **Blocks**: 8, 9, 12, 13
  - **Blocked By**: None

  **References**:
  - `.sisyphus/drafts/game-backoffice-project.md:1` - Captures the agreed single global log and concise template preference.
  - `https://thedocs.io/openspec/concepts/workflow/` - Explains why task tracking and change stages must stay aligned.

  **Acceptance Criteria**:
  - [ ] `openspec/progress.md` template is concise and mandatory-field based.
  - [ ] Update protocol explicitly says append-only and one entry per state transition.
  - [ ] Ownership rule explicitly says the acting agent writes its own transition entry immediately after each action.
  - [ ] Blocking issues and next steps are mandatory fields.

  **QA Scenarios**:
  ```text
  Scenario: Progress template is enforceable
    Tool: Bash
    Preconditions: `openspec/progress.md` exists
    Steps:
      1. Read the template section
      2. Verify required fields: timestamp, change-id, agent, stage, action, result, blocked-by/issue, next-step
    Expected Result: schema is concise but sufficient for coordination
    Failure Indicators: missing change-id, missing result, or missing next-step
    Evidence: .sisyphus/evidence/task-4-progress-schema.txt

  Scenario: Append-only rule is explicit
    Tool: Bash
    Preconditions: update protocol documented
    Steps:
      1. Read update rules
      2. Verify they forbid rewriting prior entries and require new appended entries for every transition
    Expected Result: concurrency-safe logging rule is documented
    Evidence: .sisyphus/evidence/task-4-append-only.txt
  ```

  **Commit**: YES
  - Message: `docs(workflow): define shared progress ledger`
  - Files: `openspec/progress.md`, workflow docs
  - Pre-commit: `openspec validate`

- [ ] 5. Define contract-first capability template

  **What to do**:
  - Create the required template for every capability change: goal, scope, non-goals, contract artifact, example payloads, error cases, tasks, verification commands, rollback note.
  - Define the contract source of truth for this project as OpenAPI plus example JSON payloads before FE/BE parallel work starts.
  - Require example request/response pairs and failure payloads as part of readiness.

  **Must NOT do**:
  - Do not let a capability start with only a vague requirement statement.
  - Do not allow FE/BE implementation to begin without error-case examples.

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
    - Reason: this is the core control point for parallel development safety.
  - **Skills**: `[]`

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1
  - **Blocks**: 6, 7, 8, 11, 12
  - **Blocked By**: None

  **References**:
  - `game-design.md:155` - Reinforces layered responsibilities, which the capability contract must support.
  - `game-design.md:1097` - Shows API/UI pairings that should be reflected in contract-ready capability slices.
  - `https://thedocs.io/openspec/concepts/workflow/` - Establishes specs and tasks before implementation.
  - `https://thedocs.io/openspec/concepts/directory-structure/` - Shows where active capability changes should live.

  **Acceptance Criteria**:
  - [ ] Every capability template includes scope, non-goals, contract, examples, errors, tasks, and verification commands.
  - [ ] OpenAPI plus example JSON payloads is named as the contract source of truth.
  - [ ] Contract readiness is an explicit precondition for FE/BE development.
  - [ ] Rollback note is required for every capability slice.

  **QA Scenarios**:
  ```text
  Scenario: Capability template is complete
    Tool: Bash
    Preconditions: capability template file exists
    Steps:
      1. Read the template
      2. Verify required sections: goal, scope, non-goals, contract, examples, errors, tasks, verification, rollback
    Expected Result: no capability can start without the full readiness set
    Failure Indicators: missing non-goals, missing error examples, or missing rollback note
    Evidence: .sisyphus/evidence/task-5-capability-template.txt

  Scenario: Contract-first rule is explicit
    Tool: Bash
    Preconditions: execution rules documented
    Steps:
      1. Search workflow docs for contract readiness gate
      2. Confirm FE/BE cannot start before contract and examples are approved
    Expected Result: parallel work is contract-gated
    Evidence: .sisyphus/evidence/task-5-contract-gate.txt
  ```

  **Commit**: YES
  - Message: `docs(workflow): define capability contract template`
  - Files: `openspec/changes/` templates, workflow docs
  - Pre-commit: `openspec validate`

- [ ] 6. Define change slicing and milestone mapping

  **What to do**:
  - Specify how one milestone contains multiple capability-scoped changes.
  - Define slicing rules so each change stays small enough for atomic commits and reviewable scope.
  - Add a mapping rule from milestone goal -> capability list -> verification target.

  **Must NOT do**:
  - Do not let a milestone become one monolithic change.
  - Do not let one change span unrelated backend and frontend concerns without a shared contract reason.

  **Recommended Agent Profile**:
  - **Category**: `deep`
    - Reason: this determines long-term planning granularity and dependency flow.
  - **Skills**: `[]`

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2 (with Tasks 7, 8, 9, 10)
  - **Blocks**: 12, 13
  - **Blocked By**: 1, 2, 5

  **References**:
  - `game-design.md:1591` - Existing phased guidance informs milestone sequencing.
  - `.sisyphus/drafts/game-backoffice-project.md:1` - Records the user-approved milestone-driven approach and capability slicing decision.
  - `https://thedocs.io/openspec/concepts/directory-structure/` - Confirms change folders are the unit of active work.

  **Acceptance Criteria**:
  - [ ] Slicing rules explicitly cap a change to one capability concern.
  - [ ] Milestone mapping explains how multiple changes roll up to one runnable outcome.
  - [ ] Oversized changes have a mandatory re-slicing rule.

  **QA Scenarios**:
  ```text
  Scenario: Milestone-to-change mapping is explicit
    Tool: Bash
    Preconditions: mapping guidance exists
    Steps:
      1. Read milestone mapping section
      2. Verify milestones point to multiple capability changes and one runnable target
    Expected Result: milestone scheduling is separate from capability slicing
    Evidence: .sisyphus/evidence/task-6-mapping.txt

  Scenario: Oversized change prevention exists
    Tool: Bash
    Preconditions: slicing rules documented
    Steps:
      1. Search for re-slice or split rule
      2. Confirm oversized changes must be broken down before implementation
    Expected Result: workflow prevents monolithic change folders
    Evidence: .sisyphus/evidence/task-6-reslice.txt
  ```

  **Commit**: YES
  - Message: `docs(workflow): define change slicing and milestone mapping`
  - Files: workflow docs
  - Pre-commit: `openspec validate`

- [ ] 7. Define FE/BE parallel execution protocol

  **What to do**:
  - Define how backend and frontend agents claim a capability after contract approval.
  - Specify contract parity rules, mock/fixture usage, and when one side may proceed with stubs.
  - Define when a capability must pause because the contract changed after parallel work began.

  **Must NOT do**:
  - Do not let frontend invent payloads that are not in the contract examples.
  - Do not let backend break the agreed contract without reopening the capability spec.

  **Recommended Agent Profile**:
  - **Category**: `deep`
    - Reason: this governs cross-layer concurrency and drift prevention.
  - **Skills**: `[]`

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2
  - **Blocks**: 12, 13
  - **Blocked By**: 2, 3, 5

  **References**:
  - `game-design.md:58` - Confirms front/back separation and the need for clear contracts.
  - `game-design.md:129` - Shows frontend module boundaries that will participate in parallel work.
  - `game-design.md:111` - Shows backend module boundaries that must align with the same capability contract.
  - `.sisyphus/drafts/game-backoffice-project.md:1` - Confirms contract-first then parallel is the agreed workflow.

  **Acceptance Criteria**:
  - [ ] Protocol defines claim/start conditions for FE and BE agents.
  - [ ] Protocol states what fixture or stub strategy is allowed while the other side is incomplete.
  - [ ] Contract drift triggers a mandatory pause/reopen rule.

  **QA Scenarios**:
  ```text
  Scenario: Parallel-start gate is explicit
    Tool: Bash
    Preconditions: protocol documented
    Steps:
      1. Read the FE/BE execution section
      2. Verify both agents require approved contract examples before starting
    Expected Result: no parallel implementation can begin from ambiguous payloads
    Evidence: .sisyphus/evidence/task-7-parallel-gate.txt

  Scenario: Contract drift handling exists
    Tool: Bash
    Preconditions: protocol documented
    Steps:
      1. Search for contract-change handling after implementation starts
      2. Confirm work must pause and spec must reopen or update
    Expected Result: drift is handled through process, not ad hoc fixes
    Evidence: .sisyphus/evidence/task-7-drift.txt
  ```

  **Commit**: YES
  - Message: `docs(workflow): define frontend-backend parallel protocol`
  - Files: workflow docs
  - Pre-commit: `openspec validate`

- [ ] 8. Define review, fix, and second-review gate

  **What to do**:
  - Define review 1 as scope/contract/completeness review and review 2 as fix verification/regression review.
  - Define what the fix agent may change and what requires reopening the capability spec.
  - Add escalation rules: if review 2 fails twice for the same unresolved issue, escalate to the coordinator and reopen the capability.

  **Must NOT do**:
  - Do not allow the fix agent to expand scope beyond review findings.
  - Do not let review 2 repeat review 1 with no specific fix verification checklist.

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
    - Reason: this is a governance checkpoint affecting all work quality.
  - **Skills**: `[]`

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2
  - **Blocks**: 12, 13
  - **Blocked By**: 3, 4, 5

  **References**:
  - `.sisyphus/drafts/game-backoffice-project.md:1` - Captures the agreed same-reviewer two-pass policy.
  - `https://thedocs.io/openspec/concepts/workflow/` - Provides the broader implementation-stage discipline this gate must extend.

  **Acceptance Criteria**:
  - [ ] Review 1 and review 2 have separate checklists and exit criteria.
  - [ ] Fix agent scope is bounded to review findings unless the spec is reopened.
  - [ ] Repeated review-2 failures trigger escalation after two failed review-2 cycles.

  **QA Scenarios**:
  ```text
  Scenario: Review stages are differentiated
    Tool: Bash
    Preconditions: review policy documented
    Steps:
      1. Read review 1 checklist
      2. Read review 2 checklist
      3. Verify review 2 focuses on fix verification and regression containment
    Expected Result: two review passes have distinct purposes
    Evidence: .sisyphus/evidence/task-8-review-checklists.txt

  Scenario: Escalation rule exists
    Tool: Bash
    Preconditions: review policy documented
    Steps:
      1. Search for repeated review-2 failure handling
      2. Confirm a named escalation path exists
    Expected Result: workflow avoids infinite review/fix churn
    Evidence: .sisyphus/evidence/task-8-escalation.txt
  ```

  **Commit**: YES
  - Message: `docs(workflow): define review and fix gate`
  - Files: workflow docs
  - Pre-commit: `openspec validate`

- [ ] 9. Define atomic commit and merge policy

  **What to do**:
  - Define commit granularity as one capability concern or one workflow concern per commit.
  - Require green local verification before a commit is allowed.
  - Ban unrelated cleanup and hidden refactors inside fix or review-driven commits.

  **Must NOT do**:
  - Do not mix multiple capabilities in one commit.
  - Do not let fix commits include opportunistic redesign.

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
    - Reason: this affects change safety and review clarity across all work.
  - **Skills**: `[]`

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2
  - **Blocks**: 12, 13
  - **Blocked By**: 1, 4

  **References**:
  - `.sisyphus/drafts/game-backoffice-project.md:1` - Establishes capability-sliced work and shared progress tracking.
  - `https://thedocs.io/openspec/concepts/workflow/` - Implies disciplined task execution that commit policy should reinforce.

  **Acceptance Criteria**:
  - [ ] Commit policy defines allowed commit size and forbidden mixed concerns.
  - [ ] Commit readiness requires green local checks named in the change.
  - [ ] Merge/readiness rule references completed review 2 and updated progress log.

  **QA Scenarios**:
  ```text
  Scenario: Commit boundaries are explicit
    Tool: Bash
    Preconditions: commit policy documented
    Steps:
      1. Read commit policy
      2. Verify it states one capability concern per commit and forbids unrelated changes
    Expected Result: commit scope is objectively bounded
    Evidence: .sisyphus/evidence/task-9-commit-boundary.txt

  Scenario: Commit gate requires green checks
    Tool: Bash
    Preconditions: commit policy documented
    Steps:
      1. Search for commit readiness rules
      2. Confirm required checks and review state are named
    Expected Result: commits cannot bypass verification
    Evidence: .sisyphus/evidence/task-9-green-checks.txt
  ```

  **Commit**: YES
  - Message: `docs(workflow): define atomic commit policy`
  - Files: workflow docs
  - Pre-commit: `openspec validate`

- [ ] 10. Define milestone runnable verification standard

  **What to do**:
  - Define what "runnable" means for this project at milestone level: local Docker services boot, required services healthy, primary flow verifiable, and commands documented.
  - Require every milestone to publish exact BE, FE, and integration verification commands.
  - Define evidence paths for milestone completion.

  **Must NOT do**:
  - Do not accept "code complete" as milestone completion.
  - Do not define milestones that need human memory instead of runnable commands.

  **Recommended Agent Profile**:
  - **Category**: `deep`
    - Reason: milestone quality depends on precise runnable definitions.
  - **Skills**: `[]`

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2
  - **Blocks**: 12, 13
  - **Blocked By**: 2, 5

  **References**:
  - `game-design.md:1593` - Existing implementation phases provide a starting point for milestone design.
  - `.sisyphus/drafts/game-backoffice-project.md:1` - Records the user's requirement that every milestone be runnable/verifiable.

  **Acceptance Criteria**:
  - [ ] Runnable definition includes local Docker boot command, expected outputs, and required services.
  - [ ] Each milestone must name one end-to-end capability check.
  - [ ] Evidence location is specified for milestone proof.

  **QA Scenarios**:
  ```text
  Scenario: Runnable standard is executable
    Tool: Bash
    Preconditions: milestone standard documented
    Steps:
      1. Read the runnable milestone section
      2. Verify it defines commands, expected outputs, and evidence paths
    Expected Result: milestone completion can be checked by an agent without interpretation
    Evidence: .sisyphus/evidence/task-10-runnable-standard.txt

  Scenario: Milestone requires an end-to-end check
    Tool: Bash
    Preconditions: milestone rules documented
    Steps:
      1. Search for end-to-end or primary-flow verification requirement
      2. Confirm each milestone must have one named integrated proof
    Expected Result: milestones are outcome-based, not artifact-based
    Evidence: .sisyphus/evidence/task-10-e2e-rule.txt
  ```

  **Commit**: YES
  - Message: `docs(workflow): define runnable milestone standard`
  - Files: workflow docs
  - Pre-commit: `openspec validate`

- [ ] 11. Create first-change template pack

  **What to do**:
  - Create a starter template pack under `openspec/changes/` for one capability change.
  - Include `proposal.md`, `tasks.md`, optional `design.md`, and capability spec delta skeletons.
  - Ensure the template pack already contains hooks for FE/BE contract readiness, review 1, fix, review 2, and progress-log references.

  **Must NOT do**:
  - Do not create a template that omits non-goals or verification commands.
  - Do not leave review and progress hooks as implicit assumptions.

  **Recommended Agent Profile**:
  - **Category**: `writing`
    - Reason: this turns abstract rules into reusable operating scaffolding.
  - **Skills**: `[]`

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 3 (with Tasks 12, 13)
  - **Blocks**: 12, 13
  - **Blocked By**: 1, 5

  **References**:
  - `https://thedocs.io/openspec/concepts/directory-structure/` - Provides the canonical contents of a change directory.
  - `https://thedocs.io/openspec/concepts/workflow/` - Provides the lifecycle the template must support.

  **Acceptance Criteria**:
  - [ ] Template pack includes proposal, tasks, and spec delta placeholders.
  - [ ] Template pack includes contract-readiness, review, and progress logging sections.
  - [ ] Template pack validates structurally with OpenSpec tooling.

  **QA Scenarios**:
  ```text
  Scenario: Change template pack is complete
    Tool: Bash
    Preconditions: template pack created
    Steps:
      1. List files under the template change directory
      2. Confirm required files and sections exist
    Expected Result: a new capability can be started from the template without inventing process steps
    Evidence: .sisyphus/evidence/task-11-template-pack.txt

  Scenario: Template pack validates
    Tool: Bash
    Preconditions: template pack created
    Steps:
      1. Run `openspec validate`
      2. Confirm no structural errors are reported
    Expected Result: template pack is structurally valid
    Evidence: .sisyphus/evidence/task-11-validate.txt
  ```

  **Commit**: YES
  - Message: `docs(workflow): add first change template pack`
  - Files: `openspec/changes/` templates
  - Pre-commit: `openspec validate`

- [ ] 12. Dry-run the workflow on one sample capability

  **What to do**:
  - Select one sample capability from the MVP scope and push it through the workflow without building product code.
  - Exercise proposal, tasks, contract, progress entries, review 1 checklist, simulated fix note, review 2 checklist, and milestone verification definition.
  - Use the dry-run to prove the workflow is understandable and non-contradictory.

  **Must NOT do**:
  - Do not write actual implementation code for the sample capability.
  - Do not skip progress log entries during the dry-run.

  **Recommended Agent Profile**:
  - **Category**: `deep`
    - Reason: this is an integration rehearsal of the whole process.
  - **Skills**: `[]`

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 3
  - **Blocks**: F1, F2, F3, F4
  - **Blocked By**: 4, 5, 6, 7, 8, 9, 10, 11

  **References**:
  - `game-design.md:366` - `faction` is a small enough MVP capability to use as a dry-run example.
  - `.sisyphus/drafts/game-backoffice-project.md:1` - Confirms the MVP scope that the dry-run should stay within.

  **Acceptance Criteria**:
  - [ ] One sample capability completes the full paper workflow from proposal through review 2.
  - [ ] `openspec/progress.md` contains all state transitions for the sample.
  - [ ] Dry-run reveals no missing mandatory field or contradictory gate.

  **QA Scenarios**:
  ```text
  Scenario: Sample capability completes the workflow
    Tool: Bash
    Preconditions: workflow docs and templates exist
    Steps:
      1. Create one sample capability change folder from the template
      2. Fill proposal/tasks/spec placeholders without implementation code
      3. Append progress entries for create, review 1, fix, review 2, and ready
    Expected Result: one capability can traverse the full process without ambiguity
    Failure Indicators: missing handoff, missing checklist, or unclear exit gate
    Evidence: .sisyphus/evidence/task-12-dry-run.txt

  Scenario: No implementation leakage occurs
    Tool: Bash
    Preconditions: sample dry-run completed
    Steps:
      1. Search the sample change for code files or implementation artifacts
      2. Confirm only spec/process artifacts exist
    Expected Result: dry-run validates workflow only
    Evidence: .sisyphus/evidence/task-12-no-code.txt
  ```

  **Commit**: YES
  - Message: `docs(workflow): dry run sample capability process`
  - Files: sample change under `openspec/changes/`
  - Pre-commit: `openspec validate`

- [ ] 13. Create operator runbook for daily multi-agent use

  **What to do**:
  - Create a concise day-to-day runbook describing how a coordinator launches and sequences backend, frontend, review, and fix agents.
  - Include claim rules, handoff rules, progress logging rules, and escalation triggers.
  - Add a short daily operating checklist for starting work, ending work, and resuming interrupted work.

  **Must NOT do**:
  - Do not restate the entire workflow spec verbatim.
  - Do not leave resume-from-interruption behavior undefined.

  **Recommended Agent Profile**:
  - **Category**: `writing`
    - Reason: this is the operator-facing condensation of the full workflow.
  - **Skills**: `[]`

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 3
  - **Blocks**: F1, F2, F4
  - **Blocked By**: 1, 2, 3, 4, 6, 7, 8, 9, 10, 11

  **References**:
  - `.sisyphus/drafts/game-backoffice-project.md:1` - Contains the agreed agent roles, log style, and milestone expectations.
  - `https://thedocs.io/openspec/concepts/workflow/` - Supplies the lifecycle the runbook should operationalize.

  **Acceptance Criteria**:
  - [ ] Runbook explains start-of-day, claim, handoff, review, fix, and end-of-day behavior.
  - [ ] Resume flow from interrupted work is documented.
  - [ ] Escalation triggers and owner responsibilities are named.

  **QA Scenarios**:
  ```text
  Scenario: Coordinator can run the process from the runbook
    Tool: Bash
    Preconditions: runbook exists
    Steps:
      1. Read the runbook top to bottom
      2. Verify it contains start, claim, handoff, review, fix, resume, and escalation sections
    Expected Result: the runbook is sufficient for daily orchestration
    Evidence: .sisyphus/evidence/task-13-runbook.txt

  Scenario: Resume-from-interruption rule exists
    Tool: Bash
    Preconditions: runbook exists
    Steps:
      1. Search for interruption or resume guidance
      2. Confirm agents must read `openspec/progress.md` before resuming work
    Expected Result: interrupted work can be resumed safely
    Evidence: .sisyphus/evidence/task-13-resume.txt
  ```

  **Commit**: YES
  - Message: `docs(workflow): add daily multi-agent runbook`
  - Files: workflow docs
  - Pre-commit: `openspec validate`

---

## Final Verification Wave
- [ ] F1. **Plan Compliance Audit** - `oracle`
  Verify the workflow baseline, agent roles, capability template, progress ledger, and dry-run all match the plan's Must Have / Must NOT Have rules. Reject any missing gate, missing file, or contradictory instruction.
  Output: `Must Have [N/N] | Must NOT Have [N/N] | Tasks [N/N] | VERDICT`

- [ ] F2. **Workflow Quality Review** - `unspecified-high`
  Review all workflow docs for ambiguity, duplicated rules, undefined handoffs, vague checklist language, and process loopholes. Reject if any stage can be skipped without detection.
  Output: `Clarity [PASS/FAIL] | Gates [PASS/FAIL] | Handoffs [PASS/FAIL] | VERDICT`

- [ ] F3. **Real Workflow Dry-Run QA** - `deep`
  Execute the sample capability dry-run end to end, including progress logging and both review passes. Verify each required artifact and evidence file exists.
  Output: `Dry Run [PASS/FAIL] | Progress Entries [N/N] | Review Gates [N/N] | VERDICT`

- [ ] F4. **Scope Fidelity Check** - `deep`
  Confirm the workflow spec only defines process/governance and does not drift into implementing product features from `game-design.md`.
  Output: `Workflow Scope [PASS/FAIL] | Product Scope Leakage [NONE/N issues] | VERDICT`

## Commit Strategy
- Commit 1: `docs(workflow): initialize openspec collaboration baseline`
- Commit 2: `docs(workflow): define project context and agent rules`
- Commit 3: `docs(workflow): define multi-agent execution policy`
- Commit 4: `docs(workflow): add change templates and dry-run runbook`
- Rule: one workflow concern per commit; green `openspec validate` required each time

## Success Criteria

### Verification Commands
```bash
openspec validate  # Expected: valid change/spec structure with no errors
test -f openspec/progress.md  # Expected: file exists
test -f AGENTS.md && test -f project.md  # Expected: root context files exist
```

### Final Checklist
- [ ] OpenSpec baseline exists and is coherent
- [ ] Workflow roles and gates are explicit
- [ ] Progress log protocol is unambiguous
- [ ] Milestone gates are runnable
- [ ] Review/fix loop is enforceable
- [ ] One sample capability completes the non-code dry-run end to end
