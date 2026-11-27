# 📌 Chủ Đề: Giới Hạn Của Hàm Số

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương V: Giới Hạn và Hàm Số Liên Tục**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Hiểu định nghĩa giới hạn hữu hạn của hàm số tại một điểm, tại vô cực và giới hạn một bên.
- Nắm vững điều kiện tồn tại giới hạn của hàm số tại một điểm thông qua hai giới hạn một bên.
- Nhận biết các giới hạn vô cực và vận dụng thành thạo quy tắc dấu.
- Thành thạo phương pháp khử các dạng vô định $\frac{0}{0}$, $\frac{\infty}{\infty}$, $\infty - \infty$, $0 \cdot \infty$.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Giới hạn hữu hạn của hàm số tại một điểm và giới hạn một bên
- **Định nghĩa:** Cho khoảng $K$ chứa điểm $x_0$ và hàm số $y = f(x)$ xác định trên $K$ hoặc $K \setminus \{x_0\}$. Ta nói hàm số $y = f(x)$ có giới hạn là $L$ khi $x$ dần tới $x_0$, kí hiệu $\lim_{x \to x_0} f(x) = L$, nếu với mọi dãy số $(x_n)$ trong $K \setminus \{x_0\}$ mà $\lim x_n = x_0$, ta đều có $\lim f(x_n) = L$.
- **Giới hạn một bên:**
  + Giới hạn phải: $\lim_{x \to x_0^+} f(x) = L$ xét khi $x \to x_0$ với $x > x_0$.
  + Giới hạn trái: $\lim_{x \to x_0^-} f(x) = L$ xét khi $x \to x_0$ với $x < x_0$.
- **Điều kiện tồn tại giới hạn:**
  $$\lim_{x \to x_0} f(x) = L \iff \lim_{x \to x_0^+} f(x) = \lim_{x \to x_0^-} f(x) = L.$$

### 2. Giới hạn tại vô cực và giới hạn vô cực
- **Giới hạn hữu hạn tại vô cực:** $\lim_{x \to +\infty} f(x) = L$ và $\lim_{x \to -\infty} f(x) = L$ được định nghĩa tương tự qua dãy số $(x_n)$ tiến ra $+\infty$ hoặc $-\infty$.
- **Lưu ý quan trọng khi $x \to -\infty$:** Khi đưa $x^2$ ra khỏi dấu căn bậc hai, phải dùng giá trị tuyệt đối $\sqrt{x^2} = |x|$:
  + Nếu $x \to +\infty$ ($x > 0$) thì $\sqrt{x^2} = x$.
  + Nếu $x \to -\infty$ ($x < 0$) thì $\sqrt{x^2} = -x$.

| Giới hạn cơ bản | $x \to +\infty$ | $x \to -\infty$ |
| :--- | :---: | :---: |
| $\lim \frac{c}{x^k}$ ($k \in \mathbb{N}^*$) | $0$ | $0$ |
| $\lim x^k$ ($k$ nguyên dương chẵn) | $+\infty$ | $+\infty$ |
| $\lim x^k$ ($k$ nguyên dương lẻ) | $+\infty$ | $-\infty$ |

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

Giả sử $\lim_{x \to x_0} f(x) = L$ và $\lim_{x \to x_0} g(x) = M$ ($L, M \in \mathbb{R}$):

1. **Các phép toán về giới hạn hữu hạn:**
$$\lim_{x \to x_0} [f(x) \pm g(x)] = L \pm M \qquad ; \qquad \lim_{x \to x_0} [f(x) \cdot g(x)] = L \cdot M$$
$$\lim_{x \to x_0} \frac{f(x)}{g(x)} = \frac{L}{M} \quad (M \neq 0) \qquad ; \qquad \lim_{x \to x_0} \sqrt{f(x)} = \sqrt{L} \quad (f(x) \ge 0, \, L \ge 0)$$

2. **Quy tắc giới hạn vô cực (khi $x \to x_0$, $x \to x_0^\pm$ hoặc $x \to \pm\infty$):**
- **Quy tắc tích:** Nếu $\lim f(x) = L \neq 0$ và $\lim g(x) = \pm\infty$ thì $\lim [f(x) \cdot g(x)] = \pm\infty$ (theo quy tắc dấu của $L$ và $\pm\infty$).
- **Quy tắc thương:** Nếu $\lim f(x) = L \neq 0$, $\lim g(x) = 0$ và $g(x)$ mang một dấu cố định quanh $x_0$ thì $\lim \frac{f(x)}{g(x)} = \pm\infty$ (cùng dấu khi $L \cdot g(x) > 0$, trái dấu khi $L \cdot g(x) < 0$).

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart LR
    A["Tìm lim f(x)"] --> B["Thay trực tiếp x_0 hoặc bậc cao nhất"]
    B --> C["Xác định: Ra ngay kết quả hoặc +-oo"]
    B --> D["Dạng vô định"]
    D --> D1["0 / 0: Phân tích nhân tử, nhân liên hợp"]
    D --> D2["oo / oo: Chia cho lũy thừa bậc cao nhất"]
    D --> D3["oo - oo: Nhân liên hợp hoặc đặt nhân tử chung"]
    D --> D4["0 . oo: Biến đổi đưa về 0 / 0 hoặc oo / oo"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" fill="#f8fafc" font-family="Arial, sans-serif" font-size="14" font-weight="bold" text-anchor="middle">Minh họa giới hạn một bên tại x₀: Trường hợp tồn tại và không tồn tại</text>
  <line x1="40" y1="230" x2="245" y2="230" stroke="#94a3b8" stroke-width="1.5"/>
  <line x1="70" y1="55" x2="70" y2="245" stroke="#94a3b8" stroke-width="1.5"/>
  <line x1="155" y1="125" x2="155" y2="230" stroke="#475569" stroke-width="1.5" stroke-dasharray="4,4"/>
  <line x1="70" y1="125" x2="155" y2="125" stroke="#475569" stroke-width="1.5" stroke-dasharray="4,4"/>
  <path d="M 78 195 Q 115 150 155 125" fill="none" stroke="#38bdf8" stroke-width="2.5"/>
  <path d="M 155 125 Q 195 100 232 75" fill="none" stroke="#22c55e" stroke-width="2.5"/>
  <circle cx="155" cy="125" r="5" fill="#0f172a" stroke="#f59e0b" stroke-width="2.5"/>
  <text x="155" y="248" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="12" text-anchor="middle">x₀</text>
  <text x="58" y="129" fill="#f59e0b" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="end">L</text>
  <text x="155" y="268" fill="#22c55e" font-family="Arial, sans-serif" font-size="11.5" font-weight="bold" text-anchor="middle">L⁻ = L⁺ = L (Tồn tại lim)</text>
  <line x1="275" y1="50" x2="275" y2="265" stroke="#334155" stroke-width="1.5"/>
  <line x1="295" y1="230" x2="505" y2="230" stroke="#94a3b8" stroke-width="1.5"/>
  <line x1="325" y1="55" x2="325" y2="245" stroke="#94a3b8" stroke-width="1.5"/>
  <line x1="415" y1="90" x2="415" y2="230" stroke="#475569" stroke-width="1.5" stroke-dasharray="4,4"/>
  <line x1="325" y1="165" x2="415" y2="165" stroke="#475569" stroke-width="1.5" stroke-dasharray="4,4"/>
  <line x1="325" y1="90" x2="415" y2="90" stroke="#475569" stroke-width="1.5" stroke-dasharray="4,4"/>
  <path d="M 332 200 Q 375 182 415 165" fill="none" stroke="#38bdf8" stroke-width="2.5"/>
  <path d="M 415 90 Q 455 72 492 65" fill="none" stroke="#22c55e" stroke-width="2.5"/>
  <circle cx="415" cy="165" r="5" fill="#0f172a" stroke="#38bdf8" stroke-width="2.5"/>
  <circle cx="415" cy="90" r="5" fill="#0f172a" stroke="#22c55e" stroke-width="2.5"/>
  <text x="415" y="248" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="12" text-anchor="middle">x₀</text>
  <text x="316" y="169" fill="#38bdf8" font-family="Arial, sans-serif" font-size="12" text-anchor="end">L⁻</text>
  <text x="316" y="94" fill="#22c55e" font-family="Arial, sans-serif" font-size="12" text-anchor="end">L⁺</text>
  <text x="415" y="268" fill="#ef4444" font-family="Arial, sans-serif" font-size="11.5" font-weight="bold" text-anchor="middle">L⁻ ≠ L⁺ (Không tồn tại lim)</text>
</svg>
<br><em>Hình 2: Điều kiện tồn tại giới hạn hàm số tại điểm x₀ qua giới hạn trái L⁻ và giới hạn phải L⁺</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Khử dạng vô định $\frac{0}{0}$ khi $x \to x_0$
- **Phương pháp:**
  1. Nếu tử và mẫu là đa thức: Phân tích thành nhân tử có chứa $(x - x_0)$ bằng hằng đẳng thức hoặc sơ đồ Horner rồi rút gọn.
  2. Nếu chứa căn thức: Nhân cả tử và mẫu với biểu thức liên hợp để làm xuất hiện nhân tử chung $(x - x_0)$, sau đó rút gọn và thay $x = x_0$.

### Dạng 2: Khử dạng vô định $\frac{\infty}{\infty}$ và $\infty - \infty$ khi $x \to \pm\infty$
- **Phương pháp:**
  1. Dạng phân thức hoặc có căn: Chia cả tử và mẫu cho luỹ thừa bậc cao nhất của $x$. Khi $x \to -\infty$, nhớ đổi dấu khi đưa $x$ ra khỏi căn bậc chẵn ($\sqrt{x^2} = -x$).
  2. Dạng $\infty - \infty$ có căn: Nhân lượng liên hợp trước khi chia cho bậc cao nhất.

### Dạng 3: Tìm giới hạn một bên và điều kiện hàm số có giới hạn tại $x_0$
- **Phương pháp:** Tính riêng $L^+ = \lim_{x \to x_0^+} f(x)$ và $L^- = \lim_{x \to x_0^-} f(x)$. Hàm số có giới hạn tại $x_0$ khi và chỉ khi $L^+ = L^-$ (và cả hai cùng hữu hạn).

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Tính các giới hạn sau:  
a) $I = \lim_{x \to 2} \frac{x^2 - 5x + 6}{x^2 - 4}$  
b) $J = \lim_{x \to -\infty} \frac{\sqrt{4x^2 + x} - 1}{2x + 3}$

**Lời giải:**  
a) Khi $x \to 2$, tử và mẫu đều tiến về $0$ (dạng $\frac{0}{0}$). Phân tích nhân tử:
$$I = \lim_{x \to 2} \frac{(x - 2)(x - 3)}{(x - 2)(x + 2)} = \lim_{x \to 2} \frac{x - 3}{x + 2} = \frac{2 - 3}{2 + 2} = -\frac{1}{4}.$$
b) Khi $x \to -\infty$, ta có $x < 0$ nên $\sqrt{4x^2 + x} = |x|\sqrt{4 + \frac{1}{x}} = -x\sqrt{4 + \frac{1}{x}}$. Chia cả tử và mẫu cho $x$:
$$J = \lim_{x \to -\infty} \frac{-x\sqrt{4 + \frac{1}{x}} - 1}{2x + 3} = \lim_{x \to -\infty} \frac{-\sqrt{4 + \frac{1}{x}} - \frac{1}{x}}{2 + \frac{3}{x}} = \frac{-\sqrt{4 + 0} - 0}{2 + 0} = \frac{-2}{2} = -1.$$

### Ví dụ 2 (Vận dụng)
Tìm tất cả các giá trị thực của tham số $m$ để hàm số sau có giới hạn tại $x_0 = 1$:
$$f(x) = \begin{cases} \dfrac{\sqrt{x + 3} - 2}{x - 1} & \text{khi } x > 1 \\ mx - \dfrac{3}{4} & \text{khi } x \le 1 \end{cases}$$

**Lời giải:**  
- Tính giới hạn phải tại $x_0 = 1$ (dạng $\frac{0}{0}$, nhân liên hợp tử thức):
$$\lim_{x \to 1^+} f(x) = \lim_{x \to 1^+} \frac{\sqrt{x + 3} - 2}{x - 1} = \lim_{x \to 1^+} \frac{(x + 3) - 4}{(x - 1)(\sqrt{x + 3} + 2)} = \lim_{x \to 1^+} \frac{1}{\sqrt{x + 3} + 2} = \frac{1}{\sqrt{4} + 2} = \frac{1}{4}.$$
- Tính giới hạn trái tại $x_0 = 1$:
$$\lim_{x \to 1^-} f(x) = \lim_{x \to 1^-} \left(mx - \frac{3}{4}\right) = m - \frac{3}{4}.$$
- Hàm số $f(x)$ có giới hạn tại $x_0 = 1 \iff \lim_{x \to 1^+} f(x) = \lim_{x \to 1^-} f(x) \iff m - \frac{3}{4} = \frac{1}{4} \iff m = 1$.  
Vậy $m = 1$ là giá trị cần tìm.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Bẫy dấu khi $x \to -\infty$:** Luôn kiểm tra $\sqrt{x^2} = |x| = -x$ và $\sqrt{x^4} = x^2$ (bậc chẵn ngoài căn luôn dương).
> - **Tồn tại giới hạn tại $x_0$:** Không phụ thuộc vào giá trị $f(x_0)$ (hàm có thể không xác định tại $x_0$), chỉ cần $\lim_{x \to x_0^+} f(x) = \lim_{x \to x_0^-} f(x) = L \in \mathbb{R}$.
> - **Kiểm tra nhanh bằng máy tính cầm tay (CASIO):** Nhập biểu thức rồi `CALC` tại $x_0 \pm 10^{-6}$ (hoặc $\pm 10^8$ khi $x \to \pm\infty$) để đối chiếu kết quả tự luận.

---
[⬅ Quay lại danh mục chương](./README.md)