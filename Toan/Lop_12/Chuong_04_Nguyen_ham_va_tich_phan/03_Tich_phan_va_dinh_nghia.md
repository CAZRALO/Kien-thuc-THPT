# 📌 Chủ Đề: Tích Phân và Định Nghĩa Newton–Leibniz

> **Chương trình:** Toán Học 12 (GDPT 2018)  
> **Chương IV: Nguyên Hàm và Tích Phân**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Hiểu khái niệm diện tích hình thang cong và định nghĩa tích phân theo công thức Newton–Leibniz.
- Nắm vững ý nghĩa hình học của tích phân khi hàm số liên tục và không âm trên đoạn $[a; b]$.
- Vận dụng thành thạo các tính chất tuyến tính, tính chất chèn cận, đổi cận của tích phân.
- Tính được tích phân của các hàm số cơ bản và hàm số cho bởi nhiều công thức (hàm trị tuyệt đối, hàm phân nhánh) hoặc tích phân hàm ẩn đơn giản.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Định nghĩa tích phân (Công thức Newton–Leibniz)
Cho hàm số $f(x)$ liên tục trên đoạn $[a; b]$. Giả sử $F(x)$ là một nguyên hàm của $f(x)$ trên $[a; b]$.
Hiệu số $F(b) - F(a)$ không phụ thuộc vào việc chọn nguyên hàm $F(x)$ và được gọi là **tích phân từ $a$ đến $b$** của hàm số $f(x)$, kí hiệu là $\int_a^b f(x)\,dx$:
$$\int_a^b f(x)\,dx = F(x)\Big|_a^b = F(b) - F(a)$$
Trong đó: $\int_a^b$ là dấu tích phân, $a$ là **cận dưới**, $b$ là **cận trên**, $f(x)\,dx$ là biểu thức dưới dấu tích phân.

### 2. Ý nghĩa hình học của tích phân
Nếu hàm số $y = f(x)$ liên tục và không âm ($f(x) \ge 0$) trên đoạn $[a; b]$ thì tích phân $\int_a^b f(x)\,dx$ chính là **diện tích $S$ của hình thang cong** giới hạn bởi đồ thị $y = f(x)$, trục hoành $Ox$ và hai đường thẳng $x = a$, $x = b$:
$$S = \int_a^b f(x)\,dx$$

### 3. Bản chất và lưu ý quan trọng
- **Tích phân là một số thực** (hằng số), còn nguyên hàm là một họ các hàm số.
- Tích phân chỉ phụ thuộc vào hàm $f$ và hai cận $a, b$, **không phụ thuộc vào kí hiệu biến lấy tích phân**:
  $$\int_a^b f(x)\,dx = \int_a^b f(t)\,dt = \int_a^b f(u)\,du$$

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Tên Tính Chất / Quy Tắc | Biểu Thức Toán Học | Ghi Chú Quan Trọng |
|:---|:---|:---|
| **Công thức Newton–Leibniz** | $\int_a^b f(x)\,dx = F(b) - F(a)$ | $F'(x) = f(x)$ trên $[a; b]$ |
| **Cận trùng nhau & Đảo cận** | $\int_a^a f(x)\,dx = 0$; $\quad \int_a^b f(x)\,dx = -\int_b^a f(x)\,dx$ | Đổi chỗ hai cận thì đổi dấu tích phân |
| **Tính chất nhân hằng số** | $\int_a^b k\cdot f(x)\,dx = k\int_a^b f(x)\,dx$ | Với mọi hằng số $k \in \mathbb{R}$ |
| **Tính chất tổng, hiệu** | $\int_a^b [f(x) \pm g(x)]\,dx = \int_a^b f(x)\,dx \pm \int_a^b g(x)\,dx$ | Tách tích phân của tổng hoặc hiệu |
| **Tính chất cộng tính (chèn cận)** | $\int_a^b f(x)\,dx = \int_a^c f(x)\,dx + \int_c^b f(x)\,dx$ | Đúng với mọi $c \in [a; b]$ (hoặc $a, b, c$ thuộc $K$) |
| **Tích phân hàm bất đẳng thức** | Nếu $f(x) \ge g(x), \forall x \in [a; b]$ thì $\int_a^b f(x)\,dx \ge \int_a^b g(x)\,dx$ | Lưu ý điều kiện $a < b$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart LR
    A["Tích phân I = ∫[a đến b] f(x) dx"] --> B["Tìm một nguyên hàm F(x)"]
    A --> C["Áp dụng tính chất"]
    B --> D["Newton-Leibniz: F(b) - F(a)"]
    C --> C1["Tuyến tính: tách tổng, đưa hằng số k ra ngoài"]
    C --> C2["Chèn cận c: ∫[a,b] = ∫[a,c] + ∫[c,b]"]
    C --> C3["Đảo cận: ∫[a,b] = -∫[b,a]"]
    D --> E["Giá trị là một hằng số thực"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" fill="#f8fafc" font-family="sans-serif" font-size="14" font-weight="bold" text-anchor="middle">Ý NGHĨA HÌNH HỌC CỦA TÍCH PHÂN (f(x) ≥ 0 TRÊN [a; b])</text>
  
  <!-- Shaded area under curve y = f(x) -->
  <path d="M 140 220 L 140 155 C 210 155, 250 85, 390 100 L 390 220 Z" fill="#38bdf8" fill-opacity="0.28"/>
  
  <!-- Vertical bounds -->
  <line x1="140" y1="155" x2="140" y2="220" stroke="#22c55e" stroke-width="2" stroke-dasharray="4 3"/>
  <line x1="390" y1="100" x2="390" y2="220" stroke="#22c55e" stroke-width="2" stroke-dasharray="4 3"/>
  
  <!-- Axes -->
  <line x1="50" y1="220" x2="490" y2="220" stroke="#94a3b8" stroke-width="2"/>
  <polygon points="490,215 500,220 490,225" fill="#94a3b8"/>
  <line x1="80" y1="255" x2="80" y2="48" stroke="#94a3b8" stroke-width="2"/>
  <polygon points="75,48 80,38 85,48" fill="#94a3b8"/>
  
  <!-- Labels for axes -->
  <text x="504" y="224" fill="#cbd5e1" font-family="sans-serif" font-size="13" font-weight="bold">x</text>
  <text x="66" y="48" fill="#cbd5e1" font-family="sans-serif" font-size="13" font-weight="bold">y</text>
  <text x="66" y="236" fill="#cbd5e1" font-family="sans-serif" font-size="12">O</text>
  
  <!-- Curve y = f(x) -->
  <path d="M 95 150 C 170 165, 245 75, 445 108" fill="none" stroke="#38bdf8" stroke-width="3"/>
  <text x="415" y="88" fill="#38bdf8" font-family="sans-serif" font-size="13" font-weight="bold">y = f(x)</text>
  
  <!-- Points a, b and S -->
  <circle cx="140" cy="220" r="3.5" fill="#22c55e"/>
  <text x="140" y="240" fill="#22c55e" font-family="sans-serif" font-size="13" font-weight="bold" text-anchor="middle">a</text>
  <circle cx="390" cy="220" r="3.5" fill="#22c55e"/>
  <text x="390" y="240" fill="#22c55e" font-family="sans-serif" font-size="13" font-weight="bold" text-anchor="middle">b</text>
  
  <!-- Formula callout -->
  <rect x="195" y="148" width="155" height="44" rx="8" fill="#0f172a" fill-opacity="0.85" stroke="#f59e0b" stroke-width="1.5"/>
  <text x="272" y="167" fill="#fde68a" font-family="sans-serif" font-size="12" font-weight="bold" text-anchor="middle">S = ∫[a→b] f(x) dx</text>
  <text x="272" y="184" fill="#f59e0b" font-family="sans-serif" font-size="12" font-weight="bold" text-anchor="middle">= F(b) - F(a)</text>
</svg>
<br><em>Hình 1: Hình thang cong giới hạn bởi $y = f(x) \ge 0$, trục $Ox$ và hai đường thẳng $x = a$, $x = b$.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính tích phân trực tiếp bằng công thức Newton–Leibniz
- **Bước 1:** Biến đổi hàm $f(x)$ về tổng/hiệu các hàm sơ cấp cơ bản hoặc mở rộng dạng $f(ax+b)$.
- **Bước 2:** Tìm một nguyên hàm $F(x)$ của $f(x)$ (chọn $C = 0$).
- **Bước 3:** Thay cận $b$ và $a$ để tính hiệu $F(b) - F(a)$.

### Dạng 2: Tích phân hàm chứa dấu giá trị tuyệt đối hoặc hàm nhiều công thức
- **Bước 1:** Xét dấu biểu thức trong dấu giá trị tuyệt đối (hoặc xác định điểm chuyển công thức $c \in (a; b)$).
- **Bước 2:** Sử dụng tính chất chèn cận $\int_a^b f(x)\,dx = \int_a^c f(x)\,dx + \int_c^b f(x)\,dx$ để tách thành các tích phân trên từng đoạn không đổi dấu.
- **Bước 3:** Khử dấu giá trị tuyệt đối hoặc thay công thức tương ứng trên mỗi đoạn rồi tính bằng Newton–Leibniz.

### Dạng 3: Vận dụng tính chất tích phân và phép đổi biến cận đối xứng
- Áp dụng khi biết giá trị $\int_a^b f(x)\,dx$ và cần tính tích phân tổ hợp tuyến tính, chèn cận, hoặc phương trình hàm dạng $m f(x) + n f(a + b - x) = g(x)$ (lấy tích phân hai vế trên $[a; b]$ và đặt $t = a + b - x$).

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Tính tích phân $I = \int_1^2 \left(3x^2 - \frac{2}{x}\right)\,dx$.

**Lời giải:**
- Hàm số $f(x) = 3x^2 - \frac{2}{x}$ liên tục trên đoạn $[1; 2]$.
- Một nguyên hàm của $f(x)$ trên $[1; 2]$ là $F(x) = x^3 - 2\ln|x|$.
- Áp dụng công thức Newton–Leibniz:
  $$I = \left(x^3 - 2\ln|x|\right)\Big|_1^2 = \left(2^3 - 2\ln 2\right) - \left(1^3 - 2\ln 1\right) = (8 - 2\ln 2) - (1 - 0) = 7 - 2\ln 2$$

### Ví dụ 2 (Vận dụng)
Cho hàm số $f(x)$ liên tục trên đoạn $[0; 2]$ và thỏa mãn $f(x) + 2f(2 - x) = 3x^2$ với mọi $x \in [0; 2]$. Tính tích phân $K = \int_0^2 f(x)\,dx$.

**Lời giải:**
- Lấy tích phân hai vế trên đoạn $[0; 2]$:
  $$\int_0^2 f(x)\,dx + 2\int_0^2 f(2 - x)\,dx = \int_0^2 3x^2\,dx$$
- Xét $J = \int_0^2 f(2 - x)\,dx$. Đặt $t = 2 - x \Rightarrow dt = -dx$.
  - Đổi cận: $x = 0 \Rightarrow t = 2$; $x = 2 \Rightarrow t = 0$.
  - Khi đó:
    $$J = \int_2^0 f(t)(-dt) = \int_0^2 f(t)\,dt = \int_0^2 f(x)\,dx = K$$
- Tính vế phải:
  $$\int_0^2 3x^2\,dx = x^3\Big|_0^2 = 2^3 - 0^3 = 8$$
- Thay vào đẳng thức ban đầu:
  $$K + 2K = 8 \Leftrightarrow 3K = 8 \Leftrightarrow K = \frac{8}{3}$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Ghi nhớ vàng khi làm bài tập Tích phân:**
> - **Đổi biến nhớ đổi cận:** Khi đặt $t = u(x)$ trong tích phân $\int_a^b f(x)\,dx$, phải đổi ngay hai cận $a, b$ sang $u(a), u(b)$ và **không cần trả lại biến $x$**.
> - **Cận đối xứng $[-a; a]$:** Nếu $f(x)$ là hàm lẻ thì $\int_{-a}^a f(x)\,dx = 0$; nếu $f(x)$ là hàm chẵn thì $\int_{-a}^a f(x)\,dx = 2\int_0^a f(x)\,dx$.
> - **Sai lầm hay gặp:** Tính sai dấu của $F(b) - F(a)$ khi có dấu trừ ở cận dưới (nhất là hàm lượng giác tại $x = 0$ vì $\cos 0 = 1 \ne 0$, $e^0 = 1 \ne 0$).
> - **Kiểm tra máy tính:** Có thể bấm trực tiếp phím $\int_\square^\square$ trên máy tính cầm tay để kiểm tra kết quả số của mọi tích phân xác định.

---
[⬅ Quay lại danh mục chương](./README.md)
