---
title: "Nhật ký công việc - Tuần 6"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---


### Mục tiêu tuần 6:

* Áp dụng các biện pháp kiểm soát truy cập, vòng đời và mã hóa S3 cho lưu trữ đối tượng.
* So sánh lưu trữ quan hệ có tính sẵn sàng cao với mô hình dữ liệu key-value và document của DynamoDB.
* Đo kiểm các thao tác cơ sở dữ liệu phổ biến và xác định đánh đổi về chi phí, dung lượng và mẫu truy vấn.

### Thời gian

**19/10/2026 – 25/10/2026** 

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Thứ Hai | Tạo S3 bucket có bật versioning và Block Public Access, xem xét bucket policy và thử tạo pre-signed URL. | 19/10/2026 | 19/10/2026 | [Pre-signed URL của S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) và [Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) |
| Thứ Ba | Cấu hình quy tắc S3 Lifecycle để chuyển object từ Standard sang Standard-IA và Glacier, đồng thời bật mã hóa SSE-S3 và SSE-KMS. | 20/10/2026 | 20/10/2026 | [S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) và [mã hóa phía máy chủ](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingEncryption.html) |
| Thứ Tư | Cấp phát RDS PostgreSQL Multi-AZ trong subnet riêng tư, bật sao lưu tự động và thử nâng cấp read replica. | 21/10/2026 | 21/10/2026 | [Triển khai Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html), [sao lưu tự động](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html) và [nâng cấp read replica](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.Promote.html) |
| Thứ Năm | Thiết kế bảng DynamoDB với partition key và sort key, so sánh chế độ dung lượng on-demand và provisioned (RCU/WCU), đồng thời xem xét Global Secondary Index. | 22/10/2026 | 22/10/2026 | [Thành phần cốt lõi DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html), [chế độ dung lượng](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/capacity-mode.html) và [GSI](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html) |
| Thứ Sáu | Viết script Python dùng boto3 để đo kiểm thao tác CRUD trên RDS và DynamoDB, sau đó tổng hợp tiêu chí lựa chọn dịch vụ lưu trữ hoặc cơ sở dữ liệu. | 23/10/2026 | 23/10/2026 | [Boto3 RDS](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/rds.html) và [Boto3 DynamoDB](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/dynamodb.html) |

### Kết quả đạt được tuần 6:

* Cấu hình kiểm soát truy cập, chuyển đổi vòng đời và mã hóa phía máy chủ cho lưu trữ đối tượng S3.
* So sánh RDS PostgreSQL Multi-AZ và DynamoDB về tính sẵn sàng, mô hình dữ liệu, dung lượng và nhu cầu truy vấn.
* Sử dụng bài đo kiểm bằng boto3 để so sánh các thao tác CRUD phổ biến và ghi lại các tiêu chí lựa chọn cơ sở dữ liệu.


