# capabilities

**Generation 2 Foundation — Canonical Capability Catalog**

This repository is the source of truth for every reusable capability that may exist in the personal digital ecosystem.

## What This Is

A structured catalog describing **what** reusable abilities exist, **what they do**, **what they do not do**, and **who owns and consumes them**.

## What This Is Not

| Not this | Why |
|----------|-----|
| SDK | No callable interfaces or client libraries |
| Runtime | No execution environment or process orchestration |
| Utility library | No shared helper functions or code |
| Application | No user-facing product or service |
| API | No endpoints, protocols, or network surfaces |

This repository **defines** capabilities. It does **not** perform them.

## Mission

Every future repository should first ask:

> **Can an existing capability solve this?**

- **If yes** → Reuse the existing capability definition and implement against it elsewhere.
- **If no** → Create a new capability definition here **before** writing implementation code.

## Repository Structure

```
docs/
├── INITIAL_CAPABILITY_CATALOG.md   # Summary index of all seeded capabilities
├── 00_OVERVIEW/                    # Purpose, scope, and how to use this repo
├── 01_CAPABILITY_CONSTITUTION/     # Rules, template, and governing principles
├── 02_CAPABILITY_CATALOG/          # Individual capability definitions
├── 03_CAPABILITY_LIFECYCLE/        # Birth, evolution, deprecation, retirement
├── 04_DEPENDENCIES/                # Cross-capability dependency model
├── 05_CONSUMERS/                   # Who consumes what and how
├── 06_IMPLEMENTATION_GUIDE/        # How to implement a capability elsewhere
├── 07_QUALIFICATION/               # Maturity, testing, and readiness criteria
├── 08_DECISIONS/                   # Architecture decision records
└── 09_FUTURE/                      # Research, gaps, and planned capabilities
```

## Quick Start

1. Read [docs/00_OVERVIEW/README.md](docs/00_OVERVIEW/README.md) for orientation.
2. Review [docs/INITIAL_CAPABILITY_CATALOG.md](docs/INITIAL_CAPABILITY_CATALOG.md) for the full capability index.
3. Before building anything new, search [docs/02_CAPABILITY_CATALOG/](docs/02_CAPABILITY_CATALOG/) for an existing definition.
4. If none exists, copy [docs/01_CAPABILITY_CONSTITUTION/CAPABILITY_TEMPLATE.md](docs/01_CAPABILITY_CONSTITUTION/CAPABILITY_TEMPLATE.md) and submit a new catalog entry.

## Rules

- **No runtime code** in this repository.
- **No implementations** — definitions only.
- **No APIs, utilities, or frameworks** — those belong in consumer repositories.
- Every capability must answer: *What does it do? What does it NOT do? Who owns it? Who consumes it?*

## Success Criteria

This repository becomes the canonical reference consulted by every future system before writing implementation code.
