# StudyTrack — Quản lý Công việc & Deadline Học tập (PHPLab03 / WDLab03)

- **Sinh viên thực hiện:** Phạm Quốc Thịnh
- **MSSV:** 24110247
- **Repository:** https://github.com/PhamQuocThinhPQT/PHPLab03
- **Phạm vi kỹ thuật:** Chỉ sử dụng HTML5, CSS thuần (external stylesheet) và tài nguyên SVG cục bộ; không sử dụng JavaScript, framework, backend hoặc cơ sở dữ liệu.

## Cấu trúc thư mục

```text
PHPLab03/
├── index.html               # Giao diện chính StudyTrack (10 bản ghi, lọc :checked, bảng lịch nộp, modal :target, form)
├── styles.css               # Stylesheet CSS thuần (biến :root, Grid, Flexbox, sticky, responsive)
├── form-result.html         # Trang xác nhận tĩnh sau khi submit biểu mẫu (method="get")
├── README.md                # Tài liệu mô tả và hướng dẫn chạy
└── assets/                  # 05 ảnh SVG cục bộ tự tạo
    ├── hero-board.svg
    ├── cat-lab.svg
    ├── cat-project.svg
    ├── cat-exam.svg
    └── cat-research.svg
```

## Hướng dẫn chạy thử

1. **Chạy trực tiếp ngoại tuyến (`file://`):**
   - Mở trực tiếp `C:\xampp\htdocs\PHPLab03\index.html` bằng Chrome hoặc Edge.
2. **Chạy qua XAMPP (`localhost`):**
   - Khởi động Apache trong XAMPP và truy cập `http://localhost/PHPLab03/`.

## Giới hạn kỹ thuật

- Biểu mẫu sử dụng `action="form-result.html" method="get"` kèm HTML5 validation (`required`, `minlength`, `maxlength`, `min`, `max`, `type="date"`, `type="number"`).
- Trang `form-result.html` hiển thị thông báo **"Đã ghi nhận thông tin!"** mang tính xác nhận tĩnh; dữ liệu không được lưu vào danh sách hay cơ sở dữ liệu (số lượng bản ghi luôn giữ nguyên 10).
