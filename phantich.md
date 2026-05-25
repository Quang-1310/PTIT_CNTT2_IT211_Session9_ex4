Phân tích: Sự khác biệt về mục đích cấu hình Log giữa môi trường Dev và Production

Việc tách biệt cấu hình log theo từng môi trường giúp tối ưu hóa giữa hai yếu tố: Sự tiện lợi khi phát triển mã nguồn (Developer Experience) và Hiệu năng/Tính ổn định của hệ thống vận hành thực tế (System Stability).

1. Môi trường Phát triển (Development - Dev)
Mục đích chính: Phục vụ việc theo dõi luồng chạy của code dữ liệu, kiểm tra tính đúng đắn của logic nghiệp vụ và nhanh chóng phát hiện lỗi (Debugging) trong quá trình code.
Đầu ra (Appender): Ghi trực tiếp ra màn hình điều khiển (`ConsoleAppender`). Vì ứng dụng chạy trên máy cá nhân, việc in ra console giúp lập trình viên nhìn thấy dữ liệu ngay lập tức theo thời gian thực.
Cấp độ Log (Log Level): Thường để mức thấp như `DEBUG` hoặc `TRACE`. Mục đích là thu thập tối đa thông tin chi tiết (ví dụ: các câu lệnh SQL được sinh ra, các tham số truyền vào hàm) mà không lo ngại về vấn đề tràn ổ cứng hay giảm hiệu năng vì luồng dữ liệu lúc này rất nhỏ.

2. Môi trường Triển khai thực tế (Production - Prod)
Mục đích chính: Lưu trữ lịch sử hoạt động bền vững phục vụ mục đích kiểm toán (Audit), giám sát hệ thống (Monitoring), khôi phục lỗi hệ thống và phân tích hành vi dài hạn, đồng thời tối ưu hiệu năng tuyệt đối cho Server.
Đầu ra (Appender): Ghi trực tiếp vào file lưu trữ vật lý trên đĩa cứng (`RollingFileAppender`). Vì trên Production, Console của server không có người ngồi trực nhìn liên tục, và nếu tắt session SSH thì log trên console sẽ biến mất.
Quản lý tài nguyên (Log Rotation): Bắt buộc phải có cơ chế tự động cắt nhỏ file log khi vượt quá dung lượng giới hạn (ví dụ: `10MB`) và tự động xóa bỏ hoặc nén các file log cũ quá thời hạn (ví dụ: `30 ngày`). Nếu không có cơ chế này, file log sẽ phình to liên tục cho đến khi làm cạn kiệt dung lượng ổ cứng (Disk Full), khiến toàn bộ hệ điều hành và ứng dụng trên Server bị treo, sập nguồn.
Cấp độ Log (Log Level): Thường giới hạn tối thiểu ở mức `INFO` trở lên (INFO, WARN, ERROR) để tránh việc ghi log quá dày đặc làm nghẽn băng thông kết nối ổ đĩa (Disk I/O) và gây lãng phí bộ nhớ lưu trữ các thông tin vụn vặt không cần thiết.