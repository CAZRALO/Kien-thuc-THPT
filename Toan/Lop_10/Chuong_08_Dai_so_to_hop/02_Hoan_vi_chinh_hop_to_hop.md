# 📌 Chủ Đề: Hoán Vị, Chỉnh Hợp Và Tổ Hợp

> **Chương trình:** Toán Học 10 (GDPT 2018)  
> **Chương VIII: Đại Số Tổ Hợp**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nhận biết và phân biệt chính xác khái niệm hoán vị ($P_n$), chỉnh hợp ($A_n^k$) và tổ hợp ($C_n^k$).
- Ghi nhớ và vận dụng đúng công thức tính $P_n$, $A_n^k$, $C_n^k$ cùng hai tính chất cơ bản của tổ hợp.
- Xác định nhanh mô hình bài toán thực tế dựa trên tiêu chí: số phần tử được chọn và yếu tố **có xét thứ tự** hay **không xét thứ tự**.
- Giải thành thạo các bài toán sắp xếp có điều kiện, chọn nhóm đối tượng và đếm hình học.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Hoán vị ($P_n$)
- **Định nghĩa:** Cho tập hợp $A$ gồm $n$ phần tử ($n \ge 1$). Mỗi kết quả của sự sắp xếp thứ tự $n$ phần tử của tập $A$ được gọi là một **hoán vị** của $n$ phần tử đó.
- **Bản chất:** Lấy **tất cả** $n$ phần tử phân biệt và xếp vào $n$ vị trí (có xét thứ tự).
- **Ví dụ:** Xếp $3$ bạn An, Bình, Chi vào một hàng dọc $3$ ghế có $P_3 = 3! = 6$ cách.

### 2. Chỉnh hợp ($A_n^k$)
- **Định nghĩa:** Cho tập hợp $A$ gồm $n$ phần tử ($n \ge 1$) và số nguyên $k$ với $1 \le k \le n$. Mỗi kết quả của việc lấy $k$ phần tử từ $n$ phần tử của tập $A$ và **sắp xếp chúng theo một thứ tự nhất định** được gọi là một **chỉnh hợp chập $k$ của $n$ phần tử**.
- **Bản chất:** Chọn $k$ phần tử trong $n$ phần tử **và có phân biệt thứ tự** (đổi chỗ $2$ phần tử được chọn sẽ tạo ra kết quả mới).
- **Nhận xét:** Khi $k = n$, chỉnh hợp chập $n$ của $n$ phần tử chính là hoán vị của $n$ phần tử ($A_n^n = P_n$).

### 3. Tổ hợp ($C_n^k$)
- **Định nghĩa:** Cho tập hợp $A$ gồm $n$ phần tử ($n \ge 1$) và số nguyên $k$ với $0 \le k \le n$. Mỗi **tập con** gồm $k$ phần tử (không phân biệt thứ tự) được lấy ra từ $n$ phần tử của $A$ gọi là một **tổ hợp chập $k$ của $n$ phần tử**.
- **Bản chất:** Chọn $k$ phần tử trong $n$ phần tử **không phân biệt thứ tự** (nhặt một nhóm, tập hợp).
- **Quy ước:** $C_n^0 = 1$, $C_n^n = 1$ (ứng với tập rỗng và chính tập $A$).

### 4. Bảng phân biệt Hoán vị – Chỉnh hợp – Tổ hợp

| Đối tượng | Số phần tử lấy ra | Có phân biệt thứ tự? | Ví dụ điển hình |
| :--- | :---: | :---: | :--- |
| **Hoán vị ($P_n$)** | Lấy hết $n$ phần tử | **Có** | Xếp $5$ học sinh thành hàng ngang |
| **Chỉnh hợp ($A_n^k$)** | Lấy $k$ trong $n$ phần tử | **Có** | Chọn $3$ bạn bầu làm Lớp trưởng, Lớp phó, Thủ quỹ |
| **Tổ hợp ($C_n^k$)** | Lấy $k$ trong $n$ phần tử | **Không** | Chọn $3$ bạn đi trực nhật; chọn $2$ điểm nối thành đoạn thẳng |

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Tên công thức | Biểu thức toán học | Điều kiện áp dụng |
| :--- | :--- | :--- |
| **Số các hoán vị** | $$P_n = n! = n(n-1)(n-2)\cdots 2 \cdot 1$$ | $n \in \mathbb{N}^*$; quy ước $0! = 1$ |
| **Số các chỉnh hợp** | $$A_n^k = \frac{n!}{(n-k)!} = n(n-1)\cdots(n-k+1)$$ | $n, k \in \mathbb{N}$; $1 \le k \le n$ (quy ước $A_n^0 = 1$) |
| **Số các tổ hợp** | $$C_n^k = \frac{n!}{k!(n-k)!} = \frac{A_n^k}{k!}$$ | $n, k \in \mathbb{N}$; $0 \le k \le n$ |
| **Tính chất đối xứng của tổ hợp** | $$C_n^k = C_n^{n-k}$$ | $0 \le k \le n$ |
| **Công thức Pascal** | $$C_{n-1}^{k-1} + C_{n-1}^k = C_n^k$$ | $1 \le k \le n - 1$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Bài toán chọn hoặc sắp xếp từ n phần tử phân biệt"] --> B{"Lấy tất cả n phần tử hay lấy k phần tử?"}
    B -->|"Lấy hết n phần tử và sắp xếp"| C["Hoán vị: Pn = n!"]
    B -->|"Lấy k phần tử (k <= n)"| D{"Kết quả có phụ thuộc vào THỨ TỰ không?"}
    D -->|"CÓ thứ tự (phân biệt vị trí, chức vụ)"| E["Chỉnh hợp: A_n^k = n! / (n-k)!"]
    D -->|"KHÔNG thứ tự (chọn nhóm, tập con)"| F["Tổ hợp: C_n^k = n! / (k!(n-k)!)"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" fill="#f8fafc" font-size="14" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">So sánh Chỉnh hợp và Tổ hợp khi chọn 2 phần tử từ tập {A, B, C}</text>

  <!-- Khung trái: Chỉnh hợp -->
  <rect x="20" y="45" width="240" height="215" rx="8" fill="#1e293b" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="140" y="68" fill="#38bdf8" font-size="13" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">Chỉnh hợp (Có thứ tự)</text>
  <text x="140" y="86" fill="#94a3b8" font-size="11" text-anchor="middle" font-family="Arial, sans-serif">A(3,2) = 3! / 1! = 6 cặp sắp thứ tự</text>
  <rect x="38" y="102" width="90" height="32" rx="6" fill="#0f172a" stroke="#38bdf8" stroke-width="1"/>
  <text x="83" y="123" fill="#e2e8f0" font-size="13" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">(A, B)</text>
  <rect x="152" y="102" width="90" height="32" rx="6" fill="#0f172a" stroke="#f59e0b" stroke-width="1"/>
  <text x="197" y="123" fill="#e2e8f0" font-size="13" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">(B, A)</text>
  <rect x="38" y="146" width="90" height="32" rx="6" fill="#0f172a" stroke="#38bdf8" stroke-width="1"/>
  <text x="83" y="167" fill="#e2e8f0" font-size="13" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">(A, C)</text>
  <rect x="152" y="146" width="90" height="32" rx="6" fill="#0f172a" stroke="#f59e0b" stroke-width="1"/>
  <text x="197" y="167" fill="#e2e8f0" font-size="13" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">(C, A)</text>
  <rect x="38" y="190" width="90" height="32" rx="6" fill="#0f172a" stroke="#38bdf8" stroke-width="1"/>
  <text x="83" y="211" fill="#e2e8f0" font-size="13" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">(B, C)</text>
  <rect x="152" y="190" width="90" height="32" rx="6" fill="#0f172a" stroke="#f59e0b" stroke-width="1"/>
  <text x="197" y="211" fill="#e2e8f0" font-size="13" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">(C, B)</text>
  <text x="140" y="246" fill="#38bdf8" font-size="11" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">(A, B) và (B, A) là 2 kết quả KHÁC NHAU</text>

  <!-- Khung phải: Tổ hợp -->
  <rect x="280" y="45" width="240" height="215" rx="8" fill="#1e293b" stroke="#22c55e" stroke-width="1.5"/>
  <text x="400" y="68" fill="#22c55e" font-size="13" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">Tổ hợp (Không thứ tự)</text>
  <text x="400" y="86" fill="#94a3b8" font-size="11" text-anchor="middle" font-family="Arial, sans-serif">C(3,2) = 6 / 2! = 3 tập con</text>
  <rect x="315" y="102" width="170" height="32" rx="6" fill="#0f172a" stroke="#22c55e" stroke-width="1.5"/>
  <text x="400" y="123" fill="#22c55e" font-size="13" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">{A, B} = {B, A}</text>
  <rect x="315" y="146" width="170" height="32" rx="6" fill="#0f172a" stroke="#22c55e" stroke-width="1.5"/>
  <text x="400" y="167" fill="#22c55e" font-size="13" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">{A, C} = {C, A}</text>
  <rect x="315" y="190" width="170" height="32" rx="6" fill="#0f172a" stroke="#22c55e" stroke-width="1.5"/>
  <text x="400" y="211" fill="#22c55e" font-size="13" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">{B, C} = {C, B}</text>
  <text x="400" y="246" fill="#22c55e" font-size="11" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">Chỉ tính là 1 nhóm duy nhất</text>
</svg>
<br><em>Hình 1: Mối liên hệ trực quan giữa Chỉnh hợp $A_3^2 = 6$ và Tổ hợp $C_3^2 = 3$</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Sắp xếp đối tượng có điều kiện (dùng hoán vị và quy tắc nhân)
- **Đứng cạnh nhau (buộc chụm):** Coi nhóm các phần tử buộc phải đứng cạnh nhau như **1 phần tử lớn**, sắp xếp các phần tử (gồm phần tử lớn và các phần tử còn lại), rồi nhân thêm số hoán vị nội bộ bên trong nhóm đó.
- **Không đứng cạnh nhau (phương pháp vách ngăn):** Xếp các phần tử không bị ràng buộc trước để tạo ra các khe trống (kể cả hai đầu), sau đó đặt các phần tử bị ràng buộc vào các khe trống đó bằng **chỉnh hợp** $A_m^k$.

### Dạng 2: Chọn nhóm đối tượng có ràng buộc (kết hợp tổ hợp, quy tắc cộng và nhân)
- **Bước 1:** Nhận diện bài toán chọn không thứ tự (dùng $C_n^k$).
- **Bước 2:** Nếu yêu cầu "ít nhất..." hoặc "nhiều nhất...", lựa chọn cách nhanh hơn giữa:
  + **Chia trường hợp trực tiếp** (nếu ít trường hợp).
  + **Dùng phần bù:** Lấy tổng số cách chọn tùy ý trừ đi số cách chọn vi phạm điều kiện.

### Dạng 3: Đếm hình học (đoạn thẳng, đường chéo, tam giác, giao điểm)
- Từ $n$ điểm phân biệt không có $3$ điểm nào thẳng hàng:
  + Số đoạn thẳng tạo thành: $C_n^2$.
  + Số vectơ khác vectơ-không tạo thành: $A_n^2$ (vì $\overrightarrow{AB} \ne \overrightarrow{BA}$).
  + Số tam giác tạo thành: $C_n^3$.
- Số đường chéo của đa giác lồi $n$ đỉnh ($n \ge 4$): $C_n^2 - n$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Mức độ Nhận biết – Thông hiểu)
Một tổ học sinh có $7$ nam và $5$ nữ.
a) Có bao nhiêu cách xếp tất cả $12$ học sinh thành một hàng ngang?
b) Có bao nhiêu cách chọn $4$ học sinh đi lao động sao cho có đúng $2$ nam và $2$ nữ?
c) Có bao nhiêu cách chọn $3$ bạn trong tổ để phân công làm $3$ nhiệm vụ khác nhau: Tổ trưởng, Tổ phó, Thư kí?

**Lời giải:**
a) Số cách xếp $12$ học sinh thành hàng ngang là số hoán vị của $12$ phần tử:
$$P_{12} = 12! = 479\,001\,600 \text{ (cách)}$$

b) Việc chọn $4$ học sinh gồm $2$ công đoạn liên tiếp (không phân biệt thứ tự):
- Chọn $2$ nam từ $7$ nam: $C_7^2 = \frac{7 \cdot 6}{2} = 21$ (cách).
- Chọn $2$ nữ từ $5$ nữ: $C_5^2 = \frac{5 \cdot 4}{2} = 10$ (cách).

Theo quy tắc nhân, số cách chọn là: $21 \cdot 10 = 210$ (cách).

c) Chọn $3$ bạn trong $12$ bạn và gán vào $3$ chức vụ khác nhau (có phân biệt thứ tự) là chỉnh hợp chập $3$ của $12$:
$$A_{12}^3 = 12 \cdot 11 \cdot 10 = 1\,320 \text{ (cách)}$$

### Ví dụ 2 (Mức độ Vận dụng)
Một hộp chứa $6$ quả cầu xanh, $5$ quả cầu đỏ và $4$ quả cầu vàng (các quả cầu có kích thước khác nhau). Hỏi có bao nhiêu cách lấy ra $4$ quả cầu sao cho có **đủ cả $3$ màu**?

**Lời giải:**
Để lấy ra $4$ quả cầu có đủ cả $3$ màu, mỗi màu phải có ít nhất $1$ quả, nên chỉ có $3$ trường hợp phân bố số lượng theo 3 màu (Xanh – Đỏ – Vàng):
- **Trường hợp 1 ($2$ xanh, $1$ đỏ, $1$ vàng):**
  Số cách chọn là: $C_6^2 \cdot C_5^1 \cdot C_4^1 = 15 \cdot 5 \cdot 4 = 300$ (cách).
- **Trường hợp 2 ($1$ xanh, $2$ đỏ, $1$ vàng):**
  Số cách chọn là: $C_6^1 \cdot C_5^2 \cdot C_4^1 = 6 \cdot 10 \cdot 4 = 240$ (cách).
- **Trường hợp 3 ($1$ xanh, $1$ đỏ, $2$ vàng):**
  Số cách chọn là: $C_6^1 \cdot C_5^1 \cdot C_4^2 = 6 \cdot 5 \cdot 6 = 180$ (cách).

Theo quy tắc cộng, tổng số cách chọn thỏa mãn là:
$$300 + 240 + 180 = 720 \text{ (cách)}$$

*(Kiểm tra lại bằng phần bù: Tổng $C_{15}^4 = 1365$; thiếu ít nhất $1$ màu gồm: chỉ chọn từ Xanh–Đỏ là $C_{11}^4 = 330$, Xanh–Vàng là $C_{10}^4 = 210$, Đỏ–Vàng là $C_9^4 = 126$, cộng lại trừ phần giao $1$ màu là $C_6^4 + C_5^4 + C_4^4 = 15 + 5 + 1 = 21$; vậy $1365 - (330 + 210 + 126 - 21) = 1365 - 645 = 720$, khớp tuyệt đối!)*

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Mẹo phân biệt nhanh $A_n^k$ và $C_n^k$:** Đổi vị trí 2 phần tử đã chọn cho nhau:
>   + Nếu tạo ra **phương án mới** (xếp hàng, lập số, phân chức vụ, tạo vectơ $\overrightarrow{AB}$) $\Rightarrow$ Dùng **Chỉnh hợp ($A_n^k$)**.
>   + Nếu **vẫn như cũ** (lập đội, chọn bi, tạo tập con, tạo đoạn thẳng $AB$) $\Rightarrow$ Dùng **Tổ hợp ($C_n^k$)**.
> - **Bấm máy tính cầm tay:** Phím `n!` tính hoán vị; phím `nPr` tính $A_n^k$; phím `nCr` tính $C_n^k$.
> - **Cảnh giác lỗi sai:** Nhiều học sinh dùng quy tắc nhân $C_6^1 \cdot C_5^1 \cdot C_4^1 \cdot C_{12}^1$ để chọn $4$ quả đủ $3$ màu — cách này **SAI** vì bị đếm lặp $2$ lần quả cùng màu! Phải chia trường hợp rõ ràng hoặc dùng phần bù.

---
[⬅ Quay lại danh mục chương](./README.md)
