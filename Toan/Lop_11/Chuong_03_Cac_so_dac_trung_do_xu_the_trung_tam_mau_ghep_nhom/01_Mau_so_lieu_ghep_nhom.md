# 📌 Chủ Đề: Thu Thập Và Ghép Nhóm Số Liệu, Giá Trị Đại Diện

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương III: Các Số Đặc Trưng Đo Xu Thế Trung Tâm Của Mẫu Số Liệu Ghép Nhóm**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Hiểu được khái niệm mẫu số liệu ghép nhóm, cấu trúc bảng tần số ghép nhóm và ý nghĩa thực tiễn khi cỡ mẫu lớn hoặc dữ liệu liên tục.
- Biết cách chia nhóm, hiệu chỉnh bảng số liệu rời rạc về dạng nửa khoảng liên tiếp và lập bảng tần số ghép nhóm đúng quy chuẩn.
- Tính được giá trị đại diện, tần số, tần suất (tần số tương đối) và tần số tích lũy của từng nhóm.
- Đọc, phân tích và biểu diễn trực quan được mẫu số liệu ghép nhóm thông qua biểu đồ tần số ghép nhóm.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Khái niệm mẫu số liệu ghép nhóm
- **Mẫu số liệu ghép nhóm** là mẫu số liệu được phân chia thành các nhóm theo những khoảng giá trị liên tiếp để thuận tiện cho việc thống kê, lưu trữ và tính toán các số đặc trưng.
- Mỗi nhóm thường biểu diễn dưới dạng **nửa khoảng** $[a_i; a_{i+1})$ (nhóm đầu là $[a_1; a_2)$, nhóm cuối có thể viết $[a_k; a_{k+1})$ hoặc $[a_k; a_{k+1}]$ để bao hàm giá trị lớn nhất).
- Trong đó: $a_i$ là **đầu mút trái**, $a_{i+1}$ là **đầu mút phải**, và $l_i = a_{i+1} - a_i$ là **độ dài của nhóm** thứ $i$.

### 2. Quy tắc ghép nhóm số liệu
Khi chia một mẫu số liệu thành $k$ nhóm, cần đảm bảo:
1. **Không bỏ sót và không chồng chéo:** Mọi số liệu trong mẫu đều thuộc đúng một nhóm duy nhất.
2. **Số lượng nhóm hợp lí:** Thường chọn từ $5$ đến $10$ nhóm (tránh quá ít làm mất thông tin hoặc quá nhiều gây rườm rà).
3. **Độ dài nhóm đồng đều:** Nên chọn các nhóm có độ dài bằng nhau và đầu mút là các số đẹp, dễ đọc (trừ trường hợp đặc biệt ở hai đầu).

### 3. Hiệu chỉnh mẫu số liệu rời rạc
- Trong thực tế, nhiều bảng thống kê ghi các khoảng đóng rời rạc dạng $[u_1; v_1], [u_2; v_2], \dots$ (ví dụ: $[10; 19], [20; 29], \dots$ với số liệu nguyên).
- Nếu khoảng cách giữa hai nhóm kề nhau là $d = u_{i+1} - v_i > 0$, ta **hiệu chỉnh** về dạng nửa khoảng liên tiếp bằng cách mở rộng hai đầu mỗi khoảng thêm $\frac{d}{2}$:
  $$[u_i; v_i] \longrightarrow \left[u_i - \frac{d}{2};\, v_i + \frac{d}{2}\right)$$
- Khi $d = 1$ (số liệu nguyên), ta trừ $0{,}5$ ở đầu mút trái và cộng $0{,}5$ ở đầu mút phải.

### 4. Giá trị đại diện và các đại lượng đi kèm

| Đại lượng | Kí hiệu | Ý nghĩa |
| :--- | :---: | :--- |
| **Giá trị đại diện** | $c_i$ | Trung điểm của nhóm $[a_i; a_{i+1})$, đại diện cho mọi số liệu nằm trong nhóm đó |
| **Tần số của nhóm** | $m_i$ (hoặc $n_i$) | Số lượng giá trị của mẫu nằm trong nhóm thứ $i$ |
| **Cỡ mẫu** | $n$ | Tổng số phần tử của mẫu số liệu |
| **Tần số tích lũy** | $cf_i$ | Tổng tần số của các nhóm từ nhóm $1$ đến nhóm thứ $i$ |
| **Tần suất (tần số tương đối)** | $f_i$ | Tỉ lệ giữa tần số nhóm thứ $i$ và cỡ mẫu $n$ |

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Tên công thức | Biểu thức toán học | Giải thích kí hiệu |
| :--- | :---: | :--- |
| **Độ dài nhóm thứ $i$** | $$l_i = a_{i+1} - a_i$$ | $a_i, a_{i+1}$: đầu mút trái, phải của nhóm thứ $i$ |
| **Giá trị đại diện** | $$c_i = \frac{a_i + a_{i+1}}{2}$$ | Trung bình cộng hai đầu mút nhóm $[a_i; a_{i+1})$ |
| **Cỡ mẫu** | $$n = m_1 + m_2 + \dots + m_k = \sum_{i=1}^k m_i$$ | $k$: số nhóm; $m_i$: tần số nhóm $i$ |
| **Tần số tích lũy** | $$cf_i = m_1 + m_2 + \dots + m_i$$ | Với $cf_0 = 0$ và $cf_k = n$ |
| **Tần suất nhóm $i$** | $$f_i = \frac{m_i}{n} \quad \text{hoặc} \quad f_i(\%) = \frac{m_i}{n} \cdot 100\%$$ | Tổng các tần suất luôn thỏa mãn $\sum_{i=1}^k f_i = 1$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Mẫu số liệu thô (rời rạc / liên tục)"] --> B{"Kiểm tra dạng khoảng"}
    B -->|"Đã liên tục [a_i; a_i+1)"| D["Xác định m_i, n, l_i"]
    B -->|"Rời rạc [u_i; v_i] có khoảng hở d"| C["Hiệu chỉnh: [u_i - d/2; v_i + d/2)"]
    C --> D
    D --> E["Tính giá trị đại diện c_i = (a_i + a_i+1)/2"]
    D --> F["Tính tần số tích lũy cf_i và tần suất f_i"]
    E --> G["Cơ sở tính số trung bình, trung vị, tứ phân vị, mốt"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="10" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="26" fill="#f8fafc" font-size="14" font-weight="bold" text-anchor="middle">BIỂU ĐỒ TẦN SỐ GHÉP NHÓM &amp; GIÁ TRỊ ĐẠI DIỆN c_i</text>
  <line x1="65" y1="225" x2="500" y2="225" stroke="#94a3b8" stroke-width="2"/>
  <line x1="65" y1="45" x2="65" y2="225" stroke="#94a3b8" stroke-width="2"/>
  <text x="45" y="45" fill="#94a3b8" font-size="12" text-anchor="end">m_i</text>
  <text x="515" y="229" fill="#94a3b8" font-size="12">x</text>
  <line x1="65" y1="185" x2="480" y2="185" stroke="#1e293b" stroke-dasharray="4,4"/>
  <text x="58" y="189" fill="#94a3b8" font-size="11" text-anchor="end">4</text>
  <line x1="65" y1="125" x2="480" y2="125" stroke="#1e293b" stroke-dasharray="4,4"/>
  <text x="58" y="129" fill="#94a3b8" font-size="11" text-anchor="end">10</text>
  <line x1="65" y1="65" x2="480" y2="65" stroke="#1e293b" stroke-dasharray="4,4"/>
  <text x="58" y="69" fill="#94a3b8" font-size="11" text-anchor="end">16</text>
  <rect x="80" y="185" width="76" height="40" fill="#38bdf8" fill-opacity="0.35" stroke="#38bdf8" stroke-width="2"/>
  <rect x="156" y="125" width="76" height="100" fill="#38bdf8" fill-opacity="0.45" stroke="#38bdf8" stroke-width="2"/>
  <rect x="232" y="65" width="76" height="160" fill="#22c55e" fill-opacity="0.45" stroke="#22c55e" stroke-width="2"/>
  <rect x="308" y="145" width="76" height="80" fill="#38bdf8" fill-opacity="0.45" stroke="#38bdf8" stroke-width="2"/>
  <rect x="384" y="205" width="76" height="20" fill="#38bdf8" fill-opacity="0.35" stroke="#38bdf8" stroke-width="2"/>
  <circle cx="118" cy="225" r="4" fill="#f59e0b"/><circle cx="194" cy="225" r="4" fill="#f59e0b"/><circle cx="270" cy="225" r="4" fill="#f59e0b"/><circle cx="346" cy="225" r="4" fill="#f59e0b"/><circle cx="422" cy="225" r="4" fill="#f59e0b"/>
  <text x="80" y="242" fill="#cbd5e1" font-size="11" text-anchor="middle">0</text><text x="156" y="242" fill="#cbd5e1" font-size="11" text-anchor="middle">30</text><text x="232" y="242" fill="#cbd5e1" font-size="11" text-anchor="middle">60</text><text x="308" y="242" fill="#cbd5e1" font-size="11" text-anchor="middle">90</text><text x="384" y="242" fill="#cbd5e1" font-size="11" text-anchor="middle">120</text><text x="460" y="242" fill="#cbd5e1" font-size="11" text-anchor="middle">150</text>
  <text x="118" y="262" fill="#f59e0b" font-size="11" text-anchor="middle">c_1=15</text><text x="194" y="262" fill="#f59e0b" font-size="11" text-anchor="middle">c_2=45</text><text x="270" y="262" fill="#f59e0b" font-size="11" text-anchor="middle">c_3=75</text><text x="346" y="262" fill="#f59e0b" font-size="11" text-anchor="middle">c_4=105</text><text x="422" y="262" fill="#f59e0b" font-size="11" text-anchor="middle">c_5=135</text>
  <text x="118" y="178" fill="#f8fafc" font-size="12" font-weight="bold" text-anchor="middle">4</text><text x="194" y="118" fill="#f8fafc" font-size="12" font-weight="bold" text-anchor="middle">10</text><text x="270" y="58" fill="#22c55e" font-size="12" font-weight="bold" text-anchor="middle">16</text><text x="346" y="138" fill="#f8fafc" font-size="12" font-weight="bold" text-anchor="middle">8</text><text x="422" y="198" fill="#f8fafc" font-size="12" font-weight="bold" text-anchor="middle">2</text>
  <line x1="232" y1="88" x2="308" y2="88" stroke="#ef4444" stroke-width="1.5"/>
  <text x="270" y="83" fill="#ef4444" font-size="11" text-anchor="middle">l = 30</text>
</svg>
<br><em>Hình 1: Biểu đồ tần số ghép nhóm minh họa độ dài nhóm l và các giá trị đại diện c_i.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Lập bảng tần số ghép nhóm từ dãy số liệu thô
- **Bước 1:** Tìm giá trị nhỏ nhất ($x_{\min}$) và lớn nhất ($x_{\max}$), tính khoảng biến thiên $R = x_{\max} - x_{\min}$.
- **Bước 2:** Chọn số nhóm $k$ (theo đề bài hoặc chọn $k \in [5; 10]$) và độ dài nhóm $l > \frac{R}{k}$ sao cho $l$ là số tròn đẹp.
- **Bước 3:** Chọn đầu mút trái $a_1 \le x_{\min}$, thiết lập các nửa khoảng $[a_1; a_1+l), [a_1+l; a_1+2l), \dots$ và đếm chính xác tần số $m_i$ (kiểm tra lại $\sum m_i = n$).

### Dạng 2: Hiệu chỉnh bảng số liệu và tính giá trị đại diện, tần suất, tần số tích lũy
- **Bước 1:** Kiểm tra tính liên tục của các đầu mút. Nếu bảng ở dạng rời rạc $[u_i; v_i]$ có khoảng hở $d = u_{i+1} - v_i$, tiến hành hiệu chỉnh thành $[u_i - \frac{d}{2}; v_i + \frac{d}{2})$.
- **Bước 2:** Áp dụng công thức $c_i = \frac{a_i + a_{i+1}}{2}$, $cf_i = \sum_{j=1}^i m_j$ và $f_i = \frac{m_i}{n}$ để hoàn thiện bảng phân bố.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Thời gian tự học mỗi ngày (đơn vị: phút) của $40$ học sinh lớp 11A được thống kê trong bảng sau:

| Thời gian (phút) | $[0; 30)$ | $[30; 60)$ | $[60; 90)$ | $[90; 120)$ | $[120; 150)$ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Số học sinh ($m_i$)** | $4$ | $10$ | $16$ | $8$ | $2$ |

a) Xác định độ dài mỗi nhóm và giá trị đại diện của từng nhóm.  
b) Lập bảng tần số tích lũy và tính tỉ lệ phần trăm học sinh tự học từ $60$ phút mỗi ngày trở lên.

**Lời giải chi tiết:**
- **a)** Độ dài của mỗi nhóm đều bằng nhau: $l = 30 - 0 = 30\text{ (phút)}$.
  Giá trị đại diện $c_i = \frac{a_i + a_{i+1}}{2}$ của $5$ nhóm lần lượt là:
  $$c_1 = \frac{0 + 30}{2} = 15;\quad c_2 = 45;\quad c_3 = 75;\quad c_4 = 105;\quad c_5 = 135\text{ (phút)}$$
- **b)** Cỡ mẫu $n = 4 + 10 + 16 + 8 + 2 = 40$. Tần số tích lũy các nhóm:
  $$cf_1 = 4;\quad cf_2 = 14;\quad cf_3 = 30;\quad cf_4 = 38;\quad cf_5 = 40$$
  Số học sinh tự học từ $60$ phút trở lên thuộc $3$ nhóm $[60; 90)$, $[90; 120)$, $[120; 150)$ là:
  $$16 + 8 + 2 = 26\text{ (học sinh)}$$
  Tỉ lệ phần trăm cần tìm là: $\frac{26}{40} \cdot 100\% = 65\%$.

### Ví dụ 2 (Vận dụng)
Một cửa hàng thống kê số ly cà phê bán được mỗi ngày trong $30$ ngày bằng bảng khoảng số nguyên như sau:

| Số ly cà phê | $[10; 19]$ | $[20; 29]$ | $[30; 39]$ | $[40; 49]$ | $[50; 59]$ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Số ngày ($m_i$)** | $3$ | $7$ | $12$ | $6$ | $2$ |

a) Hiệu chỉnh bảng trên thành mẫu số liệu ghép nhóm liên tục dạng $[a_i; a_{i+1})$.  
b) Xác định độ dài nhóm mới, giá trị đại diện của mỗi nhóm và tỉ lệ những ngày cửa hàng bán dưới $30$ ly.

**Lời giải chi tiết:**
- **a)** Khoảng cách giữa hai nhóm liên tiếp là $d = 20 - 19 = 1 \Rightarrow \frac{d}{2} = 0{,}5$.
  Ta trừ $0{,}5$ vào đầu mút trái và cộng $0{,}5$ vào đầu mút phải để được bảng hiệu chỉnh:

| Nhóm hiệu chỉnh | $[9{,}5; 19{,}5)$ | $[19{,}5; 29{,}5)$ | $[29{,}5; 39{,}5)$ | $[39{,}5; 49{,}5)$ | $[49{,}5; 59{,}5)$ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Số ngày ($m_i$)** | $3$ | $7$ | $12$ | $6$ | $2$ |
| **Giá trị đại diện ($c_i$)** | $14{,}5$ | $24{,}5$ | $34{,}5$ | $44{,}5$ | $54{,}5$ |

- **b)** Sau khi hiệu chỉnh, độ dài mỗi nhóm là $l = 19{,}5 - 9{,}5 = 10$ (nếu không hiệu chỉnh dễ nhầm thành $19 - 10 = 9$).
  Tổng số ngày bán dưới $30$ ly (tức thuộc $2$ nhóm đầu) là $3 + 7 = 10$ ngày.
  Tỉ lệ phần trăm số ngày bán dưới $30$ ly là: $\frac{10}{30} \cdot 100\% \approx 33{,}33\%$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Ghi nhớ vàng khi xử lí mẫu số liệu ghép nhóm:**
> - **Nửa khoảng chuẩn:** $x \in [a_i; a_{i+1}) \iff a_i \le x < a_{i+1}$ (giá trị bằng đầu mút phải thuộc về nhóm kế tiếp).
> - **Giá trị đại diện:** $c_i = \frac{a_i + a_{i+1}}{2}$, luôn là trung điểm của nhóm và mang cùng đơn vị với số liệu gốc.
> - **Lỗi sai thường gặp:** Quên hiệu chỉnh khoảng rời rạc $[u_i; v_i]$ trước khi tính độ dài nhóm $l_i$ hoặc các số đặc trưng (nhất là trung vị, tứ phân vị, mốt ở bài học sau).
> - **Mẹo kiểm tra nhanh:** Cộng tất cả tần số $m_i$ phải khớp đúng cỡ mẫu $n$; tần số tích lũy cuối $cf_k$ luôn bằng $n$.

---
[⬅ Quay lại danh mục chương](./README.md)
