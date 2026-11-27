# 📌 Chủ Đề: Xác Suất Có Điều Kiện Và Công Thức Nhân Xác Suất

> **Chương trình:** Toán Học 12 (GDPT 2018)  
> **Chương VI: Xác Suất Có Điều Kiện**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Hiểu được khái niệm xác suất có điều kiện $P(A \mid B)$ và bản chất thu hẹp không gian mẫu khi biến cố $B$ đã xảy ra.
- Thiết lập và vận dụng được công thức tính xác suất có điều kiện qua xác suất và qua số kết quả thuận lợi (trong trường hợp đồng khả năng).
- Nắm vững công thức nhân xác suất cho hai biến cố bất kì và liên hệ với tính độc lập của hai biến cố.
- Sử dụng thành thạo bảng thống kê và sơ đồ hình cây để mô tả và tính toán xác suất có điều kiện.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Khái niệm xác suất có điều kiện
Cho hai biến cố $A$ và $B$ trong cùng một phép thử với không gian mẫu $\Omega$, biết $P(B) > 0$.  
**Xác suất của biến cố $A$ với điều kiện biến cố $B$ đã xảy ra** gọi là xác suất có điều kiện của $A$ cho biết $B$, kí hiệu là $P(A \mid B)$, được xác định bởi:
$$P(A \mid B) = \frac{P(A \cap B)}{P(B)}$$

- **Bản chất hình học – tập hợp:** Khi biết $B$ đã xảy ra, không gian mẫu $\Omega$ được thu hẹp thành tập hợp $B$. Những kết quả làm cho $A$ xảy ra lúc này chính là phần giao $A \cap B$.
- **Trường hợp các kết quả đồng khả năng:** Nếu $\Omega$ hữu hạn và các kết quả đồng khả năng với $n(B) > 0$ thì:
  $$P(A \mid B) = \frac{n(A \cap B)}{n(B)}$$

### 2. Công thức nhân xác suất và tính độc lập
Từ định nghĩa xác suất có điều kiện, ta suy ra **công thức nhân xác suất** cho hai biến cố bất kì $A$ và $B$ (với $P(A) > 0, P(B) > 0$):
$$P(A \cap B) = P(B) \cdot P(A \mid B) = P(A) \cdot P(B \mid A)$$

| Mối quan hệ giữa $A$ và $B$ | Điều kiện tương đương | Hệ quả tính toán |
| :--- | :--- | :--- |
| **Hai biến cố độc lập** | $P(A \mid B) = P(A)$ (khi $P(B) > 0$) | $P(A \cap B) = P(A) \cdot P(B)$ |
| **Hai biến cố xung khắc** | $A \cap B = \emptyset$ | $P(A \mid B) = 0$ (khi $P(B) > 0$) |
| **Biến cố đối trong điều kiện $B$** | $(\overline{A} \cap B) \cup (A \cap B) = B$ | $P(\overline{A} \mid B) = 1 - P(A \mid B)$ |

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Tên công thức | Biểu thức toán học | Điều kiện & Kí hiệu |
| :--- | :--- | :--- |
| **Định nghĩa xác suất có điều kiện** | $$P(A \mid B) = \frac{P(A \cap B)}{P(B)}$$ | $P(B) > 0$; $A \cap B$ là biến cố giao |
| **Công thức đếm (đồng khả năng)** | $$P(A \mid B) = \frac{n(A \cap B)}{n(B)}$$ | $n(B)$: số kết quả thuận lợi của $B$ |
| **Công thức nhân xác suất** | $$P(A \cap B) = P(B) \cdot P(A \mid B)$$ | $P(B) > 0$ (tương tự đổi vai trò $A, B$) |
| **Xác suất biến cố đối có điều kiện** | $$P(\overline{A} \mid B) = 1 - P(A \mid B)$$ | $P(B) > 0$; $\overline{A}$ là biến cố đối của $A$ |
| **Nhân xác suất khi độc lập** | $$P(A \cap B) = P(A) \cdot P(B)$$ | $A, B$ là hai biến cố độc lập |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    Root["Xác suất có điều kiện P(A|B)"] --> Cond["Điều kiện: P(B) > 0"]
    Cond --> M1["Cách 1: Dùng định nghĩa"]
    Cond --> M2["Cách 2: Thu hẹp không gian mẫu"]
    Cond --> M3["Cách 3: Dùng công thức nhân"]
    M1 --> F1["P(A|B) = P(A giao B) / P(B)"]
    M2 --> F2["P(A|B) = n(A giao B) / n(B)"]
    M3 --> F3["P(A giao B) = P(B) . P(A|B)"]
    F3 --> Tree["Sơ đồ hình cây (nhân dọc nhánh)"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="2" y="2" width="536" height="276" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" fill="#f8fafc" font-size="14" font-weight="bold" text-anchor="middle">Thu hẹp không gian mẫu Ω về B và Công thức nhân</text>
  <!-- Khung Không gian mẫu Omega -->
  <rect x="24" y="48" width="230" height="190" rx="10" fill="#1e293b" stroke="#64748b" stroke-width="1.5"/>
  <text x="38" y="68" fill="#94a3b8" font-size="13" font-weight="bold">Ω</text>
  <!-- Tập B -->
  <circle cx="165" cy="145" r="66" fill="#0284c7" fill-opacity="0.28" stroke="#38bdf8" stroke-width="2"/>
  <text x="208" y="102" fill="#38bdf8" font-size="13" font-weight="bold">B</text>
  <!-- Tập A -->
  <circle cx="105" cy="145" r="56" fill="#f59e0b" fill-opacity="0.22" stroke="#f59e0b" stroke-width="2"/>
  <text x="64" y="108" fill="#f59e0b" font-size="13" font-weight="bold">A</text>
  <!-- Phần giao A giao B -->
  <ellipse cx="130" cy="145" rx="28" ry="44" fill="#22c55e" fill-opacity="0.45" stroke="#22c55e" stroke-width="1.5"/>
  <text x="130" y="149" fill="#dcfce7" font-size="12" font-weight="bold" text-anchor="middle">A ∩ B</text>
  <text x="139" y="226" fill="#cbd5e1" font-size="11" text-anchor="middle">P(A | B) = P(A ∩ B) / P(B)</text>
  <!-- Sơ đồ cây bên phải -->
  <line x1="280" y1="145" x2="355" y2="95" stroke="#38bdf8" stroke-width="2.5"/>
  <line x1="280" y1="145" x2="355" y2="195" stroke="#64748b" stroke-width="1.8" stroke-dasharray="4 3"/>
  <circle cx="280" cy="145" r="4" fill="#f8fafc"/>
  <circle cx="355" cy="95" r="5" fill="#38bdf8"/>
  <text x="312" y="108" fill="#38bdf8" font-size="11">P(B)</text>
  <text x="355" y="82" fill="#38bdf8" font-size="12" font-weight="bold" text-anchor="middle">B</text>
  <text x="312" y="188" fill="#94a3b8" font-size="11">P(B')</text>
  <text x="355" y="213" fill="#94a3b8" font-size="12" text-anchor="middle">B'</text>
  <!-- Nhánh con từ B -->
  <line x1="355" y1="95" x2="435" y2="68" stroke="#22c55e" stroke-width="2.5"/>
  <line x1="355" y1="95" x2="435" y2="125" stroke="#ef4444" stroke-width="1.8"/>
  <circle cx="435" cy="68" r="5" fill="#22c55e"/>
  <circle cx="435" cy="125" r="4" fill="#ef4444"/>
  <text x="394" y="72" fill="#22c55e" font-size="11">P(A|B)</text>
  <text x="394" y="122" fill="#ef4444" font-size="11">P(A'|B)</text>
  <!-- Kết quả nhân -->
  <text x="446" y="72" fill="#22c55e" font-size="11" font-weight="bold">P(A∩B)</text>
  <text x="446" y="129" fill="#ef4444" font-size="11">P(A'∩B)</text>
  <text x="405" y="258" fill="#cbd5e1" font-size="11" text-anchor="middle">Nhân xác suất dọc theo nhánh cây</text>
</svg>
<br><em>Hình 1: Biểu đồ Venn minh họa thu hẹp không gian mẫu và sơ đồ hình cây công thức nhân xác suất</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính $P(A \mid B)$ bằng định nghĩa hoặc đếm số phần tử
- **Bước 1:** Xác định rõ biến cố điều kiện $B$ (đã xảy ra) và biến cố cần tính $A$.
- **Bước 2:**
  - Nếu đề bài cho bảng số liệu hoặc tập hợp đếm được đồng khả năng: tìm $n(B)$ và $n(A \cap B)$, suy ra $P(A \mid B) = \frac{n(A \cap B)}{n(B)}$.
  - Nếu đề bài cho sẵn $P(B)$ và $P(A \cap B)$: áp dụng trực tiếp $P(A \mid B) = \frac{P(A \cap B)}{P(B)}$.

### Dạng 2: Vận dụng công thức nhân xác suất và sơ đồ hình cây
- **Bước 1:** Phân chia phép thử theo trình tự các giai đoạn (ví dụ: rút lần 1 rồi rút lần 2 không hoàn lại).
- **Bước 2:** Vẽ sơ đồ hình cây với xác suất ở bước 1 là $P(A), P(\overline{A})$ và xác suất ở bước 2 là các xác suất có điều kiện $P(B \mid A), P(B \mid \overline{A})$.
- **Bước 3:** Nhân các xác suất dọc theo nhánh tương ứng để thu được $P(A \cap B)$, rồi cộng các nhánh rời nhau nếu cần tìm hợp của nhiều kết cục.

### Dạng 3: Kiểm tra tính độc lập và dùng biến cố đối có điều kiện
- Hai biến cố $A, B$ (với $P(A)>0, P(B)>0$) độc lập khi và chỉ khi $P(A \mid B) = P(A)$ hoặc $P(A \cap B) = P(A) \cdot P(B)$.
- Khi biến cố cần tính có từ *"không"*, *"ít nhất"*, kiểm tra xem có thể dùng $P(\overline{A} \mid B) = 1 - P(A \mid B)$ để tính nhanh hơn không.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Một lớp học có $40$ học sinh, gồm $25$ học sinh nam và $15$ học sinh nữ. Trong đó có $12$ học sinh nam thích môn Toán và $8$ học sinh nữ thích môn Toán. Chọn ngẫu nhiên $1$ học sinh của lớp.  
a) Tính xác suất để học sinh được chọn thích môn Toán, biết rằng học sinh đó là nam.  
b) Tính xác suất để học sinh được chọn là nữ, biết rằng học sinh đó thích môn Toán.

**Lời giải:**  
Gọi $A$ là biến cố *"Học sinh được chọn thích môn Toán"*, $B$ là biến cố *"Học sinh được chọn là nam"* (khi đó $\overline{B}$ là biến cố *"Học sinh được chọn là nữ"*).  
a) Số học sinh nam là $n(B) = 25$. Số học sinh nam thích môn Toán là $n(A \cap B) = 12$.  
Do việc chọn học sinh là ngẫu nhiên (đồng khả năng), xác suất học sinh được chọn thích môn Toán khi biết là nam là:
$$P(A \mid B) = \frac{n(A \cap B)}{n(B)} = \frac{12}{25} = 0{,}48$$

b) Tổng số học sinh thích môn Toán là $n(A) = 12 + 8 = 20$. Số học sinh nữ thích môn Toán là $n(\overline{B} \cap A) = 8$.  
Xác suất học sinh được chọn là nữ khi biết học sinh đó thích môn Toán là:
$$P(\overline{B} \mid A) = \frac{n(\overline{B} \cap A)}{n(A)} = \frac{8}{20} = \frac{2}{5} = 0{,}4$$

### Ví dụ 2 (Vận dụng)
Một hộp chứa $6$ viên bi xanh và $4$ viên bi đỏ có kích thước và khối lượng như nhau. Lấy ngẫu nhiên lần lượt từng viên bi không hoàn lại $2$ lần.  
a) Gọi $A$ là biến cố *"Viên bi lấy lần thứ nhất màu xanh"*, $B$ là biến cố *"Viên bi lấy lần thứ hai màu đỏ"*. Tính $P(A)$, $P(B \mid A)$ và $P(A \cap B)$.  
b) Tính xác suất để viên bi lấy lần thứ hai màu xanh, biết rằng viên bi lấy lần thứ nhất không phải màu xanh.  
c) Tính xác suất để cả $2$ viên bi lấy ra có cùng màu.

**Lời giải:**  
Ban đầu trong hộp có $6 + 4 = 10$ viên bi.  
a) Lần thứ nhất lấy $1$ viên từ $10$ viên nên $P(A) = \frac{6}{10} = \frac{3}{5} = 0{,}6$.  
Khi $A$ đã xảy ra (lần thứ nhất đã lấy $1$ bi xanh), trong hộp còn $9$ viên bi gồm $5$ bi xanh và $4$ bi đỏ. Do đó:
$$P(B \mid A) = \frac{4}{9}$$
Áp dụng công thức nhân xác suất:
$$P(A \cap B) = P(A) \cdot P(B \mid A) = \frac{6}{10} \cdot \frac{4}{9} = \frac{4}{15}$$

b) Biến cố *"Viên bi lần thứ nhất không phải màu xanh"* là $\overline{A}$ (tức lần thứ nhất lấy được bi đỏ). Khi $\overline{A}$ xảy ra, trong hộp còn $9$ viên bi gồm $6$ bi xanh và $3$ bi đỏ.  
Biến cố *"Viên bi lần thứ hai màu xanh"* là $\overline{B}$, nên:
$$P(\overline{B} \mid \overline{A}) = \frac{6}{9} = \frac{2}{3}$$

c) Gọi $C$ là biến cố *"Cả $2$ viên bi lấy ra có cùng màu"*. Ta có $C = (A \cap \overline{B}) \cup (\overline{A} \cap B)$, hai biến cố này xung khắc nhau:
- Xác suất cả $2$ viên màu xanh: $P(A \cap \overline{B}) = P(A) \cdot P(\overline{B} \mid A) = \frac{6}{10} \cdot \frac{5}{9} = \frac{1}{3}$.
- Xác suất cả $2$ viên màu đỏ: $P(\overline{A} \cap B) = P(\overline{A}) \cdot P(B \mid \overline{A}) = \frac{4}{10} \cdot \frac{3}{9} = \frac{2}{15}$.

Vậy xác suất để $2$ viên bi lấy ra cùng màu là:
$$P(C) = \frac{1}{3} + \frac{2}{15} = \frac{7}{15}$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **1. Công thức vàng:**
> - $P(A \mid B) = \frac{P(A \cap B)}{P(B)} = \frac{n(A \cap B)}{n(B)}$ (mẫu số luôn là biến cố **đã biết / đứng sau dấu gạch dọc**).
> - $P(A \cap B) = P(B) \cdot P(A \mid B) = P(A) \cdot P(B \mid A)$.
> - $P(\overline{A} \mid B) = 1 - P(A \mid B)$.
>
> **2. Lỗi sai kinh điển cần tránh:**
> - Nhầm lẫn $P(A \mid B)$ với $P(B \mid A)$ (ví dụ: xác suất *nữ nếu thích Toán* khác hoàn toàn *thích Toán nếu là nữ*).
> - Nhầm giữa $P(\overline{A} \mid B) = 1 - P(A \mid B)$ (đúng) với $P(A \mid \overline{B}) = 1 - P(A \mid B)$ (SAI).
> - Nhầm **độc lập** ($P(A \cap B) = P(A)P(B)$) với **xung khắc** ($A \cap B = \emptyset \Rightarrow P(A \cap B) = 0$).

---
[⬅ Quay lại danh mục chương](./README.md)
