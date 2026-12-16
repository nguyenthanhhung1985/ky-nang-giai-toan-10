# 📘 Chương VI: Hàm số, Đồ thị & Tam thức bậc hai (Toán 10)

> **Cách tự ôn:** Nhớ công thức đỉnh Parabol $x_I = -\dfrac{b}{2a}$, luôn **xét riêng trường hợp hệ số $a = 0$** khi gặp bài tam thức bậc hai chứa tham số, và **đặt điều kiện $g(x) \ge 0$** khi giải $\sqrt{f(x)} = g(x)$.

---

## 🔹 Kỹ năng 01: Hàm số bậc hai & Parabol thực tế (Bài 15 & 16)

### 1. Công thức chuẩn cho Parabol $(P): y = ax^2 + bx + c$ ($a \ne 0$)
- **Tọa độ đỉnh:** $I\left(-\dfrac{b}{2a};\; -\dfrac{\Delta}{4a}\right)$ (thay $x_I = -\dfrac{b}{2a}$ vào $y$ để tìm $y_I$ cho nhanh).
- **Trục đối xứng:** $x = -\dfrac{b}{2a}$.
- **Bài toán cổng / cầu vòm Parabol thực tế:** Đặt gốc $O$ tại **chính giữa chân cổng** trên mặt đất ($Ox$), trục $Oy$ đi qua đỉnh $\Rightarrow$ phương trình có dạng gọn $y = ax^2 + h$ (với $h$ là chiều cao cổng).

### 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm dấu hoành độ đỉnh:** Ghi $x_I = \dfrac{b}{2a}$ (quên dấu trừ!).
2. **Đặt nhầm tọa độ bề rộng cổng:** Cổng rộng $4\text{ m}$ đặt $O$ ở giữa thì hai chân cổng là $x = -2$ và $x = 2$ (không phải $x = 4$).
3. **Đảo chiều đồng biến/nghịch biến** khi $a < 0$ so với $a > 0$.

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1:** Cho parabol $(P): y = 2x^2 - 8x + 5$ có đỉnh $I(x_I; y_I)$. Tính tổng $x_I + y_I$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

- Hoành độ đỉnh: $x_I = -\dfrac{-8}{2\cdot 2} = 2$.
- Tung độ đỉnh: $y_I = 2\cdot 2^2 - 8\cdot 2 + 5 = 8 - 16 + 5 = -3$.
- Tổng $x_I + y_I = 2 + (-3) = -1$.
- **Đáp số:** `-1`

</details>

**Bài 1.2 (Cổng Parabol thực tế):** Một cổng chào có dạng hình parabol cao $4\text{ m}$ và bề rộng chân cổng trên mặt đất là $4\text{ m}$. Một chiếc xe tải có bề rộng $2\text{ m}$ đi chính giữa cổng. Hỏi chiều cao tối đa của xe tải để đi qua được cổng là bao nhiêu mét?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- Chọn hệ trục $Oxy$ sao cho mặt đất là $Ox$, $O$ ở chính giữa chân cổng. Khi đó đỉnh cổng là $(0; 4)$ và hai chân cổng là $(-2; 0),\; (2; 0)$.
- Phương trình parabol có dạng $y = ax^2 + 4$. Thay điểm $(2; 0)$: $4a + 4 = 0 \Leftrightarrow a = -1 \Rightarrow y = -x^2 + 4$.
- Xe tải rộng $2\text{ m}$ đi chính giữa nên hai mép xe ứng với $x = \pm 1$. Chiều cao cổng tại mép xe là $y(1) = -1^2 + 4 = 3\text{ (m)}$.
- **Đáp số:** `3`

</details>

---

## 🔹 Kỹ năng 02: Dấu Tam thức bậc hai & Phương trình chứa căn (Bài 17 & 18)

### 1. Quy tắc chuẩn
- **Định lí dấu Tam thức bậc hai $f(x) = ax^2 + bx + c$ ($a \ne 0$):**
  + $f(x) > 0,\; \forall x \in \mathbb{R} \Leftrightarrow \begin{cases} a > 0 \\ \Delta < 0 \end{cases}$ (nếu là $\ge 0$ thì $\Delta \le 0$).
  + $f(x) < 0,\; \forall x \in \mathbb{R} \Leftrightarrow \begin{cases} a < 0 \\ \Delta < 0 \end{cases}$ (nếu là $\le 0$ thì $\Delta \le 0$).
  + *(Nếu hệ số $a $ chứa tham số $m$, **LUÔN xét riêng trường hợp $a = 0$ trước**!).*
- **Phương trình $\sqrt{f(x)} = g(x)$:** Bình phương hai vế $\Rightarrow$ tìm được nghiệm $x$ xong **BẮT BUỘC thử lại** vào điều kiện $g(x) \ge 0$ và $f(x) \ge 0$ (hoặc thay thẳng vào phương trình gốc kiểm tra).

### 2. Ba "cái bẫy" hay mất điểm
1. **Quên xét trường hợp $a = 0$** trong bài toán $ax^2 + bx + c > 0,\; \forall x \in \mathbb{R}$.
2. **Đổi ngược chiều bất đẳng thức của $\Delta$:** Viết nhầm $\Delta > 0$ thay vì $\Delta < 0$ khi muốn tam thức vô nghiệm cùng dấu với $a$.
3. **Bình phương phương trình chứa căn mà quên thử lại điều kiện $g(x) \ge 0$**, nên nhận luôn nghiệm ngoại lai!

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1 (Bẫy hệ số $a = 0$):** Có bao nhiêu giá trị nguyên của tham số $m$ thuộc đoạn $[-5; 10]$ để bất phương trình $(m - 1)x^2 - 2(m - 1)x + 3 > 0$ nghiệm đúng với mọi $x \in \mathbb{R}$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- **TH1 ($m - 1 = 0 \Leftrightarrow m = 1$):** BPT trở thành $3 > 0$ (luôn đúng $\forall x \in \mathbb{R}$) $\Rightarrow$ **Nhận $m = 1$**.
- **TH2 ($m \ne 1$):** Yêu cầu bài toán $\Leftrightarrow \begin{cases} m - 1 > 0 \\ \Delta' = (m-1)^2 - 3(m-1) < 0 \end{cases} \Leftrightarrow \begin{cases} m > 1 \\ (m-1)(m-4) < 0 \end{cases} \Leftrightarrow 1 < m < 4$.
- Hợp cả hai trường hợp ta được $1 \le m < 4$. Vì $m \in \mathbb{Z}$ nên $m \in \{1; 2; 3\}$.
- **Đáp số:** `3` *(Bẫy: quên xét $m = 1$ sẽ chỉ đếm ra `2`).*

</details>

**Bài 2.2 (Bẫy nghiệm ngoại lai phương trình chứa căn):** Tính tổng các nghiệm của phương trình $\sqrt{2x^2 - 7x} = x - 2$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- Điều kiện vế phải: $x - 2 \ge 0 \Leftrightarrow x \ge 2$.
- Bình phương hai vế: $2x^2 - 7x = (x - 2)^2 \Leftrightarrow 2x^2 - 7x = x^2 - 4x + 4 \Leftrightarrow x^2 - 3x - 4 = 0 \Leftrightarrow x = 4$ hoặc $x = -1$.
- Đối chiếu điều kiện $x \ge 2$: nhận $x = 4$, **loại $x = -1$** (thử lại thấy $\sqrt{9} \ne -3$).
- **Đáp số:** `4` *(Bẫy: quên thử lại sẽ cộng $4 + (-1) = 3$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Chương VI
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Chương VI (Hàm số bậc hai, Dấu tam thức bậc hai & Phương trình quy về bậc hai).
QUY TẮC: Không giải ra đáp số hộ tôi. Khi tôi gửi bài nháp, kiểm tra xem tôi có quên dấu trừ ở -b/2a, quên xét riêng a = 0 khi tìm m, hay quên thử lại nghiệm ngoại lai của phương trình căn không. Chỉ ra lỗi đầu tiên và gợi ý 1 bước.
```
