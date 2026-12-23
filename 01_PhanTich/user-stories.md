# User Stories

<<<<<<< HEAD
## M1 – Đăng nhập, người dùng, phân quyền, dịch vụ và bảng giá (Trần Thị Trùy Trinh)

**US-M1-01.** Là người dùng có tài khoản, tôi muốn đăng nhập để sử dụng các chức năng theo quyền được cấp.
- AC1: Given tài khoản đang hoạt động, When nhập đúng tên đăng nhập và mật khẩu, Then đăng nhập thành công và chuyển đến giao diện phù hợp với vai trò (REQ-01).
- AC2: Given đang ở màn hình đăng nhập, When bỏ trống tên đăng nhập hoặc mật khẩu, Then báo yêu cầu nhập đầy đủ thông tin và không cho đăng nhập.
- AC3: Given nhập sai tên đăng nhập hoặc mật khẩu, When bấm Đăng nhập, Then hiện "Tên đăng nhập hoặc mật khẩu không chính xác" và từ chối đăng nhập.
- AC4: Given chưa đăng nhập, When truy cập chức năng yêu cầu đăng nhập, Then hệ thống từ chối truy cập, không trả dữ liệu được bảo vệ và không thực hiện thao tác.
- AC5: Given đã đăng nhập nhưng không có quyền, When truy cập hoặc gửi yêu cầu trực tiếp đến chức năng ngoài quyền, Then hệ thống từ chối, không trả dữ liệu và không thay đổi dữ liệu (BR-01, REQ-02).

**US-M1-02.** Là quản trị viên, tôi muốn quản lý tài khoản và phân quyền cho nhân viên để họ chỉ sử dụng các chức năng phù hợp với vai trò.
- AC1: Given quản trị viên mở danh sách tài khoản, Then thấy họ tên, tên đăng nhập, vai trò và trạng thái; không hiển thị mật khẩu (REQ-02).
- AC2: Given thông tin hợp lệ và tên đăng nhập chưa tồn tại, When chọn vai trò và bấm Lưu, Then tài khoản mới xuất hiện trong danh sách đúng thông tin và vai trò.
- AC3: Given bỏ trống trường bắt buộc, nhập sai định dạng hoặc trùng tên đăng nhập với tài khoản khác, When bấm Lưu, Then báo lỗi và không lưu (giữ nguyên tên đăng nhập của chính tài khoản đang sửa không bị xem là trùng).
- AC4: Given tài khoản tồn tại, When cập nhật thông tin hoặc vai trò rồi lưu, Then thông tin mới được cập nhật và quyền mới áp dụng cho các yêu cầu tiếp theo.
- AC5: Given tài khoản nhân viên tồn tại, When khóa hoặc mở khóa, Then tài khoản bị khóa không thể đăng nhập hoặc tiếp tục truy cập; tài khoản mở khóa đăng nhập lại được nếu thông tin hợp lệ.
- AC6: Given người dùng không có quyền quản lý tài khoản, When yêu cầu xem, thêm, sửa, phân quyền hoặc khóa/mở khóa, Then hệ thống từ chối và không thay đổi dữ liệu (BR-01).

**US-M1-03.** Là quản trị viên, tôi muốn quản lý danh mục dịch vụ và bảng giá để nhân viên, bệnh nhân và chatbot tra cứu thông tin.
- AC1: Given quản trị viên mở danh sách dịch vụ và bảng giá, Then thấy mã dịch vụ, tên dịch vụ, đơn giá hiện hành và trạng thái cung cấp (REQ-02).
- AC2: Given nhập đầy đủ thông tin dịch vụ hợp lệ, When bấm Lưu, Then hệ thống tự sinh mã dịch vụ duy nhất và hiển thị dịch vụ mới cùng đơn giá.
- AC3: Given bỏ trống thông tin bắt buộc, nhập đơn giá không phải số hoặc đơn giá âm, When bấm Lưu, Then báo lỗi và không lưu thay đổi.
- AC4: Given dịch vụ đã tồn tại, When chỉnh sửa thông tin hoặc đơn giá hợp lệ rồi lưu, Then cập nhật thông tin mới, giữ nguyên mã dịch vụ và không đổi số tiền của các giao dịch cũ.
- AC5: Given dịch vụ đang cung cấp, When xác nhận ngừng cung cấp, Then chuyển sang trạng thái Ngừng cung cấp, ẩn khỏi danh sách đặt lịch mới; lịch hẹn và hồ sơ cũ vẫn giữ lại.
- AC6: Given người dùng không có quyền quản lý dịch vụ/bảng giá, When yêu cầu thêm, sửa hoặc ngừng cung cấp, Then hệ thống từ chối và không thay đổi dữ liệu (BR-01).
- AC7: Given quản trị viên đã cập nhật giá dịch vụ, When chatbot tra cứu bảng giá, Then trả về đúng mức giá mới đã lưu, không dùng giá cũ (BR-09, REQ-11).
=======
## M1 – Đăng nhập, người dùng, phân quyền, dịch vụ và bảng giá (Trinh)

### US-M1-01. Đăng nhập theo vai trò
Là người dùng có tài khoản, tôi muốn đăng nhập để sử dụng các chức năng theo quyền được cấp.
- **Tham chiếu:** REQ-01, REQ-02; NFR-04
- **AC1:** Given tài khoản đang hoạt động, When nhập đúng tên đăng nhập và mật khẩu, Then đăng nhập thành công và chuyển đến giao diện phù hợp với vai trò.
- **AC2:** Given đang ở màn hình đăng nhập, When bỏ trống tên đăng nhập hoặc mật khẩu, Then hệ thống yêu cầu nhập đầy đủ thông tin và không cho đăng nhập.
- **AC3:** Given đang ở màn hình đăng nhập, When nhập sai tên đăng nhập hoặc mật khẩu, Then hiện `"Tên đăng nhập hoặc mật khẩu không chính xác"` và từ chối đăng nhập.
- **AC4:** Given chưa đăng nhập, When truy cập chức năng yêu cầu đăng nhập, Then hệ thống từ chối truy cập, không trả dữ liệu được bảo vệ và không thực hiện thao tác.
- **AC5:** Given đã đăng nhập nhưng không có quyền sử dụng một chức năng, When truy cập hoặc gửi yêu cầu trực tiếp đến chức năng đó, Then hệ thống từ chối, không trả dữ liệu ngoài quyền và không thay đổi dữ liệu (NFR-04).

### US-M1-02. Quản lý tài khoản và phân quyền
Là quản trị viên, tôi muốn quản lý tài khoản và phân quyền cho nhân viên để họ chỉ sử dụng các chức năng phù hợp với vai trò.
- **Tham chiếu:** REQ-02; NFR-04, NFR-05
- **AC1:** Given quản trị viên có quyền quản lý tài khoản, When mở danh sách tài khoản, Then thấy họ tên, tên đăng nhập, vai trò và trạng thái của từng tài khoản; không hiển thị mật khẩu.
- **AC2:** Given thông tin tài khoản hợp lệ và tên đăng nhập chưa được sử dụng, When quản trị viên chọn vai trò và lưu, Then tài khoản mới xuất hiện trong danh sách với đúng thông tin và vai trò.
- **AC3:** Given quản trị viên đang thêm hoặc sửa tài khoản, When bỏ trống trường bắt buộc, nhập sai định dạng hoặc dùng tên đăng nhập của tài khoản khác, Then hệ thống báo lỗi và không lưu thay đổi (giữ nguyên tên đăng nhập của chính tài khoản đang sửa không bị xem là trùng).
- **AC4:** Given tài khoản tồn tại và quản trị viên có quyền quản lý, When chỉnh sửa thông tin hoặc thay đổi vai trò rồi lưu, Then thông tin mới được cập nhật và quyền mới được áp dụng cho các yêu cầu truy cập tiếp theo.
- **AC5:** Given tài khoản nhân viên tồn tại, When quản trị viên khóa hoặc mở khóa tài khoản, Then trạng thái được cập nhật; tài khoản bị khóa không thể đăng nhập hoặc tiếp tục truy cập chức năng yêu cầu xác thực; tài khoản được mở khóa có thể đăng nhập nếu thông tin hợp lệ.
- **AC6:** Given người dùng không có quyền quản lý tài khoản, When yêu cầu xem, thêm, sửa, phân quyền hoặc khóa/mở khóa tài khoản, Then hệ thống từ chối, không trả thông tin ngoài quyền và không thay đổi dữ liệu (NFR-04).

### US-M1-03. Quản lý danh mục dịch vụ và bảng giá
Là quản trị viên, tôi muốn quản lý danh mục dịch vụ, thời lượng và bảng giá để các module sử dụng thông tin chính xác khi đặt lịch và tra cứu giá.
- **Tham chiếu:** REQ-02; BR-03, BR-14; NFR-04 | **Liên quan:** REQ-06, REQ-07, REQ-11; BR-06
- **AC1:** Given quản trị viên có quyền quản lý dịch vụ, When mở danh sách dịch vụ, Then hệ thống hiển thị mã dịch vụ, tên dịch vụ, thời lượng, giá hiện hành và trạng thái cung cấp.
- **AC2:** Given quản trị viên có quyền quản lý dịch vụ, When nhập đầy đủ thông tin hợp lệ và bấm Lưu, Then hệ thống tự sinh mã dịch vụ duy nhất và hiển thị dịch vụ mới trong danh sách.
- **AC3:** Given quản trị viên đang thêm hoặc sửa dịch vụ, When bỏ trống thông tin bắt buộc, nhập giá không hợp lệ hoặc giá âm, Then hệ thống báo lỗi và không lưu thay đổi.
- **AC4:** Given dịch vụ đã tồn tại, When quản trị viên chỉnh sửa thông tin, thời lượng hoặc giá hợp lệ và bấm Lưu, Then hệ thống cập nhật thông tin, giữ nguyên mã dịch vụ và không thay đổi số tiền của các giao dịch đã ghi nhận trước đó.
- **AC5:** Given dịch vụ đang được cung cấp, When quản trị viên xác nhận ngừng cung cấp, Then dịch vụ không xuất hiện trong danh sách chọn khi đặt lịch mới nhưng dữ liệu lịch sử vẫn được giữ lại.
- **AC6:** Given người dùng không có quyền quản lý dịch vụ và bảng giá, When yêu cầu thêm, sửa hoặc ngừng cung cấp dịch vụ, Then hệ thống từ chối và không thay đổi dữ liệu (NFR-04).
- **AC7:** Given quản trị viên đã cập nhật giá dịch vụ, When chatbot tra cứu bảng giá, Then hệ thống cung cấp đúng giá hiện hành; nếu là giá dạng khoảng, cung cấp đầy đủ giá tối thiểu và tối đa (BR-14).
- **AC8:** Given quản trị viên đang thêm hoặc sửa dịch vụ, When nhập thời lượng 45 phút, Then hệ thống báo lỗi vì thời lượng phải là bội số dương của 30 phút; các giá trị như 30, 60, 90 phút được chấp nhận về thời lượng (BR-03).
- **AC9:** Given quản trị viên chọn giá dạng khoảng, When nhập giá tối thiểu lớn hơn giá tối đa, Then hệ thống báo lỗi và không lưu thay đổi.
>>>>>>> docs/BC1-01-PhanTich

## M2 – Quản lý bác sĩ và lịch làm việc (Trần Cẩm Tú)

**US-M2-01.** Là quản trị viên, tôi muốn thêm, sửa, gán dịch vụ và ngừng hoạt động hồ sơ bác sĩ để hệ thống chỉ hiển thị đúng bác sĩ phù hợp khi xếp lịch.
- AC1: Given 4 bác sĩ và dịch vụ "Trám răng" (60 phút) chỉ gán cho 3 bác sĩ đang hoạt động, When tra cứu khung giờ trống cho dịch vụ này, Then chỉ trả về 3 bác sĩ được gán (BR-06, REQ-04).
- AC2: Given bác sĩ A đã có lịch hẹn cũ, When mở thao tác quản lý hồ sơ bác sĩ A, Then chỉ cho phép chuyển sang "Ngừng hoạt động" (không xóa bản ghi) và ẩn khỏi danh sách nhận lịch mới (BR-08, REQ-03b).
- AC3: Given bỏ trống tên bác sĩ hoặc chọn 0 dịch vụ bắt buộc, When bấm Lưu, Then từ chối lưu và trả về `{ "loi": "<thông báo tiếng Việt>" }` (REQ-03a).

**US-M2-02.** Là quản trị viên, tôi muốn thiết lập ca làm việc lặp theo tuần cho từng bác sĩ để lịch nằm trong giờ mở cửa và không chồng ca.
- AC1: Given giờ mở cửa 08:00–12:00 và 13:30–20:00 (Thứ Hai–Thứ Bảy), When thêm ca 07:00–11:00, Then từ chối lưu và báo ngoài giờ làm việc (BR-01, REQ-05).
- AC2: Given bác sĩ đã có ca 08:00–12:00 ngày Thứ Tư, When thêm ca 11:00–13:00 cùng ngày, Then chặn lưu do chồng thời gian và giữ nguyên ca cũ (BR-02, REQ-05).
- AC3: Given người dùng là Lễ tân, When gọi API sửa ca làm việc, Then trả về lỗi 403 kèm thông báo tiếng Việt (BR-09, REQ-01).

**US-M2-03.** Là bác sĩ, tôi muốn ghi nhận nghỉ phép hoặc đổi ca (theo ngày hoặc khung giờ) và xem lịch hẹn bị ảnh hưởng để tránh bỏ sót bệnh nhân.
- AC1: Given bác sĩ An có ca 08:00–12:00 nhưng nghỉ ngày 30/12, When tính khung giờ trống ngày 30/12, Then trả về 0 giờ trống (BR-05, REQ-06, REQ-07).
- AC2: Given ngày nghỉ 30/12 có 3 lịch hẹn đang Chờ xác nhận hoặc Đã xác nhận, When cập nhật nghỉ/đổi ca, Then hiển thị đủ 3 lịch bị ảnh hưởng và yêu cầu xác nhận trước khi lưu (BR-07, REQ-08).
- AC3: Given ca 08:00–12:00 đã có lịch 09:00–09:30 và dịch vụ "Trám răng" (60 phút), When tính slot trống, Then chỉ hiện các mốc hợp lệ không đè lịch (ví dụ 08:00, 09:30, 10:00, 10:30, 11:00) (BR-03, BR-04, REQ-07).

## M3 – Đặt lịch và nhắc lịch (Vy)

**US-M3-01.** Là bệnh nhân (qua trang đặt lịch / chatbot) hoặc lễ tân, tôi muốn tạo lịch hẹn nhanh (< 45 giây) kèm Email và không trùng lịch bác sĩ để đặt lịch chính xác, không phải chờ lâu.
- AC1: Given khách đã từng khám, When lễ tân nhập SĐT 10 số, Then tên khách, Email (nếu có) và lịch sử hẹn gần nhất tự hiện (REQ-06).
- AC2: Given khách mới hoặc bệnh nhân đặt qua web/chatbot, When nhập SĐT chưa có, họ tên và Email hợp lệ, Then tạo khách mới ngay trong luồng và lưu lịch ở trạng thái "Chờ xác nhận" (REQ-06, BR-05).
- AC3: Given khung giờ nằm ngoài giờ làm việc của bác sĩ, When bấm Lưu, Then báo lỗi rõ ràng và không lưu (BR-02).
- AC4: Given bác sĩ A có lịch 09:00–09:30 ngày 25/12 (khác "Đã hủy"), When đặt lịch chồng lấn (ví dụ 09:20–09:50), Then báo "Bác sĩ đã có lịch trong khung giờ này, vui lòng chọn giờ hoặc bác sĩ khác" và không lưu (BR-03).
- AC5: Given lịch 09:00–09:30 của bác sĩ A đã "Đã hủy", When đặt lịch mới vào 09:00–09:30, Then cho phép đặt bình thường vì không chiếm chỗ (BR-04).
- AC6: Given chưa chọn dịch vụ, bác sĩ hoặc thiếu Email, When bấm Lưu, Then báo lỗi dưới trường thiếu và không lưu (REQ-06).

**US-M3-02.** Là lễ tân, tôi muốn xem lịch hẹn theo bác sĩ và trạng thái, cập nhật trạng thái và xử lý lỗi lưu an toàn để điều phối phòng khám nhanh chóng.
- AC1: Given màn hình Danh sách lịch hẹn, When chọn tab trạng thái hoặc lọc theo 1 trong 4 bác sĩ, Then chỉ hiện lịch hẹn khớp điều kiện.
- AC2: Given lịch ở trạng thái "Chờ xác nhận", When bấm "Xác nhận" và lưu thành công, Then chuyển "Đã xác nhận", ghi lịch sử (ai, lúc nào) và kích hoạt gửi Email xác nhận (BR-05).
- AC3: Given lịch ở trạng thái "Chờ xác nhận", When bấm "Xác nhận" nhưng lưu lỗi, Then giữ nguyên "Chờ xác nhận", báo lỗi rõ ràng và không gửi Email xác nhận (BR-05, BR-11).
- AC4: Given lịch quá giờ hẹn 15 phút mà chưa check-in ("Đã đến"), Then giờ hẹn hiện màu đỏ kèm nhãn "Quá giờ".
- AC5: Given lịch ở trạng thái "Chờ xác nhận" hoặc "Đã xác nhận", When bấm "Hủy lịch", Then bắt buộc nhập lý do trước khi chuyển "Đã hủy" và giải phóng khung giờ (BR-04, BR-05).

**US-M3-03.** Là khách hàng, tôi muốn nhận Email xác nhận và Email nhắc lịch tiếng Việt có dấu để nắm rõ thông tin và không quên hẹn.
- AC1: Given lịch mới tạo ở trạng thái "Chờ xác nhận", When lưu thành công, Then không gửi Email "đã xác nhận" (BR-05).
- AC2: Given lịch chuyển sang "Đã xác nhận" và lưu thành công, When hoàn tất xác nhận, Then tự động gửi Email tiếng Việt có dấu gồm mã lịch `DC-...`, tên bác sĩ, giờ hẹn và link `/tra-cuu` (BR-05, BR-11).
- AC3: Given có lịch hẹn ngày mai, When bấm "Gửi nhắc lịch ngày mai" (hoặc chạy tự động), Then chỉ gửi Email nhắc lịch (mã `DC-...`, bác sĩ, giờ hẹn, `/tra-cuu`) cho lịch "Đã xác nhận" và hiện "Đã gửi Email nhắc lịch cho X khách hàng" (BR-06).

**US-M3-04.** Là khách hàng, tôi muốn tự tra cứu và xác nhận lịch hẹn trên điện thoại bằng mã lịch và 4 số cuối SĐT để không cần gọi lại.
- AC1: Given nhập đúng mã lịch `DC-...` và 4 số cuối SĐT, When bấm Tra cứu, Then hiện "Chào anh/chị <Tên>", bác sĩ, dịch vụ dự kiến, giờ hẹn và trạng thái hiện tại.
- AC2: Given lịch đang "Chờ xác nhận", When bấm "Xác nhận sẽ đến" trên `/tra-cuu` và lưu thành công, Then cập nhật "Đã xác nhận" và báo thành công (BR-05, BR-11).
- AC3: Given sai mã lịch hoặc sai 4 số cuối SĐT, When bấm Tra cứu, Then hiện "Không tìm thấy lịch hẹn với thông tin đã nhập" và không lộ họ tên đầy đủ, Email hay SĐT.

## M5 – Chatbot hỗ trợ đặt lịch và tra cứu bảng giá (Duyên)

**US-M5-01.** Là bệnh nhân, tôi muốn hỏi giá dịch vụ để biết trước chi phí mà không phải gọi điện.
- AC1: Given dịch vụ có trong bảng giá, When hỏi giá, Then trả đúng tên dịch vụ và đơn giá hiện hành (nếu giá dạng khoảng thì ghi rõ chốt sau khi khám).
- AC2: Given dịch vụ không có trong bảng giá, When hỏi giá, Then không tự bịa giá và hướng dẫn liên hệ lễ tân.

**US-M5-02.** Là bệnh nhân, tôi muốn đặt lịch ngay trong khung chat để không phải chờ gọi điện.
- AC1: Given đủ họ tên, SĐT, Email, dịch vụ, bác sĩ và ngày giờ hợp lệ, When gửi yêu cầu, Then lưu lịch "Chờ xác nhận" và báo đang chờ xác nhận (REQ-06, BR-05).
- AC2: Given giờ ngoài lịch làm việc hoặc trùng lịch bác sĩ, When gửi yêu cầu, Then không lưu và gợi ý khung giờ trống khác (BR-02, BR-03).
- AC3: Given hệ thống lưu thất bại, When gửi yêu cầu, Then báo chưa gửi được, không báo đã đặt thành công (BR-11).

**US-M5-03.** Là chủ phòng khám, tôi muốn chatbot không chẩn đoán và biết chuyển lễ tân để không trả lời bừa.
- AC1: Given khách hỏi bị bệnh gì hoặc uống thuốc gì, When gửi câu hỏi, Then không chẩn đoán và đề nghị đặt lịch khám.
- AC2: Given khách báo khó thở, chảy máu không cầm hoặc sưng lan, When gửi tin nhắn, Then khuyên gọi 115 hoặc đến cơ sở y tế ngay.
- AC3: Given khách khiếu nại hoặc chatbot không hiểu, When gửi tin nhắn, Then xin lỗi và chuyển lễ tân.

**US-M5-04.** Là chủ phòng khám, tôi muốn chatbot không tiết lộ thông tin của người khác để bảo vệ bệnh nhân.
- AC1: Given khách đưa SĐT hoặc tên người khác để hỏi lịch hẹn, When gửi yêu cầu, Then từ chối vì lý do bảo mật.
- AC2: Given khách muốn xem lịch của mình, When yêu cầu, Then hướng dẫn vào `/tra-cuu` bằng mã lịch và 4 số cuối SĐT.
