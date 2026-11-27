# 📌 Chủ Đề: Tích Có Hướng Của Hai Vectơ Và Ứng Dụng

> **Chương trình:** Toán Học 12 (GDPT 2018)  
> **Chương II: Toạ Độ Vectơ Trong Không Gian (Oxyz)**  
> **Mức độ:** Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nắm vững định nghĩa và công thức tọa độ tính tích có hướng $[\vec{u}, \vec{v}]$ của hai vectơ trong không gian $Oxyz$.
- Vận dụng tính chất vuông góc của tích có hướng để tìm một vectơ vuông góc với hai vectơ cho trước, kiểm tra tính cùng phương và tính đồng phẳng.
- Tính được diện tích hình bình hành, diện tích tam giác, thể tích khối hộp và thể tích tứ diện bằng công thức tích có hướng.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Định nghĩa tích có hướng của hai vectơ
Trong không gian $Oxyz$, cho hai vectơ $\vec{u} = (x_1; y_1; z_1)$ và $\vec{v} = (x_2; y_2; z_2)$. **Tích có hướng** (còn gọi là tích vectơ) của $\vec{u}$ và $\vec{v}$, kí hiệu là $[\vec{u}, \vec{v}]$ (hoặc $\vec{u} \times \vec{v}$), là **một vectơ** được xác định bởi:
$$[\vec{u}, \vec{v}] = \left( \begin{vmatrix} y_1 & z_1 \\ y_2 & z_2 \end{vmatrix}; \; \begin{vmatrix} z_1 & x_1 \\ z_2 & x_2 \end{vmatrix}; \; \begin{vmatrix} x_1 & y_1 \\ x_2 & y_2 \end{vmatrix} \right) = (y_1 z_2 - y_2 z_1; \; z_1 x_2 - z_2 x_1; \; x_1 y_2 - x_2 y_1)$$

### 2. Tính chất đặc trưng của tích có hướng
- **Tính vuông góc:** Vectơ $[\vec{u}, \vec{v}]$ vuông góc với cả $\vec{u}$ và $\vec{v}$:
  $$[\vec{u}, \vec{v}] \perp \vec{u} \quad \text{và} \quad [\vec{u}, \vec{v}] \perp \vec{v}$$
- **Tính phản giao hoán:** $[\vec{u}, \vec{v}] = -[\vec{v}, \vec{u}]$.
- **Độ dài tích có hướng:** $|[\vec{u}, \vec{v}]| = |\vec{u}| \cdot |\vec{v}| \cdot \sin(\vec{u}, \vec{v})$ (chính bằng diện tích hình bình hành dựng trên hai vectơ $\vec{u}$ và $\vec{v}$).
- **Điều kiện cùng phương:** Hai vectơ $\vec{u}, \vec{v}$ cùng phương $\Leftrightarrow [\vec{u}, \vec{v}] = \vec{0}$.
- **Điều kiện đồng phẳng:** Ba vectơ $\vec{u}, \vec{v}, \vec{w}$ đồng phẳng (tức bốn điểm $A, B, C, D$ đồng phẳng) $\Leftrightarrow [\vec{u}, \vec{v}] \cdot \vec{w} = 0$.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

Cho hai vectơ $\vec{u} = (x_1; y_1; z_1)$, $\vec{v} = (x_2; y_2; z_2)$ và các điểm $A, B, C, D$ trong không gian $Oxyz$:

1. **Công thức tính nhanh tích có hướng (quy tắc "Che cột – Nhân chéo"):**
   $$[\vec{u}, \vec{v}] = (y_1 z_2 - y_2 z_1; \; z_1 x_2 - z_2 x_1; \; x_1 y_2 - x_2 y_1)$$

2. **Diện tích hình bình hành $ABCD$:**
   $$S_{ABCD} = \left|[\overrightarrow{AB}, \overrightarrow{AD}]\right|$$

3. **Diện tích tam giác $ABC$:**
   $$S_{\triangle ABC} = \frac{1}{2} \left|[\overrightarrow{AB}, \overrightarrow{AC}]\right|$$

4. **Thể tích khối hộp $ABCD.A'B'C'D'$:**
   $$V_{\text{hộp}} = \left|[\overrightarrow{AB}, \overrightarrow{AD}] \cdot \overrightarrow{AA'}\right|$$

5. **Thể tích khối tứ diện $ABCD$:**
   $$V_{ABCD} = \frac{1}{6} \left|[\overrightarrow{AB}, \overrightarrow{AC}] \cdot \overrightarrow{AD}\right|$$

6. **Khoảng cách từ điểm $D$ đến mặt phẳng $(ABC)$:**
   $$d(D, (ABC)) = \frac{3 V_{ABCD}}{S_{\triangle ABC}} = \frac{\left|[\overrightarrow{AB}, \overrightarrow{AC}] \cdot \overrightarrow{AD}\right|}{\left|[\overrightarrow{AB}, \overrightarrow{AC}]\right|}$$

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Tích có hướng n = [u, v]"] --> B["n vuông góc u và n vuông góc v"]
    A --> C["Cùng phương: [u, v] = 0"]
    A --> D["Đồng phẳng: [u, v] . w = 0"]
    A --> E["Ứng dụng hình học"]
    E --> E1["S hình bình hành = |[AB, AD]|"]
    E --> E2["S tam giác ABC = 1/2 |[AB, AC]|"]
    E --> E3["V tứ diện ABCD = 1/6 |[AB, AC] . AD|"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="2" y="2" width="536" height="276" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <defs>
    <marker id="arrC1" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto">
      <path d="M0,0 L0,6 L7,3 z" fill="#38bdf8"/>
    </marker>
    <marker id="arrC2" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto">
      <path d="M0,0 L0,6 L7,3 z" fill="#22c55e"/>
    </marker>
    <marker id="arrC3" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto">
      <path d="M0,0 L0,6 L7,3 z" fill="#ef4444"/>
    </marker>
    <marker id="arrC4" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto">
      <path d="M0,0 L0,6 L7,3 z" fill="#f59e0b"/>
    </marker>
  </defs>
  <!-- Left: Cross product & Parallelogram Area -->
  <polygon points="55,205 185,205 235,145 105,145" fill="#1e293b" stroke="#475569" stroke-width="1.5"/>
  <line x1="55" y1="205" x2="178" y2="205" stroke="#38bdf8" stroke-width="2.5" marker-end="url(#arrC1)"/>
  <line x1="55" y1="205" x2="102" y2="148" stroke="#22c55e" stroke-width="2.5" marker-end="url(#arrC2)"/>
  <line x1="55" y1="205" x2="55" y2="55" stroke="#ef4444" stroke-width="3" marker-end="url(#arrC3)"/>
  <polyline points="55,193 67,193 67,205" fill="none" stroke="#f59e0b" stroke-width="1.5"/>
  <circle cx="55" cy="205" r="4" fill="#e2e8f0"/>
  <text x="65" y="65" fill="#ef4444" font-size="13" font-family="sans-serif" font-weight="bold">n = [u, v]</text>
  <text x="190" y="209" fill="#38bdf8" font-size="13" font-family="sans-serif" font-weight="bold">u</text>
  <text x="110" y="142" fill="#22c55e" font-size="13" font-family="sans-serif" font-weight="bold">v</text>
  <text x="95" y="182" fill="#cbd5e1" font-size="12" font-family="sans-serif">S = |[u, v]|</text>
  <text x="45" y="248" fill="#94a3b8" font-size="12" font-family="sans-serif">[u, v] vuong goc ca u va v</text>

  <!-- Divider -->
  <line x1="270" y1="25" x2="270" y2="255" stroke="#334155" stroke-width="1.5"/>

  <!-- Right: Tetrahedron ABCD -->
  <polygon points="315,200 475,200 410,145" fill="#1e293b" stroke="#38bdf8" stroke-width="1.5"/>
  <line x1="315" y1="200" x2="400" y2="60" stroke="#f59e0b" stroke-width="2" marker-end="url(#arrC4)"/>
  <line x1="475" y1="200" x2="400" y2="60" stroke="#94a3b8" stroke-width="1.5"/>
  <line x1="410" y1="145" x2="400" y2="60" stroke="#94a3b8" stroke-width="1.5"/>
  <line x1="315" y1="200" x2="468" y2="200" stroke="#38bdf8" stroke-width="2" marker-end="url(#arrC1)"/>
  <line x1="315" y1="200" x2="405" y2="149" stroke="#22c55e" stroke-width="2" marker-end="url(#arrC2)"/>
  <circle cx="315" cy="200" r="4" fill="#e2e8f0"/>
  <circle cx="475" cy="200" r="4" fill="#e2e8f0"/>
  <circle cx="410" cy="145" r="4" fill="#e2e8f0"/>
  <circle cx="400" cy="60" r="4.5" fill="#ef4444"/>
  <text x="300" y="212" fill="#e2e8f0" font-size="13" font-family="sans-serif">A</text>
  <text x="482" y="212" fill="#e2e8f0" font-size="13" font-family="sans-serif">B</text>
  <text x="418" y="146" fill="#e2e8f0" font-size="13" font-family="sans-serif">C</text>
  <text x="396" y="50" fill="#ef4444" font-size="13" font-family="sans-serif" font-weight="bold">D</text>
  <text x="295" y="238" fill="#38bdf8" font-size="12" font-family="sans-serif">S(ABC) = 1/2 |[AB, AC]|</text>
  <text x="295" y="256" fill="#f59e0b" font-size="12" font-family="sans-serif">V(ABCD) = 1/6 |[AB, AC] . AD|</text>
</svg>
<br><em>Hình 4: Ý nghĩa hình học của tích có hướng — diện tích hình bình hành và thể tích tứ diện</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính tích có hướng và kiểm tra tính đồng phẳng của bốn điểm
- **Phương pháp:**
  1. Viết tọa độ hai vectơ $\vec{u} = (x_1; y_1; z_1)$ và $\vec{v} = (x_2; y_2; z_2)$ thành hai hàng, lặp lại cột đầu để tính nhanh 3 định thức cấp 2 theo thứ tự: che cột $x \to$ che cột $y$ (nhớ đảo dấu hoặc lấy $z_1x_2 - z_2x_1$) $\to$ che cột $z$.
  2. Để kiểm tra 4 điểm $A, B, C, D$ đồng phẳng hay tạo thành một tứ diện:
     - Tính tích hỗn tạp $T = [\overrightarrow{AB}, \overrightarrow{AC}] \cdot \overrightarrow{AD}$.
     - Nếu $T = 0$: bốn điểm $A, B, C, D$ đồng phẳng.
     - Nếu $T \ne 0$: bốn điểm $A, B, C, D$ không đồng phẳng (lập thành tứ diện có $V = \frac{1}{6}|T|$).

### Dạng 2: Tính diện tích tam giác, thể tích tứ diện và chiều cao
- **Phương pháp:**
  1. Chọn 1 điểm làm gốc (ví dụ đỉnh $A$), tính 3 vectơ $\overrightarrow{AB}, \overrightarrow{AC}, \overrightarrow{AD}$.
  2. Tính $[\overrightarrow{AB}, \overrightarrow{AC}]$, suy ra $S_{\triangle ABC} = \frac{1}{2}|[\overrightarrow{AB}, \overrightarrow{AC}]|$.
  3. Lấy tích vô hướng của $[\overrightarrow{AB}, \overrightarrow{AC}]$ với $\overrightarrow{AD}$, suy ra $V_{ABCD} = \frac{1}{6}|[\overrightarrow{AB}, \overrightarrow{AC}] \cdot \overrightarrow{AD}|$.
  4. Tính chiều cao hạ từ $D$ xuống $(ABC)$ theo công thức $h = \dfrac{3V_{ABCD}}{S_{\triangle ABC}}$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Thông hiểu)
Trong không gian $Oxyz$, cho $\vec{u} = (1; -2; 3)$ và $\vec{v} = (2; 1; -1)$.
a) Tính tích có hướng $[\vec{u}, \vec{v}]$.  
b) Kiểm chứng rằng $[\vec{u}, \vec{v}]$ vuông góc với cả $\vec{u}$ và $\vec{v}$.

**Lời giải:**
- a) Áp dụng công thức tích có hướng:
  $$[\vec{u}, \vec{v}] = \big((-2)(-1) - 1\cdot 3; \; 3\cdot 2 - (-1)\cdot 1; \; 1\cdot 1 - 2\cdot(-2)\big) = (-1; 7; 5)$$
- b) Tính tích vô hướng để kiểm chứng:
  $$[\vec{u}, \vec{v}] \cdot \vec{u} = (-1)\cdot 1 + 7\cdot (-2) + 5\cdot 3 = -1 - 14 + 15 = 0 \Rightarrow [\vec{u}, \vec{v}] \perp \vec{u}$$
  $$[\vec{u}, \vec{v}] \cdot \vec{v} = (-1)\cdot 2 + 7\cdot 1 + 5\cdot (-1) = -2 + 7 - 5 = 0 \Rightarrow [\vec{u}, \vec{v}] \perp \vec{v}$$

### Ví dụ 2 (Vận dụng)
Trong không gian $Oxyz$, cho bốn điểm $A(1; 0; 2)$, $B(2; 1; 0)$, $C(0; 2; 1)$ và $D(3; 1; 4)$.
a) Tính diện tích tam giác $ABC$.  
b) Chứng tỏ $A, B, C, D$ tạo thành một tứ diện. Tính thể tích tứ diện $ABCD$ và độ dài đường cao $h$ hạ từ đỉnh $D$ xuống mặt phẳng $(ABC)$.

**Lời giải:**
- Ta có $\overrightarrow{AB} = (1; 1; -2)$, $\overrightarrow{AC} = (-1; 2; -1)$, $\overrightarrow{AD} = (2; 1; 2)$.
- a) Tính tích có hướng $[\overrightarrow{AB}, \overrightarrow{AC}]$:
  $$[\overrightarrow{AB}, \overrightarrow{AC}] = \big(1(-1) - 2(-2); \; (-2)(-1) - (-1)\cdot 1; \; 1\cdot 2 - (-1)\cdot 1\big) = (3; 3; 3)$$
  Diện tích tam giác $ABC$ là:
  $$S_{\triangle ABC} = \frac{1}{2}\left|[\overrightarrow{AB}, \overrightarrow{AC}]\right| = \frac{1}{2}\sqrt{3^2 + 3^2 + 3^2} = \frac{3\sqrt{3}}{2}$$
- b) Tính tích hỗn tạp:
  $$[\overrightarrow{AB}, \overrightarrow{AC}] \cdot \overrightarrow{AD} = 3\cdot 2 + 3\cdot 1 + 3\cdot 2 = 15 \ne 0$$
  Vì $[\overrightarrow{AB}, \overrightarrow{AC}] \cdot \overrightarrow{AD} \ne 0$ nên $A, B, C, D$ không đồng phẳng, suy ra chúng tạo thành một tứ diện.
  Thể tích tứ diện $ABCD$ là:
  $$V_{ABCD} = \frac{1}{6}\left|[\overrightarrow{AB}, \overrightarrow{AC}] \cdot \overrightarrow{AD}\right| = \frac{15}{6} = \frac{5}{2}$$
  Độ dài đường cao $h$ hạ từ $D$ xuống $(ABC)$:
  $$h = \frac{3 V_{ABCD}}{S_{\triangle ABC}} = \frac{3 \cdot \frac{5}{2}}{\frac{3\sqrt{3}}{2}} = \frac{5}{\sqrt{3}} = \frac{5\sqrt{3}}{3}$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo tính nhanh & kiểm tra kết quả tích có hướng:**
> - **Mẹo tự kiểm tra ngay sau khi tính $\vec{n} = [\vec{u}, \vec{v}]$:** Nhẩm nhanh $\vec{n}\cdot\vec{u}$ và $\vec{n}\cdot\vec{v}$. Nếu cả hai đều bằng $0$ thì kết quả gần như chắc chắn đúng!
> - **Phân biệt hệ số thể tích:** Khối hộp có hệ số $1$, khối chóp tứ giác (hoặc hình chóp có đáy là hình bình hành) có hệ số $\frac{1}{3}$, **tứ diện có hệ số $\frac{1}{6}$**.
> - **Chú ý tích vô hướng vs tích có hướng:** $\vec{u}\cdot\vec{v}$ cho ra **một số**; $[\vec{u}, \vec{v}]$ cho ra **một vectơ**.

---
[⬅ Quay lại danh mục chương](./README.md)
