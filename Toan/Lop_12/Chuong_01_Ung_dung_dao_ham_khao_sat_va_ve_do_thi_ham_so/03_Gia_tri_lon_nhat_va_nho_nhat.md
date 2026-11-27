# 📌 Chủ Đề: Giá Trị Lớn Nhất Và Giá Trị Nhỏ Nhất Của Hàm Số

> **Chương trình:** Toán Học 12 (GDPT 2018)  
> **Chương I: Ứng Dụng Đạo Hàm Khảo Sát và Vẽ Đồ Thị Hàm Số**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Hiểu chính xác định nghĩa giá trị lớn nhất (GTLN) và giá trị nhỏ nhất (GTNN) của hàm số trên một tập hợp $D$.
- Nắm vững định lý tồn tại GTLN và GTNN của hàm số liên tục trên một đoạn $[a; b]$.
- Thành thạo phương pháp tìm GTLN, GTNN trên đoạn $[a; b]$ bằng đạo hàm và trên khoảng mở / nửa khoảng bằng bảng biến thiên.
- Vận dụng linh hoạt các kỹ thuật đặt ẩn phụ và đánh giá hàm số để giải các bài toán GTLN, GTNN chứa tham số.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Định nghĩa giá trị lớn nhất và giá trị nhỏ nhất
Cho hàm số $y = f(x)$ xác định trên tập hợp $D$:
- Số $M$ được gọi là **giá trị lớn nhất** của hàm số $y = f(x)$ trên $D$, kí hiệu $M = \max_{x \in D} f(x)$, nếu:
  $$f(x) \le M, \forall x \in D \quad \text{và} \quad \exists x_0 \in D : f(x_0) = M$$
- Số $m$ được gọi là **giá trị nhỏ nhất** của hàm số $y = f(x)$ trên $D$, kí hiệu $m = \min_{x \in D} f(x)$, nếu:
  $$f(x) \ge m, \forall x \in D \quad \text{và} \quad \exists x_0 \in D : f(x_0) = m$$

> **Lưu ý:** Cần kiểm tra điều kiện **tồn tại dấu bằng** tại một điểm $x_0 \in D$. Trên một khoảng mở $(a; b)$, hàm số có thể bị chặn nhưng **không có** GTLN hoặc GTNN (ví dụ $y = x$ trên $(0; 1)$ không có $\max$ và $\min$).

### 2. Định lý tồn tại trên đoạn $[a; b]$
Mọi hàm số liên tục trên một đoạn $[a; b]$ đều có giá trị lớn nhất và giá trị nhỏ nhất trên đoạn đó.

### 3. Quy trình tìm GTLN - GTNN theo miền xét
- **Trường hợp 1: Trên đoạn $[a; b]$** (với $f$ liên tục trên $[a; b]$, có đạo hàm trên $(a; b)$ trừ hữu hạn điểm): Không cần lập bảng biến thiên, chỉ cần tìm các điểm tới hạn thuộc $(a; b)$ rồi so sánh giá trị hàm số tại các điểm này và hai đầu mút $a, b$.
- **Trường hợp 2: Trên khoảng mở $(a; b)$ hoặc nửa khoảng $[a; b)$, $(-\infty; b]$:** Bắt buộc **lập bảng biến thiên** (kết hợp tính giới hạn một bên hoặc tại vô cực) để xác định giá trị lớn nhất, nhỏ nhất (nếu tồn tại).

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Dạng Miền Xét | Công Thức / Quy Tắc Tìm | Điều Kiện Áp Dụng |
|:---|:---|:---|
| **Đoạn $[a; b]$** | $M = \max\{f(a), f(b), f(x_1), \dots, f(x_k)\}$<br>$m = \min\{f(a), f(b), f(x_1), \dots, f(x_k)\}$ | $f$ liên tục trên $[a; b]$; $x_i \in (a; b)$ là nghiệm $f'(x)=0$ hoặc nơi $f'(x)$ không XĐ |
| **Đơn điệu trên $[a; b]$** | Nếu $f'(x) \ge 0$ trên $(a; b)$: $\min = f(a)$, $\max = f(b)$<br>Nếu $f'(x) \le 0$ trên $(a; b)$: $\max = f(a)$, $\min = f(b)$ | Hàm đồng biến hoặc nghịch biến trên cả đoạn $[a; b]$ |
| **Phân thức bậc 1 / bậc 1 trên $[a; b]$** | $\max_{[a; b]} y = \max\{f(a), f(b)\}$, $\min_{[a; b]} y = \min\{f(a), f(b)\}$ | Mẫu thức vô nghiệm trên $[a; b]$ ($-\frac{d}{c} \notin [a; b]$) |
| **Khoảng mở $(a; b)$** | Lập bảng biến thiên trên $(a; b)$, xét $\lim_{x \to a^+} f(x)$ và $\lim_{x \to b^-} f(x)$ | Nếu hàm chỉ có đúng 1 cực tiểu trên $(a; b)$ thì đó là GTNN |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

### 1. Sơ đồ phân loại cách tìm GTLN - GTNN

```mermaid
flowchart TD
    A["Xác định miền D cần tìm GTLN - GTNN"] --> B{"D là đoạn [a; b] hay khoảng mở?"}
    B -->|"Đoạn [a; b] và f liên tục"| C["Tìm x_i thuộc (a; b) làm f'(x)=0 hoặc không XĐ"]
    C --> D["Tính f(a), f(b), f(x_i) rồi so sánh chọn Max / Min"]
    B -->|"Khoảng mở (a; b) hoặc chứa vô cực"| E["Tính f'(x), tìm nghiệm và giới hạn tại biên"]
    E --> F["Lập bảng biến thiên để kết luận Max / Min nếu có"]
```

### 2. Hình biểu diễn: So sánh cực trị địa phương với GTLN, GTNN trên đoạn $[a; b]$

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="arr3" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#94a3b8"/>
    </marker>
  </defs>
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <line x1="40" y1="235" x2="500" y2="235" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#arr3)"/>
  <line x1="70" y1="255" x2="70" y2="25" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#arr3)"/>
  <text x="505" y="240" fill="#cbd5e1" font-size="13">x</text>
  <text x="55" y="30" fill="#cbd5e1" font-size="13">y</text>

  <!-- Vertical boundary lines for [a, b] -->
  <line x1="120" y1="40" x2="120" y2="235" stroke="#475569" stroke-dasharray="4,4"/>
  <line x1="440" y1="40" x2="440" y2="235" stroke="#475569" stroke-dasharray="4,4"/>
  <text x="120" y="252" fill="#e2e8f0" font-size="12" text-anchor="middle">a</text>
  <text x="215" y="252" fill="#e2e8f0" font-size="12" text-anchor="middle">x₁</text>
  <text x="335" y="252" fill="#e2e8f0" font-size="12" text-anchor="middle">x₂</text>
  <text x="440" y="252" fill="#e2e8f0" font-size="12" text-anchor="middle">b</text>

  <!-- Curve on [a, b]: f(a) mid, f(x1) local max, f(x2) global min, f(b) global max -->
  <path d="M 120 155 C 155 110, 185 95, 215 95 C 255 95, 295 205, 335 205 C 380 205, 415 115, 440 52" fill="none" stroke="#38bdf8" stroke-width="3"/>

  <!-- Points -->
  <circle cx="120" cy="155" r="4.5" fill="#f59e0b"/>
  <circle cx="215" cy="95" r="4.5" fill="#f59e0b"/>
  <circle cx="335" cy="205" r="5.5" fill="#ef4444"/>
  <circle cx="440" cy="52" r="5.5" fill="#22c55e"/>

  <!-- Labels -->
  <line x1="215" y1="95" x2="215" y2="235" stroke="#475569" stroke-dasharray="2,3"/>
  <line x1="335" y1="205" x2="335" y2="235" stroke="#475569" stroke-dasharray="2,3"/>
  <text x="215" y="80" fill="#f59e0b" font-size="11" text-anchor="middle">Cực đại (chưa phải Max)</text>
  <text x="335" y="224" fill="#ef4444" font-size="12" font-weight="bold" text-anchor="middle">GTNN = f(x₂)</text>
  <text x="435" y="38" fill="#22c55e" font-size="12" font-weight="bold" text-anchor="middle">GTLN = f(b)</text>
  <text x="120" y="175" fill="#f59e0b" font-size="11" text-anchor="middle">f(a)</text>
</svg>
<br>
<em>Hình 3.1: Giá trị lớn nhất trên [a; b] có thể đạt tại đầu mút chứ không nhất thiết tại điểm cực đại</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tìm GTLN, GTNN của hàm số trên đoạn $[a; b]$
- **Phương pháp:**
  1. Kiểm tra tính liên tục của $f(x)$ trên $[a; b]$.
  2. Tính $f'(x)$ và tìm tất cả các điểm $x_1, x_2, \dots, x_k \in (a; b)$ sao cho $f'(x_i) = 0$ hoặc $f'(x_i)$ không xác định.
  3. Tính $f(a), f(b), f(x_1), \dots, f(x_k)$.
  4. Số lớn nhất là $\max_{[a; b]} f(x)$, số nhỏ nhất là $\min_{[a; b]} f(x)$.

### Dạng 2: Tìm GTLN, GTNN trên khoảng mở $(a; b)$ hoặc nửa khoảng
- **Phương pháp:**
  1. Tính đạo hàm $f'(x)$ và giải $f'(x) = 0$ trong miền đang xét.
  2. Lập bảng biến thiên đầy đủ trên miền đó (tính giới hạn tại các đầu mút mở hoặc tại $\pm\infty$).
  3. Quan sát bảng biến thiên để kết luận GTLN, GTNN (chú ý khi giới hạn bằng $\pm\infty$ hoặc đầu mút không lấy dấu bằng thì có thể không tồn tại GTLN hoặc GTNN).

### Dạng 3: Đặt ẩn phụ quy về khảo sát trên đoạn mới
- **Phương pháp:** Khi hàm số chứa $\sin x, \cos x$, $e^x$, $\ln x$, hoặc $\sqrt{\dots}$, đặt $t = u(x)$, tìm tập giá trị $D_t$ của $t$ (thường là một đoạn $[c; d]$), sau đó tìm GTLN, GTNN của hàm $g(t)$ trên $D_t$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Mức độ Nhận biết - Thông hiểu):
**Đề bài:** Tìm giá trị lớn nhất và giá trị nhỏ nhất của hàm số $y = x^3 - 3x^2 - 9x + 35$ trên đoạn $[-4; 4]$.

**Lời giải chi tiết:**
1. Hàm số $y = x^3 - 3x^2 - 9x + 35$ liên tục trên đoạn $[-4; 4]$.
2. Tính đạo hàm:
   $$y' = 3x^2 - 6x - 9 = 3(x + 1)(x - 3)$$
   $$y' = 0 \iff \left[\begin{array}{l} x = -1 \in (-4; 4) \\ x = 3 \in (-4; 4) \end{array}\right.$$
3. Tính giá trị hàm số tại các điểm cần xét:
   - $y(-4) = (-4)^3 - 3(-4)^2 - 9(-4) + 35 = -64 - 48 + 36 + 35 = -41$
   - $y(-1) = (-1)^3 - 3(-1)^2 - 9(-1) + 35 = -1 - 3 + 9 + 35 = 40$
   - $y(3) = 3^3 - 3(3)^2 - 9(3) + 35 = 27 - 27 - 27 + 35 = 8$
   - $y(4) = 4^3 - 3(4)^2 - 9(4) + 35 = 64 - 48 - 36 + 35 = 15$
4. **Kết luận:**
   - $\max_{[-4; 4]} y = 40$ đạt được khi $x = -1$.
   - $\min_{[-4; 4]} y = -41$ đạt được khi $x = -4$.

---

### Ví dụ 2 (Mức độ Vận dụng):
**Đề bài:** Tìm giá trị nhỏ nhất (nếu có) của hàm số $y = x + \frac{4}{x - 1}$ trên khoảng $(1; +\infty)$.

**Lời giải chi tiết:**
1. Trên khoảng $(1; +\infty)$, hàm số xác định và có đạo hàm:
   $$y' = 1 - \frac{4}{(x - 1)^2} = \frac{(x - 1)^2 - 4}{(x - 1)^2}$$
2. Giải phương trình $y' = 0$ trên $(1; +\infty)$:
   $$(x - 1)^2 = 4 \iff \left[\begin{array}{l} x - 1 = 2 \iff x = 3 \quad (\text{thỏa mãn } x > 1) \\ x - 1 = -2 \iff x = -1 \quad (\text{loại}) \end{array}\right.$$
3. Tính các giới hạn biên:
   $$\lim_{x \to 1^+} \left(x + \frac{4}{x - 1}\right) = +\infty, \qquad \lim_{x \to +\infty} \left(x + \frac{4}{x - 1}\right) = +\infty$$
4. **Bảng biến thiên trên $(1; +\infty)$:**

| $x$ | $1$ | | $3$ | | $+\infty$ |
|:---:|:---:|:---:|:---:|:---:|:---:|
| $y'$ | $\parallel$ | $-$ | $0$ | $+$ | |
| $y$ | $+\infty$ | $\searrow$ | $5$ | $\nearrow$ | $+\infty$ |

5. **Kết luận:** Giá trị nhỏ nhất của hàm số trên $(1; +\infty)$ là $\min_{(1; +\infty)} y = 5$ tại $x = 3$ (hàm số không có giá trị lớn nhất trên khoảng này).

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Đừng nhầm lẫn Cực đại với GTLN:** Cực đại chỉ là lớn nhất trong một lân cận nhỏ quanh $x_0$, còn GTLN là lớn nhất trên **toàn bộ miền $D$**.
> - **Mẹo giải nhanh hàm bậc nhất trên bậc nhất $y = \frac{ax+b}{cx+d}$ trên $[u; v]$:** Nếu mẫu không đổi dấu trên $[u; v]$ thì hàm số luôn đơn điệu, chỉ cần tính trực tiếp $y(u)$ và $y(v)$ rồi lấy số lớn hơn làm $\max$, số nhỏ hơn làm $\min$.
> - **Khoảng mở luôn cần BBT:** Nếu một đầu mút là ngoặc tròn $(a; b)$ và hàm đơn điệu tăng đến $f(b)$ tại $b$, thì $\max_{(a; b)} f(x)$ **không tồn tại** (vì $x$ không đạt tới $b$).
> - **Mẹo kiểm tra:** Khi tìm được $x_0$ đạt $\max/\min$, luôn đối chiếu lại $x_0$ có thuộc tập miền đang xét hay không trước khi tính $f(x_0)$.

---
[⬅ Quay lại danh mục chương](./README.md)
