# Diagram design

Use these criteria to choose and review diagrams. They are not a prescribed
page template. The software-diagram applications below are adaptations, not
claims that Tufte prescribed API pins or a particular architecture notation.

## Information design: Edward Tufte

Tufte's [Envisioning Information](https://www.edwardtufte.com/book/envisioning-information/)
covers micro/macro designs, layering and separation, small multiples, color
and narratives. Apply those ideas as follows:

- **Overview and detail:** Show the main relationships first. Let the reader
  inspect routes, conditions and source evidence without losing their place.
  Do not require a click to discover a component's basic function.
- **Layers:** Make important connections distinct. Keep boundaries and
  supporting context quieter. Do not give every element equal emphasis.
- **Small multiples:** Compare alternatives side by side with the same names,
  positions and notation. Change only the parts that differ. For example,
  compare preview and published execution without rearranging shared services.

Tufte's [The Visual Display of Quantitative Information](https://www.edwardtufte.com/book/the-visual-display-of-quantitative-information/)
addresses data density, data-ink, small multiples and graphical deception.
Apply those ideas as follows:

- **Useful density:** Spend space on evidence and relationships. Remove large
  decorative titles, empty cards and repeated prose. Do not shrink labels to
  fit more material. Split a congested view instead.
- **Necessary marks:** Remove decoration, not explanatory context. Keep units,
  directions, conditions and meaningful boundaries. An ink ratio is not an
  acceptance target for an architecture diagram.
- **Visual integrity:** Do not encode importance, latency or traffic volume
  with node size or edge width unless data supports it. State the scale when
  space or time encodes a quantity. Mark unknowns instead of drawing certainty.

## Architecture views: C4

The [C4 diagram types](https://c4model.com/diagrams) distinguish context,
container, component and code views, with dynamic and deployment views for
other questions. Use only levels that help answer the user's questions.

| Reader's question | View | Include |
| --- | --- | --- |
| What is this system connected to? | Context | Users, the system, external systems |
| What runs and where is data stored? | Runtime structure | Applications, services, data stores |
| What is inside this part? | Component detail | Selected internals and their interfaces |
| What happens for this action? | Sequence | Participants, ordered requests, replies, branches |
| Where does it execute? | Deployment | Hosts, processes, runtime instances, network boundaries |

Keep one abstraction level per structural view. A source module is not a
deployed service. If a detail view expands a box, retain its name and identify
the parent view. Separate logical structure from deployment placement.

Follow [C4 notation guidance](https://c4model.com/diagrams/notation):

- Give each diagram a literal title with its type and scope.
- Give each node a name, type and short function. Include relevant technology.
- Use directed, labeled relationships. State the operation or transferred data,
  not just `uses`. Add the protocol for inter-process connections.
- Explain shape, color and line meanings. Keep them consistent across views.
  A diagram should be understandable without a separate narrative.

Use a small local key when needed. Put node labels inside nodes and edge labels
beside edges. Avoid a distant legend that the reader must use to decode names.
Containment and communication must have different marks. Label each boundary
as process, trust, network, deployment or ownership; do not imply all five.

## Diagram patterns requested by the user

**API pins:** Use chip-like blocks when interfaces are the question. Group
verified input pins by protocol. Label HTTP inputs with method and path. Label
WebSocket inputs with message names. Place outputs on another edge and connect
them to the inputs they use. Put summaries on the block and source evidence in
details. Do not draw every route if most routes do not explain the topic.

**Sequences:** Use a sequence view for important network flows. Keep participant
positions stable across flows. Distinguish requests, replies, asynchronous work
and local actions with explained marks. Put mutually exclusive routes in `alt`
branches with conditions. Use `loop` only for actual repetition. Vertical order
means order, not elapsed time, unless a time scale is given.

**Boundary cross-sections:** Use nested regions to show where code and data
exist. Label the mechanism for each boundary. Show credentials at their issue,
transfer and use points without showing values. Do not infer authorization
from isolation, or isolation from authentication.

**Comparisons and state changes:** Use small multiples or an aligned matrix for
alternatives. Use a state diagram when transitions matter. Label each transition
with its trigger. Do not substitute a component map for a state machine.

## Teaching and review

- Start with the user's question, not a list of service names. Define unfamiliar
  terms where they first appear. Keep the user's short, factual STE-style text.
- Let selections highlight relevant paths and expose exact routes, conditions
  and source links. Keep critical caveats visible without hover or selection.
- Ask whether a reader can identify the parts, trace a specific action, locate
  a boundary and find the supporting code. Fix the diagram when they cannot.
- Review at normal browser zoom. Check labels, edge routing and comparative
  alignment. More nodes or interactions do not by themselves improve a diagram.

For a structural review, also use the
[C4 review checklist](https://c4model.com/diagrams/checklist).
