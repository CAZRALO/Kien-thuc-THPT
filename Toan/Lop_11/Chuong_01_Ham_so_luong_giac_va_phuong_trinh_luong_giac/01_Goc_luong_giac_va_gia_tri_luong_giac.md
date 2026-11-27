# 📌 Chủ Đề: Góc Lượng Giác và Giá Trị Lượng Giác

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương I: Hàm Số Lượng Giác và Phương Trình Lượng Giác**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nhận biết khái niệm góc lượng giác, số đo góc lượng giác (theo độ và radian) và quy đổi thành thạo giữa hai đơn vị.
- Biểu diễn được góc lượng giác trên đường tròn lượng giác và xác định độ dài cung tròn $l = R\alpha$.
- Hiểu định nghĩa các giá trị lượng giác ($\sin\alpha, \cos\alpha, \tan\alpha, \cot\alpha$), xét được dấu trên 4 góc phần tư.
- Vận dụng các hệ thức lượng giác cơ bản và quan hệ giữa các góc liên quan đặc biệt để tính toán và rút gọn biểu thức.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Góc lượng giác và đơn vị radian
- **Góc lượng giác:** Trên mặt phẳng, cho hai tia $Ou, Ov$. Nếu tia $Om$ quay quanh gốc $O$ từ vị trí $Ou$ đến vị trí $Ov$ (ngược chiều kim đồng hồ là chiều dương, cùng chiều kim đồng hồ là chiều âm), ta được một **góc lượng giác** kí hiệu $(Ou, Ov)$.
- **Số đo góc lượng giác:** Nếu một góc lượng giác $(Ou, Ov)$ có số đo là $\alpha$ (radian) hoặc $a^\circ$ (độ), thì mọi góc lượng giác có cùng tia đầu $Ou$ và tia cuối $Ov$ đều có dạng:
  $$\text{sđ}(Ou, Ov) = \alpha + k2\pi \quad (k \in \mathbb{Z}) \qquad \text{hoặc} \qquad \text{sđ}(Ou, Ov) = a^\circ + k360^\circ \quad (k \in \mathbb{Z})$$
- **Đơn vị radian (rad):** Trên đường tròn tùy ý bán kính $R$, cung có độ dài bằng $R$ được gọi là cung có số đo $1\text{ rad}$.
  $$\pi \text{ rad} = 180^\circ \implies 1\text{ rad} = \left(\frac{180}{\pi}\right)^\circ \approx 57{,}3^\circ; \qquad 1^\circ = \frac{\pi}{180}\text{ rad}$$

### 2. Đường tròn lượng giác và giá trị lượng giác
- **Đường tròn lượng giác** là đường tròn tâm $O(0; 0)$, bán kính $R = 1$, lấy điểm $A(1; 0)$ làm điểm gốc và quy ước chiều ngược kim đồng hồ là chiều dương.
- Với mỗi góc lượng giác $\alpha$, xác định duy nhất điểm $M(x_M; y_M)$ trên đường tròn lượng giác sao cho $\text{sđ}(OA, OM) = \alpha$. Khi đó:
  - Hoành độ $x_M = \cos\alpha$; tung độ $y_M = \sin\alpha$.
  - $\tan\alpha = \frac{\sin\alpha}{\cos\alpha}$ (với $\cos\alpha \neq 0$, tức $\alpha \neq \frac{\pi}{2} + k\pi$).
  - $\cot\alpha = \frac{\cos\alpha}{\sin\alpha}$ (với $\sin\alpha \neq 0$, tức $\alpha \neq k\pi$).

### 3. Bảng dấu giá trị lượng giác theo 4 góc phần tư
| Góc phần tư | Khoảng góc $\alpha$ (trên $[0; 2\pi)$) | $\sin\alpha$ | $\cos\alpha$ | $\tan\alpha$ | $\cot\alpha$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **I** | $\left(0; \frac{\pi}{2}\right)$ | $+$ | $+$ | $+$ | $+$ |
| **II** | $\left(\frac{\pi}{2}; \pi\right)$ | $+$ | $-$ | $-$ | $-$ |
| **III** | $\left(\pi; \frac{3\pi}{2}\right)$ | $-$ | $-$ | $+$ | $+$ |
| **IV** | $\left(\frac{3\pi}{2}; 2\pi\right)$ | $-$ | $+$ | $-$ | $-$ |

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

### 1. Quy đổi đơn vị và độ dài cung tròn
$$\alpha\text{ (rad)} = \frac{a^\circ \cdot \pi}{180^\circ}, \qquad a^\circ = \frac{\alpha \cdot 180^\circ}{\pi}, \qquad l = R \cdot |\alpha| \quad (\alpha\text{ tính bằng rad})$$
Trong đó: $l$ là độ dài cung tròn, $R$ là bán kính đường tròn, $\alpha$ là số đo góc ở tâm chắn cung (rad).

### 2. Hệ thức lượng giác cơ bản
$$\sin^2\alpha + \cos^2\alpha = 1 \qquad\qquad -1 \le \sin\alpha \le 1, \quad -1 \le \cos\alpha \le 1$$
$$1 + \tan^2\alpha = \frac{1}{\cos^2\alpha} \ \left(\alpha \neq \frac{\pi}{2} + k\pi\right), \qquad 1 + \cot^2\alpha = \frac{1}{\sin^2\alpha} \ \left(\alpha \neq k\pi\right), \qquad \tan\alpha \cdot \cot\alpha = 1 \ \left(\alpha \neq k\frac{\pi}{2}\right)$$

### 3. Giá trị lượng giác của các góc liên quan đặc biệt
| Quan hệ | Góc đối ($-\alpha$) | Góc bù ($\pi - \alpha$) | Góc phụ ($\frac{\pi}{2} - \alpha$) | Hơn kém $\pi$ ($\alpha + \pi$) | Hơn kém $\frac{\pi}{2}$ ($\alpha + \frac{\pi}{2}$) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| $\sin$ | $-\sin\alpha$ | $\sin\alpha$ | $\cos\alpha$ | $-\sin\alpha$ | $\cos\alpha$ |
| $\cos$ | $\cos\alpha$ | $-\cos\alpha$ | $\sin\alpha$ | $-\cos\alpha$ | $-\sin\alpha$ |
| $\tan$ | $-\tan\alpha$ | $-\tan\alpha$ | $\cot\alpha$ | $\tan\alpha$ | $-\cot\alpha$ |
| $\cot$ | $-\cot\alpha$ | $-\cot\alpha$ | $\tan\alpha$ | $\cot\alpha$ | $-\tan\alpha$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Góc lượng giác (Ou, Ov)"] --> B["Đơn vị đo: Độ và Radian"]
    A --> C["Biểu diễn trên Đường tròn lượng giác (R = 1)"]
    B --> B1["Đổi đơn vị: pi rad = 180 độ"]
    B --> B2["Độ dài cung: l = R.alpha"]
    C --> D["Giá trị lượng giác: cos alpha = xM, sin alpha = yM"]
    D --> E["Dấu theo 4 góc phần tư"]
    D --> F["Hệ thức cơ bản: sin^2 + cos^2 = 1"]
    D --> G["Cung liên quan: Đối, Bù, Phụ, Hơn kém pi"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="24" fill="#f8fafc" font-size="14" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">ĐƯỜNG TRÒN LƯỢNG GIÁC &amp; DẤU GIÁ TRỊ LƯỢNG GIÁC</text>
  <!-- Left: Unit Circle -->
  <line x1="55" y1="150" x2="275" y2="150" stroke="#64748b" stroke-width="1.5"/>
  <line x1="165" y1="45" x2="165" y2="255" stroke="#64748b" stroke-width="1.5"/>
  <polygon points="275,150 267,146 267,154" fill="#64748b"/>
  <polygon points="165,45 161,53 169,53" fill="#64748b"/>
  <circle cx="165" cy="150" r="85" fill="none" stroke="#38bdf8" stroke-width="2"/>
  <!-- Point M at 37 deg -->
  <line x1="165" y1="150" x2="233" y2="99" stroke="#f59e0b" stroke-width="2.2"/>
  <line x1="233" y1="99" x2="233" y2="150" stroke="#22c55e" stroke-width="1.8" stroke-dasharray="4,3"/>
  <line x1="233" y1="99" x2="165" y2="99" stroke="#ef4444" stroke-width="1.8" stroke-dasharray="4,3"/>
  <path d="M 193 150 A 28 28 0 0 0 187 133" fill="none" stroke="#f59e0b" stroke-width="2"/>
  <circle cx="233" cy="99" r="4.5" fill="#f59e0b"/>
  <circle cx="250" cy="150" r="3.5" fill="#38bdf8"/>
  <text x="242" y="94" fill="#f59e0b" font-size="12" font-weight="bold" font-family="Arial">M(cos α; sin α)</text>
  <text x="256" y="164" fill="#38bdf8" font-size="11" font-family="Arial">A(1;0)</text>
  <text x="197" y="143" fill="#f59e0b" font-size="12" font-family="Arial">α</text>
  <text x="233" y="164" fill="#22c55e" font-size="11" text-anchor="middle" font-family="Arial">cos α</text>
  <text x="142" y="103" fill="#ef4444" font-size="11" text-anchor="middle" font-family="Arial">sin α</text>
  <text x="282" y="154" fill="#94a3b8" font-size="11" font-family="Arial">x</text>
  <text x="172" y="52" fill="#94a3b8" font-size="11" font-family="Arial">y</text>
  <text x="155" y="164" fill="#94a3b8" font-size="11" font-family="Arial">O</text>
  <!-- Right: Quadrant Sign Box -->
  <rect x="315" y="48" width="200" height="205" rx="8" fill="#1e293b" stroke="#334155" stroke-width="1.5"/>
  <line x1="415" y1="48" x2="415" y2="253" stroke="#475569" stroke-width="1.2"/>
  <line x1="315" y1="150" x2="515" y2="150" stroke="#475569" stroke-width="1.2"/>
  <!-- Q2 -->
  <text x="365" y="72" fill="#38bdf8" font-size="12" font-weight="bold" text-anchor="middle" font-family="Arial">Phần tư II</text>
  <text x="365" y="95" fill="#22c55e" font-size="11" text-anchor="middle" font-family="Arial">sin &gt; 0</text>
  <text x="365" y="113" fill="#ef4444" font-size="11" text-anchor="middle" font-family="Arial">cos &lt; 0</text>
  <text x="365" y="131" fill="#ef4444" font-size="11" text-anchor="middle" font-family="Arial">tan, cot &lt; 0</text>
  <!-- Q1 -->
  <text x="465" y="72" fill="#38bdf8" font-size="12" font-weight="bold" text-anchor="middle" font-family="Arial">Phần tư I</text>
  <text x="465" y="95" fill="#22c55e" font-size="11" text-anchor="middle" font-family="Arial">sin &gt; 0</text>
  <text x="465" y="113" fill="#22c55e" font-size="11" text-anchor="middle" font-family="Arial">cos &gt; 0</text>
  <text x="465" y="131" fill="#22c55e" font-size="11" text-anchor="middle" font-family="Arial">tan, cot &gt; 0</text>
  <!-- Q3 -->
  <text x="365" y="174" fill="#38bdf8" font-size="12" font-weight="bold" text-anchor="middle" font-family="Arial">Phần tư III</text>
  <text x="365" y="197" fill="#ef4444" font-size="11" text-anchor="middle" font-family="Arial">sin &lt; 0</text>
  <text x="365" y="215" fill="#ef4444" font-size="11" text-anchor="middle" font-family="Arial">cos &lt; 0</text>
  <text x="365" y="233" fill="#22c55e" font-size="11" text-anchor="middle" font-family="Arial">tan, cot &gt; 0</text>
  <!-- Q4 -->
  <text x="465" y="174" fill="#38bdf8" font-size="12" font-weight="bold" text-anchor="middle" font-family="Arial">Phần tư IV</text>
  <text x="465" y="197" fill="#ef4444" font-size="11" text-anchor="middle" font-family="Arial">sin &lt; 0</text>
  <text x="465" y="215" fill="#22c55e" font-size="11" text-anchor="middle" font-family="Arial">cos &gt; 0</text>
  <text x="465" y="233" fill="#ef4444" font-size="11" text-anchor="middle" font-family="Arial">tan, cot &lt; 0</text>
</svg>
<br><em>Hình 1.1: Minh họa đường tròn lượng giác và bảng dấu của 4 giá trị lượng giác trên các góc phần tư.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

- **Dạng 1: Đổi đơn vị góc và tính độ dài cung tròn**
  - **Bước 1:** Áp dụng công thức $\alpha = \frac{a^\circ\cdot\pi}{180^\circ}$ (độ sang rad) hoặc $a^\circ = \frac{\alpha\cdot 180^\circ}{\pi}$ (rad sang độ).
  - **Bước 2:** Đưa số đo góc về dạng $\alpha_0 + k2\pi$ với $\alpha_0 \in [0; 2\pi)$ để xác định góc phần tư của điểm biểu diễn trên đường tròn lượng giác.
  - **Bước 3:** Tính độ dài cung tròn bằng $l = R|\alpha|$ (bắt buộc đổi $\alpha$ về radian trước khi nhân).

- **Dạng 2: Biết một giá trị lượng giác, tính các giá trị lượng giác còn lại**
  - **Bước 1:** Dựa vào miền giá trị của góc $\alpha$ để xác định góc phần tư, từ đó suy ra dấu của $\sin\alpha, \cos\alpha, \tan\alpha, \cot\alpha$.
  - **Bước 2:** Sử dụng $\sin^2\alpha + \cos^2\alpha = 1$ (nếu biết $\sin$ hoặc $\cos$) hoặc $1+\tan^2\alpha = \frac{1}{\cos^2\alpha}$ (nếu biết $\tan$), lấy đúng dấu theo Bước 1.
  - **Bước 3:** Dùng $\tan\alpha = \frac{\sin\alpha}{\cos\alpha}$ và $\cot\alpha = \frac{1}{\tan\alpha}$ để suy ra các giá trị còn lại.

- **Dạng 3: Rút gọn và tính giá trị biểu thức lượng giác đẳng cấp theo $\tan\alpha$ hoặc $\cot\alpha$**
  - **Bước 1:** Dùng công thức các góc liên quan đặc biệt để đưa mọi góc về cùng một góc $\alpha$.
  - **Bước 2:** Khi biểu thức có dạng phân thức thuần nhất bậc 1 hoặc bậc 2 đối với $\sin\alpha, \cos\alpha$, chia cả tử và mẫu cho $\cos\alpha$ (hoặc $\cos^2\alpha$) để đưa về $\tan\alpha$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Cho góc $\alpha$ thỏa mãn $\sin\alpha = \frac{3}{5}$ và $\frac{\pi}{2} < \alpha < \pi$. Tính $\cos\alpha, \tan\alpha, \cot\alpha$.

**Lời giải:**
- Vì $\frac{\pi}{2} < \alpha < \pi$ nên điểm biểu diễn góc $\alpha$ nằm ở **góc phần tư thứ II**, do đó $\cos\alpha < 0$.
- Áp dụng hệ thức $\sin^2\alpha + \cos^2\alpha = 1$, ta có:
  $$\cos^2\alpha = 1 - \sin^2\alpha = 1 - \left(\frac{3}{5}\right)^2 = 1 - \frac{9}{25} = \frac{16}{25}$$
- Vì $\cos\alpha < 0$ nên $\cos\alpha = -\frac{4}{5}$.
- Suy ra:
  $$\tan\alpha = \frac{\sin\alpha}{\cos\alpha} = \frac{3/5}{-4/5} = -\frac{3}{4}; \qquad \cot\alpha = \frac{1}{\tan\alpha} = -\frac{4}{3}.$$

### Ví dụ 2 (Vận dụng)
Cho $\tan\alpha = 2$. Tính giá trị của hai biểu thức sau:
$$P = \frac{3\sin\alpha - 2\cos\alpha}{\sin\alpha + 4\cos\alpha} \qquad \text{và} \qquad Q = \frac{\sin^2\alpha + \sin\alpha\cos\alpha}{2\cos^2\alpha - \sin^2\alpha}$$

**Lời giải:**
- Vì $\tan\alpha = 2$ xác định nên $\cos\alpha \neq 0$.
- Chia cả tử và mẫu của $P$ cho $\cos\alpha$:
  $$P = \frac{3\frac{\sin\alpha}{\cos\alpha} - 2}{\frac{\sin\alpha}{\cos\alpha} + 4} = \frac{3\tan\alpha - 2}{\tan\alpha + 4} = \frac{3\cdot 2 - 2}{2 + 4} = \frac{4}{6} = \frac{2}{3}.$$
- Chia cả tử và mẫu của $Q$ cho $\cos^2\alpha$:
  $$Q = \frac{\frac{\sin^2\alpha}{\cos^2\alpha} + \frac{\sin\alpha}{\cos\alpha}}{2 - \frac{\sin^2\alpha}{\cos^2\alpha}} = \frac{\tan^2\alpha + \tan\alpha}{2 - \tan^2\alpha} = \frac{2^2 + 2}{2 - 2^2} = \frac{6}{-2} = -3.$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo nhớ siêu tốc:**
> - **Dấu giá trị lượng giác:** *"Nhất cả, Nhì sin, Tam tan (cot), Tứ cos"* (Góc phần tư I tất cả dương; II chỉ $\sin$ dương; III chỉ $\tan, \cot$ dương; IV chỉ $\cos$ dương).
> - **Góc liên quan đặc biệt:** *"Cos đối, Sin bù, Phụ chéo, Khác pi tan cot"*.
> - **Sai lầm cần tránh:** Quên xét dấu của $\cos\alpha$ hoặc $\sin\alpha$ khi khai căn từ $\sin^2\alpha + \cos^2\alpha = 1$; dùng công thức $l = R\alpha$ nhưng quên đổi góc $\alpha$ từ độ sang radian.

---
[⬅ Quay lại danh mục chương](./README.md)
