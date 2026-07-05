# Capability Constitution

The governing rules for what belongs in this catalog and how entries are created, reviewed, and maintained.

## Core Principles

### 1. Definition Before Implementation

No capability may be implemented in a consumer repository until a catalog entry exists here with all required template fields completed.

### 2. One Capability, One Owner

Every capability has exactly one accountable owner. Owners approve boundary changes and coordinate implementations.

### 3. Boundaries Over Features

Definitions describe **abilities and boundaries**, not feature lists or implementation details. Features belong in consumer repositories.

### 4. Reuse Over Reinvention

Consumer repositories must search this catalog before building new functionality. Duplication requires an ADR in `08_DECISIONS/`.

### 5. Non-Goals Are Mandatory

Every entry must state what it does **not** do. Absence of a non-goal is not permission to expand scope.

## What Qualifies as a Capability

A capability is a **reusable, domain-bounded ability** that:

- Solves a class of problems, not a single application feature
- Can be consumed by multiple independent systems
- Has a clear input/output contract at the conceptual level
- Can be implemented, replaced, or qualified independently

## What Does Not Qualify

| Example | Why it fails |
|---------|--------------|
| "User dashboard" | Application feature, not reusable ability |
| `stringUtils.trim()` | Utility function, not a capability |
| `POST /api/v1/users` | API endpoint, not a capability |
| "PostgreSQL adapter" | Implementation detail; the capability is `Storage` |

## Naming Rules

- Use Title Case for display names
- Use kebab-case for filenames (e.g., `speech-recognition.md`)
- One canonical name per capability — no aliases in the catalog
- Prefer domain nouns over technology names (`Storage` not `S3`)

## Required Template

All entries must follow [CAPABILITY_TEMPLATE.md](CAPABILITY_TEMPLATE.md). Pull requests missing any required field will not be merged.

## Review Criteria

Reviewers verify:

1. **Uniqueness** — No duplicate or near-duplicate capabilities
2. **Clarity** — Purpose and non-goals are unambiguous
3. **Dependency validity** — Referenced capabilities exist in the catalog
4. **Owner assignment** — A named owner is present
5. **Consumer plausibility** — Expected consumers are realistic

## Amendment Process

1. Propose changes via pull request to the relevant catalog entry
2. Owner reviews and approves
3. If boundaries change materially, add an ADR to `08_DECISIONS/`
4. Update `04_DEPENDENCIES/` and `05_CONSUMERS/` if relationships change
5. Update `INITIAL_CAPABILITY_CATALOG.md` index if categories or counts change

## Authority

This constitution, capability definitions, and ADRs in `08_DECISIONS/` form the authoritative source. Consumer repository documentation is subordinate to this catalog.
