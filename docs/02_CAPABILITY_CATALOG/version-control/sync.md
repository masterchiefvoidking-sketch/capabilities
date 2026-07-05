# Sync

## Name

Sync

## Purpose

Keep data consistent between two or more locations or devices through bidirectional or unidirectional replication.

## Consumes

Filesystem, Storage, Diff, Configuration, Authentication (for remote sync)

## Produces

Synchronized data sets, sync status reports, conflict notifications

## Inputs

Source and destination, sync direction, conflict resolution policy, schedule trigger

## Outputs

Sync completion status, list of transferred/changed/conflicted items

## Dependencies

### Capability Dependencies

Filesystem, Storage, Diff, Configuration

### External Dependencies

Network transport, cloud sync APIs (Dropbox, iCloud)

## Consumers

Backup, Calendar, Documentation

## Owner

`platform-infrastructure`

## Qualification

Eventual consistency achieved within documented SLA; conflicts surfaced per policy; bandwidth throttling works

## Maturity

`defined` — catalog entry only; no implementation in this repository.

## Failure Modes

Network interruption — resume from checkpoint; conflict — apply configured policy or surface; auth failure — fail-closed

## Replacement Strategy

none for file-level sync; Messaging for event-driven propagation

## Explicit Non-Goals

Point-in-time backup (see Backup), real-time CRDT sync, database replication
