# Chương 1 · Bài 4: Chuẩn hóa Z-score & So sánh cảm biến khác đơn vị

## 1. Toán gốc

### Vấn đề: Không thể so sánh thô hai con số khác đơn vị

Giả sử hôm nay một máy sản xuất chip báo về **2 thông số**:

- **Nhiệt độ:** bình thường $\mu = 800\text{°C}$, độ lệch chuẩn $\sigma = 10\text{°C}$. Hôm nay đo được **`820°C`** (lệch `+20°C`).
- **Áp suất:** bình thường $\mu = 0.05\text{ Torr}$, độ lệch chuẩn $\sigma = 0.01\text{ Torr}$. Hôm nay đo được **`0.09 Torr`** (lệch `+0.04 Torr`).

Nếu chỉ nhìn con số thô thì `20` lớn hơn `0.04` gấp 500 lần — dễ tưởng nhiệt độ đang có vấn đề nặng hơn. Thực tế không hẳn vậy, vì **đơn vị đo và độ dao động tự nhiên của hai cảm biến hoàn toàn khác nhau**.

### Z-score ($z$) — đưa mọi cảm biến về cùng một thước đo

**Z-score** kết hợp trực tiếp **Mean ($\mu$)** ở Bài 1 và **Độ lệch chuẩn ($\sigma$)** ở Bài 2 để trả lời đúng một câu hỏi: *"Giá trị $x$ hiện tại đang cách mức bình thường $\mu$ bao nhiêu lần độ lệch chuẩn $\sigma$?"*

$$z = \frac{x - \mu}{\sigma}$$

Áp dụng cho 2 cảm biến trên:

- **Nhiệt độ:** $z = \frac{820 - 800}{10} = \frac{20}{10} = +2.0$ *(lệch cao hơn mức bình thường 2 bước $\sigma$)*.
- **Áp suất:** $z = \frac{0.09 - 0.05}{0.01} = \frac{0.04}{0.01} = +4.0$ *(lệch cao hơn mức bình thường tới **4 bước $\sigma$**)*.

**Kết luận:** Dù con số thô rất nhỏ (`0.04`), **áp suất lệch nhiều hơn theo số độ lệch chuẩn. Mức nguy hiểm còn phụ thuộc giới hạn kỹ thuật.**

*(Lưu ý về dấu: $z > 0$ nghĩa là giá trị đang **cao hơn** mức trung bình; $z < 0$ nghĩa là **thấp hơn** mức trung bình. Chẳng hạn nhiệt độ `790°C` sẽ có $z = \frac{790 - 800}{10} = -1.0$.)*

### Quy tắc mốc cảnh báo $|z| > 3$

Trong thống kê thực hành (với dữ liệu phân phối gần chuẩn):

- **$|z| \le 2$:** Nằm trong vùng hoạt động bình thường (~95% dữ liệu).
- **$2 < |z| \le 3$:** Vùng cần theo dõi sát.
- **$|z| > 3$:** (tức $z > 3$ hoặc $z < -3$) Điểm **bất thường rõ rệt**, rất đáng nghi ngờ có sự cố.

## 2. Ý nghĩa trong nhà máy bán dẫn

- **Đưa hàng trăm cảm biến về cùng thang đo:** Bộ dữ liệu thật **UCI SECOM** có tới **590 cột số đo ẩn danh trong tệp secom.data** với thang đo chênh nhau hàng nghìn lần (các đơn vị vật lý ở trên chỉ để minh họa). Nếu đưa thẳng số thô vào các mô hình như **Logistic Regression**, thuật toán sẽ bị thiên lệch vào các cột có con số lớn. Chuẩn hóa **Z-score** đưa toàn bộ cảm biến về cùng một mặt bằng ($\mu = 0, \sigma = 1$) để mô hình đánh giá công bằng.
- **Liên kết trực tiếp với SPC & FDC:** Ngưỡng cảnh báo $|z| > 3$ trong bài này chính là bản chất của giới hạn kiểm soát **$\mu \pm 3\sigma$** trên biểu đồ kiểm soát chất lượng (**SPC**) và hệ thống phát hiện lỗi (**FDC**) trong nhà máy bán dẫn.
