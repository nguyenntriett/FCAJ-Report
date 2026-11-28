---
title: "Sự kiện 3"
date: 2026-10-24
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch: “First Cloud AI Journey”

### Thông tin sự kiện

- **Thời gian:** Thứ Bảy, ngày 24/10/2026, từ 9:00 đến 12:00
- **Địa điểm:** Tầng 26, Bitexco Financial Tower, Thành phố Hồ Chí Minh, Việt Nam
- **Vai trò:** Người tham dự

### Diễn giả

- **Thinh Nguyen** – STYL Solutions
- **Nghị Danh Hoàng Hiếu** – Kỹ sư AI tại Renova Cloud
- **Kiều Nguyễn Đăng Khoa** – Trưởng nhóm Kỹ thuật, Chuyển đổi số tại ACB

### Mục tiêu sự kiện

Buổi meetup First Cloud AI Journey tìm hiểu cách các nhóm kỹ thuật chuyển ý tưởng về cloud và AI thành những hệ thống có thể vận hành thực tế. Qua năm phiên chia sẻ ngắn, chương trình đề cập đến AI giọng nói tiếng Việt, ranh giới bảo mật cho AI agent và hạ tầng cloud, bộ nhớ của agent, cùng các biện pháp vận hành cần thiết để sử dụng AI có trách nhiệm. Sự kiện mang đến góc nhìn thực tiễn về cách thiết kế trải nghiệm AI hữu ích, đồng thời bảo vệ và quản lý tốt các hệ thống hỗ trợ phía sau.

### Nội dung nổi bật

- **Trình diễn phỏng vấn trực tiếp bằng AI giọng nói tiếng Việt:** Thinh Nguyen giới thiệu hệ thống phỏng vấn AI và trình diễn một cuộc gọi thực tế. AI thực hiện vòng sàng lọc ban đầu bằng tiếng Việt cho vị trí kỹ sư cloud, cho thấy cách nhận diện lời nói, phân tích nội dung và phản hồi bằng giọng nói kết hợp trong một tương tác hướng đến người dùng.
- **Truy cập liên tài khoản trong AWS Organizations:** Một phiên bảo mật trao đổi về cách quản lý quyền truy cập giữa các tài khoản AWS, nhấn mạnh tầm quan trọng của việc xác định quyền và ranh giới cho tài nguyên cloud.
- **Kiểm tra bảo mật trong quy trình phát triển:** Một phiên khác đề cập đến việc quét Infrastructure-as-Code trong pull request và kiểm thử môi trường staging bằng góc nhìn của người dùng có chủ đích đối kháng nhằm phát hiện rủi ro trước khi phát hành.
- **Bộ nhớ cho agent trong môi trường thực tế:** Phiên về AgentCore giới thiệu bộ nhớ ngắn hạn và dài hạn, đồng thời gợi mở các vấn đề cần cân nhắc khi cho agent sử dụng ngữ cảnh theo thời gian.
- **Biện pháp kiểm soát khi vận hành agent:** Phần thảo luận cuối chương trình đề cập đến việc theo dõi lượng token theo từng thành phần, loại bỏ ngữ cảnh cũ và ngăn agent thực hiện các hành động có thể gây phá hoại.

### Những điều học được

- **Độ trễ là một phần của trải nghiệm người dùng:** Trợ lý giọng nói cần lắng nghe, diễn giải, phản hồi và giao tiếp tự nhiên trong cuộc hội thoại. Độ chính xác thôi chưa đủ nếu thời gian chờ khiến tương tác trở nên khó chịu.
- **Tính tự chủ cần có giới hạn rõ ràng:** Trước khi kết nối công cụ AI với hệ thống thật, cần xác định công cụ được phép truy cập dữ liệu nào và thực hiện những hành động nào.
- **Bảo mật cần được tích hợp vào vòng đời phát triển:** Rà soát Infrastructure-as-Code trong pull request và kiểm thử staging theo các tình huống đối kháng có thể giúp phát hiện rủi ro sớm hơn.
- **Bộ nhớ của agent cần được quản lý chủ động:** Bộ nhớ ngắn hạn và dài hạn có thể giúp agent hữu ích hơn, nhưng ngữ cảnh cần phù hợp, cập nhật và được xử lý cẩn trọng.
- **Kiểm soát vận hành rất quan trọng:** Theo dõi mức sử dụng token, loại bỏ ngữ cảnh lỗi thời và giới hạn hành động có thể gây phá hoại giúp hệ thống AI dễ dự đoán và quản lý hơn.

### Ứng dụng vào công việc

- **Đánh giá toàn bộ tương tác:** Khi xem xét các tính năng AI cho SecureLearn, cần đánh giá thời gian phản hồi và trải nghiệm tổng thể bên cạnh độ chính xác của mô hình.
- **Xác định quyền trước khi tích hợp AI:** Làm rõ thành phần AI được phép đọc hoặc thay đổi những gì, đồng thời áp dụng nguyên tắc đặc quyền tối thiểu khi kết nối với tài nguyên cloud.
- **Đưa kiểm tra bảo mật vào giai đoạn phát triển sớm:** Cân nhắc bổ sung bước rà soát Infrastructure-as-Code và kiểm thử đối kháng vào quy trình phát triển, staging.
- **Quản lý ngữ cảnh như một tài nguyên:** Nếu sử dụng bộ nhớ cho agent, cần xác định thông tin nào được lưu, thời điểm hết hạn và cách ngăn dữ liệu cũ hoặc nhạy cảm ảnh hưởng đến phản hồi sau này.
- **Theo dõi mức sử dụng và hành động:** Giám sát chi phí liên quan đến AI và thiết lập biện pháp yêu cầu kiểm tra phù hợp trước các thao tác có ảnh hưởng lớn hoặc mang tính phá hủy.

### Trải nghiệm tại sự kiện

Tham dự **“First Cloud AI Journey”** giúp tôi kết nối năng lực của AI với những công việc kỹ thuật cần thiết để ứng dụng AI hiệu quả. Phần trình diễn AI giọng nói tiếng Việt để lại ấn tượng đặc biệt: Thinh Nguyen cùng nhóm của anh cho thấy hệ thống thực hiện một cuộc phỏng vấn sơ bộ qua điện thoại, biến ý tưởng về AI hội thoại thành trải nghiệm trực tiếp mà tôi có thể quan sát và lắng nghe.

Các nội dung về bảo mật và AgentCore bổ sung góc nhìn về những yếu tố cần có xung quanh một tính năng AI trong hệ thống thực tế. Những chia sẻ này khuyến khích tôi không chỉ quan tâm agent có thể làm gì, mà còn đặt câu hỏi agent nên được phép làm gì, cần lưu giữ ngữ cảnh nào và việc sử dụng cần được theo dõi ra sao. Nhìn chung, các phiên cho thấy phát triển AI cần kết hợp trải nghiệm người dùng, hạ tầng, bảo mật và vận hành liên tục.

### Bài học rút ra

- Với AI giọng nói, khả năng phản hồi nhanh và hội thoại tự nhiên là những yếu tố quan trọng tạo nên chất lượng cảm nhận.
- AI agent cần hoạt động trong phạm vi truy cập và hành động được xác định rõ ràng.
- Kiểm tra bảo mật hiệu quả hơn khi được tích hợp vào quy trình phát triển và staging.
- Bộ nhớ agent, mức sử dụng token và các hành động có khả năng gây ảnh hưởng lớn cần được kiểm soát có chủ đích.
- Để chuyển từ bản trình diễn AI sang hệ thống đáng tin cậy, cần quan tâm đến toàn bộ trải nghiệm và hạ tầng hỗ trợ.

### Hình ảnh sự kiện
![Ảnh sự kiện](../../../images/events/IMG_6240.jpeg)