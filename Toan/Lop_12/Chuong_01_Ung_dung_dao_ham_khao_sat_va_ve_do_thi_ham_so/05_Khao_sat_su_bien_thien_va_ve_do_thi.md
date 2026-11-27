# 📌 Chủ Đề: Khảo Sát Sự Biến Thiên Và Vẽ Đồ Thị Hàm Số

> **Chương trình:** Toán Học 12 (GDPT 2018)  
> **Chương I: Ứng Dụng Đạo Hàm Khảo Sát và Vẽ Đồ Thị Hàm Số**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nắm vững sơ đồ 3 bước tổng quát để khảo sát sự biến thiên và vẽ đồ thị của một hàm số.
- Thành thạo khảo sát và nhận diện hình dáng đồ thị của 3 họ hàm số trọng tâm theo GDPT 2018: hàm bậc ba, hàm phân thức bậc nhất/bậc nhất và hàm phân thức bậc hai/bậc nhất.
- Xác định nhanh tâm đối xứng, các đường tiệm cận, điểm cực trị và giao điểm với các trục tọa độ từ phương trình hoặc đồ thị hàm số.
- Đọc được dấu của các hệ số $a, b, c, d$ từ bảng biến thiên hoặc đồ thị cho trước.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Sơ đồ chung khảo sát sự biến thiên và vẽ đồ thị hàm số
1. **Tìm tập xác định** $D$ của hàm số.
2. **Khảo sát sự biến thiên:**
   - Tính đạo hàm $y'$, tìm các điểm tại đó $y' = 0$ hoặc $y'$ không xác định.
   - Xét chiều biến thiên (khoảng đồng biến, nghịch biến) và tìm cực trị (nếu có).
   - Tính các giới hạn tại vô cực, giới hạn một bên và tìm các đường tiệm cận (nếu có).
   - Lập **bảng biến thiên** hoàn chỉnh.
3. **Vẽ đồ thị hàm số:**
   - Xác định giao điểm với trục tung $Oy$ (cho $x = 0$), trục hoành $Ox$ (cho $y = 0$, nếu giải thuận lợi).
   - Xác định tâm đối xứng, các đường tiệm cận (nếu có) và lấy thêm một số điểm phụ đối xứng qua tâm để vẽ đồ thị chính xác.

### 2. Đặc điểm ba dạng hàm số trọng tâm (GDPT 2018)
- **Hàm bậc ba:** $y = ax^3 + bx^2 + cx + d$ ($a \ne 0$).  
  Đồ thị luôn nhận điểm uốn $I\left(-\frac{b}{3a}; f\left(-\frac{b}{3a}\right)\right)$ (nghiệm của $y'' = 0$) làm **tâm đối xứng**. Tùy theo số nghiệm của $y' = 0$ (2 nghiệm phân biệt hoặc $\le 1$ nghiệm) và dấu của $a$, đồ thị có hình chữ $N$ (hoặc chữ $N$ ngược) hay luôn đơn điệu trên $\mathbb{R}$.
- **Hàm phân thức bậc nhất / bậc nhất:** $y = \frac{ax + b}{cx + d}$ ($c \ne 0, ad - bc \ne 0$).  
  Đồ thị là một hypebol gồm 2 nhánh đối xứng nhau qua **tâm đối xứng** $I\left(-\frac{d}{c}; \frac{a}{c}\right)$ — chính là giao điểm của TCĐ $x = -\frac{d}{c}$ và TCN $y = \frac{a}{c}$.
- **Hàm phân thức bậc hai / bậc nhất:** $y = \frac{ax^2 + bx + c}{mx + n}$ ($a, m \ne 0$, tử không chia hết cho mẫu).  
  Đồ thị có một TCĐ $x = -\frac{n}{m}$ và một TCX $y = px + q$. Giao điểm của TCĐ và TCX là **tâm đối xứng** $I$ của đồ thị. Khi $y' = 0$ có 2 nghiệm phân biệt, đồ thị có 1 điểm cực đại và 1 điểm cực tiểu (với $y_{\text{CĐ}} < y_{\text{CT}}$!).

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Loại Hàm Số | Tâm Đối Xứng $I$ | Số Cực Trị Có Thể Có | Dấu Nhận Biết Nhánh Cuối ($x \to +\infty$) |
|:---|:---|:---|:---|
| **$y = ax^3 + bx^2 + cx + d$** | $x_I = -\frac{b}{3a}$ ($y''(x_I) = 0$) | $0$ hoặc $2$ | Đi lên nếu $a > 0$, đi xuống nếu $a < 0$ |
| **$y = \frac{ax + b}{cx + d}$** | $I\left(-\frac{d}{c}; \frac{a}{c}\right)$ | $0$ (luôn đơn điệu trên từng khoảng) | $y' > 0 \iff ad - bc > 0$<br>$y' < 0 \iff ad - bc < 0$ |
| **$y = \frac{ax^2 + bx + c}{mx + n}$** | Giao điểm của TCĐ $x = -\frac{n}{m}$ và TCX $y = px + q$ | $0$ hoặc $2$ | Tiệm cận xiên đi lên nếu $\frac{a}{m} > 0$, đi xuống nếu $\frac{a}{m} < 0$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

### 1. Sơ đồ phân loại nhanh quy trình khảo sát 3 hàm số chuẩn

```mermaid
flowchart LR
    A["Hàm số cần khảo sát"] --> B["Bậc ba: ax^3 + bx^2 + cx + d"]
    A --> C["Phân thức 1/1: (ax+b)/(cx+d)"]
    A --> D["Phân thức 2/1: (ax^2+bx+c)/(mx+n)"]
    B --> B1["Không có tiệm cận; tìm tâm đối xứng y''=0"]
    C --> C1["Tìm TCĐ, TCN; y' luôn cùng dấu"]
    D --> D1["Chia đa thức tìm TCX; tìm TCĐ và 0 hoặc 2 cực trị"]
```

### 2. Hình biểu diễn: Ba dạng đồ thị đặc trưng trong Chương I

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>

  <!-- Panel 1: Cubic -->
  <text x="90" y="28" fill="#38bdf8" font-size="12" font-weight="bold" text-anchor="middle">1. Hàm Bậc Ba (a &gt; 0)</text>
  <line x1="20" y1="145" x2="160" y2="145" stroke="#64748b" stroke-width="1"/>
  <line x1="90" y1="230" x2="90" y2="45" stroke="#64748b" stroke-width="1"/>
  <path d="M 32 220 C 50 100, 70 85, 90 145 C 110 205, 130 190, 148 65" fill="none" stroke="#38bdf8" stroke-width="2.8"/>
  <circle cx="90" cy="145" r="3.5" fill="#f59e0b"/>
  <text x="90" y="255" fill="#cbd5e1" font-size="11" text-anchor="middle">Tâm đối xứng I</text>

  <line x1="180" y1="20" x2="180" y2="260" stroke="#334155" stroke-dasharray="4,4"/>

  <!-- Panel 2: Rational 1/1 -->
  <text x="270" y="28" fill="#22c55e" font-size="12" font-weight="bold" text-anchor="middle">2. Phân Thức 1/1 (y' &lt; 0)</text>
  <line x1="200" y1="145" x2="340" y2="145" stroke="#64748b" stroke-width="1"/>
  <line x1="270" y1="230" x2="270" y2="45" stroke="#64748b" stroke-width="1"/>
  <!-- Asymptotes -->
  <line x1="280" y1="45" x2="280" y2="230" stroke="#ef4444" stroke-width="1.5" stroke-dasharray="4,3"/>
  <line x1="200" y1="130" x2="340" y2="130" stroke="#f59e0b" stroke-width="1.5" stroke-dasharray="4,3"/>
  <!-- Branches -->
  <path d="M 205 138 C 245 140, 272 150, 275 225" fill="none" stroke="#22c55e" stroke-width="2.8"/>
  <path d="M 285 50 C 288 115, 305 123, 338 125" fill="none" stroke="#22c55e" stroke-width="2.8"/>
  <text x="270" y="255" fill="#cbd5e1" font-size="11" text-anchor="middle">TCĐ &amp; TCN cắt tại I</text>

  <line x1="360" y1="20" x2="360" y2="260" stroke="#334155" stroke-dasharray="4,4"/>

  <!-- Panel 3: Rational 2/1 -->
  <text x="450" y="28" fill="#f59e0b" font-size="12" font-weight="bold" text-anchor="middle">3. Phân Thức 2/1 (có TCX)</text>
  <line x1="380" y1="145" x2="520" y2="145" stroke="#64748b" stroke-width="1"/>
  <line x1="450" y1="230" x2="450" y2="45" stroke="#64748b" stroke-width="1"/>
  <!-- TCĐ & TCX -->
  <line x1="450" y1="45" x2="450" y2="230" stroke="#ef4444" stroke-width="1.5" stroke-dasharray="4,3"/>
  <line x1="385" y1="205" x2="515" y2="85" stroke="#22c55e" stroke-width="1.5" stroke-dasharray="4,3"/>
  <!-- Branches -->
  <path d="M 386 208 C 410 190, 434 185, 444 225" fill="none" stroke="#f59e0b" stroke-width="2.8"/>
  <path d="M 456 55 C 464 100, 488 100, 514 82" fill="none" stroke="#f59e0b" stroke-width="2.8"/>
  <text x="450" y="255" fill="#cbd5e1" font-size="11" text-anchor="middle">TCĐ &amp; TCX cắt tại I</text>
</svg>
<br>
<em>Hình 5.1: Nhận dạng nhanh 3 dạng đồ thị cơ bản trong chương trình Toán 12</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Khảo sát sự biến thiên và vẽ đồ thị hàm số
- **Phương pháp:** Thực hiện đầy đủ 3 bước chuẩn: (1) Tập xác định; (2) Sự biến thiên (đạo hàm, cực trị, giới hạn, tiệm cận, bảng biến thiên); (3) Đồ thị (giao trục tọa độ, tâm đối xứng, vẽ tiệm cận nét đứt rồi nối đường cong trơn).

### Dạng 2: Đọc bảng biến thiên / đồ thị để xác định dấu các hệ số
- **Phương pháp:**
  - Với hàm bậc ba $y = ax^3 + bx^2 + cx + d$:
    1. Nhìn nhánh phải cùng ($x \to +\infty$) suy ra dấu của $a$.
    2. Nhìn giao điểm với trục tung $Oy$ suy ra dấu của $d$ ($y(0) = d$).
    3. Dựa vào tổng $x_1 + x_2 = -\frac{2b}{3a}$ và tích $x_1 x_2 = \frac{c}{3a}$ của 2 điểm cực trị suy ra dấu của $b$ và $c$.
  - Với hàm phân thức $y = \frac{ax + b}{cx + d}$ (thường chuẩn hóa $c > 0$ hoặc đối chiếu dấu):
    1. Đọc TCĐ $x = -\frac{d}{c}$ và TCN $y = \frac{a}{c}$.
    2. Đọc giao trục $Oy$ tại $(0; \frac{b}{d})$ và chiều đồng biến/nghịch biến để suy ra dấu $ad - bc$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Mức độ Nhận biết - Thông hiểu):
**Đề bài:** Khảo sát sự biến thiên và tìm các yếu tố đồ thị (tiệm cận, tâm đối xứng, giao điểm với hai trục) của hàm số $y = \frac{2x - 1}{x - 1}$.

**Lời giải chi tiết:**
1. **Tập xác định:** $D = \mathbb{R} \setminus \{1\}$.
2. **Sự biến thiên:**
   - Đạo hàm: $y' = \frac{2(-1) - (-1)(1)}{(x - 1)^2} = \frac{-1}{(x - 1)^2} < 0, \forall x \ne 1$.  
     Hàm số nghịch biến trên từng khoảng $(-\infty; 1)$ và $(1; +\infty)$; không có cực trị.
   - Tiệm cận: $\lim_{x \to \pm\infty} y = 2 \implies$ TCN là $y = 2$.  
     $\lim_{x \to 1^+} y = +\infty, \lim_{x \to 1^-} y = -\infty \implies$ TCĐ là $x = 1$.
   - **Bảng biến thiên:**

| $x$ | $-\infty$ | | $1$ | | $+\infty$ |
|:---:|:---:|:---:|:---:|:---:|:---:|
| $y'$ | | $-$ | $\parallel$ | $-$ | |
| $y$ | $2$ | $\searrow$ | $-\infty \parallel +\infty$ | $\searrow$ | $2$ |

3. **Đồ thị:**
   - Tâm đối xứng $I(1; 2)$ (giao điểm hai đường tiệm cận).
   - Giao với $Oy$ tại $A(0; 1)$; giao với $Ox$ tại $B\left(\frac{1}{2}; 0\right)$.

---

### Ví dụ 2 (Mức độ Vận dụng):
**Đề bài:** Khảo sát sự biến thiên và xác định tiệm cận, cực trị, tâm đối xứng của đồ thị hàm số $y = \frac{x^2 + 2x + 2}{x + 1}$.

**Lời giải chi tiết:**
1. **Tập xác định:** $D = \mathbb{R} \setminus \{-1\}$.
2. **Biến đổi và đạo hàm:**
   $$y = \frac{(x + 1)^2 + 1}{x + 1} = x + 1 + \frac{1}{x + 1}$$
   $$y' = 1 - \frac{1}{(x + 1)^2} = \frac{x(x + 2)}{(x + 1)^2}$$
   $$y' = 0 \iff \left[\begin{array}{l} x = -2 \\ x = 0 \end{array}\right.$$
3. **Giới hạn và tiệm cận:**
   - $\lim_{x \to -1^+} y = +\infty, \lim_{x \to -1^-} y = -\infty \implies$ **TCĐ:** $x = -1$.
   - $\lim_{x \to \pm\infty} [y - (x + 1)] = \lim_{x \to \pm\infty} \frac{1}{x + 1} = 0 \implies$ **TCX:** $y = x + 1$.
4. **Bảng biến thiên:**

| $x$ | $-\infty$ | | $-2$ | | $-1$ | | $0$ | | $+\infty$ |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| $y'$ | | $+$ | $0$ | $-$ | $\parallel$ | $-$ | $0$ | $+$ | |
| $y$ | $-\infty$ | $\nearrow$ | $-2$ | $\searrow$ | $-\infty \parallel +\infty$ | $\searrow$ | $2$ | $\nearrow$ | $+\infty$ |

5. **Kết luận các yếu tố đồ thị:**
   - Hàm số đồng biến trên $(-\infty; -2)$ và $(0; +\infty)$; nghịch biến trên $(-2; -1)$ và $(-1; 0)$.
   - Điểm cực đại $A(-2; -2)$ ($y_{\text{CĐ}} = -2$); điểm cực tiểu $B(0; 2)$ ($y_{\text{CT}} = 2$).
   - Tâm đối xứng là giao điểm của $x = -1$ và $y = x + 1$: $I(-1; 0)$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Nghịch lý thú vị của hàm bậc 2 / bậc 1:** Khi đồ thị có 2 cực trị, **giá trị cực đại luôn nhỏ hơn giá trị cực tiểu** ($y_{\text{CĐ}} < y_{\text{CT}}$) vì điểm cực đại nằm ở nhánh dưới tiệm cận xiên, còn điểm cực tiểu nằm ở nhánh trên!
> - **Mẹo đọc nhanh dấu $b$ hàm bậc ba:** Tâm đối xứng có hoành độ $x_I = -\frac{b}{3a}$. Nhìn vị trí điểm uốn nằm bên trái hay bên phải trục $Oy$ sẽ biết ngay dấu của $\frac{b}{a}$.
> - **Đồ thị hàm $y = \frac{ax + b}{cx + d}$:** Hai đường tiệm cận chia mặt phẳng thành 4 góc phần tư, hai nhánh đồ thị luôn nằm ở 2 góc đối đỉnh (góc I và III nếu $y'<0$; góc II và IV nếu $y'>0$).

---
[⬅ Quay lại danh mục chương](./README.md)
