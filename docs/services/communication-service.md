# careeros-communication-service

Message drafts and approval-gated delivery.

Repository: https://github.com/FievezRomain/careeros-communication-service

## V1 message drafts

The Communication service creates and previews owned text message drafts.
A version preserves its channel, intended recipient references and text.
Revising a draft appends a new version and preserves earlier previews.
The version digest covers the full message that the person reviews.

Creation and preview leave the message in draft. Approval and delivery
are covered by V1-038. See the
[Communication Draft API](../../contracts/openapi/communication/v1/openapi.yaml).

## Shared rules

- Version all public contracts.
- Validate authorization and ownership at the boundary.
- Use fictitious examples only.
- Propagate correlation IDs while redacting sensitive payloads.
- Require explicit user approval for consequential external actions.