# 📌 Chủ Đề: Vị Trí Tương Đối Và Góc Trong Không Gian Oxyz

> **Chương trình:** Toán Học 12 (GDPT 2018)  
> **Chương V: Phương Pháp Toạ Độ Trong Không Gian (Oxyz)**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Xét được vị trí tương đối giữa điểm với đường/mặt/cầu, giữa hai mặt phẳng, giữa đường thẳng và mặt phẳng, và giữa hai đường thẳng trong không gian $Oxyz$.
- Nắm vững và áp dụng đúng công thức tính góc giữa hai đường thẳng, góc giữa đường thẳng và mặt phẳng, góc giữa hai mặt phẳng.
- Phân biệt rõ khi nào sử dụng $\cos$ và khi nào sử dụng $\sin$ trong các công thức tính góc.
- Vận dụng linh hoạt để giải các bài toán hình học không gian và bài toán thực tiễn có yếu tố góc, giao điểm.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Vị trí tương đối trong không gian Oxyz
- **Điểm $M(x_0; y_0; z_0)$ với $(P)$, $\Delta$, $(S)$:**
  - $M \in (P) \Leftrightarrow Ax_0 + By_0 + Cz_0 + D = 0$.
  - $M \in \Delta \Leftrightarrow$ tồn tại duy nhất $t \in \mathbb{R}$ thỏa mãn hệ phương trình tham số của $\Delta$.
  - Với mặt cầu $(S)$ tâm $I$, bán kính $R$: $IM < R$ ($M$ nằm trong), $IM = R$ ($M$ thuộc mặt cầu), $IM > R$ ($M$ nằm ngoài).
- **Hai mặt phẳng $(P_1): A_1x + B_1y + C_1z + D_1 = 0$ và $(P_2): A_2x + B_2y + C_2z + D_2 = 0$:**
  - $(P_1)$ cắt $(P_2) \Leftrightarrow \vec{n}_1, \vec{n}_2$ không cùng phương ($[\vec{n}_1, \vec{n}_2] \ne \vec{0}$). Đặc biệt $(P_1) \perp (P_2) \Leftrightarrow \vec{n}_1 \cdot \vec{n}_2 = 0$.
  - $(P_1) \parallel (P_2) \Leftrightarrow \exists k \ne 0: \vec{n}_1 = k\vec{n}_2$ và $D_1 \ne kD_2$.
  - $(P_1) \equiv (P_2) \Leftrightarrow \exists k \ne 0: \vec{n}_1 = k\vec{n}_2$ và $D_1 = kD_2$.
- **Đường thẳng $\Delta$ (qua $M_0$, VTCP $\vec{u}$) và mặt phẳng $(P)$ (VTPT $\vec{n}$):**
  - $\vec{u} \cdot \vec{n} \ne 0 \Leftrightarrow \Delta$ cắt $(P)$ tại duy nhất một điểm. Đặc biệt $\Delta \perp (P) \Leftrightarrow \vec{u}$ cùng phương với $\vec{n}$.
  - $\vec{u} \cdot \vec{n} = 0$ và $M_0 \notin (P) \Leftrightarrow \Delta \parallel (P)$.
  - $\vec{u} \cdot \vec{n} = 0$ và $M_0 \in (P) \Leftrightarrow \Delta \subset (P)$.
- **Hai đường thẳng $\Delta_1$ (qua $M_1$, VTCP $\vec{u}_1$) và $\Delta_2$ (qua $M_2$, VTCP $\vec{u}_2$):**
  - Nếu $\vec{u}_1, \vec{u}_2$ cùng phương: $\Delta_1 \equiv \Delta_2$ (nếu $M_1 \in \Delta_2$) hoặc $\Delta_1 \parallel \Delta_2$ (nếu $M_1 \notin \Delta_2$).
  - Nếu $\vec{u}_1, \vec{u}_2$ không cùng phương: $\Delta_1$ cắt $\Delta_2 \Leftrightarrow [\vec{u}_1, \vec{u}_2] \cdot \overrightarrow{M_1 M_2} = 0$; $\Delta_1, \Delta_2$ chéo nhau $\Leftrightarrow [\vec{u}_1, \vec{u}_2] \cdot \overrightarrow{M_1 M_2} \ne 0$.

### 2. Góc trong không gian Oxyz
Góc giữa hai đường thẳng, góc giữa đường thẳng và mặt phẳng, góc giữa hai mặt phẳng luôn nhận giá trị thuộc đoạn $[0^\circ; 90^\circ]$, do đó giá trị lượng giác ($\cos$ hoặc $\sin$) luôn không âm.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Đối tượng tính góc | Công thức | Vectơ sử dụng & Miền giá trị |
| :--- | :--- | :--- |
| **Hai đường thẳng $\Delta_1, \Delta_2$** | $\cos(\Delta_1, \Delta_2) = \dfrac{\|\vec{u}_1 \cdot \vec{u}_2\|}{\|\vec{u}_1\| \cdot \|\vec{u}_2\|}$ | $\vec{u}_1, \vec{u}_2$ là VTCP; $\; 0^\circ \le (\Delta_1, \Delta_2) \le 90^\circ$ |
| **Đường thẳng $\Delta$ và mặt phẳng $(P)$** | $\sin(\Delta, (P)) = \dfrac{\|\vec{u} \cdot \vec{n}\|}{\|\vec{u}\| \cdot \|\vec{n}\|}$ | $\vec{u}$ là VTCP của $\Delta$, $\vec{n}$ là VTPT của $(P)$; $\; 0^\circ \le (\Delta, (P)) \le 90^\circ$ |
| **Hai mặt phẳng $(P_1), (P_2)$** | $\cos((P_1), (P_2)) = \dfrac{\|\vec{n}_1 \cdot \vec{n}_2\|}{\|\vec{n}_1\| \cdot \|\vec{n}_2\|}$ | $\vec{n}_1, \vec{n}_2$ là VTPT; $\; 0^\circ \le ((P_1), (P_2)) \le 90^\circ$ |
| **Điều kiện đồng phẳng / cắt nhau** | $[\vec{u}_1, \vec{u}_2] \cdot \overrightarrow{M_1 M_2} = 0$ | Với $\vec{u}_1, \vec{u}_2$ không cùng phương |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Xét vị trí tương đối hai đường thẳng d1, d2"] --> B{"Kiểm tra u1, u2 cùng phương?"}
    B -- "Có" --> C{"M1 thuộc d2?"}
    C -- "Có" --> D["d1 trùng d2"]
    C -- "Không" --> E["d1 song song d2"]
    B -- "Không" --> F["Tính tích hỗn tạp T = [u1, u2] . M1M2"]
    F --> G{"T = 0?"}
    G -- "Có" --> H["d1 cắt d2"]
    G -- "Không" --> I["d1 và d2 chéo nhau"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" fill="#e2e8f0" font-size="14" font-weight="bold" text-anchor="middle">GÓC PHI GIỮA ĐƯỜNG THẲNG DELTA VÀ MẶT PHẲNG (P)</text>
  <!-- Mặt phẳng (P) -->
  <polygon points="75,215 185,155 465,155 355,215" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/>
  <text x="105" y="203" fill="#38bdf8" font-size="13" font-weight="bold">(P)</text>
  <!-- Giao điểm I -->
  <circle cx="230" cy="185" r="4" fill="#e2e8f0"/>
  <text x="215" y="198" fill="#e2e8f0" font-size="12" font-weight="bold">I</text>
  <!-- Đường thẳng Delta -->
  <line x1="175" y1="220" x2="365" y2="95" stroke="#22c55e" stroke-width="2.5"/>
  <text x="372" y="96" fill="#22c55e" font-size="13" font-weight="bold">Delta (VTCP u)</text>
  <!-- Hình chiếu Delta' trên (P) -->
  <line x1="230" y1="185" x2="345" y2="185" stroke="#94a3b8" stroke-width="2" stroke-dasharray="5,4"/>
  <!-- Đường vuông góc -->
  <line x1="345" y1="108" x2="345" y2="185" stroke="#94a3b8" stroke-width="1.5" stroke-dasharray="3,3"/>
  <polyline points="335,185 335,175 345,175" fill="none" stroke="#94a3b8" stroke-width="1.2"/>
  <!-- Pháp tuyến n tại I -->
  <line x1="230" y1="185" x2="230" y2="75" stroke="#ef4444" stroke-width="2.5"/>
  <polygon points="230,67 225,79 235,79" fill="#ef4444"/>
  <polyline points="230,173 242,173 242,185" fill="none" stroke="#94a3b8" stroke-width="1.2"/>
  <text x="165" y="88" fill="#ef4444" font-size="13" font-weight="bold">VTPT n</text>
  <!-- Cung góc phi và góc (90 - phi) -->
  <path d="M 275,185 A 45,45 0 0,0 267,161" fill="none" stroke="#f59e0b" stroke-width="2"/>
  <text x="283" y="176" fill="#f59e0b" font-size="12" font-weight="bold">phi</text>
  <path d="M 230,138 A 47,47 0 0,1 268,160" fill="none" stroke="#cbd5e1" stroke-width="1.5"/>
  <text x="236" y="128" fill="#cbd5e1" font-size="11">90° - phi</text>
  <!-- Ghi chú -->
  <text x="270" y="252" fill="#f59e0b" font-size="12" text-anchor="middle">sin(phi) = cos(90° - phi) = |u . n| / (|u|.|n|)</text>
</svg>
<br><em>Hình 1: Mối liên hệ giữa góc phi = (Delta, (P)) và góc giữa hai vectơ u, n.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Xét vị trí tương đối giữa đường thẳng và mặt phẳng; giữa hai đường thẳng
- **Đường thẳng $\Delta$ và mặt phẳng $(P)$:** Thay phương trình tham số của $\Delta$ vào $(P)$ được phương trình bậc nhất theo $t$: $at + b = 0$.
  - $a \ne 0$: Có 1 nghiệm duy nhất $\Rightarrow$ cắt nhau tại 1 điểm.
  - $a = 0, b \ne 0$: Vô nghiệm $\Rightarrow \Delta \parallel (P)$.
  - $a = 0, b = 0$: Vô số nghiệm $\Rightarrow \Delta \subset (P)$.
- **Hai đường thẳng $\Delta_1, \Delta_2$:** Dùng sơ đồ so sánh VTCP $\vec{u}_1, \vec{u}_2$ và tích hỗn tạp $[\vec{u}_1, \vec{u}_2] \cdot \overrightarrow{M_1 M_2}$ (hoặc giải hệ 2 ẩn $t, s$ từ điều kiện tọa độ bằng nhau).

### Dạng 2: Tính góc trong không gian $Oxyz$
- **Bước 1:** Xác định đúng cặp vectơ đặc trưng (VTCP cho đường thẳng, VTPT cho mặt phẳng).
- **Bước 2:** Lựa chọn đúng hàm lượng giác: hai đối tượng **cùng loại** (đường–đường hoặc mặt–mặt) dùng $\cos$; hai đối tượng **khác loại** (đường–mặt) dùng $\sin$.
- **Bước 3:** Lấy trị tuyệt đối ở tử số và suy ra góc nhọn hoặc $0^\circ, 90^\circ$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Trong không gian $Oxyz$, xét vị trí tương đối và tính góc giữa đường thẳng $d: \dfrac{x - 1}{1} = \dfrac{y + 2}{2} = \dfrac{z}{-2}$ và mặt phẳng $(P): 2x + y - 2z + 5 = 0$.

**Lời giải:**
- Đường thẳng $d$ có VTCP $\vec{u} = (1; 2; -2)$ với $|\vec{u}| = \sqrt{1^2 + 2^2 + (-2)^2} = 3$.
- Mặt phẳng $(P)$ có VTPT $\vec{n} = (2; 1; -2)$ với $|\vec{n}| = \sqrt{2^2 + 1^2 + (-2)^2} = 3$.
- Ta có $\vec{u} \cdot \vec{n} = 1\cdot 2 + 2\cdot 1 + (-2)\cdot(-2) = 2 + 2 + 4 = 8 \ne 0$, suy ra $d$ **cắt** $(P)$.
- Gọi $\varphi = (d, (P))$. Ta có:
  $$\sin \varphi = \frac{|\vec{u} \cdot \vec{n}|}{|\vec{u}| \cdot |\vec{n}|} = \frac{|8|}{3 \cdot 3} = \frac{8}{9} \Rightarrow \varphi = \arcsin\left(\frac{8}{9}\right) \approx 62,73^\circ.$$

### Ví dụ 2 (Vận dụng)
Trong không gian $Oxyz$, cho hai đường thẳng $d_1: \begin{cases} x = 1 + t \\ y = -1 + 2t \\ z = 2 - t \end{cases}$ và $d_2: \dfrac{x - 2}{2} = \dfrac{y - 1}{-1} = \dfrac{z - 1}{1}$. Xác định vị trí tương đối giữa $d_1, d_2$ và tính góc giữa chúng.

**Lời giải:**
- $d_1$ đi qua $M_1(1; -1; 2)$, có VTCP $\vec{u}_1 = (1; 2; -1)$.
- $d_2$ đi qua $M_2(2; 1; 1)$, có VTCP $\vec{u}_2 = (2; -1; 1)$.
- Vì $\dfrac{1}{2} \ne \dfrac{2}{-1}$ nên $\vec{u}_1, \vec{u}_2$ không cùng phương ($d_1$ và $d_2$ cắt nhau hoặc chéo nhau).
- Ta có $[\vec{u}_1, \vec{u}_2] = (2\cdot 1 - (-1)(-1);\; (-1)\cdot 2 - 1\cdot 1;\; 1(-1) - 2\cdot 2) = (1; -3; -5)$ và $\overrightarrow{M_1 M_2} = (1; 2; -1)$.
- Tích hỗn tạp: $[\vec{u}_1, \vec{u}_2] \cdot \overrightarrow{M_1 M_2} = 1\cdot 1 + (-3)\cdot 2 + (-5)(-1) = 1 - 6 + 5 = 0$.
- Vậy $d_1$ và $d_2$ **cắt nhau** (tại giao điểm $M_2(2; 1; 1)$ ứng với $t = 1$).
- Góc giữa hai đường thẳng $d_1$ và $d_2$ là:
  $$\cos(d_1, d_2) = \frac{|\vec{u}_1 \cdot \vec{u}_2|}{|\vec{u}_1| \cdot |\vec{u}_2|} = \frac{|1\cdot 2 + 2\cdot(-1) + (-1)\cdot 1|}{\sqrt{1^2 + 2^2 + (-1)^2} \cdot \sqrt{2^2 + (-1)^2 + 1^2}} = \frac{|-1|}{\sqrt{6}\cdot \sqrt{6}} = \frac{1}{6}.$$
  Suy ra $(d_1, d_2) = \arccos\left(\dfrac{1}{6}\right) \approx 80,41^\circ$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Mẹo nhớ $\sin$ hay $\cos$:** **"Cùng loại dùng $\cos$ – Khác loại dùng $\sin$"** (Đường–Đường và Mặt–Mặt dùng $\cos$; Đường–Mặt dùng $\sin$).
> - **Luôn có trị tuyệt đối:** Góc hình học giữa hai đường, đường–mặt, mặt–mặt không vượt quá $90^\circ$ nên tử số luôn đặt trong dấu $| \cdot |$.
> - **Lỗi sai kinh điển:** Dùng công thức $\cos$ cho góc giữa đường thẳng và mặt phẳng (thực chất là góc phụ $90^\circ - \varphi$ giữa $\vec{u}$ và $\vec{n}$).
> - **Kiểm tra vuông góc nhanh:** Hai đường vuông góc $\Leftrightarrow \vec{u}_1 \cdot \vec{u}_2 = 0$; hai mặt vuông góc $\Leftrightarrow \vec{n}_1 \cdot \vec{n}_2 = 0$; đường vuông góc mặt $\Leftrightarrow \vec{u}$ cùng phương $\vec{n}$.

---
[⬅ Quay lại danh mục chương](./README.md)
