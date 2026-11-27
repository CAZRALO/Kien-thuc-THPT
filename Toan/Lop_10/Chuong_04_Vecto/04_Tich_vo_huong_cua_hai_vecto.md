# 📌 Chủ Đề: Tích Vô Hướng của Hai Vectơ

> **Chương trình:** Toán Học 10 (GDPT 2018)  
> **Chương IV: Vectơ và Các Phép Toán**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Hiểu định nghĩa góc giữa hai vectơ và định nghĩa tích vô hướng của hai vectơ.
- Nắm vững tính chất, điều kiện vuông góc và biểu thức toạ độ của tích vô hướng trong hệ trục $Oxy$.
- Vận dụng tích vô hướng để tính độ dài đoạn thẳng, tính góc giữa hai vectơ, chứng minh hai đường thẳng vuông góc và giải bài toán thực tế về công cơ học.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Góc giữa hai vectơ
- Cho hai vectơ $\vec{a}$ và $\vec{b}$ đều khác $\vec{0}$. Từ một điểm $O$ bất kì, vẽ $\vec{OA} = \vec{a}$ và $\vec{OB} = \vec{b}$.
- Góc $\widehat{AOB}$ với số đo từ $0^\circ$ đến $180^\circ$ được gọi là **góc giữa hai vectơ** $\vec{a}$ và $\vec{b}$, kí hiệu là $(\vec{a}, \vec{b})$.
- **Các trường hợp đặc biệt:**
  - $(\vec{a}, \vec{b}) = 0^\circ$ khi $\vec{a}$ và $\vec{b}$ cùng hướng.
  - $(\vec{a}, \vec{b}) = 180^\circ$ khi $\vec{a}$ và $\vec{b}$ ngược hướng.
  - $(\vec{a}, \vec{b}) = 90^\circ$ khi $\vec{a}$ và $\vec{b}$ vuông góc, kí hiệu $\vec{a} \perp \vec{b}$.

### 2. Định nghĩa và tính chất của tích vô hướng
- **Định nghĩa:** Tích vô hướng của hai vectơ $\vec{a}$ và $\vec{b}$ (đều khác $\vec{0}$) là một **số thực**, kí hiệu $\vec{a} \cdot \vec{b}$, được xác định bởi công thức:
  $$\vec{a} \cdot \vec{b} = |\vec{a}| \cdot |\vec{b}| \cdot \cos(\vec{a}, \vec{b})$$
  Nếu $\vec{a} = \vec{0}$ hoặc $\vec{b} = \vec{0}$ thì quy ước $\vec{a} \cdot \vec{b} = 0$.
- **Tính chất:** Với ba vectơ $\vec{a}, \vec{b}, \vec{c}$ bất kì và mọi số thực $k$:
  - Giao hoán: $\vec{a} \cdot \vec{b} = \vec{b} \cdot \vec{a}$.
  - Phân phối: $\vec{a} \cdot (\vec{b} + \vec{c}) = \vec{a} \cdot \vec{b} + \vec{a} \cdot \vec{c}$.
  - Kết hợp với số thực: $(k\vec{a}) \cdot \vec{b} = k(\vec{a} \cdot \vec{b}) = \vec{a} \cdot (k\vec{b})$.
  - Bình phương vô hướng: $\vec{a}^2 = \vec{a} \cdot \vec{a} = |\vec{a}|^2$.
- **Điều kiện vuông góc:** Với hai vectơ $\vec{a}, \vec{b}$ khác $\vec{0}$: $\quad \vec{a} \perp \vec{b} \iff \vec{a} \cdot \vec{b} = 0$.

### 3. Biểu thức toạ độ của tích vô hướng (hệ trục $Oxy$)
- Trong mặt phẳng toạ độ $Oxy$, cho $\vec{a} = (x_1; y_1)$ và $\vec{b} = (x_2; y_2)$. Khi đó:
  $$\vec{a} \cdot \vec{b} = x_1x_2 + y_1y_2$$
- **Ứng dụng thực tế (Vật lí):** Công $A$ (đơn vị: $\text{J}$) sinh bởi lực $\vec{F}$ không đổi làm vật dịch chuyển một vectơ $\vec{d}$ là $A = \vec{F} \cdot \vec{d} = |\vec{F}| \cdot |\vec{d}| \cdot \cos(\vec{F}, \vec{d})$.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Nội Dung | Công Thức Chuẩn | Giải Thích Kí Hiệu |
|:---|:---|:---|
| **Tích vô hướng (hình học)** | $\vec{a} \cdot \vec{b} = \vert \vec{a}\vert  \cdot \vert \vec{b}\vert  \cdot \cos(\vec{a}, \vec{b})$ | $0^\circ \le (\vec{a}, \vec{b}) \le 180^\circ$ |
| **Bình phương vô hướng** | $\vec{a}^2 = \vert \vec{a}\vert ^2 \iff \vert \vec{a}\vert  = \sqrt{\vec{a}^2}$ | Dùng để tính độ dài vectơ tổng/hiệu |
| **Hằng đẳng thức vectơ** | $(\vec{a} \pm \vec{b})^2 = \vert \vec{a}\vert ^2 \pm 2\vec{a} \cdot \vec{b} + \vert \vec{b}\vert ^2$ | $(\vec{a} + \vec{b})(\vec{a} - \vec{b}) = \vert \vec{a}\vert ^2 - \vert \vec{b}\vert ^2$ |
| **Biểu thức toạ độ** | $\vec{a} \cdot \vec{b} = x_1x_2 + y_1y_2$ | Với $\vec{a} = (x_1; y_1)$, $\vec{b} = (x_2; y_2)$ |
| **Điều kiện vuông góc** | $\vec{a} \perp \vec{b} \iff x_1x_2 + y_1y_2 = 0$ | Áp dụng cho hai vectơ khác $\vec{0}$ |
| **Cosin góc giữa hai vectơ** | $\cos(\vec{a}, \vec{b}) = \dfrac{\vec{a} \cdot \vec{b}}{\vert \vec{a}\vert  \cdot \vert \vec{b}\vert } = \dfrac{x_1x_2 + y_1y_2}{\sqrt{x_1^2 + y_1^2}\sqrt{x_2^2 + y_2^2}}$ | Mẫu số luôn dương với $\vec{a}, \vec{b} \ne \vec{0}$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Tích vô hướng của hai vectơ: a . b"] --> B["Dạng hình học: |a||b|cos(a, b)"]
    A --> C["Dạng toạ độ Oxy: x1.x2 + y1.y2"]
    B --> D["Ứng dụng trọng tâm"]
    C --> D
    D --> D1["Tính góc: cos(a, b) = (a . b) / (|a||b|)"]
    D --> D2["Chứng minh vuông góc: a . b = 0"]
    D --> D3["Tính độ dài: |u| = căn(u^2)"]
    D --> D4["Công cơ học: A = F . d"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="dot-blue" viewBox="0 0 10 10" refX="7" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#38bdf8"/>
    </marker>
    <marker id="dot-green" viewBox="0 0 10 10" refX="7" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#22c55e"/>
    </marker>
  </defs>

  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>

  <!-- Bên trái: Góc và hình chiếu -->
  <text x="145" y="28" fill="#38bdf8" font-size="14" font-weight="bold" text-anchor="middle">Góc Giữa Hai Vectơ Chung Gốc</text>
  <path d="M 95 205 A 45 45 0 0 0 76 168" fill="none" stroke="#f59e0b" stroke-width="2"/>
  <text x="103" y="180" fill="#f59e0b" font-size="13" font-weight="bold">α</text>
  <line x1="165" y1="85" x2="165" y2="205" stroke="#64748b" stroke-width="1.5" stroke-dasharray="4,4"/>
  <polyline points="157,205 157,197 165,197" fill="none" stroke="#64748b" stroke-width="1.2"/>
  <line x1="50" y1="205" x2="245" y2="205" stroke="#38bdf8" stroke-width="2.5" marker-end="url(#dot-blue)"/>
  <line x1="50" y1="205" x2="165" y2="85" stroke="#22c55e" stroke-width="2.5" marker-end="url(#dot-green)"/>
  <line x1="50" y1="216" x2="165" y2="216" stroke="#f59e0b" stroke-width="2"/>
  <text x="108" y="234" fill="#f59e0b" font-size="11" text-anchor="middle">|b| cos α</text>
  <text x="36" y="210" fill="#f8fafc" font-size="13" font-weight="bold">O</text>
  <text x="252" y="210" fill="#f8fafc" font-size="13" font-weight="bold">A</text>
  <text x="170" y="80" fill="#f8fafc" font-size="13" font-weight="bold">B</text>
  <text x="210" y="195" fill="#38bdf8" font-size="12" font-weight="bold">a</text>
  <text x="95" y="135" fill="#22c55e" font-size="12" font-weight="bold">b</text>
  <text x="145" y="258" fill="#94a3b8" font-size="11" text-anchor="middle">a · b = |a| · |b| · cos α</text>
  <line x1="280" y1="20" x2="280" y2="260" stroke="#334155" stroke-width="1.5" stroke-dasharray="5,5"/>
  <!-- Bên phải: Bảng dấu tích vô hướng -->
  <text x="410" y="28" fill="#22c55e" font-size="14" font-weight="bold" text-anchor="middle">Dấu Của Tích Vô Hướng</text>
  <rect x="300" y="55" width="220" height="50" rx="8" fill="#1e293b" stroke="#22c55e" stroke-width="1.5"/>
  <text x="410" y="76" fill="#22c55e" font-size="12" font-weight="bold" text-anchor="middle">0° ≤ α &lt; 90° (Góc nhọn)</text>
  <text x="410" y="95" fill="#f8fafc" font-size="12" text-anchor="middle">cos α &gt; 0  ⇒  a · b &gt; 0</text>
  <rect x="300" y="120" width="220" height="50" rx="8" fill="#1e293b" stroke="#f59e0b" stroke-width="1.5"/>
  <text x="410" y="141" fill="#f59e0b" font-size="12" font-weight="bold" text-anchor="middle">α = 90° (Vuông góc)</text>
  <text x="410" y="160" fill="#f8fafc" font-size="12" text-anchor="middle">cos α = 0  ⇒  a · b = 0</text>
  <rect x="300" y="185" width="220" height="50" rx="8" fill="#1e293b" stroke="#ef4444" stroke-width="1.5"/>
  <text x="410" y="206" fill="#ef4444" font-size="12" font-weight="bold" text-anchor="middle">90° &lt; α ≤ 180° (Góc tù)</text>
  <text x="410" y="225" fill="#f8fafc" font-size="12" text-anchor="middle">cos α &lt; 0  ⇒  a · b &lt; 0</text>
  <text x="410" y="258" fill="#94a3b8" font-size="11" text-anchor="middle">Với điều kiện a ≠ 0 và b ≠ 0</text>
</svg>
<br>
<em>Hình 4.1: Minh hoạ góc giữa hai vectơ và dấu của tích vô hướng</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính tích vô hướng và góc bằng công thức hình học
- **Phương pháp:**
  - **Bước 1:** Xác định đúng độ dài $|\vec{a}|, |\vec{b}|$ và đưa hai vectơ về **chung điểm đầu** để xác định chính xác góc $(\vec{a}, \vec{b})$.
  - **Bước 2:** Nếu chưa biết góc trực tiếp, phân tích vectơ theo hai cạnh có góc biết trước rồi nhân phân phối.

### Dạng 2: Dùng biểu thức toạ độ tính góc, độ dài và kiểm tra vuông góc
- **Phương pháp:**
  - Tính toạ độ của hai vectơ $\vec{AB} = (x_B - x_A; y_B - y_A)$ và $\vec{AC} = (x_C - x_A; y_C - y_A)$.
  - Áp dụng $\vec{AB} \cdot \vec{AC} = x_1x_2 + y_1y_2$ để tính cosin góc hoặc kiểm tra tích vô hướng bằng $0$.

### Dạng 3: Chứng minh vuông góc và tính độ dài bằng bình phương vô hướng
- **Phương pháp:**
  - Để chứng minh $AB \perp CD$, phân tích $\vec{AB}$ và $\vec{CD}$ theo cùng hai vectơ cơ sở rồi chứng minh $\vec{AB} \cdot \vec{CD} = 0$.
  - Để tính $|\vec{u}|$, tính $\vec{u}^2$ rồi khai căn bậc hai.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
**Đề bài:** Trong mặt phẳng toạ độ $Oxy$, cho tam giác $ABC$ có $A(1; 2)$, $B(4; -1)$ và $C(4; 2)$.
a) Tính tích vô hướng $\vec{AB} \cdot \vec{AC}$.  
b) Tính số đo góc $\widehat{BAC}$.

**Lời giải chi tiết:**
- Ta có toạ độ các vectơ:
  $$\vec{AB} = (4 - 1; -1 - 2) = (3; -3), \qquad \vec{AC} = (4 - 1; 2 - 2) = (3; 0)$$
- **a)** Tích vô hướng:
  $$\vec{AB} \cdot \vec{AC} = 3 \cdot 3 + (-3) \cdot 0 = 9$$
- **b)** Tính độ dài các vectơ:
  $$|\vec{AB}| = \sqrt{3^2 + (-3)^2} = \sqrt{18} = 3\sqrt{2}, \qquad |\vec{AC}| = \sqrt{3^2 + 0^2} = 3$$
  Khi đó:
  $$\cos\widehat{BAC} = \cos(\vec{AB}, \vec{AC}) = \frac{\vec{AB} \cdot \vec{AC}}{|\vec{AB}| \cdot |\vec{AC}|} = \frac{9}{3\sqrt{2} \cdot 3} = \frac{1}{\sqrt{2}} = \frac{\sqrt{2}}{2}$$
  Suy ra $\widehat{BAC} = 45^\circ$.

### Ví dụ 2 (Vận dụng)
**Đề bài:** Cho hình vuông $ABCD$ cạnh $a$. Gọi $M, N$ lần lượt là trung điểm của các cạnh $BC$ và $CD$.
a) Tính tích vô hướng $\vec{AC} \cdot \vec{CD}$.  
b) Chứng minh rằng $AM \perp BN$.

**Lời giải chi tiết:**
- **a)** Ta có $AC = a\sqrt{2}$ và $CD = a$. Dựng $\vec{CE} = \vec{AC}$ (hoặc đặt chung gốc tại $C$: $\vec{AC} = -\vec{CA}$), góc giữa $\vec{AC}$ và $\vec{CD}$ bằng $180^\circ - \widehat{ACD} = 180^\circ - 45^\circ = 135^\circ$. Do đó:
  $$\vec{AC} \cdot \vec{CD} = |\vec{AC}| \cdot |\vec{CD}| \cdot \cos 135^\circ = a\sqrt{2} \cdot a \cdot \left(-\frac{\sqrt{2}}{2}\right) = -a^2$$
- **b)** Phân tích $\vec{AM}$ và $\vec{BN}$ theo hai vectơ vuông góc $\vec{AB}$ và $\vec{AD}$ (với $|\vec{AB}| = |\vec{AD}| = a$ và $\vec{AB} \cdot \vec{AD} = 0$):
  $$\vec{AM} = \vec{AB} + \vec{BM} = \vec{AB} + \frac{1}{2}\vec{AD}$$
  $$\vec{BN} = \vec{BC} + \vec{CN} = \vec{AD} - \frac{1}{2}\vec{AB}$$
  Tính tích vô hướng $\vec{AM} \cdot \vec{BN}$:
  $$\vec{AM} \cdot \vec{BN} = \left(\vec{AB} + \frac{1}{2}\vec{AD}\right) \cdot \left(\vec{AD} - \frac{1}{2}\vec{AB}\right) = -\frac{1}{2}|\vec{AB}|^2 + \frac{1}{2}|\vec{AD}|^2 + \frac{3}{4}\vec{AB} \cdot \vec{AD}$$
  Vì $|\vec{AB}| = |\vec{AD}| = a$ và $\vec{AB} \cdot \vec{AD} = 0$, ta được:
  $$\vec{AM} \cdot \vec{BN} = -\frac{1}{2}a^2 + \frac{1}{2}a^2 + 0 = 0 \implies AM \perp BN \quad \text{(Điều phải chứng minh)}$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo nhớ nhanh tích vô hướng:**
> - **Kết quả là một số thực**, không phải vectơ!
> - **Nhân toạ độ siêu tốc:** "Hoành nhân hoành cộng tung nhân tung" ($x_1x_2 + y_1y_2$).
> - **Vuông góc:** Tích vô hướng bằng $0$.
> - **Độ dài khi biết góc:** $|\vec{a} \pm \vec{b}| = \sqrt{|\vec{a}|^2 \pm 2|\vec{a}||\vec{b}|\cos(\vec{a}, \vec{b}) + |\vec{b}|^2}$.
>
> **Lỗi sai kinh điển cần tránh:**
> - Xác định sai góc giữa hai vectơ không chung gốc: trong $\Delta ABC$ đều, góc $(\vec{AB}, \vec{BC}) = 120^\circ$ (góc ngoài), **không phải** $60^\circ$!
> - Rút gọn sai kiểu $(\vec{a} \cdot \vec{b})\vec{c} = \vec{a}(\vec{b} \cdot \vec{c})$ (phép tích vô hướng không có tính chất kết hợp giữa 3 vectơ).

---
[⬅ Quay lại danh mục chương](./README.md)
