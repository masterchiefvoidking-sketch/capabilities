# Email

## Name

Email

## Purpose

Compose, send, receive, and parse email messages according to internet mail standards.

## Consumes

Templating (for composition), Encryption (for TLS), Secrets (for credentials), Configuration

## Produces

Sent messages, received messages, delivery status

## Inputs

Recipient addresses, subject, body (text/HTML), attachments, headers

## Outputs

Parsed email messages, send confirmations, bounce notifications

## Dependencies

### Capability Dependencies

Templating, Encryption, Secrets, Configuration

### External Dependencies

SMTP/IMAP servers, email APIs (SendGrid, SES)

## Consumers

Notifications, Import, Messaging

## Owner

`platform-messaging`

## Qualification

RFC 5322 compliance; SPF/DKIM/DMARC support documented; attachment size limits enforced

## Maturity

`defined` — catalog entry only; no implementation in this repository.

## Failure Modes

Send failure — retry with backoff; parse failure — quarantine with diagnostic; auth failure — fail-closed

## Replacement Strategy

Messaging for real-time communication; Email remains for async formal communication

## Explicit Non-Goals

Calendar invites (see Calendar), mailing list management, spam filtering, email client UI
