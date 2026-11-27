# 📌 Chủ Đề: Năng Lượng Trong Dao Động Điều Hoà

> **Chương trình:** Vật Lí 11 (GDPT 2018)  
> **Chương I: Dao Động Cơ Học**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Viết được công thức và giải thích sự biến thiên của động năng $W_\text{đ}$, thế năng $W_\text{t}$ và bảo toàn cơ năng $E$ trong dao động điều hoà.
- Xác định được chu kì, tần số biến thiên tuần hoàn của động năng và thế năng ($T' = \frac{T}{2}$, $f' = 2f$).
- Phân tích được đồ thị biến thiên của động năng, thế năng và cơ năng theo li độ $x$ và theo thời gian $t$.
- Vận dụng định luật bảo toàn cơ năng giải bài toán con lắc lò xo và con lắc đơn (góc nhỏ).

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Động năng và thế năng trong dao động điều hoà
Khi một vật khối lượng $m$ dao động điều hoà với $x = A\cos(\omega t + \varphi)$ và $v = -\omega A\sin(\omega t + \varphi)$:
- **Động năng ($W_\text{đ}$):** Phụ thuộc bình phương vận tốc, đạt cực đại khi qua VTCB ($x = 0$) và bằng $0$ tại hai biên ($x = \pm A$).
- **Thế năng ($W_\text{t}$):** Phụ thuộc bình phương li độ, đạt cực đại tại hai biên ($x = \pm A$) và bằng $0$ khi qua VTCB ($x = 0$).
- **Biến thiên tuần hoàn:** Động năng và thế năng đều biến thiên tuần hoàn với **tần số góc $\omega' = 2\omega$**, **tần số $f' = 2f$** và **chu kì $T' = \frac{T}{2}$**.

### 2. Cơ năng và sự chuyển hoá năng lượng
- **Cơ năng ($E$ hoặc $W$):** Bằng tổng động năng và thế năng tại cùng một thời điểm: $E = W_\text{đ} + W_\text{t}$.
- Khi không có lực cản (ma sát), cơ năng của vật dao động điều hoà **được bảo toàn** (không đổi theo thời gian) và tỉ lệ với bình phương biên độ ($E \propto A^2$).
- Trong dao động luôn có sự chuyển hoá qua lại giữa động năng và thế năng: từ biên về VTCB thế năng chuyển thành động năng; từ VTCB ra biên động năng chuyển thành thế năng.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

### 1. Động năng, thế năng và cơ năng (Đơn vị chuẩn SI: Joule - $\text{J}$)

| Đại Lượng | Biểu Thức Theo Thời Gian $t$ | Biểu Thức Theo Li Độ $x$ / Vận Tốc $v$ | Giá Trị Cực Đại |
|:---|:---|:---|:---|
| **Động năng** $W_\text{đ}$ | $W_\text{đ} = \frac{1}{2}m\omega^2 A^2 \sin^2(\omega t + \varphi)$ | $W_\text{đ} = \frac{1}{2}mv^2 = \frac{1}{2}m\omega^2(A^2 - x^2)$ | $W_{\text{đ max}} = E$ (tại $x = 0$) |
| **Thế năng** $W_\text{t}$ | $W_\text{t} = \frac{1}{2}m\omega^2 A^2 \cos^2(\omega t + \varphi)$ | $W_\text{t} = \frac{1}{2}m\omega^2 x^2$ | $W_{\text{t max}} = E$ (tại $x = \pm A$) |
| **Cơ năng** $E$ | $E = W_\text{đ} + W_\text{t} = \frac{1}{2}m\omega^2 A^2$ | $E = \frac{1}{2}mv_{\max}^2 = \frac{1}{2}m\omega^2 A^2$ | Không đổi theo thời gian |

*(Lưu ý đơn vị SI: $m\ (\text{kg})$, $x$ và $A\ (\text{m})$, $\omega\ (\text{rad/s})$, $v\ (\text{m/s})$, năng lượng đo bằng $\text{J}$).*

### 2. Hệ dao động điển hình và tỉ số năng lượng
- **Con lắc lò xo** (độ cứng $k$, khối lượng $m$): $\omega = \sqrt{\frac{k}{m}}$, $T = 2\pi\sqrt{\frac{m}{k}}$, $W_\text{t} = \frac{1}{2}kx^2$, $E = \frac{1}{2}kA^2$.
- **Con lắc đơn** (chiều dài $\ell$, góc nhỏ $\alpha_0 \le 10^\circ$): $\omega = \sqrt{\frac{g}{\ell}}$, $T = 2\pi\sqrt{\frac{\ell}{g}}$, $W_\text{t} = mg\ell(1 - \cos\alpha) \approx \frac{1}{2}mg\ell\alpha^2$, $E \approx \frac{1}{2}mg\ell\alpha_0^2$.
- **Khi $W_\text{đ} = n W_\text{t}$ ($n > 0$):**
  $$W_\text{t} = \frac{E}{n + 1} \implies x = \pm \frac{A}{\sqrt{n + 1}}; \quad W_\text{đ} = \frac{nE}{n + 1} \implies |v| = v_{\max}\sqrt{\frac{n}{n + 1}}$$

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

### 1. Sơ đồ chuyển hoá năng lượng trong một chu kì

```mermaid
flowchart TD
    A["Vị trí biên x = +A hoặc -A"] -->|"W_t = E (cực đại), W_d = 0"| B["Đi về VTCB: Thế năng chuyển hoá thành Động năng"]
    B --> C["Vị trí cân bằng x = 0"]
    C -->|"W_d = E (cực đại), W_t = 0"| D["Đi ra biên: Động năng chuyển hoá thành Thế năng"]
    D --> A
    E["Định luật bảo toàn cơ năng"] --> F["E = W_d + W_t = 1/2 m.omega^2.A^2 = hằng số"]
```

### 2. Đồ thị động năng, thế năng và cơ năng theo li độ $x$ (SVG)

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <defs><marker id="e-arrow" viewBox="0 0 10 10" refX="7" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M 0 0 L 10 5 L 0 10 z" fill="#94a3b8"/></marker></defs>
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <line x1="110" y1="60" x2="110" y2="220" stroke="#334155" stroke-dasharray="4 4"/>
  <line x1="430" y1="60" x2="430" y2="220" stroke="#334155" stroke-dasharray="4 4"/>
  <line x1="157" y1="140" x2="157" y2="220" stroke="#475569" stroke-dasharray="3 3"/>
  <line x1="383" y1="140" x2="383" y2="220" stroke="#475569" stroke-dasharray="3 3"/>
  <line x1="157" y1="140" x2="383" y2="140" stroke="#475569" stroke-dasharray="3 3"/>
  <line x1="60" y1="220" x2="495" y2="220" stroke="#94a3b8" stroke-width="2" marker-end="url(#e-arrow)"/>
  <line x1="270" y1="245" x2="270" y2="25" stroke="#94a3b8" stroke-width="2" marker-end="url(#e-arrow)"/>
  <line x1="110" y1="60" x2="430" y2="60" stroke="#f59e0b" stroke-width="3"/>
  <text x="278" y="50" fill="#f59e0b" font-size="13" font-weight="bold">E = 1/2 mω²A² (không đổi)</text>
  <path d="M 110 60 Q 270 380 430 60" fill="none" stroke="#ef4444" stroke-width="3"/>
  <polyline fill="none" stroke="#38bdf8" stroke-width="3" points="110,220 130,183 150,150 170,122 190,100 210,83 230,70 250,63 270,60 290,63 310,70 330,83 350,100 370,122 390,150 410,183 430,220"/>
  <circle cx="157" cy="140" r="5" fill="#22c55e"/><circle cx="383" cy="140" r="5" fill="#22c55e"/>
  <text x="280" y="135" fill="#22c55e" font-size="11" font-weight="bold">E/2 (W_đ = W_t)</text>
  <text x="502" y="225" fill="#e2e8f0" font-size="13" font-weight="bold">x</text>
  <text x="280" y="30" fill="#e2e8f0" font-size="13" font-weight="bold">Năng lượng</text>
  <text x="266" y="238" fill="#e2e8f0" font-size="12">O</text>
  <text x="100" y="238" fill="#e2e8f0" font-size="12">-A</text>
  <text x="422" y="238" fill="#e2e8f0" font-size="12">+A</text>
  <text x="142" y="238" fill="#22c55e" font-size="11">-A/√2</text>
  <text x="370" y="238" fill="#22c55e" font-size="11">+A/√2</text>
  <text x="115" y="100" fill="#ef4444" font-size="12" font-weight="bold">W_t</text>
  <text x="412" y="100" fill="#ef4444" font-size="12" font-weight="bold">W_t</text>
  <text x="200" y="112" fill="#38bdf8" font-size="12" font-weight="bold">W_đ</text>
  <text x="270" y="266" fill="#94a3b8" font-size="11" text-anchor="middle">Đồ thị W_t và W_đ theo li độ x là hai đường parabol đối xứng nhau trong [-A; +A]</text>
</svg>
<br><em>Hình 3.1: Đồ thị biểu diễn động năng W_đ, thế năng W_t và cơ năng E theo li độ x</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính động năng, thế năng, cơ năng tại một trạng thái
1. Đổi toàn bộ đại lượng về chuẩn SI: $m\ (\text{kg})$, $x$ và $A\ (\text{m})$, $v\ (\text{m/s})$.
2. Tính cơ năng $E = \frac{1}{2}m\omega^2 A^2$ (hoặc $\frac{1}{2}kA^2$).
3. Tính $W_\text{t} = \frac{1}{2}m\omega^2 x^2 \implies W_\text{đ} = E - W_\text{t}$ (hoặc $W_\text{đ} = \frac{1}{2}mv^2 \implies W_\text{t} = E - W_\text{đ}$).

### Dạng 2: Tìm li độ, tốc độ và thời gian khi biết tỉ lệ giữa $W_\text{đ}$ và $W_\text{t}$
1. Kết hợp $W_\text{đ} = n W_\text{t}$ với $W_\text{đ} + W_\text{t} = E$ để tìm $x = \pm \frac{A}{\sqrt{n + 1}}$ và $|v| = \omega\sqrt{A^2 - x^2}$.
2. Khoảng thời gian ngắn nhất giữa hai lần liên tiếp $W_\text{đ} = W_\text{t}$ ứng với các vị trí $x = \pm\frac{A}{\sqrt{2}}$ (pha $\pm\frac{\pi}{4}, \pm\frac{3\pi}{4}$ trên VTLG), góc quét $\Delta\alpha = \frac{\pi}{2} \implies \Delta t_{\min} = \frac{T}{4}$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu):
**Đề bài:** Một vật nhỏ khối lượng $m = 200\text{ g}$ dao động điều hoà dọc trục $Ox$ với phương trình $x = 5\cos(10t)\text{ (cm)}$ ($t$ tính bằng giây).
1. Tính cơ năng $E$ của vật.
2. Tính thế năng và động năng của vật tại vị trí có li độ $x = 3\text{ cm}$.

**Lời giải chi tiết:**
1. **Cơ năng của vật:** Đổi $m = 0{,}2\text{ kg}$; $A = 5\text{ cm} = 0{,}05\text{ m}$; $\omega = 10\text{ rad/s}$:
   $$E = \frac{1}{2}m\omega^2 A^2 = \frac{1}{2} \cdot 0{,}2 \cdot 10^2 \cdot (0{,}05)^2 = 0{,}025\text{ J} = 25\text{ mJ}$$
2. **Thế năng và động năng tại $x = 3\text{ cm} = 0{,}03\text{ m}$:**
   - Thế năng: $W_\text{t} = \frac{1}{2}m\omega^2 x^2 = \frac{1}{2} \cdot 0{,}2 \cdot 10^2 \cdot (0{,}03)^2 = 0{,}009\text{ J} = 9\text{ mJ}$.
   - Động năng: $W_\text{đ} = E - W_\text{t} = 0{,}025 - 0{,}009 = 0{,}016\text{ J} = 16\text{ mJ}$.

### Ví dụ 2 (Vận dụng):
**Đề bài:** Một con lắc lò xo nằm ngang gồm vật $m = 400\text{ g}$ và lò xo độ cứng $k = 40\text{ N/m}$, dao động điều hoà không ma sát với cơ năng $E = 0{,}072\text{ J}$.
1. Tìm biên độ $A$, tần số góc $\omega$ và chu kì biến thiên $T'$ của động năng.
2. Tìm li độ $x$ và tốc độ $|v|$ khi động năng bằng 3 lần thế năng ($W_\text{đ} = 3W_\text{t}$).
3. Tính khoảng thời gian ngắn nhất giữa hai lần liên tiếp $W_\text{đ} = W_\text{t}$.

**Lời giải chi tiết:**
1. **Biên độ, $\omega$ và chu kì biến thiên $T'$:**
   - $A = \sqrt{\frac{2E}{k}} = \sqrt{\frac{2 \cdot 0{,}072}{40}} = 0{,}06\text{ m} = 6\text{ cm}$.
   - Đổi $m = 0{,}4\text{ kg} \implies \omega = \sqrt{\frac{k}{m}} = \sqrt{\frac{40}{0{,}4}} = 10\text{ rad/s} \implies T = \frac{2\pi}{10} = \frac{\pi}{5}\text{ s}$.
   - Chu kì biến thiên của động năng: $T' = \frac{T}{2} = \frac{\pi}{10}\text{ s} \approx 0{,}314\text{ s}$.
2. **Khi $W_\text{đ} = 3W_\text{t}$:**
   - $W_\text{đ} + W_\text{t} = 4W_\text{t} = E \implies \left(\frac{x}{A}\right)^2 = \frac{1}{4} \implies x = \pm\frac{A}{2} = \pm 3\text{ cm}$.
   - Tốc độ: $|v| = \omega\sqrt{A^2 - x^2} = 10\sqrt{6^2 - 3^2} = 30\sqrt{3}\text{ cm/s} = 0{,}3\sqrt{3}\text{ m/s} \approx 0{,}52\text{ m/s}$.
3. **Khoảng thời gian ngắn nhất giữa hai lần liên tiếp $W_\text{đ} = W_\text{t}$:**
   - Tại $W_\text{đ} = W_\text{t} \implies x = \pm\frac{A}{\sqrt{2}}$, ứng với các vị trí cách đều nhau góc quét $\frac{\pi}{2}$ trên VTLG $\implies \Delta t_{\min} = \frac{T}{4} = \frac{\pi}{20}\text{ s} \approx 0{,}157\text{ s}$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Ghi nhớ thần tốc năng lượng dao động điều hoà:**
> - **Đơn vị SI bắt buộc:** Phải đổi $m \to \text{kg}$ và $A, x \to \text{m}$ để tính ra $\text{Joule (J)}$.
> - **Quy luật tần số:** $x, v, a$ biến thiên với $(\omega, f, T)$ thì $W_\text{đ}$ và $W_\text{t}$ biến thiên với $(2\omega, 2f, \frac{T}{2})$, còn cơ năng $E$ là hằng số.
> - **Mốc vàng tỉ số năng lượng:** $W_\text{đ} = W_\text{t} \iff x = \pm\frac{A}{\sqrt{2}}$ (khoảng thời gian liên tiếp $\frac{T}{4}$); $W_\text{đ} = 3W_\text{t} \iff x = \pm\frac{A}{2}$; $W_\text{t} = 3W_\text{đ} \iff x = \pm\frac{A\sqrt{3}}{2}$.
> - **Tỉ lệ theo biên độ:** Tăng biên độ $A$ lên $k$ lần thì cơ năng $E$ tăng lên $k^2$ lần ($E \propto A^2$).

---
[⬅ Quay lại danh mục chương](./README.md)
