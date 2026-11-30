---
title: "Week 6 Worklog"
date: 2026-11-28
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---


### Week 6 Objectives:

* Apply S3 access, lifecycle, and encryption controls to object storage.
* Compare highly available relational storage with DynamoDB's key-value and document data model.
* Benchmark common database operations and identify trade-offs in cost, capacity, and query patterns.

### Period

**19/10/2026 – 25/10/2026** 
### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | Created S3 buckets with versioning and Block Public Access, reviewed bucket policies, and tested generating pre-signed URLs. | 19/10/2026 | 19/10/2026 | [S3 pre-signed URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) and [Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) |
| Tue | Configured S3 Lifecycle rules to transition objects from Standard to Standard-IA and Glacier storage classes, and enabled SSE-S3 and SSE-KMS encryption. | 20/10/2026 | 20/10/2026 | [S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) and [server-side encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingEncryption.html) |
| Wed | Provisioned a Multi-AZ PostgreSQL RDS instance in private subnets, enabled automated backups, and tested promoting a read replica. | 21/10/2026 | 21/10/2026 | [Multi-AZ deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html), [automated backups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html), and [read replica promotion](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.Promote.html) |
| Thu | Designed DynamoDB tables with partition and sort keys, compared on-demand and provisioned capacity (RCU/WCU), and reviewed Global Secondary Indexes. | 22/10/2026 | 22/10/2026 | [DynamoDB core components](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html), [capacity modes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/capacity-mode.html), and [GSIs](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html) |
| Fri | Wrote a Python boto3 script to benchmark CRUD operations against RDS and DynamoDB, then summarized criteria for choosing a storage or database service. | 23/10/2026 | 23/10/2026 | [Boto3 RDS](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/rds.html) and [Boto3 DynamoDB](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/dynamodb.html) |

### Week 6 Achievements:

* Configured S3 access controls, lifecycle transitions, and server-side encryption for object storage.
* Compared Multi-AZ PostgreSQL RDS and DynamoDB in terms of availability, data modeling, capacity, and query needs.
* Used a boto3 benchmark to compare common CRUD operations and document database-selection considerations.
