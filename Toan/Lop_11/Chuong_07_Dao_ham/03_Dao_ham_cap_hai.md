# 📌 Chủ Đề: Đạo Hàm Cấp Hai Và Ý Nghĩa Gia Tốc

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương VII: Đạo Hàm**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Hiểu được định nghĩa đạo hàm cấp hai của một hàm số và kí hiệu chuẩn $f''(x)$ hoặc $y''$.
- Tính thành thạo đạo hàm cấp hai của các hàm số đa thức, phân thức, căn thức, lượng giác, mũ và lôgarit.
- Nắm vững ý nghĩa cơ học của đạo hàm cấp hai: gia tốc tức thời $a(t) = v'(t) = s''(t)$ trong chuyển động thẳng.
- Vận dụng đạo hàm cấp hai để giải quyết các bài toán động học và chứng minh đẳng thức vi phân đơn giản.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Khái niệm đạo hàm cấp hai
Giả sử hàm số $y = f(x)$ có đạo hàm $f'(x)$ trên khoảng $(a; b)$.  
Nếu hàm số $y' = f'(x)$ lại có đạo hàm tại $x \in (a; b)$, thì đạo hàm của $f'(x)$ được gọi là **đạo hàm cấp hai** của hàm số $f(x)$ tại điểm $x$, kí hiệu là $f''(x)$ hoặc $y''$.

$$f''(x) = \big[f'(x)\big]'$$

Mở rộng tương tự, đạo hàm của $f''(x)$ là đạo hàm cấp ba $f'''(x)$, và đạo hàm cấp $n$ là $f^{(n)}(x) = \big[f^{(n-1)}(x)\big]'$ ($n \in \mathbb{N}, n \ge 2$).

### 2. Ý nghĩa cơ học của đạo hàm cấp hai
Xét một chất điểm chuyển động thẳng có phương trình tọa độ (li độ) theo thời gian $t$ là $s = s(t)$:
- **Đạo hàm cấp một** biểu thị **vận tốc tức thời**: $v(t) = s'(t)$ (đơn vị: $\text{m/s}$).
- **Đạo hàm cấp hai** biểu thị **gia tốc tức thời** tại thời điểm $t$:
  $$a(t) = v'(t) = s''(t) \quad (\text{đơn vị: }\text{m/s}^2)$$

| Đại lượng | Kí hiệu | Quan hệ đạo hàm | Đơn vị SI | Ý nghĩa vật lí |
| :--- | :--- | :--- | :--- | :--- |
| Tọa độ / Quãng đường | $s(t)$ | Hàm gốc | $\text{m}$ | Vị trí của vật tại thời điểm $t$ |
| Vận tốc tức thời | $v(t)$ | $v(t) = s'(t)$ | $\text{m/s}$ | Tốc độ và chiều chuyển động tại $t$ |
| Gia tốc tức thời | $a(t)$ | $a(t) = v'(t) = s''(t)$ | $\text{m/s}^2$ | Tốc độ biến thiên của vận tốc tại $t$ |

> [!NOTE]
> **Nhận xét dấu của $v(t)$ và $a(t)$:** Trong chuyển động thẳng, khi $a(t) \cdot v(t) > 0$ vật chuyển động **nhanh dần**; khi $a(t) \cdot v(t) < 0$ vật chuyển động **chậm dần**; khi $a(t) = 0$ vận tốc đạt cực trị tức thời (hoặc vật chuyển động đều).

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Nội dung | Công thức chuẩn | Lưu ý áp dụng |
| :--- | :--- | :--- |
| **Định nghĩa đạo hàm cấp hai** | $$y'' = f''(x) = \big(f'(x)\big)'$$ | Lấy đạo hàm liên tiếp 2 lần |
| **Hàm hợp bậc hai** | $$\big(f(ax + b)\big)'' = a^2 f''(ax + b)$$ | $a, b$ là hằng số, $a \neq 0$ |
| **Hàm $\sin(\omega t + \varphi)$** | $$\big(\sin(\omega t + \varphi)\big)'' = -\omega^2 \sin(\omega t + \varphi)$$ | Đặc trưng của dao động điều hòa |
| **Hàm $\cos(\omega t + \varphi)$** | $$\big(\cos(\omega t + \varphi)\big)'' = -\omega^2 \cos(\omega t + \varphi)$$ | Phương trình $x'' + \omega^2 x = 0$ |
| **Gia tốc tức thời** | $$a(t) = v'(t) = s''(t)$$ | $t$ tính bằng $\text{s}$, $s$ tính bằng $\text{m}$, $a$ bằng $\text{m/s}^2$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart LR
    S["Hàm li độ s(t)"] -->|"Đạo hàm cấp 1: s'(t)"| V["Vận tốc tức thời v(t)"]
    V -->|"Đạo hàm cấp 1: v'(t)"| A["Gia tốc tức thời a(t) = s''(t)"]
    A --> B["Chứng minh đẳng thức y'' + ky = 0"]
    A --> C["Tìm thời điểm gia tốc bằng 0 / cực trị vận tốc"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" text-anchor="middle" fill="#e2e8f0" font-size="14" font-weight="bold" font-family="sans-serif">LIÊN HỆ ĐỒ THỊ s(t) - v(t) - a(t) TRONG CHUYỂN ĐỘNG</text>
  <line x1="60" y1="230" x2="495" y2="230" stroke="#64748b" stroke-width="1.5"/>
  <line x1="70" y1="255" x2="70" y2="45" stroke="#64748b" stroke-width="1.5"/>
  <text x="502" y="234" fill="#94a3b8" font-size="12" font-family="sans-serif">t (s)</text>
  <line x1="70" y1="150" x2="485" y2="150" stroke="#334155" stroke-width="1" stroke-dasharray="4,4"/>
  <text x="54" y="154" fill="#94a3b8" font-size="11" font-family="sans-serif">0</text>
  <path d="M 80 215 Q 200 185 270 120 T 460 65" fill="none" stroke="#38bdf8" stroke-width="2.5"/>
  <text x="410" y="58" fill="#38bdf8" font-size="12" font-weight="bold" font-family="sans-serif">s(t) (m)</text>
  <path d="M 80 185 Q 270 70 460 185" fill="none" stroke="#22c55e" stroke-width="2.5"/>
  <text x="420" y="198" fill="#22c55e" font-size="12" font-weight="bold" font-family="sans-serif">v(t) = s'(t)</text>
  <line x1="80" y1="75" x2="460" y2="225" stroke="#f59e0b" stroke-width="2.5"/>
  <text x="395" y="220" fill="#f59e0b" font-size="12" font-weight="bold" font-family="sans-serif">a(t) = s''(t)</text>
  <line x1="270" y1="55" x2="270" y2="242" stroke="#ef4444" stroke-width="1.5" stroke-dasharray="5,4"/>
  <circle cx="270" cy="150" r="4.5" fill="#ef4444"/>
  <circle cx="270" cy="127" r="4.5" fill="#22c55e"/>
  <text x="270" y="258" text-anchor="middle" fill="#ef4444" font-size="12" font-weight="bold" font-family="sans-serif">t0: a(t0) = 0 -&gt; v(t) đạt cực đại</text>
  <text x="155" y="68" fill="#cbd5e1" font-size="11" font-family="sans-serif">a(t) &gt; 0: v(t) tăng</text>
  <text x="315" y="112" fill="#cbd5e1" font-size="11" font-family="sans-serif">a(t) &lt; 0: v(t) giảm</text>
</svg>
<br><em>Hình 1: Khi gia tốc a(t) = s''(t) đổi dấu từ dương sang âm tại t₀, vận tốc v(t) đạt cực đại.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính đạo hàm cấp hai tại $x$ hoặc tại điểm $x_0$
- **Bước 1:** Tính chính xác đạo hàm cấp một $f'(x)$ và rút gọn biểu thức $f'(x)$ tối đa.
- **Bước 2:** Tiếp tục lấy đạo hàm của $f'(x)$ để thu được $f''(x)$. Nếu đề yêu cầu tính $f''(x_0)$, thay $x = x_0$ vào biểu thức $f''(x)$.

### Dạng 2: Chứng minh đẳng thức hoặc giải phương trình chứa $y''$
- **Bước 1:** Tính lần lượt $y'$ và $y''$ (lưu ý quy tắc hàm hợp và công thức hạ bậc lượng giác nếu cần).
- **Bước 2:** Thay $y, y', y''$ vào vế trái của đẳng thức để rút gọn về vế phải (hoặc đưa về phương trình ẩn $x$).

### Dạng 3: Bài toán chuyển động tìm vận tốc và gia tốc tức thời
- **Bước 1:** Từ phương trình $s(t)$, lập biểu thức $v(t) = s'(t)$ và $a(t) = s''(t)$.
- **Bước 2:** Giải điều kiện đề bài ($v(t) = 0$, $a(t) = 0$, hoặc tìm thời điểm tại $t = t_0$) và kết luận đúng đơn vị SI.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Tính đạo hàm cấp hai của các hàm số sau:  
a) $y = x^4 - 3x^2 + 5x - 1$.  
b) $y = \sin\left(2x - \frac{\pi}{3}\right)$.

**Lời giải:**
a) Ta có:
- Đạo hàm cấp một: $y' = 4x^3 - 6x + 5$.
- Đạo hàm cấp hai: $y'' = (4x^3 - 6x + 5)' = 12x^2 - 6$.

b) Áp dụng quy tắc đạo hàm hàm hợp với $u = 2x - \frac{\pi}{3}$ ($u' = 2$):
- Đạo hàm cấp một: $y' = 2\cos\left(2x - \frac{\pi}{3}\right)$.
- Đạo hàm cấp hai: $y'' = 2 \cdot \left[-2\sin\left(2x - \frac{\pi}{3}\right)\right] = -4\sin\left(2x - \frac{\pi}{3}\right)$.

### Ví dụ 2 (Vận dụng)
Một vật chuyển động thẳng có phương trình li độ $s(t) = t^3 - 6t^2 + 9t + 4$, trong đó $t \ge 0$ tính bằng giây ($\text{s}$) và $s$ tính bằng mét ($\text{m}$).  
a) Tính vận tốc và gia tốc tức thời của vật tại thời điểm $t = 3\text{ s}$.  
b) Tìm thời điểm vật có gia tốc bằng $0$ và tính vận tốc của vật tại thời điểm đó.

**Lời giải:**
a) Ta lập biểu thức vận tốc và gia tốc theo thời gian $t$:
- Vận tốc tức thời: $v(t) = s'(t) = 3t^2 - 12t + 9 \ (\text{m/s})$.
- Gia tốc tức thời: $a(t) = v'(t) = s''(t) = 6t - 12 \ (\text{m/s}^2)$.

Tại thời điểm $t = 3\text{ s}$:
- $v(3) = 3 \cdot 3^2 - 12 \cdot 3 + 9 = 27 - 36 + 9 = 0 \ (\text{m/s})$.
- $a(3) = 6 \cdot 3 - 12 = 6 \ (\text{m/s}^2)$.

b) Gia tốc của vật bằng $0$ khi:
$$a(t) = 0 \iff 6t - 12 = 0 \iff t = 2 \ (\text{s})$$
Tại thời điểm $t = 2\text{ s}$, vận tốc của vật là:
$$v(2) = 3 \cdot 2^2 - 12 \cdot 2 + 9 = 12 - 24 + 9 = -3 \ (\text{m/s})$$
(Dấu âm biểu thị vật đang chuyển động theo chiều âm với tốc độ $3\text{ m/s}$).

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo & Lưu ý quan trọng:**
> - **Rút gọn $f'(x)$ trước khi tính $f''(x)$:** Nếu $f'(x)$ ở dạng gọn, việc lấy đạo hàm lần hai sẽ giảm đáng kể sai sót đại số.
> - **Cảnh giác với hàm hợp khi tính $y''$:** Với $y = \sin(kx)$, nhớ nhân thêm $k$ ở mỗi lần đạo hàm nên $y'' = -k^2\sin(kx)$.
> - **Đơn vị vật lí:** Nếu $s$ tính bằng $\text{m}$ và $t$ tính bằng $\text{s}$, thì $v(t)$ có đơn vị $\text{m/s}$ và $a(t)$ có đơn vị $\text{m/s}^2$.

---
[⬅ Quay lại danh mục chương](./README.md)
