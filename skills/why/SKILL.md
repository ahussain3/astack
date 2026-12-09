---
name: why
description: Investigate why code or a system has its current shape, including motivation, history, constraints, and tradeoffs. Use for design rationale, regressions, postmortems, and data-backed thresholds. Use how for runtime behavior.
disable-model-invocation: true
---

# Why

Before significant work, read and follow [the human-facing output artifact
contract](../go/references/output-html.md). Keep `output.html` current throughout
the workflow.

Investigate read-only. Code shows what a system does; it does not prove why it was
designed that way. Build an evidence-backed account of the forces and decisions
that produced the current shape.

Read [epistemics](references/epistemics.md) before investigating or writing the
answer.

## Anchor the question

Identify the target files, line ranges, and symbols. Inspect blame and history for
the target. Find the commits, PRs, linked issues, and authors that form the initial
evidence trail.

If the target is ambiguous, state the most likely interpretation from the current
context and proceed. The user can redirect it.

## Search proportionally

Read [evidence sources](references/evidence-sources.md). Search source control for
every investigation. Select other available sources according to the question and
the evidence trail. Search independent sources in parallel when useful.

Do not perform an exhaustive search when narrower evidence answers the question
with high confidence. Do not skip a source that is likely to contain the missing
rationale merely to finish faster. Record every source searched, every meaningful
query that returned nothing, and every relevant source skipped with the reason.

Read substantive items fully. Follow links to related evidence. Preserve quotations,
dates, authors, identifiers, and stable links. Surface contradictions rather than
choosing the tidiest story.

## Synthesize

Separate the result into:

- **What the evidence says:** Direct and supported claims with citations.
- **What we can infer:** Reasoned conclusions with the inference chain visible.
- **Competing explanations:** Plausible alternatives and evidence for or against.
- **What we do not know:** Specific gaps, unavailable sources, and null searches.
- **Sources consulted:** What was searched or deliberately skipped, and why.
- **Confidence:** A concise assessment of which parts are established or uncertain.

Never infer author intent from code behavior alone. Test any hypothesis embedded in
the question instead of confirming it by default.

When the investigation is preparation for a change, finish with a concise
**Preserve / Change / Avoid / Risk** constraint set derived from the evidence.
