# 📌 Chủ Đề: Mô Tả Dao Động Điều Hoà

> **Chương trình:** Vật Lí 11 (GDPT 2018)  
> **Chương I: Dao Động Cơ Học**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Đọc và khai thác được các thông số đặc trưng ($A$, $T$, $f$, $\omega$, $\varphi$) từ đồ thị li độ – thời gian $(x, t)$, vận tốc – thời gian $(v, t)$ và gia tốc – thời gian $(a, t)$.
- Phân biệt được khái niệm **quỹ đạo chuyển động** (đoạn thẳng) và **đồ thị dao động** (đường hình sin).
- Hiểu rõ độ lệch pha giữa hai dao động điều hoà cùng tần số (cùng pha, ngược pha, vuông pha) và mối liên hệ về pha giữa $x$, $v$, $a$.
- Nhận diện và vận dụng được các dạng đồ thị liên hệ giữa $(v, x)$, $(a, v)$ và $(a, x)$.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Đồ thị của dao động điều hoà
- Đồ thị biểu diễn sự phụ thuộc của li độ $x$ theo thời gian $t$ của một vật dao động điều hoà $x = A\cos(\omega t + \varphi)$ là một **đường hình sin** (hay côsin).
- **Phân biệt quan trọng:** Quỹ đạo chuyển động của vật dao động điều hoà là một **đoạn thẳng** dài $L = 2A$, còn đồ thị $(x, t)$ mới là đường hình sin. Tương tự, đồ thị $v(t)$ và $a(t)$ cũng là các đường hình sin có cùng chu kì $T$ và tần số góc $\omega$.

### 2. Độ lệch pha giữa hai dao động điều hoà cùng tần số
Xét hai dao động cùng tần số góc $\omega$: $x_1 = A_1\cos(\omega t + \varphi_1)$ và $x_2 = A_2\cos(\omega t + \varphi_2)$. Độ lệch pha của dao động 2 so với dao động 1 là $\Delta\varphi = \varphi_2 - \varphi_1$:
- Nếu $\Delta\varphi > 0$: dao động 2 **sớm pha** hơn; nếu $\Delta\varphi < 0$: dao động 2 **trễ pha** hơn dao động 1.
- **Cùng pha ($\Delta\varphi = 2k\pi$, $k \in \mathbb{Z}$):** Hai vật luôn đạt cực đại cùng lúc và qua VTCB cùng chiều.
- **Ngược pha ($\Delta\varphi = (2k + 1)\pi$, $k \in \mathbb{Z}$):** Hai vật luôn có li độ trái dấu và chuyển động ngược chiều nhau.
- **Vuông pha ($\Delta\varphi = (2k + 1)\frac{\pi}{2}$, $k \in \mathbb{Z}$):** Khi vật này ở biên thì vật kia qua VTCB.

### 3. Mối liên hệ pha và lực kéo về
- **Về pha:** Vận tốc $v$ **sớm pha $\frac{\pi}{2}$** (vuông pha) so với li độ $x$; gia tốc $a$ **sớm pha $\frac{\pi}{2}$** so với $v$ và **ngược pha** (lệch $\pi$) so với $x$.
- **Lực kéo về (lực phục hồi):** Hợp lực gây ra gia tốc cho vật dao động điều hoà, luôn hướng về VTCB và tỉ lệ với li độ: $F = ma = -m\omega^2 x$.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

### 1. Bảng tổng hợp quan hệ đồ thị giữa $x$, $v$, $a$

| Cặp Đại Lượng | Phương Trình Liên Hệ | Hình Dạng Đồ Thị | Đặc Điểm Nhận Diện |
|:---|:---|:---|:---|
| $(x, t)$, $(v, t)$, $(a, t)$ | Hàm côsin / sin theo $t$ | Đường hình sin | Tuần hoàn với chu kì $T = \frac{2\pi}{\omega}$ |
| $(v, x)$ | $\left(\frac{x}{A}\right)^2 + \left(\frac{v}{\omega A}\right)^2 = 1$ | **Đường Elip** | Tâm $O(0;0)$, hai bán trục là $A$ và $v_{\max} = \omega A$ |
| $(a, v)$ | $\left(\frac{v}{\omega A}\right)^2 + \left(\frac{a}{\omega^2 A}\right)^2 = 1$ | **Đường Elip** | Tâm $O(0;0)$, hai bán trục là $v_{\max}$ và $a_{\max} = \omega^2 A$ |
| $(a, x)$ | $a = -\omega^2 x$ | **Đoạn thẳng** qua $O$ | Góc phần tư II và IV, hệ số góc $k = -\omega^2 < 0$, $-A \le x \le A$ |

### 2. Chiều chuyển động và tính chất nhanh dần – chậm dần
- Đi **từ biên về VTCB** ($x \cdot v < 0$; $a \cdot v > 0$): chuyển động **nhanh dần**.
- Đi **từ VTCB ra biên** ($x \cdot v > 0$; $a \cdot v < 0$): chuyển động **chậm dần**.
- Gia tốc $a$ và lực kéo về $F$ **luôn hướng về VTCB** (đổi chiều mỗi khi vật qua $x = 0$).

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

### 1. Sơ đồ quy trình đọc đồ thị $(x, t)$

```mermaid
flowchart LR
    A["Đồ thị x(t) hình sin"] --> B["Tìm biên độ A từ đỉnh cực đại"]
    A --> C["Tìm chu kì T qua 2 đỉnh liên tiếp"]
    A --> D["Xác định trạng thái tại t = 0"]
    C --> E["Tính omega = 2.pi / T"]
    D --> F["x0 = A.cos(phi) và dấu của v0"]
    F --> G["Chọn pha ban đầu phi trong (-pi; pi]"]
    B --> H["Phương trình x = A.cos(omega.t + phi)"]
    E --> H
    G --> H
```

### 2. Đồ thị chuẩn hoá của $x$, $v$, $a$ theo pha dao động (SVG)

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <defs><marker id="axis-arrow" viewBox="0 0 10 10" refX="7" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M 0 0 L 10 5 L 0 10 z" fill="#94a3b8"/></marker></defs>
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <line x1="60" y1="60" x2="470" y2="60" stroke="#1e293b" stroke-dasharray="4 4"/>
  <line x1="60" y1="220" x2="470" y2="220" stroke="#1e293b" stroke-dasharray="4 4"/>
  <line x1="160" y1="35" x2="160" y2="245" stroke="#1e293b" stroke-dasharray="4 4"/>
  <line x1="260" y1="35" x2="260" y2="245" stroke="#1e293b" stroke-dasharray="4 4"/>
  <line x1="360" y1="35" x2="360" y2="245" stroke="#1e293b" stroke-dasharray="4 4"/>
  <line x1="460" y1="35" x2="460" y2="245" stroke="#1e293b" stroke-dasharray="4 4"/>
  <line x1="50" y1="140" x2="500" y2="140" stroke="#94a3b8" stroke-width="2" marker-end="url(#axis-arrow)"/>
  <line x1="60" y1="255" x2="60" y2="25" stroke="#94a3b8" stroke-width="2" marker-end="url(#axis-arrow)"/>
  <text x="505" y="145" fill="#e2e8f0" font-size="13" font-weight="bold">Φ</text>
  <text x="68" y="30" fill="#e2e8f0" font-size="12" font-weight="bold">Giá trị chuẩn hoá</text>
  <text x="32" y="64" fill="#e2e8f0" font-size="12">+1</text>
  <text x="42" y="144" fill="#e2e8f0" font-size="12">O</text>
  <text x="34" y="224" fill="#e2e8f0" font-size="12">-1</text>
  <text x="152" y="260" fill="#94a3b8" font-size="12">π/2</text>
  <text x="255" y="260" fill="#94a3b8" font-size="12">π</text>
  <text x="348" y="260" fill="#94a3b8" font-size="12">3π/2</text>
  <text x="453" y="260" fill="#94a3b8" font-size="12">2π</text>
  <polyline fill="none" stroke="#38bdf8" stroke-width="3" points="60,60 85,66 110,83 135,109 160,140 185,171 210,197 235,214 260,220 285,214 310,197 335,171 360,140 385,109 410,83 435,66 460,60"/>
  <polyline fill="none" stroke="#22c55e" stroke-width="2.5" stroke-dasharray="6 3" points="60,140 85,171 110,197 135,214 160,220 185,214 210,197 235,171 260,140 285,109 310,83 335,66 360,60 385,66 410,83 435,109 460,140"/>
  <polyline fill="none" stroke="#ef4444" stroke-width="2.5" points="60,220 85,214 110,197 135,171 160,140 185,109 210,83 235,66 260,60 285,66 310,83 335,109 360,140 385,171 410,197 435,214 460,220"/>
  <rect x="285" y="16" width="235" height="32" rx="6" fill="#1e293b" stroke="#334155"/>
  <line x1="295" y1="32" x2="315" y2="32" stroke="#38bdf8" stroke-width="3"/><text x="320" y="36" fill="#38bdf8" font-size="11" font-weight="bold">x/A</text>
  <line x1="355" y1="32" x2="375" y2="32" stroke="#22c55e" stroke-width="2.5" stroke-dasharray="5 2"/><text x="380" y="36" fill="#22c55e" font-size="11" font-weight="bold">v/v_max</text>
  <line x1="435" y1="32" x2="455" y2="32" stroke="#ef4444" stroke-width="2.5"/><text x="460" y="36" fill="#ef4444" font-size="11" font-weight="bold">a/a_max</text>
  <text x="270" y="274" fill="#f59e0b" font-size="11" text-anchor="middle">v sớm pha π/2 so với x; a ngược pha (lệch π) so với x (v &lt; 0 khi x đang giảm)</text>
</svg>
<br><em>Hình 2.1: Đồ thị chuẩn hoá của li độ x, vận tốc v và gia tốc a theo pha dao động Φ</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Đọc đồ thị và viết phương trình dao động
1. **Tìm biên độ $A$:** Đọc giá trị cực đại trên trục tung ($A = \frac{x_{\max} - x_{\min}}{2}$).
2. **Tìm chu kì $T$ và $\omega$:** Xác định khoảng thời gian $\Delta t$ giữa hai trạng thái tương ứng (2 đỉnh liên tiếp là $T$, 2 lần liên tiếp qua VTCB là $\frac{T}{2}$), rồi tính $\omega = \frac{2\pi}{T}$.
3. **Tìm pha ban đầu $\varphi$:** Tại $t = 0$, đọc $x_0 \implies \cos\varphi = \frac{x_0}{A}$. Nếu đường đồ thị đi lên ($x$ tăng, $v_0 > 0$) chọn $\varphi < 0$; nếu đi xuống ($x$ giảm, $v_0 < 0$) chọn $\varphi > 0$.

### Dạng 2: Xác định độ lệch pha và mối liên hệ $x$, $v$, $a$ từ đồ thị
- Tính độ lệch thời gian $\Delta t$ giữa hai đỉnh cùng loại của hai đồ thị: $\Delta\varphi = \omega \cdot \Delta t = \frac{2\pi \cdot \Delta t}{T}$. Đường đạt đỉnh sớm hơn (ở bên trái trục $t$) thì **sớm pha** hơn.
- Với đồ thị đoạn thẳng $(a, x)$: hệ số góc cho ngay $\omega = \sqrt{\left|\frac{a}{x}\right|}$, hai đầu mút cho biên độ $A$ và $a_{\max}$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu):
**Đề bài:** Quan sát đồ thị $(x, t)$ của một vật dao động điều hoà, ta thấy li độ cực đại là $6\text{ cm}$, khoảng thời gian giữa hai lần liên tiếp vật qua vị trí cân bằng là $0{,}5\text{ s}$. Tại $t = 0$, vật có li độ $x_0 = +3\text{ cm}$ và đồ thị đang đi xuống.
1. Viết phương trình li độ $x(t)$ và vận tốc $v(t)$ của vật.
2. Tính gia tốc cực đại $a_{\max}$ của vật (theo đơn vị $\text{m/s}^2$).

**Lời giải chi tiết:**
1. **Phương trình li độ và vận tốc:**
   - Biên độ $A = 6\text{ cm}$; nửa chu kì $\frac{T}{2} = 0{,}5\text{ s} \implies T = 1\text{ s} \implies \omega = \frac{2\pi}{T} = 2\pi\text{ rad/s}$.
   - Tại $t = 0$: $\cos\varphi = \frac{x_0}{A} = \frac{3}{6} = \frac{1}{2}$ và đồ thị đang đi xuống ($v_0 < 0$) $\implies \varphi = +\frac{\pi}{3}\text{ rad}$.
   - Phương trình li độ: $x = 6\cos\left(2\pi t + \frac{\pi}{3}\right)\text{ (cm)}$.
   - Phương trình vận tốc: $v = -\omega A\sin(\omega t + \varphi) = 12\pi\cos\left(2\pi t + \frac{5\pi}{6}\right)\text{ (cm/s)}$.
2. **Gia tốc cực đại:** Đổi $A = 6\text{ cm} = 0{,}06\text{ m}$:
   $$a_{\max} = \omega^2 A = (2\pi)^2 \cdot 0{,}06 = 0{,}24\pi^2\text{ m/s}^2 \approx 2{,}37\text{ m/s}^2$$

### Ví dụ 2 (Vận dụng):
**Đề bài:** Đồ thị $(a, x)$ của một chất điểm dao động điều hoà là đoạn thẳng qua gốc $O$ có hệ số góc $-100\text{ s}^{-2}$, giới hạn trong khoảng $-8\text{ cm} \le x \le 8\text{ cm}$.
1. Tìm tần số góc $\omega$, chu kì $T$, tốc độ cực đại $v_{\max}$ và gia tốc cực đại $a_{\max}$.
2. Tại thời điểm $t$, chất điểm qua $x = +4\text{ cm}$ và đang chuyển động nhanh dần. Tìm pha dao động $\Phi$, vận tốc $v$ và gia tốc $a$ lúc đó.

**Lời giải chi tiết:**
1. **Từ $a = -\omega^2 x$:** Hệ số góc $-\omega^2 = -100\text{ s}^{-2} \implies \omega = 10\text{ rad/s}$; chu kì $T = \frac{2\pi}{10} = \frac{\pi}{5}\text{ s} \approx 0{,}628\text{ s}$.
   - Biên độ $A = 8\text{ cm} = 0{,}08\text{ m} \implies v_{\max} = \omega A = 0{,}8\text{ m/s}$; $a_{\max} = \omega^2 A = 8\text{ m/s}^2$.
2. **Tại $x = +4\text{ cm} = +\frac{A}{2}$ và chuyển động nhanh dần:**
   - Vật tiến từ biên dương về VTCB $O$ nên đi theo **chiều âm** ($v < 0$). Từ $\cos\Phi = \frac{1}{2}$ và $\sin\Phi > 0 \implies \Phi = +\frac{\pi}{3}\text{ rad}$ (sai khác $k2\pi$).
   - Vận tốc: $v = -\omega\sqrt{A^2 - x^2} = -10\sqrt{8^2 - 4^2} = -40\sqrt{3}\text{ cm/s} \approx -0{,}693\text{ m/s}$.
   - Gia tốc: $a = -\omega^2 x = -100 \cdot 0{,}04 = -4\text{ m/s}^2$ ($a$ và $v$ cùng âm nên $a \cdot v > 0$, đúng là nhanh dần).

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Quy tắc vàng đọc đồ thị và xét pha:**
> - **Thứ tự pha:** $a$ sớm pha $\frac{\pi}{2}$ so với $v$, $v$ sớm pha $\frac{\pi}{2}$ so với $x$, và $a$ ngược pha ($\pi$) so với $x$.
> - **Mẹo dấu pha ban đầu $\varphi$ tại $t = 0$:** Đồ thị $x(t)$ **đi lên** $\implies v_0 > 0 \implies \varphi < 0$; đồ thị **đi xuống** $\implies v_0 < 0 \implies \varphi > 0$.
> - **Nhận diện đồ thị:** Cặp **vuông pha** ($x$-$v$, $v$-$a$) có đồ thị **Elip**; cặp **ngược pha** ($a$-$x$, $F$-$x$) là **đoạn thẳng** qua $O$.
> - **Lỗi sai hay gặp:** Nhầm đồ thị $(x, t)$ hình sin là quỹ đạo chuyển động của vật (quỹ đạo thực chất là đoạn thẳng dài $2A$).

---
[⬅ Quay lại danh mục chương](./README.md)
