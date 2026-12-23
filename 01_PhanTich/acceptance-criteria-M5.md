## Acceptance Criteria – M5

Người viết: Nguyễn Thị Mỹ Duyên (VT5). Dạng Given / When / Then.

### US-M5-01. Tra cứu bảng giá
Tham chiếu: REQ-11; BR-14. *Cần dữ liệu: M1 (dịch vụ, giá, trạng thái).*
- AC1: Given dịch vụ có trong bảng giá, When khách hỏi giá, Then chatbot trả đúng tên và giá hiện hành. (BR-14)
- AC2: Given dịch vụ có giá dạng khoảng, When khách hỏi giá, Then chatbot trả đủ hai mức và ghi rõ giá chốt sau khi khám, không tự chọn một số. (BR-14)
- AC3: Given dịch vụ không có trong bảng giá, When khách hỏi giá, Then chatbot không đưa giá và hướng dẫn gặp lễ tân.

### US-M5-02. Đặt lịch qua chatbot
Tham chiếu: REQ-06, REQ-07, REQ-11; BR-01, BR-04, BR-05, BR-06, BR-11; NFR-06. *Cần dữ liệu: M1 (dịch vụ, thời lượng), M2 (ca, ngày nghỉ, bác sĩ), M3 (tạo lịch).*
- AC1: Given đủ họ tên, SĐT, Email, dịch vụ, ngày giờ hợp lệ (bác sĩ chọn nếu có yêu cầu), When khách bấm "Gửi yêu cầu", Then lịch lưu "Chờ xác nhận", chatbot không báo "Đã đặt". (REQ-06, BR-11)
- AC2: Given khung giờ ngoài giờ mở cửa, ngày nghỉ hoặc đè lên lịch Chờ xác nhận / Đã xác nhận, When khách chọn khung giờ đó, Then chatbot không lưu và gợi ý giờ khác. (BR-01, BR-04, BR-05)
- AC3: Given bác sĩ ngừng hoạt động hoặc không được gán dịch vụ, When chatbot hiện giờ trống, Then không có giờ của bác sĩ đó. (BR-06)
- AC4: Given dịch vụ đã ngừng cung cấp, When khách muốn đặt lịch, Then chatbot không cho chọn dịch vụ đó. (US-M1-03)
- AC5: Given hệ thống lưu thất bại, When khách gửi yêu cầu, Then chatbot báo lỗi, không hiển thị lịch như đã tạo. (NFR-06)

### US-M5-03. Từ chối chẩn đoán và chuyển lễ tân
Tham chiếu: REQ-12; BR-11; NFR-07. *Cần dữ liệu: số hotline, cách chuyển lễ tân (nhóm thống nhất).*
- AC1: Given khách mô tả triệu chứng, When hỏi bệnh hoặc thuốc, Then chatbot không chẩn đoán, không kê thuốc và đề nghị đặt lịch khám. (BR-11)
- AC2: Given khách báo khó thở, chảy máu không cầm hoặc sưng lan, When gửi tin, Then chatbot khuyên gọi 115 hoặc đến cơ sở y tế ngay.
- AC3: Given dịch vụ AI bị lỗi, When khách gửi câu hỏi, Then chatbot báo lỗi, có "Thử lại" và "Gặp lễ tân"; chức năng quản lý lịch vẫn dùng được. (NFR-07)

### US-M5-04. Bảo mật thông tin lịch hẹn
Tham chiếu: NFR-04. *Cần dữ liệu: M3 (mã lịch, tra cứu).*
- AC1: Given đúng mã lịch và 4 số cuối SĐT, When khách tra cứu trong chat, Then chatbot hiện giờ hẹn, bác sĩ và trạng thái.
- AC2: Given sai mã lịch hoặc 4 số cuối, When khách tra cứu, Then chatbot báo không tìm thấy, không lộ thông tin.
- AC3: Given khách chỉ đưa SĐT hoặc tên người khác, When hỏi lịch hẹn, Then chatbot từ chối vì bảo mật.
