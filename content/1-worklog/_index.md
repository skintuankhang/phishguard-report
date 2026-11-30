---
title: "1. Internship Worklog"
weight: 1
---

This log summarizes PhishGuard AI milestones supported by project documentation or verification results. Milestones are grouped by work performed, with dates included where the project records identify a run.

| Milestone | Work | Evidence |
| --- | --- | --- |
| **1. Define the pilot** | Specify how an employee reports a suspicious message, how an analyst reviews the redacted copy, and how an administrator decides whether to approve a proposed action. Set the demo to `DRY_RUN` and define its acceptance criteria. | [Proposal](../2-proposal/) |
| **2. Design intake and evidence retention** | Connect the portal and SES to Ingest. Associate the incident ID with a raw evidence version in S3, and store the analysis copy separately to control access. | [Architecture](../5-workshop/overview/) and [backend deployment](../5-workshop/deploy/backend/) |
| **3. Deploy the portal, analysis, and approval** | Connect Cognito, CloudFront, and the HTTP API. Add OCR, QR extraction, rule-based scoring, and playbook retrieval. Add the administrative approval path and a fallback for synthesis errors. | [Portal deployment](../5-workshop/deploy/portal/) and [Bedrock](../5-workshop/integrations/knowledge-base/) |
| **4. Verify lab behavior** | Check duplicate submissions, isolation between reporters, manual review, and rejection of late decisions. The **November 20, 2026** inventory recorded `UPDATE_COMPLETE`, `DRY_RUN` mode, and a 48-hour approval timeout. | [Resource inventory](../5-workshop/verify/account/) and [H01–H15 acceptance checks](../5-workshop/verify/acceptance/) |
| **5. Record follow-up results and prepare the handoff** | The **November 23–24, 2026** documentation records Web ACL checks, a playbook sync, and image test cases. The workshop includes rebuild, cost reconciliation, and cleanup instructions. | [Image checks](../5-workshop/verify/images/), [costs](../5-workshop/cost/), and [cleanup](../5-workshop/cleanup/) |

### Follow-up work

- Use an independently labeled dataset to measure false positives, missed detections, and referrals to manual review.
- Measure text and image processing times separately and compare them with the current SecOps workflow.
- Verify delivery of an alarm notification following a state change and reconcile costs for the project's resources.
