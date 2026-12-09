# Functional core, imperative shell

Prefer functional programming where it fits the existing codebase.

- Prefer immutable variables and data.
- Minimize global and shared mutable state.
- Make the same inputs produce the same outputs.
- Push side effects and imperative orchestration to the shell; keep domain logic in
  a functional core.
- Prefer clear maps, filters, folds, and transformations over complex stateful
  loops.
