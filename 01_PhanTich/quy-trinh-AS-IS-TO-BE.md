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
flowchart LR
    subgraph M1["M1 · Tài khoản, phân quyền, dịch vụ và bảng giá"]
        A["Quản trị viên quản lý tài khoản, quyền, dịch vụ và bảng giá hiện hành"]
    end

    subgraph M2["M2 · Bác sĩ và lịch làm việc"]
        B["Quản trị viên quản lý bác sĩ, ca làm và ngày nghỉ"]
        C["Bác sĩ gửi yêu cầu nghỉ<br/>Chờ duyệt"]
        D{"Quản trị viên duyệt?"}
        E["Kiểm tra lịch hẹn bị ảnh hưởng<br/>Lễ tân xử lý trước khi lưu thay đổi"]
        B --> C --> D
        D -->|"Duyệt"| E --> B
        D -->|"Từ chối"| B
    end

    subgraph M3["M3 · Đặt lịch và nhắc lịch"]
        F["Lễ tân tiếp nhận yêu cầu<br/>qua điện thoại"]
        G["Nhập thông tin bắt buộc<br/>dịch vụ, bác sĩ, ngày giờ, liên hệ"]
        H["Kiểm tra dịch vụ được phân công,<br/>ca làm, ngày nghỉ và lịch đang chiếm chỗ"]
        I{"Khung giờ hợp lệ?"}
        J["Lưu lịch hợp lệ:<br/>đặt trực tiếp: Đã xác nhận;<br/>yêu cầu chatbot: Chờ xác nhận"]
        K["Đề nghị chọn giờ hoặc bác sĩ khác"]
        L{"Lễ tân xử lý lịch đã lưu"}
        M["Cập nhật Đã hủy<br/>lưu lý do và lịch sử;<br/>giải phóng khung giờ"]
        N["Gửi Email xác nhận sau khi lưu<br/>Đã xác nhận; nhắc trước 24 giờ"]
        O{"Khách đến?"}
        P["Quá giờ hẹn 15 phút:<br/>hiển thị Quá giờ để lễ tân liên hệ"]
        Q["Lễ tân cập nhật Vắng mặt<br/>giải phóng khung giờ"]
        R["Bác sĩ khám<br/>lịch chuyển Đang khám"]
        S["Lịch chuyển Hoàn thành"]
        T["Khách tự tra cứu bằng mã lịch<br/>và 4 số cuối SĐT; có thể phản hồi<br/>sẽ đến khi lịch Chờ xác nhận"]
        U["Lễ tân xác nhận chính thức<br/>sau khi lưu lịch hợp lệ"]
        F --> G --> H --> I
        I -->|"Không"| K --> G
        I -->|"Có"| J
        J -->|"Đặt trực tiếp"| N --> O
        J -->|"Yêu cầu chatbot"| U
        J -->|"Khách tự tra cứu (nếu có)"| T --> U
        U -->|"Sau khi lưu Đã xác nhận"| N
        J --> L
        L -->|"Đổi giờ"| H
        L -->|"Hủy lịch"| M

        O -->|"Đến"| R --> AC --> S
        O -->|"Chưa đến"| P --> Q
    end

    subgraph M5["M5 · Chatbot tra giá và hỗ trợ đặt lịch"]
        V["Bệnh nhân hỏi giá hoặc gửi yêu cầu đặt lịch"]
        W["Tra bảng giá hiện hành từ M1<br/>Không có giá: hướng dẫn liên hệ lễ tân"]
        X["Chatbot thu thập thông tin đặt lịch<br/>và kiểm tra khung giờ"]
        Y{"Thông tin và giờ hợp lệ?"}
        Z["Gợi ý khung giờ trống khác"]
        AA["Chuyển thông tin cho lễ tân<br/>để nhập lịch Chờ xác nhận;<br/>chatbot không báo đặt thành công"]
        AB["Không chẩn đoán / kê thuốc;<br/>khiếu nại hoặc không hiểu: chuyển lễ tân;<br/>dấu hiệu nguy hiểm: khuyên gọi 115"]
        AC0{"Nhu cầu?"}
        V --> AC0
        AC0 -->|"Tra giá"| W
        AC0 -->|"Đặt lịch"| X --> Y
        Y -->|"Không"| Z --> X
        Y -->|"Có"| AA
        AC0 -->|"Tư vấn / khiếu nại"| AB
    end

    subgraph M4["M4 · Hồ sơ điều trị và thanh toán"]
        AC["Bác sĩ ghi và lưu hồ sơ điều trị<br/>trong lượt khám hợp lệ"]
        AD["Lễ tân ghi nhận khoản đã thu<br/>sau khi hồ sơ hoàn thành"]
        AE["Thanh toán chuyển Đã thanh toán;<br/>lịch và hồ sơ giữ trạng thái riêng"]
        S --> AD --> AE
    end

    A --> W
    A --> H
    B --> H
    E --> H
    F --> G
    AA --> G
    T --> U
    S --> AC
```

| Thay đổi | Giải quyết vấn đề | Module |
| --- | --- | --- |
| Quản lý tài khoản, quyền, dịch vụ và bảng giá hiện hành tập trung; chatbot tra cứu cùng nguồn giá. | Hạn chế truy cập sai quyền, dùng nhầm giá cũ hoặc chatbot tự tạo giá. | M1, M5 |
| Quản trị viên quản lý bác sĩ, ca và ngày nghỉ; yêu cầu nghỉ chỉ làm đổi lịch sau khi duyệt, lịch bị ảnh hưởng được xử lý trước khi lưu. | Giữ lịch làm việc nhất quán và tránh bỏ sót lịch khi thay đổi ca/ngày nghỉ. | M2, M3 |
| Kiểm tra bác sĩ đang hoạt động, được phân công dịch vụ, giờ làm/nghỉ và lịch đang chiếm chỗ trước khi nhận hoặc xác nhận lịch. | Ngăn đặt ngoài giờ, sai phân công hoặc trùng lịch; lịch Đã hủy và Vắng mặt không giữ chỗ. | M2, M3 |
| Tách luồng đặt trực tiếp của lễ tân (xác nhận ngay khi hợp lệ) khỏi yêu cầu chatbot (chuyển lễ tân nhập, giữ Chờ xác nhận đến khi lễ tân xác nhận). | Tránh báo đặt thành công hoặc gửi Email xác nhận trước khi lịch được lưu ở trạng thái Đã xác nhận. | M3, M5 |
| Lễ tân xem, đổi hoặc hủy lịch có lý do và lịch sử thao tác; lịch Đã xác nhận được nhắc trước 24 giờ, lịch quá 15 phút được đánh dấu Quá giờ để xử lý. | Giúp theo dõi lịch và liên hệ khách kịp thời; Email lỗi không làm gián đoạn quản lý lịch cốt lõi. | M3 |
| Sau lượt khám, bác sĩ lưu hồ sơ điều trị; lễ tân ghi nhận khoản đã thu riêng, không làm đổi trạng thái lịch hoặc hồ sơ. | Bảo đảm dữ liệu lượt khám, điều trị và thanh toán được quản lý độc lập, có liên kết. | M3, M4 |
| Chatbot chỉ tra giá hiện hành và hỗ trợ gửi yêu cầu; không chẩn đoán/kê thuốc, bảo vệ thông tin lịch và chuyển tình huống cần hỗ trợ cho lễ tân. | Hạn chế thông tin sai, lộ dữ liệu bệnh nhân và tư vấn vượt phạm vi. | M5, M1, M3 |

### Đối chiếu tính nhất quán

- Các nhánh trên bám theo REQ-01–15, BR-01–21 và US-M1 đến US-M5: nguồn giá và phân quyền (M1), bác sĩ/lịch làm việc (M2), đặt lịch/nhắc lịch/tra cứu (M3), điều trị/thanh toán (M4), chatbot (M5).
- Luồng chatbot được thể hiện là **gửi thông tin → lễ tân nhập lịch Chờ xác nhận → lễ tân xác nhận chính thức**; phản hồi “sẽ đến” của khách qua `/tra-cuu` chỉ chuyển về màn hình lễ tân, không tự xác nhận lịch.
- Cần thống nhất cách gọi trạng thái lịch giữa tài liệu: dùng **Hoàn thành** theo project-context và REQ-13 (US-M4 có chỗ ghi “Hoàn tất”); dùng **Vắng mặt** làm tên trạng thái (US-M3 có chỗ ghi “Vắng mặt (Không đến)”, cuộc họp ghi “Không đến”). **Quá giờ** là nhãn xử lý sau 15 phút, không thay thế trạng thái lịch.
- Luồng M4 cũng cần chốt thời điểm hoàn tất lượt khám: US-M4-01 ghi hồ sơ có thể được lưu trong khi lịch vẫn “Đang khám”, còn US-M4-02 yêu cầu lịch đã “Hoàn tất” trước khi ghi nhận thanh toán; cần thống nhất cách dùng “Hoàn tất/Hoàn thành” và điều kiện chuyển bước trước khi triển khai.
- REQ-10 và US-M3-03 cùng quy định Email nhắc trước 24 giờ; BR-10 thêm thao tác lễ tân gửi nhắc lịch ngày mai. Khi gửi lỗi, cần hiển thị danh sách Email lỗi/cho gửi lại, không làm sai trạng thái lịch.
