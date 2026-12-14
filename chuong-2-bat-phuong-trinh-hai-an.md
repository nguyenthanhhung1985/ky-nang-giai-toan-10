# 📗 Chương II: Bất phương trình & Hệ BPT bậc nhất hai ẩn (Toán 10)

> **Cách tự ôn:** Luôn thử tọa độ điểm $O(0; 0)$ để xác định đúng nửa mặt phẳng nghiệm, tìm đủ **tất cả các đỉnh** của miền đa giác và cẩn thận dấu `<` hay `<=`. Tự nháp trước khi bấm mở **Gợi ý & Đáp số**.

---

## 🔹 Kỹ năng 01: Bất phương trình bậc nhất hai ẩn & Miền nghiệm (Bài 3)

### 1. Quy trình biểu diễn miền nghiệm (3 bước chuẩn)
Cho bất phương trình $ax + by \le c$ (hoặc $<, \ge, >$ với $a, b$ không đồng thời bằng $0$):
- **Bước 1 (Vẽ đường bờ):** Vẽ đường thẳng $d: ax + by = c$.
  + Dùng **nét liền** nếu dấu là $\le$ hoặc $\ge$ (lấy cả bờ $d$).
  + Dùng **nét đứt** nếu dấu là $<$ hoặc $>$ (không lấy bờ $d$).
- **Bước 2 (Chọn điểm thử):** Chọn 1 điểm $M_0(x_0; y_0)$ **không nằm trên $d$** (nếu $c \ne 0$ thì ưu tiên chọn ngay gốc tọa độ $O(0; 0)$ cho dễ tính).
- **Bước 3 (Kết luận nửa mặt phẳng):** Thay $(x_0; y_0)$ vào bất phương trình:
  + Nếu được mệnh đề **đúng** $\rightarrow$ miền nghiệm là nửa mặt phẳng **chứa $M_0$** (gạch bỏ phần còn lại).
  + Nếu được mệnh đề **sai** $\rightarrow$ gạch bỏ nửa mặt phẳng chứa $M_0$ (giữ lại phần kia).

### 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm dạng bất phương trình bậc nhất hai ẩn:** Biểu thức có chứa $x^2$, $y^2$, tích $xy$, hoặc $\frac{1}{x}$ đều **không** phải bất phương trình bậc nhất hai ẩn.
2. **Thử nhầm chính điểm nằm trên đường bờ $d$:** Khi $c = 0$ (ví dụ $2x - y > 0$), đường thẳng đi qua $O(0; 0)$ nên **không được** chọn $O(0; 0)$ làm điểm thử $\rightarrow$ phải chọn điểm khác như $(1; 0)$ hoặc $(0; 1)$.
3. **Nhầm giữa "nguyên" ($\mathbb{Z}$) và "nguyên dương" ($\mathbb{Z}^+$):** Đếm cặp nghiệm nguyên dương $(x; y)$ thì $x \ge 1$ và $y \ge 1$ (không lấy $x = 0$ hay $y = 0$!), và chú ý dấu `<` không lấy điểm nằm trên bờ.

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1 (Điểm thuộc miền nghiệm):** Có bao nhiêu giá trị nguyên của tham số $m$ thuộc đoạn $[-5; 5]$ sao cho điểm $M(m; 2)$ thuộc miền nghiệm của bất phương trình $2x - 3y + 2 \ge 0$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

- Điểm $M(m; 2)$ thuộc miền nghiệm khi thay $x = m, y = 2$ vào bất phương trình được mệnh đề đúng:
  $$2m - 3\cdot 2 + 2 \ge 0 \Leftrightarrow 2m - 4 \ge 0 \Leftrightarrow m \ge 2$$
- Kết hợp $m \in \mathbb{Z} \cap [-5; 5]$ ta được $m \in \{2; 3; 4; 5\}$.
- **Đáp số:** `4` *(Bẫy: quên dấu `=` ở $\ge 0$ sẽ bỏ mất $m = 2$, đếm nhầm ra `3`).*

</details>

**Bài 1.2 (Đếm cặp nghiệm nguyên dương):** Tìm số nghiệm nguyên dương $(x; y)$ của bất phương trình $3x + 2y < 12$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- Vì $x, y$ nguyên dương nên $x \ge 1, y \ge 1$ và $x, y \in \mathbb{Z}$. Từ $3x < 12 - 2y \le 10 \Rightarrow x \in \{1; 2; 3\}$.
- Thử lần lượt từng giá trị của $x$:
  + Với $x = 1$: $2y < 9 \Rightarrow y \in \{1; 2; 3; 4\}$ ($4$ cặp).
  + Với $x = 2$: $2y < 6 \Rightarrow y \in \{1; 2\}$ ($2$ cặp — chú ý $y = 3$ cho $3\cdot 2 + 2\cdot 3 = 12$, không thỏa `< 12`).
  + Với $x = 3$: $2y < 3 \Rightarrow y = 1$ ($1$ cặp).
- Tổng số cặp nghiệm là $4 + 2 + 1 = 7$.
- **Đáp số:** `7`

</details>

---

## 🔹 Kỹ năng 02: Hệ BPT bậc nhất hai ẩn & Bài toán Tối ưu (Bài 4)

### 1. Quy trình giải bài toán Tối ưu hóa (5 bước chuẩn)
Để tìm GTLN/GTNN của biểu thức $F(x; y) = Ax + By$ trên miền nghiệm hệ bất phương trình:
- **Bước 1 (Đặt ẩn & Điều kiện):** Gọi $x, y$ kèm điều kiện thực tế (thường $x \ge 0, y \ge 0$).
- **Bước 2 (Lập hệ bất phương trình ràng buộc):** Chuyển các dữ kiện "tối đa / không quá" ($\le$) và "tối thiểu / ít nhất" ($\ge$) thành hệ BPT.
- **Bước 3 (Vẽ các đường bờ & Xác định miền đa giác lồi):** Gạch bỏ phần không thỏa mãn của từng bất phương trình, giữ lại phần **trắng hoàn toàn** (giao của mọi miền).
- **Bước 4 (Tìm tọa độ các đỉnh đa giác):** Giải hệ phương trình giao điểm của từng cặp đường bờ bao quanh miền trắng.
- **Bước 5 (Thay vào $F(x; y)$ và Kết luận):** Tính $F(x; y)$ tại **tất cả các đỉnh** vừa tìm được $\rightarrow$ chọn giá trị lớn nhất hoặc nhỏ nhất.

### 2. Ba "cái bẫy" hay mất điểm
1. **Lấy nhầm giao điểm nằm NGOÀI miền nghiệm:** Vẽ thiếu chính xác nên lấy cả giao điểm của 2 đường thẳng với trục tọa độ mà điểm đó lại vi phạm một BPT khác trong hệ (phải luôn **thay thử tọa độ đỉnh** vào tất cả các BPT kiểm tra lại!).
2. **Quên điều kiện $x \ge 0, y \ge 0$ trong bài toán thực tế:** Dẫn tới vẽ thiếu 2 bờ là trục $Ox, Oy$ nên miền nghiệm không khép kín.
3. **Đọc nhầm từ khóa "ít nhất" ($\ge$) với "tối đa" ($\le$):** Làm ngược chiều bất đẳng thức ngay từ bước lập hệ.

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1 (Tìm GTLN trên miền nghiệm hệ BPT):** Tìm giá trị lớn nhất của biểu thức $F(x; y) = 4x + 3y$ với $(x; y)$ là nghiệm của hệ bất phương trình:
$$\begin{cases} x \ge 0 \\ y \ge 0 \\ x + y \le 5 \\ 2x + y \le 8 \end{cases}$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- Biểu diễn miền nghiệm trên góc phần tư thứ nhất ($x \ge 0, y \ge 0$), ta thu được miền tứ giác $OABC$ với các đỉnh:
  + $O(0; 0)$
  + $A(0; 5)$ (giao của $x = 0$ và $x + y = 5$, kiểm tra thấy thỏa mãn $2\cdot 0 + 5 \le 8$).
  + $B(3; 2)$ (nghiệm của hệ $\begin{cases} x + y = 5 \\ 2x + y = 8 \end{cases}$).
  + $C(4; 0)$ (giao của $y = 0$ và $2x + y = 8$; chú ý điểm $(5; 0)$ không thỏa $2x + y \le 8$ nên loại).
- Tính giá trị $F(x; y) = 4x + 3y$ tại các đỉnh: $F(0;0) = 0$; $F(0;5) = 15$; $F(3;2) = 4\cdot 3 + 3\cdot 2 = 18$; $F(4;0) = 16$.
- **Đáp số:** `18`

</details>

**Bài 2.2 (Bài toán Lợi nhuận thực tế):** Một xưởng mộc sản xuất hai loại sản phẩm: bàn và ghế. Để làm một cái bàn cần $2$ giờ công và $3\text{ kg}$ gỗ; để làm một cái ghế cần $1$ giờ công và $1\text{ kg}$ gỗ. Mỗi tuần xưởng có tối đa $40$ giờ công và $50\text{ kg}$ gỗ. Biết tiền lãi bán một cái bàn là $200$ nghìn đồng, một cái ghế là $80$ nghìn đồng. Hỏi tiền lãi cao nhất xưởng có thể thu được mỗi tuần là bao nhiêu nghìn đồng?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- Gọi $x, y$ ($x \ge 0, y \ge 0$) lần lượt là số bàn và số ghế sản xuất mỗi tuần.
- Ta có hệ bất phương trình ràng buộc:
  $$\begin{cases} x \ge 0,\; y \ge 0 \\ 2x + y \le 40 \text{ (giờ công)} \\ 3x + y \le 50 \text{ (lượng gỗ)} \end{cases}$$
  và hàm tiền lãi cần tối đa: $L(x; y) = 200x + 80y$ (nghìn đồng).
- Các đỉnh của miền tứ giác nghiệm là: $O(0; 0)$, $A(0; 40)$, $B(10; 20)$ (giao của $2x+y=40$ và $3x+y=50$), và $C\left(\frac{50}{3}; 0\right)$.
- Tính $L(x; y)$ tại các đỉnh:
  + $L(0; 0) = 0$
  + $L(0; 40) = 80 \cdot 40 = 3200$
  + $L(10; 20) = 200 \cdot 10 + 80 \cdot 20 = 2000 + 1600 = 3600$
  + $L\left(\frac{50}{3}; 0\right) = \frac{10000}{3} \approx 3333{,}3$ (và kể cả lấy nguyên $x=16, y=2$ cũng chỉ được $3360$).
- **Đáp số:** `3600`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho cả Chương II (Copy dán vào ChatGPT / Gemini)
Nếu bị kẹt ở bất kỳ bài nào thuộc Chương II, bấm **Copy** khung dưới đây dán vào AI kèm đề bài và bước nháp của em:

```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Chương II (Bất phương trình và Hệ BPT bậc nhất hai ẩn).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi đề bài và phần lập hệ/tìm đỉnh của tôi, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có quên điều kiện x >= 0, y >= 0 không, có lập ngược dấu (>= thành <=) không, hay có lấy nhầm đỉnh nằm ngoài miền nghiệm không. Chỉ ra lỗi sai đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi tính đúng, hãy ra thêm 1 bài toán thực tế mới để tôi tự luyện lại.
```
