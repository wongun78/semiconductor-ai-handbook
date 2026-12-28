# Chương 1 · Bài 3: Trung vị (Median) & Giá trị ngoại lai (Outlier)

## 1. Toán gốc

### Cái bẫy của Mean khi có Outlier (giá trị ngoại lai)

Giả sử đo nhiệt độ một buồng máy qua 5 lần liên tiếp, trong đó **1 lần cảm biến bị nhiễu đột biến** nhảy vọt lên `999°C`:

`[100, 101, 102, 103, 999]`

Con số `999` đứng tách hẳn khỏi nhóm còn lại — trong thống kê gọi là **Outlier** (*giá trị ngoại lai*).

Nếu ta tính **Mean ($\mu$)**:

$$\mu = \frac{100 + 101 + 102 + 103 + 999}{5} = \frac{1405}{5} = 281\text{ (°C)}$$

Chỉ **một con số nhiễu duy nhất** đã kéo trung bình vọt lên `281°C` — hoàn toàn sai lệch so với mức thực tế của máy (~`101°C`).

### Trung vị (Median) — "số đứng chính giữa"

Để không bị các con số cực đoan kéo lệch, ta dùng **Median** theo 2 bước:

1. **Sắp xếp** toàn bộ các số theo thứ tự tăng dần.
2. **Chọn số đứng chính giữa.**

Áp dụng cho dãy trên:

`100, 101, [102], 103, 999` → **Median = `102°C`**.

Con số `999` nằm ngoài rìa nên **không thể kéo lệch được giá trị ở giữa**.

*(Trường hợp số lượng phần tử là **số chẵn**, ví dụ `100, 102, 104, 999`: không có một số duy nhất ở giữa, ta lấy trung bình của **hai số giữa**: $\frac{102 + 104}{2} = 103$.)*

### So sánh nhanh: Khi nào dùng Mean, khi nào dùng Median?

| Tiêu chí | Mean ($\mu$) | Median |
| :--- | :--- | :--- |
| Cách tính | Cộng tất cả rồi chia số lượng | Sắp xếp rồi lấy số ở giữa |
| Khi dữ liệu sạch, phân bố đều | Phản ánh tốt toàn bộ tập số liệu | Cho kết quả gần bằng Mean |
| Khi có Outlier (nhiễu đột biến) | **Bị kéo lệch mạnh** | **Vẫn giữ vững giá trị thực tế** |

## 2. Ý nghĩa trong nhà máy bán dẫn

- **Cảm biến bị nhiễu & chập tín hiệu:** Trong môi trường sản xuất chip có hàng trăm cảm biến chạy liên tục, hiện tượng vọt xung hoặc ghi sai đột biến (outlier) xảy ra rất thường xuyên. Nhìn **Median** giúp kỹ sư biết mức hoạt động thật của máy mà không bị đánh lừa bởi vài nhịp nhiễu ngắn.
- **Điền dữ liệu bị thiếu an toàn:** Khi cảm biến mất tín hiệu để lại các ô trống (`NaN`), ta cần lấp tạm một con số hợp lý trước khi đưa vào mô hình AI. Ở dữ liệu nhà máy bán dẫn thực tế (như bộ **UCI SECOM**), kỹ sư ưu tiên điền ô trống bằng **Median** thay vì **Mean** để không đưa sai lệch từ các outlier lan vào toàn bộ dữ liệu huấn luyện.
- **Phân biệt nhiễu cảm biến với lỗi thật:** Không phải mọi outlier đều nên xóa mù quáng — có những lần giá trị vọt lên bất thường chính là dấu hiệu **máy đang sắp hỏng hoặc wafer bị lỗi nghiêm trọng**. Vì vậy, ta cần một thước đo công bằng để so sánh mức độ bất thường giữa các cảm biến khác đơn vị — đó là **Z-score** ở Bài 4.
