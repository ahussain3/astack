---
name: explore-every-option
description: Generate a broad option set for a goal before filtering, then stack-rank every option by how much it advances the goal and its likelihood of success. Use when the user explicitly invokes $astack:explore-every-option.
disable-model-invocation: true
---

# Explore every option

Before significant work, read and follow [the human-facing output artifact
contract](../go/references/output-html.md). Keep `output.html` current throughout
the workflow.

Take a goal and return a stack-ranked list of ways to make progress toward it.
Separate expansion from judgment: breadth comes first, filtering and ranking come
only after the option space has been explored.

## Frame the goal

A goal is required. An adequate goal identifies:

- the outcome or change being sought;
- the subject, system, or audience the outcome applies to;
- enough evidence of progress to distinguish options that advance the goal from
  options that do not.

The goal does not need to prescribe a solution or contain a numeric target when
the direction of progress is otherwise observable.

Infer these details from the prompt and current context when one interpretation is
well supported. If the goal is absent, or is too vague to define the option space
or rank progress without guessing, exit before expansion. State what is missing
and ask for a more specific goal. Do not manufacture a goal merely to continue.

After the adequacy gate passes, state the goal, the observable outcome that would
count as progress, and any hard constraints. Ask a structured question with
sensible defaults only when a remaining detail would materially change the option
space or ranking.

## Expand without filtering

Generate options without judging, ranking, converging, or discarding. Explore the
space from independent angles, including:

- direct and conventional approaches;
- smaller steps, prototypes, and information-gathering moves;
- changes to code, product, process, tools, incentives, ownership, or constraints;
- deletion, simplification, reuse, automation, delegation, and partnership;
- high-leverage, high-risk, counterintuitive, and deliberately unconventional
  approaches;
- combinations and sequencing of otherwise independent options.

When the goal is broad enough to benefit, send the same goal to independent
explorers without showing them one another's ideas, then combine their results.
Continue breadth passes until another pass produces only duplicates or minor
variants. Do not reject an idea during this phase merely because it seems unlikely,
expensive, awkward, or off the rails.

## Rank after expansion

Only after expansion is complete, merge true duplicates while preserving distinct
mechanisms. Evaluate every remaining option on:

1. **Goal achievement:** how much successful execution would advance the stated
   goal.
2. **Likelihood of success:** the probability that the option would work under the
   stated constraints.

Rank primarily by expected progress: goal achievement multiplied by likelihood of
success. Use cost, time, reversibility, and information gained only as explicit
tie-breakers or when they are part of the stated goal or constraints. Keep unusual
and low-ranked options visible; ranking is the filter, not omission.

## Respond

Return one stack-ranked list with:

| Rank | Option | How it advances the goal | Goal achievement | Likelihood | Why it ranks here |
| --- | --- | --- | --- | --- | --- |

Use relative estimates rather than false precision. After the table, name the best
first move and explain why it dominates the alternatives. Call out any lower-ranked
wildcard whose upside makes it worth preserving despite low confidence.
