# User Stories

## M1 – Đăng nhập, người dùng, phân quyền, dịch vụ và bảng giá (Trần Thị Trùy Trinh)

**US-M1-01.** Là người dùng có tài khoản, tôi muốn đăng nhập để sử dụng các chức năng theo quyền được cấp.
- AC1: Given tài khoản đang hoạt động, When nhập đúng tên đăng nhập và mật khẩu, Then đăng nhập thành công và chuyển đến giao diện phù hợp với vai trò (REQ-01).
- AC2: Given đang ở màn hình đăng nhập, When bỏ trống tên đăng nhập hoặc mật khẩu, Then báo yêu cầu nhập đầy đủ thông tin và không cho đăng nhập (REQ-01).
- AC3: Given nhập sai tên đăng nhập hoặc mật khẩu, When bấm Đăng nhập, Then hiện "Tên đăng nhập hoặc mật khẩu không chính xác" và từ chối đăng nhập (REQ-01).
- AC4: Given chưa đăng nhập, When truy cập chức năng yêu cầu đăng nhập, Then hệ thống từ chối truy cập, không trả dữ liệu được bảo vệ và không thực hiện thao tác (REQ-01, BR-20).
- AC5: Given đã đăng nhập nhưng không có quyền, When truy cập hoặc gửi yêu cầu trực tiếp đến chức năng ngoài quyền, Then hệ thống từ chối, không trả dữ liệu và không thay đổi dữ liệu (REQ-01, BR-20).

**US-M1-02.** Là quản trị viên, tôi muốn quản lý tài khoản và phân quyền cho nhân viên để họ chỉ sử dụng các chức năng phù hợp với vai trò.
- AC1: Given quản trị viên mở danh sách tài khoản, Then thấy họ tên, tên đăng nhập, vai trò và trạng thái; không hiển thị mật khẩu (REQ-02).
- AC2: Given thông tin hợp lệ và tên đăng nhập chưa tồn tại, When chọn vai trò và bấm Lưu, Then tài khoản mới xuất hiện trong danh sách đúng thông tin và vai trò (REQ-02).
- AC3: Given bỏ trống trường bắt buộc, nhập sai định dạng hoặc trùng tên đăng nhập với tài khoản khác, When bấm Lưu, Then báo lỗi và không lưu (giữ nguyên tên đăng nhập của chính tài khoản đang sửa không bị xem là trùng) (REQ-02).
- AC4: Given tài khoản tồn tại, When cập nhật thông tin hoặc vai trò rồi lưu, Then thông tin mới được cập nhật và quyền mới áp dụng cho các yêu cầu tiếp theo (REQ-02, BR-20).
- AC5: Given tài khoản nhân viên tồn tại, When khóa hoặc mở khóa, Then tài khoản bị khóa không thể đăng nhập hoặc tiếp tục truy cập; tài khoản mở khóa đăng nhập lại được nếu thông tin hợp lệ (REQ-02).
- AC6: Given người dùng không có quyền quản lý tài khoản, When yêu cầu xem, thêm, sửa, phân quyền hoặc khóa/mở khóa, Then hệ thống từ chối và không thay đổi dữ liệu (REQ-02, BR-20).

**US-M1-03.** Là quản trị viên, tôi muốn quản lý danh mục dịch vụ và bảng giá để nhân viên, bệnh nhân và chatbot tra cứu thông tin.
- AC1: Given quản trị viên mở danh sách dịch vụ và bảng giá, Then thấy mã dịch vụ, tên dịch vụ, đơn giá hiện hành và trạng thái cung cấp (REQ-02).
- AC2: Given nhập đầy đủ thông tin dịch vụ hợp lệ, When bấm Lưu, Then hệ thống tự sinh mã dịch vụ duy nhất và hiển thị dịch vụ mới cùng đơn giá (REQ-02).
- AC3: Given bỏ trống thông tin bắt buộc, nhập đơn giá không phải số hoặc đơn giá âm, When bấm Lưu, Then báo lỗi và không lưu thay đổi (REQ-02).
- AC4: Given dịch vụ đã tồn tại, When chỉnh sửa thông tin hoặc đơn giá hợp lệ rồi lưu, Then cập nhật thông tin mới, giữ nguyên mã dịch vụ và không đổi số tiền của các giao dịch cũ (REQ-02, BR-21).
- AC5: Given dịch vụ đang cung cấp, When xác nhận ngừng cung cấp, Then chuyển sang trạng thái Ngừng cung cấp, ẩn khỏi danh sách đặt lịch mới; lịch hẹn và hồ sơ cũ vẫn giữ lại (REQ-02, BR-21).
- AC6: Given người dùng không có quyền quản lý dịch vụ/bảng giá, When yêu cầu thêm, sửa hoặc ngừng cung cấp, Then hệ thống từ chối và không thay đổi dữ liệu (REQ-02, BR-20).
- AC7: Given quản trị viên đã cập nhật giá dịch vụ, When chatbot tra cứu bảng giá, Then trả về đúng mức giá mới đã lưu, không dùng giá cũ (REQ-02, REQ-11, BR-14).

## M2 – Quản lý bác sĩ và lịch làm việc (Trần Cẩm Tú)

**US-M2-01.** Là quản trị viên, tôi muốn quản lý thông tin cơ bản và trạng thái làm việc của 4 bác sĩ, để dữ liệu bác sĩ luôn đầy đủ, chính xác và không làm mất lịch sử lịch hẹn cũ.
- **AC1:** Given hệ thống có danh sách 4 bác sĩ, When quản trị viên thêm mới hoặc cập nhật thông tin bác sĩ (họ tên, số điện thoại, chuyên môn nếu có, trạng thái làm việc "Đang làm việc" / "Ngừng hoạt động") và lưu hợp lệ, Then hệ thống lưu và hiển thị đúng thông tin đã nhập trên danh sách bác sĩ (REQ-03).
- **AC2:** Given bác sĩ A đã từng có lịch hẹn trong hệ thống, When quản trị viên thực hiện thao tác ngừng hoạt động bác sĩ A, Then hệ thống không xóa vĩnh viễn hồ sơ bác sĩ A mà chỉ chuyển trạng thái làm việc sang "Ngừng hoạt động", đồng thời bảo toàn lịch sử lịch hẹn cũ (REQ-03, BR-08).

**US-M2-02.** Là bác sĩ, tôi muốn xem lịch làm việc cá nhân theo ngày/tuần, bao gồm các khung giờ làm việc, ngày nghỉ và lịch hẹn của mình, để chủ động sắp xếp thời gian và chuẩn bị cho các lịch khám.
- **AC1:** Given bác sĩ A có lịch làm việc ngày 25/12/2026 (08:00–12:00 và 13:30–17:00), trong đó có 2 lịch hẹn lúc 09:00 và 14:00, When bác sĩ A xem lịch cá nhân ngày 25/12/2026, Then hệ thống hiển thị đúng 2 khung giờ làm việc và 2 lịch hẹn của bác sĩ A kèm trạng thái, không hiển thị lịch hẹn của các bác sĩ khác (REQ-14, BR-18).
- **AC2:** Given bác sĩ A có lịch làm việc ngày 28, 29 và 31/12/2026, đồng thời đã được quản trị viên ghi nhận nghỉ ngày 30/12/2026, When bác sĩ A xem lịch tuần từ 28/12/2026 đến 02/01/2027, Then hệ thống hiển thị lịch làm việc của 3 ngày 28, 29, 31/12 và ngày 30/12 có trạng thái "Nghỉ" (REQ-14, BR-05).
- **AC3:** Given bác sĩ A đăng nhập bằng tài khoản có vai trò Bác sĩ và đang có lịch làm việc ngày 25/12/2026 (08:00–12:00), When bác sĩ A thực hiện thao tác chỉnh sửa trực tiếp khung giờ làm việc của mình, Then hệ thống từ chối thao tác và thông báo không có quyền chỉnh sửa lịch làm việc (REQ-14, BR-09).

**US-M2-03.** Là bác sĩ, tôi muốn gửi yêu cầu báo nghỉ (nghỉ cả ngày hoặc theo khung giờ) và theo dõi trạng thái xử lý, để quản trị viên nắm được thông tin và kịp thời sắp xếp lại lịch làm việc, lịch hẹn.
- **AC1:** Given bác sĩ A có lịch làm việc ngày 25/12/2026 (08:00–12:00 và 13:30–17:00), When bác sĩ A gửi yêu cầu nghỉ cả ngày hoặc nghỉ theo khung giờ 13:30–17:00 kèm lý do (nếu có), Then hệ thống ghi nhận yêu cầu ở trạng thái "Chờ duyệt", đồng thời lịch làm việc hiện tại chưa thay đổi (REQ-04, BR-17).
- **AC2:** Given bác sĩ A đã gửi yêu cầu nghỉ ngày 25/12/2026 ở trạng thái "Chờ duyệt", When bác sĩ A xem danh sách yêu cầu báo nghỉ của mình, Then hệ thống hiển thị đúng ngày nghỉ, phạm vi nghỉ, lý do (nếu có) và trạng thái "Chờ duyệt" (REQ-04, BR-17).
- **AC3:** Given yêu cầu nghỉ ngày 25/12/2026 của bác sĩ A đang ở trạng thái "Chờ duyệt", When quản trị viên từ chối yêu cầu, Then hệ thống cập nhật trạng thái yêu cầu thành "Từ chối", giữ nguyên lịch làm việc và các lịch hẹn hiện tại của bác sĩ A (REQ-04, BR-17).

## M3 – Đặt lịch và nhắc lịch (Vy)

**US-M3-01.** Là bệnh nhân (qua trang đặt lịch / chatbot) hoặc lễ tân, tôi muốn tạo lịch hẹn nhanh (< 45 giây) kèm Email và không trùng lịch bác sĩ để đặt lịch chính xác, không phải chờ lâu.
- AC1: Given khách đã từng khám, When lễ tân nhập SĐT 10 số, Then tên khách, Email (nếu có) và lịch sử hẹn gần nhất tự hiện (REQ-06).
- AC2: Given khách mới hoặc bệnh nhân đặt qua web/chatbot, When nhập SĐT chưa có, họ tên và Email hợp lệ, Then tạo khách mới ngay trong luồng và lưu lịch ở trạng thái "Chờ xác nhận" (REQ-06, BR-15).
- AC3: Given khung giờ nằm ngoài giờ làm việc của bác sĩ, When bấm Lưu, Then báo lỗi rõ ràng và không lưu (REQ-07, BR-01, BR-05).
- AC4: Given bác sĩ A có lịch 09:00–09:30 ngày 25/12 (khác "Đã hủy"), When đặt lịch chồng lấn (ví dụ 09:20–09:50), Then báo "Bác sĩ đã có lịch trong khung giờ này, vui lòng chọn giờ hoặc bác sĩ khác" và không lưu (REQ-07, BR-04).
- AC5: Given lịch 09:00–09:30 của bác sĩ A đã "Đã hủy", When đặt lịch mới vào 09:00–09:30, Then cho phép đặt bình thường vì không chiếm chỗ (REQ-07, BR-04).
- AC6: Given chưa chọn dịch vụ, bác sĩ hoặc thiếu Email, When bấm Lưu, Then báo lỗi dưới trường thiếu và không lưu (REQ-06).

**US-M3-02.** Là lễ tân, tôi muốn xem lịch hẹn theo bác sĩ và trạng thái, cập nhật trạng thái và xử lý lỗi lưu an toàn để điều phối phòng khám nhanh chóng.
- AC1: Given màn hình Danh sách lịch hẹn, When chọn tab trạng thái hoặc lọc theo 1 trong 4 bác sĩ, Then chỉ hiện lịch hẹn khớp điều kiện (REQ-05).
- AC2: Given lịch ở trạng thái "Chờ xác nhận", When bấm "Xác nhận" và lưu thành công, Then chuyển "Đã xác nhận", ghi lịch sử (ai, lúc nào) và kích hoạt gửi Email xác nhận (REQ-08, BR-12, BR-15).
- AC3: Given lịch ở trạng thái "Chờ xác nhận", When bấm "Xác nhận" nhưng lưu lỗi, Then giữ nguyên "Chờ xác nhận", báo lỗi rõ ràng và không gửi Email xác nhận (REQ-08, NFR-06, BR-15).
- AC4: Given lịch quá giờ hẹn 15 phút mà chưa check-in ("Đã đến"), Then giờ hẹn hiện màu đỏ kèm nhãn "Quá giờ" (REQ-08, BR-16).
- AC5: Given lịch ở trạng thái "Chờ xác nhận" hoặc "Đã xác nhận", When bấm "Hủy lịch", Then bắt buộc nhập lý do trước khi chuyển "Đã hủy" và giải phóng khung giờ (REQ-08, BR-04, BR-12, BR-16).

**US-M3-03.** Là khách hàng, tôi muốn nhận Email xác nhận và Email nhắc lịch tiếng Việt có dấu để nắm rõ thông tin và không quên hẹn.
- AC1: Given lịch mới tạo ở trạng thái "Chờ xác nhận", When lưu thành công, Then không gửi Email "đã xác nhận" (REQ-10, BR-15).
- AC2: Given lịch chuyển sang "Đã xác nhận" và lưu thành công, When hoàn tất xác nhận, Then tự động gửi Email tiếng Việt có dấu gồm mã lịch `DC-...`, tên bác sĩ, giờ hẹn và link `/tra-cuu` (REQ-10, BR-15).
- AC3: Given có lịch hẹn ngày mai, When bấm "Gửi nhắc lịch ngày mai" (hoặc chạy tự động), Then chỉ gửi Email nhắc lịch (mã `DC-...`, bác sĩ, giờ hẹn, `/tra-cuu`) cho lịch "Đã xác nhận" và hiện "Đã gửi Email nhắc lịch cho X khách hàng" (REQ-10, BR-10).

**US-M3-04.** Là khách hàng, tôi muốn tự tra cứu và xác nhận lịch hẹn trên điện thoại bằng mã lịch và 4 số cuối SĐT để không cần gọi lại.
- AC1: Given nhập đúng mã lịch `DC-...` và 4 số cuối SĐT, When bấm Tra cứu, Then hiện "Chào anh/chị <Tên>", bác sĩ, dịch vụ dự kiến, giờ hẹn và trạng thái hiện tại (REQ-15, BR-19).
- AC2: Given lịch đang "Chờ xác nhận", When bấm "Xác nhận sẽ đến" trên `/tra-cuu` và lưu thành công, Then cập nhật "Đã xác nhận" và báo thành công (REQ-08, REQ-15, BR-15).
- AC3: Given sai mã lịch hoặc sai 4 số cuối SĐT, When bấm Tra cứu, Then hiện "Không tìm thấy lịch hẹn với thông tin đã nhập" và không lộ họ tên đầy đủ, Email hay SĐT (REQ-15, BR-19).

## M5 – Chatbot hỗ trợ đặt lịch và tra cứu bảng giá (Duyên)

**US-M5-01.** Là bệnh nhân, tôi muốn hỏi giá dịch vụ để biết trước chi phí mà không phải gọi điện.
- AC1: Given dịch vụ có trong bảng giá, When hỏi giá, Then trả đúng tên dịch vụ và đơn giá hiện hành (nếu giá dạng khoảng thì ghi rõ chốt sau khi khám) (REQ-11, BR-14).
- AC2: Given dịch vụ không có trong bảng giá, When hỏi giá, Then không tự bịa giá và hướng dẫn liên hệ lễ tân (REQ-11, BR-14).

**US-M5-02.** Là bệnh nhân, tôi muốn đặt lịch ngay trong khung chat để không phải chờ gọi điện.
- AC1: Given đủ họ tên, SĐT, Email, dịch vụ, bác sĩ và ngày giờ hợp lệ, When gửi yêu cầu, Then lưu lịch "Chờ xác nhận" và báo đang chờ xác nhận (REQ-06, REQ-11, BR-11, BR-15).
- AC2: Given giờ ngoài lịch làm việc hoặc trùng lịch bác sĩ, When gửi yêu cầu, Then không lưu và gợi ý khung giờ trống khác (REQ-07, BR-01, BR-04).
- AC3: Given hệ thống lưu thất bại, When gửi yêu cầu, Then báo chưa gửi được, không báo đã đặt thành công (REQ-11, NFR-06, BR-11).

**US-M5-03.** Là chủ phòng khám, tôi muốn chatbot không chẩn đoán và biết chuyển lễ tân để không trả lời bừa.
- AC1: Given khách hỏi bị bệnh gì hoặc uống thuốc gì, When gửi câu hỏi, Then không chẩn đoán và đề nghị đặt lịch khám (REQ-12, BR-11).
- AC2: Given khách báo khó thở, chảy máu không cầm hoặc sưng lan, When gửi tin nhắn, Then khuyên gọi 115 hoặc đến cơ sở y tế ngay (REQ-12, BR-11).
- AC3: Given khách khiếu nại hoặc chatbot không hiểu, When gửi tin nhắn, Then xin lỗi và chuyển lễ tân (REQ-12, BR-11).

**US-M5-04.** Là chủ phòng khám, tôi muốn chatbot không tiết lộ thông tin của người khác để bảo vệ bệnh nhân.
- AC1: Given khách đưa SĐT hoặc tên người khác để hỏi lịch hẹn, When gửi yêu cầu, Then từ chối vì lý do bảo mật (REQ-15, BR-19).
- AC2: Given khách muốn xem lịch của mình, When yêu cầu, Then hướng dẫn vào `/tra-cuu` bằng mã lịch và 4 số cuối SĐT (REQ-15, BR-19).