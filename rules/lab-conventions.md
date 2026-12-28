# Quy ước thực hành

## Quy tắc chung

- Mỗi notebook chạy độc lập từ đầu đến cuối trong phiên Google Colab mới. Nêu nguồn dữ liệu và cách tải.
- Ghi phiên bản thư viện, seed khi có yếu tố ngẫu nhiên, cách chia dữ liệu và tiêu chí đánh giá. Chọn cách chia phù hợp với thời điểm dự đoán và đơn vị cần đánh giá.
- Trong mỗi fold hoặc lần chia dữ liệu, chỉ fit các bước tiền xử lý, chọn đặc trưng và mô hình trên tập huấn luyện tương ứng. Chỉ áp dụng các bước đã học cho tập giữ lại.
- Kiểm tra đầu ra trước khi chia sẻ. Chỉ lưu kết quả cần thiết, không để lộ đường dẫn cá nhân, thông tin xác thực hoặc dữ liệu thô.

## Chương 1 · SECOM

- Tự tải SECOM từ UCI khi thiếu dữ liệu và đọc trực tiếp từ tệp ZIP.
- Quy ước lỗi là lớp dương. Dùng `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)` với seed 42.
- Ghép dự đoán ngoài mẫu (OOF) theo thứ tự dòng gốc, mỗi dòng đúng một lần. Dùng ngưỡng 0.50 để phân lớp và điểm liên tục cho AP.
- Khi trích dẫn kết quả Chương 1, dùng [số liệu chuẩn](repo-and-metrics.md).
