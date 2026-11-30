---
title: "3.3. Reading AWS estimates and observed costs"
weight: 3
---

PhishGuard's monthly estimate starts with **300 reports over 30 days**, including 90 images and 60 inbound emails. The model translates that volume into Lambda invocations, Step Functions transitions, storage, and Bedrock usage. It also covers workshop configuration costs such as WAF and a hosted zone. The estimated total is **USD 9.37** before tax and domain renewal.

### Why the two estimates differ

The AWS Pricing Calculator reconciliation totals **USD 9.21** after adding separately calculated items. Included usage accounts for part of the difference. For example, the budget charges for all 3,600 transitions, while the Calculator reports zero when sufficient included usage is available. Keeping quantities, unit prices, and assumptions visible lets readers adjust the estimate as the workload changes.

### Read observed costs in context

The Cost Explorer export for **November 1–23, 2026** rounds to **USD 0.00**. It groups charges by service and records no project-specific tag filter. Estimating the project's share of the bill requires reconciling charges by resource or cost allocation tag and checking how billing credits were applied. [Cost breakdown and CSV data](../../5-workshop/cost/)
