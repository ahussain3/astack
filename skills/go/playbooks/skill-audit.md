# Skill audit

Use this playbook to verify that a new or changed skill is structurally valid and
follows its intended chain of skills and references in practice.

## Define the expected chain

State the organic task being tested and the expected routing before running it.
Name each skill or reference that should be opened, the condition that requires
it, and any skill that must not be invoked. This expected chain is evaluator-only;
do not reveal it to the candidate agent.

## Check the structure

Validate that:

- skill frontmatter and harness metadata are valid;
- every referenced file exists;
- every cross-skill link resolves to the canonical skill or playbook;
- the installed plugin exposes the expected entrypoints;
- invocation policy matches the intended explicit or implicit behavior.

Structural validity does not prove that an agent follows the chain.

## Run a blinded behavioral audit

Give a fresh agent an ordinary user prompt that should exercise the route. Do not
mention the audit, expected skills, expected files, rubric, or other candidates.
Do not ask the agent to report which skills it used.

Use an isolated working directory when the task can modify files. Keep the task,
plugin version, model, tools, and starting state recorded so the run can be
reproduced. Use multiple runs when one run cannot distinguish a stable routing
failure from model variation.

## Verify the actual chain

Inspect the candidate's transcript and tool calls. Record which `SKILL.md`,
playbook, principle, and reference files it actually opened, in order. Do not
accept the candidate's self-report as evidence.

Compare the observed chain with the evaluator-only expectation. Check both that
required routes fired and that unrelated skills stayed unloaded. Then inspect the
work product for the decisions or behavior those skills were meant to cause; a
file read without the corresponding behavior is not a pass.

Classify failures as one of:

- discovery or installation;
- unresolved or stale reference;
- missing, incorrect, or over-eager route;
- skill opened but guidance not followed;
- inconclusive because the prompt or evidence did not exercise the route.

## Report

Report the plugin version, prompt, expected chain, observed transcript-backed
chain, behavioral evidence, verdict, and any failure classification. Preserve the
transcript location or run identifier so the result is auditable.
