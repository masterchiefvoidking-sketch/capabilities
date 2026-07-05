# Merge

## Name

Merge

## Purpose

Combine changes from multiple sources into a single unified version, detecting and surfacing conflicts for resolution.

## Consumes

Diff, Filesystem or Git

## Produces

Merged content, conflict markers, merge metadata

## Inputs

Base version, one or more change sets, merge strategy (e.g., recursive, ours, theirs)

## Outputs

Merged result, list of conflicts requiring manual resolution

## Dependencies

### Capability Dependencies

Diff, Filesystem

### External Dependencies

Three-way merge algorithms

## Consumers

Git, Sync, Configuration, Documentation

## Owner

`developer-tooling`

## Qualification

Conflict detection complete — no silent data loss; auto-merge correctness verified against reference implementations

## Maturity

`defined` — catalog entry only; no implementation in this repository.

## Failure Modes

Unresolvable conflicts — return conflict markers, never silently pick a side; corrupt input — fail-closed

## Replacement Strategy

none

## Explicit Non-Goals

Computing diffs (see Diff), version history management (see Git), CRDT-based real-time collaboration
