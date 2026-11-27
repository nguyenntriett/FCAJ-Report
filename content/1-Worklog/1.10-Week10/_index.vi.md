---
title: "Nhật ký công việc - Tuần 10"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}


### Mục tiêu tuần 10:

* Hoàn thiện quy trình phát hiện bất thường bằng AI của SecureLearn và sự phù hợp với kiến trúc phi máy chủ.
* Điều tra và sửa các lỗi triển khai, tích hợp phát sinh trong quá trình phát triển pipeline.
* Xác minh việc xử lý telemetry, suy luận và cảnh báo quản trị viên phối hợp đáng tin cậy.

### Thời gian

**16/11/2026 – 22/11/2026** · Nhóm **Rito3077** · Dự án **SecureLearn**

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Thứ Hai | Rà soát quy trình phát hiện bất thường và dữ liệu telemetry đầu vào, xác định các phần cần hoàn thiện trong xử lý đặc trưng và suy luận mô hình. | 16/11/2026 | 16/11/2026 | Ghi chú thiết kế telemetry và suy luận của SecureLearn |
| Thứ Ba | Hoàn thiện luồng suy luận AI để việc chấm điểm mô hình phù hợp với cửa sổ truy cập người dùng và telemetry hành vi hiện có. | 17/11/2026 | 17/11/2026 | Mô hình Isolation Forest và ghi chú suy luận SecureLearn |
| Thứ Tư | Rà soát kiến trúc phi máy chủ và điều chỉnh tương tác giữa các dịch vụ để hỗ trợ pipeline AI đã cập nhật. | 18/11/2026 | 18/11/2026 | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) và ghi chú kiến trúc SecureLearn |
| Thứ Năm | Điều tra và khắc phục lỗi triển khai, tích hợp trong quy trình suy luận và xử lý sự kiện. | 19/11/2026 | 19/11/2026 | Ghi chú issue và gỡ lỗi SecureLearn |
| Thứ Sáu | Kiểm thử lại luồng sự kiện đến suy luận và thông báo quản trị viên sau khi cập nhật, đồng thời ghi lại các hạng mục cần tiếp tục xử lý. | 20/11/2026 | 20/11/2026 | Tài liệu AWS Lambda, DynamoDB Streams và Amazon SNS |

### Kết quả đạt được tuần 10:

* Hoàn thiện quy trình phát hiện bất thường bằng AI và đồng bộ với kiến trúc phi máy chủ của SecureLearn.
* Khắc phục các lỗi triển khai và tích hợp ảnh hưởng đến xử lý sự kiện và suy luận.
* Kiểm thử lại luồng phát hiện và thông báo, đồng thời ghi lại các công việc cần tiếp tục.


