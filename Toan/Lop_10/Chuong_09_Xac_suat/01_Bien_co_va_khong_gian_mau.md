# 📌 Chủ Đề: Không Gian Mẫu, Biến Cố Và Các Phép Toán Trên Biến Cố

> **Chương trình:** Toán Học 10 (GDPT 2018)  
> **Chương IX: Xác Suất**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nhận biết được phép thử ngẫu nhiên, không gian mẫu và kết quả thuận lợi của một biến cố.
- Mô tả được không gian mẫu $\Omega$ và các biến cố dưới dạng tập hợp trong các phép thử đơn giản (gieo đồng xu, gieo xúc xắc, chọn vật).
- Hiểu và xác định được biến cố chắc chắn, biến cố không thể, biến cố đối và các phép toán hợp, giao, xung khắc trên biến cố.
- Vận dụng quy tắc đếm, sơ đồ hình cây và tổ hợp để tính số phần tử $n(\Omega)$ và $n(A)$.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Phép thử ngẫu nhiên và không gian mẫu
- **Phép thử ngẫu nhiên** (gọi tắt là phép thử) là một thí nghiệm hay hành động mà ta không thể biết trước được kết quả của nó sẽ xảy ra, nhưng có thể liệt kê hoặc mô tả được tập hợp tất cả các kết quả có thể xảy ra.
- **Không gian mẫu**, kí hiệu là $\Omega$, là tập hợp tất cả các kết quả có thể xảy ra của phép thử ngẫu nhiên. Mỗi phần tử của $\Omega$ được gọi là một **kết quả có thể** (hay biến cố sơ cấp).
- Số phần tử của không gian mẫu được kí hiệu là $n(\Omega)$ (trong chương trình lớp 10 ta xét $\Omega$ hữu hạn).

### 2. Biến cố và các biến cố đặc biệt
- **Biến cố** (liên quan đến phép thử $T$) là một tập con của không gian mẫu $\Omega$. Kí hiệu thường dùng: $A, B, C, \dots$
- Mỗi phần tử thuộc tập $A$ được gọi là một **kết quả thuận lợi** cho biến cố $A$. Số kết quả thuận lợi của $A$ kí hiệu là $n(A)$.
- Khi kết quả của phép thử rơi vào tập $A$, ta nói **biến cố $A$ xảy ra**.

| Loại biến cố | Kí hiệu | Bản chất tập hợp | Ví dụ khi gieo 1 con xúc xắc 6 mặt |
| :--- | :---: | :--- | :--- |
| **Biến cố chắc chắn** | $\Omega$ | Luôn xảy ra khi thực hiện phép thử | "Số chấm xuất hiện nhỏ hơn $7$" |
| **Biến cố không thể** | $\emptyset$ | Không bao giờ xảy ra | "Số chấm xuất hiện bằng $7$" |
| **Biến cố đối của $A$** | $\overline{A}$ | Tập hợp các kết quả thuộc $\Omega$ nhưng không thuộc $A$: $\overline{A} = \Omega \setminus A$ | Nếu $A$: "Ra mặt chẵn" thì $\overline{A}$: "Ra mặt lẻ" |

### 3. Các phép toán trên biến cố
Cho hai biến cố $A$ và $B$ cùng liên quan đến một phép thử (tức là hai tập con của $\Omega$):
- **Biến cố hợp ($A \cup B$):** Là biến cố "$A$ hoặc $B$ xảy ra" (có ít nhất một trong hai biến cố $A, B$ xảy ra). Tập kết quả là $A \cup B$.
- **Biến cố giao ($A \cap B$ hay $AB$):** Là biến cố "Cả $A$ và $B$ cùng xảy ra". Tập kết quả là $A \cap B$.
- **Hai biến cố xung khắc:** Hai biến cố $A$ và $B$ được gọi là xung khắc nếu chúng không thể đồng thời xảy ra trong một lần thực hiện phép thử, tức là $A \cap B = \emptyset$.

> [!NOTE]
> Biến cố $A$ và biến cố đối $\overline{A}$ luôn xung khắc ($A \cap \overline{A} = \emptyset$) và có hợp bằng không gian mẫu ($A \cup \overline{A} = \Omega$). Tuy nhiên, hai biến cố xung khắc chưa chắc đã là hai biến cố đối nhau.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Khái niệm / Quan hệ | Công thức chuẩn | Ý nghĩa & Lưu ý |
| :--- | :---: | :--- |
| **Số phần tử biến cố chắc chắn** | $n(\Omega) \ge 1$ | Tập $\Omega$ khác rỗng |
| **Số phần tử biến cố không thể** | $n(\emptyset) = 0$ | Không có kết quả thuận lợi nào |
| **Số phần tử biến cố đối** | $n(\overline{A}) = n(\Omega) - n(A)$ | Rất hữu ích khi đếm gián tiếp (bài toán "ít nhất 1") |
| **Nguyên lí bù trừ cho biến cố hợp** | $n(A \cup B) = n(A) + n(B) - n(A \cap B)$ | Tránh đếm trùng phần giao $A \cap B$ |
| **Trường hợp $A, B$ xung khắc** | $A \cap B = \emptyset \Rightarrow n(A \cup B) = n(A) + n(B)$ | Dùng quy tắc cộng trực tiếp |
| **Luật De Morgan cho biến cố** | $\overline{A \cup B} = \overline{A} \cap \overline{B}$; $\;\overline{A \cap B} = \overline{A} \cup \overline{B}$ | Phủ định của "ít nhất một" là "không có cái nào" |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    T["Phép thử ngẫu nhiên T"] --> Omega["Không gian mẫu Ω (tập tất cả kết quả)"]
    Omega --> BC["Biến cố A là tập con của Ω"]
    BC --> DB["Biến cố đặc biệt"]
    DB --> CC["Chắc chắn: Ω"]
    DB --> KT["Không thể: ∅"]
    DB --> DOI["Biến cố đối: Ā = Ω ∖ A"]
    BC --> PT["Phép toán trên biến cố A, B"]
    PT --> HOP["Hợp A ∪ B (ít nhất một xảy ra)"]
    PT --> GIAO["Giao A ∩ B (cùng xảy ra)"]
    PT --> XK["Xung khắc (A ∩ B = ∅)"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="2" y="2" width="536" height="276" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="26" fill="#f8fafc" font-size="14" font-weight="bold" text-anchor="middle" font-family="sans-serif">Biểu Đồ Ven: Không Gian Mẫu Và Các Phép Toán Biến Cố</text>

  <!-- Left box: Omega with intersecting A, B -->
  <rect x="20" y="42" width="315" height="218" rx="8" fill="#1e293b" stroke="#475569" stroke-width="1.5"/>
  <text x="36" y="64" fill="#94a3b8" font-size="14" font-weight="bold" font-family="sans-serif">Ω (Không gian mẫu)</text>
  <circle cx="140" cy="148" r="64" fill="#38bdf8" fill-opacity="0.22" stroke="#38bdf8" stroke-width="2.2"/>
  <circle cx="218" cy="148" r="64" fill="#22c55e" fill-opacity="0.22" stroke="#22c55e" stroke-width="2.2"/>
  <path d="M 179 97 A 64 64 0 0 1 179 199 A 64 64 0 0 1 179 97 Z" fill="#f59e0b" fill-opacity="0.45"/>
  <text x="112" y="148" fill="#38bdf8" font-size="15" font-weight="bold" text-anchor="middle" font-family="sans-serif">A</text>
  <text x="246" y="148" fill="#22c55e" font-size="15" font-weight="bold" text-anchor="middle" font-family="sans-serif">B</text>
  <text x="179" y="145" fill="#fef3c7" font-size="12" font-weight="bold" text-anchor="middle" font-family="sans-serif">A ∩ B</text>
  <text x="179" y="236" fill="#e2e8f0" font-size="12" text-anchor="middle" font-family="sans-serif">Hợp: A ∪ B | Ngoài vùng tròn: Ω \ (A ∪ B)</text>

  <!-- Right box: Mutually exclusive C, D -->
  <rect x="350" y="42" width="170" height="218" rx="8" fill="#1e293b" stroke="#475569" stroke-width="1.5"/>
  <text x="435" y="64" fill="#94a3b8" font-size="13" font-weight="bold" text-anchor="middle" font-family="sans-serif">Hai biến cố xung khắc</text>
  <circle cx="395" cy="136" r="34" fill="#38bdf8" fill-opacity="0.25" stroke="#38bdf8" stroke-width="2"/>
  <circle cx="475" cy="136" r="34" fill="#ef4444" fill-opacity="0.25" stroke="#ef4444" stroke-width="2"/>
  <text x="395" y="141" fill="#38bdf8" font-size="14" font-weight="bold" text-anchor="middle" font-family="sans-serif">C</text>
  <text x="475" y="141" fill="#ef4444" font-size="14" font-weight="bold" text-anchor="middle" font-family="sans-serif">D</text>
  <text x="435" y="205" fill="#fca5a5" font-size="13" font-weight="bold" text-anchor="middle" font-family="sans-serif">C ∩ D = ∅</text>
  <text x="435" y="232" fill="#cbd5e1" font-size="11" text-anchor="middle" font-family="sans-serif">Không thể cùng xảy ra</text>
</svg>
<br><em>Hình 1: Biểu đồ Ven minh họa không gian mẫu, phép hợp, phép giao và hai biến cố xung khắc</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Mô tả không gian mẫu $\Omega$ và biến cố bằng cách liệt kê
- **Bước 1:** Xác định rõ bản chất phép thử (có thứ tự hay không thứ tự, có hoàn lại hay không hoàn lại).
- **Bước 2:** Dùng quy tắc liệt kê hệ thống hoặc **sơ đồ hình cây** để viết đầy đủ các phần tử của $\Omega$ (tránh bỏ sót hoặc lặp).
- **Bước 3:** Chọn ra từ $\Omega$ các kết quả thỏa mãn điều kiện của biến cố $A$, từ đó suy ra $A$, $\overline{A}$, $A \cup B$, $A \cap B$.

### Dạng 2: Tính số phần tử $n(\Omega)$ và $n(A)$ bằng quy tắc đếm – tổ hợp
- **Bước 1:** Nhận diện mô hình chọn phần tử:
  - Lấy đồng thời (không thứ tự) $k$ vật từ $n$ vật: dùng tổ hợp $C_n^k$.
  - Lấy lần lượt có thứ tự không hoàn lại: dùng chỉnh hợp $A_n^k$.
  - Gieo $m$ lần độc lập (hoặc lấy có hoàn lại): dùng quy tắc nhân $k^m$.
- **Bước 2:** Nếu biến cố $A$ chứa cụm từ *"ít nhất"*, *"nhiều nhất"*, *"khác nhau"*, hãy xét biến cố đối $\overline{A}$ rồi áp dụng $n(A) = n(\Omega) - n(\overline{A})$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Gieo một đồng tiền cân đối liên tiếp $3$ lần. Kí hiệu $S$ là mặt sấp, $N$ là mặt ngửa.
a) Hãy mô tả không gian mẫu $\Omega$ và tính $n(\Omega)$.  
b) Xác định các tập hợp biểu diễn biến cố $A$: *"Có đúng $2$ lần xuất hiện mặt sấp"*, biến cố $B$: *"Lần đầu xuất hiện mặt ngửa"*, từ đó tìm $A \cap B$, $A \cup B$ và $\overline{A}$.

**Lời giải chi tiết:**
- **a)** Mỗi kết quả của phép thử là một bộ ba kí tự $(x_1 x_2 x_3)$ với $x_i \in \{S, N\}$:
  $$\Omega = \{SSS, SSN, SNS, NSS, SNN, NSN, NNS, NNN\}$$
  Do mỗi lần gieo có $2$ khả năng nên $n(\Omega) = 2 \cdot 2 \cdot 2 = 8$.
- **b)** Liệt kê các kết quả thuận lợi:
  - $A = \{SSN, SNS, NSS\} \Rightarrow n(A) = 3$.
  - $B = \{NSS, NSN, NNS, NNN\} \Rightarrow n(B) = 4$.
  - Biến cố giao: $A \cap B = \{NSS\}$ (lần đầu ngửa và có đúng $2$ lần sấp).
  - Biến cố hợp: $A \cup B = \{SSN, SNS, NSS, NSN, NNS, NNN\}$, suy ra $n(A \cup B) = 3 + 4 - 1 = 6$.
  - Biến cố đối: $\overline{A} = \Omega \setminus A = \{SSS, SNN, NSN, NNS, NNN\}$, có $n(\overline{A}) = 8 - 3 = 5$.

### Ví dụ 2 (Vận dụng)
Một hộp chứa $4$ viên bi xanh được đánh số $1, 2, 3, 4$ và $3$ viên bi đỏ được đánh số $1, 2, 3$. Lấy ngẫu nhiên đồng thời $2$ viên bi từ hộp. Tính số phần tử của:
a) Không gian mẫu $\Omega$ và biến cố $A$: *"Hai viên bi lấy ra khác màu"*.  
b) Biến cố $B$: *"Tổng hai số ghi trên hai viên bi bằng $4$"*, biến cố $C = A \cap B$ và biến cố $D = A \cup B$.

**Lời giải chi tiết:**
- **a)** Tổng số viên bi trong hộp là $4 + 3 = 7$ viên. Lấy đồng thời $2$ viên bi (không phân biệt thứ tự) nên:
  $$n(\Omega) = C_7^2 = \frac{7 \cdot 6}{2} = 21$$
  Để $2$ viên bi khác màu, ta chọn $1$ bi xanh và $1$ bi đỏ:
  $$n(A) = C_4^1 \cdot C_3^1 = 4 \cdot 3 = 12$$
  *(Nhận xét thêm: biến cố đối $\overline{A}$ là "hai bi cùng màu" có $n(\overline{A}) = C_4^2 + C_3^2 = 6 + 3 = 9 = 21 - 12$).*
- **b)** Kí hiệu các viên bi xanh là $X_1, X_2, X_3, X_4$ và các viên bi đỏ là $Đ_1, Đ_2, Đ_3$.
  Hai số ghi trên hai viên bi có tổng bằng $4$ thuộc hai trường hợp $(1, 3)$ hoặc $(2, 2)$:
  - Cặp $(1, 3)$ gồm: $\{X_1, X_3\}$, $\{Đ_1, Đ_3\}$, $\{X_1, Đ_3\}$, $\{Đ_1, X_3\}$ ($4$ cách).
  - Cặp $(2, 2)$ chỉ có: $\{X_2, Đ_2\}$ ($1$ cách, vì không thể lấy $2$ bi cùng màu đều mang số $2$).
  Vậy $n(B) = 4 + 1 = 5$.
  - Biến cố $C = A \cap B$ ("hai bi khác màu và tổng số bằng $4$") gồm: $\{X_1, Đ_3\}$, $\{Đ_1, X_3\}$, $\{X_2, Đ_2\}$, suy ra $n(C) = 3$.
  - Áp dụng công thức cộng tập hợp cho $D = A \cup B$:
    $$n(D) = n(A \cup B) = n(A) + n(B) - n(A \cap B) = 12 + 5 - 3 = 14$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **3 Nguyên tắc vàng khi làm bài Không gian mẫu & Biến cố:**
> 1. **Phân biệt rõ thứ tự:** Lấy **đồng thời** dùng tổ hợp $C_n^k$; lấy **lần lượt có xếp vị trí** dùng chỉnh hợp $A_n^k$; lặp lại độc lập dùng quy tắc nhân.
> 2. **Kiểm tra hai biến cố xung khắc:** Đừng vội cộng $n(A) + n(B)$ khi chưa chắc chắn $A \cap B = \emptyset$. Nếu còn giao, phải trừ đi $n(A \cap B)$.
> 3. **Mẹo phủ định nhanh:** Phủ định của *"tất cả đều..."* là *"có ít nhất một không..."*; phủ định của *"có ít nhất một..."* là *"không có cái nào..."*.

---
[⬅ Quay lại danh mục chương](./README.md)
