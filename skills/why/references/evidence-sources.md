# Evidence sources

Search source control in every investigation. Select the other sources according to
the target and the missing evidence.

| Source | Most useful for |
| --- | --- |
| Git history and PRs | Implementation-time rationale and review discussion |
| Linear or another issue tracker | Product, customer, and business forcing functions |
| Design documents | Considered alternatives and long-form design rationale |
| Slack or another team chat | Informal deliberation that never reached a document |
| Datadog or other observability | Runtime conditions, incidents, latency, and capacity |
| Error tracking | Specific failures that motivated defensive code |
| Analytics warehouse | Experiments, thresholds, adoption, and product behavior |

Defensive code such as retries, timeouts, rate limits, guards, and fallbacks raises
the value of incident, observability, and error evidence. Feature flags, experiments,
thresholds, and migrations raise the value of product and analytics evidence.

For every selected source, record the query, scope, and evidence found. For a source
not selected, record either that it was unavailable or why it was not relevant
enough to search. A null search is evidence about coverage, not evidence that the
rationale never existed.
