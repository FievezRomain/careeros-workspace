# ADR 0009 — Analytics lifecycle observations

## Status

Accepted for V1-041.

## Context

Matching exposes a versioned owned recommendation outbox. Application
records statuses, phase changes and corrections in owned history. Analytics
needs replayable facts with provenance while the source services retain
their own data.

## Decision

The trusted relay delivers facts through an owner-bound, source-scoped HTTP
endpoint. Matching can deliver its existing CloudEvent. Application history
can be mapped to a smaller CloudEvent using the transition ID as the event ID.
The relay maps the fields before forwarding and keeps notes and reporting
identities within the authorized Application boundary.

Analytics persists only the normalized projection under tenant, account,
source and event identity. It preserves the original event time. An
application's monotonic position identifies where a transition belongs even
when a correction arrives first. Storage acknowledges the same effective
fact after commit and rejects conflicting IDs or positions.

## Consequences

Analytics has its own PostgreSQL lifecycle ledger. Relays retain their
source checkpoints or retry queues and can replay an acknowledged fact.
V1-042 can derive counts and corrections from the immutable observations
with the appropriate ownership boundary and completeness checks.
