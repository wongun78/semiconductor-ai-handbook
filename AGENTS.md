# Hướng dẫn làm việc

Bắt đầu bằng `git status`, xác nhận nhánh `main` và đọc quy tắc liên quan trước khi sửa.

- [Phạm vi và văn phong](rules/scope-and-voice.md) áp dụng cho mọi nội dung.
- [Định dạng lý thuyết](rules/theory-format.md) áp dụng cho `theory/*.md`.
- [Quy ước thực hành](rules/lab-conventions.md) áp dụng cho `labs/*.ipynb`.
- [Quản lý kho và số liệu chuẩn](rules/repo-and-metrics.md) áp dụng khi cập nhật README hoặc trích dẫn kết quả SECOM.

Mặc định bảo vệ `theory/` và `labs/`. Chỉ chỉnh sửa trong phạm vi người dùng đã phê duyệt rõ ràng. Giữ nguyên kết quả đã xác minh, kể cả đầu ra lưu trong notebook. Giữ nguyên thay đổi của người dùng.

## Definition of Done

- Kiểm tra tệp, liên kết và quy tắc tương ứng với phạm vi thay đổi.
- Đối chiếu kết quả SECOM với bảng chuẩn, không tính lại.
- Chạy kiểm tra phù hợp, `git diff --check`, `git status` và `git diff --stat`. Kiểm tra cả tệp mới và xác nhận không có dữ liệu SECOM trong danh sách chờ commit.
- Báo cáo tệp thay đổi, kết quả kiểm tra và vấn đề còn lại. Chờ người dùng duyệt trước khi commit hoặc push.
