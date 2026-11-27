# 📌 Chủ Đề: Toạ Độ Của Vectơ Và Điểm Trong Mặt Phẳng Oxy

> **Chương trình:** Toán Học 10 (GDPT 2018)  
> **Chương VII: Phương Pháp Toạ Độ Trong Mặt Phẳng (Oxy)**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nắm vững khái niệm hệ trục toạ độ $Oxy$, vectơ đơn vị $\vec{i}, \vec{j}$, toạ độ của một điểm và toạ độ của một vectơ.
- Thành thạo biểu thức toạ độ của các phép toán vectơ: cộng, trừ, nhân vectơ với một số và tích vô hướng.
- Vận dụng được công thức toạ độ để tính độ dài vectơ, khoảng cách giữa hai điểm, góc giữa hai vectơ, toạ độ trung điểm và trọng tâm tam giác.
- Kiểm tra được hai vectơ cùng phương, vuông góc và ba điểm thẳng hàng bằng phương pháp toạ độ.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Hệ trục toạ độ và toạ độ của vectơ, điểm
- **Hệ trục toạ độ $Oxy$:** Gồm hai trục $Ox$ (trục hoành) và $Oy$ (trục tung) vuông góc với nhau tại gốc toạ độ $O(0;0)$, với hai vectơ đơn vị tương ứng là $\vec{i} = (1;0)$ và $\vec{j} = (0;1)$ thoả mãn $|\vec{i}| = |\vec{j}| = 1$ và $\vec{i} \perp \vec{j}$.
- **Toạ độ của vectơ:** Cặp số $(x; y)$ duy nhất sao cho $\vec{u} = x\vec{i} + y\vec{j}$ gọi là toạ độ của vectơ $\vec{u}$, kí hiệu $\vec{u} = (x; y)$.
- **Toạ độ của điểm:** Toạ độ của điểm $M$ là toạ độ của vectơ $\overrightarrow{OM}$. Ta viết $M(x; y) \Leftrightarrow \overrightarrow{OM} = x\vec{i} + y\vec{j}$.
- **Hai vectơ bằng nhau:** Cho $\vec{u} = (x_1; y_1)$ và $\vec{v} = (x_2; y_2)$. Khi đó $\vec{u} = \vec{v} \Leftrightarrow \begin{cases} x_1 = x_2 \\ y_1 = y_2 \end{cases}$.

### 2. Liên hệ giữa toạ độ điểm và toạ độ vectơ
- Cho hai điểm $A(x_A; y_A)$ và $B(x_B; y_B)$. Toạ độ vectơ $\overrightarrow{AB}$ được xác định bởi quy tắc **lấy toạ độ điểm ngọn trừ toạ độ điểm gốc**:
  $$\overrightarrow{AB} = (x_B - x_A;\, y_B - y_A)$$

### 3. Biểu thức toạ độ của các phép toán và tính chất hình học
Cho hai vectơ $\vec{u} = (x_1; y_1)$, $\vec{v} = (x_2; y_2)$ và số thực $k \in \mathbb{R}$:

| Khái niệm / Điều kiện | Biểu thức toạ độ | Ghi chú |
| :--- | :--- | :--- |
| Tổng / Hiệu hai vectơ | $\vec{u} \pm \vec{v} = (x_1 \pm x_2;\, y_1 \pm y_2)$ | Cộng/trừ từng thành phần |
| Tích của số $k$ với vectơ | $k\vec{u} = (kx_1;\, ky_1)$ | Nhân $k$ vào cả hoành và tung |
| Tích vô hướng | $\vec{u} \cdot \vec{v} = x_1 x_2 + y_1 y_2$ | Kết quả là một số thực |
| Điều kiện cùng phương | $x_1 y_2 - x_2 y_1 = 0$ | Hoặc $\vec{u} = k\vec{v}$ (khi $\vec{v} \neq \vec{0}$) |
| Điều kiện vuông góc | $\vec{u} \perp \vec{v} \Leftrightarrow x_1 x_2 + y_1 y_2 = 0$ | Tích vô hướng bằng $0$ |

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

- **Độ dài vectơ $\vec{u} = (x; y)$:**
  $$|\vec{u}| = \sqrt{x^2 + y^2}$$
- **Khoảng cách giữa hai điểm $A(x_A; y_A)$ và $B(x_B; y_B)$:**
  $$AB = |\overrightarrow{AB}| = \sqrt{(x_B - x_A)^2 + (y_B - y_A)^2}$$
- **Côsin góc giữa hai vectơ $\vec{u}, \vec{v}$ khác $\vec{0}$:**
  $$\cos(\vec{u}, \vec{v}) = \frac{\vec{u} \cdot \vec{v}}{|\vec{u}| \cdot |\vec{v}|} = \frac{x_1 x_2 + y_1 y_2}{\sqrt{x_1^2 + y_1^2} \cdot \sqrt{x_2^2 + y_2^2}}$$
- **Toạ độ trung điểm $I$ của đoạn thẳng $AB$:**
  $$I\left(\frac{x_A + x_B}{2};\, \frac{y_A + y_B}{2}\right)$$
- **Toạ độ trọng tâm $G$ của tam giác $ABC$:**
  $$G\left(\frac{x_A + x_B + x_C}{3};\, \frac{y_A + y_B + y_C}{3}\right)$$

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Toạ độ trong Oxy"] --> B["Toạ độ điểm M(x; y)"]
    A --> C["Toạ độ vectơ u = (x; y)"]
    B --> D["Vectơ AB = (xB - xA; yB - yA)"]
    B --> E["Trung điểm I, Trọng tâm G"]
    C --> F["Phép toán: Cộng, trừ, nhân số k"]
    C --> G["Tích vô hướng: x1.x2 + y1.y2"]
    G --> H["Vuông góc: u.v = 0"]
    G --> I["Độ dài và góc giữa 2 vectơ"]
    C --> J["Cùng phương: x1.y2 - x2.y1 = 0"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <defs>
    <marker id="arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#94a3b8"/>
    </marker>
    <marker id="arrowBlue" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#38bdf8"/>
    </marker>
    <marker id="arrowGreen" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#22c55e"/>
    </marker>
  </defs>
  <!-- Grid & Axes -->
  <line x1="70" y1="230" x2="490" y2="230" stroke="#94a3b8" stroke-width="1.8" marker-end="url(#arrow)"/>
  <line x1="110" y1="260" x2="110" y2="25" stroke="#94a3b8" stroke-width="1.8" marker-end="url(#arrow)"/>
  <text x="495" y="234" fill="#cbd5e1" font-size="14" font-family="sans-serif">x</text>
  <text x="116" y="30" fill="#cbd5e1" font-size="14" font-family="sans-serif">y</text>
  <text x="92" y="246" fill="#cbd5e1" font-size="13" font-family="sans-serif">O</text>
  <!-- Unit vectors i, j -->
  <line x1="110" y1="230" x2="170" y2="230" stroke="#f59e0b" stroke-width="3"/>
  <line x1="110" y1="230" x2="110" y2="170" stroke="#f59e0b" stroke-width="3"/>
  <text x="136" y="248" fill="#f59e0b" font-size="13" font-weight="bold" font-family="sans-serif">i (1;0)</text>
  <text x="64" y="202" fill="#f59e0b" font-size="13" font-weight="bold" font-family="sans-serif">j (0;1)</text>
  <!-- Point A(1;2) and B(4;3) -->
  <line x1="170" y1="230" x2="170" y2="140" stroke="#475569" stroke-dasharray="4 4"/>
  <line x1="110" y1="140" x2="170" y2="140" stroke="#475569" stroke-dasharray="4 4"/>
  <line x1="350" y1="230" x2="350" y2="80" stroke="#475569" stroke-dasharray="4 4"/>
  <line x1="110" y1="80" x2="350" y2="80" stroke="#475569" stroke-dasharray="4 4"/>
  <!-- Vectors OA, OB, AB -->
  <line x1="110" y1="230" x2="170" y2="140" stroke="#38bdf8" stroke-width="2" marker-end="url(#arrowBlue)"/>
  <line x1="170" y1="140" x2="350" y2="80" stroke="#22c55e" stroke-width="2.5" marker-end="url(#arrowGreen)"/>
  <circle cx="170" cy="140" r="4.5" fill="#38bdf8"/>
  <circle cx="350" cy="80" r="4.5" fill="#ef4444"/>
  <text x="176" y="156" fill="#38bdf8" font-size="13" font-weight="bold" font-family="sans-serif">A(xA; yA)</text>
  <text x="358" y="78" fill="#ef4444" font-size="13" font-weight="bold" font-family="sans-serif">B(xB; yB)</text>
  <text x="235" y="100" fill="#22c55e" font-size="13" font-weight="bold" font-family="sans-serif">AB = (xB - xA; yB - yA)</text>
  <text x="166" y="248" fill="#94a3b8" font-size="12" font-family="sans-serif">xA</text>
  <text x="344" y="248" fill="#94a3b8" font-size="12" font-family="sans-serif">xB</text>
  <text x="86" y="144" fill="#94a3b8" font-size="12" font-family="sans-serif">yA</text>
  <text x="86" y="84" fill="#94a3b8" font-size="12" font-family="sans-serif">yB</text>
</svg>
<br><em>Hình 1: Biểu diễn hệ trục toạ độ Oxy, các vectơ đơn vị và vectơ AB</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tìm toạ độ điểm thoả mãn đẳng thức vectơ hoặc tính chất hình học
- **Phương pháp:**
  1. Gọi toạ độ điểm cần tìm là $M(x; y)$.
  2. Biểu diễn các vectơ trong giả thiết theo $x, y$.
  3. Dùng điều kiện hai vectơ bằng nhau (cho hoành độ bằng hoành độ, tung độ bằng tung độ) để giải ra $x, y$.

### Dạng 2: Tính độ dài, góc và chứng minh tính chất tam giác, tứ giác
- **Phương pháp:**
  1. Tính toạ độ các vectơ cạnh của đa giác ($\overrightarrow{AB}, \overrightarrow{AC}, \dots$).
  2. Dùng tích vô hướng để kiểm tra vuông góc ($\overrightarrow{AB} \cdot \overrightarrow{AC} = 0$) hoặc tính $\cos A$.
  3. Dùng công thức khoảng cách để so sánh độ dài các cạnh và nhận dạng tam giác cân, vuông, đều hoặc hình bình hành ($\overrightarrow{AB} = \overrightarrow{DC}$).

### Dạng 3: Tìm điểm thuộc trục toạ độ hoặc thoả mãn điều kiện về góc, độ dài
- **Phương pháp:**
  1. Nếu $M \in Ox \Rightarrow M(m; 0)$; nếu $M \in Oy \Rightarrow M(0; m)$.
  2. Thiết lập phương trình đại số theo ẩn $m$ từ điều kiện $\overrightarrow{MA}\cdot\overrightarrow{MB} = 0$ hoặc $MA = MB$.
  3. Giải phương trình tìm $m$ và kết luận toạ độ điểm $M$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Trong mặt phẳng toạ độ $Oxy$, cho ba điểm $A(1; 2)$, $B(4; -2)$ và $C(5; 5)$.
a) Tính toạ độ $\overrightarrow{AB}, \overrightarrow{AC}$ và chứng minh tam giác $ABC$ vuông cân tại $A$.  
b) Tìm toạ độ điểm $D$ sao cho tứ giác $ABDC$ là hình vuông.

**Lời giải:**
a) Ta có:
- $\overrightarrow{AB} = (4 - 1;\, -2 - 2) = (3; -4) \Rightarrow AB = \sqrt{3^2 + (-4)^2} = 5$.
- $\overrightarrow{AC} = (5 - 1;\, 5 - 2) = (4; 3) \Rightarrow AC = \sqrt{4^2 + 3^2} = 5$.
- Xét tích vô hướng: $\overrightarrow{AB} \cdot \overrightarrow{AC} = 3 \cdot 4 + (-4) \cdot 3 = 12 - 12 = 0 \Rightarrow AB \perp AC$.
Vì $AB = AC = 5$ và $AB \perp AC$ nên tam giác $ABC$ vuông cân tại $A$.

b) Vì tam giác $ABC$ vuông cân tại $A$, tứ giác $ABDC$ là hình vuông khi và chỉ khi $\overrightarrow{AB} = \overrightarrow{CD}$.
Gọi $D(x_D; y_D)$, ta có $\overrightarrow{CD} = (x_D - 5;\, y_D - 5)$.
Do đó:
$$\begin{cases} x_D - 5 = 3 \\ y_D - 5 = -4 \end{cases} \Leftrightarrow \begin{cases} x_D = 8 \\ y_D = 1 \end{cases}$$
Vậy $D(8; 1)$.

### Ví dụ 2 (Vận dụng)
Trong mặt phẳng $Oxy$, cho hai điểm $A(1; 2)$ và $B(4; -2)$. Tìm toạ độ điểm $M$ thuộc trục hoành $Ox$ sao cho tam giác $MAB$ vuông tại $M$.

**Lời giải:**
Vì $M \in Ox$ nên toạ độ điểm $M$ có dạng $M(m; 0)$ với $m \in \mathbb{R}$.
Khi đó:
- $\overrightarrow{MA} = (1 - m;\, 2)$
- $\overrightarrow{MB} = (4 - m;\, -2)$
(Lưu ý rằng tung độ của $A$ và $B$ đều khác $0$ nên $M$ luôn khác $A$ và $B$).
Tam giác $MAB$ vuông tại $M$ khi và chỉ khi $\overrightarrow{MA} \perp \overrightarrow{MB}$, tức là:
$$\overrightarrow{MA} \cdot \overrightarrow{MB} = 0 \Leftrightarrow (1 - m)(4 - m) + 2 \cdot (-2) = 0$$
$$\Leftrightarrow m^2 - 5m + 4 - 4 = 0 \Leftrightarrow m^2 - 5m = 0 \Leftrightarrow \left[\begin{array}{l} m = 0 \\ m = 5 \end{array}\right.$$
Vậy có hai điểm thoả mãn yêu cầu bài toán là $M_1(0; 0)$ và $M_2(5; 0)$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Vectơ $\overrightarrow{AB}$:** Lấy **sau trừ trước** $\Rightarrow (x_B - x_A;\, y_B - y_A)$.
> - **Cùng phương:** Nhân chéo trừ nhau bằng $0$: $x_1y_2 - x_2y_1 = 0$.
> - **Vuông góc:** Nhân thẳng cộng lại bằng $0$: $x_1x_2 + y_1y_2 = 0$.
> - **Điểm đặc biệt:** $M \in Ox \Rightarrow y_M = 0$; $M \in Oy \Rightarrow x_M = 0$.
> - **Lỗi thường gặp:** Nhầm thứ tự đỉnh của hình bình hành $ABCD$ ($\overrightarrow{AB} = \overrightarrow{DC}$, **không phải** $\overrightarrow{AB} = \overrightarrow{CD}$) và quên chia $2$ (trung điểm) hoặc chia $3$ (trọng tâm).

---
[⬅ Quay lại danh mục chương](./README.md)
