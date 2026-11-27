# 📌 Chủ Đề: Động Lượng và Xung Lượng của Lực

> **Chương trình:** Vật Lí 10 (GDPT 2018)  
> **Chương V: Động Lượng và Định Luật Bảo Toàn Động Lượng**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Phát biểu được định nghĩa động lượng, viết được công thức $\vec{p} = m\vec{v}$ và nêu đúng đơn vị đo trong hệ SI.
- Nêu được khái niệm xung lượng của lực $\vec{I} = \vec{F}\Delta t$ và ý nghĩa hình học trên đồ thị lực – thời gian ($F-t$).
- Thiết lập và vận dụng được mối liên hệ giữa xung lượng của lực và độ biến thiên động lượng ($\vec{F}\Delta t = \Delta\vec{p}$).
- Giải thích được một số hiện tượng thực tiễn liên quan đến giảm lực va chạm bằng cách tăng thời gian tương tác.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Động lượng
- **Khái niệm:** Động lượng của một vật khối lượng $m$ đang chuyển động với vận tốc $\vec{v}$ là đại lượng vectơ được xác định bởi tích của khối lượng và vectơ vận tốc của vật.
- **Đặc điểm:** Luôn **cùng phương, cùng chiều** với $\vec{v}$ (do $m > 0$); độ lớn $p = mv$ đặc trưng cho trạng thái chuyển động về mặt động lực học; phụ thuộc vào hệ quy chiếu. Đơn vị: $\text{kg}\cdot\text{m/s}$ (hoặc $\text{N}\cdot\text{s}$).

### 2. Xung lượng của lực
- **Khái niệm:** Khi một lực $\vec{F}$ không đổi tác dụng lên vật trong khoảng thời gian $\Delta t$, tích $\vec{F}\Delta t$ gọi là **xung lượng của lực** $\vec{F}$ trong khoảng thời gian $\Delta t$ đó.
- **Đặc điểm:** Là đại lượng vectơ cùng hướng với $\vec{F}$, đơn vị $\text{N}\cdot\text{s}$. Khi lực thay đổi theo thời gian, độ lớn xung lượng bằng **diện tích hình phẳng** giới hạn bởi đường biểu diễn $F(t)$ và trục thời gian $Ot$.

### 3. Liên hệ giữa xung lượng của lực và độ biến thiên động lượng
- Từ định luật II Newton với vật có khối lượng $m$ không đổi chịu hợp lực $\vec{F}$ trong khoảng thời gian $\Delta t$:
  $$\vec{F} = m\vec{a} = m\frac{\vec{v}_2 - \vec{v}_1}{\Delta t} = \frac{\vec{p}_2 - \vec{p}_1}{\Delta t} = \frac{\Delta\vec{p}}{\Delta t} \implies \vec{F}\Delta t = \Delta\vec{p} = \vec{p}_2 - \vec{p}_1$$
- **Phát biểu:** Độ biến thiên động lượng của một vật trong một khoảng thời gian bằng xung lượng của tổng các lực tác dụng lên vật trong khoảng thời gian đó.
- **Ý nghĩa thực tiễn:** Với cùng độ biến thiên động lượng $\Delta p$, khi kéo dài thời gian va chạm $\Delta t$ thì lực tác dụng trung bình $F = \frac{\Delta p}{\Delta t}$ giảm đi đáng kể (túi khí ô tô, nệm nhảy cao, khuỵu gối khi tiếp đất).

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Đại lượng / Định luật | Công thức | Giải thích kí hiệu & Đơn vị (SI) |
| :--- | :--- | :--- |
| **Vectơ động lượng** | $\vec{p} = m\vec{v}$ | $m$: khối lượng ($\text{kg}$); $\vec{v}$: vận tốc ($\text{m/s}$); $\vec{p}$: động lượng ($\text{kg}\cdot\text{m/s}$) |
| **Độ lớn động lượng** | $p = mv$ | $p \ge 0$ ($\text{kg}\cdot\text{m/s}$) |
| **Xung lượng của lực không đổi** | $\vec{I} = \vec{F}\Delta t$ | $\vec{F}$: lực tác dụng ($\text{N}$); $\Delta t$: thời gian tác dụng ($\text{s}$); $\vec{I}$: xung lượng ($\text{N}\cdot\text{s}$) |
| **Định lí biến thiên động lượng** | $\Delta\vec{p} = \vec{p}_2 - \vec{p}_1 = \vec{F}\Delta t$ | $\vec{p}_1, \vec{p}_2$: động lượng đầu và cuối ($\text{kg}\cdot\text{m/s}$) |
| **Dạng tổng quát ĐL II Newton** | $\vec{F} = \frac{\Delta\vec{p}}{\Delta t}$ | $\vec{F}$: hợp lực trung bình tác dụng lên vật ($\text{N}$) |
| **Độ lớn khi $\vec{p}_1, \vec{p}_2$ hợp góc $\alpha$** | $\Delta p = \sqrt{p_1^2 + p_2^2 - 2p_1 p_2 \cos\alpha}$ | $\alpha = (\vec{p}_1, \vec{p}_2)$ (tính theo quy tắc hiệu hai vectơ) |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Trạng thái chuyển động (m, v)"] --> B["Động lượng: p = m.v"]
    C["Tương tác lực F trong Delta t"] --> D["Xung lượng: I = F.Delta t"]
    B --> E["Định lí biến thiên động lượng: Delta p = I"]
    D --> E
    E --> F["Chuyển động thẳng (chiếu lên trục Ox)"]
    E --> G["Chuyển động 2D (quy tắc hình bình hành)"]
    E --> H["Ứng dụng giảm lực va chạm: tăng Delta t để giảm F"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <defs>
    <marker id="arrow-cyan" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#38bdf8"/>
    </marker>
    <marker id="arrow-green" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#22c55e"/>
    </marker>
    <marker id="arrow-amber" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#f59e0b"/>
    </marker>
    <marker id="arrow-red" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#ef4444"/>
    </marker>
  </defs>

  <text x="135" y="28" fill="#e2e8f0" font-size="13" font-weight="bold" text-anchor="middle">Phép cộng vectơ: p₂ = p₁ + F·Δt</text>
  <line x1="40" y1="210" x2="200" y2="210" stroke="#38bdf8" stroke-width="3" marker-end="url(#arrow-cyan)"/>
  <text x="120" y="232" fill="#38bdf8" font-size="13" font-weight="bold" text-anchor="middle">p₁ (ban đầu)</text>

  <line x1="205" y1="210" x2="205" y2="90" stroke="#f59e0b" stroke-width="3" marker-end="url(#arrow-amber)"/>
  <text x="238" y="152" fill="#f59e0b" font-size="12" font-weight="bold" text-anchor="middle">Δp = F·Δt</text>

  <line x1="40" y1="210" x2="201" y2="91" stroke="#22c55e" stroke-width="3" marker-end="url(#arrow-green)"/>
  <text x="108" y="135" fill="#22c55e" font-size="13" font-weight="bold" text-anchor="middle">p₂ (lúc sau)</text>

  <circle cx="40" cy="210" r="4" fill="#e2e8f0"/>
  <rect x="193" y="198" width="12" height="12" fill="none" stroke="#94a3b8" stroke-width="1.2"/>

  <line x1="280" y1="20" x2="280" y2="260" stroke="#334155" stroke-width="1.5" stroke-dasharray="5,5"/>

  <text x="410" y="28" fill="#e2e8f0" font-size="13" font-weight="bold" text-anchor="middle">Đồ thị F - t (Xung lượng = Diện tích)</text>
  <line x1="315" y1="220" x2="510" y2="220" stroke="#94a3b8" stroke-width="2" marker-end="url(#arrow-cyan)"/>
  <line x1="315" y1="220" x2="315" y2="55" stroke="#94a3b8" stroke-width="2" marker-end="url(#arrow-cyan)"/>
  <text x="515" y="224" fill="#94a3b8" font-size="12">t</text>
  <text x="303" y="60" fill="#94a3b8" font-size="12">F</text>

  <path d="M 335 220 Q 360 70 385 220 Z" fill="#ef4444" fill-opacity="0.28" stroke="#ef4444" stroke-width="2.5"/>
  <text x="360" y="72" fill="#ef4444" font-size="11" font-weight="bold" text-anchor="middle">Δt nhỏ → Fmax lớn</text>

  <path d="M 395 220 Q 445 140 495 220 Z" fill="#22c55e" fill-opacity="0.28" stroke="#22c55e" stroke-width="2.5"/>
  <text x="452" y="142" fill="#22c55e" font-size="11" font-weight="bold" text-anchor="middle">Δt lớn → Fmax nhỏ</text>

  <text x="410" y="252" fill="#cbd5e1" font-size="11" text-anchor="middle">Cùng diện tích (Δp bằng nhau) khi Δt tăng thì F giảm</text>
</svg>
<br><em>Hình 1: Phép cộng vectơ biến thiên động lượng và ý nghĩa hình học trên đồ thị F–t</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính động lượng và độ biến thiên động lượng
- **Bước 1:** Xác định khối lượng $m$, vận tốc đầu $\vec{v}_1$ và vận tốc sau $\vec{v}_2$, tính $\vec{p}_1 = m\vec{v}_1$ và $\vec{p}_2 = m\vec{v}_2$.
- **Bước 2:** Tính $\Delta\vec{p} = \vec{p}_2 - \vec{p}_1$:
  - Chuyển động thẳng (cùng phương): chọn trục $Ox$, lấy dấu đại số $p_{1x}, p_{2x}$ và tính $\Delta p_x = p_{2x} - p_{1x}$.
  - Chuyển động 2D (hợp góc $\alpha$): dùng tam giác vectơ và định lí hàm số cosin $\Delta p = \sqrt{p_1^2 + p_2^2 - 2p_1p_2\cos\alpha}$.

### Dạng 2: Xác định lực tác dụng trung bình và thời gian tương tác
- **Bước 1:** Tính độ biến thiên động lượng $\Delta\vec{p} = \vec{p}_2 - \vec{p}_1$ (chú ý đổi dấu vận tốc khi vật bật ngược trở lại).
- **Bước 2:** Áp dụng $\vec{F}\Delta t = \Delta\vec{p} \Rightarrow F = \frac{|\Delta\vec{p}|}{\Delta t}$ hoặc $\Delta t = \frac{|\Delta\vec{p}|}{F}$. Hướng của lực $\vec{F}$ trùng với hướng của $\Delta\vec{p}$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Mức Nhận biết – Thông hiểu)
Một quả bóng đá khối lượng $m = 0{,}4\text{ kg}$ bay theo phương ngang với tốc độ $v_1 = 15\text{ m/s}$ đến đập vuông góc vào bức tường rồi bật ngược trở lại theo phương cũ với tốc độ $v_2 = 10\text{ m/s}$. Thời gian bóng tiếp xúc với tường là $\Delta t = 0{,}05\text{ s}$. Tính độ lớn độ biến thiên động lượng của quả bóng và lực trung bình do tường tác dụng lên bóng.

**Lời giải:**
- Chọn trục $Ox$ nằm ngang, chiều dương hướng từ tường ra ngoài (chiều bóng bật ngược trở lại).
- Vận tốc trước và sau va chạm: $v_{1x} = -15\text{ m/s}$, $v_{2x} = +10\text{ m/s}$.
- Độ biến thiên động lượng theo phương $Ox$:
  $$\Delta p_x = m(v_{2x} - v_{1x}) = 0{,}4 \cdot [10 - (-15)] = 0{,}4 \cdot 25 = 10\text{ kg}\cdot\text{m/s}$$
  Độ lớn độ biến thiên động lượng là $|\Delta\vec{p}| = 10\text{ kg}\cdot\text{m/s}$.
- Lực trung bình do tường tác dụng lên bóng:
  $$F_x = \frac{\Delta p_x}{\Delta t} = \frac{10}{0{,}05} = 200\text{ N}$$
  Lực tác dụng có độ lớn $200\text{ N}$ và hướng từ tường ra ngoài.

### Ví dụ 2 (Mức Vận dụng)
Một vật nhỏ khối lượng $m = 0{,}5\text{ kg}$ đang chuyển động theo phương ngang với vận tốc $v_1 = 16\text{ m/s}$ thì chịu tác dụng của lực không đổi $\vec{F}$ phương thẳng đứng hướng lên có độ lớn $F = 6\text{ N}$ trong khoảng thời gian $\Delta t = 1\text{ s}$ (bỏ qua trọng lực và lực cản). Xác định tốc độ và hướng chuyển động của vật ngay sau khi lực ngừng tác dụng.

**Lời giải:**
- Động lượng ban đầu (phương ngang): $p_1 = m v_1 = 0{,}5 \cdot 16 = 8\text{ kg}\cdot\text{m/s}$.
- Xung lượng của lực $\vec{F}$ (phương thẳng đứng hướng lên): $I = F\Delta t = 6 \cdot 1 = 6\text{ N}\cdot\text{s}$.
- Theo định lí biến thiên động lượng $\vec{p}_2 = \vec{p}_1 + \vec{I}$, vì $\vec{p}_1 \perp \vec{I}$ nên:
  $$p_2 = \sqrt{p_1^2 + I^2} = \sqrt{8^2 + 6^2} = 10\text{ kg}\cdot\text{m/s}$$
- Tốc độ lúc sau: $v_2 = \frac{p_2}{m} = \frac{10}{0{,}5} = 20\text{ m/s}$.
- Góc hợp bởi $\vec{v}_2$ và phương ngang ban đầu: $\tan\theta = \frac{I}{p_1} = \frac{6}{8} = 0{,}75 \Rightarrow \theta \approx 36{,}87^\circ$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **3 Công Thức Cốt Lõi & Lưu Ý Vàng**
> - **Động lượng:** $\vec{p} = m\vec{v}$ ($\text{kg}\cdot\text{m/s}$), luôn cùng hướng với $\vec{v}$.
> - **Xung lượng:** $\vec{I} = \vec{F}\Delta t$ ($\text{N}\cdot\text{s}$), bằng **diện tích** dưới đường cong trên đồ thị $F-t$.
> - **Liên hệ:** $\Delta\vec{p} = \vec{p}_2 - \vec{p}_1 = \vec{F}\Delta t$.
> - **Lỗi sai thường gặp:** Quên dấu âm khi vật đổi chiều chuyển động! Khi vật đập tường bật ngược lại, $|\Delta p| = m(v_2 + v_1)$, **không phải** $m|v_2 - v_1|$.

---
[⬅ Quay lại danh mục chương](./README.md)
