# 📌 Chủ Đề: Hàm Số và Đồ Thị

> **Chương trình:** Toán Học 10 (GDPT 2018)  
> **Chương VI: Hàm Số, Đồ Thị và Ứng Dụng**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nhận biết được các khái niệm cơ bản về hàm số: biến số độc lập, biến số phụ thuộc, tập xác định, tập giá trị và các cách cho hàm số (bảng, biểu đồ, công thức).
- Xác định được tập xác định của hàm số cho bởi công thức (chứa phân thức, căn bậc hai).
- Hiểu định nghĩa sự biến thiên (đồng biến, nghịch biến) của hàm số trên một khoảng và đọc được tính đơn điệu từ đồ thị.
- Vận dụng kiến thức hàm số để mô tả và giải quyết các bài toán thực tiễn (tính tiền điện, cước taxi, chuyển động,...).

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Khái niệm hàm số, tập xác định và tập giá trị
- Giả sử $x$ và $y$ là hai đại lượng biến thiên và $x$ nhận giá trị thuộc tập số thực khác rỗng $D$. Nếu **với mỗi giá trị $x \in D$** có **một và chỉ một giá trị tương ứng $y \in \mathbb{R}$** thì ta có một **hàm số**, kí hiệu $y = f(x)$.
- **Biến số độc lập:** $x$; **Biến số phụ thuộc (giá trị của hàm số tại $x$):** $y$ hay $f(x)$.
- **Tập xác định (TXĐ):** Là tập hợp $D$ gồm tất cả các số thực $x$ sao cho biểu thức $f(x)$ có nghĩa.
- **Tập giá trị (TGT):** Là tập hợp $T = \{y = f(x) \mid x \in D\}$ gồm tất cả các giá trị $y$ tương ứng với $x \in D$.

| Cách cho hàm số | Đặc điểm nhận dạng | Ví dụ điển hình |
| :--- | :--- | :--- |
| **Bảng giá trị** | Liệt kê cặp $(x; y)$ theo hàng hoặc cột | Bảng nhiệt độ theo giờ trong ngày |
| **Biểu đồ** | Biểu đồ cột, đường gấp khúc trực quan | Biểu đồ tăng trưởng dân số theo năm |
| **Công thức** | Biểu thức đại số $y = f(x)$ (hoặc cho bởi nhiều công thức) | $y = 2x - 1$; bảng giá điện bậc thang |

### 2. Đồ thị của hàm số
- Trong mặt phẳng tọa độ $Oxy$, **đồ thị của hàm số** $y = f(x)$ xác định trên tập $D$ là tập hợp tất cả các điểm $M(x; f(x))$ với mọi $x \in D$.
- **Quy tắc đường thẳng đứng:** Một đường cong trên mặt phẳng $Oxy$ là đồ thị của một hàm số khi và chỉ khi mọi đường thẳng đứng ($x = x_0$) cắt đường cong đó tại **tối đa một điểm**.

### 3. Hàm số đồng biến, hàm số nghịch biến (Tính đơn điệu)
Cho hàm số $y = f(x)$ xác định trên khoảng $(a; b)$ (hoặc đoạn $[a; b]$, nửa khoảng):
- Hàm số **đồng biến** (tăng) trên $(a; b)$ nếu: $\forall x_1, x_2 \in (a; b),\ x_1 < x_2 \Rightarrow f(x_1) < f(x_2)$. Đồ thị đi **lên** từ trái sang phải.
- Hàm số **nghịch biến** (giảm) trên $(a; b)$ nếu: $\forall x_1, x_2 \in (a; b),\ x_1 < x_2 \Rightarrow f(x_1) > f(x_2)$. Đồ thị đi **xuống** từ trái sang phải.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Điều kiện tìm Tập Xác Định | Biểu thức chứa điều kiện | Điều kiện có nghĩa ($x \in D$) |
| :--- | :--- | :--- |
| **Phân thức** | $\dfrac{A(x)}{B(x)}$ | $B(x) \ne 0$ |
| **Căn bậc chẵn** | $\sqrt{A(x)}$ | $A(x) \ge 0$ |
| **Căn bậc chẵn ở mẫu** | $\dfrac{1}{\sqrt{A(x)}}$ | $A(x) > 0$ |

**Tiêu chuẩn xét tính đơn điệu trên khoảng $K = (a; b)$ bằng tỉ số biến thiên:**
Với mọi $x_1, x_2 \in K$ và $x_1 \ne x_2$, đặt:
$$T = \frac{f(x_2) - f(x_1)}{x_2 - x_1}$$
- Nếu $T > 0$ với mọi $x_1 \ne x_2 \in K$ thì hàm số **đồng biến** trên $K$.
- Nếu $T < 0$ với mọi $x_1 \ne x_2 \in K$ thì hàm số **nghịch biến** trên $K$.

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Hàm số y = f(x)"] --> B["Tập xác định D"]
    A --> C["Đồ thị hàm số"]
    A --> D["Sự biến thiên trên K"]
    B --> B1["Mẫu thức B(x) khác 0"]
    B --> B2["Trong căn A(x) >= 0"]
    C --> C1["Tập điểm M(x; f(x))"]
    D --> D1["Đồng biến: x1 < x2 suy ra f(x1) < f(x2)"]
    D --> D2["Nghịch biến: x1 < x2 suy ra f(x1) > f(x2)"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <!-- Grid & Axes -->
  <line x1="60" y1="220" x2="490" y2="220" stroke="#64748b" stroke-width="1.5"/>
  <line x1="120" y1="250" x2="120" y2="30" stroke="#64748b" stroke-width="1.5"/>
  <polygon points="490,220 482,216 482,224" fill="#64748b"/>
  <polygon points="120,30 116,38 124,38" fill="#64748b"/>
  <text x="495" y="224" fill="#94a3b8" font-size="13" font-family="sans-serif">x</text>
  <text x="115" y="22" fill="#94a3b8" font-size="13" font-family="sans-serif">y</text>
  <text x="104" y="236" fill="#94a3b8" font-size="12" font-family="sans-serif">O</text>

  <!-- Decreasing part (nghich bien) -->
  <path d="M 80 70 Q 160 155 240 190" fill="none" stroke="#ef4444" stroke-width="3"/>
  <!-- Increasing part (dong bien) -->
  <path d="M 240 190 Q 340 150 440 55" fill="none" stroke="#22c55e" stroke-width="3"/>

  <!-- Minimum / Turning point -->
  <line x1="240" y1="190" x2="240" y2="220" stroke="#f59e0b" stroke-width="1.5" stroke-dasharray="4,4"/>
  <circle cx="240" cy="190" r="5" fill="#f59e0b"/>
  <text x="235" y="236" fill="#f59e0b" font-size="12" font-family="sans-serif">x₀</text>

  <!-- Sample points for increasing illustration -->
  <circle cx="310" cy="153" r="4" fill="#38bdf8"/>
  <circle cx="395" cy="95" r="4" fill="#38bdf8"/>
  <line x1="310" y1="153" x2="310" y2="220" stroke="#38bdf8" stroke-width="1" stroke-dasharray="3,3"/>
  <line x1="395" y1="95" x2="395" y2="220" stroke="#38bdf8" stroke-width="1" stroke-dasharray="3,3"/>
  <text x="304" y="236" fill="#38bdf8" font-size="12" font-family="sans-serif">x₁</text>
  <text x="389" y="236" fill="#38bdf8" font-size="12" font-family="sans-serif">x₂</text>

  <!-- Labels -->
  <rect x="70" y="34" width="145" height="26" rx="6" fill="#1e293b" stroke="#ef4444"/>
  <text x="80" y="51" fill="#ef4444" font-size="12" font-family="sans-serif">Nghịch biến (đi xuống)</text>
  <rect x="330" y="34" width="160" height="26" rx="6" fill="#1e293b" stroke="#22c55e"/>
  <text x="342" y="51" fill="#22c55e" font-size="12" font-family="sans-serif">Đồng biến: f(x₁) &lt; f(x₂)</text>
</svg>
<br><em>Hình 1: Minh họa đồ thị hàm số nghịch biến trên (-∞; x₀) và đồng biến trên (x₀; +∞)</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tìm tập xác định của hàm số
- **Bước 1:** Liệt kê toàn bộ biểu thức có điều kiện trong công thức hàm số (mẫu thức $\ne 0$, biểu thức dưới dấu căn bậc hai $\ge 0$, căn ở mẫu $> 0$).
- **Bước 2:** Giải hệ bất phương trình/điều kiện xác định và lấy giao các tập nghiệm.
- **Bước 3:** Viết kết quả dưới dạng khoảng, đoạn, nửa khoảng hoặc hiệu hai tập hợp.

### Dạng 2: Xét sự biến thiên của hàm số trên khoảng $K$
- **Bước 1:** Lấy hai giá trị tùy ý $x_1, x_2 \in K$ sao cho $x_1 < x_2$ (hoặc $x_1 \ne x_2$).
- **Bước 2:** Tính hiệu $f(x_2) - f(x_1)$ hoặc tỉ số $T = \dfrac{f(x_2) - f(x_1)}{x_2 - x_1}$.
- **Bước 3:** Xét dấu của biểu thức vừa thu được trên $K$: nếu $T > 0$ thì đồng biến, nếu $T < 0$ thì nghịch biến.

### Dạng 3: Hàm số cho bởi nhiều công thức và bài toán thực tiễn
- **Bước 1:** Xác định miền giá trị của biến $x$ để chọn đúng nhánh công thức tương ứng.
- **Bước 2:** Thay giá trị cụ thể vào nhánh tương ứng (khi tính $f(x_0)$) hoặc lập phương trình trên từng nhánh (khi biết $y$, tìm $x$).

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Tìm tập xác định của hàm số:
$$y = \frac{\sqrt{x + 2}}{x^2 - 4} + \sqrt{5 - x}$$

**Lời giải:**
Hàm số xác định khi và chỉ khi đồng thời thỏa mãn các điều kiện:
$$\begin{cases} x + 2 \ge 0 \\ x^2 - 4 \ne 0 \\ 5 - x \ge 0 \end{cases} \Leftrightarrow \begin{cases} x \ge -2 \\ x \ne 2 \text{ và } x \ne -2 \\ x \le 5 \end{cases} \Leftrightarrow \begin{cases} -2 < x \le 5 \\ x \ne 2 \end{cases}$$
Vậy tập xác định của hàm số là $D = (-2; 5] \setminus \{2\}$.

### Ví dụ 2 (Vận dụng)
Xét tính đồng biến, nghịch biến của hàm số $f(x) = x^2 - 4x + 3$ trên mỗi khoảng $(-\infty; 2)$ và $(2; +\infty)$.

**Lời giải:**
Hàm số có tập xác định $D = \mathbb{R}$. Với hai số thực tùy ý $x_1, x_2$ sao cho $x_1 \ne x_2$, ta xét tỉ số biến thiên:
$$T = \frac{f(x_2) - f(x_1)}{x_2 - x_1} = \frac{(x_2^2 - 4x_2 + 3) - (x_1^2 - 4x_1 + 3)}{x_2 - x_1} = \frac{(x_2^2 - x_1^2) - 4(x_2 - x_1)}{x_2 - x_1} = x_1 + x_2 - 4$$
- **Trên khoảng $(-\infty; 2)$:** Với mọi $x_1, x_2 \in (-\infty; 2)$ và $x_1 \ne x_2$, ta có $x_1 < 2$ và $x_2 < 2$, suy ra $x_1 + x_2 < 4 \Rightarrow T = x_1 + x_2 - 4 < 0$. Vậy hàm số **nghịch biến** trên $(-\infty; 2)$.
- **Trên khoảng $(2; +\infty)$:** Với mọi $x_1, x_2 \in (2; +\infty)$ và $x_1 \ne x_2$, ta có $x_1 > 2$ và $x_2 > 2$, suy ra $x_1 + x_2 > 4 \Rightarrow T = x_1 + x_2 - 4 > 0$. Vậy hàm số **đồng biến** trên $(2; +\infty)$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo & Lỗi sai thường gặp:**
> - **Lỗi 1:** Rút gọn biểu thức trước khi tìm TXĐ (ví dụ $\dfrac{x^2 - 4}{x - 2}$ vẫn có điều kiện $x \ne 2$, không được tự ý rút gọn thành $x + 2$ rồi kết luận $D = \mathbb{R}$).
> - **Lỗi 2:** Kết hợp sai điều kiện $\sqrt{A(x)}$ ở mẫu: phải là $A(x) > 0$, không lấy dấu "$=$".
> - **Kiểm tra điểm thuộc đồ thị:** Điểm $M(x_0; y_0)$ thuộc đồ thị hàm số $y = f(x)$ khi và chỉ khi $x_0 \in D$ và $y_0 = f(x_0)$.
> - **Nhìn nhanh đồ thị:** Đọc từ **trái sang phải** — đồ thị đi lên là đồng biến, đi xuống là nghịch biến; kết luận khoảng đồng biến/nghịch biến phải lấy theo **giá trị của $x$** (trục hoành), không lấy theo $y$.

---
[⬅ Quay lại danh mục chương](./README.md)
