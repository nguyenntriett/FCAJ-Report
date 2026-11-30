---
title: "Week 11 Worklog"
date: 2026-11-28
weight: 2
chapter: false
pre: " <b> 1.11. </b> "
---



### Week 11 Objectives:

* Consolidate and validate SecureLearn's production-grade serverless DRM and video-protection architecture.
* Review the AWS service design, DynamoDB log-aggregation pattern, and behavioral telemetry features.
* Finalize a cost-optimized system blueprint and technical proposal.

### Period

**23/11/2026 – 29/11/2026** 
### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | Consolidated the end-to-end SecureLearn AWS architecture across Route 53, WAF, Certificate Manager, CloudFront, S3, Cognito, API Gateway, Application Load Balancer, ECS Fargate, ECR, RDS, DynamoDB, Elemental MediaConvert, Lambda, EventBridge, SNS, KMS, Secrets Manager, Systems Manager Parameter Store, CloudTrail, and CloudWatch. | 23/11/2026 | 23/11/2026 | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html), [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html), and [AWS Elemental MediaConvert](https://docs.aws.amazon.com/mediaconvert/latest/ug/what-is.html) |
| Tue | Reviewed the AWS data flows: CloudFront delivers the React site from S3, ECS Fargate runs behind an Application Load Balancer, and Elemental MediaConvert prepares uploaded videos as HLS assets in S3 for protected delivery. | 24/11/2026 | 24/11/2026 | SecureLearn architecture notes, [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html), and [AWS Elemental MediaConvert](https://docs.aws.amazon.com/mediaconvert/latest/ug/what-is.html) |
| Wed | Validated the DynamoDB composite-key pattern (`pk = USER#<user_id>`, `sk = <window_timestamp>`) against high-frequency log aggregation and RCU/WCU consumption needs. | 25/11/2026 | 25/11/2026 | [DynamoDB core components](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) and [DynamoDB capacity modes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/capacity-mode.html) |
| Thu | Reviewed the nine behavioral telemetry features—`total_requests`, `avg_download_interval`, `sequential_ratio`, `manifest_to_chunk_ratio`, `unique_chunk_count`, `error_rate`, `unique_ip_count`, `unique_device_count`, and `unique_video_count`—for detecting automated scraping and credential sharing. | 26/11/2026 | 26/11/2026 | SecureLearn telemetry and threat-detection design notes |
| Fri | Finalized the cost-optimized system blueprint and technical proposal, incorporating the architecture, data model, telemetry design, and Well-Architected review. | 27/11/2026 | 27/11/2026 | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) and SecureLearn technical proposal |

### Week 11 Achievements:

* Consolidated the end-to-end architecture using AWS services, including CloudFront, S3, ECS Fargate, RDS, DynamoDB, and Elemental MediaConvert.
* Validated the DynamoDB composite-key pattern for high-frequency user-log aggregation and reviewed its RCU/WCU implications.
* Documented nine behavioral telemetry features for detecting automated scraping and credential sharing.
* Finalized the cost-optimized system blueprint and technical proposal.
