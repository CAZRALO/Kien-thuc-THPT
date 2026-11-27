# 📌 Chủ Đề: Đường Tròn Trong Mặt Phẳng Toạ Độ

> **Chương trình:** Toán Học 10 (GDPT 2018)  
> **Chương VII: Phương Pháp Toạ Độ Trong Mặt Phẳng (Oxy)**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Viết được phương trình đường tròn khi biết tâm và bán kính, hoặc khi biết đường kính hay ba điểm đi qua.
- Xác định được tâm và bán kính của đường tròn từ phương trình dạng $(x - a)^2 + (y - b)^2 = R^2$ hoặc phương trình khai triển $x^2 + y^2 - 2ax - 2by + c = 0$.
- Nắm vững điều kiện để một phương trình bậc hai hai ẩn là phương trình đường tròn.
- Viết được phương trình tiếp tuyến của đường tròn tại một điểm thuộc đường tròn và tiếp tuyến đi qua một điểm hoặc song song/vuông góc với đường thẳng cho trước.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Phương trình đường tròn
- **Dạng chính tắc:** Đường tròn $(C)$ có tâm $I(a; b)$ và bán kính $R > 0$ là tập hợp các điểm $M(x; y)$ thoả mãn $IM = R$, có phương trình:
  $$(x - a)^2 + (y - b)^2 = R^2$$
- **Dạng khai triển (tổng quát):** Khai triển phương trình trên, đặt $c = a^2 + b^2 - R^2$, ta thu được phương trình:
  $$x^2 + y^2 - 2ax - 2by + c = 0$$
- **Điều kiện nhận biết phương trình đường tròn:** Một phương trình dạng $x^2 + y^2 - 2ax - 2by + c = 0$ là phương trình của một đường tròn khi và chỉ khi:
  $$a^2 + b^2 - c > 0$$
  Khi đó, đường tròn có tâm $I(a; b)$ và bán kính $R = \sqrt{a^2 + b^2 - c}$.

### 2. Vị trí tương đối của đường thẳng và đường tròn
Cho đường tròn $(C)$ tâm $I$, bán kính $R$ và đường thẳng $\Delta$:
- $d(I, \Delta) > R$: $\Delta$ và $(C)$ **không cắt nhau** (không có điểm chung).
- $d(I, \Delta) = R$: $\Delta$ **tiếp xúc** với $(C)$ tại một tiếp điểm duy nhất ($\Delta$ là tiếp tuyến của $(C)$).
- $d(I, \Delta) < R$: $\Delta$ **cắt** $(C)$ tại hai điểm phân biệt $A, B$. Khi đó độ dài dây cung là $AB = 2\sqrt{R^2 - d^2}$.

### 3. Tiếp tuyến của đường tròn
- Đường thẳng $\Delta$ tiếp xúc với đường tròn $(C)$ tâm $I(a; b)$ tại điểm $M_0(x_0; y_0) \in (C)$ sẽ đi qua $M_0$ và vuông góc với bán kính $IM_0$.
- Do đó, tiếp tuyến tại $M_0$ nhận vectơ $\overrightarrow{IM_0} = (x_0 - a; y_0 - b)$ làm **vectơ pháp tuyến**.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

- **Phương trình đường tròn tâm $I(a; b)$, bán kính $R$:**
  $$(x - a)^2 + (y - b)^2 = R^2$$
- **Đọc tâm và bán kính từ $x^2 + y^2 - 2ax - 2by + c = 0$** (với $a^2 + b^2 - c > 0$):
  $$\text{Tâm } I(a; b), \qquad R = \sqrt{a^2 + b^2 - c}$$
  *(Mẹo nhớ: lấy hệ số của $x$ và $y$ chia cho $-2$ để tìm $a$ và $b$).*
- **Phương trình tiếp tuyến tại điểm $M_0(x_0; y_0)$ thuộc $(C)$:**
  $$(x_0 - a)(x - x_0) + (y_0 - b)(y - y_0) = 0$$
- **Điều kiện đường thẳng $\Delta: Ax + By + C = 0$ tiếp xúc với $(C)(I; R)$:**
  $$d(I, \Delta) = R \Longleftrightarrow \frac{|A a + B b + C|}{\sqrt{A^2 + B^2}} = R$$

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Đường tròn (C)"] --> B["Dạng chuẩn: (x-a)^2 + (y-b)^2 = R^2"]
    A --> C["Dạng khai triển: x^2 + y^2 - 2ax - 2by + c = 0"]
    C --> D["Điều kiện: a^2 + b^2 - c lớn hơn 0"]
    D --> E["Tâm I(a; b), Bán kính R = căn(a^2+b^2-c)"]
    A --> F["Tiếp tuyến của (C)"]
    F --> G["Tại M0 thuộc (C): VTPT là IM0"]
    F --> H["Không biết tiếp điểm: d(I, Delta) = R"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <defs>
    <marker id="arrAxis" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#64748b"/>
    </marker>
    <marker id="arrRadius" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#f59e0b"/>
    </marker>
  </defs>
  <!-- Axes -->
  <line x1="60" y1="245" x2="495" y2="245" stroke="#64748b" stroke-width="1.5" marker-end="url(#arrAxis)"/>
  <line x1="90" y1="265" x2="90" y2="20" stroke="#64748b" stroke-width="1.5" marker-end="url(#arrAxis)"/>
  <text x="502" y="249" fill="#94a3b8" font-size="13" font-family="sans-serif">x</text>
  <text x="96" y="25" fill="#94a3b8" font-size="13" font-family="sans-serif">y</text>
  <!-- Circle (C) -->
  <circle cx="240" cy="145" r="85" fill="none" stroke="#38bdf8" stroke-width="2.5"/>
  <!-- Center I -->
  <line x1="240" y1="145" x2="240" y2="245" stroke="#475569" stroke-dasharray="4 4"/>
  <line x1="90" y1="145" x2="240" y2="145" stroke="#475569" stroke-dasharray="4 4"/>
  <circle cx="240" cy="145" r="4.5" fill="#ef4444"/>
  <text x="208" y="138" fill="#ef4444" font-size="13" font-weight="bold" font-family="sans-serif">I(a; b)</text>
  <text x="235" y="262" fill="#94a3b8" font-size="12" font-family="sans-serif">a</text>
  <text x="72" y="149" fill="#94a3b8" font-size="12" font-family="sans-serif">b</text>
  <!-- Radius IM0 and Tangent Delta at (240+51, 145-68) = (291, 77) -->
  <line x1="240" y1="145" x2="291" y2="77" stroke="#f59e0b" stroke-width="2.3" marker-end="url(#arrRadius)"/>
  <text x="248" y="108" fill="#f59e0b" font-size="13" font-weight="bold" font-family="sans-serif">R</text>
  <circle cx="291" cy="77" r="4.5" fill="#22c55e"/>
  <text x="298" y="65" fill="#22c55e" font-size="13" font-weight="bold" font-family="sans-serif">M0(x0; y0)</text>
  <!-- Tangent line perpendicular to (3, -4) -> dir (4, 3) -->
  <line x1="211" y1="17" x2="391" y2="152" stroke="#22c55e" stroke-width="2.3"/>
  <text x="396" y="156" fill="#22c55e" font-size="13" font-weight="bold" font-family="sans-serif">Tiếp tuyến Δ</text>
  <!-- Right angle mark -->
  <polyline points="283,88 294,96 302,85" fill="none" stroke="#cbd5e1" stroke-width="1.3"/>
  <text x="365" y="220" fill="#cbd5e1" font-size="12" font-family="sans-serif">IM0 ⊥ Δ  =&gt;  d(I, Δ) = R</text>
</svg>
<br><em>Hình 1: Đường tròn (C) tâm I(a; b), bán kính R và tiếp tuyến Δ tại M0</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Xác định tâm, bán kính và nhận diện phương trình đường tròn
- **Phương pháp:**
  1. Nếu đề bài có hệ số $x^2$ và $y^2$ bằng $k \neq 1$, chia cả hai vế cho $k$ (điều kiện bắt buộc: hệ số của $x^2$ và $y^2$ phải **bằng nhau** và **không có** tích $xy$).
  2. Tìm $a, b$ bằng cách chia hệ số của $x$ và $y$ cho $-2$.
  3. Kiểm tra điều kiện $a^2 + b^2 - c > 0$ trước khi kết luận bán kính $R = \sqrt{a^2 + b^2 - c}$.

### Dạng 2: Lập phương trình đường tròn
- **Phương pháp:**
  - **Biết đường kính $AB$:** Tâm $I$ là trung điểm $AB$, bán kính $R = \frac{AB}{2}$.
  - **Biết tâm $I$ và tiếp xúc đường thẳng $\Delta$:** Bán kính $R = d(I, \Delta)$.
  - **Đi qua 3 điểm không thẳng hàng $A, B, C$:** Giả sử $(C): x^2 + y^2 - 2ax - 2by + c = 0$, thay toạ độ 3 điểm để lập hệ 3 phương trình bậc nhất giải tìm $a, b, c$.

### Dạng 3: Viết phương trình tiếp tuyến của đường tròn
- **Phương pháp:**
  - **Tại điểm $M_0 \in (C)$:** Kiểm tra $M_0 \in (C)$, dùng ngay VTPT $\overrightarrow{IM_0}$.
  - **Đi qua $A \notin (C)$ hoặc song song/vuông góc với đường thẳng $d$:** Viết dạng phương trình $\Delta$ có chứa tham số rồi giải điều kiện tiếp xúc $d(I, \Delta) = R$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Trong mặt phẳng $Oxy$, cho đường cong $(C)$ có phương trình: $x^2 + y^2 - 4x + 6y - 12 = 0$.
a) Chứng minh $(C)$ là một đường tròn, tìm tâm $I$ và bán kính $R$ của $(C)$.  
b) Viết phương trình tiếp tuyến của $(C)$ tại điểm $M(5; 1)$.

**Lời giải:**
a) Phương trình có dạng $x^2 + y^2 - 2ax - 2by + c = 0$ với:
$$a = \frac{-4}{-2} = 2, \quad b = \frac{6}{-2} = -3, \quad c = -12$$
Kiểm tra điều kiện:
$$a^2 + b^2 - c = 2^2 + (-3)^2 - (-12) = 4 + 9 + 12 = 25 > 0$$
Vậy $(C)$ là phương trình đường tròn có tâm $I(2; -3)$ và bán kính $R = \sqrt{25} = 5$.

b) Thay $M(5; 1)$ vào phương trình $(C)$: $5^2 + 1^2 - 4(5) + 6(1) - 12 = 25 + 1 - 20 + 6 - 12 = 0 \Rightarrow M \in (C)$.
Tiếp tuyến $\Delta$ tại $M(5; 1)$ có VTPT là $\overrightarrow{IM} = (5 - 2;\, 1 - (-3)) = (3; 4)$.
Phương trình tiếp tuyến $\Delta$ là:
$$3(x - 5) + 4(y - 1) = 0 \Longleftrightarrow 3x + 4y - 19 = 0$$

### Ví dụ 2 (Vận dụng)
Trong mặt phẳng $Oxy$, lập phương trình đường tròn $(C)$ đi qua ba điểm $A(1; 2)$, $B(5; 2)$ và $C(1; -4)$.

**Lời giải:**
Gọi phương trình đường tròn $(C)$ cần tìm có dạng:
$$x^2 + y^2 - 2ax - 2by + c = 0 \quad (\text{với } a^2 + b^2 - c > 0)$$
Vì $(C)$ đi qua ba điểm $A(1; 2)$, $B(5; 2)$, $C(1; -4)$ nên ta có hệ phương trình:
$$\begin{cases} 1^2 + 2^2 - 2a(1) - 2b(2) + c = 0 \\ 5^2 + 2^2 - 2a(5) - 2b(2) + c = 0 \\ 1^2 + (-4)^2 - 2a(1) - 2b(-4) + c = 0 \end{cases} \Longleftrightarrow \begin{cases} 2a + 4b - c = 5 \quad (1) \\ 10a + 4b - c = 29 \quad (2) \\ 2a - 8b - c = 17 \quad (3) \end{cases}$$
- Lấy $(2) - (1)$ vế theo vế: $8a = 24 \Rightarrow a = 3$.
- Lấy $(1) - (3)$ vế theo vế: $12b = -12 \Rightarrow b = -1$.
- Thay $a = 3, b = -1$ vào $(1)$: $2(3) + 4(-1) - c = 5 \Rightarrow 2 - c = 5 \Rightarrow c = -3$.
Kiểm tra: $a^2 + b^2 - c = 3^2 + (-1)^2 - (-3) = 13 > 0$ (thoả mãn).
Vậy phương trình đường tròn $(C)$ là:
$$x^2 + y^2 - 6x + 2y - 3 = 0 \quad \text{hay} \quad (x - 3)^2 + (y + 1)^2 = 13$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Điều kiện đường tròn:** Hệ số $x^2, y^2$ bằng nhau (đưa về $1$), không có $xy$, và $a^2 + b^2 - c > 0$.
> - **Tìm nhanh tâm $I(a;b)$:** Lấy hệ số của $x$ và $y$ chia cho $-2$ (khi hệ số $x^2, y^2$ đã là $1$).
> - **Bài toán cắt nhau/dây cung:** Luôn dựng tam giác vuông gồm bán kính $R$, khoảng cách $d(I, \Delta)$ và nửa dây cung $\frac{AB}{2}$ để dùng Pytago: $R^2 = d^2 + \left(\frac{AB}{2}\right)^2$.
> - **Lỗi thường gặp:** Quên chia hệ số khi gặp dạng $2x^2 + 2y^2 - 4x + \dots = 0$, hoặc quên thay $M_0$ vào $(C)$ để kiểm tra xem $M_0$ có nằm trên $(C)$ hay nằm ngoài $(C)$ trước khi viết tiếp tuyến.

---
[⬅ Quay lại danh mục chương](./README.md)
