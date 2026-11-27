# 📌 Chủ Đề: Hệ Bất Phương Trình Bậc Nhất Hai Ẩn và Bài Toán Tối Ưu $F(x, y)$

> **Chương trình:** Toán Học 10 (GDPT 2018)  
> **Chương II: Bất Phương Trình và Hệ Bất Phương Trình Bậc Nhất Hai Ẩn**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nhận biết được hệ bất phương trình bậc nhất hai ẩn và xác định được một cặp số $(x_0; y_0)$ có là nghiệm của hệ hay không.
- Biểu diễn được miền nghiệm của hệ bất phương trình bậc nhất hai ẩn trên mặt phẳng tọa độ $Oxy$ (miền đa giác lồi hoặc miền không bị chặn).
- Vận dụng phương pháp góc (tính giá trị tại các đỉnh của miền nghiệm) để tìm giá trị lớn nhất, giá trị nhỏ nhất của biểu thức $F(x; y) = ax + by$ trong bài toán tối ưu thực tiễn.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Định nghĩa hệ bất phương trình bậc nhất hai ẩn
**Hệ bất phương trình bậc nhất hai ẩn** là một hệ gồm hai hay nhiều bất phương trình bậc nhất hai ẩn $x, y$.  
Cặp số $(x_0; y_0)$ đồng thời là nghiệm của tất cả các bất phương trình trong hệ được gọi là một **nghiệm** của hệ bất phương trình đó.

### 2. Miền nghiệm của hệ bất phương trình bậc nhất hai ẩn
- Trên mặt phẳng tọa độ $Oxy$, **miền nghiệm của hệ** là **giao** của các miền nghiệm của từng bất phương trình trong hệ.
- Cách xác định nhanh: Biểu diễn lần lượt miền nghiệm của từng bất phương trình và **gạch bỏ** phần không thuộc miền nghiệm của mỗi bất phương trình. Phần mặt phẳng không bị gạch bỏ chính là miền nghiệm của hệ.
- Trong nhiều bài toán kinh tế – kĩ thuật có thêm điều kiện $x \ge 0, y \ge 0$, miền nghiệm thường là một **miền đa giác lồi** (ví dụ: tam giác, tứ giác, ngũ giác...).

### 3. Bài toán tối ưu với hàm mục tiêu $F(x; y) = ax + by$
Xét bài toán tìm giá trị lớn nhất (GTLN) hoặc giá trị nhỏ nhất (GTNN) của biểu thức $F(x; y) = ax + by$ với $(x; y)$ thuộc miền nghiệm $\Omega$ là một miền đa giác lồi có các đỉnh $A_1, A_2, \dots, A_n$:
- **Định lí cơ bản:** Biểu thức $F(x; y) = ax + by$ đạt giá trị lớn nhất và giá trị nhỏ nhất trên miền đa giác lồi $\Omega$ tại **một trong các đỉnh** của đa giác đó.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Nội dung | Biểu thức / Công thức | Ý nghĩa & Lưu ý |
| :--- | :--- | :--- |
| **Hệ ràng buộc cơ bản** | $\begin{cases} a_1x + b_1y \le c_1 \\ \dots \\ a_kx + b_ky \le c_k \end{cases}$ | Miền nghiệm $\Omega = \Omega_1 \cap \Omega_2 \cap \dots \cap \Omega_k$ |
| **Hàm mục tiêu tuyến tính** | $F(x; y) = \alpha x + \beta y$ | Đại lượng cần tối ưu (lợi nhuận, chi phí, sản lượng...) |
| **Tọa độ đỉnh của miền $\Omega$** | Giải hệ $\begin{cases} a_ix + b_iy = c_i \\ a_jx + b_jy = c_j \end{cases}$ | Mỗi đỉnh là giao điểm của hai đường thẳng bờ tạo nên đa giác |
| **Công thức tối ưu tại đỉnh** | $\max_{\Omega} F = \max\limits_{1 \le m \le n} F(A_m)$; $\min_{\Omega} F = \min\limits_{1 \le m \le n} F(A_m)$ | Chỉ cần tính $F(x; y)$ tại tất cả các đỉnh của miền đa giác $\Omega$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart LR
    A["Bài toán thực tế / Hệ BPT"] --> B["Bước 1: Đặt ẩn và lập hệ ràng buộc + hàm F(x; y)"]
    B --> C["Bước 2: Biểu diễn miền nghiệm đa giác lồi trên Oxy"]
    C --> D["Bước 3: Giải hệ PT tìm tọa độ các đỉnh A1, A2, ..., An"]
    D --> E["Bước 4: Tính giá trị F(x; y) tại từng đỉnh"]
    E --> F["Bước 5: So sánh để kết luận GTLN hoặc GTNN"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="540" height="280" rx="10" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="18" y="25" fill="#f8fafc" font-size="13" font-family="sans-serif" font-weight="bold">Miền nghiệm hệ: x + y &lt;= 5, x + 2y &lt;= 8, x &gt;= 0, y &gt;= 0 &amp; Tối ưu F = 2x + 3y</text>
  <polygon points="110,225 290,225 182,117 110,81" fill="#22c55e" fill-opacity="0.25" stroke="#22c55e" stroke-width="2"/>
  <line x1="70" y1="225" x2="345" y2="225" stroke="#94a3b8" stroke-width="1.5"/>
  <polygon points="345,225 337,221 337,229" fill="#94a3b8"/>
  <text x="350" y="229" fill="#cbd5e1" font-size="12" font-family="sans-serif">x</text>
  <line x1="110" y1="255" x2="110" y2="38" stroke="#94a3b8" stroke-width="1.5"/>
  <polygon points="110,38 106,46 114,46" fill="#94a3b8"/>
  <text x="116" y="46" fill="#cbd5e1" font-size="12" font-family="sans-serif">y</text>
  <line x1="92" y1="45" x2="308" y2="243" stroke="#38bdf8" stroke-width="2"/>
  <line x1="74" y1="63" x2="344" y2="198" stroke="#a855f7" stroke-width="2"/>
  <line x1="128" y1="81" x2="236" y2="153" stroke="#f59e0b" stroke-width="2" stroke-dasharray="5,4"/>
  <circle cx="110" cy="225" r="4" fill="#e2e8f0"/>
  <text x="80" y="242" fill="#e2e8f0" font-size="11" font-family="sans-serif">O(0;0)</text>
  <circle cx="290" cy="225" r="4" fill="#22c55e"/>
  <text x="275" y="242" fill="#22c55e" font-size="11" font-family="sans-serif">A(5;0)</text>
  <circle cx="182" cy="117" r="5" fill="#f59e0b"/>
  <text x="190" y="114" fill="#f59e0b" font-size="11" font-family="sans-serif" font-weight="bold">B(2;3) - Max</text>
  <circle cx="110" cy="81" r="4" fill="#22c55e"/>
  <text x="72" y="84" fill="#22c55e" font-size="11" font-family="sans-serif">C(0;4)</text>
  <text x="135" y="180" fill="#4ade80" font-size="12" font-family="sans-serif" font-weight="bold">Miền Ω</text>
  <rect x="366" y="46" width="160" height="190" rx="8" fill="#1e293b" stroke="#334155" stroke-width="1"/>
  <text x="376" y="68" fill="#f8fafc" font-size="12" font-family="sans-serif" font-weight="bold">Đọc nhanh giá trị</text>
  <line x1="376" y1="84" x2="398" y2="84" stroke="#38bdf8" stroke-width="2"/>
  <text x="404" y="88" fill="#38bdf8" font-size="11" font-family="sans-serif">d1: x + y = 5</text>
  <line x1="376" y1="106" x2="398" y2="106" stroke="#a855f7" stroke-width="2"/>
  <text x="404" y="110" fill="#c084fc" font-size="11" font-family="sans-serif">d2: x + 2y = 8</text>
  <line x1="376" y1="128" x2="398" y2="128" stroke="#f59e0b" stroke-width="2" stroke-dasharray="4,3"/>
  <text x="404" y="132" fill="#f59e0b" font-size="11" font-family="sans-serif">2x + 3y = 13</text>
  <text x="376" y="160" fill="#e2e8f0" font-size="11" font-family="sans-serif">F(O) = 0; F(A) = 10</text>
  <text x="376" y="180" fill="#e2e8f0" font-size="11" font-family="sans-serif">F(C) = 12</text>
  <text x="376" y="202" fill="#f59e0b" font-size="11" font-family="sans-serif" font-weight="bold">Max F = 13 tại B(2;3)</text>
</svg>
<br><em>Hình 1: Miền nghiệm tứ giác OABC và điểm tối ưu B(2; 3) của hàm mục tiêu F(x; y) = 2x + 3y</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Biểu diễn miền nghiệm của hệ bất phương trình bậc nhất hai ẩn
- **Bước 1:** Trên cùng mặt phẳng $Oxy$, vẽ các đường thẳng bờ của từng bất phương trình trong hệ.
- **Bước 2:** Với mỗi bất phương trình, dùng điểm thử để xác định nửa mặt phẳng nghiệm rồi gạch bỏ phần còn lại.
- **Bước 3:** Phần mặt phẳng không bị gạch chính là miền nghiệm của hệ.

### Dạng 2: Tìm giá trị lớn nhất, giá trị nhỏ nhất của $F(x; y) = ax + by$ trên miền nghiệm
- **Bước 1:** Xác định miền nghiệm $\Omega$ (kiểm tra $\Omega$ là đa giác lồi khép kín).
- **Bước 2:** Tìm tọa độ tất cả các đỉnh của đa giác $\Omega$ bằng cách giải các hệ phương trình bậc nhất hai ẩn của từng cặp đường bờ cắt nhau.
- **Bước 3:** Tính giá trị $F(x; y)$ tại mỗi đỉnh, so sánh để suy ra $\max F$ và $\min F$.

### Dạng 3: Bài toán tối ưu trong sản xuất, kinh doanh (Quy hoạch tuyến tính)
- **Bước 1:** Đặt ẩn $x, y$ và điều kiện $x \ge 0, y \ge 0$ (hoặc nguyên không âm nếu đếm vật thể).
- **Bước 2:** Lập bảng dữ liệu theo các nguồn lực giới hạn (giờ máy, nguyên liệu, ngân sách) để viết hệ bất phương trình ràng buộc và hàm mục tiêu $L(x; y)$.
- **Bước 3:** Giải theo quy trình Dạng 2 và trả lời đúng đơn vị của bài toán.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Tìm giá trị lớn nhất của biểu thức $F(x; y) = 2x + 3y$ với $(x; y)$ thỏa mãn hệ bất phương trình:
$$\begin{cases} x + y \le 5 \\ x + 2y \le 8 \\ x \ge 0 \\ y \ge 0 \end{cases}$$

**Lời giải:**
1. Biểu diễn miền nghiệm của hệ trên mặt phẳng tọa độ $Oxy$ (như Hình 1):
   - Với $x \ge 0, y \ge 0$: giữ lại góc phần tư thứ nhất (kể cả hai trục tọa độ).
   - Đường thẳng $d_1: x + y = 5$ đi qua $(5; 0)$ và $(0; 5)$; thử $O(0; 0)$ thấy $0 + 0 \le 5$ (đúng) nên giữ nửa mặt phẳng chứa $O$.
   - Đường thẳng $d_2: x + 2y = 8$ đi qua $(8; 0)$ và $(0; 4)$; thử $O(0; 0)$ thấy $0 + 0 \le 8$ (đúng) nên giữ nửa mặt phẳng chứa $O$.
   - Miền nghiệm của hệ là tứ giác $OABC$ (kể cả biên).
2. Xác định tọa độ các đỉnh của tứ giác $OABC$:
   - $O(0; 0)$; $A(5; 0)$ (giao của $d_1$ và $Ox$); $C(0; 4)$ (giao của $d_2$ và $Oy$).
   - Đỉnh $B$ là giao điểm của $d_1$ và $d_2$, tọa độ là nghiệm của hệ:
     $$\begin{cases} x + y = 5 \\ x + 2y = 8 \end{cases} \Leftrightarrow \begin{cases} x = 2 \\ y = 3 \end{cases} \Rightarrow B(2; 3).$$
3. Tính $F(x; y) = 2x + 3y$ tại các đỉnh:
   - $F(0; 0) = 0$; $\quad F(5; 0) = 2 \cdot 5 + 3 \cdot 0 = 10$;
   - $F(2; 3) = 2 \cdot 2 + 3 \cdot 3 = 13$; $\quad F(0; 4) = 2 \cdot 0 + 3 \cdot 4 = 12$.
Vậy giá trị lớn nhất của $F(x; y)$ là **$13$**, đạt được tại $(x; y) = (2; 3)$.

### Ví dụ 2 (Vận dụng)
Một phân xưởng sản xuất hai loại sản phẩm I và II trên hai máy $M_1$ và $M_2$. Mỗi tấn sản phẩm loại I cần $2$ giờ trên máy $M_1$ và $1$ giờ trên máy $M_2$, đem lại lợi nhuận $4$ triệu đồng. Mỗi tấn sản phẩm loại II cần $1$ giờ trên máy $M_1$ và $3$ giờ trên máy $M_2$, đem lại lợi nhuận $5$ triệu đồng. Biết mỗi ngày máy $M_1$ làm việc tối đa $10$ giờ, máy $M_2$ làm việc tối đa $15$ giờ. Hỏi mỗi ngày cần sản xuất bao nhiêu tấn mỗi loại để tổng lợi nhuận lớn nhất?

**Lời giải:**
Gọi $x, y$ lần lượt là số tấn sản phẩm loại I và loại II sản xuất trong một ngày ($x \ge 0, y \ge 0$).
- Thời gian sử dụng máy $M_1$: $2x + y \le 10$ (giờ).
- Thời gian sử dụng máy $M_2$: $x + 3y \le 15$ (giờ).
- Tổng lợi nhuận (đơn vị: triệu đồng): $L(x; y) = 4x + 5y$.

Ta có hệ bất phương trình:
$$\begin{cases} 2x + y \le 10 \\ x + 3y \le 15 \\ x \ge 0, \; y \ge 0 \end{cases}$$
Miền nghiệm của hệ là miền tứ giác $OABC$ với các đỉnh:
- $O(0; 0)$; $\quad A(5; 0)$ (giao của $2x + y = 10$ với $y = 0$); $\quad C(0; 5)$ (giao của $x + 3y = 15$ với $x = 0$).
- $B$ là giao của $2x + y = 10$ và $x + 3y = 15$:
  $$\begin{cases} 2x + y = 10 \\ x + 3y = 15 \end{cases} \Leftrightarrow \begin{cases} y = 10 - 2x \\ x + 3(10 - 2x) = 15 \end{cases} \Leftrightarrow \begin{cases} x = 3 \\ y = 4 \end{cases} \Rightarrow B(3; 4).$$
Tính giá trị hàm lợi nhuận $L(x; y) = 4x + 5y$ tại các đỉnh:
- $L(0; 0) = 0$; $\quad L(5; 0) = 20$; $\quad L(0; 5) = 25$; $\quad L(3; 4) = 4 \cdot 3 + 5 \cdot 4 = 32$.

Vậy để tổng lợi nhuận lớn nhất (đạt **$32$ triệu đồng/ngày**), phân xưởng cần sản xuất **$3$ tấn** sản phẩm loại I và **$4$ tấn** sản phẩm loại II.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Nguyên tắc vàng tối ưu tuyến tính:** Nếu miền nghiệm $\Omega$ là đa giác lồi thì $\max F$ và $\min F$ (với $F = ax + by$) **luôn rơi vào đỉnh** của $\Omega$.
>
> **Lỗi sai thường gặp:**
> - Giao nhầm cặp đường thẳng tạo nên đỉnh thực sự của miền $\Omega$ (nhận nhầm giao điểm nằm **ngoài** miền nghiệm, không thỏa mãn một bất phương trình khác trong hệ).
> - Quên điều kiện $x \ge 0, y \ge 0$ trong các bài toán thực tế dẫn đến miền không khép kín.
>
> **Mẹo kiểm tra nhanh:** Sau khi tìm được tọa độ các đỉnh $(x_i; y_i)$, luôn thử thay ngược lại vào **tất cả** các bất phương trình của hệ để chắc chắn đỉnh đó thuộc miền nghiệm trước khi tính $F(x; y)$.

---
[⬅ Quay lại danh mục chương](./README.md)
