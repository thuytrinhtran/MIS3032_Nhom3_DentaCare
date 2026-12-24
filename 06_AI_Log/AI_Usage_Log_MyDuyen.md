# AI Usage Log v1 – Mỹ Duyên (VT5 QA + AI, module M5)

| Ngày | Việc | Công cụ | Prompt tóm tắt | AI làm | Mình kiểm tra và sửa | Kết quả lưu ở |
| --- | --- | --- | --- | --- | --- | --- |
| 23/12/2026 | Xác định việc cần làm cho BC1 | Claude | Được phân VT5 và M5 thì cần làm gì, dùng thư mục nào | Liệt kê đầu việc, thư mục và file cần tạo | Gửi thêm yêu cầu của môn, Project Charter và ngữ cảnh nghiệp vụ để đối chiếu | Không lưu file |
| 23/12/2026 | Hiểu bài toán VT5 | Claude | Dựa vào bài VT3 để viết phần VT5 | Bản nháp 4 mục, ban đầu là file Word | Yêu cầu chuyển sang Markdown giống User Stories | `01_PhanTich/hieu-bai-toan-VT5.md` |
| 23–24/12/2026 | User Stories và AC M5 | Claude | Viết US, AC M5 theo mẫu nhóm và mẫu tham khảo | 4 User Stories và AC dạng Given/When/Then; mã BR ban đầu lấy theo VT3 bị sai | Yêu cầu trình bày theo mẫu; gửi US M1, business-rules và requirements để sửa theo giá dạng khoảng và đúng mã | `01_PhanTich/user-stories-M5.md`, `acceptance-criteria-M5.md` |
| 23–24/12/2026 | Mockup chatbot | Claude, html.to.design (Figma) | Sửa mockup theo Figma của nhóm; thêm màn lỗi, rỗng | Prompt và file HTML các màn chatbot | Đối chiếu với giao diện nhóm, đưa các màn lên Figma và hỏi lại đã đủ chưa | Figma DentaCare, `02_ThietKe` |
| 23–24/12/2026 | Thiết kế AI | Claude | Tạo tài liệu thiết kế AI cho M5 | Input, prompt, output mẫu, cách xử lý khi AI sai | Gửi business-rules để cập nhật quy tắc giá và trạng thái lịch | `02_ThietKe/thiet-ke-AI-M5.md` |
| 23–24/12/2026 | Test Plan toàn hệ thống | Claude | Viết Test Plan 5 module theo mẫu WashGo | Phạm vi, loại test, tiêu chí đạt, tiêu chí đánh giá chatbot | Yêu cầu đổi bố cục theo mẫu và bao đủ toàn hệ thống theo danh sách công việc | `04_Test/test-plan.md` |
| 24/12/2026 | 10 tình huống thử chatbot | Claude | Bộ tình huống này có khớp business rules không; gộp thành 10 | Chỉ ra 3 câu cần sửa và trường hợp thiếu, gộp thành 10 câu | Đưa bộ tình huống của mình để rà soát; giới hạn đúng 10 câu | `04_Test/10-tinh-huong-thu-AI-M5.md` |
| 24/12/2026 | Cập nhật theo dữ liệu mới của nhóm | Claude | Đối chiếu REQ, BR, quy trình và user stories mới; chỉ sửa các file cần thiết | Sửa Test Plan, 10 tình huống, AC, thiết kế AI; nêu các điểm chưa khớp | Gửi bản tài liệu mới của nhóm; giới hạn không tạo lại User Stories, Hiểu bài toán, mockup | `01_PhanTich`, `02_ThietKe`, `04_Test` |
| 24/12/2026 | Đổi luồng đặt lịch M5 | Claude | Chatbot lấy thông tin chuyển lễ tân, lễ tân tạo lịch Chờ xác nhận; file nào đổi | Sửa US, AC, thiết kế AI, tình huống, Test Plan, Hiểu bài toán | Đưa ra nghiệp vụ mới của chatbot | `01_PhanTich`, `02_ThietKe`, `04_Test` |

**Bài học:** AI giúp soạn nháp nhanh nhưng có thể sai khi thiếu tài liệu gốc. Ví dụ, mã BR ban đầu lấy theo bài của VT3 không khớp file business-rules của nhóm, phải gửi file gốc để sửa. Vì vậy cần đối chiếu với REQ, BR và tài liệu của các module liên quan trước khi nộp.
