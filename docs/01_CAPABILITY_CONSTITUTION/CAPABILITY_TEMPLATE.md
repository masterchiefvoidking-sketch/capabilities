# Capability Template

Every capability in this catalog **must** define all fields below. Copy this template when adding a new entry to `02_CAPABILITY_CATALOG/`.

---

## Name

A single, canonical identifier in Title Case (e.g., `Filesystem`, `Speech Recognition`).

Use the same name everywhere: filenames, cross-references, and consumer documentation.

---

## Purpose

One to three sentences describing **what problem this capability solves** and **what reusable ability it represents**.

Answer: *What does it do?*

---

## Consumes

Other capabilities (or external primitives) that this capability **requires** to function.

Use catalog names where possible. Write `none` if the capability has no upstream capability dependencies.

---

## Produces

Artifacts, events, or state that this capability **creates** for downstream use.

Be specific about the nature of output (e.g., "structured log events", "verified identity tokens").

---

## Inputs

The data, requests, or triggers this capability accepts.

Distinguish required vs. optional inputs where relevant.

---

## Outputs

The data, responses, or side effects this capability returns or emits.

---

## Dependencies

### Capability Dependencies

Catalog capabilities this definition depends on (may overlap with Consumes).

### External Dependencies

Operating system services, third-party APIs, hardware, or standards not defined in this catalog.

---

## Consumers

Systems, repositories, or capability types expected to **use** this capability.

Use `TBD` for newly defined capabilities with no known consumers yet.

---

## Owner

The team, domain, or role accountable for:

- Maintaining this definition
- Approving changes to boundaries and non-goals
- Coordinating implementation in consumer repositories

---

## Qualification

Criteria that must be met before an **implementation** of this capability (in another repo) is considered production-ready.

Examples: correctness benchmarks, security review, interoperability tests.

This field describes **how to qualify implementations**, not how to qualify this catalog entry.

---

## Maturity

| Level | Meaning |
|-------|---------|
| `proposed` | Idea captured; boundaries not yet reviewed |
| `defined` | Full template completed; ready for implementation planning |
| `implemented` | At least one consumer repo has a working implementation |
| `qualified` | Implementation passed qualification criteria |
| `deprecated` | Superseded; new work should not target this capability |
| `retired` | No active implementations; definition kept for history |

Catalog entries in this repository start at **`defined`** unless explicitly marked `proposed`.

---

## Failure Modes

Known ways this capability can fail, degrade, or behave unexpectedly.

Include whether failures are fail-open, fail-closed, or configurable.

---

## Replacement Strategy

What capability (if any) could replace this one, and under what conditions migration should occur.

Write `none` if no replacement is anticipated.

---

## Explicit Non-Goals

What this capability **deliberately does not do**.

Answer: *What does it NOT do?*

This is the most important boundary field. Be specific.

---

## Checklist Before Submitting

- [ ] Name is unique in the catalog
- [ ] Purpose is distinct from overlapping capabilities (see INITIAL_CAPABILITY_CATALOG known overlaps)
- [ ] Non-goals explicitly exclude scope creep
- [ ] Dependencies reference existing catalog entries or are marked external
- [ ] Owner is assigned
- [ ] Maturity is set appropriately
