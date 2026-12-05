# ADR 0007: Versioned recommendation projections and outbox

Status: proposed for V1-058.

The matching service owns durable recommendation evaluations, transitions,
extraction evidence and notification intent in its PostgreSQL database. Job and
profile services own their source versions. A worker owned by Matching maps
source events and authorized API responses to versioned matching updates.
The projection carries confirmed facts, decision criteria and verified source
requirements. Opportunity and profile projections can arrive in either order.

The match identity combines the immutable job, confirmed profile and criteria
versions with the matcher version. A user correction has its own evidence
revision. One successful extraction can serve multiple profiles in the same
tenant when they share the same immutable opportunity version and source.

The matching transaction records evidence, the latest decision, the event receipt
and the outgoing intent atomically. `com.careeros.recommendation.created.v1` is a
CloudEvent for an inactive-to-active transition. A deployment relay reads the
owned outbox and forwards that event on `recommendation.created.v1`. Delivery is
at least once and downstream consumers deduplicate by event ID. Channel delivery
and preference checks are owned by Communication and its delivery workflow.

V1-052 consumes the owned outbox directly through the versioned Matching
API. Communication advances an account-scoped offset in the transaction
that records notification plans and owned history. This reuses the existing
append-only ordering and allows the relay to retry without duplicates.

## Publishing discovery and profile events

Profile and Job publish committed events from their own databases to RabbitMQ.
Each publisher runs from its owning service image with credentials for that
database and write access to its exchange. Infrastructure declares the exchanges
and binds a durable queue for each consumer. The publishers do not declare queues.

| Producer | Exchange | Routing key |
| --- | --- | --- |
| Profile | `careeros.profile` | `profile.match-relevant-change.v1` |
| Job | `careeros.job` | `job.opportunity-version-discovered.v1` |

The JSON body is the event already defined by the respective OpenAPI event
feed. AMQP message ID is the original event ID, correlation ID is preserved,
delivery is persistent and the integer `careeros-position` header is the
position within the owning account and tenant. A publisher records delivery only
after a routed broker confirmation. A lost confirmation or a failed database
commit may redeliver the same event, so each consumer deduplicates by event ID.

The discovery projection and Matching use separate queues for Profile events.
Infrastructure declares `careeros.profile.match-relevant-change.v1` for n8n and
`careeros.matching.profile.v1` and `careeros.matching.job.v1` for Matching before
publishers start. Consumers acknowledge only after their durable projection or
an idempotent downstream command has succeeded. Retries and dead-letter
handling are scoped to each consumer.
The n8n schedule continues to trigger search runs on Job; Job determines
eligibility from the projected search criteria and the owner's daily window.

Matching resolves the immutable source data through authorized Profile and Job
APIs. A broker message is a reference to source evidence. The consumer verifies
the account, tenant and version against the source before applying a projection.
Private profile text and job descriptions remain outside the broker event.
The owner-bound event feeds remain available for bounded replay.

Each source service must authenticate the Matching worker with its own
tenant-bound service scope and resolve the owner from the stored event ID.
Its response includes the event position, owner and immutable version. A tenant
or version mismatch prevents projection. A source must never treat an AMQP
owner field as an authenticated user or give the worker a person's refresh token.

Profile evidence contains confirmed facts and the criteria state captured for the
event. A replay must not build historical evidence from the current profile.
Historical events lacking immutable evidence require an owner-scoped baseline
from the source service before subsequent changes can be replayed. Job evidence
is the retained opportunity version under the account that ran discovery.
