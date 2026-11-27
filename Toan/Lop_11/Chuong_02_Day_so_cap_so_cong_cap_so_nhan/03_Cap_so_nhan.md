# 📌 Chủ Đề: Cấp Số Nhân (Công Bội $q$, Số Hạng Tổng Quát $u_n$, Tổng $S_n$, Cấp Số Nhân Lùi Vô Hạn)

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương II: Dãy Số - Cấp Số Cộng và Cấp Số Nhân**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Phát biểu được định nghĩa cấp số nhân và nhận biết được một dãy số là cấp số nhân với công bội $q$.
- Giải thích và vận dụng thành thạo công thức số hạng tổng quát $u_n$, tính chất ba số hạng liên tiếp và công thức tổng $n$ số hạng đầu $S_n$.
- Nhận biết được cấp số nhân lùi vô hạn ($|q| < 1$) và tính được tổng của nó.
- Giải quyết được các bài toán thực tiễn gắn với mô hình cấp số nhân (lãi kép, phân hạch, tăng trưởng theo phần trăm).

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Định nghĩa cấp số nhân
- **Cấp số nhân** là một dãy số (hữu hạn hoặc vô hạn), trong đó kể từ số hạng thứ hai, mỗi số hạng đều là tích của số hạng đứng ngay trước nó với một số không đổi $q$:
  $$u_{n+1} = u_n \cdot q \quad (\forall n \in \mathbb{N}^*).$$
- Số $q$ không đổi được gọi là **công bội** của cấp số nhân.
- **Các trường hợp đặc biệt:**
  - Nếu $q = 1$: cấp số nhân là dãy không đổi $u_1, u_1, u_1, \dots$
  - Nếu $q = 0$: cấp số nhân có dạng $u_1, 0, 0, \dots$
  - Nếu $u_1 = 0$: mọi số hạng của dãy đều bằng $0$.

### 2. Tính chất các số hạng
- Trong một cấp số nhân $(u_n)$, bình phương của mỗi số hạng (trừ số hạng đầu và cuối nếu hữu hạn) đều bằng **tích** của hai số hạng đứng kề nó:
  $$u_k^2 = u_{k-1} \cdot u_{k+1} \quad (k \ge 2).$$
- Tổng quát, với $m + p = r + s$ ta luôn có $u_m \cdot u_p = u_r \cdot u_s$.

### 3. Số hạng tổng quát, tổng $S_n$ và cấp số nhân lùi vô hạn
- Với $u_1 \ne 0$ và $q \ne 0$, số hạng thứ $n$ được tính bằng cách nhân $u_1$ với $q$ đúng $(n-1)$ lần.
- Khi tính tổng $n$ số hạng đầu $S_n = u_1 + u_2 + \dots + u_n$, ta cần phân biệt hai trường hợp $q = 1$ và $q \ne 1$.
- **Cấp số nhân lùi vô hạn:** Là cấp số nhân vô hạn có công bội $q$ thỏa mãn $|q| < 1$. Khi $n$ tăng ra vô cực thì $q^n \to 0$, do đó tổng vô hạn $S = u_1 + u_2 + \dots + u_n + \dots$ tồn tại và bằng một giá trị hữu hạn.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Đại lượng | Công thức chuẩn | Điều kiện / Lưu ý |
| :--- | :--- | :--- |
| **Hệ thức truy hồi** | $u_{n+1} = u_n \cdot q$ | $q$: công bội ($q \in \mathbb{R}$) |
| **Số hạng tổng quát** | $u_n = u_1 \cdot q^{n-1} \quad (n \ge 1)$ | Quy ước $0^0 = 1$ khi $n=1, q=0$ |
| **Liên hệ hai số hạng bất kì** | $u_n = u_k \cdot q^{n-k} \implies q^{n-k} = \frac{u_n}{u_k}$ | $u_k \ne 0, \; q \ne 0$ |
| **Tính chất 3 số hạng liên tiếp** | $a, b, c$ lập thành CSN $\Leftrightarrow a \cdot c = b^2$ | $\vert b\vert $ là trung bình nhân của $a, c$ (cùng dấu) |
| **Tổng $n$ số hạng đầu ($q \ne 1$)** | $S_n = u_1 \frac{1 - q^n}{1 - q} = u_1 \frac{q^n - 1}{q - 1}$ | Không dùng khi $q = 1$ |
| **Tổng $n$ số hạng đầu ($q = 1$)** | $S_n = n \cdot u_1$ | Dãy hằng |
| **Tổng CSN lùi vô hạn** | $S = \frac{u_1}{1 - q}$ | Điều kiện bắt buộc: $\vert q\vert  < 1$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Cấp số nhân (u_n)"] --> B["Định nghĩa: u_(n+1) = u_n . q"]
    A --> C["Số hạng tổng quát: u_n = u_1 . q^(n-1)"]
    A --> D["Tính chất: u_(k-1) . u_(k+1) = u_k^2"]
    A --> E["Tổng các số hạng"]
    E --> E1["Tổng n số hạng đầu S_n"]
    E1 --> E1a["q = 1: S_n = n . u_1"]
    E1 --> E1b["q != 1: S_n = u_1(1 - q^n)/(1 - q)"]
    E --> E2["CSN lùi vô hạn: |q| < 1"]
    E2 --> E2a["S = u_1 / (1 - q)"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="26" fill="#38bdf8" font-size="14" font-weight="bold" text-anchor="middle">Trực quan tổng cấp số nhân lùi vô hạn: S = 1/2 + 1/4 + 1/8 + 1/16 + ... = 1</text>
  <!-- Big unit square 180x180 on the left: x=40..220, y=55..235 -->
  <rect x="40" y="55" width="180" height="180" fill="#1e293b" stroke="#94a3b8" stroke-width="2"/>
  <!-- 1/2: left half 90x180 -->
  <rect x="40" y="55" width="90" height="180" fill="#38bdf8" fill-opacity="0.85" stroke="#0f172a" stroke-width="1.5"/>
  <text x="85" y="150" fill="#0f172a" font-size="14" font-weight="bold" text-anchor="middle">1/2</text>
  <!-- 1/4: top-right 90x90 -->
  <rect x="130" y="55" width="90" height="90" fill="#22c55e" fill-opacity="0.85" stroke="#0f172a" stroke-width="1.5"/>
  <text x="175" y="105" fill="#0f172a" font-size="13" font-weight="bold" text-anchor="middle">1/4</text>
  <!-- 1/8: bottom-right-left 45x90 -->
  <rect x="130" y="145" width="45" height="90" fill="#f59e0b" fill-opacity="0.85" stroke="#0f172a" stroke-width="1.5"/>
  <text x="152" y="195" fill="#0f172a" font-size="11" font-weight="bold" text-anchor="middle">1/8</text>
  <!-- 1/16: 45x45 -->
  <rect x="175" y="145" width="45" height="45" fill="#ef4444" fill-opacity="0.85" stroke="#0f172a" stroke-width="1.5"/>
  <text x="197" y="172" fill="#ffffff" font-size="10" font-weight="bold" text-anchor="middle">1/16</text>
  <!-- 1/32: 22.5x45 -->
  <rect x="175" y="190" width="22.5" height="45" fill="#a855f7" fill-opacity="0.85" stroke="#0f172a" stroke-width="1.2"/>
  <!-- remaining -->
  <rect x="197.5" y="190" width="22.5" height="22.5" fill="#ec4899" fill-opacity="0.85" stroke="#0f172a" stroke-width="1"/>
  <text x="130" y="258" fill="#cbd5e1" font-size="11" text-anchor="middle">Hình vuông đơn vị (Diện tích = 1)</text>
  <!-- Right panel explanation -->
  <rect x="250" y="65" width="265" height="170" rx="8" fill="#1e293b" stroke="#475569" stroke-width="1.2"/>
  <text x="382" y="92" fill="#22c55e" font-size="13" font-weight="bold" text-anchor="middle">Công bội q = 1/2 (|q| &lt; 1)</text>
  <text x="268" y="120" fill="#e2e8f0" font-size="12">• u_1 = 1/2,  q = 1/2</text>
  <text x="268" y="145" fill="#e2e8f0" font-size="12">• Khi n tiến ra vô cực: q^n -&gt; 0</text>
  <text x="268" y="170" fill="#e2e8f0" font-size="12">• Tổng lấp đầy hình vuông:</text>
  <text x="382" y="202" fill="#f59e0b" font-size="13" font-weight="bold" text-anchor="middle">S = u_1 / (1 - q) = (1/2)/(1 - 1/2) = 1</text>
</svg>
<br><em>Hình 1: Mô hình hình học cho thấy tổng của cấp số nhân lùi vô hạn hội tụ về 1.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Chứng minh dãy số là cấp số nhân và tìm công bội $q$
- **Phương pháp:** Kiểm tra $u_n \ne 0, \forall n \in \mathbb{N}^*$, sau đó lập tỉ số $\frac{u_{n+1}}{u_n}$.
  - Nếu $\frac{u_{n+1}}{u_n} = q$ là hằng số (không phụ thuộc vào $n$) thì $(u_n)$ là cấp số nhân với công bội $q$.

### Dạng 2: Tìm các yếu tố cơ bản ($u_1, q, n, u_n, S_n$)
- **Phương pháp:** Đưa mọi phương trình trong giả thiết về hai ẩn $u_1$ và $q$ bằng công thức $u_n = u_1 q^{n-1}$ và $S_n = u_1 \frac{1-q^n}{1-q}$.
- Thường dùng phép **chia theo vế** hai phương trình để khử $u_1$ và tìm $q$ trước.

### Dạng 3: Cấp số nhân lùi vô hạn và đổi số thập phân vô hạn tuần hoàn
- **Phương pháp:** Tách phần tuần hoàn thành tổng các phân số dạng $\frac{a}{10^k} + \frac{a}{10^{2k}} + \frac{a}{10^{3k}} + \dots$ rồi áp dụng công thức $S = \frac{u_1}{1 - q}$ với $q = \frac{1}{10^k}$ ($|q| < 1$).

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Cho cấp số nhân $(u_n)$ có số hạng đầu $u_1 = 2$ và công bội $q = -3$.
a) Tính số hạng thứ $5$ ($u_5$).  
b) Tính tổng $6$ số hạng đầu tiên ($S_6$).

**Lời giải:**
a) Áp dụng công thức số hạng tổng quát $u_n = u_1 \cdot q^{n-1}$ với $n = 5$:
$$u_5 = u_1 \cdot q^4 = 2 \cdot (-3)^4 = 2 \cdot 81 = 162.$$
b) Vì $q = -3 \ne 1$, áp dụng công thức $S_n = u_1 \frac{1 - q^n}{1 - q}$ với $n = 6$:
$$S_6 = 2 \cdot \frac{1 - (-3)^6}{1 - (-3)} = 2 \cdot \frac{1 - 729}{4} = \frac{-728}{2} = -364.$$

### Ví dụ 2 (Vận dụng)
a) Tính tổng của cấp số nhân lùi vô hạn: $S = 1 + \frac{1}{3} + \frac{1}{9} + \frac{1}{27} + \dots + \frac{1}{3^{n-1}} + \dots$  
b) Biểu diễn số thập phân vô hạn tuần hoàn $0,(36)$ dưới dạng phân số tối giản.

**Lời giải:**
a) Tổng $S$ là tổng của cấp số nhân lùi vô hạn có $u_1 = 1$ và công bội $q = \frac{1}{3}$ (thỏa mãn $|q| = \frac{1}{3} < 1$).  
Do đó:
$$S = \frac{u_1}{1 - q} = \frac{1}{1 - \frac{1}{3}} = \frac{1}{\frac{2}{3}} = \frac{3}{2}.$$
b) Ta khai triển số thập phân vô hạn tuần hoàn:
$$0,(36) = 0,363636\dots = \frac{36}{100} + \frac{36}{100^2} + \frac{36}{100^3} + \dots$$
Đây là tổng của cấp số nhân lùi vô hạn với $u_1 = \frac{36}{100}$ và công bội $q = \frac{1}{100}$ (thỏa $|q| < 1$).  
Suy ra:
$$0,(36) = \frac{\frac{36}{100}}{1 - \frac{1}{100}} = \frac{\frac{36}{100}}{\frac{99}{100}} = \frac{36}{99} = \frac{4}{11}.$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Công thức vàng & Lưu ý tránh mất điểm:**
> - **Nhận diện nhanh CSN:** Dãy số có dạng hàm mũ $u_n = a \cdot b^n$ ($a, b \ne 0$) luôn là cấp số nhân với công bội $q = b$ và số hạng đầu $u_1 = a \cdot b$.
> - **Ba số hạng liên tiếp:** Để đặt 3 số tạo thành CSN có tích cho trước, hãy đặt $\frac{x}{q}, \; x, \; xq$ để triệt tiêu $q$ khi nhân.
> - **Cảnh giác dấu của $q$:** Từ $u_3 = u_1 q^2 \Rightarrow q^2 = \frac{u_3}{u_1}$ thường cho **hai giá trị** $q = \pm \sqrt{\frac{u_3}{u_1}}$; đừng bỏ sót nghiệm âm nếu đề không cho các số hạng cùng dấu.
> - **Điều kiện cấp số nhân lùi vô hạn:** Chỉ áp dụng $S = \frac{u_1}{1 - q}$ khi $|q| < 1$ (tức $-1 < q < 1$).

---
[⬅ Quay lại danh mục chương](./README.md)
