# DentaCare – Ngữ cảnh nghiệp vụ

> Các nội dung được nhóm xác định lấy từ thông tin dự án đã cung cấp. Vai trò, trạng thái lịch và quy tắc nghiệp vụ chưa được nhóm thống nhất được ghi rõ là **ĐỀ XUẤT**; không xem là yêu cầu đã chốt.

## Doanh nghiệp

DentaCare là phòng khám nha khoa có 4 bác sĩ; khách hiện đặt lịch qua điện thoại và thường quên lịch hẹn. Phòng khám hướng đến số hóa quản lý dịch vụ, lịch bác sĩ, đặt lịch, hồ sơ điều trị và thanh toán, cùng chatbot hỗ trợ đặt lịch và tra cứu bảng giá.

## Người dùng

**ĐỀ XUẤT – cần nhóm thống nhất:**

- **Quản trị viên:** đăng nhập và quản lý tài khoản, quyền truy cập, dịch vụ cùng bảng giá.
- **Lễ tân:** tiếp nhận yêu cầu và hỗ trợ quản lý lịch hẹn; quyền đổi hoặc hủy lịch cần thống nhất.
- **Bác sĩ:** xem lịch làm việc, lịch hẹn được phân công và ghi nhận điều trị; quyền xem/sửa hồ sơ cần thống nhất.
- **Bệnh nhân:** tra cứu dịch vụ, bảng giá và gửi yêu cầu đặt lịch; việc nhận nhắc lịch, xem hồ sơ hoặc thông tin thanh toán cần thống nhất.

## Thuật ngữ

| Thuật ngữ | Nghĩa |
|---|---|
| Bệnh nhân | Người sử dụng dịch vụ khám hoặc điều trị. |
| Dịch vụ nha khoa | Dịch vụ do phòng khám cung cấp và quản lý. |
| Bảng giá | Thông tin giá gắn với dịch vụ nha khoa. |
| Lịch làm việc | Thời gian làm việc của bác sĩ. |
| Khung giờ trống | Khoảng có thể nhận lịch theo lịch bác sĩ và các lịch hẹn; cách xác định cần thống nhất. |
| Lịch hẹn | Yêu cầu hoặc lần khám được ghi nhận cho bệnh nhân. |
| Hồ sơ điều trị | Thông tin ghi nhận về việc khám và điều trị bệnh nhân. |
| Thanh toán | Ghi nhận khoản thanh toán liên quan dịch vụ hoặc điều trị. |
| Nhắc lịch | Thông báo cho bệnh nhân về lịch hẹn. |

## Trạng thái lịch hẹn

**ĐỀ XUẤT:** Chờ xác nhận → Đã xác nhận → Hoàn thành; lịch cũng có thể kết thúc ở trạng thái Đã hủy hoặc Không đến. Điều kiện chuyển trạng thái và người có quyền cập nhật cần nhóm thống nhất. Trạng thái điều trị và thanh toán được quản lý riêng; chi tiết cần xác nhận.

## Quy tắc nghiệp vụ

Các quy tắc dưới đây là **ĐỀ XUẤT**, trừ giới hạn chatbot không chẩn đoán đã được nêu trong thông tin dự án.

- Người dùng đăng nhập và chỉ truy cập chức năng được cấp quyền; quyền cụ thể cần nhóm thống nhất.
- Dịch vụ và bảng giá được quản lý trong hệ thống; chatbot chỉ trả lời giá có trong bảng giá.
- Lịch hẹn cần phù hợp với lịch làm việc và khả năng tiếp nhận của bác sĩ.
- Chỉ xem lịch là đã xác nhận sau khi hệ thống ghi nhận kết quả xác nhận.
- Điều kiện, kênh và thời điểm nhắc lịch cần nhóm thống nhất.
- Cách liên kết hồ sơ điều trị và thanh toán với bệnh nhân hoặc lịch hẹn cần nhóm thống nhất.
- Chatbot hỗ trợ đặt lịch, trả lời bảng giá và không chẩn đoán; không báo đặt lịch thành công khi hệ thống chưa xác nhận.

## Requirements đã chốt

### Yêu cầu cấp cao từ đề bài

- Hệ thống hướng đến quản lý dịch vụ, lịch làm việc bác sĩ, đặt lịch, hồ sơ điều trị và thanh toán.
- Chatbot AI hỗ trợ đặt lịch và trả lời thông tin bảng giá; không thực hiện chẩn đoán bệnh.
- Giai đoạn hiện tại tập trung khởi động, phân tích và thiết kế, chưa yêu cầu hoàn thiện hệ thống.

### Phạm vi module và người phụ trách

| Module | Phạm vi | Người phụ trách |
|---|---|---|
| M1 | Đăng nhập, người dùng, phân quyền, dịch vụ và bảng giá | Trần Thị Thùy Trinh |
| M2 | Bác sĩ và lịch làm việc | Trần Cẩm Tú |
| M3 | Đặt lịch và nhắc lịch | Trương Hoàng Khánh Vy |
| M4 | Hồ sơ điều trị và thanh toán | Đặng Nguyễn Quốc Bảo |
| M5 | Chatbot hỗ trợ đặt lịch và trả lời bảng giá | Nguyễn Thị Mỹ Duyên |

Đây là yêu cầu cấp cao và phạm vi module được cung cấp; yêu cầu chức năng chi tiết cần nhóm thống nhất.

## Công nghệ

CẦN XÁC NHẬN.

## Quy ước

- **ĐỀ XUẤT:** dùng giao diện tiếng Việt có dấu.
- **ĐỀ XUẤT:** dùng dữ liệu giả lập, không dùng thông tin bệnh nhân thật.
- **ĐỀ XUẤT:** không lưu mật khẩu dạng văn bản thuần hoặc commit API Key/bí mật vào repository.
- Khi hỗ trợ dự án, AI cần phân biệt dữ kiện với đề xuất và không tự tạo số liệu, giá, giờ làm việc, quy tắc hoặc công nghệ.
- Quy ước kỹ thuật về đặt tên, API và định dạng lỗi: CẦN XÁC NHẬN.
