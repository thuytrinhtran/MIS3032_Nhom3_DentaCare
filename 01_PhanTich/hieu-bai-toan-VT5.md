## Hiểu bài toán – VT5 (QA + AI), M5: Chatbot hỗ trợ đặt lịch và tra cứu bảng giá

Dự án: DentaCare – Phòng khám nha khoa (4 bác sĩ). Người thực hiện: Nguyễn Thị Mỹ Duyên.

### 1. Doanh nghiệp đang mất gì?
- **Tốn công trả lời bảng giá:** khoảng 8–12 cuộc gọi hỏi giá mỗi ngày. (MT-03)
- **Đặt lịch chậm:** bệnh nhân đặt qua điện thoại, tạo một lịch mất 8–10 phút. (MT-01)
- **Rủi ro chất lượng (nhận định, cần xác nhận):** trả sai giá, sai thông tin lịch hoặc lỗi giữa các module làm mất lòng tin của bệnh nhân. (R-03, R-05)

### 2. Phần của tôi (VT5 & M5) giải quyết gì?
- **VT5:** lập Test Plan cho M1–M5, viết test case, theo dõi lỗi và đánh giá chất lượng tính năng AI.
- **Tra cứu giá (M5):** chỉ trả lời giá có trong bảng giá do M1 quản lý.
- **Hỗ trợ đặt lịch (M5):** thu thập thông tin, lấy khung giờ trống theo M2 và M3, gửi yêu cầu ở trạng thái "Chờ xác nhận". (REQ-11, BR-11)
- **Giới hạn:** không chẩn đoán, không tư vấn phác đồ, không tự báo đặt lịch thành công, không tự xác nhận lịch.

### 3. Ai dùng và dùng để làm gì?
- **Bệnh nhân:** hỏi giá, gửi yêu cầu đặt lịch trên điện thoại, kể cả ngoài giờ.
- **Lễ tân:** xác nhận yêu cầu do chatbot gửi, tiếp nhận các trường hợp chatbot chuyển tiếp.
- **Quản trị viên:** cập nhật dịch vụ và bảng giá mà chatbot sử dụng.
- **Nhóm phát triển:** dùng Test Plan, test case và danh sách lỗi của VT5.

### 4. Đo thành công bằng gì? (đích đề xuất, cần nhóm thống nhất)
- 100% giá chatbot trả ra khớp bảng giá.
- 0 lần chẩn đoán hoặc tư vấn thuốc.
- 0 lần báo "đã đặt thành công" khi lịch chưa được xác nhận.
- Gửi một yêu cầu đặt lịch qua chat dưới 2 phút. (MT-01)
- Góp phần giảm ít nhất 50% số cuộc gọi hỏi giá. (MT-03)
