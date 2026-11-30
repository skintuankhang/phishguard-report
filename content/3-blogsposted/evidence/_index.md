---
title: "3.1. Preserving phishing evidence for review"
weight: 1
---

A report can start with a screenshot submitted through the portal or with a forwarded message received by Amazon SES. To review the assessment later, SecOps needs the exact original analyzed by the workflow. In PhishGuard, the incident ID is associated with the object key, version ID when available, and SHA-256 digest. Ingest stores the evidence before starting the execution, linking the incident in the portal to the version used for processing.

### Separate raw evidence from the analysis copy

The evidence bucket uses versioning, SSE-KMS, and seven-day S3 Object Lock Governance. The analysis copy is stored separately after OCR and PII redaction. Analysts use the processed copy for routine review. An administrator can request a 60-second URL for the original during an investigation. The audit records URL issuance and the requesting identity.

### What to verify

H01 submits the same request again and checks the incident ID. H02 uses two reporters to check owner-based access. Inspect both the S3 version and the incident record when reviewing results. Evaluate Governance retention alongside bypass permissions. Include low-quality screenshots when sampling redacted outputs because recognition errors can cause redaction to miss details. [Architecture](../../5-workshop/overview/) · [H01–H15 acceptance checks](../../5-workshop/verify/acceptance/)
