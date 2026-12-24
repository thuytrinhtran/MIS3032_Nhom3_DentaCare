# Design System v1 – DentaCare

Người viết: VT3 - Trương Hoàng Khánh Vy (UI/UX + Frontend). 
Thiết kế cho **lễ tân** thao tác nhanh khi vừa nghe điện thoại vừa nhập lịch trên PC/máy tính bảng, và **khách hàng** tra cứu dễ dàng trên điện thoại: chữ rõ, nút to, ít bước.

## Màu sắc

| Token | Giá trị | Dùng cho |
| --- | --- | --- |
| `--mau-chinh` | #0B63CE | Thanh điều hướng trên cùng, nút chính, liên kết, điểm nhấn y tế/nha khoa |
| `--mau-chinh-dam` | #084EA3 | Nút khi rê chuột |
| `--mau-chinh-nhat` | #E0F2FE | Tiêu đề bảng, nền nút phụ khi rê chuột, badge trạng thái chờ |
| `--mau-nen` | #F8FAFC | Nền trang |
| `--mau-chu` / `--mau-chu-phu` | #1E293B / #64748B | Chữ chính / chữ phụ |
| `--mau-thanh-cong` | #15803D | Thông báo thành công, gợi ý khách cũ, trạng thái Đã xác nhận / Đã gửi |
| `--mau-canh-bao` | #D97706 | Banner cảnh báo lịch bị ảnh hưởng, trạng thái Đang khám |
| `--mau-loi` | #DC2626 | Lỗi nhập liệu, lỗi tải/lưu, nhãn Quá giờ, nút Hủy lịch |

Màu nhãn trạng thái lịch hẹn & ô lịch:
- `CHO_XAC_NHAN` (Chờ xác nhận) / `Chờ lễ tân tạo lịch`: xanh dương nhạt
- `DA_XAC_NHAN` (Đã xác nhận) / `Đã gửi` (Email): xanh lá nhạt
- `DA_DEN` (Đã đến): tím/indigo nhạt
- `DANG_KHAM` (Đang khám): cam nhạt
- `HOAN_TAT` (Hoàn tất) / `Chưa gửi` (Email): xám nhạt
- `DA_HUY` / `VANG_MAT` (Đã hủy / Không đến) / `Quá giờ` / `Lỗi tải dữ liệu`: đỏ nhạt (class `.tt-<TRANG_THAI>`)
- **Khung giờ nghỉ / Nghỉ trưa / Bác sĩ nghỉ**: nền xám nhạt, viền xám, khóa không nhận lịch
- **Ô giờ trống**: chữ `Trống` màu xám nhạt, viền nét đứt (`dashed`)

Màu phân biệt 4 bác sĩ:

| Token | Màu viền / nhấn | Màu nền nhạt | Dùng cho |
| --- | --- | --- | --- |
| `--bs-a` | `#7C3AED` (Tím) | `#F5F3FF` | BS. Nguyễn Văn A |
| `--bs-b` | `#DB2777` (Hồng đậm) | `#FDF2F8` | BS. Trần Thị B |
| `--bs-c` | `#6D4C41` (Nâu đất) | `#EFEBE9` | BS. Phạm Minh C |
| `--bs-d` | `#4F46E5` (Chàm) | `#EEF2FF` | BS. Lê Hoàng D |

## Chữ và khoảng cách

- Font: `Inter`, dự phòng `Segoe UI`, `Arial`. Chữ thân **16px**; tiêu đề trang **24px**; chữ phụ **14px**; không dùng chữ nhỏ hơn **13px**.
- Bo góc **10px**; khoảng cách theo bội số **8px**.

## Thành phần (Components)

| Thành phần | Class | Quy tắc |
| --- | --- | --- |
| Thanh điều hướng | `.thanh-dieu-huong` | Nền `#0B63CE`, logo DentaCare bên trái, các mục điều hướng ở giữa, tên nhân viên + nút `Đăng xuất` nền trắng bên phải |
| Nút chính | `.nut` | Cao tối thiểu **44px**; mỗi màn hình 1 nút chính |
| Nút phụ | `.nut .nut-phu` | Viền xanh, nền trắng (ví dụ: `Lịch quá giờ`, `Về danh sách lịch`, `Đặt lịch khác`) |
| Nút nguy hiểm | `.nut .nut-nguy` | Chỉ cho Hủy lịch / Đánh dấu vắng mặt, bắt buộc có hộp xác nhận |
| Nút lớn | `.nut-lon` | Cao **56px**, rộng 100%: `Lưu yêu cầu lịch hẹn`, `Thử lưu lại`, `Đăng nhập`, `Xác nhận đến` (disable màu xám khi chưa chọn khung giờ) |
| Ô nhập | `input`, `select` | Cao **44px**; nhãn đậm phía trên; lỗi đỏ ngay dưới ô (`.loi-truong`) |
| Thẻ | `.the` | Nền trắng, viền xám, đệm 20px (dùng cho form, `Tóm tắt yêu cầu đặt lịch`, `Thông tin lịch hẹn`, `Lịch sử trạng thái`) |
| Thông báo | `.bao-ok`, `.bao-canh-bao`, `.bao-loi` | `.bao-ok` (xanh) cho gợi ý khách cũ / tạo thành công; `.bao-canh-bao` (vàng cam) cho cảnh báo lịch bị ảnh hưởng; `.bao-loi` (đỏ nhạt) cho lỗi lưu/tải |
| Popup thông báo | `.modal` | Nền trắng bo góc, nút đóng `×`, hiển thị `.bao-ok` và tối đa 2 nút hành động (`Xem & Xác nhận`, `Đặt lịch khác`) |
| Nhãn trạng thái | `.nhan .tt-*` | Bo tròn, chữ 13px đậm |
| Tab lọc | `.tab` | Nút bo tròn, tab đang chọn tô xanh |

## Trạng thái màn hình bắt buộc

Mỗi màn hình có dữ liệu phải xử lý đủ 3 trạng thái:
1. **Đang tải:** `"Đang tải..."`
2. **Rỗng:** `.rong` hiển thị thông báo rõ nguyên nhân và hướng xử lý (ví dụ: `"Không có khung giờ trống"`, `"Chưa có yêu cầu đặt lịch"`, `"Không tìm thấy lịch hẹn"` kèm nút quay lại/đổi điều kiện).
3. **Lỗi:** `.bao-loi` hoặc badge `"Lỗi tải dữ liệu"` hiển thị thông báo lỗi tiếng Việt cụ thể kèm nút hành động phục hồi (`"Thử lại"` khi lỗi tải danh sách/chi tiết, `"Thử lưu lại"` và giữ nguyên dữ liệu đã nhập khi lỗi lưu).
