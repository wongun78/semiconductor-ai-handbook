# Chương 1 · Bài 2: Phương sai (Variance) & Độ lệch chuẩn (Std)

## 1. Toán gốc

### Vì sao chỉ có Mean ($\mu$) là chưa đủ?

Xem 2 lò nung cùng có nhiệt độ trung bình **$\mu = 100\text{°C}$**:

- **Lò A:** `99, 100, 101` (°C) → chạy rất đều và ổn định.
- **Lò B:** `80, 100, 120` (°C) → lúc quá lạnh, lúc quá nóng.

Nếu chỉ nhìn **Mean**, hai lò trông giống hệt nhau. Để đo xem dữ liệu **"lắc" mạnh hay nhẹ** quanh mức trung bình, người ta dùng **Phương sai** và **Độ lệch chuẩn**.

### Phương sai ($\sigma^2$) — đo độ phân tán bằng bình phương

Tính theo 3 bước cho **Lò B** (`80, 100, 120`, với $\mu = 100$):

1. Lấy từng số trừ đi trung bình: `-20, 0, +20`.
2. **Bình phương** từng độ lệch để dấu âm và dấu dương không triệt tiêu nhau: `400, 0, 400`.
3. Lấy trung bình các bình phương đó:

$$\sigma^2 = \frac{1}{n}\sum_{i=1}^{n}(x_i - \mu)^2 = \frac{400 + 0 + 400}{3} \approx 266.7$$

### Độ lệch chuẩn ($\sigma$) — đưa về đúng đơn vị gốc

Vì phương sai đang ở đơn vị **"°C bình phương"** (rất khó hình dung), ta lấy **căn bậc hai** để quay về đúng đơn vị **°C**:

$$\sigma = \sqrt{\sigma^2} = \sqrt{266.7} \approx 16.3\text{ (°C)}$$

Tính tương tự cho **Lò A** (`99, 100, 101`):

- $\sigma^2 = \frac{(-1)^2 + 0^2 + 1^2}{3} = \frac{2}{3} \approx 0.67$
- $\sigma = \sqrt{0.67} \approx 0.8\text{ (°C)}$

**Quy tắc nhớ nhanh:**

- **$\sigma$ càng nhỏ** → dữ liệu càng tập trung quanh trung bình.
- **$\sigma$ càng lớn** → dữ liệu càng phân tán. Với phương sai mẫu, chia tổng bình phương độ lệch quanh trung bình mẫu cho $n-1$ (mặc định của pandas Series.std), còn numpy.std mặc định chia cho $n$.

## 2. Ý nghĩa trong nhà máy bán dẫn

- **Chất lượng lớp màng & kích thước chip:** Trong sản xuất bán dẫn, một buồng máy có cùng nhiệt độ trung bình `100°C` nhưng **$\sigma$ lớn** có thể tạo ra wafer có độ dày lớp màng chỗ dày chỗ mỏng, ảnh hưởng đến **Yield**.
- **Biểu đồ kiểm soát (SPC):** Kỹ sư không chỉ canh xem máy có lệch khỏi $\mu$ không, mà còn dùng **$\sigma$** để đặt ngưỡng cảnh báo trên/dưới (ví dụ đường biên $\mu \pm 3\sigma$).
- **Bước đệm cho Z-score (Bài 4):** Nếu một cảm biến luôn đứng yên ($\sigma = 0$), cảm biến đó gần như không mang thông tin gì để phân biệt wafer đạt hay lỗi — khi làm sạch dữ liệu thực tế, ta sẽ loại bỏ những cột này đầu tiên.

> **Độ phân tán và mục tiêu**  
> Máy có thể ít dao động nhưng lệch xa mục tiêu. Muốn đánh giá độ ổn định, hãy xem cả diễn biến theo thời gian (Chương 2).
