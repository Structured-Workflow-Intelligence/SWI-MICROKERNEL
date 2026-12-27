# SWI-MICROKERNEL Architecture

## Responsibility

Defines the smallest trusted SWI state-transition core and its explicit interfaces.

## Component scope

Typed state model; transition evaluator; invariant checks; event envelope; deterministic decision interface.

## Processing discipline

1. Receive requests with explicit source and correlation identifiers.
2. Validate structure, version, scope and provenance.
3. Reference evidence by stable identifier and digest.
4. Apply only this repository's responsibility.
5. Return typed results with explicit reasons.
6. Preserve requests, decisions and outcomes as separate records.

## Integration rules

- Use versioned interfaces.
- Do not duplicate another repository's source of truth.
- Avoid circular dependencies.
- Preserve UNKNOWN as distinct from FALSE.
- Do not silently upgrade trust or authority.

## Explicit boundary

No invented human approval, evidence, external execution or automatic resumption.

## Implementation status

Architecture documented. Executable implementation and interoperability tests remain to be built and reviewed.
