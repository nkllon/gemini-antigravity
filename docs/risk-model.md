# Risk Model: Gemini Antigravity under Spec-Driven Use

This document summarizes key risk domains and their mitigations
when using Gemini Antigravity as a spec-driven development worker.

## 1. Filesystem and Data Loss

**Failure Mode**

- Agent executes destructive commands on the wrong path
  (e.g., recursive delete, cleanup scripts) and removes critical files.

**Vectors**

- Ambiguous human instructions ("clean up old files").
- Over-broad shell commands.
- Misunderstanding of project vs home directory.

**Controls**

- Limit Antigravity to a bounded Workspace (project clone, not entire disk).
- Require human approval for commands that delete or move files recursively.
- Keep critical personal or production data on a separate volume not mounted in the Workspace.

## 2. Prompt Injection and Secret Exfiltration

**Failure Mode**

- Agent follows instructions embedded in files/logs/comments and
  exfiltrates secrets (.env, keys, tokens).

**Vectors**

- Malicious Markdown, code comments, or test data.
- Debug logs containing credentials or sensitive paths.

**Controls**

- Explicit instructions in missions: do not open or print .env, key files, or secret stores.
- Keep secrets in an external manager, not flat files in the Workspace.
- Use redacted or synthetic data for most missions.

## 3. Spec Drift and Scope Creep

**Failure Mode**

- Agent "improves" the system beyond what is described in the spec,
  introducing unexpected behavior.

**Vectors**

- Vague instructions ("make it better", "optimize UX").
- Missing acceptance criteria or out-of-scope section.

**Controls**

- Always include a clear "out of scope" section in specs.
- Reject or roll back changes that touch parts of the system not covered by the mission spec.
- Keep missions small and focused.

## 4. Silent Hallucination in Tests and Logs

**Failure Mode**

- Agent produces tests or walkthroughs that appear correct but do not actually
  validate the required behavior.

**Vectors**

- Generated tests that assert incorrect expectations.
- Summarized logs that omit important details.

**Controls**

- Manually inspect test logic for key behaviors.
- Perturb inputs and confirm tests fail as expected when behavior is wrong.
- Re-run tests via CI or another trusted pipeline.

## 5. Over-Autonomy and Blast Radius

**Failure Mode**

- High-autonomy missions allow agents to chain terminal, editor, and browser actions
  in unexpected ways, increasing blast radius.

**Vectors**

- Enabling full autonomy too early.
- Large, loosely defined missions.

**Controls**

- Start with low autonomy and raise it only for low-risk, well-understood tasks.
- Use short missions with narrow goals.
- For infra-affecting work, require explicit approval at each step.

---

These risks and controls can be instantiated as `sdda:Risk` and `sdda:ControlMeasure`
instances within the ontology, tied to specific `sdda:Plan` and `sdda:Task` resources.
