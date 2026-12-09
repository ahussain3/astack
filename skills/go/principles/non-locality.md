# Non-locality is accidental complexity

Software becomes difficult to maintain when one conceptual change requires edits
in many distant parts of the codebase. Treat that non-locality as evidence of an
unclear responsibility boundary, duplicated domain knowledge, or a leaky
abstraction.

Move the concept behind one coherent contract so future changes have one natural
home. Do not hide real cross-system coordination merely to reduce the file count.
