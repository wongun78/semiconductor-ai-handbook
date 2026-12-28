# Chương 1 · Bài 1: Trung bình cộng (Mean) & Tỷ lệ đạt (Yield)

## 1. Toán gốc

### Trung bình cộng (Mean, ký hiệu $\mu$)

**Mean** là mức đại diện chung của một tập số liệu — tính bằng cách lấy tổng tất cả các giá trị chia cho số lượng phần tử:

$$\mu = \frac{x_1 + x_2 + \dots + x_n}{n}$$

**Ví dụ:** Đo nhiệt độ một buồng máy qua 4 lần liên tiếp được `100, 102, 104, 106` (°C):

$$\mu = \frac{100 + 102 + 104 + 106}{4} = \frac{412}{4} = 103\text{ (°C)}$$

### Tỷ lệ lỗi (Fail Rate) & Tỷ lệ đạt (Yield)

**Tỷ lệ phần trăm** cho biết một nhóm nhỏ chiếm bao nhiêu phần trên tổng thể:

$$\text{Fail Rate} = \frac{\text{Số lượng lỗi}}{\text{Tổng số lượng}} \times 100\%$$

$$\text{Yield} = 100\% - \text{Fail Rate}$$

**Ví dụ:** Trong **10 tấm wafer**, kiểm tra thấy **2 tấm lỗi**:

- $\text{Fail Rate} = \frac{2}{10} \times 100\% = 20\%$
- $\text{Yield} = 100\% - 20\% = 80\%$

## 2. Ý nghĩa trong nhà máy bán dẫn

- **Mean ($\mu$)** giúp kỹ sư nắm nhanh **mức hoạt động bình thường** của một cảm biến trong cả ca sản xuất. Tuy nhiên, Mean có một điểm yếu lớn: nếu dữ liệu bị **dao động mạnh** hoặc có **một con số nhiễu đột biến**, Mean vẫn có thể đánh lừa ta — đây là lý do cần học thêm **Phương sai & Độ lệch chuẩn** ở Bài 2 và **Trung vị** ở Bài 3.
- **Yield** giúp theo dõi tỷ lệ sản phẩm đạt. Bài 6 giải thích vì sao cần đo riêng khả năng phát hiện lớp lỗi hiếm.

> **Yield của nhà máy và tỷ lệ trong mẫu**  
> UCI SECOM có 104 mẫu lỗi trong 1.567 mẫu (6,64%). Muốn suy ra Yield của nhà máy, cần biết cách lấy mẫu và phạm vi kiểm tra.
