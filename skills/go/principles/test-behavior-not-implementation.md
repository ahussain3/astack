# Test behavior, not implementation

A test is a claim about behavior that a caller, end user, or another service can
observe through its interface. Observable behavior includes return values, errors,
readable state, requests sent, rows written, and messages emitted. Private helpers,
internal call order, intermediate data, and internal collaborators are
implementation details.

Judge a test against two imagined changes:

- Break the promised behavior. If the test still passes, it does not protect the
  contract.
- Preserve the observable behavior while restructuring the internals. If the test
  fails, it is coupled to the implementation.

Keep tests that catch the first change and survive the second. Drive the code
through the interface its users exercise, derive expected results from the
requirement rather than the code under test, and assert exactly what the contract
promises.

The contract determines whether an assertion is behavioral. An external request
payload is behavior because another service observes it. A private helper call is
implementation. An error type callers branch on is behavior; exact wording no
caller relies on is not. A compile-time type check or cross-table invariant can be
behavior when that invariant is the contract.
