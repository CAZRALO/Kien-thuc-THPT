# 📌 Chủ Đề: Dấu của Tam Thức Bậc Hai

> **Chương trình:** Toán Học 10 (GDPT 2018)  
> **Chương VI: Hàm Số, Đồ Thị và Ứng Dụng**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nhận biết được tam thức bậc hai và phát biểu đúng định lí về dấu của tam thức bậc hai.
- Giải thành thạo bất phương trình bậc hai một ẩn bằng cách xét dấu tam thức bậc hai hoặc dùng đồ thị parabol.
- Vận dụng định lí dấu tam thức bậc hai để giải các bài toán chứa tham số (tìm điều kiện để tam thức luôn dương, luôn âm,...) và bài toán thực tiễn.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Tam thức bậc hai
- **Định nghĩa:** Tam thức bậc hai (đối với $x$) là biểu thức có dạng:
  $$f(x) = ax^2 + bx + c \quad (a, b, c \in \mathbb{R},\ a \ne 0)$$
- Nghiệm của phương trình $ax^2 + bx + c = 0$ được gọi là **nghiệm của tam thức bậc hai** $f(x)$.
- Biệt thức: $\Delta = b^2 - 4ac$ (hoặc biệt thức thu gọn $\Delta' = b'^2 - ac$ với $b = 2b'$).

### 2. Định lí về dấu của tam thức bậc hai
Cho tam thức bậc hai $f(x) = ax^2 + bx + c$ ($a \ne 0$) và $\Delta = b^2 - 4ac$:

| Trường hợp $\Delta$ | Nghiệm của $f(x) = 0$ | Dấu của $f(x)$ trên $\mathbb{R}$ | Quy tắc ghi nhớ nhanh |
| :--- | :--- | :--- | :--- |
| **$\Delta < 0$** | Vô nghiệm | $f(x)$ **cùng dấu** với $a$, $\forall x \in \mathbb{R}$ | Luôn cùng dấu $a$ |
| **$\Delta = 0$** | Nghiệm kép $x_0 = -\dfrac{b}{2a}$ | $f(x)$ **cùng dấu** với $a$, $\forall x \ne x_0$ (tại $x_0$ thì $f(x_0)=0$) | Cùng dấu $a$ trừ tại $x_0$ |
| **$\Delta > 0$** | Hai nghiệm phân biệt $x_1 < x_2$ | - Trong khoảng $(x_1; x_2)$: **trái dấu** với $a$<br>- Ngoài khoảng $(-\infty; x_1) \cup (x_2; +\infty)$: **cùng dấu** với $a$ | **"Trong trái – Ngoài cùng"** |

### 3. Bất phương trình bậc hai một ẩn
- **Bất phương trình bậc hai một ẩn** là bất phương trình có một trong các dạng:
  $$ax^2 + bx + c > 0,\quad ax^2 + bx + c < 0,\quad ax^2 + bx + c \ge 0,\quad ax^2 + bx + c \le 0 \quad (a \ne 0)$$
- **Ý nghĩa hình học:** Tập nghiệm của $ax^2 + bx + c > 0$ là tập hợp các hoành độ $x$ sao cho phần đồ thị parabol $y = ax^2 + bx + c$ nằm **phía trên** trục hoành $Ox$.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

**Điều kiện để tam thức bậc hai $f(x) = ax^2 + bx + c$ ($a \ne 0$) giữ nguyên dấu trên $\mathbb{R}$:**

1. $f(x) > 0,\ \forall x \in \mathbb{R} \iff \begin{cases} a > 0 \\ \Delta < 0 \end{cases}$
2. $f(x) \ge 0,\ \forall x \in \mathbb{R} \iff \begin{cases} a > 0 \\ \Delta \le 0 \end{cases}$
3. $f(x) < 0,\ \forall x \in \mathbb{R} \iff \begin{cases} a < 0 \\ \Delta < 0 \end{cases}$
4. $f(x) \le 0,\ \forall x \in \mathbb{R} \iff \begin{cases} a < 0 \\ \Delta \le 0 \end{cases}$

> **Lưu ý:** Nếu hệ số $a$ chứa tham số $m$, bắt buộc phải xét thêm trường hợp $a = 0$ trước khi áp dụng 4 điều kiện trên.

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    F["Xét dấu f(x) = ax^2 + bx + c (a khác 0)"] --> D["Tính biệt thức Delta = b^2 - 4ac"]
    D --> D1["Delta < 0: f(x) luôn cùng dấu a với mọi x thuộc R"]
    D --> D2["Delta = 0: f(x) cùng dấu a với mọi x khác -b/(2a)"]
    D --> D3["Delta > 0: có 2 nghiệm x1 < x2"]
    D3 --> D3a["x thuộc (x1; x2): trái dấu a"]
    D3 --> D3b["x < x1 hoặc x > x2: cùng dấu a"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <!-- Title -->
  <text x="125" y="30" fill="#38bdf8" font-size="14" font-weight="bold" font-family="sans-serif">Đồ thị &amp; Bảng xét dấu khi a &gt; 0, Δ &gt; 0</text>

  <!-- Axes & Parabola -->
  <line x1="60" y1="145" x2="480" y2="145" stroke="#94a3b8" stroke-width="1.5"/>
  <polygon points="480,145 472,141 472,149" fill="#94a3b8"/>
  <text x="485" y="149" fill="#94a3b8" font-size="13" font-family="sans-serif">x</text>

  <path d="M 105 55 Q 270 280 435 55" fill="none" stroke="#38bdf8" stroke-width="3"/>
  <circle cx="170" cy="145" r="5" fill="#f59e0b"/>
  <circle cx="370" cy="145" r="5" fill="#f59e0b"/>
  <text x="155" y="135" fill="#f59e0b" font-size="13" font-family="sans-serif">x₁</text>
  <text x="374" y="135" fill="#f59e0b" font-size="13" font-family="sans-serif">x₂</text>

  <!-- Sign labels on parabola -->
  <text x="95" y="110" fill="#22c55e" font-size="13" font-family="sans-serif">f(x) &gt; 0 (+)</text>
  <text x="235" y="185" fill="#ef4444" font-size="13" font-family="sans-serif">f(x) &lt; 0 (-)</text>
  <text x="395" y="110" fill="#22c55e" font-size="13" font-family="sans-serif">f(x) &gt; 0 (+)</text>

  <!-- Number line sign chart -->
  <line x1="60" y1="235" x2="480" y2="235" stroke="#64748b" stroke-width="2"/>
  <line x1="170" y1="227" x2="170" y2="243" stroke="#f59e0b" stroke-width="2"/>
  <line x1="370" y1="227" x2="370" y2="243" stroke="#f59e0b" stroke-width="2"/>
  <text x="166" y="260" fill="#f59e0b" font-size="12" font-family="sans-serif">x₁</text>
  <text x="366" y="260" fill="#f59e0b" font-size="12" font-family="sans-serif">x₂</text>
  <text x="110" y="226" fill="#22c55e" font-size="15" font-weight="bold" font-family="sans-serif">+</text>
  <text x="266" y="226" fill="#ef4444" font-size="16" font-weight="bold" font-family="sans-serif">-</text>
  <text x="422" y="226" fill="#22c55e" font-size="15" font-weight="bold" font-family="sans-serif">+</text>
  <text x="166" y="226" fill="#f59e0b" font-size="12" font-family="sans-serif">0</text>
  <text x="366" y="226" fill="#f59e0b" font-size="12" font-family="sans-serif">0</text>
</svg>
<br><em>Hình 1: Liên hệ giữa đồ thị parabol và trục xét dấu ("Trong trái - Ngoài cùng") khi a &gt; 0, Δ &gt; 0</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Xét dấu tam thức bậc hai và giải bất phương trình bậc hai
- **Bước 1:** Xác định hệ số $a$ và tính $\Delta$ (hoặc $\Delta'$), tìm nghiệm $x_1, x_2$ của $f(x) = 0$ (nếu có).
- **Bước 2:** Lập bảng xét dấu của $f(x)$ theo định lí dấu tam thức bậc hai.
- **Bước 3:** Dựa vào chiều của bất phương trình ($>0, <0, \ge 0, \le 0$) để kết luận tập nghiệm $S$ (lưu ý lấy hay bỏ hai đầu mút $x_1, x_2$).

### Dạng 2: Giải bất phương trình tích, thương quy về bậc hai
- **Bước 1:** Tìm điều kiện xác định (mẫu thức $\ne 0$). Chuyển vế phải về $0$ rồi quy đồng (nếu là phân thức) hoặc phân tích thành tích các nhị thức bậc nhất, tam thức bậc hai.
- **Bước 2:** Lập bảng xét dấu chung cho các nhân tử trên trục số.
- **Bước 3:** Suy ra dấu của vế trái và kết luận tập nghiệm.

### Dạng 3: Bài toán chứa tham số $m$
- **Bước 1:** Kiểm tra xem hệ số $a$ có chứa tham số $m$ hay không. Nếu có, xét riêng trường hợp $a = 0$ trước.
- **Bước 2:** Với $a \ne 0$, áp dụng điều kiện $\Delta < 0$ (hoặc $\Delta \le 0$) kết hợp dấu của $a$ theo yêu cầu bài toán.
- **Bước 3:** Hợp kết quả của hai trường hợp để kết luận giá trị $m$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Giải bất phương trình bậc hai: $-2x^2 + 5x - 2 \ge 0$.

**Lời giải:**
Xét tam thức bậc hai $f(x) = -2x^2 + 5x - 2$.
- Hệ số $a = -2 < 0$.
- Biệt thức $\Delta = 5^2 - 4(-2)(-2) = 25 - 16 = 9 > 0$.
- Phương trình $-2x^2 + 5x - 2 = 0$ có hai nghiệm phân biệt:
  $$x_1 = \frac{-5 + \sqrt{9}}{2(-2)} = \frac{-2}{-4} = \frac{1}{2}, \qquad x_2 = \frac{-5 - \sqrt{9}}{2(-2)} = \frac{-8}{-4} = 2$$
- Áp dụng quy tắc "trong trái – ngoài cùng" với $a = -2 < 0$:
  - $f(x) > 0$ khi $x \in \left(\dfrac{1}{2}; 2\right)$ (trái dấu với $a$).
  - $f(x) < 0$ khi $x \in \left(-\infty; \dfrac{1}{2}\right) \cup (2; +\infty)$ (cùng dấu với $a$).
  - $f(x) = 0$ tại $x = \dfrac{1}{2}$ và $x = 2$.
Vậy tập nghiệm của bất phương trình đã cho là $S = \left[\dfrac{1}{2}; 2\right]$.

### Ví dụ 2 (Vận dụng)
Tìm tất cả các giá trị của tham số $m$ để bất phương trình sau nghiệm đúng với mọi $x \in \mathbb{R}$:
$$(m - 1)x^2 - 2(m - 1)x + m + 3 > 0$$

**Lời giải:**
Đặt $f(x) = (m - 1)x^2 - 2(m - 1)x + m + 3$.
- **Trường hợp 1:** $m - 1 = 0 \Leftrightarrow m = 1$.
  Khi đó bất phương trình trở thành: $0x^2 - 0x + 1 + 3 > 0 \Leftrightarrow 4 > 0$ (luôn đúng với mọi $x \in \mathbb{R}$).
  Do đó $m = 1$ **thỏa mãn** yêu cầu bài toán.
- **Trường hợp 2:** $m - 1 \ne 0 \Leftrightarrow m \ne 1$.
  Khi đó $f(x)$ là tam thức bậc hai. Yêu cầu $f(x) > 0,\ \forall x \in \mathbb{R}$ tương đương với:
  $$\begin{cases} a = m - 1 > 0 \\ \Delta' = [-(m - 1)]^2 - (m - 1)(m + 3) < 0 \end{cases}$$
  Giải bất phương trình thứ hai:
  $$(m - 1)^2 - (m - 1)(m + 3) < 0 \Leftrightarrow (m - 1)\left[(m - 1) - (m + 3)\right] < 0 \Leftrightarrow -4(m - 1) < 0 \Leftrightarrow m > 1$$
  Kết hợp với $m - 1 > 0 \Leftrightarrow m > 1$, ta nhận được $m > 1$.
- **Kết luận:** Hợp cả hai trường hợp, giá trị cần tìm là $m \ge 1$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo & Lỗi sai thường gặp:**
> - **Lỗi kinh điển:** Quên xét trường hợp $a = 0$ khi hệ số bậc hai chứa tham số $m$ (như Ví dụ 2 nếu bỏ qua $m = 1$ sẽ thiếu dấu "$=$").
> - **Mẹo giải nhanh BPT bậc hai có $\Delta > 0$ ($x_1 < x_2$):**
>   - Nếu $a \cdot f(x) < 0$ (trái dấu $a$) $\Rightarrow$ lấy **khoảng giữa**: $x \in (x_1; x_2)$.
>   - Nếu $a \cdot f(x) > 0$ (cùng dấu $a$) $\Rightarrow$ lấy **hai đầu ngoài**: $x \in (-\infty; x_1) \cup (x_2; +\infty)$.
> - **Kiểm tra dấu ngoặc:** Bất phương trình có dấu $=$ ($\ge 0, \le 0$) thì lấy nghiệm vào tập nghiệm (ngoặc vuông `[ ]`), trừ nghiệm dưới mẫu phải luôn loại (ngoặc tròn `( )`).

---
[⬅ Quay lại danh mục chương](./README.md)
