# Feature

Use this playbook when the user asks the agent to build or change a feature. Own the
work through a verified implementation and a draft PR or stack. Never merge.

Read [the principles index](../principles/index.md) and apply each principle whose
trigger matches the feature or design.

## Establish the contract

Before significant work, state:

```text
Goal: <the user or system outcome>
Criteria: <observable behavior that defines success>
Artifact: <the implementation, proof, and draft PR stack>
Constraints: <scope, non-goals, rollout, compatibility, cost, time, and delivery limits>
```

Infer what the prompt, linked context, repository, and existing behavior establish.
Ask only for missing information that would materially change the feature. Prefer
a structured question with sensible defaults over an open-ended questionnaire.
Relevant missing information can include the intended user experience, acceptance
criteria, bug or project links, scope and non-goals, allowed change surface,
rollout requirements, and required proof.

## Investigate and design

Start from the ideal user experience and work backward. Use the [how
skill](../../how/SKILL.md) to understand affected systems. Use the [why
skill](../../why/SKILL.md) when history or existing ownership boundaries constrain
the design. Use the [who skill](../../who/SKILL.md) when current ownership or
in-flight work could affect it.

For a non-trivial feature, use the [plan skill](../../plan/SKILL.md) before
implementation. A small feature with one obvious, reversible shape can use a short
inline design instead. Do not pause for approval unless the user requested a design
checkpoint or an unresolved product decision or one-way door requires the user’s choice.

## Decompose the work

Split the feature into the smallest ordered units that can be implemented,
verified, reviewed, and landed independently. Follow the repository’s PR
workflow.

Before delegating, identify blocking work, independent workstreams, shared writes,
and the smallest safe decomposition. Parallelize only across real seams. Give each
subagent a specific scope, relevant paths and context, success criteria, and an
isolated worktree or output location. Serialize work that must mutate the same
state. The lead agent owns the design, integration, diff review, and final proof.
A small feature may need only one implementation agent.

When multiple materially different approaches are plausible and selecting the
shape matters, use the [arena skill](../../arena/SKILL.md). Do not use an arena for
routine or mechanical implementation.

## Implement and verify

Implement the smallest coherent design that satisfies the contract and fits the
existing codebase. Review every delegated change before integrating it. Reject
unrelated changes and deviations from the chosen design unless new evidence shows
that the design must change.

Verify each stack unit before building on it, then verify the completed feature on
the surface where users experience it. Run appropriate repository checks and
capture concrete proof such as test output, screenshots, video, traces, or measured
behavior. Wrong-surface or unavailable verification is incomplete, not a pass.

Before asking the user to test manually, verify that the test environment is
healthy and running the latest code.

## Deliver

Commit and push the changes, open the draft PR or stack using the repository’s
PR workflow, and share the review links. Do not merge.

Every PR description must explain why the change exists, what changed, its scope
and relevant tradeoffs, what it could affect, and how that PR was proven to work.
Include the actual commands and outcomes and attach visual or runtime artifacts
when they prove user-visible behavior. The final stack summary states the order,
the proof for the integrated feature, and any remaining limits.
