# Phân tích nghiệp vụ – DentaCare

Thư mục này lưu các tài liệu phân tích nghiệp vụ của dự án DentaCare. Người phụ trách BA: **Trần Cẩm Tú (VT2)**. Nội dung được xây dựng từ Project Charter, Project Context và phỏng vấn giả định lễ tân; các chính sách, số liệu chưa được xác nhận được đánh dấu để nhóm/phòng khám rà soát.

## Tài liệu

| Tài liệu | Nội dung |
| --- | --- |
| [Quy trình AS-IS / TO-BE](quy-trinh-AS-IS-TO-BE.md) | Quy trình tiếp nhận lịch hiện tại, vấn đề và quy trình đề xuất cho DentaCare. |
| [Requirements](requirements.md) | Yêu cầu chức năng và phi chức năng, ưu tiên, module, vai trò nguồn yêu cầu và liên kết User Story. |
| [Business Rules](business-rules.md) | Quy tắc nghiệp vụ dự thảo, ví dụ minh họa, module áp dụng và test dự kiến. |
| [User Stories](user-stories.md) | User Story và Acceptance Criteria cho các module M1–M5. |

## Phạm vi phân tích

- **Trọng tâm VT2 / M2:** quản lý hồ sơ bác sĩ, lịch làm việc, ngày nghỉ và tra cứu lịch theo bác sĩ.
- Các phần M1, M3, M4 và M5 được mô tả ở mức yêu cầu/liên kết nghiệp vụ để bảo đảm quy trình thống nhất; chủ module tương ứng cần rà soát và xác nhận nội dung.
- Bối cảnh chính: phòng khám có 4 bác sĩ; bệnh nhân hiện đặt lịch qua điện thoại và thường quên lịch hẹn.
- Chatbot chỉ hỗ trợ đặt lịch và tra cứu bảng giá có trong hệ thống; không chẩn đoán hoặc đề xuất phác đồ.

## Quy ước đọc tài liệu

- Ngày, giờ, giá, tài khoản và mã hồ sơ dùng trong Acceptance Criteria/Business Rules là **dữ liệu giả lập để kiểm thử**, không phải dữ liệu thật đã được phòng khám xác nhận.
- “Nguồn yêu cầu” trong Requirements là vai trò/người có nhu cầu chức năng; các vai trò suy ra từ tài liệu dự án hoặc phỏng vấn giả định cần xác nhận.
- Quy tắc về lịch Chờ xác nhận có giữ chỗ, thời lượng dịch vụ, quyền cập nhật lịch, xử lý bác sĩ nghỉ, thời điểm/kênh nhắc lịch và tên trạng thái “Không đến/Vắng mặt” vẫn cần thống nhất.
- Mã test và nơi áp dụng trong code ở Business Rules là dự kiến cho giai đoạn triển khai, không khẳng định đã được cài đặt hoặc kiểm thử.

## Trạng thái

Các tài liệu là bản dự thảo phân tích ngày **22/12/2026**. Trước khi đặc tả và nghiệm thu, nhóm cần rà soát tính nhất quán giữa AS-IS/TO-BE, Requirements, Business Rules và User Stories; các nội dung phỏng vấn giả định cần được xác nhận với phòng khám.

