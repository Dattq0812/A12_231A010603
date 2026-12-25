# Lab A12 – SQLite (1): Tạo CSDL, thêm & truy vấn dữ liệu (Quản lý sinh viên)

Ứng dụng Android **Quản lý sinh viên** được xây dựng bằng **Java + XML** nhằm thực hành **SQLiteOpenHelper** (`onCreate`, `onUpgrade`, `DB_VERSION`), ràng buộc SQL (`PRIMARY KEY AUTOINCREMENT`, `NOT NULL`, `UNIQUE`, `DEFAULT`), **DAO (`SinhVienDao`)** tách biệt hoàn toàn SQL khỏi `Activity`, thêm dữ liệu an toàn bằng `ContentValues` (xử lý `insert == -1`), đọc dữ liệu bằng `Cursor` bọc trong `try-finally`, cùng 2 bài nâng cao **NC1 (Lưu tên lớp mặc định bằng `SharedPreferences`)** và **NC2 (Thống kê số sinh viên đạt ≥ 5 và điểm cao nhất)**.

## Thông tin sinh viên
- **Họ và tên:** Trần Quốc Đạt
- **MSSV:** 231A010603
- **Học phần:** INT4211 – Lập trình trên các thiết bị di động (Trường Đại học Văn Hiến)
- **Package name:** `vn.edu.vhu.ltdd.a12sqlite`

## Tính năng chính
1. **Cơ sở dữ liệu SQLite (`DbHelper.java`):**
   - Tệp CSDL: `quanlysv.db` (`DB_VERSION = 1`).
   - Bảng `sinh_vien` gồm các cột: `id` (`INTEGER PRIMARY KEY AUTOINCREMENT`), `ma_sv` (`TEXT NOT NULL UNIQUE`), `ho_ten` (`TEXT NOT NULL`), `lop` (`TEXT`), `diem` (`REAL DEFAULT 0`).
   - Chèn sẵn 3 sinh viên mẫu ngay trong `onCreate()`.
2. **Mẫu DAO (`SinhVienDao.java`):**
   - `MainActivity` không chứa bất kỳ câu lệnh SQL (`SELECT`, `INSERT`, ...) nào.
   - `themMoi(SinhVien sv)`: dùng `ContentValues` và `db.insert()`, trả về `-1` nếu vi phạm ràng buộc `UNIQUE` (`ma_sv`).
   - `layTatCa()`: dùng `db.query()`, duyệt `Cursor` bằng `while (c.moveToNext())`, lấy chỉ số cột bằng `getColumnIndexOrThrow()` và đóng `Cursor` trong khối `finally`.
   - `dem()`, `diemTrungBinh()`: dùng `rawQuery()` với hàm tổng hợp `COUNT(*)` và `AVG(diem)`.
3. **Giao diện & Kiểm thử (`MainActivity.java`):**
   - Kiểm tra hợp lệ dữ liệu nhập (MSSV đúng 10 số, không bỏ trống họ tên, điểm số thực trong khoảng `0` đến `10`).
   - Phát hiện trùng MSSV khi `dao.themMoi(...) == -1` và báo lỗi trực tiếp lên `edtMaSv`.
   - Đọc lại dữ liệu từ CSDL qua `napDanhSach()` để màn hình luôn khớp dữ liệu thật trên đĩa.

## Bài nâng cao đã thực hiện

### NC1: Lưu tên lớp mặc định bằng `SharedPreferences`
- Sử dụng `getSharedPreferences("cai_dat", MODE_PRIVATE)` với khóa `"lop_mac_dinh"`.
- Tự động điền tên lớp mặc định vào ô `edtLop` trong `onCreate()` và lưu lại mỗi khi thêm sinh viên thành công.

### NC2: Thêm thống kê số sinh viên đạt (điểm ≥ 5) và điểm cao nhất
- Bổ sung 2 phương thức trong `SinhVienDao`:
  - `demDat()`: `SELECT COUNT(*) FROM sinh_vien WHERE diem >= 5`
  - `diemCaoNhat()`: `SELECT MAX(diem) FROM sinh_vien`
- Hiển thị trực tiếp trên dòng `tvThongKe` của màn hình chính.

## Cấu trúc thư mục chính
```text
app/src/main/
├── java/vn/edu/vhu/ltdd/a12sqlite/
│   ├── MainActivity.java
│   ├── DbHelper.java
│   ├── SinhVienDao.java
│   ├── SinhVien.java
│   └── SinhVienAdapter.java
└── res/
    ├── layout/
    │   ├── activity_main.xml
    │   └── item_sinh_vien.xml
    └── values/
        └── strings.xml
```

## Cách chạy & kiểm thử
1. Mở project `A12_231A010603` bằng **Android Studio**, chờ Gradle sync hoàn tất.
2. Chạy trên máy ảo (API 24+).
3. Mở **View → Tool Windows → App Inspection → Database Inspector** để xem bảng `sinh_vien` và chạy thử câu lệnh SQL.
