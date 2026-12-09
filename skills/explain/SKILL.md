---
name: explain
description: Create or revise a diagram-first HTML explanation of a system, codebase, concept or workflow. Use when the user asks for $astack:explain or an interactive HTML explanation. Provide source-backed diagrams, short factual text and browser verification. Do not use for ordinary prose answers or production application UI work.
disable-model-invocation: true
---

# Explain in HTML

Read and follow [the human-facing output artifact
contract](../go/references/output-html.md). The explanation itself is
`output.html`; keep its progress and pending decisions current inside the same
document.

Produce an HTML document that teaches through diagrams. The reader must be able
to understand the overview without opening details, then inspect specific
components, requests and source files. Use readable labels, explicit connections
and inspectable detail, not a fixed template or a bundled example document.
Read [diagram design](references/diagram-design.md) before choosing the views
and layout. It applies Tufte's information-design ideas and C4 architecture
guidance to the user's diagram preferences.

## Research before drawing

- Read the user's questions and the relevant source code or primary documents.
  Include related concepts that are necessary to understand the answers. Do not
  expand this into an unrelated survey.
- For codebase explanations, record the source revision. Link important claims
  to specific files and lines, preferably at that revision. Label facts that
  describe a source snapshot rather than a live deployment.
- Verify endpoint methods, paths, callers, process boundaries and stored data.
  Distinguish HTTP routes from WebSocket messages and local function calls.
  Do not invent a network request to connect two boxes.
- Show conditional paths, feature gates, fallback and errors when they change
  the explanation. Do not draw alternative paths as consecutive operations.
- Mark assumptions and unknowns. Never include credential values or tokens.

## Build the explanation

Choose diagrams that answer the questions; do not force every topic into the
same sections. For an architecture explanation, these are useful patterns:

- **Component map:** Group by client, service, execution process and data store.
  Name each component's function. Label connections with requests, operations
  or data. Show containment separately from communication.
- **API schematic:** Draw service blocks with input and output pins. Put verified
  methods and route paths beside the pins. Identify protocol messages separately.
  Connect an output to the input it actually uses. Put conditions in annotations,
  not in pins that imply an endpoint exists.
- **Request sequence:** Use participant headers, lifelines and ordered messages.
  Label important network requests with method and path. Separate replies and
  local operations. Use an `alt` group for mutually exclusive routes. Explain
  any omitted proxy hop, path prefix or transport detail.
- **Boundary cross-section:** Show what runs inside and outside a sandbox,
  process, browser or trust boundary. Distinguish isolation, authorization,
  network policy and credentials; one does not prove another.
- **Comparison or state diagram:** Separate axes that are easy to confuse,
  such as product surface, code storage and execution runtime. Show transitions
  when saved, committed, published or rendered are different states.

Start with the overview. Put detailed flows and boundary cases next. Put source
references and implementation notes behind component selections or disclosures.
Each connection must communicate something; do not add decorative arrows.

## Use plain technical language

Follow the user's ASD-STE100 preference: short sentences, specific verbs,
consistent technical terms and one instruction per sentence. Do not claim
formal STE compliance unless it has been checked.

- Use literal titles: `Services and connections`, `API inputs`, `Request
  sequences`, `Code storage`.
- State functions: `The auth service checks access. The worker processes jobs.`
- Remove slogans, rhetorical questions, editorial judgments and promotional
  wording. Do not write `One system. Different surfaces.`, `Follow the code from
  intent to execution`, or `The diagrams are the map. The code is the territory.`
- Apply this rule to tooltips, detail panels and the final response, not only
  headings. Keep identifiers and necessary domain terms exact.
- Replace prose with a diagram when the diagram communicates the relationship
  more clearly. Keep text that defines a term, condition or limit.

## Visual and interaction requirements

Use HTML, CSS and SVG for precise, selectable diagrams. Use another renderer
only if it improves the result and works in the target environment. Do not use
raster images for endpoint labels or source-backed architecture schematics.

- Diagrams must be the main content, not illustrations beside long paragraphs.
  Use space for relationships and labels, not large decorative titles or cards.
- Keep labels readable at the normal desktop viewport. Wrap long route paths.
  Use consistent participant positions and component styles across flows.
- Route edges around labels and nodes. Separate crossings. Keep arrowheads,
  boundary labels and captions clear. Give SVG marker IDs unique prefixes.
- Use a small, consistent color vocabulary. Include labels or line styles so
  color is not the only signal. Maintain contrast.
- Allow large diagrams to scroll inside their containers on narrow screens.
  Do not let the whole page overflow horizontally.
- Add interactions only when they expose useful information: component details,
  flow selection, relevant path highlighting or state changes. Avoid inert
  controls and unrelated animation. Support keyboard focus and activation.
- Prefer a self-contained document that works without network-loaded fonts,
  diagram libraries or assets. Do not require private API access to render it.

## Verify and deliver

Read [the acceptance checks](references/acceptance-checks.md) before delivery.
Open the actual document in a browser. Inspect the rendered diagrams, not just
the HTML or accessibility tree. Test every control and source disclosure. Check
a desktop and narrow viewport. Fix clipping, label collisions and script errors.
If browser verification is unavailable, state that limit; do not claim it passed.

Keep the editable HTML in a durable, task-owned location. If publishing to a
remote machine, retain that source separately from any deployment copy that a checkout
or cleanup can remove. Use the user's requested host when available. Discover
its route and document root; do not assume a filesystem path is a public URL.
Fetch the exact URL, check HTTP 200, confirm the body is this document, and open
that URL in a browser before sharing it. Recheck it after any restart or checkout.
If hosting is unavailable, provide the local document instead of inventing a URL.

Return the document link and a short statement of what was verified. Follow
the workspace's existing service-health requirements. Creating an explanation
does not authorize changes to the explained system or new external hosting.
