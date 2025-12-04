# nkllon / gemini-antigravity

Spec-driven development patterns for using **Google Gemini Antigravity**
as a governed worker under **Fort / Beast** protocol discipline.

This repo is designed to be dropped into a project or used as a reference
for aligning Antigravity missions with ontologies, PDCA loops, and risk models.

## Contents

- `ontology/spec-driven-antigravity.ttl`  
  Core ontology (`sdda:`) for Spec, Plan, Task, Artifact, Risk, and ControlMeasure
  in a Gemini Antigravity context.

- `docs/process-map.md`  
  Fort-aligned process map describing how to run Antigravity under spec-driven,
  ontology-aware governance.

- `docs/pdca-spec.md`  
  Multi-agent Plan–Do–Check–Act loop specification for Antigravity missions.

- `docs/playbook-spec-mode.md`  
  Developer playbook for using Antigravity in spec mode (practical steps).

- `docs/risk-model.md`  
  Risk domains (filesystem, exfiltration, spec drift, hallucination, over-autonomy)
  and suggested controls.

- `docs/method-diff.md`  
  Comparison of Antigravity (spec-driven), TDD, MDD, and Fort/Beast protocol discipline.

## Usage

1. Add this repo (or its contents) to your project or fork under `nkllon`.
2. Bind your project specs into the ontology (`sdda:Spec`).
3. Run Antigravity missions with explicit references to those specs.
4. Use the PDCA and risk models to constrain autonomy and evaluate artifacts.

## Status

Initial cut generated via LLM assistance for lab experimentation.
Refine, extend, and align with your actual Fort ontologies as needed.
