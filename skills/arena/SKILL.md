---
name: arena
description: Run multiple independent agents on the same prompt, select the strongest result, synthesize worthwhile ideas, and verify the winner. Use when the user explicitly invokes $astack:arena or a routed workflow needs competing approaches.
disable-model-invocation: true
---

# Arena

Before significant work, read and follow [the human-facing output artifact
contract](../go/references/output-html.md). Keep `output.html` current throughout
the workflow.

Use an arena when independent attempts are worth their cost because the task has
multiple plausible shapes or benefits from diverse judgment.

## Frame

Define the artifact and three to six concrete criteria for choosing the best
result. Every candidate receives the same task prompt, source context, constraints,
and starting state. Keep the evaluator's rubric and other candidates hidden from
them so they solve the task rather than optimize for the comparison.

Choose at least two capable candidate agents. Match model strength and reasoning
effort to the decision. Give each candidate an isolated worktree or output
location. Candidates must not share mutable state, review each other's work, open
PRs, or merge.

## Run

Launch candidates in parallel when the harness supports it. Require each to produce
the requested artifact and a short rationale covering alternatives considered and
rejected. A failed candidate is a recorded dropout; it does not block judging the
remaining attempts when at least two useful candidates remain.

## Judge and synthesize

Read every result end to end. Score each criterion rather than choosing by overall
impression. When useful, run an independent judge that sees candidates under
neutral labels and does not know their models.

Select one coherent result as the base. Do not average incompatible designs.
Incorporate a losing candidate's idea only when it improves the base without
breaking its mental model. If candidates diverge because the prompt was ambiguous,
clarify the contract and rerun instead of declaring an arbitrary winner.

## Verify and report

Verify the synthesized result against the original task and criteria. Report the
winner, criterion-level assessment, judge disagreement, incorporated ideas,
rejected alternatives, dropouts, and verification evidence. The arena produces
one verified artifact; its caller owns integration and delivery.
