# Quy trình AS-IS và TO-BE

Người viết: Trần Cẩm Tú (BA). Nguồn: phỏng vấn thử với AI đóng vai nhân viên lễ tân DentaCare. (xem `06_AI_Log/AI_Usage_Log_Tú.md`).

## AS-IS – Quy trình hiện tại

```mermaid
flowchart LR
    A[Khách gọi điện đặt lịch hoặc hỏi thông tin] --> B[Lễ tân tiếp nhận nhu cầu]
    B --> C{Nhu cầu chính?}
    C -->|Hỏi giá| D[Lễ tân tra cứu và thông báo giá]
    D --> E[Giải đáp thông tin dịch vụ]
    E --> F{Khách muốn đặt lịch?}
    F -->|Không| Z([Kết thúc])
    F -->|Có| G[Thu thập thông tin, dịch vụ và giờ mong muốn]
    C -->|Đặt lịch| G
    G --> H[Tra lịch bác sĩ và trao đổi giờ phù hợp]
    H --> I{Có giờ phù hợp?}
    I -->|Có| J[Tiếp nhận / ghi nhận lịch hẹn]
    I -->|Chưa có| K[Trao đổi giờ khác hoặc hẹn liên hệ lại]
    K --> H
    J --> L[Khách tự nhớ lịch; hiện trạng thường quên lịch]
    L --> M{Kết quả lịch hẹn?}
    M -->|Đến khám| N[Bác sĩ khám; ghi nhận điều trị và thanh toán]
    M -->|Quên / không đến| O[Khách không đến lịch hẹn]
    N --> Z
    O --> Z
    P[Bác sĩ báo nghỉ hoặc đổi ca] --> Q[Lễ tân rà sổ lịch thủ công]
    Q --> R[Liên hệ từng khách để đổi hoặc hủy]
    R --> S[Cập nhật sổ / giấy ghi chú]
    S --> Z
```

| Bước | Vấn đề hiện tại | Hậu quả |
| --- | --- | --- |
| L, M | Bệnh nhân thường quên lịch; chưa có chi tiết về cách nhắc lịch hiện tại. | Có nguy cơ khách không đến lịch hẹn. |
| H, J | Cách tra cứu lịch, ghi nhận lịch và kiểm soát trùng chưa được mô tả trong tài liệu nguồn; sơ đồ giả định lễ tân phối hợp với lịch bác sĩ. | Cần xác nhận quy trình hiện tại và điểm dễ sai với lễ tân. |
| D, E | Nhu cầu tra cứu dịch vụ/bảng giá được nêu trong Charter, nhưng cách quản lý bảng giá hiện nay chưa được xác nhận. | Cần thống nhất nguồn giá hiện hành và người cập nhật. |
| P–S | Charter nêu rủi ro lịch bác sĩ thay đổi là nội dung cần xem xét, chưa phải hiện trạng đã khảo sát. | Cần xác nhận cách phát hiện lịch bị ảnh hưởng và liên hệ bệnh nhân. |

## TO-BE – Quy trình đề xuất với DentaCare

```mermaid
flowchart TD
    A[Người được phân quyền cập nhật ca làm / ngày nghỉ] --> B[Hệ thống kiểm tra quy tắc ca và lịch hiện có]
    B --> C{Có lịch hẹn bị ảnh hưởng?}
    C -->|Có| D[Hiển thị danh sách lịch cần xử lý]
    D --> E[Lễ tân liên hệ bệnh nhân và thống nhất phương án]
    E --> F[Cập nhật đổi / hủy lịch, lưu lịch sử]
    C -->|Không| G[Lưu lịch làm việc]
    F --> G
    H[Khách dùng website, chatbot, điện thoại hoặc đến quầy] --> I{Hỏi giá hay đặt lịch?}
    I -->|Hỏi giá| J[Tra bảng giá dịch vụ hiện hành]
    J --> K{Tiếp tục đặt lịch?}
    K -->|Không| Z([Kết thúc])
    K -->|Có| L
    I -->|Đặt lịch| L[Chọn dịch vụ, bác sĩ nếu có và thời gian mong muốn]
    L --> M[Hệ thống kiểm tra ca làm, ngày nghỉ và lịch đang chiếm chỗ]
    M --> N{Khung giờ hợp lệ?}
    N -->|Không| L
    N -->|Có| O[Lưu yêu cầu ở trạng thái Chờ xác nhận]
    O --> P[Lễ tân xác nhận hoặc đề nghị khách chọn giờ khác]
    P --> Q{Được xác nhận?}
    Q -->|Không| R[Cập nhật trạng thái phù hợp và thông báo kết quả]
    Q -->|Có| S[Cập nhật Đã xác nhận và gửi thông báo]
    S --> T[Gửi nhắc lịch theo chính sách đã thống nhất]
    T --> U{Kết quả buổi hẹn?}
    U -->|Khách đến| V[Khám; cập nhật lịch Hoàn thành]
    U -->|Khách vắng| W[Cập nhật Không đến]
    V --> X[Quản lý hồ sơ điều trị và thanh toán riêng]
    W --> Z
    X --> Z
    R --> Z
```

| Thay đổi đề xuất | Vấn đề được xử lý | Module |
| --- | --- | --- |
| Quản lý hồ sơ bác sĩ, ca làm, ngày nghỉ và khung giờ nhận lịch tập trung. | Giảm thời gian tra cứu thủ công; kiểm tra lịch nhất quán theo từng bác sĩ. | M2 |
| Kiểm tra lịch đang chiếm chỗ và hiển thị giờ phù hợp trước khi tiếp nhận yêu cầu. | Hạn chế xếp trùng và tiếp nhận lịch ngoài ca. | M2, M3 |
| Liệt kê lịch bị ảnh hưởng khi đổi ca/nghỉ; hỗ trợ xử lý và lưu lịch sử. | Giảm nguy cơ bỏ sót bệnh nhân cần liên hệ. | M2, M3 |
| Quản lý trạng thái lịch hẹn và gửi thông báo/nhắc lịch theo chính sách được xác nhận. | Giúp lễ tân và bệnh nhân theo dõi kết quả đặt lịch rõ ràng hơn. | M3 |
| Tra cứu bảng giá hiện hành; chatbot hỗ trợ câu hỏi trong phạm vi, không chẩn đoán. | Hạn chế cung cấp giá cũ và phản hồi ngoài phạm vi chuyên môn. | M1, M5 |
| Lưu trạng thái lịch hẹn riêng với hồ sơ điều trị và thanh toán. | Tránh nhầm lẫn giữa việc đến khám, tiến độ điều trị và khoản thu. | M3, M4 |