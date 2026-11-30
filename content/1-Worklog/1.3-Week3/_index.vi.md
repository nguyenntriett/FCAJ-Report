---
title: "Nhật ký công việc - Tuần 3"
date: 2026-11-28
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---



### Mục tiêu tuần 3:

* Xây dựng thiết kế VPC nhiều AZ cơ bản với subnet công khai và riêng tư.
* Thực hành định tuyến và kiểm soát lưu lượng bằng Internet Gateway, NAT Gateway, route table, NACL và Security Group.
* Khám phá kết nối riêng tư, định tuyến DNS và phân phối nội dung với VPC Peering, Route 53 và CloudFront.

### Thời gian

**28/09/2026 – 04/10/2026** · Nhóm **Rito3077** · Dự án **SecureLearn**

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Thứ Hai | Lập kế hoạch CIDR và tạo VPC tùy chỉnh trải rộng trên hai Availability Zone, gồm các subnet công khai và riêng tư. | 28/09/2026 | 28/09/2026 | [Hướng dẫn sử dụng Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) |
| Thứ Ba | Gắn Internet Gateway, đặt NAT Gateway trong subnet công khai và cấu hình route table công khai, riêng tư. | 29/09/2026 | 29/09/2026 | [VPC route table](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html) |
| Thứ Tư | Tìm hiểu Network ACL phi trạng thái và Security Group có trạng thái, sau đó xem xét cách quy tắc ingress/egress cô lập lưu lượng giữa subnet và instance. | 30/09/2026 | 30/09/2026 | [Network ACL](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html) và [Security Group](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html) |
| Thứ Năm | Cấu hình VPC Peering giữa hai VPC cô lập, thêm tuyến vào route table và kiểm tra kết nối bằng IP riêng. | 01/10/2026 | 01/10/2026 | [VPC Peering](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html) |
| Thứ Sáu | So sánh chính sách định tuyến Simple, Weighted và Latency-based của Route 53, đồng thời cấu hình CloudFront distribution để lưu cache ở edge. | 02/10/2026 | 02/10/2026 | [Chính sách định tuyến Route 53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html) và [Giới thiệu CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) |

### Kết quả đạt được tuần 3:

* Thiết kế bố cục VPC trải rộng trên hai Availability Zone với subnet công khai và riêng tư tách biệt.
* Thực hành kiểm soát lưu lượng bằng gateway, route table, NACL và Security Group.
* Khám phá kết nối VPC riêng tư, các lựa chọn định tuyến DNS và lưu cache CloudFront ở edge.




