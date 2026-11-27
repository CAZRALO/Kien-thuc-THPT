# 📌 Chủ Đề: Phương Sai $s^2$ và Độ Lệch Chuẩn $s$ Cho Mẫu Số Liệu Ghép Nhóm

> **Chương trình:** Toán Học 12 (GDPT 2018)  
> **Chương III: Các Số Đặc Trưng Đo Mức Độ Phân Tán Mẫu Số Liệu Ghép Nhóm**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nắm vững định nghĩa, công thức tính phương sai $s^2$ và độ lệch chuẩn $s$ của mẫu số liệu ghép nhóm.
- Hiểu rõ ý nghĩa của phương sai và độ lệch chuẩn trong việc đo lường mức độ phân tán dữ liệu xung quanh số trung bình $\overline{x}$.
- Vận dụng thành thạo công thức biến đổi nhanh để tính $s^2$, $s$ và so sánh mức độ ổn định, đồng đều giữa hai mẫu số liệu ghép nhóm.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Giá trị đại diện và số trung bình cộng
Cho mẫu số liệu ghép nhóm gồm $k$ nhóm $[a_1; a_2), [a_2; a_3), \dots, [a_k; a_{k+1})$ với tần số $n_1, n_2, \dots, n_k$ và cỡ mẫu $n = n_1 + n_2 + \dots + n_k$.
- **Giá trị đại diện** của nhóm thứ $i$ là trung điểm của đoạn: $c_i = \dfrac{a_i + a_{i+1}}{2}$.
- **Số trung bình cộng** $\overline{x}$ là trung bình có trọng số của các giá trị đại diện $c_i$.

### 2. Phương sai ($s^2$) và độ lệch chuẩn ($s$)
- **Bản chất:** Phương sai $s^2$ là trung bình cộng của các bình phương độ lệch giữa giá trị đại diện $c_i$ và số trung bình $\overline{x}$ (có tính đến tần số $n_i$). Độ lệch chuẩn $s$ là căn bậc hai số học của phương sai.
- **Đơn vị đo:** Nếu số liệu gốc có đơn vị là $u$ (ví dụ $\text{cm}, \text{kg}, \text{giờ}$) thì phương sai $s^2$ có đơn vị là $u^2$, còn độ lệch chuẩn $s$ có **cùng đơn vị $u$ với số liệu gốc** nên thuận tiện hơn khi giải thích thực tế.
- **Ý nghĩa thống kê:**
  - Phương sai và độ lệch chuẩn đo mức độ phân tán của mẫu số liệu ghép nhóm xung quanh số trung bình $\overline{x}$ (xấp xỉ cho phương sai, độ lệch chuẩn của mẫu số liệu gốc).
  - $s^2 \ge 0,\ s \ge 0$. Khi so sánh hai mẫu số liệu có cùng đơn vị và số trung bình xấp xỉ nhau, mẫu nào có $s$ (hoặc $s^2$) **nhỏ hơn** thì số liệu tập trung gần $\overline{x}$ hơn, tức là **đồng đều / ổn định hơn**.
- **Lưu ý chương trình GDPT 2018:** Trong chương trình Toán 12 phổ thông, phương sai mẫu số liệu ghép nhóm chia cho cỡ mẫu $n$ (không chia cho $n - 1$).

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Đại lượng | Công thức | Ghi chú & Ý nghĩa |
| :--- | :--- | :--- |
| **Giá trị đại diện** | $$c_i = \frac{a_i + a_{i+1}}{2}$$ | $a_i, a_{i+1}$ là hai đầu mút của nhóm thứ $i$ ($1 \le i \le k$). |
| **Số trung bình cộng** | $$\overline{x} = \frac{1}{n}\sum_{i=1}^{k} n_i c_i$$ | Với $n = \sum_{i=1}^{k} n_i$ là cỡ mẫu. |
| **Phương sai (định nghĩa)** | $$s^2 = \frac{1}{n}\sum_{i=1}^{k} n_i (c_i - \overline{x})^2$$ | Dùng tốt khi $\overline{x}$ là số thập phân đẹp. |
| **Phương sai (tính nhanh)** | $$s^2 = \left(\frac{1}{n}\sum_{i=1}^{k} n_i c_i^2\right) - (\overline{x})^2$$ | Giảm sai số làm tròn khi $\overline{x}$ là số thập phân vô hạn. |
| **Độ lệch chuẩn** | $$s = \sqrt{s^2}$$ | Cùng đơn vị đo với mẫu số liệu ban đầu. |
| **Biến đổi tuyến tính** | $$y_i = a x_i + b \implies s_y^2 = a^2 s_x^2,\ s_y = \lvert a\rvert s_x$$ | Cộng thêm hằng số $b$ không làm thay đổi độ phân tán. |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart LR
    A["Bảng tần số ghép nhóm"] --> B["Tìm giá trị đại diện c_i = (a_i + a_(i+1))/2"]
    B --> C["Tính số trung bình x_bar = sum(n_i*c_i)/n"]
    C --> D1["Cách 1: s^2 = sum(n_i*(c_i - x_bar)^2)/n"]
    C --> D2["Cách 2: s^2 = sum(n_i*c_i^2)/n - x_bar^2"]
    D1 & D2 --> E["Độ lệch chuẩn s = sqrt(s^2)"]
    E --> F["So sánh độ ổn định: s nhỏ hơn thì đồng đều hơn"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="2" y="2" width="536" height="276" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="30" fill="#f8fafc" font-size="15" font-weight="bold" text-anchor="middle" font-family="sans-serif">SO SÁNH ĐỘ PHÂN TÁN QUA ĐỘ LỆCH CHUẨN s</text>
  <!-- Trục tọa độ -->
  <line x1="40" y1="215" x2="500" y2="215" stroke="#64748b" stroke-width="2"/>
  <line x1="270" y1="55" x2="270" y2="225" stroke="#f59e0b" stroke-width="2" stroke-dasharray="5,4"/>
  <!-- Đường cong A: s nhỏ (nhọn, tập trung) -->
  <path d="M 110 215 C 185 215, 220 75, 270 75 C 320 75, 355 215, 430 215" fill="rgba(34,197,94,0.16)" stroke="#22c55e" stroke-width="3"/>
  <!-- Đường cong B: s lớn (bẹt, phân tán) -->
  <path d="M 55 215 C 130 215, 190 135, 270 135 C 350 135, 410 215, 485 215" fill="rgba(56,189,248,0.14)" stroke="#38bdf8" stroke-width="3"/>
  <!-- Mốc trung bình -->
  <circle cx="270" cy="215" r="5" fill="#f59e0b"/>
  <text x="270" y="242" fill="#f59e0b" font-size="13" font-weight="bold" text-anchor="middle" font-family="sans-serif">Cùng số trung bình x_bar</text>
  <!-- Chú thích mẫu A -->
  <rect x="330" y="55" width="185" height="44" rx="8" fill="#1e293b" stroke="#22c55e" stroke-width="1.5"/>
  <text x="422" y="74" fill="#4ade80" font-size="12" font-weight="bold" text-anchor="middle" font-family="sans-serif">Mẫu A: s_A nhỏ</text>
  <text x="422" y="90" fill="#cbd5e1" font-size="11" text-anchor="middle" font-family="sans-serif">Tập trung gần x_bar (ổn định)</text>
  <!-- Chú thích mẫu B -->
  <rect x="25" y="55" width="185" height="44" rx="8" fill="#1e293b" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="117" y="74" fill="#38bdf8" font-size="12" font-weight="bold" text-anchor="middle" font-family="sans-serif">Mẫu B: s_B lớn</text>
  <text x="117" y="90" fill="#cbd5e1" font-size="11" text-anchor="middle" font-family="sans-serif">Trải rộng xa x_bar (phân tán)</text>
  <!-- Nhãn kết luận -->
  <text x="270" y="264" fill="#94a3b8" font-size="11" text-anchor="middle" font-family="sans-serif">Điều kiện: s_A &lt; s_B và cùng đơn vị đo</text>
</svg>
<br><em>Hình 1: Hai phân bố có cùng số trung bình $\overline{x}$ nhưng khác độ lệch chuẩn ($s_A &lt; s_B$).</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính phương sai $s^2$ và độ lệch chuẩn $s$ từ bảng số liệu ghép nhóm
- **Bước 1:** Lập thêm hai hàng (hoặc cột) là giá trị đại diện $c_i = \dfrac{a_i + a_{i+1}}{2}$ và các tích $n_i c_i$, $n_i c_i^2$.
- **Bước 2:** Tính cỡ mẫu $n = \sum n_i$ và số trung bình $\overline{x} = \dfrac{1}{n}\sum n_i c_i$.
- **Bước 3:** Áp dụng công thức $s^2 = \dfrac{1}{n}\sum n_i c_i^2 - (\overline{x})^2$, sau đó lấy căn bậc hai $s = \sqrt{s^2}$.

### Dạng 2: So sánh mức độ đồng đều (hoặc độ rủi ro) của hai mẫu số liệu
- **Bước 1:** Tính số trung bình $\overline{x}_1, \overline{x}_2$ và độ lệch chuẩn $s_1, s_2$ của hai mẫu.
- **Bước 2:** Nếu hai mẫu có cùng đơn vị và $\overline{x}_1 \approx \overline{x}_2$, mẫu có độ lệch chuẩn nhỏ hơn sẽ ổn định, đồng đều hơn (ít rủi ro biến động hơn).

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Thống kê quãng đường chạy bộ mỗi ngày (đơn vị: $\text{km}$) của $20$ người trong một câu lạc bộ thu được bảng sau:

| Quãng đường ($\text{km}$) | $[1; 3)$ | $[3; 5)$ | $[5; 7)$ | $[7; 9)$ |
| :--- | :---: | :---: | :---: | :---: |
| **Số người ($n_i$)** | $3$ | $7$ | $6$ | $4$ |

Tính phương sai $s^2$ và độ lệch chuẩn $s$ của mẫu số liệu ghép nhóm trên (làm tròn $s$ đến hàng phần trăm).

**Lời giải:**
- Cỡ mẫu: $n = 3 + 7 + 6 + 4 = 20$.
- Giá trị đại diện của các nhóm lần lượt là: $c_1 = 2;\ c_2 = 4;\ c_3 = 6;\ c_4 = 8$.
- Số trung bình cộng:
  $$\overline{x} = \frac{3\cdot 2 + 7\cdot 4 + 6\cdot 6 + 4\cdot 8}{20} = \frac{102}{20} = 5{,}1\text{ (km)}$$
- Tổng bình phương có trọng số:
  $$\sum_{i=1}^{4} n_i c_i^2 = 3\cdot 2^2 + 7\cdot 4^2 + 6\cdot 6^2 + 4\cdot 8^2 = 12 + 112 + 216 + 256 = 596$$
- Phương sai và độ lệch chuẩn:
  $$s^2 = \frac{596}{20} - (5{,}1)^2 = 29{,}8 - 26{,}01 = 3{,}79\text{ (km}^2\text{)}$$
  $$s = \sqrt{3{,}79} \approx 1{,}95\text{ (km)}$$

### Ví dụ 2 (Vận dụng)
Kiểm tra tuổi thọ (đơn vị: năm) của $50$ viên pin loại $A$ và $50$ viên pin loại $B$, người ta thu được bảng số liệu ghép nhóm như sau:

| Tuổi thọ (năm) | $[2; 3)$ | $[3; 4)$ | $[4; 5)$ | $[5; 6)$ |
| :--- | :---: | :---: | :---: | :---: |
| **Giá trị đại diện ($c_i$)** | $2{,}5$ | $3{,}5$ | $4{,}5$ | $5{,}5$ |
| **Số pin loại $A$** | $5$ | $15$ | $20$ | $10$ |
| **Số pin loại $B$** | $10$ | $10$ | $15$ | $15$ |

Loại pin nào có tuổi thọ đồng đều hơn? Vì sao?

**Lời giải:**
- Xét **pin loại $A$** ($n_A = 50$):
  $$\overline{x}_A = \frac{5\cdot 2{,}5 + 15\cdot 3{,}5 + 20\cdot 4{,}5 + 10\cdot 5{,}5}{50} = \frac{210}{50} = 4{,}2\text{ (năm)}$$
  $$s_A^2 = \frac{5\cdot (2{,}5)^2 + 15\cdot (3{,}5)^2 + 20\cdot (4{,}5)^2 + 10\cdot (5{,}5)^2}{50} - (4{,}2)^2 = \frac{922{,}5}{50} - 17{,}64 = 18{,}45 - 17{,}64 = 0{,}81$$
  $$\implies s_A = \sqrt{0{,}81} = 0{,}9\text{ (năm)}$$
- Xét **pin loại $B$** ($n_B = 50$):
  $$\overline{x}_B = \frac{10\cdot 2{,}5 + 10\cdot 3{,}5 + 15\cdot 4{,}5 + 15\cdot 5{,}5}{50} = \frac{210}{50} = 4{,}2\text{ (năm)}$$
  $$s_B^2 = \frac{10\cdot (2{,}5)^2 + 10\cdot (3{,}5)^2 + 15\cdot (4{,}5)^2 + 15\cdot (5{,}5)^2}{50} - (4{,}2)^2 = \frac{942{,}5}{50} - 17{,}64 = 18{,}85 - 17{,}64 = 1{,}21$$
  $$\implies s_B = \sqrt{1{,}21} = 1{,}1\text{ (năm)}$$
- **Kết luận:** Cả hai loại pin đều có tuổi thọ trung bình là $4{,}2$ năm, nhưng vì $s_A = 0{,}9 < s_B = 1{,}1$ nên **pin loại $A$ có tuổi thọ đồng đều (ổn định) hơn** pin loại $B$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo bấm máy & Tránh lỗi sai thường gặp:**
> - **Chế độ thống kê máy tính cầm tay:** Bật cột tần số (`Frequency: ON`), nhập $X = c_i$ (giá trị đại diện) và `FREQ` $= n_i$. Khi đọc kết quả, chọn $\sigma_x$ (chia cho $n$), **không** chọn $s_x$ (chia cho $n - 1$).
> - **Không nhầm lẫn đơn vị:** Phương sai có đơn vị bình phương, độ lệch chuẩn $s = \sqrt{s^2}$ có cùng đơn vị với dữ liệu gốc.
> - **So sánh độ ổn định:** Độ lệch chuẩn $s$ càng nhỏ $\implies$ dữ liệu càng ít biến động, đồng đều hơn.

---
[⬅ Quay lại danh mục chương](./README.md)
