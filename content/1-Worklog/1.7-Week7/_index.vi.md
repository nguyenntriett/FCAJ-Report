---
title: "Nhật ký công việc - Tuần 7"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---



### Mục tiêu tuần 7:

* Chuyển các khối lượng công việc của SecureLearn từ xử lý dựa trên máy chủ sang microservice phi máy chủ hướng sự kiện.
* Xây dựng hàm AWS Lambda bằng Python, được kích hoạt bởi sự kiện S3, DynamoDB Streams và lịch Amazon EventBridge.
* Cung cấp REST endpoint qua API Gateway và sử dụng SQS, SNS để tách rời các dịch vụ bất đồng bộ.

### Thời gian

**26/10/2026 – 01/11/2026** · Nhóm **Rito3077** · Dự án **SecureLearn**

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Thứ Hai | Phát triển các hàm Lambda bằng Python được kích hoạt bởi sự kiện S3. | 26/10/2026 | 26/10/2026 | [Sử dụng AWS Lambda với Amazon S3](https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html) |
| Thứ Ba | Kết nối hàm Lambda với DynamoDB Streams và cấu hình lịch gọi định kỳ bằng Amazon EventBridge. | 27/10/2026 | 27/10/2026 | [Sử dụng AWS Lambda với DynamoDB](https://docs.aws.amazon.com/lambda/latest/dg/with-ddb.html) và [EventBridge Scheduler](https://docs.aws.amazon.com/lambda/latest/dg/with-eventbridge-scheduler.html) |
| Thứ Tư | Cung cấp REST API qua Amazon API Gateway, cấu hình xác thực yêu cầu và Lambda authorizer. | 28/10/2026 | 28/10/2026 | [Xác thực yêu cầu API](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-method-request-validation.html) và [Lambda authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-use-lambda-authorizer.html) |
| Thứ Năm | Cấu hình hàng đợi Amazon SQS và chủ đề SNS để tách rời các microservice bất đồng bộ. | 29/10/2026 | 29/10/2026 | [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) và [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) |
| Thứ Sáu | Tích hợp trigger sự kiện, API endpoint, hàng đợi và chủ đề thành quy trình API phi máy chủ; xem xét mô hình tính phí theo mức sử dụng và giảm nhu cầu bảo trì máy chủ. | 30/10/2026 | 30/10/2026 | Tài liệu AWS Lambda, API Gateway, SQS và SNS |

### Kết quả đạt được tuần 7:

* Xây dựng hàm Lambda Python phản hồi sự kiện S3, DynamoDB Streams và lịch EventBridge.
* Cung cấp REST endpoint qua API Gateway với xác thực yêu cầu và Lambda authorizer.
* Xây dựng quy trình API phi máy chủ có khả năng chống lỗi, tính phí theo mức sử dụng, dùng SQS và SNS để tách rời dịch vụ bất đồng bộ mà không cần quản lý máy chủ ứng dụng.


