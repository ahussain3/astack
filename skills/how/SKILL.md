---
name: how
description: Explain how a subsystem works, including architecture, runtime flow, ownership, and placement. Use for code walkthroughs and questions such as "how does this work?" or "where should this live?" Use why for motivation and history.
disable-model-invocation: true
---

# How

Before significant work, read and follow [the human-facing output artifact
contract](../go/references/output-html.md). Keep `output.html` current throughout
the workflow.

Investigate read-only. Explain the system at the level needed for a senior engineer
to work in it confidently. Cite specific files and symbols. Do not turn the request
into an implementation task.

## Explore

Infer a reasonable scope from the question and current context. State the scope so
The user can redirect it without blocking the investigation.

For a narrow question, trace the code directly. For a subsystem that spans multiple
components or services, divide the investigation into distinct slices. Use parallel
read-only explorers when the harness supports them; otherwise investigate the same
slices sequentially. Read [complex exploration](references/complex-exploration.md)
before assigning those slices.

Reconcile overlaps and contradictions against the source. Mark gaps instead of
inventing connections. Distinguish calls, messages, network requests, stored data,
and process boundaries.

## Explain

Adapt these sections to the question and omit empty ones:

- **Overview:** What the subsystem is and what it does.
- **Key concepts:** The few types, services, or abstractions needed to follow it.
- **How it works:** The trigger, ordered flow, data movement, and decision points.
- **Where it lives:** The files and directories needed to start working on it.
- **Gotchas:** Non-obvious behavior, boundaries, or unresolved questions.

Use a diagram only when it makes a relationship or sequence easier to understand
than prose. Keep the explanation source-backed and concrete rather than narrating
files line by line.
