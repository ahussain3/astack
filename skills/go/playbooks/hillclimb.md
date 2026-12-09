# Hillclimb

Use this playbook for sustained improvement of an agent against a measurable
benchmark. A one-off diagnosis or fix is not a hillclimb.

Read [the principles index](../principles/index.md) and apply each principle whose
trigger matches the experiment or accepted change.

## Establish the contract

Before changing anything, state:

```text
Goal: <the agent behavior to improve>
Criteria: <metric, direction, baseline, target, and guardrails>
Artifact: <the final eval report and supporting evidence>
Constraints: <allowed change surface, prohibited tradeoffs, workload, effort budget,
cost, time, and delivery limits>
```

Use the target the user supplies. If none is supplied, target at least a 10%
improvement over the baseline. Choose and state a sensible effort budget when none
is supplied. Do not silently lower the target later.

Define the representative workload, the metric, and the direction that counts as
better. Define correctness, latency, and cost guardrails that must not regress.

Define what may change to reach the target and what must remain fixed. For example,
the hillclimb can permit changes to agent guidance while prohibiting product-code,
model, tool, grader, or benchmark changes. State prohibited tradeoffs explicitly.
A cost or latency improvement is not a win when it sacrifices quality that the
constraints require, even if the primary metric reaches its target.

## Establish trustworthy measurement

Before optimizing:

1. Confirm the benchmark reproduces the weakness.
2. Confirm it distinguishes meaningfully different outputs.
3. Record a repeatable baseline and the run-to-run variation.
4. Hold the model, prompt, tools, dataset, runtime, and grader constant except for
   the change under test.
5. Count errors and confirm the evaluated work actually ran.
6. Reserve separate cases or the full benchmark for final validation. Do not tune
   against every final-report case.

Use the smallest isolated experiment for rapid iteration, then representative
eval cases for integration evidence. Reserve the full benchmark for final proof.

## Keep an attempt log

Record every attempt with:

- hypothesis and mechanism;
- change;
- before and after measurements;
- correctness and guardrail results;
- keep or revert decision;
- useful observation or next hypothesis.

Keep the log outside the committed change unless the user asks to include it. Read it
before each new attempt so failed ideas are not repeated.

## Run the loop

Use one mechanism-based hypothesis per iteration. Make one coherent change. Measure
before and after with the same harness, then run the correctness and guardrail
checks.

Keep the change only when it stays inside the allowed change surface, the
improvement is larger than measurement noise, and all gates remain green. Otherwise
revert it completely. Never accumulate unmeasured changes or keep a change because
it might help later.

Root-cause every failed eval. Use the harness’s run records to determine what ran
and where it failed. Prevent the same class of failure from affecting future
evals. Put any required eval framework fix in a
separate draft PR.

Keep each accepted improvement in a distinct commit. Follow the repository’s PR
workflow.

When progress stalls, revisit the architecture and measurement, try a different
hypothesis category, or combine independently validated changes. Correctness and
simplicity outrank the benchmark number.

## Validate and stop

Run the full eval only at the end, when the user requests it or the narrower evidence
makes success highly likely and the full result is needed. After it completes,
inspect the run records to verify the intended code, guidance, configuration, and
grader ran.

Stop when the target is confirmed by final validation. You may stop short when the
effort budget is exhausted or the remaining hypotheses are too costly or unlikely
to reach the target. Do not quit while cheap, credible hypotheses remain. Report
the best achieved result without changing the original target.

## Report

Report:

- metric, baseline, target, and final value with percentage change;
- number of attempts kept and reverted;
- each accepted improvement;
- correctness, latency, and cost guardrails;
- final eval report and links to run evidence;
- why the run stopped;
- the next credible hypothesis if the target was not reached.
