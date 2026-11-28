# careeros-ats-service

Artifact extraction, structure, readability and relevance validation.

Repository: https://github.com/FievezRomain/careeros-ats-service

## V1 final artifact extraction

ATS reads an owned PDF or DOCX identified by its immutable Resume version
through the Resume service API. The result identifies the exact artifact by
its SHA-256 digest and reports either the extracted text or a reason for an
inconclusive result. The response is transient.

The V1-031 structural report evaluates readable text characters, recognizable
section headings and visible years in experience sections. It ties the findings
and published CareerOS technical score to the exact export and rubric version.
Offer-specific relevance is planned for V1-032.

See the [service contract and configuration](https://github.com/FievezRomain/careeros-ats-service/blob/main/docs/overview.md).

## Shared rules

- Version all public contracts.
- Validate authorization and ownership at the boundary.
- Use fictitious examples only.
- Propagate correlation IDs while redacting sensitive payloads.
- Require explicit user approval for consequential external actions.
