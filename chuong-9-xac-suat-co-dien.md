# 📗 Chương IX: Tính xác suất theo định nghĩa cổ điển (Toán 10)

> **Cách tự ôn:** Luôn tính đúng số phần tử không gian mẫu $n(\Omega)$ trước, chú ý thứ tự ở phép thử lặp (như gieo 2 lần xúc xắc), và nghĩ ngay đến **biến cố đối** $P(A) = 1 - P(\overline{A})$ khi gặp bài toán *"ít nhất một"* hoặc *"tích là số chẵn"*.

---

## 🔹 Kỹ năng 01: Không gian mẫu & Định nghĩa cổ điển của Xác suất (Bài 26)

### 1. Quy trình giải chuẩn 3 bước
- **Bước 1 (Tính $n(\Omega)$):** Đếm tổng số kết quả đồng khả năng của phép thử.
- **Bước 2 (Tính $n(A)$):** Đếm số kết quả thuận lợi cho biến cố $A$ (hoặc đếm phần bù $n(\overline{A}) = n(\Omega) - n(A)$ nếu dễ hơn).
- **Bước 3 (Tính xác suất):** $P(A) = \frac{n(A)}{n(\Omega)} = 1 - P(\overline{A})$ (luôn thỏa mãn $0 \le P(A) \le 1$).

### 2. Ba "cái bẫy" hay mất điểm
1. **Bỏ sót thứ tự khi gieo xúc xắc / tung đồng xu 2 lần:** Kết quả $(2; 6)$ và $(6; 2)$ là **2 kết quả khác nhau** trong $n(\Omega) = 36$.
2. **Nhầm điều kiện "Tích 2 số là số chẵn":** Tích $a \cdot b$ chẵn xảy ra khi **chỉ cần ít nhất 1 số chẵn** (chẵn $\times$ chẵn, hoặc chẵn $\times$ lẻ), nên dùng biến cố đối là *"cả 2 số đều lẻ"* sẽ nhanh và chính xác hơn nhiều.
3. **Tính xác suất ra lớn hơn $1$** (do đếm nhầm $n(A) > n(\Omega)$).

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1 (Bẫy thứ tự gieo 2 lần xúc xắc):** Gieo một con xúc xắc cân đối và đồng chất $2$ lần liên tiếp. Tính xác suất để tổng số chấm xuất hiện trong hai lần gieo bằng $8$ (làm tròn kết quả đến hàng phần trăm).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

- Không gian mẫu: $n(\Omega) = 6 \cdot 6 = 36$.
- Liệt kê các cặp $(a; b)$ có tổng bằng $8$ (chú ý thứ tự): $(2; 6),\; (3; 5),\; (4; 4),\; (5; 3),\; (6; 2)$ $\Rightarrow n(A) = 5$.
- Xác suất: $P(A) = \frac{5}{36} \approx 0{,}1388...$
- Làm tròn đến hàng phần trăm: **Đáp số:** `0,14` *(Bẫy: quên cặp đảo $(6;2), (5;3)$ sẽ chỉ đếm ra `3/36 = 0,08`).*

</details>

**Bài 1.2 (Tích chẵn dùng biến cố đối):** Một hộp chứa $15$ tấm thẻ được đánh số từ $1$ đến $15$. Rút ngẫu nhiên đồng thời $2$ tấm thẻ. Tính xác suất để tích hai số ghi trên hai tấm thẻ rút ra là một số **chẵn** (làm tròn kết quả đến hàng phần trăm).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- Số cách rút $2$ thẻ từ $15$ thẻ: $n(\Omega) = C_{15}^2 = 105$.
- Từ $1$ đến $15$ có $8$ số lẻ ($1, 3, 5, 7, 9, 11, 13, 15$).
- Biến cố đối $\overline{A}$: "Tích hai số là số **lẻ**" $\Leftrightarrow$ cả $2$ thẻ rút ra đều mang số lẻ $\Rightarrow n(\overline{A}) = C_8^2 = 28$.
- Xác suất cần tìm: $P(A) = 1 - \frac{28}{105} = 1 - \frac{4}{15} = \frac{11}{15} \approx 0{,}7333...$
- Làm tròn đến hàng phần trăm: **Đáp số:** `0,73`

</details>

---

## 🔹 Kỹ năng 02: Tính xác suất bằng Tổ hợp & Quy tắc vách ngăn (Bài 27)

### 1. Phương pháp cốt lõi cho 2 dạng kinh điển
- **Dạng rút đồng thời nhiều vật khác màu:** Tính $n(\Omega) = C_{\text{tổng}}^k$, còn $n(A)$ dùng quy tắc nhân tổ hợp theo từng màu.
- **Dạng xếp hàng "Không có hai phần tử loại B nào đứng cạnh nhau":** Dùng **phương pháp vách ngăn**:
  1. Xếp $m$ phần tử loại A trước $\rightarrow$ có $m!$ cách (tạo ra **$m + 1$ khoảng trống** ở hai đầu và giữa các phần tử A).
  2. Chọn và xếp có thứ tự $k$ phần tử loại B vào $m + 1$ khoảng trống đó $\rightarrow$ có $A_{m+1}^k$ cách.

### 2. Ba "cái bẫy" hay mất điểm
1. **Lấy $1$ trừ đi trường hợp "cả 3 bạn nữ đứng cạnh nhau" cho câu hỏi *"không có hai bạn nữ nào đứng cạnh nhau"*:** Sai! Vì vẫn còn trường hợp **2 bạn nữ đứng cạnh nhau, 1 bạn đứng tách ra** cũng vi phạm đề bài $\rightarrow$ phải dùng phương pháp vách ngăn!
2. **Dùng $C_{m+1}^k$ thay vì $A_{m+1}^k$ khi xếp người vào chỗ trống:** Con người có phân biệt thứ tự nên khi đưa vào các khoảng trống phải dùng chỉnh hợp $A_{m+1}^k$.
3. **Chọn sai không gian mẫu** (giữa chọn đồng thời $C_n^k$ và xếp thứ tự $n!$).

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1 (Rút đồng thời nhiều màu):** Một hộp có $5$ viên bi đỏ và $4$ viên bi xanh. Lấy ngẫu nhiên đồng thời $3$ viên bi. Tính xác suất để $3$ viên bi lấy ra có **đúng $2$ viên bi đỏ** (làm tròn kết quả đến hàng phần trăm).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- $n(\Omega) = C_9^3 = 84$.
- Để có đúng $2$ bi đỏ trong $3$ bi thì phải lấy $2$ bi đỏ và $1$ bi xanh: $n(A) = C_5^2 \cdot C_4^1 = 10 \cdot 4 = 40$.
- $P(A) = \frac{40}{84} = \frac{10}{21} \approx 0{,}4761...$
- Làm tròn đến hàng phần trăm: **Đáp số:** `0,48`

</details>

**Bài 2.2 (Bẫy xếp hàng — Phương pháp vách ngăn):** Một nhóm gồm $4$ bạn nam và $3$ bạn nữ xếp thành một hàng dọc. Tính xác suất để **không có hai bạn nữ nào đứng cạnh nhau** (làm tròn kết quả đến hàng phần trăm).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- Số cách xếp tùy ý $7$ bạn thành hàng dọc: $n(\Omega) = 7! = 5040$.
- Dùng phương pháp vách ngăn:
  + Xếp $4$ bạn nam trước: có $4! = 24$ cách. Khi đó $4$ bạn nam tạo ra **$5$ khoảng trống** (gồm $2$ đầu hàng và $3$ khe ở giữa).
  + Xếp $3$ bạn nữ vào $3$ trong $5$ khoảng trống đó (có thứ tự): có $A_5^3 = 60$ cách.
  + Suy ra $n(A) = 4! \cdot A_5^3 = 24 \cdot 60 = 1440$.
- Xác suất: $P(A) = \frac{1440}{5040} = \frac{2}{7} \approx 0{,}2857...$
- Làm tròn đến hàng phần trăm: **Đáp số:** `0,29` *(Bẫy: lấy $1 - \frac{5!\cdot 3!}{7!}$ sẽ bị sai vì sót trường hợp 2 nữ đứng cạnh nhau).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Chương IX
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Chương IX (Xác suất theo định nghĩa cổ điển).
QUY TẮC: Không giải ra đáp số hộ tôi. Khi tôi gửi bài nháp, kiểm tra xem tôi có đếm thiếu thứ tự cặp số ở gieo xúc xắc không, có dùng đúng biến cố đối cho bài "tích chẵn" không, và với bài "không đứng cạnh nhau" tôi có dùng đúng phương pháp vách ngăn (nhân A_{m+1}^k) không. Chỉ ra lỗi đầu tiên và gợi ý 1 bước.
```
