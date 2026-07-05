# Authentication

## Name

Authentication

## Purpose

Verify that an entity is who or what it claims to be, producing proof of identity for downstream use.

## Consumes

Identity, Secrets, Encryption, Configuration

## Produces

Authentication tokens, session credentials, verification results

## Inputs

Credentials (password, token, certificate, biometric), identity claim, authentication method

## Outputs

Auth success/failure, issued token or session, expiry metadata

## Dependencies

### Capability Dependencies

Identity, Secrets, Encryption, Configuration

### External Dependencies

OAuth/OIDC providers, SAML, WebAuthn, MFA hardware

## Consumers

Authorization, all secured capabilities and applications

## Owner

`platform-security`

## Qualification

Brute-force protection; secure token generation; credential storage uses proper hashing; session expiry enforced

## Maturity

`defined` — catalog entry only; no implementation in this repository.

## Failure Modes

Invalid credentials — fail-closed, rate-limit; provider unavailable — fail-closed (no bypass); expired token — reject with refresh hint

## Replacement Strategy

none

## Explicit Non-Goals

Managing identity records (see Identity), granting permissions (see Authorization), user registration UI, password recovery UX
