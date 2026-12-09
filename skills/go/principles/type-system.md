# Make the type system do the work

Encode domain distinctions, valid states, and invariants in types so they can be
reviewed statically and enforced while coding. Prefer a `UserId` type over a raw
integer or string when that distinction fits the language and surrounding codebase.

Use the type system to prevent mistakes, not to create ceremony. Stay consistent
with the codebase's type conventions.
