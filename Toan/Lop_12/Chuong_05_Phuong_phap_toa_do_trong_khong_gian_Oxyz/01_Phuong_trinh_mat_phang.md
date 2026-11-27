# 📌 Chủ Đề: Phương Trình Mặt Phẳng Trong Không Gian Oxyz

> **Chương trình:** Toán Học 12 (GDPT 2018)  
> **Chương V: Phương Pháp Toạ Độ Trong Không Gian (Oxyz)**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Hiểu rõ khái niệm vectơ pháp tuyến, cặp vectơ chỉ phương của mặt phẳng và cách tìm vectơ pháp tuyến bằng tích có hướng.
- Viết được phương trình tổng quát và phương trình đoạn chắn của mặt phẳng trong các trường hợp cơ bản.
- Nắm vững và vận dụng chính xác công thức tính khoảng cách từ một điểm đến một mặt phẳng.
- Vận dụng kiến thức về phương trình mặt phẳng để giải quyết các bài toán thực tế và bài toán hình học không gian.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Vectơ pháp tuyến và cặp vectơ chỉ phương của mặt phẳng
- **Vectơ pháp tuyến (VTPT):** Vectơ $\vec{n} \ne \vec{0}$ gọi là vectơ pháp tuyến của mặt phẳng $(P)$ nếu giá của $\vec{n}$ vuông góc với $(P)$.
  - Nếu $\vec{n}$ là một VTPT của $(P)$ thì $k\vec{n}$ ($k \ne 0$) cũng là một VTPT của $(P)$.
- **Cặp vectơ chỉ phương (VTCP):** Hai vectơ $\vec{u}, \vec{v}$ không cùng phương có giá song song hoặc nằm trong mặt phẳng $(P)$ gọi là cặp VTCP của $(P)$.
  - Khi đó, tích có hướng $\vec{n} = [\vec{u}, \vec{v}]$ là một VTPT của $(P)$.

### 2. Phương trình tổng quát của mặt phẳng
- Trong không gian $Oxyz$, mọi mặt phẳng đều có phương trình dạng:
  $$Ax + By + Cz + D = 0 \quad (A^2 + B^2 + C^2 > 0)$$
- Ngược lại, mỗi phương trình bậc nhất $Ax + By + Cz + D = 0$ ($A^2 + B^2 + C^2 > 0$) đều xác định một mặt phẳng nhận $\vec{n} = (A; B; C)$ làm một VTPT.

| Trường hợp đặc biệt | Phương trình | Tính chất hình học |
| :--- | :--- | :--- |
| $D = 0$ | $Ax + By + Cz = 0$ | Mặt phẳng đi qua gốc tọa độ $O(0;0;0)$ |
| $A = 0$ ($B,C,D \ne 0$) | $By + Cz + D = 0$ | Song song với trục $Ox$ |
| $B = 0, C = 0$ | $Ax + D = 0$ | Song song hoặc trùng mặt phẳng $(Oyz)$ |
| Mặt phẳng tọa độ $(Oxy)$ | $z = 0$ | Tương tự: $(Oyz): x = 0$, $(Oxz): y = 0$ |

### 3. Phương trình mặt phẳng theo đoạn chắn
Mặt phẳng $(P)$ cắt các trục $Ox, Oy, Oz$ lần lượt tại $A(a; 0; 0)$, $B(0; b; 0)$, $C(0; 0; c)$ với $abc \ne 0$ có phương trình:
$$\frac{x}{a} + \frac{y}{b} + \frac{z}{c} = 1$$

### 4. Khoảng cách từ một điểm đến một mặt phẳng
Khoảng cách từ điểm $M_0(x_0; y_0; z_0)$ đến mặt phẳng $(P): Ax + By + Cz + D = 0$ bằng độ dài đoạn vuông góc hạ từ $M_0$ xuống $(P)$.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Nội dung | Công thức | Ghi chú / Điều kiện |
| :--- | :--- | :--- |
| **Tích có hướng tìm VTPT** | $\vec{n} = [\vec{u}, \vec{v}] = \left(\begin{vmatrix} u_2 & u_3 \\ v_2 & v_3 \end{vmatrix}; \begin{vmatrix} u_3 & u_1 \\ v_3 & v_1 \end{vmatrix}; \begin{vmatrix} u_1 & u_2 \\ v_1 & v_2 \end{vmatrix}\right)$ | $\vec{u} = (u_1; u_2; u_3)$, $\vec{v} = (v_1; v_2; v_3)$ không cùng phương |
| **PTTQ qua $M_0$ biết VTPT** | $A(x - x_0) + B(y - y_0) + C(z - z_0) = 0$ | Đi qua $M_0(x_0; y_0; z_0)$, VTPT $\vec{n} = (A; B; C)$ |
| **Phương trình đoạn chắn** | $\dfrac{x}{a} + \dfrac{y}{b} + \dfrac{z}{c} = 1$ | Qua $A(a;0;0), B(0;b;0), C(0;0;c)$ ($a,b,c \ne 0$) |
| **Khoảng cách từ $M_0$ đến $(P)$** | $d(M_0, (P)) = \dfrac{\|Ax_0 + By_0 + Cz_0 + D\|}{\sqrt{A^2 + B^2 + C^2}}$ | Đơn vị: đơn vị độ dài trong hệ trục $Oxyz$ |
| **Khoảng cách giữa 2 mp song song** | $d((P), (Q)) = \dfrac{\|D_1 - D_2\|}{\sqrt{A^2 + B^2 + C^2}}$ | $(P): Ax+By+Cz+D_1=0$, $(Q): Ax+By+Cz+D_2=0$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Viết phương trình mặt phẳng (P)"] --> B["Tìm 1 điểm M0(x0; y0; z0) thuộc (P)"]
    A --> C["Tìm 1 VTPT n = (A; B; C) khác 0"]
    C --> C1["Cho sẵn hoặc song song mp (Q): nP = nQ"]
    C --> C2["Biết cặp VTCP u, v: n = Tích có hướng [u, v]"]
    B --> D["Thay vào: A(x - x0) + B(y - y0) + C(z - z0) = 0"]
    C1 --> D
    C2 --> D
    D --> E["Rút gọn thành Ax + By + Cz + D = 0"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" fill="#e2e8f0" font-size="14" font-weight="bold" text-anchor="middle">MẶT PHẲNG (P), VTPT n VÀ KHOẢNG CÁCH TỪ ĐIỂM M0</text>
  <!-- Mặt phẳng (P) -->
  <polygon points="80,210 210,145 450,145 320,210" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/>
  <text x="115" y="198" fill="#38bdf8" font-size="13" font-weight="bold">(P): Ax + By + Cz + D = 0</text>
  <!-- Điểm H (chân đường vuông góc) -->
  <circle cx="240" cy="175" r="4" fill="#22c55e"/>
  <text x="248" y="192" fill="#22c55e" font-size="12" font-weight="bold">H</text>
  <!-- Góc vuông tại H -->
  <polyline points="240,163 252,163 252,175" fill="none" stroke="#94a3b8" stroke-width="1.5"/>
  <!-- Điểm M0 và đoạn M0H -->
  <line x1="240" y1="65" x2="240" y2="175" stroke="#f59e0b" stroke-width="2" stroke-dasharray="5,4"/>
  <circle cx="240" cy="65" r="4.5" fill="#f59e0b"/>
  <text x="250" y="68" fill="#f59e0b" font-size="12" font-weight="bold">M0(x0; y0; z0)</text>
  <text x="248" y="120" fill="#f59e0b" font-size="12">d(M0, (P)) = M0H</text>
  <!-- Vectơ pháp tuyến n -->
  <line x1="360" y1="175" x2="360" y2="90" stroke="#ef4444" stroke-width="2.5"/>
  <polygon points="360,82 355,94 365,94" fill="#ef4444"/>
  <polyline points="360,163 372,163 372,175" fill="none" stroke="#94a3b8" stroke-width="1.5"/>
  <text x="372" y="102" fill="#ef4444" font-size="13" font-weight="bold">n = (A; B; C)</text>
  <!-- Cặp VTCP trong (P) -->
  <line x1="170" y1="175" x2="225" y2="175" stroke="#22c55e" stroke-width="2"/>
  <polygon points="231,175 221,171 221,179" fill="#22c55e"/>
  <text x="195" y="168" fill="#22c55e" font-size="12">u</text>
  <line x1="170" y1="175" x2="145" y2="195" stroke="#22c55e" stroke-width="2"/>
  <polygon points="140,199 150,195 145,189" fill="#22c55e"/>
  <text x="142" y="182" fill="#22c55e" font-size="12">v</text>
  <text x="270" y="252" fill="#94a3b8" font-size="12" text-anchor="middle">n = [u, v] vuông góc với mọi đường thẳng nằm trong (P)</text>
</svg>
<br><em>Hình 1: Biểu diễn mặt phẳng (P), vectơ pháp tuyến n, cặp VTCP (u, v) và khoảng cách M0H.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Viết phương trình tổng quát của mặt phẳng $(P)$
- **Bước 1:** Xác định một điểm $M_0(x_0; y_0; z_0) \in (P)$.
- **Bước 2:** Xác định một VTPT $\vec{n} = (A; B; C)$:
  - $(P) \parallel (Q) \Rightarrow \vec{n}_P = \vec{n}_Q$.
  - $(P)$ qua 3 điểm không thẳng hàng $A, B, C \Rightarrow \vec{n} = [\overrightarrow{AB}, \overrightarrow{AC}]$.
  - $(P)$ chứa đường thẳng $\Delta_1$ và song song $\Delta_2$ (chéo nhau) $\Rightarrow \vec{n} = [\vec{u}_1, \vec{u}_2]$.
- **Bước 3:** Áp dụng $A(x - x_0) + B(y - y_0) + C(z - z_0) = 0$ và rút gọn.

### Dạng 2: Tính khoảng cách và viết phương trình mặt phẳng theo điều kiện khoảng cách
- **Bước 1:** Đưa phương trình mặt phẳng về dạng tổng quát $Ax + By + Cz + D = 0$.
- **Bước 2:** Áp dụng công thức $d(M_0, (P)) = \dfrac{|Ax_0 + By_0 + Cz_0 + D|}{\sqrt{A^2 + B^2 + C^2}}$.
- **Bước 3:** Nếu viết $(P)$ song song với $(Q)$ và cách $M_0$ một khoảng $k$, đặt $(P): Ax + By + Cz + D' = 0$ ($D' \ne D_Q$), giải phương trình trị tuyệt đối tìm $D'$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Trong không gian $Oxyz$, viết phương trình tổng quát của mặt phẳng $(P)$ đi qua điểm $M(1; -2; 3)$ và có vectơ pháp tuyến $\vec{n} = (2; -1; 4)$. Sau đó tính khoảng cách từ điểm $A(3; 1; -1)$ đến mặt phẳng $(P)$.

**Lời giải:**
- Mặt phẳng $(P)$ đi qua $M(1; -2; 3)$ và có VTPT $\vec{n} = (2; -1; 4)$ nên có phương trình:
  $$2(x - 1) - 1(y + 2) + 4(z - 3) = 0 \Leftrightarrow 2x - y + 4z - 16 = 0.$$
- Khoảng cách từ $A(3; 1; -1)$ đến mặt phẳng $(P)$ là:
  $$d(A, (P)) = \frac{|2 \cdot 3 - 1 + 4 \cdot (-1) - 16|}{\sqrt{2^2 + (-1)^2 + 4^2}} = \frac{|6 - 1 - 4 - 16|}{\sqrt{21}} = \frac{15}{\sqrt{21}} = \frac{5\sqrt{21}}{7}.$$

### Ví dụ 2 (Vận dụng)
Trong không gian $Oxyz$, cho ba điểm $A(1; 0; 2)$, $B(2; 1; 0)$, $C(0; 3; 1)$. Viết phương trình mặt phẳng $(ABC)$ và tính khoảng cách từ gốc tọa độ $O$ đến $(ABC)$.

**Lời giải:**
- Ta có $\overrightarrow{AB} = (1; 1; -2)$ và $\overrightarrow{AC} = (-1; 3; -1)$.
- Hai vectơ $\overrightarrow{AB}, \overrightarrow{AC}$ không cùng phương nên một VTPT của $(ABC)$ là:
  $$\vec{n} = [\overrightarrow{AB}, \overrightarrow{AC}] = (1\cdot(-1) - (-2)\cdot 3;\; (-2)\cdot(-1) - 1\cdot(-1);\; 1\cdot 3 - 1\cdot(-1)) = (5; 3; 4).$$
- Mặt phẳng $(ABC)$ đi qua $A(1; 0; 2)$ và nhận $\vec{n} = (5; 3; 4)$ làm VTPT có phương trình:
  $$5(x - 1) + 3(y - 0) + 4(z - 2) = 0 \Leftrightarrow 5x + 3y + 4z - 13 = 0.$$
- Khoảng cách từ gốc tọa độ $O(0; 0; 0)$ đến mặt phẳng $(ABC)$ là:
  $$d(O, (ABC)) = \frac{|5\cdot 0 + 3\cdot 0 + 4\cdot 0 - 13|}{\sqrt{5^2 + 3^2 + 4^2}} = \frac{13}{\sqrt{50}} = \frac{13\sqrt{2}}{10}.$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Đọc nhanh VTPT:** Từ $Ax + By + Cz + D = 0$ suy ra ngay $\vec{n} = (A; B; C)$. Nếu khuyết ẩn nào thì hoành/tung/cao độ tương ứng của $\vec{n}$ bằng $0$.
> - **Mẹo kiểm tra tích có hướng:** Sau khi tính $\vec{n} = [\vec{u}, \vec{v}]$, thử lại $\vec{n} \cdot \vec{u} = 0$ và $\vec{n} \cdot \vec{v} = 0$ để loại trừ sai sót dấu.
> - **Lỗi sai thường gặp:** Quên dấu giá trị tuyệt đối ở tử số công thức khoảng cách, hoặc quên kiểm tra điều kiện $D' \ne D$ khi viết phương trình mặt phẳng song song.
> - **Phương trình đoạn chắn:** Dấu bên vế phải luôn là $= 1$ (không phải $= 0$); kiểm tra giao điểm với các trục tại $(a;0;0), (0;b;0), (0;0;c)$.

---
[⬅ Quay lại danh mục chương](./README.md)
