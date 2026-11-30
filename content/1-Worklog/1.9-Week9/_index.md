---
title: "Week 9 Worklog"
date: 2026-11-28
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---



### Week 9 Objectives:

* Build, deploy, and debug SecureLearn's serverless machine-learning inference pipeline.
* Train an unsupervised Isolation Forest model and process user access windows in real time.
* Notify administrators when the pipeline detects high-confidence anomalies.

### Period

**09/11/2026 – 15/11/2026** 
### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | Trained an unsupervised Isolation Forest anomaly-detection model and packaged its artifacts as `model.tar.gz` in Amazon S3. | 09/11/2026 | 09/11/2026 | [IsolationForest](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.IsolationForest.html) and [Amazon S3 objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) |
| Tue | Implemented a Lambda inference consumer triggered by DynamoDB Streams, using an `INSERT` event filter to score user access windows in real time. | 10/11/2026 | 10/11/2026 | [Using AWS Lambda with DynamoDB](https://docs.aws.amazon.com/lambda/latest/dg/with-ddb.html) and [filtering DynamoDB event sources](https://docs.aws.amazon.com/lambda/latest/dg/with-ddb-filtering.html) |
| Wed | Resolved data-handling issues, including boto3 float-to-`Decimal` serialization errors and chronological sorting of distributed edge logs. | 11/11/2026 | 11/11/2026 | [Boto3 DynamoDB types](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ProgrammingWithPython.html) and SecureLearn debugging notes |
| Thu | Configured Amazon SNS alerts to notify administrators when the inference pipeline detects a high-confidence anomaly. | 12/11/2026 | 12/11/2026 | [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) |
| Fri | Deployed and verified the integrated inference pipeline, from DynamoDB Streams events through anomaly scoring to administrator alerts. | 13/11/2026 | 13/11/2026 | AWS Lambda, DynamoDB Streams, and Amazon SNS documentation |

### Week 9 Achievements:

* Trained and packaged an Isolation Forest model in S3 for serverless inference.
* Deployed a Lambda consumer that scores user access windows from DynamoDB Streams in real time.
* Fixed serialization and timestamp-ordering issues, and added SNS notifications for high-confidence detections.
* Successfully deployed real-time AI-driven detection of piracy and scraping on serverless infrastructure.
