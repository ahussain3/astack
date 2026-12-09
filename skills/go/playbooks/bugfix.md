# Bug fix

Use this playbook for a reported defect. Own the plan, evidence, review, and final
verification. Delegate investigation and implementation where useful.

Read [the principles index](../principles/index.md) and apply each principle whose
trigger matches the investigation or fix.

## Intake

Before changing code, record:

- the exact problem;
- expected and observed behavior;
- Slack, Linear, trace, PR, or other bug-report links;
- the affected surface and environment;
- known timing, frequency, and regression window;
- the success criteria and proof artifacts.

Resolve material ambiguity with a structured question and sensible defaults.

## Reproduce

Reproduce the bug on the same surface where it occurs. Capture the observable
failure and the exact reproduction conditions. Drive the available control surface
yourself before asking the user to reproduce it.

If it does not reproduce, narrow the trigger, synthesize the relevant state, or add
temporary instrumentation until the failure is observable. Do not write a
speculative fix for a bug that has not been reproduced.

For a visual bug, record a before video that clearly shows the failure. Preserve
the surface, configuration, viewport, and reproduction steps for the after video.

## Establish a regression gate

When a reliable and reasonably priced test path exists, add a behavioral regression
test for the observed failure. Confirm that it fails for the correct reason before
changing production code.

Do not force a test when it would be prohibitively expensive, integration-heavy,
flaky, or unable to represent the real failure. State the exact reason for skipping
it and define the alternative proof before implementing the fix. Never add a
low-signal test only to satisfy the red-green sequence.

## Investigate scientifically

Use the [how skill](../../how/SKILL.md) to understand the affected subsystem and
the [why skill](../../why/SKILL.md) when regression history or design rationale can
explain the failure.

The strongest available reasoning agent creates a ranked set of causal hypotheses.
Each hypothesis states:

- the proposed mechanism;
- the evidence it predicts;
- the evidence that would disprove it;
- the cheapest experiment that separates it from alternatives.

Delegate independent hypotheses to investigation agents when useful. Their job is
to disprove the assigned hypothesis, not defend it. Prefer experiments that remove
the largest part of the remaining hypothesis space. Add runtime instrumentation
when state is unclear. Remove instrumentation and revert changes motivated by a
rejected hypothesis.

## Require a proven root cause

Do not attempt a fix until the lead agent is at least 95% confident in the causal
explanation. That confidence requires:

- the mechanism explains the original reproduction;
- its predictions were observed;
- serious alternatives were actively tested and rejected;
- an intervention or controlled observation connects the mechanism to the failure;
- a skeptical agent has tried to break the explanation.

If the threshold cannot be reached, report the remaining hypotheses and missing
evidence. Do not disguise a defensive workaround or guard that might help as a fix.

## Fix

Delegate implementation after the root-cause gate when useful. Ship the smallest
change justified by the evidence. Review the diff and reject unrelated changes,
unproven guards, and belt-and-suspenders defenses.

## Verify

- Confirm the regression test changes from red to green when one was justified.
- Repeat the original reproduction on the same surface and confirm the bug is gone.
- Run the relevant regression checks.
- Remove temporary instrumentation.
- Treat an unavailable or wrong-surface verification as incomplete, not a pass.

For a visual bug, record an after video under the same conditions as the before
video. Attach both videos to the PR. An automated regression test is still required
when a worthwhile one exists.

Before asking the user to test manually, verify that the test environment is
healthy and running the latest code.

## Report and deliver

Report:

- what was broken and the bug-report links;
- the proven root cause and its evidence;
- the serious hypotheses that were rejected and how;
- the fix;
- the red-to-green test evidence, or the approved reason and alternative proof;
- the original before-and-after reproduction evidence;
- remaining verification limits.

Follow the repository’s PR workflow. For a visual bug, ensure the PR contains
both videos before sharing it.
