# 📌 Chủ Đề: Phép Tính Lũy Thừa

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương VI: Hàm Số Mũ và Hàm Số Lôgarit**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nhận biết được khái niệm lũy thừa với số mũ nguyên, số mũ hữu tỉ và số mũ thực của một số thực dương.
- Xác định đúng điều kiện tồn tại (tập xác định) của biểu thức lũy thừa $a^\alpha$ tùy theo bản chất của số mũ $\alpha$.
- Vận dụng thành thạo các tính chất của phép tính lũy thừa để biến đổi, rút gọn biểu thức và so sánh các lũy thừa.
- Giải quyết được một số bài toán thực tiễn liên quan đến lũy thừa (tính lãi kép, tăng trưởng dân số, phân rã phóng xạ).

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Lũy thừa với số mũ nguyên
Cho $a \in \mathbb{R}$ và $n \in \mathbb{N}^*$:
- Lũy thừa bậc $n$ của $a$ là tích của $n$ thừa số bằng $a$: $a^n = \underbrace{a \cdot a \cdots a}_{n \text{ thừa số}}$.
- Với $a \neq 0$: quy ước $a^0 = 1$ và $a^{-n} = \dfrac{1}{a^n}$.
- **Lưu ý:** Các biểu thức $0^0$ và $0^{-n}$ ($n \in \mathbb{N}^*$) **không có nghĩa**.

### 2. Căn bậc $n$ và lũy thừa với số mũ hữu tỉ
- **Căn bậc $n$:** Cho số nguyên $n \ge 2$. Số thực $b$ là căn bậc $n$ của $a$ nếu $b^n = a$.
  + Nếu $n$ lẻ: với mọi $a \in \mathbb{R}$, có duy nhất một căn bậc $n$ của $a$, kí hiệu $\sqrt[n]{a}$.
  + Nếu $n$ chẵn: nếu $a < 0$ không tồn tại căn bậc $n$; nếu $a = 0$ có một căn là $0$; nếu $a > 0$ có hai căn đối nhau là $\sqrt[n]{a}$ và $-\sqrt[n]{a}$.
- **Lũy thừa với số mũ hữu tỉ:** Cho số thực $a > 0$ và số hữu tỉ $r = \dfrac{m}{n}$ ($m \in \mathbb{Z}, n \in \mathbb{N}, n \ge 2$):
  $$a^{\frac{m}{n}} = \sqrt[n]{a^m}$$

### 3. Lũy thừa với số mũ thực và điều kiện xác định
Cho số thực $a > 0$ và số thực $\alpha \in \mathbb{R}$ bất kì. Nếu $(r_n)$ là dãy số hữu tỉ sao cho $\lim_{n \to +\infty} r_n = \alpha$ thì $a^\alpha = \lim_{n \to +\infty} a^{r_n}$.

| Loại số mũ $\alpha$ của $a^\alpha$ | Ví dụ minh họa | Điều kiện của cơ số $a$ |
| :--- | :--- | :--- |
| Nguyên dương ($\alpha \in \mathbb{N}^*$) | $x^3$, $(x-1)^2$ | $a \in \mathbb{R}$ (mọi số thực) |
| Nguyên âm hoặc bằng $0$ ($\alpha \in \mathbb{Z}, \alpha \le 0$) | $x^0$, $(x-2)^{-3}$ | $a \neq 0$ |
| Không nguyên ($\alpha \notin \mathbb{Z}$: hữu tỉ lẻ, vô tỉ) | $(x-1)^{\frac{1}{2}}$, $x^{\sqrt{2}}$ | $a > 0$ |

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

Với $a > 0, b > 0$ và mọi $\alpha, \beta \in \mathbb{R}$, ta có:

1. **Nhân, chia cùng cơ số:**
   $$a^\alpha \cdot a^\beta = a^{\alpha + \beta} \qquad ; \qquad \frac{a^\alpha}{a^\beta} = a^{\alpha - \beta}$$
2. **Lũy thừa của lũy thừa, tích và thương:**
   $$\left(a^\alpha\right)^\beta = a^{\alpha \cdot \beta} \qquad ; \qquad (a \cdot b)^\alpha = a^\alpha \cdot b^\alpha \qquad ; \qquad \left(\frac{a}{b}\right)^\alpha = \frac{a^\alpha}{b^\alpha}$$
3. **Liên hệ căn thức (với $a > 0$, $n, k \in \mathbb{N}, n \ge 2, k \ge 2$):**
   $$\sqrt[n]{a} = a^{\frac{1}{n}} \qquad ; \qquad \sqrt[n]{\sqrt[k]{a}} = \sqrt[nk]{a} \qquad ; \qquad \sqrt[n]{a^n} = \begin{cases} a & \text{nếu } n \text{ lẻ} \\ |a| & \text{nếu } n \text{ chẵn} \end{cases}$$
4. **Tính chất so sánh (với $\alpha, \beta \in \mathbb{R}$):**
   - Nếu $a > 1$ thì $a^\alpha > a^\beta \iff \alpha > \beta$ (**cùng chiều**).
   - Nếu $0 < a < 1$ thì $a^\alpha > a^\beta \iff \alpha < \beta$ (**ngược chiều**).
5. **Công thức lãi kép (ứng dụng thực tế):** Số tiền $A$ thu được sau $n$ kì hạn khi gửi vốn $P$ với lãi suất $r$/kì hạn:
   $$A = P(1 + r)^n$$

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Lũy thừa a^α"] --> B["α nguyên dương"]
    A --> C["α nguyên âm hoặc 0"]
    A --> D["α không nguyên (hữu tỉ, vô tỉ)"]
    B --> B1["Điều kiện: a thuộc R"]
    C --> C1["Điều kiện: a khác 0"]
    D --> D1["Điều kiện: a &gt; 0"]
    D1 --> E["Áp dụng đầy đủ 5 quy tắc tính và so sánh theo cơ số"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" fill="#f8fafc" font-family="Arial, sans-serif" font-size="14" font-weight="bold" text-anchor="middle">ĐIỀU KIỆN XÁC ĐỊNH &amp; QUY TẮC SO SÁNH LŨY THỪA a^α</text>
  <!-- Left box: Domain -->
  <rect x="20" y="46" width="240" height="214" rx="8" fill="#1e293b" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="140" y="70" fill="#38bdf8" font-family="Arial, sans-serif" font-size="13" font-weight="bold" text-anchor="middle">1. Miền xác định của cơ số a</text>
  <rect x="36" y="88" width="208" height="44" rx="6" fill="#0f172a" stroke="#22c55e" stroke-width="1"/>
  <text x="140" y="107" fill="#22c55e" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">α nguyên dương (1, 2, 3...)</text>
  <text x="140" y="124" fill="#e2e8f0" font-family="Arial, sans-serif" font-size="12" text-anchor="middle">Mọi a ∈ R</text>
  <rect x="36" y="144" width="208" height="44" rx="6" fill="#0f172a" stroke="#f59e0b" stroke-width="1"/>
  <text x="140" y="163" fill="#f59e0b" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">α nguyên âm hoặc α = 0</text>
  <text x="140" y="180" fill="#e2e8f0" font-family="Arial, sans-serif" font-size="12" text-anchor="middle">Điều kiện: a ≠ 0</text>
  <rect x="36" y="200" width="208" height="44" rx="6" fill="#0f172a" stroke="#ef4444" stroke-width="1"/>
  <text x="140" y="219" fill="#ef4444" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">α không nguyên (1/2, π, √2...)</text>
  <text x="140" y="236" fill="#e2e8f0" font-family="Arial, sans-serif" font-size="12" text-anchor="middle">Điều kiện bắt buộc: a &gt; 0</text>
  <!-- Right box: Comparison -->
  <rect x="280" y="46" width="240" height="214" rx="8" fill="#1e293b" stroke="#22c55e" stroke-width="1.5"/>
  <text x="400" y="70" fill="#22c55e" font-family="Arial, sans-serif" font-size="13" font-weight="bold" text-anchor="middle">2. So sánh a^α và a^β</text>
  <line x1="305" y1="125" x2="495" y2="125" stroke="#94a3b8" stroke-width="2"/>
  <circle cx="320" cy="125" r="4" fill="#ef4444"/>
  <circle cx="405" cy="125" r="4" fill="#f59e0b"/>
  <text x="320" y="112" fill="#e2e8f0" font-family="Arial, sans-serif" font-size="12" text-anchor="middle">0</text>
  <text x="405" y="112" fill="#e2e8f0" font-family="Arial, sans-serif" font-size="12" text-anchor="middle">1</text>
  <text x="495" y="112" fill="#94a3b8" font-family="Arial, sans-serif" font-size="12" text-anchor="middle">a</text>
  <rect x="296" y="144" width="96" height="96" rx="6" fill="#0f172a" stroke="#f59e0b" stroke-width="1"/>
  <text x="344" y="166" fill="#f59e0b" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">0 &lt; a &lt; 1</text>
  <text x="344" y="188" fill="#e2e8f0" font-family="Arial, sans-serif" font-size="11" text-anchor="middle">a^α &gt; a^β</text>
  <text x="344" y="206" fill="#38bdf8" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">⇔ α &lt; β</text>
  <text x="344" y="226" fill="#ef4444" font-family="Arial, sans-serif" font-size="11" text-anchor="middle">(Ngược chiều)</text>
  <rect x="408" y="144" width="96" height="96" rx="6" fill="#0f172a" stroke="#22c55e" stroke-width="1"/>
  <text x="456" y="166" fill="#22c55e" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">a &gt; 1</text>
  <text x="456" y="188" fill="#e2e8f0" font-family="Arial, sans-serif" font-size="11" text-anchor="middle">a^α &gt; a^β</text>
  <text x="456" y="206" fill="#38bdf8" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">⇔ α &gt; β</text>
  <text x="456" y="226" fill="#22c55e" font-family="Arial, sans-serif" font-size="11" text-anchor="middle">(Cùng chiều)</text>
</svg>
<br><em>Hình 1: Phân loại điều kiện xác định cơ số và quy tắc so sánh hai lũy thừa cùng cơ số</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tìm điều kiện xác định của biểu thức lũy thừa
- **Phương pháp:** Xác định dạng số mũ $\alpha$ của từng biểu thức $u(x)^\alpha$:
  + Nếu $\alpha \in \mathbb{Z}, \alpha \le 0$: đặt điều kiện $u(x) \neq 0$.
  + Nếu $\alpha \notin \mathbb{Z}$ (phân số tối giản, số thập phân, số vô tỉ): đặt điều kiện $u(x) > 0$.
  + Lấy giao các điều kiện nếu biểu thức có nhiều số hạng.

### Dạng 2: Rút gọn và tính giá trị biểu thức chứa lũy thừa, căn thức
- **Phương pháp:**
  1. Đưa các căn thức về lũy thừa với số mũ hữu tỉ theo công thức $\sqrt[n]{a^m} = a^{\frac{m}{n}}$ (với $a > 0$).
  2. Phân tích các cơ số hợp số về tích các thừa số nguyên tố (như $4 = 2^2$, $27 = 3^3$, $6 = 2 \cdot 3$).
  3. Áp dụng quy tắc nhân, chia, lũy thừa tầng để thu gọn số mũ hoặc đặt nhân tử chung.

### Dạng 3: So sánh các lũy thừa
- **Phương pháp:** Đưa về **cùng cơ số** rồi xét khoảng giá trị của cơ số ($a > 1$ hay $0 < a < 1$), hoặc đưa về **cùng số mũ** dương (với $a, b > 0, \alpha > 0$: $a^\alpha > b^\alpha \iff a > b$), hoặc sử dụng số trung gian.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết - Thông hiểu)
Cho $a > 0$. Rút gọn biểu thức:
$$P = \frac{a^{\frac{4}{3}}\left(a^{-\frac{1}{3}} + a^{\frac{2}{3}}\right)}{a^{\frac{1}{4}}\left(a^{\frac{3}{4}} + a^{-\frac{1}{4}}\right)}$$

**Lời giải:**
Với $a > 0$, nhân phân phối ở cả tử số và mẫu số bằng quy tắc $a^\alpha \cdot a^\beta = a^{\alpha+\beta}$:
- Tử số: $a^{\frac{4}{3}} \cdot a^{-\frac{1}{3}} + a^{\frac{4}{3}} \cdot a^{\frac{2}{3}} = a^{\frac{4}{3} - \frac{1}{3}} + a^{\frac{4}{3} + \frac{2}{3}} = a^1 + a^2 = a(1 + a)$.
- Mẫu số: $a^{\frac{1}{4}} \cdot a^{\frac{3}{4}} + a^{\frac{1}{4}} \cdot a^{-\frac{1}{4}} = a^{\frac{1}{4} + \frac{3}{4}} + a^{\frac{1}{4} - \frac{1}{4}} = a^1 + a^0 = a + 1$.

Do $a > 0 \Rightarrow a + 1 > 0$, ta rút gọn được:
$$P = \frac{a(a + 1)}{a + 1} = a.$$

### Ví dụ 2 (Vận dụng)
a) Cho $a > 0$. Rút gọn biểu thức $M = \dfrac{\left(a^{\sqrt{3}-1}\right)^{\sqrt{3}+1}}{a^{\sqrt{5}-2} \cdot a^{3-\sqrt{5}}}$.  
b) Bác An gửi tiết kiệm $100$ triệu đồng vào ngân hàng theo thể thức lãi kép kì hạn $1$ năm với lãi suất $6\%$/năm (không rút gốc và lãi trong suốt thời gian gửi). Hỏi sau đúng $5$ năm, bác An nhận được cả gốc lẫn lãi là bao nhiêu tiền (làm tròn đến nghìn đồng)?

**Lời giải:**
a) Áp dụng các tính chất lũy thừa với số mũ thực ($a > 0$):
- Tử số: $\left(a^{\sqrt{3}-1}\right)^{\sqrt{3}+1} = a^{(\sqrt{3}-1)(\sqrt{3}+1)} = a^{3 - 1} = a^2$.
- Mẫu số: $a^{\sqrt{5}-2} \cdot a^{3-\sqrt{5}} = a^{(\sqrt{5}-2)+(3-\sqrt{5})} = a^1 = a$.

Vậy $M = \dfrac{a^2}{a} = a$.

b) Áp dụng công thức lãi kép $A = P(1 + r)^n$ với $P = 100\,000\,000$ đồng, $r = 6\% = 0{,}06$, $n = 5$:
$$A = 100\,000\,000 \cdot (1 + 0{,}06)^5 = 100\,000\,000 \cdot (1{,}06)^5 \approx 133\,822\,557{,}76 \text{ (đồng)}.$$
Làm tròn đến hàng nghìn, sau $5$ năm bác An nhận được khoảng **$133\,823\,000$ đồng**.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **3 Quy tắc vàng khi làm bài tập Lũy thừa:**
> 1. **Kiểm tra điều kiện trước tiên:** Hễ thấy số mũ **không nguyên** (như $\frac{1}{2}, -0{,}5, \pi, \sqrt{2}$) thì cơ số bắt buộc phải **dương hẳn ($> 0$)**; số mũ **nguyên âm hoặc $0$** thì cơ số **khác $0$**.
> 2. **Cẩn thận dấu trị tuyệt đối:** Với căn bậc chẵn $n$, $\sqrt[n]{a^n} = |a|$ chứ không phải $a$; ngược lại với $a > 0$ thì luôn chuyển $\sqrt[n]{a^m} = a^{\frac{m}{n}}$ để tính cực nhanh.
> 3. **So sánh lũy thừa:** Cơ số $> 1$ giữ nguyên chiều, cơ số $0 < a < 1$ nhớ **đảo chiều** bất đẳng thức. Không được viết $\left((-2)^2\right)^{\frac{1}{2}} = (-2)^{2 \cdot \frac{1}{2}} = -2$ vì công thức $(a^\alpha)^\beta = a^{\alpha\beta}$ chỉ đúng khi $a > 0$.

---
[⬅ Quay lại danh mục chương](./README.md)
