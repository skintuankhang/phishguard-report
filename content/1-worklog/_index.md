---
title: "1. Internship Worklog"
weight: 1
---

The FCAJ program runs from **September 14 to December 14, 2026**.

I spent most of the early part of the internship reading AWS documentation. I then looked back at how I had built AEKA, an earlier personal project, and joined the team developing PhishGuard AI. The week labels organize this retrospective. Specific dates come from project records and Git history.

### Weeks 1–4 · Reading AWS documentation

| Week | Topic and notes | Reference |
| --- | --- | --- |
| 1 | **Identity and access.** Read about IAM users, roles, and policies. When a service needs to read or write data, identify the exact actions and resources its role needs. | [AWS IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) |
| 2 | **Storage with Amazon S3.** Read about buckets, objects, and versioning. A version ID points to the exact evidence processed even if a later version is added. | [S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html) |
| 3 | **Event-driven processing and orchestration.** Read how Step Functions moves between tasks. In PhishGuard, the workflow can wait for an administrator's decision after the Lambda invocation returns. | [AWS Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html) · [PhishGuard approval flow](../5-workshop/overview/) |
| 4 | **Monitoring and cost estimation.** Use logs to investigate errors, metrics to track changes, and alarms to flag thresholds. A cost estimate starts with assumptions about report volume and the resources used per report. | [Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) · [AWS Pricing Calculator](https://calculator.aws/) |

### Weeks 5–8 · Looking back at AEKA

AEKA is a competition scoreboard application written in Python and PyQt6. The archived source code and match logs from July and August 2026 support this section.

| Week | Area reviewed | AEKA evidence |
| --- | --- | --- |
| 5 | **Match state.** AEKA stores each competitor's state and the state of the match. The match model also handles resetting scores between rounds. | `core/state.py` |
| 6 | **Scoring.** The scoring engine processes button presses, checks input consensus, and applies scoring rules. Its separate module makes those rules easy to locate in the source. | `core/engine.py` |
| 7 | **Controls and display.** Operators use the control panel for the clock, rounds, and results. A separate scoreboard window can be placed on a second display for spectators. | `ui/control_panel.py` · `ui/scoreboard.py` |
| 8 | **Key mappings and match logs.** JSON stores the key configuration. The archive includes dated MatchLog files for reviewing match actions and results. | `ui/keymap_window.py` · `keymap.json` · `logs/MatchLog_*.txt` |

### Weeks 9–12 · Building PhishGuard AI with the team

| Week | Activity and recorded outcome | Reference |
| --- | --- | --- |
| 9 | **Scope and architecture.** The team built a workflow to accept reports through the portal or email, retain an evidence version, and send proposals for administrative approval in simulation mode. | [Proposal](../2-proposal/) · [Workshop architecture](../5-workshop/overview/) |
| 10 | **Workflow verification.** On November 18, H11 went to analyst review. The November 20 inventory recorded `UPDATE_COMPLETE`, `DRY_RUN` mode, and a 48-hour approval timeout. | [H01–H15 acceptance checks](../5-workshop/verify/acceptance/) · [Inventory](../5-workshop/verify/account/) |
| 11 | **Follow-up verification.** The November 23–24 notes recorded Web ACL results, a playbook sync, and four image test cases. The workshop keeps those results available for comparison when reproducing the lab. | [Resources and monitoring](../5-workshop/verify/account/) · [Image checks](../5-workshop/verify/images/) |
| 12 | **Preparing my report.** On November 30, 2026, I pushed the report source to GitHub. The first version included the workshop, three technical articles, and the event pages with photos. | Commit `40be7f5` |
