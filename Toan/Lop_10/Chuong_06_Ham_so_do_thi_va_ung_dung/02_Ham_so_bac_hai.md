# 📌 Chủ Đề: Hàm Số Bậc Hai

> **Chương trình:** Toán Học 10 (GDPT 2018)  
> **Chương VI: Hàm Số, Đồ Thị và Ứng Dụng**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nhận biết được hàm số bậc hai dạng $y = ax^2 + bx + c$ ($a \ne 0$) và xác định đúng các hệ số $a, b, c$.
- Xác định được tọa độ đỉnh, trục đối xứng, bề lõm, giao điểm với các trục tọa độ và lập bảng biến thiên của hàm số bậc hai.
- Vẽ được đồ thị (Parabol) của hàm số bậc hai và đọc các tính chất từ đồ thị.
- Vận dụng hàm số bậc hai vào giải quyết các bài toán thực tế (quỹ đạo parabol, tối ưu giá trị lớn nhất/nhỏ nhất).

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Định nghĩa hàm số bậc hai
- **Hàm số bậc hai** là hàm số được cho bởi công thức:
  $$y = ax^2 + bx + c \quad (a, b, c \in \mathbb{R},\ a \ne 0)$$
- Tập xác định: $D = \mathbb{R}$.
- Có thể biến đổi về dạng chính tắc: $y = a\left(x + \dfrac{b}{2a}\right)^2 - \dfrac{\Delta}{4a}$ với $\Delta = b^2 - 4ac$.

### 2. Đồ thị hàm số bậc hai (Parabol)
Đồ thị hàm số $y = ax^2 + bx + c$ ($a \ne 0$) là một đường **parabol** $(P)$ có các yếu tố đặc trưng:
- **Đỉnh:** $I\left(-\dfrac{b}{2a}; -\dfrac{\Delta}{4a}\right)$ hay $I\left(x_I; y_I\right)$ với $x_I = -\dfrac{b}{2a},\ y_I = f(x_I)$.
- **Trục đối xứng:** Đường thẳng $x = -\dfrac{b}{2a}$ (song song hoặc trùng với trục $Oy$).
- **Hướng bề lõm:**
  - Nếu $a > 0$: Bề lõm quay **lên trên** (parabol có điểm thấp nhất là đỉnh $I$).
  - Nếu $a < 0$: Bề lõm quay **xuống dưới** (parabol có điểm cao nhất là đỉnh $I$).
- **Giao điểm với trục tung $Oy$:** Cho $x = 0 \Rightarrow y = c \Rightarrow$ điểm $(0; c)$.
- **Giao điểm với trục hoành $Ox$:** Giải phương trình $ax^2 + bx + c = 0$ (số giao điểm phụ thuộc vào dấu của $\Delta$).

### 3. Sự biến thiên và bảng biến thiên

| Trường hợp | Bề lõm | Khoảng đồng biến | Khoảng nghịch biến | Tập giá trị |
| :--- | :--- | :--- | :--- | :--- |
| **$a > 0$** | Quay lên trên | $\left(-\dfrac{b}{2a}; +\infty\right)$ | $\left(-\infty; -\dfrac{b}{2a}\right)$ | $\left[y_I; +\infty\right)$ |
| **$a < 0$** | Quay xuống dưới | $\left(-\infty; -\dfrac{b}{2a}\right)$ | $\left(-\dfrac{b}{2a}; +\infty\right)$ | $\left(-\infty; y_I\right]$ |

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

1. **Tọa độ đỉnh và trục đối xứng của $(P): y = ax^2 + bx + c$ ($a \ne 0$):**
   $$x_I = -\frac{b}{2a}, \qquad y_I = f(x_I) = -\frac{\Delta}{4a} \quad (\Delta = b^2 - 4ac)$$
   - Phương trình trục đối xứng: $x = -\dfrac{b}{2a}$.
2. **Giá trị lớn nhất, giá trị nhỏ nhất trên $\mathbb{R}$:**
   - Khi $a > 0$: $\min_{x \in \mathbb{R}} y = y_I$, đạt được tại $x = x_I$.
   - Khi $a < 0$: $\max_{x \in \mathbb{R}} y = y_I$, đạt được tại $x = x_I$.
3. **Ba dạng viết phương trình Parabol $(P)$ thường dùng khi lập phương trình:**
   - Dạng tổng quát: $y = ax^2 + bx + c$.
   - Dạng biết đỉnh $I(x_I; y_I)$: $y = a(x - x_I)^2 + y_I$.
   - Dạng biết hai giao điểm với trục $Ox$ là $x_1, x_2$: $y = a(x - x_1)(x - x_2)$.

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart LR
    P["Parabol y = ax^2 + bx + c (a khác 0)"] --> D["Đỉnh I(-b/2a ; -Delta/4a)"]
    P --> T["Trục đối xứng x = -b/2a"]
    P --> A["Xét dấu hệ số a"]
    A --> A1["a > 0: Bề lõm quay lên, GTNN là y_I"]
    A --> A2["a < 0: Bề lõm quay xuống, GTLN là y_I"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <!-- Left panel: a > 0 -->
  <line x1="30" y1="220" x2="245" y2="220" stroke="#64748b" stroke-width="1.2"/>
  <line x1="70" y1="250" x2="70" y2="40" stroke="#64748b" stroke-width="1.2"/>
  <line x1="145" y1="45" x2="145" y2="240" stroke="#f59e0b" stroke-width="1.5" stroke-dasharray="5,4"/>
  <path d="M 65 65 Q 145 315 225 65" fill="none" stroke="#38bdf8" stroke-width="3"/>
  <circle cx="145" cy="190" r="5" fill="#22c55e"/>
  <text x="153" y="198" fill="#22c55e" font-size="12" font-family="sans-serif">I(x_I; y_I)</text>
  <text x="95" y="262" fill="#38bdf8" font-size="13" font-family="sans-serif">Trường hợp a &gt; 0</text>
  <text x="150" y="55" fill="#f59e0b" font-size="11" font-family="sans-serif">x = -b/(2a)</text>

  <!-- Divider -->
  <line x1="270" y1="20" x2="270" y2="260" stroke="#334155" stroke-width="1.5"/>

  <!-- Right panel: a < 0 -->
  <line x1="295" y1="220" x2="510" y2="220" stroke="#64748b" stroke-width="1.2"/>
  <line x1="335" y1="250" x2="335" y2="40" stroke="#64748b" stroke-width="1.2"/>
  <line x1="410" y1="45" x2="410" y2="240" stroke="#f59e0b" stroke-width="1.5" stroke-dasharray="5,4"/>
  <path d="M 330 225 Q 410 -35 490 225" fill="none" stroke="#ef4444" stroke-width="3"/>
  <circle cx="410" cy="95" r="5" fill="#22c55e"/>
  <text x="418" y="92" fill="#22c55e" font-size="12" font-family="sans-serif">I(x_I; y_I)</text>
  <text x="360" y="262" fill="#ef4444" font-size="13" font-family="sans-serif">Trường hợp a &lt; 0</text>
  <text x="415" y="55" fill="#f59e0b" font-size="11" font-family="sans-serif">x = -b/(2a)</text>
</svg>
<br><em>Hình 1: Đồ thị hàm số bậc hai y = ax² + bx + c ứng với a &gt; 0 (trái) và a &lt; 0 (phải)</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Khảo sát sự biến thiên và vẽ đồ thị Parabol
- **Bước 1:** Tìm tập xác định $D = \mathbb{R}$.
- **Bước 2:** Tính tọa độ đỉnh $I\left(-\dfrac{b}{2a}; y_I\right)$, trục đối xứng $x = -\dfrac{b}{2a}$.
- **Bước 3:** Lập bảng biến thiên dựa vào dấu của $a$, suy ra khoảng đồng biến, nghịch biến.
- **Bước 4:** Lập bảng giá trị (thêm 4 điểm đối xứng qua trục $x = x_I$, ưu tiên giao với $Oy$ và $Ox$) rồi vẽ đường cong trơn đi qua 5 điểm.

### Dạng 2: Xác định hàm số bậc hai $(P): y = ax^2 + bx + c$
- Chuyển giả thiết về các phương trình theo ẩn $a, b, c$:
  - $(P)$ đi qua $A(x_0; y_0) \Rightarrow ax_0^2 + bx_0 + c = y_0$.
  - $(P)$ có trục đối xứng $x = m \Rightarrow -\dfrac{b}{2a} = m$.
  - $(P)$ có đỉnh $I(x_I; y_I) \Rightarrow -\dfrac{b}{2a} = x_I$ và $ax_I^2 + bx_I + c = y_I$ (hoặc dùng ngay dạng $y = a(x - x_I)^2 + y_I$).

### Dạng 3: Tìm GTLN – GTNN trên đoạn $[p; q]$ và bài toán thực tiễn
- **Bước 1:** Gắn hệ trục tọa độ $Oxy$ hợp lí (với bài toán cổng vòm, cầu parabol) hoặc lập hàm mục tiêu bậc hai.
- **Bước 2:** Xác định hoành độ đỉnh $x_I = -\dfrac{b}{2a}$ có thuộc $[p; q]$ hay không để tính $\max, \min$ qua bảng biến thiên trên đoạn $[p; q]$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Cho hàm số bậc hai $y = -x^2 + 4x - 3$. Tìm tọa độ đỉnh, trục đối xứng, khoảng đồng biến, nghịch biến, tập giá trị và giao điểm với các trục tọa độ của đồ thị hàm số.

**Lời giải:**
Ta có $a = -1 < 0,\ b = 4,\ c = -3$.
- **Hoành độ đỉnh:** $x_I = -\dfrac{b}{2a} = -\dfrac{4}{2(-1)} = 2$.
- **Tung độ đỉnh:** $y_I = -(2)^2 + 4(2) - 3 = -4 + 8 - 3 = 1 \Rightarrow$ Đỉnh $I(2; 1)$.
- **Trục đối xứng:** Đường thẳng $x = 2$.
- **Sự biến thiên:** Vì $a = -1 < 0$ nên hàm số **đồng biến** trên $(-\infty; 2)$ và **nghịch biến** trên $(2; +\infty)$.
- **Tập giá trị:** $T = (-\infty; 1]$.
- **Giao với trục tung $Oy$:** Cho $x = 0 \Rightarrow y = -3 \Rightarrow A(0; -3)$.
- **Giao với trục hoành $Ox$:** Giải $-x^2 + 4x - 3 = 0 \Leftrightarrow x = 1$ hoặc $x = 3 \Rightarrow B(1; 0),\ C(3; 0)$.

### Ví dụ 2 (Vận dụng)
Một cổng vòm hình parabol có chiều rộng chân cổng trên mặt đất là $8\text{ m}$ và chiều cao lớn nhất ở chính giữa là $4\text{ m}$. Một xe tải có chiều rộng $2\text{ m}$ và chiều cao $3{,}6\text{ m}$ đi ở chính giữa cổng có vượt qua được cổng mà không chạm vòm hay không?

**Lời giải:**
Chọn hệ trục tọa độ $Oxy$ sao cho gốc $O$ là trung điểm hai chân cổng, trục $Ox$ trùng với mặt đất (đơn vị: mét), trục $Oy$ hướng thẳng đứng lên trên đi qua đỉnh cổng.
- Đỉnh cổng parabol có tọa độ $I(0; 4)$, do đó phương trình parabol có dạng: $y = ax^2 + 4$ ($a < 0$).
- Vì chân cổng rộng $8\text{ m}$ nên hai chân cổng nằm tại $(-4; 0)$ và $(4; 0)$. Thay tọa độ $(4; 0)$ vào phương trình:
  $$0 = a \cdot 4^2 + 4 \Leftrightarrow 16a = -4 \Leftrightarrow a = -\frac{1}{4}$$
  Vậy phương trình cổng parabol là $y = -\dfrac{1}{4}x^2 + 4$.
- Xe tải rộng $2\text{ m}$ đi ở chính giữa cổng nên hai mép bên của xe ứng với $x = -1$ và $x = 1$. Chiều cao của vòm cổng tại $x = \pm 1$ là:
  $$y(1) = -\frac{1}{4}(1)^2 + 4 = 3{,}75\text{ (m)}$$
- Vì $3{,}75\text{ m} > 3{,}6\text{ m}$ nên xe tải **đi qua được** cổng (cách mép vòm $0{,}15\text{ m}$).

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo & Lỗi sai thường gặp:**
> - **Mẹo đọc nhanh dấu $a, b, c$ từ đồ thị:**
>   - Bề lõm quay lên $\Rightarrow a > 0$; quay xuống $\Rightarrow a < 0$.
>   - Giao với $Oy$ nằm trên $Ox \Rightarrow c > 0$; nằm dưới $Ox \Rightarrow c < 0$; qua $O \Rightarrow c = 0$.
>   - Đỉnh $I$ nằm bên phải $Oy \Rightarrow x_I = -\dfrac{b}{2a} > 0 \Rightarrow a, b$ **trái dấu**; nằm bên trái $Oy \Rightarrow a, b$ **cùng dấu**.
> - **Lỗi thường gặp:** Nhầm công thức hoành độ đỉnh thành $\dfrac{b}{2a}$ (thiếu dấu trừ) hoặc kết luận $y_I$ là giá trị lớn nhất khi $a > 0$ (thực ra $a > 0$ thì $y_I$ là GTNN).

---
[⬅ Quay lại danh mục chương](./README.md)
