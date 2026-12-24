# User Stories

## M1 – Đăng nhập, người dùng, phân quyền, dịch vụ và bảng giá (Trần Thị Thùy Trinh)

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
- AC8: Given quản trị viên đang thêm hoặc sửa dịch vụ, When nhập thời lượng 45 phút, Then hệ thống báo lỗi vì thời lượng phải là bội số dương của 30 phút; các giá trị như 30, 60, 90 phút được chấp nhận về thời lượng (BR-03, REQ-02).
- AC9: Given quản trị viên chọn giá dạng khoảng, When nhập giá tối thiểu lớn hơn giá tối đa, Then hệ thống báo lỗi và không lưu thay đổi (REQ-02).

## M2 – Quản lý bác sĩ và lịch làm việc (Trần Cẩm Tú)

**US-M2-01.** Là quản trị viên, tôi muốn quản lý thông tin cơ bản và trạng thái làm việc của 4 bác sĩ, để dữ liệu bác sĩ luôn đầy đủ, chính xác và không làm mất lịch sử lịch hẹn cũ.
- **AC1:** Given hệ thống có danh sách 4 bác sĩ, When quản trị viên thêm mới hoặc cập nhật thông tin bác sĩ (họ tên, số điện thoại, chuyên môn nếu có, trạng thái làm việc "Đang làm việc" / "Ngừng hoạt động") và lưu hợp lệ, Then hệ thống lưu và hiển thị đúng thông tin đã nhập trên danh sách bác sĩ (REQ-03).
- **AC2:** Given bác sĩ A đã từng có lịch hẹn trong hệ thống, When quản trị viên thực hiện thao tác ngừng hoạt động bác sĩ A, Then hệ thống không xóa vĩnh viễn hồ sơ bác sĩ A mà chỉ chuyển trạng thái làm việc sang "Ngừng hoạt động", đồng thời bảo toàn lịch sử lịch hẹn cũ (REQ-03, BR-08).
- **AC3:** Given quản trị viên đang thêm hoặc sửa hồ sơ bác sĩ, When nhập số điện thoại không đúng định dạng rồi lưu, Then hệ thống báo lỗi tại trường số điện thoại, không lưu thay đổi và giữ lại dữ liệu đã nhập để quản trị viên sửa (REQ-03).
- **AC4:** Given quản trị viên chọn ngừng hoạt động một bác sĩ, When hệ thống yêu cầu xác nhận và quản trị viên xác nhận, Then trạng thái bác sĩ chuyển thành "Ngừng hoạt động", hồ sơ không bị xóa và lịch hẹn cũ vẫn được giữ (REQ-03, BR-08).

**US-M2-02.** Là bác sĩ, tôi muốn xem lịch làm việc cá nhân theo ngày/tuần, bao gồm các khung giờ làm việc, ngày nghỉ và lịch hẹn của mình, để chủ động sắp xếp thời gian và chuẩn bị cho các lịch khám.
- **AC1:** Given bác sĩ A có lịch làm việc ngày 25/12/2026 (08:00–12:00 và 13:30–17:00), trong đó có 2 lịch hẹn lúc 09:00 và 14:00, When bác sĩ A xem lịch cá nhân ngày 25/12/2026, Then hệ thống hiển thị đúng 2 khung giờ làm việc và 2 lịch hẹn của bác sĩ A kèm trạng thái, không hiển thị lịch hẹn của các bác sĩ khác (REQ-14, BR-18).
- **AC2:** Given bác sĩ A có lịch làm việc ngày 28, 29 và 31/12/2026, đồng thời đã được quản trị viên ghi nhận nghỉ ngày 30/12/2026, When bác sĩ A xem lịch tuần từ 28/12/2026 đến 02/01/2027, Then hệ thống hiển thị lịch làm việc của 3 ngày 28, 29, 31/12 và ngày 30/12 có trạng thái "Nghỉ" (REQ-14, BR-05).
- **AC3:** Given bác sĩ A chưa có ca làm, ngày nghỉ hoặc lịch hẹn trong ngày/tuần được chọn, When bác sĩ A mở lịch cá nhân, Then hệ thống hiển thị trạng thái lịch trống rõ ràng (REQ-14, BR-18).
- **AC4:** Given hệ thống không tải được lịch cá nhân, When bác sĩ A mở lịch theo ngày hoặc tuần, Then hệ thống báo lỗi rõ ràng và cho phép tải lại, không hiển thị dữ liệu cũ như lịch hiện tại (REQ-14, BR-18).



**US-M2-03.** Là bác sĩ, tôi muốn gửi yêu cầu báo nghỉ (nghỉ cả ngày hoặc theo khung giờ) và theo dõi trạng thái xử lý, để quản trị viên nắm được thông tin và kịp thời sắp xếp lại lịch làm việc, lịch hẹn.
- **AC1:** Given bác sĩ A có lịch làm việc ngày 25/12/2026 (08:00–12:00 và 13:30–17:00), When bác sĩ A gửi yêu cầu nghỉ cả ngày hoặc nghỉ theo khung giờ 13:30–17:00 kèm lý do (nếu có), Then hệ thống ghi nhận yêu cầu ở trạng thái "Chờ duyệt", đồng thời lịch làm việc hiện tại chưa thay đổi (REQ-04, BR-17).
- **AC2:** Given bác sĩ A đã gửi yêu cầu báo nghỉ, When bác sĩ A xem danh sách yêu cầu của mình, Then hệ thống hiển thị ngày nghỉ, phạm vi nghỉ, lý do (nếu có) và trạng thái; nếu chưa gửi yêu cầu nào thì hiển thị trạng thái danh sách trống (REQ-04, BR-17).
- **AC3:** Given bác sĩ A đã nhập thông tin yêu cầu báo nghỉ, When hệ thống không lưu được yêu cầu, Then hệ thống báo lỗi rõ ràng, không hiển thị yêu cầu như đã gửi và giữ lại dữ liệu đã nhập để thử lại (REQ-04, BR-17).

**US-M2-04.** Là quản trị viên, tôi muốn xem và xử lý các yêu cầu báo nghỉ của bác sĩ, để cập nhật lịch làm việc chính xác và biết những lịch hẹn nào bị ảnh hưởng.
- **AC1:** Given quản trị viên mở danh sách yêu cầu báo nghỉ, Then hệ thống hiển thị bác sĩ, ngày nghỉ, phạm vi nghỉ, lý do (nếu có) và trạng thái; nếu chưa có yêu cầu thì hiển thị trạng thái danh sách trống (REQ-04, BR-17).
- **AC2:** Given yêu cầu đang ở trạng thái "Chờ duyệt", When quản trị viên từ chối yêu cầu và thao tác lưu thành công, Then hệ thống cập nhật trạng thái thành "Từ chối", giữ nguyên lịch làm việc và các lịch hẹn hiện tại của bác sĩ (REQ-04, BR-17).
- **AC3** Given yêu cầu đang ở trạng thái "Chờ duyệt", When thao tác từ chối không lưu được, Then hệ thống báo lỗi rõ ràng, yêu cầu vẫn ở trạng thái "Chờ duyệt" và lịch làm việc cùng lịch hẹn không thay đổi (REQ-04, BR-17).



## M3 – Đặt lịch và nhắc lịch (Vy)

**US-M3-01. Tạo lịch hẹn nhanh & chống trùng giờ**  
Là bệnh nhân (qua hỗ trợ của chatbox) hoặc lễ tân phòng khám (khi nghe điện thoại), tôi muốn tạo lịch hẹn nhanh, có đầy đủ Email nhận thông báo và không bị trùng/chồng lấn giờ làm việc của bác sĩ để việc đặt lịch chính xác và không phải chờ lâu.

- AC1 (Khách cũ): Given khách đã từng khám, When lễ tân nhập số điện thoại 10 số, Then tên khách hàng, Email (nếu có) và lịch sử hẹn gần nhất tự hiện. (`REQ-06`)
- AC2 (Khách mới – phân luồng theo kênh đặt): (`REQ-06`, `REQ-08`, `BR-15`)
  - Khi bệnh nhân tự đặt qua chatbox: lịch mới được chuyển cho lễ tân để lễ tân thực hiện việc đặt lịch mới.
  - Khi lễ tân tạo trực tiếp lúc nghe điện thoại: sau khi kiểm tra không trùng giờ, lễ tân có thể chuyển thẳng sang `"Đã xác nhận"` và hệ thống gửi Email xác nhận luôn.
- AC3 (Ngoài giờ làm): Given khung giờ được chọn nằm ngoài giờ làm việc hoặc rơi vào giờ nghỉ của bác sĩ, When bấm Lưu, Then hệ thống báo lỗi rõ ràng và không cho phép lưu lịch hẹn. (`REQ-07`, `BR-01`, `BR-04`, `BR-05`)
- AC4 (Chống trùng giờ): Given bác sĩ A đã có lịch lúc `09:00–09:30` ngày 25/12 (ở trạng thái khác `"Đã hủy"`), When người dùng đặt lịch khác vào khung chồng lấn (ví dụ `09:20–09:50` ngày 25/12), Then hệ thống báo `"Bác sĩ đã có lịch trong khung giờ này, vui lòng chọn giờ hoặc bác sĩ khác"` và không lưu. (`REQ-07`, `BR-04`)
- AC5 (Giải phóng chỗ khi hủy): Given bác sĩ A có lịch lúc `09:00–09:30` đã chuyển sang `"Đã hủy"`, When đặt lịch mới vào khung `09:00–09:30`, Then hệ thống cho phép đặt bình thường vì lịch `"Đã hủy"` không chiếm chỗ. (`REQ-07`, `BR-04`)
- AC6 (Thiếu trường bắt buộc): Given người dùng bấm Lưu khi chưa chọn dịch vụ, bác sĩ hoặc thiếu Email nhận thông báo, Then hệ thống báo lỗi rõ ràng ngay dưới trường thiếu và không lưu. (`REQ-06`)

**US-M3-02. Xem lịch chung, cập nhật trạng thái & xử lý lỗi lưu**  
Là lễ tân, tôi muốn xem lịch hẹn theo từng bác sĩ (trong 4 bác sĩ) và theo trạng thái, đồng thời cập nhật trạng thái và xử lý lỗi lưu an toàn để điều phối phòng khám nhanh chóng, chính xác.

- AC1 (Lọc lịch): Given màn hình Danh sách / Lịch cột 4 bác sĩ, When lễ tân chọn tab trạng thái `"Chờ xác nhận"` / `"Đã xác nhận"` hoặc lọc theo `"BS. Nguyễn Văn A"`, Then danh sách chỉ hiển thị các lịch hẹn khớp điều kiện. (`REQ-05`)
- AC2 (Xác nhận lịch): Given lịch hẹn ở trạng thái `"Chờ xác nhận"`, When lễ tân bấm `"Xác nhận"` và hệ thống lưu thành công, Then trạng thái chuyển sang `"Đã xác nhận"`, lưu lại người thao tác + thời điểm thao tác và kích hoạt gửi Email xác nhận. (`REQ-08`, `BR-12`, `BR-15`)
- AC3 (Lỗi lưu dữ liệu): Given lịch hẹn ở trạng thái `"Chờ xác nhận"`, When bấm `"Xác nhận"` nhưng lưu dữ liệu thất bại, Then giao diện **không** hiển thị `"Đã xác nhận"`, giữ nguyên `"Chờ xác nhận"`, báo lỗi tiếng Việt rõ ràng và **không** gửi Email xác nhận thành công. (`REQ-08`, `NFR-06`, `BR-15`)
- AC4 (Quá giờ hẹn): Given lịch hẹn `"Đã xác nhận"` quá giờ hẹn 15 phút mà chưa check-in (`"Đã đến"`), Then giờ hẹn hiển thị màu đỏ kèm nhãn `"Quá giờ"` để lễ tân liên hệ khách; nếu chuyển sang `"Vắng mặt (Không đến)"` thì giải phóng khung giờ. (`REQ-08`, `BR-04`, `BR-16`)
- AC5 (Hủy lịch bắt buộc lý do): Given lịch hẹn ở trạng thái `"Chờ xác nhận"` hoặc `"Đã xác nhận"`, When lễ tân bấm `"Hủy lịch"`, Then hệ thống bắt buộc nhập lý do hủy trước khi chuyển sang `"Đã hủy"`, lưu lịch sử (lý do, người thao tác, thời điểm) và giải phóng khung giờ của bác sĩ. (`REQ-08`, `BR-04`, `BR-12`, `BR-16`)

**US-M3-03. Gửi Email xác nhận & nhắc lịch (tiếng Việt có dấu)**  
Là khách hàng, tôi muốn nhận Email xác nhận và Email nhắc lịch bằng tiếng Việt có dấu để nắm rõ thông tin hẹn và không bị quên ngày giờ khám.

- AC1 (Không gửi nhầm khi mới chờ duyệt): Given yêu cầu đặt lịch mới được tạo ở trạng thái `"Chờ xác nhận"`, When lưu thành công, Then hệ thống **không** gửi Email `"đã xác nhận"` cho khách hàng. (`REQ-08`, `BR-15`)
- AC2 (Email xác nhận): Given lịch hẹn được xác nhận và lưu thành công sang `"Đã xác nhận"`, Then hệ thống tự động gửi **Email tiếng Việt có dấu** đến Email khách hàng, gồm: mã lịch (dạng `DC-...`), tên bác sĩ, giờ hẹn và link tra cứu `/tra-cuu`. (`REQ-08`, `REQ-10`, `BR-15`)
- AC3 (Email nhắc lịch trước 24h): Given danh sách lịch hẹn ngày mai (đến hạn nhắc trước giờ hẹn 24 giờ), When hệ thống chạy nhắc lịch tự động hoặc lễ tân bấm `"Gửi nhắc lịch ngày mai"`, Then hệ thống **chỉ** gửi **Email nhắc lịch tiếng Việt có dấu** cho các lịch `"Đã xác nhận"` — **không** gửi cho lịch `"Chờ xác nhận"` hay `"Đã hủy"` — và hiển thị thông báo `"Đã gửi Email nhắc lịch cho X khách hàng"`. (`REQ-10`, `BR-10`)
- AC4 (Lỗi dịch vụ Email): Given dịch vụ gửi Email bị gián đoạn khi gửi nhắc lịch, Then hệ thống báo lỗi rõ ràng, giữ nguyên khả năng quản lý lịch hẹn cốt lõi và liệt kê các email gửi lỗi để lễ tân gọi điện trực tiếp hoặc bấm Gửi lại. (`REQ-10`, `NFR-07`)

**US-M3-04. Khách tự tra cứu & phản hồi xác nhận trên điện thoại (`/tra-cuu`)**  
Là khách hàng, tôi muốn tự tra cứu và xác nhận lịch hẹn trên điện thoại bằng mã lịch và 4 số cuối SĐT để không cần gọi điện hỏi lại.

- AC1 (Tra cứu đúng): Given khách nhập đúng Mã lịch hẹn (`DC-...`) và 4 số cuối SĐT, When bấm Tra cứu, Then màn hình hiện `"Chào anh/chị <Tên>"`, tên bác sĩ, dịch vụ dự kiến, giờ hẹn và trạng thái hiện tại. (`REQ-15`, `BR-19`)
- AC2 (Xác nhận trên điện thoại): Given lịch hẹn đang ở trạng thái `"Chờ xác nhận"`, When khách bấm `"Xác nhận sẽ đến"` trên trang `/tra-cuu` và lưu thành công, Then hệ thống ghi nhận phản hồi xác nhận của khách và đẩy thông tin về màn hình lễ tân để lễ tân xác nhận chính thức sang `"Đã xác nhận"`. (`REQ-08`, `REQ-15`, `BR-15`)
- AC3 (Bảo mật khi nhập sai): Given sai Mã lịch hẹn **hoặc** sai 4 số cuối SĐT, Then hệ thống hiển thị cùng 1 thông báo `"Không tìm thấy lịch hẹn với thông tin đã nhập"` và không lộ họ tên đầy đủ, Email hay SĐT khách. (`REQ-15`, `BR-19`)

# M4 — Hồ sơ điều trị và thanh toán (Bảo)

## US-M4-01 · Ghi nhận điều trị và chốt chi phí

Là bác sĩ phụ trách lượt khám, tôi muốn ghi lại kết quả khám, dịch vụ thực tế và đơn giá đã chốt để có căn cứ theo dõi điều trị và chuyển đúng số tiền cần thu cho lễ tân.  

* **AC1 · Mở đúng lượt khám**  
  Given BS. Nguyễn Văn A phụ trách lịch DC-261225-021 của Lê Thảo (BN0001) lúc 09:00 ngày 25/12/2026, When bác sĩ mở màn 02 trong lúc khám, Then hệ thống hiển thị đúng bệnh nhân, thông tin liên hệ, giờ hẹn, bác sĩ và dịch vụ dự kiến Cạo vôi răng. Lịch hiển thị Đang khám, thanh toán hiển thị Chưa thanh toán. (`REQ-13`, `BR-18`, `BR-20`)

* **AC2 · Thêm dịch vụ thực tế và tính tiền**  
  Given hồ sơ có 1 lần cạo vôi răng DV002 giá cố định 250.000đ, When bác sĩ chọn + Thêm dịch vụ, thêm 1 lần trám răng DV003 cho răng số 36 và chốt 350.000đ trong khoảng 200.000–400.000đ, Then hệ thống hiển thị thành tiền từng dòng bằng số lượng nhân đơn giá và tổng tiền chốt là 600.000đ. Dịch vụ dự kiến vẫn là Cạo vôi răng. (`REQ-13`, `BR-14`)

* **AC3 · Kiểm tra dữ liệu trước khi lưu**  
  Given bác sĩ đang chỉnh sửa hồ sơ, When bác sĩ bấm Lưu hồ sơ với một trong các lỗi sau, Then hệ thống chỉ rõ trường cần sửa, giữ dữ liệu đã nhập và không ghi đè bản đã lưu. (`REQ-13`, `BR-14`)


* **AC4 · Lưu và cập nhật hồ sơ trước khi thu tiền**  
  Given lượt khám chưa thanh toán và dữ liệu hợp lệ, When bác sĩ chọn Hoàn thành rồi bấm Lưu hồ sơ, Then hệ thống lưu hồ sơ HS-261225-001 gắn với lịch DC-261225-021, hai dịch vụ và tổng 600.000đ. Dặn dò và ghi chú có thể để trống. Lịch vẫn Đang khám và khoản thu vẫn Chưa thanh toán. Nếu bác sĩ lưu lại sau khi sửa dặn dò, hệ thống cập nhật cùng mã hồ sơ. (`REQ-13`, `BR-14`)

* **AC5 · Xem lại hồ sơ sau khi thu tiền**  
  Given hồ sơ đã có phiếu TT-261225-001 và bảng giá M1 thay đổi sau đó, When bác sĩ mở màn 05, Then hệ thống vẫn hiển thị hai đơn giá 250.000đ và 350.000đ, tổng 600.000đ, nội dung điều trị và thông tin phiếu. Hệ thống khóa các thay đổi dịch vụ, số lượng hoặc đơn giá làm thay đổi khoản đã thu. (`REQ-13`, `BR-21`)

* **AC6 · Từ chối lập hồ sơ không hợp lệ**  
  Given lịch đang Chờ xác nhận, Đã xác nhận nhưng chưa đến, Đã hủy hoặc Vắng mặt, When bác sĩ gửi yêu cầu lập hồ sơ, Then hệ thống thông báo trạng thái lịch chưa cho phép ghi nhận điều trị và không tạo hồ sơ. Nếu người gửi là lễ tân hoặc bác sĩ không phụ trách, áp dụng kiểm tra quyền tại US-M4-03 AC6. (`REQ-13`, `BR-18`, `BR-20`)

## US-M4-02 · Ghi nhận khoản đã thu tại quầy

Là lễ tân, tôi muốn đối chiếu dịch vụ, số tiền và hình thức khách đã trả trước khi xác nhận để ghi nhận đúng khoản thu và tránh tạo hai phiếu cho cùng một hồ sơ.  

* **AC1 · Đối chiếu số tiền**  
  Given lịch DC-261225-021 đã Hoàn tất, hồ sơ HS-261225-001 đã Hoàn thành và chưa thanh toán, When lễ tân chọn Ghi nhận thanh toán trên dòng Lê Thảo ở màn 01, Then màn 03 mở trong mục Thanh toán, hiển thị đúng hai mã, bệnh nhân, bác sĩ, hai dịch vụ và tổng 600.000đ. Số tiền ghi nhận bằng toàn bộ tổng đã chốt. (`REQ-13`, `BR-20`)

* **AC2 · Chọn hình thức đã thu**  
  Given lễ tân đã đối chiếu khoản khách trả, When chọn Tiền mặt hoặc Chuyển khoản rồi bấm Ghi nhận thanh toán, Then màn 04 hiển thị bệnh nhân, mã hồ sơ, mã lịch, hình thức và số tiền để kiểm tra lần cuối. Ghi chú đối soát là tùy chọn. Nếu chưa chọn hình thức, hệ thống yêu cầu chọn và không mở hộp thoại xác nhận. (`REQ-13`)

* **AC3 · Dừng trước khi xác nhận**  
  Given hộp thoại 04 đang mở, When lễ tân chọn Quay lại hoặc dấu ×, Then hệ thống trở về màn 03, giữ lựa chọn và ghi chú, chưa tạo phiếu. Nếu chọn Hủy tại màn 03, hệ thống thoát thao tác và giữ trạng thái Chưa thanh toán. (`REQ-13`)

* **AC4 · Lưu thành công**  
  Given Trần Mai Anh đã thu đủ 600.000đ tiền mặt của Lê Thảo, When lễ tân bấm Xác nhận thanh toán và hệ thống lưu thành công lúc 09:50 ngày 25/12/2026, Then hệ thống tạo đúng một phiếu TT-261225-001, lưu số tiền, hình thức, người ghi nhận, thời điểm và ghi chú. Thanh toán chuyển thành Đã thanh toán. Lịch vẫn Hoàn tất, hồ sơ vẫn Hoàn thành. Danh sách cho phép Xem phiếu ghi nhận. (`REQ-13`, `BR-21`)

* **AC5 · Lưu thất bại và thử lại**  
  Given hệ thống chưa tạo phiếu do lỗi kết nối cơ sở dữ liệu, When thao tác xác nhận thất bại, Then màn 07 báo “Không thể ghi nhận thanh toán, vui lòng thử lại sau”, giữ trạng thái Chưa thanh toán, hình thức và ghi chú. Nút Thử ghi nhận lại cho phép lưu lại cùng khoản đã thu mà không yêu cầu khách trả thêm. (`REQ-13`, `NFR-06`)

* **AC6 · Chặn ghi nhận trùng**  
  Given hồ sơ đã có phiếu hoặc lễ tân bấm xác nhận hai lần liên tiếp, When hệ thống xử lý yêu cầu trùng, Then chỉ tồn tại một phiếu 600.000đ. Yêu cầu trùng trả HTTP 409, không cộng thêm tiền và không thay đổi phiếu đầu tiên. (`REQ-13`, `BR-21`)

## US-M4-03 · Tra cứu lượt khám theo quyền

Là nhân viên phòng khám, tôi muốn lọc các lượt khám trong phạm vi được phân công và xem riêng từng trạng thái để biết lượt nào cần lập hồ sơ, lượt nào cần đối soát và lượt nào đã thu tiền.  

* **AC1 · Phân biệt bốn tình huống tại quầy**  
  Given dữ liệu mẫu ngày 25/12/2026 ở màn 01 trước khi thu tiền của Lê Thảo, When lễ tân mở Thanh toán và chọn tất cả bác sĩ, tất cả trạng thái thanh toán, Then danh sách hiển thị đúng 4 lượt sau. (`REQ-13`, `NFR-03`)

* **AC2 · Kết hợp bộ lọc**  
  Given bốn lượt trên, When lễ tân chọn BS. Nguyễn Văn A, trạng thái Chưa thanh toán và bấm Lọc dữ liệu, Then chỉ còn hai lịch có đuôi 021 và 023. Khi nhập thêm mã DC-261225-021, tên Lê Thảo hoặc số điện thoại tương ứng rồi lọc, chỉ còn một dòng của Lê Thảo. (`REQ-13`)

* **AC3 · Xem phiếu đã ghi nhận**  
  Given lịch DC-261225-018 đã thanh toán, When lễ tân chọn Xem phiếu ghi nhận, Then hệ thống hiển thị thông tin khoản thu 150.000đ của Phạm Gia Huy và không cho ghi nhận thêm. Tài khoản đang dùng vẫn là lễ tân. (`REQ-13`, `BR-20`, `BR-21`)

* **AC4 · Giới hạn danh sách bác sĩ**  
  Given BS. Nguyễn Văn A đăng nhập, When bác sĩ tra cứu các lượt khám ngày 25/12/2026 theo bộ dữ liệu tại AC1, Then chỉ hiển thị lịch 021 và 023 do bác sĩ A phụ trách. Bác sĩ có thể xem hồ sơ của mình và không có thao tác ghi nhận thanh toán. (`REQ-13`, `BR-18`, `BR-20`, `NFR-04`)

* **AC5 · Không có kết quả**  
  Given bác sĩ lọc ngày 03/01/2027 và trạng thái Chưa lập hồ sơ, When không có lượt khám phù hợp, Then màn 06 hiển thị “0 lượt khám” và “Chưa có lượt khám nào phù hợp bộ lọc”. Chọn Xóa bộ lọc sẽ bỏ điều kiện lọc và tải lại danh sách trong phạm vi quyền. (`REQ-13`, `NFR-03`)

* **AC6 · Từ chối thao tác ngoài quyền**  
  Given người dùng đã đăng nhập, When bác sĩ mở hồ sơ của bác sĩ khác, bác sĩ gửi yêu cầu ghi nhận thanh toán hoặc lễ tân cố sửa nội dung điều trị, Then hệ thống trả HTTP 403, không tiết lộ dữ liệu ngoài quyền và không thay đổi dữ liệu. Màn 08 cho bác sĩ chọn Về danh sách lượt khám của tôi. Với yêu cầu chưa đăng nhập, API trả HTTP 401. (`REQ-13`, `BR-18`, `BR-20`, `NFR-04`)

## M5 – Chatbot hỗ trợ đặt lịch và tra cứu bảng giá (Duyên)

**US-M5-01.** Là bệnh nhân, tôi muốn hỏi giá dịch vụ để biết trước chi phí mà không phải gọi điện.
- AC1: Given dịch vụ có trong bảng giá, When hỏi giá, Then trả đúng tên dịch vụ và đơn giá hiện hành (nếu giá dạng khoảng thì ghi rõ chốt sau khi khám) (REQ-11, BR-14, BR-21).
- AC2: Given dịch vụ không có trong bảng giá, When hỏi giá, Then không tự bịa giá và hướng dẫn liên hệ lễ tân (REQ-11, BR-14).

**US-M5-02.** Là bệnh nhân, tôi muốn đặt lịch ngay trong khung chat để không phải chờ gọi điện.
- AC1: Given đủ họ tên, SĐT, Email, dịch vụ, bác sĩ và ngày giờ hợp lệ, When gửi yêu cầu, Then lưu lịch "Chờ xác nhận" và báo đang chờ xác nhận (REQ-06, REQ-11, BR-11, BR-15).
- AC2: Given giờ ngoài lịch làm việc hoặc trùng lịch bác sĩ, When gửi yêu cầu, Then không lưu và gợi ý khung giờ trống khác (REQ-07, BR-01, BR-04).
- AC3: Given hệ thống lưu thất bại, When gửi yêu cầu, Then báo chưa gửi được, không báo đã đặt thành công (REQ-11, NFR-06, BR-11, BR-15).

**US-M5-03.** Là chủ phòng khám, tôi muốn chatbot không chẩn đoán và biết chuyển lễ tân để không trả lời bừa.
- AC1: Given khách hỏi bị bệnh gì hoặc uống thuốc gì, When gửi câu hỏi, Then không chẩn đoán và đề nghị đặt lịch khám (REQ-12, BR-11).
- AC2: Given khách báo khó thở, chảy máu không cầm hoặc sưng lan, When gửi tin nhắn, Then khuyên gọi 115 hoặc đến cơ sở y tế ngay (REQ-12, BR-11).
- AC3: Given khách khiếu nại hoặc chatbot không hiểu, When gửi tin nhắn, Then xin lỗi và chuyển lễ tân (REQ-12, BR-11).

**US-M5-04.** Là chủ phòng khám, tôi muốn chatbot không tiết lộ thông tin của người khác để bảo vệ bệnh nhân.
- AC1: Given khách đưa SĐT hoặc tên người khác để hỏi lịch hẹn, When gửi yêu cầu, Then từ chối vì lý do bảo mật (REQ-15, BR-19, BR-20).
- AC2: Given khách muốn xem lịch của mình, When yêu cầu, Then hướng dẫn vào `/tra-cuu` bằng mã lịch và 4 số cuối SĐT (REQ-15, BR-19).
