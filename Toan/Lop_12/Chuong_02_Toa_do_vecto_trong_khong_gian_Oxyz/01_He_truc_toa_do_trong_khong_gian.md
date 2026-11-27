# 📌 Chủ Đề: Hệ Trục Tọa Độ Trong Không Gian

> **Chương trình:** Toán Học 12 (GDPT 2018)  
> **Chương II: Toạ Độ Vectơ Trong Không Gian (Oxyz)**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nhận biết được hệ trục tọa độ $Oxyz$ trong không gian, các trục tọa độ, mặt phẳng tọa độ và các vectơ đơn vị $\vec{i}, \vec{j}, \vec{k}$.
- Xác định được tọa độ của một điểm và tọa độ của một vectơ trong không gian $Oxyz$.
- Tính được tọa độ vectơ $\overrightarrow{AB}$ khi biết tọa độ hai đầu mút $A, B$.
- Xác định được hình chiếu vuông góc và điểm đối xứng của một điểm lên các trục tọa độ, mặt phẳng tọa độ và gốc tọa độ.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Hệ trục tọa độ trong không gian
Trong không gian, xét ba trục $Ox, Oy, Oz$ vuông góc với nhau từng đôi một và cắt nhau tại gốc $O$. Gọi $\vec{i}, \vec{j}, \vec{k}$ lần lượt là các vectơ đơn vị trên các trục $Ox, Oy, Oz$:
- $|\vec{i}| = |\vec{j}| = |\vec{k}| = 1$.
- $\vec{i} \perp \vec{j}$, $\vec{j} \perp \vec{k}$, $\vec{k} \perp \vec{i}$.

Hệ ba trục như vậy gọi là **hệ trục tọa độ vuông góc $Oxyz$** (hay gọi tắt là **hệ tọa độ $Oxyz$**).
- Điểm $O$ gọi là **gốc tọa độ**.
- Các trục $Ox, Oy, Oz$ lần lượt là **trục hoành**, **trục tung**, **trục cao**.
- Các mặt phẳng $(Oxy), (Oyz), (Oxz)$ đôi một vuông góc gọi là các **mặt phẳng tọa độ**.

### 2. Tọa độ của điểm và tọa độ của vectơ
- **Tọa độ của điểm:** Với mỗi điểm $M$ trong không gian $Oxyz$, tồn tại duy nhất bộ ba số thực $(x; y; z)$ sao cho:
  $$\overrightarrow{OM} = x\vec{i} + y\vec{j} + z\vec{k}$$
  Bộ $(x; y; z)$ gọi là **tọa độ của điểm $M$**, kí hiệu $M(x; y; z)$ ($x$: hoành độ, $y$: tung độ, $z$: cao độ).
- **Tọa độ của vectơ:** Với mỗi vectơ $\vec{u}$ trong không gian $Oxyz$, tồn tại duy nhất bộ ba số thực $(a; b; c)$ sao cho:
  $$\vec{u} = a\vec{i} + b\vec{j} + c\vec{k}$$
  Bộ $(a; b; c)$ gọi là **tọa độ của vectơ $\vec{u}$**, kí hiệu $\vec{u} = (a; b; c)$ hoặc $\vec{u}(a; b; c)$.

### 3. Tính chất đặc biệt của điểm trong Oxyz

| Vị trí / Phép biến đổi của $M(x; y; z)$ | Điều kiện / Tọa độ tương ứng |
|---|---|
| $M \in Ox$ / $M \in Oy$ / $M \in Oz$ | $(x; 0; 0)$ / $(0; y; 0)$ / $(0; 0; z)$ |
| $M \in (Oxy)$ / $M \in (Oyz)$ / $M \in (Oxz)$ | $(x; y; 0)$ / $(0; y; z)$ / $(x; 0; z)$ |
| Hình chiếu lên $Ox, Oy, Oz$ | $H_x(x; 0; 0)$, $H_y(0; y; 0)$, $H_z(0; 0; z)$ |
| Hình chiếu lên $(Oxy), (Oyz), (Oxz)$ | $H_{xy}(x; y; 0)$, $H_{yz}(0; y; z)$, $H_{xz}(x; 0; z)$ |
| Đối xứng qua $O$ | $M'(-x; -y; -z)$ |
| Đối xứng qua trục $Ox, Oy, Oz$ | $(x; -y; -z)$, $(-x; y; -z)$, $(-x; -y; z)$ |
| Đối xứng qua $(Oxy), (Oyz), (Oxz)$ | $(x; y; -z)$, $(-x; y; z)$, $(x; -y; z)$ |

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ
1. **Tọa độ vectơ đơn vị và vectơ không:**
   $$\vec{i} = (1; 0; 0), \quad \vec{j} = (0; 1; 0), \quad \vec{k} = (0; 0; 1), \quad \vec{0} = (0; 0; 0)$$
2. **Liên hệ giữa điểm và vectơ vị trí:**
   $$M(x; y; z) \Leftrightarrow \overrightarrow{OM} = (x; y; z) = x\vec{i} + y\vec{j} + z\vec{k}$$
3. **Tọa độ vectơ nối hai điểm $A(x_A; y_A; z_A)$ và $B(x_B; y_B; z_B)$:**
   $$\overrightarrow{AB} = (x_B - x_A; \; y_B - y_A; \; z_B - z_A)$$
4. **Tính bằng nhau của hai vectơ:** Cho $\vec{u} = (x_1; y_1; z_1)$ và $\vec{v} = (x_2; y_2; z_2)$:
   $$\vec{u} = \vec{v} \Leftrightarrow \begin{cases} x_1 = x_2 \\ y_1 = y_2 \\ z_1 = z_2 \end{cases}$$

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Hệ trục tọa độ Oxyz"] --> B["Ba trục vuông góc đôi một Ox, Oy, Oz"]
    A --> C["Vectơ đơn vị i, j, k"]
    C --> D["Tọa độ điểm M(x; y; z): OM = xi + yj + zk"]
    C --> E["Tọa độ vectơ u = ai + bj + ck"]
    D --> F["Vectơ AB = (xB - xA; yB - yA; zB - zA)"]
    D --> G["Hình chiếu và điểm đối xứng: giữ nguyên hoặc đổi dấu thành phần tương ứng"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="2" y="2" width="536" height="276" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <defs>
    <marker id="arrBlue" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto">
      <path d="M0,0 L0,6 L7,3 z" fill="#38bdf8"/>
    </marker>
    <marker id="arrGreen" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto">
      <path d="M0,0 L0,6 L7,3 z" fill="#22c55e"/>
    </marker>
    <marker id="arrAmber" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto">
      <path d="M0,0 L0,6 L7,3 z" fill="#f59e0b"/>
    </marker>
  </defs>
  <!-- Origin O(220, 190) -->
  <!-- Axes -->
  <line x1="220" y1="190" x2="100" y2="255" stroke="#94a3b8" stroke-width="2" marker-end="url(#arrBlue)"/>
  <line x1="220" y1="190" x2="470" y2="190" stroke="#94a3b8" stroke-width="2" marker-end="url(#arrBlue)"/>
  <line x1="220" y1="190" x2="220" y2="30" stroke="#94a3b8" stroke-width="2" marker-end="url(#arrBlue)"/>
  <!-- Unit vectors -->
  <line x1="220" y1="190" x2="184" y2="210" stroke="#22c55e" stroke-width="3" marker-end="url(#arrGreen)"/>
  <line x1="220" y1="190" x2="270" y2="190" stroke="#22c55e" stroke-width="3" marker-end="url(#arrGreen)"/>
  <line x1="220" y1="190" x2="220" y2="142" stroke="#22c55e" stroke-width="3" marker-end="url(#arrGreen)"/>
  <!-- Box for point M(x; y; z) -->
  <!-- Mx=(160, 222.5), My=(360, 190), Mxy=(300, 222.5), M=(300, 92.5), Mz=(220, 60) -->
  <line x1="160" y1="222.5" x2="300" y2="222.5" stroke="#475569" stroke-width="1.5" stroke-dasharray="4,4"/>
  <line x1="360" y1="190" x2="300" y2="222.5" stroke="#475569" stroke-width="1.5" stroke-dasharray="4,4"/>
  <line x1="300" y1="222.5" x2="300" y2="92.5" stroke="#475569" stroke-width="1.5" stroke-dasharray="4,4"/>
  <line x1="220" y1="60" x2="300" y2="92.5" stroke="#475569" stroke-width="1.5" stroke-dasharray="4,4"/>
  <!-- Vector OM -->
  <line x1="220" y1="190" x2="300" y2="92.5" stroke="#f59e0b" stroke-width="2.5" marker-end="url(#arrAmber)"/>
  <!-- Points -->
  <circle cx="220" cy="190" r="4" fill="#e2e8f0"/>
  <circle cx="300" cy="92.5" r="5" fill="#ef4444"/>
  <circle cx="300" cy="222.5" r="3.5" fill="#38bdf8"/>
  <!-- Labels -->
  <text x="90" y="268" fill="#38bdf8" font-size="14" font-family="sans-serif" font-weight="bold">x</text>
  <text x="478" y="195" fill="#38bdf8" font-size="14" font-family="sans-serif" font-weight="bold">y</text>
  <text x="228" y="34" fill="#38bdf8" font-size="14" font-family="sans-serif" font-weight="bold">z</text>
  <text x="203" y="185" fill="#e2e8f0" font-size="13" font-family="sans-serif">O</text>
  <text x="192" y="220" fill="#22c55e" font-size="13" font-family="sans-serif">i</text>
  <text x="255" y="180" fill="#22c55e" font-size="13" font-family="sans-serif">j</text>
  <text x="204" y="152" fill="#22c55e" font-size="13" font-family="sans-serif">k</text>
  <text x="310" y="88" fill="#ef4444" font-size="14" font-family="sans-serif" font-weight="bold">M(x; y; z)</text>
  <text x="308" y="236" fill="#38bdf8" font-size="12" font-family="sans-serif">H(x; y; 0)</text>
  <text x="266" y="135" fill="#f59e0b" font-size="13" font-family="sans-serif">OM = xi + yj + zk</text>
  <text x="150" y="238" fill="#94a3b8" font-size="12" font-family="sans-serif">x</text>
  <text x="358" y="180" fill="#94a3b8" font-size="12" font-family="sans-serif">y</text>
  <text x="204" y="64" fill="#94a3b8" font-size="12" font-family="sans-serif">z</text>
</svg>
<br><em>Hình 1: Biểu diễn điểm $M(x; y; z)$ và hệ trục tọa độ $Oxyz$ với ba vectơ đơn vị $\vec{i}, \vec{j}, \vec{k}$</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tìm tọa độ điểm, tọa độ vectơ từ biểu diễn hình học hoặc khai triển $\vec{i}, \vec{j}, \vec{k}$
- **Phương pháp:**
  1. Đọc hệ số đứng trước $\vec{i}, \vec{j}, \vec{k}$ để viết tọa độ $(x; y; z)$ (thành phần nào khuyết thì giá trị bằng $0$).
  2. Nếu đề cho hình khối gắn vào hệ trục $Oxyz$, xác định hình chiếu của điểm lên $Ox, Oy, Oz$ hoặc dùng quy tắc cộng vectơ $\overrightarrow{OM} = \overrightarrow{OM_x} + \overrightarrow{OM_y} + \overrightarrow{OM_z}$.
  3. Tính $\overrightarrow{AB} = (x_B - x_A; y_B - y_A; z_B - z_A)$ (lấy tọa độ điểm ngọn trừ điểm gốc).

### Dạng 2: Tìm hình chiếu vuông góc và điểm đối xứng
- **Phương pháp (Quy tắc "Khuyết gì giữ nấy" – "Chiếu đâu giữ đó"):**
  1. **Hình chiếu vuông góc** của $M(x; y; z)$ lên trục hoặc mặt phẳng nào thì **giữ nguyên** các tọa độ có tên trong trục/mặt phẳng đó, các tọa độ còn lại bằng $0$.
  2. **Điểm đối xứng** của $M(x; y; z)$ qua trục hoặc mặt phẳng nào thì **giữ nguyên** các tọa độ có tên trong trục/mặt phẳng đó, **đổi dấu** các tọa độ còn lại.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Cho hình hộp chữ nhật $OABC.O'A'B'C'$ gắn vào hệ trục tọa độ $Oxyz$ sao cho $O(0; 0; 0)$, $A \in Ox$, $C \in Oy$, $O' \in Oz$ và biết $OA = 3$, $OC = 4$, $OO' = 5$. Tìm tọa độ các điểm $B, B'$ và vectơ $\overrightarrow{AB'}$.

**Lời giải:**
- Vì $A \in Ox, C \in Oy, O' \in Oz$ (theo chiều dương các trục) và $OA = 3, OC = 4, OO' = 5$ nên:
  $$A(3; 0; 0), \quad C(0; 4; 0), \quad O'(0; 0; 5)$$
- Trong mặt phẳng $(Oxy)$, $OABC$ là hình chữ nhật nên $\overrightarrow{OB} = \overrightarrow{OA} + \overrightarrow{OC} = 3\vec{i} + 4\vec{j} \Rightarrow B(3; 4; 0)$.
- Vì $OABC.O'A'B'C'$ là hình hộp chữ nhật nên $\overrightarrow{OB'} = \overrightarrow{OA} + \overrightarrow{OC} + \overrightarrow{OO'} = 3\vec{i} + 4\vec{j} + 5\vec{k} \Rightarrow B'(3; 4; 5)$.
- Tọa độ vectơ $\overrightarrow{AB'}$:
  $$\overrightarrow{AB'} = (3 - 3; \; 4 - 0; \; 5 - 0) = (0; 4; 5)$$

### Ví dụ 2 (Vận dụng)
Trong không gian $Oxyz$, một thiết bị bay không người lái (drone) xuất phát từ $A(1; -2; 3)$ bay thẳng đến $B(5; 4; -1)$, sau đó bay tiếp đến vị trí $C$ thỏa mãn $\overrightarrow{BC} = 2\vec{u}$ với $\vec{u} = 2\vec{i} - 3\vec{j} + 4\vec{k}$.
a) Tìm tọa độ điểm $C$ và hình chiếu vuông góc $H$ của $C$ lên mặt phẳng $(Oxz)$.  
b) Tìm tọa độ điểm $C'$ đối xứng với $C$ qua trục $Oy$.

**Lời giải:**
- a) Ta có $\vec{u} = (2; -3; 4) \Rightarrow 2\vec{u} = (4; -6; 8)$.
  Gọi $C(x_C; y_C; z_C)$, suy ra $\overrightarrow{BC} = (x_C - 5; \; y_C - 4; \; z_C + 1)$.
  Vì $\overrightarrow{BC} = 2\vec{u}$ nên:
  $$\begin{cases} x_C - 5 = 4 \\ y_C - 4 = -6 \\ z_C + 1 = 8 \end{cases} \Leftrightarrow \begin{cases} x_C = 9 \\ y_C = -2 \\ z_C = 7 \end{cases} \Rightarrow C(9; -2; 7)$$
  Hình chiếu vuông góc $H$ của $C(9; -2; 7)$ lên $(Oxz)$ (giữ nguyên $x, z$; cho $y = 0$) là $H(9; 0; 7)$.
- b) Điểm $C'$ đối xứng với $C(9; -2; 7)$ qua trục $Oy$ (giữ nguyên $y$; đổi dấu $x, z$) là $C'(-9; -2; -7)$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo nhớ siêu tốc trong Oxyz:**
> - **Chiếu lên đâu, giữ nguyên tọa độ đó, phần thiếu bằng $0$:** Chiếu $M(x; y; z)$ lên $(Oxy) \to (x; y; 0)$, lên $Oz \to (0; 0; z)$.
> - **Đối xứng qua đâu, giữ nguyên tọa độ đó, phần thiếu đổi dấu:** Đối xứng qua $(Oxz) \to (x; -y; z)$, qua $Ox \to (x; -y; -z)$.
> - **Vectơ $\overrightarrow{AB}$:** Luôn lấy **Ngọn trừ Gốc** ($B - A$). Tuyệt đối tránh nhầm thứ tự thành $A - B$!
> - **Thứ tự chuẩn:** $(x; y; z)$ luôn tương ứng lần lượt với $(\vec{i}; \vec{j}; \vec{k})$, kể cả khi đề bài đảo thứ tự viết như $\vec{u} = 3\vec{k} - 2\vec{i} \Rightarrow \vec{u} = (-2; 0; 3)$.

---
[⬅ Quay lại danh mục chương](./README.md)
