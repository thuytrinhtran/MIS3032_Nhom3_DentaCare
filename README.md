# DentaCare – Hệ thống quản lý phòng khám nha khoa

> DentaCare là dự án học phần MIS3032 của Nhóm 3, hướng đến số hóa quản lý lịch bác sĩ, đặt lịch, hồ sơ điều trị, thanh toán và tra cứu dịch vụ cho phòng khám nha khoa có 4 bác sĩ.

## Bối cảnh và mục tiêu

Hiện bệnh nhân chủ yếu đặt lịch qua điện thoại và thường quên lịch hẹn. Dự án hướng đến một hệ thống giúp nhân viên quản lý lịch bác sĩ tập trung, hỗ trợ bệnh nhân gửi yêu cầu đặt lịch và nhận nhắc lịch, đồng thời tra cứu dịch vụ và bảng giá. Chatbot chỉ hỗ trợ đặt lịch và trả lời thông tin có trong hệ thống; không chẩn đoán hoặc đề xuất phác đồ điều trị.

Các con số hiện trạng trong tài liệu dự án là số liệu dự thảo/ước lượng và cần được xác nhận với phòng khám trước khi sử dụng làm tiêu chí nghiệm thu.

## Phạm vi module

| Module | Phạm vi | Phụ trách |
| --- | --- | --- |
| M1 | Đăng nhập, người dùng, phân quyền, dịch vụ và bảng giá | Trần Thị Thùy Trinh – Project Manager |
| M2 | Quản lý bác sĩ và lịch làm việc | Trần Cẩm Tú – Business Analyst |
| M3 | Đặt lịch và nhắc lịch | Trương Hoàng Khánh Vy – UI/UX + Frontend |
| M4 | Hồ sơ điều trị và thanh toán | Đặng Nguyễn Quốc Bảo – Backend + DevOps |
| M5 | Chatbot hỗ trợ đặt lịch và tra cứu bảng giá, không chẩn đoán | Nguyễn Thị Mỹ Duyên – QA + AI |

## Tài liệu dự án

### Quản lý dự án

- [Project Charter](00_QuanLy/project-charter.md)
- [Ngữ cảnh nghiệp vụ](00_QuanLy/project-context.md)
- [Phân vai nhóm](00_QuanLy/team-roles.md)
- [Kế hoạch](00_QuanLy/ke-hoach.md)

### Phân tích nghiệp vụ

- [Quy trình AS-IS / TO-BE](01_PhanTich/quy-trinh-AS-IS-TO-BE.md)
- [Requirements](01_PhanTich/requirements.md)
- [Business Rules](01_PhanTich/business-rules.md)
- [User Stories](01_PhanTich/user-stories.md)

## Vai trò người dùng chính

- **Quản trị viên:** quản lý tài khoản, quyền truy cập, dịch vụ và bảng giá.
- **Lễ tân:** tiếp nhận yêu cầu, xem lịch bác sĩ và hỗ trợ xác nhận, đổi hoặc hủy lịch trong phạm vi quyền được cấp.
- **Bác sĩ:** xem lịch được phân công và ghi nhận hồ sơ điều trị.
- **Bệnh nhân:** tra cứu dịch vụ/bảng giá, gửi yêu cầu đặt lịch và nhận nhắc lịch.

## Nguyên tắc và giới hạn

- Chỉ người dùng được phân quyền mới được truy cập chức năng tương ứng.
- Lịch hẹn phải phù hợp lịch làm việc của bác sĩ; quy tắc chi tiết về giữ chỗ, thời lượng dịch vụ, nghỉ đột xuất và nhắc lịch cần được nhóm/phòng khám xác nhận.
- Trạng thái lịch hẹn được quản lý riêng với trạng thái điều trị và thanh toán.
- Chatbot chỉ trả lời dựa trên dữ liệu dịch vụ, bảng giá và lịch có trong hệ thống; không tự tạo giá, không chẩn đoán và không báo đặt lịch thành công nếu chưa được hệ thống xác nhận.
- Dùng dữ liệu giả lập trong phát triển và kiểm thử; không đưa thông tin bệnh nhân thật hoặc bí mật truy cập vào repository.

## Trạng thái tài liệu

Các tài liệu phân tích hiện là bản dự thảo do nhóm xây dựng. Phỏng vấn lễ tân được ghi nhận là phỏng vấn giả định và các chính sách nghiệp vụ còn chưa chốt được đánh dấu trong Requirements/Business Rules để xác nhận trước khi đặc tả, triển khai và nghiệm thu.

> README này giới thiệu dự án và tài liệu nghiệp vụ. Hướng dẫn cài đặt/chạy ứng dụng sẽ được bổ sung khi cấu trúc mã nguồn và môi trường triển khai được xác định.