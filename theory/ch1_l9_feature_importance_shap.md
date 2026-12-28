# Chương 1 · Bài 9: Giải thích mô hình (Feature Importance & SHAP)

## 1. Khái niệm & Toán gốc

### Vì sao "dự đoán đúng" là chưa đủ?

Sau khi huấn luyện **Random Forest** hoặc **XGBoost**, mô hình có thể trả về một con số như: *"Tấm wafer #142 có **82% khả năng bị lỗi**"*.

Nhưng một câu hỏi quan trọng không kém luôn xuất hiện ngay sau đó: ***"Vì sao mô hình lại nghĩ wafer này lỗi? Cảm biến nào là thủ phạm chính?"***

Nhóm phương pháp giúp mở "hộp đen" của mô hình AI gọi chung là **Explainable AI (XAI)**, với hai công cụ phổ biến nhất trên dữ liệu bảng là **Feature Importance** và **SHAP**.

### Feature Importance (Độ quan trọng toàn cục)

Random Forest dùng Gini có thể xếp hạng theo mức giảm độ hỗn tạp có trọng số. XGBoost có gain (mức cải thiện trung bình), weight (số lần chia) và cover (độ bao phủ trung bình của các phép chia).

- **Ưu điểm:** Tính rất nhanh, cho ngay bảng xếp hạng *Top cảm biến quan trọng nhất trên toàn bộ tập dữ liệu*.
- **Hai hạn chế lớn:**
  1. Chỉ cho biết cảm biến đó *quan trọng*, **không cho biết hướng tác động** (nhiệt độ *cao* gây lỗi hay *thấp* gây lỗi?).
  2. Chỉ nhìn ở mức **toàn cục** (trung bình cả nhà máy), không giải thích riêng cho **một tấm wafer cụ thể** vừa gặp sự cố.

### SHAP — Chia công bằng "công/tội" cho từng cảm biến

**SHAP** (*SHapley Additive exPlanations*) xuất phát từ **lý thuyết trò chơi hợp tác**: nếu một nhóm người cùng chơi và kiếm được một số điểm thưởng, làm sao chia điểm công bằng nhất cho từng người dựa trên mức đóng góp của họ trong mọi tổ hợp?

Áp dụng sang mô hình AI: mỗi **cảm biến** là một *"người chơi"*, và **mức chênh lệch giữa dự đoán của wafer này với mức nền trung bình** chính là *"phần điểm cần chia"*.

**Ví dụ số đơn giản:**

Ví dụ giả định đã chọn giải thích trên **thang xác suất**. Mức nền phụ thuộc mô hình và dữ liệu tham chiếu, không mặc định bằng tỷ lệ lỗi. Giả sử mức nền là **`6.6%`**. Riêng tấm wafer **#142** được XGBoost dự đoán **`82.0%`**. SHAP tách con số chênh lệch (`+75,4 điểm phần trăm`) thành đóng góp cộng dồn của từng cảm biến:

$$\underbrace{6.6\%}_{\text{Mức nền}} + \underbrace{42.0\%}_{\text{Áp suất thấp}} + \underbrace{28.4\%}_{\text{Nhiệt độ cao}} + \underbrace{10.0\%}_{\text{Độ rung cao}} - \underbrace{5.0\%}_{\text{Lưu lượng khí ổn}} = \mathbf{82.0\%}$$

- **Giá trị SHAP dương (`+`):** đẩy xác suất wafer **tiến về phía Lỗi**.
- **Giá trị SHAP âm (`-`):** kéo xác suất wafer **về phía Đạt (an toàn)**.
- **Cộng tất cả lại:** cộng cả mức nền sẽ khớp đầu ra trên cùng thang đo trong sai số số học (*tính cộng tính — additivity*).

### Hai góc nhìn của SHAP

| Góc nhìn | Câu hỏi trả lời | Công dụng |
| :--- | :--- | :--- |
| **Cục bộ (*Local*)** | *Vì sao riêng **tấm wafer #142** này bị báo lỗi?* | Điều tra sự cố tức thì cho một wafer cụ thể |
| **Toàn cục (*Global*)** | *Trên cả nghìn wafer, cảm biến nào hay đẩy rủi ro lỗi lên cao nhất và theo chiều nào?* | Xếp hạng Top cảm biến để kiểm tra và bảo trì định kỳ |

## 2. Ý nghĩa trong nhà máy bán dẫn

- **Khoanh vùng kiểm tra.** SECOM có các cột ẩn danh. Giữ tên như Feature_103 nếu chưa có bảng ánh xạ. Nhiệt độ và áp suất ở ví dụ trên là giả định.
- **Tạo niềm tin khi đưa AI vào sản xuất:** Kỹ sư quy trình thường không tin một con số "hộp đen". Khi biểu đồ SHAP cho thấy cảm biến áp suất và nhiệt độ — vốn hợp lý về mặt vật lý quy trình — mới là yếu tố đẩy cảnh báo lên cao, mô hình dễ được chấp nhận hơn rất nhiều.
- **Cảnh báo bắt buộc — Tương quan không phải Nhân quả:** SHAP chỉ giải thích **mô hình đang dựa vào cảm biến nào để đoán**, chứ không tự động chứng minh cảm biến đó là *nguyên nhân vật lý gốc rễ* (đôi khi hai cảm biến chỉ cùng dao động theo một sự cố thứ ba). Vì vậy, đầu ra của SHAP luôn là **gợi ý khoanh vùng** để kỹ sư quy trình xác minh lại.

> **Đọc SHAP đúng thang đo**  
> Với XGBoost nhị phân dùng mục tiêu logistic, TreeExplainer mặc định giải thích điểm raw (log-odds). Các biến tương quan có thể đổi hạng giữa các fold, nên kiểm tra trước khi kết luận.
