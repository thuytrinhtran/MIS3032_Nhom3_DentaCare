# Business Rules

Người viết: Trần Cẩm Tú (BA). Code áp dụng ở cột cuối; mỗi rule có test tương ứng.

| Mã | Quy tắc | Ví dụ | Áp dụng trong code | Test |
| --- | --- | --- | --- | --- |
| BR-01 | Ca làm nằm trong giờ mở cửa 08:00–12:00 hoặc 13:30–20:00, thứ Hai đến thứ Bảy (đề xuất). | Ca 07:00–11:00 bị từ chối. | `src/lib/lich.ts` kiemTraCa | TC-M2-01 |
| BR-02 | Hai ca của cùng bác sĩ trong một ngày không chồng nhau. | Đã có 08:00–12:00 thì không thêm được 11:00–13:00. | kiemTraCa | TC-M2-02 |
| BR-03 | Thời lượng dịch vụ là bội số của 30 phút (đề xuất). | Khám 30, cạo vôi 30, trám 60 phút. | `src/lib/lich.ts` | TC-M2-03 |
| BR-04 | Giờ trống phải liền mạch trong một ca và không đè lịch Chờ xác nhận, Đã xác nhận (đề xuất). | Ca 08:00–12:00, đã đặt 09:00–09:30, trám 60 phút: còn 08:00, 09:30, 10:00, 10:30, 11:00. | tinhGioTrong | TC-M2-04 |
| BR-05 | Ngày nghỉ được ưu tiên hơn ca tuần. | Bác sĩ An có ca 8 giờ nhưng nghỉ 30/12: còn 0 giờ trống. | tinhGioTrong | TC-M2-05 |
| BR-06 | Chỉ bác sĩ đang hoạt động và được gán dịch vụ mới hiện giờ trống. | 4 bác sĩ, 3 người được gán trám: chỉ 3 người hiện khi chọn trám. | tinhGioTrong | TC-M2-06 |
| BR-07 | Lịch bị ảnh hưởng phải được xác nhận xử lý trước khi lưu thay đổi ca. | Nghỉ 30/12 có 3 lịch hẹn: hiện đủ 3 lịch. | lichBiAnhHuong | TC-M2-07 |
| BR-08 | Không xóa bác sĩ đã có lịch hẹn, chỉ ngừng hoạt động. | Bác sĩ có 1 lịch cũ: chỉ còn nút Ngừng hoạt động. | api bác sĩ | TC-M2-08 |
| BR-09 | Chỉ quản trị viên được sửa lịch làm việc (đề xuất). | Lễ tân gọi API sửa ca: nhận lỗi 403. | kiểm tra quyền | TC-M2-09 |
| BR-10 | Chỉ nhắc lịch Đã xác nhận, trước giờ hẹn 24 giờ (đề xuất). | Hẹn 09:00 ngày 30/12: nhắc lúc 09:00 ngày 29/12. | nhacLich | TC-M3-01 |
| BR-11 | Chatbot không chẩn đoán, chỉ báo đặt thành công khi hệ thống đã xác nhận. | Gửi 1 yêu cầu: báo "Chờ xác nhận", chưa báo "Đã đặt". | `src/lib/ai/*` | TC-M5-01 |
| BR-12 | Mỗi lần đổi hoặc hủy phải lưu người sửa và thời điểm sửa. | Đổi 09:00 sang 10:00: lưu 1 dòng gồm giờ cũ, giờ mới, người sửa. | lịch sử lịch hẹn | TC-M3-02 |
| BR-13 | Khách vãng lai chỉ được xếp vào giờ còn trống, không đẩy khách đã hẹn (đề xuất). | Khách hẹn 09:00, khách vãng lai đến 08:55, trám 60 phút: không xếp vào 09:00. | tinhGioTrong | TC-M3-03 |
| BR-14 | Giá trả lời phải lấy từ bảng giá hiện hành; giá dạng khoảng phải ghi rõ chốt sau khi khám (đề xuất). | Giá giả lập 200.000–400.000đ: trả đủ 2 mức, không tự chọn 1 số. | `src/lib/ai/*` | TC-M5-02 |