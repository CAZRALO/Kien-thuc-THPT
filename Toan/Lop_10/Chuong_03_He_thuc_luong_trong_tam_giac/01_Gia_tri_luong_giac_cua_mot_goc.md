# 📌 Chủ Đề: Giá Trị Lượng Giác Của Một Góc Từ $0^\circ$ Đến $180^\circ$

> **Chương trình:** Toán Học 10 (GDPT 2018)  
> **Chương III: Hệ Thức Lượng Trong Tam Giác**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nhận biết được định nghĩa giá trị lượng giác ($\sin, \cos, \tan, \cot$) của một góc $\alpha$ với $0^\circ \le \alpha \le 180^\circ$ thông qua nửa đường tròn đơn vị.
- Xác định được dấu và mối quan hệ giữa các giá trị lượng giác của hai góc bù nhau ($\alpha$ và $180^\circ - \alpha$).
- Thuộc bảng giá trị lượng giác của các góc đặc biệt và vận dụng được các hệ thức lượng giác cơ bản để tính toán, rút gọn biểu thức.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Định nghĩa giá trị lượng giác trên nửa đường tròn đơn vị
Trong mặt phẳng tọa độ $Oxy$, vẽ **nửa đường tròn đơn vị** tâm $O$, bán kính $R = 1$, nằm phía trên trục hoành ($y \ge 0$). Với mỗi góc $\alpha$ ($0^\circ \le \alpha \le 180^\circ$), tồn tại duy nhất điểm $M(x_0; y_0)$ trên nửa đường tròn đơn vị sao cho $\widehat{xOM} = \alpha$. Khi đó:
- **Sin** của góc $\alpha$ là tung độ điểm $M$: $\sin\alpha = y_0$.
- **Côsin** của góc $\alpha$ là hoành độ điểm $M$: $\cos\alpha = x_0$.
- **Tang** của góc $\alpha$ ($\alpha \ne 90^\circ$): $\tan\alpha = \dfrac{y_0}{x_0} = \dfrac{\sin\alpha}{\cos\alpha}$.
- **Côtang** của góc $\alpha$ ($\alpha \ne 0^\circ, \alpha \ne 180^\circ$): $\cot\alpha = \dfrac{x_0}{y_0} = \dfrac{\cos\alpha}{\sin\alpha}$.

### 2. Dấu của các giá trị lượng giác
| Loại góc $\alpha$ | $\sin\alpha$ | $\cos\alpha$ | $\tan\alpha$ | $\cot\alpha$ |
| :--- | :---: | :---: | :---: | :---: |
| Góc nhọn ($0^\circ < \alpha < 90^\circ$) | $+$ | $+$ | $+$ | $+$ |
| Góc vuông ($\alpha = 90^\circ$) | $1$ | $0$ | Không xác định | $0$ |
| Góc tù ($90^\circ < \alpha < 180^\circ$) | $+$ | $-$ | $-$ | $-$ |

### 3. Bảng giá trị lượng giác các góc đặc biệt
| Góc $\alpha$ | $0^\circ$ | $30^\circ$ | $45^\circ$ | $60^\circ$ | $90^\circ$ | $120^\circ$ | $135^\circ$ | $150^\circ$ | $180^\circ$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $\sin\alpha$ | $0$ | $\frac{1}{2}$ | $\frac{\sqrt{2}}{2}$ | $\frac{\sqrt{3}}{2}$ | $1$ | $\frac{\sqrt{3}}{2}$ | $\frac{\sqrt{2}}{2}$ | $\frac{1}{2}$ | $0$ |
| $\cos\alpha$ | $1$ | $\frac{\sqrt{3}}{2}$ | $\frac{\sqrt{2}}{2}$ | $\frac{1}{2}$ | $0$ | $-\frac{1}{2}$ | $-\frac{\sqrt{2}}{2}$ | $-\frac{\sqrt{3}}{2}$ | $-1$ |
| $\tan\alpha$ | $0$ | $\frac{\sqrt{3}}{3}$ | $1$ | $\sqrt{3}$ | $\parallel$ | $-\sqrt{3}$ | $-1$ | $-\frac{\sqrt{3}}{3}$ | $0$ |
| $\cot\alpha$ | $\parallel$ | $\sqrt{3}$ | $1$ | $\frac{\sqrt{3}}{3}$ | $0$ | $-\frac{\sqrt{3}}{3}$ | $-1$ | $-\sqrt{3}$ | $\parallel$ |

*(Kí hiệu $\parallel$ chỉ giá trị không xác định).*

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

### 1. Giá trị lượng giác của hai góc bù nhau ($\alpha$ và $180^\circ - \alpha$)
$$\sin(180^\circ - \alpha) = \sin\alpha \qquad ; \qquad \cos(180^\circ - \alpha) = -\cos\alpha$$
$$\tan(180^\circ - \alpha) = -\tan\alpha \; (\alpha \ne 90^\circ) \qquad ; \qquad \cot(180^\circ - \alpha) = -\cot\alpha \; (0^\circ < \alpha < 180^\circ)$$

### 2. Các hệ thức lượng giác cơ bản
- $\sin^2\alpha + \cos^2\alpha = 1$ (với mọi $0^\circ \le \alpha \le 180^\circ$)
- $\tan\alpha \cdot \cot\alpha = 1$ (với $0^\circ < \alpha < 180^\circ, \alpha \ne 90^\circ$)
- $1 + \tan^2\alpha = \dfrac{1}{\cos^2\alpha}$ (với $\alpha \ne 90^\circ$)
- $1 + \cot^2\alpha = \dfrac{1}{\sin^2\alpha}$ (với $0^\circ < \alpha < 180^\circ$)

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Góc alpha trên nửa đường tròn đơn vị (0° ≤ alpha ≤ 180°)"] --> B["Tọa độ M(x0; y0)"]
    B --> C["sin(alpha) = y0 ≥ 0"]
    B --> D["cos(alpha) = x0 thuộc [-1; 1]"]
    C --> E["Hệ thức cơ bản: sin^2 + cos^2 = 1"]
    D --> E
    A --> F["Hai góc bù nhau: alpha và 180° - alpha"]
    F --> G["sin giữ nguyên dấu; cos, tan, cot đổi dấu"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <line x1="60" y1="220" x2="480" y2="220" stroke="#94a3b8" stroke-width="1.5"/>
  <line x1="270" y1="250" x2="270" y2="30" stroke="#94a3b8" stroke-width="1.5"/>
  <polygon points="480,220 470,215 470,225" fill="#94a3b8"/>
  <polygon points="270,30 265,40 275,40" fill="#94a3b8"/>
  <path d="M 110 220 A 160 160 0 0 1 430 220" fill="none" stroke="#38bdf8" stroke-width="2.5"/>
  <line x1="270" y1="220" x2="383" y2="107" stroke="#22c55e" stroke-width="2.2"/>
  <line x1="270" y1="220" x2="157" y2="107" stroke="#f59e0b" stroke-width="2.2"/>
  <line x1="383" y1="107" x2="383" y2="220" stroke="#22c55e" stroke-width="1.5" stroke-dasharray="4,4"/>
  <line x1="157" y1="107" x2="157" y2="220" stroke="#f59e0b" stroke-width="1.5" stroke-dasharray="4,4"/>
  <line x1="157" y1="107" x2="383" y2="107" stroke="#ef4444" stroke-width="1.5" stroke-dasharray="4,4"/>
  <path d="M 310 220 A 40 40 0 0 0 298 192" fill="none" stroke="#22c55e" stroke-width="2"/>
  <path d="M 325 220 A 55 55 0 0 0 231 181" fill="none" stroke="#f59e0b" stroke-width="1.8"/>
  <circle cx="270" cy="220" r="4" fill="#e2e8f0"/>
  <circle cx="383" cy="107" r="5" fill="#22c55e"/>
  <circle cx="157" cy="107" r="5" fill="#f59e0b"/>
  <text x="485" y="224" fill="#cbd5e1" font-size="13" font-family="sans-serif">x</text>
  <text x="276" y="34" fill="#cbd5e1" font-size="13" font-family="sans-serif">y</text>
  <text x="256" y="238" fill="#cbd5e1" font-size="13" font-family="sans-serif">O</text>
  <text x="434" y="238" fill="#38bdf8" font-size="12" font-family="sans-serif">1</text>
  <text x="96" y="238" fill="#38bdf8" font-size="12" font-family="sans-serif">-1</text>
  <text x="278" y="56" fill="#38bdf8" font-size="12" font-family="sans-serif">1</text>
  <text x="392" y="102" fill="#22c55e" font-size="13" font-weight="bold" font-family="sans-serif">M(x0; y0)</text>
  <text x="64" y="102" fill="#f59e0b" font-size="13" font-weight="bold" font-family="sans-serif">M'(-x0; y0)</text>
  <text x="315" y="205" fill="#22c55e" font-size="12" font-family="sans-serif">α</text>
  <text x="210" y="176" fill="#f59e0b" font-size="12" font-family="sans-serif">180° - α</text>
  <text x="374" y="238" fill="#22c55e" font-size="12" font-family="sans-serif">cos α</text>
  <text x="132" y="238" fill="#f59e0b" font-size="12" font-family="sans-serif">-cos α</text>
  <text x="275" y="102" fill="#ef4444" font-size="12" font-family="sans-serif">sin α &gt; 0</text>
</svg>
<br><em>Hình 1: Nửa đường tròn đơn vị minh họa hai góc bù nhau α và 180° - α</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

- **Dạng 1: Tính giá trị lượng giác hoặc rút gọn biểu thức bằng góc đặc biệt và góc bù nhau**
  + *Phương pháp:* Đưa các góc tù ($90^\circ < \beta < 180^\circ$) về góc nhọn nhờ quy tắc $\sin(180^\circ - \alpha) = \sin\alpha$, $\cos(180^\circ - \alpha) = -\cos\alpha$, $\tan(180^\circ - \alpha) = -\tan\alpha$. Thay số chính xác từ bảng góc đặc biệt.
- **Dạng 2: Biết một giá trị lượng giác, tính các giá trị lượng giác còn lại**
  + *Phương pháp:* Kiểm tra khoảng của góc $\alpha$ (nhọn hay tù) để chốt dấu của $\cos\alpha, \tan\alpha, \cot\alpha$ (riêng $\sin\alpha \ge 0$ luôn đúng trên $[0^\circ; 180^\circ]$). Dùng hệ thức $\sin^2\alpha + \cos^2\alpha = 1$ hoặc $1 + \tan^2\alpha = \dfrac{1}{\cos^2\alpha}$ để tìm các đại lượng còn lại.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 *(Nhận biết - Thông hiểu)*
Tính giá trị biểu thức: $A = \sin 30^\circ \cos 150^\circ + \cos 60^\circ \sin 120^\circ - \tan 135^\circ$.

**Lời giải:**
Áp dụng tính chất hai góc bù nhau:
- $\cos 150^\circ = \cos(180^\circ - 30^\circ) = -\cos 30^\circ = -\dfrac{\sqrt{3}}{2}$.
- $\sin 120^\circ = \sin(180^\circ - 60^\circ) = \sin 60^\circ = \dfrac{\sqrt{3}}{2}$.
- $\tan 135^\circ = \tan(180^\circ - 45^\circ) = -\tan 45^\circ = -1$.

Thay các giá trị vào biểu thức $A$:
$$A = \frac{1}{2} \cdot \left(-\frac{\sqrt{3}}{2}\right) + \frac{1}{2} \cdot \frac{\sqrt{3}}{2} - (-1) = -\frac{\sqrt{3}}{4} + \frac{\sqrt{3}}{4} + 1 = 1.$$

### Ví dụ 2 *(Vận dụng)*
Cho $\cos\alpha = -\dfrac{3}{5}$ với $90^\circ < \alpha < 180^\circ$. Tính $\sin\alpha, \tan\alpha, \cot\alpha$ và giá trị biểu thức $P = \dfrac{2\sin\alpha - 3\cos\alpha}{\tan\alpha + \cot\alpha}$.

**Lời giải:**
Ta có $\sin^2\alpha = 1 - \cos^2\alpha = 1 - \left(-\dfrac{3}{5}\right)^2 = 1 - \dfrac{9}{25} = \dfrac{16}{25}$.  
Vì $0^\circ \le \alpha \le 180^\circ$ nên $\sin\alpha \ge 0$, suy ra $\sin\alpha = \dfrac{4}{5}$.  
Khi đó:
$$\tan\alpha = \frac{\sin\alpha}{\cos\alpha} = \frac{4/5}{-3/5} = -\frac{4}{3} \qquad ; \qquad \cot\alpha = \frac{1}{\tan\alpha} = -\frac{3}{4}.$$
Thay vào biểu thức $P$:
$$P = \frac{2 \cdot \frac{4}{5} - 3 \cdot \left(-\frac{3}{5}\right)}{-\frac{4}{3} + \left(-\frac{3}{4}\right)} = \frac{\frac{8}{5} + \frac{9}{5}}{-\frac{25}{12}} = \frac{\frac{17}{5}}{-\frac{25}{12}} = -\frac{204}{125}.$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo nhớ nhanh "Bù nhau chỉ sin giữ nguyên":**  
> Với mọi $0^\circ \le \alpha \le 180^\circ$: **$\sin\alpha$ luôn không âm** ($\sin\alpha \ge 0$). Góc tù ($90^\circ < \alpha < 180^\circ$) có $\cos\alpha < 0$, $\tan\alpha < 0$, $\cot\alpha < 0$.  
> **Lỗi hay gặp:** Quên điều kiện góc tù khi khai căn $\cos\alpha = \pm\sqrt{1 - \sin^2\alpha}$ (với $\sin\alpha$ cho trước, có thể tồn tại 2 góc $\alpha$ thỏa mãn nếu đề không chặn góc nhọn hay tù!).

---
[⬅ Quay lại danh mục chương](./README.md)
