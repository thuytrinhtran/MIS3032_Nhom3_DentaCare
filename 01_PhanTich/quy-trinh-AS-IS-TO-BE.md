# Quy trình AS-IS và TO-BE

Người viết: Trần Cẩm Tú (BA). Nguồn: phỏng vấn thử với AI đóng vai nhân viên lễ tân DentaCare - Phòng khám nha khoa  (xem `06_AI_Log_Tu.md`), xác nhận lại với chủ phòng khám ngày 22/12/2026.

## AS-IS – Quy trình hiện tại (đặt lịch qua điện thoại)

```mermaid
flowchart LR
  A[Khách gọi điện đặt lịch] --> B[Lễ tân hỏi dịch vụ và ngày mong muốn]
  B --> C[Lễ tân dò ghi chú lịch của 4 bác sĩ]
  C --> D{Khung giờ phù hợp?}
  D -- Không --> E[Lễ tân dò lại và trao đổi giờ khác]
  E --> C
  D -- Có --> F[Lễ tân ghi nhận yêu cầu]
  F --> G[Lễ tân chốt và xác nhận lịch]
  G --> H[Lễ tân nhắc lịch thủ công khi rảnh]
  H --> I{Khách có đến?}
  I -- Có --> J[Khám; điều trị và thanh toán theo tiến độ riêng]
  I -- Không --> K[Khách quên lịch hoặc Không đến]
  L[Khách gọi hỏi giá] --> M[Lễ tân dò bảng giá và trả lời]
  N[Bác sĩ báo đổi lịch hoặc nghỉ đột xuất] --> O[Lễ tân rà từng lịch và gọi khách đổi/hủy]
```

| Bước | Vấn đề | Hậu quả |
| --- | --- | --- |
| B, C | Không có màn hình lịch chung trực quan; lễ tân dò qua nhiều ghi chú và có thể nhầm trạng thái Chờ xác nhận, Đã hủy hoặc Không đến. | Mất thời gian khi cuộc gọi dồn dập, có nguy cơ hiểu sai khung giờ còn trống. |
| G, H | Xác nhận và nhắc lịch được thực hiện thủ công khi lễ tân rảnh. | Dễ bỏ sót nhắc lịch; khách quên hẹn hoặc Không đến. |
| L, M | Lễ tân phải dò bảng giá mỗi khi khách hỏi; giá có thể thay đổi khi dịch vụ được cập nhật. | Có nguy cơ báo giá cũ; dự thảo Charter ước lượng 8–12 cuộc gọi hỏi giá/ngày, cần xác nhận. |
| N, O | Khi bác sĩ đổi lịch/nghỉ đột xuất, lễ tân phải rà từng lịch và gọi khách. | Tốn công, có nguy cơ bỏ sót khách bị ảnh hưởng. |
| J | Trạng thái lịch hẹn không phải lúc nào cũng cùng tiến độ với hồ sơ điều trị và thanh toán. | Nếu không quản lý riêng, nhân viên dễ nhầm trạng thái các nghiệp vụ. |

## TO-BE – Quy trình với DentaCare

```mermaid
flowchart LR
  A[Quản trị viên quản lý tài khoản, dịch vụ và bảng giá] --> B[Nhân viên được phân quyền cập nhật bác sĩ và lịch làm việc]
  B --> C[Khách hoặc lễ tân chọn bác sĩ, dịch vụ, ngày và giờ]
  C --> D{Khung giờ làm việc và còn khả dụng?}
  D -- Không --> E[Thông báo và chọn khung giờ khác]
  E --> C
  D -- Có --> F[Tạo lịch Chờ xác nhận]
  F --> G[Lễ tân xác nhận lịch]
  G --> H[Thông báo trạng thái lịch cho khách]
  H --> I[Hệ thống tự nhắc lịch đã xác nhận]
  I --> J[Khách đến; bác sĩ xem lịch được phân công]
  B --> K[Bác sĩ đổi lịch hoặc nghỉ]
  K --> L[Hệ thống liệt kê lịch hẹn bị ảnh hưởng]
  L --> M[Lễ tân liên hệ khách và cập nhật lịch]
  N[Khách hỏi giá] --> O[Chatbot tra cứu bảng giá hiện hành]
  O --> P[Trả lời theo dữ liệu, không chẩn đoán]
```

| Thay đổi | Giải quyết vấn đề | Module |
| --- | --- | --- |
| Lịch chung theo bác sĩ, hiển thị rõ trạng thái lịch hẹn | Lễ tân tra cứu trực quan, hạn chế nhầm lịch Chờ xác nhận, Đã hủy và Không đến. | M2, M3 |
| Kiểm tra lịch làm việc và khung giờ trước khi xác nhận | Hạn chế đặt ngoài giờ hoặc trùng lịch; cần thống nhất trạng thái nào giữ chỗ. | M2, M3 |
| Tự động nhắc lịch đã xác nhận | Giảm nhắc thủ công và nguy cơ khách quên hẹn. | M3 |
| Liệt kê lịch bị ảnh hưởng khi bác sĩ đổi lịch/nghỉ | Giảm rà soát thủ công và nguy cơ bỏ sót khách cần thông báo. | M2, M3 |
| Chatbot tra cứu bảng giá hiện hành; Quản trị viên quản lý dịch vụ/bảng giá | Hạn chế báo giá cũ; chatbot không chẩn đoán. | M1, M5 |
| Quản lý riêng trạng thái lịch hẹn, điều trị và thanh toán | Tránh nhầm lẫn giữa các tiến độ nghiệp vụ. | M3, M4 |


