# ADR 0008 — Telegram delivery claims

## Status

Accepted for V1-053.

## Context

Communication owns notification history, scheduling policy and Telegram
consent. Automation calls Telegram's Bot API. A provider acknowledgment
can be lost after delivery and Telegram's send method has no caller-supplied
idempotency key.

## Decision

Communication reserves an owned attempt atomically with its policy decision.
Only a fresh claim gives the relay a destination and permission to dispatch.
Automation calls the provider once per claim and reports a minimized outcome
with the claim ID. Communication preserves identical result replays and
rejects conflicting results. An unresolved claim becomes uncertain and the
history continues to expose the in-app notification.

Only a structured provider rate limit permits another attempt after its
delay. Communication checks current consent, association and timing on the
new claim and limits each request to three attempts. An ambiguous outcome
requires retaining the uncertainty because another send could duplicate a
message.

## Rollout

Apply the Communication schema before publishing the Automation webhooks.
Keep the attempt ledger across rollouts. Deploy the external adapter with
runtime credential bindings and disabled execution-payload persistence.
