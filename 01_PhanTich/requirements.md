# Danh sách Requirements

Người viết: Trần Cẩm Tú (BA). Phiên bản cuối 10/01/2027.

## Yêu cầu chức năng

| Mã | Requirement | Ưu tiên | Module | Nguồn yêu cầu (vai trò) | User Story |
| --- | --- | --- | --- | --- | --- |
| REQ-01 | Người dùng đăng nhập và chỉ sử dụng chức năng phù hợp với vai trò được cấp | Cao | M1 | Chủ phòng khám | US-M1-01 |
| REQ-02 | Quản trị viên quản lý tài khoản, quyền truy cập, danh mục dịch vụ và bảng giá hiện hành | Cao | M1 | Chủ phòng khám | US-M1-02, US-M1-03 |
| REQ-03 | Quản trị viên thêm, xem và cập nhật thông tin, trạng thái làm việc của 4 bác sĩ cùng dịch vụ được phân công; ngừng hoạt động thay vì xóa và giữ lịch sử lịch hẹn | Cao | M2 | Chủ phòng khám | US-M2-01 |
| REQ-14 | Bác sĩ xem lịch làm việc, ngày nghỉ và lịch hẹn kèm trạng thái của chính mình theo ngày hoặc tuần | Cao | M2 | Bác sĩ | US-M2-02 |
| REQ-04 | Quản trị viên thiết lập, cập nhật ca làm việc và ngày nghỉ; bác sĩ gửi yêu cầu nghỉ cả ngày hoặc theo khung giờ và theo dõi trạng thái; lịch chỉ thay đổi sau khi quản trị viên duyệt | Cao | M2 | Lễ tân; Bác sĩ | US-M2-03, US-M2-04 |
| REQ-05 | Lễ tân xem lịch hẹn của 4 bác sĩ trên màn hình chung và lọc theo bác sĩ, trạng thái | Cao | M2, M3 | Lễ tân | US-M3-02 |
| REQ-06 | Bệnh nhân gửi yêu cầu đặt lịch gồm các thông tin bắt buộc: họ tên, số điện thoại, Email nhận thông báo, dịch vụ, bác sĩ, ngày và khung giờ mong muốn | Cao | M5 | Bệnh nhân; Lễ tân | US-M5-02 |
| REQ-07 | Hệ thống kiểm tra giờ làm việc, giờ nghỉ, lịch hẹn chồng lấn, trạng thái bác sĩ và phân công dịch vụ trước khi tiếp nhận hoặc xác nhận yêu cầu | Cao | M2, M3 | Lễ tân; Bác sĩ | US-M3-01, US-M5-02 |
| REQ-08 | Lịch lễ tân tạo trực tiếp và không trùng giờ được Đã xác nhận ngay; với đặt lịch qua chatbot hệ thống chỉ thu thập thông tin và gửi cho lễ tân (trạng thái Chờ xác nhận) để lễ tân lấy thông tin nhập vào đặt lịch, chỉ sang Đã xác nhận khi lễ tân bấm. Email xác nhận chỉ gửi sau khi đã lưu Đã xác nhận. Lễ tân đổi hoặc hủy lịch trong phạm vi quyền; hủy phải nhập lý do; lịch quá giờ 15 phút được đánh dấu “Quá giờ” để liên hệ hoặc chuyển Vắng mặt | Cao | M3 | Lễ tân: Bệnh nhân | US-M3-02, US-M3-04 |
| REQ-09 | Khi ca làm việc thay đổi hoặc yêu cầu nghỉ được duyệt, hệ thống hiển thị các lịch hẹn bị ảnh hưởng để nhân viên xử lý | Cao | M2, M3 | Lễ tân; Bác sĩ | US-M2-03 |
| REQ-10 | Hệ thống gửi Email tiếng Việt có dấu để xác nhận lịch và nhắc lịch trước giờ hẹn 24 giờ cho lịch Đã xác nhận; báo các Email gửi lỗi để gửi lại | Cao | M3 | Bệnh nhân; Lễ tân | US-M3-03 |
| REQ-11 | Chatbot tra cứu bảng giá hiện hành và hỗ trợ bệnh nhân gửi yêu cầu đặt lịch, không báo thành công khi hệ thống chưa xác nhận; M3 chỉ cung cấp API tạo lịch và kiểm tra trùng giờ | Trung bình | M5 (chính), M3 | Bệnh nhân; Chủ phòng khám | US-M1-03, US-M5-01, US-M5-02 |
| REQ-12 | Chatbot không chẩn đoán bệnh, không kê thuốc hay đề xuất phác đồ; chuyển lễ tân khi khách khiếu nại hoặc chatbot không hiểu; khuyên gọi 115 khi có dấu hiệu nguy hiểm | Cao | M5 | Chủ phòng khám; Bác sĩ; Bệnh nhân | US-M5-03 |
| REQ-13 | Hệ thống quản lý trạng thái lịch hẹn riêng với hồ sơ điều trị và trạng thái thanh toán | Cao | M3, M4 | Lễ tân; Bác sĩ | US-M4-01, US-M4-02, US-M4-03 |
| REQ-15 | Khách tra cứu và xác nhận lịch hẹn bằng mã lịch và 4 số cuối số điện thoại; không lộ thông tin khi nhập sai | Cao | M3, M5 | Bệnh nhân; Chủ phòng khám | US-M3-04, US-M5-04 |

## Yêu cầu phi chức năng

| Mã | Yêu cầu | Cách kiểm tra |
| --- | --- | --- |
| NFR-01 | Màn hình lịch bác sĩ và lịch hẹn phản hồi đủ nhanh để lễ tân tra cứu trong lúc tiếp nhận khách | Thử tải lịch 4 bác sĩ trên máy tính quầy/tablet (≥ 20 lần); ghi nhận thời gian phản hồi và đối chiếu ngưỡng nhóm chốt. |
| NFR-02 | Tạo một lịch hẹn trong tối đa 2 phút và không quá 3 thao tác chính theo các mục tiêu trong Project Charter; riêng lễ tân hướng đến dưới 45 giây | Thử luồng đặt lịch trên thiết bị đại diện; đo thời gian từ lúc bắt đầu nhập đến khi gửi yêu cầu và đếm thao tác chính; đạt khi ≤2 phút và ≤3 thao tác; ghi nhận thêm mốc 45 giây của lễ tân. |
| NFR-03 | Giao diện tiếng Việt có dấu và trạng thái lịch được trình bày rõ ràng | Xem design-system.md và rà soát màn hình M2/M3; đối chiếu tiếng Việt có dấu và tên trạng thái với project-context.md. |
| NFR-04 | Chức năng và dữ liệu được bảo vệ theo quyền người dùng; lễ tân không sửa tài khoản, quyền, dịch vụ hoặc bảng giá nếu không được cấp quyền | Chạy test phân quyền (API + UI) bằng tài khoản Quản trị viên, Lễ tân, Bác sĩ; thao tác trái quyền trả lỗi từ chối |
| NFR-05 | Môi trường phát triển/kiểm thử chỉ dùng dữ liệu giả lập và không lưu thông tin bệnh nhân thật, mật khẩu thuần hoặc API key trong repository | Kiểm tra .gitignore, .env.example, dữ liệu seed/test và lịch sử commit trước khi nộp BC2. |
| NFR-06 | Khi lưu lịch thất bại, hệ thống báo lỗi rõ ràng và không hiển thị lịch như đã tạo hoặc xác nhận thành công | API test mô phỏng lỗi lưu; kiểm tra lịch không bị tạo/xác nhận và phản hồi { "loi": "<tiếng Việt>" }, không lộ stack trace. |
| NFR-07 | Khi chatbot hoặc dịch vụ gửi thông báo lỗi, chức năng cốt lõi quản lý lịch vẫn sử dụng được và hệ thống không báo sai rằng thao tác phụ đã thành công | Mô phỏng lỗi chatbot/kênh nhắc lịch; kiểm tra M2/M3 vẫn xem/cập nhật lịch và không báo gửi thành công giả. |
