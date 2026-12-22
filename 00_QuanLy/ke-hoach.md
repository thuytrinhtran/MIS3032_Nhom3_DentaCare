# Kế hoạch dự án DentaCare (19/12/2026–30/01/2027)

Kế hoạch chia thành 6 sprint theo giai đoạn. Các trạng thái và số liệu thực tế chưa được cập nhật; deadline nội bộ là đề xuất PM, cần nhóm thống nhất.

| Sprint | Thời gian | Mục tiêu | Việc chính | Người | Trạng thái |
|---|---|---|---|---|---|
| 0 | 19/12–20/12 | Khởi động | Kick-off, rà soát phạm vi và mốc học phần; lập Project Context, rà soát Project Charter, chốt Team Roles, kế hoạch và bảng việc; dựng khung dự án trước BC1. | VT1 – Trinh điều phối; VT4 – Bảo; cả nhóm | Chưa cập nhật |
| 1 | 19/12–24/12 | Phân tích và thiết kế | VT2: AS-IS/TO-BE, Requirements, Business Rules, User Stories toàn hệ thống. Mỗi thành viên làm 2–4 User Stories, Acceptance Criteria và Mockup cho module mình: M1 Trinh, M2 Tú, M3 Vy, M4 Bảo, M5 Duyên. VT3: Prototype, Design System. VT4: ERD, API bản đầu. VT5: Test Plan, thiết kế AI, 10 tình huống thử. Cả nhóm ghi và rà soát AI Usage Log, review hồ sơ, nộp BC1 ngày 24/12 lúc 23:59; trình bày ngày 26/12. | VT1–VT5 theo vai trò/module; VT1 điều phối | Chưa cập nhật |
| 2 | 26/12–01/01 | Đặc tả và lập trình | Ghi nhận góp ý BC1. Mỗi thành viên viết Functional Specification cho module cá nhân; VT2 hỗ trợ kiểm tra tính nhất quán. Bắt đầu code M1–M5 song song; VT4 hỗ trợ API, dữ liệu và tích hợp. | VT1/M1, VT2/M2, VT3/M3, VT4/M4, VT5/M5 | Chưa cập nhật |
| 3 | 02/01–08/01 | Hoàn thiện module | Hoàn thiện code, test và sửa lỗi M1–M5. VT2 cập nhật Requirements và User Stories bản cuối, ghi thay đổi so với BC1. VT3 so sánh Prototype với giao diện thật. VT4 tích hợp API; VT5 chuẩn bị đánh giá AI ít nhất 20 tình huống trước BC2. | VT1–VT5 theo module; VT4 hỗ trợ tích hợp | Chưa cập nhật |
| 4 | 09/01–16/01 | Kiểm thử và phát hành | Rà soát tiến độ/demo code ngày 09/01 (lịch cần xác nhận). Hoàn thiện Functional Specification, code chạy được và ít nhất 8 Test Cases có kết quả cho mỗi module; M5 gọi AI thật. VT4 chốt API, README và deploy; VT5 hoàn thiện Test Report, bug list và đánh giá AI; VT2 hoàn thiện User Guide; VT1 hoàn thiện Release Note, bảng truy vết và tổng kết tiến độ. Review, tích hợp và rà soát AI Usage Log cá nhân trước BC2; nộp ngày 14/01 lúc 23:59, trình bày ngày 16/01. | VT1–VT5 theo vai trò/module; VT1 điều phối | Chưa cập nhật |
| 5 | 17/01–23/01 | Cải thiện sản phẩm | Ghi nhận góp ý sau BC2; chủ module sửa lỗi, VT5 kiểm tra lại. Cập nhật tài liệu khi cần; chuẩn bị dữ liệu và kịch bản demo. | VT1 điều phối; VT1–VT5 theo module/phần việc | Chưa cập nhật |
| 6 | 24/01–29/01 | Chuẩn bị Demo Day | Kiểm tra bản deploy, chạy thử kịch bản, sửa lỗi cuối và chốt phân vai; rà soát AI Usage Log cá nhân. Demo Day ngày 30/01. | VT1 điều phối; VT4 kiểm tra deploy; cả nhóm chạy thử | Chưa cập nhật |

## Kế hoạch và thực tế

| Hạng mục | Kế hoạch | Thực tế | Ghi chú |
|---|---|---|---|
| Số User Stories | 2–4 User Stories cho mỗi module M1–M5 ở BC1, cùng User Stories toàn hệ thống; cập nhật bản cuối và ghi thay đổi so với BC1. | Chưa cập nhật | Cập nhật số lượng sau khi rà soát. |
| Ngày hoàn thành lập trình | M1–M5 có code chạy được trước hạn nộp BC2. | Chưa cập nhật | M5 phải gọi AI thật. |
| Số Test Cases | Ít nhất 8 Test Cases có kết quả cho mỗi module trước BC2. | Chưa cập nhật | Ghi số thực tế và kết quả khi có bằng chứng. |
| Tình huống đánh giá AI | 10 tình huống thử trước BC1; ít nhất 20 tình huống đánh giá trước BC2. | Chưa cập nhật | VT5 phụ trách; AI không chẩn đoán. |
| Lỗi phát hiện và sửa | Ghi nhận lỗi trong kiểm thử, sửa lỗi cần thiết trước BC2 và xử lý góp ý sau BC2. | Chưa cập nhật | Chưa có số liệu xác nhận. |
| Ngày deploy | VT4 chuẩn bị bản deploy trước BC2; kiểm tra lại trước Demo Day. | Chưa cập nhật | Ghi ngày thực tế sau khi triển khai. |
| Mốc báo cáo và Demo Day | BC1: nộp 24/12/2026, 23:59; trình bày 26/12. Rà soát/demo code: 09/01/2027. BC2: nộp 14/01/2027, 23:59; trình bày 16/01. Demo Day: 30/01/2027. | Chưa cập nhật | Lịch rà soát/demo ngày 09/01 cần xác nhận. |

Sản phẩm BC1 gồm Project Context, Project Charter, Team Roles, AS-IS/TO-BE, Requirements, Business Rules, User Stories, Acceptance Criteria, Mockup, Prototype, Design System, ERD, API bản đầu, Test Plan, thiết kế AI, 10 tình huống thử AI và khung dự án. Sản phẩm BC2 gồm Functional Specification và code M1–M5, test cases có kết quả, Requirements/User Stories bản cuối kèm thay đổi, API bản cuối, deploy, User Guide, README, Test Report, bug list, đánh giá AI, Release Note, bảng truy vết và tổng kết tiến độ. Mỗi thành viên tự duy trì AI Usage Log và rà soát trước cả hai báo cáo.
