---
name: who
description: Find the people and teams best placed to answer a specific question or advise on a code area. Use a prompt to investigate ownership, recent changes, Slack discussions, history, and in-flight work.
disable-model-invocation: true
---

# Who

Before significant work, read and follow [the human-facing output artifact
contract](../go/references/output-html.md). Keep `output.html` current throughout
the workflow.

Investigate read-only. Identify the people and teams with the strongest current or
historical context for the question. Explain why each recommendation is relevant.
Do not message anyone or assign work.

## Anchor the question

Use the prompt to identify the code, product area, behavior, or decision in scope.
For code, locate the relevant files and symbols before searching for people. If the
target is ambiguous, state the most likely interpretation from the current context
and proceed so the user can redirect it.

## Gather evidence proportionally

Search the sources that can distinguish current ownership, historical expertise,
and nearby active work. Search independent sources in parallel when useful.

- Git blame and file history for substantive authorship and maintenance.
- Commits and PRs for authors, reviewers, discussion, and recent changes.
- CODEOWNERS and repository ownership metadata for accountable teams.
- Slack messages and threads for active experts and current discussions.
- Linear tickets and projects for owners, collaborators, and in-flight work.
- Google Drive and Notion documents for project plans, design decisions,
  collaborators, and long-term owners.

Prioritize recent evidence and open work when it can affect the task now. Follow
links between recent commits, PRs, Slack threads, Linear work, Google Drive or
Notion documents, and projects to find changes that have not landed yet.

Read [ranking evidence](references/ranking-evidence.md) before selecting the final
recommendations.

## Recommend

Return a concise ranked list or table with:

- person and team;
- why they are relevant;
- role in this topic, such as current owner, active implementer, reviewer, or
  historical expert;
- dated evidence with stable citations;
- confidence;
- the specific question they are best placed to answer.

Then list recent or in-flight changes that could affect the work, including their
owners and status. Use the repository’s review links for PRs.

End with the sources searched, meaningful null results, unavailable sources, and
remaining ownership uncertainty. Do not guess a person's team from weak signals.
