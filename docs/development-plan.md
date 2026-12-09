# Roadmap

A source contract for ECS task definitions: who owns each field, which source supplies it, and whether a declaration is safe before deployment.

## Done

- Checker, resolver, guard, synchronization, migration planning and a CDK construct.
- End-to-end verification on one development service.
- `guard` detects an application revision that changed since render.
- The application workflow serializes its own deployments.

## Next

- Coordinate every writer: stop or re-synthesize the infrastructure deployment when the live application revision changes after synthesis.
- Offline ownership demo with synthetic settings: a conflicting writer resets a setting, the contract path preserves it, and a bad declaration fails without credentials.
- Secret rotation and rollback demonstration with retained keys and explicit `--prune` behavior.
- Schema and compatibility table, least-privilege role fixtures and a structured summary that emits names and verdicts only.
- Second use case: sidecars, more than one environment and cross-repository coordination.
- Bounded dependency majors and verification of the built package with optional extras.
