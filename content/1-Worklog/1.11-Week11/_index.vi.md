---
title: "Nhật ký công việc - Tuần 11"
date: 2026-11-28
weight: 2
chapter: false
pre: " <b> 1.11. </b> "
---


### Mục tiêu tuần 11:

* Tổng hợp và xác thực kiến trúc DRM và bảo vệ video phi máy chủ, sẵn sàng cho production của SecureLearn.
* Rà soát thiết kế dịch vụ AWS, mẫu tổng hợp log DynamoDB và các đặc trưng telemetry hành vi.
* Hoàn thiện bản thiết kế hệ thống tối ưu chi phí và đề xuất kỹ thuật.

### Thời gian

**23/11/2026 – 29/11/2026** 

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Thứ Hai | Tổng hợp kiến trúc AWS đầu cuối của SecureLearn với Route 53, WAF, Certificate Manager, CloudFront, S3, Cognito, API Gateway, Application Load Balancer, ECS Fargate, ECR, RDS, DynamoDB, Elemental MediaConvert, Lambda, EventBridge, SNS, KMS, Secrets Manager, Systems Manager Parameter Store, CloudTrail và CloudWatch. | 23/11/2026 | 23/11/2026 | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html), [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) và [AWS Elemental MediaConvert](https://docs.aws.amazon.com/mediaconvert/latest/ug/what-is.html) |
| Thứ Ba | Rà soát luồng dữ liệu AWS: CloudFront phân phối website React từ S3, ECS Fargate chạy phía sau Application Load Balancer, còn Elemental MediaConvert xử lý video tải lên thành tài nguyên HLS trên S3 để phân phối an toàn. | 24/11/2026 | 24/11/2026 | Ghi chú kiến trúc SecureLearn, [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) và [AWS Elemental MediaConvert](https://docs.aws.amazon.com/mediaconvert/latest/ug/what-is.html) |
| Thứ Tư | Xác thực mẫu khóa tổng hợp DynamoDB (`pk = USER#<user_id>`, `sk = <window_timestamp>`) với nhu cầu tổng hợp log tần suất cao và mức tiêu thụ RCU/WCU. | 25/11/2026 | 25/11/2026 | [Thành phần cốt lõi DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) và [chế độ dung lượng DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/capacity-mode.html) |
| Thứ Năm | Rà soát chín đặc trưng telemetry hành vi—`total_requests`, `avg_download_interval`, `sequential_ratio`, `manifest_to_chunk_ratio`, `unique_chunk_count`, `error_rate`, `unique_ip_count`, `unique_device_count` và `unique_video_count`—để phát hiện scraping tự động và chia sẻ thông tin đăng nhập. | 26/11/2026 | 26/11/2026 | Ghi chú thiết kế telemetry và phát hiện mối đe dọa SecureLearn |
| Thứ Sáu | Hoàn thiện bản thiết kế hệ thống tối ưu chi phí và đề xuất kỹ thuật, tích hợp kiến trúc, mô hình dữ liệu, thiết kế telemetry và kết quả rà soát theo Well-Architected. | 27/11/2026 | 27/11/2026 | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) và đề xuất kỹ thuật SecureLearn |

### Kết quả đạt được tuần 11:

* Tổng hợp kiến trúc đầu cuối bằng các dịch vụ AWS như CloudFront, S3, ECS Fargate, RDS, DynamoDB và Elemental MediaConvert.
* Xác thực mẫu khóa tổng hợp DynamoDB cho việc tổng hợp log người dùng tần suất cao và xem xét ảnh hưởng đến RCU/WCU.
* Ghi lại chín đặc trưng telemetry hành vi để phát hiện scraping tự động và chia sẻ thông tin đăng nhập.
* Hoàn thiện bản thiết kế hệ thống tối ưu chi phí và đề xuất kỹ thuật.


