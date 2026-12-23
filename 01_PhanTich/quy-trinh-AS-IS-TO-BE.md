# Quy trình AS-IS và TO-BE

Người viết: Trần Cẩm Tú (BA). Nguồn: phỏng vấn thử với AI đóng vai nhân viên lễ tân DentaCare. (xem `06_AI_Log/AI_Usage_Log_Tú.md`).

## AS-IS – Quy trình hiện tại

```mermaid
flowchart LR
    A[Khách gọi điện đặt lịch hoặc hỏi giá] --> B[Lễ tân tiếp nhận qua điện thoại]
    B --> C{Nhu cầu chính?}
    C -->|Hỏi giá| D[Lễ tân tra cứu và trả lời]
    D --> E[Giải đáp thông tin dịch vụ]
    E --> F{Khách muốn đặt lịch?}
    F -->|Không| Z([Kết thúc])
    F -->|Có| G[Thu thập thông tin, dịch vụ và giờ mong muốn]
    C -->|Đặt lịch| G
    G --> H[Lễ tân tra lịch bác sĩ và trao đổi giờ]
    H --> I{Có giờ phù hợp?; vẫn có nguy cơ trùng lịch}
    I -->|Có| J[Tiếp nhận / ghi nhận lịch hẹn]
    I -->|Chưa có| K[Trao đổi giờ khác hoặc hẹn liên hệ lại]
    K --> H
    J --> L[Bệnh nhân tự nhớ lịch; thường quên lịch hẹn]
    L --> M{Kết quả lịch hẹn?}
    M -->|Đến khám| N[Bác sĩ khám; ghi nhận điều trị và thanh toán]
    M -->|Quên / không đến| O[Khách không đến lịch hẹn]
    N --> Z
    O --> Z
    P[Lịch bác sĩ thay đổi] --> Q[Cần rà soát lịch liên quan; có nguy cơ bỏ sót hoặc cập nhật chậm]
    Q --> R[Nhân viên cần liên hệ bệnh nhân và thống nhất phương án]
    R --> S[Cập nhật phương án lịch]
    S --> Z
```

| Bước | Vấn đề | Hậu quả |
| --- | --- | --- |
| P, Q, R, S | Lịch bác sĩ thay đổi phải rà soát và liên hệ bệnh nhân thủ công. | Dễ bỏ sót hoặc cập nhật chậm, khách phải dời lịch gấp. |
| H, I | Lễ tân tra lịch và trao đổi giờ thủ công, chưa có nguồn lịch chung đáng tin. | Mất thời gian, có nguy cơ trùng lịch. |
| J, K | Ghi nhận lịch và hẹn liên hệ lại không được quản lý tập trung. | Quên gọi lại, sót hoặc lệch lịch hẹn. |
| L, M, O | Bệnh nhân tự nhớ lịch, không có bước nhắc hẹn. | Khách quên hẹn hoặc không đến, trống giờ bác sĩ. |
| B, D | Lễ tân dò sổ để báo giá cho khách hỏi giá. | Tốn thời gian và có thể báo nhầm giá do sử dụng nhầm bảng giá cũ. |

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
| Cho bệnh nhân gửi yêu cầu trực tuyến/chatbot và giúp lễ tân tra lịch trên một màn hình. | Giảm thời gian tiếp nhận so với gọi điện; hướng tới dưới 2 phút cho toàn luồng đặt lịch (MT-01). | M2, M3, M5 |
| Quản trị viên cập nhật bảng giá tập trung; bệnh nhân tra cứu hoặc hỏi chatbot. | Giảm các cuộc gọi hỏi giá lặp lại; chatbot chỉ trả lời giá có trong hệ thống (MT-03). | M1, M5 |
| Quản lý ca/ngày nghỉ và kiểm tra giờ trống cùng lịch đang chiếm chỗ trước khi nhận/xác nhận hẹn. | Hạn chế lịch trùng hoặc ngoài giờ; theo dõi MT-02 sau khi nhóm thống nhất lại mục tiêu. | M2, M3 |
| Gửi thông báo xác nhận và nhắc lịch cho lịch đã xác nhận; quản lý trạng thái theo luồng Chờ xác nhận → Đã xác nhận → Đang khám → Hoàn thành, hoặc Đã hủy/Vắng mặt. | Giúp bệnh nhân nắm lịch và giảm nguy cơ quên hẹn. | M3 |
| Hiển thị lịch hẹn bị ảnh hưởng khi ca/ngày nghỉ thay đổi; hỗ trợ nhân viên cập nhật và lưu lịch sử. | Giảm nguy cơ bỏ sót lịch cần xử lý hoặc thông báo cho bệnh nhân. | M2, M3 |
