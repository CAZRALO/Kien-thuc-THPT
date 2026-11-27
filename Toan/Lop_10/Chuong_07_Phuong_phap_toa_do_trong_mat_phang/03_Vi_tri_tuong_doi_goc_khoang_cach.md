# 📌 Chủ Đề: Vị Trí Tương Đối, Góc Và Khoảng Cách

> **Chương trình:** Toán Học 10 (GDPT 2018)  
> **Chương VII: Phương Pháp Toạ Độ Trong Mặt Phẳng (Oxy)**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Xác định được vị trí tương đối giữa hai đường thẳng dựa vào hệ phương trình hoặc tỉ số các hệ số của vectơ pháp tuyến.
- Tính được góc giữa hai đường thẳng trong mặt phẳng $Oxy$ và nhận biết điều kiện vuông góc.
- Áp dụng thành thạo công thức tính khoảng cách từ một điểm đến một đường thẳng và khoảng cách giữa hai đường thẳng song song.
- Vận dụng kiến thức về khoảng cách, góc để lập phương trình đường thẳng thoả mãn điều kiện hình học.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Vị trí tương đối của hai đường thẳng
Cho hai đường thẳng $\Delta_1: a_1x + b_1y + c_1 = 0$ (VTPT $\vec{n}_1 = (a_1; b_1)$) và $\Delta_2: a_2x + b_2y + c_2 = 0$ (VTPT $\vec{n}_2 = (a_2; b_2)$).
Số giao điểm của $\Delta_1$ và $\Delta_2$ chính là số nghiệm của hệ phương trình:
$$\begin{cases} a_1x + b_1y + c_1 = 0 \\ a_2x + b_2y + c_2 = 0 \end{cases} \quad (*)$$

| Vị trí tương đối | Nghiệm của hệ $(*)$ | Điều kiện vectơ / đại số | Điều kiện tỉ số ($a_2, b_2, c_2 \neq 0$) |
| :--- | :--- | :--- | :--- |
| **Cắt nhau** ($\Delta_1 \cap \Delta_2 = \{M\}$) | Có nghiệm duy nhất | $a_1 b_2 - a_2 b_1 \neq 0$ | $\frac{a_1}{a_2} \neq \frac{b_1}{b_2}$ |
| **Song song** ($\Delta_1 \parallel \Delta_2$) | Vô nghiệm | $\vec{n}_1, \vec{n}_2$ cùng phương, không có điểm chung | $\frac{a_1}{a_2} = \frac{b_1}{b_2} \neq \frac{c_1}{c_2}$ |
| **Trùng nhau** ($\Delta_1 \equiv \Delta_2$) | Vô số nghiệm | Ba hệ số tỉ lệ với nhau | $\frac{a_1}{a_2} = \frac{b_1}{b_2} = \frac{c_1}{c_2}$ |

- **Đặc biệt:** $\Delta_1 \perp \Delta_2 \Longleftrightarrow \vec{n}_1 \cdot \vec{n}_2 = 0 \Longleftrightarrow a_1 a_2 + b_1 b_2 = 0$.

### 2. Góc giữa hai đường thẳng
- Hai đường thẳng cắt nhau tạo thành bốn góc; số đo góc nhỏ nhất (không tù) trong bốn góc đó được gọi là góc giữa hai đường thẳng, kí hiệu $(\Delta_1, \Delta_2)$ với $0^\circ \le (\Delta_1, \Delta_2) \le 90^\circ$.
- Nếu $\Delta_1 \parallel \Delta_2$ hoặc $\Delta_1 \equiv \Delta_2$ thì quy ước $(\Delta_1, \Delta_2) = 0^\circ$.
- Vì góc giữa hai đường thẳng luôn nhọn hoặc vuông ($\cos \varphi \ge 0$), ta lấy **giá trị tuyệt đối** của tích vô hướng hai VTPT (hoặc hai VTCP).

### 3. Khoảng cách từ một điểm đến một đường thẳng
- Khoảng cách từ điểm $M_0(x_0; y_0)$ đến đường thẳng $\Delta: ax + by + c = 0$ chính là độ dài đoạn vuông góc $M_0H$ hạ từ $M_0$ xuống $\Delta$.
- Trường hợp $M_0 \in \Delta$ thì $d(M_0, \Delta) = 0$.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

- **Góc giữa hai đường thẳng $\Delta_1, \Delta_2$ (VTPT $\vec{n}_1 = (a_1; b_1)$, $\vec{n}_2 = (a_2; b_2)$):**
  $$\cos(\Delta_1, \Delta_2) = |\cos(\vec{n}_1, \vec{n}_2)| = \frac{|\vec{n}_1 \cdot \vec{n}_2|}{|\vec{n}_1| \cdot |\vec{n}_2|} = \frac{|a_1 a_2 + b_1 b_2|}{\sqrt{a_1^2 + b_1^2} \cdot \sqrt{a_2^2 + b_2^2}}$$
  *(Tương tự nếu thay bởi hai VTCP $\vec{u}_1, \vec{u}_2$)*.
- **Khoảng cách từ điểm $M_0(x_0; y_0)$ đến đường thẳng $\Delta: ax + by + c = 0$:**
  $$d(M_0, \Delta) = \frac{|a x_0 + b y_0 + c|}{\sqrt{a^2 + b^2}}$$
- **Khoảng cách giữa hai đường thẳng song song $\Delta_1: ax + by + c_1 = 0$ và $\Delta_2: ax + by + c_2 = 0$:**
  $$d(\Delta_1, \Delta_2) = \frac{|c_1 - c_2|}{\sqrt{a^2 + b^2}}$$
- **Vị trí hai điểm $A, B$ đối với đường thẳng $\Delta: ax + by + c = 0$** (với $f(x,y) = ax + by + c$):
  - $A, B$ nằm **cùng phía** đối với $\Delta \Longleftrightarrow f(x_A, y_A) \cdot f(x_B, y_B) > 0$.
  - $A, B$ nằm **khác phía** đối với $\Delta \Longleftrightarrow f(x_A, y_A) \cdot f(x_B, y_B) < 0$.

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Hai đường thẳng d1, d2"] --> B["Tính D = a1.b2 - a2.b1"]
    B -->|"D khác 0"| C["Cắt nhau"]
    C --> D["Nếu a1.a2 + b1.b2 = 0 thì Vuông góc"]
    C --> E["Tính góc bằng công thức cos"]
    B -->|"D = 0"| F["Song song hoặc Trùng nhau"]
    F --> G["Kiểm tra tỉ lệ hệ số tự do c1, c2"]
    G --> H["Song song: tính khoảng cách d(d1, d2)"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <defs>
    <marker id="arrW" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#f59e0b"/>
    </marker>
  </defs>
  <!-- Left panel: Angle between 2 lines -->
  <line x1="40" y1="220" x2="240" y2="80" stroke="#38bdf8" stroke-width="2.5"/>
  <line x1="40" y1="150" x2="250" y2="150" stroke="#22c55e" stroke-width="2.5"/>
  <path d="M 185 150 A 45 45 0 0 0 177 124" fill="none" stroke="#f59e0b" stroke-width="2"/>
  <circle cx="140" cy="150" r="4" fill="#ef4444"/>
  <text x="190" y="138" fill="#f59e0b" font-size="14" font-weight="bold" font-family="sans-serif">φ</text>
  <text x="45" y="70" fill="#38bdf8" font-size="13" font-weight="bold" font-family="sans-serif">Δ1</text>
  <text x="230" y="168" fill="#22c55e" font-size="13" font-weight="bold" font-family="sans-serif">Δ2</text>
  <text x="65" y="255" fill="#cbd5e1" font-size="12" font-family="sans-serif">0° &lt;= φ &lt;= 90° (cos φ &gt;= 0)</text>
  <!-- Divider -->
  <line x1="275" y1="25" x2="275" y2="255" stroke="#334155" stroke-width="1.5" stroke-dasharray="5 5"/>
  <!-- Right panel: Distance M0 to Delta -->
  <line x1="305" y1="220" x2="505" y2="120" stroke="#38bdf8" stroke-width="2.5"/>
  <text x="475" y="114" fill="#38bdf8" font-size="13" font-weight="bold" font-family="sans-serif">Δ</text>
  <circle cx="365" cy="70" r="5" fill="#ef4444"/>
  <text x="374" y="68" fill="#ef4444" font-size="13" font-weight="bold" font-family="sans-serif">M0(x0; y0)</text>
  <!-- Perpendicular segment M0H -->
  <line x1="365" y1="70" x2="417" y2="164" stroke="#f59e0b" stroke-width="2.2" stroke-dasharray="5 3"/>
  <circle cx="417" cy="164" r="4" fill="#22c55e"/>
  <text x="425" y="180" fill="#22c55e" font-size="13" font-weight="bold" font-family="sans-serif">H</text>
  <polyline points="410,152 422,146 428,158" fill="none" stroke="#cbd5e1" stroke-width="1.4"/>
  <text x="398" y="116" fill="#f59e0b" font-size="13" font-weight="bold" font-family="sans-serif">d(M0, Δ)</text>
  <text x="315" y="255" fill="#cbd5e1" font-size="12" font-family="sans-serif">d = |ax0 + by0 + c| / √(a² + b²)</text>
</svg>
<br><em>Hình 1: Góc giữa hai đường thẳng và khoảng cách từ điểm M0 đến đường thẳng Δ</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Xét vị trí tương đối và tính góc giữa hai đường thẳng
- **Phương pháp:**
  1. Đưa cả hai đường thẳng về dạng tổng quát để đọc rõ hai VTPT $\vec{n}_1 = (a_1; b_1)$ và $\vec{n}_2 = (a_2; b_2)$.
  2. Tính $D = a_1 b_2 - a_2 b_1$. Nếu $D \neq 0$ thì hai đường thẳng cắt nhau; nếu $D = 0$ thì kiểm tra tỉ lệ với $c_1, c_2$ để phân biệt song song hay trùng nhau.
  3. Áp dụng công thức $\cos(\Delta_1, \Delta_2)$ để suy ra góc $\varphi$.

### Dạng 2: Lập phương trình đường thẳng liên quan đến khoảng cách
- **Phương pháp:**
  1. Nếu đường thẳng cần tìm song song với $ax + by + c = 0$, đặt dạng $ax + by + m = 0$ ($m \neq c$) rồi dùng điều kiện $d(M, \Delta) = R$ tìm $m$.
  2. Nếu đường thẳng đi qua điểm $A(x_A; y_A)$, gọi VTPT là $\vec{n} = (a; b)$ ($a^2 + b^2 > 0$), viết $a(x - x_A) + b(y - y_A) = 0$.
  3. Giải phương trình đẳng cấp bậc hai theo $a, b$ từ giả thiết khoảng cách $d(B, \Delta) = k$. **Lưu ý:** Không chia hai vế cho $b$ trước khi xét $b = 0$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Trong mặt phẳng $Oxy$, cho hai đường thẳng $\Delta_1: 3x - 4y + 5 = 0$, $\Delta_2: x + 7y - 3 = 0$ và điểm $M(2; -1)$.
a) Xét vị trí tương đối và tính góc giữa $\Delta_1$ và $\Delta_2$.  
b) Tính khoảng cách từ điểm $M$ đến đường thẳng $\Delta_1$.

**Lời giải:**
a) Đường thẳng $\Delta_1$ có VTPT $\vec{n}_1 = (3; -4)$, đường thẳng $\Delta_2$ có VTPT $\vec{n}_2 = (1; 7)$.
- Ta có $a_1 b_2 - a_2 b_1 = 3 \cdot 7 - (-4) \cdot 1 = 25 \neq 0$, nên $\Delta_1$ và $\Delta_2$ cắt nhau.
- Góc giữa $\Delta_1$ và $\Delta_2$ thoả mãn:
  $$\cos(\Delta_1, \Delta_2) = \frac{|3 \cdot 1 + (-4) \cdot 7|}{\sqrt{3^2 + (-4)^2} \cdot \sqrt{1^2 + 7^2}} = \frac{|3 - 28|}{5 \cdot \sqrt{50}} = \frac{25}{25\sqrt{2}} = \frac{1}{\sqrt{2}}$$
  Vậy $(\Delta_1, \Delta_2) = 45^\circ$.

b) Khoảng cách từ điểm $M(2; -1)$ đến $\Delta_1$ là:
$$d(M, \Delta_1) = \frac{|3 \cdot 2 - 4 \cdot (-1) + 5|}{\sqrt{3^2 + (-4)^2}} = \frac{|6 + 4 + 5|}{5} = \frac{15}{5} = 3$$

### Ví dụ 2 (Vận dụng)
Trong mặt phẳng $Oxy$, viết phương trình đường thẳng $\Delta$ đi qua điểm $A(2; 1)$ và cách điểm $B(5; 5)$ một khoảng bằng $3$.

**Lời giải:**
Gọi VTPT của đường thẳng $\Delta$ là $\vec{n} = (a; b)$ với $a^2 + b^2 > 0$.
Phương trình đường thẳng $\Delta$ đi qua $A(2; 1)$ là:
$$a(x - 2) + b(y - 1) = 0 \Longleftrightarrow ax + by - 2a - b = 0$$
Theo giả thiết, $d(B, \Delta) = 3$:
$$\frac{|5a + 5b - 2a - b|}{\sqrt{a^2 + b^2}} = 3 \Longleftrightarrow |3a + 4b| = 3\sqrt{a^2 + b^2}$$
Bình phương hai vế (hai vế đều không âm):
$$9a^2 + 24ab + 16b^2 = 9a^2 + 9b^2 \Longleftrightarrow 7b^2 + 24ab = 0 \Longleftrightarrow b(7b + 24a) = 0$$
- **Trường hợp 1:** $b = 0$. Chọn $a = 1$, ta được $\Delta_1: x - 2 = 0$.
- **Trường hợp 2:** $7b + 24a = 0$. Chọn $a = 7 \Rightarrow b = -24$, ta được:
  $$\Delta_2: 7x - 24y - 2(7) - (-24) = 0 \Longleftrightarrow 7x - 24y + 10 = 0$$
Vậy có hai đường thẳng thoả mãn là $\Delta_1: x - 2 = 0$ và $\Delta_2: 7x - 24y + 10 = 0$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Góc giữa hai đường thẳng luôn có dấu giá trị tuyệt đối:** $\cos\varphi = \frac{|a_1a_2+b_1b_2|}{\sqrt{a_1^2+b_1^2}\sqrt{a_2^2+b_2^2}} \ge 0$.
> - **Khoảng cách điểm đến đường:** Thay toạ độ điểm vào vế trái phương trình tổng quát (bắt buộc đưa về dạng $= 0$), lấy trị tuyệt đối rồi chia cho độ dài VTPT $\sqrt{a^2 + b^2}$.
> - **Khoảng cách hai đường song song:** Phải quy đồng hai phương trình sao cho **cùng bộ $(a; b)$** trước khi lấy $\frac{|c_1 - c_2|}{\sqrt{a^2 + b^2}}$.
> - **Lỗi thường gặp:** Dùng phương trình hệ số góc $y = k(x - x_0) + y_0$ dễ bị **bỏ sót nghiệm** là đường thẳng đứng $x = x_0$ (như $x - 2 = 0$ ở Ví dụ 2).

---
[⬅ Quay lại danh mục chương](./README.md)
