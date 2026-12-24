# Project Charter – DentaCare


| Mục | Nội dung |
|---|---|
| Tên dự án | DentaCare – Hệ thống quản lý phòng khám nha khoa |
| Khách hàng | Phòng khám nha khoa DentaCare (4 bác sĩ) |
| Người duyệt phía khách hàng | Ông Lê Văn Chủ - chủ nha khoa (Giả định) |
| Nhóm thực hiện | Nhóm 3 – MIS3032: Trần Thị Thùy Trinh (PM, M1); Trần Cẩm Tú (BA, M2); Trương Hoàng Khánh Vy (UI/UX, M3); Đặng Nguyễn Quốc Bảo (Backend, M4); Nguyễn Thị Mỹ Duyên (QA + AI, M5) |
| Thời gian | 19/12/2026–30/01/2027 (6 tuần) |
| Phiên bản | 0.1 – 21/12/2026; dự thảo |

## 1. Vấn đề

- **Hiện trạng:** Bệnh nhân đặt lịch qua điện thoại và thường quên lịch hẹn.
- **Nguy cơ cần xem xét:** Bác sĩ có thể bỏ sót lịch khám hoặc chưa cập nhật kịp thời khi lịch thay đổi; đây là nhận định nghiệp vụ cần nhóm xác nhận, không phải vấn đề đã được khảo sát.
- **Nhu cầu số hóa:** Phòng khám hướng đến quản lý tập trung dịch vụ, bảng giá, lịch bác sĩ, đặt lịch, hồ sơ điều trị và thanh toán; bệnh nhân cần tra cứu dịch vụ/bảng giá, gửi yêu cầu đặt lịch và nhận nhắc lịch.

## 2. Mục tiêu

| Mã | Mục tiêu | Chỉ số | Hiện tại | Đích đề xuất |
|---|---|---|---|---|
| MT-01 | Rút ngắn thời gian đặt lịch khám | Thời gian trung bình tạo một lịch hẹn | 8-10 phút | Dưới 2 phút |
| MT-02 | Hạn chế trùng lịch khám của bác sĩ | Số lịch khám đã xác nhận bị trùng thời gian trên cùng bác sĩ | 3-5% | Giảm còn 0% |
| MT-03 | Giảm công sức trả lời câu hỏi về bảng giá | Số cuộc gọi hỏi giá mỗi ngày | 8-12 cuộc gọi/ngày | Giảm ít nhất 50% so với hiện trạng |
| MT-04 | Quản lý đầy đủ hồ sơ điều trị và thanh toán | Tỷ lệ lượt khám hoàn tất được ghi nhận đầy đủ hồ sơ điều trị và thông tin thanh toán theo quy định | 70%-80% | 100% |

## 3. Phạm vi

### Trong phạm vi v1.0


1. **M1 – Đăng nhập, người dùng, phân quyền, dịch vụ và bảng giá** (Trần Thị Thùy Trinh – PM).
2. **M2 – Quản lý bác sĩ và lịch làm việc** (Trần Cẩm Tú – BA).
3. **M3 – Đặt lịch và nhắc lịch** (Trương Hoàng Khánh Vy – UI/UX).
4. **M4 – Hồ sơ điều trị và thanh toán** (Đặng Nguyễn Quốc Bảo – Backend).
5. **M5 – Chatbot hỗ trợ đặt lịch và tra cứu bảng giá, không chẩn đoán** (Nguyễn Thị Mỹ Duyên – QA + AI).


### Ngoài phạm vi v1.0

Các nội dung sau là đề xuất PM để giới hạn phạm vi, cần nhóm thống nhất:

- Chatbot chẩn đoán bệnh, tư vấn phác đồ điều trị hoặc thay thế quyết định chuyên môn của bác sĩ.

- Quản lý kho thuốc, vật tư và thiết bị nha khoa.

- Quản lý chấm công và tính lương nhân viên.

- Quản lý bảo hiểm y tế.

- Tích hợp cổng thanh toán trực tuyến và xử lý giao dịch tiền thật.

- Nhập hoặc chuyển đổi dữ liệu bệnh nhân thật.

- Quản lý nhiều chi nhánh phòng khám.

## 4. Người dùng


| Vai trò | Số người | Thiết bị | Nhu cầu chính |
|---|---:|---|---|
| Quản trị viên | 1 | Máy tính/laptop  | Đăng nhập; quản lý tài khoản, quyền, dịch vụ và bảng giá. |
| Lễ tân | 1 | Máy tính tại quầy | Tiếp nhận yêu cầu; hỗ trợ quản lý, đổi hoặc hủy lịch hẹn. |
| Bác sĩ | 4 | Laptop/máy tính bảng | Xem lịch làm việc và lịch được phân công; ghi nhận điều trị. |
| Bệnh nhân | ~3000 | Điện thoại | Tra cứu dịch vụ/bảng giá; gửi yêu cầu đặt lịch và nhận nhắc lịch để hạn chế quên hẹn. |

## 5. Mốc thời gian

| Mốc | Ngày | Output |
|---|---|---|
| Kick-off | 19/12/2026 | Khởi động dự án, rà soát phạm vi và các nội dung cần thống nhất |
| Nộp BC1 | Trước 24/12/2026, 23:59 | Báo cáo lần 1 |
| Báo cáo BC1 | 26/12/2026 | Trình bày báo cáo lần 1 |
| Phân tích, triển khai và tích hợp theo module (phân bổ đề xuất PM) | 27/12/2026–08/01/2027 | Các phần đã hoàn thành để chuẩn bị báo cáo tiến độ |
| Báo cáo tiến độ, demo code | 09/01/2027 | Báo cáo tiến độ và demo code |
| Hoàn thiện, tổng hợp BC2 (phân bổ đề xuất PM) | 10/01–13/01/2027 | Bản dự án và báo cáo lần 2 |
| Nộp BC2 | Trước 14/01/2027, 23:59 | Báo cáo lần 2 |
| Báo cáo BC2 | 16/01/2027 | Trình bày báo cáo lần 2 |
| Hoàn thiện demo và Demo Day | 17/01–30/01/2027 | Bản trình diễn dự án |
## 6. Rủi ro và cách giảm thiểu


| Mã | Rủi ro | Khả năng | Ảnh hưởng | Cách giảm |
|---|---|---|---|---|
| R-01 | Bác sĩ và lễ tân chưa quen sử dụng hệ thống | Trung bình | Cao | Thiết kế giao diện đơn giản, thao tác đặt lịch không quá 3 bước chính, có lịch khám trực quan. |
| R-02 | Thành viên chưa quen công nghệ, gặp lỗi khi tích hợp module | Cao | Cao |Thống nhất dữ liệu và API, dùng AI hỗ trợ giải thích code, review chéo và tích hợp sớm. |
| R-03 | Năm module tích hợp chậm hoặc không đồng nhất, nhất là các phần bác sĩ/lịch làm việc, đặt lịch và nhắc lịch. | Trung bình | Cao | Thống nhất điểm bàn giao giữa thành viên; tích hợp từng phần và rà soát tiến độ thường xuyên theo các mốc học phần. |
| R-04 | Dữ liệu bệnh nhân, thông tin đăng nhập hoặc bí mật dự án bị lộ trong phát | Trung bình | Cao | Giới hạn quyền truy cập; không lưu mật khẩu dạng văn bản thuần và không commit API key/bí mật. |
| R-05 | Chatbot trả sai giá, sai thông tin lịch hẹn hoặc đưa ra chẩn đoán | Trung bình | Cao | Chỉ trả lời dựa trên dữ liệu hệ thống, kiểm tra kết quả đặt lịch và từ chối câu hỏi chẩn đoán. |

## 7. Chữ ký phê duyệt

| Vai trò | Họ tên | Ngày |
|---|---|---|
| Đại diện khách hàng | Lê Văn Chủ - chủ nha khoa | 21/12/2026 |
| Project Manager | Trần Thị Thùy Trinh | 21/12/2026 |
