# 📌 Chủ Đề: Phương Trình Đường Thẳng

> **Chương trình:** Toán Học 10 (GDPT 2018)  
> **Chương VII: Phương Pháp Toạ Độ Trong Mặt Phẳng (Oxy)**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Hiểu rõ khái niệm vectơ chỉ phương (VTCP), vectơ pháp tuyến (VTPT) của đường thẳng và mối liên hệ chuyển đổi giữa chúng.
- Lập được phương trình tham số, phương trình chính tắc (nếu có) và phương trình tổng quát của đường thẳng khi biết các yếu tố xác định.
- Biết chuyển đổi linh hoạt giữa các dạng phương trình đường thẳng và nhận biết các đường thẳng đặc biệt (song song trục toạ độ, đường thẳng đoạn chắn).
- Vận dụng viết phương trình các đường đặc biệt trong tam giác: cạnh, đường cao, đường trung tuyến, đường trung trực.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Vectơ chỉ phương (VTCP) và Vectơ pháp tuyến (VTPT)
- **Vectơ chỉ phương:** Vectơ $\vec{u} \neq \vec{0}$ gọi là VTCP của đường thẳng $\Delta$ nếu giá của $\vec{u}$ song song hoặc trùng với $\Delta$.
- **Vectơ pháp tuyến:** Vectơ $\vec{n} \neq \vec{0}$ gọi là VTPT của đường thẳng $\Delta$ nếu giá của $\vec{n}$ vuông góc với $\Delta$.
- **Nhận xét quan trọng:**
  - Một đường thẳng có **vô số** VTCP và vô số VTPT (chúng cùng phương với nhau: $k\vec{u}, k\vec{n}$ với $k \neq 0$).
  - VTCP và VTPT của cùng một đường thẳng luôn **vuông góc** với nhau ($\vec{u} \cdot \vec{n} = 0$).
  - Cách chuyển đổi nhanh: Nếu $\Delta$ có VTCP $\vec{u} = (u_1; u_2)$ thì một VTPT là $\vec{n} = (-u_2; u_1)$ (hoặc $(u_2; -u_1)$), và ngược lại.

### 2. Các dạng phương trình đường thẳng
- **Phương trình tham số:** Đường thẳng $\Delta$ đi qua $M_0(x_0; y_0)$ và nhận $\vec{u} = (u_1; u_2)$ làm VTCP có dạng:
  $$\begin{cases} x = x_0 + u_1 t \\ y = y_0 + u_2 t \end{cases} \quad (t \in \mathbb{R})$$
- **Phương trình tổng quát:** Đường thẳng $\Delta$ đi qua $M_0(x_0; y_0)$ và nhận $\vec{n} = (a; b)$ ($a^2 + b^2 > 0$) làm VTPT có dạng:
  $$a(x - x_0) + b(y - y_0) = 0 \Leftrightarrow ax + by + c = 0 \quad (\text{với } c = -ax_0 - by_0)$$

### 3. Các trường hợp đặc biệt của phương trình tổng quát $ax + by + c = 0$

| Điều kiện hệ số | Dạng rút gọn | Ý nghĩa hình học |
| :--- | :--- | :--- |
| $a = 0, b \neq 0$ | $y = -\frac{c}{b}$ | Đường thẳng song song hoặc trùng với trục $Ox$ |
| $b = 0, a \neq 0$ | $x = -\frac{c}{a}$ | Đường thẳng song song hoặc trùng với trục $Oy$ |
| $c = 0$ | $ax + by = 0$ | Đường thẳng đi qua gốc toạ độ $O(0;0)$ |
| Cắt $Ox$ tại $A(a_0;0)$, $Oy$ tại $B(0;b_0)$ ($a_0b_0 \neq 0$) | $\frac{x}{a_0} + \frac{y}{b_0} = 1$ | **Phương trình đường thẳng theo đoạn chắn** |

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

- **Đổi VTCP $\leftrightarrow$ VTPT:**
  $$\vec{u} = (u_1; u_2) \Longleftrightarrow \vec{n} = (-u_2; u_1) \text{ hoặc } \vec{n} = (u_2; -u_1)$$
- **Phương trình tham số (qua $M_0(x_0; y_0)$, VTCP $\vec{u} = (u_1; u_2)$):**
  $$\begin{cases} x = x_0 + u_1 t \\ y = y_0 + u_2 t \end{cases} \quad (t \in \mathbb{R})$$
- **Phương trình chính tắc (khi $u_1 \neq 0$ và $u_2 \neq 0$):**
  $$\frac{x - x_0}{u_1} = \frac{y - y_0}{u_2}$$
- **Phương trình tổng quát (qua $M_0(x_0; y_0)$, VTPT $\vec{n} = (a; b)$):**
  $$a(x - x_0) + b(y - y_0) = 0 \Longleftrightarrow ax + by + c = 0$$
- **Phương trình đường thẳng đi qua hai điểm $A(x_A; y_A)$ và $B(x_B; y_B)$:**
  Lấy VTCP $\vec{u} = \overrightarrow{AB} = (x_B - x_A; y_B - y_A)$, suy ra VTPT và viết phương trình qua điểm $A$ (hoặc $B$).

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart LR
    A["Xác định đường thẳng d"] --> B["Biết điểm M0(x0; y0)"]
    A --> C["Biết VTCP u = (u1; u2)"]
    A --> D["Biết VTPT n = (a; b)"]
    C -->|"Đổi chiều: (-u2; u1)"| D
    D -->|"Đổi chiều: (-b; a)"| C
    B --> E["Phương trình tham số"]
    C --> E
    B --> F["Phương trình tổng quát"]
    D --> F
    E <-->|"Khử tham số t"| F
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <defs>
    <marker id="arrGray" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#94a3b8"/>
    </marker>
    <marker id="arrGreen" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#22c55e"/>
    </marker>
    <marker id="arrOrange" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#f59e0b"/>
    </marker>
  </defs>
  <!-- Axes -->
  <line x1="60" y1="230" x2="490" y2="230" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#arrGray)"/>
  <line x1="100" y1="260" x2="100" y2="25" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#arrGray)"/>
  <text x="495" y="234" fill="#cbd5e1" font-size="13" font-family="sans-serif">x</text>
  <text x="106" y="30" fill="#cbd5e1" font-size="13" font-family="sans-serif">y</text>
  <text x="84" y="246" fill="#cbd5e1" font-size="13" font-family="sans-serif">O</text>
  <!-- Line Delta -->
  <line x1="120" y1="210" x2="450" y2="60" stroke="#38bdf8" stroke-width="2.5"/>
  <text x="454" y="60" fill="#38bdf8" font-size="14" font-weight="bold" font-family="sans-serif">Δ: ax + by + c = 0</text>
  <!-- Point M0 -->
  <circle cx="230" cy="160" r="5" fill="#ef4444"/>
  <text x="236" y="176" fill="#ef4444" font-size="13" font-weight="bold" font-family="sans-serif">M0(x0; y0)</text>
  <!-- Normal vector n perpendicular to Delta -->
  <line x1="230" y1="160" x2="195" y2="83" stroke="#f59e0b" stroke-width="2.5" marker-end="url(#arrOrange)"/>
  <text x="148" y="75" fill="#f59e0b" font-size="13" font-weight="bold" font-family="sans-serif">VTPT n(a; b)</text>
  <!-- Right angle symbol -->
  <polyline points="223,146 237,140 244,154" fill="none" stroke="#cbd5e1" stroke-width="1.3"/>
  <!-- Direction vector u parallel to Delta -->
  <line x1="300" y1="175" x2="410" y2="125" stroke="#22c55e" stroke-width="2.5" marker-end="url(#arrGreen)"/>
  <text x="342" y="176" fill="#22c55e" font-size="13" font-weight="bold" font-family="sans-serif">VTCP u(u1; u2)</text>
</svg>
<br><em>Hình 1: Mối quan hệ vuông góc giữa VTPT n và VTCP u của đường thẳng Δ</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Viết phương trình tham số và phương trình tổng quát cơ bản
- **Phương pháp:**
  1. Xác định một điểm $M_0(x_0; y_0)$ thuộc đường thẳng.
  2. Tìm VTCP $\vec{u}$ (nếu đường thẳng song song hoặc đi qua hai điểm) hoặc VTPT $\vec{n}$ (nếu đường thẳng vuông góc với một đường cho trước).
  3. Chuyển đổi sang dạng vectơ phù hợp rồi lắp vào công thức.

### Dạng 2: Viết phương trình các đường đặc biệt trong tam giác $ABC$
- **Phương pháp:**
  - **Đường cao $AH$:** Đi qua $A$ và nhận $\overrightarrow{BC}$ làm **VTPT**.
  - **Đường trung tuyến $AM$:** Tìm trung điểm $M$ của $BC$, đường thẳng đi qua $A$ và $M$ (nhận $\overrightarrow{AM}$ làm **VTCP**).
  - **Đường trung trực đoạn $BC$:** Đi qua trung điểm $M$ của $BC$ và nhận $\overrightarrow{BC}$ làm **VTPT**.

### Dạng 3: Tìm điểm trên đường thẳng $\Delta$ thoả mãn điều kiện cho trước
- **Phương pháp:**
  1. Đưa $\Delta$ về dạng tham số: mọi điểm $M \in \Delta$ có toạ độ $M(x_0 + u_1 t;\, y_0 + u_2 t)$ theo một ẩn $t$.
  2. Thay toạ độ $M$ vào điều kiện bài toán (khoảng cách, vuông góc, góc) để giải phương trình bậc nhất hoặc bậc hai ẩn $t$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Trong mặt phẳng $Oxy$, cho hai điểm $A(1; 3)$ và $B(5; -1)$. Viết phương trình tham số và phương trình tổng quát của đường thẳng $AB$.

**Lời giải:**
- Đường thẳng $AB$ đi qua $A(1; 3)$ và có một vectơ chỉ phương là $\overrightarrow{AB} = (5 - 1;\, -1 - 3) = (4; -4)$.
- Rút gọn, ta chọn VTCP là $\vec{u} = \frac{1}{4}\overrightarrow{AB} = (1; -1)$.
- **Phương trình tham số** của $AB$ là:
  $$\begin{cases} x = 1 + t \\ y = 3 - t \end{cases} \quad (t \in \mathbb{R})$$
- Từ VTCP $\vec{u} = (1; -1)$, suy ra một **vectơ pháp tuyến** của $AB$ là $\vec{n} = (1; 1)$.
- **Phương trình tổng quát** của $AB$ đi qua $A(1; 3)$ là:
  $$1(x - 1) + 1(y - 3) = 0 \Longleftrightarrow x + y - 4 = 0$$

### Ví dụ 2 (Vận dụng)
Trong mặt phẳng $Oxy$, cho tam giác $ABC$ có $A(2; -1)$, $B(4; 5)$ và $C(-3; 2)$. Viết phương trình tổng quát của đường cao $AH$ và đường trung tuyến $AM$ của tam giác $ABC$.

**Lời giải:**
1. **Phương trình đường cao $AH$:**
   - Đường cao $AH$ đi qua $A(2; -1)$ và vuông góc với $BC$ nên nhận $\overrightarrow{BC} = (-3 - 4;\, 2 - 5) = (-7; -3)$ làm VTPT.
   - Chọn VTPT $\vec{n}_{AH} = (7; 3)$, ta được phương trình $AH$:
     $$7(x - 2) + 3(y + 1) = 0 \Longleftrightarrow 7x + 3y - 11 = 0$$
2. **Phương trình đường trung tuyến $AM$:**
   - Trung điểm $M$ của cạnh $BC$ có toạ độ:
     $$M\left(\frac{4 + (-3)}{2};\, \frac{5 + 2}{2}\right) = \left(\frac{1}{2};\, \frac{7}{2}\right)$$
   - Vectơ $\overrightarrow{AM} = \left(\frac{1}{2} - 2;\, \frac{7}{2} - (-1)\right) = \left(-\frac{3}{2};\, \frac{9}{2}\right) = \frac{3}{2}(-1; 3)$.
   - Chọn VTCP của $AM$ là $\vec{u} = (-1; 3)$, suy ra VTPT là $\vec{n}_{AM} = (3; 1)$.
   - Phương trình đường trung tuyến $AM$ đi qua $A(2; -1)$ là:
     $$3(x - 2) + 1(y + 1) = 0 \Longleftrightarrow 3x + y - 5 = 0$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Đọc nhanh từ $ax + by + c = 0$:** VTPT là $\vec{n} = (a; b)$, VTCP là $\vec{u} = (-b; a)$.
> - **Đường thẳng song song $d: ax + by + c = 0$:** Có dạng $ax + by + c' = 0$ ($c' \neq c$).
> - **Đường thẳng vuông góc $d: ax + by + c = 0$:** Có dạng $bx - ay + c' = 0$.
> - **Lỗi thường gặp:** Nhầm lẫn hệ số $(a; b)$ trong phương trình tổng quát là VTCP (thực chất là **VTPT**), hoặc viết sai dấu khi đổi từ VTCP sang VTPT (phải đổi dấu **một** thành phần và hoán vị hai vị trí).

---
[⬅ Quay lại danh mục chương](./README.md)
