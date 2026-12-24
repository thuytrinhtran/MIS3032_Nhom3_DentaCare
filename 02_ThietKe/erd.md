# Thiết kế Cơ sở dữ liệu (ERD) toàn dự án DentaCare (M1–M5)

**Người thực hiện:** Đặng Nguyễn Quốc Bảo (VT4 – Backend + DevOps, Module M4)  
**Công nghệ CSDL:** PostgreSQL + Prisma 6 (`02_ThietKe/schema.prisma`)  
**Quy ước đặt tên:** Model dùng `PascalCase` tiếng Việt không dấu; trường và khóa dùng `camelCase` tiếng Việt không dấu; giá tiền lưu số nguyên VND (`Int`) để tránh sai số dấu phẩy động.

---

## 1. Sơ đồ ERD tổng thể (Mermaid)

```mermaid
erDiagram
    TaiKhoan |o--o| BacSi : "lienKet"
    TaiKhoan |o--o{ YeuCauNghi : "duyet"
    TaiKhoan |o--o{ LichHen : "tao"
    TaiKhoan |o--o{ LichSuLichHen : "thaoTac"
    TaiKhoan ||--o{ HoSoDieuTri : "ghiNhan"
    TaiKhoan ||--o{ ThanhToan : "ghiNhanThu"

    BacSi ||--o{ BacSiDichVu : "phuTrach"
    DichVu ||--o{ BacSiDichVu : "duocGan"
    BacSi ||--o{ CaLamViec : "co"
    BacSi ||--o{ YeuCauNghi : "gui"
    BacSi ||--o{ LichHen : "kham"
    BacSi ||--o{ HoSoDieuTri : "dieuTri"

    DichVu ||--o{ LichHen : "duKien"
    DichVu ||--o{ DichVuDaThucHien : "thamChieu"

    BenhNhan ||--o{ LichHen : "dat"
    BenhNhan ||--o{ HoSoDieuTri : "soHuu"
    BenhNhan ||--o{ ThanhToan : "thanhToan"
    BenhNhan |o--o{ PhienChat : "tuongTac"

    LichHen ||--o{ LichSuLichHen : "ghiLai"
    LichHen ||--o{ LogEmail : "gui"
    LichHen ||--o| HoSoDieuTri : "phatSinh"
    LichHen ||--o| ThanhToan : "doiChieu"

    HoSoDieuTri ||--|{ DichVuDaThucHien : "gom"
    HoSoDieuTri ||--o| ThanhToan : "duocGhiNhan"

    PhienChat ||--o{ TinNhanChat : "chua"

    PhienChat ||--o{ YeuCauDatLich : "gui"
    DichVu ||--o{ YeuCauDatLich : "duocChon"
    BacSi |o--o{ YeuCauDatLich : "mongMuon"
    YeuCauDatLich |o--o| LichHen : "chuyenThanh"

    YeuCauDatLich {
        string id PK
        string maGui
        string phienChatId FK
        string hoTen
        string soDienThoai
        string email
        string dichVuId FK
        string bacSiId FK
        date ngayMongMuon
        string gioMongMuon
        datetime ngayTao
    }

    TaiKhoan {
        string id PK
        string tenDangNhap UK
        string email UK
        string matKhauHash
        string hoTen
        enum vaiTro
        enum trangThai
        datetime ngayTao
        datetime ngayCapNhat
    }

    DichVu {
        string id PK
        string maDichVu UK
        string tenDichVu
        string moTa
        int thoiLuongPhut
        enum loaiGia
        int donGiaCoDinh
        int giaToiThieu
        int giaToiDa
        enum trangThai
        datetime ngayTao
        datetime ngayCapNhat
    }

    BacSi {
        string id PK
        string maBacSi UK
        string taiKhoanId FK,UK
        string hoTen
        string soDienThoai
        string chuyenMon
        enum trangThai
        datetime ngayTao
        datetime ngayCapNhat
    }

    BacSiDichVu {
        string bacSiId PK,FK
        string dichVuId PK,FK
        datetime ngayPhanCong
    }

    CaLamViec {
        string id PK
        string bacSiId FK
        int thuTrongTuan
        date ngayCuThe
        string gioBatDau
        string gioKetThuc
        boolean dangHoatDong
        datetime ngayTao
        datetime ngayCapNhat
    }

    YeuCauNghi {
        string id PK
        string bacSiId FK
        date ngayNghi
        enum phamVi
        string gioBatDau
        string gioKetThuc
        string lyDo
        enum trangThai
        string ghiChuDuyet
        string nguoiDuyetId FK
        datetime thoiGianDuyet
        datetime ngayTao
        datetime ngayCapNhat
    }

    BenhNhan {
        string id PK
        string maBenhNhan UK
        string hoTen
        string soDienThoai UK
        string email
        date ngaySinh
        string diaChi
        string ghiChu
        datetime ngayTao
        datetime ngayCapNhat
    }

    LichHen {
        string id PK
        string yeuCauDatLichId FK, UK
        string maLich UK
        string benhNhanId FK
        string bacSiId FK
        string dichVuDuKienId FK
        date ngayHen
        string gioBatDau
        string gioKetThuc
        enum kenhDat
        enum trangThai
        boolean khachXacNhanSeDen
        datetime thoiGianKhachXacNhan
        string lyDoHuy
        string ghiChu
        string nguoiTaoId FK
        datetime ngayTao
        datetime ngayCapNhat
    }

    LichSuLichHen {
        string id PK
        string lichHenId FK
        enum hanhDong
        enum trangThaiCu
        enum trangThaiMoi
        string bacSiIdCu
        string bacSiIdMoi
        date ngayCu
        string gioBatDauCu
        string gioKetThucCu
        date ngayMoi
        string gioBatDauMoi
        string gioKetThucMoi
        string lyDo
        string nguoiThaoTacId FK
        datetime thoiGianThaoTac
    }

    LogEmail {
        string id PK
        string lichHenId FK
        string nguoiNhanEmail
        string tieuDe
        enum loaiEmail
        enum trangThai
        string loiChiTiet
        int soLanThu
        datetime thoiGianGui
    }

    HoSoDieuTri {
        string id PK
        string maHoSo UK
        string lichHenId FK,UK
        string benhNhanId FK
        string bacSiId FK
        string nguoiTaoId FK
        string chanDoan
        string noiDungDieuTri
        string danDo
        enum trangThai
        int tongTienChot
        datetime ngayTao
        datetime ngayCapNhat
    }

    DichVuDaThucHien {
        string id PK
        string hoSoDieuTriId FK
        string dichVuId FK
        string tenDichVuTaiThoiDiem
        int soLuong
        int donGiaTaiThoiDiem
        int thanhTien
        string ghiChu
    }

    ThanhToan {
        string id PK
        string maGhiNhan UK
        string hoSoDieuTriId FK,UK
        string lichHenId FK,UK
        string benhNhanId FK
        int soTien
        enum hinhThuc
        enum trangThai
        string nguoiGhiNhanId FK
        datetime thoiGianGhiNhan
        string ghiChu
    }

    PhienChat {
        string id PK
        string maPhien UK
        string benhNhanId FK
        boolean daChuyenLeTan
        datetime ngayTao
        datetime ngayCapNhat
    }

    TinNhanChat {
        string id PK
        string phienChatId FK
        enum vaiTro
        string noiDung
        string yDinh
        datetime ngayTao
    }
```

---

## 2. Mô tả chi tiết các thực thể và Enum

### 2.1. Bảng Enum toàn hệ thống

| Tên Enum               | Giá trị                                                                                                                | Nghĩa tiếng Việt / Ghi chú                                                                                                         |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `VaiTro`               | `QUAN_TRI_VIEN`, `LE_TAN`, `BAC_SI`, `BENH_NHAN`                                                                       | `[GIẢ ĐỊNH]` Thêm `BENH_NHAN` để đồng bộ với mockup M5 có hiển thị tài khoản Bệnh nhân; mặc định v1.0 quản lý tài khoản nhân viên. |
| `TrangThaiTaiKhoan`    | `HOAT_DONG`, `BI_KHOA`                                                                                                 | Trạng thái hoạt động của tài khoản (US-M1-02).                                                                                     |
| `LoaiGia`              | `CO_DINH`, `KHOANG_GIA`                                                                                                | Giá cố định hoặc khoảng min–max (US-M1-03, BR-14).                                                                                 |
| `TrangThaiDichVu`      | `DANG_CUNG_CAP`, `NGUNG_CUNG_CAP`                                                                                      | Không xóa cứng dịch vụ (D-05, BR-21).                                                                                              |
| `TrangThaiBacSi`       | `DANG_LAM_VIEC`, `NGUNG_HOAT_DONG`                                                                                     | Không xóa cứng bác sĩ đã có lịch hẹn (BR-08).                                                                                      |
| `PhamViNghi`           | `CA_NGAY`, `THEO_KHUNG_GIO`                                                                                            | Phạm vi xin nghỉ của bác sĩ (US-M2-03).                                                                                            |
| `TrangThaiYeuCauNghi`  | `CHO_DUYET`, `DA_DUYET`, `TU_CHOI`                                                                                     | Quy trình duyệt nghỉ (BR-17).                                                                                                      |
| `KenhDatLich`          | `TRANG_DAT_LICH`, `CHATBOT`, `LE_TAN`, `VANG_LAI`                                                                      | Phân luồng trạng thái khởi tạo và kiểm tra khách vãng lai (BR-13, BR-15).                                                          |
| `TrangThaiLichHen`     | `CHO_XAC_NHAN`, `DA_XAC_NHAN`, `DA_DEN`, `DANG_KHAM`, `HOAN_TAT`, `DA_HUY`, `VANG_MAT`                                 | `[GIẢ ĐỊNH]` Tạm dùng theo yêu cầu dự án; cần nhóm chốt thống nhất tên `Hoàn tất`/`Hoàn thành` và `Vắng mặt`/`Không đến`.          |
| `HanhDongLichHen`      | `TAO_MOI`, `XAC_NHAN`, `DOI_GIO`, `CHECK_IN`, `BAT_DAU_KHAM`, `HOAN_TAT`, `HUY`, `DANH_DAU_VANG_MAT`, `KHACH_PHAN_HOI` | Ghi vết mọi thay đổi lịch hẹn (BR-12).                                                                                             |
| `TrangThaiHoSoDieuTri` | `DANG_GHI_NHAN`, `HOAN_THANH`                                                                                          | `[GIẢ ĐỊNH]` Quản lý độc lập với `TrangThaiLichHen` và `TrangThaiThanhToan` (REQ-13).                                              |
| `HinhThucThanhToan`    | `TIEN_MAT`, `CHUYEN_KHOAN`                                                                                             | `[GIẢ ĐỊNH]` Chỉ ghi nhận hình thức đã thu bên ngoài tại quầy; không có cổng thanh toán, QR hay thẻ.                               |
| `TrangThaiThanhToan`   | `CHUA_THANH_TOAN`, `DA_THANH_TOAN`                                                                                     | `[GIẢ ĐỊNH]` Tách biệt với lịch hẹn và hồ sơ điều trị (REQ-13).                                                                    |
| `LoaiEmail`            | `XAC_NHAN_LICH`, `NHAC_LICH_24H`                                                                                       | Email xác nhận sau khi duyệt và nhắc lịch trước 24h (BR-10, BR-15).                                                                |
| `TrangThaiEmail`       | `DANG_GUI`, `THANH_CONG`, `THAT_BAI`                                                                                   | Theo dõi gửi lỗi để hỗ trợ gửi lại (US-M3-03 AC4).                                                                                 |
| `VaiTroTinNhan`        | `NGUOI_DUNG`, `TRO_LY`, `HE_THONG`                                                                                     | Phân biệt lượt nhắn trong phiên chat M5.                                                                                           |

---

### 2.2. Module M1 – Tài khoản, Phân quyền, Dịch vụ và Giá

#### `TaiKhoan`

| Trường        | Kiểu                | Bắt buộc | Khóa / Ràng buộc           | Mô tả                                                                  |
| ------------- | ------------------- | -------- | -------------------------- | ---------------------------------------------------------------------- |
| `id`          | String              | Có       | PK (`cuid`)                | Khóa chính.                                                            |
| `tenDangNhap` | String              | Có       | Unique                     | Tên đăng nhập duy nhất (US-M1-02).                                     |
| `email`       | String?             | Không    | Unique                     | Email liên hệ. Tài khoản đăng nhập bằng tên đăng nhập.                 |
| `matKhauHash` | String              | Có       | —                          | Mật khẩu đã băm, tuyệt đối không trả qua API (NFR-05).                 |
| `hoTen`       | String              | Có       | —                          | Họ tên hiển thị.                                                       |
| `vaiTro`      | `VaiTro`            | Có       | Enum                       | Vai trò phân quyền (`QUAN_TRI_VIEN`, `LE_TAN`, `BAC_SI`, `BENH_NHAN`). |
| `trangThai`   | `TrangThaiTaiKhoan` | Có       | Enum, mặc định `HOAT_DONG` | Khóa/mở khóa tài khoản (US-M1-02 AC5).                                 |
| `ngayTao`     | DateTime            | Có       | Mặc định `now()`           | Thời điểm tạo.                                                         |
| `ngayCapNhat` | DateTime            | Có       | `@updatedAt`               | Thời điểm cập nhật cuối.                                               |

#### `DichVu`

| Trường          | Kiểu              | Bắt buộc      | Khóa / Ràng buộc                 | Mô tả                                                      |
| --------------- | ----------------- | ------------- | -------------------------------- | ---------------------------------------------------------- |
| `id`            | String            | Có            | PK (`cuid`)                      | Khóa chính.                                                |
| `maDichVu`      | String            | Có            | Unique                           | Mã tự sinh (`DV001`...), không đổi khi sửa (D-04).         |
| `tenDichVu`     | String            | Có            | —                                | Tên dịch vụ nha khoa.                                      |
| `moTa`          | String?           | Không         | —                                | Mô tả ngắn dịch vụ.                                        |
| `thoiLuongPhut` | Int               | Có            | Bội số dương của 30              | Thời lượng thực hiện (BR-03).                              |
| `loaiGia`       | `LoaiGia`         | Có            | Enum (`CO_DINH` \| `KHOANG_GIA`) | Kiểu định giá.                                             |
| `donGiaCoDinh`  | Int?              | Tùy `loaiGia` | >= 0                             | Giá cố định (VND) khi `loaiGia = CO_DINH`.                 |
| `giaToiThieu`   | Int?              | Tùy `loaiGia` | >= 0, <= `giaToiDa`              | Giá tối thiểu (VND) khi `loaiGia = KHOANG_GIA`.            |
| `giaToiDa`      | Int?              | Tùy `loaiGia` | >= `giaToiThieu`                 | Giá tối đa (VND) khi `loaiGia = KHOANG_GIA`.               |
| `trangThai`     | `TrangThaiDichVu` | Có            | Enum, mặc định `DANG_CUNG_CAP`   | Chỉ chuyển `NGUNG_CUNG_CAP`, không xóa cứng (D-05, BR-21). |
| `ngayTao`       | DateTime          | Có            | Mặc định `now()`                 | Thời điểm tạo.                                             |
| `ngayCapNhat`   | DateTime          | Có            | `@updatedAt`                     | Thời điểm cập nhật cuối.                                   |

---

### 2.3. Module M2 – Bác sĩ, Chuyên môn, Ca làm và Yêu cầu nghỉ

#### `BacSi`

| Trường        | Kiểu             | Bắt buộc | Khóa / Ràng buộc               | Mô tả                                                 |
| ------------- | ---------------- | -------- | ------------------------------ | ----------------------------------------------------- |
| `id`          | String           | Có       | PK (`cuid`)                    | Khóa chính.                                           |
| `maBacSi`     | String           | Có       | Unique                         | `[GIẢ ĐỊNH]` Mã bác sĩ tự sinh (`BS001`–`BS004`).     |
| `taiKhoanId`  | String?          | Không    | FK → `TaiKhoan.id`, Unique     | Tài khoản đăng nhập tương ứng của bác sĩ (BR-18).     |
| `hoTen`       | String           | Có       | —                              | Họ tên bác sĩ.                                        |
| `soDienThoai` | String           | Có       | —                              | Số điện thoại liên hệ.                                |
| `chuyenMon`   | String?          | Không    | —                              | Chuyên môn chính (VD: Nha tổng quát, Chỉnh nha).      |
| `trangThai`   | `TrangThaiBacSi` | Có       | Enum, mặc định `DANG_LAM_VIEC` | Chỉ chuyển `NGUNG_HOAT_DONG`, không xóa cứng (BR-08). |
| `ngayTao`     | DateTime         | Có       | Mặc định `now()`               | Thời điểm tạo.                                        |
| `ngayCapNhat` | DateTime         | Có       | `@updatedAt`                   | Thời điểm cập nhật cuối.                              |

#### `BacSiDichVu`

| Trường         | Kiểu     | Bắt buộc | Khóa / Ràng buộc                           | Mô tả                             |
| -------------- | -------- | -------- | ------------------------------------------ | --------------------------------- |
| `bacSiId`      | String   | Có       | PK phức hợp, FK → `BacSi.id` (`Restrict`)  | Bác sĩ được phân công.            |
| `dichVuId`     | String   | Có       | PK phức hợp, FK → `DichVu.id` (`Restrict`) | Dịch vụ bác sĩ phụ trách (BR-06). |
| `ngayPhanCong` | DateTime | Có       | Mặc định `now()`                           | Thời điểm gán dịch vụ.            |

#### `CaLamViec`

| Trường         | Kiểu     | Bắt buộc | Khóa / Ràng buộc                    | Mô tả                                                                  |
| -------------- | -------- | -------- | ----------------------------------- | ---------------------------------------------------------------------- |
| `id`           | String   | Có       | PK (`cuid`)                         | Khóa chính.                                                            |
| `bacSiId`      | String   | Có       | FK → `BacSi.id` (`Restrict`), Index | Bác sĩ sở hữu ca làm.                                                  |
| `thuTrongTuan` | Int?     | Tùy      | `1..6` (Thứ Hai–Thứ Bảy)            | Ca tuần định kỳ. Chọn đúng một trường giữa thứ và ngày cụ thể (BR-01). |
| `ngayCuThe`    | Date?    | Tùy      | —                                   | `[GIẢ ĐỊNH]` Ca ngoại lệ cho một ngày cụ thể nếu cần ghi đè ca tuần.   |
| `gioBatDau`    | String   | Có       | `"HH:mm"`                           | Thuộc 08:00–12:00 hoặc 13:30–17:00 (BR-01).                            |
| `gioKetThuc`   | String   | Có       | `"HH:mm"`                           | Không chồng lấn ca khác cùng ngày (BR-02).                             |
| `dangHoatDong` | Boolean  | Có       | Mặc định `true`                     | Bật/tắt ca làm mà giữ lịch sử.                                         |
| `ngayTao`      | DateTime | Có       | Mặc định `now()`                    | Thời điểm tạo.                                                         |
| `ngayCapNhat`  | DateTime | Có       | `@updatedAt`                        | Thời điểm cập nhật.                                                    |

#### `YeuCauNghi`

| Trường          | Kiểu                  | Bắt buộc     | Khóa / Ràng buộc                     | Mô tả                                       |
| --------------- | --------------------- | ------------ | ------------------------------------ | ------------------------------------------- |
| `id`            | String                | Có           | PK (`cuid`)                          | Khóa chính.                                 |
| `bacSiId`       | String                | Có           | FK → `BacSi.id` (`Restrict`), Index  | Bác sĩ gửi yêu cầu nghỉ.                    |
| `ngayNghi`      | Date                  | Có           | Index                                | Ngày xin nghỉ.                              |
| `phamVi`        | `PhamViNghi`          | Có           | Enum (`CA_NGAY` \| `THEO_KHUNG_GIO`) | Nghỉ cả ngày hoặc theo khung giờ.           |
| `gioBatDau`     | String?               | Tùy `phamVi` | `"HH:mm"`                            | Bắt buộc khi `THEO_KHUNG_GIO`.              |
| `gioKetThuc`    | String?               | Tùy `phamVi` | `"HH:mm"`                            | Bắt buộc khi `THEO_KHUNG_GIO`.              |
| `lyDo`          | String?               | Không        | —                                    | Lý do xin nghỉ của bác sĩ.                  |
| `trangThai`     | `TrangThaiYeuCauNghi` | Có           | Enum, mặc định `CHO_DUYET`           | Chỉ đổi lịch khi `DA_DUYET` (BR-05, BR-17). |
| `ghiChuDuyet`   | String?               | Không        | —                                    | Ghi chú khi duyệt hoặc từ chối.             |
| `nguoiDuyetId`  | String?               | Không        | FK → `TaiKhoan.id`                   | Quản trị viên xử lý yêu cầu.                |
| `thoiGianDuyet` | DateTime?             | Không        | —                                    | Thời điểm duyệt/từ chối.                    |
| `ngayTao`       | DateTime              | Có           | Mặc định `now()`                     | Thời điểm gửi yêu cầu.                      |
| `ngayCapNhat`   | DateTime              | Có           | `@updatedAt`                         | Thời điểm cập nhật.                         |

---

### 2.4. Module M3 – Bệnh nhân, Lịch hẹn, Lịch sử và Log Email

#### `BenhNhan`

| Trường        | Kiểu     | Bắt buộc | Khóa / Ràng buộc | Mô tả                                                      |
| ------------- | -------- | -------- | ---------------- | ---------------------------------------------------------- |
| `id`          | String   | Có       | PK (`cuid`)      | Khóa chính.                                                |
| `maBenhNhan`  | String   | Có       | Unique           | `[GIẢ ĐỊNH]` Mã định danh nội bộ (`BN0001`...).            |
| `hoTen`       | String   | Có       | —                | Họ tên bệnh nhân.                                          |
| `soDienThoai` | String   | Có       | Unique           | 10 chữ số; tra cứu khách cũ và kiểm tra 4 số cuối (BR-19). |
| `email`       | String   | Có       | —                | Bắt buộc để gửi email xác nhận/nhắc lịch (REQ-06).         |
| `ngaySinh`    | Date?    | Không    | —                | Ngày sinh (nếu khách cung cấp).                            |
| `diaChi`      | String?  | Không    | —                | Địa chỉ (nếu khách cung cấp).                              |
| `ghiChu`      | String?  | Không    | —                | Ghi chú chung về bệnh nhân (dị ứng, lưu ý).                |
| `ngayTao`     | DateTime | Có       | Mặc định `now()` | Thời điểm tạo.                                             |
| `ngayCapNhat` | DateTime | Có       | `@updatedAt`     | Thời điểm cập nhật.                                        |

#### `LichHen`

| Trường                 | Kiểu               | Bắt buộc  | Khóa / Ràng buộc                       | Mô tả                                                                            |
| ---------------------- | ------------------ | --------- | -------------------------------------- | -------------------------------------------------------------------------------- |
| `id`                   | String             | Có        | PK (`cuid`)                            | Khóa chính.                                                                      |
| `yeuCauDatLichId`      | String?            | Theo kênh | FK → YeuCauDatLich.id, Unique          | Chỉ có khi lễ tân tạo lịch từ yêu cầu chatbot.                                   |
| `maLich`               | String             | Có        | Unique                                 | Mã lịch hẹn dạng `DC-YYMMDD-NNN` dùng cho email và `/tra-cuu` (BR-19).           |
| `benhNhanId`           | String             | Có        | FK → `BenhNhan.id` (`Restrict`), Index | Bệnh nhân đặt lịch.                                                              |
| `bacSiId`              | String             | Có        | FK → `BacSi.id` (`Restrict`), Index    | Bác sĩ phụ trách lịch hẹn.                                                       |
| `dichVuDuKienId`       | String             | Có        | FK → `DichVu.id` (`Restrict`)          | Dịch vụ dự kiến khi đặt (khác với dịch vụ thực tế có thể bổ sung khi khám ở M4). |
| `ngayHen`              | Date               | Có        | Index                                  | Ngày hẹn khám.                                                                   |
| `gioBatDau`            | String             | Có        | `"HH:mm"`                              | Giờ bắt đầu hẹn.                                                                 |
| `gioKetThuc`           | String             | Có        | `"HH:mm"`                              | Tính từ `gioBatDau` + `thoiLuongPhut` (BR-03, BR-04).                            |
| `kenhDat`              | `KenhDatLich`      | Có        | Enum                                   | Nguồn tạo lịch (`TRANG_DAT_LICH`, `CHATBOT`, `LE_TAN`, `VANG_LAI`).              |
| `trangThai`            | `TrangThaiLichHen` | Có        | Enum, mặc định `CHO_XAC_NHAN`          | Trạng thái vòng đời lịch hẹn (BR-04, BR-15, BR-16).                              |
| `khachXacNhanSeDen`    | Boolean            | Có        | Mặc định `false`                       | Cờ ghi nhận khách bấm "Xác nhận sẽ đến" trên `/tra-cuu`.                         |
| `thoiGianKhachXacNhan` | DateTime?          | Không     | —                                      | Thời điểm khách phản hồi xác nhận.                                               |
| `lyDoHuy`              | String?            | Tùy       | —                                      | Bắt buộc khi `trangThai = DA_HUY` (BR-16).                                       |
| `ghiChu`               | String?            | Không     | —                                      | Ghi chú tiếp nhận của lễ tân/khách.                                              |
| `nguoiTaoId`           | String?            | Không     | FK → `TaiKhoan.id`                     | Tài khoản nhân viên tạo lịch (null nếu khách tự đặt).                            |
| `ngayTao`              | DateTime           | Có        | Mặc định `now()`                       | Thời điểm tạo.                                                                   |
| `ngayCapNhat`          | DateTime           | Có        | `@updatedAt`                           | Thời điểm cập nhật.                                                              |

#### `LichSuLichHen`

| Trường                                       | Kiểu                | Bắt buộc       | Khóa / Ràng buộc                     | Mô tả                                                     |
| -------------------------------------------- | ------------------- | -------------- | ------------------------------------ | --------------------------------------------------------- |
| `id`                                         | String              | Có             | PK (`cuid`)                          | Khóa chính.                                               |
| `lichHenId`                                  | String              | Có             | FK → `LichHen.id` (`Cascade`), Index | Lịch hẹn được tác động.                                   |
| `hanhDong`                                   | `HanhDongLichHen`   | Có             | Enum                                 | Loại thao tác (tạo, xác nhận, đổi giờ, check-in, hủy...). |
| `trangThaiCu`                                | `TrangThaiLichHen?` | Không          | Enum                                 | Trạng thái trước khi đổi.                                 |
| `trangThaiMoi`                               | `TrangThaiLichHen`  | Có             | Enum                                 | Trạng thái sau thao tác.                                  |
| `bacSiIdCu` / `bacSiIdMoi`                   | String?             | Khi đổi bác sĩ | Bản chụp mã                          | Lưu hai mã trong lịch sử khi đổi bác sĩ.                  |
| `ngayCu` / `gioBatDauCu` / `gioKetThucCu`    | Date? / String?     | Không          | —                                    | Lưu khung giờ cũ khi đổi lịch (BR-12).                    |
| `ngayMoi` / `gioBatDauMoi` / `gioKetThucMoi` | Date? / String?     | Không          | —                                    | Lưu khung giờ mới khi đổi lịch (BR-12).                   |
| `lyDo`                                       | String?             | Không          | —                                    | Lý do đổi hoặc hủy (BR-12, BR-16).                        |
| `nguoiThaoTacId`                             | String?             | Không          | FK → `TaiKhoan.id`                   | Người thực hiện thao tác (BR-12).                         |
| `thoiGianThaoTac`                            | DateTime            | Có             | Mặc định `now()`, Index              | Thời điểm thao tác.                                       |

#### `LogEmail`

| Trường           | Kiểu             | Bắt buộc | Khóa / Ràng buộc                            | Mô tả                                        |
| ---------------- | ---------------- | -------- | ------------------------------------------- | -------------------------------------------- |
| `id`             | String           | Có       | PK (`cuid`)                                 | Khóa chính.                                  |
| `lichHenId`      | String           | Có       | FK → `LichHen.id` (`Cascade`), Index        | Lịch hẹn liên quan.                          |
| `nguoiNhanEmail` | String           | Có       | —                                           | Địa chỉ email người nhận.                    |
| `tieuDe`         | String           | Có       | —                                           | Tiêu đề email tiếng Việt có dấu.             |
| `loaiEmail`      | `LoaiEmail`      | Có       | Enum (`XAC_NHAN_LICH` \| `NHAC_LICH_24H`)   | Phân loại email.                             |
| `trangThai`      | `TrangThaiEmail` | Có       | Enum (`DANG_GUI`, `THANH_CONG`, `THAT_BAI`) | Trạng thái gửi (US-M3-03 AC4).               |
| `loiChiTiet`     | String?          | Không    | —                                           | Thông điệp lỗi SMTP/Nodemailer nếu thất bại. |
| `soLanThu`       | Int              | Có       | Mặc định `1`                                | Số lần đã thử gửi / gửi lại.                 |
| `thoiGianGui`    | DateTime         | Có       | Mặc định `now()`                            | Thời điểm gửi gần nhất.                      |

---

### 2.5. Module M4 – Hồ sơ điều trị, Dịch vụ đã thực hiện và Ghi nhận thanh toán

#### `HoSoDieuTri`

| Trường           | Kiểu                   | Bắt buộc | Khóa / Ràng buộc                       | Mô tả                                                     |
| ---------------- | ---------------------- | -------- | -------------------------------------- | --------------------------------------------------------- |
| `id`             | String                 | Có       | PK (`cuid`)                            | Khóa chính.                                               |
| `maHoSo`         | String                 | Có       | Unique                                 | `[GIẢ ĐỊNH]` Mã hồ sơ tự sinh (`HS-261225-001`).          |
| `lichHenId`      | String                 | Có       | FK → `LichHen.id` (`Restrict`), Unique | `[GIẢ ĐỊNH]` Mỗi lịch hẹn gắn tối đa 1 hồ sơ điều trị.    |
| `benhNhanId`     | String                 | Có       | FK → `BenhNhan.id` (`Restrict`), Index | Liên kết bệnh nhân.                                       |
| `bacSiId`        | String                 | Có       | FK → `BacSi.id` (`Restrict`), Index    | Bác sĩ điều trị chịu trách nhiệm hồ sơ.                   |
| `nguoiTaoId`     | String                 | Có       | FK → `TaiKhoan.id` (`Restrict`)        | Tài khoản bác sĩ tạo hồ sơ.                               |
| `chanDoan`       | String                 | Có       | —                                      | Nhận định lâm sàng / kết quả khám thực tế.                |
| `noiDungDieuTri` | String                 | Có       | —                                      | Mô tả thủ thuật, quá trình điều trị đã thực hiện.         |
| `danDo`          | String?                | Không    | —                                      | Dặn dò bệnh nhân sau khám.                                |
| `trangThai`      | `TrangThaiHoSoDieuTri` | Có       | Enum, mặc định `DANG_GHI_NHAN`         | Tách biệt với trạng thái lịch hẹn và thanh toán (REQ-13). |
| `tongTienChot`   | Int                    | Có       | Mặc định `0`, >= 0                     | Tổng thành tiền VND của các `DichVuDaThucHien`.           |
| `ngayTao`        | DateTime               | Có       | Mặc định `now()`                       | Thời điểm lập hồ sơ.                                      |
| `ngayCapNhat`    | DateTime               | Có       | `@updatedAt`                           | Thời điểm cập nhật cuối.                                  |

#### `DichVuDaThucHien`

| Trường                 | Kiểu    | Bắt buộc | Khóa / Ràng buộc                         | Mô tả                                                                                                                                                                                                             |
| ---------------------- | ------- | -------- | ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                   | String  | Có       | PK (`cuid`)                              | Khóa chính.                                                                                                                                                                                                       |
| `hoSoDieuTriId`        | String  | Có       | FK → `HoSoDieuTri.id` (`Cascade`), Index | Hồ sơ điều trị chứa dịch vụ.                                                                                                                                                                                      |
| `dichVuId`             | String  | Có       | FK → `DichVu.id` (`Restrict`), Index     | Tham chiếu danh mục dịch vụ (giữ nguyên ngay cả khi dịch vụ sau này `NGUNG_CUNG_CAP`).                                                                                                                            |
| `tenDichVuTaiThoiDiem` | String  | Có       | —                                        | `[GIẢ ĐỊNH]` Snapshot tên dịch vụ tại thời điểm ghi nhận.                                                                                                                                                         |
| `soLuong`              | Int     | Có       | Mặc định `1`, >= 1                       | Số lượng thực hiện (VD: 2 răng trám).                                                                                                                                                                             |
| `donGiaTaiThoiDiem`    | Int     | Có       | >= 0                                     | **Snapshot đơn giá (VND) tại thời điểm ghi nhận**. Nếu dịch vụ thuộc `KHOANG_GIA`, bác sĩ chốt 1 mức giá nằm trong `[giaToiThieu, giaToiDa]` (BR-14). Khi bảng giá đổi sau này, trường này **không đổi** (BR-21). |
| `thanhTien`            | Int     | Có       | `soLuong * donGiaTaiThoiDiem`            | Thành tiền VND chốt cho dòng dịch vụ.                                                                                                                                                                             |
| `ghiChu`               | String? | Không    | —                                        | Chi tiết vị trí răng / ghi chú thủ thuật.                                                                                                                                                                         |

#### `ThanhToan`

> **Lưu ý phạm vi:** Hệ thống **CHỈ GHI NHẬN** khoản đã thu bên ngoài tại quầy, **KHÔNG** hỗ trợ thanh toán trực tuyến, cổng thanh toán, QR hay thẻ.

| Trường            | Kiểu                 | Bắt buộc | Khóa / Ràng buộc                               | Mô tả                                                                                                                    |
| ----------------- | -------------------- | -------- | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `id`              | String               | Có       | PK (`cuid`)                                    | Khóa chính.                                                                                                              |
| `maGhiNhan`       | String               | Có       | Unique                                         | `[GIẢ ĐỊNH]` Mã phiếu ghi nhận thu (`TT-261225-001`).                                                                    |
| `hoSoDieuTriId`   | String               | Có       | FK → `HoSoDieuTri.id` (`Restrict`), **Unique** | **Chống ghi nhận thanh toán 2 lần** cho cùng 1 hồ sơ điều trị; v1.0 không trả nhiều lần/công nợ (`[GIẢ ĐỊNH]`).          |
| `lichHenId`       | String               | Có       | FK → `LichHen.id` (`Restrict`), **Unique**     | Đối chiếu trực tiếp với lịch hẹn.                                                                                        |
| `benhNhanId`      | String               | Có       | FK → `BenhNhan.id` (`Restrict`), Index         | Bệnh nhân của khoản thu.                                                                                                 |
| `soTien`          | Int                  | Có       | >= 0                                           | Số tiền đã thu bên ngoài (VND), chốt bằng `HoSoDieuTri.tongTienChot` tại thời điểm ghi nhận (BR-21).                     |
| `hinhThuc`        | `HinhThucThanhToan`  | Có       | Enum (`TIEN_MAT` \| `CHUYEN_KHOAN`)            | Hình thức khách đã trả bên ngoài hệ thống (`[GIẢ ĐỊNH]`).                                                                |
| `trangThai`       | `TrangThaiThanhToan` | Có       | Enum, mặc định `DA_THANH_TOAN`                 | Tách biệt với `LichHen` và `HoSoDieuTri` (REQ-13). Khi chưa có bản ghi `ThanhToan`, hệ thống hiển thị `Chưa thanh toán`. |
| `nguoiGhiNhanId`  | String               | Có       | FK → `TaiKhoan.id` (`Restrict`)                | Nhân viên (Lễ tân / Quản trị viên) thực hiện ghi nhận thu.                                                               |
| `thoiGianGhiNhan` | DateTime             | Có       | Mặc định `now()`, Index                        | Thời điểm ghi nhận.                                                                                                      |
| `ghiChu`          | String?              | Không    | —                                              | Ghi chú đối soát (VD: "Đã nhận tiền mặt tại quầy").                                                                      |

---

### 2.6. Module M5 – Phiên chatbot và yêu cầu đặt lịch

**Quyết định đề xuất `[GIẢ ĐỊNH]`:** **Có lưu nhẹ hội thoại Chatbot** bằng 2 bảng `PhienChat` và `TinNhanChat`, vì:

1. Tài liệu `thiet-ke-AI-M5.docx` nêu rõ đầu vào của chatbot cần `Hội thoại: Các tin nhắn trước trong cùng phiên` để khách trả lời nối tiếp khi đặt lịch qua nhiều lượt (US-M5-02).
2. Tài liệu `test-plan.md` và `10-tinh-huong-thu-AI-M5.md` cần đối soát các ca chatbot từ chối chẩn đoán, chuyển lễ tân (US-M5-03) và đánh giá chất lượng AI trên 10–20 tình huống.
3. Ràng buộc bảo mật (NFR-05): Phiên chat dùng `maPhien` ẩn danh, `benhNhanId` nullable, và **tuyệt đối không lưu hay đưa thông tin hồ sơ điều trị** vào bảng chat hoặc prompt.

#### `YeuCauDatLich`

| Trường         | Kiểu            | Bắt buộc | Khóa / Ràng buộc  | Mô tả                                       |
| -------------- | --------------- | -------- | ----------------- | ------------------------------------------- |
| `id`           | String          | Có       | PK                | Mã yêu cầu tiếp nhận tại màn 03b.           |
| `maGui`        | String          | Có       | Unique theo phiên | Thử gửi lại cùng nội dung trả cùng yêu cầu. |
| `phienChatId`  | String          | Có       | FK → PhienChat.id | Phiên gửi yêu cầu.                          |
| `hoTen`        | String          | Có       | Khác rỗng         | Tên khách.                                  |
| `soDienThoai`  | String          | Có       | 10 chữ số         | Số liên hệ.                                 |
| `email`        | String          | Có       | Email hợp lệ      | Địa chỉ nhận thông báo sau xác nhận.        |
| `dichVuId`     | String          | Có       | FK → DichVu.id    | Dịch vụ dự kiến.                            |
| `bacSiId`      | String?         | Không    | FK → BacSi.id     | Lễ tân chọn nếu khách chưa chọn.            |
| `ngayMongMuon` | DateTime (Date) | Có       | Ngày mở cửa       | Ngày khách muốn khám.                       |
| `gioMongMuon`  | String          | Có       | HH:mm             | Giờ đề nghị, chưa giữ chỗ.                  |
| `ngayTao`      | DateTime        | Có       | Index             | Thứ tự tiếp nhận.                           |

Không lưu trạng thái yêu cầu lặp lại. Chưa có LichHen tham chiếu nghĩa là chờ tạo lịch. Có lịch liên kết nghĩa là đã xử lý kể cả khi lịch bị hủy sau này.

#### `PhienChat`

| Trường          | Kiểu     | Bắt buộc | Khóa / Ràng buộc               | Mô tả                                                              |
| --------------- | -------- | -------- | ------------------------------ | ------------------------------------------------------------------ |
| `id`            | String   | Có       | PK (`cuid`)                    | Khóa chính.                                                        |
| `maPhien`       | String   | Có       | Unique                         | Mã phiên hội thoại phía client/cookie.                             |
| `benhNhanId`    | String?  | Không    | FK → `BenhNhan.id` (`SetNull`) | Liên kết nếu khách đã gửi yêu cầu đặt lịch thành công trong phiên. |
| `daChuyenLeTan` | Boolean  | Có       | Mặc định `false`               | Đánh dấu phiên đã chuyển lễ tân hỗ trợ (US-M5-03 AC3).             |
| `ngayTao`       | DateTime | Có       | Mặc định `now()`               | Thời điểm bắt đầu phiên.                                           |
| `ngayCapNhat`   | DateTime | Có       | `@updatedAt`                   | Thời điểm tin nhắn cuối.                                           |

#### `TinNhanChat`

| Trường        | Kiểu            | Bắt buộc | Khóa / Ràng buộc                              | Mô tả                                                                                           |
| ------------- | --------------- | -------- | --------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `id`          | String          | Có       | PK (`cuid`)                                   | Khóa chính.                                                                                     |
| `phienChatId` | String          | Có       | FK → `PhienChat.id` (`Cascade`), Index        | Phiên chat chứa tin nhắn.                                                                       |
| `vaiTro`      | `VaiTroTinNhan` | Có       | Enum (`NGUOI_DUNG` \| `TRO_LY` \| `HE_THONG`) | Bên gửi tin nhắn.                                                                               |
| `noiDung`     | String          | Có       | —                                             | Nội dung tin nhắn.                                                                              |
| `yDinh`       | String?         | Không    | —                                             | Ý định AI phân loại (`HOI_GIA`, `DAT_LICH`, `TRA_CUU`, `CHAN_DOAN_TU_CHOI`, `KHAN_CAP_115`...). |
| `ngayTao`     | DateTime        | Có       | Mặc định `now()`, Index                       | Thời điểm gửi tin.                                                                              |

---

## 3. Cơ chế bảo vệ toàn vẹn dữ liệu cốt lõi

1. **Không xóa cứng bác sĩ và dịch vụ (BR-08, BR-21, D-05):** Toàn bộ quan hệ từ `LichHen`, `HoSoDieuTri`, `DichVuDaThucHien`, `CaLamViec`, `YeuCauNghi` trỏ về `BacSi` và `DichVu` đều dùng `onDelete: Restrict`. Nghiệp vụ chỉ cập nhật `trangThai` sang `NGUNG_HOAT_DONG` / `NGUNG_CUNG_CAP`.
2. **Bất biến số tiền lịch sử khi đổi giá (BR-21):** Bảng `DichVuDaThucHien` lưu `donGiaTaiThoiDiem` và `thanhTien`; bảng `HoSoDieuTri` lưu `tongTienChot`; bảng `ThanhToan` lưu `soTien`. Các cột này tách rời khỏi `DichVu.donGiaCoDinh` / `giaToiThieu` / `giaToiDa` sau khi ghi nhận.
3. **Chống ghi nhận thanh toán 2 lần:** Bảng `ThanhToan` đặt `hoSoDieuTriId` và `lichHenId` là `@unique` ở mức PostgreSQL kết hợp kiểm tra trong transaction.
4. **Kiểm tra hợp lệ Prisma 6:** Schema được lưu tại [`02_ThietKe/schema.prisma`](./schema.prisma) và đã kiểm tra bằng `npx prisma@6 validate --schema=02_ThietKe/schema.prisma`.

5. **Tính nhất quán** — [Ràng buộc PostgreSQL](./migrations/20261224000200_quy_tac/migration.sql) bổ sung kiểm tra đơn giá, thời lượng, kiểu ca, trùng giờ, liên kết lịch và người bệnh, điều kiện thu và khóa giá sau thu. Dùng cả hai migration theo thứ tự khi tạo CSDL mới. Không dùng riêng db push để thay thế.
6. **Ba trạng thái** — Không tạo phiếu chờ. CHUA_THANH_TOAN và CHUA_LAP là giá trị hiển thị khi chưa có phiếu hoặc hồ sơ. Giữ lịch Đang khám khi bác sĩ lưu hồ sơ Hoàn thành. Xem BR-22 đến BR-26 trong bản đề xuất và API 5.6.
