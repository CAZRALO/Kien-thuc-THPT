# 📌 Chủ Đề: Các Số Đặc Trưng Đo Mức Độ Phân Tán

> **Chương trình:** Toán Học 10 (GDPT 2018)  
> **Chương V: Các Số Đặc Trưng Đo Xu Thế Trung Tâm và Mức Độ Phân Tán**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Tính được khoảng biến thiên, khoảng tứ phân vị, phương sai và độ lệch chuẩn của mẫu số liệu không ghép nhóm.
- Biết sử dụng khoảng tứ phân vị để phát hiện các giá trị ngoại lệ (giá trị bất thường) trong mẫu số liệu.
- Hiểu ý nghĩa của phương sai và độ lệch chuẩn trong việc đánh giá mức độ đồng đều, ổn định của số liệu.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Khoảng biến thiên ($R$) và Khoảng tứ phân vị ($\Delta_Q$)
- **Khoảng biến thiên ($R$):** Là hiệu giữa giá trị lớn nhất và giá trị nhỏ nhất của mẫu số liệu.
  - *Đặc điểm:* Dễ tính nhưng chỉ sử dụng hai giá trị ở hai đầu mút nên rất nhạy cảm với giá trị ngoại lệ.
- **Khoảng tứ phân vị ($\Delta_Q$):** Là hiệu giữa tứ phân vị thứ ba và tứ phân vị thứ nhất.
  - *Đặc điểm:* Đo độ trải rộng của $50\%$ số liệu nằm ở khoảng giữa nên **không bị ảnh hưởng** bởi các giá trị ngoại lệ.
- **Phát hiện giá trị ngoại lệ (bất thường):** Một giá trị $x$ trong mẫu được xem là giá trị ngoại lệ nếu nó nằm quá xa phần lớn dữ liệu, cụ thể là $x < Q_1 - 1,5\Delta_Q$ hoặc $x > Q_3 + 1,5\Delta_Q$.

### 2. Phương sai ($s^2$) và Độ lệch chuẩn ($s$)
- **Phương sai ($s^2$):** Là trung bình cộng của bình phương các độ lệch giữa mỗi số liệu với số trung bình cộng $\overline{x}$.
- **Độ lệch chuẩn ($s$):** Là căn bậc hai số học của phương sai ($s = \sqrt{s^2}$). Độ lệch chuẩn có **cùng đơn vị đo** với các giá trị trong mẫu số liệu (trong khi phương sai có đơn vị là bình phương đơn vị gốc).
- **Ý nghĩa:** Khi hai mẫu số liệu có số trung bình gần bằng nhau (hoặc bằng nhau), mẫu nào có **phương sai và độ lệch chuẩn nhỏ hơn** thì có mức độ phân tán thấp hơn, tức là các số liệu **đồng đều và ổn định hơn**.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Số đặc trưng | Kí hiệu | Công thức tính | Ý nghĩa & Ghi chú |
| :--- | :---: | :--- | :--- |
| **Khoảng biến thiên** | $R$ | $$R = x_{\max} - x_{\min}$$ | Độ dài khoảng chứa $100\%$ số liệu |
| **Khoảng tứ phân vị** | $\Delta_Q$ | $$\Delta_Q = Q_3 - Q_1$$ | Độ dài khoảng chứa $50\%$ số liệu giữa |
| **Điều kiện giá trị ngoại lệ** | — | $$x < Q_1 - 1,5\Delta_Q \quad \text{hoặc} \quad x > Q_3 + 1,5\Delta_Q$$ | Dùng $Q_1, Q_3$ và $\Delta_Q$ để lọc nhiễu |
| **Phương sai (liệt kê)** | $s^2$ | $$s^2 = \frac{1}{n}\sum_{i=1}^n (x_i - \overline{x})^2 = \left(\frac{1}{n}\sum_{i=1}^n x_i^2\right) - \overline{x}^2$$ | $s^2 \ge 0$; bằng $0$ khi mọi $x_i$ bằng nhau |
| **Phương sai (bảng tần số)** | $s^2$ | $$s^2 = \frac{1}{n}\sum_{i=1}^k n_i(x_i - \overline{x})^2 = \left(\frac{1}{n}\sum_{i=1}^k n_i x_i^2\right) - \overline{x}^2$$ | $n = \sum_{i=1}^k n_i$ |
| **Độ lệch chuẩn** | $s$ | $$s = \sqrt{s^2}$$ | Cùng đơn vị với dữ liệu ban đầu |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Đo mức độ phân tán"] --> B["Dựa trên thứ tự"]
    A --> C["Dựa trên số trung bình"]
    B --> B1["Khoảng biến thiên: R = xmax - xmin"]
    B --> B2["Khoảng tứ phân vị: Delta_Q = Q3 - Q1"]
    B2 --> B3["Tìm ngoại lệ: x < Q1 - 1,5·Delta_Q hoặc x > Q3 + 1,5·Delta_Q"]
    C --> C1["Phương sai s^2: trung bình bình phương độ lệch"]
    C1 --> C2["Độ lệch chuẩn s = căn(s^2)"]
    C2 --> C3["s càng nhỏ → dữ liệu càng đồng đều"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="2" y="2" width="536" height="276" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="34" fill="#38bdf8" font-family="Arial, sans-serif" font-size="16" font-weight="bold" text-anchor="middle">BIỂU ĐỒ HỘP (BOXPLOT) &amp; KHOẢNG GIÁ TRỊ NGOẠI LỆ</text>
  <line x1="40" y1="150" x2="500" y2="150" stroke="#64748b" stroke-width="1.5"/>
  <line x1="125" y1="108" x2="195" y2="108" stroke="#94a3b8" stroke-width="2"/>
  <line x1="345" y1="108" x2="415" y2="108" stroke="#94a3b8" stroke-width="2"/>
  <line x1="125" y1="95" x2="125" y2="121" stroke="#94a3b8" stroke-width="2"/>
  <line x1="415" y1="95" x2="415" y2="121" stroke="#94a3b8" stroke-width="2"/>
  <rect x="195" y="82" width="150" height="52" fill="#38bdf8" fill-opacity="0.22" stroke="#38bdf8" stroke-width="2"/>
  <line x1="270" y1="82" x2="270" y2="134" stroke="#22c55e" stroke-width="3"/>
  <circle cx="65" cy="108" r="5" fill="#ef4444"/>
  <circle cx="475" cy="108" r="5" fill="#ef4444"/>
  <text x="65" y="88" fill="#ef4444" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">Ngoại lệ</text>
  <text x="475" y="88" fill="#ef4444" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">Ngoại lệ</text>
  <text x="195" y="172" fill="#38bdf8" font-family="Arial, sans-serif" font-size="13" font-weight="bold" text-anchor="middle">Q1</text>
  <text x="270" y="172" fill="#22c55e" font-family="Arial, sans-serif" font-size="13" font-weight="bold" text-anchor="middle">Q2</text>
  <text x="345" y="172" fill="#38bdf8" font-family="Arial, sans-serif" font-size="13" font-weight="bold" text-anchor="middle">Q3</text>
  <text x="108" y="172" fill="#f59e0b" font-family="Arial, sans-serif" font-size="11" text-anchor="middle">Q1 - 1,5·ΔQ</text>
  <text x="432" y="172" fill="#f59e0b" font-family="Arial, sans-serif" font-size="11" text-anchor="middle">Q3 + 1,5·ΔQ</text>
  <line x1="108" y1="142" x2="108" y2="158" stroke="#f59e0b" stroke-width="2" stroke-dasharray="3,2"/>
  <line x1="432" y1="142" x2="432" y2="158" stroke="#f59e0b" stroke-width="2" stroke-dasharray="3,2"/>
  <rect x="65" y="198" width="410" height="58" rx="8" fill="#1e293b" stroke="#334155" stroke-width="1"/>
  <text x="270" y="220" fill="#e2e8f0" font-family="Arial, sans-serif" font-size="13" text-anchor="middle">Khoảng tứ phân vị: ΔQ = Q3 - Q1 (bề rộng phần hộp)</text>
  <text x="270" y="242" fill="#ef4444" font-family="Arial, sans-serif" font-size="12" text-anchor="middle">Giá trị x ngoại lệ khi x &lt; Q1 - 1,5·ΔQ  hoặc  x &gt; Q3 + 1,5·ΔQ</text>
</svg>
<br><em>Hình 1: Minh họa khoảng tứ phân vị $\Delta_Q$ và hai ngưỡng phát hiện giá trị ngoại lệ.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính khoảng biến thiên, khoảng tứ phân vị và tìm giá trị ngoại lệ
- **Bước 1:** Sắp xếp mẫu số liệu không giảm để tìm $x_{\min}, x_{\max} \Rightarrow R = x_{\max} - x_{\min}$.
- **Bước 2:** Tìm $Q_1, Q_2, Q_3 \Rightarrow \Delta_Q = Q_3 - Q_1$.
- **Bước 3:** Tính hai ngưỡng $L = Q_1 - 1,5\Delta_Q$ và $U = Q_3 + 1,5\Delta_Q$. Các phần tử $x < L$ hoặc $x > U$ là giá trị ngoại lệ.

### Dạng 2: Tính phương sai, độ lệch chuẩn và so sánh độ ổn định
- **Bước 1:** Tính số trung bình $\overline{x}$.
- **Bước 2:** Tính phương sai $s^2 = \frac{1}{n}\sum (x_i - \overline{x})^2$ (hoặc công thức rút gọn $\frac{1}{n}\sum x_i^2 - \overline{x}^2$).
- **Bước 3:** Tính độ lệch chuẩn $s = \sqrt{s^2}$. Để so sánh độ đồng đều giữa hai mẫu số liệu cùng đơn vị (khi $\overline{x}$ tương đương), mẫu có $s$ nhỏ hơn sẽ ổn định hơn.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Điểm số qua $5$ bài kiểm tra Toán của hai bạn An và Bình như sau:
- **An:** $7;\ 8;\ 8;\ 8;\ 9$.
- **Bình:** $5;\ 7;\ 8;\ 10;\ 10$.

a) Tính số trung bình, khoảng biến thiên, phương sai và độ lệch chuẩn điểm của mỗi bạn.  
b) Nhận xét bạn nào có kết quả học tập ổn định hơn.

**Lời giải:**
a) **Xét điểm của An ($n = 5$):**
- Số trung bình: $\overline{x}_A = \frac{7 + 8 + 8 + 8 + 9}{5} = \frac{40}{5} = 8$.
- Khoảng biến thiên: $R_A = 9 - 7 = 2$.
- Phương sai:
$$s_A^2 = \frac{(7-8)^2 + 3(8-8)^2 + (9-8)^2}{5} = \frac{1 + 0 + 1}{5} = 0,4.$$
- Độ lệch chuẩn: $s_A = \sqrt{0,4} \approx 0,632$.

**Xét điểm của Bình ($n = 5$):**
- Số trung bình: $\overline{x}_B = \frac{5 + 7 + 8 + 10 + 10}{5} = \frac{40}{5} = 8$.
- Khoảng biến thiên: $R_B = 10 - 5 = 5$.
- Phương sai:
$$s_B^2 = \frac{(5-8)^2 + (7-8)^2 + (8-8)^2 + 2(10-8)^2}{5} = \frac{9 + 1 + 0 + 8}{5} = 3,6.$$
- Độ lệch chuẩn: $s_B = \sqrt{3,6} \approx 1,897$.

b) Hai bạn có điểm trung bình bằng nhau ($\overline{x}_A = \overline{x}_B = 8$), nhưng $R_A < R_B$ ($2 < 5$) và $s_A < s_B$ ($0,632 < 1,897$). Điều này cho thấy điểm kiểm tra của **An ổn định và đồng đều hơn** Bình.

---

### Ví dụ 2 (Vận dụng)
Chiều cao (đơn vị: cm) của $12$ cây giống trong một vườn ươm được sắp xếp như sau:
$$12;\ 24;\ 25;\ 26;\ 27;\ 28;\ 28;\ 29;\ 30;\ 31;\ 32;\ 45.$$
a) Tìm khoảng biến thiên $R$, khoảng tứ phân vị $\Delta_Q$ và chỉ ra các giá trị ngoại lệ (nếu có).  
b) Tính phương sai và độ lệch chuẩn của mẫu số liệu sau khi loại bỏ các giá trị ngoại lệ (làm tròn độ lệch chuẩn đến hàng phần trăm).

**Lời giải:**
a) Mẫu số liệu đã được sắp xếp với $n = 12$ (chẵn):
- **Khoảng biến thiên:** $R = 45 - 12 = 33\text{ (cm)}$.
- **Các tứ phân vị:**
  - Nửa số liệu bên trái ($6$ số): $12;\ 24;\ 25;\ 26;\ 27;\ 28 \Rightarrow Q_1 = \frac{25 + 26}{2} = 25,5$.
  - Nửa số liệu bên phải ($6$ số): $28;\ 29;\ 30;\ 31;\ 32;\ 45 \Rightarrow Q_3 = \frac{30 + 31}{2} = 30,5$.
- **Khoảng tứ phân vị:** $\Delta_Q = Q_3 - Q_1 = 30,5 - 25,5 = 5\text{ (cm)}$.
- **Tìm giá trị ngoại lệ:**
  - Ngưỡng dưới: $Q_1 - 1,5\Delta_Q = 25,5 - 1,5 \cdot 5 = 18$.
  - Ngưỡng trên: $Q_3 + 1,5\Delta_Q = 30,5 + 1,5 \cdot 5 = 38$.
  - Vì $12 < 18$ và $45 > 38$, mẫu có $2$ giá trị ngoại lệ là $12\text{ cm}$ và $45\text{ cm}$.

b) Sau khi loại bỏ $12$ và $45$, mẫu mới gồm $n' = 10$ giá trị: $24;\ 25;\ 26;\ 27;\ 28;\ 28;\ 29;\ 30;\ 31;\ 32$.
- Số trung bình mới:
$$\overline{x}' = \frac{24 + 25 + 26 + 27 + 28 + 28 + 29 + 30 + 31 + 32}{10} = \frac{280}{10} = 28\text{ (cm)}.$$
- Phương sai mới:
$$s'^2 = \frac{(-4)^2 + (-3)^2 + (-2)^2 + (-1)^2 + 0^2 + 0^2 + 1^2 + 2^2 + 3^2 + 4^2}{10} = \frac{60}{10} = 6\text{ (cm}^2\text{)}.$$
- Độ lệch chuẩn mới:
$$s' = \sqrt{6} \approx 2,45\text{ (cm)}.$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Ghi nhớ vàng & Mẹo xử lí nhanh:**
> 1. **Tính bất biến khi cộng/nhân hằng số:** Nếu cộng mọi giá trị với $c$ thì $R, \Delta_Q, s^2, s$ **không đổi**. Nếu nhân mọi giá trị với $k$ thì $R, \Delta_Q, s$ nhân với $|k|$, còn $s^2$ nhân với $k^2$.
> 2. **Đừng quên chia $n$ (GDPT 2018):** Công thức phương sai mẫu trong Toán 10 chia cho $n$ (tránh nhầm với độ lệch chuẩn hiệu chỉnh chia $n-1$ trên một số máy tính bỏ túi).
> 3. **Dùng chế độ thống kê (1-VAR) trên máy tính cầm tay:** Đọc kí hiệu $\sigma_x$ (chia $n$) để lấy độ lệch chuẩn $s$ theo chuẩn SGK Toán 10, không đọc $s_x$ (chia $n-1$).
> 4. **Độ phân tán bằng $0$** ($R = \Delta_Q = s^2 = s = 0$) khi và chỉ khi tất cả các giá trị trong mẫu đều bằng nhau.

---
[⬅ Quay lại danh mục chương](./README.md)
