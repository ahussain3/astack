---
name: review-pr
description: Explain a pull request with a Mermaid diagram and HTML page focused on why the change is needed, before-and-after behavior, and evidence-backed risks or breaking changes across callers and other codebase areas.
---

# Explain and assess a PR

Turn a PR into a clear explanation for a reviewer who has not followed its development. Prioritize why the change is necessary and what behavior changes over a chronological walkthrough of the diff. Include a Mermaid diagram, an HTML explanation, and an assessment of risks and potential breaking changes elsewhere.

Use the supplied PR URL or number. If no PR can be identified from the request or conversation, ask for it. Follow the repository's applicable instructions. This is an explanation and read-only review task; it does not authorize edits to the PR, posting review comments, or changing application code.

## Establish the behavior and purpose

Read the PR description and actual diff at an identified head commit. Read enough surrounding code and relevant existing tests to understand the changed execution path. Treat author claims and reported test results as attributed evidence, not independently verified facts.

Trace the changed inputs from their producers through the affected operation. Explain:
- What the feature, flag, or mode is intended to accomplish, in plain language.
- The concrete problem or requirement motivating the change.
- What happened before, what happens after, and which important neighboring behaviors stay the same.
- Where the implementation's enforcement is weaker or broader than the stated intent.

Use a concrete input and observable outcome to illustrate the change. Label invented examples as illustrative. Distinguish capturing an event from executing an operation successfully, and completing a run from passing its checks, when those distinctions matter.

## Investigate risks and breaking changes

Do this investigation before describing a wide or narrow impact. Trace actual callers, shared helpers and constants, configuration defaults, enabling conditions, overrides, and relevant entry points. Search checked-in consumers beyond the immediate feature. Follow indirect configuration propagation when it selects the changed path.

For the material risks, give the triggering condition, affected behavior or caller, likely consequence, existing mitigation or test, and remaining uncertainty. Prioritize credible reachable failures over a generic checklist.

Pay particular attention to:
- Shared policies used for different purposes: a local exception may be safer than changing a shared classification.
- Supported callers or modes that would begin seeing different results, ordering, side effects, timeouts, or resource use.
- A tool-name, flag, or related-object proxy that does not enforce the actual contract.
- Tests that protect the main path but miss a supported neighboring path or a plausible incomplete fix.

Separate confirmed problems, plausible risks, and explicitly unaffected paths. Substantiate statements about unaffected paths with control flow or configuration evidence. Do not claim broad safety from a small diff or broad danger merely because a helper is shared. Say when runtime overrides, externally stored configs, or callers outside the checkout were not inspected.

Give a direct answer to "Could this break other areas?" with the affected scope and confidence. State the most useful missing validation if uncertainty remains. Run proportionate, relevant checks when feasible; avoid expensive full-suite runs without a concrete need. Clearly distinguish checks you ran from results reported by the PR.

## Deliver the explanation

Produce both:
1. A valid fenced Mermaid diagram in the response showing before and after behavior. Include the meaningful decision or stopping boundaries and a nearby preserved behavior where useful. Keep it understandable without reading function names.
2. An HTML page with the fuller explanation: purpose and motivation, before/after example and visual, essential implementation details, risks and impact on other areas, validation and limitations, and source links pinned to the reviewed commit where possible.

Use diagrams to explain causality, not merely to list touched files. Explain unfamiliar configuration names before relying on them. Scale detail to the PR; avoid burying the main behavior under unrelated stack changes or investigation history.

For HTML, use the environment's supported artifact destination and publication tool. In Trellis, prefer semantic HTML and the supported layout classes; published pages cannot run JavaScript or load external assets. Render diagrams as static SVG or images and include Mermaid source as text. Do not embed a Mermaid CDN script. Check page rendering at desktop and mobile widths when browser tools are available.

Respect the session's storage and publication constraints. If no permitted HTML artifact destination is available, return the Markdown explanation and Mermaid diagram, state that the HTML could not be saved, and give the specific step required to enable it. Never claim a worker-local file is a delivered artifact.

Keep the final response concise: link or embed the HTML page, show the Mermaid diagram, summarize the reason for the change and the most important risk, and state any material verification limits.
