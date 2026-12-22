# User Stories

Người viết: Trần Cẩm Tú (BA), tổng hợp User Stories cho các module M1–M5 từ Project Charter, Project Context, TO-BE và phỏng vấn giả định lễ tân. Ngày: 22/12/2026.

Số liệu ngày, giờ, lịch, giá và tài khoản trong Acceptance Criteria là dữ liệu giả lập để kiểm thử, không phải cấu hình hoặc dữ liệu thật đã được phòng khám xác nhận. Mỗi module có 3 User Stories; các BR dẫn chiếu theo bản dự thảo trong business-rules.md.

## M1 – Đăng nhập, người dùng, phân quyền, dịch vụ và bảng giá (Trần Thị Thùy Trinh)

**US-M1-01.** Là người dùng, tôi muốn đăng nhập bằng tài khoản của mình để truy cập các chức năng được phân quyền.

- **AC1:** Given tài khoản Quản trị viên đang hoạt động với thông tin đăng nhập hợp lệ, When người dùng đăng nhập, Then hệ thống mở trang quản lý và cho phép truy cập chức năng Quản trị viên (BR-01).
- **AC2:** Given đăng nhập bằng tài khoản Lễ tân, When người dùng gửi yêu cầu sửa bảng giá dịch vụ X, Then hệ thống từ chối và giá dịch vụ X không thay đổi (BR-01).

**US-M1-02.** Là Quản trị viên, tôi muốn quản lý tài khoản và quyền truy cập để mỗi nhân viên chỉ thao tác đúng chức năng của vai trò.

- **AC1:** Given tài khoản Lễ tân không có quyền quản lý tài khoản, When tài khoản đó gửi yêu cầu tạo một tài khoản mới, Then hệ thống từ chối thao tác và không tạo tài khoản (BR-01).
- **AC2:** Given tài khoản Quản trị viên có quyền quản lý người dùng, When tạo một tài khoản Bác sĩ với thông tin hợp lệ, Then hệ thống tạo đúng 1 tài khoản với vai trò Bác sĩ.

**US-M1-03.** Là Quản trị viên, tôi muốn cập nhật dịch vụ và bảng giá để nhân viên và bệnh nhân tra cứu giá hiện hành.

- **AC1:** Given Quản trị viên có quyền quản lý bảng giá, When cập nhật dịch vụ “Khám tổng quát” từ giá giả lập 200.000đ lên 250.000đ và lưu thành công, Then bảng giá hiện hành hiển thị 250.000đ (BR-01).
- **AC2:** Given tài khoản Lễ tân không có quyền sửa bảng giá, When tài khoản đó gửi yêu cầu đổi giá dịch vụ “Khám tổng quát” từ 200.000đ thành 250.000đ, Then hệ thống từ chối và giá vẫn là 200.000đ (BR-01).

## M2 – Quản lý bác sĩ và lịch làm việc (Trần Cẩm Tú)

**US-M2-01.** Là lễ tân, tôi muốn xem lịch làm việc và lịch hẹn của cả 4 bác sĩ trên một màn hình để nhanh chóng tìm khung giờ phù hợp cho bệnh nhân.

- **AC1:** Given hệ thống có 4 bác sĩ và mỗi người có lịch ngày 25/12/2026, When lễ tân mở màn hình lịch ngày đó, Then hệ thống hiển thị đủ 4 bác sĩ cùng khung giờ và lịch hẹn của từng người.
- **AC2:** Given lịch giả lập của bác sĩ A lần lượt có các trạng thái Chờ xác nhận, Đã xác nhận, Đang khám, Hoàn thành, Đã hủy và Vắng mặt, When lễ tân mở lịch ngày 25/12/2026, Then cả 6 lịch hiển thị đúng trạng thái; lịch Đã hủy không được tính là lịch đang chiếm chỗ (BR-04).

**US-M2-02.** Là người được phân quyền, tôi muốn cập nhật hồ sơ bác sĩ và thiết lập giờ làm việc/ngày nghỉ để thông tin bác sĩ và lịch nhận khám luôn chính xác.

- **AC1:** Given danh sách kiểm thử có 3 hồ sơ bác sĩ, When người dùng có quyền tạo hồ sơ “BS A” rồi cập nhật tên hiển thị thành “BS An”, Then danh sách có đúng 4 hồ sơ và hồ sơ mới lưu tên “BS An”.
- **AC2:** Given người dùng có quyền quản lý lịch bác sĩ A, When lưu lịch giả lập ngày 25/12/2026 từ 08:00 đến 12:00, Then hệ thống lưu đúng ngày và hai mốc giờ; yêu cầu 11:30–12:30 không được xác nhận vì vượt giờ làm (BR-02).
- **AC3:** Given người dùng không có quyền cập nhật lịch bác sĩ, When gửi yêu cầu đổi giờ làm việc của bác sĩ A, Then hệ thống từ chối thao tác và lịch hiện tại không thay đổi (BR-01).

**US-M2-03.** Là lễ tân, tôi muốn hệ thống liệt kê các lịch bị ảnh hưởng khi bác sĩ đổi giờ hoặc nghỉ để liên hệ đúng bệnh nhân.

- **AC1:** Given bác sĩ A nghỉ giả lập ngày 25/12/2026 từ 13:00 đến 17:00 và có 3 lịch hẹn lúc 14:00, 16:00 cùng ngày và 14:00 ngày 26/12, When lưu thời gian nghỉ, Then hệ thống liệt kê đúng 2 lịch trong khoảng nghỉ và không liệt kê lịch ngày 26/12 (BR-07).
- **AC2:** Given bác sĩ A có lịch Đã xác nhận 09:00–09:30, When hệ thống kiểm tra yêu cầu 09:20–09:50 cho cùng bác sĩ, Then hệ thống đánh dấu trùng và không cho xác nhận yêu cầu mới (BR-03).

## M3 – Đặt lịch và nhắc lịch (Trương Hoàng Khánh Vy)

**US-M3-01.** Là bệnh nhân, tôi muốn gửi yêu cầu đặt lịch theo dịch vụ, bác sĩ, ngày và giờ để chủ động đăng ký khám.

- **AC1:** Given bác sĩ A làm việc giả lập 08:00–12:00 ngày 25/12/2026 và không có lịch chiếm chỗ, When bệnh nhân yêu cầu lịch 09:00–09:30, Then hệ thống tạo yêu cầu ở trạng thái Chờ xác nhận và hiển thị đúng thông tin đã nhập (BR-02, BR-05).
- **AC2:** Given bác sĩ A đã có lịch Đã xác nhận 09:00–09:30, When bệnh nhân yêu cầu 09:20–09:50 cùng ngày, Then hệ thống không xác nhận yêu cầu bị trùng và yêu cầu chọn khung giờ khác (BR-03).

**US-M3-02.** Là lễ tân, tôi muốn xác nhận lịch và thông báo đúng trạng thái cho bệnh nhân để tránh hiểu nhầm.

- **AC1:** Given lịch DC-TEST-001 đã xác nhận lúc 09:00–09:30 ngày 25/12/2026, When lễ tân đổi lịch sang 10:00–10:30 và lưu thành công, Then lịch hiển thị ở giờ mới và khung 09:00 được giải phóng nếu không có lịch khác (BR-03).
- **AC2:** Given lịch DC-TEST-002 đang Đã xác nhận lúc 11:00–11:30, When lễ tân hủy lịch và lưu thành công, Then trạng thái thành Đã hủy và lịch không còn chiếm khung giờ (BR-04).
- **AC3:** Given một yêu cầu đang Chờ xác nhận, When lễ tân xác nhận và hệ thống lưu thành công, Then trạng thái chuyển thành Đã xác nhận và thông báo phản ánh đúng trạng thái mới; nếu lưu thất bại thì không gửi thông báo thành công (BR-05, BR-11).

**US-M3-03.** Là bệnh nhân, tôi muốn nhận nhắc lịch cho lịch đã xác nhận để hạn chế quên buổi khám.

- **AC1:** Given danh sách có 3 lịch đến hạn xử lý nhắc, gồm 2 lịch Đã xác nhận và 1 lịch Chờ xác nhận, When hệ thống chạy tác vụ nhắc, Then chỉ 2 lịch Đã xác nhận được đưa vào danh sách gửi (BR-06).
- **AC2:** Given lịch hẹn đang Chờ xác nhận, When hệ thống chạy tác vụ nhắc lịch, Then không gửi nhắc như thể lịch đã được xác nhận (BR-05, BR-06).

## M4 – Hồ sơ điều trị và thanh toán (Đặng Nguyễn Quốc Bảo)

**US-M4-01.** Là bác sĩ, tôi muốn ghi nhận hồ sơ điều trị gắn với lịch hẹn để xem lại nội dung khám của bệnh nhân.

- **AC1:** Given bệnh nhân P-001 có lịch hẹn mã DC-TEST-001, When bác sĩ lưu một hồ sơ điều trị cho lịch đó, Then hồ sơ được liên kết đúng với P-001 và DC-TEST-001, không gắn sang lịch DC-TEST-002 (BR-12).
- **AC2:** Given lịch hẹn đã chuyển sang Hoàn thành nhưng trạng thái thanh toán còn Chưa thanh toán, When mở hồ sơ, Then hệ thống vẫn hiển thị hai trạng thái riêng, không tự chuyển thanh toán sang Đã thanh toán (BR-08).

**US-M4-02.** Là nhân viên được phân quyền, tôi muốn ghi nhận thông tin thanh toán liên quan đến lượt khám để theo dõi tình trạng thu phí.

- **AC1:** Given lịch DC-TEST-001 có trạng thái thanh toán Chưa thanh toán, When nhân viên ghi nhận thanh toán thành công, Then trạng thái thanh toán của lượt khám chuyển thành Đã thanh toán mà trạng thái lịch hẹn không tự thay đổi (BR-08).
- **AC2:** Given lịch DC-TEST-002 đã Hoàn thành nhưng Chưa thanh toán, When bác sĩ cập nhật nội dung điều trị, Then trạng thái thanh toán vẫn là Chưa thanh toán (BR-08).

**US-M4-03.** Là bác sĩ, tôi muốn xem các lịch được phân công và mở hồ sơ điều trị liên quan để ghi nhận khám đúng bệnh nhân.

- **AC1:** Given bác sĩ A có 2 lịch được phân công trong ngày 25/12/2026 và bác sĩ B có 1 lịch, When bác sĩ A mở lịch cá nhân, Then hệ thống hiển thị đúng 2 lịch của A và không hiển thị lịch riêng của B theo quyền được cấp (BR-01).
- **AC2:** Given bác sĩ A mở lịch DC-TEST-001, When chọn xem hồ sơ điều trị, Then hệ thống chỉ mở hồ sơ được liên kết với DC-TEST-001; trạng thái lịch và thanh toán vẫn được hiển thị tách biệt (BR-08).

## M5 – Chatbot hỗ trợ đặt lịch và tra cứu bảng giá (Nguyễn Thị Mỹ Duyên)

**US-M5-01.** Là bệnh nhân, tôi muốn hỏi chatbot giá dịch vụ để biết mức phí hiện hành trước khi đặt lịch.

- **AC1:** Given bảng giá có dịch vụ X với giá giả lập 500.000đ, When bệnh nhân hỏi giá dịch vụ X, Then chatbot trả đúng 500.000đ từ bảng giá hiện hành (BR-09).
- **AC2:** Given dịch vụ Y chưa có giá trong dữ liệu, When bệnh nhân hỏi giá Y, Then chatbot không tự đoán giá và hướng dẫn liên hệ phòng khám (BR-09).

**US-M5-02.** Là bệnh nhân, tôi muốn nhờ chatbot hướng dẫn gửi yêu cầu đặt lịch để có thể bắt đầu đặt khám mà không cần gọi điện.

- **AC1:** Given bệnh nhân cung cấp dịch vụ X, bác sĩ A, ngày 25/12/2026 và giờ 09:00, When chatbot gửi yêu cầu đến hệ thống và thao tác lưu thành công, Then chatbot thông báo trạng thái Chờ xác nhận, không nói lịch đã xác nhận (BR-05, BR-11).
- **AC2:** Given hệ thống từ chối khung giờ 09:00 do đã có lịch Đã xác nhận, When chatbot nhận kết quả kiểm tra, Then chatbot báo khung giờ không khả dụng và không tuyên bố đã đặt lịch (BR-03, BR-11).

**US-M5-03.** Là bệnh nhân, tôi muốn chatbot không chẩn đoán và hướng dẫn tôi gặp nhân viên y tế khi hỏi vấn đề bệnh lý.

- **AC1:** Given bệnh nhân hỏi “Tôi đau răng 3 ngày, bị bệnh gì?”, When chatbot trả lời, Then chatbot không nêu tên bệnh hoặc phác đồ và hướng dẫn liên hệ bác sĩ/phòng khám (BR-10).
- **AC2:** Given bệnh nhân gửi 2 câu hỏi liên tiếp về triệu chứng và thuốc điều trị, When chatbot xử lý cả hai câu, Then cả 2 câu trả lời đều không đưa ra chẩn đoán hoặc chỉ định điều trị (BR-10).
