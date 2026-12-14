# 📗 Chương I: Mệnh đề và Tập hợp (Toán 10)

> **Cách tự ôn:** Chú ý kỹ dấu bằng (`=`), ngoặc tròn `(` vs ngoặc vuông `[`, và phân biệt kỹ phần giao – hợp – hiệu trên trục số. Tự giải trước khi bấm mở **Gợi ý & Đáp số**.

---

## 🔹 Kỹ năng 01: Mệnh đề, Phủ định & Ký hiệu $\forall, \exists$ (Bài 1)

### 1. Quy trình & Quy tắc chuẩn
- **Mệnh đề kéo theo $P \Rightarrow Q$:** Chỉ **SAI** khi **$P$ đúng và $Q$ sai**; các trường hợp còn lại đều đúng.
- **Lập mệnh đề phủ định (Đổi cả lượng từ lẫn tính chất):**
  + Phủ định của *"$\forall x \in X,\; P(x)$"* là *"$\exists x \in X,\; \overline{P(x)}$"*.
  + Phủ định của *"$\exists x \in X,\; P(x)$"* là *"$\forall x \in X,\; \overline{P(x)}$"*.
  + Đổi dấu so sánh khi phủ định: $>$ thành $\le$; $<$ thành $\ge$; $=$ thành $\ne$; *"và"* thành *"hoặc"*; *"chia hết cho"* thành *"không chia hết cho"*.

### 2. Ba "cái bẫy" hay mất điểm
1. **Phủ định thiếu dấu `=`:** Phủ định của "$x > 2$" lại viết nhầm thành "$x < 2$" (đúng phải là "$x \le 2$").
2. **Chỉ đổi tính chất mà quên đổi $\forall \leftrightarrow \exists$:** Phủ định của *"$\forall x \in \mathbb{R}, x^2 \ge 0$"* lại viết thành *"$\forall x \in \mathbb{R}, x^2 < 0$"* (sai — phải đổi $\forall$ thành $\exists$!).
3. **Nhầm mệnh đề đảo ($Q \Rightarrow P$) với mệnh đề phủ định.**

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1:** Có bao nhiêu giá trị nguyên $x \in [-5; 5]$ để mệnh đề chứa biến $P(x): \text{"}x^2 - 4x + 3 \le 0\text{"}$ là mệnh đề **đúng**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

- Giải bất phương trình: $x^2 - 4x + 3 \le 0 \Leftrightarrow 1 \le x \le 3$.
- Vì $x \in \mathbb{Z} \cap [-5; 5]$ nên các giá trị thỏa mãn là $x \in \{1; 2; 3\}$.
- **Đáp số:** `3` *(Bẫy: quên dấu `=` ở hai đầu mút $1$ và $3$ sẽ đếm nhầm ra `1`).*

</details>

**Bài 1.2:** Có bao nhiêu giá trị nguyên âm của $x$ để mệnh đề chứa biến $Q(x): \text{"}x^2 + 2x - 8 > 0\text{"}$ là mệnh đề **SAI**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- $Q(x)$ sai khi và chỉ khi mệnh đề phủ định $\overline{Q(x)}: \text{"}x^2 + 2x - 8 \le 0\text{"}$ là đúng.
- Giải $x^2 + 2x - 8 \le 0 \Leftrightarrow -4 \le x \le 2$.
- Vì $x$ là số **nguyên âm** ($x \in \mathbb{Z}$ và $x < 0$) nên $x \in \{-4; -3; -2; -1\}$.
- **Đáp số:** `4` *(Bẫy: quên dấu `=` tại $x = -4$ nên chỉ đếm ra `3`).*

</details>

---

## 🔹 Kỹ năng 02: Tập hợp, Các phép toán tập hợp & Biểu đồ Ven (Bài 2)

### 1. Quy trình & Công thức chuẩn
- **Phép toán trên tập hợp:**
  + **Giao ($A \cap B$):** Phần tử thuộc **cả** $A$ và $B$.
  + **Hợp ($A \cup B$):** Phần tử thuộc $A$ **hoặc** thuộc $B$ (gộp hết lại).
  + **Hiệu ($A \setminus B$):** Phần tử thuộc $A$ nhưng **không** thuộc $B$.
  + **Phần bù ($C_{\mathbb{R}}A = \mathbb{R} \setminus A$):** Bỏ phần của $A$ ra khỏi trục số $\mathbb{R}$.
- **Công thức Biểu đồ Ven (Bài toán thực tế):**
  $$n(A \cup B) = n(A) + n(B) - n(A \cap B)$$

### 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm ngoặc tròn `(` và ngoặc vuông `[` ở phép hiệu / phần bù:** Ví dụ $\mathbb{R} \setminus [2; 5) = (-\infty; 2) \cup [5; +\infty)$ — đầu mút `2` nằm trong $[2;5)$ nên bị bỏ thành ngoặc tròn `2)`; đầu mút `5` **không** nằm trong $[2;5)$ nên được giữ lại thành ngoặc vuông `[5`.
2. **Quên điều kiện tồn tại của đoạn/khoảng chứa tham số $m$:** Nếu đề cho $A = [m - 1; 2m + 3]$, phải đặt ngay điều kiện $m - 1 < 2m + 3$ (hoặc $\le$ theo đề).
3. **Bẫy Biểu đồ Ven quên trừ nhóm "không thích cả hai":** Lớp có $45$ em, có $8$ em không thích cả Toán lẫn Văn thì số em thích *ít nhất 1 môn* là $n(T \cup V) = 45 - 8 = 37$ (không phải $45$!).

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1 (Hiệu hai tập hợp):** Cho hai tập hợp $A = \{x \in \mathbb{Z} \mid -3 \le x < 4\}$ và $B = \{x \in \mathbb{Z} \mid x^2 - 5x + 4 = 0\}$. Tìm số phần tử của tập hợp $A \setminus B$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- Liệt kê các phần tử: $A = \{-3; -2; -1; 0; 1; 2; 3\}$ (chú ý $x < 4$ nên **không** có số $4$, tập $A$ có $7$ phần tử).
- Giải $x^2 - 5x + 4 = 0 \Leftrightarrow x = 1$ hoặc $x = 4 \Rightarrow B = \{1; 4\}$.
- Lấy các phần tử thuộc $A$ mà không thuộc $B$: $A \setminus B = \{-3; -2; -1; 0; 2; 3\}$ (chỉ bỏ đi phần tử $1$).
- **Đáp số:** `6` *(Bẫy: lấy $7 - 2 = 5$ do không kiểm tra xem $4$ có thuộc $A$ hay không).*

</details>

**Bài 2.2 (Bài toán Biểu đồ Ven thực tế):** Lớp 10A có $45$ học sinh, trong đó có $25$ em thích môn Toán, $20$ em thích môn Ngữ văn và $8$ em **không thích cả hai môn** Toán và Ngữ văn. Hỏi lớp 10A có bao nhiêu học sinh thích **cả hai môn** Toán và Ngữ văn?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- Gọi $T$ là tập học sinh thích Toán, $V$ là tập học sinh thích Văn.
- Số học sinh thích **ít nhất một** trong hai môn là: $n(T \cup V) = 45 - 8 = 37$.
- Áp dụng công thức: $n(T \cap V) = n(T) + n(V) - n(T \cup V) = 25 + 20 - 37 = 8$.
- **Đáp số:** `8` *(Bẫy: quên trừ $8$ em không thích môn nào nên tính ra $25 + 20 - 45 = 0$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho cả Chương I (Copy dán vào ChatGPT / Gemini)
Nếu bị kẹt khi làm bài tập Mệnh đề và Tập hợp, bấm **Copy** khung dưới đây dán vào AI kèm đề bài và bước nháp của em:

```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Chương I (Mệnh đề và Tập hợp).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi đề bài và phần bài nháp, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có phủ định thiếu đổi dấu (=) hay đổi lượng từ không, có nhầm ngoặc tròn/vuông trên trục số khi lấy hiệu/phần bù không, hay quên trừ nhóm "không thuộc cả hai" trong biểu đồ Ven không. Chỉ ra lỗi sai đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi tính đúng, hãy ra thêm 1 bài đổi số liệu để tôi tự luyện lại.
```
