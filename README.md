# PHPLab03 / WDLab03 — HTML & CSS Management Applications

- **Sinh viên thực hiện:** Phạm Quốc Thịnh
- **MSSV:** 24110247
- **Repository:** https://github.com/PhamQuocThinhPQT/PHPLab03
- **Phạm vi kỹ thuật:** Chỉ sử dụng HTML5, CSS thuần (external stylesheet) và tài nguyên SVG cục bộ; không sử dụng JavaScript, framework, backend hoặc cơ sở dữ liệu.

## Cấu trúc thư mục

```text
PHPLab03/
├── index.html                        # Trang cổng mở nhanh 2 ứng dụng
├── styles.css                        # Stylesheet trang cổng
├── README.md                         # Tài liệu mô tả dự án
├── 01-VietFrame-PhotoNest/           # Phần 1 (30%): Cá nhân hóa từ PhotoNest
│   ├── index.html
│   ├── styles.css
│   ├── form-result.html
│   └── assets/                       # 10 ảnh SVG kiến trúc & phong cảnh Việt Nam
└── 02-StudyTrack-Manager/            # Phần 2 (35%): Ứng dụng quản lý mới StudyTrack
    ├── index.html
    ├── styles.css
    ├── form-result.html
    └── assets/                       # 05 ảnh SVG minh họa giao diện & 4 nhóm học phần
```

## Hướng dẫn chạy thử

1. **Chạy trực tiếp ngoại tuyến (`file://`):**
   - Mở `01-VietFrame-PhotoNest/index.html` hoặc `02-StudyTrack-Manager/index.html` bằng Chrome/Edge.
2. **Chạy qua XAMPP (`localhost`):**
   - Khởi động Apache trong XAMPP và truy cập:
     - Trang cổng: `http://localhost/PHPLab03/`
     - Phần 1 (VietFrame): `http://localhost/PHPLab03/01-VietFrame-PhotoNest/`
     - Phần 2 (StudyTrack): `http://localhost/PHPLab03/02-StudyTrack-Manager/`

## Giới hạn kỹ thuật

- Các biểu mẫu sử dụng `action="form-result.html" method="get"` cùng kiểm tra hợp lệ HTML5 (`required`, `minlength`, `maxlength`, `min`, `max`, `type="date"`, `type="number"`).
- Trang `form-result.html` hiển thị thông báo **"Đã ghi nhận thông tin!"** mang tính xác nhận tĩnh; dữ liệu không được lưu vào thư viện hay danh sách vì không dùng JavaScript, backend hay cơ sở dữ liệu.
