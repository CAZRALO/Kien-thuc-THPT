# 📌 Chủ Đề: Giới Hạn Của Dãy Số

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương V: Giới Hạn và Hàm Số Liên Tục**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nhận biết được khái niệm giới hạn hữu hạn và giới hạn vô cực của dãy số.
- Nắm vững các giới hạn cơ bản và các phép toán (định lí) về giới hạn hữu hạn, quy tắc giới hạn vô cực.
- Tính được tổng của cấp số nhân lùi vô hạn và vận dụng vào bài toán đổi số thập phân vô hạn tuần hoàn hoặc hình học.
- Vận dụng thành thạo kĩ thuật chia cho lũy thừa bậc cao nhất và nhân liên hợp để tính giới hạn dãy số.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Giới hạn hữu hạn của dãy số
- **Dãy số có giới hạn $0$:** Ta nói dãy số $(u_n)$ có giới hạn là $0$ khi $n$ dần tới dương vô cực, kí hiệu $\lim_{n \to +\infty} u_n = 0$ (hoặc $\lim u_n = 0$), nếu $|u_n|$ có thể nhỏ hơn một số dương bé tuỳ ý, kể từ một số hạng nào đó trở đi.
- **Dãy số có giới hạn $a$:** Ta nói dãy số $(u_n)$ có giới hạn là số thực $a$ khi $n \to +\infty$, kí hiệu $\lim_{n \to +\infty} u_n = a$ (hoặc $\lim u_n = a$), nếu $\lim_{n \to +\infty} (u_n - a) = 0$.
- **Cấp số nhân lùi vô hạn:** Là cấp số nhân vô hạn $(u_n)$ có công bội $q$ thoả mãn $|q| < 1$. Tổng của cấp số nhân lùi vô hạn là $S = u_1 + u_2 + \dots + u_n + \dots = \frac{u_1}{1 - q}$.

### 2. Giới hạn vô cực của dãy số
- Ta nói dãy số $(u_n)$ có giới hạn là $+\infty$ khi $n \to +\infty$, kí hiệu $\lim_{n \to +\infty} u_n = +\infty$, nếu $u_n$ có thể lớn hơn một số dương bất kì, kể từ một số hạng nào đó trở đi.
- Ta nói $\lim_{n \to +\infty} u_n = -\infty$ nếu $\lim_{n \to +\infty} (-u_n) = +\infty$.
- **Mối liên hệ:** Nếu $\lim u_n = +\infty$ (hoặc $-\infty$) thì $\lim \frac{1}{u_n} = 0$.

| Loại giới hạn | Điều kiện điển hình | Kết quả |
| :--- | :--- | :--- |
| Dãy phân thức $\lim \frac{1}{n^k}$ | $k \in \mathbb{N}^*$ | $0$ |
| Dãy luỹ thừa $\lim q^n$ | $\vert q\vert  < 1$ | $0$ |
| Dãy luỹ thừa $\lim q^n$ | $q > 1$ | $+\infty$ |
| Dãy đa thức $\lim n^k$ | $k \in \mathbb{N}^*$ | $+\infty$ |

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

Giả sử $\lim u_n = a$, $\lim v_n = b$ ($a, b \in \mathbb{R}$) và $c$ là hằng số:

1. **Các phép toán về giới hạn hữu hạn:**
$$\lim (u_n \pm v_n) = a \pm b \qquad ; \qquad \lim (u_n \cdot v_n) = a \cdot b \qquad ; \qquad \lim (c \cdot u_n) = c \cdot a$$
$$\lim \frac{u_n}{v_n} = \frac{a}{b} \quad (v_n \neq 0, \, b \neq 0) \qquad ; \qquad \lim \sqrt{u_n} = \sqrt{a} \quad (u_n \ge 0, \, a \ge 0)$$

2. **Tổng cấp số nhân lùi vô hạn ($|q| < 1$):**
$$S = \frac{u_1}{1 - q}$$

3. **Quy tắc tính giới hạn vô cực:**
- $\lim (u_n \cdot v_n) = \pm\infty$ khi $\lim u_n = L \neq 0$ và $\lim v_n = \pm\infty$ (áp dụng quy tắc dấu).
- $\lim \frac{u_n}{v_n} = 0$ khi $\lim u_n = L \in \mathbb{R}$ và $\lim v_n = \pm\infty$.
- $\lim \frac{u_n}{v_n} = \pm\infty$ khi $\lim u_n = L \neq 0$, $\lim v_n = 0$ và $v_n$ giữ nguyên dấu kể từ một chỉ số $n$ trở đi.

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Giới hạn dãy số (u_n)"] --> B["Giới hạn hữu hạn: lim u_n = a"]
    A --> C["Giới hạn vô cực: lim u_n = +-oo"]
    B --> B1["Cơ bản: 1/n^k -> 0, q^n -> 0 khi |q| < 1"]
    B --> B2["Định lí: Tổng, hiệu, tích, thương, căn"]
    B --> B3["CSN lùi vô hạn: S = u_1 / (1 - q)"]
    C --> C1["Cơ bản: n^k -> +oo, q^n -> +oo khi q > 1"]
    C --> C2["Quy tắc dấu của tích và thương"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" fill="#f8fafc" font-family="Arial, sans-serif" font-size="14" font-weight="bold" text-anchor="middle">Minh họa dãy số hội tụ về giới hạn L (|u_n - L| &lt; ε khi n &gt; N)</text>
  <rect x="65" y="95" width="440" height="60" fill="#22c55e" fill-opacity="0.14"/>
  <line x1="65" y1="95" x2="505" y2="95" stroke="#22c55e" stroke-width="1" stroke-dasharray="4,4"/>
  <line x1="65" y1="155" x2="505" y2="155" stroke="#22c55e" stroke-width="1" stroke-dasharray="4,4"/>
  <line x1="65" y1="125" x2="505" y2="125" stroke="#f59e0b" stroke-width="2" stroke-dasharray="6,4"/>
  <line x1="65" y1="240" x2="505" y2="240" stroke="#94a3b8" stroke-width="2"/>
  <line x1="65" y1="45" x2="65" y2="245" stroke="#94a3b8" stroke-width="2"/>
  <text x="52" y="100" fill="#22c55e" font-family="Arial, sans-serif" font-size="12" text-anchor="end">L + ε</text>
  <text x="52" y="129" fill="#f59e0b" font-family="Arial, sans-serif" font-size="13" font-weight="bold" text-anchor="end">L</text>
  <text x="52" y="159" fill="#22c55e" font-family="Arial, sans-serif" font-size="12" text-anchor="end">L - ε</text>
  <text x="515" y="244" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="13">n</text>
  <text x="50" y="55" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="13">u_n</text>
  <circle cx="95" cy="60" r="4.5" fill="#ef4444"/>
  <circle cx="130" cy="205" r="4.5" fill="#ef4444"/>
  <circle cx="165" cy="76" r="4.5" fill="#ef4444"/>
  <circle cx="200" cy="178" r="4.5" fill="#ef4444"/>
  <line x1="220" y1="48" x2="220" y2="240" stroke="#38bdf8" stroke-width="1.5" stroke-dasharray="3,3"/>
  <text x="220" y="258" fill="#38bdf8" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">N</text>
  <circle cx="235" cy="102" r="4.5" fill="#38bdf8"/>
  <circle cx="270" cy="145" r="4.5" fill="#38bdf8"/>
  <circle cx="305" cy="110" r="4.5" fill="#38bdf8"/>
  <circle cx="340" cy="138" r="4.5" fill="#38bdf8"/>
  <circle cx="375" cy="116" r="4.5" fill="#38bdf8"/>
  <circle cx="410" cy="131" r="4.5" fill="#38bdf8"/>
  <circle cx="445" cy="121" r="4.5" fill="#38bdf8"/>
  <circle cx="480" cy="127" r="4.5" fill="#38bdf8"/>
  <text x="365" y="75" fill="#38bdf8" font-family="Arial, sans-serif" font-size="12" text-anchor="middle">Kể từ n &gt; N, mọi u_n đều nằm trong (L - ε; L + ε)</text>
</svg>
<br><em>Hình 1: Mô phỏng sự hội tụ của dãy số (u_n) về giá trị giới hạn L</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Giới hạn dãy phân thức đại số (dạng $\frac{\infty}{\infty}$)
- **Phương pháp:**
  1. Xác định số mũ cao nhất $n^k$ của tử thức và mẫu thức.
  2. Chia cả tử và mẫu cho $n^k$ (hoặc đặt $n^k$ làm nhân tử chung, chú ý $\sqrt{n^{2k}} = n^k$ vì $n > 0$).
  3. Áp dụng $\lim \frac{1}{n^m} = 0$ ($m > 0$) và các định lí giới hạn để suy ra kết quả.

### Dạng 2: Giới hạn dãy chứa luỹ thừa $a^n$
- **Phương pháp:**
  1. Xác định cơ số có trị tuyệt đối lớn nhất $q_{\max}$.
  2. Chia cả tử và mẫu cho $q_{\max}^n$.
  3. Sử dụng kết quả $\lim \left(\frac{a}{q_{\max}}\right)^n = 0$ khi $|a| < |q_{\max}|$.

### Dạng 3: Giới hạn chứa căn thức (dạng vô định $\infty - \infty$) và tổng CSN lùi vô hạn
- **Phương pháp khử $\infty - \infty$:** Nhân và chia với biểu thức liên hợp dựa trên hằng đẳng thức $(A - B)(A + B) = A^2 - B^2$ hoặc $(A - B)(A^2 + AB + B^2) = A^3 - B^3$, sau đó đưa về Dạng 1.
- **Phương pháp tổng CSN lùi vô hạn:** Xác định đúng số hạng đầu $u_1$ và công bội $q$ ($|q| < 1$), áp dụng $S = \frac{u_1}{1 - q}$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Tính các giới hạn sau:  
a) $A = \lim \frac{3n^2 - 2n + 1}{2n^2 + 5n - 3}$  
b) $B = \lim \frac{2 \cdot 3^n - 5^n}{3^n + 2 \cdot 5^n}$

**Lời giải:**  
a) Chia cả tử và mẫu cho $n^2$ (bậc cao nhất của tử và mẫu):
$$A = \lim \frac{3 - \frac{2}{n} + \frac{1}{n^2}}{2 + \frac{5}{n} - \frac{3}{n^2}} = \frac{3 - 0 + 0}{2 + 0 - 0} = \frac{3}{2}.$$
b) Chia cả tử và mẫu cho $5^n$ (luỹ thừa có cơ số lớn nhất):
$$B = \lim \frac{2 \cdot \left(\frac{3}{5}\right)^n - 1}{\left(\frac{3}{5}\right)^n + 2} = \frac{2 \cdot 0 - 1}{0 + 2} = -\frac{1}{2} \quad \left(\text{vì } \lim \left(\frac{3}{5}\right)^n = 0\right).$$

### Ví dụ 2 (Vận dụng)
Cho dãy số $(u_n)$ với $u_n = \sqrt{4n^2 + an + 1} - 2n$ ($a \in \mathbb{R}$). Tìm tất cả các giá trị của tham số $a$ để $\lim u_n = 3$.

**Lời giải:**  
Biến đổi biểu thức bằng cách nhân lượng liên hợp $\sqrt{4n^2 + an + 1} + 2n$ ($> 0$ với mọi $n \ge 1$):
$$u_n = \frac{\left(\sqrt{4n^2 + an + 1} - 2n\right)\left(\sqrt{4n^2 + an + 1} + 2n\right)}{\sqrt{4n^2 + an + 1} + 2n} = \frac{(4n^2 + an + 1) - 4n^2}{\sqrt{4n^2 + an + 1} + 2n} = \frac{an + 1}{\sqrt{4n^2 + an + 1} + 2n}.$$
Chia cả tử và mẫu cho $n > 0$ (lưu ý $\frac{\sqrt{4n^2 + an + 1}}{n} = \sqrt{4 + \frac{a}{n} + \frac{1}{n^2}}$):
$$\lim u_n = \lim \frac{a + \frac{1}{n}}{\sqrt{4 + \frac{a}{n} + \frac{1}{n^2}} + 2} = \frac{a}{\sqrt{4} + 2} = \frac{a}{4}.$$
Theo giả thiết $\lim u_n = 3 \iff \frac{a}{4} = 3 \iff a = 12$. Vậy $a = 12$ là giá trị cần tìm.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Mẹo trắc nghiệm phân thức $\lim \frac{P(n)}{Q(n)}$:**
>   + Nếu $\deg P < \deg Q \implies \lim = 0$.
>   + Nếu $\deg P = \deg Q \implies \lim = \frac{\text{hệ số bậc cao nhất của } P}{\text{hệ số bậc cao nhất của } Q}$.
>   + Nếu $\deg P > \deg Q \implies \lim = \pm\infty$ (xét dấu tỉ số hai hệ số cao nhất).
> - **Lỗi sai thường gặp:** Không được tách $\lim (u_n - v_n) = \lim u_n - \lim v_n$ khi hai dãy cùng tiến ra $+\infty$ (dạng vô định $\infty - \infty$); phải khử dạng vô định bằng cách đặt nhân tử chung hoặc nhân liên hợp trước.

---
[⬅ Quay lại danh mục chương](./README.md)