# careeros-communication-service

Message drafts and approval-gated delivery.

Repository: https://github.com/FievezRomain/careeros-communication-service

## V1 message drafts

The Communication service creates and previews owned text message drafts.
A version preserves its channel, intended recipient references and text.
Revising a draft appends a new version and preserves earlier previews.
The version digest covers the full message that the person reviews.

Creation and preview leave the message in draft. The draft endpoints are documented in the
[Communication Draft API](../../contracts/openapi/communication/v1/openapi.yaml).

## V1 approved in-app delivery

The first delivery adapter places an approved `in_app` message in the
owning CareerOS account's inbox. The single recipient reference must be
the authenticated account UUID. Approval binds the current version and
content digest. A separate explicit confirmation is required to deliver.
Revised drafts require a new approval.

Delivery records the outcome once, atomically with the inbox entry and
the idempotency key. The caller can read the receipt and, on success,
retrieve the exact inbox message. Unavailable channels and recipients
produce a recorded failure with the reason and retry safety.

## V1 notification preferences and policy

A person can control relevant opportunities, application updates and follow-up
notifications, and choose in-app and Telegram independently. The in-app
channel starts enabled. Telegram opt-in is recorded explicitly. The person's
time zone controls quiet hours and the optional daily digest time.

The internal planner records one receipt per source event and groups
equivalent events within fifteen minutes of each other. Daily digests
use a group ID for the next allowed local delivery window. The plans
carry opaque references and timing information. At dispatch, the consumer
uses current preferences to exclude disabled channels or defer sending.
Telegram additionally requires verified account linkage.

V1-052 owns the Matching subscription, in-app notification history and
Telegram account linking. The `recommendation.created.v1` source supplies
the owner, event, occurrence and opportunity references for that story.

## Shared rules

- Version all public contracts.
- Validate authorization and ownership at the boundary.
- Use fictitious examples only.
- Propagate correlation IDs while redacting sensitive payloads.
- Require explicit user approval for consequential external actions.