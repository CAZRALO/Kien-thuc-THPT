# 📌 Chủ Đề: Số Trung Bình, Trung Vị, Tứ Phân Vị, Mốt Của Mẫu Ghép Nhóm

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương III: Các Số Đặc Trưng Đo Xu Thế Trung Tâm Của Mẫu Số Liệu Ghép Nhóm**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Tính được số trung bình cộng, trung vị, các tứ phân vị ($Q_1, Q_2, Q_3$) và mốt của mẫu số liệu ghép nhóm.
- Hiểu rõ bản chất và ý nghĩa của từng số đặc trưng đo xu thế trung tâm trong phân tích dữ liệu thực tế.
- Biết lựa chọn số đặc trưng đại diện phù hợp khi mẫu số liệu có hoặc không có giá trị bất thường (ngoại lệ).
- Xử lí thành thạo các bài toán tổng hợp, bao gồm cả trường hợp bảng số liệu cần hiệu chỉnh trước khi áp dụng công thức.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Số trung bình cộng ($\overline{x}$)
- Là ước lượng cho số trung bình của mẫu số liệu gốc bằng cách thay mỗi số liệu trong nhóm $[a_i; a_{i+1})$ bởi **giá trị đại diện** $c_i = \frac{a_i + a_{i+1}}{2}$.
- **Ý nghĩa:** Phản ánh mức độ trung tâm chung của dữ liệu; dùng hiệu quả khi phân bố đối xứng hoặc không có giá trị quá lớn/quá nhỏ bất thường.

### 2. Trung vị ($M_e$)
- Là giá trị chia mẫu số liệu đã sắp xếp thành hai phần có số lượng phần tử bằng nhau ($50\%$ số liệu nhỏ hơn hoặc bằng $M_e$ và $50\%$ lớn hơn hoặc bằng $M_e$).
- **Nhóm chứa trung vị:** Là nhóm đầu tiên $[a_p; a_{p+1})$ có tần số tích lũy thỏa mãn $cf_p \ge \frac{n}{2}$.
- **Ý nghĩa:** Không bị ảnh hưởng bởi các giá trị ngoại lệ, rất hữu ích khi phân bố bị lệch (thu nhập, giá nhà, thời gian chờ...).

### 3. Tứ phân vị ($Q_1, Q_2, Q_3$)
- Gồm $3$ giá trị chia mẫu số liệu đã sắp xếp thành $4$ phần có số lượng phần tử bằng nhau (mỗi phần chiếm $25\%$ cỡ mẫu):
  + **Tứ phân vị thứ nhất ($Q_1$):** Nhóm đầu tiên có $cf_p \ge \frac{n}{4}$. Khoảng $25\%$ số liệu $\le Q_1$.
  + **Tứ phân vị thứ hai ($Q_2$):** Trùng với trung vị $M_e$ ($cf_p \ge \frac{n}{2}$).
  + **Tứ phân vị thứ ba ($Q_3$):** Nhóm đầu tiên có $cf_q \ge \frac{3n}{4}$. Khoảng $75\%$ số liệu $\le Q_3$.

### 4. Mốt ($M_o$)
- Là giá trị có khả năng xuất hiện nhiều nhất (tập trung đông nhất) trong mẫu số liệu.
- **Nhóm chứa mốt:** Là nhóm $[a_j; a_{j+1})$ có tần số $m_j$ lớn nhất (khi độ dài các nhóm bằng nhau).
- **Ý nghĩa:** Dùng để xác định xu hướng phổ biến nhất (cỡ giày bán chạy nhất, khung giờ đông khách nhất...).

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

Giả sử mẫu ghép nhóm có cỡ mẫu $n = \sum_{i=1}^k m_i$, các nhóm liên tiếp dạng $[a_i; a_{i+1})$ với tần số tích lũy $cf_i = m_1 + \dots + m_i$ ($cf_0 = 0$).

| Số đặc trưng | Công thức tính | Điều kiện & Kí hiệu |
| :--- | :---: | :--- |
| **Số trung bình** | $$\overline{x} = \frac{m_1 c_1 + m_2 c_2 + \dots + m_k c_k}{n}$$ | $c_i = \frac{a_i + a_{i+1}}{2}$ là giá trị đại diện nhóm $i$ |
| **Trung vị** | $$M_e = a_p + \frac{\frac{n}{2} - cf_{p-1}}{m_p} \cdot (a_{p+1} - a_p)$$ | $[a_p; a_{p+1})$ là nhóm đầu tiên có $cf_p \ge \frac{n}{2}$ |
| **Tứ phân vị $Q_1$** | $$Q_1 = a_p + \frac{\frac{n}{4} - cf_{p-1}}{m_p} \cdot (a_{p+1} - a_p)$$ | $[a_p; a_{p+1})$ là nhóm đầu tiên có $cf_p \ge \frac{n}{4}$ |
| **Tứ phân vị $Q_3$** | $$Q_3 = a_q + \frac{\frac{3n}{4} - cf_{q-1}}{m_q} \cdot (a_{q+1} - a_q)$$ | $[a_q; a_{q+1})$ là nhóm đầu tiên có $cf_q \ge \frac{3n}{4}$ |
| **Mốt** | $$M_o = a_j + \frac{m_j - m_{j-1}}{(m_j - m_{j-1}) + (m_j - m_{j+1})} \cdot (a_{j+1} - a_j)$$ | $[a_j; a_{j+1})$ có $m_j$ lớn nhất; quy ước $m_0 = 0, m_{k+1} = 0$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart LR
    A["Bảng tần số ghép nhóm"] --> B["Số trung bình: dùng c_i và m_i"]
    A --> C["Tứ phân vị & Trung vị: dùng tần số tích lũy cf_i"]
    C --> C1["Q_1: cf_p ≥ n/4"]
    C --> C2["M_e = Q_2: cf_p ≥ n/2"]
    C --> C3["Q_3: cf_q ≥ 3n/4"]
    A --> D["Mốt M_o: chọn nhóm có m_j lớn nhất"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="10" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="26" fill="#f8fafc" font-size="14" font-weight="bold" text-anchor="middle">MINH HỌA TỨ PHÂN VỊ (Q_1, M_e, Q_3) &amp; MỐT (M_o)</text>
  <!-- Histogram bars for Example 2: 6, 14, 16, 10, 4 (scale: 1 unit = 9px) -->
  <line x1="65" y1="205" x2="485" y2="205" stroke="#94a3b8" stroke-width="2"/>
  <line x1="65" y1="45" x2="65" y2="205" stroke="#94a3b8" stroke-width="2"/>
  <rect x="85" y="151" width="76" height="54" fill="#38bdf8" fill-opacity="0.35" stroke="#38bdf8" stroke-width="1.5"/>
  <rect x="161" y="79" width="76" height="126" fill="#38bdf8" fill-opacity="0.4" stroke="#38bdf8" stroke-width="1.5"/>
  <rect x="237" y="61" width="76" height="144" fill="#22c55e" fill-opacity="0.45" stroke="#22c55e" stroke-width="2"/>
  <rect x="313" y="115" width="76" height="90" fill="#38bdf8" fill-opacity="0.4" stroke="#38bdf8" stroke-width="1.5"/>
  <rect x="389" y="169" width="76" height="36" fill="#38bdf8" fill-opacity="0.35" stroke="#38bdf8" stroke-width="1.5"/>
  <!-- Frequency labels -->
  <text x="123" y="144" fill="#cbd5e1" font-size="11" text-anchor="middle">6</text>
  <text x="199" y="72" fill="#cbd5e1" font-size="11" text-anchor="middle">14</text>
  <text x="275" y="54" fill="#22c55e" font-size="12" font-weight="bold" text-anchor="middle">16 (Nhóm M_o)</text>
  <text x="351" y="108" fill="#cbd5e1" font-size="11" text-anchor="middle">10</text>
  <text x="427" y="162" fill="#cbd5e1" font-size="11" text-anchor="middle">4</text>
  <!-- Quartile & Mode markers on number line -->
  <line x1="85" y1="245" x2="465" y2="245" stroke="#64748b" stroke-width="3"/>
  <!-- Q1=17.32 -> 161 + (2.32/5)*76 = 196 -->
  <circle cx="196" cy="245" r="5" fill="#f59e0b"/>
  <text x="196" y="266" fill="#f59e0b" font-size="11" font-weight="bold" text-anchor="middle">Q_1 (25%)</text>
  <!-- Me=21.56 -> 237 + (1.56/5)*76 = 261 -->
  <circle cx="261" cy="245" r="5" fill="#ef4444"/>
  <text x="261" y="233" fill="#ef4444" font-size="11" font-weight="bold" text-anchor="middle">M_e=Q_2</text>
  <!-- Q3=25.75 -> 313 + (0.75/5)*76 = 324 -->
  <circle cx="324" cy="245" r="5" fill="#f59e0b"/>
  <text x="324" y="266" fill="#f59e0b" font-size="11" font-weight="bold" text-anchor="middle">Q_3 (75%)</text>
  <!-- X boundaries -->
  <text x="85" y="220" fill="#94a3b8" font-size="11" text-anchor="middle">10</text>
  <text x="161" y="220" fill="#94a3b8" font-size="11" text-anchor="middle">15</text>
  <text x="237" y="220" fill="#94a3b8" font-size="11" text-anchor="middle">20</text>
  <text x="313" y="220" fill="#94a3b8" font-size="11" text-anchor="middle">25</text>
  <text x="389" y="220" fill="#94a3b8" font-size="11" text-anchor="middle">30</text>
  <text x="465" y="220" fill="#94a3b8" font-size="11" text-anchor="middle">35</text>
</svg>
<br><em>Hình 1: Phân bố tần số và vị trí các tứ phân vị Q_1, M_e, Q_3 chia mẫu thành 4 phần bằng nhau.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính số trung bình ($\overline{x}$) và mốt ($M_o$)
- **Bước 1:** Kiểm tra và hiệu chỉnh đầu mút nhóm (nếu bảng rời rạc). Tính giá trị đại diện $c_i$ từng nhóm và cỡ mẫu $n$.
- **Bước 2:** Tính $\overline{x} = \frac{1}{n}\sum m_i c_i$.
- **Bước 3:** Xác định nhóm có tần số $m_j$ lớn nhất, lấy các đại lượng $a_j, m_j, m_{j-1}, m_{j+1}, (a_{j+1} - a_j)$ thay vào công thức tính $M_o$.

### Dạng 2: Tìm trung vị ($M_e$) và tứ phân vị ($Q_1, Q_2, Q_3$)
- **Bước 1:** Lập thêm hàng **tần số tích lũy** $cf_i$ ngay dưới hàng tần số.
- **Bước 2:** Tính các ngưỡng vị trí $N_1 = \frac{n}{4}$, $N_2 = \frac{n}{2}$, $N_3 = \frac{3n}{4}$.
- **Bước 3:** Với mỗi ngưỡng $N_r$, tìm nhóm đầu tiên có $cf \ge N_r$, xác định đầu mút trái $a$, độ dài nhóm $l$, tần số tích lũy nhóm liền trước $cf_{\text{trước}}$ và tần số nhóm hiện tại $m$ để thế vào công thức nội suy tuyến tính.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Kết quả kiểm tra môn Toán của $40$ học sinh lớp 11B được cho trong bảng tần số ghép nhóm sau:

| Điểm số | $[2; 4)$ | $[4; 6)$ | $[6; 8)$ | $[8; 10]$ |
| :--- | :---: | :---: | :---: | :---: |
| **Số học sinh ($m_i$)** | $3$ | $9$ | $18$ | $10$ |

Hãy tính số trung bình cộng $\overline{x}$ và mốt $M_o$ của mẫu số liệu trên (làm tròn kết quả đến hàng phần trăm).

**Lời giải chi tiết:**
- **Tính số trung bình $\overline{x}$:**
  Cỡ mẫu $n = 3 + 9 + 18 + 10 = 40$.
  Giá trị đại diện của các nhóm lần lượt là: $c_1 = 3;\, c_2 = 5;\, c_3 = 7;\, c_4 = 9$.
  $$\overline{x} = \frac{3\cdot 3 + 9\cdot 5 + 18\cdot 7 + 10\cdot 9}{40} = \frac{9 + 45 + 126 + 90}{40} = \frac{270}{40} = 6{,}75$$
- **Tính mốt $M_o$:**
  Nhóm có tần số lớn nhất là $[6; 8)$ với $m_3 = 18$, $m_2 = 9$, $m_4 = 10$, $a_3 = 6$ và độ dài nhóm $a_4 - a_3 = 2$.
  $$M_o = 6 + \frac{18 - 9}{(18 - 9) + (18 - 10)} \cdot 2 = 6 + \frac{9}{9 + 8} \cdot 2 = 6 + \frac{18}{17} = \frac{120}{17} \approx 7{,}06$$

### Ví dụ 2 (Vận dụng)
Thời gian hoàn thành một bài thực hành Hóa học (đơn vị: phút) của $50$ học sinh được ghi lại như sau:

| Thời gian (phút) | $[10; 15)$ | $[15; 20)$ | $[20; 25)$ | $[25; 30)$ | $[30; 35)$ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Số học sinh ($m_i$)** | $6$ | $14$ | $16$ | $10$ | $4$ |

Tìm trung vị $M_e$ và các tứ phân vị $Q_1, Q_2, Q_3$ của mẫu số liệu (làm tròn đến hàng phần trăm), đồng thời nêu ý nghĩa của $Q_1$ và $Q_3$.

**Lời giải chi tiết:**
- Lập bảng tần số tích lũy (cỡ mẫu $n = 50$, độ dài mỗi nhóm $l = 5$):
  $$cf_1 = 6;\quad cf_2 = 20;\quad cf_3 = 36;\quad cf_4 = 46;\quad cf_5 = 50$$
- **Tìm $Q_1$:** Ta có $\frac{n}{4} = \frac{50}{4} = 12{,}5$. Vì $cf_1 = 6 < 12{,}5 \le 20 = cf_2$ nên nhóm chứa $Q_1$ là $[15; 20)$:
  $$Q_1 = 15 + \frac{12{,}5 - 6}{14} \cdot 5 = 15 + \frac{32{,}5}{14} = \frac{485}{28} \approx 17{,}32\text{ (phút)}$$
- **Tìm $M_e = Q_2$:** Ta có $\frac{n}{2} = 25$. Vì $cf_2 = 20 < 25 \le 36 = cf_3$ nên nhóm chứa $M_e$ là $[20; 25)$:
  $$M_e = Q_2 = 20 + \frac{25 - 20}{16} \cdot 5 = 20 + \frac{25}{16} = 21{,}5625 \approx 21{,}56\text{ (phút)}$$
- **Tìm $Q_3$:** Ta có $\frac{3n}{4} = \frac{150}{4} = 37{,}5$. Vì $cf_3 = 36 < 37{,}5 \le 46 = cf_4$ nên nhóm chứa $Q_3$ là $[25; 30)$:
  $$Q_3 = 25 + \frac{37{,}5 - 36}{10} \cdot 5 = 25 + 0{,}75 = 25{,}75\text{ (phút)}$$
- **Ý nghĩa:** Khoảng $25\%$ học sinh hoàn thành bài thực hành không quá $17{,}32$ phút; khoảng $50\%$ học sinh ở mức trung tâm hoàn thành trong khoảng từ $17{,}32$ phút đến $25{,}75$ phút; và $25\%$ học sinh cần từ $25{,}75$ phút trở lên.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo ghi nhớ và tránh bẫy trắc nghiệm:**
> - **Kiểm tra biên kết quả:** Giá trị tính ra ($Q_1, M_e, Q_3, M_o$) **bắt buộc phải nằm trong khoảng** $[a_p; a_{p+1})$ tương ứng; riêng $\overline{x}$ luôn nằm giữa $c_1$ và $c_k$.
> - **Nhớ hiệu chỉnh trước khi tính:** Nếu đề cho khoảng đóng rời rạc (ví dụ $[10; 14], [15; 19]$), **phải hiệu chỉnh** thành $[9{,}5; 14{,}5), [14{,}5; 19{,}5)$ rồi mới thay $a_p$ và $l_p$ vào công thức $M_e, Q_1, Q_3, M_o$.
> - **Mốt ở nhóm đầu hoặc cuối:** Nếu $m_1$ lớn nhất thì lấy $m_0 = 0$; nếu $m_k$ lớn nhất thì lấy $m_{k+1} = 0$.
> - **Chọn đại diện tối ưu:** Mẫu đối xứng $\rightarrow$ dùng $\overline{x}$; mẫu lệch nhiều hoặc có giá trị ngoại lệ $\rightarrow$ dùng $M_e$; cần tìm xu hướng phổ biến $\rightarrow$ dùng $M_o$.

---
[⬅ Quay lại danh mục chương](./README.md)
