# careeros-application-service

Application state machine, approvals and audit references.

Repository: https://github.com/FievezRomain/careeros-application-service

## V1 draft registry and lifecycle

The Application service creates, lists and reads owned drafts through its versioned
API. The pipeline lists owned applications newest first with a continuation
cursor and an optional filter for the exact opportunity version. Draft creation verifies the immutable opportunity version with the Job
API and records its opportunity group. Another active application in the same
group requires explicit confirmation. The key and draft are stored together
in the service-owned PostgreSQL database.

The domain defines guarded transitions and terminal states. The creation
endpoint accepts only a draft request. The manual history API records status changes and corrections.

See the [Application API contract](../../contracts/openapi/application/v1/openapi.yaml)
and the [service configuration](https://github.com/FievezRomain/careeros-application-service/blob/main/docs/overview.md).

## V1 explicit package approval

The owner explicitly consents to the exact pinned offer and Resume PDF.
Application delegates the caller's credentials to the versioned Resume
review API and checks the PDF digest, approval and current eligibility.
The immutable receipt binds the actor, approval time, package,
profile snapshot and Resume approval time. A different PDF requires a
new receipt. Approval can advance a draft to ready for approval.
Submission requires an action-time check and confirmation.

## Manual status tracking

`POST /v1/applications/{applicationId}/transitions` requires
`applications:write` and an `Idempotency-Key`. A manual move follows the
lifecycle and requires `confirmSubmitted: true` to declare submission.
The audit event identifies the previous and resulting status, actor,
correlation ID, time and optional note. The event and status update are
committed together, and a repeated key returns the same event.

A correction references the latest manual event for the current status.
It can undo that event or select a valid move from its starting status.
Reopening a terminal phase requires `kind: reopen`, creates a new draft
phase and preserves the earlier entries. If another application in the
same opportunity group is active, confirm the separate application.

Read the entry at its `Location` or page through
`GET /v1/applications/{applicationId}/history` with `applications:read`.
History lists manual records in order. Approval receipts remain available
at their own locations. Migration 0003 adds the history table to the owned
database. Rollback to `--to-approvals` removes manual history while
preserving applications and approval receipts.

## Application data export

An account export can enumerate the owned application list, status history and
retained package approvals through the Application API.
`GET /v1/applications/{applicationId}/approvals` requires `applications:read`.
Pages use `pageSize` and the returned `page.nextCursor`, which is scoped to that
application and owner. The response uses `Cache-Control: no-store`.
[BR-APP-012 and BR-ACC-003](../business-rules/catalog.md)

## Shared rules

- Version all public contracts.
- Validate authorization and ownership at the boundary.
- Use fictitious examples only.
- Propagate correlation IDs while redacting sensitive payloads.
- Require explicit user approval for consequential external actions.