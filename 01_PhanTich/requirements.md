# Danh sách Requirements

Người viết: Trần Cẩm Tú (BA). Phiên bản 0.1 – 22/12/2026. Các mã REQ/NFR và User Story là dự thảo phân tích.

## Yêu cầu chức năng

| Mã | Requirement | Ưu tiên | Module | Nguồn yêu cầu (vai trò) | User Story |
| --- | --- | --- | --- | --- | --- |
| REQ-01 | Người dùng đăng nhập và chỉ sử dụng chức năng phù hợp với vai trò được cấp | Cao | M1 | Chủ phòng khám | US-M1-01 |
| REQ-02 | Quản trị viên quản lý tài khoản, quyền truy cập, danh mục dịch vụ và bảng giá hiện hành | Cao | M1 | Chủ phòng khám | US-M1-01, US-M1-02, US-M1-03 |
| REQ-03 | Người dùng được phân quyền tạo, xem và cập nhật hồ sơ 4 bác sĩ | Cao | M2 | Chủ phòng khám | US-M2-01, US-M2-02 |
| REQ-04 | Người dùng được phân quyền thiết lập và cập nhật lịch làm việc, ngày nghỉ và khung giờ nhận lịch của từng bác sĩ | Cao | M2 | Lễ tân; Bác sĩ | US-M2-02, US-M2-03 |
| REQ-05 | Lễ tân xem lịch làm việc và lịch hẹn của 4 bác sĩ trên màn hình chung, nhận biết được trạng thái từng lịch | Cao | M2, M3 | Lễ tân | US-M2-01 |
| REQ-06 | Bệnh nhân hoặc lễ tân gửi yêu cầu đặt lịch gồm dịch vụ, bác sĩ nếu có yêu cầu, ngày và khung giờ mong muốn | Cao | M3 | Bệnh nhân; Lễ tân | US-M3-01, US-M5-02 |
| REQ-07 | Hệ thống kiểm tra lịch làm việc và các lịch hẹn ảnh hưởng đến khả năng nhận lịch trước khi tiếp nhận hoặc xác nhận yêu cầu | Cao | M2, M3 | Lễ tân; Bác sĩ | US-M2-02, US-M2-03, US-M3-01 |
| REQ-08 | Lễ tân xác nhận, đổi hoặc hủy lịch hẹn trong phạm vi quyền được cấp và hệ thống lưu trạng thái lịch | Cao | M3 | Lễ tân | US-M3-02 |
| REQ-09 | Khi lịch làm việc bác sĩ thay đổi, hệ thống tìm và hiển thị các lịch hẹn bị ảnh hưởng để nhân viên xử lý | Cao | M2, M3 | Lễ tân; Bác sĩ | US-M2-03 |
| REQ-10 | Hệ thống gửi nhắc lịch cho bệnh nhân có lịch hẹn đã xác nhận | Cao | M3 | Bệnh nhân; Lễ tân | US-M3-03 |
| REQ-11 | Chatbot tra cứu bảng giá hiện hành và hỗ trợ bệnh nhân gửi yêu cầu đặt lịch nhưng không báo lịch thành công nếu hệ thống chưa xác nhận | Trung bình | M3, M5 | Bệnh nhân; Chủ phòng khám | US-M5-01, US-M5-02 |
| REQ-12 | Chatbot không chẩn đoán bệnh hoặc đề xuất phác đồ điều trị và hướng dẫn người dùng liên hệ nhân viên/bác sĩ khi câu hỏi ngoài phạm vi | Cao | M5 | Chủ phòng khám; Bác sĩ; Bệnh nhân | US-M5-03 |
| REQ-13 | Hệ thống quản lý trạng thái lịch hẹn riêng với hồ sơ điều trị và trạng thái thanh toán | Cao | M3, M4 | Lễ tân; Bác sĩ | US-M4-01, US-M4-02, US-M4-03 |

## Yêu cầu phi chức năng

| Mã | Yêu cầu | Cách kiểm tra |
| --- | --- | --- |
| NFR-01 | Màn hình lịch bác sĩ và lịch hẹn phản hồi đủ nhanh để lễ tân tra cứu trong lúc tiếp nhận khách | Thử tải lịch 4 bác sĩ trên máy tính quầy/tablet (≥ 20 lần); ghi nhận thời gian phản hồi và đối chiếu ngưỡng nhóm chốt. |
| NFR-02 | Luồng gửi yêu cầu đặt lịch dễ thao tác và không quá 3 thao tác chính theo mục tiêu trong Project Charter | Thử luồng gửi yêu cầu đặt lịch trên máy tính và điện thoại; đếm số thao tác chính từ đầu đến cuối theo quy ước nhóm. |
| NFR-03 | Giao diện tiếng Việt có dấu và trạng thái lịch được trình bày rõ ràng | Rà soát giao diện trên máy tính quầy và điệnXem design-system.md và rà soát màn hình M2/M3; đối chiếu tiếng Việt có dấu và tên trạng thái với project-context.md |
| NFR-04 | Chức năng và dữ liệu được bảo vệ theo quyền người dùng; lễ tân không sửa tài khoản, quyền, dịch vụ hoặc bảng giá nếu không được cấp quyền | Chạy test phân quyền (API + UI) bằng tài khoản Quản trị viên, Lễ tân, Bác sĩ; thao tác trái quyền trả lỗi từ chối |
| NFR-05 | Môi trường phát triển/kiểm thử chỉ dùng dữ liệu giả lập và không lưu thông tin bệnh nhân thật, mật khẩu thuần hoặc API key trong repository | Kiểm tra .gitignore, .env.example, dữ liệu seed/test và lịch sử commit trước khi nộp BC2. |
| NFR-06 | Khi lưu lịch thất bại, hệ thống báo lỗi rõ ràng và không hiển thị lịch như đã tạo hoặc xác nhận thành công | API test mô phỏng lỗi lưu; kiểm tra lịch không bị tạo/xác nhận và phản hồi { "loi": "<tiếng Việt>" }, không lộ stack trace. |
| NFR-07 | Khi chatbot hoặc dịch vụ gửi thông báo lỗi, chức năng cốt lõi quản lý lịch vẫn sử dụng được và hệ thống không báo sai rằng thao tác phụ đã thành công | Mô phỏng lỗi chatbot/kênh nhắc lịch; kiểm tra M2/M3 vẫn xem/cập nhật lịch và không báo gửi thành công giả. |
