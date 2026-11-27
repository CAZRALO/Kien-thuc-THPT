# 📌 Chủ Đề: Đường Tiệm Cận Của Đồ Thị Hàm Số

> **Chương trình:** Toán Học 12 (GDPT 2018)  
> **Chương I: Ứng Dụng Đạo Hàm Khảo Sát và Vẽ Đồ Thị Hàm Số**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nắm vững định nghĩa đường tiệm cận ngang, đường tiệm cận đứng và đường tiệm cận xiên của đồ thị hàm số theo chương trình GDPT 2018.
- Thành thạo kỹ năng tính giới hạn vô cực và giới hạn một bên để xác định các đường tiệm cận của đồ thị hàm phân thức hữu tỉ và hàm chứa căn thức.
- Hiểu rõ cách tìm đường tiệm cận xiên bằng hai phương pháp: giới hạn tổng quát và phép chia đa thức.
- Xử lý chính xác các bài toán khử dạng vô định $\frac{0}{0}$ để tránh nhận nhầm tiệm cận đứng.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Đường tiệm cận ngang (TCN)
Đường thẳng $y = y_0$ gọi là **đường tiệm cận ngang** của đồ thị hàm số $y = f(x)$ nếu ít nhất một trong hai điều kiện sau được thỏa mãn:
$$\lim_{x \to +\infty} f(x) = y_0 \quad \text{hoặc} \quad \lim_{x \to -\infty} f(x) = y_0$$
> Đồ thị của một hàm số có **tối đa 2 đường tiệm cận ngang** (ứng với $x \to +\infty$ và $x \to -\infty$).

### 2. Đường tiệm cận đứng (TCĐ)
Đường thẳng $x = x_0$ gọi là **đường tiệm cận đứng** của đồ thị hàm số $y = f(x)$ nếu ít nhất một trong bốn điều kiện sau được thỏa mãn:
$$\lim_{x \to x_0^+} f(x) = +\infty; \quad \lim_{x \to x_0^+} f(x) = -\infty; \quad \lim_{x \to x_0^-} f(x) = +\infty; \quad \lim_{x \to x_0^-} f(x) = -\infty$$

### 3. Đường tiệm cận xiên (TCX)
Đường thẳng $y = ax + b$ ($a \ne 0$) gọi là **đường tiệm cận xiên** của đồ thị hàm số $y = f(x)$ nếu:
$$\lim_{x \to +\infty} [f(x) - (ax + b)] = 0 \quad \text{hoặc} \quad \lim_{x \to -\infty} [f(x) - (ax + b)] = 0$$

> **Cách xác định hệ số $a, b$ của tiệm cận xiên:**
> $$a = \lim_{x \to +\infty} \frac{f(x)}{x}, \qquad b = \lim_{x \to +\infty} [f(x) - ax]$$
> (Tương tự khi xét giới hạn $x \to -\infty$. Nếu $a = 0$ thì đường tiệm cận thu được là tiệm cận ngang chứ không phải tiệm cận xiên).

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Loại Hàm Số | Tiệm Cận Đứng (TCĐ) | Tiệm Cận Ngang (TCN) | Tiệm Cận Xiên (TCX) |
|:---|:---|:---|:---|
| **$y = \frac{ax + b}{cx + d}$** $(c \ne 0, ad - bc \ne 0)$ | $x = -\frac{d}{c}$ | $y = \frac{a}{c}$ | Không có |
| **$y = \frac{ax^2 + bx + c}{mx + n}$** $(a, m \ne 0$, không rút gọn được$)$ | $x = -\frac{n}{m}$ | Không có | $y = px + q$ (thương của phép chia đa thức tử cho mẫu) |
| **Phân thức $\frac{P(x)}{Q(x)}$** | Nghiệm $x_0$ của $Q(x)=0$ mà không bị triệt tiêu hết bậc ở $P(x)$ | $\text{bậc } P < \text{bậc } Q \implies y = 0$<br>$\text{bậc } P = \text{bậc } Q \implies y = \frac{a_n}{b_n}$ | Có khi $\text{bậc } P = \text{bậc } Q + 1$ |
| **Hàm chứa căn thức** | Kiểm tra điểm gián đoạn biên và nghiệm mẫu | Xét $\lim_{x \to +\infty}$ và $\lim_{x \to -\infty}$ riêng biệt | Tính $a = \lim \frac{f(x)}{x}$, $b = \lim [f(x)-ax]$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

### 1. Sơ đồ quy trình xác định 3 loại đường tiệm cận

```mermaid
flowchart TD
    A["Tìm tập xác định D của hàm số y = f(x)"] --> B["Xét các điểm x_0 làm mẫu = 0 hoặc biên khoảng mở"]
    B --> C["Tính giới hạn một bên tại x_0: nếu ra vô cực thì x = x_0 là TCĐ"]
    A --> D["Tính giới hạn khi x tiến tới +vô cực và -vô cực"]
    D -->|"Giới hạn hữu hạn y_0"| E["y = y_0 là đường TCN"]
    D -->|"Giới hạn vô cực"| F["Tính a = lim f(x)/x và b = lim (f(x) - ax)"]
    F -->|"a khác 0 và b hữu hạn"| G["y = ax + b là đường TCX"]
```

### 2. Hình biểu diễn: Đồ thị có tiệm cận đứng và tiệm cận xiên

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="arr4" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#94a3b8"/>
    </marker>
  </defs>
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <line x1="40" y1="150" x2="500" y2="150" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#arr4)"/>
  <line x1="210" y1="260" x2="210" y2="20" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#arr4)"/>
  <text x="505" y="155" fill="#cbd5e1" font-size="13">x</text>
  <text x="195" y="28" fill="#cbd5e1" font-size="13">y</text>

  <!-- Vertical asymptote x = x0 at x=270 -->
  <line x1="270" y1="20" x2="270" y2="260" stroke="#ef4444" stroke-width="2" stroke-dasharray="6,4"/>
  <text x="278" y="36" fill="#ef4444" font-size="12" font-weight="bold">TCĐ: x = x₀</text>

  <!-- Oblique asymptote y = ax + b passing through (270, 140) with slope up-right -->
  <line x1="80" y1="235" x2="460" y2="45" stroke="#22c55e" stroke-width="2" stroke-dasharray="6,4"/>
  <text x="415" y="42" fill="#22c55e" font-size="12" font-weight="bold">TCX: y = ax + b</text>

  <!-- Intersection center I -->
  <circle cx="270" cy="140" r="4" fill="#f59e0b"/>
  <text x="280" y="144" fill="#f59e0b" font-size="11">I</text>

  <!-- Left branch approaching x=270 (to +inf? no, below TCX to -inf) -->
  <path d="M 90 236 C 170 202, 240 200, 260 255" fill="none" stroke="#38bdf8" stroke-width="3"/>
  <!-- Right branch approaching x=270 (+inf) and TCX (as x -> +inf) -->
  <path d="M 280 25 C 295 100, 345 96, 455 43" fill="none" stroke="#38bdf8" stroke-width="3"/>

  <text x="125" y="55" fill="#cbd5e1" font-size="11">Nhánh đồ thị tiến sát tiệm cận</text>
  <text x="125" y="72" fill="#cbd5e1" font-size="11">khi x → x₀± hoặc x → ±∞</text>
</svg>
<br>
<em>Hình 4.1: Đồ thị hàm phân thức bậc 2/bậc 1 với tiệm cận đứng và tiệm cận xiên</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tìm tiệm cận của đồ thị hàm phân thức hữu tỉ
- **Phương pháp:**
  1. Tìm tập xác định $D$ (giải điều kiện mẫu khác $0$).
  2. Tính $\lim_{x \to \pm\infty} y$ để xác định TCN. Nếu bậc tử lớn hơn bậc mẫu đúng $1$ đơn vị, thực hiện chia đa thức $y = ax + b + \frac{r}{Q(x)}$ để suy ra TCX là $y = ax + b$.
  3. Tại mỗi nghiệm $x_0$ của mẫu, rút gọn nhân tử chung $(x - x_0)$ nếu tử cũng bằng $0$ (dạng $\frac{0}{0}$), rồi tính giới hạn một bên để kết luận $x = x_0$ có phải là TCĐ hay không.

### Dạng 2: Tìm tiệm cận của đồ thị hàm chứa căn thức
- **Phương pháp:**
  1. Tìm chính xác tập xác định $D$ (chú ý biểu thức trong căn $\ge 0$). Nếu $D$ là một đoạn hữu hạn $[a; b]$ thì đồ thị **không có TCN và TCX**.
  2. Khi tính giới hạn tại vô cực, đưa $x^2$ ra khỏi căn bậc hai theo quy tắc:
     $$\sqrt{x^2} = |x| = \begin{cases} x & \text{khi } x \to +\infty \\ -x & \text{khi } x \to -\infty \end{cases}$$
  3. Với TCX, áp dụng đúng cặp công thức $a = \lim_{x \to \pm\infty} \frac{f(x)}{x}$ và $b = \lim_{x \to \pm\infty} [f(x) - ax]$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Mức độ Nhận biết - Thông hiểu):
**Đề bài:** Tìm các đường tiệm cận đứng và tiệm cận ngang của đồ thị hàm số $y = \frac{2x - 1}{x + 1}$.

**Lời giải chi tiết:**
1. **Tập xác định:** $D = \mathbb{R} \setminus \{-1\}$.
2. **Tìm tiệm cận ngang:**
   $$\lim_{x \to +\infty} \frac{2x - 1}{x + 1} = \lim_{x \to +\infty} \frac{2 - \frac{1}{x}}{1 + \frac{1}{x}} = 2$$
   $$\lim_{x \to -\infty} \frac{2x - 1}{x + 1} = 2$$
   Vậy đồ thị có **tiệm cận ngang** là đường thẳng $y = 2$.
3. **Tìm tiệm cận đứng:**
   Tại $x = -1$, tử thức nhận giá trị $2(-1) - 1 = -3 < 0$, mẫu thức $x + 1 \to 0$:
   $$\lim_{x \to -1^+} \frac{2x - 1}{x + 1} = -\infty, \qquad \lim_{x \to -1^-} \frac{2x - 1}{x + 1} = +\infty$$
   Vậy đồ thị có **tiệm cận đứng** là đường thẳng $x = -1$.

---

### Ví dụ 2 (Mức độ Vận dụng):
**Đề bài:** Tìm các đường tiệm cận của đồ thị hàm số $y = \frac{x^2 - 3x + 4}{x - 2}$.

**Lời giải chi tiết:**
1. **Tập xác định:** $D = \mathbb{R} \setminus \{2\}$.
2. **Tìm tiệm cận đứng:**
   Tại $x = 2$, tử thức bằng $2^2 - 3(2) + 4 = 2 > 0$, mẫu thức $x - 2 \to 0$:
   $$\lim_{x \to 2^+} \frac{x^2 - 3x + 4}{x - 2} = +\infty, \qquad \lim_{x \to 2^-} \frac{x^2 - 3x + 4}{x - 2} = -\infty$$
   Suy ra đồ thị có **tiệm cận đứng** $x = 2$.
3. **Tìm tiệm cận ngang / tiệm cận xiên:**
   Ta có $\lim_{x \to \pm\infty} \frac{x^2 - 3x + 4}{x - 2} = \pm\infty$ nên đồ thị không có tiệm cận ngang.  
   Thực hiện phép chia đa thức tử cho mẫu:
   $$y = \frac{(x - 2)(x - 1) + 2}{x - 2} = x - 1 + \frac{2}{x - 2}$$
   Xét hiệu:
   $$\lim_{x \to +\infty} [y - (x - 1)] = \lim_{x \to +\infty} \frac{2}{x - 2} = 0$$
   (Tương tự khi $x \to -\infty$).
4. **Kết luận:** Đồ thị hàm số có một **tiệm cận đứng** $x = 2$ và một **tiệm cận xiên** $y = x - 1$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Sai lầm kinh điển về TCĐ:** Nghiệm của mẫu thức chỉ là **ứng viên** cho TCĐ. Nếu nghiệm đó cũng là nghiệm của tử thức và rút gọn hết nhân tử ở mẫu thì **không phải** TCĐ (ví dụ $y = \frac{x^2 - 1}{x - 1}$ không có TCĐ).
> - **Mẹo tìm nhanh TCX của hàm bậc 2 / bậc 1:** Chia đa thức lấy phần thương $ax + b$, bỏ phần dư $\frac{r}{mx + n}$, ngay lập tức có TCX $y = ax + b$.
> - **Cẩn trọng dấu khi rút căn:** Khi $x \to -\infty$, $\sqrt{x^2 + bx + c} = -x\sqrt{1 + \frac{b}{x} + \frac{c}{x^2}}$ (luôn nhớ dấu trừ trước $x$).
> - **Không cùng tồn tại về một phía:** Tại một đầu vô cực ($+\infty$ hoặc $-\infty$), đồ thị **không thể** vừa có tiệm cận ngang vừa có tiệm cận xiên.

---
[⬅ Quay lại danh mục chương](./README.md)
