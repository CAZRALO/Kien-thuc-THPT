# 📌 Chủ Đề: Phương Trình Mặt Cầu Trong Không Gian Oxyz

> **Chương trình:** Toán Học 12 (GDPT 2018)  
> **Chương V: Phương Pháp Toạ Độ Trong Không Gian (Oxyz)**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Hiểu định nghĩa mặt cầu và thiết lập được phương trình chính tắc của mặt cầu khi biết tâm và bán kính.
- Nhận biết được phương trình mặt cầu dạng khai triển, tìm được tâm và bán kính từ phương trình đã cho.
- Viết được phương trình mặt cầu trong các bài toán cơ bản: biết đường kính, đi qua điểm, tiếp xúc mặt phẳng.
- Xác định vị trí tương đối giữa mặt cầu với điểm, mặt phẳng và giải bài toán giao tuyến mặt phẳng – mặt cầu.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Định nghĩa và phương trình chính tắc của mặt cầu
Trong không gian $Oxyz$, mặt cầu $(S)$ tâm $I(a; b; c)$, bán kính $R > 0$ là tập hợp tất cả các điểm $M(x; y; z)$ sao cho $IM = R$.
- Phương trình chính tắc (dạng chuẩn) của $(S)$ là:
  $$(x - a)^2 + (y - b)^2 + (z - c)^2 = R^2$$

### 2. Phương trình dạng khai triển của mặt cầu
Khai triển phương trình chính tắc, ta thu được phương trình bậc hai ba ẩn có dạng:
$$x^2 + y^2 + z^2 - 2ax - 2by - 2cz + d = 0$$
với $d = a^2 + b^2 + c^2 - R^2$.
- **Điều kiện để là phương trình mặt cầu:** Phương trình $x^2 + y^2 + z^2 - 2ax - 2by - 2cz + d = 0$ là phương trình của một mặt cầu khi và chỉ khi:
  $$a^2 + b^2 + c^2 - d > 0$$
  Khi đó, mặt cầu có tâm $I(a; b; c)$ và bán kính $R = \sqrt{a^2 + b^2 + c^2 - d}$.
- *Lưu ý nhận dạng:* Hệ số của $x^2, y^2, z^2$ phải bằng nhau (cần chia cho hệ số chung đưa về $1$ trước khi tính $a, b, c, d$) và không chứa các tích $xy, yz, zx$.

### 3. Giao của mặt phẳng và mặt cầu
Cho mặt cầu $(S)$ tâm $I$, bán kính $R$ và mặt phẳng $(P)$. Đặt $d = d(I, (P))$:
- $d > R$: $(P)$ không cắt $(S)$.
- $d = R$: $(P)$ **tiếp xúc** với $(S)$ tại tiếp điểm $H$ (là hình chiếu vuông góc của $I$ lên $(P)$).
- $d < R$: $(P)$ cắt $(S)$ theo giao tuyến là một **đường tròn** $(C)$ có tâm $H$ (hình chiếu của $I$ lên $(P)$) và bán kính $r = \sqrt{R^2 - d^2}$.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Nội dung | Công thức | Ghi chú / Điều kiện |
| :--- | :--- | :--- |
| **PT chính tắc mặt cầu** | $(x - a)^2 + (y - b)^2 + (z - c)^2 = R^2$ | Tâm $I(a; b; c)$, bán kính $R > 0$ |
| **PT dạng khai triển** | $x^2 + y^2 + z^2 - 2ax - 2by - 2cz + d = 0$ | Điều kiện: $a^2 + b^2 + c^2 - d > 0$ |
| **Tìm tâm & bán kính** | $I(a; b; c)$, $\; R = \sqrt{a^2 + b^2 + c^2 - d}$ | Lấy hệ số của $x, y, z$ chia cho $-2$ để tìm $a, b, c$ |
| **Mặt cầu đường kính $AB$** | Tâm $I = \left(\dfrac{x_A+x_B}{2}; \dfrac{y_A+y_B}{2}; \dfrac{z_A+z_B}{2}\right)$, $\; R = \dfrac{AB}{2}$ | $I$ là trung điểm $AB$ |
| **Đường tròn giao tuyến** | $r = \sqrt{R^2 - d^2}$ | $d = d(I, (P)) < R$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart LR
    A["PT bậc hai: x^2 + y^2 + z^2 - 2ax - 2by - 2cz + d = 0"] --> B["Xác định a, b, c bằng cách chia hệ số x, y, z cho -2"]
    B --> C["Tính delta = a^2 + b^2 + c^2 - d"]
    C --> D{"delta &gt; 0?"}
    D -- "Đúng" --> E["Là mặt cầu tâm I(a; b; c), R = căn(delta)"]
    D -- "Sai" --> F["Không phải phương trình mặt cầu"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" fill="#e2e8f0" font-size="14" font-weight="bold" text-anchor="middle">MẶT CẦU (S) TÂM I, BÁN KÍNH R VÀ MẶT PHẲNG CẮT (P)</text>
  <!-- Mặt cầu -->
  <circle cx="230" cy="145" r="95" fill="#1e293b" fill-opacity="0.55" stroke="#38bdf8" stroke-width="2.5"/>
  <!-- Đường xích đạo nét đứt -->
  <ellipse cx="230" cy="145" rx="95" ry="24" fill="none" stroke="#38bdf8" stroke-width="1.2" stroke-dasharray="5,4"/>
  <!-- Tâm I -->
  <circle cx="230" cy="145" r="4" fill="#ef4444"/>
  <text x="210" y="138" fill="#ef4444" font-size="13" font-weight="bold">I(a;b;c)</text>
  <!-- Mặt phẳng (P) cắt mặt cầu -->
  <polygon points="105,215 170,175 385,175 320,215" fill="#0f172a" fill-opacity="0.7" stroke="#94a3b8" stroke-width="1.5"/>
  <text x="342" y="205" fill="#94a3b8" font-size="12">(P)</text>
  <!-- Đường tròn giao tuyến tâm H -->
  <ellipse cx="230" cy="195" rx="81" ry="16" fill="none" stroke="#22c55e" stroke-width="2"/>
  <circle cx="230" cy="195" r="3.5" fill="#22c55e"/>
  <text x="215" y="211" fill="#22c55e" font-size="12" font-weight="bold">H</text>
  <!-- Khoảng cách d = IH -->
  <line x1="230" y1="145" x2="230" y2="195" stroke="#f59e0b" stroke-width="2"/>
  <polyline points="230,185 240,185 240,195" fill="none" stroke="#94a3b8" stroke-width="1.2"/>
  <text x="237" y="172" fill="#f59e0b" font-size="12" font-weight="bold">d</text>
  <!-- Bán kính r -->
  <line x1="230" y1="195" x2="311" y2="195" stroke="#22c55e" stroke-width="2"/>
  <text x="272" y="189" fill="#22c55e" font-size="12" font-weight="bold">r</text>
  <!-- Bán kính R -->
  <line x1="230" y1="145" x2="311" y2="195" stroke="#38bdf8" stroke-width="2"/>
  <text x="278" y="164" fill="#38bdf8" font-size="12" font-weight="bold">R</text>
  <!-- Công thức bên phải -->
  <rect x="355" y="65" width="160" height="82" rx="8" fill="#1e293b" stroke="#334155"/>
  <text x="435" y="90" fill="#e2e8f0" font-size="12" font-weight="bold" text-anchor="middle">Định lí Pytago</text>
  <text x="435" y="112" fill="#38bdf8" font-size="12" text-anchor="middle">R^2 = d^2 + r^2</text>
  <text x="435" y="134" fill="#22c55e" font-size="12" text-anchor="middle">Tiếp xúc khi d = R (r = 0)</text>
</svg>
<br><em>Hình 1: Mặt cầu (S) cắt mặt phẳng (P) theo đường tròn giao tuyến tâm H, bán kính r.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Xác định tâm, bán kính và điều kiện của phương trình mặt cầu
- **Bước 1:** Đưa phương trình về dạng $x^2 + y^2 + z^2 - 2ax - 2by - 2cz + d = 0$ (nếu hệ số của $x^2, y^2, z^2$ khác $1$ thì chia cả hai vế cho hệ số đó).
- **Bước 2:** Xác định $a, b, c$ bằng cách lấy hệ số trước $x, y, z$ chia cho $-2$.
- **Bước 3:** Kiểm tra $a^2 + b^2 + c^2 - d > 0$; suy ra tâm $I(a; b; c)$ và bán kính $R = \sqrt{a^2 + b^2 + c^2 - d}$.

### Dạng 2: Lập phương trình mặt cầu
- **Trường hợp 1:** Biết tâm $I$ và đi qua điểm $A \Rightarrow R = IA$.
- **Trường hợp 2:** Biết đường kính $AB \Rightarrow$ tâm $I$ là trung điểm $AB$, bán kính $R = \dfrac{AB}{2}$.
- **Trường hợp 3:** Biết tâm $I$ và tiếp xúc mặt phẳng $(P) \Rightarrow R = d(I, (P))$.
- **Trường hợp 4:** Biết tâm $I$ và cắt $(P)$ theo đường tròn bán kính $r \Rightarrow R = \sqrt{d(I, (P))^2 + r^2}$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Trong không gian $Oxyz$, cho phương trình $(S): x^2 + y^2 + z^2 - 4x + 6y - 2z - 2 = 0$. Chứng minh $(S)$ là phương trình của một mặt cầu, tìm tọa độ tâm $I$, bán kính $R$ và viết phương trình chính tắc của $(S)$.

**Lời giải:**
- Phương trình có dạng $x^2 + y^2 + z^2 - 2ax - 2by - 2cz + d = 0$ với:
  $$a = \frac{-4}{-2} = 2,\quad b = \frac{6}{-2} = -3,\quad c = \frac{-2}{-2} = 1,\quad d = -2.$$
- Ta có $a^2 + b^2 + c^2 - d = 2^2 + (-3)^2 + 1^2 - (-2) = 4 + 9 + 1 + 2 = 16 > 0$.
- Vậy $(S)$ là phương trình mặt cầu có tâm $I(2; -3; 1)$ và bán kính $R = \sqrt{16} = 4$.
- Phương trình chính tắc của mặt cầu $(S)$ là:
  $$(x - 2)^2 + (y + 3)^2 + (z - 1)^2 = 16.$$

### Ví dụ 2 (Vận dụng)
Trong không gian $Oxyz$, viết phương trình mặt cầu $(S)$ có tâm $I(1; -2; 3)$ và tiếp xúc với mặt phẳng $(P): 2x - 2y + z + 3 = 0$. Xác định tọa độ tiếp điểm $H$.

**Lời giải:**
- Do $(S)$ tiếp xúc với $(P)$ nên bán kính của $(S)$ bằng khoảng cách từ $I$ đến $(P)$:
  $$R = d(I, (P)) = \frac{|2\cdot 1 - 2\cdot(-2) + 3 + 3|}{\sqrt{2^2 + (-2)^2 + 1^2}} = \frac{|2 + 4 + 3 + 3|}{\sqrt{9}} = \frac{12}{3} = 4.$$
- Phương trình mặt cầu $(S)$ là:
  $$(x - 1)^2 + (y + 2)^2 + (z - 3)^2 = 16.$$
- Tiếp điểm $H$ là hình chiếu vuông góc của $I$ lên $(P)$. Đường thẳng $IH$ đi qua $I(1; -2; 3)$ và nhận $\vec{n}_P = (2; -2; 1)$ làm VTCP nên có phương trình tham số:
  $$\begin{cases} x = 1 + 2t \\ y = -2 - 2t \\ z = 3 + t \end{cases} \quad (t \in \mathbb{R}).$$
- Thay tọa độ $H \in IH$ vào phương trình $(P)$:
  $$2(1 + 2t) - 2(-2 - 2t) + (3 + t) + 3 = 0 \Leftrightarrow 9t + 12 = 0 \Leftrightarrow t = -\frac{4}{3}.$$
- Suy ra tọa độ tiếp điểm $H\left(-\dfrac{5}{3};\; \dfrac{2}{3};\; \dfrac{5}{3}\right)$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Đọc nhanh tâm từ PT chính tắc:** $(x - a)^2 + (y - b)^2 + (z - c)^2 = R^2$ có tâm $I(a; b; c)$ (đổi dấu số trong ngoặc) và bán kính $R$ (nhớ lấy căn bậc hai vế phải!).
> - **Đọc nhanh tâm từ PT khai triển:** Hệ số $x, y, z$ chia cho $-2$. Ví dụ $x^2+y^2+z^2 - 4x + 6y - 2z - 2 = 0 \Rightarrow I(2; -3; 1)$.
> - **Cạm bẫy trắc nghiệm:** Phương trình $2x^2 + 2y^2 + 2z^2 - 4x + 8y - 2 = 0$ phải chia cả hai vế cho $2$ trước khi xác định $a, b, c, d$.
> - **Tam giác vuông $IHA$:** Khi mặt phẳng $(P)$ cắt mặt cầu $(S)$ theo đường tròn giao tuyến bán kính $r$, luôn nhớ hệ thức $R^2 = d^2 + r^2$.

---
[⬅ Quay lại danh mục chương](./README.md)
