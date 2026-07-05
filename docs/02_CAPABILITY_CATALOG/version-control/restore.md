# Restore

## Name

Restore

## Purpose

Recover data, configurations, or system state from a previously created backup to a specified point in time.

## Consumes

Backup, Filesystem, Storage, Configuration

## Produces

Restored data at target location, restore report

## Inputs

Backup manifest or archive, target location, restore scope (full/partial), point-in-time selector

## Outputs

Restored files or data, restore confirmation, integrity verification results

## Dependencies

### Capability Dependencies

Backup, Filesystem, Storage, Configuration

### External Dependencies

Decompression libraries, cloud restore APIs

## Consumers

Disaster recovery workflows, Testing (for validation)

## Owner

`platform-infrastructure`

## Qualification

Restored data passes checksum verification; partial restore respects scope; no overwrite without explicit confirmation

## Maturity

`defined` — catalog entry only; no implementation in this repository.

## Failure Modes

Corrupt backup — fail-closed with diagnostic; insufficient space — fail before modifying target; version mismatch — warn and require confirmation

## Replacement Strategy

none

## Explicit Non-Goals

Creating backups (see Backup), live replication (see Sync), data migration between formats
