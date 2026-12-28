# Quy ước thực hành

- Mỗi notebook chạy độc lập từ đầu đến cuối trên Google Colab với phiên mới. Tự tải và giải nén SECOM khi thiếu dữ liệu, không phụ thuộc notebook khác.
- Quy ước lỗi là lớp dương. Dùng `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)` với seed 42.
- Chia fold trước khi học từ dữ liệu. Trong từng fold, chỉ fit bước điền giá trị thiếu, chuẩn hóa, chọn đặc trưng và mô hình trên tập huấn luyện của fold đó.
- Áp dụng các bước đã fit cho tập giữ lại. Ghép dự đoán ngoài mẫu (OOF) theo thứ tự dòng gốc, mỗi dòng đúng một lần. Dùng ngưỡng 0.50 để phân lớp và điểm liên tục cho AP.
- Khi trích dẫn kết quả Chương 1, dùng [số liệu chuẩn](repo-and-metrics.md).
