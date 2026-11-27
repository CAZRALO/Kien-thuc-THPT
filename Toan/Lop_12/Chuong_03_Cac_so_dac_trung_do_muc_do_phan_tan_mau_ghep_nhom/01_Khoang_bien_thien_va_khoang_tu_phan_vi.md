# 📌 Chủ Đề: Khoảng Biến Thiên $R$ và Khoảng Tứ Phân Vị $\Delta_Q$

> **Chương trình:** Toán Học 12 (GDPT 2018)  
> **Chương III: Các Số Đặc Trưng Đo Mức Độ Phân Tán Mẫu Số Liệu Ghép Nhóm**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Hiểu định nghĩa và ý nghĩa thống kê của khoảng biến thiên $R$ và khoảng tứ phân vị $\Delta_Q$ đối với mẫu số liệu ghép nhóm.
- Tính thành thạo các tứ phân vị $Q_1, Q_2, Q_3$, khoảng biến thiên $R$ và khoảng tứ phân vị $\Delta_Q$ từ bảng tần số ghép nhóm.
- Biết cách hiệu chỉnh các khoảng rời rạc thành khoảng liên tiếp khi lập hoặc đọc bảng số liệu ghép nhóm.
- Vận dụng $\Delta_Q$ để đánh giá mức độ phân tán của nửa giữa mẫu số liệu và nhận biết giá trị ngoại lệ (giá trị bất thường).

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Mẫu số liệu ghép nhóm chuẩn hóa
Cho mẫu số liệu ghép nhóm gồm $k$ nhóm liên tiếp có dạng $[a_1; a_2), [a_2; a_3), \dots, [a_k; a_{k+1})$ với tần số tương ứng $n_1, n_2, \dots, n_k$ ($n_1 > 0, n_k > 0$) và cỡ mẫu $n = n_1 + n_2 + \dots + n_k$.  
Nếu bảng số liệu ban đầu cho các khoảng rời rạc dạng $[u_i; v_i]$ (ví dụ $[10; 19], [20; 29]$), ta hiệu chỉnh bằng cách trừ $0{,}5$ ở đầu mút trái và cộng $0{,}5$ ở đầu mút phải để thu được các nhóm liên tiếp $[9{,}5; 19{,}5), [19{,}5; 29{,}5)$.

### 2. Khoảng biến thiên ($R$)
- **Định nghĩa:** Khoảng biến thiên của mẫu số liệu ghép nhóm là hiệu số giữa đầu mút phải của nhóm cuối cùng và đầu mút trái của nhóm đầu tiên có chứa số liệu.
- **Đặc điểm và ý nghĩa:**
  - Khoảng biến thiên $R$ xấp xỉ cho khoảng biến thiên của mẫu số liệu gốc.
  - $R$ càng lớn thì mẫu số liệu càng phân tán; $R$ càng nhỏ thì số liệu càng tập trung.
  - **Hạn chế:** $R$ chỉ phụ thuộc vào hai đầu mút ngoài cùng nên rất nhạy cảm với các giá trị bất thường (ngoại lệ).

### 3. Khoảng tứ phân vị ($\Delta_Q$)
- **Định nghĩa:** Tứ phân vị $Q_1, Q_2, Q_3$ chia mẫu số liệu đã sắp xếp theo thứ tự không giảm thành $4$ phần có số lượng phần tử bằng nhau. Khoảng tứ phân vị $\Delta_Q$ là hiệu số giữa tứ phân vị thứ ba $Q_3$ và tứ phân vị thứ nhất $Q_1$.
- **So sánh nhanh $R$ và $\Delta_Q$:**

| Tiêu chí | Khoảng biến thiên ($R$) | Khoảng tứ phân vị ($\Delta_Q$) |
| :--- | :--- | :--- |
| **Phạm vi phản ánh** | Toàn bộ dải giá trị từ nhóm đầu đến nhóm cuối | $50\%$ số liệu nằm ở chính giữa mẫu |
| **Ảnh hưởng bởi ngoại lệ** | Bị ảnh hưởng mạnh bởi giá trị quá lớn/quá nhỏ | **Không bị ảnh hưởng** bởi giá trị ngoại lệ |
| **Độ tin cậy đánh giá** | Thô, chỉ dùng để ước lượng nhanh độ rộng | Ổn định, phản ánh tốt độ phân tán phần lõi |

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Đại lượng | Công thức | Giải thích kí hiệu |
| :--- | :--- | :--- |
| **Khoảng biến thiên** | $$R = a_{k+1} - a_1$$ | $a_1$: đầu mút trái nhóm đầu có tần số $n_1 > 0$; $a_{k+1}$: đầu mút phải nhóm cuối có tần số $n_k > 0$. |
| **Tứ phân vị thứ nhất** | $$Q_1 = a_p + \frac{\frac{n}{4} - cf_{p-1}}{n_p}\cdot (a_{p+1} - a_p)$$ | $[a_p; a_{p+1})$ là nhóm đầu tiên có tần số tích lũy $cf_p \ge \frac{n}{4}$; $cf_{p-1} = n_1 + \dots + n_{p-1}$ (quy ước $cf_0 = 0$). |
| **Tứ phân vị thứ ba** | $$Q_3 = a_q + \frac{\frac{3n}{4} - cf_{q-1}}{n_q}\cdot (a_{q+1} - a_q)$$ | $[a_q; a_{q+1})$ là nhóm đầu tiên có tần số tích lũy $cf_q \ge \frac{3n}{4}$; $cf_{q-1} = n_1 + \dots + n_{q-1}$. |
| **Khoảng tứ phân vị** | $$\Delta_Q = Q_3 - Q_1$$ | Đo độ rộng vùng chứa $50\%$ dữ liệu ở chính giữa mẫu. |
| **Ngưỡng giá trị ngoại lệ** | $$x < Q_1 - 1{,}5\Delta_Q \quad \text{hoặc} \quad x > Q_3 + 1{,}5\Delta_Q$$ | Giá trị $x$ nằm ngoài $[Q_1 - 1{,}5\Delta_Q;\, Q_3 + 1{,}5\Delta_Q]$ là giá trị bất thường. |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Bảng tần số ghép nhóm chuẩn hóa"] --> B["Khoảng biến thiên R"]
    A --> C["Lập cột tần số tích lũy cf"]
    B --> B1["Xác định a_1 (nhóm đầu n_1 > 0)"]
    B --> B2["Xác định a_(k+1) (nhóm cuối n_k > 0)"]
    B1 & B2 --> B3["Tính R = a_(k+1) - a_1"]
    C --> D["Tìm nhóm chứa Q_1 (cf_p >= n/4)"]
    C --> E["Tìm nhóm chứa Q_3 (cf_q >= 3n/4)"]
    D & E --> F["Tính khoảng tứ phân vị Delta_Q = Q_3 - Q_1"]
    F --> G["Kiểm tra giá trị ngoại lệ theo 1.5*Delta_Q"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="2" y="2" width="536" height="276" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="30" fill="#f8fafc" font-size="15" font-weight="bold" text-anchor="middle" font-family="sans-serif">MINH HỌA KHOẢNG BIẾN THIÊN R VÀ KHOẢNG TỨ PHÂN VỊ</text>
  <!-- Trục số liệu -->
  <line x1="40" y1="150" x2="500" y2="150" stroke="#64748b" stroke-width="2"/>
  <!-- Vùng R -->
  <line x1="70" y1="215" x2="470" y2="215" stroke="#ef4444" stroke-width="2.5"/>
  <line x1="70" y1="150" x2="70" y2="222" stroke="#ef4444" stroke-width="1.5" stroke-dasharray="4,3"/>
  <line x1="470" y1="150" x2="470" y2="222" stroke="#ef4444" stroke-width="1.5" stroke-dasharray="4,3"/>
  <rect x="200" y="203" width="140" height="24" rx="6" fill="#1e293b" stroke="#ef4444" stroke-width="1.5"/>
  <text x="270" y="219" fill="#fca5a5" font-size="12" font-weight="bold" text-anchor="middle" font-family="sans-serif">R = a_(k+1) - a_1</text>
  <!-- Hộp tứ phân vị Q1 - Q3 -->
  <rect x="175" y="122" width="190" height="56" rx="6" fill="#1e3a5f" stroke="#38bdf8" stroke-width="2.5"/>
  <line x1="265" y1="122" x2="265" y2="178" stroke="#f59e0b" stroke-width="3"/>
  <!-- Râu hộp -->
  <line x1="70" y1="150" x2="175" y2="150" stroke="#22c55e" stroke-width="3"/>
  <line x1="365" y1="150" x2="470" y2="150" stroke="#22c55e" stroke-width="3"/>
  <circle cx="70" cy="150" r="5" fill="#ef4444"/>
  <circle cx="470" cy="150" r="5" fill="#ef4444"/>
  <circle cx="175" cy="150" r="5" fill="#38bdf8"/>
  <circle cx="265" cy="150" r="5" fill="#f59e0b"/>
  <circle cx="365" cy="150" r="5" fill="#38bdf8"/>
  <!-- Khoảng Delta_Q -->
  <line x1="175" y1="88" x2="365" y2="88" stroke="#38bdf8" stroke-width="2"/>
  <line x1="175" y1="82" x2="175" y2="120" stroke="#38bdf8" stroke-width="1.5" stroke-dasharray="4,3"/>
  <line x1="365" y1="82" x2="365" y2="120" stroke="#38bdf8" stroke-width="1.5" stroke-dasharray="4,3"/>
  <rect x="200" y="64" width="140" height="24" rx="6" fill="#0c4a6e" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="270" y="80" fill="#7dd3fc" font-size="12" font-weight="bold" text-anchor="middle" font-family="sans-serif">Delta_Q = Q_3 - Q_1 (50%)</text>
  <!-- Nhãn các mốc -->
  <text x="70" y="138" fill="#fca5a5" font-size="12" text-anchor="middle" font-family="sans-serif">a_1</text>
  <text x="175" y="194" fill="#38bdf8" font-size="12" font-weight="bold" text-anchor="middle" font-family="sans-serif">Q_1 (25%)</text>
  <text x="265" y="194" fill="#f59e0b" font-size="12" font-weight="bold" text-anchor="middle" font-family="sans-serif">Q_2 (50%)</text>
  <text x="365" y="194" fill="#38bdf8" font-size="12" font-weight="bold" text-anchor="middle" font-family="sans-serif">Q_3 (75%)</text>
  <text x="470" y="138" fill="#fca5a5" font-size="12" text-anchor="middle" font-family="sans-serif">a_(k+1)</text>
  <text x="270" y="258" fill="#94a3b8" font-size="11" text-anchor="middle" font-family="sans-serif">Vùng ngoại lệ: x &lt; Q_1 - 1,5*Delta_Q hoặc x &gt; Q_3 + 1,5*Delta_Q</text>
</svg>
<br><em>Hình 1: Mối liên hệ trực quan giữa khoảng biến thiên $R$, các tứ phân vị $Q_1, Q_2, Q_3$ và khoảng tứ phân vị $\Delta_Q$.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính $R$, $Q_1, Q_3$ và $\Delta_Q$ từ bảng ghép nhóm liên tiếp
- **Bước 1:** Kiểm tra nhóm đầu và nhóm cuối có tần số khác $0$, tính ngay $R = a_{k+1} - a_1$.
- **Bước 2:** Lập dòng tần số tích lũy $cf_i = n_1 + n_2 + \dots + n_i$ và tính cỡ mẫu $n$.
- **Bước 3:** Tìm vị trí $\frac{n}{4}$ (cho $Q_1$) và $\frac{3n}{4}$ (cho $Q_3$), xác định nhóm chứa tương ứng rồi thay vào công thức nội suy để suy ra $\Delta_Q = Q_3 - Q_1$.

### Dạng 2: Hiệu chỉnh khoảng rời rạc và phát hiện giá trị ngoại lệ
- **Bước 1:** Nếu các nhóm có dạng $[u_i; v_i]$ rời rạc (bước nhảy $1$ đơn vị), hiệu chỉnh thành $[u_i - 0{,}5;\, v_i + 0{,}5)$.
- **Bước 2:** Tính $Q_1, Q_3, \Delta_Q$ trên bảng đã hiệu chỉnh.
- **Bước 3:** Tính hai ngưỡng $L = Q_1 - 1{,}5\Delta_Q$ và $U = Q_3 + 1{,}5\Delta_Q$ để kết luận giá trị $x$ có phải ngoại lệ hay không.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Chiều cao (đơn vị: $\text{cm}$) của $40$ học sinh lớp $12A$ được thống kê ở bảng sau:

| Chiều cao ($\text{cm}$) | $[150; 155)$ | $[155; 160)$ | $[160; 165)$ | $[165; 170)$ | $[170; 175)$ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Số học sinh** | $4$ | $8$ | $14$ | $10$ | $4$ |

Tìm khoảng biến thiên $R$ và khoảng tứ phân vị $\Delta_Q$ của mẫu số liệu ghép nhóm trên.

**Lời giải:**
- Cỡ mẫu: $n = 4 + 8 + 14 + 10 + 4 = 40$.
- Khoảng biến thiên: $R = 175 - 150 = 25\text{ (cm)}$.
- Tần số tích lũy qua các nhóm lần lượt là: $cf_1 = 4;\, cf_2 = 12;\, cf_3 = 26;\, cf_4 = 36;\, cf_5 = 40$.
- Vì $\frac{n}{4} = \frac{40}{4} = 10$ và $cf_1 = 4 < 10 \le 12 = cf_2$, nhóm chứa $Q_1$ là $[155; 160)$:
  $$Q_1 = 155 + \frac{10 - 4}{8}\cdot(160 - 155) = 155 + 3{,}75 = 158{,}75\text{ (cm)}$$
- Vì $\frac{3n}{4} = \frac{3\cdot 40}{4} = 30$ và $cf_3 = 26 < 30 \le 36 = cf_4$, nhóm chứa $Q_3$ là $[165; 170)$:
  $$Q_3 = 165 + \frac{30 - 26}{10}\cdot(170 - 165) = 165 + 2 = 167\text{ (cm)}$$
- Khoảng tứ phân vị: $\Delta_Q = Q_3 - Q_1 = 167 - 158{,}75 = 8{,}25\text{ (cm)}$.

### Ví dụ 2 (Vận dụng)
Số sản phẩm hoàn thành trong một ca làm việc của $60$ công nhân tại một phân xưởng được ghi lại như sau:

| Số sản phẩm | $[20; 24]$ | $[25; 29]$ | $[30; 34]$ | $[35; 39]$ | $[40; 44]$ | $[45; 49]$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Số công nhân** | $5$ | $10$ | $20$ | $15$ | $8$ | $2$ |

a) Tìm khoảng biến thiên $R$ và khoảng tứ phân vị $\Delta_Q$ (làm tròn $\Delta_Q$ đến hàng phần trăm).  
b) Nếu có một công nhân hoàn thành $52$ sản phẩm trong ca đó thì đây có phải là giá trị ngoại lệ không?

**Lời giải:**
a) Hiệu chỉnh các khoảng rời rạc thành các nhóm liên tiếp (độ rộng $h = 5$): $[19{,}5; 24{,}5): 5\ (cf_1 = 5)$; $[24{,}5; 29{,}5): 10\ (cf_2 = 15)$; $[29{,}5; 34{,}5): 20\ (cf_3 = 35)$; $[34{,}5; 39{,}5): 15\ (cf_4 = 50)$; $[39{,}5; 44{,}5): 8\ (cf_5 = 58)$; $[44{,}5; 49{,}5): 2\ (cf_6 = 60)$.
- Khoảng biến thiên: $R = 49{,}5 - 19{,}5 = 30$.
- Ta có $\frac{n}{4} = \frac{60}{4} = 15$. Vì $cf_2 = 15 \ge 15$ nên nhóm đầu tiên có $cf \ge 15$ là $[24{,}5; 29{,}5)$, suy ra $Q_1 = 24{,}5 + \frac{15 - 5}{10}\cdot 5 = 29{,}5$.
- Ta có $\frac{3n}{4} = 45$. Vì $cf_3 = 35 < 45 \le 50 = cf_4$ nên nhóm chứa $Q_3$ là $[34{,}5; 39{,}5)$:
  $$Q_3 = 34{,}5 + \frac{45 - 35}{15}\cdot 5 = 34{,}5 + \frac{10}{3} = \frac{227}{6} \approx 37{,}83$$
- Khoảng tứ phân vị: $\Delta_Q = \frac{227}{6} - 29{,}5 = \frac{25}{3} \approx 8{,}33$.
b) Ngưỡng trên để phát hiện giá trị ngoại lệ là $Q_3 + 1{,}5\Delta_Q = \frac{227}{6} + \frac{3}{2}\cdot\frac{25}{3} = \frac{151}{3} \approx 50{,}33$. Vì $52 > 50{,}33$ nên $52$ sản phẩm **là giá trị ngoại lệ**.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Công thức vàng & Lưu ý tránh mất điểm:**
> - **Khoảng biến thiên:** $R = a_{k+1} - a_1$ (nhớ bỏ qua các nhóm có tần số $n_i = 0$ ở hai đầu nếu đề bài gài bẫy!).
> - **Nội suy tứ phân vị:** $Q_r = a_p + \dfrac{\frac{rn}{4} - cf_{p-1}}{n_p}(a_{p+1} - a_p)$ với $r \in \{1, 2, 3\}$.
> - **Khoảng tứ phân vị:** $\Delta_Q = Q_3 - Q_1$ luôn không âm và phản ánh $50\%$ số liệu vùng giữa, **bền vững trước giá trị ngoại lệ**.
> - **Bẫy hiệu chỉnh khoảng:** Khi thấy khoảng dạng $[20; 24], [25; 29]$ bị hở $1$ đơn vị, bắt buộc nới rộng mỗi đầu $0{,}5$ thành $[19{,}5; 24{,}5), [24{,}5; 29{,}5)$ trước khi tính $R, Q_1, Q_3$.

---
[⬅ Quay lại danh mục chương](./README.md)
