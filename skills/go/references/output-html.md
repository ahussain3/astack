# Human-facing output artifact

Keep `output.html` as the primary interface between the agent and the user.
The sidebar lets the user inspect and steer work while it happens, then review
the result and its proof in the same place. Assume it is the only artifact the
user will read. Show the brief, the actual plan and current step, the work the
user can inspect now, and any decision that needs their input.

## Create and open it

Copy the [output template](../assets/output.html) to the task-owned workspace
or artifact directory. Before investigating or implementing, publish the brief,
the first active step, and starting evidence. Use the request or known input
while results are pending. Keep the template's markup, script, and styles,
including 16px body text. Replace examples with task content.

Reuse the same file throughout the task and leave it uncommitted unless asked.
Use a task-specific directory if another task owns the existing file. Put
`$astack:explain`'s explanation and status together on the page and link other
requested deliverables.

Open the file in the right sidebar after the first write. In Codex, call
`codex_app__open_in_codex` with the file target and `placement: "right"`.
Use the equivalent preview action on other surfaces. If unavailable, give
the user the file link and say the sidebar is unavailable. Update in place.

For a live preview, serve the artifact directory on a loopback port, for example
`python3 -m http.server 8766 --bind 127.0.0.1 --directory <artifact-directory>`,
and open `http://127.0.0.1:8766/output.html?live=1` in the right browser pane
if the surface can reach that server. Use the working task's directory and
keep the server available while the preview is needed. The template checks
for changes every five seconds and replaces changed main sections. Keep each
section's ID or `aria-labelledby` stable. Keep the same decision ID while its
draft should persist, and use stable IDs for repeated evidence disclosures.
Reopen the preview for changes to scripts or styles. A file-only preview may
require a manual refresh.

## Check for blind spots

Before settling on a plan, compare the brief and planned proof with the request
and available evidence. Look for gaps in the outcome, criteria, scope,
constraints, or verification. Recheck when new evidence changes the plan
or expected size.

Fill in **Expected size** as a separate brief field. Give a rough change range
and affected surfaces for code, or the intended depth or breadth for other
work. Distinguish the size the user expects from the effort you estimate.

Use proportionate checks of the request, linked material, and current state.
Ask the user when required facts are still missing, multiple intended scopes
fit the evidence, or finishing would exceed the agreed size. In **Decisions**,
show what you checked, the options and their impact, and a recommendation when
supported. Mark the affected step **Blocked on human input** and pause work
that depends on the answer. Update the brief and plan when the user replies.

## Keep it current

Update the page when progress, evidence, decisions, or blockers change.
For **every follow-up about this task**, including a quick question, a change
of direction, or a prompt after completion, update the same `output.html`
before replying in chat. This applies even when the user does not invoke the
skill again. Put the answer or revised result on the page and bring the
affected brief, plan, decisions, and evidence up to date.

Before yielding, reconcile the status and step markers with what actually
happened, including when stopping early or waiting.

- Use **In progress** for work underway. Use a precise waiting or blocked
  task status when work pauses, with the reason or needed input.
- Use **Ready for review** when the requested work and applicable checks are
  done and the review destination is available. State any remaining verification
  limits. The human-facing status does not change the PR’s draft setting.
- Use **Complete** when the task is finished and review is unnecessary.
- `$astack:status-update` reports the state of the underlying task.

Keep agent activity separate from task status. Choose the activity state that
matches the work and use its matching label:

- **Agent working** (`working`) while actively working. Name the current action.
- **Agent waiting** (`waiting`) when an expected external result is pending
  and no intervention is required. Name the result.
- **Agent idle** (`idle`) when unfinished work is paused. Say what remains.
- **Agent finished** (`finished`, green) after the agent has completed its
  assigned work, including when the result is ready for human review.
- **Agent blocked** (`blocked`, red) when an obstacle prevents further progress.
  Name the obstacle and what would unblock work.
- **Blocked on human input** (`blocked-on-input`, red) when a person's input
  is required to proceed. Put the exact ask in Decisions.

Set `data-state` on the activity row and describe the current action in a few
words. Update `time[datetime]` with the actual ISO 8601 checkpoint time and
keep the original `data-started-at` across edits and follow-ups. Keep the
template's script and reduced-motion styles for the elapsed clock and stale
activity indicator.

## Make it easy to scan

Put the activity row directly below the title and summarize the current outcome
in one sentence. Use the template's light and dark styles and keep the page
short enough to scan in the sidebar. Put delivery status next to the review
action when it helps.

- **Task brief.** Show **Goal**, **Criteria**, **Artifact**, **Expected size**,
  and **Constraints** as short, separate fields. Link the latest proof or
  deliverable as soon as it exists and say what is still uncertain or pending.
- **Decisions.** Put pending asks first in the template's decision callout.
  Give each ask a stable ID and offer options and a free-text reply. Use host
  confirmation where supported, or offer a copyable reply and use the native
  chat prompt when available. Keep important choices with a short rationale
  and source or artifact link.
- **Plan for victory.** Show the actual steps from the first action through
  verification or delivery. Mark the current step, explain blockers, and keep
  Done, In progress, Blocked, and Pending indicators, the completed-step count,
  and the progress bar in sync. Replan when the evidence changes. Retain
  completed steps that support review, with their evidence.
- **How to verify.** Give the shortest path to checking the result, including
  where to look, what to expect, and what has already been checked. Use the
  template's filled link for the main review action.

Keep the page compact as it evolves. Rewrite superseded content, combine
overlapping sections, and remove whole sections when they no longer help. Omit
an empty Decisions section. Once the plan is complete, fold any evidence still
needed for review into **How to verify** and remove the plan if it adds no
context. Keep unresolved asks, consequential choices, and the evidence needed
to assess the result visible.

Resolve a decision only after a matching human reply through the host or chat.
A local choice or copied draft is still pending. Record the ID, choice, and
reply time as **Decided by the user (human input)**, cite the reply when
available, and update the blocked step.

## Show work and proof as it happens

Attach evidence to each substantive step while it is active so the user can
inspect the work and intervene before it is finished. Update the page as soon
as there is something new to inspect. Aim for a short report every five to ten
seconds during active work. For long operations, link live output if available
and keep the last reported action visible when the tool is quiet. Show concrete
work or evidence alongside activity and timing indicators.

- **Before starting each step**, mark it active and show the input, draft,
  source under inspection, or operation you are about to run. If the first
  result is pending, show what you will try and what result you expect.
- **During work**, add inspectable intermediate results as they appear. Link
  the exact draft, diff, trace, or live log. Use a focused excerpt, screenshot,
  or native preview for evidence that cannot be linked. Show partial results
  before the final PR or report is ready.
- **Before marking the step done**, attach the actual output or verification
  evidence to that step. Say what it demonstrates and how the user can check it.
  For a guidance change, show the changed guidance or exact diff and the
  relevant check. A status label or progress summary alone is insufficient.
  If verification is unavailable, state what remains unverified.

Use descriptive links verified from the user's delivery surface. When a link
is inaccessible, use inline evidence or a native preview. Say which evidence
is still pending. For visual checks, attach the screenshot to the verification
step. When a step produces a full page, give access to the rendered page.
Summarize logs and omit secrets and unnecessary sensitive data.

## Verify the page

Before delivering, open `output.html` in a browser and inspect it at normal
desktop and narrow sidebar widths. Check the brief fields, the decision
record, step states and count, activity, verification instructions, and the
real destinations of links. Check light and dark legibility, overflow, console
errors, and keyboard focus on controls. If a preview or browser check is
unavailable, record the limitation.
