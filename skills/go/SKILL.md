---
name: go
description: Run the astack software engineering workflow.
disable-model-invocation: true
---

# Go

Before significant work, read and follow [the human-facing output artifact
contract](references/output-html.md). Keep `output.html` current throughout the
workflow.

Start every `/astack:go` turn with this concise preamble before significant work:

```text
Goal: <the requested outcome>
Criteria: <observable conditions that define success>
Artifact: <the proof that will demonstrate completion>
Constraints: <expected size, scope, safety, time, system, and delivery limits>
```

Write the brief in `output.html` with **Expected size** as a separate field.
Use the shared blind-spot check to
resolve missing inputs and establish the intended size before committing to a
plan. If the check requires a human decision, put the ask in the page before
pausing the affected work.

## Principles

Read [the principles index](principles/index.md). Before planning or implementing,
read each principle whose trigger applies. Do not load unrelated principles.

## General rules

- Use the repository’s PR workflow.
- Before asking the user to test manually, verify that the test environment is
  healthy and running the latest code. Skip this check for investigation,
  reporting, and guidance-only work.

## Playbooks

- **Feature:** For building or changing product behavior, read and follow [the
  feature playbook](playbooks/feature.md).
- **Bug fix:** For a reported defect that must be reproduced, root-caused, fixed,
  and verified, read and follow [the bug-fix playbook](playbooks/bugfix.md).
- **How:** For subsystem behavior, architecture, execution flow, ownership, or
  placement questions, read and follow [the how skill](../how/SKILL.md).
- **Why:** For motivation, history, design rationale, constraints, or tradeoffs,
  read and follow [the why skill](../why/SKILL.md).
- **Who:** For the people or teams best placed to answer a question or advise on a
  code area, read and follow [the who skill](../who/SKILL.md).
- **Tutor:** When the user asks to be taught, quizzed, drilled, or helped to master a
  topic, read and follow [the tutor skill](../tutor/SKILL.md).
- **Hillclimb:** For sustained improvement against a measurable benchmark, read
  and follow [the hillclimb playbook](playbooks/hillclimb.md).
- **Skill audit:** For checking whether a new or changed skill routes to and
  follows other skills correctly, read and follow [the skill-audit
  playbook](playbooks/skill-audit.md).
- **Plan:** For a technical design without implementation, read and follow [the
  plan skill](../plan/SKILL.md).
- **Arena:** For multiple independent attempts at the same task, read and follow
  [the arena skill](../arena/SKILL.md).
