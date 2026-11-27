# 📌 Chủ Đề: Cực Trị Của Hàm Số

> **Chương trình:** Toán Học 12 (GDPT 2018)  
> **Chương I: Ứng Dụng Đạo Hàm Khảo Sát và Vẽ Đồ Thị Hàm Số**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Hiểu rõ định nghĩa điểm cực đại, điểm cực tiểu, giá trị cực đại, giá trị cực tiểu của hàm số và phân biệt với điểm cực trị của đồ thị hàm số.
- Nắm vững điều kiện cần và hai quy tắc tìm cực trị (Quy tắc 1 dựa vào sự đổi dấu của $f'(x)$ và Quy tắc 2 dựa vào dấu của $f''(x_0)$).
- Thành thạo cách lập bảng biến thiên để xác định cực trị của hàm đa thức, hàm phân thức hữu tỉ và hàm chứa căn thức.
- Vận dụng kiến thức về cực trị để giải quyết các bài toán tìm tham số $m$ thỏa mãn điều kiện cực trị cho trước.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Khái niệm cực trị của hàm số
Cho hàm số $y = f(x)$ xác định và liên tục trên khoảng $(a; b)$ (có thể $a = -\infty, b = +\infty$) và điểm $x_0 \in (a; b)$:
- Nếu tồn tại số $h > 0$ sao cho $(x_0 - h; x_0 + h) \subset (a; b)$ và $f(x) < f(x_0)$ với mọi $x \in (x_0 - h; x_0 + h) \setminus \{x_0\}$ thì hàm số $f(x)$ đạt **cực đại** tại $x_0$.
- Nếu tồn tại số $h > 0$ sao cho $(x_0 - h; x_0 + h) \subset (a; b)$ và $f(x) > f(x_0)$ với mọi $x \in (x_0 - h; x_0 + h) \setminus \{x_0\}$ thì hàm số $f(x)$ đạt **cực tiểu** tại $x_0$.

> **Phân biệt thuật ngữ chuẩn:**
> - $x_0$ gọi là **điểm cực đại (hoặc điểm cực tiểu) của hàm số**.
> - $y_0 = f(x_0)$ gọi là **giá trị cực đại** ($y_{\text{CĐ}}$) hoặc **giá trị cực tiểu** ($y_{\text{CT}}$) của hàm số.
> - Điểm $M(x_0; f(x_0))$ gọi là **điểm cực trị của đồ thị hàm số**.

### 2. Điều kiện cần để hàm số đạt cực trị
Nếu hàm số $y = f(x)$ có đạo hàm tại $x_0$ và đạt cực trị tại $x_0$ thì:
$$f'(x_0) = 0$$

> **Lưu ý quan trọng:** Điều ngược lại **không đúng**. Tại $x_0$ có $f'(x_0) = 0$ nhưng hàm số có thể không đạt cực trị (ví dụ $y = x^3$ tại $x = 0$). Ngoài ra, hàm số vẫn có thể đạt cực trị tại điểm $x_0$ **không có đạo hàm** nếu hàm liên tục tại $x_0$ và đạo hàm đổi dấu qua $x_0$ (ví dụ $y = |x|$ tại $x = 0$).

### 3. Điều kiện đủ để hàm số đạt cực trị
- **Quy tắc 1 (Dựa vào sự đổi dấu của $f'(x)$):**  
  Giả sử hàm số $y = f(x)$ liên tục trên $(x_0 - h; x_0 + h)$ và có đạo hàm trên $(x_0 - h; x_0 + h) \setminus \{x_0\}$:
  1. Nếu $f'(x)$ đổi dấu từ **dương sang âm** khi $x$ đi qua $x_0$ thì $x_0$ là **điểm cực đại**.
  2. Nếu $f'(x)$ đổi dấu từ **âm sang dương** khi $x$ đi qua $x_0$ thì $x_0$ là **điểm cực tiểu**.
- **Quy tắc 2 (Dựa vào đạo hàm cấp hai $f''(x_0)$):**  
  Giả sử hàm số $y = f(x)$ có đạo hàm cấp hai trong khoảng $(x_0 - h; x_0 + h)$ và $f'(x_0) = 0$:
  1. Nếu $f''(x_0) < 0$ thì $x_0$ là **điểm cực đại** của hàm số.
  2. Nếu $f''(x_0) > 0$ thì $x_0$ là **điểm cực tiểu** của hàm số.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Nội Dung | Công Thức / Điều Kiện | Ghi Chú Quan Trọng |
|:---|:---|:---|
| **Quy tắc 1 (Bảng biến thiên)** | $f'(x): (+) \to 0 \text{ (hoặc } \parallel \text{)} \to (-)$ | Đạt **cực đại** tại $x_0$ |
| **Quy tắc 1 (Bảng biến thiên)** | $f'(x): (-) \to 0 \text{ (hoặc } \parallel \text{)} \to (+)$ | Đạt **cực tiểu** tại $x_0$ |
| **Quy tắc 2 (Đạo hàm cấp 2)** | $\begin{cases} f'(x_0) = 0 \\ f''(x_0) < 0 \end{cases}$ | Đạt **cực đại** tại $x_0$ |
| **Quy tắc 2 (Đạo hàm cấp 2)** | $\begin{cases} f'(x_0) = 0 \\ f''(x_0) > 0 \end{cases}$ | Đạt **cực tiểu** tại $x_0$ |
| **Hàm bậc ba có 2 cực trị** | $y = ax^3 + bx^2 + cx + d \implies b^2 - 3ac > 0$ | Tương đương $y' = 0$ có 2 nghiệm phân biệt |
| **Hàm phân thức bậc 2 / bậc 1** | $y = \frac{ax^2 + bx + c}{mx + n}$ có 2 cực trị | Phương trình $y' = 0$ có 2 nghiệm phân biệt $\ne -\frac{n}{m}$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

### 1. Sơ đồ quy trình tìm cực trị theo Quy tắc 1 và Quy tắc 2

```mermaid
flowchart TD
    A["Tìm tập xác định D và tính đạo hàm f'(x)"] --> B["Tìm các điểm x_i làm f'(x)=0 hoặc f'(x) không xác định"]
    B --> C{"Chọn quy tắc kiểm tra"}
    C -->|"Quy tắc 1: Hàm tổng quát"| D["Lập bảng biến thiên xét dấu f'(x)"]
    D --> E["Đổi dấu + sang - : Cực đại | - sang + : Cực tiểu"]
    C -->|"Quy tắc 2: Hàm khả vi cấp 2 tại x_0"| F["Tính f''(x_0) tại nghiệm f'(x_0)=0"]
    F --> G["f''(x_0) &lt; 0: Cực đại | f''(x_0) &gt; 0: Cực tiểu"]
```

### 2. Hình biểu diễn: Đồ thị hàm số tại điểm cực đại và điểm cực tiểu

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="arr2" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#94a3b8"/>
    </marker>
  </defs>
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <line x1="40" y1="225" x2="505" y2="225" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#arr2)"/>
  <line x1="75" y1="250" x2="75" y2="25" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#arr2)"/>
  <text x="508" y="230" fill="#cbd5e1" font-size="13">x</text>
  <text x="60" y="32" fill="#cbd5e1" font-size="13">y</text>

  <!-- Cubic-like curve -->
  <path d="M 95 215 C 145 90, 175 75, 210 75 C 250 75, 295 190, 345 190 C 385 190, 420 120, 465 40" fill="none" stroke="#38bdf8" stroke-width="3"/>

  <!-- Local Max at (210, 75) -->
  <line x1="150" y1="75" x2="270" y2="75" stroke="#22c55e" stroke-width="2" stroke-dasharray="5,4"/>
  <line x1="210" y1="75" x2="210" y2="225" stroke="#64748b" stroke-dasharray="3,3"/>
  <circle cx="210" cy="75" r="5" fill="#22c55e"/>
  <text x="210" y="55" fill="#22c55e" font-size="12" font-weight="bold" text-anchor="middle">Cực đại (f'(x₁)=0, f''(x₁) &lt; 0)</text>
  <text x="210" y="242" fill="#e2e8f0" font-size="12" text-anchor="middle">x₁</text>
  <text x="148" y="130" fill="#38bdf8" font-size="11">f'(x) &gt; 0</text>
  <text x="276" y="122" fill="#f59e0b" font-size="11">f'(x) &lt; 0</text>

  <!-- Local Min at (345, 190) -->
  <line x1="285" y1="190" x2="405" y2="190" stroke="#ef4444" stroke-width="2" stroke-dasharray="5,4"/>
  <line x1="345" y1="190" x2="345" y2="225" stroke="#64748b" stroke-dasharray="3,3"/>
  <circle cx="345" cy="190" r="5" fill="#ef4444"/>
  <text x="345" y="212" fill="#ef4444" font-size="12" font-weight="bold" text-anchor="middle">Cực tiểu (f'(x₂)=0, f''(x₂) &gt; 0)</text>
  <text x="345" y="242" fill="#e2e8f0" font-size="12" text-anchor="middle">x₂</text>
  <text x="435" y="130" fill="#38bdf8" font-size="11">f'(x) &gt; 0</text>
</svg>
<br>
<em>Hình 2.1: Sự đổi dấu của f'(x) và tiếp tuyến nằm ngang tại các điểm cực trị</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tìm các điểm cực trị của hàm số cho trước
- **Phương pháp:**
  1. Tìm tập xác định $D$ và tính đạo hàm $f'(x)$.
  2. Tìm các điểm $x_i \in D$ tại đó $f'(x_i) = 0$ hoặc $f'(x)$ không xác định.
  3. Dùng **Quy tắc 1** (lập bảng biến thiên xét dấu $f'(x)$) hoặc **Quy tắc 2** (tính $f''(x_i)$) để kết luận điểm cực đại, điểm cực tiểu và giá trị cực trị tương ứng.

### Dạng 2: Tìm tham số $m$ để hàm số đạt cực trị tại điểm $x_0$ cho trước
- **Phương pháp:**
  1. Tính $f'(x)$ và $f''(x)$.
  2. Thiết lập điều kiện cần: $f'(x_0) = 0 \implies$ giải phương trình tìm các giá trị $m$.
  3. **Thử lại điều kiện đủ** (bước bắt buộc): thay từng giá trị $m$ vừa tìm được vào $f''(x_0)$ (hoặc lập bảng xét dấu $f'(x)$) để kiểm tra đúng tính chất cực đại ($f''(x_0) < 0$) hay cực tiểu ($f''(x_0) > 0$). Nếu $f''(x_0) = 0$, bắt buộc xét dấu $f'(x)$ quanh $x_0$.

### Dạng 3: Tìm tham số $m$ để hàm số có $k$ cực trị (hoặc thỏa mãn điều kiện cực trị)
- **Phương pháp:**
  - Hàm bậc ba $y = ax^3 + bx^2 + cx + d$ ($a \ne 0$) có 2 cực trị $\iff y' = 0$ có 2 nghiệm phân biệt $\iff \Delta' = b^2 - 3ac > 0$.
  - Sử dụng định lí Vi-ét cho phương trình $y' = 0$ để xử lý các hệ thức liên quan đến $x_{\text{CĐ}}, x_{\text{CT}}$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Mức độ Nhận biết - Thông hiểu):
**Đề bài:** Tìm các điểm cực trị và giá trị cực trị của hàm số $y = x^3 - 3x^2 - 9x + 5$.

**Lời giải chi tiết:**
1. **Tập xác định:** $D = \mathbb{R}$.
2. **Đạo hàm:**
   $$y' = 3x^2 - 6x - 9 = 3(x + 1)(x - 3)$$
   $$y' = 0 \iff \left[\begin{array}{l} x = -1 \\ x = 3 \end{array}\right.$$
3. **Bảng biến thiên:**

| $x$ | $-\infty$ | | $-1$ | | $3$ | | $+\infty$ |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| $y'$ | | $+$ | $0$ | $-$ | $0$ | $+$ | |
| $y$ | $-\infty$ | $\nearrow$ | $10$ | $\searrow$ | $-22$ | $\nearrow$ | $+\infty$ |

4. **Kết luận:**
   - Hàm số đạt **cực đại** tại $x_{\text{CĐ}} = -1$, giá trị cực đại $y_{\text{CĐ}} = 10$.
   - Hàm số đạt **cực tiểu** tại $x_{\text{CT}} = 3$, giá trị cực tiểu $y_{\text{CT}} = -22$.

---

### Ví dụ 2 (Mức độ Vận dụng):
**Đề bài:** Tìm tất cả các giá trị thực của tham số $m$ để hàm số $y = \frac{1}{3}x^3 - mx^2 + (m^2 - m + 1)x + 1$ đạt cực đại tại $x = 1$.

**Lời giải chi tiết:**
1. **Tập xác định:** $D = \mathbb{R}$.
2. **Đạo hàm cấp một và cấp hai:**
   $$y' = x^2 - 2mx + m^2 - m + 1$$
   $$y'' = 2x - 2m$$
3. **Điều kiện cần:** Để hàm số đạt cực đại tại $x = 1$ thì trước hết:
   $$y'(1) = 0 \iff 1 - 2m + m^2 - m + 1 = 0 \iff m^2 - 3m + 2 = 0 \iff \left[\begin{array}{l} m = 1 \\ m = 2 \end{array}\right.$$
4. **Kiểm tra điều kiện đủ:**
   - Với $m = 1$: $y' = x^2 - 2x + 1 = (x - 1)^2 \ge 0, \forall x \in \mathbb{R}$. Vì $y'$ không đổi dấu khi đi qua $x = 1$ nên hàm số không đạt cực trị tại $x = 1$ (loại $m = 1$).
   - Với $m = 2$: $y''(1) = 2(1) - 2(2) = -2 < 0$. Theo Quy tắc 2, hàm số đạt cực đại tại $x = 1$ (nhận $m = 2$).
5. **Kết luận:** $m = 2$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Không đánh đồng nghiệm $f'(x_0) = 0$ với cực trị:** Nghiệm kép của $f'(x) = 0$ làm đạo hàm **không đổi dấu**, do đó không phải là điểm cực trị.
> - **Hàm bậc ba $y = ax^3 + bx^2 + cx + d$:** Chỉ có $0$ cực trị (khi $b^2 - 3ac \le 0$) hoặc $2$ cực trị (khi $b^2 - 3ac > 0$), không bao giờ có $1$ cực trị.
> - **Hàm phân thức bậc nhất trên bậc nhất $y = \frac{ax + b}{cx + d}$:** Không có cực trị vì $y' = \frac{ad - bc}{(cx + d)^2}$ luôn giữ nguyên một dấu trên từng khoảng xác định.
> - **Cẩn trọng khi đọc đề trắc nghiệm:** Phân biệt rõ *"điểm cực đại của hàm số"* ($x_{\text{CĐ}}$), *"giá trị cực đại"* ($y_{\text{CĐ}}$) và *"điểm cực đại của đồ thị hàm số"* ($M(x_{\text{CĐ}}; y_{\text{CĐ}})$).

---
[⬅ Quay lại danh mục chương](./README.md)
