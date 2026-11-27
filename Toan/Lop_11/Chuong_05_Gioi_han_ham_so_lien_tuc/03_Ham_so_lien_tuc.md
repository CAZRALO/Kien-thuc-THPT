# 📌 Chủ Đề: Hàm Số Liên Tục

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương V: Giới Hạn và Hàm Số Liên Tục**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nhận biết được hàm số liên tục tại một điểm, trên một khoảng hoặc trên một đoạn.
- Nắm vững tính liên tục của các hàm số sơ cấp cơ bản và các phép toán trên hàm số liên tục.
- Vận dụng định lí giá trị trung gian (hệ quả Bolzano) để chứng minh phương trình có nghiệm trên một khoảng.
- Xác định được tham số để hàm số cho bởi nhiều công thức liên tục tại một điểm hoặc trên $\mathbb{R}$.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Hàm số liên tục tại một điểm
- Cho hàm số $y = f(x)$ xác định trên khoảng $(a; b)$ chứa điểm $x_0$. Hàm số $f(x)$ được gọi là **liên tục tại điểm $x_0$** nếu:
  $$\lim_{x \to x_0} f(x) = f(x_0).$$
- Nếu $f(x)$ không liên tục tại $x_0$ thì ta nói $f(x)$ **gián đoạn tại $x_0$**.
- Về mặt hình học, đồ thị của hàm số liên tục trên một khoảng là một **đường liền nét** trên khoảng đó.

### 2. Hàm số liên tục trên một khoảng, trên một đoạn
- Hàm số $y = f(x)$ liên tục trên khoảng $(a; b)$ nếu nó liên tục tại mọi điểm thuộc khoảng $(a; b)$.
- Hàm số $y = f(x)$ liên tục trên đoạn $[a; b]$ nếu nó liên tục trên khoảng $(a; b)$ và thoả mãn $\lim_{x \to a^+} f(x) = f(a)$, $\lim_{x \to b^-} f(x) = f(b)$.

### 3. Tính chất của hàm số liên tục và Định lí Bolzano
- **Tính liên tục của hàm sơ cấp:** Hàm đa thức liên tục trên $\mathbb{R}$. Hàm phân thức hữu tỉ, hàm lượng giác, hàm căn thức liên tục trên từng khoảng xác định của chúng.
- **Định lí giá trị trung gian (Hệ quả Bolzano):** Nếu hàm số $y = f(x)$ liên tục trên đoạn $[a; b]$ và $f(a) \cdot f(b) < 0$ thì tồn tại ít nhất một điểm $c \in (a; b)$ sao cho $f(c) = 0$.

| Khái niệm | Điều kiện tại $x_0$ | Kết luận |
| :--- | :--- | :--- |
| Tồn tại giới hạn | $\lim_{x \to x_0^+} f(x) = \lim_{x \to x_0^-} f(x) = L \in \mathbb{R}$ | Có giới hạn $L$ tại $x_0$ |
| Liên tục tại $x_0$ | $x_0 \in D$ và $\lim_{x \to x_0} f(x) = f(x_0)$ | Liên tục tại $x_0$ |
| Gián đoạn tại $x_0$ | Không xác định tại $x_0$ hoặc $\lim_{x \to x_0} f(x) \neq f(x_0)$ | Gián đoạn tại $x_0$ |

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

1. **Điều kiện tương đương để $f(x)$ liên tục tại $x_0$ (với hàm phân nhánh):**
$$\lim_{x \to x_0^+} f(x) = \lim_{x \to x_0^-} f(x) = f(x_0)$$

2. **Các phép toán bảo toàn tính liên tục:**
Nếu $f(x)$ và $g(x)$ liên tục tại $x_0$ thì:
$$f(x) \pm g(x), \quad f(x) \cdot g(x) \text{ liên tục tại } x_0 \quad ; \quad \frac{f(x)}{g(x)} \text{ liên tục tại } x_0 \text{ nếu } g(x_0) \neq 0.$$

3. **Công thức xét nghiệm theo Định lí Bolzano trên đoạn $[a; b]$:**
$$\begin{cases} f(x) \text{ liên tục trên } [a; b] \\ f(a) \cdot f(b) < 0 \end{cases} \implies \exists c \in (a; b): \; f(c) = 0.$$

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Xét tính liên tục của f(x) tại x_0"] --> B["Bước 1: Kiểm tra x_0 thuộc TXĐ và tính f(x_0)"]
    B --> C["Bước 2: Tính lim f(x) khi x -> x_0 (hoặc hai giới hạn một bên)"]
    C --> D{"So sánh lim f(x) và f(x_0)"}
    D -->|"Bằng nhau và hữu hạn"| E["f(x) liên tục tại x_0"]
    D -->|"Khác nhau hoặc không tồn tại lim"| F["f(x) gián đoạn tại x_0"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" fill="#f8fafc" font-family="Arial, sans-serif" font-size="14" font-weight="bold" text-anchor="middle">Định lí Bolzano: f(x) liên tục trên [a; b] và f(a)·f(b) &lt; 0</text>
  <line x1="60" y1="150" x2="495" y2="150" stroke="#94a3b8" stroke-width="2"/>
  <line x1="90" y1="45" x2="90" y2="250" stroke="#94a3b8" stroke-width="2"/>
  <text x="503" y="154" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="13">x</text>
  <text x="80" y="55" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="13">y</text>
  <text x="77" y="166" fill="#94a3b8" font-family="Arial, sans-serif" font-size="12">O</text>
  <path d="M 145 218 C 210 212, 235 170, 290 150 C 345 130, 385 78, 435 72" fill="none" stroke="#38bdf8" stroke-width="3"/>
  <line x1="145" y1="150" x2="145" y2="218" stroke="#ef4444" stroke-width="1.5" stroke-dasharray="4,4"/>
  <line x1="90" y1="218" x2="145" y2="218" stroke="#ef4444" stroke-width="1.5" stroke-dasharray="4,4"/>
  <circle cx="145" cy="218" r="5" fill="#ef4444"/>
  <text x="145" y="140" fill="#ef4444" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">a</text>
  <text x="80" y="222" fill="#ef4444" font-family="Arial, sans-serif" font-size="11.5" text-anchor="end">f(a) &lt; 0</text>
  <line x1="435" y1="72" x2="435" y2="150" stroke="#22c55e" stroke-width="1.5" stroke-dasharray="4,4"/>
  <line x1="90" y1="72" x2="435" y2="72" stroke="#22c55e" stroke-width="1.5" stroke-dasharray="4,4"/>
  <circle cx="435" cy="72" r="5" fill="#22c55e"/>
  <text x="435" y="168" fill="#22c55e" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">b</text>
  <text x="80" y="76" fill="#22c55e" font-family="Arial, sans-serif" font-size="11.5" text-anchor="end">f(b) &gt; 0</text>
  <circle cx="290" cy="150" r="6" fill="#f59e0b"/>
  <text x="290" y="173" fill="#f59e0b" font-family="Arial, sans-serif" font-size="13" font-weight="bold" text-anchor="middle">c</text>
  <text x="290" y="256" fill="#f59e0b" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">Tồn tại ít nhất một nghiệm c thuộc (a; b) sao cho f(c) = 0</text>
</svg>
<br><em>Hình 3: Minh họa hình học của Định lí giá trị trung gian (Bolzano)</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Xét tính liên tục tại một điểm hoặc tìm tham số để hàm số liên tục
- **Phương pháp:**
  1. Tính giá trị $f(x_0)$.
  2. Tính $\lim_{x \to x_0} f(x)$ (hoặc tính $\lim_{x \to x_0^+} f(x)$ và $\lim_{x \to x_0^-} f(x)$ nếu hàm chia miền $x > x_0$, $x < x_0$).
  3. Giải điều kiện $\lim_{x \to x_0} f(x) = f(x_0)$ (hoặc $\lim_{x \to x_0^+} f(x) = \lim_{x \to x_0^-} f(x) = f(x_0)$).

### Dạng 2: Xét tính liên tục trên một khoảng hoặc trên $\mathbb{R}$
- **Phương pháp:**
  1. Trên các khoảng mở $(-\infty; x_0)$ và $(x_0; +\infty)$, chỉ ra hàm số là hàm đa thức, phân thức (mẫu khác $0$), lượng giác... nên liên tục.
  2. Xét riêng tính liên tục tại điểm chuyển công thức $x_0$ theo Dạng 1 rồi kết luận chung.

### Dạng 3: Chứng minh phương trình $f(x) = 0$ có nghiệm
- **Phương pháp:**
  1. Đưa phương trình về dạng $f(x) = 0$ và chỉ rõ $f(x)$ liên tục trên $\mathbb{R}$ (hoặc trên các đoạn đang xét).
  2. Chọn các mốc $a, b$ (để chứng minh có ít nhất $k$ nghiệm, chọn $k$ khoảng rời nhau $(a_i; b_i)$) sao cho $f(a_i) \cdot f(b_i) < 0$.
  3. Kết luận theo định lí giá trị trung gian (Bolzano).

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Tìm giá trị của tham số $m$ để hàm số sau liên tục tại điểm $x_0 = 2$:
$$f(x) = \begin{cases} \dfrac{x^2 - 4}{x - 2} & \text{khi } x \neq 2 \\ 2m - 1 & \text{khi } x = 2 \end{cases}$$

**Lời giải:**  
- Tập xác định của hàm số là $\mathbb{R}$, nên hàm số xác định tại $x_0 = 2$ và $f(2) = 2m - 1$.
- Tính giới hạn của hàm số khi $x \to 2$:
$$\lim_{x \to 2} f(x) = \lim_{x \to 2} \frac{x^2 - 4}{x - 2} = \lim_{x \to 2} \frac{(x - 2)(x + 2)}{x - 2} = \lim_{x \to 2} (x + 2) = 4.$$
- Hàm số $f(x)$ liên tục tại $x_0 = 2$ khi và chỉ khi:
$$\lim_{x \to 2} f(x) = f(2) \iff 4 = 2m - 1 \iff 2m = 5 \iff m = \frac{5}{2}.$$
Vậy $m = \frac{5}{2}$ là giá trị cần tìm.

### Ví dụ 2 (Vận dụng)
Chứng minh rằng phương trình $x^3 - 3x + 1 = 0$ có ít nhất $3$ nghiệm thực phân biệt trong khoảng $(-2; 2)$.

**Lời giải:**  
Xét hàm số $f(x) = x^3 - 3x + 1$. Vì $f(x)$ là hàm đa thức nên liên tục trên $\mathbb{R}$, suy ra liên tục trên mọi đoạn $[-2; 0]$, $[0; 1]$ và $[1; 2]$.  
Tính giá trị của hàm số tại các đầu mút:
- $f(-2) = (-2)^3 - 3(-2) + 1 = -8 + 6 + 1 = -1 < 0$.
- $f(0) = 0^3 - 3 \cdot 0 + 1 = 1 > 0$.
- $f(1) = 1^3 - 3 \cdot 1 + 1 = -1 < 0$.
- $f(2) = 2^3 - 3 \cdot 2 + 1 = 8 - 6 + 1 = 3 > 0$.

Ta nhận thấy:
- $f(-2) \cdot f(0) = (-1) \cdot 1 = -1 < 0 \implies$ phương trình có ít nhất một nghiệm $c_1 \in (-2; 0)$.
- $f(0) \cdot f(1) = 1 \cdot (-1) = -1 < 0 \implies$ phương trình có ít nhất một nghiệm $c_2 \in (0; 1)$.
- $f(1) \cdot f(2) = (-1) \cdot 3 = -3 < 0 \implies$ phương trình có ít nhất một nghiệm $c_3 \in (1; 2)$.

Do ba khoảng $(-2; 0)$, $(0; 1)$ và $(1; 2)$ đôi một rời nhau và cùng nằm trong $(-2; 2)$, nên phương trình $x^3 - 3x + 1 = 0$ có ít nhất $3$ nghiệm phân biệt thuộc $(-2; 2)$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **3 điều kiện vàng để $f(x)$ liên tục tại $x_0$:** (1) Tồn tại $f(x_0)$; (2) Tồn tại hữu hạn $\lim_{x \to x_0} f(x)$; (3) Hai giá trị đó bằng nhau.
> - **Lỗi sai thường gặp khi dùng Định lí Bolzano:** Quên nêu lý do **"hàm số $f(x)$ liên tục trên đoạn $[a; b]$"** trước khi kết luận có nghiệm; chọn các khoảng nghiệm bị giao nhau nên không chứng minh được các nghiệm phân biệt.
> - **Mẹo tìm khoảng đổi dấu nhanh:** Với phương trình có chứa tham số $m$, hãy chọn các giá trị $x$ đặc biệt làm triệt tiêu tham số $m$ (ví dụ hệ số của $m$ bằng $0$) để tính $f(a), f(b)$ thành hằng số cụ thể.

---
[⬅ Quay lại danh mục chương](./README.md)