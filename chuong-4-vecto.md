# 📗 Chương IV: Vectơ & Tích vô hướng (Toán 10)

> **Cách tự ôn:** Phân biệt dứt khoát **độ dài của tổng** ($|\vec{a} + \vec{b}|$) với **tổng hai độ dài** ($|\vec{a}| + |\vec{b}|$), luôn đưa hai vectơ về **chung gốc** trước khi tính góc, và nhớ quy tắc tọa độ **sau trừ trước**. Tự nháp trước khi bấm mở **Gợi ý & Đáp số**.

---

## 🔹 Kỹ năng 01: Tổng – Hiệu – Trung điểm & Tích vô hướng hình học (Bài 7, 8, 9, 11)

### 1. Quy tắc & Công thức cốt lõi
- **Quy tắc 3 điểm & Quy tắc hiệu:** $\vec{AB} + \vec{BC} = \vec{AC}$; $\quad\vec{AB} - \vec{AC} = \vec{CB}$ (cẩn thận chiều mũi tên hướng về điểm đứng trước!).
- **Quy tắc hình bình hành:** Nếu $ABCD$ là hình bình hành thì $\vec{AB} + \vec{AD} = \vec{AC}$.
- **Hệ thức Trung điểm & Trọng tâm:**
  + $M$ là trung điểm $BC$ $\Rightarrow \vec{AB} + \vec{AC} = 2\vec{AM}$.
  + $G$ là trọng tâm $\triangle ABC$ $\Rightarrow \vec{GA} + \vec{GB} + \vec{GC} = \vec{0}$ và $\vec{MA} + \vec{MB} + \vec{MC} = 3\vec{MG}$.
- **Tích vô hướng:** $\vec{a} \cdot \vec{b} = |\vec{a}| \cdot |\vec{b}| \cdot \cos(\vec{a}, \vec{b})$.

### 2. Ba "cái bẫy" hay mất điểm
1. **Lấy $|\vec{AB} + \vec{AC}| = AB + AC$:** Sai hoàn toàn! Muốn tính $|\vec{AB} + \vec{AC}|$, phải quy gọn $\vec{AB} + \vec{AC} = 2\vec{AM}$ rồi mới tính độ dài $2AM$.
2. **Nhầm góc giữa hai vectơ chưa chung gốc:** Trong $\triangle ABC$, góc $(\vec{AB}, \vec{BC}) = 180^\circ - \widehat{ABC}$ (chứ không phải $\widehat{ABC}$!).
3. **Nhầm chiều ở quy tắc hiệu:** Viết $\vec{AB} - \vec{AC} = \vec{BC}$ là ngược dấu (đúng phải là $\vec{CB}$).

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1 (Bẫy độ dài tổng vectơ):** Cho tam giác đều $ABC$ có cạnh bằng $6$. Tính độ dài của vectơ $\vec{u} = \vec{AB} + \vec{AC}$ (làm tròn kết quả đến hàng phần trăm).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

- Gọi $M$ là trung điểm của cạnh $BC$. Khi đó $\vec{u} = \vec{AB} + \vec{AC} = 2\vec{AM} \Rightarrow |\vec{u}| = 2AM$.
- Trong tam giác đều cạnh $6$, đường cao $AM = \frac{6\sqrt{3}}{2} = 3\sqrt{3}$.
- Suy ra $|\vec{u}| = 2 \cdot 3\sqrt{3} = 6\sqrt{3} \approx 10{,}392...$
- Làm tròn đến hàng phần trăm: **Đáp số:** `10,39` *(Bẫy: cộng thẳng $6 + 6 = 12$ hoặc quên nhân $2$ ra `5,20`).*

</details>

**Bài 1.2 (Bẫy góc giữa 2 vectơ chưa chung gốc):** Cho tam giác $ABC$ vuông cân tại $A$ có cạnh huyền $BC = 4\sqrt{2}$ (nên $AB = AC = 4$). Tính tích vô hướng $\vec{AB} \cdot \vec{BC}$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- Vì $B$ là điểm cuối của $\vec{AB}$ nhưng là điểm đầu của $\vec{BC}$, đưa về chung gốc ta có: $(\vec{AB}, \vec{BC}) = 180^\circ - \widehat{ABC} = 180^\circ - 45^\circ = 135^\circ$.
- $\vec{AB} \cdot \vec{BC} = AB \cdot BC \cdot \cos 135^\circ = 4 \cdot 4\sqrt{2} \cdot \left(-\frac{\sqrt{2}}{2}\right) = -16$.
- **Đáp số:** `-16` *(Bẫy: lấy $\cos 45^\circ$ sẽ ra sai dấu thành `16`).*

</details>

---

## 🔹 Kỹ năng 02: Tọa độ Vectơ $Oxy$ & Điều kiện Cùng phương – Vuông góc (Bài 10 & 11)

### 1. Công thức tọa độ chuẩn ( $A(x_A; y_A),\; B(x_B; y_B),\; \vec{a} = (x_1; y_1),\; \vec{b} = (x_2; y_2)$ )
- **Tọa độ vectơ & Độ dài:** $\vec{AB} = (x_B - x_A;\; y_B - y_A)$ (**sau trừ trước**); $\quad|\vec{a}| = \sqrt{x_1^2 + y_1^2}$.
- **Trung điểm $I$ & Trọng tâm $G$:** $I\left(\frac{x_A+x_B}{2};\; \frac{y_A+y_B}{2}\right)$; $\quad G\left(\frac{x_A+x_B+x_C}{3};\; \frac{y_A+y_B+y_C}{3}\right)$.
- **Điều kiện Cùng phương (3 điểm $A, B, C$ thẳng hàng):** $\vec{AB}, \vec{AC}$ cùng phương $\Leftrightarrow x_1y_2 - x_2y_1 = 0$ (**nhân chéo trừ nhau bằng $0$**).
- **Điều kiện Vuông góc:** $\vec{a} \perp \vec{b} \Leftrightarrow \vec{a}\cdot\vec{b} = x_1x_2 + y_1y_2 = 0$ (**nhân thẳng cộng lại bằng $0$**).

### 2. Ba "cái bẫy" hay mất điểm
1. **Lẫn lộn công thức Cùng phương ($x_1y_2 - x_2y_1 = 0$) với Vuông góc ($x_1x_2 + y_1y_2 = 0$).**
2. **Tính tọa độ $\vec{AB}$ theo thứ tự $A - B$** làm ngược dấu hoàn toàn.
3. **Điểm nằm trên trục $Ox$ hoặc $Oy$ bị đặt nhầm tọa độ:** $M \in Ox \Rightarrow M(x; 0)$ (tung độ bằng $0$); $N \in Oy \Rightarrow N(0; y)$ (hoành độ bằng $0$).

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1 (Ba điểm thẳng hàng):** Trong mặt phẳng tọa độ $Oxy$, cho ba điểm $A(1; -2)$, $B(3; 4)$ và $C(5; m)$. Tìm giá trị của tham số $m$ để ba điểm $A, B, C$ thẳng hàng.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- Tính tọa độ: $\vec{AB} = (3 - 1;\; 4 - (-2)) = (2; 6)$ và $\vec{AC} = (5 - 1;\; m - (-2)) = (4; m + 2)$.
- Ba điểm $A, B, C$ thẳng hàng $\Leftrightarrow \vec{AB}$ và $\vec{AC}$ cùng phương $\Leftrightarrow 2(m + 2) - 6\cdot 4 = 0 \Leftrightarrow 2m - 20 = 0 \Leftrightarrow m = 10$.
- **Đáp số:** `10`

</details>

**Bài 2.2 (Tam giác vuông trên trục tọa độ):** Trong mặt phẳng $Oxy$, cho hai điểm $A(1; 2)$ và $B(4; -2)$. Tìm hoành độ của điểm $M$ nằm trên trục $Ox$ sao cho tam giác $MAB$ vuông tại $M$ (biết điểm $M$ có hoành độ dương).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- Vì $M \in Ox$ nên $M(x; 0)$ với điều kiện $x > 0$.
- Ta có $\vec{MA} = (1 - x;\; 2)$ và $\vec{MB} = (4 - x;\; -2)$.
- Tam giác $MAB$ vuông tại $M \Leftrightarrow \vec{MA} \perp \vec{MB} \Leftrightarrow \vec{MA} \cdot \vec{MB} = 0$:
  $$(1 - x)(4 - x) + 2\cdot(-2) = 0 \Leftrightarrow x^2 - 5x + 4 - 4 = 0 \Leftrightarrow x^2 - 5x = 0 \Leftrightarrow \left[\begin{array}{l} x = 0 \\ x = 5 \end{array}\right.$$
- Vì đề cho hoành độ dương nên chọn $x = 5$ (kiểm tra $M(5; 0)$ không trùng $A, B$).
- **Đáp số:** `5`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Chương IV
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Chương IV (Vectơ, Tích vô hướng và Tọa độ Oxy).
QUY TẮC: Không giải trọn vẹn hộ tôi. Khi tôi gửi bài nháp, kiểm tra xem tôi có nhầm độ dài vectơ tổng với tổng độ dài không, có quên đưa hai vectơ về chung gốc khi tính góc không, và có phân biệt đúng điều kiện cùng phương (nhân chéo) với vuông góc (nhân thẳng) không. Chỉ ra lỗi đầu tiên và gợi ý 1 bước.
```
