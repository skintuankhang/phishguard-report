---
title: "3.2. Waiting for human approval with AWS Step Functions"
weight: 2
---

PhishGuard uses rules to score a report and propose an action. Bedrock helps explain the result using playbooks. A valid proposal sends the workflow into administrative approval. A high score without an applicable action sends the incident to `NEEDS_REVIEW` for SecOps to handle.

### From proposal to decision

The `PrepareAndWaitApproval` task uses a Step Functions callback. The preparation function stores `PENDING_APPROVAL`, sends an SNS notification, and finishes its invocation. Step Functions holds the wait state. When an administrator responds in the portal, the API checks the role and incident state before delivering the decision to the workflow. The demo records the outcome and audit in `DRY_RUN` mode.

### Read the result from both sides

Check the workflow status alongside the incident status. A successful execution can correspond to a `NO_ACTION` outcome. In H14, the incident reaches `ESCALATED_TIMEOUT` and the API returns HTTP 409 for a late decision. Together these verify that expiration is reflected in the incident and enforced for the API caller. [Architecture](../../5-workshop/overview/) · [H01–H15 acceptance checks](../../5-workshop/verify/acceptance/)
