# 📌 Chủ Đề: Ứng Dụng Hình Học Của Tích Phân

> **Chương trình:** Toán Học 12 (GDPT 2018)  
> **Chương IV: Nguyên Hàm và Tích Phân**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Thiết lập và áp dụng đúng công thức tính diện tích hình phẳng giới hạn bởi các đường cong $y = f(x)$, $y = g(x)$ và hai đường thẳng $x = a$, $x = b$.
- Hiểu công thức tính thể tích vật thể theo diện tích thiết diện $S(x)$ và thể tích khối tròn xoay khi quay hình phẳng quanh trục $Ox$.
- Biết cách vẽ phác thảo miền phẳng, tìm tọa độ giao điểm và chia nhỏ đoạn tích phân để tính diện tích, thể tích chính xác.
- Giải quyết được các bài toán thực tế về diện tích mặt cắt, thể tích bồn chứa hoặc vật dụng có hình dạng tròn xoay.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Diện tích hình phẳng
- **Trường hợp 1 (Giới hạn bởi một đường cong và trục $Ox$):** Diện tích hình phẳng giới hạn bởi đồ thị hàm số $y = f(x)$ liên tục trên $[a; b]$, trục hoành $y = 0$ và hai đường thẳng $x = a$, $x = b$ ($a < b$) là:
  $$S = \int_a^b |f(x)|\,dx$$
- **Trường hợp 2 (Giới hạn bởi hai đường cong):** Diện tích hình phẳng giới hạn bởi hai đồ thị $y = f(x)$, $y = g(x)$ liên tục trên $[a; b]$ và hai đường thẳng $x = a$, $x = b$ ($a < b$) là:
  $$S = \int_a^b |f(x) - g(x)|\,dx$$

### 2. Thể tích vật thể và khối tròn xoay
- **Thể tích vật thể bất kì:** Cắt một vật thể bởi hai mặt phẳng vuông góc với trục $Ox$ tại $x = a$ và $x = b$ ($a < b$). Nếu thiết diện tại điểm $x \in [a; b]$ có diện tích $S(x)$ liên tục trên $[a; b]$ thì thể tích vật thể là:
  $$V = \int_a^b S(x)\,dx$$
- **Thể tích khối tròn xoay quanh trục $Ox$:** Hình phẳng giới hạn bởi đồ thị $y = f(x)$ liên tục trên $[a; b]$, trục $Ox$ và hai đường thẳng $x = a$, $x = b$ quay quanh trục $Ox$ tạo thành khối tròn xoay có thể tích:
  $$V = \pi \int_a^b [f(x)]^2\,dx$$

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Đại Lượng Hình Học | Đường Giới Hạn | Công Thức Tính | Lưu Ý Điều Kiện |
|:---|:---|:---|:---|
| **Diện tích (1 đường & $Ox$)** | $y = f(x)$, $y = 0$, $x = a$, $x = b$ | $S = \int_a^b \|f(x)\|\,dx$ | Cần xét dấu $f(x)$ để phá dấu giá trị tuyệt đối |
| **Diện tích (2 đường cong)** | $y = f(x)$, $y = g(x)$, $x = a$, $x = b$ | $S = \int_a^b \|f(x) - g(x)\|\,dx$ | Nếu chưa có cận $a, b$, giải $f(x) = g(x)$ |
| **Thể tích theo thiết diện** | Thiết diện $S(x) \perp Ox$ tại $x \in [a; b]$ | $V = \int_a^b S(x)\,dx$ | Không có hằng số $\pi$ phía trước |
| **Thể tích tròn xoay (1 đường)** | $y = f(x)$, $y = 0$, $x = a$, $x = b$ quay quanh $Ox$ | $V = \pi \int_a^b [f(x)]^2\,dx$ | Đơn vị thể tích (đvtt) |
| **Thể tích tròn xoay (2 đường)** | $y = f(x)$, $y = g(x)$, $x = a$, $x = b$ quay quanh $Ox$ | $V = \pi \int_a^b \left\|[f(x)]^2 - [g(x)]^2\right\|\,dx$ | Áp dụng khi $f(x)$ và $g(x)$ nằm **cùng phía** với $Ox$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Ứng dụng hình học của Tích phân"] --> B["Diện tích hình phẳng S"]
    A --> C["Thể tích V"]
    B --> B1["Giải phương trình f(x) = g(x) tìm giao điểm"]
    B1 --> B2["Tách cận tại các nghiệm thuộc (a; b)"]
    B2 --> B3["S = ∫[a,b] |f(x) - g(x)| dx"]
    C --> C1["Biết thiết diện S(x): V = ∫[a,b] S(x) dx"]
    C --> C2["Quay quanh Ox: V = π ∫[a,b] [f(x)]^2 dx"]
    C2 --> C3["Nếu giới hạn bởi ≥ 3 đường: Vẽ hình và chia miền"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  
  <!-- Left Panel: Area between 2 curves -->
  <rect x="16" y="16" width="248" height="248" rx="8" fill="#1e293b" stroke="#334155"/>
  <text x="140" y="38" fill="#38bdf8" font-family="sans-serif" font-size="13" font-weight="bold" text-anchor="middle">DIỆN TÍCH HÌNH PHẲNG S</text>
  
  <!-- Shaded area between f(x) and g(x) -->
  <path d="M 65 160 C 110 85, 175 85, 215 130 C 170 185, 110 185, 65 160 Z" fill="#22c55e" fill-opacity="0.3"/>
  <!-- Axes left -->
  <line x1="35" y1="215" x2="245" y2="215" stroke="#94a3b8" stroke-width="1.5"/>
  <line x1="48" y1="230" x2="48" y2="60" stroke="#94a3b8" stroke-width="1.5"/>
  <text x="240" y="229" fill="#cbd5e1" font-family="sans-serif" font-size="11">x</text>
  <text x="36" y="65" fill="#cbd5e1" font-family="sans-serif" font-size="11">y</text>
  
  <!-- Curves -->
  <path d="M 52 190 C 95 75, 180 75, 228 150" fill="none" stroke="#38bdf8" stroke-width="2.5"/>
  <path d="M 52 150 C 105 190, 175 190, 228 110" fill="none" stroke="#f59e0b" stroke-width="2.5"/>
  <line x1="65" y1="160" x2="65" y2="215" stroke="#cbd5e1" stroke-dasharray="3 3"/>
  <line x1="215" y1="130" x2="215" y2="215" stroke="#cbd5e1" stroke-dasharray="3 3"/>
  <text x="65" y="229" fill="#22c55e" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">a</text>
  <text x="215" y="229" fill="#22c55e" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">b</text>
  <text x="140" y="82" fill="#38bdf8" font-family="sans-serif" font-size="11" font-weight="bold">y = f(x)</text>
  <text x="140" y="192" fill="#f59e0b" font-family="sans-serif" font-size="11" font-weight="bold">y = g(x)</text>
  <text x="140" y="252" fill="#e2e8f0" font-family="sans-serif" font-size="11" text-anchor="middle">S = ∫[a→b] |f(x) - g(x)| dx</text>

  <!-- Right Panel: Solid of revolution -->
  <rect x="276" y="16" width="248" height="248" rx="8" fill="#1e293b" stroke="#334155"/>
  <text x="400" y="38" fill="#f59e0b" font-family="sans-serif" font-size="13" font-weight="bold" text-anchor="middle">KHỐI TRÒN XOAY QUANH Ox</text>
  
  <!-- Revolution body -->
  <path d="M 325 110 C 375 82, 430 85, 475 72 L 475 198 C 430 185, 375 188, 325 160 Z" fill="#38bdf8" fill-opacity="0.18"/>
  <ellipse cx="325" cy="135" rx="10" ry="25" fill="#38bdf8" fill-opacity="0.35" stroke="#38bdf8" stroke-width="1.5"/>
  <ellipse cx="475" cy="135" rx="16" ry="63" fill="#38bdf8" fill-opacity="0.25" stroke="#38bdf8" stroke-width="1.5"/>
  <!-- Sample slice disk -->
  <ellipse cx="400" cy="135" rx="12" ry="44" fill="#ef4444" fill-opacity="0.35" stroke="#ef4444" stroke-width="2"/>
  
  <!-- Axis Ox -->
  <line x1="295" y1="135" x2="508" y2="135" stroke="#cbd5e1" stroke-width="1.5"/>
  <polygon points="505,131 513,135 505,139" fill="#cbd5e1"/>
  <text x="514" y="139" fill="#cbd5e1" font-family="sans-serif" font-size="11">x</text>
  
  <!-- Top and bottom profile -->
  <path d="M 325 110 C 375 82, 430 85, 475 72" fill="none" stroke="#38bdf8" stroke-width="2.5"/>
  <path d="M 325 160 C 375 188, 430 185, 475 198" fill="none" stroke="#38bdf8" stroke-width="2"/>
  
  <text x="415" y="122" fill="#fca5a5" font-family="sans-serif" font-size="11" font-weight="bold">R = |f(x)|</text>
  <text x="325" y="220" fill="#22c55e" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">a</text>
  <text x="475" y="220" fill="#22c55e" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">b</text>
  <text x="400" y="252" fill="#e2e8f0" font-family="sans-serif" font-size="11" text-anchor="middle">V = π ∫[a→b] [f(x)]² dx</text>
</svg>
<br><em>Hình 1: Minh họa diện tích hình phẳng giữa hai đường cong (trái) và thiết diện tròn bán kính $R = |f(x)|$ khi quay quanh $Ox$ (phải).</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính diện tích hình phẳng giới hạn bởi các đường cong
- **Bước 1:** Xác định đầy đủ các đường biên $y = f(x)$, $y = g(x)$ và cận $x = a$, $x = b$. Nếu đề chưa cho sẵn cận $a, b$, giải phương trình hoành độ giao điểm $f(x) = g(x)$ để tìm các nghiệm (lấy nghiệm nhỏ nhất làm $a$, lớn nhất làm $b$).
- **Bước 2:** Tìm tất cả các nghiệm $x_1 < x_2 < \dots < x_k$ của phương trình $f(x) - g(x) = 0$ nằm trong $(a; b)$.
- **Bước 3:** Tách tích phân và đưa dấu giá trị tuyệt đối ra ngoài từng đoạn để tính:
  $$S = \left|\int_a^{x_1} [f(x) - g(x)]\,dx\right| + \dots + \left|\int_{x_k}^b [f(x) - g(x)]\,dx\right|$$

### Dạng 2: Tính thể tích khối tròn xoay khi quay quanh trục $Ox$
- **Bước 1:** Vẽ phác thảo miền phẳng $(H)$ trên hệ trục $Oxy$ để xác định rõ biên trên, biên dưới theo từng khoảng $x$.
- **Bước 2:** Chia miền $(H)$ thành các miền con phù hợp:
  - Nếu miền $(H)$ nằm hoàn toàn về một phía của $Ox$, áp dụng $V = \pi \int_a^b \left|[f(x)]^2 - [g(x)]^2\right|\,dx$.
  - Nếu miền $(H)$ giới hạn bởi $\ge 3$ đường (ví dụ $y = f(x)$, $y = g(x)$ và $Ox$), tách đoạn $[a; b]$ tại giao điểm trung gian rồi cộng (hoặc trừ) thể tích từng phần.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Tính diện tích hình phẳng giới hạn bởi parabol $y = x^2 - 2x$ và đường thẳng $y = x$.

**Lời giải:**
- Phương trình hoành độ giao điểm của hai đồ thị:
  $$x^2 - 2x = x \Leftrightarrow x^2 - 3x = 0 \Leftrightarrow \left[\begin{array}{l} x = 0 \\ x = 3 \end{array}\right.$$
- Do phương trình không còn nghiệm nào khác trên $(0; 3)$, diện tích hình phẳng cần tìm là:
  $$S = \int_0^3 |x^2 - 3x|\,dx = \left|\int_0^3 (x^2 - 3x)\,dx\right|$$
- Tính tích phân:
  $$\int_0^3 (x^2 - 3x)\,dx = \left(\frac{x^3}{3} - \frac{3x^2}{2}\right)\Bigg|_0^3 = \left(9 - \frac{27}{2}\right) - 0 = -\frac{9}{2}$$
- Vậy diện tích hình phẳng là $S = \left|-\frac{9}{2}\right| = \frac{9}{2}$ (đvdt).

### Ví dụ 2 (Vận dụng)
Tính thể tích $V$ của khối tròn xoay tạo thành khi quay hình phẳng $(H)$ giới hạn bởi đồ thị hàm số $y = \sqrt{x}$, đường thẳng $y = 2 - x$ và trục hoành $Ox$ ($y = 0$) quanh trục $Ox$.

**Lời giải:**
- Tìm hoành độ các giao điểm:
  - Giao của $y = \sqrt{x}$ và $y = 0$: $x = 0$.
  - Giao của $y = 2 - x$ và $y = 0$: $x = 2$.
  - Giao của $y = \sqrt{x}$ và $y = 2 - x$:
    $$\sqrt{x} = 2 - x \Leftrightarrow \begin{cases} 0 \le x \le 2 \\ x = 4 - 4x + x^2 \end{cases} \Leftrightarrow \begin{cases} 0 \le x \le 2 \\ x^2 - 5x + 4 = 0 \end{cases} \Leftrightarrow x = 1$$
- Trên đoạn $[0; 1]$, hình phẳng $(H)$ giới hạn trên bởi $y = \sqrt{x}$ và dưới bởi $y = 0$.
- Trên đoạn $[1; 2]$, hình phẳng $(H)$ giới hạn trên bởi $y = 2 - x$ và dưới bởi $y = 0$.
- Do đó, thể tích khối tròn xoay cần tìm là tổng thể tích của hai phần:
  $$V = \pi \int_0^1 (\sqrt{x})^2\,dx + \pi \int_1^2 (2 - x)^2\,dx$$
  $$= \pi \int_0^1 x\,dx + \pi \int_1^2 (x - 2)^2\,dx$$
  $$= \pi \left(\frac{x^2}{2}\right)\Bigg|_0^1 + \pi \left(\frac{(x - 2)^3}{3}\right)\Bigg|_1^2 = \pi \cdot \frac{1}{2} + \pi \left(0 - \left(-\frac{1}{3}\right)\right) = \frac{5\pi}{6}\text{ (đvtt)}$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo tính nhanh và các bẫy hay gặp:**
> - **Bẫy 1 (Quên $\pi$ hoặc bình phương sai):** Công thức thể tích khối tròn xoay luôn có $\pi$ và lấy bình phương từng hàm: $[f(x)]^2 - [g(x)]^2$, **tuyệt đối không** viết $[f(x) - g(x)]^2$.
> - **Bẫy 2 (Hai đường khác phía với $Ox$):** Nếu $f(x)$ và $g(x)$ nằm ở hai phía khác nhau của trục $Ox$, tuyệt đối không dùng $\pi\int_a^b |[f(x)]^2 - [g(x)]^2|\,dx$ mà phải vẽ hình lấy phần bán kính lớn hơn bình phương trừ đi phần hở nếu có.
> - **Mẹo tính nhanh diện tích parabol – đường thẳng:** Diện tích hình phẳng giới hạn bởi parabol $y = ax^2 + bx + c$ và đường thẳng cắt tại hai điểm có hoành độ $x_1 < x_2$ là $S = \frac{|a|(x_2 - x_1)^3}{6}$.

---
[⬅ Quay lại danh mục chương](./README.md)
