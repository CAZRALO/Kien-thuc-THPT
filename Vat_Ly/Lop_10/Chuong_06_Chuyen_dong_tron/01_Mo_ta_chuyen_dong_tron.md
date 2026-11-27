# 📌 Chủ Đề: Mô Tả Chuyển Động Tròn Đều

> **Chương trình:** Vật Lí 10 (GDPT 2018)  
> **Chương VI: Chuyển Động Tròn Đều**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nêu được định nghĩa **radian** ($\text{rad}$) và quy đổi thành thạo giữa đơn vị độ và radian.
- Phát biểu được định nghĩa **chuyển động tròn đều**, thiết lập và vận dụng công thức tính **tốc độ góc ($\omega$)**, **tốc độ dài ($v$)**, **chu kì ($T$)** và **tần số ($f$)**.
- Giải thích được bản chất hướng và độ lớn của **gia tốc hướng tâm** ($a_{ht} = \frac{v^2}{r} = \omega^2 r$) trong chuyển động tròn đều.
- Vận dụng các công thức để giải bài toán thực tế về kim đồng hồ, bánh xe, hệ truyền động dây đai và chuyển động vệ tinh.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Độ dịch chuyển góc và đơn vị Radian
- **Định nghĩa radian:** Một **radian ($1\text{ rad}$)** là góc ở tâm chắn cung có độ dài $s$ bằng đúng bán kính $r$ của đường tròn.
- **Độ dịch chuyển góc ($\theta$):** Khi chất điểm đi được quãng đường cung tròn $s$ trên đường tròn bán kính $r$, góc quét được là:
  $$\theta = \frac{s}{r} \quad (\text{rad})$$
- **Quy đổi đơn vị góc:** Một vòng tròn đầy ứng với cung $s = 2\pi r$, tức $\theta = 2\pi\text{ rad} = 360^\circ$.
  $$\alpha(\text{rad}) = \alpha(^\circ) \cdot \frac{\pi}{180^\circ} \quad ; \quad 1\text{ rad} \approx 57{,}3^\circ$$

### 2. Chuyển động tròn đều, tốc độ góc và tốc độ
- **Chuyển động tròn đều** là chuyển động có quỹ đạo là đường tròn và chất điểm đi được những cung tròn bằng nhau trong những khoảng thời gian bằng nhau bất kì (tốc độ dài $v$ không đổi).
- **Tốc độ góc ($\omega$):** Là đại lượng đo bằng độ dịch chuyển góc trong một đơn vị thời gian:
  $$\omega = \frac{\Delta \theta}{\Delta t} \quad (\text{rad/s})$$
  Trong chuyển động tròn đều, $\omega$ là hằng số.
- **Vectơ vận tốc ($\vec{v}$):** Luôn có phương **tiếp tuyến** với quỹ đạo tròn tại điểm đang xét, chiều theo chiều chuyển động. Độ lớn $v = \frac{\Delta s}{\Delta t}$ không đổi, liên hệ với $\omega$ qua hệ thức $v = \omega r$.

### 3. Chu kì ($T$) và Tần số ($f$)
| Đại lượng | Định nghĩa | Công thức | Đơn vị SI |
| :--- | :--- | :--- | :--- |
| **Chu kì ($T$)** | Thời gian vật đi hết 1 vòng tròn | $T = \frac{2\pi}{\omega} = \frac{2\pi r}{v}$ | Giây ($\text{s}$) |
| **Tần số ($f$)** | Số vòng vật đi được trong 1 giây | $f = \frac{1}{T} = \frac{\omega}{2\pi}$ | Hertz ($\text{Hz}$ hoặc $\text{s}^{-1}$) |

### 4. Gia tốc hướng tâm ($\vec{a}_{ht}$)
- Tuy độ lớn vận tốc $v$ không đổi, nhưng **hướng** của vectơ $\vec{v}$ liên tục thay đổi khi vật chuyển động trên đường tròn. Vì vậy, chuyển động tròn đều **luôn có gia tốc**.
- **Đặc điểm của $\vec{a}_{ht}$:**
  - **Phương, chiều:** Luôn hướng vào **tâm quỹ đạo tròn** (nên luôn vuông góc với $\vec{v}$).
  - **Ý nghĩa:** Đặc trưng cho sự biến đổi về **hướng** của vectơ vận tốc.
  - **Độ lớn:** $a_{ht} = \frac{v^2}{r} = \omega^2 r = \omega v$.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Tên công thức | Biểu thức chuẩn | Giải thích kí hiệu & Đơn vị |
| :--- | :--- | :--- |
| **Liên hệ cung và góc** | $s = r \cdot \theta$ | $s$: độ dài cung ($\text{m}$); $r$: bán kính ($\text{m}$); $\theta$: góc quét ($\text{rad}$) |
| **Tốc độ góc** | $\omega = \frac{\Delta \theta}{\Delta t} = \frac{2\pi}{T} = 2\pi f$ | $\omega$: tốc độ góc ($\text{rad/s}$); $T$: chu kì ($\text{s}$); $f$: tần số ($\text{Hz}$) |
| **Liên hệ $v$ và $\omega$** | $v = \omega \cdot r = \frac{2\pi r}{T} = 2\pi f r$ | $v$: tốc độ dài ($\text{m/s}$); $r$: bán kính quỹ đạo ($\text{m}$) |
| **Gia tốc hướng tâm** | $a_{ht} = \frac{v^2}{r} = \omega^2 r = \omega v$ | $a_{ht}$: gia tốc hướng tâm ($\text{m/s}^2$) |
| **Đổi tốc độ quay $n$** | $f = \frac{n}{60}$ | $n$: số vòng quay mỗi phút ($\text{vòng/phút}$ hay $\text{rpm}$) |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart LR
    A["Chuyển động tròn đều"] --> B["Động học góc: θ, ω = Δθ/Δt"]
    A --> C["Tính tuần hoàn: T = 2π/ω, f = 1/T"]
    A --> D["Động học dài: v = ω.r (tiếp tuyến)"]
    B --> E["Gia tốc hướng tâm: a_ht = v²/r = ω².r"]
    D --> E
    E --> F["Hướng luôn vào tâm O, vuông góc với v"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="arrowGreen" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0,1 L7,4 L0,7 Z" fill="#22c55e"/></marker>
    <marker id="arrowRed" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0,1 L7,4 L0,7 Z" fill="#ef4444"/></marker>
    <marker id="arrowAmber" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto"><path d="M0,1 L6,3.5 L0,6 Z" fill="#f59e0b"/></marker>
  </defs>
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" fill="#f8fafc" font-size="14" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">CHUYỂN ĐỘNG TRÒN ĐỀU: VECTƠ VẬN TỐC VÀ GIA TỐC HƯỚNG TÂM</text>
  <circle cx="155" cy="160" r="85" fill="none" stroke="#38bdf8" stroke-width="2" stroke-dasharray="6,4"/>
  <path d="M 240,160 A 85,85 0 0,0 215.1,99.9" fill="none" stroke="#f59e0b" stroke-width="3.5"/>
  <path d="M 185,160 A 30,30 0 0,0 176.2,138.8" fill="none" stroke="#f59e0b" stroke-width="2"/>
  <line x1="155" y1="160" x2="240" y2="160" stroke="#64748b" stroke-width="1.5" stroke-dasharray="4,3"/>
  <line x1="155" y1="160" x2="215.1" y2="99.9" stroke="#94a3b8" stroke-width="1.5"/>
  <circle cx="155" cy="160" r="4" fill="#38bdf8"/>
  <text x="142" y="174" fill="#38bdf8" font-size="13" font-weight="bold" font-family="Arial, sans-serif">O</text>
  <circle cx="240" cy="160" r="3.5" fill="#94a3b8"/>
  <text x="247" y="164" fill="#94a3b8" font-size="12" font-family="Arial, sans-serif">M₀</text>
  <circle cx="215.1" cy="99.9" r="5" fill="#f8fafc"/>
  <text x="225" y="102" fill="#f8fafc" font-size="13" font-weight="bold" font-family="Arial, sans-serif">M</text>
  <line x1="215.1" y1="99.9" x2="165" y2="49.8" stroke="#22c55e" stroke-width="2.5" marker-end="url(#arrowGreen)"/>
  <text x="155" y="54" fill="#22c55e" font-size="14" font-weight="bold" font-family="Arial, sans-serif">v</text>
  <line x1="215.1" y1="99.9" x2="177" y2="138" stroke="#ef4444" stroke-width="2.5" marker-end="url(#arrowRed)"/>
  <text x="172" y="122" fill="#ef4444" font-size="13" font-weight="bold" font-family="Arial, sans-serif">a_ht</text>
  <polyline points="205.2,90.0 195.3,99.9 205.2,109.8" fill="none" stroke="#94a3b8" stroke-width="1.2"/>
  <text x="192" y="151" fill="#f59e0b" font-size="12" font-weight="bold" font-family="Arial, sans-serif">θ</text>
  <text x="237" y="127" fill="#f59e0b" font-size="12" font-weight="bold" font-family="Arial, sans-serif">s</text>
  <text x="198" y="175" fill="#94a3b8" font-size="12" font-family="Arial, sans-serif">r</text>
  <rect x="295" y="55" width="225" height="198" rx="8" fill="#1e293b" stroke="#334155" stroke-width="1.5"/>
  <text x="407" y="78" fill="#38bdf8" font-size="13" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">ĐẶC ĐIỂM ĐẠI LƯỢNG</text>
  <line x1="312" y1="88" x2="503" y2="88" stroke="#334155" stroke-width="1"/>
  <text x="312" y="112" fill="#22c55e" font-size="12" font-weight="bold" font-family="Arial, sans-serif">• Vận tốc v:</text>
  <text x="322" y="130" fill="#cbd5e1" font-size="11.5" font-family="Arial, sans-serif">Tiếp tuyến quỹ đạo, v = ω·r</text>
  <text x="312" y="156" fill="#ef4444" font-size="12" font-weight="bold" font-family="Arial, sans-serif">• Gia tốc a_ht:</text>
  <text x="322" y="174" fill="#cbd5e1" font-size="11.5" font-family="Arial, sans-serif">Hướng vào tâm O (a_ht ⊥ v)</text>
  <text x="322" y="192" fill="#cbd5e1" font-size="11.5" font-family="Arial, sans-serif">a_ht = v² / r = ω² · r</text>
  <text x="312" y="218" fill="#f59e0b" font-size="12" font-weight="bold" font-family="Arial, sans-serif">• Liên hệ tuần hoàn:</text>
  <text x="322" y="236" fill="#cbd5e1" font-size="11.5" font-family="Arial, sans-serif">ω = 2π / T = 2π · f</text>
</svg>
<br><em>Hình 1: Quỹ đạo tròn, độ dịch chuyển góc $\theta$, vectơ vận tốc $\vec{v}$ và gia tốc hướng tâm $\vec{a}_{ht}$.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính các đại lượng đặc trưng ($\omega, T, f, v, a_{ht}$)
- **Bước 1:** Đưa tất cả đại lượng về chuẩn SI ($r$ theo $\text{m}$, $n$ từ vòng/phút chia $60$ để ra $f$ theo $\text{Hz}$, $t$ theo $\text{s}$).
- **Bước 2:** Tính tốc độ góc $\omega = \frac{2\pi}{T} = 2\pi f = \frac{\Delta \theta}{\Delta t}$.
- **Bước 3:** Tính tốc độ dài $v = \omega r$ và gia tốc hướng tâm $a_{ht} = \omega^2 r = \frac{v^2}{r}$.

### Dạng 2: Bài toán truyền động quay (cùng trục hoặc dây đai)
- **Cùng gắn trên một trục / một đĩa quay:** Mọi điểm đều có **cùng tốc độ góc $\omega$** ($\omega_1 = \omega_2 \Rightarrow \frac{v_1}{v_2} = \frac{r_1}{r_2}$ và $\frac{a_{ht1}}{a_{ht2}} = \frac{r_1}{r_2}$).
- **Hai bánh xe nối dây đai (hoặc ăn khớp bánh răng) không trượt:** Các điểm trên vành hai bánh xe có **cùng tốc độ dài $v$** ($v_1 = v_2 \Rightarrow \omega_1 r_1 = \omega_2 r_2$ và $\frac{a_{ht1}}{a_{ht2}} = \frac{r_2}{r_1}$).

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Một cánh quạt trần quay đều với tốc độ $n = 300\text{ vòng/phút}$. Xét một điểm $M$ nằm ở đầu cánh quạt cách trục quay một khoảng $r = 0{,}4\text{ m}$. Tính tần số $f$, chu kì $T$, tốc độ góc $\omega$, tốc độ dài $v$ và gia tốc hướng tâm $a_{ht}$ của điểm $M$ (lấy $\pi \approx 3{,}14$).

**Lời giải:**
- Tần số quay của cánh quạt:
  $$f = \frac{n}{60} = \frac{300}{60} = 5\text{ Hz}$$
- Chu kì quay:
  $$T = \frac{1}{f} = \frac{1}{5} = 0{,}2\text{ s}$$
- Tốc độ góc:
  $$\omega = 2\pi f = 2\pi \cdot 5 = 10\pi \approx 31{,}4\text{ rad/s}$$
- Tốc độ dài của điểm $M$:
  $$v = \omega r = 10\pi \cdot 0{,}4 = 4\pi \approx 12{,}56\text{ m/s}$$
- Gia tốc hướng tâm của điểm $M$:
  $$a_{ht} = \omega^2 r = (10\pi)^2 \cdot 0{,}4 = 40\pi^2 \approx 40 \cdot (3{,}14)^2 \approx 394{,}38\text{ m/s}^2$$

### Ví dụ 2 (Vận dụng)
Một hệ truyền động bằng dây đai không trượt gồm bánh xe dẫn động bán kính $r_1 = 10\text{ cm}$ và bánh xe bị dẫn bán kính $r_2 = 25\text{ cm}$. Bánh xe 1 quay đều với tần số $f_1 = 10\text{ Hz}$. Hãy tính:
a) Tốc độ dài của dây đai và tốc độ góc $\omega_2$ của bánh xe 2.  
b) Chu kì quay $T_2$ của bánh xe 2 và tỉ số gia tốc hướng tâm $\frac{a_{ht1}}{a_{ht2}}$ của một điểm trên vành bánh 1 so với một điểm trên vành bánh 2.

**Lời giải:**
Đổi đơn vị: $r_1 = 0{,}1\text{ m}$; $r_2 = 0{,}25\text{ m}$.

a) Tốc độ góc của bánh xe 1:
$$\omega_1 = 2\pi f_1 = 2\pi \cdot 10 = 20\pi\text{ rad/s}$$
Vì dây đai không trượt trên vành các bánh xe nên tốc độ dài của dây đai bằng tốc độ dài của các điểm trên vành hai bánh xe:
$$v_{\text{đai}} = v_1 = \omega_1 r_1 = 20\pi \cdot 0{,}1 = 2\pi \approx 6{,}28\text{ m/s}$$
Tốc độ góc của bánh xe 2 ($v_2 = v_{\text{đai}}$):
$$\omega_2 = \frac{v_2}{r_2} = \frac{2\pi}{0{,}25} = 8\pi \approx 25{,}12\text{ rad/s}$$

b) Chu kì quay của bánh xe 2:
$$T_2 = \frac{2\pi}{\omega_2} = \frac{2\pi}{8\pi} = 0{,}25\text{ s}$$
Tỉ số gia tốc hướng tâm trên vành hai bánh xe (do $v_1 = v_2$):
$$\frac{a_{ht1}}{a_{ht2}} = \frac{v_1^2 / r_1}{v_2^2 / r_2} = \frac{r_2}{r_1} = \frac{0{,}25}{0{,}1} = 2{,}5$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Bộ 4 công thức vàng & Mẹo tránh bẫy trắc nghiệm:**
> 1. **Chuyển động tròn đều có gia tốc không?** **CÓ!** Tốc độ $v$ không đổi nhưng hướng của $\vec{v}$ đổi liên tục nên $\vec{a}_{ht} \ne \vec{0}$ và luôn hướng vào tâm.
> 2. **Đổi nhanh đơn vị:** $1\text{ vòng/phút} = \frac{1}{60}\text{ Hz}$; $360^\circ = 2\pi\text{ rad}$.
> 3. **Mối liên hệ cốt lõi:** $\omega = \frac{2\pi}{T} = 2\pi f$; $v = \omega r$; $a_{ht} = \frac{v^2}{r} = \omega^2 r$.
> 4. **Quy tắc truyền động:** **Chung trục** $\rightarrow$ cùng $\omega$ ($a_{ht} \sim r$); **Dây đai / bánh răng** $\rightarrow$ cùng $v$ ($a_{ht} \sim \frac{1}{r}$).

---
[⬅ Quay lại danh mục chương](./README.md)
