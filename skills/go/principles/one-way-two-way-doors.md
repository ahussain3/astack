# One-way and two-way doors

Match design effort to reversibility.

Data models, database schemas, public APIs, and other one-way doors are expensive
to change. Spend substantial design and review effort on them, and use the strongest
available model or reviewer.

One-off scripts, disposable experiments, and easily replaced logic are two-way
doors. Keep them correct for their purpose, but do not spend one-way-door effort on
code that is cheap to change or discard.
