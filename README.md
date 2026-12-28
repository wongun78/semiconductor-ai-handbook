# semiconductor-ai-handbook

Sổ tay về sản xuất thông minh, AI công nghiệp và khoa học dữ liệu trong nhà máy bán dẫn. Chương 1 dùng SECOM để khảo sát khả năng phát hiện mẫu lỗi và số lần báo lỗi nhầm.

## Cấu trúc kho

- [theory/](theory/) gồm 9 bài từ [trung bình cộng và tỷ lệ đạt](theory/ch1_l1_mean_yield.md) đến [tầm quan trọng của đặc trưng và SHAP](theory/ch1_l9_feature_importance_shap.md).
- [labs/](labs/) gồm hai notebook thực hành trên Colab.
  - [01_secom_baseline.ipynb](labs/01_secom_baseline.ipynb) đánh giá Logistic Regression.
  - [02_secom_xgb_shap_stability.ipynb](labs/02_secom_xgb_shap_stability.ipynb) đánh giá XGBoost 3.5.0 và độ ổn định của TreeSHAP.
- [AGENTS.md](AGENTS.md) hướng dẫn tra cứu [quy tắc của kho](rules/) và kiểm tra trước khi bàn giao.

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

Xem [nguồn số liệu chuẩn của Chương 1](rules/repo-and-metrics.md).
