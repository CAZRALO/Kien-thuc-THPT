# 📌 Chủ Đề: Phương Trình và Bất Phương Trình Mũ, Lôgarit

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương VI: Hàm Số Mũ và Hàm Số Lôgarit**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Giải thành thạo các phương trình và bất phương trình mũ, lôgarit cơ bản.
- Vận dụng linh hoạt các phương pháp giải chuẩn: đưa về cùng cơ số, đặt ẩn phụ, lôgarit hóa hoặc mũ hóa.
- Chú ý đặt điều kiện xác định khi giải phương trình, bất phương trình lôgarit và kiểm soát đúng chiều bất đẳng thức theo cơ số.
- Liên hệ giải quyết các bài toán thực tiễn về thời gian tăng trưởng, lãi suất hoặc chu kì bán rã.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Phương trình mũ và phương trình lôgarit cơ bản ($a > 0, a \neq 1$)
- **Phương trình mũ cơ bản $a^x = b$:**
  + Nếu $b \le 0$: phương trình **vô nghiệm** (vì $a^x > 0, \forall x \in \mathbb{R}$).
  + Nếu $b > 0$: phương trình có **nghiệm duy nhất** $x = \log_a b$.
- **Phương trình lôgarit cơ bản $\log_a x = b$:**
  + Với mọi $b \in \mathbb{R}$, phương trình luôn có **nghiệm duy nhất** $x = a^b$ (tự động thỏa mãn $x > 0$).

### 2. Bất phương trình mũ và lôgarit cơ bản ($a > 0, a \neq 1$)
- **Bất phương trình mũ $a^x > b$ (hoặc $\ge, <, \le$):**
  + Nếu $b \le 0$: $a^x > b$ nghiệm đúng với mọi $x \in \mathbb{R}$; ngược lại $a^x \le b$ vô nghiệm.
  + Nếu $b > 0$: khi $a > 1$ thì $x > \log_a b$ (**giữ chiều**); khi $0 < a < 1$ thì $x < \log_a b$ (**đảo chiều**).
- **Bất phương trình lôgarit $\log_a x > b$ (hoặc $\ge, <, \le$):**
  + Luôn nhớ điều kiện $x > 0$.
  + Khi $a > 1$: $\log_a x > b \iff x > a^b$ (và $\log_a x < b \iff 0 < x < a^b$).
  + Khi $0 < a < 1$: $\log_a x > b \iff 0 < x < a^b$ (và $\log_a x < b \iff x > a^b$).

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

Với $a > 0, a \neq 1$, ta có các phép biến đổi tương đương thường dùng:

| Dạng bài toán | Trường hợp $a > 1$ (Cùng chiều) | Trường hợp $0 < a < 1$ (Đảo chiều) |
| :--- | :--- | :--- |
| $a^{f(x)} = a^{g(x)}$ | $f(x) = g(x)$ | $f(x) = g(x)$ |
| $a^{f(x)} > a^{g(x)}$ | $f(x) > g(x)$ | $f(x) < g(x)$ |
| $\log_a f(x) = \log_a g(x)$ | $\begin{cases} f(x) > 0 \text{ (hoặc } g(x) > 0) \\ f(x) = g(x) \end{cases}$ | $\begin{cases} f(x) > 0 \text{ (hoặc } g(x) > 0) \\ f(x) = g(x) \end{cases}$ |
| $\log_a f(x) > \log_a g(x)$ | $f(x) > g(x) > 0$ | $0 < f(x) < g(x)$ |
| **Đặt ẩn phụ** | $t = a^{u(x)} \implies \mathbf{t > 0}$ | $t = \log_a u(x) \implies \mathbf{t \in \mathbb{R}}$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["PT / BPT Mũ và Lôgarit"] --> B["Bước 1: Đặt ĐK xác định (biểu thức trong log &gt; 0)"]
    B --> C{"Nhận dạng cấu trúc"}
    C -->|"Cùng cơ số / Đưa về cùng cơ số"| D["So sánh hai số mũ hoặc biểu thức"]
    C -->|"Dạng đa thức theo a^x hoặc log_a(x)"| E["Đặt ẩn phụ t (lưu ý t &gt; 0 nếu t = a^x)"]
    C -->|"Khác cơ số dạng a^f = b^g"| F["Lôgarit hóa hai vế"]
    D --> G["Xét cơ số a &gt; 1 giữ chiều, 0 &lt; a &lt; 1 đảo chiều"]
    E --> G
    F --> G
    G --> H["Đối chiếu ĐK xác định và kết luận nghiệm"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="26" fill="#f8fafc" font-family="Arial, sans-serif" font-size="13" font-weight="bold" text-anchor="middle">TRỤC NGHIỆM BẤT PHƯƠNG TRÌNH LÔGARIT log_a(x) &gt; b</text>
  <!-- Case 1: a > 1 -->
  <rect x="24" y="44" width="492" height="96" rx="8" fill="#1e293b" stroke="#22c55e" stroke-width="1.5"/>
  <text x="42" y="68" fill="#22c55e" font-family="Arial, sans-serif" font-size="13" font-weight="bold">Trường hợp 1: a &gt; 1 (Giữ nguyên chiều ⇒ x &gt; a^b)</text>
  <line x1="60" y1="104" x2="480" y2="104" stroke="#94a3b8" stroke-width="2"/>
  <line x1="250" y1="104" x2="480" y2="104" stroke="#22c55e" stroke-width="5"/>
  <circle cx="130" cy="104" r="5" fill="#0f172a" stroke="#ef4444" stroke-width="2"/>
  <circle cx="250" cy="104" r="5" fill="#0f172a" stroke="#22c55e" stroke-width="2"/>
  <text x="130" y="126" fill="#ef4444" font-family="Arial, sans-serif" font-size="12" text-anchor="middle">0</text>
  <text x="250" y="126" fill="#22c55e" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">a^b</text>
  <text x="365" y="92" fill="#22c55e" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">Tập nghiệm: (a^b; +∞)</text>

  <!-- Case 2: 0 < a < 1 -->
  <rect x="24" y="156" width="492" height="106" rx="8" fill="#1e293b" stroke="#f59e0b" stroke-width="1.5"/>
  <text x="42" y="180" fill="#f59e0b" font-family="Arial, sans-serif" font-size="13" font-weight="bold">Trường hợp 2: 0 &lt; a &lt; 1 (Đảo chiều + Chặn dưới 0 ⇒ 0 &lt; x &lt; a^b)</text>
  <line x1="60" y1="216" x2="480" y2="216" stroke="#94a3b8" stroke-width="2"/>
  <line x1="130" y1="216" x2="290" y2="216" stroke="#38bdf8" stroke-width="5"/>
  <circle cx="130" cy="216" r="5" fill="#0f172a" stroke="#ef4444" stroke-width="2"/>
  <circle cx="290" cy="216" r="5" fill="#0f172a" stroke="#38bdf8" stroke-width="2"/>
  <text x="130" y="238" fill="#ef4444" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">0</text>
  <text x="290" y="238" fill="#38bdf8" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">a^b</text>
  <text x="210" y="204" fill="#38bdf8" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">(0; a^b)</text>
  <text x="405" y="242" fill="#ef4444" font-family="Arial, sans-serif" font-size="11" text-anchor="middle">Quên chặn 0 là sai!</text>
</svg>
<br><em>Hình 1: Biểu diễn miền nghiệm của bất phương trình lôgarit cơ bản trên trục số</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Phương pháp đưa về cùng cơ số
- **Phương pháp:**
  1. Đặt điều kiện xác định (nếu có chứa ẩn trong biểu thức lôgarit).
  2. Biến đổi các cơ số về cùng một cơ số $a$ bằng tính chất lũy thừa ($4^x = 2^{2x}$, $\frac{1}{3} = 3^{-1}$) hoặc đổi cơ số lôgarit ($\log_4 x = \frac{1}{2}\log_2 x$).
  3. Giải phương trình hoặc bất phương trình đại số nhận được (chú ý chiều khi $0 < a < 1$).

### Dạng 2: Phương pháp đặt ẩn phụ
- **Phương pháp:**
  1. Nhận diện dạng bậc hai hoặc phân thức theo $a^x$ (như $a^{2x}, a^{x+1}$) hoặc theo $\log_a x$.
  2. Đặt $t = a^x$ (bắt buộc kèm điều kiện **$t > 0$**) hoặc $t = \log_a x$ ($t \in \mathbb{R}$, nhớ điều kiện $x > 0$).
  3. Giải phương trình/bất phương trình theo $t$, đối chiếu điều kiện của $t$, sau đó giải ngược tìm $x$.

### Dạng 3: Phương pháp lôgarit hóa
- **Phương pháp:** Áp dụng cho phương trình dạng $a^{f(x)} = b^{g(x)}$ ($a, b > 0; a, b \neq 1$). Lấy $\log_a$ (hoặc $\ln$) hai vế để hạ số mũ xuống:
  $$f(x) = g(x) \cdot \log_a b.$$

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết - Thông hiểu)
Giải bất phương trình:
$$\log_{\frac{1}{2}}(2x - 1) \ge -2$$

**Lời giải:**
- **Điều kiện xác định:** $2x - 1 > 0 \iff x > \dfrac{1}{2}$.
- Vì cơ số $a = \dfrac{1}{2} \in (0; 1)$ nên khi bỏ lôgarit ta phải **đảo chiều** bất phương trình:
  $$2x - 1 \le \left(\frac{1}{2}\right)^{-2} \iff 2x - 1 \le 4 \iff 2x \le 5 \iff x \le \frac{5}{2}.$$
- Kết hợp với điều kiện $x > \dfrac{1}{2}$, ta có $\dfrac{1}{2} < x \le \dfrac{5}{2}$.

Vậy tập nghiệm của bất phương trình là $S = \left(\dfrac{1}{2}; \dfrac{5}{2}\right]$.

### Ví dụ 2 (Vận dụng)
Giải bất phương trình:
$$9^x - 2 \cdot 3^{x+1} - 27 \le 0$$

**Lời giải:**
Ta viết lại bất phương trình dưới dạng cùng cơ số $3$:
$$\left(3^x\right)^2 - 2 \cdot 3 \cdot 3^x - 27 \le 0 \iff \left(3^x\right)^2 - 6 \cdot 3^x - 27 \le 0.$$
Đặt $t = 3^x$ với điều kiện **$t > 0$**, bất phương trình trở thành:
$$t^2 - 6t - 27 \le 0 \iff (t + 3)(t - 9) \le 0 \iff -3 \le t \le 9.$$
Kết hợp với điều kiện $t > 0$, ta thu được:
$$0 < t \le 9 \iff 3^x \le 3^2.$$
Vì cơ số $3 > 1$ nên giữ nguyên chiều bất đẳng thức: $x \le 2$.

Vậy tập nghiệm của bất phương trình là $S = (-\infty; 2]$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Checklist 4 bước chống mất điểm câu PT - BPT Mũ & Lôgarit:**
> 1. **Điều kiện trước, biến đổi sau:** Mọi phép biến đổi kiểu $\log_a(x^2 - 1) = \log_a(x-1) + \log_a(x+1)$ có thể làm **thay đổi tập xác định**; luôn đặt điều kiện ở phương trình/bất phương trình gốc trước khi tách gộp.
> 2. **Bẫy cơ số bé hơn 1:** Gặp $\frac{1}{2}, 0{,}5, \frac{1}{e}, \sqrt{2} - 1, \frac{\pi}{4}$ (đều nằm trong $(0; 1)$) thì **bắt buộc đổi chiều** khi khử cơ số.
> 3. **Bẫy chặn dưới số $0$:** Giải $\log_{\frac{1}{3}} x > 2$ ra $x < \frac{1}{9}$ nhưng tập nghiệm phải là $\left(0; \frac{1}{9}\right)$ vì $x > 0$.
> 4. **Bẫy ẩn phụ $t = a^x$:** Luôn ghi $t > 0$ ngay dòng đầu đặt ẩn để loại nghiệm $t \le 0$ hoặc chặn đầu dưới trong bất phương trình.

---
[⬅ Quay lại danh mục chương](./README.md)
