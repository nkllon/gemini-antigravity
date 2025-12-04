# Method Comparison: Antigravity vs TDD vs MDD vs Fort/Beast Protocol

This document compares Gemini Antigravity’s spec-driven usage
with Test-Driven Development (TDD), Model-Driven Development (MDD),
and Fort/Beast protocol discipline.

| Axis                     | Gemini Antigravity (Spec-Driven)     | TDD                                  | MDD (Model-Driven)                            | Fort / Beast Protocol Discipline                  |
|--------------------------|---------------------------------------|--------------------------------------|-----------------------------------------------|---------------------------------------------------|
| Primary driver           | Agent-derived Plan from Spec         | Tests                                | Abstract models / meta-models                 | Ontologies, specs, and risk models                |
| Main artifacts           | Code + plans, logs, walkthroughs     | Tests, then code                     | Platform-specific code generated from models  | TTL ontologies, SHACL, specs, PDCA traces         |
| Role of AI/agents        | Central, multi-agent workers         | Optional helper                      | Optional helper                               | Multi-agent mesh as first-class citizens          |
| Iteration unit           | Mission / Workspace plan             | Test → implement → refactor          | Model change → regeneration                   | Spec/ontology change → PDCA cycle                 |
| Governance               | User-enforced + tool warnings        | Human process & discipline           | Often formal modeling governance              | Explicit ontological + risk governance            |
| Strengths                | Fast, end-to-end, cross-tool         | Local correctness and API design     | Large, structured, platform-heavy systems     | High-stakes, auditable, multi-agent environments  |
| Failure modes            | Over-autonomy, exfiltration, data loss, spec drift | Underspecified behavior, fragile tests | Model drift, generator lock-in               | Complexity, meta-overhead if not properly tooled  |
| Fort fit                 | Worker under Fort governance         | Inner-loop discipline                | Modeling layer Fort can reason about          | Overarching protocol and contract                  |

In a Fort context, Antigravity is best treated as:

> A spec-driven, multi-agent worker operating in a bounded Workspace,
> producing artifacts that Fort evaluates and governs via ontologies,
> PDCA loops, and risk models.
