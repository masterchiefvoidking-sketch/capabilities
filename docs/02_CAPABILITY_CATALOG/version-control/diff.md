# Diff

## Name

Diff

## Purpose

Compute and represent structural differences between two versions of text, data, or structured content.

## Consumes

Filesystem or Git (for versioned content)

## Produces

Diff hunks, change summaries, unified or structured diff output

## Inputs

Two content versions (or references), diff algorithm preferences, context lines

## Outputs

Diff representation (unified, side-by-side, JSON patch), change statistics

## Dependencies

### Capability Dependencies

Filesystem

### External Dependencies

Diff algorithms (Myers, patience), binary diff libraries

## Consumers

Merge, Git, Testing, Documentation, Validation

## Owner

`developer-tooling`

## Qualification

Output matches reference diff tools for text; binary diff behavior documented; large file performance acceptable

## Maturity

`defined` — catalog entry only; no implementation in this repository.

## Failure Modes

Content too large — stream or chunk; encoding mismatch — detect and report; binary content — mark as binary, no text diff

## Replacement Strategy

none

## Explicit Non-Goals

Performing merges, semantic understanding of changes, three-way merge resolution, visual diff rendering
