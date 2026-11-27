# 📌 Chủ Đề: Tích Vô Hướng Và Ứng Dụng Trong Không Gian Oxyz

> **Chương trình:** Toán Học 12 (GDPT 2018)  
> **Chương II: Toạ Độ Vectơ Trong Không Gian (Oxyz)**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Tính được tích vô hướng của hai vectơ khi biết tọa độ của chúng trong hệ trục $Oxyz$.
- Tính được độ dài (mô-đun) của một vectơ và khoảng cách giữa hai điểm trong không gian.
- Xác định được góc giữa hai vectơ và kiểm tra điều kiện hai vectơ vuông góc.
- Vận dụng tích vô hướng để giải quyết bài toán hình học không gian (tam giác vuông, tìm điểm thuộc trục/mặt phẳng, bài toán tối ưu khoảng cách).

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Biểu thức tọa độ của tích vô hướng
Trong không gian $Oxyz$, cho hai vectơ $\vec{u} = (x_1; y_1; z_1)$ và $\vec{v} = (x_2; y_2; z_2)$. Vì các vectơ đơn vị thỏa mãn $\vec{i}^2 = \vec{j}^2 = \vec{k}^2 = 1$ và $\vec{i}\cdot\vec{j} = \vec{j}\cdot\vec{k} = \vec{k}\cdot\vec{i} = 0$, nên khi khai triển $\vec{u}\cdot\vec{v} = (x_1\vec{i} + y_1\vec{j} + z_1\vec{k})(x_2\vec{i} + y_2\vec{j} + z_2\vec{k})$, các tích chéo đều triệt tiêu, để lại tổng tích các tọa độ tương ứng.
- **Lưu ý:** Tích vô hướng của hai vectơ là **một số thực**, không phải vectơ.

### 2. Độ dài vectơ và khoảng cách giữa hai điểm
- Bình phương vô hướng $\vec{u}^2 = |\vec{u}|^2 = x_1^2 + y_1^2 + z_1^2$, từ đó suy ra công thức độ dài vectơ $|\vec{u}|$.
- Khoảng cách $AB$ giữa hai điểm $A$ và $B$ chính là độ dài vectơ $\overrightarrow{AB}$.

### 3. Góc giữa hai vectơ và điều kiện vuông góc
- Với hai vectơ khác vectơ không ($\vec{u} \ne \vec{0}, \vec{v} \ne \vec{0}$), góc $(\vec{u}, \vec{v}) \in [0^\circ; 180^\circ]$ được xác định duy nhất qua giá trị $\cos(\vec{u}, \vec{v}) = \dfrac{\vec{u}\cdot\vec{v}}{|\vec{u}|\cdot|\vec{v}|}$.
- Nếu $\vec{u}\cdot\vec{v} > 0$: góc giữa hai vectơ là góc nhọn (hoặc $0^\circ$).
- Nếu $\vec{u}\cdot\vec{v} < 0$: góc giữa hai vectơ là góc tù (hoặc $180^\circ$).
- Nếu $\vec{u}\cdot\vec{v} = 0$: hai vectơ vuông góc với nhau ($\vec{u} \perp \vec{v}$).

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

Cho $\vec{u} = (x_1; y_1; z_1)$, $\vec{v} = (x_2; y_2; z_2)$ và hai điểm $A(x_A; y_A; z_A)$, $B(x_B; y_B; z_B)$:

1. **Tích vô hướng của hai vectơ:**
   $$\vec{u} \cdot \vec{v} = x_1 x_2 + y_1 y_2 + z_1 z_2$$

2. **Độ dài của một vectơ:**
   $$|\vec{u}| = \sqrt{x_1^2 + y_1^2 + z_1^2}$$

3. **Khoảng cách giữa hai điểm $A$ và $B$:**
   $$AB = |\overrightarrow{AB}| = \sqrt{(x_B - x_A)^2 + (y_B - y_A)^2 + (z_B - z_A)^2}$$

4. **Điều kiện hai vectơ vuông góc:**
   $$\vec{u} \perp \vec{v} \Leftrightarrow \vec{u} \cdot \vec{v} = 0 \Leftrightarrow x_1 x_2 + y_1 y_2 + z_1 z_2 = 0$$

5. **Côsin góc giữa hai vectơ ($\vec{u} \ne \vec{0}, \vec{v} \ne \vec{0}$):**
   $$\cos(\vec{u}, \vec{v}) = \frac{\vec{u} \cdot \vec{v}}{|\vec{u}| \cdot |\vec{v}|} = \frac{x_1 x_2 + y_1 y_2 + z_1 z_2}{\sqrt{x_1^2 + y_1^2 + z_1^2} \cdot \sqrt{x_2^2 + y_2^2 + z_2^2}}$$

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Tích vô hướng u.v = x1x2 + y1y2 + z1z2"] --> B["Độ dài vectơ: |u| = sqrt(x1^2 + y1^2 + z1^2)"]
    B --> C["Khoảng cách AB = |AB|"]
    A --> D["Vuông góc: u . v = 0"]
    A --> E["Góc giữa hai vectơ: cos(u, v) = (u . v) / (|u|.|v|)"]
    E --> F["cos &gt; 0: Góc nhọn | cos &lt; 0: Góc tù"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="2" y="2" width="536" height="276" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <defs>
    <marker id="arrV1" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto">
      <path d="M0,0 L0,6 L7,3 z" fill="#38bdf8"/>
    </marker>
    <marker id="arrV2" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto">
      <path d="M0,0 L0,6 L7,3 z" fill="#22c55e"/>
    </marker>
    <marker id="arrV3" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto">
      <path d="M0,0 L0,6 L7,3 z" fill="#f59e0b"/>
    </marker>
  </defs>
  <!-- Left: Angle between u and v -->
  <path d="M 122 195 A 55 55 0 0 0 112 158" fill="none" stroke="#f59e0b" stroke-width="2"/>
  <line x1="70" y1="195" x2="235" y2="195" stroke="#38bdf8" stroke-width="3" marker-end="url(#arrV1)"/>
  <line x1="70" y1="195" x2="185" y2="90" stroke="#22c55e" stroke-width="3" marker-end="url(#arrV2)"/>
  <!-- Projection dashed -->
  <line x1="185" y1="90" x2="185" y2="195" stroke="#94a3b8" stroke-width="1.5" stroke-dasharray="4,4"/>
  <polyline points="175,195 175,185 185,185" fill="none" stroke="#94a3b8" stroke-width="1.5"/>
  <circle cx="70" cy="195" r="4" fill="#e2e8f0"/>
  <text x="155" y="216" fill="#38bdf8" font-size="13" font-family="sans-serif" font-weight="bold">v = (x2; y2; z2)</text>
  <text x="108" y="112" fill="#22c55e" font-size="13" font-family="sans-serif" font-weight="bold">u = (x1; y1; z1)</text>
  <text x="128" y="175" fill="#f59e0b" font-size="14" font-family="sans-serif" font-weight="bold">phi</text>
  <text x="45" y="248" fill="#cbd5e1" font-size="12" font-family="sans-serif">cos(phi) = (u . v) / (|u| . |v|)</text>

  <!-- Divider -->
  <line x1="275" y1="25" x2="275" y2="255" stroke="#334155" stroke-width="1.5"/>

  <!-- Right: Orthogonality & Distance -->
  <line x1="320" y1="185" x2="475" y2="185" stroke="#38bdf8" stroke-width="2.5" marker-end="url(#arrV1)"/>
  <line x1="320" y1="185" x2="320" y2="65" stroke="#ef4444" stroke-width="2.5" marker-end="url(#arrV3)"/>
  <line x1="320" y1="65" x2="475" y2="185" stroke="#22c55e" stroke-width="2" stroke-dasharray="5,4"/>
  <polyline points="320,170 335,170 335,185" fill="none" stroke="#f59e0b" stroke-width="2"/>
  <circle cx="320" cy="185" r="4" fill="#e2e8f0"/>
  <circle cx="320" cy="65" r="4" fill="#ef4444"/>
  <circle cx="475" cy="185" r="4" fill="#38bdf8"/>
  <text x="304" y="198" fill="#e2e8f0" font-size="13" font-family="sans-serif">M</text>
  <text x="304" y="60" fill="#ef4444" font-size="13" font-family="sans-serif">A</text>
  <text x="482" y="190" fill="#38bdf8" font-size="13" font-family="sans-serif">B</text>
  <text x="395" y="116" fill="#22c55e" font-size="12" font-family="sans-serif">AB = |AB|</text>
  <text x="342" y="165" fill="#f59e0b" font-size="12" font-family="sans-serif">MA . MB = 0</text>
  <text x="305" y="232" fill="#cbd5e1" font-size="12" font-family="sans-serif">Tam giac MAB vuong tai M</text>
  <text x="305" y="250" fill="#94a3b8" font-size="11" font-family="sans-serif">Khi va chi khi MA . MB = 0</text>
</svg>
<br><em>Hình 3: Góc giữa hai vectơ và ứng dụng tích vô hướng nhận biết tam giác vuông</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính tích vô hướng, độ dài vectơ, khoảng cách và góc trong tam giác
- **Phương pháp:**
  1. Xác định tọa độ hai vectơ xuất phát từ cùng một đỉnh (ví dụ tính góc $\widehat{BAC}$ thì dùng cặp vectơ $\overrightarrow{AB}$ và $\overrightarrow{AC}$).
  2. Tính tích vô hướng $\overrightarrow{AB}\cdot\overrightarrow{AC}$ và hai độ dài $AB, AC$.
  3. Thay vào công thức $\cos\widehat{BAC} = \dfrac{\overrightarrow{AB}\cdot\overrightarrow{AC}}{AB \cdot AC}$ rồi bấm máy tính suy ra góc.

### Dạng 2: Tìm điểm thỏa mãn điều kiện vuông góc hoặc khoảng cách
- **Phương pháp:**
  1. Tham số hóa tọa độ điểm cần tìm dựa vào vị trí: thuộc $Ox \Rightarrow M(m; 0; 0)$, thuộc $Oy \Rightarrow M(0; m; 0)$, thuộc $Oz \Rightarrow M(0; 0; m)$, thuộc $(Oxy) \Rightarrow M(a; b; 0)$...
  2. Thiết lập phương trình từ điều kiện hình học:
     - $MA \perp MB \Leftrightarrow \overrightarrow{MA} \cdot \overrightarrow{MB} = 0$.
     - $MA = MB \Leftrightarrow MA^2 = MB^2$.
  3. Giải phương trình tìm tham số và kết luận tọa độ điểm (kiểm tra lại điều kiện không trùng điểm nếu có).

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Trong không gian $Oxyz$, cho tam giác $ABC$ có $A(1; 2; -1)$, $B(2; 3; -1)$ và $C(2; 2; 0)$.
a) Tính độ dài các cạnh $AB, AC$ và tích vô hướng $\overrightarrow{AB} \cdot \overrightarrow{AC}$.  
b) Tính số đo góc $\widehat{BAC}$.

**Lời giải:**
- a) Ta có:
  $$\overrightarrow{AB} = (2 - 1; \; 3 - 2; \; -1 - (-1)) = (1; 1; 0)$$
  $$\overrightarrow{AC} = (2 - 1; \; 2 - 2; \; 0 - (-1)) = (1; 0; 1)$$
  Độ dài các cạnh:
  $$AB = |\overrightarrow{AB}| = \sqrt{1^2 + 1^2 + 0^2} = \sqrt{2}, \quad AC = |\overrightarrow{AC}| = \sqrt{1^2 + 0^2 + 1^2} = \sqrt{2}$$
  Tích vô hướng:
  $$\overrightarrow{AB} \cdot \overrightarrow{AC} = 1\cdot 1 + 1\cdot 0 + 0\cdot 1 = 1$$
- b) Ta có:
  $$\cos \widehat{BAC} = \cos(\overrightarrow{AB}, \overrightarrow{AC}) = \frac{\overrightarrow{AB} \cdot \overrightarrow{AC}}{AB \cdot AC} = \frac{1}{\sqrt{2} \cdot \sqrt{2}} = \frac{1}{2}$$
  Vì $0^\circ < \widehat{BAC} < 180^\circ$ nên suy ra $\widehat{BAC} = 60^\circ$.

### Ví dụ 2 (Vận dụng)
Trong không gian $Oxyz$, cho hai điểm $A(1; 2; 1)$ và $B(2; -2; 2)$. Tìm tọa độ điểm $M$ thuộc trục $Oz$ sao cho tam giác $MAB$ vuông tại $M$.

**Lời giải:**
- Vì $M \in Oz$ nên $M$ có dạng $M(0; 0; m)$ ($m \in \mathbb{R}$).
- Ta có:
  $$\overrightarrow{MA} = (1 - 0; \; 2 - 0; \; 1 - m) = (1; 2; 1 - m)$$
  $$\overrightarrow{MB} = (2 - 0; \; -2 - 0; \; 2 - m) = (2; -2; 2 - m)$$
- Tam giác $MAB$ vuông tại $M$ khi và chỉ khi $\overrightarrow{MA} \perp \overrightarrow{MB}$ (và $\overrightarrow{MA}, \overrightarrow{MB} \ne \vec{0}$, điều này luôn đúng vì hoành độ khác $0$):
  $$\overrightarrow{MA} \cdot \overrightarrow{MB} = 0 \Leftrightarrow 1\cdot 2 + 2\cdot (-2) + (1 - m)(2 - m) = 0$$
  $$\Leftrightarrow 2 - 4 + (2 - 3m + m^2) = 0 \Leftrightarrow m^2 - 3m = 0 \Leftrightarrow \left[\begin{array}{l} m = 0 \\ m = 3 \end{array}\right.$$
- Vậy có hai điểm thỏa mãn yêu cầu bài toán là $M(0; 0; 0)$ và $M(0; 0; 3)$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Ghi nhớ vàng khi tính góc và vuông góc:**
> - **Góc tại đỉnh $A$ của $\triangle ABC$:** Luôn tính theo cặp vectơ chung gốc $\overrightarrow{AB}$ và $\overrightarrow{AC}$ (nếu lấy $\overrightarrow{BA}\cdot\overrightarrow{AC}$ sẽ ra góc ngoài bù với $\widehat{BAC}$!).
> - **Nhận diện nhanh dấu của tích vô hướng:** $\vec{u}\cdot\vec{v} = 0 \Rightarrow$ vuông $90^\circ$; $> 0 \Rightarrow$ nhọn; $< 0 \Rightarrow$ tù.
> - **Bình phương độ dài để khử căn:** Khi giải phương trình $MA = MB$ hoặc $MA = R$, hãy luôn bình phương hai vế $MA^2 = MB^2$ để tránh dấu căn cồng kềnh.

---
[⬅ Quay lại danh mục chương](./README.md)
