---
name: status-update
description: Report the task brief, ordered plan, decisions, and links to current work and proof. Use when the user asks for a status update.
disable-model-invocation: true
---

# Status update

Read and follow [the human-facing output artifact
contract](../go/references/output-html.md). Update `output.html` with the current
status instead of relying on chat alone.

Use the current conversation and work state. Do not start new investigation or
change the task. Mark missing or uncertain information plainly.

Use the shared template with all brief fields. Carry forward the actual
ordered plan, step states, decisions, and links. Mark missing information and
label any inferred next step as proposed. If proof is pending, say what will
count as proof.
