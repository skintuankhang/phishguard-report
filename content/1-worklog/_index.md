---
title: "1. Internship Worklog"
weight: 1
---

My FCAJ internship runs from **September 14 to December 14, 2026**. I spent most of the early part reading AWS documentation. This report also looks back at AEKA, a Taekwondo scoreboard I built before the internship, and records my time working on PhishGuard AI with the team.

I organized the entries by week from memory and the records I still have. Specific dates come from test documentation or Git history where available.

### Weeks 1–4 · Reading AWS documentation

These four topics summarize the AWS documentation relevant to PhishGuard.

- **Week 1.** The first topic was AWS accounts and access. I needed to distinguish between users, roles, and policies. When reviewing a deployment, I can trace a component back to its role and see which permissions it uses. [IAM documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- **Week 2.** I read about storing files in S3, including buckets, objects, and versioning. I was interested in how the system can refer to the exact version it used even after a file has been updated. This came up again when I looked at the evidence storage in PhishGuard. [S3 Versioning documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)
- **Week 3.** I read about Step Functions to understand how a workflow is broken into steps and how to see which step is running. This helped me follow the PhishGuard diagram when a report passes through several functions before a result is recorded. [Step Functions documentation](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html)
- **Week 4.** I read about CloudWatch logs, metrics, and alarms. Logs help investigate an error and alarms indicate when it needs attention. I also looked at AWS Pricing Calculator because even a small lab can have fixed charges alongside usage-based costs. [CloudWatch documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) · [AWS Pricing Calculator](https://calculator.aws/)

### Weeks 5–8 · Revisiting AEKA

AEKA is a Taekwondo scoreboard application. The operator uses it to manage the match clock, rounds, scores, and penalties. A separate window shows the scoreboard to spectators. I developed the whole application myself, mainly in Python with PyQt6 for the interface. Customers in northern and southern Vietnam have purchased it.

- **Week 5.** I revisited how AEKA keeps track of a match. When starting a new round, the app has to handle the previous result before resetting the round score. Competitor information and match data are stored in the state module, away from the controls on screen. (`core/state.py`)
- **Week 6.** I revisited how the app receives scoring inputs. A button press goes through the scoring engine, which checks whether the inputs agree before awarding points. I kept that logic in a separate module so I can look it up directly when checking why the score changed. (`core/engine.py`)
- **Week 7.** I reviewed the two windows. The control panel is where the operator runs the clock, changes rounds, and handles results. The separate scoreboard shows the information spectators need and can be placed on a second display. (`ui/control_panel.py`, `ui/scoreboard.py`)
- **Week 8.** I went back over key mappings and match logs. Key mappings are saved as JSON, so they can be changed without editing the scoring code. The archive contains dated logs from July and August 2026 that can be used to trace actions in a match. (`keymap.json`, `logs/MatchLog_*.txt`)

### Weeks 9–12 · The PhishGuard AI team project

- **Week 9.** The team built a portal for reports of suspected phishing submitted over the web or by email. While reviewing the proposal, I followed an incident ID from the original report to the evidence in S3 and the recorded outcome. It was easier to understand the diagram by following a single report first. [Project proposal](../2-proposal/) · [Architecture and data flow](../5-workshop/overview/)
- **Week 10.** I looked more closely at how the workflow waits for approval. The system can send a notification to an administrator while the workflow is still waiting for a decision. In H14, the incident expired and the API returned HTTP 409 when a decision arrived late. The November 20 inventory shows a 48-hour approval timeout for the demo stack. [Approval test](../5-workshop/verify/acceptance/) · [November 20 inventory](../5-workshop/verify/account/)
- **Week 11.** I reviewed the team's November 23–24 verification notes. They record Web ACL results, a playbook sync, and four image cases. For example, a blank image should trigger a request for more information, while an image with a QR code can provide another piece of evidence. [Resources and monitoring](../5-workshop/verify/account/) · [Image and QR checks](../5-workshop/verify/images/)
- **Week 12.** I pushed the report source to GitHub on November 30. The public link initially returned 404 even though the files were in the repository. I changed the Pages source to GitHub Actions, reran the workflow, and opened the public page to check it. This helped me understand what happens after the files have been pushed. [Deployment run](https://github.com/skintuankhang/phishguard-report/actions/runs/46421737758)
