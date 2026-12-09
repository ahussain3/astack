# Acceptance checks

Judge the document by what a reader can understand and inspect. Use the
[diagram-design guidance](diagram-design.md), not an example HTML file or a
fixed section count. A simpler topic can need fewer diagrams.

## Content

- The overview answers what the main parts are and how they relate.
- Each explicit user question has an identifiable answer in a diagram or detail.
- The reader can distinguish components, processes, platforms and data stores.
- Each view states its scope and keeps a consistent abstraction level.
  Structure, request order and deployment are separate when combining them
  would obscure the explanation.
- Each important edge identifies the request, operation or transferred data.
- API pins give verified methods and paths. Protocol frame names are not labeled
  as HTTP endpoints. Conditions are not drawn as API inputs.
- Sequence order follows the implementation. Alternative paths are grouped.
  Replies, asynchronous work and local actions are not confused with requests.
- Scope, source revision and uncertainty are visible where needed. Pinned source
  links support claims, not just the general topic.
- No secret values appear. A secret's purpose and delivery can be explained
  without showing the value or implying that every process receives it.

## Visual inspection

Inspect every diagram at normal zoom in a rendered browser page. A source-code
review or screenshot of only the first section is not sufficient.

- Labels do not overlap nodes, arrows, boundaries or other labels.
- Text is readable without zoom. Long endpoint paths wrap without clipping.
- Arrows point to the correct input or component. Crossings are unambiguous.
- The page uses diagrams for structure and sequence, not repeated text cards.
- The overview is readable without opening details. Details retain enough
  context to locate the selected component or flow in the overview.
- Labels sit near their nodes or edges. Comparative views keep the same
  positions, scale and notation unless a change is part of the explanation.
- Size, edge width and spacing do not imply measured quantities without data.
  Boundaries state what they mean. Unverified relationships remain explicit.
- Diagrams use consistent colors, labels and line semantics. Legends explain
  any semantics that are not apparent from the diagram itself.
- Narrow layouts preserve legibility with diagram-local scrolling. The body
  does not acquire horizontal overflow.
- Focus indicators are visible. A redraw does not lose keyboard focus.
- Reduced-motion settings do not break rendering or hide content.

## Runtime inspection

- Load the document from the intended delivery location.
- Check browser exceptions and failed asset requests. Inspect any reported error.
- Test all tabs, diagram selections, detail-close controls, source filters and
  state controls that exist. Each must change the intended content.
- Confirm detail panels cite the component or message that was selected.
- Check that all source IDs resolve and SVG IDs are unique after redraws.
- For a hosted document, require HTTP 200 and verify that the response matches
  the current artifact. A healthy web server can still return a 404 or old file.
- Recheck the public URL immediately before the final response. Preserve a
  durable source so the document can be restored if a deployment copy disappears.

## Language inspection

Read headings, captions, descriptions and hidden details. Delete wording that
adds tone without information. Do not replace a slogan with another slogan.

| Remove | Use instead |
| --- | --- |
| One system. Different surfaces. | Web app, mobile app and API |
| Follow the work, not the names. | Request sequences |
| The auth service owns product authority. | The auth service checks access. |
| An app is a destination. A plugin is an instance. | Standalone app and plugins |
| The app has a secret. The sandbox has a boundary. | API_SECRET |

Keep necessary distinctions: `Preview access does not authorize controller
requests` communicates a security limit and must not be removed as excess text.

## Evaluation scenarios

Use these prompts when evaluating a later revision of this skill. Judge the
artifact and browser behavior, not whether it matches a template's wording.

1. **Architecture and conditional routing:** Explain a small codebase with HTTP
   and WebSocket inputs, a background worker and two alternative execution paths.
   Supply the code as evidence. Check pins, sequence order, alternative grouping,
   source attribution and uncertainty about any missing transport details.
2. **Secret and trust boundary:** Explain an application secret that is copied
   into one runtime but excluded from another. Check that the diagram does not
   treat it as a sandbox credential or disclose a value. Check plain language.
3. **Broken hosted artifact:** Revise an existing document whose stated URL
   returns 404. Check that delivery does not repeat the unverified URL. Require
   restored content and browser verification, or an explicit hosting limitation.
4. **Non-architecture concept:** Explain a concept such as cache invalidation.
   Check that the diagrams fit the question rather than forcing service/API
   sections onto a topic with no service endpoints.
