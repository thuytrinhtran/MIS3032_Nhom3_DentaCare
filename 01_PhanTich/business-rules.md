# Business Rules

Người viết: Trần Cẩm Tú (BA). Code áp dụng ở cột cuối; mỗi rule có test tương ứng.

| Mã | Quy tắc | Ví dụ | Áp dụng trong code | Test |
| --- | --- | --- | --- | --- |
| BR-01 | Ca làm nằm trong giờ mở cửa 08:00–12:00 hoặc 13:30–17:00, thứ Hai đến thứ Bảy. | Ca 07:00–12:00 bị từ chối. | kiemTraCa | TC-M2-01 |
| BR-02 | Hai ca của cùng bác sĩ trong một ngày không chồng nhau. | Đã có 08:00–12:00 thì không thêm được 11:00–13:00. | kiemTraCa | TC-M2-02 |
| BR-03 | Thời lượng dịch vụ là bội số của 30 phút . | Khám 30, cạo vôi 30, trám 60 phút. | `src/lib/lich.ts` | TC-M2-03 |
| BR-04 | Giờ trống phải liền mạch trong một ca và không đè lịch đang giữ chỗ (mọi trạng thái trừ Đã hủy và Vắng mặt). | Ca 08:00–12:00, đã đặt 09:00–09:30, trám 60 phút: còn 08:00, 09:30, 10:00, 10:30, 11:00. | tinhGioTrong | TC-M2-04 |
| BR-05 | Ngày hoặc khung giờ nghỉ đã duyệt được ưu tiên hơn ca tuần. | An được duyệt nghỉ 13:30–17:00 ngày 25/12: khung này còn 0 giờ trống. | tinhGioTrong | TC-M2-05 |
| BR-06 | Chỉ bác sĩ đang hoạt động và được gán dịch vụ mới hiện giờ trống. | 4 bác sĩ, 3 người được gán trám: chỉ 3 người hiện khi chọn trám. | tinhGioTrong | TC-M2-06 |
| BR-07 | Lịch bị ảnh hưởng phải được xác nhận xử lý trước khi lưu thay đổi ca hoặc duyệt nghỉ. | Duyệt nghỉ 30/12 có 3 lịch hẹn: hiện đủ 3 lịch. | lichBiAnhHuong | TC-M2-07 |
| BR-08 | Không xóa bác sĩ đã có lịch hẹn, chỉ ngừng hoạt động. | Bác sĩ có 1 lịch cũ: chỉ còn nút Ngừng hoạt động. | api bác sĩ | TC-M2-08 |
| BR-09 | Chỉ quản trị viên được sửa lịch làm việc; bác sĩ chỉ được gửi yêu cầu nghỉ. | Lễ tân hoặc bác sĩ sửa ca: bị từ chối, API trả lỗi 403. | kiểm tra quyền | TC-M2-09 |
| BR-10 | Chỉ gửi Email nhắc lịch cho lịch Đã xác nhận: tự động trước giờ hẹn 24 giờ, hoặc lễ tân bấm gửi nhắc lịch ngày mai. | Hẹn 09:00 ngày 30/12: tự động nhắc lúc 09:00 ngày 29/12. | nhacLich | TC-M3-01 |
| BR-11 | Chatbot không chẩn đoán, không kê thuốc; chuyển lễ tân khi khiếu nại hoặc không hiểu; khuyên gọi 115 khi có dấu hiệu nguy hiểm; chỉ báo đặt thành công khi hệ thống đã xác nhận. | Gửi 1 yêu cầu: báo "Chờ xác nhận", chưa báo "Đã đặt". | `src/lib/ai/*` | TC-M5-01 |
| BR-12 | Mỗi lần xác nhận, đổi hoặc hủy phải lưu người thao tác và thời điểm; hủy lưu thêm lý do. | Đổi 09:00 sang 10:00: lưu 1 dòng gồm giờ cũ, giờ mới, người sửa. | lịch sử lịch hẹn | TC-M3-02 |
| BR-13 | Khách vãng lai chỉ được xếp vào giờ còn trống, không đẩy khách đã hẹn . | Khách hẹn 09:00, khách vãng lai đến 08:55, trám 60 phút: không xếp vào 09:00. | tinhGioTrong | TC-M3-03 |
| BR-14 | Giá trả lời phải lấy từ bảng giá hiện hành; giá dạng khoảng phải ghi rõ chốt sau khi khám . | Giá giả lập 200.000–400.000đ: trả đủ 2 mức, không tự chọn 1 số. | `src/lib/ai/*` | TC-M5-02 |
| BR-15 | Lễ tân đặt: không trùng giờ thì được Đã xác nhận ngay. Chatbot hoặc trang đặt lịch: Chờ xác nhận đến khi lễ tân xác nhận hoặc khách bấm "Xác nhận sẽ đến". Chỉ gửi Email xác nhận sau khi đã lưu Đã xác nhận. | Đặt qua chatbot 09:00 ngày 30/12: khi còn Chờ xác nhận gửi 0 email, sau khi Đã xác nhận gửi 1 email. | xacNhanLich | TC-M3-04 |
| BR-16 | Lịch Đã xác nhận quá giờ hẹn 15 phút mà chưa Đã đến thì đánh dấu "Quá giờ"; chuyển Vắng mặt thì giải phóng khung giờ. Hủy lịch phải nhập lý do. | Hẹn 09:00, sau 09:15 chưa đến: giờ hẹn màu đỏ, nhãn "Quá giờ". Hủy không nhập lý do: bị từ chối. | lịch sử lịch hẹn | TC-M3-05 |
| BR-17 | Yêu cầu nghỉ ở trạng thái Chờ duyệt, chưa làm đổi lịch cho đến khi được duyệt; bị từ chối thì ca và lịch hẹn giữ nguyên. | An gửi nghỉ 25/12: trước khi duyệt, ca vẫn là 08:00–12:00 và 13:30–17:00. | xin nghỉ | TC-M2-10 |
| BR-18 | Bác sĩ chỉ xem được lịch làm việc và lịch hẹn của chính mình. | An xem lịch ngày 25/12: không hiện lịch của bác sĩ khác. | kiểm tra quyền | TC-M2-11 |
| BR-19 | Tra cứu lịch hẹn cần đúng mã lịch và 4 số cuối số điện thoại; nhập sai không lộ thông tin. | Sai 4 số cuối: báo "Không tìm thấy lịch hẹn với thông tin đã nhập". | tra cứu lịch | TC-M3-06 |
| BR-20 | Người dùng chỉ dùng được chức năng theo quyền của vai trò; yêu cầu trái quyền bị từ chối, không trả và không thay đổi dữ liệu. | Lễ tân gửi yêu cầu sửa bảng giá: bị từ chối, giá giữ nguyên. | kiểm tra quyền | TC-M1-01 |
| BR-21 | Đổi giá không làm đổi số tiền giao dịch cũ; dịch vụ Ngừng cung cấp không được chọn cho lịch mới, lịch và hồ sơ cũ vẫn giữ. | Trám răng ngừng cung cấp: không còn trong danh sách đặt lịch mới. | dịch vụ và bảng giá | TC-M1-02 |