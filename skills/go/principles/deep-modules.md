# Prefer deep modules

Module depth is the ratio between the size of the public interface and the useful
functionality hidden behind it. Prefer deep functions, classes, modules, and
packages that expose a small, simple contract while encapsulating complex behavior.

Do not leak private representation, sequencing, or incidental dependencies through
the public interface. Callers should depend on the contract, not reconstruct the
implementation themselves.
