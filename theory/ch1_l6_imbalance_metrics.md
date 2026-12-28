# Chương 1 · Bài 6: Mất cân bằng dữ liệu (Class Imbalance) & Thước đo đánh giá mô hình

## 1. Khái niệm & Toán gốc

### Cái bẫy của Độ chính xác (Accuracy) khi dữ liệu mất cân bằng

Trong bộ dữ liệu nhà máy bán dẫn thật (**UCI SECOM**), có tổng cộng **1.567 mẫu sản xuất**. Nhãn gốc −1 (đạt) và +1 (lỗi) được đổi thành 0 và 1 như sau.

- **Đạt (nhãn `0`):** `1.463` mẫu ($\approx 93.4\%$).
- **Lỗi (nhãn `1`):** `104` mẫu ($\approx 6.6\%$).

Tình trạng một nhóm quá đông còn nhóm cần tìm lại rất hiếm gọi là **mất cân bằng dữ liệu (*Class Imbalance*)**.

Nếu một mô hình AI **"lười biếng"** không học gì cả và **luôn đoán cả 1.567 mẫu sản xuất đều là Đạt (`0`)**:

$$\text{Accuracy} = \frac{1463}{1567} \times 100\% \approx 93.4\%$$

Con số **93,4%** nghe rất ấn tượng, nhưng thực tế mô hình đã **bỏ sót sạch 100% số wafer lỗi**. Vì vậy, trong bài toán mất cân bằng dữ liệu, **không bao giờ chỉ nhìn Accuracy**.

### Ma trận nhầm lẫn (Confusion Matrix)

Để nhìn rõ mô hình đoán đúng hay sai ở *từng nhóm*, ta xếp kết quả vào 4 ô:

| | **Thực tế: Đạt (0)** | **Thực tế: Lỗi (1)** |
| :--- | :---: | :---: |
| **AI đoán: Đạt (0)** | **TN** *(True Negative)* — Đạt, đoán đúng Đạt | **FN** *(False Negative)* — **Bỏ sót wafer lỗi** |
| **AI đoán: Lỗi (1)** | **FP** *(False Positive)* — **Báo động giả** | **TP** *(True Positive)* — Bắt trúng wafer lỗi |

### 3 thước đo cốt lõi cho nhóm Lỗi (`1`)

Từ 4 ô trên, ta tính **Precision**, **Recall** và **F1-score** bằng công thức rất dễ nhớ:

- **Precision (Độ chuẩn xác của cảnh báo):** *Trong những lần AI hô "Lỗi!", có bao nhiêu % là lỗi thật?*
  $$\text{Precision} = \frac{TP}{TP + FP}$$
- **Recall (Độ phủ / Khả năng không bỏ sót):** *Trong tất cả wafer lỗi thật, AI bắt được bao nhiêu %?*
  $$\text{Recall} = \frac{TP}{TP + FN}$$
- **F1-score:** Trung bình điều hòa để cân bằng cả Precision và Recall (chỉ cao khi *cả hai* cùng cao):
  $$F1 = 2 \times \frac{\text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}}$$

**Ví dụ số đơn giản:** Trong 100 tấm wafer có **10 tấm lỗi thật**. AI phát hiện được **6 tấm lỗi** ($TP = 6$), bỏ sót **4 tấm** ($FN = 4$), và báo nhầm **4 tấm đạt thành lỗi** ($FP = 4$):

- $\text{Precision} = \frac{6}{6 + 4} = 60\%$ *(10 lần báo động thì 6 lần đúng).*
- $\text{Recall} = \frac{6}{6 + 4} = 60\%$ *(10 wafer lỗi thật thì bắt được 6).*
- $F1 = 2 \times \frac{0.6 \times 0.6}{0.6 + 0.6} = 0.60$.

### PR-AUC & Balanced Error Rate (BER)

- **PR-AUC:** Đo chất lượng tổng thể của mô hình trên mọi ngưỡng cảnh báo dựa vào đường cong giữa **Precision** và **Recall**. Mô hình càng tốt thì PR-AUC càng gần `1.0`.
- **Balanced Error Rate** của UCI SECOM tính bằng $BER=\tfrac12(FP/(FP+TN)+FN/(FN+TP))$. Hai lớp có trọng số ngang nhau, BER càng thấp càng tốt.

## 2. Ý nghĩa trong nhà máy bán dẫn

- **Đánh đổi giữa FN (Bỏ sót lỗi) và FP (Báo động giả):**
  - **FN quá cao:** wafer lỗi lọt qua công đoạn sau hoặc tới tay khách hàng, gây thiệt hại rất lớn về chi phí và uy tín.
  - **FP quá cao:** kỹ sư liên tục phải dừng dây chuyền để kiểm tra nhầm máy tốt, làm sụt giảm năng suất và tăng chi phí vận hành.
- **Đọc Recall cùng số mẫu lỗi.** Nếu chia phân tầng 80/20, Test có khoảng 21 mẫu lỗi. Với đúng 21 mẫu, phát hiện thêm một lỗi làm Recall tăng 1/21 ≈ 4,76 điểm phần trăm.
