# Qualification

Criteria and process for determining when a capability **implementation** is production-ready.

## Scope

This section governs **implementations in consumer repositories**, not catalog entries themselves. A catalog entry at `defined` maturity is complete without any implementation.

## Qualification Levels

| Level | Requirements |
|-------|--------------|
| **Smoke** | Basic happy-path works for primary use case |
| **Functional** | All documented inputs/outputs handled; failure modes implemented |
| **Production** | Security reviewed, performance acceptable, monitored, documented |
| **Certified** | Passes capability-specific qualification criteria; cross-consumer interoperability verified |

## Generic Qualification Checklist

Every implementation should satisfy:

- [ ] Implements only what the catalog **Purpose** describes
- [ ] Respects all **Explicit Non-Goals**
- [ ] Handles all documented **Failure Modes**
- [ ] Uses **Dependencies** via their interfaces, not reimplementation
- [ ] Configuration via **Configuration** capability
- [ ] Sensitive data via **Secrets** capability
- [ ] Observable via **Logging** and/or **Telemetry**
- [ ] Tested via **Testing** capability
- [ ] Documented in consumer repo with link to catalog entry

## Per-Capability Criteria

Each capability definition includes a **Qualification** field with specific criteria. Those override generic checks where they conflict.

## Qualification Records

When an implementation reaches production or certified level, record:

```markdown
### {Capability Name} — {Consumer Repo}

| Level | Date | Reviewer | Evidence |
|-------|------|----------|----------|
| Production | YYYY-MM-DD | owner | link to test results |
```

Store records in the consumer repository. Reference them from the capability's maturity field in the catalog.

## Disqualification

An implementation loses qualified status if:

- A material catalog boundary change invalidates the implementation
- A security vulnerability is found in the capability boundary
- Failure mode handling is proven inadequate
- The implementation violates explicit non-goals

## Review Process

1. Implementer self-assesses against capability Qualification field
2. Owner reviews evidence
3. Maturity updated in catalog entry
4. Consumer registry updated in `05_CONSUMERS/`
