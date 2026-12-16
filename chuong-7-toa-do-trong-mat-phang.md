# 📘 Chương VII: Phương pháp tọa độ trong mặt phẳng $Oxy$ (Toán 10)

> **Cách tự ôn:** Phân biệt **VTPT** $\vec{n} = (A; B)$ (vuông góc đường thẳng) với **VTCP** $\vec{u} = (a; b)$ (song song đường thẳng), nhớ trị tuyệt đối khi tính góc & khoảng cách, và phân biệt công thức $c^2 = a^2 - b^2$ (Elip) với $c^2 = a^2 + b^2$ (Hypebol).

---

## 🔹 Kỹ năng 01: Đường thẳng, Góc & Khoảng cách (Bài 19 & 20)

### 1. Công thức cốt lõi
- **Chuyển đổi VTCP $\leftrightarrow$ VTPT:** Nếu $\vec{u} = (a; b)$ thì chọn VTPT $\vec{n} = (-b; a)$ hoặc $(b; -a)$.
- **Khoảng cách từ $M(x_0; y_0)$ đến đường thẳng $\Delta: Ax + By + C = 0$:**
  $$d(M, \Delta) = \frac{|Ax_0 + By_0 + C|}{\sqrt{A^2 + B^2}}$$
- **Góc giữa hai đường thẳng $d_1, d_2$** (có VTPT $\vec{n}_1, \vec{n}_2$):
  $$\cos(d_1, d_2) = \frac{|\vec{n}_1 \cdot \vec{n}_2|}{|\vec{n}_1| \cdot |\vec{n}_2|}$$

### 2. Ba "cái bẫy" hay mất điểm
1. **Đọc nhầm VTCP làm VTPT:** Lấy thẳng hệ số $(3; -4)$ của $t$ trong phương trình tham số thay vào $Ax + By + C = 0$.
2. **Quên dấu giá trị tuyệt đối trong công thức $\cos(d_1, d_2)$** nên bấm máy ra góc tù $> 90^\circ$.
3. **Thay thẳng tọa độ $M$ vào dạng tham số** để tính khoảng cách (phải chuyển đường thẳng về dạng tổng quát $Ax + By + C = 0$ trước!).

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1 (Khoảng cách từ điểm đến đường thẳng):** Trong mặt phẳng $Oxy$, cho đường thẳng $\Delta: 
\begin{cases} x = 1 + 3t \\ 
y = 2 - 4t \end{cases}$ và điểm $M(4; 5)$. Tính khoảng cách từ $M$ đến $\Delta$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

- $\Delta$ đi qua $A(1; 2)$ và có VTCP $\vec{u} = (3; -4) \Rightarrow$ chọn VTPT $\vec{n} = (4; 3)$.
- Phương trình tổng quát $\Delta$: $4(x - 1) + 3(y - 2) = 0 \Leftrightarrow 4x + 3y - 10 = 0$.
- $d(M, \Delta) = \frac{|4\cdot 4 + 3\cdot 5 - 10|}{\sqrt{4^2 + 3^2}} = \frac{|16 + 15 - 10|}{5} = \frac{21}{5} = 4{,}2$.
- **Đáp số:** `4,2`

</details>

**Bài 1.2 (Bẫy trị tuyệt đối tính góc):** Tính số đo góc giữa hai đường thẳng $d_1: x + 2y - 3 = 0$ và $d_2: x - 3y + 1 = 0$ (đơn vị: độ).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- VTPT lần lượt là $\vec{n}_1 = (1; 2)$ và $\vec{n}_2 = (1; -3)$.
- $\cos(d_1, d_2) = \frac{|1\cdot 1 + 2\cdot(-3)|}{\sqrt{1^2+2^2}\cdot\sqrt{1^2+(-3)^2}} = \frac{|-5|}{\sqrt{5}\cdot\sqrt{10}} = \frac{5}{5\sqrt{2}} = \frac{1}{\sqrt{2}}$.
- Suy ra $(d_1, d_2) = 45^\circ$.
- **Đáp số:** `45` *(Bẫy: quên trị tuyệt đối sẽ ra $\cos = -\frac{1}{\sqrt{2}} \Rightarrow 135^\circ$ là sai).*

</details>

---

## 🔹 Kỹ năng 02: Đường tròn & Ba đường Conic (Bài 21 & 22)

### 1. Công thức cốt lõi
- **Đường tròn $(C)$ dạng khai triển:** $x^2 + y^2 - 2ax - 2by + c = 0$:
  + Chia hệ số trước $x, y$ cho **$-2$** được tâm $I(a; b)$.
  + Điều kiện tồn tại: $a^2 + b^2 - c > 0$; bán kính $R = \sqrt{a^2 + b^2 - c}$.
- **Ba đường Conic chuẩn:**
  + **Elip** $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ ($a > b > 0$): $c = \sqrt{a^2 - b^2}$, tiêu cự $F_1F_2 = 2c$.
  + **Hypebol** $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$: $c = \sqrt{a^2 + b^2}$, tiêu cự $2c$.
  + **Parabol** $y^2 = 2px$ ($p > 0$): Tiêu điểm $F\left(\frac{p}{2}; 0\right)$, đường chuẩn $x = -\frac{p}{2}$.

### 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm dấu $-c$ thành $+c$ trong công thức $R = \sqrt{a^2 + b^2 - c}$** (ví dụ $c = -12$ thì $-c = +12$!).
2. **Nhầm tiêu cự $2c$ với bán tiêu cự $c$** ở Elip / Hypebol.
3. **Nhầm $a^2 - b^2$ của Elip với $a^2 + b^2$ của Hypebol.**

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1 (Bẫy dấu tìm bán kính đường tròn):** Trong mặt phẳng $Oxy$, tính bán kính $R$ của đường tròn $(C): x^2 + y^2 - 4x + 6y - 12 = 0$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- Chia các hệ số trước $x, y$ cho $-2$ được tâm $I(2; -3)$, và $c = -12$.
- Bán kính $R = \sqrt{2^2 + (-3)^2 - (-12)} = \sqrt{4 + 9 + 12} = \sqrt{25} = 5$.
- **Đáp số:** `5` *(Bẫy: quên đổi dấu $-(-12)$ sẽ ra $\sqrt{1} = 1$).*

</details>

**Bài 2.2 (Tiêu cự Elip):** Cho elip $(E): \frac{x^2}{25} + \frac{y^2}{9} = 1$. Tính tiêu cự của elip $(E)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- Từ phương trình có $a^2 = 25$ và $b^2 = 9$.
- Với Elip: $c = \sqrt{a^2 - b^2} = \sqrt{25 - 9} = \sqrt{16} = 4$.
- Tiêu cự là khoảng cách giữa hai tiêu điểm: $2c = 2\cdot 4 = 8$.
- **Đáp số:** `8` *(Bẫy: quên nhân $2$ chỉ ghi $c = 4$, hoặc cộng thành $\sqrt{25+9}$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Chương VII
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Chương VII (Phương pháp tọa độ trong mặt phẳng Oxy).
QUY TẮC: Không giải ra đáp số hộ tôi. Khi tôi gửi bài nháp, kiểm tra xem tôi có nhầm VTCP với VTPT không, có quên trị tuyệt đối khi tính góc không, có chia đúng cho -2 và đổi dấu -c khi tìm tâm/bán kính đường tròn không, hay nhầm tiêu cự 2c với c ở Elip không. Chỉ ra lỗi đầu tiên và gợi ý 1 bước.
```
