# Messaging

## Name

Messaging

## Purpose

Enable real-time or near-real-time bidirectional communication between entities through direct or group channels.

## Consumes

Authentication, Identity, Encryption (optional), Configuration

## Produces

Messages, delivery receipts, presence status

## Inputs

Message content, channel or recipient, message type (text, media, system)

## Outputs

Delivered messages, read receipts, typing indicators, presence updates

## Dependencies

### Capability Dependencies

Authentication, Identity, Configuration

### External Dependencies

Messaging protocols (XMPP, Matrix, WebSocket), chat APIs (Slack, Discord)

## Consumers

Notifications, all collaborative applications

## Owner

`platform-messaging`

## Qualification

Message ordering guarantees documented; end-to-end encryption option tested; offline message delivery

## Maturity

`defined` — catalog entry only; no implementation in this repository.

## Failure Modes

Recipient offline — queue with TTL; channel not found — reject; rate limit — throttle with notice

## Replacement Strategy

none for real-time; Email for async

## Explicit Non-Goals

Email (see Email), push notifications (see Notifications), video conferencing, social media publishing
