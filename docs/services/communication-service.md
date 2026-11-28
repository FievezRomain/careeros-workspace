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

## Shared rules

- Version all public contracts.
- Validate authorization and ownership at the boundary.
- Use fictitious examples only.
- Propagate correlation IDs while redacting sensitive payloads.
- Require explicit user approval for consequential external actions.