# Ranking evidence

Recommend people from evidence of relevant context, not raw activity counts.

Strong signals include:

- currently leading or implementing a relevant in-flight project;
- recent substantive changes to the exact path or behavior;
- repeated review or maintenance of the area;
- explicit ownership in repository or team metadata;
- authored design decisions or incident follow-up for the topic;
- recent Slack participation that demonstrates direct knowledge.

Weak signals include:

- the last blame line when the change was mechanical;
- generated-file authorship;
- a large commit count without topical relevance;
- a mention in Slack without participation;
- stale ownership with no recent corroboration.

Distinguish these roles instead of forcing one winner:

- **Current owner:** Accountable for the area now.
- **Active implementer:** Working on a relevant change or project now.
- **Reviewer:** Repeatedly reviews or approves changes in the area.
- **Historical expert:** Understands why the current design exists.
- **Adjacent owner:** Owns an important dependency or consumer.

Prefer a small set whose roles complement each other. Rank recent, direct evidence
above older or inferred evidence. When team identity or ownership is uncertain, say
so and show the evidence rather than completing the organizational map by guess.
