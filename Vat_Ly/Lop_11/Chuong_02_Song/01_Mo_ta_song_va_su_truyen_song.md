# 📌 Chủ Đề: Mô Tả Sóng và Sự Truyền Sóng

> **Chương trình:** Vật Lí 11 (GDPT 2018)  
> **Chương II: Sóng Cơ và Sóng Âm**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Trình bày được khái niệm sóng cơ, cơ chế truyền sóng và giải thích được vì sao sóng cơ truyền được năng lượng mà không truyền vật chất.
- Phân biệt được sóng ngang và sóng dọc dựa trên phương dao động và phương truyền sóng, nêu rõ môi trường truyền tương ứng.
- Xác định được các đại lượng đặc trưng của sóng: biên độ, chu kì, tần số, tốc độ truyền sóng, bước sóng và cường độ sóng.
- Viết và vận dụng được phương trình sóng cơ, tính độ lệch pha giữa hai điểm trên cùng phương truyền sóng.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Sóng cơ và sự truyền sóng
- **Định nghĩa:** Sóng cơ là dao động cơ lan truyền trong một môi trường vật chất đàn hồi theo thời gian.
- **Bản chất:** Khi có sóng truyền qua, các phần tử vật chất chỉ dao động quanh vị trí cân bằng của chúng, **không chuyển dời theo sóng**, trong khi pha dao động và **năng lượng sóng** được truyền đi.
- **Điều kiện truyền:** Sóng cơ truyền được trong các môi trường rắn, lỏng, khí; **không truyền được trong chân không**.

### 2. Phân loại sóng cơ: Sóng ngang và sóng dọc
| Tiêu chí | Sóng ngang | Sóng dọc |
| :--- | :--- | :--- |
| **Phương dao động** | Vuông góc ($\perp$) với phương truyền sóng | Trùng ($\parallel$) với phương truyền sóng |
| **Môi trường truyền** | Chất rắn và bề mặt chất lỏng | Chất rắn, chất lỏng và chất khí |
| **Ví dụ** | Sóng trên mặt nước, sóng trên dây đàn hồi | Sóng âm trong không khí, sóng trên lò xo nén giãn |

### 3. Các đại lượng đặc trưng của sóng
- **Biên độ sóng ($A$):** Biên độ dao động của một phần tử môi trường có sóng truyền qua (đơn vị: $\text{m}$).
- **Chu kì ($T$) và Tần số ($f$):** Chu kì và tần số dao động của các phần tử môi trường. Trong quá trình truyền sóng qua các môi trường khác nhau, $f$ và $T$ **không đổi**.
- **Tốc độ truyền sóng ($v$):** Tốc độ lan truyền pha dao động trong môi trường, phụ thuộc vào bản chất môi trường (tính đàn hồi, mật độ) và nhiệt độ: thông thường $v_{\text{rắn}} > v_{\text{lỏng}} > v_{\text{khí}}$.
- **Bước sóng ($\lambda$):** Quãng đường sóng truyền đi được trong một chu kì, đồng thời là **khoảng cách ngắn nhất giữa hai điểm trên cùng một phương truyền sóng dao động cùng pha**.
- **Cường độ sóng ($I$):** Năng lượng sóng truyền qua một đơn vị diện tích vuông góc với phương truyền sóng trong một đơn vị thời gian.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Đại lượng | Công thức | Giải thích & Đơn vị |
| :--- | :--- | :--- |
| **Bước sóng** | $$\lambda = v \cdot T = \frac{v}{f}$$ | $\lambda$ ($\text{m}$), $v$ ($\text{m/s}$), $T$ ($\text{s}$), $f$ ($\text{Hz}$) |
| **Cường độ sóng** | $$I = \frac{E}{S \cdot \Delta t} = \frac{\mathcal{P}}{S}$$ | $I$ ($\text{W/m}^2$), $E$ ($\text{J}$), $\mathcal{P}$ ($\text{W}$), $S$ ($\text{m}^2$) |
| **Phương trình sóng tại nguồn $O$** | $$u_O = A \cos(\omega t + \varphi_0)$$ | $\omega = 2\pi f = \frac{2\pi}{T}$ ($\text{rad/s}$), $A$ ($\text{m}$) |
| **Phương trình sóng tại $M$ cách $O$ đoạn $x$** | $$u_M = A \cos\left(\omega t + \varphi_0 - \frac{2\pi x}{\lambda}\right)$$ | Sóng truyền từ $O$ đến $M$ theo chiều dương trục $Ox$ |
| **Độ lệch pha hai điểm cách nhau $d$** | $$\Delta \varphi = \frac{2\pi d}{\lambda}$$ | $\Delta \varphi$ ($\text{rad}$), $d$ ($\text{m}$) trên cùng phương truyền |

**Các trường hợp pha đặc biệt trên cùng phương truyền sóng ($k \in \mathbb{N}$):**
- **Cùng pha:** $\Delta \varphi = 2k\pi \Rightarrow d = k\lambda$.
- **Ngược pha:** $\Delta \varphi = (2k + 1)\pi \Rightarrow d = \left(k + \frac{1}{2}\right)\lambda$.
- **Vuông pha:** $\Delta \varphi = \left(k + \frac{1}{2}\right)\pi \Rightarrow d = \left(k + \frac{1}{2}\right)\frac{\lambda}{2}$.

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Sóng cơ học"] --> B["Phân loại theo phương dao động"]
    A --> C["Các đại lượng đặc trưng"]
    A --> D["Phương trình sóng và độ lệch pha"]
    B --> B1["Sóng ngang: dao động vuông góc truyền sóng"]
    B --> B2["Sóng dọc: dao động trùng phương truyền sóng"]
    C --> C1["Tần số f và chu kì T không đổi khi qua môi trường"]
    C --> C2["Tốc độ truyền v phụ thuộc bản chất môi trường"]
    C --> C3["Bước sóng lambda = v.T = v/f"]
    D --> D1["uM trễ pha hơn uO một lượng 2.pi.x / lambda"]
    D --> D2["Cùng pha: d = k.lambda; Ngược pha: d = k+0.5 lambda"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" fill="#f8fafc" font-family="sans-serif" font-size="14" font-weight="bold" text-anchor="middle">ĐỒ THỊ SÓNG CƠ TẠI MỘT THỜI ĐIỂM t (u theo x)</text>
  <!-- Trục tọa độ -->
  <line x1="50" y1="150" x2="500" y2="150" stroke="#94a3b8" stroke-width="1.5"/>
  <polygon points="500,150 492,146 492,154" fill="#94a3b8"/>
  <line x1="60" y1="245" x2="60" y2="55" stroke="#94a3b8" stroke-width="1.5"/>
  <polygon points="60,55 56,63 64,63" fill="#94a3b8"/>
  <text x="512" y="154" fill="#cbd5e1" font-family="sans-serif" font-size="13">x</text>
  <text x="48" y="62" fill="#cbd5e1" font-family="sans-serif" font-size="13">u</text>
  <text x="44" y="164" fill="#cbd5e1" font-family="sans-serif" font-size="12">O</text>
  <!-- Đường biên độ +A, -A -->
  <line x1="60" y1="85" x2="480" y2="85" stroke="#334155" stroke-dasharray="4,4"/>
  <line x1="60" y1="215" x2="480" y2="215" stroke="#334155" stroke-dasharray="4,4"/>
  <text x="34" y="89" fill="#22c55e" font-family="sans-serif" font-size="12">+A</text>
  <text x="34" y="219" fill="#22c55e" font-family="sans-serif" font-size="12">-A</text>
  <!-- Đường hình sin 2 chu kì từ x=60 đến x=460 (lambda = 200px) -->
  <path d="M 60 85 Q 85 85 110 150 T 160 215 T 210 150 T 260 85 T 310 150 T 360 215 T 410 150 T 460 85" fill="none" stroke="#38bdf8" stroke-width="3"/>
  <!-- Đánh dấu bước sóng lambda -->
  <line x1="60" y1="85" x2="60" y2="58" stroke="#f59e0b" stroke-dasharray="3,3"/>
  <line x1="260" y1="85" x2="260" y2="58" stroke="#f59e0b" stroke-dasharray="3,3"/>
  <line x1="62" y1="66" x2="258" y2="66" stroke="#f59e0b" stroke-width="2"/>
  <polygon points="60,66 68,62 68,70" fill="#f59e0b"/>
  <polygon points="260,66 252,62 252,70" fill="#f59e0b"/>
  <text x="160" y="60" fill="#f59e0b" font-family="sans-serif" font-size="13" font-weight="bold" text-anchor="middle">Bước sóng λ</text>
  <!-- Chiều truyền sóng v -->
  <line x1="330" y1="245" x2="440" y2="245" stroke="#ef4444" stroke-width="2.5"/>
  <polygon points="445,245 435,240 435,250" fill="#ef4444"/>
  <text x="385" y="264" fill="#ef4444" font-family="sans-serif" font-size="12" font-weight="bold" text-anchor="middle">Chiều truyền sóng v</text>
  <!-- Đánh dấu hai điểm cùng pha và ngược pha -->
  <circle cx="60" cy="85" r="4.5" fill="#22c55e"/>
  <circle cx="260" cy="85" r="4.5" fill="#22c55e"/>
  <circle cx="160" cy="215" r="4.5" fill="#ef4444"/>
  <text x="160" y="233" fill="#ef4444" font-family="sans-serif" font-size="11" text-anchor="middle">Ngược pha với O (x = λ/2)</text>
</svg>
<br><em>Hình 1: Biểu diễn bước sóng $\lambda$, biên độ $A$ và chiều truyền sóng trên đồ thị li độ $u(x)$.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Xác định các đại lượng đặc trưng của sóng ($\lambda, v, f, T$)
- **Phương pháp:**
  - Nếu biết khoảng cách giữa $N$ đỉnh sóng (hoặc $N$ ngọn sóng) liên tiếp là $L$, ta có $L = (N - 1)\lambda$.
  - Nếu trong thời gian $\Delta t$ có $n$ ngọn sóng đi qua trước mặt, số chu kì là $n - 1 \Rightarrow T = \frac{\Delta t}{n - 1}$.
  - Áp dụng $\lambda = v \cdot T = \frac{v}{f}$ để tìm đại lượng còn lại.

### Dạng 2: Phương trình sóng và độ lệch pha
- **Phương pháp:**
  - Từ phương trình sóng dạng $u = A \cos\left(\omega t - \frac{2\pi x}{\lambda}\right)$, đồng nhất hệ số để suy ra $A, \omega, \lambda$.
  - Tính độ lệch pha giữa hai điểm cách nhau $d$ trên cùng phương truyền: $\Delta\varphi = \frac{2\pi d}{\lambda}$.
  - Dùng mối liên hệ giữa li độ và góc pha (vòng tròn lượng giác) để xác định li độ tại thời điểm $t$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Một người quan sát thấy trên mặt hồ yên tĩnh có $6$ ngọn sóng liên tiếp đi qua trước mặt trong thời gian $10\text{ s}$. Khoảng cách giữa hai ngọn sóng liên tiếp đo được là $0{,}8\text{ m}$. Tính chu kì, tần số và tốc độ truyền sóng trên mặt hồ.

**Lời giải:**
- Khoảng cách giữa hai ngọn sóng liên tiếp chính là bước sóng: $\lambda = 0{,}8\text{ m}$.
- Có $6$ ngọn sóng liên tiếp đi qua, tương ứng với $6 - 1 = 5$ chu kì:
  $$T = \frac{\Delta t}{n - 1} = \frac{10}{6 - 1} = 2\text{ s}$$
- Tần số sóng: $f = \frac{1}{T} = \frac{1}{2} = 0{,}5\text{ Hz}$.
- Tốc độ truyền sóng:
  $$v = \lambda \cdot f = 0{,}8 \cdot 0{,}5 = 0{,}4\text{ m/s}$$

### Ví dụ 2 (Vận dụng)
Một nguồn sóng $O$ dao động điều hòa với phương trình $u_O = 4 \cos(20\pi t)\text{ (cm)}$, tạo ra sóng cơ truyền dọc theo trục $Ox$ với tốc độ $v = 2\text{ m/s}$.
a) Viết phương trình sóng tại điểm $M$ cách $O$ một khoảng $x = 5\text{ cm}$ theo chiều truyền sóng.  
b) Xác định độ lệch pha và li độ của điểm $M$ tại thời điểm $t = 0{,}15\text{ s}$.

**Lời giải:**
- Tần số góc $\omega = 20\pi\text{ rad/s} \Rightarrow f = \frac{\omega}{2\pi} = 10\text{ Hz}$, chu kì $T = 0{,}1\text{ s}$.
- Bước sóng: $\lambda = \frac{v}{f} = \frac{2}{10} = 0{,}2\text{ m} = 20\text{ cm}$.
- a) Phương trình sóng tại $M$ ($x = 5\text{ cm}$):
  $$u_M = 4 \cos\left(20\pi t - \frac{2\pi \cdot 5}{20}\right) = 4 \cos\left(20\pi t - \frac{\pi}{2}\right)\text{ (cm)}$$
- b) Độ lệch pha giữa $M$ và $O$: $\Delta\varphi = \frac{2\pi \cdot 5}{20} = \frac{\pi}{2}\text{ rad}$ ($M$ dao động trễ pha $\frac{\pi}{2}$ so với $O$).
  Tại $t = 0{,}15\text{ s}$:
  $$u_M = 4 \cos\left(20\pi \cdot 0{,}15 - \frac{\pi}{2}\right) = 4 \cos\left(3\pi - \frac{\pi}{2}\right) = 4 \cos\left(\frac{5\pi}{2}\right) = 0\text{ cm}$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Công thức cốt lõi:** $\lambda = vT = \frac{v}{f}$ (nhớ đổi $v$ và $\lambda$ về cùng đơn vị độ dài).
> - **Bẫy hay gặp:** Khoảng thời gian giữa $N$ ngọn sóng liên tiếp đi qua là $(N - 1)T$, **không phải** $NT$.
> - **Truyền sóng giữa hai môi trường:** Tần số $f$ và chu kì $T$ giữ nguyên; tốc độ $v$ và bước sóng $\lambda$ thay đổi tỉ lệ thuận với nhau.
> - **Quy tắc pha:** Điểm càng xa nguồn theo chiều truyền sóng thì dao động càng **trễ pha** hơn nguồn.

---
[⬅ Quay lại danh mục chương](./README.md)
