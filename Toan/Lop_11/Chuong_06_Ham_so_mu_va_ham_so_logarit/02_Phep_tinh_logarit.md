# 📌 Chủ Đề: Phép Tính Lôgarit

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương VI: Hàm Số Mũ và Hàm Số Lôgarit**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Hiểu rõ định nghĩa lôgarit cơ số $a$ của một số dương $b$, lôgarit thập phân và lôgarit tự nhiên $\ln b$.
- Nắm vững điều kiện tồn tại của biểu thức $\log_a b$ và các tính chất cơ bản của phép tính lôgarit.
- Vận dụng thành thạo quy tắc tính lôgarit của một tích, một thương, một lũy thừa và công thức đổi cơ số.
- Sử dụng máy tính cầm tay và biến đổi đại số để tính toán, biểu diễn các lôgarit phức tạp theo các ẩn cho trước.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Định nghĩa lôgarit
Cho hai số thực dương $a, b$ với $a \neq 1$. Số thực $\alpha$ thỏa mãn $a^\alpha = b$ được gọi là **lôgarit cơ số $a$ của $b$**, kí hiệu là $\log_a b$:
$$\alpha = \log_a b \iff a^\alpha = b \quad (a > 0, \; a \neq 1, \; b > 0)$$

- **Lôgarit thập phân:** Là lôgarit cơ số $10$, viết gọn là $\log b$ hoặc $\lg b$ ($\log b = \log_{10} b$).
- **Lôgarit tự nhiên:** Là lôgarit cơ số $e$ (với $e \approx 2{,}71828...$), kí hiệu là $\ln b$ ($\ln b = \log_e b$).

### 2. Điều kiện có nghĩa và tính chất cơ bản
Biểu thức $\log_a b$ có nghĩa khi và chỉ khi:
$$0 < a \neq 1 \quad \text{và} \quad b > 0$$

Từ định nghĩa, với $a > 0, a \neq 1$ và $b > 0$, ta có các hằng đẳng thức nền tảng:
- $\log_a 1 = 0$ (vì $a^0 = 1$) và $\log_a a = 1$ (vì $a^1 = a$).
- $a^{\log_a b} = b$ và $\log_a (a^\alpha) = \alpha$ ($\forall \alpha \in \mathbb{R}$).

### 3. Quy tắc tính và đổi cơ số
Phép tính lôgarit biến phép **nhân/chia** thành phép **cộng/trừ**, biến phép **lũy thừa** thành phép **nhân hệ số**. Khi hai lôgarit khác cơ số, ta luôn có thể đưa chúng về cùng một cơ số trung gian $c$ ($0 < c \neq 1$) nhờ công thức đổi cơ số.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

Giả sử tất cả các biểu thức lôgarit đều có nghĩa ($a, c > 0; a, c \neq 1; M, N, b > 0; \alpha \in \mathbb{R}, \beta \neq 0$):

| Nhóm công thức | Công thức chuẩn | Lưu ý quan trọng |
| :--- | :--- | :--- |
| **Lôgarit của tích** | $\log_a (M \cdot N) = \log_a M + \log_a N$ | Điều kiện $M > 0, N > 0$ (nếu $MN > 0$ nhưng $M, N < 0$ phải dùng $\|M\|, \|N\|$) |
| **Lôgarit của thương** | $\log_a \left(\dfrac{M}{N}\right) = \log_a M - \log_a N$ | Lôgarit tử trừ lôgarit mẫu |
| **Lôgarit của lũy thừa** | $\log_a (M^\alpha) = \alpha \log_a M$ | Khi $\alpha$ chẵn: $\log_a(x^2) = 2\log_a\|x\|$ ($x \neq 0$) |
| **Đưa mũ từ cơ số ra ngoài** | $\log_{a^\beta} b = \dfrac{1}{\beta} \log_a b$ | Đặc biệt: $\log_{\frac{1}{a}} b = -\log_a b$ |
| **Công thức đổi cơ số** | $\log_a b = \dfrac{\log_c b}{\log_c a}$ | Hệ quả: $\log_a b = \dfrac{1}{\log_b a}$ ($b \neq 1$) |
| **Quy tắc nối chuỗi** | $\log_a b \cdot \log_b c = \log_a c$ | Tổng quát: $\log_a b \cdot \log_b c \cdot \log_c d = \log_a d$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart LR
    A["a^α = b (0 &lt; a khác 1, b &gt; 0)"] <-->|"Định nghĩa tương đương"| B["α = log_a(b)"]
    B --> C["Cơ số 10: log(b)"]
    B --> D["Cơ số e: ln(b)"]
    B --> E["Quy tắc tính"]
    E --> E1["Tích -&gt; Tổng"]
    E --> E2["Thương -&gt; Hiệu"]
    E --> E3["Lũy thừa -&gt; Nhân"]
    E --> E4["Đổi cơ số: log_c(b) / log_c(a)"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" fill="#f8fafc" font-family="Arial, sans-serif" font-size="14" font-weight="bold" text-anchor="middle">CẦU NỐI LŨY THỪA - LÔGARIT &amp; ĐỔI CƠ SỐ</text>
  <!-- Top conversion -->
  <rect x="35" y="48" width="185" height="72" rx="8" fill="#1e293b" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="127" y="75" fill="#38bdf8" font-family="Arial, sans-serif" font-size="14" font-weight="bold" text-anchor="middle">a^α = b</text>
  <text x="127" y="96" fill="#94a3b8" font-family="Arial, sans-serif" font-size="11" text-anchor="middle">Dạng lũy thừa (0 &lt; a ≠ 1)</text>
  <rect x="320" y="48" width="185" height="72" rx="8" fill="#1e293b" stroke="#22c55e" stroke-width="1.5"/>
  <text x="412" y="75" fill="#22c55e" font-family="Arial, sans-serif" font-size="14" font-weight="bold" text-anchor="middle">α = log_a(b)</text>
  <text x="412" y="96" fill="#94a3b8" font-family="Arial, sans-serif" font-size="11" text-anchor="middle">Dạng lôgarit (b &gt; 0)</text>
  <line x1="226" y1="78" x2="314" y2="78" stroke="#f59e0b" stroke-width="2"/>
  <polygon points="314,78 306,74 306,82" fill="#f59e0b"/>
  <polygon points="226,78 234,74 234,82" fill="#f59e0b"/>
  <text x="270" y="70" fill="#f59e0b" font-family="Arial, sans-serif" font-size="11" font-weight="bold" text-anchor="middle">Tương đương</text>
  <!-- Bottom: Change of base & Special bases -->
  <rect x="35" y="142" width="230" height="114" rx="8" fill="#1e293b" stroke="#f59e0b" stroke-width="1.5"/>
  <text x="150" y="166" fill="#f59e0b" font-family="Arial, sans-serif" font-size="13" font-weight="bold" text-anchor="middle">Công thức đổi cơ số c</text>
  <text x="150" y="196" fill="#f8fafc" font-family="Arial, sans-serif" font-size="14" font-weight="bold" text-anchor="middle">log_a(b) = log_c(b) / log_c(a)</text>
  <text x="150" y="222" fill="#e2e8f0" font-family="Arial, sans-serif" font-size="11" text-anchor="middle">Mẹo: "Trên chia dưới" (b ở trên, a ở dưới)</text>
  <text x="150" y="240" fill="#22c55e" font-family="Arial, sans-serif" font-size="11" text-anchor="middle">log_a(b) = ln(b) / ln(a) = log(b) / log(a)</text>
  <rect x="285" y="142" width="220" height="114" rx="8" fill="#1e293b" stroke="#ef4444" stroke-width="1.5"/>
  <text x="395" y="166" fill="#ef4444" font-family="Arial, sans-serif" font-size="13" font-weight="bold" text-anchor="middle">Cảnh báo lỗi sai hay gặp</text>
  <text x="395" y="192" fill="#fca5a5" font-family="Arial, sans-serif" font-size="12" text-anchor="middle">log_a(M + N) ≠ log_a(M) + log_a(N)</text>
  <text x="395" y="216" fill="#fca5a5" font-family="Arial, sans-serif" font-size="12" text-anchor="middle">log_a(M) / log_a(N) ≠ log_a(M - N)</text>
  <text x="395" y="240" fill="#38bdf8" font-family="Arial, sans-serif" font-size="11" text-anchor="middle">Chú ý điều kiện: 0 &lt; a ≠ 1 và b &gt; 0</text>
</svg>
<br><em>Hình 1: Mối liên hệ giữa lũy thừa và lôgarit cùng quy tắc đổi cơ số</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính giá trị biểu thức chứa lôgarit
- **Phương pháp:**
  1. Đưa các số bên trong lôgarit và cơ số về dạng lũy thừa của cùng một số nguyên tố ($4 = 2^2$, $\frac{1}{27} = 3^{-3}$, $\sqrt{a} = a^{\frac{1}{2}}$).
  2. Áp dụng $\log_{a^\beta} a^\alpha = \dfrac{\alpha}{\beta}$ và $a^{\log_a b} = b$.
  3. Gom các hạng tử cùng cơ số theo quy tắc cộng thành nhân, trừ thành chia.

### Dạng 2: Biểu diễn một lôgarit theo các lôgarit cho trước
- **Phương pháp:**
  1. Chọn một **cơ số chung** xuất hiện nhiều nhất trong giả thiết (nếu giả thiết là $\log_a b$ và $\log_b c$ thì đưa hết về cơ số $b$ hoặc $a$).
  2. Dùng công thức đổi cơ số $\log_x y = \dfrac{\log_c y}{\log_c x}$.
  3. Phân tích $x, y$ ra thừa số nguyên tố rồi tách thành tổng các lôgarit cơ bản.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết - Thông hiểu)
Tính giá trị của biểu thức:
$$A = \log_2 16 + \log_3 \frac{1}{27} - 2^{\log_2 5} + \ln\left(e^3\right)$$

**Lời giải:**
Áp dụng trực tiếp các tính chất cơ bản của lôgarit:
- $\log_2 16 = \log_2 (2^4) = 4$.
- $\log_3 \dfrac{1}{27} = \log_3 (3^{-3}) = -3$.
- $2^{\log_2 5} = 5$ (theo công thức $a^{\log_a b} = b$).
- $\ln(e^3) = \log_e(e^3) = 3$.

Thay vào biểu thức $A$:
$$A = 4 + (-3) - 5 + 3 = -1.$$

### Ví dụ 2 (Vận dụng)
Đặt $a = \log_2 3$ và $b = \log_3 5$. Hãy biểu diễn $\log_{15} 120$ theo $a$ và $b$.

**Lời giải:**
Ta chọn cơ số chung là $2$ để biến đổi toàn bộ bài toán:
- Từ giả thiết: $\log_2 3 = a$.
- Áp dụng quy tắc nối chuỗi: $\log_2 5 = \log_2 3 \cdot \log_3 5 = ab$.

Phân tích $120$ và $15$ ra thừa số nguyên tố: $120 = 2^3 \cdot 3 \cdot 5$ và $15 = 3 \cdot 5$.  
Dùng công thức đổi về cơ số $2$:
$$\log_{15} 120 = \frac{\log_2 120}{\log_2 15} = \frac{\log_2(2^3 \cdot 3 \cdot 5)}{\log_2(3 \cdot 5)} = \frac{3\log_2 2 + \log_2 3 + \log_2 5}{\log_2 3 + \log_2 5}$$
Thay $\log_2 2 = 1$, $\log_2 3 = a$, $\log_2 5 = ab$, ta thu được:
$$\log_{15} 120 = \frac{3 + a + ab}{a + ab}.$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo nhớ nhanh & bẫy trắc nghiệm thường gặp:**
> - **Mẹo đọc nhanh $\log_{a^\beta}(a^\alpha) = \dfrac{\alpha}{\beta}$:** Số mũ của biểu thức trên tử nằm ở **tử**, số mũ của cơ số nằm ở **mẫu**.
> - **Cẩn thận khi hạ số mũ chẵn:** Với $x \neq 0$, $\log_a(x^2) = 2\log_a|x|$, **không được** bỏ dấu trị tuyệt đối nếu chưa biết $x > 0$.
> - **Phân biệt hai hằng đẳng thức:** $\log_a(M \cdot N) = \log_a M + \log_a N$ (tích bên trong $\leftrightarrow$ tổng bên ngoài), tuyệt đối **không** tách $\log_a(M+N)$ thành tổng hai lôgarit!

---
[⬅ Quay lại danh mục chương](./README.md)
