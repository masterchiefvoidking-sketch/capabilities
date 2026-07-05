# Capability Lifecycle

How capabilities move from proposal to retirement.

## Lifecycle Stages

```
proposed ──► defined ──► implemented ──► qualified
                              │              │
                              ▼              ▼
                         deprecated ──► retired
```

| Stage | Catalog State | Implementation State |
|-------|---------------|----------------------|
| **proposed** | Partial template; under discussion | None |
| **defined** | Full template; approved boundaries | None required in this repo |
| **implemented** | Stable definition | At least one consumer repo has working code |
| **qualified** | Stable definition | Implementation passed qualification criteria |
| **deprecated** | Definition frozen; migration path documented | Existing implementations maintained but not extended |
| **retired** | Archived for reference | No active implementations |

## Transitions

### proposed → defined

- All template fields completed
- Owner assigned
- Constitution review passed
- No unresolved overlap conflicts

### defined → implemented

- Occurs in a **consumer repository**, not here
- Consumer repo links back to this catalog entry
- Entry added to `05_CONSUMERS/`

### implemented → qualified

- Qualification criteria from the capability definition are met
- Documented in `07_QUALIFICATION/`
- Maturity field updated in catalog entry

### any → deprecated

- Replacement capability identified (or explicit "no replacement" ADR)
- Migration guide published
- ADR recorded in `08_DECISIONS/`
- Consumers notified via `05_CONSUMERS/`

### deprecated → retired

- All consumers migrated or decommissioned
- Definition moved to archive section or marked retired in place

## Catalog-Only Lifecycle

Entries in **this repository** are typically `defined` until a consumer implementation exists. This repo does not host implementations, so `implemented` and `qualified` maturity levels are updated when consumer repos report status.

## Review Cadence

| Trigger | Action |
|---------|--------|
| New consumer adopts a capability | Update `05_CONSUMERS/` |
| Boundary change proposed | Owner review + ADR if material |
| Annual review | Owner confirms definition still accurate |
| Overlap discovered | Resolve in `08_DECISIONS/` or merge definitions |
