Hãy đóng vai trò là một Solution Architect và Senior Java/Spring Boot Developer có kinh nghiệm thiết kế hệ thống phân tán quy mô lớn.

Bối cảnh:
Tôi đang xây dựng Notification Service để gửi Email và SMS cho khoảng 1.000.000 người dùng khi có chương trình khuyến mãi. Nếu gửi đồng bộ (Synchronous) ngay trong request API thì hệ thống sẽ bị timeout và không thể mở rộng khi lượng người dùng tăng cao.

Mục tiêu:
Đề xuất kiến trúc gửi thông báo bất đồng bộ (Asynchronous Processing) phù hợp cho hệ thống Spring Boot.

Yêu cầu bắt buộc:

1. Multiple Options

    * Đề xuất ít nhất 3 phương án kiến trúc khác nhau, ví dụ:

        * Spring @Async + Thread Pool
        * Message Queue (RabbitMQ)
        * Apache Kafka
        * Scheduled Batch Processing
        * Các giải pháp tương đương khác

2. Trade-offs Analysis

    * Lập bảng so sánh chi tiết cho từng phương án theo các tiêu chí:

        * Độ phức tạp triển khai
        * Khả năng mở rộng (Scalability)
        * Độ tin cậy (Reliability)
        * Chi phí vận hành
        * Khả năng Retry
        * Khả năng xử lý 1 triệu người dùng
        * Độ trễ (Latency)

3. What-if Scenarios
   Phân tích các tình huống sau:

    * Điều gì xảy ra nếu có 1 triệu email được tạo cùng lúc?
    * Điều gì xảy ra nếu SMTP Server bị lỗi trong 30 phút?
    * Điều gì xảy ra nếu Consumer bị crash giữa chừng?
    * Điều gì xảy ra nếu số lượng người dùng tăng từ 1 triệu lên 10 triệu?
    * Điều gì xảy ra nếu hệ thống cần gửi Email và SMS đồng thời?

4. Kiến nghị cuối cùng

    * Chọn phương án phù hợp nhất.
    * Giải thích lý do lựa chọn.
    * Mô tả kiến trúc tổng thể.

5. Chỉ sau khi hoàn thành phân tích trên mới sinh mã nguồn minh họa bằng Java Spring Boot.

Ràng buộc:

* Sử dụng Java 17 và Spring Boot 3.
* Ưu tiên khả năng mở rộng và chịu tải cao.
* Không viết code ngay từ đầu.
* Phân tích kiến trúc trước, mã nguồn minh họa sau.
