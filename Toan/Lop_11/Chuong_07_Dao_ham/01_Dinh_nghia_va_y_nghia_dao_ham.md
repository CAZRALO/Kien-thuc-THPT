# 📌 Chủ Đề: Định Nghĩa Và Ý Nghĩa Của Đạo Hàm

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương VII: Đạo Hàm**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nhận biết được khái niệm đạo hàm của hàm số tại một điểm và trên một khoảng thông qua giới hạn của tỉ số số gia.
- Tính được đạo hàm của một số hàm số đơn giản bằng định nghĩa; hiểu mối liên hệ giữa tính có đạo hàm và tính liên tục.
- Nắm vững ý nghĩa hình học của đạo hàm (hệ số góc của tiếp tuyến) và viết được phương trình tiếp tuyến của đồ thị hàm số tại một điểm hoặc thỏa mãn điều kiện hệ số góc.
- Vận dụng được ý nghĩa vật lí của đạo hàm (vận tốc tức thời, cường độ dòng điện tức thời) để giải quyết các bài toán thực tiễn.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Định nghĩa đạo hàm tại một điểm
Cho hàm số $y = f(x)$ xác định trên khoảng $(a; b)$ và điểm $x_0 \in (a; b)$.  
Nếu tồn tại giới hạn hữu hạn
$$\lim_{x \to x_0} \frac{f(x) - f(x_0)}{x - x_0}$$
thì giới hạn đó được gọi là **đạo hàm** của hàm số $y = f(x)$ tại điểm $x_0$, kí hiệu là $f'(x_0)$ hoặc $y'(x_0)$.

Đặt $\Delta x = x - x_0$ (số gia của đối số) và $\Delta y = f(x_0 + \Delta x) - f(x_0)$ (số gia của hàm số), khi đó:
$$f'(x_0) = \lim_{\Delta x \to 0} \frac{\Delta y}{\Delta x} = \lim_{\Delta x \to 0} \frac{f(x_0 + \Delta x) - f(x_0)}{\Delta x}$$

> [!NOTE]
> **Quan hệ giữa tính có đạo hàm và tính liên tục:** Nếu hàm số $y = f(x)$ có đạo hàm tại $x_0$ thì nó **liên tục** tại $x_0$. Ngược lại, một hàm số liên tục tại $x_0$ chưa chắc có đạo hàm tại $x_0$ (ví dụ $y = |x|$ liên tục tại $x = 0$ nhưng không có đạo hàm tại $x = 0$).

### 2. Đạo hàm trên một khoảng
Hàm số $y = f(x)$ được gọi là có đạo hàm trên khoảng $(a; b)$ nếu nó có đạo hàm tại mọi điểm $x \in (a; b)$. Khi đó, hàm số gán mỗi $x \in (a; b)$ với $f'(x)$ được gọi là **hàm số đạo hàm** của $f(x)$, kí hiệu $y' = f'(x)$.

### 3. Ý nghĩa hình học của đạo hàm
Cho đồ thị $(C)$ của hàm số $y = f(x)$ có đạo hàm tại $x_0$. Điểm $M_0(x_0; f(x_0)) \in (C)$:
- Đạo hàm $f'(x_0)$ là **hệ số góc** $k$ của tiếp tuyến của đồ thị $(C)$ tại tiếp điểm $M_0(x_0; f(x_0))$: $k = f'(x_0)$.
- Khi $M(x; f(x))$ tiến dần về $M_0$, cát tuyến $M_0M$ quay dần về vị trí giới hạn là tiếp tuyến $M_0T$.

### 4. Ý nghĩa vật lí của đạo hàm
| Đại lượng vật lí | Hàm số phụ thuộc thời gian | Biểu thức đạo hàm | Ý nghĩa tức thời tại $t_0$ |
| :--- | :--- | :--- | :--- |
| Chuyển động thẳng | Quãng đường $s = s(t)$ ($\text{m}$) | $v(t_0) = s'(t_0)$ | Vận tốc tức thời ($\text{m/s}$) |
| Dòng điện biến thiên | Điện lượng $q = q(t)$ ($\text{C}$) | $I(t_0) = q'(t_0)$ | Cường độ dòng điện tức thời ($\text{A}$) |

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Tên công thức | Biểu thức toán học | Giải thích kí hiệu |
| :--- | :--- | :--- |
| **Định nghĩa đạo hàm (dạng 1)** | $$f'(x_0) = \lim_{x \to x_0} \frac{f(x) - f(x_0)}{x - x_0}$$ | $x_0 \in (a; b)$ là điểm xét đạo hàm |
| **Định nghĩa đạo hàm (dạng 2)** | $$f'(x_0) = \lim_{\Delta x \to 0} \frac{f(x_0 + \Delta x) - f(x_0)}{\Delta x}$$ | $\Delta x$: số gia đối số; $\Delta y$: số gia hàm số |
| **Hệ số góc tiếp tuyến** | $$k = f'(x_0)$$ | $k$: hệ số góc tiếp tuyến tại $M_0(x_0; y_0)$ |
| **Phương trình tiếp tuyến tại $M_0$** | $$y - y_0 = f'(x_0)(x - x_0)$$ | $y_0 = f(x_0)$ là tung độ tiếp điểm |
| **Vận tốc tức thời** | $$v(t_0) = s'(t_0) = \lim_{\Delta t \to 0} \frac{s(t_0 + \Delta t) - s(t_0)}{\Delta t}$$ | $s$: mét ($\text{m}$), $t$: giây ($\text{s}$), $v$: $\text{m/s}$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Đạo hàm f'(x0)"] --> B["Định nghĩa giới hạn"]
    A --> C["Ý nghĩa Hình học"]
    A --> D["Ý nghĩa Vật lí"]
    B --> B1["lim (f(x) - f(x0)) / (x - x0) khi x -> x0"]
    B --> B2["Có đạo hàm -> Liên tục tại x0"]
    C --> C1["Hệ số góc tiếp tuyến k = f'(x0)"]
    C --> C2["PT tiếp tuyến: y - y0 = f'(x0)(x - x0)"]
    D --> D1["Vận tốc tức thời v(t0) = s'(t0)"]
    D --> D2["Cường độ dòng điện I(t0) = q'(t0)"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <line x1="60" y1="230" x2="490" y2="230" stroke="#64748b" stroke-width="1.5"/>
  <line x1="90" y1="255" x2="90" y2="25" stroke="#64748b" stroke-width="1.5"/>
  <text x="480" y="248" fill="#94a3b8" font-size="13" font-family="sans-serif">x</text>
  <text x="72" y="34" fill="#94a3b8" font-size="13" font-family="sans-serif">y</text>
  <path d="M 110 210 Q 250 190 420 50" fill="none" stroke="#38bdf8" stroke-width="3"/>
  <text x="425" y="52" fill="#38bdf8" font-size="13" font-family="sans-serif">(C): y = f(x)</text>
  <line x1="120" y1="230" x2="360" y2="90" stroke="#22c55e" stroke-width="2.5"/>
  <text x="366" y="94" fill="#22c55e" font-size="12" font-family="sans-serif">Tiếp tuyến (k = f'(x0))</text>
  <line x1="185" y1="196" x2="405" y2="45" stroke="#f59e0b" stroke-width="1.8" stroke-dasharray="6,4"/>
  <text x="275" y="55" fill="#f59e0b" font-size="12" font-family="sans-serif">Cát tuyến M0M</text>
  <line x1="210" y1="178" x2="210" y2="230" stroke="#475569" stroke-width="1" stroke-dasharray="4,4"/>
  <line x1="90" y1="178" x2="210" y2="178" stroke="#475569" stroke-width="1" stroke-dasharray="4,4"/>
  <line x1="350" y1="83" x2="350" y2="230" stroke="#475569" stroke-width="1" stroke-dasharray="4,4"/>
  <line x1="90" y1="83" x2="350" y2="83" stroke="#475569" stroke-width="1" stroke-dasharray="4,4"/>
  <circle cx="210" cy="178" r="5" fill="#ef4444"/>
  <circle cx="350" cy="83" r="5" fill="#f59e0b"/>
  <text x="200" y="248" fill="#e2e8f0" font-size="12" font-family="sans-serif">x0</text>
  <text x="330" y="248" fill="#e2e8f0" font-size="12" font-family="sans-serif">x0 + Δx</text>
  <text x="48" y="182" fill="#e2e8f0" font-size="12" font-family="sans-serif">f(x0)</text>
  <text x="24" y="87" fill="#e2e8f0" font-size="12" font-family="sans-serif">f(x0+Δx)</text>
  <text x="172" y="168" fill="#ef4444" font-size="13" font-weight="bold" font-family="sans-serif">M0</text>
  <text x="358" y="78" fill="#f59e0b" font-size="13" font-weight="bold" font-family="sans-serif">M</text>
  <text x="240" y="268" fill="#94a3b8" font-size="11" font-family="sans-serif">Khi M -&gt; M0 (Δx -&gt; 0), cát tuyến tiến về tiếp tuyến</text>
</svg>
<br><em>Hình 1: Cát tuyến M₀M tiến dần về tiếp tuyến tại M₀ khi Δx → 0.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính đạo hàm tại $x_0$ bằng định nghĩa
- **Bước 1:** Tính $f(x_0)$ và lập tỉ số $\frac{f(x) - f(x_0)}{x - x_0}$ (hoặc $\frac{\Delta y}{\Delta x}$).
- **Bước 2:** Rút gọn nhân tử $x - x_0$ (khử dạng vô định $\frac{0}{0}$ bằng phân tích nhân tử hoặc nhân liên hợp).
- **Bước 3:** Tính giới hạn khi $x \to x_0$ (hoặc $\Delta x \to 0$) để kết luận $f'(x_0)$.

### Dạng 2: Viết phương trình tiếp tuyến của đồ thị $(C): y = f(x)$
- **Trường hợp 1 (Biết tiếp điểm $M_0(x_0; y_0)$):** Tính $f'(x_0)$ rồi thay vào $y - y_0 = f'(x_0)(x - x_0)$.
- **Trường hợp 2 (Biết hệ số góc $k$):** Giải phương trình $f'(x_0) = k$ tìm $x_0$, tính $y_0 = f(x_0)$ và viết phương trình tiếp tuyến (kiểm tra điều kiện không trùng với đường thẳng cho trước nếu đề yêu cầu song song).

### Dạng 3: Bài toán vận tốc tức thời, cường độ dòng điện
- Xác định hàm $s(t)$ hoặc $q(t)$, tính đạo hàm $s'(t_0)$ hoặc $q'(t_0)$ tại thời điểm $t_0$ kèm đơn vị chuẩn.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Cho hàm số $f(x) = x^2 - 3x + 2$ có đồ thị $(C)$. Tính $f'(2)$ bằng định nghĩa và viết phương trình tiếp tuyến của $(C)$ tại điểm $M(2; 0)$.

**Lời giải:**
- Ta có $f(2) = 2^2 - 3 \cdot 2 + 2 = 0$.
- Với $x \neq 2$, xét tỉ số:
  $$\frac{f(x) - f(2)}{x - 2} = \frac{x^2 - 3x + 2}{x - 2} = \frac{(x - 2)(x - 1)}{x - 2} = x - 1$$
- Lấy giới hạn khi $x \to 2$:
  $$f'(2) = \lim_{x \to 2} (x - 1) = 2 - 1 = 1$$
- Phương trình tiếp tuyến của $(C)$ tại $M(2; 0)$ là:
  $$y - 0 = 1(x - 2) \iff y = x - 2$$

### Ví dụ 2 (Vận dụng)
Cho hàm số $y = f(x) = \frac{2x - 1}{x - 1}$ có đồ thị $(C)$. Viết phương trình tiếp tuyến của $(C)$, biết tiếp tuyến đó song song với đường thẳng $d: x + y - 3 = 0$.

**Lời giải:**
- Đường thẳng $d: y = -x + 3$ có hệ số góc $k_d = -1$. Vì tiếp tuyến $\Delta \parallel d$ nên hệ số góc của $\Delta$ là $k = f'(x_0) = -1$.
- Với $x_0 \neq 1$, tính đạo hàm tại $x_0$ bằng định nghĩa:
  $$f'(x_0) = \lim_{x \to x_0} \frac{\frac{2x - 1}{x - 1} - \frac{2x_0 - 1}{x_0 - 1}}{x - x_0} = \lim_{x \to x_0} \frac{(2x - 1)(x_0 - 1) - (2x_0 - 1)(x - 1)}{(x - 1)(x_0 - 1)(x - x_0)}$$
  $$= \lim_{x \to x_0} \frac{-(x - x_0)}{(x - 1)(x_0 - 1)(x - x_0)} = \lim_{x \to x_0} \frac{-1}{(x - 1)(x_0 - 1)} = -\frac{1}{(x_0 - 1)^2}$$
- Giải điều kiện $f'(x_0) = -1$:
  $$-\frac{1}{(x_0 - 1)^2} = -1 \iff (x_0 - 1)^2 = 1 \iff \left[\begin{array}{l} x_0 = 2 \\ x_0 = 0 \end{array}\right.$$
- Với $x_0 = 2 \Rightarrow y_0 = \frac{2(2) - 1}{2 - 1} = 3$. Phương trình tiếp tuyến: $y = -1(x - 2) + 3 \iff y = -x + 5$ (thỏa mãn $\Delta \parallel d$).
- Với $x_0 = 0 \Rightarrow y_0 = \frac{-1}{-1} = 1$. Phương trình tiếp tuyến: $y = -1(x - 0) + 1 \iff y = -x + 1$ (thỏa mãn $\Delta \parallel d$).
- **Kết luận:** Có hai tiếp tuyến thỏa mãn là $y = -x + 5$ và $y = -x + 1$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo & Lưu ý vàng:**
> - **Bản chất đạo hàm:** $f'(x_0)$ là **tốc độ biến thiên tức thời** của $f(x)$ tại $x_0$ (hình học là hệ số góc tiếp tuyến, vật lí là vận tốc tức thời).
> - **Lỗi sai thường gặp:** Quên kiểm tra điều kiện **không trùng** đường thẳng cho trước khi viết phương trình tiếp tuyến **song song**; nhầm giữa tiếp tuyến **tại** điểm $M(x_0; y_0)$ với tiếp tuyến **đi qua** điểm $A(x_A; y_A)$.
> - **Mẹo trắc nghiệm:** Hai đường thẳng vuông góc với nhau có tích hệ số góc $k_1 \cdot k_2 = -1$; hai đường thẳng song song có $k_1 = k_2$ và tung độ gốc khác nhau.

---
[⬅ Quay lại danh mục chương](./README.md)
