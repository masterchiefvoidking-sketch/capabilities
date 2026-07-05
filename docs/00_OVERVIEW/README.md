# Overview

## Purpose

The **capabilities** repository is the canonical catalog of reusable abilities in the personal digital ecosystem. It exists so that every system can discover, reuse, and extend well-defined capabilities instead of reinventing them.

## Scope

### In Scope

- Capability definitions (name, purpose, boundaries, dependencies, consumers)
- Governance rules for creating and evolving capabilities
- Lifecycle stages from proposal through retirement
- Dependency and consumer relationship documentation
- Qualification criteria and maturity levels
- Architecture decisions affecting capability design

### Out of Scope

- Source code, binaries, or deployable artifacts
- Runtime configuration or infrastructure-as-code
- API specifications or protocol implementations
- Test suites or benchmarking harnesses
- Application-specific business logic

## Audience

| Audience | Use this repo to… |
|----------|-------------------|
| System architects | Decide whether a new capability is needed before designing a system |
| Implementers | Understand boundaries and contracts before building in another repo |
| Operators | Trace which capabilities a running system depends on |
| Reviewers | Validate that new work reuses or properly extends the catalog |

## How to Use This Repository

```
┌─────────────────────────────────────────────────────────┐
│  New need arises in a consumer repository               │
└────────────────────────┬────────────────────────────────┘
                         ▼
┌─────────────────────────────────────────────────────────┐
│  Search 02_CAPABILITY_CATALOG/ and INITIAL_CATALOG      │
└────────────────────────┬────────────────────────────────┘
                         ▼
              ┌──────────┴──────────┐
              ▼                     ▼
     Capability exists        No match found
              │                     │
              ▼                     ▼
     Implement elsewhere     Define here first
     per IMPLEMENTATION_GUIDE  using CAPABILITY_TEMPLATE
              │                     │
              └──────────┬──────────┘
                         ▼
┌─────────────────────────────────────────────────────────┐
│  Update CONSUMERS and DEPENDENCIES as systems evolve    │
└─────────────────────────────────────────────────────────┘
```

## Document Map

| Section | Path | Contents |
|---------|------|----------|
| Overview | `00_OVERVIEW/` | This document |
| Constitution | `01_CAPABILITY_CONSTITUTION/` | Rules and template |
| Catalog | `02_CAPABILITY_CATALOG/` | Capability definitions |
| Lifecycle | `03_CAPABILITY_LIFECYCLE/` | Stages and transitions |
| Dependencies | `04_DEPENDENCIES/` | Cross-capability graph |
| Consumers | `05_CONSUMERS/` | Consumer registry |
| Implementation Guide | `06_IMPLEMENTATION_GUIDE/` | How to build elsewhere |
| Qualification | `07_QUALIFICATION/` | Readiness criteria |
| Decisions | `08_DECISIONS/` | ADRs |
| Future | `09_FUTURE/` | Research and gaps |

## Related Documents

- [INITIAL_CAPABILITY_CATALOG.md](../INITIAL_CAPABILITY_CATALOG.md) — Seeded capability index
- [CAPABILITY_TEMPLATE.md](../01_CAPABILITY_CONSTITUTION/CAPABILITY_TEMPLATE.md) — Required fields for every entry
