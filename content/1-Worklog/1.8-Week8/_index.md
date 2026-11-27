---
title: "Week 8 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Design a production-grade serverless architecture for SecureLearn, a digital rights management (DRM) and video protection platform.
* Define the end-to-end architecture using AWS services, including data flows and service responsibilities.
* Design DynamoDB log aggregation and behavioral telemetry for detecting automated scraping and credential sharing.

### Period

**02/11/2026 – 08/11/2026** 

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | Designed SecureLearn's end-to-end AWS architecture, mapping the responsibilities and data flows across Route 53, AWS WAF, Certificate Manager, CloudFront, S3, Cognito, API Gateway, Application Load Balancer, ECS Fargate, ECR, RDS, DynamoDB, Elemental MediaConvert, Lambda, EventBridge, SNS, KMS, Secrets Manager, Systems Manager Parameter Store, CloudTrail, and CloudWatch. | 02/11/2026 | 02/11/2026 | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html), [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html), and [AWS Elemental MediaConvert](https://docs.aws.amazon.com/mediaconvert/latest/ug/what-is.html) |
| Tue | Refined the video protection and DRM design, documenting how the React site is hosted in S3 and delivered through CloudFront, application services run on ECS Fargate behind an Application Load Balancer, and uploaded videos are converted to HLS with Elemental MediaConvert and stored in S3 for protected delivery. | 03/11/2026 | 03/11/2026 | [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html), [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html), and [AWS Elemental MediaConvert](https://docs.aws.amazon.com/mediaconvert/latest/ug/what-is.html) |
| Wed | Designed DynamoDB composite keys (`pk = USER#<user_id>`, `sk = <window_timestamp>`) for high-frequency log aggregation and reviewed how the access pattern affects RCU/WCU consumption. | 04/11/2026 | 04/11/2026 | [DynamoDB core components](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) and [DynamoDB capacity modes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/capacity-mode.html) |
| Thu | Defined nine behavioral telemetry features—`total_requests`, `avg_download_interval`, `sequential_ratio`, `manifest_to_chunk_ratio`, `unique_chunk_count`, `error_rate`, `unique_ip_count`, `unique_device_count`, and `unique_video_count`—to detect automated scraping and credential sharing. | 05/11/2026 | 05/11/2026 | SecureLearn telemetry and threat-detection design notes |
| Fri | Consolidated the architecture decisions into a cost-optimized system blueprint and technical proposal, using the AWS Well-Architected Framework as a review guide. | 06/11/2026 | 06/11/2026 | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) and SecureLearn technical proposal |

### Week 8 Achievements:

* Designed the end-to-end SecureLearn architecture using AWS services, including CloudFront, S3, ECS Fargate, RDS, DynamoDB, and Elemental MediaConvert.
* Defined a DynamoDB composite-key pattern for user log aggregation and considered its RCU/WCU implications.
* Specified nine behavioral telemetry features for detecting automated scraping and credential sharing.
* Finalized a cost-optimized architecture blueprint and technical proposal guided by the AWS Well-Architected Framework.
