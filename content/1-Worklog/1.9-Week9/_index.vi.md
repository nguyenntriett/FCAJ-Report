---
title: "Nhật ký công việc - Tuần 9"
date: 2026-11-28
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---


### Mục tiêu tuần 9:

* Xây dựng, triển khai và gỡ lỗi quy trình suy luận học máy phi máy chủ của SecureLearn.
* Huấn luyện mô hình Isolation Forest không giám sát và xử lý cửa sổ truy cập của người dùng theo thời gian thực.
* Gửi thông báo cho quản trị viên khi quy trình phát hiện bất thường có độ tin cậy cao.

### Thời gian

**09/11/2026 – 15/11/2026** 

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Thứ Hai | Huấn luyện mô hình phát hiện bất thường Isolation Forest không giám sát và đóng gói artifact thành `model.tar.gz` trên Amazon S3. | 09/11/2026 | 09/11/2026 | [IsolationForest](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.IsolationForest.html) và [object Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) |
| Thứ Ba | Triển khai Lambda inference consumer được kích hoạt bởi DynamoDB Streams, dùng bộ lọc sự kiện `INSERT` để chấm điểm cửa sổ truy cập người dùng theo thời gian thực. | 10/11/2026 | 10/11/2026 | [Sử dụng AWS Lambda với DynamoDB](https://docs.aws.amazon.com/lambda/latest/dg/with-ddb.html) và [lọc nguồn sự kiện DynamoDB](https://docs.aws.amazon.com/lambda/latest/dg/with-ddb-filtering.html) |
| Thứ Tư | Khắc phục vấn đề xử lý dữ liệu, bao gồm lỗi tuần tự hóa float thành `Decimal` của boto3 và sắp xếp theo thời gian các log phân tán từ edge. | 11/11/2026 | 11/11/2026 | [Kiểu dữ liệu DynamoDB trong Boto3](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ProgrammingWithPython.html) và ghi chú gỡ lỗi SecureLearn |
| Thứ Năm | Cấu hình cảnh báo Amazon SNS để thông báo cho quản trị viên khi pipeline suy luận phát hiện bất thường có độ tin cậy cao. | 12/11/2026 | 12/11/2026 | [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) |
| Thứ Sáu | Triển khai và xác minh pipeline suy luận tích hợp, từ sự kiện DynamoDB Streams qua chấm điểm bất thường đến cảnh báo quản trị viên. | 13/11/2026 | 13/11/2026 | Tài liệu AWS Lambda, DynamoDB Streams và Amazon SNS |

### Kết quả đạt được tuần 9:

* Huấn luyện và đóng gói mô hình Isolation Forest trên S3 để suy luận phi máy chủ.
* Triển khai Lambda consumer chấm điểm cửa sổ truy cập người dùng từ DynamoDB Streams theo thời gian thực.
* Khắc phục lỗi tuần tự hóa và sắp xếp timestamp, đồng thời bổ sung thông báo SNS cho các phát hiện có độ tin cậy cao.
* Triển khai thành công khả năng phát hiện hành vi vi phạm bản quyền và scraping bằng AI theo thời gian thực trên hạ tầng phi máy chủ.


