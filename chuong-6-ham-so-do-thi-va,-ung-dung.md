# 📘 Chương VI: Hàm số, Đồ thị và Ứng dụng (Toán 10 - KNTT)

> **Cách tự ôn:** Luôn kiểm tra điều kiện xác định trước khi biến đổi, vẽ phác nhanh chiều bề lõm parabol theo dấu của $a$, thử lại nghiệm sau khi bình phương hai vế phương trình chứa căn và cẩn thận từng dấu `<` hay `<=`. Tự nháp trước khi bấm mở **Gợi ý & Đáp số**.

---

## 🔹 Kỹ năng 01: Hàm số, Tập xác định & Tính đơn điệu (Bài 15)

### 1. Quy trình chuẩn tìm tập xác định & xét chiều biến thiên
Cho hàm số $y = f(x)$ xác định trên tập $D$:
- **Bước 1 (Đặt điều kiện xác định):**
  + Biểu thức mẫu $\dfrac{A(x)}{B(x)}$ cần $B(x) \ne 0$.
  + Biểu thức căn bậc chẵn $\sqrt{A(x)}$ cần $A(x) \ge 0$.
  + Căn nằm ở mẫu $\dfrac{1}{\sqrt{A(x)}}$ cần $A(x) > 0$.
- **Bước 2 (Kết luận tập xác định $D$):** Giao tất cả các điều kiện (nếu hàm cho bởi nhiều công thức trên các khoảng khác nhau thì hợp các khoảng/nửa khoảng xác định lại).
- **Bước 3 (Xét đồng biến / nghịch biến trên khoảng $K \subset D$):**
  + **Đồng biến** trên $K$ (đồ thị đi **lên** từ trái sang phải): $\forall x_1, x_2 \in K,\; x_1 < x_2 \Rightarrow f(x_1) < f(x_2)$.
  + **Nghịch biến** trên $K$ (đồ thị đi **xuống** từ trái sang phải): $\forall x_1, x_2 \in K,\; x_1 < x_2 \Rightarrow f(x_1) > f(x_2)$.

### 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm điều kiện căn ở tử với căn ở mẫu:** Viết $\sqrt{A(x)}$ trên tử là $A(x) > 0$ sẽ làm mất giá trị làm cho $A(x) = 0$.
2. **Thay nhầm nhánh ở hàm số cho bởi nhiều công thức:** Khi tính $f(x_0)$, phải kiểm tra kỹ $x_0$ thuộc điều kiện nhánh nào (chú ý dấu `=` nằm ở nhánh nào).
3. **Kết luận hàm số đồng biến trên hợp hai khoảng rời nhau:** Nếu hàm số đồng biến trên $(-\infty; 1)$ và trên $(1; +\infty)$ thì **không được** viết "đồng biến trên $(-\infty; 1) \cup (1; +\infty)$" mà phải dùng chữ **"và"**.

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1 (Đếm số nguyên trong tập xác định):** Có bao nhiêu giá trị nguyên của $x$ thuộc đoạn $[-3; 5]$ nằm trong tập xác định của hàm số $y = \dfrac{\sqrt{x + 2}}{x^2 - 4x + 3}$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

- Điều kiện xác định của hàm số là:
  $$\begin{cases} x + 2 \ge 0 \\ x^2 - 4x + 3 \ne 0 \end{cases} \Leftrightarrow \begin{cases} x \ge -2 \\ x \ne 1,\; x \ne 3 \end{cases}$$
- Các số nguyên $x \in [-3; 5]$ thỏa mãn điều kiện trên là: $x \in \{-2; -1; 0; 2; 4; 5\}$.
- **Đáp số:** `6` *(Bẫy: đặt $x + 2 > 0$ sẽ bỏ sót $x = -2$, đếm nhầm ra `5`).*

</details>

**Bài 1.2 (Hàm số cho bởi nhiều công thức):** Cho hàm số $f(x) = \begin{cases} x^2 + 1 & \text{khi } x < 1 \\ 3x - 1 & \text{khi } x \ge 1 \end{cases}$. Tính giá trị biểu thức $P = f(1) + f(-2) + f(3)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- Với $x = 1$ (thỏa $x \ge 1$): dùng nhánh dưới $\Rightarrow f(1) = 3 \cdot 1 - 1 = 2$.
- Với $x = -2$ (thỏa $x < 1$): dùng nhánh trên $\Rightarrow f(-2) = (-2)^2 + 1 = 5$.
- Với $x = 3$ (thỏa $x \ge 1$): dùng nhánh dưới $\Rightarrow f(3) = 3 \cdot 3 - 1 = 8$.
- Vậy $P = 2 + 5 + 8 = 15$.
- **Đáp số:** `15` *(Bẫy: tính $f(1)$ bằng nhánh trên hoặc tính $(-2)^2 = -4$ đều ra sai).*

</details>

---

## 🔹 Kỹ năng 02: Hàm số bậc hai & Bài toán Parabol (Bài 16)

### 1. Quy trình khảo sát nhanh & tìm GTLN/GTNN (4 bước chuẩn)
Cho hàm số bậc hai $y = ax^2 + bx + c$ ($a \ne 0$):
- **Bước 1 (Tìm tọa độ đỉnh & trục đối xứng):**
  + Hoành độ đỉnh $x_I = -\dfrac{b}{2a}$, tung độ đỉnh $y_I = f(x_I) = -\dfrac{\Delta}{4a}$.
  + Trục đối xứng là đường thẳng $x = -\dfrac{b}{2a}$.
- **Bước 2 (Xác định chiều bề lõm & bảng biến thiên):**
  + Nếu $a > 0$: bề lõm quay **lên**, hàm nghịch biến trên $\left(-\infty; -\dfrac{b}{2a}\right)$ và đồng biến trên $\left(-\dfrac{b}{2a}; +\infty\right)$. Đạt GTNN là $y_I$.
  + Nếu $a < 0$: bề lõm quay **xuống**, hàm đồng biến trên $\left(-\infty; -\dfrac{b}{2a}\right)$ và nghịch biến trên $\left(-\dfrac{b}{2a}; +\infty\right)$. Đạt GTLN là $y_I$.
- **Bước 3 (Tìm GTLN/GTNN trên đoạn $[m; n]$):**
  + Kiểm tra xem $x_I$ có thuộc $[m; n]$ hay không.
  + Tính $f(m)$, $f(n)$ và $f(x_I)$ (nếu $x_I \in [m; n]$), sau đó so sánh để chọn số lớn nhất / nhỏ nhất.
- **Bước 4 (Mô hình hóa bài toán Parabol thực tế):** Chọn hệ trục tọa độ $Oxy$ sao cho đỉnh hoặc chân parabol nằm tại gốc/trục để lập phương trình $y = ax^2 + bx + c$ đơn giản nhất.

### 2. Ba "cái bẫy" hay mất điểm
1. **Tìm GTLN/GTNN trên đoạn $[m; n]$ mà chỉ thay hai đầu mút:** Quên kiểm tra xem hoành độ đỉnh $x_I = -\frac{b}{2a}$ có rơi vào trong đoạn $[m; n]$ hay không.
2. **Nhầm lẫn chiều biến thiên khi $a < 0$:** Quên rằng khi $a < 0$, parabol đi **lên** trước đỉnh rồi mới đi **xuống** sau đỉnh.
3. **Chọn sai tọa độ khi mô hình hóa bài toán thực tế:** Ví dụ cổng parabol rộng $6\text{ m}$ đối xứng qua $Oy$ thì hoành độ hai chân cổng là $x = -3$ và $x = 3$, nhiều bạn lại thay nhầm $x = 6$.

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1 (GTNN trên đoạn):** Tìm giá trị nhỏ nhất của hàm số $y = 2x^2 - 8x + 5$ trên đoạn $[0; 3]$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- Hoành độ đỉnh của parabol là $x_I = -\dfrac{-8}{2\cdot 2} = 2$. Nhận thấy $2 \in [0; 3]$.
- Tính giá trị hàm số tại đỉnh và hai đầu mút:
  + $y(0) = 5$
  + $y(2) = 2\cdot 2^2 - 8\cdot 2 + 5 = -3$
  + $y(3) = 2\cdot 3^2 - 8\cdot 3 + 5 = -1$
- So sánh ba giá trị $5;\; -3;\; -1$, giá trị nhỏ nhất là $-3$.
- **Đáp số:** `-3` *(Bẫy: chỉ tính $y(0) = 5$ và $y(3) = -1$ rồi kết luận nhầm là `-1`).*

</details>

**Bài 2.2 (Bài toán Cổng Parabol thực tế):** Một cổng chào có dạng hình parabol chiều cao $4{,}5\text{ m}$ và bề rộng chân cổng là $6\text{ m}$. Người ta đặt một khung chữ nhật trang trí sát mặt đất, hai đỉnh trên chạm vào vòm parabol và bề rộng khung là $2\text{ m}$ (đặt chính giữa cổng). Tính chiều cao tối đa của khung chữ nhật đó (đơn vị: mét).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- Chọn hệ trục tọa độ $Oxy$ sao cho mặt đất là trục $Ox$, trục đối xứng của cổng là trục $Oy$. Khi đó đỉnh parabol là $I(0; 4{,}5)$ và hai chân cổng là $(-3; 0)$, $(3; 0)$.
- Vì parabol có trục đối xứng là $Oy$ ($x_I = 0$) nên phương trình có dạng $y = ax^2 + 4{,}5$.
- Parabol đi qua điểm $(3; 0)$ nên: $a \cdot 3^2 + 4{,}5 = 0 \Leftrightarrow a = -0{,}5 \Rightarrow y = -0{,}5x^2 + 4{,}5$.
- Khung chữ nhật rộng $2\text{ m}$ đặt chính giữa cổng nên hai cạnh bên nằm tại $x = -1$ và $x = 1$.
- Chiều cao tối đa của khung chính là tung độ trên parabol tại $x = 1$:
  $$y(1) = -0{,}5 \cdot 1^2 + 4{,}5 = 4\text{ (m)}$$
- **Đáp số:** `4` *(Bẫy: lấy bề rộng cổng là $x = 6$ hoặc bề rộng khung là $x = 2$ thay vì chia đôi khoảng đối xứng).*

</details>

---

## 🔹 Kỹ năng 03: Dấu của tam thức bậc hai & Bất phương trình bậc hai (Bài 17)

### 1. Quy trình xét dấu & giải BPT bậc hai (3 bước chuẩn)
Cho tam thức bậc hai $f(x) = ax^2 + bx + c$ ($a \ne 0$) và $\Delta = b^2 - 4ac$:
- **Bước 1 (Tính $\Delta$ và tìm nghiệm):**
  + $\Delta < 0$: $f(x)$ **luôn cùng dấu với $a$** với mọi $x \in \mathbb{R}$.
  + $\Delta = 0$: $f(x)$ **luôn cùng dấu với $a$** với mọi $x \ne -\frac{b}{2a}$ (và bằng $0$ tại $x = -\frac{b}{2a}$).
  + $\Delta > 0$: $f(x)$ có hai nghiệm $x_1 < x_2$. Áp dụng quy tắc **"Trong trái – Ngoài cùng"**: trong khoảng $(x_1; x_2)$ thì **trái dấu với $a$**; ngoài đoạn $[x_1; x_2]$ thì **cùng dấu với $a$**.
- **Bước 2 (Đọc tập nghiệm bất phương trình):** Đối chiếu dấu cần tìm (`>`, `>=`, `<`, `<=`) với bảng xét dấu để lấy khoảng (ngoặc tròn) hay đoạn (ngoặc vuông).
- **Bước 3 (Bài toán tham số "nghiệm đúng với mọi $x \in \mathbb{R}$"):**
  + Luôn kiểm tra trường hợp **$a = 0$** trước (nếu hệ số $a$ chứa tham số $m$).
  + Với $a \ne 0$:
    - $ax^2 + bx + c > 0,\; \forall x \in \mathbb{R} \Leftrightarrow \begin{cases} a > 0 \\ \Delta < 0 \end{cases}$
    - $ax^2 + bx + c \ge 0,\; \forall x \in \mathbb{R} \Leftrightarrow \begin{cases} a > 0 \\ \Delta \le 0 \end{cases}$
    - (Đổi chiều $a < 0$ tương ứng cho dấu `< 0` và `<= 0`, **giữ nguyên chiều của $\Delta$**!).

### 2. Ba "cái bẫy" hay mất điểm
1. **Quên xét trường hợp $a = 0$ trong bài toán tham số:** Khi đề cho biểu thức dạng $(m - 1)x^2 + \dots$ mà không ghi "tam thức bậc hai", bỏ qua $m = 1$ sẽ mất nghiệm.
2. **Đảo nhầm chiều $\Delta$ khi giải $f(x) < 0,\; \forall x \in \mathbb{R}$:** Viết nhầm thành $a < 0$ và $\Delta > 0$ (đúng phải là **$\Delta < 0$** để tam thức không có nghiệm cắt trục hoành!).
3. **Nhầm lẫn dấu `>` và `>=` khi đếm nghiệm nguyên hoặc xét $\Delta \le 0$:** Dấu chặt (`> 0`, `< 0`) không lấy các đầu mút nghiệm và yêu cầu $\Delta < 0$.

### 3. Bài tập tự luyện (Kỹ năng 03)
**Bài 3.1 (Đếm nghiệm nguyên BPT bậc hai):** Có bao nhiêu giá trị nguyên của $x$ thỏa mãn bất phương trình $-x^2 + 4x + 5 > 0$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 3.1</summary>

- Tam thức $f(x) = -x^2 + 4x + 5$ có $a = -1 < 0$ và hai nghiệm là $x_1 = -1$, $x_2 = 5$.
- Theo quy tắc "Trong trái – Ngoài cùng", $f(x) > 0$ (trái dấu với $a = -1$) khi $x$ nằm trong khoảng hai nghiệm:
  $$-1 < x < 5$$
- Các giá trị nguyên thỏa mãn là $x \in \{0; 1; 2; 3; 4\}$.
- **Đáp số:** `5` *(Bẫy: đếm cả $-1$ và $5$ sẽ ra sai thành `7`; hoặc quên $a < 0$ mà lấy ngoài khoảng).*

</details>

**Bài 3.2 (Tham số để BPT đúng với mọi $x \in \mathbb{R}$):** Có bao nhiêu giá trị nguyên của tham số $m$ để bất phương trình $(m - 1)x^2 + 2(m - 1)x + 3 > 0$ nghiệm đúng với mọi $x \in \mathbb{R}$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 3.2</summary>

- **Trường hợp 1 ($a = 0$):** $m - 1 = 0 \Leftrightarrow m = 1$. Bất phương trình trở thành $0x^2 + 0x + 3 > 0 \Leftrightarrow 3 > 0$ (luôn đúng $\forall x \in \mathbb{R}$). Vậy nhận $m = 1$.
- **Trường hợp 2 ($a \ne 0$):** $m \ne 1$. Bất phương trình đúng với mọi $x \in \mathbb{R}$ khi và chỉ khi:
  $$\begin{cases} a = m - 1 > 0 \\ \Delta' = (m - 1)^2 - 3(m - 1) < 0 \end{cases} \Leftrightarrow \begin{cases} m > 1 \\ (m - 1)(m - 4) < 0 \end{cases} \Leftrightarrow 1 < m < 4$$
  Suy ra $m \in \{2; 3\}$ (vì $m \in \mathbb{Z}$).
- Kết hợp cả hai trường hợp, ta có $m \in \{1; 2; 3\}$.
- **Đáp số:** `3` *(Bẫy: quên xét $m = 1$ sẽ ra `2`; dùng nhầm $\Delta' \le 0$ sẽ lấy thêm $m = 4$ và ra `4`).*

</details>

---

## 🔹 Kỹ năng 04: Phương trình quy về phương trình bậc hai (Bài 18)

### 1. Quy trình giải 2 dạng phương trình chứa căn (chuẩn SGK KNTT)
Chương trình Toán 10 KNTT xử lý hai dạng cơ bản bằng cách **biến đổi hệ quả rồi thử lại nghiệm**:
- **Dạng 1: $\sqrt{ax^2 + bx + c} = \sqrt{dx^2 + ex + f}$**
  + **Bước 1:** Bình phương hai vế để khử căn: $ax^2 + bx + c = dx^2 + ex + f$.
  + **Bước 2:** Thu gọn và giải phương trình bậc hai (hoặc bậc nhất) nhận được.
  + **Bước 3 (Bắt buộc):** **Thử lại** trực tiếp các giá trị $x$ vừa tìm được vào phương trình ban đầu xem hai vế có xác định ($\ge 0$) và bằng nhau không $\rightarrow$ kết luận nghiệm.
- **Dạng 2: $\sqrt{ax^2 + bx + c} = dx + e$**
  + **Bước 1:** Bình phương hai vế: $ax^2 + bx + c = (dx + e)^2$.
  + **Bước 2:** Thu gọn và giải phương trình bậc hai nhận được.
  + **Bước 3 (Bắt buộc):** **Thử lại** trực tiếp từng nghiệm vừa tìm được vào phương trình ban đầu (để loại nghiệm làm cho $dx + e < 0$).

### 2. Ba "cái bẫy" hay mất điểm
1. **Quên thử lại nghiệm sau khi bình phương hai vế:** Đây là lỗi phổ biến nhất, dẫn tới nhận cả **nghiệm ngoại lai** (làm biểu thức dưới căn âm ở Dạng 1, hoặc làm vế phải âm ở Dạng 2).
2. **Khai triển sai hằng đẳng thức $(dx + e)^2$:** Quên $2de x$ (chỉ viết thành $d^2x^2 + e^2$) hoặc sai dấu khi $e < 0$.
3. **Chỉ kiểm tra điều kiện trong căn $\ge 0$ mà quên kiểm tra vế phải $\ge 0$ ở Dạng 2:** Có những nghiệm thay vào làm biểu thức dưới căn dương nhưng lại làm $dx + e < 0$ (ví dụ $\sqrt{1} = -1$ là vô lý!). Cách an toàn nhất là **thay thẳng vào hai vế phương trình gốc**.

### 3. Bài tập tự luyện (Kỹ năng 04)
**Bài 4.1 (Dạng $\sqrt{f(x)} = \sqrt{g(x)}$):** Tìm tổng các nghiệm của phương trình $\sqrt{2x^2 - 12x + 12} = \sqrt{x^2 - 3x - 2}$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 4.1</summary>

- Bình phương hai vế của phương trình, ta được:
  $$2x^2 - 12x + 12 = x^2 - 3x - 2 \Leftrightarrow x^2 - 9x + 14 = 0 \Leftrightarrow x = 2 \text{ hoặc } x = 7$$
- Thử lại lần lượt vào phương trình ban đầu:
  + Với $x = 2$: $2\cdot 2^2 - 12\cdot 2 + 12 = -4 < 0$ (biểu thức trong căn âm, không xác định) $\Rightarrow$ **loại** $x = 2$.
  + Với $x = 7$: vế trái $= \sqrt{2\cdot 7^2 - 12\cdot 7 + 12} = \sqrt{26}$; vế phải $= \sqrt{7^2 - 3\cdot 7 - 2} = \sqrt{26}$ $\Rightarrow$ **nhận** $x = 7$.
- Phương trình có nghiệm duy nhất $x = 7$, nên tổng các nghiệm bằng $7$.
- **Đáp số:** `7` *(Bẫy: quên thử lại sẽ lấy $2 + 7 = 9$).*

</details>

**Bài 4.2 (Dạng $\sqrt{f(x)} = g(x)$):** Tìm nghiệm của phương trình $\sqrt{2x^2 - 11x + 10} = x - 2$. *(Nếu có nhiều nghiệm, ghi tổng các nghiệm).*

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 4.2</summary>

- Bình phương hai vế của phương trình, ta được:
  $$2x^2 - 11x + 10 = (x - 2)^2 \Leftrightarrow 2x^2 - 11x + 10 = x^2 - 4x + 4 \Leftrightarrow x^2 - 7x + 6 = 0 \Leftrightarrow x = 1 \text{ hoặc } x = 6$$
- Thử lại lần lượt vào phương trình ban đầu:
  + Với $x = 1$: vế trái $= \sqrt{2 - 11 + 10} = \sqrt{1} = 1$, còn vế phải $= 1 - 2 = -1$ ($1 \ne -1$, vô lý) $\Rightarrow$ **loại** $x = 1$.
  + Với $x = 6$: vế trái $= \sqrt{2\cdot 36 - 11\cdot 6 + 10} = \sqrt{16} = 4$, vế phải $= 6 - 2 = 4$ (thỏa mãn) $\Rightarrow$ **nhận** $x = 6$.
- **Đáp số:** `6` *(Bẫy: chỉ kiểm tra $2x^2 - 11x + 10 \ge 0$ thấy tại $x = 1$ cho kết quả $1 > 0$ nên lấy nhầm cả $x = 1$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho cả Chương VI (Copy dán vào ChatGPT / Gemini)
Nếu bị kẹt ở bất kỳ bài nào thuộc Chương VI, bấm **Copy** khung dưới đây dán vào AI kèm đề bài và bước nháp của em:

```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Chương VI (Hàm số, Hàm số bậc hai, Dấu tam thức bậc hai, Phương trình chứa căn - Sách Kết nối tri thức).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi đề bài và phần bài làm nháp của tôi, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi các lỗi đặc trưng của chương: đặt thiếu điều kiện xác định (căn/mẫu), quên kiểm tra hoành độ đỉnh x_I khi tìm GTLN/GTNN trên đoạn, quên xét trường hợp a = 0 hoặc đảo nhầm chiều Delta, hoặc quên thử lại nghiệm khi bình phương hai vế. Chỉ ra lỗi sai đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng, hãy ra thêm 1 bài toán mới cùng dạng (ưu tiên bài toán thực tế Parabol hoặc bài có nghiệm ngoại lai) để tôi tự luyện lại.
```
