---
title: "6. Self-evaluation"
weight: 6
---

### Outcomes against objectives

| Objective | Lab outcome | Further verification |
| --- | --- | --- |
| Receive reports and trace evidence | The portal and SES feed a common Ingest path. The incident ID ties together the evidence version, workflow execution, and incident record. H01–H03 document duplicate submissions, reporter isolation, and invalid key handling. | Exercise additional mid-flight failure scenarios and measure recovery time. |
| Explain results using concrete evidence | The incident view shows matched rules, extracted content, and playbook references when available. H09 checks a low-information image, and H11 illustrates referral to an analyst. | Evaluate an independent labeled dataset and track low-quality OCR and email submissions separately. |
| Control decisions and operations | The demo simulates actions after administrative approval. H14 records expiration and an HTTP 409 response. The workshop documents alarms, cost estimation, and cleanup. | Verify delivery after an alarm state change and measure costs within the project's billing scope. |

### Lessons learned

An incident ID provides a practical way to check the workflow across components. Step Functions shows whether the execution completed, while the incident record and audit show the business outcome. Claims about access control, evidence retention, and approval each need a check in the component that records the outcome. [Demo walkthrough](../5-workshop/verify/demo/)

The nine development examples helped tune the rules, and the set includes an example used for policy adjustment. The next evaluation needs an independent test set and a comparison of false positives, missed detections, triage time, and referrals to manual review against the current process. [Test coverage and limits](../5-workshop/verify/acceptance/)
