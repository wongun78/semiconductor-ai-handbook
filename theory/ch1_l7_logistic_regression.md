# Chương 1 · Bài 7: Hồi quy Logistic (Logistic Regression)

## 1. Toán gốc

Dù có chữ *"Regression"* (hồi quy), **Logistic Regression** thực chất là mô hình **phân loại** cơ bản nhất — dùng để trả lời câu hỏi **"Có / Không"** (ví dụ: tấm wafer này **Đạt `0`** hay **Lỗi `1`**). Mô hình hoạt động qua đúng **2 bước**:

### Bước 1: Tính điểm tổng hợp có trọng số ($z$)

Mô hình lấy từng cảm biến đầu vào $x_i$ nhân với một **trọng số ($w_i$)** riêng rồi cộng lại kèm một hằng số bù ($b$, gọi là *bias*):

$$z = w_1 x_1 + w_2 x_2 + \dots + w_n x_n + b$$

- **Trọng số** $w_i$ là mức thay đổi log-odds dự đoán lỗi khi tăng $x_i$ một đơn vị và giữ các biến khác cố định.
  - $w_i > 0$: cảm biến càng tăng → nguy cơ lỗi càng tăng.
  - $w_i < 0$: cảm biến càng tăng → nguy cơ lỗi càng giảm.
  - $w_i \approx 0$: cảm biến gần như không ảnh hưởng tới kết quả.

### Bước 2: Ép điểm $z$ thành xác suất bằng hàm Sigmoid

Điểm $z$ có thể chạy từ $-\infty$ đến $+\infty$, rất khó đọc thành kết luận Đạt/Lỗi. Hàm **Sigmoid** bóp mượt mọi con số $z$ về gọn trong khoảng **`0` đến `1`** (tức xác suất từ `0%` đến `100%`):

$$p = \sigma(z) = \frac{1}{1 + e^{-z}}$$

**Ví dụ số dễ nhớ:**

- Khi $z = 0$: $p = \frac{1}{1 + e^0} = \frac{1}{2} = \mathbf{0.50}$ *(50% khả năng lỗi — lưỡng lự đúng giữa)*.
- Khi $z = +2$: $p = \frac{1}{1 + e^{-2}} \approx \mathbf{0.88}$ *(88% khả năng lỗi — rất đáng ngờ)*.
- Khi $z = -2$: $p = \frac{1}{1 + e^{2}} \approx \mathbf{0.12}$ *(khoảng 12%, cần đối chiếu ngưỡng và kiểm tra hiệu chuẩn)*.

### Ngưỡng quyết định (Threshold) & Xử lý lớp hiếm

Từ xác suất $p$, ta chọn một **ngưỡng cắt (*threshold*)** để ra quyết định cuối cùng:

- **Mặc định** là `0.50`: nếu $p \ge 0.50$ → đoán **Lỗi (`1`)**; nếu $p < 0.50$ → đoán **Đạt (`0`)**.
- **Hạ ngưỡng xuống** (ví dụ `0.30`): mô hình trở nên nhạy hơn → bắt được nhiều lỗi hơn (**Recall không giảm**), nhưng cũng báo nhầm nhiều hơn (**Precision thường giảm nhưng có thể tăng**).
- **Trọng số lớp (`balanced`):** Vì dữ liệu wafer lỗi rất hiếm (~6–7%), mô hình dễ "lười" và thiên vị nhóm Đạt. Cơ chế cân bằng lớp sẽ **phạt nặng hơn nhiều nếu mô hình đoán sai một tấm wafer lỗi**, buộc nó phải thực sự học dấu hiệu của lớp hiếm.

## 2. Ý nghĩa trong nhà máy bán dẫn

- **Kết nối trực tiếp với Z-score (Bài 4):** Vì Logistic Regression nhân trực tiếp $w_i \cdot x_i$, nếu không chuẩn hóa **Z-score** trước, cảm biến nhiệt độ (`~1000`) và áp suất (`~0.01`) sẽ chênh nhau hàng trăm nghìn lần, khiến trọng số $w_i$ trở nên méo mó và mô hình học kém.
- **Mô hình cơ sở (Baseline).** Trước khi thử các mô hình phức tạp hơn (như XGBoost hay Deep Learning), có thể chạy Logistic Regression trước làm **mốc so sánh chuẩn**. Nó nhanh, dễ giải thích — chỉ cần nhìn dấu và độ lớn của $w_i$ là có thể gợi ý sơ bộ cảm biến nào đang đẩy xác suất lỗi tăng lên.
- **Điều chỉnh ngưỡng theo chi phí sản xuất:** Nếu bỏ sót wafer lỗi (`FN`) gây thiệt hại rất lớn, kỹ sư có thể hạ ngưỡng từ `0.50` xuống `0.30` mà **không cần huấn luyện lại mô hình**.
- **Giới hạn.** Ranh giới quyết định tuyến tính trong không gian đặc trưng đầu vào.

> **Từ Bài 7 sang Bài 8 · XOR**  
> Với hai cờ nhị phân, AND tách được bằng đường thẳng. XOR gán lỗi cho (1,0) và (0,1), đạt cho (0,0) và (1,1), nên cần thêm đặc trưng tương tác hoặc dùng cây.
