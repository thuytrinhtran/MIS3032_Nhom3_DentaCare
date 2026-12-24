# Danh sách REST API toàn dự án DentaCare (M1–M5)

**Người thực hiện:** Đặng Nguyễn Quốc Bảo (VT4 – Backend + DevOps)  
**Công nghệ:** Next.js 15 App Router Route Handlers (`src/app/api/...`), TypeScript, Prisma 6, PostgreSQL, Zod, `jose` (JWT), Nodemailer.

---

> BC1 · Bản thiết kế đối chiếu ngày 24/12/2026. BR-22 đến BR-26 và quyền quản trị viên hỗ trợ quầy là đề xuất chờ nhóm duyệt. Các ví dụ dưới đây là hợp đồng dự kiến, chưa phải kết quả chạy HTTP.

## 1. Quy ước chung

1. **Xác thực (`jose` JWT):**
   - Khi đăng nhập thành công (`POST /api/auth/dang-nhap`), server phát hành JWT ký bằng `jose` lưu trong `HttpOnly` cookie (`dentacare_token`) `[GIẢ ĐỊNH]`.
   - Mọi API yêu cầu đăng nhập nếu thiếu/sai/hết hạn token trả `401`.
2. **Phân quyền (BR-18, BR-20):**
   - Kiểm tra vai trò trên từng endpoint. Nếu vai trò không được phép hoặc Bác sĩ truy vấn/tác động dữ liệu của bác sĩ khác → trả `403` và **không** thay đổi dữ liệu.
3. **Định dạng lỗi thống nhất:**
   ```json
   { "loi": "<thông báo tiếng Việt có dấu>" }
   ```

   - `400`: Dữ liệu không hợp lệ (Zod) hoặc vi phạm ràng buộc nghiệp vụ đầu vào.
   - `401`: Chưa đăng nhập / phiên hết hạn.
   - `403`: Không có quyền thực hiện thao tác / truy cập dữ liệu ngoài phạm vi.
   - `404`: Không tìm thấy bản ghi.
   - `409`: Xung đột dữ liệu (trùng tên đăng nhập, trùng ca làm, trùng khung giờ đặt lịch, đã ghi nhận thanh toán trước đó).
   - `500` / `503`: Lỗi lưu CSDL hoặc lỗi dịch vụ phụ (Email/AI); tuyệt đối không lộ stack trace (NFR-05, NFR-06, NFR-07).

---

## 2. Module M1 – Đăng nhập, Tài khoản, Phân quyền, Dịch vụ & Bảng giá

Ở mỗi yêu cầu cần đăng nhập, đối chiếu lại trạng thái và quyền tài khoản với dữ liệu hiện hành. Từ chối tài khoản đã khóa hoặc quyền đã thu hồi.

### 2.1. `POST /api/auth/dang-nhap`

- **Vai trò:** Công khai
- **Tham chiếu:** US-M1-01, REQ-01
- **Input (JSON body):**
  | Trường | Kiểu | Bắt buộc | Ghi chú |
  | --- | --- | --- | --- |
  | `taiKhoan` | string | Có | Tên đăng nhập `tenDangNhap` theo US-M1-01 |
  | `matKhau` | string | Có | Tối thiểu 1 ký tự khi đăng nhập |
- **Output (`200 OK`):**
  ```json
  {
    "nguoiDung": {
      "id": "tk_01",
      "tenDangNhap": "admin",
      "email": "QTV@dentacare.vn",
      "hoTen": "Admin",
      "vaiTro": "QUAN_TRI_VIEN",
      "bacSiId": null
    }
  }
  ```
- **Mã lỗi:** `400` (thiếu thông tin), `401` (`"Tên đăng nhập hoặc mật khẩu không chính xác"`), `403` (`"Tài khoản đã bị khóa"`), `500`.

### 2.2. `POST /api/auth/dang-xuat`

- **Vai trò:** Đã đăng nhập
- **Tham chiếu:** US-M1-01, REQ-01
- **Input:** Không có
- **Output (`200 OK`):** `{ "thongBao": "Đã đăng xuất thành công" }`

### 2.3. `GET /api/auth/toi`

- **Vai trò:** Đã đăng nhập (`QUAN_TRI_VIEN`, `LE_TAN`, `BAC_SI`, `BENH_NHAN`)
- **Tham chiếu:** US-M1-01, REQ-01, NFR-05
- **Input:** Cookie JWT
- **Output (`200 OK`):**
  ```json
  {
    "nguoiDung": {
      "id": "tk_bs1",
      "tenDangNhap": "vana.nguyen",
      "hoTen": "BS. Nguyễn Văn A",
      "vaiTro": "BAC_SI",
      "bacSiId": "bs_01"
    }
  }
  ```
- **Mã lỗi:** `401`, `403` (tài khoản bị khóa).

### 2.4. `GET /api/tai-khoan`

- **Vai trò:** `QUAN_TRI_VIEN`
- **Tham chiếu:** US-M1-02, REQ-02, BR-20, NFR-05
- **Input (Query):** `vaiTro` (enum, tùy chọn), `trangThai` (enum, tùy chọn), `tuKhoa` (string, tùy chọn)
- **Output (`200 OK`):**
  ```json
  {
    "danhSach": [
      {
        "id": "tk_02",
        "tenDangNhap": "letan01",
        "email": "letan01@dentacare.vn",
        "hoTen": "Trần Mai Anh",
        "vaiTro": "LE_TAN",
        "trangThai": "HOAT_DONG"
      }
    ]
  }
  ```
- **Mã lỗi:** `401`, `403`, `500`.

### 2.5. `POST /api/tai-khoan`

- **Vai trò:** `QUAN_TRI_VIEN`
- **Tham chiếu:** US-M1-02, REQ-02, BR-20, NFR-05
- **Input (JSON body):**
  | Trường | Kiểu | Bắt buộc | Ghi chú |
  | --- | --- | --- | --- |
  | `tenDangNhap` | string | Có | Duy nhất |
  | `email` | string | Không | Định dạng email nếu nhập |
  | `matKhau` | string | Có | Băm trước khi lưu |
  | `hoTen` | string | Có | — |
  | `vaiTro` | `VaiTro` | Có | `QUAN_TRI_VIEN` \| `LE_TAN` \| `BAC_SI` |
- **Output (`201 Created`):**
  ```json
  {
    "taiKhoan": {
      "id": "tk_06",
      "tenDangNhap": "ha.pham",
      "hoTen": "Phạm Thanh Hà",
      "vaiTro": "LE_TAN",
      "trangThai": "HOAT_DONG"
    }
  }
  ```
- **Mã lỗi:** `400`, `401`, `403`, `409` (`"Tên đăng nhập đã tồn tại"`), `500`.

### 2.6. `PATCH /api/tai-khoan/[id]`

- **Vai trò:** `QUAN_TRI_VIEN`
- **Tham chiếu:** US-M1-02, REQ-02, BR-20
- **Input (Path + JSON body):** `id` (string, bắt buộc); body tùy chọn: `hoTen` (string), `email` (string?), `vaiTro` (`VaiTro`), `trangThai` (`HOAT_DONG` \| `BI_KHOA`), `matKhauMoi` (string?).
- **Output (`200 OK`):**
  ```json
  {
    "taiKhoan": {
      "id": "tk_06",
      "tenDangNhap": "ha.pham",
      "hoTen": "Phạm Thanh Hà",
      "vaiTro": "LE_TAN",
      "trangThai": "BI_KHOA"
    }
  }
  ```
- **Mã lỗi:** `400`, `401`, `403`, `404`, `409`, `500`.

### 2.7. `GET /api/dich-vu`

- **Vai trò:** Công khai (khách, chatbot M5, nhân viên)
- **Tham chiếu:** US-M1-03, US-M5-01, REQ-02, REQ-11, BR-14, BR-21
- **Input (Query):** `chiDangCungCap` (boolean, mặc định `false`; trang đặt lịch/chatbot truyền `true`), `tuKhoa` (string, tùy chọn)
- **Output (`200 OK`):**
  ```json
  {
    "danhSach": [
      {
        "id": "dv_01",
        "maDichVu": "DV001",
        "tenDichVu": "Khám răng",
        "moTa": "Khám và tư vấn tổng quát",
        "thoiLuongPhut": 30,
        "loaiGia": "CO_DINH",
        "donGiaCoDinh": 150000,
        "giaToiThieu": null,
        "giaToiDa": null,
        "trangThai": "DANG_CUNG_CAP"
      },
      {
        "id": "dv_03",
        "maDichVu": "DV003",
        "tenDichVu": "Trám răng",
        "moTa": "Trám thẩm mỹ theo tình trạng răng",
        "thoiLuongPhut": 60,
        "loaiGia": "KHOANG_GIA",
        "donGiaCoDinh": null,
        "giaToiThieu": 200000,
        "giaToiDa": 400000,
        "trangThai": "DANG_CUNG_CAP"
      }
    ]
  }
  ```
- **Mã lỗi:** `500`.

### 2.8. `POST /api/dich-vu`

- **Vai trò:** `QUAN_TRI_VIEN`
- **Tham chiếu:** US-M1-03, REQ-02, BR-03, BR-20, D-04
- **Input (JSON body):**
  | Trường | Kiểu | Bắt buộc | Ghi chú |
  | --- | --- | --- | --- |
  | `tenDichVu` | string | Có | Không bỏ trống |
  | `moTa` | string | Không | — |
  | `thoiLuongPhut` | number (int) | Có | > 0 và chia hết cho 30 (BR-03) |
  | `loaiGia` | `LoaiGia` | Có | `CO_DINH` \| `KHOANG_GIA` |
  | `donGiaCoDinh` | number (int) | Khi `CO_DINH` | >= 0 |
  | `giaToiThieu` | number (int) | Khi `KHOANG_GIA` | >= 0, <= `giaToiDa` |
  | `giaToiDa` | number (int) | Khi `KHOANG_GIA` | >= `giaToiThieu` |
- **Output (`201 Created`):** `{ "dichVu": { "id": "dv_04", "maDichVu": "DV004", "tenDichVu": "Tẩy trắng răng", ... } }`
- **Mã lỗi:** `400` (thời lượng không phải bội số 30, giá âm, min > max), `401`, `403`, `500`.

### 2.9. `PATCH /api/dich-vu/[id]`

- **Vai trò:** `QUAN_TRI_VIEN`
- **Tham chiếu:** US-M1-03, REQ-02, BR-03, BR-20, BR-21, D-04, D-05
- **Input (Path + JSON body):** `id` (string, bắt buộc); body tùy chọn: `tenDichVu`, `moTa`, `thoiLuongPhut`, `loaiGia`, `donGiaCoDinh`, `giaToiThieu`, `giaToiDa`, `trangThai` (`DANG_CUNG_CAP` \| `NGUNG_CUNG_CAP`). Không cho phép sửa `maDichVu`.
- **Output (`200 OK`):** `{ "dichVu": { "id": "dv_03", "maDichVu": "DV003", ... } }`
- **Mã lỗi:** `400`, `401`, `403`, `404`, `500`.

---

## 3. Module M2 – Bác sĩ, Ca làm việc, Giờ trống & Yêu cầu nghỉ

### 3.1. `GET /api/bac-si`

- **Vai trò:** Công khai (khi truyền `chiDangLamViec=true` cho đặt lịch/chatbot) hoặc đã đăng nhập
- **Tham chiếu:** US-M2-01, REQ-03, BR-06
- **Input (Query):** `chiDangLamViec` (boolean), `dichVuId` (string, tùy chọn)
- **Output (`200 OK`):**
  ```json
  {
    "danhSach": [
      {
        "id": "bs_01",
        "maBacSi": "BS001",
        "hoTen": "Nguyễn Văn A",
        "soDienThoai": "0900100001",
        "chuyenMon": "Nha tổng quát",
        "trangThai": "DANG_LAM_VIEC",
        "dichVuIds": ["dv_01", "dv_02", "dv_03"]
      }
    ]
  }
  ```
- **Mã lỗi:** `500`.

### 3.2. `POST /api/bac-si`

- **Vai trò:** `QUAN_TRI_VIEN`
- **Tham chiếu:** US-M2-01, REQ-03, BR-20
- **Input (JSON body):** `hoTen` (string, bắt buộc), `soDienThoai` (string 10 số, bắt buộc), `chuyenMon` (string?), `taiKhoanId` (string?), `dichVuIds` (string[], tùy chọn).
- **Output (`201 Created`):** `{ "bacSi": { "id": "bs_01", "maBacSi": "BS001", ... } }`
- **Mã lỗi:** `400`, `401`, `403`, `409` (`taiKhoanId` đã gắn bác sĩ khác), `500`.

### 3.3. `PATCH /api/bac-si/[id]`

- **Vai trò:** `QUAN_TRI_VIEN`
- **Tham chiếu:** US-M2-01, REQ-03, BR-08, BR-20
- **Input (Path + JSON body):** `id` (string, bắt buộc); body tùy chọn: `hoTen`, `soDienThoai`, `chuyenMon`, `trangThai` (`DANG_LAM_VIEC` \| `NGUNG_HOAT_DONG`), `dichVuIds` (string[]).
- **Output (`200 OK`):** `{ "bacSi": { "id": "bs_01", "trangThai": "NGUNG_HOAT_DONG", ... } }`
- **Mã lỗi:** `400`, `401`, `403`, `404`, `500`.

### 3.4. `GET /api/ca-lam-viec`

- **Vai trò:** `QUAN_TRI_VIEN`, `LE_TAN`, `BAC_SI` (riêng `BAC_SI` chỉ xem được ca của chính mình theo BR-18)
- **Tham chiếu:** US-M2-02, REQ-04, REQ-14, BR-05, BR-18, BR-20
- **Input (Query):** `bacSiId` (string, tùy chọn với QTV/Lễ tân; nếu `BAC_SI` truyền khác mình → `403`), `tuNgay` (`YYYY-MM-DD`), `denNgay` (`YYYY-MM-DD`).
- **Output (`200 OK`):**
  ```json
  {
    "bacSiId": "bs_01",
    "ngay": [
      {
        "ngay": "2026-12-25",
        "caLam": [
          { "id": "ca_01", "gioBatDau": "08:00", "gioKetThuc": "12:00" },
          { "id": "ca_02", "gioBatDau": "13:30", "gioKetThuc": "17:00" }
        ],
        "nghiDaDuyet": [],
        "lichHen": [
          {
            "id": "lh_01",
            "maLich": "DC-261225-021",
            "gioBatDau": "09:00",
            "trangThai": "DA_XAC_NHAN"
          }
        ]
      }
    ]
  }
  ```
- **Mã lỗi:** `400`, `401`, `403`, `500`.

**Áp dụng cho 3.5, 3.6 và 3.10** — Một ca dùng đúng một trong hai trường thuTrongTuan và ngayCuThe. Kiểm tra giờ kết thúc sau giờ bắt đầu, không qua giờ nghỉ trưa. Nếu còn lịch bị ảnh hưởng, trả 409 kèm `lichBiAnhHuong` gồm id, maLich, ngayHen, gioBatDau, gioKetThuc. Khi đã đổi hoặc hủy và người dùng xác nhận, máy chủ kiểm tra lại rồi mới lưu. Cờ xác nhận không bỏ qua xung đột.

### 3.5. `POST /api/ca-lam-viec`

- **Vai trò:** `QUAN_TRI_VIEN`
- **Tham chiếu:** US-M2-04, REQ-04, REQ-07, REQ-09, BR-01, BR-02, BR-07, BR-09, BR-20
- **Input (JSON body):** `bacSiId` (string, bắt buộc), `thuTrongTuan` (int 1..6, tùy), `ngayCuThe` (`YYYY-MM-DD`, tùy), `gioBatDau` (`HH:mm`, bắt buộc), `gioKetThuc` (`HH:mm`, bắt buộc), `xacNhanXuLyLichAnhHuong` (boolean, mặc định `false`).
- **Output (`201 Created`):** `{ "caLamViec": { "id": "ca_03", ... }, "lichBiAnhHuong": [] }`
- **Mã lỗi:** `400` (ngoài 08:00–12:00 / 13:30–17:00 hoặc Chủ nhật), `401`, `403`, `409` (chồng ca hoặc có lịch bị ảnh hưởng chưa xác nhận xử lý), `500`.

### 3.6. `PATCH /api/ca-lam-viec/[id]`

- **Vai trò:** `QUAN_TRI_VIEN`
- **Tham chiếu:** US-M2-04, REQ-04, REQ-09, BR-01, BR-02, BR-07, BR-09, BR-20
- **Input (Path + JSON body):** `id` (string); `gioBatDau`, `gioKetThuc`, `dangHoatDong` (boolean), `xacNhanXuLyLichAnhHuong` (boolean).
- **Output (`200 OK`):** `{ "caLamViec": { ... }, "lichBiAnhHuong": [] }`
- **Mã lỗi:** `400`, `401`, `403`, `404`, `409` (chồng ca / có lịch bị ảnh hưởng), `500`.

### 3.7. `GET /api/gio-trong`

- **Vai trò:** Công khai (trang đặt lịch, lễ tân, chatbot M5)
- **Tham chiếu:** US-M3-01, US-M5-02, REQ-07, REQ-11, BR-01, BR-03, BR-04, BR-05, BR-06
- **Input (Query):** `dichVuId` (string, bắt buộc), `ngayHen` (`YYYY-MM-DD`, bắt buộc), `bacSiId` (string, tùy chọn).
- **Output (`200 OK`):**
  ```json
  {
    "ngayHen": "2026-12-25",
    "dichVuId": "dv_03",
    "thoiLuongPhut": 60,
    "ketQua": [
      {
        "bacSiId": "bs_01",
        "hoTenBacSi": "Nguyễn Văn A",
        "khungGioTrong": [
          { "gioBatDau": "08:00", "gioKetThuc": "09:00" },
          { "gioBatDau": "09:30", "gioKetThuc": "10:30" }
        ]
      }
    ]
  }
  ```
- **Mã lỗi:** `400` (thiếu tham số hoặc ngày không hợp lệ), `404` (dịch vụ không tồn tại hoặc đã ngừng cung cấp), `500`.

### 3.8. `GET /api/yeu-cau-nghi`

- **Vai trò:** `QUAN_TRI_VIEN`, `BAC_SI` (`BAC_SI` chỉ xem của chính mình theo BR-18)
- **Tham chiếu:** US-M2-03, US-M2-04, REQ-04, BR-17, BR-18
- **Input (Query):** `bacSiId` (string, tùy chọn), `trangThai` (`CHO_DUYET` \| `DA_DUYET` \| `TU_CHOI`, tùy chọn).
- **Output (`200 OK`):**
  ```json
  {
    "danhSach": [
      {
        "id": "ycn_01",
        "bacSiId": "bs_01",
        "hoTenBacSi": "Nguyễn Văn A",
        "ngayNghi": "2026-12-25",
        "phamVi": "THEO_KHUNG_GIO",
        "gioBatDau": "13:30",
        "gioKetThuc": "17:00",
        "lyDo": "Có việc cá nhân",
        "trangThai": "CHO_DUYET",
        "ghiChuDuyet": null
      }
    ]
  }
  ```
- **Mã lỗi:** `401`, `403`, `500`.

### 3.9. `POST /api/yeu-cau-nghi`

- **Vai trò:** `BAC_SI`
- **Tham chiếu:** US-M2-03, REQ-04, BR-09, BR-17, BR-20
- **Input (JSON body):** `ngayNghi` (`YYYY-MM-DD`, bắt buộc), `phamVi` (`CA_NGAY` \| `THEO_KHUNG_GIO`, bắt buộc), `gioBatDau` (`HH:mm`, bắt buộc nếu `THEO_KHUNG_GIO`), `gioKetThuc` (`HH:mm`, bắt buộc nếu `THEO_KHUNG_GIO`), `lyDo` (string?).
- **Output (`201 Created`):** `{ "yeuCauNghi": { "id": "ycn_01", "trangThai": "CHO_DUYET", ... } }`
- **Mã lỗi:** `400`, `401`, `403`, `500`.

### 3.10. `PATCH /api/yeu-cau-nghi/[id]`

- **Vai trò:** `QUAN_TRI_VIEN`
- **Tham chiếu:** US-M2-04, REQ-04, REQ-09, BR-05, BR-07, BR-09, BR-17, BR-20
- **Input (Path + JSON body):** `id` (string); `trangThai` (`DA_DUYET` \| `TU_CHOI`, bắt buộc), `ghiChuDuyet` (string?), `xacNhanXuLyLichAnhHuong` (boolean, mặc định `false`).
- **Output (`200 OK`):** `{ "yeuCauNghi": { "id": "ycn_01", "trangThai": "TU_CHOI", ... }, "lichBiAnhHuong": [] }`
- **Mã lỗi:** `400`, `401`, `403`, `404`, `409` (khi duyệt có lịch bị ảnh hưởng theo BR-07 nhưng chưa xác nhận xử lý; trả kèm danh sách `lichBiAnhHuong`), `500`.

---

## 4. Module M3 – Bệnh nhân, Đặt lịch, Điều phối, Tra cứu & Email

### 4.1. `GET /api/benh-nhan/tra-cuu-sdt`

- **Vai trò:** `LE_TAN`, `QUAN_TRI_VIEN`
- **Tham chiếu:** US-M3-01 AC1, REQ-06, BR-20
- **Input (Query):** `soDienThoai` (string 10 chữ số, bắt buộc)
- **Output (`200 OK`):**
  ```json
  {
    "timThay": true,
    "benhNhan": {
      "id": "bn_01",
      "maBenhNhan": "BN0001",
      "hoTen": "Lê Thảo",
      "soDienThoai": "0912340111",
      "email": "lethao@example.com"
    },
    "lichHenGanNhat": {
      "maLich": "DC-261220-003",
      "ngayHen": "2026-12-20",
      "tenDichVu": "Khám răng"
    }
  }
  ```
- **Mã lỗi:** `400` (SĐT không đúng 10 số), `401`, `403`, `500`.

### 4.2. `GET /api/lich-hen`

- **Vai trò:** `QUAN_TRI_VIEN`, `LE_TAN`, `BAC_SI` (`BAC_SI` chỉ xem lịch của chính mình theo BR-18; truyền `bacSiId` của bác sĩ khác trả `403`)
- **Tham chiếu:** US-M3-02, US-M2-02, REQ-05, REQ-14, BR-16, BR-18, BR-20
- **Input (Query):** `ngayHen` (`YYYY-MM-DD`, tùy chọn), `bacSiId` (string, tùy chọn), `trangThai` (`TrangThaiLichHen`, tùy chọn), `tuKhoa` (string, tùy chọn).
- **Output (`200 OK`):**
  ```json
  {
    "danhSach": [
      {
        "id": "lh_01",
        "maLich": "DC-261225-021",
        "ngayHen": "2026-12-25",
        "gioBatDau": "09:00",
        "gioKetThuc": "09:30",
        "trangThai": "DA_XAC_NHAN",
        "quaGio15Phut": false,
        "khachXacNhanSeDen": true,
        "kenhDat": "TRANG_DAT_LICH",
        "benhNhan": {
          "id": "bn_01",
          "hoTen": "Lê Thảo",
          "soDienThoai": "0912340111"
        },
        "bacSi": { "id": "bs_01", "hoTen": "Nguyễn Văn A" },
        "dichVuDuKien": { "id": "dv_02", "tenDichVu": "Cạo vôi răng" }
      }
    ]
  }
  ```
- **Mã lỗi:** `400`, `401`, `403`, `500`.

### 4.3. `POST /api/lich-hen`

- **Vai trò:** Khách chỉ gửi `TRANG_DAT_LICH`. `LE_TAN` hoặc `QUAN_TRI_VIEN` tạo lịch tại quầy. Chỉ `LE_TAN` chuyển yêu cầu `CHATBOT` sang lịch. Không lấy vai trò từ body.
- **Tham chiếu:** US-M3-01, US-M3-03, US-M5-02, REQ-06, REQ-07, REQ-08, REQ-11, BR-01..BR-06, BR-13, BR-15, NFR-06
- **Input (JSON body):**
  | Trường | Kiểu | Bắt buộc | Ghi chú |
  | --- | --- | --- | --- |
  | `hoTen` | string | Có | — |
  | `soDienThoai` | string | Có | 10 chữ số |
  | `email` | string | Có | Định dạng email hợp lệ (REQ-06) |
  | `dichVuDuKienId` | string | Có | Phải đang `DANG_CUNG_CAP` (BR-21) |
  | `bacSiId` | string | Có | Đang làm việc và được gán dịch vụ (BR-06) |
  | `ngayHen` | string (`YYYY-MM-DD`) | Có | — |
  | `gioBatDau` | string (`HH:mm`) | Có | Thuộc khung giờ trống hợp lệ (BR-01..05) |
  | `kenhDat` | `KenhDatLich` | Có | `LE_TAN` / `VANG_LAI` yêu cầu quyền Lễ tân/QTV |
  | `yeuCauDatLichId` | string | Chỉ với CHATBOT | Lấy từ 6.4. Mỗi yêu cầu chỉ chuyển thành một lịch. Không nhận trường này với kênh khác. |
  | `xacNhanNgay` | boolean | Không | Chỉ vai trò `LE_TAN` với kênh `LE_TAN` hoặc `VANG_LAI` được truyền `true` để tạo thẳng `DA_XAC_NHAN` (BR-15) |
  | `ghiChu` | string | Không | — |
- **Output (`201 Created`):**
  ```json
  {
    "lichHen": {
      "id": "lh_09",
      "maLich": "DC-261225-029",
      "trangThai": "CHO_XAC_NHAN",
      "ngayHen": "2026-12-25",
      "gioBatDau": "10:00",
      "gioKetThuc": "10:30"
    }
  }
  ```
- **Mã lỗi:** `400` (thiếu email/dịch vụ, ngoài giờ làm/ngày nghỉ), `403` (khách đặt nhưng gửi `kenhDat = LE_TAN` hoặc `xacNhanNgay = true`), `409` (`"Bác sĩ đã có lịch trong khung giờ này, vui lòng chọn giờ hoặc bác sĩ khác"`), `500` (NFR-06).

**Quy tắc tạo lịch** — Kiểm tra quyền, lấy thông tin khách từ yêu cầu gốc đối với kênh CHATBOT. Kiểm tra lại bác sĩ, dịch vụ, thời lượng, ca và nghỉ đã duyệt. Trong giao dịch, ngăn chồng khoảng giờ, lưu lịch, liên kết yêu cầu và ghi lịch sử. Kênh CHATBOT bắt buộc CHO_XAC_NHAN, 0 email. Yêu cầu không tồn tại trả 404, đã chuyển thành lịch hoặc vừa hết chỗ trả 409. Nếu xác nhận ngay hợp lệ, chỉ gửi email sau khi lưu thành công.

### 4.4. `GET /api/lich-hen/[id]`

- **Vai trò:** `QUAN_TRI_VIEN`, `LE_TAN`, `BAC_SI` (chỉ lịch của chính mình, BR-18)
- **Tham chiếu:** US-M3-02, REQ-05, REQ-13, BR-18, BR-20
- **Input (Path):** `id` (string)
- **Output (`200 OK`):** Chi tiết `lichHen`, `benhNhan`, `bacSi`, `dichVuDuKien`, `lichSu`, và tóm tắt `hoSoDieuTri` + `thanhToan` (nếu có).
- **Mã lỗi:** `401`, `403`, `404`, `500`.

### 4.5. `PATCH /api/lich-hen/[id]`

- **Vai trò:** `LE_TAN`, `QUAN_TRI_VIEN`; `BAC_SI` chỉ được chuyển `DA_DEN → DANG_KHAM → HOAN_TAT` cho lịch của chính mình
- **Tham chiếu:** US-M3-02, US-M3-03, REQ-08, REQ-13, BR-04, BR-12, BR-15, BR-16, BR-18, BR-20, NFR-06
- **Input (Path + JSON body):** `id` (string); `hanhDong` (`XAC_NHAN` \| `DOI_GIO` \| `CHECK_IN` \| `BAT_DAU_KHAM` \| `HOAN_TAT` \| `HUY` \| `DANH_DAU_VANG_MAT`, bắt buộc), `ngayMoi` (`YYYY-MM-DD`, khi `DOI_GIO`), `gioBatDauMoi` (`HH:mm`, khi `DOI_GIO`), `bacSiIdMoi` (string?, khi `DOI_GIO`), `lyDo` (string, bắt buộc khi `HUY`).
- **Output (`200 OK`):** `{ "lichHen": { "id": "lh_01", "trangThai": "DA_XAC_NHAN", ... } }`
- **Mã lỗi:** `400` (hủy thiếu lý do, chuyển trạng thái không hợp lệ), `401`, `403`, `404`, `409` (giờ mới bị trùng), `500` (NFR-06 — không đổi trạng thái và không gửi email nếu lưu lỗi).

**Chuyển trạng thái** — Lễ tân xác nhận lịch chờ, tiếp nhận khách đã xác nhận. Bác sĩ phụ trách bắt đầu khám rồi hoàn tất. Lưu bác sĩ cũ và mới khi đổi người khám. Khi đổi giờ, kiểm tra lại BR-01 đến BR-07 và bỏ qua chính lịch đang đổi. Khi xác nhận, kiểm tra lại điều kiện, lưu vết rồi mới gửi một email. Không đổi lịch đã có hồ sơ sang người khác. Khách trả lời qua 4.7 chỉ đặt cờ sẽ đến khi lịch đang chờ.

### 4.6. `POST /api/lich-hen/tra-cuu`

- **Vai trò:** Công khai (`/tra-cuu`)
- **Tham chiếu:** US-M3-04 AC1/AC3, REQ-15, BR-19
- **Input (JSON body):** `maLich` (string, bắt buộc), `bonSoCuoiSdt` (string 4 chữ số, bắt buộc).
- **Output (`200 OK`):**
  ```json
  {
    "lichHen": {
      "maLich": "DC-261225-021",
      "tenBenhNhan": "Thảo",
      "tenBacSi": "Nguyễn Văn A",
      "dichVuDuKien": "Cạo vôi răng",
      "ngayHen": "2026-12-25",
      "gioBatDau": "09:00",
      "trangThai": "CHO_XAC_NHAN",
      "khachXacNhanSeDen": false
    }
  }
  ```
- **Mã lỗi:** `400`, `404` (`"Không tìm thấy lịch hẹn với thông tin đã nhập"`, không lộ họ tên đầy đủ/email/SĐT theo BR-19), `500`.

### 4.7. `POST /api/lich-hen/tra-cuu/xac-nhan`

- **Vai trò:** Công khai (`/tra-cuu`)
- **Tham chiếu:** US-M3-04 AC2, REQ-15, BR-15, BR-19
- **Input (JSON body):** `maLich` (string, bắt buộc), `bonSoCuoiSdt` (string 4 chữ số, bắt buộc).
- **Output (`200 OK`):** `{ "thongBao": "Đã ghi nhận phản hồi xác nhận sẽ đến của quý khách", "khachXacNhanSeDen": true }`
- **Mã lỗi:** `400`, `404` (`"Không tìm thấy lịch hẹn với thông tin đã nhập"`), `409` (lịch không còn ở trạng thái phù hợp để xác nhận), `500`.

### 4.8. `POST /api/nhac-lich/gui-ngay-mai`

- **Vai trò:** `LE_TAN`, `QUAN_TRI_VIEN` (hoặc cron nội bộ kèm `x-cron-secret`)
- **Tham chiếu:** US-M3-03 AC3/AC4, REQ-10, BR-10, NFR-07
- **Input (JSON body, tùy chọn):** `ngayHen` (`YYYY-MM-DD`, mặc định là ngày mai).
- **Output (`200 OK`):**
  ```json
  {
    "thongBao": "Đã gửi Email nhắc lịch cho 5 khách hàng",
    "soLuongThanhCong": 5,
    "soLuongThatBai": 0,
    "danhSachLoi": []
  }
  ```
- **Mã lỗi:** `401`, `403`, `500`. (Nếu Nodemailer lỗi từng email thì vẫn trả danh sách lỗi trong `LogEmail` để lễ tân gửi lại, không làm sập lịch hẹn theo NFR-07).

**BR-10** — Thao tác thủ công chọn lịch ngày mai. Tác vụ tự động chỉ chọn lịch đến hạn nhắc trước 24 giờ theo Asia/Ho_Chi_Minh. Cả hai chỉ nhắc lịch DA_XAC_NHAN. Khóa theo lịch, loại email và thời điểm hẹn khi tạo yêu cầu gửi. Bỏ qua mốc đã gửi thành công hoặc đang gửi, lỗi thì gửi lại qua 4.9.

### 4.9. `GET /api/log-email` và `POST /api/log-email/[id]/gui-lai`

- **Vai trò:** `LE_TAN`, `QUAN_TRI_VIEN`
- **Tham chiếu:** US-M3-03 AC4, REQ-10, NFR-07
- **Input:** `GET` lọc `trangThai` (`THAT_BAI` \| `THANH_CONG`), `loaiEmail`; `POST` nhận path `id` của `LogEmail`.
- **Output (`200 OK`):** Danh sách log email hoặc kết quả gửi lại `{ "logEmail": { "id": "em_01", "trangThai": "THANH_CONG", "soLanThu": 2 } }`.
- **Mã lỗi:** `401`, `403`, `404`, `502` (Nodemailer vẫn lỗi khi gửi lại).

---

## 5. Module M4 – Hồ sơ điều trị & Ghi nhận thanh toán

### 5.1. `GET /api/m4/luot-kham`

- **Vai trò:** `BAC_SI` (chỉ lượt khám của chính mình, BR-18), `LE_TAN`, `QUAN_TRI_VIEN`
- **Tham chiếu:** US-M4-03, REQ-13, BR-18, BR-20
- **Input (Query):**
  | Trường | Kiểu | Bắt buộc | Ghi chú |
  | --- | --- | --- | --- |
  | `ngayHen` | string (`YYYY-MM-DD`) | Không | Lọc theo ngày khám |
  | `bacSiId` | string | Không | Nếu `BAC_SI` truyền ID khác mình → `403` |
  | `trangThaiLichHen` | `TrangThaiLichHen` | Không | — |
  | `trangThaiHoSo` | `CHUA_LAP` \| `DANG_GHI_NHAN` \| `HOAN_THANH` | Không | — |
  | `trangThaiThanhToan` | `CHUA_THANH_TOAN` \| `DA_THANH_TOAN` | Không | — |
  | `tuKhoa` | string | Không | Tìm theo `maLich`, tên bệnh nhân, SĐT |
- **Output (`200 OK`):**
  ```json
  {
    "danhSach": [
      {
        "lichHenId": "lh_01",
        "maLich": "DC-261225-021",
        "ngayHen": "2026-12-25",
        "gioBatDau": "09:00",
        "gioKetThuc": "09:30",
        "trangThaiLichHen": "DANG_KHAM",
        "benhNhan": {
          "id": "bn_01",
          "maBenhNhan": "BN0001",
          "hoTen": "Lê Thảo",
          "soDienThoai": "0912340111"
        },
        "bacSi": {
          "id": "bs_01",
          "hoTen": "BS. Nguyễn Văn A"
        },
        "dichVuDuKien": "Cạo vôi răng",
        "hoSoDieuTri": {
          "id": "hs_01",
          "maHoSo": "HS-261225-001",
          "trangThai": "HOAN_THANH",
          "tongTienChot": 600000
        },
        "trangThaiThanhToan": "CHUA_THANH_TOAN",
        "thanhToan": null
      }
    ]
  }
  ```
- **Mã lỗi:** `400`, `401`, `403`, `500`.

**Cách đọc** — Mẫu 5.1 ngay sau khi bác sĩ lưu hồ sơ, trước khi kết thúc khám. Tổng cần thu lấy từ tongTienChot. Phiếu chưa tồn tại trả null. Khi chưa có hồ sơ, hoSoDieuTri cũng trả null, bộ lọc CHUA_LAP chọn các lượt đó. Không tự tạo phiếu chờ.

### 5.2. `GET /api/lich-hen/[id]/ho-so-dieu-tri`

- **Vai trò:** `BAC_SI` (chỉ lịch hẹn của chính mình, BR-18), `LE_TAN`, `QUAN_TRI_VIEN`
- **Tham chiếu:** US-M4-01, US-M4-03, REQ-13, BR-18, BR-20, BR-21
- **Input (Path):** `id` là mã nội bộ lịch hẹn, ví dụ `lh_01`. Lịch có thật nhưng chưa lập hồ sơ trả 200 với `hoSoDieuTri: null` và `thanhToan: null`. Lịch không tồn tại trả 404.
- **Output (`200 OK`):**
  ```json
  {
    "lichHen": {
      "id": "lh_01",
      "maLich": "DC-261225-021",
      "ngayHen": "2026-12-25",
      "gioBatDau": "09:00",
      "gioKetThuc": "09:30",
      "trangThai": "HOAN_TAT",
      "benhNhan": {
        "id": "bn_01",
        "maBenhNhan": "BN0001",
        "hoTen": "Lê Thảo",
        "soDienThoai": "0912340111",
        "email": "lethao@example.com"
      },
      "bacSi": {
        "id": "bs_01",
        "hoTen": "BS. Nguyễn Văn A"
      },
      "dichVuDuKien": {
        "id": "dv_02",
        "maDichVu": "DV002",
        "tenDichVu": "Cạo vôi răng"
      }
    },
    "hoSoDieuTri": {
      "id": "hs_01",
      "maHoSo": "HS-261225-001",
      "chanDoan": "Cao răng độ II, sâu mặt nhai R36",
      "noiDungDieuTri": "Lấy cao răng toàn hàm và trám composite R36",
      "danDo": "Kiêng đồ quá nóng/lạnh trong 24 giờ đầu",
      "trangThai": "HOAN_THANH",
      "tongTienChot": 600000,
      "ngayTao": "2026-12-25T09:35:00+07:00",
      "dichVuDaThucHien": [
        {
          "id": "dvth_01",
          "dichVuId": "dv_02",
          "tenDichVuTaiThoiDiem": "Cạo vôi răng",
          "soLuong": 1,
          "donGiaTaiThoiDiem": 250000,
          "thanhTien": 250000,
          "ghiChu": "Toàn hàm"
        },
        {
          "id": "dvth_02",
          "dichVuId": "dv_03",
          "tenDichVuTaiThoiDiem": "Trám răng",
          "soLuong": 1,
          "donGiaTaiThoiDiem": 350000,
          "thanhTien": 350000,
          "ghiChu": "Răng số 36 (đã chốt sau khám)"
        }
      ]
    },
    "thanhToan": null
  }
  ```
- **Mã lỗi:** `401`, `403` (bác sĩ khác hoặc bệnh nhân), `404` (không tìm thấy lịch hẹn), `500`.

**Phân quyền và phiếu** — Mẫu 5.2 là dữ liệu bác sĩ phụ trách xem sau khi lịch Hoàn tất. Lễ tân và quản trị viên hỗ trợ quầy chỉ nhận thông tin đối soát, bỏ chanDoan, noiDungDieuTri, danDo và ghi chú lâm sàng của từng dịch vụ. Khi đã thu, trường thanhToan chứa đầy đủ phiếu như mẫu 5.6. Màn Xem phiếu dùng id lịch từ 5.1 hoặc 5.5, không tìm theo tên bệnh nhân.

**Áp dụng cho 5.3–5.4** — Xác thực bác sĩ phụ trách. Trong một giao dịch, khóa hồ sơ nếu đã tồn tại. Đọc danh mục, kiểm tra giá khi thêm hoặc thay dịch vụ, sao chép tên và giá, tự tính từng dòng và tổng. Không nhận tổng tiền từ máy khách. Khi chỉ sửa dặn dò, giữ giá cũ. Sau thu chỉ cho chỉnh dặn dò, các thay đổi khác trả 409.

### 5.3. `POST /api/ho-so-dieu-tri`

- **Vai trò:** `BAC_SI` (được phân công đúng `lichHenId`)
- **Tham chiếu:** US-M4-01, REQ-13, BR-14, BR-18, BR-20, BR-21, BR-22, BR-23, BR-24, NFR-06
- **Input (JSON body):**
  | Trường | Kiểu | Bắt buộc | Ghi chú |
  | --- | --- | --- | --- |
  | `lichHenId` | string | Có | Thuộc về bác sĩ đang đăng nhập; `trangThai` ∈ `{DA_DEN, DANG_KHAM, HOAN_TAT}` |
  | `chanDoan` | string | Có | Không bỏ trống |
  | `noiDungDieuTri` | string | Có | Không bỏ trống |
  | `danDo` | string | Không | — |
  | `trangThai` | `DANG_GHI_NHAN` \| `HOAN_THANH` | Có | Quản lý riêng với `LichHen` (REQ-13) |
  | `dichVuDaThucHien` | array (ít nhất 1 phần tử) | Có | Mỗi phần tử: `dichVuId` (string), `soLuong` (int >= 1), `donGiaTaiThoiDiem` (int, bắt buộc khớp `donGiaCoDinh` nếu `CO_DINH` hoặc nằm trong `[giaToiThieu, giaToiDa]` nếu `KHOANG_GIA`), `ghiChu` (string?) |
- **Output (`201 Created`):**
  ```json
  {
    "hoSoDieuTri": {
      "id": "hs_01",
      "maHoSo": "HS-261225-001",
      "lichHenId": "lh_01",
      "trangThai": "HOAN_THANH",
      "tongTienChot": 600000
    }
  }
  ```
- **Mã lỗi:** `400` (thiếu thông tin, đơn giá khoảng ngoài `[min, max]`, chọn dịch vụ `NGUNG_CUNG_CAP`), `401`, `403` (không phải bác sĩ phụ trách lịch hẹn), `404`, `409` (lịch chưa đến/đã hủy hoặc lịch hẹn đã có hồ sơ), `500` (NFR-06).

### 5.4. `PATCH /api/ho-so-dieu-tri/[id]`

- **Vai trò:** `BAC_SI` (sở hữu hồ sơ)
- **Tham chiếu:** US-M4-01, REQ-13, BR-14, BR-18, BR-20, BR-21, BR-23, BR-26, NFR-06
- **Input (Path + JSON body):** `id` (string); body tùy chọn: `chanDoan`, `noiDungDieuTri`, `danDo`, `trangThai`, `dichVuDaThucHien` (cập nhật toàn bộ danh sách dịch vụ và tính lại `tongTienChot`).
- **Output (`200 OK`):** `{ "hoSoDieuTri": { "id": "hs_01", "tongTienChot": 600000, ... } }`
- **Mã lỗi:** `400`, `401`, `403`, `404`, `409` (`"Hồ sơ đã ghi nhận thanh toán, không thể chỉnh sửa dịch vụ hoặc số tiền"`), `500` (NFR-06).

### 5.5. `GET /api/thanh-toan`

- **Vai trò:** `LE_TAN`, `QUAN_TRI_VIEN`, `BAC_SI` (chỉ xem khoản liên quan lịch hẹn của chính mình theo BR-18)
- **Tham chiếu:** US-M4-03, REQ-13, BR-18, BR-20
- **Input (Query):** `tuNgay`, `denNgay` (`YYYY-MM-DD`), `hinhThuc` (`TIEN_MAT` \| `CHUYEN_KHOAN`), `tuKhoa` (string).
- **Output (`200 OK`):**
  ```json
  {
    "danhSach": [
      {
        "id": "tt_01",
        "maGhiNhan": "TT-261225-001",
        "hoSoDieuTriId": "hs_01",
        "lichHenId": "lh_01",
        "maHoSo": "HS-261225-001",
        "maLich": "DC-261225-021",
        "tenBenhNhan": "Lê Thảo",
        "soTien": 600000,
        "hinhThuc": "TIEN_MAT",
        "trangThai": "DA_THANH_TOAN",
        "nguoiGhiNhan": "Trần Mai Anh",
        "thoiGianGhiNhan": "2026-12-25T09:50:00+07:00"
      }
    ]
  }
  ```
- **Mã lỗi:** `401`, `403`, `500`.

### 5.6. `POST /api/thanh-toan`

- **Vai trò:** `LE_TAN`, `QUAN_TRI_VIEN` (`BAC_SI` bị từ chối `403`)
- **Tham chiếu:** US-M4-02, REQ-13, BR-20, BR-21, BR-24, BR-25, BR-26, NFR-06
- **Lưu ý:** Chỉ ghi nhận khoản đã thu bên ngoài; không nhận dữ liệu thẻ/QR hay xử lý giao dịch tiền thật.
- **Input (JSON body):**
  | Trường | Kiểu | Bắt buộc | Ghi chú |
  | --- | --- | --- | --- |
  | `hoSoDieuTriId` | string | Có | Lịch HOAN_TAT, hồ sơ HOAN_THANH và chưa có phiếu (BR-24) |
  | `hinhThuc` | `TIEN_MAT` \| `CHUYEN_KHOAN` | Có | Hình thức đã thu bên ngoài tại quầy |
  | `ghiChu` | string | Không | Ghi chú đối soát |
- **Output (`201 Created`):**
  ```json
  {
    "thanhToan": {
      "id": "tt_01",
      "maGhiNhan": "TT-261225-001",
      "hoSoDieuTriId": "hs_01",
      "lichHenId": "lh_01",
      "soTien": 600000,
      "hinhThuc": "TIEN_MAT",
      "trangThai": "DA_THANH_TOAN",
      "nguoiGhiNhan": "Trần Mai Anh",
      "ghiChu": "Khách thanh toán tiền mặt đủ tại quầy lễ tân.",
      "thoiGianGhiNhan": "2026-12-25T09:50:00+07:00"
    }
  }
  ```
- **Mã lỗi:** `400` (thiếu `hoSoDieuTriId` hoặc `hinhThuc`), `401`, `403` (`BAC_SI` không được ghi nhận thanh toán), `404` (không tìm thấy hồ sơ), `409` (`"Hồ sơ điều trị này đã được ghi nhận thanh toán trước đó"` — chống bấm 2 lần), `500` (NFR-06).

---

**Giao dịch 5.6** — Lấy người ghi nhận từ phiên. Khóa lịch và hồ sơ, kiểm tra lại trạng thái và các dòng dịch vụ. Ghi đúng bệnh nhân, lịch và tổng tiền từ hồ sơ. Chưa đủ điều kiện hoặc trùng phiếu trả 409. Nếu lỗi lưu, hoàn tác toàn bộ. Khi mất phản hồi, đọc lại 5.2 để đối chiếu trước khi thử lại. Không thu khách thêm lần nữa.

## 6. Module M5 – Chatbot hỗ trợ đặt lịch & Tra cứu bảng giá

### 6.1. `POST /api/chatbot/hoi`

- **Vai trò:** Công khai
- **Tham chiếu:** US-M5-01, US-M5-02, US-M5-03, US-M5-04, REQ-11, REQ-12, REQ-15, BR-11, BR-14, BR-19, NFR-07
- **Input (JSON body):** `maPhien` (string, tùy chọn — tự sinh nếu mở phiên mới), `noiDung` (string, bắt buộc).
- **Output (`200 OK`):**
  ```json
  {
    "maPhien": "chat_9f2a10",
    "traLoi": "Dịch vụ Trám răng có giá từ 200.000đ đến 400.000đ, giá thực tế sẽ chốt sau khi bác sĩ khám.",
    "yDinh": "HOI_GIA",
    "chuyenLeTan": false,
    "deXuatDatLich": null
  }
  ```
- **Mã lỗi:** `400` (tin nhắn trống), `503` (`{ "loi": "Trợ lý AI đang tạm gián đoạn, anh/chị vui lòng đặt lịch trực tiếp trên trang đặt lịch hoặc gọi lễ tân" }` — NFR-07).

### 6.2. `GET /api/chatbot/phien/[maPhien]`

- **Vai trò:** Khách có cookie phiên khớp `maPhien` hoặc `LE_TAN` / `QUAN_TRI_VIEN` (xem các phiên `daChuyenLeTan = true`)
- **Tham chiếu:** US-M5-02, US-M5-03
- **Input (Path):** `maPhien` (string)
- **Output (`200 OK`):** `{ "maPhien": "chat_9f2a10", "daChuyenLeTan": false, "tinNhan": [ ... ] }`
- **Mã lỗi:** `404`, `500`.

---

### 6.3. `POST /api/yeu-cau-dat-lich`

- **Người dùng** là khách trong phiên chatbot hiện tại. US-M5-02, REQ-06/07/08/11, BR-01–06, BR-11, BR-15.
- **Input** gồm maPhien khớp phiên, maGui ổn định khi thử lại, hoTen, soDienThoai 10 chữ số, email, dichVuId, ngayMongMuon dạng YYYY-MM-DD, gioMongMuon dạng HH:mm. bacSiId tùy chọn. Nếu chưa chọn bác sĩ, phải có ít nhất một bác sĩ phù hợp còn trống.
- **Output 201** trả `{"id":"yc_01","trangThai":"CHO_LE_TAN_TAO_LICH","giuCho":false}`. Lưu yêu cầu và đánh dấu chuyển lễ tân trong cùng giao dịch. Không tạo LichHen, không gửi email. Thử lại cùng maGui, phiên và nội dung trả 200 với yêu cầu đã lưu.
- **Lỗi** gồm 400 thiếu dữ liệu, 403 sai phiên, 409 trùng maGui khác nội dung hoặc hết giờ trống, 500 khi lưu thất bại. Chatbot chỉ báo đã chuyển sau khi lưu thành công.

### 6.4. `GET /api/yeu-cau-dat-lich`

- **Vai trò** LE_TAN. Màn 03b, US-M3-01, US-M5-02, REQ-08, BR-15, BR-20.
- **Input** tùy chọn ngayMongMuon dạng YYYY-MM-DD. Chỉ lấy yêu cầu chưa có LichHen tham chiếu, cũ nhất trước.
- **Output 200** trả danhSach rỗng hoặc các dòng như sau. Nút Đặt lịch mới gọi 4.3 với yeuCauDatLichId bằng id dòng và bác sĩ đã chọn.

  ```json
  {
    "danhSach": [
      {
        "id": "yc_01",
        "hoTen": "Lê Thảo",
        "soDienThoai": "0912340111",
        "email": "lethao@example.com",
        "dichVuId": "dv_02",
        "bacSiId": null,
        "ngayMongMuon": "2026-12-25",
        "gioMongMuon": "09:00",
        "trangThai": "CHO_LE_TAN_TAO_LICH"
      }
    ]
  }
  ```

- **Lỗi** gồm 400 sai ngày, 401 chưa đăng nhập, 403 sai quyền và 500 lỗi tải.

## 7. Bảng truy vết User Story → Bảng dữ liệu → REST API

> US-M2-03 bao gồm gửi và theo dõi yêu cầu nghỉ. US-M2-04 bao gồm quản lý ca, duyệt nghỉ và xử lý các lịch bị ảnh hưởng.

| Mã US      | Tên tóm tắt User Story                                                | Bảng dữ liệu liên quan                                                                                                  | REST API phục vụ                                                                                                               |
| ---------- | --------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `US-M1-01` | Đăng nhập và kiểm soát truy cập theo vai trò                          | `TaiKhoan`, `BacSi`                                                                                                     | `POST /api/auth/dang-nhap`, `POST /api/auth/dang-xuat`, `GET /api/auth/toi`                                                    |
| `US-M1-02` | Quản trị viên quản lý tài khoản và phân quyền                         | `TaiKhoan`                                                                                                              | `GET /api/tai-khoan`, `POST /api/tai-khoan`, `PATCH /api/tai-khoan/[id]`                                                       |
| `US-M1-03` | Quản trị viên quản lý dịch vụ và bảng giá                             | `DichVu`                                                                                                                | `GET /api/dich-vu`, `POST /api/dich-vu`, `PATCH /api/dich-vu/[id]`                                                             |
| `US-M2-01` | Quản trị viên quản lý hồ sơ 4 bác sĩ & gán dịch vụ                    | `BacSi`, `BacSiDichVu`, `DichVu`, `TaiKhoan`                                                                            | `GET /api/bac-si`, `POST /api/bac-si`, `PATCH /api/bac-si/[id]`                                                                |
| `US-M2-02` | Bác sĩ xem lịch làm việc cá nhân ngày/tuần                            | `CaLamViec`, `YeuCauNghi`, `LichHen`, `BacSi`                                                                           | `GET /api/ca-lam-viec`, `GET /api/lich-hen`                                                                                    |
| `US-M2-03` | Bác sĩ gửi yêu cầu báo nghỉ & theo dõi trạng thái                     | `YeuCauNghi`, `BacSi`, `LichHen`                                                                                        | `GET /api/yeu-cau-nghi`, `POST /api/yeu-cau-nghi`                                                                              |
| `US-M2-04` | Quản trị viên thiết lập ca làm, duyệt nghỉ và xử lý lịch bị ảnh hưởng | `CaLamViec`, `YeuCauNghi`, `LichHen`, `LichSuLichHen`                                                                   | `GET /api/yeu-cau-nghi`, `POST /api/ca-lam-viec`, `PATCH /api/ca-lam-viec/[id]`, `PATCH /api/yeu-cau-nghi/[id]`                |
| `US-M3-01` | Đặt lịch nhanh kèm Email & chống trùng giờ                            | `BenhNhan`, `LichHen`, `LichSuLichHen`, `CaLamViec`, `YeuCauNghi`, `BacSiDichVu`, `DichVu`, `LogEmail`, `YeuCauDatLich` | `GET /api/benh-nhan/tra-cuu-sdt`, `GET /api/gio-trong`, `POST /api/lich-hen`, `GET /api/yeu-cau-dat-lich`                      |
| `US-M3-02` | Lễ tân xem lịch chung, cập nhật trạng thái & xử lý lỗi lưu            | `LichHen`, `LichSuLichHen`, `BenhNhan`, `BacSi`, `LogEmail`                                                             | `GET /api/lich-hen`, `GET /api/lich-hen/[id]`, `PATCH /api/lich-hen/[id]`                                                      |
| `US-M3-03` | Gửi Email xác nhận & nhắc lịch 24h tiếng Việt có dấu                  | `LichHen`, `LogEmail`, `BenhNhan`                                                                                       | `PATCH /api/lich-hen/[id]`, `POST /api/nhac-lich/gui-ngay-mai`, `GET /api/log-email`, `POST /api/log-email/[id]/gui-lai`       |
| `US-M3-04` | Khách tự tra cứu & phản hồi xác nhận trên `/tra-cuu`                  | `LichHen`, `LichSuLichHen`, `BenhNhan`, `BacSi`, `DichVu`                                                               | `POST /api/lich-hen/tra-cuu`, `POST /api/lich-hen/tra-cuu/xac-nhan`                                                            |
| `US-M4-01` | Bác sĩ ghi nhận và cập nhật hồ sơ điều trị sau khám                   | `HoSoDieuTri`, `DichVuDaThucHien`, `LichHen`, `DichVu`, `ThanhToan`                                                     | `GET /api/lich-hen/[id]/ho-so-dieu-tri`, `POST /api/ho-so-dieu-tri`, `PATCH /api/ho-so-dieu-tri/[id]`                          |
| `US-M4-02` | Lễ tân/QTV ghi nhận thanh toán đã thu bên ngoài                       | `ThanhToan`, `HoSoDieuTri`, `LichHen`, `BenhNhan`, `TaiKhoan`                                                           | `GET /api/lich-hen/[id]/ho-so-dieu-tri`, `POST /api/thanh-toan`                                                                |
| `US-M4-03` | Tra cứu danh sách lượt khám, hồ sơ & thanh toán theo quyền            | `LichHen`, `HoSoDieuTri`, `DichVuDaThucHien`, `ThanhToan`, `BenhNhan`, `BacSi`                                          | `GET /api/m4/luot-kham`, `GET /api/lich-hen/[id]/ho-so-dieu-tri`, `GET /api/thanh-toan`                                        |
| `US-M5-01` | Bệnh nhân hỏi giá dịch vụ qua chatbot                                 | `DichVu`, `PhienChat`, `TinNhanChat`                                                                                    | `GET /api/dich-vu`, `POST /api/chatbot/hoi`                                                                                    |
| `US-M5-02` | Bệnh nhân gửi yêu cầu qua khung chat                                  | `PhienChat`, `TinNhanChat`, `DichVu`, `CaLamViec`, `YeuCauNghi`, `LichHen`, `BenhNhan`, `YeuCauDatLich`                 | `GET /api/gio-trong`, `POST /api/lich-hen`, `POST /api/chatbot/hoi`, `GET /api/yeu-cau-dat-lich`, `POST /api/yeu-cau-dat-lich` |
| `US-M5-03` | Chatbot từ chối chẩn đoán & chuyển lễ tân                             | `PhienChat`, `TinNhanChat`                                                                                              | `POST /api/chatbot/hoi`, `GET /api/chatbot/phien/[maPhien]`                                                                    |
| `US-M5-04` | Chatbot bảo mật thông tin người khác & hướng dẫn `/tra-cuu`           | `PhienChat`, `TinNhanChat`                                                                                              | `POST /api/chatbot/hoi`, `POST /api/lich-hen/tra-cuu`                                                                          |
