# Git

## Name

Git

## Purpose

Manage distributed version control operations on source repositories including clone, commit, branch, merge, and history inspection.

## Consumes

Filesystem, Configuration

## Produces

Repository state, commit objects, branch references, diffs

## Inputs

Repository path, commit messages, branch names, remote URLs, refspecs

## Outputs

Commit SHAs, diff output, merge results, status information

## Dependencies

### Capability Dependencies

Filesystem, Configuration

### External Dependencies

git binary, libgit2, remote git hosting services

## Consumers

Diff, Merge, Backup, Sync, Documentation, Testing

## Owner

`developer-tooling`

## Qualification

Operations match git semantics for supported subset; conflict detection accurate; no data loss on interrupted operations

## Maturity

`defined` — catalog entry only; no implementation in this repository.

## Failure Modes

Merge conflicts — surface to caller; remote unreachable — retry with backoff; corrupt repo — fail-closed with diagnostic

## Replacement Strategy

none for source code; Storage + Sync for non-code artifacts

## Explicit Non-Goals

Binary asset management (see Storage), CI/CD orchestration, code review UI, issue tracking
