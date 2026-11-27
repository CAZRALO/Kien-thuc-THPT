# 📌 Chủ Đề: Hàm Số Mũ và Hàm Số Lôgarit

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương VI: Hàm Số Mũ và Hàm Số Lôgarit**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nhận biết được định nghĩa hàm số mũ $y = a^x$ và hàm số lôgarit $y = \log_a x$ ($a > 0, a \neq 1$).
- Xác định đúng tập xác định, tập giá trị, tính đơn điệu (đồng biến, nghịch biến) và đường tiệm cận của hai hàm số.
- Nhận diện, đọc hiểu được đồ thị của hàm số mũ và hàm số lôgarit; xác định mối quan hệ đối xứng qua đường thẳng $y = x$.
- Vận dụng tính chất hàm số mũ và lôgarit để tìm tập xác định của hàm hợp và so sánh cơ số qua đồ thị.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Định nghĩa
Cho số thực $a > 0$ và $a \neq 1$:
- **Hàm số mũ** cơ số $a$ là hàm số có dạng $y = a^x$.
- **Hàm số lôgarit** cơ số $a$ là hàm số có dạng $y = \log_a x$.

### 2. Bảng tổng hợp tính chất của $y = a^x$ và $y = \log_a x$ ($a > 0, a \neq 1$)

| Tiêu chí | Hàm số mũ $y = a^x$ | Hàm số lôgarit $y = \log_a x$ |
| :--- | :--- | :--- |
| **Tập xác định** | $D = \mathbb{R}$ | $D = (0; +\infty)$ |
| **Tập giá trị** | $T = (0; +\infty)$ (luôn dương) | $T = \mathbb{R}$ |
| **Tính đơn điệu** | • $a > 1$: đồng biến trên $\mathbb{R}$<br>• $0 < a < 1$: nghịch biến trên $\mathbb{R}$ | • $a > 1$: đồng biến trên $(0; +\infty)$<br>• $0 < a < 1$: nghịch biến trên $(0; +\infty)$ |
| **Đường tiệm cận** | Tiệm cận ngang: trục $Ox$ ($y = 0$) | Tiệm cận đứng: trục $Oy$ ($x = 0$) |
| **Điểm đặc biệt** | Luôn đi qua $(0; 1)$ và $(1; a)$ | Luôn đi qua $(1; 0)$ và $(a; 1)$ |
| **Vị trí đồ thị** | Nằm hoàn toàn phía trên trục $Ox$ | Nằm hoàn toàn bên phải trục $Oy$ |

### 3. Mối quan hệ giữa hai đồ thị
Với cùng một cơ số $a$ ($0 < a \neq 1$), đồ thị hàm số $y = a^x$ và đồ thị hàm số $y = \log_a x$ **đối xứng nhau qua đường phân giác $y = x$** (vì đây là cặp hàm số ngược của nhau).

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

1. **Điều kiện xác định của hàm hợp ($0 < a \neq 1$):**
   - Hàm số $y = a^{u(x)}$ xác định $\iff u(x)$ xác định.
   - Hàm số $y = \log_a u(x)$ xác định $\iff \begin{cases} u(x) \text{ xác định} \\ u(x) > 0 \end{cases}$.
2. **Mẹo xác định cơ số từ đồ thị:**
   - Với đồ thị $y = a^x$: cắt đường thẳng đứng $x = 1$ tại điểm có tung độ $y = a$.
   - Với đồ thị $y = \log_a x$: cắt đường thẳng ngang $y = 1$ tại điểm có hoành độ $x = a$.
3. **Tính đơn điệu của hàm cơ bản:**
   - Nếu $a > 1$: $a^{x_1} > a^{x_2} \iff x_1 > x_2$ và $\log_a x_1 > \log_a x_2 \iff x_1 > x_2 > 0$.
   - Nếu $0 < a < 1$: $a^{x_1} > a^{x_2} \iff x_1 < x_2$ và $\log_a x_1 > \log_a x_2 \iff 0 < x_1 < x_2$.

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Hàm số Mũ &amp; Lôgarit (0 &lt; a khác 1)"] --> B["y = a^x"]
    A --> C["y = log_a(x)"]
    B --> B1["TXĐ: R | TGT: (0; +∞)"]
    B --> B2["Qua (0; 1), (1; a) | TCN: y = 0"]
    C --> C1["TXĐ: (0; +∞) | TGT: R"]
    C --> C2["Qua (1; 0), (a; 1) | TCĐ: x = 0"]
    B1 --> D["Nếu a &gt; 1: Đồng biến (đi lên)"]
    C1 --> D
    B1 --> E["Nếu 0 &lt; a &lt; 1: Nghịch biến (đi xuống)"]
    C1 --> E
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="24" fill="#f8fafc" font-family="Arial, sans-serif" font-size="13" font-weight="bold" text-anchor="middle">ĐỒ THỊ HÀM SỐ y = a^x VÀ y = log_a(x)</text>
  <!-- Left Panel: Exponential y = a^x -->
  <rect x="18" y="36" width="246" height="228" rx="8" fill="#1e293b" stroke="#334155" stroke-width="1"/>
  <text x="141" y="54" fill="#38bdf8" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">Hàm số mũ y = a^x (qua (0;1))</text>
  <!-- Axes left: origin at (140, 210) -->
  <line x1="36" y1="210" x2="246" y2="210" stroke="#94a3b8" stroke-width="1.5"/>
  <line x1="140" y1="68" x2="140" y2="248" stroke="#94a3b8" stroke-width="1.5"/>
  <text x="242" y="224" fill="#94a3b8" font-family="Arial, sans-serif" font-size="11">x</text>
  <text x="147" y="76" fill="#94a3b8" font-family="Arial, sans-serif" font-size="11">y</text>
  <text x="128" y="224" fill="#94a3b8" font-family="Arial, sans-serif" font-size="11">O</text>
  <!-- y = 2^x (a > 1) -->
  <path d="M 45 207 Q 105 204 140 180 T 198 76" fill="none" stroke="#22c55e" stroke-width="2.5"/>
  <text x="206" y="88" fill="#22c55e" font-family="Arial, sans-serif" font-size="11" font-weight="bold">a &gt; 1</text>
  <!-- y = (1/2)^x (0 < a < 1) -->
  <path d="M 82 76 Q 105 150 140 180 T 235 207" fill="none" stroke="#f59e0b" stroke-width="2.5"/>
  <text x="64" y="88" fill="#f59e0b" font-family="Arial, sans-serif" font-size="11" font-weight="bold">0 &lt; a &lt; 1</text>
  <!-- Point (0,1) -->
  <circle cx="140" cy="180" r="4" fill="#ef4444"/>
  <text x="150" y="176" fill="#f8fafc" font-family="Arial, sans-serif" font-size="11">(0; 1)</text>
  <text x="141" y="256" fill="#94a3b8" font-family="Arial, sans-serif" font-size="10" text-anchor="middle">Luôn nằm trên Ox (y &gt; 0)</text>

  <!-- Right Panel: Logarithmic y = log_a(x) -->
  <rect x="276" y="36" width="246" height="228" rx="8" fill="#1e293b" stroke="#334155" stroke-width="1"/>
  <text x="399" y="54" fill="#38bdf8" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">Hàm lôgarit y = log_a(x) (qua (1;0))</text>
  <!-- Axes right: origin at (330, 160) -->
  <line x1="294" y1="160" x2="504" y2="160" stroke="#94a3b8" stroke-width="1.5"/>
  <line x1="330" y1="68" x2="330" y2="248" stroke="#94a3b8" stroke-width="1.5"/>
  <text x="500" y="174" fill="#94a3b8" font-family="Arial, sans-serif" font-size="11">x</text>
  <text x="337" y="76" fill="#94a3b8" font-family="Arial, sans-serif" font-size="11">y</text>
  <text x="318" y="174" fill="#94a3b8" font-family="Arial, sans-serif" font-size="11">O</text>
  <!-- y = log_2(x) (a > 1) -->
  <path d="M 334 242 Q 338 182 364 160 T 496 92" fill="none" stroke="#22c55e" stroke-width="2.5"/>
  <text x="466" y="88" fill="#22c55e" font-family="Arial, sans-serif" font-size="11" font-weight="bold">a &gt; 1</text>
  <!-- y = log_{1/2}(x) (0 < a < 1) -->
  <path d="M 334 78 Q 338 138 364 160 T 496 228" fill="none" stroke="#f59e0b" stroke-width="2.5"/>
  <text x="458" y="242" fill="#f59e0b" font-family="Arial, sans-serif" font-size="11" font-weight="bold">0 &lt; a &lt; 1</text>
  <!-- Point (1,0) -->
  <circle cx="364" cy="160" r="4" fill="#ef4444"/>
  <text x="366" y="148" fill="#f8fafc" font-family="Arial, sans-serif" font-size="11">(1; 0)</text>
  <text x="399" y="256" fill="#94a3b8" font-family="Arial, sans-serif" font-size="10" text-anchor="middle">Luôn nằm bên phải Oy (x &gt; 0)</text>
</svg>
<br><em>Hình 1: Dạng đồ thị đặc trưng của hàm số mũ (trái) và hàm số lôgarit (phải)</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tìm tập xác định của hàm số mũ và hàm số lôgarit
- **Phương pháp:** Thiết lập hệ điều kiện cho tất cả thành phần trong công thức hàm số:
  + $\log_a u(x)$: điều kiện $u(x) > 0$.
  + $u(x)^\alpha$ ($\alpha \notin \mathbb{Z}$): điều kiện $u(x) > 0$.
  + $u(x)^\alpha$ ($\alpha \in \mathbb{Z}, \alpha \le 0$): điều kiện $u(x) \neq 0$.
  + $\sqrt{u(x)}$: điều kiện $u(x) \ge 0$; phân thức $\frac{1}{v(x)}$: điều kiện $v(x) \neq 0$.

### Dạng 2: Đọc đồ thị và so sánh các cơ số
- **Phương pháp:**
  1. Xác định tính đồng biến/nghịch biến dựa vào chiều đi lên/xuống từ trái sang phải để phân nhóm $a > 1$ và $0 < a < 1$.
  2. Để so sánh hai cơ số cùng nhóm:
     - Với hàm mũ $y = a^x, y = b^x$: kẻ đường thẳng đứng $x = 1$, điểm nào có tung độ cao hơn thì cơ số lớn hơn.
     - Với hàm lôgarit $y = \log_a x, y = \log_b x$: kẻ đường thẳng ngang $y = 1$, điểm nào có hoành độ lớn hơn thì cơ số lớn hơn.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết - Thông hiểu)
Tìm tập xác định $D$ của hàm số:
$$y = \log_2(x^2 - 4x + 3) + (x - 4)^{-3}$$

**Lời giải:**
Hàm số xác định khi và chỉ khi đồng thời thỏa mãn hai điều kiện:
$$\begin{cases} x^2 - 4x + 3 > 0 \\ x - 4 \neq 0 \end{cases} \iff \begin{cases} (x - 1)(x - 3) > 0 \\ x \neq 4 \end{cases} \iff \begin{cases} x < 1 \text{ hoặc } x > 3 \\ x \neq 4 \end{cases}$$
Vậy tập xác định của hàm số là $D = (-\infty; 1) \cup (3; +\infty) \setminus \{4\}$.

### Ví dụ 2 (Vận dụng)
Tìm tất cả các giá trị nguyên của tham số $m$ để hàm số $y = \log_2\left(x^2 - 2mx + m + 6\right)$ có tập xác định là $\mathbb{R}$.

**Lời giải:**
Hàm số có tập xác định là $\mathbb{R}$ khi và chỉ khi biểu thức bên trong lôgarit dương với mọi $x \in \mathbb{R}$:
$$x^2 - 2mx + m + 6 > 0, \quad \forall x \in \mathbb{R}.$$
Vì tam thức bậc hai $f(x) = x^2 - 2mx + m + 6$ có hệ số bậc hai bằng $1 > 0$, điều kiện trên tương đương với $\Delta' < 0$:
$$\Delta' = (-m)^2 - 1 \cdot (m + 6) < 0 \iff m^2 - m - 6 < 0 \iff (m - 3)(m + 2) < 0 \iff -2 < m < 3.$$
Vì $m \in \mathbb{Z}$ nên $m \in \{-1; 0; 1; 2\}$. Vậy có $4$ giá trị nguyên của $m$ thỏa mãn yêu cầu bài toán.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Ghi nhớ nhanh trong phòng thi:**
> 1. **Mũ $\leftrightarrow$ Lôgarit đảo ngược vai trò $x$ và $y$:**
>    - Hàm mũ $y = a^x$: $x \in \mathbb{R}$, $y > 0$, đi qua $(0; 1)$, tiệm cận ngang $y = 0$.
>    - Hàm lôgarit $y = \log_a x$: $x > 0$, $y \in \mathbb{R}$, đi qua $(1; 0)$, tiệm cận đứng $x = 0$.
> 2. **Quy tắc "Cắt 1":** Muốn biết cơ số $a$ của đồ thị hàm mũ, nhìn tại $x = 1$; muốn biết cơ số $a$ của đồ thị hàm lôgarit, nhìn tại $y = 1$.
> 3. **Dấu tam thức bậc hai trong bài toán TXĐ là $\mathbb{R}$:** $ax^2 + bx + c > 0, \forall x \in \mathbb{R} \iff a > 0$ và $\Delta < 0$ (chú ý xét trường hợp $a = 0$ nếu hệ số chứa tham số!).

---
[⬅ Quay lại danh mục chương](./README.md)
