# 📗 Chương VIII: Đại số tổ hợp (Toán 10)

> **Cách tự ôn:** Phân biệt dứt khoát khi nào dùng **Quy tắc cộng** (chia trường hợp rời nhau) vs **Quy tắc nhân** (các bước liên tiếp), khi nào dùng **Chỉnh hợp $A_n^k$** (có thứ tự) vs **Tổ hợp $C_n^k$** (không thứ tự), và chú ý **chữ số đầu $a_1 \ne 0$**.

---

## 🔹 Kỹ năng 01: Quy tắc đếm, Hoán vị – Chỉnh hợp – Tổ hợp (Bài 23 & 24)

### 1. Quy trình chọn đúng công thức
- **Hoán vị ($P_n = n!$):** Sắp xếp **tất cả** $n$ phần tử vào $n$ vị trí (có thứ tự).
- **Chỉnh hợp ($A_n^k = \frac{n!}{(n-k)!}$):** Chọn $k$ phần tử từ $n$ phần tử và **có sắp xếp thứ tự / phân biệt chức vụ** (lập số, xếp hàng, chọn lớp trưởng – lớp phó).
- **Tổ hợp ($C_n^k = \frac{n!}{k!(n-k)!}$):** Chọn $k$ phần tử từ $n$ phần tử và **không phân biệt thứ tự** (chọn ban đại diện, chọn bi cùng lúc, tạo tam giác/đoạn thẳng).

### 2. Ba "cái bẫy" hay mất điểm
1. **Lập số chẵn có chữ số $0$ nhưng không chia 2 trường hợp:** Nếu lập số có chữ số tận cùng bằng $0$ và tận cùng là số chẵn $\ne 0$, số cách chọn chữ số đứng đầu $a_1$ sẽ khác nhau $\rightarrow$ bắt buộc tách riêng trường hợp $a_n = 0$!
2. **Đếm trùng khi dùng kiểu "chọn trước 1 nữ rồi chọn bừa 2 bạn còn lại":** Với bài toán *"có ít nhất 1 nữ"*, cách làm an toàn nhất không bao giờ bị trùng là **lấy Tổng số cách trừ đi trường hợp Không có nữ nào** (hoặc chia rạch ròi từng trường hợp: $1$ nữ, $2$ nữ, $3$ nữ).
3. **Nhầm $A_n^k$ với $C_n^k$** (quên xem bài toán có phân biệt vai trò/vị trí hay không).

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1 (Bẫy chữ số $0$ ở số chẵn):** Từ các chữ số $0, 1, 2, 3, 4, 5$, có thể lập được bao nhiêu số tự nhiên **chẵn** gồm $3$ chữ số đôi một khác nhau?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

Gọi số cần lập là $\overline{abc}$ ($a \ne 0$, $c \in \{0; 2; 4\}$, $a,b,c$ đôi một khác nhau). Chia 2 trường hợp rời nhau:
- **TH1 ($c = 0$):** $c$ có $1$ cách; $a \ne 0$ nên $a$ có $5$ cách; $b$ có $4$ cách $\Rightarrow 1 \cdot 5 \cdot 4 = 20$ số.
- **TH2 ($c \in \{2; 4\}$):** $c$ có $2$ cách; $a \ne 0$ và $a \ne c$ nên $a$ có $4$ cách; $b$ có $4$ cách $\Rightarrow 2 \cdot 4 \cdot 4 = 32$ số.
- Tổng cộng: $20 + 32 = 52$ số.
- **Đáp số:** `52` *(Bẫy: không tách riêng $c = 0$ sẽ tính sai thành `48` hoặc `60`).*

</details>

**Bài 1.2 (Bẫy đếm trùng "ít nhất 1 nữ"):** Một tổ có $6$ học sinh nam và $4$ học sinh nữ. Giáo viên cần chọn $3$ học sinh đi thi văn nghệ sao cho **có ít nhất $1$ học sinh nữ**. Hỏi có bao nhiêu cách chọn?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- Tổng số cách chọn $3$ học sinh bất kỳ từ $10$ học sinh: $C_{10}^3 = 120$.
- Số cách chọn $3$ học sinh toàn nam ($0$ nữ): $C_6^3 = 20$.
- Số cách chọn thỏa mãn đề bài: $120 - 20 = 100$ cách.
- **Đáp số:** `100` *(Bẫy: chọn 1 nữ $C_4^1$ rồi chọn 2 bạn còn lại $C_9^2$ ra $144$ là bị đếm lặp).*

</details>

---

## 🔹 Kỹ năng 02: Nhị thức Newton (Bài 25 — Bậc 4 & Bậc 5)

### 1. Công thức chuẩn Toán 10 (Kết nối tri thức)
- $(a + b)^4 = a^4 + 4a^3b + 6a^2b^2 + 4ab^3 + b^4$.
- $(a + b)^5 = a^5 + 5a^4b + 10a^3b^2 + 10a^2b^3 + 5ab^4 + b^5$.
- **Số hạng tổng quát** (thứ $k + 1$) trong khai triển $(a + b)^n$: $T_{k+1} = C_n^k \cdot a^{n-k} \cdot b^k$ ($0 \le k \le n$).

### 2. Ba "cái bẫy" hay mất điểm
1. **Quên dấu âm của hạng tử $-b$:** Trong $(2x - 3)^5$, phải đặt $b = -3$ nên luôn viết $(-3)^k$ vào trong ngoặc.
2. **Quên nâng lũy thừa hệ số đi kèm $x$:** $(2x)^3 = 2^3 x^3 = 8x^3$ (nhiều em viết nhầm thành $2x^3$).
3. **Nhầm "Hệ số của $x^k$" với "Số hạng chứa $x^k$":** Nếu đề hỏi **hệ số** của $x^3$ thì chỉ điền con số đứng trước $x^3$ (không viết kèm $x^3$).

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1:** Tìm hệ số của $x^3$ trong khai triển biểu thức $(2x - 3)^5$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- Số hạng tổng quát: $C_5^k (2x)^{5-k} (-3)^k = C_5^k \cdot 2^{5-k} \cdot (-3)^k \cdot x^{5-k}$.
- Số hạng chứa $x^3$ ứng với $5 - k = 3 \Leftrightarrow k = 2$.
- Hệ số của $x^3$ là: $C_5^2 \cdot 2^3 \cdot (-3)^2 = 10 \cdot 8 \cdot 9 = 720$.
- **Đáp số:** `720`

</details>

**Bài 2.2 (Bẫy dấu âm & rút gọn lũy thừa phân thức):** Tìm hệ số của $x^2$ trong khai triển biểu thức $\left(x - \frac{2}{x}\right)^4$ (với $x \ne 0$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- Số hạng tổng quát: $C_4^k x^{4-k} \left(-\frac{2}{x}\right)^k = C_4^k (-2)^k x^{4 - 2k}$.
- Số hạng chứa $x^2$ ứng với $4 - 2k = 2 \Leftrightarrow k = 1$.
- Hệ số của $x^2$ là: $C_4^1 \cdot (-2)^1 = 4 \cdot (-2) = -8$.
- **Đáp số:** `-8` *(Bẫy: quên dấu trừ của $-2$ sẽ ra sai `8`).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Chương VIII
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Chương VIII (Quy tắc đếm, Hoán vị - Chỉnh hợp - Tổ hợp và Nhị thức Newton).
QUY TẮC: Không giải trọn vẹn hộ tôi. Khi tôi gửi bài nháp, kiểm tra giúp tôi: tôi có quên tách chữ số 0 ở số chẵn không, có dùng đúng chỉnh hợp vs tổ hợp không, và trong Nhị thức Newton tôi có quên dấu âm (-b)^k hoặc quên nâng lũy thừa hệ số trước x không. Chỉ ra lỗi đầu tiên và gợi ý 1 bước.
```
