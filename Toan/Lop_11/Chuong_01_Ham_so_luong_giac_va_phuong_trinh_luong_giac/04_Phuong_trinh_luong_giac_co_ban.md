# 📌 Chủ Đề: Phương Trình Lượng Giác Cơ Bản

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương I: Hàm Số Lượng Giác và Phương Trình Lượng Giác**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nắm vững điều kiện có nghiệm và công thức nghiệm tổng quát của 4 phương trình lượng giác cơ bản: $\sin x = m$, $\cos x = m$, $\tan x = m$, $\cot x = m$.
- Ghi nhớ các trường hợp nghiệm đặc biệt ($m = 0, m = 1, m = -1$) để rút gọn công thức nghiệm với 1 họ nghiệm duy nhất.
- Giải thành thạo các phương trình đưa được về dạng cơ bản và tìm được các nghiệm thuộc một khoảng hoặc đoạn cho trước.
- Vận dụng phương trình lượng giác để giải các bài toán thực tiễn liên quan đến hiện tượng tuần hoàn.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Phương trình $\sin x = m$ và $\cos x = m$
- Vì $-1 \le \sin x \le 1$ và $-1 \le \cos x \le 1$ với mọi $x \in \mathbb{R}$ nên:
  - Khi $|m| > 1$ (tức $m < -1$ hoặc $m > 1$): phương trình **vô nghiệm**.
  - Khi $|m| \le 1$ (tức $-1 \le m \le 1$): phương trình **có nghiệm**. Trên đường tròn lượng giác, đường thẳng $y = m$ (với $\sin x = m$) hoặc $x = m$ (với $\cos x = m$) cắt đường tròn tại 2 điểm (trừ trường hợp tiếp xúc khi $m = \pm 1$).
- Nếu không biểu diễn được $m$ qua $\sin\alpha$ hoặc $\cos\alpha$ của góc đặc biệt, ta sử dụng kí hiệu $\arcsin m \in \left[-\frac{\pi}{2}; \frac{\pi}{2}\right]$ và $\arccos m \in [0; \pi]$.

### 2. Phương trình $\tan x = m$ và $\cot x = m$
- Vì tập giá trị của $\tan x$ và $\cot x$ là $\mathbb{R}$ nên với **mọi** $m \in \mathbb{R}$, hai phương trình $\tan x = m$ và $\cot x = m$ luôn có nghiệm.
- Do tính tuần hoàn với chu kì $\pi$, mỗi phương trình này cho **một họ nghiệm duy nhất** có đuôi $+ k\pi$ ($k \in \mathbb{Z}$), đồng thời nghiệm tự động thỏa mãn điều kiện xác định của $\tan x$ và $\cot x$.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

### 1. Công thức nghiệm của 4 phương trình lượng giác cơ bản ($k \in \mathbb{Z}$)
| Phương trình | Điều kiện có nghiệm | Nếu $m$ là giá trị đặc biệt | Tổng quát (dùng $\arcsin, \arccos, \arctan, \operatorname{arccot}$) |
| :--- | :---: | :--- | :--- |
| $\sin x = m$ | $\vert m\vert  \le 1$ | $\sin x = \sin\alpha \iff \left[\begin{array}{l}x = \alpha + k2\pi \\ x = \pi - \alpha + k2\pi\end{array}\right.$ | $\left[\begin{array}{l}x = \arcsin m + k2\pi \\ x = \pi - \arcsin m + k2\pi\end{array}\right.$ |
| $\cos x = m$ | $\vert m\vert  \le 1$ | $\cos x = \cos\alpha \iff x = \pm\alpha + k2\pi$ | $x = \pm\arccos m + k2\pi$ |
| $\tan x = m$ | $\forall m \in \mathbb{R}$ | $\tan x = \tan\alpha \iff x = \alpha + k\pi$ | $x = \arctan m + k\pi$ |
| $\cot x = m$ | $\forall m \in \mathbb{R}$ | $\cot x = \cot\alpha \iff x = \alpha + k\pi$ | $x = \operatorname{arccot} m + k\pi$ |

*Lưu ý:* Khi phương trình cho theo đơn vị độ, thay $\pi$ bởi $180^\circ$ và $k2\pi$ bởi $k360^\circ$ (tuyệt đối không viết lẫn lộn độ và radian trong cùng một biểu thức).

### 2. Các trường hợp đặc biệt cần thuộc lòng ($k \in \mathbb{Z}$)
$$\sin x = 0 \iff x = k\pi, \qquad \sin x = 1 \iff x = \frac{\pi}{2} + k2\pi, \qquad \sin x = -1 \iff x = -\frac{\pi}{2} + k2\pi$$
$$\cos x = 0 \iff x = \frac{\pi}{2} + k\pi, \qquad \cos x = 1 \iff x = k2\pi, \qquad \cos x = -1 \iff x = \pi + k2\pi$$

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Phương trình lượng giác cơ bản"] --> B["sin x = m hoặc cos x = m"]
    A --> C["tan x = m hoặc cot x = m"]
    B --> B1["Kiểm tra |m| > 1: Vô nghiệm"]
    B --> B2["Kiểm tra |m| <= 1: Đổi về sin u = sin v hoặc cos u = cos v"]
    C --> C1["Luôn có nghiệm với mọi m thuộc R"]
    C --> C2["Đưa về tan u = tan v hoặc cot u = cot v"]
    B2 --> D["Kết hợp điều kiện và lọc nghiệm trên khoảng"]
    C2 --> D
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="24" fill="#f8fafc" font-size="14" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">BIỂU DIỄN NGHIỆM sin x = m VÀ cos x = m TRÊN ĐƯỜNG TRÒN</text>
  <!-- Left Circle: sin x = m -->
  <text x="140" y="48" fill="#38bdf8" font-size="13" font-weight="bold" text-anchor="middle" font-family="Arial">sin x = m (|m| &lt;= 1)</text>
  <line x1="40" y1="155" x2="240" y2="155" stroke="#64748b" stroke-width="1.3"/>
  <line x1="140" y1="62" x2="140" y2="248" stroke="#64748b" stroke-width="1.3"/>
  <circle cx="140" cy="155" r="76" fill="none" stroke="#475569" stroke-width="2"/>
  <!-- Line y = m (m = 0.5 => y = 155 - 38 = 117) -->
  <line x1="55" y1="117" x2="225" y2="117" stroke="#f59e0b" stroke-width="2"/>
  <line x1="140" y1="155" x2="206" y2="117" stroke="#38bdf8" stroke-width="1.8" stroke-dasharray="4,3"/>
  <line x1="140" y1="155" x2="74" y2="117" stroke="#38bdf8" stroke-width="1.8" stroke-dasharray="4,3"/>
  <circle cx="206" cy="117" r="4.5" fill="#22c55e"/>
  <circle cx="74" cy="117" r="4.5" fill="#22c55e"/>
  <text x="214" y="111" fill="#22c55e" font-size="11" font-weight="bold" font-family="Arial">α</text>
  <text x="66" y="111" fill="#22c55e" font-size="11" font-weight="bold" text-anchor="end" font-family="Arial">π - α</text>
  <text x="146" y="112" fill="#f59e0b" font-size="11" font-family="Arial">m</text>
  <text x="140" y="264" fill="#cbd5e1" font-size="11" text-anchor="middle" font-family="Arial">2 điểm đối xứng qua trục sin (Oy)</text>
  <!-- Divider -->
  <line x1="270" y1="45" x2="270" y2="265" stroke="#334155" stroke-width="1.5" stroke-dasharray="5,4"/>
  <!-- Right Circle: cos x = m -->
  <text x="400" y="48" fill="#22c55e" font-size="13" font-weight="bold" text-anchor="middle" font-family="Arial">cos x = m (|m| &lt;= 1)</text>
  <line x1="300" y1="155" x2="500" y2="155" stroke="#64748b" stroke-width="1.3"/>
  <line x1="400" y1="62" x2="400" y2="248" stroke="#64748b" stroke-width="1.3"/>
  <circle cx="400" cy="155" r="76" fill="none" stroke="#475569" stroke-width="2"/>
  <!-- Line x = m (m = 0.5 => x = 400 + 38 = 438) -->
  <line x1="438" y1="70" x2="438" y2="240" stroke="#f59e0b" stroke-width="2"/>
  <line x1="400" y1="155" x2="438" y2="89" stroke="#22c55e" stroke-width="1.8" stroke-dasharray="4,3"/>
  <line x1="400" y1="155" x2="438" y2="221" stroke="#22c55e" stroke-width="1.8" stroke-dasharray="4,3"/>
  <circle cx="438" cy="89" r="4.5" fill="#38bdf8"/>
  <circle cx="438" cy="221" r="4.5" fill="#38bdf8"/>
  <text x="448" y="91" fill="#38bdf8" font-size="11" font-weight="bold" font-family="Arial">+α</text>
  <text x="448" y="226" fill="#38bdf8" font-size="11" font-weight="bold" font-family="Arial">-α</text>
  <text x="444" y="168" fill="#f59e0b" font-size="11" font-family="Arial">m</text>
  <text x="400" y="264" fill="#cbd5e1" font-size="11" text-anchor="middle" font-family="Arial">2 điểm đối xứng qua trục cos (Ox)</text>
</svg>
<br><em>Hình 4.1: Minh họa hình học công thức nghiệm của $\sin x = m$ và $\cos x = m$ trên đường tròn lượng giác.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

- **Dạng 1: Giải phương trình cơ bản $\sin u = m$, $\cos u = m$, $\tan u = m$, $\cot u = m$**
  - **Bước 1:** Với $\sin u = m$ hoặc $\cos u = m$, kiểm tra $|m| \le 1$; nếu $|m| > 1$ kết luận vô nghiệm.
  - **Bước 2:** Đưa $m$ về giá trị lượng giác của một góc $\alpha$ (hoặc dùng $\arcsin, \arccos, \arctan, \operatorname{arccot}$).
  - **Bước 3:** Áp dụng công thức nghiệm, giải tìm $x$ và ghi rõ $k \in \mathbb{Z}$.

- **Dạng 2: Phương trình đưa về cùng một hàm $\sin f(x) = \sin g(x)$ hoặc $\cos f(x) = \cos g(x)$**
  - **Bước 1:** Nếu hai vế khác hàm (như $\cos f(x) = \sin g(x)$), dùng công thức góc phụ $\sin g(x) = \cos\left(\frac{\pi}{2} - g(x)\right)$ hoặc dấu trừ $\sin(-u) = -\sin u$ để đưa về cùng tên hàm và cùng dấu $+$.
  - **Bước 2:** Áp dụng công thức nghiệm cho hai cung $f(x)$ và $g(x)$.

- **Dạng 3: Tìm nghiệm thuộc khoảng hoặc đoạn $[a; b]$**
  - **Bước 1:** Giải tìm các họ nghiệm tổng quát $x = x_0 + kT$ ($k \in \mathbb{Z}$).
  - **Bước 2:** Thay từng họ nghiệm vào bất đẳng thức $a \le x_0 + kT \le b$, cô lập $k$ để tìm các giá trị nguyên $k \in \mathbb{Z}$, rồi thay ngược lại để liệt kê đầy đủ nghiệm.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Giải các phương trình sau:  
a) $\sin\left(2x - \frac{\pi}{6}\right) = \frac{\sqrt{3}}{2}$  
b) $\cos(x + 30^\circ) = -\frac{1}{2}$

**Lời giải:**
- a) Vì $\frac{\sqrt{3}}{2} = \sin\frac{\pi}{3}$ nên phương trình trở thành $\sin\left(2x - \frac{\pi}{6}\right) = \sin\frac{\pi}{3}$:
  $$\left[\begin{array}{l} 2x - \frac{\pi}{6} = \frac{\pi}{3} + k2\pi \\ 2x - \frac{\pi}{6} = \pi - \frac{\pi}{3} + k2\pi \end{array}\right. \iff \left[\begin{array}{l} 2x = \frac{\pi}{2} + k2\pi \\ 2x = \frac{5\pi}{6} + k2\pi \end{array}\right. \iff \left[\begin{array}{l} x = \frac{\pi}{4} + k\pi \\ x = \frac{5\pi}{12} + k\pi \end{array}\right. \quad (k \in \mathbb{Z}).$$
- b) Vì $-\frac{1}{2} = \cos 120^\circ$ nên phương trình trở thành $\cos(x + 30^\circ) = \cos 120^\circ$:
  $$\left[\begin{array}{l} x + 30^\circ = 120^\circ + k360^\circ \\ x + 30^\circ = -120^\circ + k360^\circ \end{array}\right. \iff \left[\begin{array}{l} x = 90^\circ + k360^\circ \\ x = -150^\circ + k360^\circ \end{array}\right. \quad (k \in \mathbb{Z}).$$

### Ví dụ 2 (Vận dụng)
Giải phương trình $\cos 2x = \sin\left(x + \frac{\pi}{4}\right)$ và tìm tất cả các nghiệm thuộc đoạn $[0; 2\pi]$.

**Lời giải:**
- Sử dụng công thức góc phụ $\sin\left(x + \frac{\pi}{4}\right) = \cos\left[\frac{\pi}{2} - \left(x + \frac{\pi}{4}\right)\right] = \cos\left(\frac{\pi}{4} - x\right)$, phương trình trở thành:
  $$\cos 2x = \cos\left(\frac{\pi}{4} - x\right) \iff \left[\begin{array}{l} 2x = \frac{\pi}{4} - x + k2\pi \\ 2x = -\left(\frac{\pi}{4} - x\right) + k2\pi \end{array}\right. \iff \left[\begin{array}{l} 3x = \frac{\pi}{4} + k2\pi \\ x = -\frac{\pi}{4} + k2\pi \end{array}\right. \iff \left[\begin{array}{l} x = \frac{\pi}{12} + k\frac{2\pi}{3} \\ x = -\frac{\pi}{4} + k2\pi \end{array}\right. \quad (k \in \mathbb{Z}).$$
- Tìm nghiệm thuộc đoạn $[0; 2\pi]$:
  - Với họ $x = \frac{\pi}{12} + k\frac{2\pi}{3}$: $0 \le \frac{\pi}{12} + k\frac{2\pi}{3} \le 2\pi \iff -\frac{1}{12} \le \frac{2k}{3} \le \frac{23}{12} \iff -\frac{1}{8} \le k \le \frac{23}{8}$.  
    Vì $k \in \mathbb{Z}$ nên $k \in \{0; 1; 2\}$, cho 3 nghiệm: $x = \frac{\pi}{12}$, $x = \frac{3\pi}{4}$, $x = \frac{17\pi}{12}$.
  - Với họ $x = -\frac{\pi}{4} + k2\pi$: $0 \le -\frac{\pi}{4} + k2\pi \le 2\pi \iff \frac{1}{4} \le 2k \le \frac{9}{4} \iff \frac{1}{8} \le k \le \frac{9}{8}$.  
    Vì $k \in \mathbb{Z}$ nên $k = 1$, cho 1 nghiệm: $x = \frac{7\pi}{4}$.
- Vậy phương trình có 4 nghiệm trên $[0; 2\pi]$ là $x \in \left\{\frac{\pi}{12}; \frac{3\pi}{4}; \frac{17\pi}{12}; \frac{7\pi}{4}\right\}$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo giải nhanh phương trình lượng giác cơ bản:**
> - **Đếm số nghiệm trên đường tròn lượng giác:** Đổi đoạn $[a; b]$ ra số vòng quay, mỗi họ nghiệm $x_0 + k\frac{2\pi}{n}$ có đúng $n$ điểm biểu diễn cách đều nhau trên đường tròn lượng giác.
> - **Cảnh báo đơn vị:** Tuyệt đối không viết $x = 30^\circ + k2\pi$! Phải đồng nhất: hoặc cùng radian ($\frac{\pi}{6} + k2\pi$), hoặc cùng độ ($30^\circ + k360^\circ$).
> - **Khi chia hệ số trước $x$:** Phải chia cả hằng số đầu và cả đuôi chu kì $k2\pi$ (ví dụ $2x = \alpha + k2\pi \implies x = \frac{\alpha}{2} + k\pi$).

---
[⬅ Quay lại danh mục chương](./README.md)
