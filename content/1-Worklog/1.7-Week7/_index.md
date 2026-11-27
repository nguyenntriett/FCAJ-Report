---
title: "Week 7 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Transition SecureLearn workloads from server-based processing to event-driven, serverless microservices.
* Build Python AWS Lambda functions triggered by S3 events, DynamoDB Streams, and Amazon EventBridge schedules.
* Expose REST endpoints through API Gateway and use SQS and SNS to decouple asynchronous services.

### Period

**26/10/2026 – 01/11/2026** 

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | Developed Python-based Lambda functions triggered by S3 events. | 26/10/2026 | 26/10/2026 | [Using AWS Lambda with Amazon S3](https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html) |
| Tue | Connected Lambda functions to DynamoDB Streams and configured scheduled invocations with Amazon EventBridge. | 27/10/2026 | 27/10/2026 | [Using AWS Lambda with DynamoDB](https://docs.aws.amazon.com/lambda/latest/dg/with-ddb.html) and [EventBridge Scheduler](https://docs.aws.amazon.com/lambda/latest/dg/with-eventbridge-scheduler.html) |
| Wed | Exposed RESTful endpoints through Amazon API Gateway and configured request validation and Lambda authorizers. | 28/10/2026 | 28/10/2026 | [API request validation](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-method-request-validation.html) and [Lambda authorizers](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-use-lambda-authorizer.html) |
| Thu | Configured Amazon SQS queues and SNS topics to decouple asynchronous microservices. | 29/10/2026 | 29/10/2026 | [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) and [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) |
| Fri | Integrated the event triggers, API endpoints, queues, and topics into a serverless API pipeline; reviewed its pay-per-use operation and reduced server-maintenance needs. | 30/10/2026 | 30/10/2026 | AWS Lambda, API Gateway, SQS, and SNS documentation |

### Week 7 Achievements:

* Built Python Lambda functions that respond to S3 events, DynamoDB Streams, and EventBridge schedules.
* Exposed REST endpoints through API Gateway with request validation and Lambda authorizers.
* Built a fault-tolerant, pay-per-use serverless API pipeline using SQS and SNS to decouple asynchronous services, without managing application servers.
