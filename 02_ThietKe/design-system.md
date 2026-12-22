# Design System v1 – DentaCare

Người viết: VT3 (UI/UX + Frontend). Nguồn sự thật: biến CSS trong `src/app/globals.css`.  
Thiết kế cho **lễ tân** thao tác nhanh khi vừa nghe điện thoại vừa nhập lịch trên PC/máy tính bảng, và **khách hàng** tra cứu dễ dàng trên điện thoại: chữ rõ, nút to, ít bước.

## Màu sắc

| Token | Giá trị | Dùng cho |
| --- | --- | --- |
| `--mau-chinh` | #0284C7 | Nút chính, thanh điều hướng, điểm nhấn y tế/nha khoa |
| `--mau-chinh-dam` | #0369A1 | Nút khi rê chuột |
| `--mau-chinh-nhat` | #E0F2FE | Tiêu đề bảng, nền nút phụ khi rê chuột |
| `--mau-nen` | #F8FAFC | Nền trang |
| `--mau-chu` / `--mau-chu-phu` | #1E293B / #64748B | Chữ chính / chữ phụ |
| `--mau-thanh-cong` | #15803D | Thông báo thành công, trạng thái Đã xác nhận / Hoàn tất |
| `--mau-canh-bao` | #D97706 | Nhắc lịch sắp tới, trạng thái Chờ xác nhận / Đang khám |
| `--mau-loi` | #DC2626 | Lỗi nhập liệu, trùng lịch bác sĩ, quá giờ hẹn, nút Hủy lịch |

Màu nhãn trạng thái lịch hẹn:  
- `DA_DAT` (Đã đặt): xanh dương nhạt  
- `DA_XAC_NHAN` (Đã xác nhận): xanh lá nhạt  
- `DA_DEN` (Đã đến): tím/indigo nhạt  
- `DANG_KHAM` (Đang khám): cam nhạt  
- `HOAN_TAT` (Hoàn tất): xám nhạt  
- `DA_HUY` / `VANG_MAT` (Đã hủy / Vắng mặt): đỏ nhạt (class `.tt-<TRANG_THAI>`)

## Chữ và khoảng cách

- Font: `Inter`, dự phòng `Segoe UI`, `Arial`. Chữ thân **16px**; tiêu đề trang **24px**; chữ phụ **14px**; không dùng chữ nhỏ hơn **13px**.
- Bo góc **10px**; khoảng cách theo bội số **8px**.

## Thành phần (Components)

| Thành phần | Class | Quy tắc |
| --- | --- | --- |
| Nút chính | `.nut` | Cao tối thiểu **44px**; mỗi màn hình 1 nút chính |
| Nút phụ | `.nut .nut-phu` | Viền xanh, nền trắng |
| Nút nguy hiểm | `.nut .nut-nguy` | Chỉ cho Hủy lịch / Đánh dấu vắng mặt, bắt buộc có hộp xác nhận |
| Nút lớn | `.nut-lon` | Cao **56px**, rộng 100%: Lưu lịch hẹn, Đăng nhập, Xác nhận đến |
| Ô nhập | `input`, `select` | Cao **44px**; nhãn đậm phía trên; lỗi đỏ ngay dưới ô (`.loi-truong`) |
| Thẻ | `.the` | Nền trắng, viền xám, đệm 20px |
| Thông báo | `.bao-ok`, `.bao-loi` | Đặt đầu vùng nội dung, ngay sau thao tác |
| Nhãn trạng thái | `.nhan .tt-*` | Bo tròn, chữ 13px đậm |
| Tab lọc | `.tab` | Nút bo tròn, tab đang chọn tô xanh |

## Trạng thái màn hình bắt buộc

Mỗi màn hình có dữ liệu phải xử lý đủ 3 trạng thái:
1. **Đang tải:** `"Đang tải..."`
2. **Rỗng:** `.rong` (ví dụ: `"Không có lịch hẹn nào trong khung giờ này"`)
3. **Lỗi:** `.bao-loi` hiển thị thông báo lỗi cụ thể từ API.
