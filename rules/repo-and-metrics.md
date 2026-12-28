# Quản lý kho và số liệu chuẩn

Đây là nguồn chuẩn duy nhất cho kết quả SECOM Chương 1. Không tính lại hoặc thay đổi các số liệu này. Khi cập nhật [README](../README.md), sao chép nguyên giá trị và đối chiếu từng hàng.

Không bao giờ commit `secom.zip` hoặc thư mục `secom/` đã giải nén ở bất kỳ cấp nào.

## Chương 1 · Kết quả SECOM đã xác minh

SECOM có 1,567 x 590 (mẫu × đặc trưng), 104 mẫu lỗi (6.64%) và 41,951 ô NaN. Đánh giá bằng dự đoán ngoài mẫu có phân tầng (5-fold Stratified OOF), ngưỡng phân lớp 0.50.

| Mô hình | TP | FN | FP | Precision | Recall | BER | AP |
|---|---:|---:|---:|---:|---:|---:|---:|
| Always Pass | 0 | 104 | 0 | — | 0.00% | 0.5000 | 0.0664 |
| Logistic Regression | 24 | 80 | 202 | 10.62% | 23.08% | 0.4537 | 0.1266 |
| XGBoost 3.5.0 | 20 | 84 | 54 | 27.03% | 19.23% | 0.4223 | 0.1816 |

TP là số mẫu lỗi được phát hiện, FN là số mẫu lỗi bị bỏ sót và FP là số mẫu đạt bị báo lỗi. Always Pass không dự đoán mẫu nào là lỗi nên Precision không xác định. BER là tỷ lệ lỗi cân bằng và AP là độ chính xác trung bình (Average Precision).

### Độ ổn định của TreeSHAP

Có 3/27 đặc trưng ổn định qua 5/5 fold. `Feature_060` đứng hạng 1 trong 5/5 fold.

| Đặc trưng | MeanAbsSHAP |
|---|---:|
| `Feature_060` | 0.3305 |
| `Feature_034` | 0.2169 |
| `Feature_131` | 0.1728 |
