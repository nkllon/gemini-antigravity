# Developer Playbook: Using Gemini Antigravity in Spec Mode

This playbook is written for engineers who want to treat Gemini Antigravity
as a spec-driven worker operating under Fort governance.

## 1. Before You Open Antigravity

- Create or update a single source-of-truth spec in the repo:
  - `docs/spec.md`, `README`, or an RFC.
- Include:
  - Functional behavior.
  - Non-functional constraints (performance, security, UX).
  - Acceptance criteria / examples.
  - Explicitly out-of-scope items.
- Commit the spec.

## 2. Start a Mission in Antigravity

- Open the repo in Antigravity.
- Create a mission like:

  > Goal: Implement the behavior described in docs/spec.md.
  > Work strictly against that spec. Do not expand scope.
  > Propose tests before writing implementation code.

- Link or paste the spec content so the agent sees it clearly.

## 3. Inspect and Edit the Plan

- Let Antigravity derive the plan / task graph.
- Edit the plan before execution:
  - Break large tasks into smaller units.
  - Tag destructive or infra-touching tasks (filesystem, DB, IaC).
- Decide autonomy:
  - Low-risk tasks (pure code changes) may run with higher autonomy.
  - High-risk tasks (file deletes, DB migrations) must be `ask-to-run`.

## 4. Require Tests First for Meaningful Behavior

- For each functional behavior in the spec:
  - Ask the agent to propose tests (unit/e2e).
  - Check those tests for alignment with the spec.
- Only after tests are acceptable:
  - Allow the agent to write implementation code to satisfy those tests.

## 5. Constrain the Workspace

- Ensure Antigravity is pointed at:
  - A scoped project directory, not your entire disk.
  - Non-production data and credentials where possible.
- Avoid pointing it at:
  - Home directories.
  - Volumes containing irreplaceable personal data.
  - Production secrets or keys.

## 6. Work in Short PDCA Loops

- Prefer missions like:
  - "Implement feature X as specified in docs/spec.md section 3."
- After each mission:
  - Run tests.
  - Review diffs.
  - Confirm that behavior matches the spec.

## 7. Treat Artifacts as Evidence, Not Truth

- For each task, inspect:
  - Diffs.
  - Test results.
  - Logs and walkthroughs.
- Sanity-check that tests would fail if the implementation were wrong.
- Cross-check with CI or another environment when stakes are high.

## 8. Merge via Your Normal Governance

- Use your existing process:
  - Pull requests.
  - Code review.
  - CI/CD.
- Antigravity is a powerful worker, not a replacement for governance.
