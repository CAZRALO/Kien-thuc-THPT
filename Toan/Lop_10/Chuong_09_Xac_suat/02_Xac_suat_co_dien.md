# 📌 Chủ Đề: Định Nghĩa Cổ Điển Của Xác Suất Và Các Tính Chất Cơ Bản

> **Chương trình:** Toán Học 10 (GDPT 2018)  
> **Chương IX: Xác Suất**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Phát biểu được định nghĩa cổ điển của xác suất và nhận biết điều kiện áp dụng (các kết quả của không gian mẫu $\Omega$ là **đồng khả năng**).
- Tính được xác suất của biến cố trong các bài toán tổ hợp, gieo đồng xu, gieo xúc xắc, chọn thẻ, chọn người bằng công thức cổ điển hoặc sơ đồ hình cây.
- Nắm vững và vận dụng linh hoạt các tính chất cơ bản của xác suất, đặc biệt là công thức tính xác suất biến cố đối $P(\overline{A}) = 1 - P(A)$.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Định nghĩa cổ điển của xác suất
Xét phép thử ngẫu nhiên có không gian mẫu $\Omega$ gồm hữu hạn các kết quả và **các kết quả có thể là đồng khả năng** (có khả năng xuất hiện như nhau, ví dụ đồng xu cân đối, xúc xắc đồng chất, chọn ngẫu nhiên không thiên vị).

Khi đó, xác suất của biến cố $A$, kí hiệu là $P(A)$, được định nghĩa bằng tỉ số giữa số kết quả thuận lợi cho $A$ và tổng số kết quả có thể của phép thử:
$$P(A) = \frac{n(A)}{n(\Omega)}$$

> [!IMPORTANT]
> Điều kiện tiên quyết để dùng công thức $P(A) = \frac{n(A)}{n(\Omega)}$ là **tính đồng khả năng** của các phần tử trong không gian mẫu $\Omega$. Nếu chọn sai mô hình không gian mẫu (ví dụ coi tổng hai xúc xắc từ $2$ đến $12$ là đồng khả năng), kết quả sẽ sai.

### 2. Ý nghĩa thực tiễn và các tính chất cơ bản của xác suất
- Xác suất $P(A)$ đo khả năng xảy ra của biến cố $A$: giá trị càng gần $1$ thì biến cố càng dễ xảy ra, càng gần $0$ thì càng khó xảy ra.
- Từ định nghĩa $0 \le n(A) \le n(\Omega)$ với mọi biến cố $A \subset \Omega$, ta có các tính chất cơ bản:
  1. **Giới hạn giá trị:** $0 \le P(A) \le 1$ với mọi biến cố $A$.
  2. **Biến cố đặc biệt:** $P(\emptyset) = 0$ (biến cố không thể) và $P(\Omega) = 1$ (biến cố chắc chắn).
  3. **Xác suất biến cố đối:** Với mọi biến cố $A$, ta luôn có $P(\overline{A}) = 1 - P(A)$.
  4. **Tính cộng cho hai biến cố xung khắc:** Nếu $A$ và $B$ xung khắc ($A \cap B = \emptyset$) thì:
     $$P(A \cup B) = P(A) + P(B)$$

### 3. Sơ đồ hình cây trong tính xác suất
Đối với các phép thử gồm nhiều bước liên tiếp (ví dụ: gieo đồng xu nhiều lần, rút thăm qua 2 giai đoạn), **sơ đồ hình cây** giúp biểu diễn toàn bộ các nhánh kết quả đồng khả năng, từ đó đếm chính xác $n(\Omega)$ và $n(A)$ mà không bỏ sót trường hợp.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Tên công thức | Biểu thức toán học | Điều kiện áp dụng & Lưu ý |
| :--- | :---: | :--- |
| **Định nghĩa cổ điển** | $P(A) = \dfrac{n(A)}{n(\Omega)}$ | $\Omega$ hữu hạn, các kết quả đồng khả năng |
| **Miền giá trị xác suất** | $0 \le P(A) \le 1$ | Dùng để kiểm tra nhanh đáp số (nếu $> 1$ hoặc $< 0$ là sai) |
| **Hai biến cố đặc biệt** | $P(\emptyset) = 0; \quad P(\Omega) = 1$ | $\emptyset$: không thể; $\Omega$: chắc chắn |
| **Công thức biến cố đối** | $P(\overline{A}) = 1 - P(A)$ | Tối ưu cho bài toán *"ít nhất $1$"*, *"không cùng..."* |
| **Cộng xác suất (xung khắc)** | $P(A \cup B) = P(A) + P(B)$ | Chỉ đúng khi $A \cap B = \emptyset$ |
| **Cộng xác suất tổng quát** | $P(A \cup B) = P(A) + P(B) - P(A \cap B)$ | Suy ra trực tiếp từ $n(A \cup B) = n(A) + n(B) - n(A \cap B)$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart LR
    B1["Bước 1: Xác định phép thử và chọn Ω đồng khả năng"] --> B2["Bước 2: Tính n(Ω) bằng liệt kê / quy tắc đếm / tổ hợp"]
    B2 --> B3{"Biến cố A đếm trực tiếp có dễ?"}
    B3 -- "Có" --> B4["Tính n(A) trực tiếp rồi tính P(A) = n(A) / n(Ω)"]
    B3 -- "Phức tạp (ít nhất...)" --> B5["Xét biến cố đối Ā, tính n(Ā)"]
    B5 --> B6["Tính P(A) = 1 - n(Ā) / n(Ω)"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="2" y="2" width="536" height="276" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" fill="#f8fafc" font-size="14" font-weight="bold" text-anchor="middle" font-family="sans-serif">Thang Đo Xác Suất P(A) Và Quan Hệ Biến Cố Đối</text>

  <!-- Probability scale 0 to 1 -->
  <line x1="60" y1="88" x2="480" y2="88" stroke="#64748b" stroke-width="4" stroke-linecap="round"/>
  <line x1="60" y1="88" x2="270" y2="88" stroke="#38bdf8" stroke-width="4"/>
  <line x1="270" y1="88" x2="480" y2="88" stroke="#22c55e" stroke-width="4"/>

  <circle cx="60" cy="88" r="6" fill="#ef4444"/>
  <circle cx="165" cy="88" r="4" fill="#94a3b8"/>
  <circle cx="270" cy="88" r="6" fill="#38bdf8"/>
  <circle cx="375" cy="88" r="4" fill="#94a3b8"/>
  <circle cx="480" cy="88" r="6" fill="#22c55e"/>

  <text x="60" y="68" fill="#fca5a5" font-size="13" font-weight="bold" text-anchor="middle" font-family="sans-serif">0</text>
  <text x="165" y="68" fill="#cbd5e1" font-size="12" text-anchor="middle" font-family="sans-serif">0,25</text>
  <text x="270" y="68" fill="#38bdf8" font-size="13" font-weight="bold" text-anchor="middle" font-family="sans-serif">0,5</text>
  <text x="375" y="68" fill="#cbd5e1" font-size="12" text-anchor="middle" font-family="sans-serif">0,75</text>
  <text x="480" y="68" fill="#86efac" font-size="13" font-weight="bold" text-anchor="middle" font-family="sans-serif">1</text>

  <text x="60" y="114" fill="#ef4444" font-size="11" font-weight="bold" text-anchor="middle" font-family="sans-serif">P(∅) = 0</text>
  <text x="60" y="130" fill="#94a3b8" font-size="10" text-anchor="middle" font-family="sans-serif">Không thể</text>
  <text x="270" y="114" fill="#38bdf8" font-size="11" font-weight="bold" text-anchor="middle" font-family="sans-serif">50% - 50%</text>
  <text x="480" y="114" fill="#22c55e" font-size="11" font-weight="bold" text-anchor="middle" font-family="sans-serif">P(Ω) = 1</text>
  <text x="480" y="130" fill="#94a3b8" font-size="10" text-anchor="middle" font-family="sans-serif">Chắc chắn</text>

  <!-- Complement bar -->
  <rect x="60" y="162" width="420" height="44" rx="8" fill="#1e293b" stroke="#475569" stroke-width="1.5"/>
  <rect x="62" y="164" width="278" height="40" rx="6" fill="#38bdf8" fill-opacity="0.3" stroke="#38bdf8" stroke-width="1.5"/>
  <rect x="342" y="164" width="136" height="40" rx="6" fill="#f59e0b" fill-opacity="0.3" stroke="#f59e0b" stroke-width="1.5"/>
  <text x="201" y="189" fill="#e0f2fe" font-size="13" font-weight="bold" text-anchor="middle" font-family="sans-serif">P(A) = n(A) / n(Ω)</text>
  <text x="410" y="189" fill="#fef3c7" font-size="13" font-weight="bold" text-anchor="middle" font-family="sans-serif">P(Ā) = 1 - P(A)</text>

  <text x="270" y="238" fill="#e2e8f0" font-size="13" font-weight="bold" text-anchor="middle" font-family="sans-serif">0 ≤ P(A) ≤ 1   và   P(A) + P(Ā) = 1</text>
  <text x="270" y="258" fill="#94a3b8" font-size="11" text-anchor="middle" font-family="sans-serif">Toàn bộ thanh tương ứng không gian mẫu Ω (tổng xác suất bằng 1)</text>
</svg>
<br><em>Hình 1: Thang đo xác suất trên đoạn [0; 1] và phân chia xác suất biến cố đối</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính xác suất bằng phương pháp đếm trực tiếp (Tổ hợp, Chỉnh hợp, Liệt kê)
- **Bước 1:** Xây dựng không gian mẫu $\Omega$ gồm các kết quả **đồng khả năng** và tính $n(\Omega)$.
- **Bước 2:** Phân tích các trường hợp rời nhau tạo nên biến cố $A$, áp dụng quy tắc cộng và quy tắc nhân để tính $n(A)$.
- **Bước 3:** Tính $P(A) = \dfrac{n(A)}{n(\Omega)}$ và rút gọn phân số tối giản.

### Dạng 2: Tính xác suất thông qua biến cố đối $\overline{A}$
- **Dấu hiệu nhận biết:** Đề bài xuất hiện các cụm từ như *"có ít nhất $1$..."*, *"có không quá..."*, *"có cả hai loại..."*, *"khác nhau..."*.
- **Bước 1:** Tính $n(\Omega)$.
- **Bước 2:** Phát biểu chính xác biến cố phủ định $\overline{A}$ và tính $n(\overline{A})$ (thường chỉ gồm $1$ hoặc $2$ trường hợp đơn giản).
- **Bước 3:** Áp dụng $P(A) = 1 - P(\overline{A}) = 1 - \dfrac{n(\overline{A})}{n(\Omega)}$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Gieo đồng thời hai con xúc xắc cân đối và đồng chất. Tính xác suất của các biến cố sau:
a) $A$: *"Tổng số chấm xuất hiện trên hai con xúc xắc bằng $7$"*.  
b) $B$: *"Tích số chấm xuất hiện trên hai con xúc xắc là một số chẵn"*.

**Lời giải chi tiết:**
Mỗi kết quả khi gieo hai con xúc xắc là một cặp có thứ tự $(i; j)$ với $i, j \in \{1, 2, 3, 4, 5, 6\}$. Do hai con xúc xắc cân đối và đồng chất nên $36$ cặp đều đồng khả năng:
$$n(\Omega) = 6 \cdot 6 = 36$$
- **a)** Các cặp có tổng số chấm bằng $7$ là:
  $$A = \{(1;6), (2;5), (3;4), (4;3), (5;2), (6;1)\} \Rightarrow n(A) = 6$$
  Vậy xác suất của biến cố $A$ là:
  $$P(A) = \frac{n(A)}{n(\Omega)} = \frac{6}{36} = \frac{1}{6}$$
- **b)** Xét biến cố đối $\overline{B}$: *"Tích số chấm xuất hiện trên hai con xúc xắc là một số lẻ"*.
  Tích hai số nguyên là số lẻ khi và chỉ khi **cả hai số đều là số lẻ**, tức là $i, j \in \{1, 3, 5\}$.
  Số kết quả thuận lợi cho $\overline{B}$ là: $n(\overline{B}) = 3 \cdot 3 = 9$.
  Suy ra $P(\overline{B}) = \dfrac{9}{36} = \dfrac{1}{4}$. Vậy:
  $$P(B) = 1 - P(\overline{B}) = 1 - \frac{1}{4} = \frac{3}{4}$$

### Ví dụ 2 (Vận dụng)
Một tổ học sinh gồm $6$ bạn nam và $4$ bạn nữ. Giáo viên chọn ngẫu nhiên $4$ bạn trong tổ để tham gia đội tình nguyện. Tính xác suất để $4$ bạn được chọn:
a) Có ít nhất $1$ bạn nữ.  
b) Có cả bạn nam và bạn nữ.

**Lời giải chi tiết:**
Tổng số học sinh trong tổ là $6 + 4 = 10$ bạn. Chọn ngẫu nhiên $4$ bạn từ $10$ bạn nên các cách chọn đều đồng khả năng:
$$n(\Omega) = C_{10}^4 = \frac{10 \cdot 9 \cdot 8 \cdot 7}{4 \cdot 3 \cdot 2 \cdot 1} = 210$$
- **a)** Gọi $A$ là biến cố *"Có ít nhất $1$ bạn nữ"*.
  Biến cố đối $\overline{A}$ là *"Không có bạn nữ nào được chọn"* (tức cả $4$ bạn đều là nam).
  $$n(\overline{A}) = C_6^4 = 15 \Rightarrow P(\overline{A}) = \frac{15}{210} = \frac{1}{14}$$
  Xác suất của biến cố $A$ là:
  $$P(A) = 1 - P(\overline{A}) = 1 - \frac{1}{14} = \frac{13}{14}$$
- **b)** Gọi $B$ là biến cố *"Có cả bạn nam và bạn nữ"*.
  Biến cố đối $\overline{B}$ là *"4 bạn được chọn cùng giới tính"* (cả $4$ đều nam hoặc cả $4$ đều nữ).
  Vì hai trường hợp này xung khắc nhau nên:
  $$n(\overline{B}) = C_6^4 + C_4^4 = 15 + 1 = 16$$
  Vậy xác suất của biến cố $B$ là:
  $$P(B) = 1 - \frac{n(\overline{B})}{n(\Omega)} = 1 - \frac{16}{210} = 1 - \frac{8}{105} = \frac{97}{105}$$
  *(Kiểm tra lại bằng cách đếm trực tiếp: $n(B) = C_6^3 C_4^1 + C_6^2 C_4^2 + C_6^1 C_4^3 = 80 + 90 + 24 = 194 \Rightarrow P(B) = \frac{194}{210} = \frac{97}{105}$.)*

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Bí kíp giải nhanh trắc nghiệm Xác Suất Cổ Điển:**
> 1. **Đồng nhất cách đếm ở tử và mẫu:** Nếu $n(\Omega)$ đếm theo tổ hợp (không thứ tự) thì $n(A)$ bắt buộc cũng phải đếm không thứ tự; nếu đếm theo chỉnh hợp/bộ có thứ tự ở mẫu thì tử cũng phải giữ nguyên thứ tự đó.
> 2. **Kiểm tra điều kiện biên:** Đáp số xác suất luôn nằm trong đoạn $[0; 1]$. Kết quả âm hoặc lớn hơn $1$ chắc chắn sai ở bước đếm $n(A)$ hoặc $n(\Omega)$.
> 3. **Ưu tiên biến cố đối:** Khi thấy *"ít nhất $1$"*, *"có cả A và B"*, tính $1 - P(\overline{A})$ giúp rút ngắn $2$–$3$ lần thời gian làm bài.

---
[⬅ Quay lại danh mục chương](./README.md)
