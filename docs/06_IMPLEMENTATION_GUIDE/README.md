# Implementation Guide

How to implement a capability **in a consumer repository** — not in this catalog.

## Golden Rule

> Implement capabilities elsewhere. Define them here.

This repository contains **zero** runtime code, utilities, or APIs.

## Implementation Workflow

```
1. Find or create catalog definition
         │
         ▼
2. Read Purpose, Non-Goals, Dependencies
         │
         ▼
3. Design implementation within stated boundaries
         │
         ▼
4. Build in consumer repository
         │
         ▼
5. Qualify per capability's Qualification field
         │
         ▼
6. Register in 05_CONSUMERS/
```

## Design Constraints

| Do | Don't |
|----|-------|
| Respect explicit non-goals | Expand scope without catalog amendment |
| Declare capability dependencies | Silently embed another capability's logic |
| Use catalog names in code comments/docs | Invent alternate names for the same ability |
| Fail according to documented failure modes | Invent new failure semantics |
| Make implementation swappable | Hard-code to a single vendor/library in the capability interface |

## Suggested Consumer Repository Structure

```
consumer-repo/
├── capabilities/           # Capability implementation modules
│   ├── filesystem/
│   ├── logging/
│   └── ...
├── docs/
│   └── CAPABILITIES.md     # Links back to this catalog
└── ...
```

Each implementation module should reference its catalog entry:

```markdown
## Filesystem

**Catalog:** [capabilities/docs/02_CAPABILITY_CATALOG/infrastructure/filesystem.md](link)
**Maturity:** implemented
**Owner:** platform-team
```

## Interface Design Guidance

- Define interfaces at the **capability boundary**, not the library boundary
- Prefer adapter patterns so implementations can be replaced per Replacement Strategy
- Configuration flows through the **Configuration** capability, not ad-hoc env vars
- Secrets flow through the **Secrets** capability, never embedded in code

## Qualification Handoff

Before marking an implementation as `qualified`:

1. Complete all criteria in the capability's **Qualification** field
2. Document results in consumer repo
3. Update maturity in catalog entry
4. See [07_QUALIFICATION/README.md](../07_QUALIFICATION/README.md)

## When Implementation Reveals a Gap

If implementation uncovers a missing sub-capability:

1. **Stop** — do not bolt it onto an existing definition
2. Propose a new catalog entry or boundary amendment
3. Get owner approval
4. Then implement
