---
name: plan
description: Produce a technical design and implementation plan without writing code. Use when the user explicitly invokes $astack:plan or when the Feature playbook requires a non-trivial design.
disable-model-invocation: true
---

# Plan

Before significant work, read and follow [the human-facing output artifact
contract](../go/references/output-html.md). Keep `output.html` current throughout
the workflow.

Produce the technical design for a feature or change. Stop before implementation.

Read [the principles index](../go/principles/index.md) and apply each principle
whose trigger matches the design.

## Ground the design

Clarify the goal, success criteria, proof, and constraints. Infer answers from the
prompt, linked context, repository, and current behavior. Ask a structured question
with sensible defaults only when missing information would materially change the
design.

Start with the ideal user experience and work backward. Use the [how
skill](../how/SKILL.md) to understand affected systems. Use the [why
skill](../why/SKILL.md) when existing rationale or ownership boundaries matter.
Use the [who skill](../who/SKILL.md) when ownership or in-flight work could affect
the plan.

## Design

Write the caller or user experience first. Then define the interfaces, types, data
model, state transitions, module boundaries, and external seams needed to support
it. Identify one-way doors and give them proportionally deeper scrutiny.

When multiple structurally different designs are credible and the choice matters,
use the [arena skill](../arena/SKILL.md). Do not run an arena when one established,
reversible shape clearly fits the codebase.

Design the ordered draft PR stack. Each unit must be independently understandable,
verifiable, and landable. Follow the repository’s PR workflow.

## Output

Return:

- intended user experience and observable success criteria;
- relevant current-system evidence and constraints;
- proposed interfaces, types, data model, state transitions, and module boundaries;
- alternatives considered and the reason for the chosen design;
- ordered PR stack with dependencies and scope per PR;
- verification plan and proof artifact for each PR and for the integrated feature;
- unresolved risks or decisions.

Do not implement, commit, push, or open PRs unless the user separately asks to proceed.
