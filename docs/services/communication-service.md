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

## Message data export

`GET /v1/message-drafts/export` requires `messages:drafts:read`. It pages through
owned draft versions with their original previews, approval receipts and delivery
receipts. The response uses `Cache-Control: no-store`. Pass the returned
`nextAfter` fields as `afterDraftId` and `afterVersion`. A null cursor marks the
last page. The default page size is 50 and the maximum is 100. API state for
notification preferences, history and Telegram association remains available
through their dedicated read endpoints.
[BR-COM-019 and BR-ACC-003](../business-rules/catalog.md)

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

## V1 recommendation history and Telegram association

Communication reads the account's append-only Matching outbox through an
authenticated relay. It applies preference policy, records the history
entry and advances the relay offset in one transaction. The owned history
exposes the reason and a link to the pinned offer on or after the planned
time.

Telegram linking starts after a trusted private bot command. A signed-in
person confirms the one-time code within ten minutes and can revoke the
active association. The delivery request is readable only by an owned
consumer with current consent and linkage, when the request is due. Its
payload contains the routing destination and a small reference to the
CareerOS notification.

The trusted relay must obtain a one-time claim to send. Communication
rechecks consent, linkage and timing before each grant. The relay reports
the result for that claim. An already recorded result can be replayed safely.
The person's in-app history shows successful, failed or uncertain delivery.
Only an explicit provider rate limit enables a later attempt, up to three
attempts for a request. The service keeps the attempt ledger without the
destination or message text. See the
[Communication API](../../contracts/openapi/communication/v1/openapi.yaml).

## Shared rules

- Version all public contracts.
- Validate authorization and ownership at the boundary.
- Use fictitious examples only.
- Propagate correlation IDs while redacting sensitive payloads.
- Require explicit user approval for consequential external actions.