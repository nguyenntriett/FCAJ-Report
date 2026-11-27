---
title: "Nhật ký công việc - Tuần 4"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.4. </b> "
---



### Mục tiêu tuần 4:

* Khởi chạy và bảo mật EC2 Linux và Windows, bao gồm kiểm soát truy cập và IMDSv2.
* Thực hành lưu trữ bền vững và quản lý image bằng EBS volume, snapshot và AMI tùy chỉnh.
* Triển khai tầng web EC2 có cân bằng tải và kiểm tra hoạt động của Auto Scaling.

### Thời gian

**05/10/2026 – 11/10/2026** 
### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Thứ Hai | Khởi chạy EC2 Linux và Windows, cấu hình SSH key pair và quy tắc Security Group, đồng thời xác minh instance sử dụng IMDSv2. | 05/10/2026 | 05/10/2026 | [EC2 instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Instances.html) và [Instance Metadata Service](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html) |
| Thứ Ba | Tạo và gắn EBS volume, định dạng để instance sử dụng, tạo snapshot tại một thời điểm và tạo AMI tùy chỉnh. | 06/10/2026 | 06/10/2026 | [Amazon EBS volume](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes.html), [snapshot](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html) và [AMI](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html) |
| Thứ Tư | Triển khai Application Load Balancer với target group và health check trên nhiều Availability Zone. | 07/10/2026 | 07/10/2026 | [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) và [health check của target group](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html) |
| Thứ Năm | Tạo Launch Template và Auto Scaling Group, sau đó cấu hình chính sách target tracking dựa trên mức sử dụng CPU trung bình. | 08/10/2026 | 08/10/2026 | [EC2 Auto Scaling Launch Template](https://docs.aws.amazon.com/autoscaling/ec2/userguide/launch-templates.html) và [target tracking](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html) |
| Thứ Sáu | Kiểm thử tải tầng web EC2 và kiểm tra Auto Scaling Group mở rộng, thu hẹp theo nhu cầu, đồng thời thay thế instance không khỏe mạnh. | 09/10/2026 | 09/10/2026 | [EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html) |

### Kết quả đạt được tuần 4:

* Thực hành khởi chạy và bảo mật EC2 Linux, Windows, bao gồm xác minh IMDSv2.
* Tạo EBS storage và snapshot, đồng thời chuẩn bị AMI tùy chỉnh có thể tái sử dụng.
* Cấu hình ALB và Auto Scaling Group, sau đó quan sát health check và hành vi tự động mở rộng khi kiểm thử tải.



