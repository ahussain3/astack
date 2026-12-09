# Complex exploration

Choose two to four non-overlapping slices that together answer the question. Useful
slices include the entry path, state or data flow, service boundaries, persistence,
and failure or fallback paths.

Each explorer reports:

- components and their source locations;
- the ordered execution or data flow;
- inputs, outputs, and boundaries;
- every important file read;
- non-obvious behavior;
- gaps and unresolved contradictions.

An explorer owns one slice. It does not summarize the entire subsystem. The final
explanation verifies and combines the slices into one mental model.
