# 📌 Chủ Đề: Khai Triển Nhị Thức Newton

> **Chương trình:** Toán Học 10 (GDPT 2018)  
> **Chương VIII: Đại Số Tổ Hợp**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Viết đúng công thức khai triển nhị thức Newton $(a + b)^n$ với $n = 4$ và $n = 5$ (theo chuẩn trọng tâm GDPT 2018).
- Nhận biết quy luật về số lượng số hạng, số mũ của $a, b$ và hệ số tổ hợp $C_n^k$ (cũng như mối liên hệ với Tam giác Pascal).
- Vận dụng linh hoạt khai triển nhị thức Newton để tìm hệ số của một số hạng chứa $x^m$, tính tổng các hệ số hoặc tính giá trị gần đúng.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Công thức khai triển nhị thức Newton bậc 4 và bậc 5
Với bậc $n = 4$ và $n = 5$, các hệ số trong khai triển $(a+b)^n$ đúng bằng các số tổ hợp $C_n^k$:
- **Khai triển với $n = 4$:**
  $$(a+b)^4 = C_4^0 a^4 + C_4^1 a^3b + C_4^2 a^2b^2 + C_4^3 ab^3 + C_4^4 b^4 = a^4 + 4a^3b + 6a^2b^2 + 4ab^3 + b^4$$
- **Khai triển với $n = 5$:**
  $$(a+b)^5 = C_5^0 a^5 + C_5^1 a^4b + C_5^2 a^3b^2 + C_5^3 a^2b^3 + C_5^4 ab^4 + C_5^5 b^5 = a^5 + 5a^4b + 10a^3b^2 + 10a^2b^3 + 5ab^4 + b^5$$
- **Trường hợp hiệu $(a-b)^4$ và $(a-b)^5$:** Coi $a - b = a + (-b)$, dấu các số hạng **đan xen** $+, -, +, -, \dots$:
  + $(a-b)^4 = a^4 - 4a^3b + 6a^2b^2 - 4ab^3 + b^4$
  + $(a-b)^5 = a^5 - 5a^4b + 10a^3b^2 - 10a^2b^3 + 5ab^4 - b^5$

### 2. Các quy luật đặc trưng trong khai triển $(a+b)^n$
Trong khai triển $(a+b)^n$ (với $n \in \{4, 5\}$, và tổng quát $n \in \mathbb{N}^*$):
1. **Số các số hạng:** Có đúng $n + 1$ số hạng ($5$ số hạng khi $n = 4$; $6$ số hạng khi $n = 5$).
2. **Quy luật số mũ:** Số mũ của $a$ giảm dần từ $n$ về $0$, số mũ của $b$ tăng dần từ $0$ lên $n$; tổng số mũ của $a$ và $b$ trong mỗi số hạng luôn bằng $n$.
3. **Quy luật hệ số:** Các hệ số lần lượt là $C_n^0, C_n^1, \dots, C_n^n$, có tính đối xứng ($C_n^k = C_n^{n-k}$).
4. **Tam giác Pascal:** Dựa vào công thức Pascal $C_{n-1}^{k-1} + C_{n-1}^k = C_n^k$, ta xác định nhanh hàng hệ số tiếp theo bằng cách cộng hai số liền kề ở hàng ngay phía trên.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Nội dung | Công thức chuẩn | Ghi chú |
| :--- | :--- | :--- |
| **Khai triển $(a+b)^4$** | $$(a+b)^4 = a^4 + 4a^3b + 6a^2b^2 + 4ab^3 + b^4$$ | Hệ số: $1 - 4 - 6 - 4 - 1$ |
| **Khai triển $(a+b)^5$** | $$(a+b)^5 = a^5 + 5a^4b + 10a^3b^2 + 10a^2b^3 + 5ab^4 + b^5$$ | Hệ số: $1 - 5 - 10 - 10 - 5 - 1$ |
| **Số hạng tổng quát ($k$ từ $0$ đến $n$)** | $$T_{k+1} = C_n^k a^{n-k} b^k$$ | $n \in \{4; 5\}$ (GDPT 2018); $0 \le k \le n$ |
| **Tổng các hệ số tổ hợp** | $$C_n^0 + C_n^1 + \dots + C_n^n = 2^n$$ | Thay $a = 1, b = 1$ vào $(a+b)^n$ |
| **Tổng đan dấu các hệ số** | $$C_n^0 - C_n^1 + C_n^2 - \dots + (-1)^n C_n^n = 0$$ | Thay $a = 1, b = -1$ vào $(a+b)^n$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Khai triển (a + b)^n với n = 4 hoặc n = 5"] --> B["Xác định đúng cặp số hạng a và b (lấy cả dấu âm của b nếu là a - b)"]
    B --> C["Chọn cách viết hệ số"]
    C -->|"Dùng tổ hợp"| D["C_n^0, C_n^1, ..., C_n^n"]
    C -->|"Dùng Tam giác Pascal"| E["Bậc 4: 1-4-6-4-1; Bậc 5: 1-5-10-10-5-1"]
    D --> F["Viết đủ n + 1 số hạng theo công thức C_n^k . a^(n-k) . b^k"]
    E --> F
    F --> G["Thu gọn lũy thừa và kết luận hệ số / tổng hệ số"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="26" fill="#f8fafc" font-size="14" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">Tam giác Pascal (từ n = 0 đến n = 5)</text>
  <text x="45" y="60" fill="#94a3b8" font-size="11" font-family="Arial, sans-serif">n = 0</text>
  <text x="45" y="96" fill="#94a3b8" font-size="11" font-family="Arial, sans-serif">n = 1</text>
  <text x="45" y="132" fill="#94a3b8" font-size="11" font-family="Arial, sans-serif">n = 2</text>
  <text x="45" y="168" fill="#94a3b8" font-size="11" font-family="Arial, sans-serif">n = 3</text>
  <text x="45" y="206" fill="#38bdf8" font-size="12" font-weight="bold" font-family="Arial, sans-serif">n = 4</text>
  <text x="45" y="246" fill="#22c55e" font-size="12" font-weight="bold" font-family="Arial, sans-serif">n = 5</text>
  <circle cx="290" cy="56" r="13" fill="#1e293b" stroke="#64748b" stroke-width="1.5"/>
  <text x="290" y="60" fill="#e2e8f0" font-size="12" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">1</text>
  <circle cx="260" cy="92" r="13" fill="#1e293b" stroke="#64748b" stroke-width="1.5"/>
  <text x="260" y="96" fill="#e2e8f0" font-size="12" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">1</text>
  <circle cx="320" cy="92" r="13" fill="#1e293b" stroke="#64748b" stroke-width="1.5"/>
  <text x="320" y="96" fill="#e2e8f0" font-size="12" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">1</text>
  <circle cx="230" cy="128" r="13" fill="#1e293b" stroke="#64748b" stroke-width="1.5"/>
  <text x="230" y="132" fill="#e2e8f0" font-size="12" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">1</text>
  <circle cx="290" cy="128" r="13" fill="#1e293b" stroke="#64748b" stroke-width="1.5"/>
  <text x="290" y="132" fill="#e2e8f0" font-size="12" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">2</text>
  <circle cx="350" cy="128" r="13" fill="#1e293b" stroke="#64748b" stroke-width="1.5"/>
  <text x="350" y="132" fill="#e2e8f0" font-size="12" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">1</text>
  <circle cx="200" cy="164" r="13" fill="#1e293b" stroke="#64748b" stroke-width="1.5"/>
  <text x="200" y="168" fill="#e2e8f0" font-size="12" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">1</text>
  <circle cx="260" cy="164" r="13" fill="#1e293b" stroke="#64748b" stroke-width="1.5"/>
  <text x="260" y="168" fill="#e2e8f0" font-size="12" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">3</text>
  <circle cx="320" cy="164" r="13" fill="#1e293b" stroke="#64748b" stroke-width="1.5"/>
  <text x="320" y="168" fill="#e2e8f0" font-size="12" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">3</text>
  <circle cx="380" cy="164" r="13" fill="#1e293b" stroke="#64748b" stroke-width="1.5"/>
  <text x="380" y="168" fill="#e2e8f0" font-size="12" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">1</text>
  <line x1="235" y1="215" x2="255" y2="232" stroke="#f59e0b" stroke-width="2"/>
  <line x1="285" y1="215" x2="265" y2="232" stroke="#f59e0b" stroke-width="2"/>
  <circle cx="170" cy="202" r="14" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/>
  <text x="170" y="206" fill="#38bdf8" font-size="12" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">1</text>
  <circle cx="230" cy="202" r="14" fill="#1e293b" stroke="#f59e0b" stroke-width="2"/>
  <text x="230" y="206" fill="#f59e0b" font-size="12" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">4</text>
  <circle cx="290" cy="202" r="14" fill="#1e293b" stroke="#f59e0b" stroke-width="2"/>
  <text x="290" y="206" fill="#f59e0b" font-size="12" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">6</text>
  <circle cx="350" cy="202" r="14" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/>
  <text x="350" y="206" fill="#38bdf8" font-size="12" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">4</text>
  <circle cx="410" cy="202" r="14" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/>
  <text x="410" y="206" fill="#38bdf8" font-size="12" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">1</text>
  <circle cx="140" cy="242" r="14" fill="#1e293b" stroke="#22c55e" stroke-width="2"/>
  <text x="140" y="246" fill="#22c55e" font-size="12" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">1</text>
  <circle cx="200" cy="242" r="14" fill="#1e293b" stroke="#22c55e" stroke-width="2"/>
  <text x="200" y="246" fill="#22c55e" font-size="12" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">5</text>
  <circle cx="260" cy="242" r="14" fill="#1e293b" stroke="#f59e0b" stroke-width="2"/>
  <text x="260" y="246" fill="#f59e0b" font-size="12" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">10</text>
  <circle cx="320" cy="242" r="14" fill="#1e293b" stroke="#22c55e" stroke-width="2"/>
  <text x="320" y="246" fill="#22c55e" font-size="12" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">10</text>
  <circle cx="380" cy="242" r="14" fill="#1e293b" stroke="#22c55e" stroke-width="2"/>
  <text x="380" y="246" fill="#22c55e" font-size="12" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">5</text>
  <circle cx="440" cy="242" r="14" fill="#1e293b" stroke="#22c55e" stroke-width="2"/>
  <text x="440" y="246" fill="#22c55e" font-size="12" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">1</text>
  <text x="485" y="224" fill="#f59e0b" font-size="11" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">4 + 6 = 10</text>
</svg>
<br><em>Hình 1: Tam giác Pascal minh họa bộ hệ số cho khai triển bậc 4 và bậc 5</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Khai triển trực tiếp $(ax + b)^n$ với $n \in \{4, 5\}$ và tìm hệ số
- **Bước 1:** Đặt đúng cặp $(A, B)$ sao cho biểu thức có dạng $(A + B)^n$ (nếu có dấu trừ, đưa dấu trừ vào trong $B$).
- **Bước 2:** Thay vào công thức $(A+B)^4$ hoặc $(A+B)^5$, chú ý đóng ngoặc khi nâng lũy thừa cả hệ số và biến (ví dụ $(2x)^3 = 8x^3$).
- **Bước 3:** Thu gọn từng số hạng; phân biệt rõ **hệ số** (chỉ lấy phần số) với **số hạng** (gồm cả phần số và phần biến $x^m$).

### Dạng 2: Tính tổng các hệ số trong khai triển đa thức $P(x) = (ax + b)^n$
- Khi khai triển $P(x) = a_n x^n + a_{n-1}x^{n-1} + \dots + a_1 x + a_0$:
  + **Tổng tất cả các hệ số:** Thay $x = 1$, ta có $S = P(1) = (a \cdot 1 + b)^n$.
  + **Tính tổng các hệ số vị trí chẵn/lẻ:** Kết hợp $P(1)$ và $P(-1)$ (lấy tổng hoặc hiệu rồi chia $2$).

### Dạng 3: Tính giá trị biểu thức số hoặc xấp xỉ thực tế
- Phân tích cơ số gần một số tròn chục/tròn đơn vị (như $1{,}02^4 = (1 + 0{,}02)^4$ hoặc $99^5 = (100 - 1)^5$), sau đó khai triển nhị thức Newton để tính chính xác hoặc lấy $2$–$3$ số hạng đầu để ước lượng xấp xỉ.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Mức độ Nhận biết – Thông hiểu)
Khai triển đa thức $P(x) = (2x - 1)^4$ và xác định hệ số của $x^3$ trong khai triển đó.

**Lời giải:**
Áp dụng công thức khai triển $(a+b)^4$ với $a = 2x$ và $b = -1$:
$$P(x) = C_4^0(2x)^4 + C_4^1(2x)^3(-1) + C_4^2(2x)^2(-1)^2 + C_4^3(2x)(-1)^3 + C_4^4(-1)^4$$
$$= 1 \cdot 16x^4 + 4 \cdot 8x^3 \cdot (-1) + 6 \cdot 4x^2 \cdot 1 + 4 \cdot 2x \cdot (-1) + 1 \cdot 1$$
$$= 16x^4 - 32x^3 + 24x^2 - 8x + 1$$

Vậy hệ số của $x^3$ trong khai triển là **$-32$**.

### Ví dụ 2 (Mức độ Vận dụng)
Cho khai triển $\left(x + \frac{2}{x}\right)^5$ với $x \ne 0$.
a) Tìm số hạng chứa $x^3$ trong khai triển trên.
b) Dùng khai triển $(1 + x)^5$ để ước lượng giá trị của $1{,}02^5$ bằng cách bỏ qua các số hạng có chứa $0{,}02^k$ với $k \ge 3$.

**Lời giải:**
a) Áp dụng khai triển $(a+b)^5$ với $a = x$, $b = \frac{2}{x}$:
$$\left(x + \frac{2}{x}\right)^5 = C_5^0 x^5 + C_5^1 x^4\left(\frac{2}{x}\right) + C_5^2 x^3\left(\frac{2}{x}\right)^2 + C_5^3 x^2\left(\frac{2}{x}\right)^3 + C_5^4 x\left(\frac{2}{x}\right)^4 + C_5^5\left(\frac{2}{x}\right)^5$$
$$= x^5 + 10x^3 + 40x + \frac{80}{x} + \frac{80}{x^3} + \frac{32}{x^5}$$
Vậy số hạng chứa $x^3$ là **$10x^3$**.

b) Ta có:
$$1{,}02^5 = (1 + 0{,}02)^5 = 1 + 5 \cdot 0{,}02 + 10 \cdot (0{,}02)^2 + 10 \cdot (0{,}02)^3 + 5 \cdot (0{,}02)^4 + (0{,}02)^5$$
Bỏ qua các số hạng chứa $(0{,}02)^k$ với $k \ge 3$, giá trị ước lượng là:
$$1{,}02^5 \approx 1 + 5 \cdot 0{,}02 + 10 \cdot 0{,}0004 = 1 + 0{,}1 + 0{,}004 = 1{,}104$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Hai bộ hệ số vàng (GDPT 2018):**
>   + Bậc 4: **$1 - 4 - 6 - 4 - 1$**
>   + Bậc 5: **$1 - 5 - 10 - 10 - 5 - 1$**
> - **Tìm tổng hệ số siêu nhanh:** Không cần khai triển, chỉ cần thay $x = 1$ vào biểu thức ban đầu! Ví dụ: Tổng các hệ số của $(2x - 1)^4$ là $(2 \cdot 1 - 1)^4 = 1^4 = 1$ (kiểm tra lại từ Ví dụ 1: $16 - 32 + 24 - 8 + 1 = 1$).
> - **Lỗi sai thường gặp:** Quên lũy thừa hệ số đi kèm biến (viết $(2x)^4 = 2x^4$ thay vì $16x^4$) hoặc quên lấy cả dấu trừ của $b$ khi khai triển $(a - b)^n$.

---
[⬅ Quay lại danh mục chương](./README.md)
