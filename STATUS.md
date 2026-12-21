# STATUS.md

## Current State

- **Maturity:** Scaffold
- **Working State:** Skeleton only — `Component` marker struct, no
  functional implementation.
- **Test Evidence:** 1 inline `#[test]` (construction smoke test).

## What's next

1. Define the component's real responsibility and interface.
2. Implement minimal working behavior with tests (AAA pattern).
3. Add `COMPONENT.toml` manifest and interconnect hook
   (`tools-sigmaos.sh`) once the scope is stable.
