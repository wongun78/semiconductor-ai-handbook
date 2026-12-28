# Chương 1 · Bài 8: Cây quyết định (Decision Tree), Random Forest & XGBoost

## 1. Toán gốc

Khác với **Logistic Regression** (vẽ một đường thẳng để tách dữ liệu), nhóm mô hình cây quyết định hoạt động bằng cách **đặt liên tiếp các câu hỏi "Nếu... thì..."** để chia dữ liệu thành những nhóm ngày càng thuần nhất.

### Bước 1: Một cây đơn lẻ (*Decision Tree*) chọn câu hỏi thế nào?

Mỗi nút của cây chọn **một cảm biến và một ngưỡng cắt** (ví dụ: *Nhiệt độ > 810°C?*) sao cho hai nhóm con sau khi chia **sạch (ít lẫn Đạt/Lỗi) nhất có thể**.

Để đo độ **"lẫn lộn"** của một nhóm, người ta hay dùng chỉ số **Gini Impurity**:

$$\text{Gini} = 1 - \sum_{k} p_k^2$$

Trong đó $p_k$ là tỷ lệ mỗi nhãn (Đạt / Lỗi) trong nhóm đó.

**Ví dụ số đơn giản:**

- Nhóm **thuần 100%** (toàn wafer Lỗi: $p_{\text{Lỗi}} = 1.0, p_{\text{Đạt}} = 0$):
  $$\text{Gini} = 1 - (1^2 + 0^2) = \mathbf{0}$$
- Nhóm **lẫn lộn tối đa 50/50** ($p_{\text{Lỗi}} = 0.5, p_{\text{Đạt}} = 0.5$):
  $$\text{Gini} = 1 - (0.5^2 + 0.5^2) = 1 - 0.5 = \mathbf{0.5}$$

Cây sẽ lần lượt thử các câu hỏi và **chọn cách chia làm chỉ số Gini giảm mạnh nhất**.

**Điểm yếu của 1 cây đơn:** Nếu để cây mọc quá sâu, nó sẽ "học vẹt" từng wafer cá biệt trong tập Train (*Overfitting*) — điểm trên Train rất cao nhưng sang Test lại đoán kém.

### Bước 2: Random Forest — "Hội đồng bỏ phiếu song song"

Thay vì tin vào một cây duy nhất, **Random Forest** trồng cùng lúc **hàng trăm cây khác nhau** (*Bagging*), mỗi cây chỉ nhìn một phần dữ liệu và một phần cảm biến được bốc ngẫu nhiên.

- Khi có một tấm wafer mới, cả rừng cùng bỏ phiếu (hoặc lấy trung bình xác suất).
- Nhờ **số đông triệt tiêu sai lệch cá biệt**, Random Forest ổn định và khó bị học vẹt hơn hẳn một cây đơn lẻ.

### Bước 3: XGBoost — "Đội nhóm sửa lỗi nối tiếp"

**XGBoost** (*Gradient Boosting*) cũng dùng nhiều cây, nhưng không trồng song song mà **xây nối tiếp từng cây nhỏ**:

1. Cây số 1 đoán thử và tạo ra các sai số (ví dụ: bỏ sót một số wafer lỗi khó).
2. Cây số 2 **tập trung học chính những chỗ cây số 1 đoán sai** để sửa lỗi.
3. Cây số 3 lại sửa tiếp phần sai còn sót lại của (Cây 1 + Cây 2), lặp lại cho đến hết.

Dự đoán cuối cùng là **tổng có trọng số của tất cả các cây**, đi kèm cơ chế phạt độ phức tạp (*Regularization*) để kiểm soát hiện tượng học vẹt.

### So sánh nhanh 4 mô hình Chương 1

| Mô hình | Cách học cốt lõi | Mạnh nhất ở điểm gì? | Cần chuẩn hóa Z-score? |
| :--- | :--- | :--- | :---: |
| **Logistic Regression** | Đường thẳng cộng trọng số | Nhanh, dễ giải thích, làm chuẩn *baseline* | **Có** |
| **Decision Tree** | Một cây hỏi đáp "Nếu… thì…" | Trực quan giống quy tắc kỹ sư | Không |
| **Random Forest** | Nhiều cây **song song** bỏ phiếu | Ổn định, ít phải tinh chỉnh tham số | Không |
| **XGBoost** | Nhiều cây nhỏ **nối tiếp** sửa sai | Học tương tác trên dữ liệu bảng | Không |

## 2. Ý nghĩa trong nhà máy bán dẫn

- **Tương tác giữa các biến.** Với ví dụ XOR ở Bài 7, cây có thể hỏi lần lượt từng cờ nhị phân và tách đúng bốn trường hợp.
- **Ít nhạy với thang đo và outlier:** Vì cây chỉ hỏi *"lớn hơn hay nhỏ hơn ngưỡng?"*, các cảm biến khác đơn vị hoặc vài giá trị ngoại lai lớn không làm méo mô hình như ở Logistic Regression.
- **So sánh trên cùng các fold.** SECOM chỉ có 104 mẫu lỗi. Logistic Regression có regularization vẫn có thể vượt XGBoost trên dữ liệu mới.
- **Vì sao vẫn cần Bài 9?** Khi nhìn vào hàng trăm cây nhỏ đan xen rất khó trả lời ngay cho kỹ sư nhà máy biết *"cảm biến nào thực sự đẩy tấm wafer này sang lỗi?"* — đó là lý do ta cần **Feature Importance & SHAP** ở Bài 9.
