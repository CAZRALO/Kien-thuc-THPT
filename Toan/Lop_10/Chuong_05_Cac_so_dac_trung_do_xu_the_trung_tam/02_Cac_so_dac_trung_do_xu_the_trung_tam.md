# 📌 Chủ Đề: Các Số Đặc Trưng Đo Xu Thế Trung Tâm

> **Chương trình:** Toán Học 10 (GDPT 2018)  
> **Chương V: Các Số Đặc Trưng Đo Xu Thế Trung Tâm và Mức Độ Phân Tán**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Tính được các số đặc trưng đo xu thế trung tâm cho mẫu số liệu không ghép nhóm: số trung bình cộng, trung vị, tứ phân vị và mốt.
- Giải thích được ý nghĩa và vai trò của từng số đặc trưng trong việc mô tả đại diện cho mẫu số liệu.
- Biết lựa chọn số đặc trưng phù hợp với từng loại dữ liệu thực tế (đặc biệt khi mẫu có giá trị ngoại lệ hoặc dữ liệu định tính).

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Số trung bình cộng ($\overline{x}$)
Số trung bình cộng (hay số trung bình) của một mẫu số liệu là tổng tất cả các giá trị chia cho cỡ mẫu $n$.
- **Ý nghĩa:** Là đại diện phổ biến nhất cho mức độ trung tâm của mẫu số liệu, dùng để so sánh các mẫu có cùng tính chất.
- **Hạn chế:** Nhạy cảm với các giá trị bất thường (quá lớn hoặc quá nhỏ). Nếu mẫu có giá trị ngoại lệ, $\overline{x}$ sẽ bị kéo lệch và mất tính đại diện.

### 2. Trung vị ($M_e$)
Sắp xếp mẫu số liệu gồm $n$ giá trị theo thứ tự không giảm: $x_1 \le x_2 \le \dots \le x_n$. Trung vị $M_e$ là giá trị chia mẫu số liệu thành hai phần có số lượng phần tử bằng nhau.
- Nếu $n$ lẻ ($n = 2k+1$): $M_e$ là số đứng chính giữa $x_{k+1}$.
- Nếu $n$ chẵn ($n = 2k$): $M_e$ là trung bình cộng của hai số đứng giữa $\frac{x_k + x_{k+1}}{2}$.
- **Ý nghĩa:** Không bị ảnh hưởng bởi các giá trị ngoại lệ, rất hữu ích khi phân tích thu nhập, giá nhà hoặc dữ liệu bị lệch.

### 3. Tứ phân vị ($Q_1, Q_2, Q_3$)
Tứ phân vị gồm $3$ giá trị $Q_1, Q_2, Q_3$ chia mẫu số liệu đã sắp xếp thành $4$ phần, mỗi phần chứa khoảng $25\%$ số phần tử:
- **Tứ phân vị thứ hai ($Q_2$):** Chính là trung vị $M_e$ của toàn bộ mẫu số liệu.
- **Tứ phân vị thứ nhất ($Q_1$):** Là trung vị của nửa số liệu bên trái $Q_2$ (không bao gồm $Q_2$ nếu $n$ lẻ).
- **Tứ phân vị thứ ba ($Q_3$):** Là trung vị của nửa số liệu bên phải $Q_2$ (không bao gồm $Q_2$ nếu $n$ lẻ).

### 4. Mốt ($M_o$)
- **Định nghĩa:** Mốt của mẫu số liệu là giá trị xuất hiện với **tần số lớn nhất** trong mẫu.
- **Đặc điểm:** Một mẫu có thể có một mốt, nhiều mốt hoặc không có mốt (nếu mọi giá trị có tần số bằng nhau). Mốt có thể dùng cho cả **dữ liệu định tính** (màu sắc, cỡ áo, sở thích...).

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Số đặc trưng | Kí hiệu | Công thức tính (mẫu đã sắp xếp $x_1 \le \dots \le x_n$) | Ghi chú |
| :--- | :---: | :--- | :--- |
| **Số trung bình (dạng liệt kê)** | $\overline{x}$ | $$\overline{x} = \frac{x_1 + x_2 + \dots + x_n}{n}$$ | $n$: cỡ mẫu |
| **Số trung bình (bảng tần số)** | $\overline{x}$ | $$\overline{x} = \frac{n_1 x_1 + n_2 x_2 + \dots + n_k x_k}{n} = \sum_{i=1}^k f_i x_i$$ | $n_i$: tần số; $f_i = \frac{n_i}{n}$: tần suất |
| **Trung vị ($n$ lẻ)** | $M_e$ | $$M_e = x_{\frac{n+1}{2}}$$ | Vị trí chính giữa |
| **Trung vị ($n$ chẵn)** | $M_e$ | $$M_e = \frac{x_{\frac{n}{2}} + x_{\frac{n}{2}+1}}{2}$$ | Trung bình hai số giữa |
| **Tứ phân vị** | $Q_1, Q_2, Q_3$ | $Q_2 = M_e$; $Q_1 = M_e(\text{nửa trái})$; $Q_3 = M_e(\text{nửa phải})$ | Không tính $Q_2$ vào 2 nửa khi $n$ lẻ |
| **Mốt** | $M_o$ | Giá trị $x_i$ có tần số $n_i = \max$ | Có thể không duy nhất |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Mẫu số liệu không ghép nhóm (n phần tử)"] --> B["Số trung bình x_ngang"]
    A --> C["Sắp xếp không giảm: x1 ≤ x2 ≤ ... ≤ xn"]
    A --> D["Mốt Mo: Tần số lớn nhất"]
    C --> E["Trung vị Me = Q2"]
    E --> F["Nửa dưới: tìm Q1"]
    E --> G["Nửa trên: tìm Q3"]
    B --> H["Dùng khi dữ liệu cân đối, không có ngoại lệ"]
    E --> I["Dùng khi có giá trị ngoại lệ"]
    D --> J["Dùng cho dữ liệu định tính hoặc chọn cỡ phổ biến"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="2" y="2" width="536" height="276" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="34" fill="#38bdf8" font-family="Arial, sans-serif" font-size="16" font-weight="bold" text-anchor="middle">CHIA MẪU SỐ LIỆU BẰNG TỨ PHÂN VỊ (Q1, Q2, Q3)</text>
  <rect x="55" y="95" width="107.5" height="44" fill="#38bdf8" fill-opacity="0.2" stroke="#38bdf8" stroke-width="1.5"/>
  <rect x="162.5" y="95" width="107.5" height="44" fill="#22c55e" fill-opacity="0.2" stroke="#22c55e" stroke-width="1.5"/>
  <rect x="270" y="95" width="107.5" height="44" fill="#f59e0b" fill-opacity="0.2" stroke="#f59e0b" stroke-width="1.5"/>
  <rect x="377.5" y="95" width="107.5" height="44" fill="#ef4444" fill-opacity="0.2" stroke="#ef4444" stroke-width="1.5"/>
  <text x="108" y="122" fill="#e2e8f0" font-family="Arial, sans-serif" font-size="13" font-weight="bold" text-anchor="middle">25% mẫu</text>
  <text x="216" y="122" fill="#e2e8f0" font-family="Arial, sans-serif" font-size="13" font-weight="bold" text-anchor="middle">25% mẫu</text>
  <text x="324" y="122" fill="#e2e8f0" font-family="Arial, sans-serif" font-size="13" font-weight="bold" text-anchor="middle">25% mẫu</text>
  <text x="431" y="122" fill="#e2e8f0" font-family="Arial, sans-serif" font-size="13" font-weight="bold" text-anchor="middle">25% mẫu</text>
  <line x1="55" y1="80" x2="55" y2="155" stroke="#94a3b8" stroke-width="2"/>
  <line x1="162.5" y1="80" x2="162.5" y2="155" stroke="#38bdf8" stroke-width="2.5"/>
  <line x1="270" y1="75" x2="270" y2="160" stroke="#22c55e" stroke-width="3"/>
  <line x1="377.5" y1="80" x2="377.5" y2="155" stroke="#f59e0b" stroke-width="2.5"/>
  <line x1="485" y1="80" x2="485" y2="155" stroke="#94a3b8" stroke-width="2"/>
  <text x="55" y="175" fill="#94a3b8" font-family="Arial, sans-serif" font-size="13" text-anchor="middle">x_min</text>
  <text x="162.5" y="175" fill="#38bdf8" font-family="Arial, sans-serif" font-size="14" font-weight="bold" text-anchor="middle">Q1</text>
  <text x="270" y="178" fill="#22c55e" font-family="Arial, sans-serif" font-size="14" font-weight="bold" text-anchor="middle">Q2 = Me</text>
  <text x="377.5" y="175" fill="#f59e0b" font-family="Arial, sans-serif" font-size="14" font-weight="bold" text-anchor="middle">Q3</text>
  <text x="485" y="175" fill="#94a3b8" font-family="Arial, sans-serif" font-size="13" text-anchor="middle">x_max</text>
  <rect x="65" y="202" width="410" height="54" rx="8" fill="#1e293b" stroke="#334155" stroke-width="1"/>
  <text x="270" y="224" fill="#e2e8f0" font-family="Arial, sans-serif" font-size="13" text-anchor="middle">Nửa trái (50% dữ liệu &lt;= Q2)  |  Nửa phải (50% dữ liệu &gt;= Q2)</text>
  <text x="270" y="244" fill="#22c55e" font-family="Arial, sans-serif" font-size="12" text-anchor="middle">Khi n lẻ: bỏ phần tử chính giữa Q2 trước khi tìm Q1 và Q3</text>
</svg>
<br><em>Hình 1: Vai trò của ba tứ phân vị $Q_1, Q_2, Q_3$ trong việc chia dãy số liệu đã sắp xếp thành 4 phần.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính số trung bình, trung vị, tứ phân vị và mốt
- **Bước 1:** Với số trung bình, cộng toàn bộ giá trị (hoặc $\sum n_i x_i$) rồi chia cho $n$.
- **Bước 2:** Sắp xếp mẫu số liệu theo thứ tự không giảm (nếu đề cho dạng liệt kê lộn xộn hoặc dạng bảng cần chú ý đếm đúng vị trí tích lũy).
- **Bước 3:** Tìm $Q_2 = M_e$ dựa vào tính chẵn/lẻ của $n$, sau đó chia làm hai nửa đều nhau để tìm $Q_1$ và $Q_3$.
- **Bước 4:** Tìm giá trị có tần số cao nhất để kết luận $M_o$.

### Dạng 2: Lựa chọn số đặc trưng đại diện phù hợp
- Dùng **số trung bình ($\overline{x}$)** khi các số liệu đồng đều, phân bố khá đối xứng và không có giá trị bất thường.
- Dùng **trung vị ($M_e$)** khi mẫu xuất hiện giá trị quá lớn hoặc quá nhỏ (giá trị ngoại lệ).
- Dùng **mốt ($M_o$)** khi cần xác định giá trị phổ biến nhất (nhu cầu thị trường, cỡ giày bán chạy) hoặc khi số liệu ở dạng định tính.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Điểm kiểm tra 15 phút môn Toán của 10 học sinh tổ 1 được ghi lại như sau:
$$7;\ 8;\ 5;\ 9;\ 8;\ 4;\ 10;\ 7;\ 8;\ 6.$$
Hãy tìm số trung bình cộng, trung vị, tứ phân vị và mốt của mẫu số liệu trên.

**Lời giải:**
- **Số trung bình cộng:**
$$\overline{x} = \frac{7 + 8 + 5 + 9 + 8 + 4 + 10 + 7 + 8 + 6}{10} = \frac{72}{10} = 7,2.$$
- **Sắp xếp mẫu số liệu ($n = 10$) theo thứ tự không giảm:**
$$4;\ 5;\ 6;\ 7;\ 7;\ 8;\ 8;\ 8;\ 9;\ 10.$$
- **Trung vị ($M_e = Q_2$):** Vì $n = 10$ (chẵn), trung vị là trung bình cộng của giá trị thứ $5$ và thứ $6$:
$$M_e = Q_2 = \frac{7 + 8}{2} = 7,5.$$
- **Tứ phân vị $Q_1, Q_3$:**
  - Nửa số liệu bên trái gồm $5$ giá trị: $4;\ 5;\ 6;\ 7;\ 7 \Rightarrow Q_1 = 6$ (giá trị chính giữa).
  - Nửa số liệu bên phải gồm $5$ giá trị: $8;\ 8;\ 8;\ 9;\ 10 \Rightarrow Q_3 = 8$ (giá trị chính giữa).
- **Mốt:** Giá trị $8$ xuất hiện $3$ lần (nhiều nhất trong mẫu), nên $M_o = 8$.

---

### Ví dụ 2 (Vận dụng)
Thống kê số sản phẩm làm được trong một ngày của $15$ công nhân ở một phân xưởng được cho trong bảng tần số sau:

| Số sản phẩm ($x_i$) | $18$ | $19$ | $20$ | $21$ | $22$ | $35$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Số công nhân ($n_i$)** | $2$ | $3$ | $4$ | $3$ | $2$ | $1$ |

a) Tính số trung bình, trung vị, tứ phân vị và mốt của mẫu số liệu trên.  
b) Nếu muốn chọn một con số đại diện cho năng suất phổ biến của công nhân phân xưởng, nên chọn số trung bình hay trung vị? Giải thích.

**Lời giải:**
a) Tổng số công nhân là $n = 2 + 3 + 4 + 3 + 2 + 1 = 15$.
- **Số trung bình:**
$$\overline{x} = \frac{18 \cdot 2 + 19 \cdot 3 + 20 \cdot 4 + 21 \cdot 3 + 22 \cdot 2 + 35 \cdot 1}{15} = \frac{315}{15} = 21\text{ (sản phẩm)}.$$
- **Viết dãy số liệu theo thứ tự không giảm ($n = 15$):**
$$18;\ 18;\ 19;\ 19;\ 19;\ 20;\ 20;\ 20;\ 20;\ 21;\ 21;\ 21;\ 22;\ 22;\ 35.$$
- **Trung vị ($M_e = Q_2$):** Vì $n = 15$ (lẻ), $M_e = Q_2$ là giá trị ở vị trí thứ $\frac{15+1}{2} = 8$, tức là $Q_2 = 20$.
- **Tứ phân vị $Q_1, Q_3$:** Bỏ giá trị thứ $8$ ($Q_2 = 20$):
  - Nửa bên trái gồm $7$ giá trị ($x_1$ đến $x_7$): $18;\ 18;\ 19;\ 19;\ 19;\ 20;\ 20 \Rightarrow Q_1 = x_4 = 19$.
  - Nửa bên phải gồm $7$ giá trị ($x_9$ đến $x_{15}$): $20;\ 21;\ 21;\ 21;\ 22;\ 22;\ 35 \Rightarrow Q_3 = x_{12} = 21$.
- **Mốt:** Giá trị $20$ có tần số lớn nhất ($n_i = 4$), nên $M_o = 20$.

b) Có $14$ trên $15$ công nhân chỉ làm được từ $18$ đến $22$ sản phẩm, duy nhất $1$ công nhân đạt $35$ sản phẩm (giá trị cao bất thường). Giá trị $35$ đã kéo số trung bình lên $\overline{x} = 21$. Do đó, nên chọn **trung vị $M_e = 20$** làm đại diện cho năng suất chung vì trung vị không bị ảnh hưởng bởi giá trị ngoại lệ.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Ghi nhớ vàng & Tránh bẫy trắc nghiệm:**
> 1. **Luôn sắp xếp tăng dần (không giảm)** trước khi tìm $M_e$ và $Q_1, Q_2, Q_3$. Rất nhiều học sinh quên bước này khi làm nhanh!
> 2. **Quy tắc tìm $Q_1, Q_3$ chuẩn GDPT 2018:** Nếu $n$ lẻ thì **bỏ số ở giữa ($Q_2$)** rồi chia phần còn lại làm 2 nửa để tìm $Q_1, Q_3$. Nếu $n$ chẵn thì chia đôi nguyên mẫu thành $n/2$ số bên trái và $n/2$ số bên phải.
> 3. **Dữ liệu có ngoại lệ $\Rightarrow$ Chọn $M_e$**; **Dữ liệu đồng đều $\Rightarrow$ Chọn $\overline{x}$**; **Dữ liệu định tính / tìm cỡ bán chạy $\Rightarrow$ Chọn $M_o$**.
> 4. Mốt ($M_o$) là **giá trị $x_i$**, không phải tần số $n_i$ lớn nhất!

---
[⬅ Quay lại danh mục chương](./README.md)
