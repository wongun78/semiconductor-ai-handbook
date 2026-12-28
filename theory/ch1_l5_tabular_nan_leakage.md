# Chương 1 · Bài 5: Dữ liệu dạng bảng, Ô trống (NaN) & Chống rò rỉ dữ liệu (Data Leakage)

## 1. Khái niệm & Toán gốc

### Cấu trúc bảng dữ liệu trong Machine Learning ($X$ và $y$)

Trong thực tế, dữ liệu của hàng nghìn tấm wafer và hàng trăm cảm biến được gom thành một **bảng** hai chiều:

| Nhiệt độ ($X_1$) | Áp suất ($X_2$) | Kết quả ($y$) |
| :---: | :---: | :---: |
| 100 | 0.05 | 0 (Đạt) |
| `NaN` | 0.06 | 0 (Đạt) |
| 104 | 0.05 | 0 (Đạt) |
| 120 | 0.09 | 1 (Lỗi) |

- **Mỗi hàng** là **1 mẫu quan sát** (ví dụ: 1 tấm wafer).
- **Nhóm cột $X$** (*Features — đặc trưng đầu vào*): toàn bộ các số đo cảm biến.
- **Cột $y$** (*Label / Target — nhãn kết quả*): điều ta muốn mô hình AI học cách dự đoán (`0` = Đạt, `1` = Lỗi).

### Ô trống (`NaN`) & Quy tắc xử lý bằng Tỷ lệ thiếu

Ô **`NaN`** (*Not a Number*) biểu thị **dữ liệu bị trống hoặc cảm biến mất tín hiệu**. Trước khi đưa bảng vào mô hình AI, ta tính **tỷ lệ thiếu** của từng cột:

$$\text{Tỷ lệ thiếu} = \frac{\text{Số ô NaN trong cột}}{\text{Tổng số hàng}} \times 100\%$$

Với cột `Nhiệt độ` ở bảng trên: có `1` ô trống trên `4` hàng → tỷ lệ thiếu $= \frac{1}{4} \times 100\% = 25\%$.

Quy tắc xử lý phổ biến:

- **Cột thiếu nhiều** (thử mốc 50%) có thể được giữ hoặc bỏ tùy kết quả trên Validation. Có thể thêm cờ 0/1 để ghi nhận ô thiếu.
- **Cột đứng yên ($\sigma = 0$, chỉ có 1 giá trị duy nhất):** bỏ luôn vì không giúp phân biệt wafer đạt hay lỗi.
- **Cột còn giữ** có thể điền NaN bằng Median. Ví dụ, Median của [100, 104, 120] là 104.

### Nguyên tắc vàng: Chống rò rỉ dữ liệu (Data Leakage)

Khi huấn luyện mô hình AI, có thể chia dữ liệu thành hai phần chính:

- **Tập Train (ví dụ 80%):** dùng để *dạy* mô hình học quy luật.
- **Tập Test (ví dụ 20%):** cất riêng như *đề thi thật* để kiểm tra xem mô hình có làm tốt trên dữ liệu chưa từng thấy hay không.

**Data Leakage (rò rỉ dữ liệu)** xảy ra khi thông tin của tập **Test** vô tình "lọt" vào bước chuẩn bị dữ liệu cho tập **Train** — chẳng hạn:

- Tính **Median** để điền ô trống trên *cả bảng* trước khi chia Train/Test.
- Tính **Mean ($\mu$) và Std ($\sigma$)** để chuẩn hóa Z-score trên *cả bảng* trước khi chia Train/Test.

**Quy trình đúng bắt buộc:** **Chia Train / Test TRƯỚC** → chỉ tính *Median, Mean ($\mu$), Std ($\sigma$)* trên tập **Train** → rồi áp lại đúng những con số đó sang tập **Test**. Khi dùng cross-validation, học lại cả bước lọc cột và tiền xử lý trong từng fold Train. Chọn ngưỡng trên Validation để tránh rò rỉ từ Test.

## 2. Ý nghĩa trong nhà máy bán dẫn

- **Dữ liệu fab luôn bẩn và khuyết:** Một nhà máy thực tế chạy hàng trăm cảm biến liên tục mỗi ngày; mất kết nối, bảo trì hoặc đổi cấu hình máy khiến hàng loạt ô `NaN` xuất hiện (trong bộ dữ liệu **UCI SECOM**, có rất nhiều cảm biến thiếu trên 50% dữ liệu). Làm sạch theo đúng tỷ lệ thiếu và Median giúp mô hình không bị sụp đổ hoặc học sai.
- **Data Leakage tạo ra ảo giác hiệu năng giả:** Nếu để rò rỉ thông tin từ tương lai (hoặc từ tập Test), mô hình có thể đạt điểm rất đẹp trên giấy tờ nhưng **dự đoán sai liên tục ngay khi đưa vào dây chuyền thật**. Trong môi trường bán dẫn, một cảnh báo sai hoặc bỏ sót lỗi có thể gây thiệt hại lớn trên cả một lô wafer.
- **Chia theo dòng thời gian:** Với dữ liệu sản xuất nối tiếp nhau theo ngày/ca, cách chia **dữ liệu cũ làm Train — dữ liệu mới làm Test** sát thực tế hơn nhiều so với việc bốc ngẫu nhiên, vì ngoài nhà máy ta luôn dùng quá khứ để dự đoán tương lai.

> **Thời điểm dự đoán**  
> Chỉ dùng thông tin đã có lúc cần cảnh báo. Nếu cảm biến mất tín hiệu vì máy đã dừng sau khi phát hiện lỗi, dùng cờ thiếu dữ liệu sẽ làm lộ kết quả.
