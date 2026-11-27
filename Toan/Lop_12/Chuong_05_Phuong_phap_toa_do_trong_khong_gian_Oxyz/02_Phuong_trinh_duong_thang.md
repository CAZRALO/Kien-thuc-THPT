# 📌 Chủ Đề: Phương Trình Đường Thẳng Trong Không Gian Oxyz

> **Chương trình:** Toán Học 12 (GDPT 2018)  
> **Chương V: Phương Pháp Toạ Độ Trong Không Gian (Oxyz)**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Hiểu định nghĩa vectơ chỉ phương của đường thẳng và cách tìm vectơ chỉ phương trong các bài toán thường gặp.
- Viết được phương trình tham số và phương trình chính tắc của đường thẳng khi biết các yếu tố xác định nó.
- Chuyển đổi linh hoạt giữa phương trình tham số, phương trình chính tắc và xác định điểm thuộc đường thẳng.
- Vận dụng phương trình đường thẳng để tìm giao điểm, hình chiếu vuông góc và giải bài toán thực tế.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Vectơ chỉ phương của đường thẳng
- Vectơ $\vec{u} \ne \vec{0}$ được gọi là **vectơ chỉ phương (VTCP)** của đường thẳng $\Delta$ nếu giá của $\vec{u}$ song song hoặc trùng với $\Delta$.
- Một đường thẳng có vô số VTCP; nếu $\vec{u}$ là một VTCP của $\Delta$ thì $k\vec{u}$ ($k \ne 0$) cũng là VTCP của $\Delta$.
- Các tình huống xác định VTCP thường gặp:
  - $\Delta$ đi qua hai điểm phân biệt $A, B$: $\vec{u} = \overrightarrow{AB}$.
  - $\Delta$ song song với đường thẳng $d$: $\vec{u}_\Delta = \vec{u}_d$.
  - $\Delta$ vuông góc với mặt phẳng $(P)$: $\vec{u}_\Delta = \vec{n}_P$.
  - $\Delta$ là giao tuyến của hai mặt phẳng cắt nhau $(P)$ và $(Q)$, hoặc $\Delta$ đồng thời vuông góc với hai vectơ không cùng phương $\vec{a}, \vec{b}$: $\vec{u}_\Delta = [\vec{a}, \vec{b}]$.

### 2. Phương trình tham số của đường thẳng
Trong không gian $Oxyz$, đường thẳng $\Delta$ đi qua điểm $M_0(x_0; y_0; z_0)$ và có VTCP $\vec{u} = (a; b; c)$ ($a^2 + b^2 + c^2 > 0$) có phương trình tham số là:
$$\begin{cases} x = x_0 + at \\ y = y_0 + bt \\ z = z_0 + ct \end{cases} \quad (t \in \mathbb{R})$$
Mỗi giá trị của tham số $t$ ứng với duy nhất một điểm $M(x_0 + at;\; y_0 + bt;\; z_0 + ct)$ trên $\Delta$.

### 3. Phương trình chính tắc của đường thẳng
Nếu cả ba tọa độ của VTCP đều khác $0$ ($abc \ne 0$), khử tham số $t$ ta thu được **phương trình chính tắc**:
$$\frac{x - x_0}{a} = \frac{y - y_0}{b} = \frac{z - z_0}{c}$$
*Lưu ý:* Nếu có ít nhất một thành phần của VTCP bằng $0$, đường thẳng không viết được dưới dạng phương trình chính tắc.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Nội dung | Công thức | Điều kiện / Ý nghĩa |
| :--- | :--- | :--- |
| **Phương trình tham số** | $\begin{cases} x = x_0 + at \\ y = y_0 + bt \\ z = z_0 + ct \end{cases} \ (t \in \mathbb{R})$ | Qua $M_0(x_0; y_0; z_0)$, VTCP $\vec{u} = (a; b; c) \ne \vec{0}$ |
| **Phương trình chính tắc** | $\dfrac{x - x_0}{a} = \dfrac{y - y_0}{b} = \dfrac{z - z_0}{c}$ | $a \ne 0, b \ne 0, c \ne 0$ |
| **Đường thẳng qua $A, B$** | $\vec{u} = \overrightarrow{AB} = (x_B - x_A;\; y_B - y_A;\; z_B - z_A)$ | $A \ne B$ |
| **Giao tuyến $(P) \cap (Q)$** | $\vec{u} = [\vec{n}_P, \vec{n}_Q]$ | $\vec{n}_P, \vec{n}_Q$ không cùng phương |
| **Khoảng cách điểm $M$ đến $\Delta$** | $d(M, \Delta) = \dfrac{\|[\overrightarrow{M_0 M}, \vec{u}]\|}{\|\vec{u}\|}$ | $M_0 \in \Delta$, $\vec{u}$ là VTCP của $\Delta$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Viết phương trình đường thẳng d"] --> B["Tìm điểm đi qua M0(x0; y0; z0)"]
    A --> C["Tìm VTCP u = (a; b; c) khác 0"]
    C --> C1["Qua A, B: u = vectơ AB"]
    C --> C2["Vuông góc (P): u = nP"]
    C --> C3["Vuông góc a và b: u = [a, b]"]
    B --> D["Lập phương trình tham số theo t"]
    C1 --> D
    C2 --> D
    C3 --> D
    D --> E{"Kiểm tra abc khác 0?"}
    E -- "Đúng" --> F["Viết được thêm phương trình chính tắc"]
    E -- "Sai" --> G["Chỉ viết được phương trình tham số"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" fill="#e2e8f0" font-size="14" font-weight="bold" text-anchor="middle">ĐƯỜNG THẲNG DELTA, VECTƠ CHỈ PHƯƠNG u VÀ ĐIỂM M(t)</text>
  <!-- Đường thẳng Delta -->
  <line x1="60" y1="210" x2="480" y2="85" stroke="#38bdf8" stroke-width="2.5"/>
  <text x="455" y="75" fill="#38bdf8" font-size="14" font-weight="bold">Delta</text>
  <!-- Điểm M0 -->
  <circle cx="170" cy="177" r="5" fill="#22c55e"/>
  <text x="148" y="205" fill="#22c55e" font-size="12" font-weight="bold">M0(x0; y0; z0)</text>
  <!-- Điểm M(t) -->
  <circle cx="345" cy="125" r="5" fill="#f59e0b"/>
  <text x="330" y="152" fill="#f59e0b" font-size="12" font-weight="bold">M = M0 + t.u</text>
  <!-- Vectơ M0M -->
  <line x1="170" y1="177" x2="338" y2="127" stroke="#f59e0b" stroke-width="2" stroke-dasharray="4,3"/>
  <!-- VTCP u song song Delta -->
  <line x1="160" y1="115" x2="275" y2="81" stroke="#ef4444" stroke-width="2.5"/>
  <polygon points="283,78 271,77 274,86" fill="#ef4444"/>
  <text x="195" y="88" fill="#ef4444" font-size="13" font-weight="bold">u = (a; b; c)</text>
  <!-- Ghi chú tham số -->
  <rect x="65" y="225" width="410" height="36" rx="6" fill="#1e293b" stroke="#334155"/>
  <text x="270" y="248" fill="#cbd5e1" font-size="12" text-anchor="middle">M thuộc Delta khi và chỉ khi vectơ M0M = t.u (với t là số thực)</text>
</svg>
<br><em>Hình 1: Mô tả đường thẳng Delta đi qua M0 với vectơ chỉ phương u và tham số hóa điểm M.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Viết phương trình tham số và phương trình chính tắc
- **Bước 1:** Tìm tọa độ một điểm $M_0(x_0; y_0; z_0)$ thuộc đường thẳng.
- **Bước 2:** Tìm một VTCP $\vec{u} = (a; b; c) \ne \vec{0}$ (có thể rút gọn tọa độ bằng cách chia cho ước chung).
- **Bước 3:** Viết phương trình tham số; nếu $abc \ne 0$ thì viết thêm phương trình chính tắc.

### Dạng 2: Tìm hình chiếu vuông góc của điểm $A$ lên mặt phẳng $(P)$ hoặc giao điểm
- **Tìm giao điểm $I = d \cap (P)$:** Tham số hóa $I(x_0 + at;\; y_0 + bt;\; z_0 + ct)$ theo phương trình tham số của $d$, thay vào phương trình mặt phẳng $(P)$ để giải tìm $t$, từ đó suy ra tọa độ $I$.
- **Tìm hình chiếu $H$ của $A$ lên $(P)$:** Viết phương trình đường thẳng $d$ qua $A$ có VTCP $\vec{u} = \vec{n}_P$, rồi tìm giao điểm $H = d \cap (P)$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Trong không gian $Oxyz$, viết phương trình tham số và phương trình chính tắc của đường thẳng $\Delta$ đi qua hai điểm $A(2; -1; 3)$ và $B(4; 3; -1)$.

**Lời giải:**
- Đường thẳng $\Delta$ đi qua $A, B$ nên nhận vectơ $\overrightarrow{AB} = (4 - 2;\; 3 - (-1);\; -1 - 3) = (2; 4; -4)$ làm một VTCP.
- Rút gọn, ta chọn VTCP $\vec{u} = \frac{1}{2}\overrightarrow{AB} = (1; 2; -2)$.
- Chọn điểm đi qua là $A(2; -1; 3)$, phương trình tham số của $\Delta$ là:
  $$\begin{cases} x = 2 + t \\ y = -1 + 2t \\ z = 3 - 2t \end{cases} \quad (t \in \mathbb{R}).$$
- Vì $1 \cdot 2 \cdot (-2) \ne 0$ nên phương trình chính tắc của $\Delta$ là:
  $$\frac{x - 2}{1} = \frac{y + 1}{2} = \frac{z - 3}{-2}.$$

### Ví dụ 2 (Vận dụng)
Trong không gian $Oxyz$, viết phương trình tham số của đường thẳng $d$ đi qua điểm $M(1; 2; -1)$, song song với mặt phẳng $(P): x - 2y + z - 3 = 0$ và vuông góc với đường thẳng $\Delta: \dfrac{x - 1}{2} = \dfrac{y + 1}{1} = \dfrac{z}{-1}$.

**Lời giải:**
- Mặt phẳng $(P)$ có VTPT $\vec{n}_P = (1; -2; 1)$; đường thẳng $\Delta$ có VTCP $\vec{u}_\Delta = (2; 1; -1)$.
- Kiểm tra: $1 - 2\cdot 2 + (-1) - 3 = -7 \ne 0$, nên $M \notin (P)$.
- Vì $d \parallel (P)$ và $d \perp \Delta$ nên VTCP $\vec{u}_d$ vuông góc với cả $\vec{n}_P$ và $\vec{u}_\Delta$. Chọn:
  $$\vec{u}_d = [\vec{n}_P, \vec{u}_\Delta] = ((-2)(-1) - 1\cdot 1;\; 1\cdot 2 - 1(-1);\; 1\cdot 1 - (-2)\cdot 2) = (1; 3; 5).$$
- Đường thẳng $d$ đi qua $M(1; 2; -1)$ và có VTCP $\vec{u}_d = (1; 3; 5)$ nên phương trình tham số là:
  $$\begin{cases} x = 1 + t \\ y = 2 + 3t \\ z = -1 + 5t \end{cases} \quad (t \in \mathbb{R}).$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Đọc nhanh từ PT chính tắc:** $\dfrac{x - x_0}{a} = \dfrac{y - y_0}{b} = \dfrac{z - z_0}{c}$ cho ngay điểm $M_0(x_0; y_0; z_0)$ và VTCP $\vec{u} = (a; b; c)$. Cẩn thận dấu trừ ở tử số (ví dụ $y + 1 = y - (-1)$ nên tung độ là $-1$).
> - **Đổi dấu khi đưa về chính tắc:** Hệ số trước $x, y, z$ ở tử số bắt buộc phải là $+1$. Ví dụ: $\dfrac{2 - x}{3}$ phải đổi thành $\dfrac{x - 2}{-3}$.
> - **Tham số hóa điểm:** Mọi bài toán tìm giao điểm, khoảng cách ngắn nhất, hình chiếu trên đường thẳng đều quy về ẩn $t$ bằng cách đặt $M(x_0 + at;\; y_0 + bt;\; z_0 + ct)$.

---
[⬅ Quay lại danh mục chương](./README.md)
