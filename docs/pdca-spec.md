# Multi-Agent PDCA Loop Spec for Gemini Antigravity

This document defines a Plan–Do–Check–Act loop for a single Antigravity mission
within the `sdda:` ontology.

## PLAN

**Inputs**

- `sdda:Spec` + Fort ontological bindings.
- Repository state and environment description.
- Risk posture (e.g., restricted filesystem, sample data, no prod secrets).

**Agent Responsibilities**

- Parse the Spec into a candidate `sdda:Plan` and `sdda:Task` graph.
- Identify:
  - Dependencies (libraries, services, external APIs).
  - External calls (DB, filesystem, network).
  - Test surfaces (unit/integration/e2e).
- Emit a plan artifact (task list, dependencies, risk notes).

**Human Responsibilities**

- Approve or edit the task graph.
- Tag destructive operations (file deletion, DB migrations, infra changes).
- Assign:
  - `hasCriticality` per Task.
  - `Risk` references and initial `ControlMeasure` ideas.
- Set autonomy levels for each task:
  - `read-only`
  - `ask-to-run`
  - `full-exec` (only for low-risk items).

## DO

**Agents**

- Execute Tasks within the Antigravity Workspace:
  - Editor (code changes).
  - Terminal (tests, builds, scripted operations).
  - Browser (UI checks, external docs, local app).

- Produce:
  - `ImplementationArtifact` (code/config/schema changes).
  - `TestArtifact` (tests and test run outputs).
  - `ReviewArtifact` (logs, walkthroughs, mission reports).

- Honor autonomy constraints:
  - Request approval for high-risk commands.
  - Avoid acting outside the Workspace root.

**Humans**

- Answer clarifying questions.
- Provide micro-specs where the initial Spec is ambiguous.
- Cancel or revise tasks if agents drift from intent.

## CHECK

**Automated Checks**

- Run unit/integration/e2e tests.
- Run static analysis, linters, type checkers, and schema validators.
- Verify command outputs (e.g., no unexpected file deletions).

**Human Review**

- Compare `ImplementationArtifact` behavior vs the original Spec.
- Inspect `TestArtifact` to ensure the tests actually validate the correct behaviors.
- Inspect `ReviewArtifact` for:
  - Scope creep.
  - Unsanctioned file or network operations.
  - Prompt injection or exfiltration attempts.

**Decision**

- Mark each Task as:
  - `Conforming` (Spec satisfied, no unmitigated risk).
  - `NonConforming` (Spec gap, unexpected side-effects, or new risk).

## ACT

**If Successful**

- Merge changes via normal Fort / Git governance.
- Update:
  - Spec version and changelog.
  - Ontological binding (`sdda:Spec`, `sdda:Plan`, `sdda:Task`).
  - Risk register with observed and mitigated risks.

**If Not Successful**

- Refine the Spec (clarify ambiguities, remove contradictions).
- Adjust autonomy policies and `ControlMeasure` definitions.
- Trigger a new PDCA cycle starting from PLAN with the updated constraints.
