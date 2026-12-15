# 📗 Chương III: Hệ thức lượng trong tam giác (Toán 10)

> **Cách tự ôn:** Chuyển máy tính sang chế độ **Độ (`D`)** trước khi bấm lượng giác, phân biệt rõ dấu **trừ (`-`)** trong định lí Côsin khi tính cạnh với dấu **cộng (`+`)** khi tính góc, và luôn chọn công thức diện tích khớp nhất với dữ kiện đề bài. Tự nháp trước khi bấm mở **Gợi ý & Đáp số**.

---

## 🔹 Kỹ năng 01: Giá trị lượng giác của góc từ 0° đến 180° (Bài 5)

### 1. Quy trình & Công thức cốt lõi
Cho góc $\alpha$ (0° ≤ α ≤ 180°) có điểm biểu diễn M(x₀; y₀) trên nửa đường tròn đơn vị:
- **Định nghĩa:** $\sin\alpha = y_0$; $\cos\alpha = x_0$; $\tan\alpha = \frac{y_0}{x_0}$ $(α ≠ 90°)$; $\cot\alpha = \frac{x_0}{y_0}$ $(0° < α < 180°)$.
- **Quy tắc dấu góc tù $(90° < α < 180°)$:**
  + $\sin\alpha > 0$ (luôn dương với mọi góc trong tam giác!).
  + $\cos\alpha < 0$, $\tan\alpha < 0$, $\cot\alpha < 0$ (đều mang dấu **âm**!).
- **Hai góc bù nhau (α và $180° - α$):**
  $$\sin(180^\circ - \alpha) = \sin\alpha \quad \Big\vert{} \quad \cos(180^\circ - \alpha) = -\cos\alpha \quad \Big\vert{} \quad \tan(180^\circ - \alpha) = -\tan\alpha$$
- **Hệ thức lượng giác cơ bản:**
  $$\sin^2\alpha + \cos^2\alpha = 1 \quad \Big\vert{} \quad 1 + \tan^2\alpha = \frac{1}{\cos^2\alpha} \quad \Big\vert{} \quad 1 + \cot^2\alpha = \frac{1}{\sin^2\alpha} \quad \Big\vert{} \quad \tan\alpha \cdot \cot\alpha = 1$$

### 2. Ba "cái bẫy" hay mất điểm
1. **Quên lấy dấu âm khi khai căn $\cos\alpha$ ở góc tù:** Đề cho $90° < α < 180°$ và $\sin\alpha = \frac{3}{5}$, tính $\cos\alpha = \pm\sqrt{1 - \sin^2\alpha}$ nhưng quên loại dấu `+` (đúng phải là $\cos\alpha = -\frac{4}{5}$).
2. **Nhầm công thức góc bù $\cos(180^\circ - \alpha) = \cos\alpha$:** Trong tam giác $ABC$, ta có $A + B = 180° - C$ nên $\cos(A + B) = -\cos C$ (nhiều em quên dấu trừ!).
3. **Bấm máy tính sai chế độ góc:** Đề cho góc đơn vị độ ($120°$, $135°$) nhưng máy tính đang để chữ **`R` (Radian)** dẫn đến ra số thập phân sai hoàn toàn.

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1 (Tính giá trị biểu thức khi biết $\sin\alpha$ ở góc tù):** Cho góc α thỏa mãn $90° < α < 180°$ và $\sin\alpha = \frac{4}{5}$. Tính giá trị biểu thức $P = 5\cos\alpha + 3\tan\alpha$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

- Ta có $$\cos^2\alpha = 1 - \sin^2\alpha = 1 - \left(\frac{4}{5}\right)^2 = \frac{9}{25} \Rightarrow \cos\alpha = \pm\frac{3}{5}$$.
- Vì $90° < α < 180°$ nên $\cos\alpha < 0 \Rightarrow \cos\alpha = -\frac{3}{5}$.
- Suy ra $\tan\alpha = \frac{\sin\alpha}{\cos\alpha} = \frac{4/5}{-3/5} = -\frac{4}{3}$.
- Thay vào biểu thức: $$P = 5\cdot\left(-\frac{3}{5}\right) + 3\cdot\left(-\frac{4}{3}\right) = -3 - 4 = -7$$.
- **Đáp số:** `-7` *(Bẫy: lấy nhầm $\cos\alpha = +\frac{3}{5}$ sẽ ra sai thành `7`).*

</details>

**Bài 1.2 (Rút gọn biểu thức góc bù trong tam giác):** Cho tam giác ABC. Tính giá trị của biểu thức $T = \sin A \cdot \cos(B + C) + \cos A \cdot \sin(B + C) + 2\cos 60^\circ$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- Trong tam giác $ABC$, ta có $B + C = 180° - A$.
- Áp dụng công thức hai góc bù nhau: $\cos(B + C) = \cos(180^\circ - A) = -\cos A\) và \(\sin(B + C) = \sin(180^\circ - A) = \sin A$.
- Thay vào T:
  $$T = \sin A \cdot (-\cos A) + \cos A \cdot \sin A + 2 \cdot \frac{1}{2} = -\sin A\cos A + \sin A\cos A + 1 = 1$$
- **Đáp số:** `1` *(Bẫy: nhầm $\cos(180^\circ - A) = +\cos A$ làm biểu thức không triệt tiêu được).*

</details>

---

## 🔹 Kỹ năng 02: Định lí Côsin, Định lí Sin & Diện tích tam giác (Bài 6)

### 1. Bộ công thức giải tam giác chuẩn
Trong tam giác $ABC$ có $BC = a$, $AC = b$, $AB = c$, nửa chu vi $p = \frac{a+b+c}{2}$, bán kính đường tròn ngoại tiếp $R$, nội tiếp $r$:
- **Định lí Côsin** *(dùng khi biết **2 cạnh + 1 góc xen giữa**, hoặc biết **3 cạnh**)*:
  $$a^2 = b^2 + c^2 - 2bc\cos A \quad \Longleftrightarrow \quad \cos A = \frac{b^2 + c^2 - a^2}{2bc}$$
- **Định lí Sin** *(dùng khi biết **1 cạnh + 2 góc**, hoặc liên quan đến bán kính ngoại tiếp **R**)*:
  $$\frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C} = 2R$$
- **5 công thức tính Diện tích tam giác S** *(chọn công thức khớp dữ kiện nhất)*:
  1. $S = \frac{1}{2}a h_a = \frac{1}{2}b h_b = \frac{1}{2}c h_c$ *(biết đáy và đường cao)*
  2. $S = \frac{1}{2}bc\sin A = \frac{1}{2}ac\sin B = \frac{1}{2}ab\sin C$ *(biết 2 cạnh và góc xen giữa)*
  3. $S = \frac{abc}{4R}$ *(biết 3 cạnh và bán kính ngoại tiếp $R$)*
  4. $S = p ⋅ r$ *(biết 3 cạnh và bán kính nội tiếp $r$)*
  5. **Công thức Heron:** $S = \sqrt{p(p-a)(p-b)(p-c)}$ *(biết độ dài 3 cạnh $a, b, c$)*

### 2. Ba "cái bẫy" hay mất điểm
1. **Quên khai căn bậc hai khi tính cạnh từ Định lí Côsin:** Tính xong $a² = 49$ nhưng vội vàng ghi luôn $a = 49$ (đúng phải là $a = \sqrt{49} = 7$).
2. **Nhầm lẫn 2R thành R trong Định lí Sin:** Viết $\frac{a}{\sin A} = R$ thay vì $2R$, dẫn đến tính bán kính đường tròn ngoại tiếp bị gấp đôi kết quả thật.
3. **Nhầm nửa chu vi $p$ thành chu vi $2p$ trong công thức Heron và $S = p⋅ r$:** Quên chia đôi tổng ba cạnh ($p = \frac{a+b+c}{2}$) trước khi thay vào căn thức.

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1 (Định lí Côsin & Diện tích):** Cho tam giác ABC có $AB = 5$, $AC = 8$ và góc $Â = 60°$. Tính độ dài cạnh $BC$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- Kí hiệu $c = AB = 5$, $b = AC = 8$, cần tìm $a = BC$.
- Áp dụng định lí Côsin tại đỉnh $A$:
  $$a^2 = b^2 + c^2 - 2bc\cos A = 8^2 + 5^2 - 2\cdot 8\cdot 5\cdot \cos 60^\circ = 64 + 25 - 80\cdot \frac{1}{2} = 89 - 40 = 49$$
- Suy ra $BC = a = \sqrt{49} = 7$.
- **Đáp số:** `7` *(Bẫy: quên khai căn bậc hai ghi `49` hoặc để máy tính chế độ Radian).*

</details>

**Bài 2.2 (Công thức Heron & Bán kính nội tiếp r):** Cho tam giác ABC có độ dài ba cạnh là $a = 13$, $b = 14$, $c = 15$. Tính bán kính $r$ của đường tròn nội tiếp tam giác $ABC$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- Tính nửa chu vi tam giác: $p = \frac{a + b + c}{2} = \frac{13 + 14 + 15}{2} = 21$.
- Áp dụng công thức Heron tính diện tích tam giác $ABC$:
  $$S = \sqrt{p(p-a)(p-b)(p-c)} = \sqrt{21 \cdot (21-13) \cdot (21-14) \cdot (21-15)} = \sqrt{21 \cdot 8 \cdot 7 \cdot 6} = \sqrt{7056} = 84$$
- Từ công thức $S = p \cdot r \Rightarrow r = \frac{S}{p} = \frac{84}{21} = 4$.
- **Đáp số:** `4` *(Bẫy: quên chia 2 khi tính $p$ lấy $p = 42$ sẽ ra sai toàn bộ).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho cả Chương III (Copy dán vào ChatGPT / Gemini)
Nếu bị kẹt ở bất kỳ bài nào thuộc Chương III, bấm **Copy** khung dưới đây dán vào AI kèm đề bài và bước nháp của em:

```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Chương III (Hệ thức lượng trong tam giác).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi đề bài và phần bài làm nháp của tôi, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi đã chọn đúng định lí (Sin hay Côsin) chưa, có quên dấu âm với góc tù không, có quên khai căn cạnh hoặc quên chia 2 ở nửa chu vi p không. Chỉ ra lỗi sai đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi tính đúng, hãy ra thêm 1 bài toán thực tế đo khoảng cách/chiều cao mới để tôi tự luyện lại.
```
