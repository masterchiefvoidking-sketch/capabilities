# Backup

## Name

Backup

## Purpose

Create point-in-time copies of data, configurations, or system state for disaster recovery.

## Consumes

Filesystem, Storage, Configuration, Encryption (optional)

## Produces

Backup archives, backup manifests, restore metadata

## Inputs

Source paths or data sets, backup policy (full/incremental), retention rules, destination

## Outputs

Backup confirmation, manifest with checksums, size and duration metrics

## Dependencies

### Capability Dependencies

Filesystem, Storage, Configuration

### External Dependencies

Compression libraries, cloud backup services, tape systems

## Consumers

Restore, Sync

## Owner

`platform-infrastructure`

## Qualification

Restore drill succeeds from every backup type; checksums verify integrity; retention policy enforced automatically

## Maturity

`defined` — catalog entry only; no implementation in this repository.

## Failure Modes

Source unavailable — skip with alert; destination full — fail with notification; partial backup — mark as incomplete, do not claim success

## Replacement Strategy

none

## Explicit Non-Goals

Continuous sync (see Sync), version control (see Git), archival search, deduplication across tenants
