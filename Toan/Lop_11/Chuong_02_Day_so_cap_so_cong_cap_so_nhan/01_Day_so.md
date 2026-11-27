# 📌 Chủ Đề: Dãy Số (Định Nghĩa, Dãy Tăng, Dãy Giảm, Dãy Bị Chặn)

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương II: Dãy Số - Cấp Số Cộng và Cấp Số Nhân**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nhận biết được dãy số hữu hạn, dãy số vô hạn và các cách cho một dãy số (liệt kê, công thức tổng quát, mô tả, truy hồi).
- Giải thích được khái niệm dãy số tăng, dãy số giảm và sử dụng được các phương pháp xét tính đơn điệu của dãy số.
- Nhận biết và chứng minh được một dãy số bị chặn trên, bị chặn dưới, bị chặn.
- Vận dụng kiến thức về dãy số để giải quyết các bài toán thực tiễn và bài toán liên môn đơn giản.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Khái niệm dãy số và cách cho một dãy số
- **Dãy số vô hạn:** Mỗi hàm số $u$ xác định trên tập hợp các số nguyên dương $\mathbb{N}^* = \{1; 2; 3; \dots\}$ được gọi là một **dãy số vô hạn** (gọi tắt là dãy số). Kí hiệu: $(u_n)$, dạng khai triển: $u_1, u_2, u_3, \dots, u_n, \dots$, trong đó $u_1$ là số hạng đầu, $u_n = u(n)$ là số hạng thứ $n$ (số hạng tổng quát).
- **Dãy số hữu hạn:** Mỗi hàm số $u$ xác định trên tập $M = \{1; 2; \dots; m\}$ với $m \in \mathbb{N}^*$ được gọi là một dãy số hữu hạn: $u_1, u_2, \dots, u_m$ ($u_1$ là số hạng đầu, $u_m$ là số hạng cuối).
- **Ba cách phổ biến để cho một dãy số:**
  1. **Cho bằng công thức của số hạng tổng quát $u_n$:** Ví dụ $u_n = \frac{2n-1}{n+1}$.
  2. **Cho bằng phương pháp mô tả:** Chỉ ra cách viết các số hạng liên tiếp (ví dụ: dãy các số nguyên tố $2, 3, 5, 7, 11, \dots$).
  3. **Cho bằng phương pháp truy hồi:** Cho số hạng đầu (hoặc vài số hạng đầu) và hệ thức biểu thị $u_n$ qua các số hạng đứng trước nó (ví dụ dãy Fibonacci: $u_1 = 1, u_2 = 1, u_n = u_{n-1} + u_{n-2}$ với $n \ge 3$).

### 2. Dãy số tăng, dãy số giảm
- Dãy số $(u_n)$ là **dãy số tăng** nếu $u_{n+1} > u_n$ với mọi $n \in \mathbb{N}^*$.
- Dãy số $(u_n)$ là **dãy số giảm** nếu $u_{n+1} < u_n$ với mọi $n \in \mathbb{N}^*$.
- *Lưu ý:* Không phải dãy số nào cũng tăng hoặc giảm (ví dụ dãy $u_n = (-1)^n$: $-1, 1, -1, 1, \dots$ không tăng cũng không giảm).

### 3. Dãy số bị chặn
| Khái niệm | Điều kiện với mọi $n \in \mathbb{N}^*$ | Ý nghĩa hình học |
| :--- | :--- | :--- |
| **Bị chặn trên** | Tồn tại số $M$ sao cho $u_n \le M$ | Các số hạng không vượt quá mốc $M$ |
| **Bị chặn dưới** | Tồn tại số $m$ sao cho $u_n \ge m$ | Các số hạng không nhỏ hơn mốc $m$ |
| **Bị chặn** | Tồn tại hai số $m, M$ sao cho $m \le u_n \le M$ | Vừa bị chặn trên, vừa bị chặn dưới |

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Nội dung | Công thức / Tiêu chuẩn | Điều kiện áp dụng |
| :--- | :--- | :--- |
| **Xét hiệu (tổng quát)** | $u_{n+1} - u_n > 0 \Rightarrow$ tăng; $\; u_{n+1} - u_n < 0 \Rightarrow$ giảm | Mọi $n \in \mathbb{N}^*$ |
| **Xét thương (dãy dương)** | $\frac{u_{n+1}}{u_n} > 1 \Rightarrow$ tăng; $\; \frac{u_{n+1}}{u_n} < 1 \Rightarrow$ giảm | $u_n > 0, \; \forall n \in \mathbb{N}^*$ |
| **Điều kiện bị chặn** | $\exists K > 0 : \vert u_n\vert  \le K \Leftrightarrow -K \le u_n \le K$ | Mọi $n \in \mathbb{N}^*$ |
| **Chặn từ hàm số** | $u_n = f(n)$ với $f(x)$ đồng biến/nghịch biến trên $[1; +\infty)$ | $n \ge 1$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Dãy số (u_n) trên N*"] --> B["Cách cho dãy số"]
    A --> C["Tính đơn điệu"]
    A --> D["Tính bị chặn"]
    B --> B1["Công thức tổng quát u_n"]
    B --> B2["Hệ thức truy hồi"]
    B --> B3["Mô tả / Liệt kê"]
    C --> C1["Dãy tăng: u_(n+1) - u_n > 0"]
    C --> C2["Dãy giảm: u_(n+1) - u_n < 0"]
    D --> D1["Bị chặn trên: u_n <= M"]
    D --> D2["Bị chặn dưới: u_n >= m"]
    D1 --> D3["Bị chặn: m <= u_n <= M"]
    D2 --> D3
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="26" fill="#38bdf8" font-size="14" font-weight="bold" text-anchor="middle">Đồ thị biểu diễn dãy tăng bị chặn: u_n = (2n - 1) / (n + 1)</text>
  <!-- Axes -->
  <line x1="60" y1="230" x2="490" y2="230" stroke="#94a3b8" stroke-width="1.5"/>
  <line x1="60" y1="230" x2="60" y2="45" stroke="#94a3b8" stroke-width="1.5"/>
  <text x="500" y="234" fill="#cbd5e1" font-size="12">n</text>
  <text x="48" y="48" fill="#cbd5e1" font-size="12">u_n</text>
  <!-- Upper bound y = 2 -->
  <line x1="60" y1="70" x2="470" y2="70" stroke="#ef4444" stroke-width="1.5" stroke-dasharray="6,4"/>
  <text x="46" y="74" fill="#ef4444" font-size="11" text-anchor="end">2</text>
  <text x="380" y="62" fill="#ef4444" font-size="11">Chặn trên M = 2 (u_n &lt; 2)</text>
  <!-- Lower bound y = 0.5 -->
  <line x1="60" y1="190" x2="470" y2="190" stroke="#f59e0b" stroke-width="1.5" stroke-dasharray="6,4"/>
  <text x="46" y="194" fill="#f59e0b" font-size="11" text-anchor="end">0,5</text>
  <text x="380" y="206" fill="#f59e0b" font-size="11">Chặn dưới m = 1/2 (u_n &gt;= 0,5)</text>
  <!-- y = 1 tick -->
  <line x1="55" y1="150" x2="65" y2="150" stroke="#94a3b8" stroke-width="1.2"/>
  <text x="46" y="154" fill="#cbd5e1" font-size="11" text-anchor="end">1</text>
  <!-- Points: y = 230 - 80*u_n (so 0->230, 0.5->190, 1->150, 2->70) -->
  <!-- n=1: u1=0.5 (120, 190); n=2: u2=1 (180, 150); n=3: u3=1.25 (240, 130); n=4: u4=1.4 (300, 118); n=5: u5=1.5 (360, 110); n=6: u6=1.57 (420, 104) -->
  <polyline points="120,190 180,150 240,130 300,118 360,110 420,104" fill="none" stroke="#38bdf8" stroke-width="1.5" stroke-dasharray="3,3"/>
  <circle cx="120" cy="190" r="5" fill="#22c55e"/><text x="120" y="248" fill="#cbd5e1" font-size="11" text-anchor="middle">1</text>
  <circle cx="180" cy="150" r="5" fill="#22c55e"/><text x="180" y="248" fill="#cbd5e1" font-size="11" text-anchor="middle">2</text>
  <circle cx="240" cy="130" r="5" fill="#22c55e"/><text x="240" y="248" fill="#cbd5e1" font-size="11" text-anchor="middle">3</text>
  <circle cx="300" cy="118" r="5" fill="#22c55e"/><text x="300" y="248" fill="#cbd5e1" font-size="11" text-anchor="middle">4</text>
  <circle cx="360" cy="110" r="5" fill="#22c55e"/><text x="360" y="248" fill="#cbd5e1" font-size="11" text-anchor="middle">5</text>
  <circle cx="420" cy="104" r="5" fill="#22c55e"/><text x="420" y="248" fill="#cbd5e1" font-size="11" text-anchor="middle">6</text>
  <text x="120" y="180" fill="#22c55e" font-size="11" text-anchor="middle">u_1</text>
  <text x="180" y="140" fill="#22c55e" font-size="11" text-anchor="middle">u_2</text>
  <text x="240" y="120" fill="#22c55e" font-size="11" text-anchor="middle">u_3</text>
  <text x="360" y="98" fill="#38bdf8" font-size="11" text-anchor="middle">Dãy tăng dần tiệm cận 2</text>
</svg>
<br><em>Hình 1: Biểu diễn các số hạng của dãy số tăng và bị chặn trong khoảng [1/2; 2).</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tìm số hạng của dãy số và dự đoán công thức tổng quát
- **Bước 1:** Thay $n = 1, 2, 3, \dots$ vào công thức $u_n$ hoặc công thức truy hồi để tính các số hạng đầu.
- **Bước 2:** Quan sát quy luật tử số, mẫu số, dấu $(-1)^n$ để dự đoán công thức tổng quát $u_n$ theo $n$ (nếu đề bài yêu cầu).

### Dạng 2: Xét tính tăng, giảm của dãy số
- **Cách 1 (Xét hiệu):** Lập hiệu $H = u_{n+1} - u_n$ và rút gọn. Nếu $H > 0, \forall n \in \mathbb{N}^*$ thì dãy tăng; nếu $H < 0, \forall n \in \mathbb{N}^*$ thì dãy giảm.
- **Cách 2 (Xét thương):** Khi khẳng định $u_n > 0$ với mọi $n \in \mathbb{N}^*$, lập tỉ số $T = \frac{u_{n+1}}{u_n}$ (thường dùng cho dãy có lũy thừa $a^n$ hoặc giai thừa $n!$) rồi so sánh $T$ với $1$.

### Dạng 3: Xét tính bị chặn của dãy số
- **Bước 1:** Biến đổi $u_n$ về dạng tách phần nguyên hoặc đánh giá bất đẳng thức (nhờ $n \ge 1$, đánh giá mẫu số, hàm lượng giác $|\sin \alpha| \le 1$, $|\cos \alpha| \le 1$,...).
- **Bước 2:** Chỉ ra hai hằng số $m, M$ độc lập với $n$ sao cho $m \le u_n \le M, \forall n \in \mathbb{N}^*$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Cho dãy số $(u_n)$ xác định bởi $u_n = \frac{2n - 1}{n + 1}$ với $n \in \mathbb{N}^*$.
a) Viết ba số hạng đầu của dãy số.  
b) Xét tính tăng, giảm của dãy số $(u_n)$.

**Lời giải:**
a) Thay lần lượt $n = 1, 2, 3$ vào công thức tổng quát:
$$u_1 = \frac{2\cdot 1 - 1}{1 + 1} = \frac{1}{2}; \quad u_2 = \frac{2\cdot 2 - 1}{2 + 1} = 1; \quad u_3 = \frac{2\cdot 3 - 1}{3 + 1} = \frac{5}{4}.$$
b) Với mọi $n \in \mathbb{N}^*$, ta xét hiệu:
$$u_{n+1} - u_n = \frac{2(n+1) - 1}{(n+1) + 1} - \frac{2n - 1}{n + 1} = \frac{2n + 1}{n + 2} - \frac{2n - 1}{n + 1}$$
$$= \frac{(2n + 1)(n + 1) - (2n - 1)(n + 2)}{(n + 2)(n + 1)} = \frac{(2n^2 + 3n + 1) - (2n^2 + 3n - 2)}{(n + 2)(n + 1)} = \frac{3}{(n + 2)(n + 1)}.$$
Vì $n \ge 1$ nên $(n + 2)(n + 1) > 0$, suy ra $u_{n+1} - u_n > 0 \Leftrightarrow u_{n+1} > u_n$ với mọi $n \in \mathbb{N}^*$.  
Vậy $(u_n)$ là **dãy số tăng**.

### Ví dụ 2 (Vận dụng)
Chứng minh rằng dãy số $(u_n)$ với $u_n = \frac{3n + 1}{n + 2}$ ($n \in \mathbb{N}^*$) là một dãy số bị chặn.

**Lời giải:**
Ta tách $u_n$ như sau:
$$u_n = \frac{3(n + 2) - 5}{n + 2} = 3 - \frac{5}{n + 2}.$$
Với mọi $n \in \mathbb{N}^*$, ta có $n \ge 1 \Rightarrow n + 2 \ge 3 \Rightarrow 0 < \frac{5}{n + 2} \le \frac{5}{3}$.  
Nhân hai vế với $-1$ và cộng $3$:
$$-\frac{5}{3} \le -\frac{5}{n + 2} < 0 \Leftrightarrow 3 - \frac{5}{3} \le 3 - \frac{5}{n + 2} < 3 \Leftrightarrow \frac{4}{3} \le u_n < 3.$$
Vì tồn tại $m = \frac{4}{3}$ và $M = 3$ sao cho $\frac{4}{3} \le u_n \le 3$ với mọi $n \in \mathbb{N}^*$, nên dãy số $(u_n)$ vừa bị chặn dưới, vừa bị chặn trên. Vậy $(u_n)$ là **dãy số bị chặn**.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo giải nhanh & Lỗi sai cần tránh:**
> - **Dãy phân thức bậc nhất $u_n = \frac{an + b}{cn + d}$ ($c, d > 0$):** Tính nhanh định thức $\Delta = ad - bc$. Nếu $\Delta > 0$ thì dãy **tăng**; nếu $\Delta < 0$ thì dãy **giảm**.
> - **Cảnh giác khi xét thương $\frac{u_{n+1}}{u_n}$:** Chỉ được dùng khi chắc chắn $u_n > 0$ với mọi $n \in \mathbb{N}^*$. Nếu dãy có số hạng âm hoặc đổi dấu, phương pháp xét thương sẽ cho kết luận sai!
> - **Dãy có $(-1)^n$:** Thường không tăng cũng không giảm; ví dụ $u_n = (-1)^n$ bị chặn trong $[-1; 1]$, còn $u_n = (-1)^n \cdot n$ không bị chặn.
> - **Mọi dãy số tăng đều bị chặn dưới** bởi $u_1$; **mọi dãy số giảm đều bị chặn trên** bởi $u_1$.

---
[⬅ Quay lại danh mục chương](./README.md)
