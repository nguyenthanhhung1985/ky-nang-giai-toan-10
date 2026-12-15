# 📘 Chương VII: Phương pháp tọa độ trong mặt phẳng (Toán 10 - KNTT)

> **Cách tự ôn:** Phân biệt thật rạch ròi **VTPT** với **VTCP**, luôn nhớ dấu giá trị tuyệt đối $|...|$ trong công thức khoảng cách và góc giữa hai đường thẳng, kiểm tra điều kiện $a^2 + b^2 - c > 0$ của đường tròn và phân biệt công thức $c^2$ của Elip với Hypebol. Tự nháp trước khi bấm mở **Gợi ý & Đáp số**.

---

## 🔹 Kỹ năng 01: Phương trình đường thẳng (Bài 19)

### 1. Quy trình chuẩn lập phương trình đường thẳng (3 bước)
Để viết phương trình đường thẳng $\Delta$:
- **Bước 1 (Tìm 1 điểm đi qua $M_0(x_0; y_0)$ và 1 vectơ định hướng):**
  + **Vectơ chỉ phương (VTCP)** $\vec{u} = (u_1; u_2) \ne \vec{0}$: có giá song song hoặc trùng với $\Delta$.
  + **Vectơ pháp tuyến (VTPT)** $\vec{n} = (a; b) \ne \vec{0}$: có giá vuông góc với $\Delta$.
  + **Quy tắc chuyển đổi nhanh:** Nếu $\vec{u} = (u_1; u_2)$ là VTCP $\Rightarrow$ chọn VTPT là $\vec{n} = (u_2; -u_1)$ hoặc $\vec{n} = (-u_2; u_1)$ (đảo chỗ rồi đổi dấu 1 thành phần).
- **Bước 2 (Viết đúng dạng phương trình đề yêu cầu):**
  + **Phương trình tham số** (cần điểm $M_0$ và VTCP $\vec{u}$):
    $$\begin{cases} x = x_0 + u_1 t \\ y = y_0 + u_2 t \end{cases} \quad (t \in \mathbb{R})$$
  + **Phương trình tổng quát** (cần điểm $M_0$ và VTPT $\vec{n} = (a; b)$):
    $$a(x - x_0) + b(y - y_0) = 0 \Leftrightarrow ax + by + c = 0$$
- **Bước 3 (Rút gọn hệ số nếu cần):** Chia cả hai vế của phương trình tổng quát cho ước chung (hoặc nhân $-1$) để hệ số gọn đẹp và khớp dạng đề bài.

### 2. Ba "cái bẫy" hay mất điểm
1. **Lấy nhầm VTCP thay cho VTPT (hoặc ngược lại):** Đề cho VTCP $\vec{u} = (3; 4)$ nhưng lại lắp thẳng $3(x - x_0) + 4(y - y_0) = 0$ vào phương trình tổng quát!
2. **Đổi dấu sai khi chuyển $\vec{u} \leftrightarrow \vec{n}$ hoặc khi tính tọa độ vectơ $\overrightarrow{AB}$:** Quên rằng $\overrightarrow{AB} = (x_B - x_A; y_B - y_A)$ (lấy sau trừ trước), và khi đảo $(u_1; u_2) \rightarrow (u_2; -u_1)$ chỉ được đổi dấu **một** thành phần.
3. **Nhầm phương trình đường cao với đường trung trực:** Đường cao hạ từ $A$ xuống $BC$ đi qua **$A$** và nhận $\overrightarrow{BC}$ làm VTPT; còn đường trung trực của $AB$ đi qua **trung điểm $I$ của $AB$** và nhận $\overrightarrow{AB}$ làm VTPT.

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1 (Chuyển VTCP sang PTTQ):** Cho đường thẳng $d$ đi qua điểm $A(2; -1)$ và có vectơ chỉ phương $\vec{u} = (3; 4)$. Phương trình tổng quát của $d$ có dạng $4x + by + c = 0$. Tính giá trị biểu thức $T = b + c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

- Vì $d$ có VTCP $\vec{u} = (3; 4)$ nên chọn VTPT của $d$ là $\vec{n} = (4; -3)$ (kiểm tra: $\vec{u} \cdot \vec{n} = 3\cdot 4 + 4\cdot (-3) = 0$).
- Phương trình tổng quát của $d$ đi qua $A(2; -1)$ là:
  $$4(x - 2) - 3(y + 1) = 0 \Leftrightarrow 4x - 3y - 11 = 0$$
- Đối chiếu với dạng $4x + by + c = 0$, ta có $b = -3$ và $c = -11$.
- Vậy $T = -3 + (-11) = -14$.
- **Đáp số:** `-14` *(Bẫy: đổi nhầm VTPT thành $(4; 3)$ hoặc viết nhầm $y - 1$ thay vì $y + 1$).*

</details>

**Bài 1.2 (Đường trung trực đoạn thẳng):** Cho hai điểm $A(1; 3)$ và $B(5; -1)$. Đường thẳng trung trực của đoạn thẳng $AB$ đi qua điểm $M(m; 4)$. Tìm giá trị của $m$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- Trung điểm $I$ của đoạn thẳng $AB$ có tọa độ: $I\left(\dfrac{1 + 5}{2}; \dfrac{3 - 1}{2}\right) = (3; 1)$.
- Đường trung trực của $AB$ nhận $\overrightarrow{AB} = (4; -4)$ làm VTPT; ta rút gọn chọn VTPT $\vec{n} = (1; -1)$.
- Phương trình đường trung trực đi qua $I(3; 1)$ là:
  $$1(x - 3) - 1(y - 1) = 0 \Leftrightarrow x - y - 2 = 0$$
- Vì điểm $M(m; 4)$ nằm trên đường trung trực nên thay tọa độ $M$ vào ta được: $m - 4 - 2 = 0 \Leftrightarrow m = 6$.
- **Đáp số:** `6` *(Bẫy: viết nhầm đường trung trực đi qua $A$ hoặc $B$ thay vì trung điểm $I$).*

</details>

---

## 🔹 Kỹ năng 02: Vị trí tương đối, Góc và Khoảng cách (Bài 20)

### 1. Quy trình giải chuẩn cho 3 bài toán
Cho hai đường thẳng $\Delta_1: a_1x + b_1y + c_1 = 0$ (VTPT $\vec{n}_1 = (a_1; b_1)$) và $\Delta_2: a_2x + b_2y + c_2 = 0$ (VTPT $\vec{n}_2 = (a_2; b_2)$):
- **Xét vị trí tương đối:** Giải hệ phương trình $\begin{cases} a_1x + b_1y + c_1 = 0 \\ a_2x + b_2y + c_2 = 0 \end{cases}$ (hoặc lập tỉ số khi $a_2, b_2, c_2 \ne 0$):
  + Hệ có **1 nghiệm duy nhất** $\rightarrow$ cắt nhau (đặc biệt: $\Delta_1 \perp \Delta_2 \Leftrightarrow a_1a_2 + b_1b_2 = 0$).
  + Hệ **vô nghiệm** $\rightarrow$ song song ($\dfrac{a_1}{a_2} = \dfrac{b_1}{b_2} \ne \dfrac{c_1}{c_2}$).
  + Hệ **vô số nghiệm** $\rightarrow$ trùng nhau ($\frac{a_1}{a_2} = \frac{b_1}{b_2} = \frac{c_1}{c_2}$).
- **Tính góc $\varphi$ giữa $\Delta_1$ và $\Delta_2$ ($0^\circ \le \varphi \le 90^\circ$):**
  $$\cos\varphi = \dfrac{|\vec{n}_1 \cdot \vec{n}_2|}{|\vec{n}_1| \cdot |\vec{n}_2|} = \frac{|a_1a_2 + b_1b_2|}{\sqrt{a_1^2 + b_1^2}\sqrt{a_2^2 + b_2^2}}$$
- **Tính khoảng cách từ điểm $M_0(x_0; y_0)$ đến đường thẳng $\Delta: ax + by + c = 0$:**
  $$d(M_0, \Delta) = \dfrac{|ax_0 + by_0 + c|}{\sqrt{a^2 + b^2}}$$

### 2. Ba "cái bẫy" hay mất điểm
1. **Quên dấu giá trị tuyệt đối $|...|$ trong công thức góc giữa hai đường thẳng:** Dẫn tới tính ra $\cos\varphi < 0$ rồi kết luận góc tù (như $120^\circ, 135^\circ$), trong khi góc giữa hai đường thẳng **luôn $\le 90^\circ$**.
2. **Quên dấu giá trị tuyệt đối hoặc tính sai mẫu trong công thức khoảng cách:** Trả lời khoảng cách là số âm, hoặc lấy nhầm $x_0^2 + y_0^2$ ở mẫu thay vì $a^2 + b^2$.
3. **Thay nhầm phương trình tham số vào công thức khoảng cách:** Phải chuyển đường thẳng về **phương trình tổng quát** $ax + by + c = 0$ trước khi áp dụng công thức khoảng cách.

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1 (Khoảng cách từ điểm đến đường thẳng):** Tính khoảng cách từ điểm $M(-3; 2)$ đến đường thẳng $\Delta: 3x - 4y - 3 = 0$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- Áp dụng công thức khoảng cách từ $M(-3; 2)$ đến $\Delta: 3x - 4y - 3 = 0$:
  $$d(M, \Delta) = \dfrac{|3\cdot (-3) - 4\cdot 2 - 3|}{\sqrt{3^2 + (-4)^2}} = \dfrac{|-9 - 8 - 3|}{\sqrt{9 + 16}} = \dfrac{|-20|}{5} = 4$$
- **Đáp số:** `4` *(Bẫy: quên trị tuyệt đối ở tử số sẽ ra đáp số âm `-4`).*

</details>

**Bài 2.2 (Góc giữa hai đường thẳng):** Tính số đo góc (theo đơn vị độ) giữa hai đường thẳng $d_1: x - 3y + 2 = 0$ và $d_2: -2x + y + 5 = 0$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- Đường thẳng $d_1$ có VTPT $\vec{n}_1 = (1; -3)$; đường thẳng $d_2$ có VTPT $\vec{n}_2 = (-2; 1)$.
- Gọi $\varphi$ là góc giữa $d_1$ và $d_2$ ($0^\circ \le \varphi \le 90^\circ$), ta có:
  $$\cos\varphi = \dfrac{|1\cdot (-2) + (-3)\cdot 1|}{\sqrt{1^2 + (-3)^2}\cdot\sqrt{(-2)^2 + 1^2}} = \dfrac{|-5|}{\sqrt{10}\cdot\sqrt{5}} = \dfrac{5}{5\sqrt{2}} = \dfrac{\sqrt{2}}{2}$$
- Suy ra $\varphi = 45^\circ$.
- **Đáp số:** `45` *(Bẫy: quên dấu trị tuyệt đối sẽ tính ra $\cos\varphi = -\dfrac{\sqrt{2}}{2}$, kết luận nhầm thành `135`).*

</details>

---

## 🔹 Kỹ năng 03: Đường tròn trong mặt phẳng tọa độ (Bài 21)

### 1. Quy trình nhận diện đường tròn & viết phương trình tiếp tuyến
- **Dạng 1 (Chính tắc):** $(x - a)^2 + (y - b)^2 = R^2$ có tâm $I(a; b)$, bán kính $R > 0$.
- **Dạng 2 (Khai triển):** $x^2 + y^2 - 2ax - 2by + c = 0$.
  + **Bước 1 (Tìm $a, b, c$):** Lấy hệ số của $x$ và $y$ **chia cho $-2$** để được $a, b$; giữ nguyên hệ số tự do $c$.
  + **Bước 2 (Kiểm tra điều kiện):** Phương trình là đường tròn khi và chỉ khi **$a^2 + b^2 - c > 0$**. Khi đó tâm $I(a; b)$ và bán kính $R = \sqrt{a^2 + b^2 - c}$.
- **Viết phương trình tiếp tuyến tại điểm $M_0(x_0; y_0)$ thuộc $(C)$ tâm $I(a; b)$:**
  + Tiếp tuyến đi qua $M_0(x_0; y_0)$ và nhận $\overrightarrow{IM_0} = (x_0 - a; y_0 - b)$ làm **VTPT**:
    $$(x_0 - a)(x - x_0) + (y_0 - b)(y - y_0) = 0$$

### 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm dấu khi đọc tọa độ tâm $I(a; b)$:** Với $(x - 1)^2 + (y + 2)^2 = 25$ thì tâm là $(1; -2)$ chứ không phải $(-1; 2)$; tương tự với $x^2 + y^2 - 4x + 6y + c = 0$ phải chia cho **$-2$** để ra $I(2; -3)$.
2. **Dùng điều kiện $a^2 + b^2 - c \ge 0$ thay vì $> 0$:** Nếu $a^2 + b^2 - c = 0$ thì bán kính $R = 0$ (chỉ là một điểm, **không** phải đường tròn).
3. **Quên điều kiện hệ số của $x^2$ và $y^2$ phải bằng $1$ (hoặc bằng nhau):** Nếu gặp $2x^2 + 2y^2 - 8x + 4y - 6 = 0$, phải **chia cả hai vế cho $2$** trước khi xác định $a, b, c$.

### 3. Bài tập tự luyện (Kỹ năng 03)
**Bài 3.1 (Điều kiện là phương trình đường tròn):** Tìm giá trị nguyên lớn nhất của tham số $m$ để phương trình $x^2 + y^2 - 4x + 6y + m - 2 = 0$ là phương trình của một đường tròn.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 3.1</summary>

- Chia hệ số của $x$ và $y$ cho $-2$, ta có $a = 2$, $b = -3$ và $c = m - 2$.
- Phương trình đã cho là phương trình đường tròn khi và chỉ khi:
  $$a^2 + b^2 - c > 0 \Leftrightarrow 2^2 + (-3)^2 - (m - 2) > 0 \Leftrightarrow 13 - m + 2 > 0 \Leftrightarrow m < 15$$
- Vì $m \in \mathbb{Z}$ và $m < 15$ nên giá trị nguyên lớn nhất của $m$ là $14$.
- **Đáp số:** `14` *(Bẫy: viết nhầm $a^2 + b^2 - c \ge 0$ sẽ lấy ra `15`; hoặc quên đổi dấu trước $m - 2$ khi trừ $c$).*

</details>

**Bài 3.2 (Phương trình tiếp tuyến tại điểm thuộc đường tròn):** Cho đường tròn $(C): (x - 1)^2 + (y + 2)^2 = 25$ và điểm $M(4; 2)$ thuộc $(C)$. Phương trình tiếp tuyến của $(C)$ tại điểm $M$ có dạng $3x + by + c = 0$. Tính $b + c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 3.2</summary>

- Đường tròn $(C)$ có tâm $I(1; -2)$ (kiểm tra nhanh: $(4 - 1)^2 + (2 + 2)^2 = 25$, đúng là $M \in (C)$).
- Tiếp tuyến của $(C)$ tại $M(4; 2)$ nhận $\overrightarrow{IM} = (4 - 1; 2 - (-2)) = (3; 4)$ làm VTPT.
- Phương trình tiếp tuyến là:
  $$3(x - 4) + 4(y - 2) = 0 \Leftrightarrow 3x + 4y - 20 = 0$$
- Suy ra $b = 4$ và $c = -20$, do đó $b + c = 4 + (-20) = -16$.
- **Đáp số:** `-16` *(Bẫy: đọc nhầm tâm $I(-1; 2)$ làm sai VTPT, hoặc cho tiếp tuyến đi qua tâm $I$ thay vì đi qua $M$).*

</details>

---

## 🔹 Kỹ năng 04: Ba đường Conic — Elip, Hypebol, Parabol (Bài 22)

### 1. Bảng nhận diện nhanh 3 đường Conic dạng chính tắc
- **Elip $(E)$:** $\dfrac{x^2}{a^2} + \dfrac{y^2}{b^2} = 1$ ($a > b > 0$).
  + Hệ thức liên hệ: **$c^2 = a^2 - b^2$** (do $a$ lớn nhất).
  + Tiêu điểm $F_1(-c; 0), F_2(c; 0)$; tiêu cự $2c$; độ dài trục lớn $2a$, trục nhỏ $2b$; với $M \in (E)$ thì $MF_1 + MF_2 = 2a$.
- **Hypebol $(H)$:** $\dfrac{x^2}{a^2} - \dfrac{y^2}{b^2} = 1$ ($a > 0, b > 0$).
  + Hệ thức liên hệ: **$c^2 = a^2 + b^2$** (do $c$ lớn nhất).
  + Tiêu điểm $F_1(-c; 0), F_2(c; 0)$; tiêu cự $2c$; với $M \in (H)$ thì $|MF_1 - MF_2| = 2a$.
- **Parabol $(P)$:** $y^2 = 2px$ ($p > 0$).
  + Tham số tiêu: $p$ (lấy hệ số của $x$ **chia cho $2$**).
  + Tiêu điểm $F\left(\dfrac{p}{2}; 0\right)$, đường chuẩn $\Delta: x = -\dfrac{p}{2}$, và khoảng cách $MF = d(M, \Delta) = x_M + \dfrac{p}{2}$.

### 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm lẫn công thức $c^2$ giữa Elip và Hypebol:** Elip có $c^2 = a^2 - b^2$, còn Hypebol có $c^2 = a^2 + b^2$.
2. **Nhầm $c$ với tiêu cự ($2c$), nhầm $a$ với trục lớn ($2a$):** Đề hỏi "tiêu cự" hoặc "độ dài trục lớn" nhưng học sinh chỉ trả lời $c$ hoặc $a$ (quên nhân $2$).
3. **Đọc nhầm $p$ trong phương trình Parabol $y^2 = 2px$:** Ví dụ với $y^2 = 12x$, nhiều bạn đọc nhầm $p = 12$ rồi suy ra tiêu điểm $F(6; 0)$ (đúng phải là $2p = 12 \Rightarrow p = 6 \Rightarrow F(3; 0)$).

### 3. Bài tập tự luyện (Kỹ năng 04)
**Bài 4.1 (Tiêu cự Hypebol):** Cho hypebol $(H)$ có phương trình chính tắc $\dfrac{x^2}{16} - \dfrac{y^2}{9} = 1$. Tính tiêu cự của hypebol $(H)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 4.1</summary>

- Từ phương trình chính tắc $\dfrac{x^2}{16} - \dfrac{y^2}{9} = 1$, ta có $a^2 = 16$ và $b^2 = 9$.
- Với hypebol, ta sử dụng công thức $c^2 = a^2 + b^2 = 16 + 9 = 25 \Rightarrow c = 5$ (vì $c > 0$).
- Tiêu cự của hypebol là $2c = 2 \cdot 5 = 10$.
- **Đáp số:** `10` *(Bẫy: quên nhân $2$ sẽ ra `5`; hoặc nhầm công thức Elip $c^2 = a^2 - b^2 = 7$).*

</details>

**Bài 4.2 (Tiêu điểm và khoảng cách trên Parabol):** Cho parabol $(P): y^2 = 12x$ và điểm $M(x_0; 12)$ thuộc $(P)$. Tính khoảng cách từ điểm $M$ đến tiêu điểm $F$ của $(P)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 4.2</summary>

- Phương trình parabol có dạng $y^2 = 2px$ với $2p = 12 \Rightarrow p = 6$.
- Suy ra tọa độ tiêu điểm của $(P)$ là $F\left(\dfrac{p}{2}; 0\right) = (3; 0)$.
- Vì $M(x_0; 12) \in (P)$ nên $12^2 = 12x_0 \Rightarrow x_0 = 12$, tức là $M(12; 12)$.
- Khoảng cách $MF$ là:
  $$MF = \sqrt{(12 - 3)^2 + (12 - 0)^2} = \sqrt{9^2 + 12^2} = \sqrt{225} = 15$$
  *(Hoặc dùng tính chất định nghĩa parabol: $MF = x_0 + \dfrac{p}{2} = 12 + 3 = 15$).*
- **Đáp số:** `15` *(Bẫy: đọc nhầm $p = 12$ dẫn tới lấy sai tiêu điểm $F(6; 0)$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho cả Chương VII (Copy dán vào ChatGPT / Gemini)
Nếu bị kẹt ở bất kỳ bài nào thuộc Chương VII, bấm **Copy** khung dưới đây dán vào AI kèm đề bài và bước nháp của em:

```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Chương VII (Phương pháp tọa độ trong mặt phẳng: Đường thẳng, Góc & Khoảng cách, Đường tròn, Ba đường Conic - Sách Kết nối tri thức).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi đề bài và phần bài làm nháp của tôi, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi các lỗi đặc trưng của chương: nhầm VTCP và VTPT, quên dấu giá trị tuyệt đối trong công thức góc/khoảng cách, quên điều kiện a^2 + b^2 - c > 0 của đường tròn, nhầm dấu tâm I(a; b), hoặc nhầm công thức c^2 giữa Elip và Hypebol hay đọc nhầm 2p của Parabol. Chỉ ra lỗi sai đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng, hãy ra thêm 1 bài toán mới cùng dạng để tôi tự luyện lại.
```
