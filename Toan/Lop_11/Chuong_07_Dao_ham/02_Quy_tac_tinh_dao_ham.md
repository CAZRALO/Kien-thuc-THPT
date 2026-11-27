# 📌 Chủ Đề: Quy Tắc Tính Đạo Hàm

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương VII: Đạo Hàm**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Ghi nhớ và vận dụng thành thạo bảng đạo hàm của các hàm số sơ cấp cơ bản (đa thức, căn thức, lượng giác, mũ và lôgarit).
- Áp dụng chính xác các quy tắc tính đạo hàm của tổng, hiệu, tích, thương các hàm số.
- Hiểu và tính được đạo hàm của hàm hợp $y = f(u(x))$ bằng quy tắc dây chuyền.
- Giải được các bài toán rút gọn biểu thức, giải phương trình/bất phương trình chứa đạo hàm và tiếp tuyến.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Quy tắc tính đạo hàm của tổng, hiệu, tích, thương
Giả sử các hàm số $u = u(x)$ và $v = v(x)$ có đạo hàm trên khoảng $J$. Khi đó trên $J$ ta có:
- Đạo hàm tổng, hiệu: $(u \pm v)' = u' \pm v'$.
- Đạo hàm tích: $(u \cdot v)' = u'v + uv'$. Đặc biệt với hằng số $k$: $(k \cdot u)' = k \cdot u'$.
- Đạo hàm thương (với $v(x) \neq 0$):
  $$\left(\frac{u}{v}\right)' = \frac{u'v - uv'}{v^2}$$
  Hệ quả (nghịch đảo): $\left(\frac{1}{v}\right)' = -\frac{v'}{v^2}$.

### 2. Đạo hàm của hàm hợp
Nếu hàm số $u = g(x)$ có đạo hàm tại $x$ là $u'_x$ và hàm số $y = f(u)$ có đạo hàm tại $u$ là $y'_u$, thì hàm hợp $y = f(g(x))$ có đạo hàm tại $x$ là:
$$y'_x = y'_u \cdot u'_x = f'(u) \cdot u'(x)$$

> [!IMPORTANT]
> **Nguyên tắc vàng khi lấy đạo hàm hàm hợp:** Đạo hàm lớp ngoài theo biến $u$ trước, sau đó **nhân thêm** với $u'(x)$. Tuyệt đối không bỏ sót nhân tử $u'(x)$.

### 3. So sánh đạo hàm hàm sơ cấp và hàm hợp tương ứng
| Nhóm hàm số | Hàm cơ bản theo $x$ | Hàm hợp theo $u = u(x)$ |
| :--- | :--- | :--- |
| Hàm lũy thừa | $(x^n)' = n x^{n-1}$ | $(u^n)' = n u^{n-1} \cdot u'$ |
| Hàm căn thức | $(\sqrt{x})' = \frac{1}{2\sqrt{x}}$ ($x > 0$) | $(\sqrt{u})' = \frac{u'}{2\sqrt{u}}$ ($u > 0$) |
| Hàm lượng giác | $(\sin x)' = \cos x$; $(\cos x)' = -\sin x$ | $(\sin u)' = u'\cos u$; $(\cos u)' = -u'\sin u$ |
| Hàm mũ & lôgarit | $(e^x)' = e^x$; $(\ln x)' = \frac{1}{x}$ | $(e^u)' = u'e^u$; $(\ln u)' = \frac{u'}{u}$ |

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Hàm số | Đạo hàm cơ bản | Điều kiện xác định | Đạo hàm hàm hợp ($u = u(x)$) |
| :--- | :--- | :--- | :--- |
| Hằng số $C$ | $(C)' = 0$ | $x \in \mathbb{R}$ | $(C)' = 0$ |
| Lũy thừa $x^n$ | $(x^n)' = n x^{n-1}$ | $n \in \mathbb{N}^*$ | $(u^n)' = n u^{n-1} u'$ |
| Phân thức $\frac{1}{x}$ | $\left(\frac{1}{x}\right)' = -\frac{1}{x^2}$ | $x \neq 0$ | $\left(\frac{1}{u}\right)' = -\frac{u'}{u^2}$ ($u \neq 0$) |
| Căn bậc hai $\sqrt{x}$ | $(\sqrt{x})' = \frac{1}{2\sqrt{x}}$ | $x > 0$ | $(\sqrt{u})' = \frac{u'}{2\sqrt{u}}$ ($u > 0$) |
| Sin, Cos | $(\sin x)' = \cos x$, $(\cos x)' = -\sin x$ | $x \in \mathbb{R}$ | $(\sin u)' = u'\cos u$, $(\cos u)' = -u'\sin u$ |
| Tan, Cot | $(\tan x)' = \frac{1}{\cos^2 x}$, $(\cot x)' = -\frac{1}{\sin^2 x}$ | $\cos x \neq 0$, $\sin x \neq 0$ | $(\tan u)' = \frac{u'}{\cos^2 u}$, $(\cot u)' = -\frac{u'}{\sin^2 u}$ |
| Hàm mũ $e^x$, $a^x$ | $(e^x)' = e^x$, $(a^x)' = a^x \ln a$ | $0 < a \neq 1$ | $(e^u)' = u'e^u$, $(a^u)' = u' a^u \ln a$ |
| Lôgarit $\ln x$, $\log_a x$ | $(\ln x)' = \frac{1}{x}$, $(\log_a x)' = \frac{1}{x \ln a}$ | $x > 0, 0 < a \neq 1$ | $(\ln u)' = \frac{u'}{u}$, $(\log_a u)' = \frac{u'}{u \ln a}$ ($u > 0$) |

**Công thức giải nhanh phân thức bậc nhất trên bậc nhất:**
$$\left(\frac{ax + b}{cx + d}\right)' = \frac{ad - bc}{(cx + d)^2} \quad \left(x \neq -\frac{d}{c}\right)$$

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart LR
    A["Tính đạo hàm y = F(x)"] --> B{"Cấu trúc biểu thức?"}
    B -->|"Tổng / Hiệu"| C["(u ± v)' = u' ± v'"]
    B -->|"Tích u . v"| D["u'v + uv'"]
    B -->|"Thương u / v"| E["(u'v - uv') / v^2"]
    B -->|"Hàm hợp f(u(x))"| F["f'(u) . u'(x)"]
    C --> G["Áp dụng bảng đạo hàm cơ bản"]
    D --> G
    E --> G
    F --> G
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="34" text-anchor="middle" fill="#38bdf8" font-size="15" font-weight="bold" font-family="sans-serif">QUY TẮC DÂY CHUYỀN (ĐẠO HÀM HÀM HỢP)</text>
  <rect x="35" y="75" width="110" height="65" rx="10" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/>
  <text x="90" y="103" text-anchor="middle" fill="#e2e8f0" font-size="14" font-weight="bold" font-family="sans-serif">Biến x</text>
  <text x="90" y="124" text-anchor="middle" fill="#94a3b8" font-size="12" font-family="sans-serif">Đầu vào</text>
  <rect x="215" y="75" width="110" height="65" rx="10" fill="#1e293b" stroke="#f59e0b" stroke-width="2"/>
  <text x="270" y="103" text-anchor="middle" fill="#f59e0b" font-size="14" font-weight="bold" font-family="sans-serif">u = g(x)</text>
  <text x="270" y="124" text-anchor="middle" fill="#94a3b8" font-size="12" font-family="sans-serif">Hàm trung gian</text>
  <rect x="395" y="75" width="110" height="65" rx="10" fill="#1e293b" stroke="#22c55e" stroke-width="2"/>
  <text x="450" y="103" text-anchor="middle" fill="#22c55e" font-size="14" font-weight="bold" font-family="sans-serif">y = f(u)</text>
  <text x="450" y="124" text-anchor="middle" fill="#94a3b8" font-size="12" font-family="sans-serif">Hàm ngoài</text>
  <line x1="145" y1="107" x2="207" y2="107" stroke="#f59e0b" stroke-width="2.5"/>
  <polygon points="205,101 215,107 205,113" fill="#f59e0b"/>
  <text x="180" y="95" text-anchor="middle" fill="#f59e0b" font-size="13" font-weight="bold" font-family="sans-serif">u'(x)</text>
  <line x1="325" y1="107" x2="387" y2="107" stroke="#22c55e" stroke-width="2.5"/>
  <polygon points="385,101 395,107 385,113" fill="#22c55e"/>
  <text x="360" y="95" text-anchor="middle" fill="#22c55e" font-size="13" font-weight="bold" font-family="sans-serif">f'(u)</text>
  <path d="M 90 140 L 90 198 L 450 198 L 450 148" fill="none" stroke="#ef4444" stroke-width="2.5"/>
  <polygon points="444,150 450,140 456,150" fill="#ef4444"/>
  <rect x="155" y="176" width="230" height="42" rx="8" fill="#0f172a" stroke="#ef4444" stroke-width="2"/>
  <text x="270" y="202" text-anchor="middle" fill="#ef4444" font-size="14" font-weight="bold" font-family="sans-serif">y'(x) = f'(u) . u'(x)</text>
  <text x="270" y="252" text-anchor="middle" fill="#cbd5e1" font-size="12" font-family="sans-serif">Ví dụ: (sin(3x))' = cos(3x) . (3x)' = 3cos(3x)</text>
</svg>
<br><em>Hình 1: Cơ chế nhân nối tiếp các đạo hàm trong quy tắc hàm hợp.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính đạo hàm bằng quy tắc tổng, hiệu, tích, thương
- **Bước 1:** Xác định tập xác định của hàm số (đặc biệt điều kiện mẫu khác $0$, biểu thức trong căn dương, biểu thức trong lôgarit dương).
- **Bước 2:** Phân tách biểu thức từ ngoài vào trong thành tổng, hiệu, tích hoặc thương rồi áp dụng đúng quy tắc.
- **Bước 3:** Rút gọn biểu thức kết quả (quy đồng mẫu hoặc đặt nhân tử chung).

### Dạng 2: Tính đạo hàm của hàm hợp phức tạp
- **Bước 1:** Xác định lớp hàm ngoài cùng và biểu thức trung gian $u(x)$.
- **Bước 2:** Tính đạo hàm lớp ngoài theo $u$, nhân với $u'(x)$; lặp lại quy trình nếu $u(x)$ tiếp tục là hàm hợp.

### Dạng 3: Giải phương trình, bất phương trình chứa $f'(x)$
- **Bước 1:** Tìm điều kiện xác định của hàm số $f(x)$ và tính $f'(x)$.
- **Bước 2:** Đưa điều kiện $f'(x) = 0$ hoặc $f'(x) \ge 0$ về phương trình/bất phương trình đại số hoặc lượng giác quen thuộc và đối chiếu tập xác định.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Tính đạo hàm của các hàm số sau:  
a) $y = x^4 - 2\sqrt{x} + \frac{3}{x} - 5$ ($x > 0$).  
b) $y = \frac{2x + 1}{x - 3}$ ($x \neq 3$).

**Lời giải:**
a) Với $x > 0$, áp dụng quy tắc tổng, hiệu và bảng đạo hàm cơ bản:
$$y' = (x^4)' - 2(\sqrt{x})' + 3\left(\frac{1}{x}\right)' - (5)' = 4x^3 - 2 \cdot \frac{1}{2\sqrt{x}} + 3\left(-\frac{1}{x^2}\right) - 0 = 4x^3 - \frac{1}{\sqrt{x}} - \frac{3}{x^2}$$

b) Với $x \neq 3$, áp dụng quy tắc đạo hàm thương:
$$y' = \frac{(2x + 1)'(x - 3) - (2x + 1)(x - 3)'}{(x - 3)^2} = \frac{2(x - 3) - (2x + 1) \cdot 1}{(x - 3)^2} = \frac{2x - 6 - 2x - 1}{(x - 3)^2} = -\frac{7}{(x - 3)^2}$$

### Ví dụ 2 (Vận dụng)
a) Tính đạo hàm của hàm số $y = e^{2x} \sin(3x)$.  
b) Cho hàm số $f(x) = \ln(x^2 + 1) - \frac{4}{5}x$. Giải bất phương trình $f'(x) \ge 0$.

**Lời giải:**
a) Áp dụng quy tắc đạo hàm tích kết hợp hàm hợp $(e^{2x})' = 2e^{2x}$ và $(\sin 3x)' = 3\cos(3x)$:
$$y' = (e^{2x})'\sin(3x) + e^{2x}(\sin 3x)' = 2e^{2x}\sin(3x) + 3e^{2x}\cos(3x) = e^{2x}\big[2\sin(3x) + 3\cos(3x)\big]$$

b) Vì $x^2 + 1 > 0$ với mọi $x \in \mathbb{R}$ nên hàm số xác định trên $\mathbb{R}$. Ta có:
$$f'(x) = \frac{(x^2 + 1)'}{x^2 + 1} - \frac{4}{5} = \frac{2x}{x^2 + 1} - \frac{4}{5} = \frac{10x - 4x^2 - 4}{5(x^2 + 1)} = \frac{-2(2x^2 - 5x + 2)}{5(x^2 + 1)}$$
Xét bất phương trình $f'(x) \ge 0$: vì $5(x^2 + 1) > 0$ với mọi $x \in \mathbb{R}$, nên:
$$f'(x) \ge 0 \iff 2x^2 - 5x + 2 \le 0 \iff (2x - 1)(x - 2) \le 0 \iff \frac{1}{2} \le x \le 2$$
Vậy tập nghiệm của bất phương trình là $S = \left[\frac{1}{2}; 2\right]$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo & Lỗi sai cần tránh:**
> - **Nhầm dấu lượng giác:** $(\sin x)' = +\cos x$, $(\cos x)' = -\sin x$ (có dấu trừ khi lấy đạo hàm của $\cos$, $\cot$).
> - **Đạo hàm tích/thương:** $(uv)' \neq u'v'$ và $\left(\frac{u}{v}\right)' \neq \frac{u'}{v'}$. Nhớ quy tắc thương có dấu trừ trên tử và bình phương mẫu $v^2$.
> - **Phân biệt $x^n$ và $a^x$:** $(x^n)' = nx^{n-1}$ (biến ở cơ số), còn $(a^x)' = a^x \ln a$ (biến ở số mũ).

---
[⬅ Quay lại danh mục chương](./README.md)
