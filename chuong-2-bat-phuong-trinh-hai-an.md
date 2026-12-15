# 📗 Chương II: Bất phương trình & Hệ BPT bậc nhất hai ẩn (Toán 10)

> **Cách tự ôn:** Luôn thử tọa độ điểm $O(0; 0)$ để xác định đúng nửa mặt phẳng nghiệm, tìm đủ **tất cả các đỉnh** của miền đa giác và cẩn thận dấu `<` hay `<=`. Tự nháp trước khi bấm mở **Gợi ý & Đáp số**.

---

## 🔹 Kỹ năng 01: Bất phương trình bậc nhất hai ẩn & Miền nghiệm (Bài 3)

### 1. Quy trình biểu diễn miền nghiệm (3 bước chuẩn)
Cho bất phương trình $ax + by \le c$ (hoặc $<, \ge, >$ với $a, b$ không đồng thời bằng $0$):
- **Bước 1 (Vẽ đường bờ):** Vẽ đường thẳng $d: ax + by = c$. Dùng **nét liền** nếu có dấu $=$, **nét đứt** nếu là $<, >$.
- **Bước 2 (Chọn điểm thử):** Chọn 1 điểm $M_0(x_0; y_0)$ **không nằm trên $d$** (nếu $c \ne 0$ ưu tiên chọn $O(0; 0)$).
- **Bước 3 (Kết luận):** Thay $(x_0; y_0)$ vào bất phương trình: đúng $\rightarrow$ giữ nửa mặt phẳng chứa $M_0$; sai $\rightarrow$ gạch bỏ nửa mặt phẳng chứa $M_0$.

### 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm dạng bậc nhất hai ẩn:** Có $x^2, y^2, xy, \frac{1}{x}$ đều **không** phải bất phương trình bậc nhất hai ẩn.
2. **Thử nhầm chính điểm nằm trên đường bờ $d$:** Khi $c = 0$ ($d$ đi qua $O(0;0)$) thì phải chọn điểm thử khác như $(1; 0)$ hoặc $(0; 1)$.
3. **Nhầm "nguyên" ($\mathbb{Z}$) với "nguyên dương" ($\mathbb{Z}^+$):** Nghiệm nguyên dương thì $x \ge 1, y \ge 1$ (không lấy số $0$!).

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1:** Có bao nhiêu giá trị nguyên của tham số $m$ thuộc đoạn $[-5; 5]$ sao cho điểm $M(m; 2)$ thuộc miền nghiệm của bất phương trình $2x - 3y + 2 \ge 0$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

- Thay $x = m, y = 2$ vào bất phương trình: $2m - 3\cdot 2 + 2 \ge 0 \Leftrightarrow 2m - 4 \ge 0 \Leftrightarrow m \ge 2$.
- Kết hợp $m \in \mathbb{Z} \cap [-5; 5] \Rightarrow m \in \{2; 3; 4; 5\}$.
- **Đáp số:** `4` *(Bẫy: quên dấu `=` ở $\ge 0$ sẽ bỏ mất $m = 2$).*

</details>

**Bài 1.2:** Tìm số nghiệm nguyên dương $(x; y)$ của bất phương trình $3x + 2y < 12$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- Vì $x, y$ nguyên dương nên $x \ge 1, y \ge 1$. Từ $3x < 12 - 2y \le 10 \Rightarrow x \in \{1; 2; 3\}$.
- Với $x = 1$: $2y < 9 \Rightarrow y \in \{1; 2; 3; 4\}$ ($4$ cặp).
- Với $x = 2$: $2y < 6 \Rightarrow y \in \{1; 2\}$ ($2$ cặp — chú ý $y = 3$ cho $12$ không thỏa `< 12`).
- Với $x = 3$: $2y < 3 \Rightarrow y = 1$ ($1$ cặp).
- Tổng cộng: $4 + 2 + 1 = 7$.
- **Đáp số:** `7`

</details>

---

## 🔹 Kỹ năng 02: Hệ BPT bậc nhất hai ẩn & Bài toán Tối ưu (Bài 4)

### 1. Quy trình giải bài toán Tối ưu hóa (5 bước chuẩn)
- **Bước 1:** Đặt ẩn $x, y$ kèm điều kiện thực tế (thường $x \ge 0, y \ge 0$).
- **Bước 2:** Lập hệ bất phương trình ràng buộc (tối đa $\le$, ít nhất $\ge$).
- **Bước 3:** Vẽ các đường bờ và giữ lại miền đa giác lồi thỏa mãn tất cả BPT.
- **Bước 4:** Giải hệ tìm tọa độ **tất cả các đỉnh** của đa giác.
- **Bước 5:** Thay lần lượt từng đỉnh vào $F(x; y) = Ax + By$ để tìm Max hoặc Min.

### 2. Ba "cái bẫy" hay mất điểm
1. **Lấy nhầm giao điểm nằm ngoài miền nghiệm** (không thay lại vào toàn bộ các BPT để kiểm tra).
2. **Quên điều kiện $x \ge 0, y \ge 0$** trong bài toán thực tế làm miền nghiệm không khép kín.
3. **Đọc nhầm từ khóa "ít nhất" ($\ge$) với "tối đa" ($\le$).**

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1:** Tìm giá trị lớn nhất của biểu thức $F(x; y) = 4x + 3y$ trên miền nghiệm của hệ:
$$\begin{cases} x \ge 0 \\ y \ge 0 \\ x + y \le 5 \\ 2x + y \le 8 \end{cases}$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- Các đỉnh của miền nghiệm tứ giác là: $O(0; 0)$, $A(0; 5)$, $B(3; 2)$ (giao của $x+y=5$ và $2x+y=8$), và $C(4; 0)$ (loại $(5; 0)$ vì vi phạm $2x+y \le 8$).
- Tính $F$ tại các đỉnh: $F(0;0) = 0$; $F(0;5) = 15$; $F(3;2) = 18$; $F(4;0) = 16$.
- **Đáp số:** `18`

</details>

**Bài 2.2 (Bài toán Lợi nhuận thực tế):** Một xưởng mộc sản xuất bàn và ghế. Để làm một cái bàn cần $2$ giờ công và $3\text{ kg}$ gỗ; làm một cái ghế cần $1$ giờ công và $1\text{ kg}$ gỗ. Mỗi tuần xưởng có tối đa $40$ giờ công và $50\text{ kg}$ gỗ. Tiền lãi bán một cái bàn là $200$ nghìn đồng, một cái ghế là $80$ nghìn đồng. Tiền lãi cao nhất xưởng thu được mỗi tuần là bao nhiêu nghìn đồng?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- Gọi $x, y$ ($x \ge 0, y \ge 0$) lần lượt là số bàn và số ghế. Hệ ràng buộc: $2x + y \le 40$ và $3x + y \le 50$; hàm lãi $L = 200x + 80y$.
- Các đỉnh của miền nghiệm: $O(0; 0)$, $A(0; 40)$, $B(10; 20)$, $C\left(\frac{50}{3}; 0\right)$.
- Tính lãi tại các đỉnh: $L(0;0)=0$; $L(0;40)=3200$; $L(10;20)=200\cdot 10 + 80\cdot 20 = 3600$; $L\left(\frac{50}{3}; 0\right) \approx 3333{,}3$.
- **Đáp số:** `3600`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho cả Chương II
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Chương II (Bất phương trình và Hệ BPT bậc nhất hai ẩn).
QUY TẮC: Không giải trọn vẹn hộ tôi. Khi tôi gửi bài nháp, kiểm tra xem tôi có quên x >= 0, y >= 0 không, có lập ngược dấu (>= thành <=) không, hay lấy nhầm đỉnh nằm ngoài miền nghiệm không. Chỉ ra lỗi sai đầu tiên và gợi ý 1 bước.
```
