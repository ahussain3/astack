# Concentric tech-debt circles

The cost of technical debt increases as it moves toward the center of the system.
Debt in a disposable script or fringe adapter is more tolerable than debt in a core
flow, domain model, public contract, or heavily reused abstraction.

Use this position to decide whether debt is acceptable and how urgently to remove
it. Keep compromises at the fringe rather than allowing them to shape the core.
