# Authorization

## Name

Authorization

## Purpose

Determine whether an authenticated entity has permission to perform a specific action on a specific resource.

## Consumes

Authentication, Identity, Configuration, Storage (for policy storage)

## Produces

Access decisions (allow/deny), policy evaluation audit records

## Inputs

Authenticated entity, requested action, target resource, context attributes

## Outputs

Allow/deny decision, reason code, applicable policy references

## Dependencies

### Capability Dependencies

Authentication, Identity, Configuration, Storage

### External Dependencies

Policy engines (OPA, Cedar), RBAC/ABAC frameworks

## Consumers

All secured capabilities and applications

## Owner

`platform-security`

## Qualification

Default-deny policy; decision audit trail complete; policy changes take effect within documented latency

## Maturity

`defined` — catalog entry only; no implementation in this repository.

## Failure Modes

Unauthenticated request — deny; policy store unavailable — fail-closed (deny); ambiguous policy — deny with diagnostic

## Replacement Strategy

none

## Explicit Non-Goals

Verifying identity (see Authentication), managing identity records (see Identity), encryption of data
