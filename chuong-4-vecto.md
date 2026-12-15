# 📗 Chương IV: Vectơ (Toán 10)

> **Cách tự ôn:** Phân biệt thật kỹ **quy tắc ba điểm** (nối đuôi nhau) với **quy tắc hiệu** (chung điểm đầu thì đảo ngược thứ tự), luôn kiểm tra **trung điểm – trọng tâm** trước khi biến đổi, và nhớ tọa độ vectơ $\overrightarrow{AB}$ phải lấy **ngọn trừ gốc** ($B - A$). Tự nháp trước khi bấm mở **Gợi ý & Đáp số**.

---

## 🔹 Kỹ năng 01: Các khái niệm mở đầu, Tổng – Hiệu & Tích với một số (Bài 7, 8, 9)

### 1. Quy trình & Quy tắc biến đổi cốt lõi
- **Quy tắc ba điểm (cộng nối đuôi):** Với ba điểm $A, B, C$ bất kì:
  $$\overrightarrow{AB} + \overrightarrow{BC} = \overrightarrow{AC}$$
- **Quy tắc hiệu (chung điểm đầu – lấy sau trừ trước):** Với ba điểm $O, A, B$ bất kì:
  $$\overrightarrow{OB} - \overrightarrow{OA} = \overrightarrow{AB}$$
- **Quy tắc hình bình hành:** Nếu $ABCD$ là hình bình hành thì:
  $$\overrightarrow{AB} + \overrightarrow{AD} = \overrightarrow{AC}$$
- **Hệ thức trung điểm & trọng tâm (bắt buộc thuộc lòng):**
  + $I$ là trung điểm đoạn thẳng $AB \iff \overrightarrow{IA} + \overrightarrow{IB} = \vec{0} \iff \overrightarrow{MA} + \overrightarrow{MB} = 2\overrightarrow{MI}$ (với mọi điểm $M$).
  + $G$ là trọng tâm tam giác $ABC \iff \overrightarrow{GA} + \overrightarrow{GB} + \overrightarrow{GC} = \vec{0} \iff \overrightarrow{MA} + \overrightarrow{MB} + \overrightarrow{MC} = 3\overrightarrow{MG}$ (với mọi điểm $M$).
- **Điều kiện cùng phương:** Hai vectơ $\vec{a}$ và $\vec{b}$ ($\vec{b} \ne \vec{0}$) cùng phương $\iff \exists k \in \mathbb{R}$ sao cho $\vec{a} = k\vec{b}$ (ba điểm $A, B, C$ thẳng hàng $\iff \overrightarrow{AB} = k\overrightarrow{AC}$).

### 2. Ba "cái bẫy" hay mất điểm
1. **Đảo ngược thứ tự trong quy tắc hiệu:** Viết nhầm $\overrightarrow{AB} - \overrightarrow{AC} = \overrightarrow{BC}$ (đúng phải là $\overrightarrow{CB}$ — hãy nhớ: *trừ nhau chung gốc thì lật ngược từ sau ra trước!*).
2. **Nhầm lẫn giữa độ dài tổng vectơ và tổng độ dài đoạn thẳng:** Viết $|\overrightarrow{AB} + \overrightarrow{AC}| = AB + AC$ là **SAI** (chỉ đúng khi $\overrightarrow{AB}, \overrightarrow{AC}$ cùng hướng; thông thường phải gom thành $2\overrightarrow{AI}$ rồi mới lấy độ dài $2AI$).
3. **Nhầm hai vectơ bằng nhau với hai vectơ cùng độ dài:** Hình bình hành $ABCD$ có $\overrightarrow{AB} = \overrightarrow{DC}$ (cùng hướng và cùng độ dài), **không** phải $\overrightarrow{AB} = \overrightarrow{CD}$.

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1 (Tính độ dài tổng vectơ qua trung điểm):** Cho tam giác đều $ABC$ có cạnh bằng $4$. Gọi $M$ là trung điểm của cạnh $BC$. Tính độ dài của vectơ $\vec{u} = \overrightarrow{AB} + \overrightarrow{AC}$ *(làm tròn kết quả đến hàng phần trăm)*.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

- Vì $M$ là trung điểm của cạnh $BC$ nên theo hệ thức trung điểm:
  $$\overrightarrow{AB} + \overrightarrow{AC} = 2\overrightarrow{AM}$$
- Suy ra $|\vec{u}| = |2\overrightarrow{AM}| = 2AM$.
- Tam giác $ABC$ đều cạnh $a = 4$ nên đường trung tuyến (cũng là đường cao) $AM = \frac{a\sqrt{3}}{2} = \frac{4\sqrt{3}}{2} = 2\sqrt{3}$.
- Vậy $|\vec{u}| = 2 \cdot 2\sqrt{3} = 4\sqrt{3} \approx 6{,}93$.
- **Đáp số:** `6,93` *(Bẫy: cộng thẳng $AB + AC = 4 + 4 = 8$ là sai hoàn toàn).*

</details>

**Bài 1.2 (Phân tích vectơ qua trọng tâm):** Cho tam giác $ABC$ có trọng tâm $G$, gọi $M$ là trung điểm của $BC$. Biết $\overrightarrow{AG} = x\overrightarrow{AB} + y\overrightarrow{AC}$. Tính tổng $x + y$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- Vì $G$ là trọng tâm tam giác $ABC$ và $M$ là trung điểm $BC$ nên $AG = \frac{2}{3}AM$, suy ra $\overrightarrow{AG} = \frac{2}{3}\overrightarrow{AM}$.
- Mặt khác, $M$ là trung điểm $BC$ nên $\overrightarrow{AM} = \frac{1}{2}(\overrightarrow{AB} + \overrightarrow{AC})$.
- Thay vào ta được:
  $$\overrightarrow{AG} = \frac{2}{3} \cdot \frac{1}{2}(\overrightarrow{AB} + \overrightarrow{AC}) = \frac{1}{3}\overrightarrow{AB} + \frac{1}{3}\overrightarrow{AC}$$
- Đồng nhất hệ số: $x = \frac{1}{3}$, $y = \frac{1}{3} \Rightarrow x + y = \frac{2}{3}$ (hoặc $0{,}67$).
- **Đáp số:** `2/3` *(Bẫy: nhầm tỉ số trọng tâm $\frac{2}{3}$ mà quên nhân với $\frac{1}{2}$ của trung điểm).*

</details>

---

## 🔹 Kỹ năng 02: Vectơ trong mặt phẳng tọa độ $Oxy$ (Bài 10)

### 1. Bộ công thức tọa độ chuẩn
Trong mặt phẳng tọa độ $Oxy$, cho $A(x_A; y_A)$, $B(x_B; y_B)$, $C(x_C; y_C)$ và $\vec{u} = (x_1; y_1)$, $\vec{v} = (x_2; y_2)$:
- **Tọa độ vectơ $\overrightarrow{AB}$ (lấy ngọn trừ gốc):**
  $$\overrightarrow{AB} = (x_B - x_A;\; y_B - y_A) \quad \text{và độ dài} \quad AB = |\overrightarrow{AB}| = \sqrt{(x_B - x_A)^2 + (y_B - y_A)^2}$$
- **Tọa độ trung điểm $I$ của $AB$ & trọng tâm $G$ của $\triangle ABC$:**
  $$I\left(\frac{x_A + x_B}{2};\; \frac{y_A + y_B}{2}\right) \quad \Bigg\vert{} \quad G\left(\frac{x_A + x_B + x_C}{3};\; \frac{y_A + y_B + y_C}{3}\right)$$
- **Các phép toán tọa độ:**
  + $\vec{u} \pm \vec{v} = (x_1 \pm x_2;\; y_1 \pm y_2)$ $\quad\big\vert{}\quad$ $k\vec{u} = (kx_1;\; ky_1)$.
  + $\vec{u} = \vec{v} \iff \begin{cases} x_1 = x_2 \\ y_1 = y_2 \end{cases}$ $\quad\big\vert{}\quad$ $\vec{u}, \vec{v}$ cùng phương $\iff x_1 y_2 - x_2 y_1 = 0$ *(tích chéo bằng nhau)*.

### 2. Ba "cái bẫy" hay mất điểm
1. **Tính tọa độ $\overrightarrow{AB}$ lấy nhầm $A - B$ (gốc trừ ngọn):** Làm đổi dấu cả hoành độ lẫn tung độ của vectơ.
2. **Tìm đỉnh thứ tư $D$ của hình bình hành $ABCD$ ghép sai cặp vectơ bằng nhau:** Phải vẽ phác thứ tự 4 đỉnh vòng tròn $A \rightarrow B \rightarrow C \rightarrow D$ để lấy đúng $\overrightarrow{AB} = \overrightarrow{DC}$ (nhiều em lấy nhầm $\overrightarrow{AB} = \overrightarrow{CD}$).
3. **Quên đổi dấu khi chuyển vế tìm tọa độ điểm:** Từ $x_D - x_C = x_B - x_A$, lúc rút $x_D$ lại quên chuyển $-x_C$ thành $+x_C$.

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1 (Tìm đỉnh thứ tư của hình bình hành):** Trong mặt phẳng $Oxy$, cho ba điểm $A(1; -2)$, $B(3; 1)$, $C(0; 4)$. Tìm tọa độ điểm $D(a; b)$ sao cho tứ giác $ABCD$ là hình bình hành. Tính giá trị biểu thức $T = a + 2b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- Tứ giác $ABCD$ là hình bình hành khi và chỉ khi $\overrightarrow{AB} = \overrightarrow{DC}$.
- Ta có: $\overrightarrow{AB} = (3 - 1;\; 1 - (-2)) = (2; 3)$ và $\overrightarrow{DC} = (0 - a;\; 4 - b) = (-a;\; 4 - b)$.
- Cho $\overrightarrow{AB} = \overrightarrow{DC} \iff \begin{cases} -a = 2 \\ 4 - b = 3 \end{cases} \iff \begin{cases} a = -2 \\ b = 1 \end{cases} \Rightarrow D(-2; 1)$.
- Giá trị biểu thức $T = a + 2b = -2 + 2\cdot 1 = 0$.
- **Đáp số:** `0` *(Bẫy: viết nhầm $\overrightarrow{AB} = \overrightarrow{CD}$ sẽ ra sai $D(2; 7)$).*

</details>

**Bài 2.2 (Điều kiện ba điểm thẳng hàng):** Trong mặt phẳng $Oxy$, cho ba điểm $A(1; 2)$, $B(3; 5)$ và $C(7; m)$. Tìm giá trị của tham số $m$ để ba điểm $A, B, C$ thẳng hàng.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- Tính tọa độ hai vectơ chung gốc: $\overrightarrow{AB} = (2; 3)$ và $\overrightarrow{AC} = (6; m - 2)$.
- Ba điểm $A, B, C$ thẳng hàng $\iff \overrightarrow{AB}$ và $\overrightarrow{AC}$ cùng phương:
  $$2 \cdot (m - 2) - 3 \cdot 6 = 0 \Leftrightarrow 2m - 4 - 18 = 0 \Leftrightarrow 2m = 22 \Leftrightarrow m = 11$$
- **Đáp số:** `11`

</details>

---

## 🔹 Kỹ năng 03: Tích vô hướng của hai vectơ & Ứng dụng (Bài 11)

### 1. Quy trình & Công thức cốt lõi
- **Định nghĩa tích vô hướng (theo góc):**
  $$\vec{u} \cdot \vec{v} = |\vec{u}| \cdot |\vec{v}| \cdot \cos(\vec{u}, \vec{v})$$
  *(Chú ý: Tích vô hướng của hai vectơ là **một số thực**, không phải một vectơ!).*
- **Biểu thức tọa độ của tích vô hướng:** Với $\vec{u} = (x_1; y_1)$ và $\vec{v} = (x_2; y_2)$:
  $$\vec{u} \cdot \vec{v} = x_1 x_2 + y_1 y_2 \quad \text{(hoành nhân hoành + tung nhân tung)}$$
- **Hai ứng dụng quan trọng nhất:**
  1. **Điều kiện vuông góc:**
     $\vec{u} \perp \vec{v} \iff \vec{u} \cdot \vec{v} = 0 \iff x_1 x_2 + y_1 y_2 = 0$.
  3. **Tính góc giữa hai vectơ:**
     $$\cos(\vec{u}, \vec{v}) = \frac{\vec{u} \cdot \vec{v}}{|\vec{u}| \cdot |\vec{v}|} = \frac{x_1 x_2 + y_1 y_2}{\sqrt{x_1^2 + y_1^2} \cdot \sqrt{x_2^2 + y_2^2}}$$

### 2. Ba "cái bẫy" hay mất điểm
1. **Xác định sai góc giữa hai vectơ khi chưa đưa về chung điểm đầu:** Trong tam giác $ABC$ đều cạnh $a$, góc $(\overrightarrow{AB}, \overrightarrow{BC})$ **không** phải $60^\circ$ mà là góc bù $180^\circ - 60^\circ = 120^\circ$ (vì điểm ngọn $B$ của $\overrightarrow{AB}$ chạm điểm gốc $B$ của $\overrightarrow{BC}$!).
2. **Nhầm điều kiện vuông góc với điều kiện cùng phương:** Vuông góc là **tích thẳng cộng lại bằng $0$** ($x_1 x_2 + y_1 y_2 = 0$), còn cùng phương là **tích chéo bằng nhau** ($x_1 y_2 - x_2 y_1 = 0$).
3. **Tự ý gắn dấu giá trị tuyệt đối vào công thức góc giữa hai vectơ:** Góc giữa hai vectơ nằm trong đoạn $[0^\circ; 180^\circ]$ nên tích vô hướng âm thì $\cos(\vec{u}, \vec{v})$ **phải giữ nguyên dấu âm** để ra góc tù (khác với góc giữa hai đường thẳng!).

### 3. Bài tập tự luyện (Kỹ năng 03)
**Bài 3.1 (Bẫy góc giữa hai vectơ nối đuôi):** Cho tam giác đều $ABC$ cạnh bằng $6$. Tính tích vô hướng $\overrightarrow{AB} \cdot \overrightarrow{BC}$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 3.1</summary>

- Dựng vectơ $\overrightarrow{BD} = \overrightarrow{AB}$ để đưa về chung gốc $B$, khi đó góc $(\overrightarrow{AB}, \overrightarrow{BC}) = (\overrightarrow{BD}, \overrightarrow{BC}) = \widehat{DBC} = 180^\circ - 60^\circ = 120^\circ$.
- Áp dụng định nghĩa tích vô hướng:
  $$\overrightarrow{AB} \cdot \overrightarrow{BC} = AB \cdot BC \cdot \cos 120^\circ = 6 \cdot 6 \cdot \left(-\frac{1}{2}\right) = -18$$
- **Đáp số:** `-18` *(Bẫy: lấy nhầm góc $60^\circ$ sẽ ra sai thành `+18`).*

</details>

**Bài 3.2 (Tìm điểm thỏa mãn điều kiện vuông góc bằng tọa độ):** Trong mặt phẳng $Oxy$, cho hai điểm $A(2; 1)$ và $B(5; -1)$. Điểm $M(x; 0)$ nằm trên trục hoành $Ox$ sao cho tam giác $ABM$ vuông tại $A$. Tìm hoành độ $x$ của điểm $M$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 3.2</summary>

