# careeros-resume-service

Versioned PDF/DOCX generation from verified facts.

Repository: https://github.com/FievezRomain/careeros-resume-service

Storage failures handled by the HTTP adapter return a `503` problem with code
`persistence_unavailable` and the request's correlation ID. The persistence
warning includes the correlation ID and omits SQL statements, parameters and driver details.

## Shared rules

- Version all public contracts.
- Validate authorization and ownership at the boundary.
- Use fictitious examples only.
- Propagate correlation IDs while redacting sensitive payloads.
- Require explicit user approval for consequential external actions.

## V1 resume version registry

The service owns immutable resume version history in its PostgreSQL database.
Each version pins its profile snapshot, optional opportunity version and the
format, opaque object key, byte size and SHA-256 of the declared artifacts.

- `POST /v1/resumes/{resume_id}/versions` registers a version with
  `resume:versions:write` and a UUID `Idempotency-Key`. Repeating the same
  registration returns the original version, while conflicting reuse returns 409.
- `GET /v1/resumes/{resume_id}/versions` paginates owned history in version
  order. `GET /v1/resumes/{resume_id}/versions/{number}` reads an owned version.
  Both require `resume:versions:read`; missing and differently owned records
  return 404.
- The service applies and verifies the owned database migration before readiness.
  Artifact rendering, object storage access and external-use approval are
  separate capabilities.

## Resume account export

`GET /v1/resumes/export` lists owned versions across the authenticated account
and tenant. It requires `resume:versions:read` and returns private pages of
versions, provenance, approval receipts and integrity metadata. The relative
download paths use the existing authenticated PDF and DOCX endpoint. The
manifest excludes storage object keys and idempotency keys.

The default page size is 50, with a maximum of 100. Continue with
`afterResumeId` and `afterVersion` from `nextAfter`. Both values must be present
together. The generated OpenAPI at `/openapi.json` documents the response.
[BR-RES-011 and BR-ACC-003](../business-rules/catalog.md)

## V1 grounded resume drafts

`POST /v1/resume-drafts` builds structured draft entries from confirmed facts in
the authenticated person's selected profile snapshot. Every entry carries its
source fact ID, and an optional targeted draft pins an owned opportunity
version with full text. Job metadata is used to verify eligibility and provenance.

The request accepts source identifiers and an optional set of fact IDs.
Registration and rendering remain separate steps. The service reads the
versioned Profile and Jobs APIs using the caller's credential and preserves the
standard problem response for denied or unavailable sources.

## V1 PDF and DOCX exports

`POST /v1/resumes/{resume_id}/exports` renders and verifies text extraction for
both formats from the same grounded draft. Their checksums and object references
are registered together as an immutable version. A retry using the original
idempotency key completes an interrupted write or returns the same version.

The service stores bytes in its private S3-compatible bucket using conditional
object creation. `GET /v1/resumes/{resume_id}/versions/{number}/artifacts/{format}`
enforces ownership and integrity before returning bytes. The template uses a
single column and standard headings to preserve readable extraction order.

## V1 resume from a recommendation

`POST /v1/recommendation-resumes` validates owned Matching pins and selects
confirmed profile facts supported by source-stated requirements. It registers
the draft with fact and requirement provenance and details to confirm.
The version review and approval routes check live profile facts before
reporting eligibility for a package. Approval records the reviewed PDF
checksum and stays attached to the original immutable version after a change.
