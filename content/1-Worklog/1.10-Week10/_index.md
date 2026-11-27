---
title: "Week 10 Worklog"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---



### Week 10 Objectives:

* Refine SecureLearn's AI anomaly-detection pipeline and its fit within the serverless architecture.
* Investigate and fix implementation and integration bugs found while developing the pipeline.
* Verify that telemetry processing, inference, and administrator alerts work together reliably.

### Period

**16/11/2026 – 22/11/2026** 

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | Reviewed the anomaly-detection workflow and telemetry inputs, identifying areas to refine in feature processing and model inference. | 16/11/2026 | 16/11/2026 | SecureLearn telemetry and inference design notes |
| Tue | Refined the AI inference flow to align model scoring with user access windows and the available behavioral telemetry. | 17/11/2026 | 17/11/2026 | Isolation Forest model and SecureLearn inference notes |
| Wed | Reviewed the serverless architecture and adjusted service interactions to support the updated AI pipeline. | 18/11/2026 | 18/11/2026 | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) and SecureLearn architecture notes |
| Thu | Investigated and fixed implementation and integration bugs in the inference and event-processing workflow. | 19/11/2026 | 19/11/2026 | SecureLearn issue and debugging notes |
| Fri | Re-tested the updated event-to-inference flow and administrator notifications, then recorded remaining follow-up items. | 20/11/2026 | 20/11/2026 | AWS Lambda, DynamoDB Streams, and Amazon SNS documentation |

### Week 10 Achievements:

* Refined the AI anomaly-detection workflow and aligned it with SecureLearn's serverless architecture.
* Fixed implementation and integration bugs affecting event processing and inference.
* Re-tested the detection and notification flow and documented follow-up work.
