# Prototype – DentaCare (VT3)

Người viết: VT3 - Trương Hoàng Khánh Vy (UI/UX + Frontend).  
**Link Prototype bấm được (Báo cáo lần 1):** `https://www.figma.com/design/DuWezuRf1d2tEgbGLz92Us/MIS3032_Nhom3_DentaCare?node-id=134-248&t=rQzgOpLkx7shjg9M-1`

## Prompt đã dùng tạo Prototype 

> Đính kèm `project-context.md` và các user story `US-M3-01..04`.  
> Tạo prototype web tiếng Việt cho lễ tân phòng khám nha khoa DentaCare (4 bác sĩ), gồm các màn hình **Tạo yêu cầu đặt lịch mới**, **Yêu cầu đặt lịch từ chatbox**, **Lịch chung 4 bác sĩ & Nhắc lịch**, **Lịch hẹn quá giờ**, và **Chi tiết lịch hẹn & Email**. Dùng design system: màu chủ đạo `#0B63CE`, font Inter 16px, nút bấm cao tối thiểu 44px, phân màu riêng 4 bác sĩ. Có đủ trạng thái: đang tải, rỗng (không có giờ trống / chưa có yêu cầu / không tìm thấy lịch), và lỗi (lỗi tải dữ liệu kèm nút Thử lại, lỗi lưu dữ liệu kèm nút Thử lưu lại).

## Danh sách màn hình của toàn dự án (phối hợp với các VT khác)

| # | Màn hình | Đường dẫn dự kiến | Người dùng | Thuộc Module |
| --- | --- | --- | --- | --- |
| 1 | Đăng nhập | `/dang-nhap` | Nội bộ | M1 (VT1) |
| 2 | Tổng quan phòng khám | `/quan-ly` | Nội bộ | M1/M4 |
| 3 | Bảng giá dịch vụ | `/quan-ly/dich-vu` | Quản lý | M1 (VT1) |
| 4 | Bác sĩ & Lịch làm việc | `/quan-ly/bac-si` | Quản lý, Lễ tân | M2 (VT2) |
| 5 | **Tạo yêu cầu đặt lịch mới** (kèm Popup thành công, Rỗng giờ trống, Lỗi lưu) | `/quan-ly/lich-hen/moi` | Lễ tân | **M3 (VT3)** |
| 6 | **Yêu cầu đặt lịch từ chatbox** (kèm Rỗng, Lỗi tải) | `/quan-ly/lich-hen/chatbox` | Lễ tân | **M3 (VT3)** |
| 7 | **Lịch chung 4 bác sĩ & Nhắc lịch** | `/quan-ly/lich-hen` | Lễ tân, Bác sĩ | **M3 (VT3)** |
| 8 | **Lịch hẹn quá giờ (> 15 phút chưa check-in)** | `/quan-ly/lich-hen/qua-gio` | Lễ tân | **M3 (VT3)** |
| 9 | **Chi tiết lịch hẹn & Email** (kèm Rỗng, Lỗi tải) | `/quan-ly/lich-hen/{ma}` | Lễ tân, Bác sĩ | **M3 (VT3)** |
| 10 | Hồ sơ điều trị & Thanh toán | `/quan-ly/ho-so` | Bác sĩ, Lễ tân | M4 (VT4) |
| 11 | **Khách tra cứu & Xác nhận lịch** | `/tra-cuu` | Khách hàng | **M3 (VT3)** |
| 12 | Chatbot hỗ trợ đặt lịch & bảng giá | `/tro-ly` | Khách hàng | M5 (VT5) |


## Thay đổi sau góp ý 

| Góp ý / Nhu cầu thực tế | Trước | Sau (trên Mockup) |
| --- | --- | --- |
| Lễ tân khó nhìn lịch trống và giờ nghỉ của từng bác sĩ khi gộp chung 1 bảng | Bảng danh sách chung, chưa thấy khung giờ từng bác sĩ | Màn hình **Lịch chung** (`06`) hiển thị 4 cột bác sĩ phân màu riêng, hiện rõ nghỉ trưa (`12:00–13:30`), block bác sĩ nghỉ màu xám và banner cảnh báo lịch cần chuyển giờ |
| Cần tách luồng khách đặt qua chatbox để lễ tân tạo lịch chính thức | Gộp chung luồng đặt lịch | Bổ sung màn hình **Yêu cầu đặt lịch từ chatbox** (`03b`) với trạng thái `Chờ lễ tân tạo lịch` và nút `Đặt lịch mới` |
| Cần xử lý nhanh các ca đến trễ > 15 phút | Lẫn trong danh sách lịch chung | Bổ sung màn hình **Lịch hẹn quá giờ** (`06b`) tô đỏ giờ hẹn kèm nhãn `Quá giờ` |
| Nhóm thống nhất dùng Email tiếng Việt có dấu thay cho SMS | Tiêu đề `Chi tiết lịch hẹn & Tin nhắn` | Đổi thành **Chi tiết lịch hẹn & Email** (`07`, `07b`, `07c`) có `Nhật ký gửi Email` và khung `Xem trước email xác nhận / nhắc lịch` |
| Cần thể hiện đủ trạng thái rỗng & lỗi để kiểm thử giao diện | Chỉ mô tả chung bằng chữ | Bổ sung đủ 6 màn hình trạng thái **Rỗng** và **Lỗi** (`Thử lại` / `Thử lưu lại`) cho Tạo lịch, Yêu cầu chatbox và Chi tiết lịch hẹn |

## Bảng truy vết M3 (Mockup – User Story – REQ – BR)

| Màn hình / Đường dẫn | File Mockup (`02_ThietKe/Mockup/`) | User Story | Requirement / NFR | Business Rule |
| --- | --- | --- | --- | --- |
| **Tạo yêu cầu đặt lịch mới** (`/quan-ly/lich-hen/moi`) | `04 · Popup tạo lịch hẹn thành công.png`, `M3 · Tạo lịch · Rỗng.png`, `M3 · Tạo lịch · Lỗi.png` | `US-M3-01` (AC1–AC6) | `REQ-06`, `REQ-07`, `REQ-08`, `NFR-06` | `BR-01`, `BR-04`, `BR-05`, `BR-15` |
| **Yêu cầu đặt lịch từ chatbox** (`/quan-ly/lich-hen/chatbox`) | `03b · Yêu cầu đặt lịch từ chatbox.png`, `M3 · Yêu cầu chatbox · Rỗng.png`, `M3 · Yêu cầu chatbox · Lỗi.png` | `US-M3-01` (AC2) | `REQ-06`, `REQ-08`, `REQ-11`, `NFR-07` | `BR-15` |
| **Lịch chung 4 bác sĩ & Nhắc lịch** (`/quan-ly/lich-hen`) | `06-Danh sach-lich.png` | `US-M3-02` (AC1), `US-M3-03` (AC3) | `REQ-05`, `REQ-09`, `REQ-10`, `NFR-03` | `BR-04`, `BR-05`, `BR-10` |
| **Lịch hẹn quá giờ (> 15 phút)** (`/quan-ly/lich-hen/qua-gio`) | `06b-don-qua-hen_LT.png` | `US-M3-02` (AC4) | `REQ-08` | `BR-04`, `BR-16` |
| **Chi tiết lịch hẹn & Email** (`/quan-ly/lich-hen/{ma}`) | `07-chi-tiet-don_LT.png`, `07b-chi-tiet-don-email_LT.png`, `07c · Chi tiết lịch hẹn đã xác nhận_LT.png`, `M3 · Chi tiết lịch hẹn · Rỗng.png`, `M3 · Chi tiết lịch hẹn · Lỗi.png` | `US-M3-02` (AC2, AC3, AC5), `US-M3-03` (AC1–AC4) | `REQ-08`, `REQ-10`, `NFR-06`, `NFR-07` | `BR-04`, `BR-10`, `BR-12`, `BR-15`, `BR-16` |

