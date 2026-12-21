# DentaCare – Ngữ cảnh nghiệp vụ

> Các nội dung về vai trò, trạng thái và quy tắc chưa được nhóm thống nhất là **đề xuất**, không phải yêu cầu đã chốt.

## Doanh nghiệp

DentaCare là phòng khám nha khoa có 4 bác sĩ; khách hiện đặt lịch qua điện thoại và thường quên lịch hẹn. Phòng khám hướng đến số hóa quản lý dịch vụ, lịch bác sĩ, đặt lịch, hồ sơ điều trị và thanh toán, cùng chatbot hỗ trợ đặt lịch và tra cứu bảng giá.

## Người dùng

- **Quản trị viên:** đăng nhập và quản lý tài khoản, quyền truy cập, dịch vụ cùng bảng giá.
- **Lễ tân:** tiếp nhận yêu cầu và hỗ trợ quản lý lịch hẹn, đổi hoặc hủy lịch.
- **Bác sĩ:** xem lịch làm việc, lịch hẹn được phân công và ghi nhận điều trị.
- **Bệnh nhân:** tra cứu dịch vụ, bảng giá, gửi yêu cầu đặt lịch và nhận nhắc lịch.

## Thuật ngữ

| Thuật ngữ | Nghĩa |
|---|---|
| Bệnh nhân | Người sử dụng dịch vụ khám hoặc điều trị. |
| Dịch vụ nha khoa | Dịch vụ do phòng khám cung cấp và quản lý. |
| Bảng giá | Giá gắn với dịch vụ nha khoa. |
| Lịch làm việc | Thời gian làm việc của bác sĩ. |
| Khung giờ trống | Khoảng có thể nhận lịch theo lịch bác sĩ và các lịch hẹn. |
| Lịch hẹn | Yêu cầu hoặc lần khám được ghi nhận cho bệnh nhân. |
| Hồ sơ điều trị | Thông tin ghi nhận về việc khám và điều trị bệnh nhân. |
| Thanh toán | Ghi nhận khoản thanh toán liên quan dịch vụ hoặc điều trị. |
| Nhắc lịch | Thông báo cho bệnh nhân về lịch hẹn. |

## Trạng thái lịch hẹn

Chờ xác nhận → Đã xác nhận → Hoàn thành; lịch cũng có thể kết thúc ở trạng thái Đã hủy hoặc Không đến. Trạng thái điều trị và thanh toán được quản lý riêng.

## Quy tắc nghiệp vụ

- Người dùng đăng nhập và chỉ truy cập chức năng được cấp quyền.
- Dịch vụ và bảng giá được quản lý trong hệ thống; chatbot chỉ trả lời giá có trong bảng giá.
- Lịch hẹn phù hợp với lịch làm việc và khả năng tiếp nhận của bác sĩ.
- Lịch chỉ được xác nhận sau khi hệ thống ghi nhận kết quả xác nhận.
- Lịch đã xác nhận được dùng làm căn cứ nhắc hẹn; kênh và thời điểm nhắc cần thống nhất.
- Hồ sơ điều trị và thanh toán được quản lý riêng, có thể liên kết với bệnh nhân và lịch hẹn.
- Chatbot hỗ trợ đặt lịch, trả lời bảng giá, không chẩn đoán và không tự báo đặt lịch thành công khi hệ thống chưa xác nhận.

## Công nghệ

Next.js 15 (App Router, TypeScript), Prisma 6, SQLite (local) / Postgres (deploy), Zod, jose (JWT), Vitest.

## Quy ước

- Giao diện tiếng Việt có dấu.
- Dùng dữ liệu giả lập, không dùng thông tin bệnh nhân thật.
- Không lưu mật khẩu dạng văn bản thuần hoặc commit API Key/bí mật vào repository.
- AI không tự tạo số liệu, giá, giờ làm việc, quy tắc hoặc công nghệ.
- Quy ước kỹ thuật về đặt tên, API và định dạng lỗi: `{ "loi": "<thông báo tiếng Việt>" }`
