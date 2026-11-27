# 📌 Chủ Đề: Hàm Số Lượng Giác

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương I: Hàm Số Lượng Giác và Phương Trình Lượng Giác**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nhận biết khái niệm hàm số chẵn, hàm số lẻ và hàm số tuần hoàn, tìm được chu kì của các hàm số lượng giác cơ bản.
- Xác định được tập xác định và tập giá trị của 4 hàm số $y = \sin x$, $y = \cos x$, $y = \tan x$, $y = \cot x$.
- Mô tả được tính biến thiên (đồng biến, nghịch biến) và vẽ đúng đồ thị của 4 hàm số lượng giác cơ bản.
- Vận dụng tính chất bị chặn $-1 \le \sin x \le 1$, $-1 \le \cos x \le 1$ để tìm GTLN – GTNN và giải quyết bài toán thực tiễn (dao động điều hòa, thủy triều, sóng âm).

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Tính chẵn – lẻ và tính tuần hoàn của hàm số
- Cho hàm số $y = f(x)$ có tập xác định $D$ đối xứng qua $0$ (tức $\forall x \in D \implies -x \in D$):
  - $f$ là **hàm số chẵn** nếu $f(-x) = f(x)$ với mọi $x \in D$ (đồ thị đối xứng qua trục $Oy$).
  - $f$ là **hàm số lẻ** nếu $f(-x) = -f(x)$ với mọi $x \in D$ (đồ thị đối xứng qua gốc $O$).
- Hàm số $y = f(x)$ gọi là **tuần hoàn** nếu tồn tại số $T \neq 0$ sao cho với mọi $x \in D$: $x \pm T \in D$ và $f(x + T) = f(x)$. Số dương $T$ nhỏ nhất (nếu có) gọi là **chu kì** của hàm số.

### 2. Bảng tổng hợp tính chất 4 hàm số lượng giác cơ bản
| Tính chất | $y = \sin x$ | $y = \cos x$ | $y = \tan x$ | $y = \cot x$ |
| :--- | :---: | :---: | :---: | :---: |
| **Tập xác định** | $\mathbb{R}$ | $\mathbb{R}$ | $\mathbb{R} \setminus \left\{\frac{\pi}{2} + k\pi \mid k \in \mathbb{Z}\right\}$ | $\mathbb{R} \setminus \{k\pi \mid k \in \mathbb{Z}\}$ |
| **Tập giá trị** | $[-1; 1]$ | $[-1; 1]$ | $\mathbb{R}$ | $\mathbb{R}$ |
| **Tính chẵn, lẻ** | Hàm lẻ | Hàm chẵn | Hàm lẻ | Hàm lẻ |
| **Chu kì tuần hoàn** | $T = 2\pi$ | $T = 2\pi$ | $T = \pi$ | $T = \pi$ |
| **Đồng biến trên** | $\left(-\frac{\pi}{2} + k2\pi; \frac{\pi}{2} + k2\pi\right)$ | $(-\pi + k2\pi; k2\pi)$ | $\left(-\frac{\pi}{2} + k\pi; \frac{\pi}{2} + k\pi\right)$ | Không có |
| **Nghịch biến trên** | $\left(\frac{\pi}{2} + k2\pi; \frac{3\pi}{2} + k2\pi\right)$ | $(k2\pi; \pi + k2\pi)$ | Không có | $(k\pi; \pi + k\pi)$ |

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

### 1. Điều kiện xác định của các hàm số lượng giác thường gặp
$$\tan\big(u(x)\big)\text{ xác định} \iff u(x) \neq \frac{\pi}{2} + k\pi \quad (k \in \mathbb{Z})$$
$$\cot\big(u(x)\big)\text{ xác định} \iff u(x) \neq k\pi \quad (k \in \mathbb{Z})$$

### 2. Chu kì của hàm số lượng giác biến đổi ($a \neq 0$)
$$y = A\sin(ax + b) + c \implies T = \frac{2\pi}{|a|}, \qquad\qquad y = A\cos(ax + b) + c \implies T = \frac{2\pi}{|a|}$$
$$y = A\tan(ax + b) + c \implies T = \frac{\pi}{|a|}, \qquad\qquad y = A\cot(ax + b) + c \implies T = \frac{\pi}{|a|}$$

### 3. Tính bị chặn phục vụ tìm GTLN – GTNN
$$-1 \le \sin(u) \le 1, \qquad -1 \le \cos(u) \le 1, \qquad 0 \le \sin^2(u) \le 1, \qquad 0 \le \cos^2(u) \le 1$$

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Hàm số lượng giác"] --> B["y = sin x và y = cos x"]
    A --> C["y = tan x và y = cot x"]
    B --> B1["TXĐ: R; TGT: [-1; 1]; Chu kì T = 2pi"]
    B --> B2["sin x lẻ (đối xứng O); cos x chẵn (đối xứng Oy)"]
    C --> C1["TXĐ loại điểm làm mẫu bằng 0; TGT: R; Chu kì T = pi"]
    C --> C2["Đều là hàm lẻ; tan đồng biến, cot nghịch biến từng khoảng"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="24" fill="#f8fafc" font-size="14" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">ĐỒ THỊ HÀM SỐ y = sin x VÀ y = cos x TRÊN [-π; 2π]</text>
  <!-- Grid & bounds y = 1 and y = -1 -->
  <line x1="45" y1="80" x2="500" y2="80" stroke="#334155" stroke-width="1" stroke-dasharray="4,4"/>
  <line x1="45" y1="220" x2="500" y2="220" stroke="#334155" stroke-width="1" stroke-dasharray="4,4"/>
  <!-- Axes: Origin at x=190 (0), y=150; pi = 130px, 1 unit = 70px -->
  <line x1="45" y1="150" x2="505" y2="150" stroke="#64748b" stroke-width="1.5"/>
  <line x1="190" y1="45" x2="190" y2="255" stroke="#64748b" stroke-width="1.5"/>
  <polygon points="505,150 497,146 497,154" fill="#64748b"/>
  <polygon points="190,45 186,53 194,53" fill="#64748b"/>
  <!-- Tick marks on x-axis: -pi=60, -pi/2=125, 0=190, pi/2=255, pi=320, 3pi/2=385, 2pi=450 -->
  <line x1="60" y1="146" x2="60" y2="154" stroke="#94a3b8" stroke-width="1.2"/>
  <line x1="125" y1="146" x2="125" y2="154" stroke="#94a3b8" stroke-width="1.2"/>
  <line x1="255" y1="146" x2="255" y2="154" stroke="#94a3b8" stroke-width="1.2"/>
  <line x1="320" y1="146" x2="320" y2="154" stroke="#94a3b8" stroke-width="1.2"/>
  <line x1="385" y1="146" x2="385" y2="154" stroke="#94a3b8" stroke-width="1.2"/>
  <line x1="450" y1="146" x2="450" y2="154" stroke="#94a3b8" stroke-width="1.2"/>
  <!-- y = sin x (solid cyan) -->
  <path d="M 60 150 C 82 195 103 220 125 220 C 147 220 168 195 190 150 C 212 105 233 80 255 80 C 277 80 298 105 320 150 C 342 195 363 220 385 220 C 407 220 428 195 450 150" fill="none" stroke="#38bdf8" stroke-width="2.6"/>
  <!-- y = cos x (dashed green) -->
  <path d="M 60 220 C 82 220 103 195 125 150 C 147 105 168 80 190 80 C 212 80 233 105 255 150 C 277 195 298 220 320 220 C 342 220 363 195 385 150 C 407 105 428 80 450 80" fill="none" stroke="#22c55e" stroke-width="2.4" stroke-dasharray="6,4"/>
  <!-- Period arrow T = 2pi -->
  <line x1="190" y1="242" x2="450" y2="242" stroke="#f59e0b" stroke-width="1.8"/>
  <polygon points="190,242 198,238 198,246" fill="#f59e0b"/>
  <polygon points="450,242 442,238 442,246" fill="#f59e0b"/>
  <text x="320" y="256" fill="#f59e0b" font-size="11" font-weight="bold" text-anchor="middle" font-family="Arial">Chu kì T = 2π</text>
  <!-- Labels -->
  <text x="178" y="84" fill="#cbd5e1" font-size="11" text-anchor="end" font-family="Arial">1</text>
  <text x="178" y="224" fill="#cbd5e1" font-size="11" text-anchor="end" font-family="Arial">-1</text>
  <text x="182" y="165" fill="#94a3b8" font-size="11" font-family="Arial">O</text>
  <text x="60" y="167" fill="#cbd5e1" font-size="11" text-anchor="middle" font-family="Arial">-π</text>
  <text x="125" y="167" fill="#cbd5e1" font-size="11" text-anchor="middle" font-family="Arial">-π/2</text>
  <text x="255" y="167" fill="#cbd5e1" font-size="11" text-anchor="middle" font-family="Arial">π/2</text>
  <text x="320" y="167" fill="#cbd5e1" font-size="11" text-anchor="middle" font-family="Arial">π</text>
  <text x="385" y="167" fill="#cbd5e1" font-size="11" text-anchor="middle" font-family="Arial">3π/2</text>
  <text x="450" y="167" fill="#cbd5e1" font-size="11" text-anchor="middle" font-family="Arial">2π</text>
  <text x="510" y="154" fill="#94a3b8" font-size="11" font-family="Arial">x</text>
  <text x="197" y="52" fill="#94a3b8" font-size="11" font-family="Arial">y</text>
  <!-- Legend -->
  <line x1="340" y1="48" x2="365" y2="48" stroke="#38bdf8" stroke-width="2.6"/>
  <text x="372" y="52" fill="#38bdf8" font-size="11" font-weight="bold" font-family="Arial">y = sin x</text>
  <line x1="435" y1="48" x2="460" y2="48" stroke="#22c55e" stroke-width="2.4" stroke-dasharray="5,3"/>
  <text x="467" y="52" fill="#22c55e" font-size="11" font-weight="bold" font-family="Arial">y = cos x</text>
</svg>
<br><em>Hình 3.1: Đồ thị hàm số $y = \sin x$ và $y = \cos x$ cùng có tập giá trị $[-1; 1]$ và chu kì $T = 2\pi$.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

- **Dạng 1: Tìm tập xác định của hàm số lượng giác**
  - **Bước 1:** Đặt điều kiện mẫu thức khác $0$, biểu thức dưới căn bậc chẵn $\ge 0$.
  - **Bước 2:** Nếu có $\tan u(x)$ thì đặt $u(x) \neq \frac{\pi}{2} + k\pi$; nếu có $\cot u(x)$ thì đặt $u(x) \neq k\pi$ ($k \in \mathbb{Z}$).
  - **Bước 3:** Giải các điều kiện và kết luận tập xác định $D$.

- **Dạng 2: Xét tính chẵn, lẻ và tìm chu kì hàm số**
  - **Bước 1:** Tìm tập xác định $D$ và kiểm tra xem $x \in D \implies -x \in D$ có đúng không (nếu không thì hàm không chẵn, không lẻ).
  - **Bước 2:** Tính $f(-x)$ và so sánh với $f(x)$ và $-f(x)$ bằng công thức góc đối ($\cos(-x) = \cos x$, $\sin(-x) = -\sin x$).

- **Dạng 3: Tìm giá trị lớn nhất (GTLN) và giá trị nhỏ nhất (GTNN)**
  - **Bước 1:** Đưa hàm số về dạng bậc nhất theo $\sin u$ hoặc $\cos u$, hoặc đặt ẩn phụ $t = \sin x \in [-1; 1]$ (hay $t = \cos x \in [-1; 1]$) để đưa về tam thức bậc hai $f(t)$.
  - **Bước 2:** Đánh giá chặn hai đầu và chỉ ra dấu "$=$" xảy ra tại giá trị $x$ cụ thể.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
a) Tìm tập xác định của hàm số $y = \tan\left(2x - \frac{\pi}{3}\right)$.  
b) Xét tính chẵn – lẻ của hàm số $f(x) = \frac{\sin x}{1 + \cos x}$.

**Lời giải:**
- a) Hàm số xác định khi $2x - \frac{\pi}{3} \neq \frac{\pi}{2} + k\pi \iff 2x \neq \frac{5\pi}{6} + k\pi \iff x \neq \frac{5\pi}{12} + k\frac{\pi}{2}$ ($k \in \mathbb{Z}$).  
  Vậy tập xác định là $D = \mathbb{R} \setminus \left\{\frac{5\pi}{12} + k\frac{\pi}{2} \mid k \in \mathbb{Z}\right\}$.
- b) Điều kiện: $1 + \cos x \neq 0 \iff \cos x \neq -1 \iff x \neq \pi + k2\pi$ ($k \in \mathbb{Z}$).  
  Tập xác định $D = \mathbb{R} \setminus \{\pi + k2\pi \mid k \in \mathbb{Z}\}$ là tập đối xứng qua $0$.  
  Với mọi $x \in D$, ta có:
  $$f(-x) = \frac{\sin(-x)}{1 + \cos(-x)} = \frac{-\sin x}{1 + \cos x} = -f(x).$$
  Vậy $f(x)$ là **hàm số lẻ**.

### Ví dụ 2 (Vận dụng)
Tìm giá trị lớn nhất và giá trị nhỏ nhất của hàm số $y = \cos^2 x + 2\sin x + 2$.

**Lời giải:**
- Sử dụng $\cos^2 x = 1 - \sin^2 x$, ta biến đổi hàm số về theo $\sin x$:
  $$y = 1 - \sin^2 x + 2\sin x + 2 = -\sin^2 x + 2\sin x + 3.$$
- Đặt $t = \sin x$. Với $x \in \mathbb{R}$ thì $t \in [-1; 1]$, bài toán trở thành tìm GTLN, GTNN của $g(t) = -t^2 + 2t + 3 = -(t - 1)^2 + 4$ trên đoạn $[-1; 1]$.
- Vì $t \in [-1; 1]$ nên $-2 \le t - 1 \le 0 \implies 0 \le (t - 1)^2 \le 4 \implies 0 \le -(t - 1)^2 + 4 \le 4$.
- Kết luận:
  - $\max\limits_{\mathbb{R}} y = 4$, đạt được khi $t = 1 \iff \sin x = 1 \iff x = \frac{\pi}{2} + k2\pi$ ($k \in \mathbb{Z}$).
  - $\min\limits_{\mathbb{R}} y = 0$, đạt được khi $t = -1 \iff \sin x = -1 \iff x = -\frac{\pi}{2} + k2\pi$ ($k \in \mathbb{Z}$).

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Ghi nhớ nhanh về hàm số lượng giác:**
> - **Hàm chẵn duy nhất** trong 4 hàm cơ bản là $y = \cos x$; ba hàm còn lại ($\sin x, \tan x, \cot x$) đều là **hàm lẻ**.
> - **Chu kì:** $\sin, \cos$ tuần hoàn với chu kì $2\pi$; $\tan, \cot$ tuần hoàn với chu kì $\pi$.
> - **Khi tìm GTLN – GTNN của hàm bậc hai theo $\sin x, \cos x$:** Bắt buộc nhớ điều kiện miền giá trị của ẩn phụ là $t \in [-1; 1]$, tránh nhận nhầm điểm cực trị nằm ngoài $[-1; 1]$.

---
[⬅ Quay lại danh mục chương](./README.md)
