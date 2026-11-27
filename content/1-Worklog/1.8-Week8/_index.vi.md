---
title: "Nhật ký công việc - Tuần 8"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---



### Mục tiêu tuần 8:

* Thiết kế kiến trúc phi máy chủ sẵn sàng cho môi trường production cho SecureLearn, nền tảng quản lý bản quyền số (DRM) và bảo vệ video.
* Xác định kiến trúc đầu cuối bằng các dịch vụ AWS, bao gồm luồng dữ liệu và trách nhiệm của từng dịch vụ.
* Thiết kế việc tổng hợp log bằng DynamoDB và telemetry hành vi để phát hiện scraping tự động, chia sẻ thông tin đăng nhập.

### Thời gian

**02/11/2026 – 08/11/2026** 

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Thứ Hai | Thiết kế kiến trúc AWS đầu cuối cho SecureLearn, xác định trách nhiệm và luồng dữ liệu giữa Route 53, AWS WAF, Certificate Manager, CloudFront, S3, Cognito, API Gateway, Application Load Balancer, ECS Fargate, ECR, RDS, DynamoDB, Elemental MediaConvert, Lambda, EventBridge, SNS, KMS, Secrets Manager, Systems Manager Parameter Store, CloudTrail và CloudWatch. | 02/11/2026 | 02/11/2026 | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html), [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) và [AWS Elemental MediaConvert](https://docs.aws.amazon.com/mediaconvert/latest/ug/what-is.html) |
| Thứ Ba | Hoàn thiện thiết kế bảo vệ video và DRM, ghi lại cách website React được lưu trên S3 và phân phối qua CloudFront, dịch vụ ứng dụng chạy trên ECS Fargate phía sau Application Load Balancer, video tải lên được chuyển đổi sang HLS bằng Elemental MediaConvert rồi lưu trên S3 để phân phối an toàn. | 03/11/2026 | 03/11/2026 | [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html), [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) và [AWS Elemental MediaConvert](https://docs.aws.amazon.com/mediaconvert/latest/ug/what-is.html) |
| Thứ Tư | Thiết kế khóa tổng hợp DynamoDB (`pk = USER#<user_id>`, `sk = <window_timestamp>`) để tổng hợp log tần suất cao và xem xét ảnh hưởng của mẫu truy cập đến mức tiêu thụ RCU/WCU. | 04/11/2026 | 04/11/2026 | [Thành phần cốt lõi DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) và [chế độ dung lượng DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/capacity-mode.html) |
| Thứ Năm | Xác định chín đặc trưng telemetry hành vi—`total_requests`, `avg_download_interval`, `sequential_ratio`, `manifest_to_chunk_ratio`, `unique_chunk_count`, `error_rate`, `unique_ip_count`, `unique_device_count` và `unique_video_count`—để phát hiện scraping tự động và chia sẻ thông tin đăng nhập. | 05/11/2026 | 05/11/2026 | Ghi chú thiết kế telemetry và phát hiện mối đe dọa của SecureLearn |
| Thứ Sáu | Tổng hợp các quyết định kiến trúc thành bản thiết kế hệ thống tối ưu chi phí và đề xuất kỹ thuật, sử dụng AWS Well-Architected Framework làm hướng dẫn rà soát. | 06/11/2026 | 06/11/2026 | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) và đề xuất kỹ thuật SecureLearn |

### Kết quả đạt được tuần 8:

* Thiết kế kiến trúc SecureLearn đầu cuối bằng các dịch vụ AWS, gồm CloudFront, S3, ECS Fargate, RDS, DynamoDB và Elemental MediaConvert.
* Xác định mẫu khóa tổng hợp DynamoDB để tổng hợp log người dùng và xem xét ảnh hưởng đến RCU/WCU.
* Đặc tả chín đặc trưng telemetry hành vi để phát hiện scraping tự động và chia sẻ thông tin đăng nhập.
* Hoàn thiện bản thiết kế kiến trúc tối ưu chi phí và đề xuất kỹ thuật theo AWS Well-Architected Framework.


