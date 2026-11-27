# 📌 Chủ Đề: Biểu Thức Tọa Độ Các Phép Toán Vectơ

> **Chương trình:** Toán Học 12 (GDPT 2018)  
> **Chương II: Toạ Độ Vectơ Trong Không Gian (Oxyz)**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Thực hiện thành thạo các phép toán cộng, trừ hai vectơ và nhân một số thực với một vectơ bằng tọa độ.
- Nhận biết và vận dụng điều kiện hai vectơ cùng phương, ba điểm thẳng hàng trong không gian $Oxyz$.
- Tính được tọa độ trung điểm của đoạn thẳng và tọa độ trọng tâm của tam giác, tứ diện.
- Vận dụng quy tắc hình bình hành để xác định đỉnh thứ tư và giải các bài toán thực tế.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Biểu thức tọa độ của phép cộng, trừ và nhân với một số
Trong không gian $Oxyz$, cho hai vectơ $\vec{u} = (x_1; y_1; z_1)$, $\vec{v} = (x_2; y_2; z_2)$ và số thực $k \in \mathbb{R}$. Các phép toán vectơ được thực hiện trực tiếp trên từng thành phần tọa độ tương ứng (hoành với hoành, tung với tung, cao với cao):
- Phép cộng hai vectơ tương ứng cộng từng tọa độ.
- Phép trừ hai vectơ tương ứng trừ từng tọa độ.
- Phép nhân số thực $k$ với vectơ $\vec{u}$ tương ứng nhân $k$ vào từng tọa độ của $\vec{u}$.

### 2. Sự cùng phương của hai vectơ và ba điểm thẳng hàng
- Hai vectơ $\vec{u}$ và $\vec{v}$ ($\vec{v} \ne \vec{0}$) **cùng phương** khi và chỉ khi tồn tại số thực $k$ sao cho $\vec{u} = k\vec{v}$.
- Nếu các thành phần tọa độ của $\vec{v}$ đều khác $0$ ($x_2 y_2 z_2 \ne 0$), điều kiện cùng phương có thể viết gọn dưới dạng tỉ lệ:
  $$\frac{x_1}{x_2} = \frac{y_1}{y_2} = \frac{z_1}{z_2}$$
- Ba điểm phân biệt $A, B, C$ **thẳng hàng** khi và chỉ khi hai vectơ $\overrightarrow{AB}$ và $\overrightarrow{AC}$ cùng phương, tức là tồn tại $k \ne 0$ sao cho $\overrightarrow{AB} = k\overrightarrow{AC}$.

### 3. Tọa độ trung điểm và trọng tâm
Từ hệ thức trung điểm $\overrightarrow{IA} + \overrightarrow{IB} = \vec{0}$ và hệ thức trọng tâm $\overrightarrow{GA} + \overrightarrow{GB} + \overrightarrow{GC} = \vec{0}$, chiếu lên ba trục tọa độ ta thu được công thức trung bình cộng các tọa độ tương ứng.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

Cho $\vec{u} = (x_1; y_1; z_1)$, $\vec{v} = (x_2; y_2; z_2)$, $k \in \mathbb{R}$ và các điểm $A(x_A; y_A; z_A)$, $B(x_B; y_B; z_B)$, $C(x_C; y_C; z_C)$, $D(x_D; y_D; z_D)$:

1. **Tổng, hiệu và tích với số thực:**
   $$\vec{u} + \vec{v} = (x_1 + x_2; \; y_1 + y_2; \; z_1 + z_2)$$
   $$\vec{u} - \vec{v} = (x_1 - x_2; \; y_1 - y_2; \; z_1 - z_2)$$
   $$k\vec{u} = (kx_1; \; ky_1; \; kz_1)$$

2. **Điều kiện hai vectơ cùng phương ($\vec{v} \ne \vec{0}$):**
   $$\vec{u} \parallel \vec{v} \Leftrightarrow \vec{u} = k\vec{v} \Leftrightarrow \begin{cases} x_1 = kx_2 \\ y_1 = ky_2 \\ z_1 = kz_2 \end{cases}$$

3. **Tọa độ trung điểm $I$ của đoạn thẳng $AB$:**
   $$I\left(\frac{x_A + x_B}{2}; \; \frac{y_A + y_B}{2}; \; \frac{z_A + z_B}{2}\right)$$

4. **Tọa độ trọng tâm $G$ của tam giác $ABC$:**
   $$G\left(\frac{x_A + x_B + x_C}{3}; \; \frac{y_A + y_B + y_C}{3}; \; \frac{z_A + z_B + z_C}{3}\right)$$

5. **Tọa độ trọng tâm $G'$ của tứ diện $ABCD$ (mở rộng):**
   $$G'\left(\frac{x_A + x_B + x_C + x_D}{4}; \; \frac{y_A + y_B + y_C + y_D}{4}; \; \frac{z_A + z_B + z_C + z_D}{4}\right)$$

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart LR
    A["Phép toán tọa độ Oxyz"] --> B["Cộng / Trừ / Nhân số: Tính trên từng tọa độ"]
    A --> C["Cùng phương u = kv: Ba điểm A, B, C thẳng hàng"]
    A --> D["Điểm đặc biệt"]
    D --> D1["Trung điểm I: (A + B) / 2"]
    D --> D2["Trọng tâm tam giác G: (A + B + C) / 3"]
    D --> D3["Hình bình hành ABCD: AB = DC hay D = A + C - B"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="2" y="2" width="536" height="276" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <defs>
    <marker id="arrSky" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto">
      <path d="M0,0 L0,6 L7,3 z" fill="#38bdf8"/>
    </marker>
    <marker id="arrGrn" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto">
      <path d="M0,0 L0,6 L7,3 z" fill="#22c55e"/>
    </marker>
    <marker id="arrAmb" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto">
      <path d="M0,0 L0,6 L7,3 z" fill="#f59e0b"/>
    </marker>
  </defs>
  <!-- Left: Parallelogram ABCD -->
  <polygon points="60,190 210,190 250,80 100,80" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/>
  <line x1="60" y1="190" x2="250" y2="80" stroke="#475569" stroke-width="1.5" stroke-dasharray="4,4"/>
  <line x1="210" y1="190" x2="100" y2="80" stroke="#475569" stroke-width="1.5" stroke-dasharray="4,4"/>
  <line x1="60" y1="190" x2="204" y2="190" stroke="#22c55e" stroke-width="2.5" marker-end="url(#arrGrn)"/>
  <line x1="100" y1="80" x2="244" y2="80" stroke="#22c55e" stroke-width="2.5" marker-end="url(#arrGrn)"/>
  <circle cx="60" cy="190" r="4" fill="#e2e8f0"/>
  <circle cx="210" cy="190" r="4" fill="#e2e8f0"/>
  <circle cx="250" cy="80" r="4" fill="#e2e8f0"/>
  <circle cx="100" cy="80" r="5" fill="#ef4444"/>
  <circle cx="155" cy="135" r="4" fill="#f59e0b"/>
  <text x="42" y="208" fill="#e2e8f0" font-size="13" font-family="sans-serif">A</text>
  <text x="215" y="208" fill="#e2e8f0" font-size="13" font-family="sans-serif">B</text>
  <text x="256" y="76" fill="#e2e8f0" font-size="13" font-family="sans-serif">C</text>
  <text x="82" y="75" fill="#ef4444" font-size="13" font-family="sans-serif" font-weight="bold">D</text>
  <text x="163" y="138" fill="#f59e0b" font-size="12" font-family="sans-serif">I</text>
  <text x="68" y="238" fill="#38bdf8" font-size="12" font-family="sans-serif">ABCD hinh binh hanh:</text>
  <text x="68" y="256" fill="#22c55e" font-size="12" font-family="sans-serif">AB = DC  =&gt;  D = A + C - B</text>

  <!-- Divider -->
  <line x1="285" y1="25" x2="285" y2="255" stroke="#334155" stroke-width="1.5"/>

  <!-- Right: Triangle ABC with centroid G -->
  <polygon points="325,205 495,205 410,60" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/>
  <line x1="410" y1="60" x2="410" y2="205" stroke="#f59e0b" stroke-width="1.5" stroke-dasharray="4,4"/>
  <line x1="325" y1="205" x2="452.5" y2="132.5" stroke="#f59e0b" stroke-width="1.5" stroke-dasharray="4,4"/>
  <line x1="495" y1="205" x2="367.5" y2="132.5" stroke="#f59e0b" stroke-width="1.5" stroke-dasharray="4,4"/>
  <circle cx="325" cy="205" r="4" fill="#e2e8f0"/>
  <circle cx="495" cy="205" r="4" fill="#e2e8f0"/>
  <circle cx="410" cy="60" r="4" fill="#e2e8f0"/>
  <circle cx="410" cy="205" r="3.5" fill="#38bdf8"/>
  <circle cx="410" cy="156.7" r="5" fill="#ef4444"/>
  <text x="308" y="218" fill="#e2e8f0" font-size="13" font-family="sans-serif">A</text>
  <text x="502" y="218" fill="#e2e8f0" font-size="13" font-family="sans-serif">B</text>
  <text x="406" y="48" fill="#e2e8f0" font-size="13" font-family="sans-serif">C</text>
  <text x="415" y="220" fill="#38bdf8" font-size="12" font-family="sans-serif">M</text>
  <text x="418" y="153" fill="#ef4444" font-size="13" font-family="sans-serif" font-weight="bold">G</text>
  <text x="315" y="242" fill="#38bdf8" font-size="12" font-family="sans-serif">M = (A + B) / 2</text>
  <text x="315" y="260" fill="#ef4444" font-size="12" font-family="sans-serif">G = (A + B + C) / 3</text>
</svg>
<br><em>Hình 2: Minh họa quy tắc hình bình hành ($D = A + C - B$) và trung điểm, trọng tâm tam giác</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính tổ hợp tuyến tính của các vectơ và xét tính cùng phương
- **Phương pháp:**
  1. Nhân các hệ số vào tọa độ từng vectơ, sau đó cộng/trừ theo từng thành phần $(x; y; z)$.
  2. Để $\vec{u}$ cùng phương với $\vec{v}$ (hoặc $A, B, C$ thẳng hàng), lập hệ phương trình $\vec{u} = k\vec{v}$ (hoặc $\overrightarrow{AB} = k\overrightarrow{AC}$) rồi giải tìm $k$ và ẩn số.

### Dạng 2: Tìm điểm thỏa mãn điều kiện trung điểm, trọng tâm, hình bình hành
- **Phương pháp:**
  1. Nếu $I$ là trung điểm $AB$ và biết $A, I$, suy ra nhanh $x_B = 2x_I - x_A$ (tương tự cho $y_B, z_B$).
  2. Nếu $G$ là trọng tâm $\triangle ABC$ và biết $A, B, G$, suy ra nhanh $x_C = 3x_G - x_A - x_B$ (tương tự cho $y_C, z_C$).
  3. Nếu $ABCD$ là hình bình hành (chú ý đúng thứ tự đỉnh!), sử dụng $\overrightarrow{AB} = \overrightarrow{DC}$ (tức $x_D = x_A + x_C - x_B$, tương tự cho $y_D, z_D$).

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Trong không gian $Oxyz$, cho $\vec{a} = (2; -1; 3)$, $\vec{b} = (-1; 4; 2)$, $\vec{c} = (1; 2; -5)$.
a) Tìm tọa độ vectơ $\vec{v} = 2\vec{a} - 3\vec{b} + \vec{c}$.  
b) Tìm các số thực $m, n$ để vectơ $\vec{w} = (m; 5; n)$ cùng phương với vectơ $\vec{a}$.

**Lời giải:**
- a) Ta có $2\vec{a} = (4; -2; 6)$ và $-3\vec{b} = (3; -12; -6)$.
  Khi đó:
  $$\vec{v} = (4 + 3 + 1; \; -2 - 12 + 2; \; 6 - 6 - 5) = (8; -12; -5)$$
- b) Vì $\vec{a} \ne \vec{0}$ nên $\vec{w}$ cùng phương với $\vec{a}$ khi và chỉ khi tồn tại $k \in \mathbb{R}$ sao cho $\vec{w} = k\vec{a}$:
  $$\begin{cases} m = 2k \\ 5 = -k \\ n = 3k \end{cases} \Leftrightarrow \begin{cases} k = -5 \\ m = 2(-5) = -10 \\ n = 3(-5) = -15 \end{cases}$$
  Vậy $m = -10$ và $n = -15$.

### Ví dụ 2 (Vận dụng)
Trong không gian $Oxyz$, cho tam giác $ABC$ có $A(1; 2; -1)$, $B(3; -2; 5)$ và trọng tâm $G(2; 1; 3)$.
a) Tìm tọa độ đỉnh $C$.  
b) Tìm tọa độ điểm $D$ sao cho tứ giác $ABCD$ là hình bình hành.

**Lời giải:**
- a) Áp dụng công thức trọng tâm tam giác $ABC$:
  $$\begin{cases} x_G = \dfrac{x_A + x_B + x_C}{3} \\ y_G = \dfrac{y_A + y_B + y_C}{3} \\ z_G = \dfrac{z_A + z_B + z_C}{3} \end{cases} \Rightarrow \begin{cases} x_C = 3x_G - x_A - x_B = 3(2) - 1 - 3 = 2 \\ y_C = 3y_G - y_A - y_B = 3(1) - 2 - (-2) = 3 \\ z_C = 3z_G - z_A - z_B = 3(3) - (-1) - 5 = 5 \end{cases}$$
  Vậy $C(2; 3; 5)$.
- b) Vì $ABCD$ là hình bình hành nên $\overrightarrow{AB} = \overrightarrow{DC}$.
  Ta có $\overrightarrow{AB} = (3 - 1; \; -2 - 2; \; 5 - (-1)) = (2; -4; 6)$ và $\overrightarrow{DC} = (2 - x_D; \; 3 - y_D; \; 5 - z_D)$.
  Suy ra:
  $$\begin{cases} 2 - x_D = 2 \\ 3 - y_D = -4 \\ 5 - z_D = 6 \end{cases} \Leftrightarrow \begin{cases} x_D = 0 \\ y_D = 7 \\ z_D = -1 \end{cases} \Rightarrow D(0; 7; -1)$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo giải nhanh trắc nghiệm:**
> - **Tìm đỉnh thứ tư của hình bình hành $ABCD$:** Hai đường chéo $AC$ và $BD$ cắt nhau tại trung điểm nên $A + C = B + D \Rightarrow D = A + C - B$ (tính nhanh từng tọa độ).
> - **Kiểm tra 3 điểm $A, B, C$ thẳng hàng:** Tính $\overrightarrow{AB}$ và $\overrightarrow{AC}$, chia các tọa độ tương ứng xem tỉ lệ có bằng nhau không. Chú ý kiểm tra trường hợp tọa độ mẫu bằng $0$ thì tọa độ tử cũng phải bằng $0$.
> - **Mở rộng đẳng thức tâm tỉ cự:** Nếu $\alpha\overrightarrow{MA} + \beta\overrightarrow{MB} + \gamma\overrightarrow{MC} = \vec{0}$ (với $\alpha+\beta+\gamma \ne 0$) thì $M = \dfrac{\alpha A + \beta B + \gamma C}{\alpha + \beta + \gamma}$.

---
[⬅ Quay lại danh mục chương](./README.md)
