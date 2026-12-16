# 📗 Chương III: Hệ thức lượng trong tam giác (Toán 10)

> **Cách tự ôn:** Chú ý dấu của $\cos\alpha, \tan\alpha$ khi $\alpha$ là góc tù ($90^\circ < \alpha < 180^\circ$), kiểm tra máy tính đang để chế độ **Độ (`D`)**, và chọn đúng công thức Côsin/Sin/Diện tích. Tự nháp trước khi bấm mở **Gợi ý & Đáp số**.

---

## 🔹 Kỹ năng 01: Giá trị lượng giác của góc từ $0^\circ$ đến $180^\circ$ (Bài 5)

### 1. Quy tắc dấu & Công thức cần nhớ
- **Xét dấu theo góc $\alpha \in (0^\circ; 180^\circ)$:**
  + $\sin\alpha$ **luôn dương** ($\sin\alpha > 0$ với mọi $0^\circ < \alpha < 180^\circ$).
  + Nếu $\alpha$ **nhọn** ($0^\circ < \alpha < 90^\circ$): $\cos\alpha > 0,\; \tan\alpha > 0,\; \cot\alpha > 0$.
  + Nếu $\alpha$ **tù** ($90^\circ < \alpha < 180^\circ$): $\cos\alpha < 0,\; \tan\alpha < 0,\; \cot\alpha < 0$.
- **Góc bù nhau:** $\sin(180^\circ - \alpha) = \sin\alpha \quad | \quad \cos(180^\circ - \alpha) = -\cos\alpha$.
- **Góc phụ nhau:** $\sin(90^\circ - \alpha) = \cos\alpha$.
- **Hệ thức cơ bản:** $\sin^2\alpha + \cos^2\alpha = 1$; $\quad 1 + \tan^2\alpha = \dfrac{1}{\cos^2\alpha}$ ($\alpha \ne 90^\circ$).

### 2. Ba "cái bẫy" hay mất điểm
1. **Quên lấy dấu âm khi $\alpha$ là góc tù:** Biết $\sin\alpha = \dfrac{3}{5}$ và $90^\circ < \alpha < 180^\circ$, khi khai căn $\cos\alpha = \pm\sqrt{1 - \sin^2\alpha}$ lại lấy dấu `+` là sai toàn bộ bài!
2. **Nhầm công thức góc bù với góc phụ:** Nhớ sai thành $\cos(180^\circ - \alpha) = \cos\alpha$ (quên dấu trừ!).
3. **Để máy tính ở chế độ `Radian (R)` khi bấm góc độ.**

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1 (Bẫy góc tù):** Cho góc $\alpha$ thỏa mãn $90^\circ < \alpha < 180^\circ$ và $\sin\alpha = \frac{3}{5}$. Tính giá trị biểu thức $P = 2\cos\alpha + 3\tan\alpha$ (viết kết quả dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

- Vì $90^\circ < \alpha < 180^\circ$ nên $\cos\alpha < 0$.
- Ta có $\cos\alpha = -\sqrt{1 - \sin^2\alpha} = -\sqrt{1 - \frac{9}{25}} = -\frac{4}{5}$, và $\tan\alpha = \frac{\sin\alpha}{\cos\alpha} = -\frac{3}{4}$.
- $P = 2\left(-\frac{4}{5}\right) + 3\left(-\frac{3}{4}\right) = -\frac{8}{5} - \frac{9}{4} = -\frac{77}{20} = -3{,}85$.
- **Đáp số:** `-3,85` *(Bẫy: quên dấu âm của góc tù sẽ ra sai thành `3,85`).*

</details>

**Bài 1.2 (Kết hợp bù nhau & phụ nhau):** Tính giá trị của biểu thức $A = \cos 35^\circ + \cos 145^\circ + \sin^2 20^\circ + \sin^2 70^\circ + \cos 120^\circ$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- Góc bù nhau: $\cos 145^\circ = -\cos 35^\circ \Rightarrow \cos 35^\circ + \cos 145^\circ = 0$.
- Góc phụ nhau: $\sin 70^\circ = \cos 20^\circ \Rightarrow \sin^2 20^\circ + \sin^2 70^\circ = \sin^2 20^\circ + \cos^2 20^\circ = 1$.
- $\cos 120^\circ = -0{,}5 \Rightarrow A = 0 + 1 - 0{,}5 = 0{,}5$.
- **Đáp số:** `0,5`

</details>

---

## 🔹 Kỹ năng 02: Định lí Côsin, Định lí Sin & Diện tích tam giác (Bài 6)

### 1. Bảng công thức cốt lõi cho $\triangle ABC$ (nửa chu vi $p = \frac{a+b+c}{2}$)
- **Định lí Côsin:** $a^2 = b^2 + c^2 - 2bc\cos A \quad \Leftrightarrow \quad \cos A = \frac{b^2 + c^2 - a^2}{2bc}$.
- **Định lí Sin:** $\frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C} = 2R$.
- **5 công thức Diện tích $S$:** $S = \frac{1}{2}ah_a = \frac{1}{2}bc\sin A = \frac{abc}{4R} = p\cdot r = \sqrt{p(p-a)(p-b)(p-c)}$.

### 2. Ba "cái bẫy" hay mất điểm
1. **Quên dấu trừ của $\cos A$ khi góc $A$ tù:** Ví dụ $\cos 120^\circ = -\frac{1}{2}$ nên $-2bc\cos 120^\circ$ đổi thành **$+bc$** (nhiều em vẫn trừ!).
2. **Quên lấy căn bậc hai ở kết quả $a^2$.**
3. **Nhầm $2R$ với $R$, hoặc nhầm chu vi với nửa chu vi $p = \frac{a+b+c}{2}$.**

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1 (Định lí Côsin & Bán kính nội tiếp $r$):** Cho tam giác $ABC$ có $AB = 5$, $AC = 8$ và $\widehat{BAC} = 60^\circ$. Tính bán kính $r$ của đường tròn nội tiếp tam giác $ABC$ (làm tròn đến hàng phần trăm).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- $BC^2 = 5^2 + 8^2 - 2\cdot 5\cdot 8\cdot \cos 60^\circ = 49 \Rightarrow BC = 7$.
- $S = \frac{1}{2}\cdot 5\cdot 8\cdot \sin 60^\circ = 10\sqrt{3}$; $\quad p = \frac{5 + 8 + 7}{2} = 10$.
- $r = \frac{S}{p} = \frac{10\sqrt{3}}{10} = \sqrt{3} \approx 1{,}732...$
- Làm tròn đến hàng phần trăm: **Đáp số:** `1,73`

</details>

**Bài 2.2 (Bài toán đo khoảng cách thực tế):** Để đo khoảng cách giữa hai điểm $B$ và $C$ ở hai bên bờ hồ, người ta chọn điểm $A$ trên bờ và đo được $AB = 60\text{ m}$, $AC = 100\text{ m}$, $\widehat{BAC} = 120^\circ$. Khoảng cách $BC$ bằng bao nhiêu mét?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- $BC^2 = 60^2 + 100^2 - 2\cdot 60\cdot 100\cdot \cos 120^\circ = 3600 + 10000 + 6000 = 19600 \Rightarrow BC = 140\text{ (m)}$.
- **Đáp số:** `140` *(Bẫy: quên dấu âm của $\cos 120^\circ$ sẽ ra sai thành `87,2`).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Chương III
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Chương III (Giá trị lượng giác 0-180 độ và Hệ thức lượng trong tam giác).
QUY TẮC: Không giải trọn vẹn hộ tôi. Khi tôi gửi bài nháp, kiểm tra giúp tôi: tôi có quên dấu âm của cos/tan khi góc tù không, có quên lấy căn ở công thức Côsin, nhầm 2R với R, hay nhầm nửa chu vi p với chu vi không. Chỉ ra lỗi sai đầu tiên và gợi ý 1 bước.
```
