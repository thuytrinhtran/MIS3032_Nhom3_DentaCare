# Business Rules

Người viết: Trần Cẩm Tú (BA).

| Mã | Quy tắc | Ví dụ | Áp dụng trong code | Test |
| --- | --- | --- | --- | --- |
| BR-01 | Ca làm nằm trong giờ mở cửa 08:00–12:00 hoặc 13:30–17:00, thứ Hai đến thứ Bảy. | Ca 07:00–12:00 bị từ chối. |||
| BR-02 | Hai ca của cùng bác sĩ trong một ngày không chồng nhau. | Đã có 08:00–12:00 thì không thêm được 11:00–13:00. |||
| BR-03 | Thời lượng dịch vụ là bội số của 30 phút . | Khám 30, cạo vôi 30, trám 60 phút. |||
| BR-04 | Giờ trống phải liền mạch trong một ca và không đè lịch đang giữ chỗ (mọi trạng thái trừ Đã hủy và Vắng mặt). | Ca 08:00–12:00, đã đặt 09:00–09:30, trám 60 phút: còn 08:00, 09:30, 10:00, 10:30, 11:00. |||
| BR-05 | Ngày hoặc khung giờ nghỉ đã duyệt được ưu tiên hơn ca tuần. | An được duyệt nghỉ 13:30–17:00 ngày 25/12: khung này còn 0 giờ trống. |||
| BR-06 | Chỉ bác sĩ đang hoạt động và được gán dịch vụ mới hiện giờ trống. | 4 bác sĩ, 3 người được gán trám: chỉ 3 người hiện khi chọn trám. |||
| BR-07 | Lịch bị ảnh hưởng phải được xác nhận xử lý trước khi lưu thay đổi ca hoặc duyệt nghỉ. | Duyệt nghỉ 30/12 có 3 lịch hẹn: hiện đủ 3 lịch. |||
| BR-08 | Không xóa bác sĩ đã có lịch hẹn, chỉ ngừng hoạt động. | Bác sĩ có 1 lịch cũ: chỉ còn nút Ngừng hoạt động. |||
| BR-09 | Chỉ quản trị viên được sửa lịch làm việc; bác sĩ chỉ được gửi yêu cầu nghỉ. | Lễ tân hoặc bác sĩ sửa ca: bị từ chối, API trả lỗi 403. |||
| BR-10 | Chỉ gửi Email nhắc lịch cho lịch Đã xác nhận: tự động trước giờ hẹn 24 giờ, hoặc lễ tân bấm gửi nhắc lịch ngày mai. | Hẹn 09:00 ngày 30/12: tự động nhắc lúc 09:00 ngày 29/12. |||
| BR-11 | Chatbot không chẩn đoán, không kê thuốc; chuyển lễ tân khi khiếu nại hoặc không hiểu; khuyên gọi 115 khi có dấu hiệu nguy hiểm; chỉ báo đặt thành công khi hệ thống đã xác nhận. | Gửi 1 yêu cầu: báo "Chờ xác nhận", chưa báo "Đã đặt". |||
| BR-12 | Mỗi lần xác nhận, đổi hoặc hủy phải lưu người thao tác và thời điểm; hủy lưu thêm lý do. | Đổi 09:00 sang 10:00: lưu 1 dòng gồm giờ cũ, giờ mới, người sửa. |||
| BR-13 | Khách vãng lai chỉ được xếp vào giờ còn trống, không đẩy khách đã hẹn . | Khách hẹn 09:00, khách vãng lai đến 08:55, trám 60 phút: không xếp vào 09:00. |||
| BR-14 | Giá trả lời phải lấy từ bảng giá hiện hành; giá dạng khoảng phải ghi rõ chốt sau khi khám . | Giá giả lập 200.000–400.000đ: trả đủ 2 mức, không tự chọn 1 số. |||
| BR-15 | Lễ tân đặt: không trùng giờ thì được Đã xác nhận ngay. Chatbot: chuyển thông tin cho lễ tân để nhập đặt lịch, giữ Chờ xác nhận đến khi lễ tân bấm. Chỉ gửi Email xác nhận sau khi đã lưu Đã xác nhận. | Bệnh nhân gửi thông tin qua chatbot lúc 09:00 ngày 30/12: khi còn Chờ xác nhận gửi 0 email, lễ tân lấy thông tin tạo lịch và đồng ý thì lưu Đã xác nhận và gửi 1 email. |||
| BR-16 | Lịch Đã xác nhận quá giờ hẹn 15 phút mà chưa Đã đến thì đánh dấu "Quá giờ"; chuyển Vắng mặt thì giải phóng khung giờ. Hủy lịch phải nhập lý do. | Hẹn 09:00, sau 09:15 chưa đến: giờ hẹn màu đỏ, nhãn "Quá giờ". Hủy không nhập lý do: bị từ chối. |||
| BR-17 | Yêu cầu nghỉ ở trạng thái Chờ duyệt, chưa làm đổi lịch cho đến khi được duyệt; bị từ chối thì ca và lịch hẹn giữ nguyên. | An gửi nghỉ 25/12: trước khi duyệt, ca vẫn là 08:00–12:00 và 13:30–17:00. |||
| BR-18 | Bác sĩ chỉ xem được lịch làm việc và lịch hẹn của chính mình. | An xem lịch ngày 25/12: không hiện lịch của bác sĩ khác. |||
| BR-19 | Tra cứu lịch hẹn cần đúng mã lịch và 4 số cuối số điện thoại; nhập sai không lộ thông tin. | Sai 4 số cuối: báo "Không tìm thấy lịch hẹn với thông tin đã nhập". |||
| BR-20 | Người dùng chỉ dùng được chức năng theo quyền của vai trò; yêu cầu trái quyền bị từ chối, không trả và không thay đổi dữ liệu. | Lễ tân gửi yêu cầu sửa bảng giá: bị từ chối, giá giữ nguyên. |||
| BR-21 | Đổi giá không làm đổi số tiền giao dịch cũ; dịch vụ Ngừng cung cấp không được chọn cho lịch mới, lịch và hồ sơ cũ vẫn giữ. | Trám răng ngừng cung cấp: không còn trong danh sách đặt lịch mới. |||
