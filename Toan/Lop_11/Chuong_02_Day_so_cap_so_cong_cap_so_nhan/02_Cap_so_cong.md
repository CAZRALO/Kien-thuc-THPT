# 📌 Chủ Đề: Cấp Số Cộng (Công Sai $d$, Số Hạng Tổng Quát $u_n$, Tổng $S_n$)

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương II: Dãy Số - Cấp Số Cộng và Cấp Số Nhân**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Phát biểu được định nghĩa cấp số cộng và nhận biết được một dãy số có phải là cấp số cộng hay không.
- Giải thích và vận dụng thành thạo công thức tính số hạng tổng quát $u_n$ và tính chất ba số hạng liên tiếp của cấp số cộng.
- Thiết lập và áp dụng được công thức tính tổng $n$ số hạng đầu $S_n$ của cấp số cộng.
- Giải quyết được các bài toán thực tiễn gắn với mô hình cấp số cộng (tích lũy đều, xếp bậc thang, tăng trưởng tuyến tính).

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Định nghĩa cấp số cộng
- **Cấp số cộng** là một dãy số (hữu hạn hoặc vô hạn), trong đó kể từ số hạng thứ hai, mỗi số hạng đều bằng số hạng đứng ngay trước nó cộng với một số không đổi $d$:
  $$u_{n+1} = u_n + d \quad (\forall n \in \mathbb{N}^*).$$
- Số $d$ không đổi được gọi là **công sai** của cấp số cộng.
- **Nhận xét tính chất đơn điệu:**
  - Nếu $d > 0$: cấp số cộng là dãy số tăng.
  - Nếu $d < 0$: cấp số cộng là dãy số giảm.
  - Nếu $d = 0$: cấp số cộng là dãy số không đổi (mọi số hạng đều bằng $u_1$).

### 2. Tính chất các số hạng
- Trong một cấp số cộng $(u_n)$, mỗi số hạng (trừ số hạng đầu và số hạng cuối nếu hữu hạn) đều là **trung bình cộng** của hai số hạng đứng kề nó:
  $$u_k = \frac{u_{k-1} + u_{k+1}}{2} \quad (k \ge 2).$$
- Tổng quát hơn, với mọi chỉ số thỏa mãn $m + p = r + s$, ta luôn có $u_m + u_p = u_r + u_s$.

### 3. Số hạng tổng quát và tổng $n$ số hạng đầu
- Nếu cấp số cộng $(u_n)$ có số hạng đầu $u_1$ và công sai $d$, thì số hạng tổng quát $u_n$ được xác định từ $u_1$ cộng thêm $(n - 1)$ lần công sai $d$.
- Tổng $n$ số hạng đầu $S_n = u_1 + u_2 + \dots + u_n$ được tính dựa trên nguyên tắc ghép cặp đối xứng hai đầu $(u_1 + u_n) = (u_2 + u_{n-1}) = \dots$.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Đại lượng | Công thức chuẩn | Ý nghĩa các kí hiệu |
| :--- | :--- | :--- |
| **Hệ thức truy hồi** | $u_{n+1} = u_n + d$ | $d$: công sai ($d \in \mathbb{R}$) |
| **Số hạng tổng quát** | $u_n = u_1 + (n - 1)d \quad (n \ge 1)$ | $u_1$: số hạng đầu; $n$: số thứ tự ($n \in \mathbb{N}^*$) |
| **Liên hệ hai số hạng bất kì** | $u_n = u_k + (n - k)d \implies d = \frac{u_n - u_k}{n - k}$ | $n, k \in \mathbb{N}^*, \; n \ne k$ |
| **Tính chất 3 số hạng liên tiếp** | $a, b, c$ lập thành CSC $\Leftrightarrow a + c = 2b$ | $b$ là trung bình cộng của $a$ và $c$ |
| **Tổng $n$ số hạng đầu (dạng 1)** | $S_n = \frac{n(u_1 + u_n)}{2}$ | Dùng khi biết $u_1, u_n, n$ |
| **Tổng $n$ số hạng đầu (dạng 2)** | $S_n = \frac{n\left[2u_1 + (n - 1)d\right]}{2}$ | Dùng khi biết $u_1, d, n$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart LR
    A["Cấp số cộng (u_n)"] --> B["Định nghĩa: u_(n+1) - u_n = d"]
    A --> C["Số hạng tổng quát: u_n = u_1 + (n-1)d"]
    A --> D["Tính chất: u_(k-1) + u_(k+1) = 2u_k"]
    A --> E["Tổng n số hạng đầu S_n"]
    E --> E1["S_n = n(u_1 + u_n)/2"]
    E --> E2["S_n = n[2u_1 + (n-1)d]/2"]
    B --> B1["d > 0: Dãy tăng"]
    B --> B2["d < 0: Dãy giảm"]
    B --> B3["d = 0: Dãy không đổi"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="26" fill="#38bdf8" font-size="14" font-weight="bold" text-anchor="middle">Minh họa cấp số cộng u_n = u_1 + (n-1)d và ghép cặp tính S_n</text>
  <!-- Step bars for u1=20, d=25 -> heights: 30, 55, 80, 105, 130 -->
  <line x1="50" y1="220" x2="310" y2="220" stroke="#94a3b8" stroke-width="1.5"/>
  <rect x="65" y="190" width="38" height="30" fill="#38bdf8" fill-opacity="0.85" rx="3"/>
  <rect x="115" y="165" width="38" height="55" fill="#38bdf8" fill-opacity="0.85" rx="3"/>
  <rect x="165" y="140" width="38" height="80" fill="#38bdf8" fill-opacity="0.85" rx="3"/>
  <rect x="215" y="115" width="38" height="105" fill="#38bdf8" fill-opacity="0.85" rx="3"/>
  <rect x="265" y="90" width="38" height="130" fill="#38bdf8" fill-opacity="0.85" rx="3"/>
  <!-- Highlight +d increments -->
  <rect x="115" y="165" width="38" height="25" fill="#22c55e" fill-opacity="0.7" rx="2"/>
  <rect x="165" y="140" width="38" height="25" fill="#22c55e" fill-opacity="0.7" rx="2"/>
  <rect x="215" y="115" width="38" height="25" fill="#22c55e" fill-opacity="0.7" rx="2"/>
  <rect x="265" y="90" width="38" height="25" fill="#22c55e" fill-opacity="0.7" rx="2"/>
  <text x="84" y="238" fill="#cbd5e1" font-size="11" text-anchor="middle">u_1</text>
  <text x="134" y="238" fill="#cbd5e1" font-size="11" text-anchor="middle">u_2</text>
  <text x="184" y="238" fill="#cbd5e1" font-size="11" text-anchor="middle">u_3</text>
  <text x="234" y="238" fill="#cbd5e1" font-size="11" text-anchor="middle">u_4</text>
  <text x="284" y="238" fill="#cbd5e1" font-size="11" text-anchor="middle">u_5</text>
  <text x="134" y="158" fill="#22c55e" font-size="10" text-anchor="middle">+d</text>
  <text x="184" y="133" fill="#22c55e" font-size="10" text-anchor="middle">+d</text>
  <text x="234" y="108" fill="#22c55e" font-size="10" text-anchor="middle">+d</text>
  <text x="284" y="83" fill="#22c55e" font-size="10" text-anchor="middle">+d</text>
  <!-- Right panel: S_n rectangle pairing -->
  <rect x="335" y="65" width="180" height="165" rx="8" fill="#1e293b" stroke="#475569" stroke-width="1.2"/>
  <text x="425" y="88" fill="#f59e0b" font-size="12" font-weight="bold" text-anchor="middle">Ghép cặp đối xứng (d &gt; 0)</text>
  <rect x="355" y="105" width="45" height="24" fill="#38bdf8" rx="3"/>
  <rect x="402" y="105" width="95" height="24" fill="#22c55e" rx="3"/>
  <text x="377" y="121" fill="#0f172a" font-size="11" font-weight="bold" text-anchor="middle">u_1</text>
  <text x="450" y="121" fill="#0f172a" font-size="11" font-weight="bold" text-anchor="middle">u_n</text>
  <rect x="355" y="137" width="60" height="24" fill="#38bdf8" rx="3"/>
  <rect x="417" y="137" width="80" height="24" fill="#22c55e" rx="3"/>
  <text x="385" y="153" fill="#0f172a" font-size="11" font-weight="bold" text-anchor="middle">u_2</text>
  <text x="457" y="153" fill="#0f172a" font-size="11" font-weight="bold" text-anchor="middle">u_(n-1)</text>
  <text x="425" y="185" fill="#e2e8f0" font-size="11" text-anchor="middle">Mỗi hàng đều dài u_1 + u_n</text>
  <text x="425" y="205" fill="#f59e0b" font-size="11" font-weight="bold" text-anchor="middle">2S_n = n(u_1 + u_n)</text>
</svg>
<br><em>Hình 1: Quy luật tăng đều theo công sai d và mô hình ghép cặp hình chữ nhật chứng minh công thức S_n.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Chứng minh dãy số là cấp số cộng và tìm công sai $d$
- **Phương pháp:** Lập hiệu $u_{n+1} - u_n$ với mọi $n \in \mathbb{N}^*$.
  - Nếu $u_{n+1} - u_n = d$ là hằng số (không phụ thuộc vào $n$) thì $(u_n)$ là cấp số cộng với công sai $d$.
  - Nếu $u_{n+1} - u_n$ còn chứa $n$ thì $(u_n)$ không phải là cấp số cộng.

### Dạng 2: Tìm các yếu tố cơ bản ($u_1, d, n, u_n, S_n$)
- **Phương pháp:** Biểu diễn tất cả các số hạng và tổng trong giả thiết về hai ẩn cơ bản là $u_1$ và $d$ thông qua công thức:
  $$u_n = u_1 + (n - 1)d \quad \text{và} \quad S_n = \frac{n[2u_1 + (n - 1)d]}{2}.$$
- Giải hệ phương trình (hoặc phương trình bậc nhất/bậc hai) để tìm $u_1, d$ hoặc $n \in \mathbb{N}^*$.

### Dạng 3: Điều kiện để ba số lập thành cấp số cộng
- **Phương pháp:** Ba số $a, b, c$ theo thứ tự lập thành cấp số cộng $\Leftrightarrow a + c = 2b$.
- Khi cần đặt 3 số hạng liên tiếp của một cấp số cộng có tổng cho trước, nên đặt dạng đối xứng: $x - d, \; x, \; x + d$ để triệt tiêu ẩn $d$ khi cộng.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Cho cấp số cộng $(u_n)$ có số hạng đầu $u_1 = -3$ và công sai $d = 4$.
a) Tính số hạng thứ $10$ ($u_{10}$).  
b) Tính tổng $10$ số hạng đầu tiên ($S_{10}$).

**Lời giải:**
a) Áp dụng công thức số hạng tổng quát $u_n = u_1 + (n - 1)d$ với $n = 10$:
$$u_{10} = u_1 + 9d = -3 + 9 \cdot 4 = 33.$$
b) Áp dụng công thức tính tổng $S_n = \frac{n(u_1 + u_n)}{2}$ với $n = 10$:
$$S_{10} = \frac{10(u_1 + u_{10})}{2} = 5 \cdot (-3 + 33) = 5 \cdot 30 = 150.$$

### Ví dụ 2 (Vận dụng)
Tìm số hạng đầu $u_1$, công sai $d$ và tổng $15$ số hạng đầu $S_{15}$ của cấp số cộng $(u_n)$, biết:
$$\begin{cases} u_2 + u_5 = 25 \\ u_3 + u_7 = 34. \end{cases}$$

**Lời giải:**
Biểu diễn các số hạng qua $u_1$ và $d$ bằng công thức $u_n = u_1 + (n - 1)d$:
$$\begin{cases} (u_1 + d) + (u_1 + 4d) = 25 \\ (u_1 + 2d) + (u_1 + 6d) = 34 \end{cases} \Leftrightarrow \begin{cases} 2u_1 + 5d = 25 \\ 2u_1 + 8d = 34. \end{cases}$$
Trừ vế theo vế hai phương trình trên, ta được:
$$3d = 9 \Leftrightarrow d = 3.$$
Thay $d = 3$ vào phương trình thứ nhất:
$$2u_1 + 5 \cdot 3 = 25 \Leftrightarrow 2u_1 = 10 \Leftrightarrow u_1 = 5.$$
Tổng $15$ số hạng đầu của cấp số cộng là:
$$S_{15} = \frac{15[2u_1 + 14d]}{2} = \frac{15(2\cdot 5 + 14\cdot 3)}{2} = \frac{15 \cdot 52}{2} = 15 \cdot 26 = 390.$$
Vậy $u_1 = 5$, $d = 3$ và $S_{15} = 390$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Công thức vàng & Mẹo trắc nghiệm:**
> - **Nhận diện nhanh CSC:** Dãy số có công thức tổng quát dạng hàm bậc nhất theo $n$, tức $u_n = an + b$, luôn là cấp số cộng với công sai $d = a$ và $u_1 = a + b$.
> - **Nhận diện qua $S_n$:** Tổng $S_n = An^2 + Bn$ (không có hằng số tự do) là tổng $n$ số hạng đầu của một cấp số cộng với $d = 2A$ và $u_1 = A + B$.
> - **Tìm nhanh $u_n$ từ $S_n$:** $u_n = S_n - S_{n-1}$ với $n \ge 2$, và $u_1 = S_1$.
> - **Lỗi sai thường gặp:** Nhầm lẫn hệ số $(n - 1)$ thành $n$ trong $u_n = u_1 + (n - 1)d$, hoặc quên nhân $2$ trước $u_1$ trong $S_n = \frac{n[2u_1 + (n - 1)d]}{2}$.

---
[⬅ Quay lại danh mục chương](./README.md)
