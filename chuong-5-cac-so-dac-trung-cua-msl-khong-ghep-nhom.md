# 📗 Chương V: Các số đặc trưng của mẫu số liệu không ghép nhóm (Toán 10)

> **Cách tự ôn:** Luôn kiểm tra số chữ số thập phân trước khi làm tròn (làm tròn đến hàng **lớn hơn 1 bậc** so với độ chính xác $d$), **bắt buộc sắp xếp mẫu số liệu theo thứ tự không giảm** trước khi tìm Trung vị và Tứ phân vị, và nhớ bấm phím **`sx²` / `sx`** (mẫu số $n - 1$) trên máy tính cầm tay thay vì `σx²` / `σx`. Tự nháp trước khi bấm mở **Gợi ý & Đáp số**.

---

## 🔹 Kỹ năng 01: Số gần đúng & Sai số (Bài 12)

### 1. Quy trình & Công thức cốt lõi
Cho số đúng là $\overline{a}$ và số gần đúng là $a$:
- **Sai số tuyệt đối:** $\Delta_a = |\overline{a} - a|$.
  + Nếu $\Delta_a \le d$ thì $d$ gọi là **độ chính xác** của số gần đúng $a$, viết gọn là $\overline{a} = a \pm d$ (khi đó $a - d \le \overline{a} \le a + d$).
- **Sai số tương đối:** $\delta_a = \frac{\Delta_a}{|a|} \le \frac{d}{|a|}$ *(thường viết dưới dạng phần trăm `%`; $\delta_a$ càng nhỏ thì phép đo càng chính xác)*.
- **Quy tắc quy tròn số gần đúng $a$ khi biết độ chính xác $d$:**
  + **Bước 1:** Tìm hàng của chữ số khác $0$ đầu tiên bên trái của $d$.
  + **Bước 2:** Quy tròn số $a$ đến **hàng liền trước (hàng lớn hơn 1 bậc)** so với hàng vừa tìm được ở Bước 1.
  *(Ví dụ: $d = 0{,}004$ có chữ số khác $0$ đầu tiên ở hàng phần nghìn $\Rightarrow$ làm tròn $a$ đến hàng **phần trăm**; $d = 300$ có chữ số khác $0$ đầu tiên ở hàng trăm $\Rightarrow$ làm tròn $a$ đến hàng **nghìn**).*

### 2. Ba "cái bẫy" hay mất điểm
1. **Làm tròn trùng với hàng của độ chính xác $d$:** Thấy $d = 0{,}02$ (hàng phần trăm) lại làm tròn $a$ đến hàng phần trăm là **SAI** (đúng phải làm tròn đến hàng phần chục).
2. **So sánh sai số tuyệt đối $\Delta_a$ thay vì sai số tương đối $\delta_a$ khi đánh giá chất lượng hai phép đo:** Hai phép đo có độ lớn hoặc đơn vị khác nhau bắt buộc phải so sánh **sai số tương đối $\delta_a$**.
3. **Quên đổi độ chính xác $d$ về cùng đơn vị với số gần đúng $a$:** Ví dụ chiều dài $a = 15{,}36\text{ m}$ nhưng độ chính xác $d = 3\text{ cm} = 0{,}03\text{ m}$.

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1 (Quy tròn số gần đúng theo độ chính xác $d$):** Cho số gần đúng $a = 247583$ với độ chính xác $d = 300$. Hãy viết số quy tròn của số $a$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

- Độ chính xác $d = 300$ có chữ số khác $0$ đầu tiên bên trái nằm ở **hàng trăm**.
- Theo quy tắc, ta phải quy tròn số $a = 247583$ đến hàng liền trước đó là **hàng nghìn**.
- Chữ số hàng trăm của $a$ là $5 \ge 5$ nên làm tròn lên: $247583 \rightarrow 248000$.
- **Đáp số:** `248000` *(Bẫy: làm tròn nhầm đến hàng trăm thành `247600` là sai).*

</details>

**Bài 1.2 (Ước lượng sai số tương đối):** Một mảnh đất hình chữ nhật có chiều dài được đo là $\overline{a} = 25{,}4\text{ m} \pm 0{,}1\text{ m}$. Hãy ước lượng sai số tương đối tối đa của phép đo này theo đơn vị phần trăm *(làm tròn kết quả đến hàng phần trăm)*.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- Ta có số gần đúng $a = 25{,}4$ và độ chính xác $d = 0{,}1$.
- Sai số tương đối thỏa mãn:
  $$\delta_a \le \frac{d}{|a|} = \frac{0{,}1}{25{,}4} \approx 0{,}003937 \approx 0{,}39\%$$
- **Đáp số:** `0,39` *(Bẫy: quên nhân $100\%$ ghi `0,004` hoặc chia ngược $25{,}4 / 0{,}1$).*

</details>

---

## 🔹 Kỹ năng 02: Các số đặc trưng đo xu thế trung tâm (Bài 13)

### 1. Bộ công thức chuẩn (Theo SGK Kết nối tri thức)
Cho mẫu số liệu gồm $n$ giá trị $x_1, x_2, \dots, x_n$:
- **Số trung bình cộng ($\overline{x}$):**
  $$\overline{x} = \frac{x_1 + x_2 + \dots + x_n}{n} \quad \text{hoặc} \quad \overline{x} = \frac{n_1x_1 + n_2x_2 + \dots + n_kx_k}{n} \text{ (bảng tần số)}$$
- **Trung vị ($M_e$):**
  + **Bước 1 (Bắt buộc):** Sắp xếp $n$ số liệu theo thứ tự **không giảm**: $x_{(1)} \le x_{(2)} \le \dots \le x_{(n)}$.
  + **Bước 2:**
    - Nếu $n$ **lẻ** ($n = 2k + 1$): $M_e$ là số đứng chính giữa, tức là số thứ $k + 1$: $M_e = x_{(k+1)}$.
    - Nếu $n$ **chẵn** ($n = 2k$): $M_e$ là trung bình cộng của hai số đứng giữa: $M_e = \frac{x_{(k)} + x_{(k+1)}}{2}$.
- **Tứ phân vị ($Q_1, Q_2, Q_3$):**
  + $Q_2 = M_e$ (trung vị của cả mẫu số liệu).
  + $Q_1$ (tứ phân vị thứ nhất): là trung vị của **nửa số liệu bên trái $Q_2$** *(không bao gồm $Q_2$ nếu $n$ lẻ)*.
  + $Q_3$ (tứ phân vị thứ ba): là trung vị của **nửa số liệu bên phải $Q_2$** *(không bao gồm $Q_2$ nếu $n$ lẻ)*.
- **Mốt ($M_o$):** Là giá trị có **tần số xuất hiện lớn nhất** trong mẫu số liệu (một mẫu có thể có nhiều mốt).

### 2. Ba "cái bẫy" hay mất điểm
1. **Quên sắp xếp dãy số trước khi tìm Trung vị và Tứ phân vị:** Đề bài thường cho dãy số lộn xộn; nếu lấy ngay số ở giữa đề bài mà chưa xếp tăng dần sẽ sai hoàn toàn.
2. **Gộp cả $Q_2$ vào hai nửa trái/phải khi $n$ lẻ:** Khi $n = 9$, $Q_2$ là số thứ $5$ $\Rightarrow$ nửa trái chỉ gồm **4 số đầu** (từ số thứ 1 đến thứ 4), nửa phải chỉ gồm **4 số cuối** (từ số thứ 6 đến thứ 9).
3. **Chọn nhầm Số trung bình thay vì Trung vị khi mẫu có giá trị bất thường:** Khi mẫu có số liệu chênh lệch đột biến (ngoại lệ), phải dùng **Trung vị ($M_e$)** làm đại diện thay vì $\overline{x}$.

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1 (Tìm tứ phân vị khi cỡ mẫu $n$ lẻ):** Điểm kiểm tra của $9$ học sinh tổ 1 được ghi lại như sau: `7; 5; 8; 9; 6; 10; 8; 4; 7`. Tính tổng $Q_1 + Q_2 + Q_3$ của mẫu số liệu trên.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- **Bước 1:** Sắp xếp $9$ số liệu theo thứ tự không giảm: `4; 5; 6; 7; 7; 8; 8; 9; 10`.
- **Bước 2:** Vì $n = 9$ (lẻ) nên trung vị $Q_2$ là số đứng thứ $5$: $Q_2 = 7$.
- **Bước 3:** Nửa bên trái $Q_2$ gồm $4$ số `4; 5; 6; 7` $\Rightarrow Q_1 = \frac{5 + 6}{2} = 5{,}5$.
- **Bước 4:** Nửa bên phải $Q_2$ gồm $4$ số `8; 8; 9; 10` $\Rightarrow Q_3 = \frac{8 + 9}{2} = 8{,}5$.
- Tổng $Q_1 + Q_2 + Q_3 = 5{,}5 + 7 + 8{,}5 = 21$.
- **Đáp số:** `21` *(Bẫy: quên sắp xếp dãy số ban đầu hoặc tính cả số $7$ ở giữa vào hai nửa).*

</details>

**Bài 2.2 (Tìm số trung bình từ bảng tần số):** Số lỗi chính tả trong một bài kiểm tra của $20$ học sinh được thống kê như sau: có $4$ em mắc $0$ lỗi, $6$ em mắc $1$ lỗi, $5$ em mắc $2$ lỗi, $3$ em mắc $3$ lỗi và $2$ em mắc $4$ lỗi. Tính số lỗi trung bình của mỗi học sinh trong nhóm trên.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- Áp dụng công thức số trung bình cộng cho bảng tần số với $n = 20$:
  $$\overline{x} = \frac{0\cdot 4 + 1\cdot 6 + 2\cdot 5 + 3\cdot 3 + 4\cdot 2}{20} = \frac{0 + 6 + 10 + 9 + 8}{20} = \frac{33}{20} = 1{,}65$$
- **Đáp số:** `1,65`

</details>

---

## 🔹 Kỹ năng 03: Các số đặc trưng đo độ phân tán (Bài 14)

### 1. Quy trình & Công thức cốt lõi (Chuẩn SGK Kết nối tri thức)
- **Khoảng biến thiên ($R$):** $R = x_{\max} - x_{\min}$.
- **Khoảng tứ phân vị ($\Delta_Q$):** $\Delta_Q = Q_3 - Q_1$ *(đo độ phân tán của $50\%$ số liệu chính giữa, không bị ảnh hưởng bởi giá trị bất thường)*.
- **Quy tắc phát hiện giá trị bất thường (ngoại lệ):** Giá trị $x$ trong mẫu được coi là bất thường nếu:
  $$x < Q_1 - 1{,}5\Delta_Q \quad \text{hoặc} \quad x > Q_3 + 1{,}5\Delta_Q$$
- **Phương sai ($s^2$) & Độ lệch chuẩn ($s$) của mẫu số liệu (CHÚ Ý MẪU SỐ $n - 1$):**
  $$s^2 = \frac{1}{n - 1}\sum_{i=1}^{n}(x_i - \overline{x})^2 \quad \text{và} \quad s = \sqrt{s^2}$$
  *(Mẹo bấm máy Casio fx-580VN X / 880BTG: Vào chế độ Thống kê `Statistics` $\rightarrow$ `1-Variable` $\rightarrow$ nhập dữ liệu $\rightarrow$ đọc biến **`sx²`** cho phương sai và **`sx`** cho độ lệch chuẩn).*

### 2. Ba "cái bẫy" hay mất điểm (NẶNG NHẤT CHƯƠNG V!)
1. **Bấm nhầm `σx²` thay vì `sx²` trên máy tính bỏ túi:** SGK *Kết nối tri thức* định nghĩa phương sai mẫu chia cho **$n - 1$** (tương ứng ký hiệu **`sx²`** và **`sx`** trên Casio). Bấm nhầm sang `σx²` (chia cho $n$) sẽ sai ngay kết quả!
2. **Quên lấy căn bậc hai khi đề hỏi Độ lệch chuẩn ($s$):** Bấm ra phương sai $s^2 = 2{,}5$ nhưng ghi luôn `2,5` cho độ lệch chuẩn (đúng phải bấm $\sqrt{2{,}5} \approx 1{,}58$).
3. **Nhầm dấu `<, >` thành dấu bằng hoặc thay nhầm $Q_2$ vào công thức giá trị bất thường:** Phải là $x < Q_1 - 1{,}5\Delta_Q$ hoặc $x > Q_3 + 1{,}5\Delta_Q$ (không lấy dấu `=`).

### 3. Bài tập tự luyện (Kỹ năng 03)
**Bài 3.1 (Tính độ lệch chuẩn mẫu):** Mẫu số liệu ghi lại thời gian chạy $100\text{ m}$ (đơn vị: giây) của $5$ vận động viên là: `11,2; 11,5; 11,0; 11,8; 11,5`. Tính độ lệch chuẩn $s$ của mẫu số liệu trên *(làm tròn kết quả đến hàng phần trăm)*.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 3.1</summary>

- Tính số trung bình: $\overline{x} = \frac{11{,}2 + 11{,}5 + 11{,}0 + 11{,}8 + 11{,}5}{5} = \frac{57}{5} = 11{,}4$.
- Tính phương sai mẫu (chia cho $n - 1 = 4$):
  $$s^2 = \frac{(11{,}2 - 11{,}4)^2 + (11{,}5 - 11{,}4)^2 + (11{,}0 - 11{,}4)^2 + (11{,}8 - 11{,}4)^2 + (11{,}5 - 11{,}4)^2}{5 - 1} = \frac{0{,}38}{4} = 0{,}095$$
- Độ lệch chuẩn: $s = \sqrt{0{,}095} \approx 0{,}3082 \approx 0{,}31$.
- **Đáp số:** `0,31` *(Bẫy: chia cho $n = 5$ hoặc bấm nhầm `σx` trên máy tính sẽ ra sai thành `0,28`).*

</details>

**Bài 3.2 (Kiểm tra giá trị bất thường bằng $\Delta_Q$):** Một mẫu số liệu đã sắp xếp có $Q_1 = 20$ và $Q_3 = 28$. Theo quy tắc khoảng tứ phân vị, giá trị nhỏ nhất của một số nguyên $x$ nằm phía trên $Q_3$ để $x$ bị coi là **giá trị bất thường** là bao nhiêu?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 3.2</summary>

- Khoảng tứ phân vị: $\Delta_Q = Q_3 - Q_1 = 28 - 20 = 8$.
- Ngưỡng trên để xác định giá trị bất thường là: $Q_3 + 1{,}5\Delta_Q = 28 + 1{,}5 \cdot 8 = 40$.
- Giá trị $x$ nằm phía trên bị coi là bất thường khi $x > 40$.
- Vì $x$ là số nguyên nhỏ nhất thỏa mãn $x > 40$ nên $x = 41$.
- **Đáp số:** `41` *(Bẫy: lấy luôn dấu `=` chọn `40` là sai vì quy tắc yêu cầu lớn hơn hẳn $40$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho cả Chương V (Copy dán vào ChatGPT / Gemini)
Nếu bị kẹt ở bất kỳ bài nào thuộc Chương V, bấm **Copy** khung dưới đây dán vào AI kèm đề bài và bước nháp của em:

```text
