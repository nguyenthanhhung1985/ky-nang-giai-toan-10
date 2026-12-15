# 📘 Chương V: Các số đặc trưng của mẫu số liệu không ghép nhóm (Toán 10)

> **Cách tự ôn:** Nhớ quy tắc làm tròn theo **độ chính xác $d$** (quy tròn ở hàng lớn hơn 1 bậc so với hàng của $d$), luôn **sắp xếp dãy số tăng dần** trước khi tìm $Q_1, M_e, Q_3$, và nhớ công thức phương sai **chia cho $n$**.

---

## 🔹 Kỹ năng 01: Số gần đúng, Trung vị & Tứ phân vị (Bài 12 & 13)

### 1. Quy tắc chuẩn
- **Quy tròn số gần đúng với độ chính xác $d$:** Xác định hàng của chữ số khác $0$ đầu tiên bên trái của $d$, rồi **quy tròn đến hàng liền trước đó** (hàng lớn hơn 1 bậc).
  + *Ví dụ:* $d = 0{,}05$ (hàng phần trăm) $\Rightarrow$ quy tròn đến **hàng phần mười**; $d = 200$ (hàng trăm) $\Rightarrow$ quy tròn đến **hàng nghìn**.
- **Tìm Trung vị ($M_e = Q_2$) và Tứ phân vị ($Q_1, Q_3$) cho mẫu $n$ số:**
  1. **Sắp xếp** các số liệu theo thứ tự không giảm.
  2. Nếu $n$ **lẻ**: $Q_2$ là số đứng chính giữa; $Q_1$ là trung vị của nửa bên trái (không tính $Q_2$); $Q_3$ là trung vị của nửa bên phải (không tính $Q_2$).
  3. Nếu $n$ **chẵn**: $Q_2$ là trung bình cộng hai số chính giữa; $Q_1, Q_3$ là trung vị của nửa đầu và nửa cuối.

### 2. Ba "cái bẫy" hay mất điểm
1. **Quy tròn đúng bằng hàng của $d$:** Thấy $d = 0{,}05$ ở hàng phần trăm lại quy tròn đến hàng phần trăm (đúng phải là hàng phần mười!).
2. **Quên sắp xếp dãy số tăng dần** trước khi tìm $Q_1, Q_2, Q_3$.
3. **Khi $n$ lẻ lại gộp cả $Q_2$ vào nửa trái/phải** để tính $Q_1, Q_3$.

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1 (Bẫy quy tròn số gần đúng):** Viết số quy tròn của số gần đúng $a = 176{,}482$ biết $\bar{a} = 176{,}482 \pm 0{,}05$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

- Độ chính xác $d = 0{,}05$ có chữ số khác $0$ đầu tiên ở hàng **phần trăm**.
- Hàng quy tròn là hàng liền trước (lớn hơn 1 bậc): **hàng phần mười**.
- Chữ số sau hàng phần mười là $8 \ge 5$ nên làm tròn lên: $176{,}482 \rightarrow 176{,}5$.
- **Đáp số:** `176,5` *(Bẫy: làm tròn đến hàng phần trăm sẽ ra sai `176,48`).*

</details>

**Bài 1.2 (Tứ phân vị khi $n$ lẻ):** Cho mẫu số liệu điểm kiểm tra của $9$ học sinh: $7;\; 5;\; 8;\; 9;\; 6;\; 8;\; 10;\; 4;\; 7$. Tính hiệu $Q_3 - Q_1$ (khoảng tứ phân vị $\Delta_Q$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- Sắp xếp tăng dần ($n = 9$): $4;\; 5;\; 6;\; 7;\; \mathbf{7};\; 8;\; 8;\; 9;\; 10$.
- $Q_2 = 7$. Bỏ $Q_2$ ra:
  + Nửa bên trái ($4;\; 5;\; 6;\; 7$): $Q_1 = \frac{5 + 6}{2} = 5{,}5$.
  + Nửa bên phải ($8;\; 8;\; 9;\; 10$): $Q_3 = \frac{8 + 9}{2} = 8{,}5$.
- $\Delta_Q = Q_3 - Q_1 = 8{,}5 - 5{,}5 = 3$.
- **Đáp số:** `3`

</details>

---

## 🔹 Kỹ năng 02: Độ phân tán & Giá trị bất thường (Bài 14)

### 1. Công thức chuẩn Toán 10 (Kết nối tri thức)
- **Khoảng biến thiên:** $R = x_{\max} - x_{\min}$; $\quad$ **Khoảng tứ phân vị:** $\Delta_Q = Q_3 - Q_1$.
- **Phương sai ($s^2$) và Độ lệch chuẩn ($s$):**
  $$s^2 = \frac{1}{n}\sum_{i=1}^{n}(x_i - \bar{x})^2; \qquad s = \sqrt{s^2}$$
- **Phát hiện Giá trị bất thường (Outlier):** Giá trị $x$ là bất thường nếu $x < Q_1 - 1{,}5\Delta_Q$ hoặc $x > Q_3 + 1{,}5\Delta_Q$.

### 2. Ba "cái bẫy" hay mất điểm
1. **Đọc nhầm ký hiệu $s_x$ (chia $n-1$) trên máy tính Casio:** Phải đọc $\sigma_x^2$ và $\sigma_x$ (chia cho $n$).
2. **Quên $1{,}5$ hoặc lấy $1{,}5 \cdot Q_3$** ở công thức giá trị bất thường (đúng phải là nhân $1{,}5\Delta_Q$).
3. **Nhầm độ lệch chuẩn $s$ với phương sai $s^2$** (quên lấy căn bậc hai).

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1 (Độ lệch chuẩn):** Cho mẫu số liệu: $2;\; 4;\; 6;\; 8;\; 10$. Tính độ lệch chuẩn $s$ (làm tròn đến hàng phần trăm).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- Số trung bình $\bar{x} = \frac{2+4+6+8+10}{5} = 6$.
- $s^2 = \frac{(2-6)^2 + (4-6)^2 + (6-6)^2 + (8-6)^2 + (10-6)^2}{5} = \frac{16 + 4 + 0 + 4 + 16}{5} = 8$.
- $s = \sqrt{8} \approx 2{,}828...$
- Làm tròn đến hàng phần trăm: **Đáp số:** `2,83` *(Bẫy: chia $n-1=4$ sẽ ra sai `3,16`).*

</details>

**Bài 2.2 (Ngưỡng giá trị bất thường):** Một mẫu số liệu có $Q_1 = 20$ và $Q_3 = 32$. Để một giá trị $x$ bị coi là giá trị bất thường (vượt ngưỡng trên) thì $x$ phải lớn hơn bao nhiêu?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- Khoảng tứ phân vị: $\Delta_Q = Q_3 - Q_1 = 32 - 20 = 12$.
- Ngưỡng trên là $Q_3 + 1{,}5\Delta_Q = 32 + 1{,}5 \cdot 12 = 32 + 18 = 50$.
- **Đáp số:** `50`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Chương V
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Chương V (Thống kê không ghép nhóm).
QUY TẮC: Không giải ra đáp số hộ tôi. Khi tôi gửi bài nháp, kiểm tra xem tôi có làm tròn lùi 1 hàng so với d không, có sắp xếp dãy số trước khi tìm Q1/Q3 không, và có đọc đúng sigma (chia n) trên máy tính không. Chỉ ra lỗi đầu tiên và gợi ý 1 bước.
```
