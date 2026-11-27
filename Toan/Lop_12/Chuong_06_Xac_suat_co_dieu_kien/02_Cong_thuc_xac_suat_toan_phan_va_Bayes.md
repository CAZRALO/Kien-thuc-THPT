# 📌 Chủ Đề: Công Thức Xác Suất Toàn Phần Và Công Thức Bayes

> **Chương trình:** Toán Học 12 (GDPT 2018)  
> **Chương VI: Xác Suất Có Điều Kiện**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Thiết lập và hiểu ý nghĩa của **công thức xác suất toàn phần** (cho $2$ biến cố đối lập và mở rộng cho hệ biến cố đầy đủ).
- Hiểu và vận dụng **công thức Bayes** để tính xác suất hậu nghiệm ("tính ngược" xác suất của nguyên nhân khi đã biết kết quả).
- Vận dụng linh hoạt sơ đồ hình cây kết hợp công thức xác suất toàn phần và công thức Bayes để giải quyết các bài toán thực tiễn, đặc biệt là bài toán chẩn đoán y khoa và kiểm định chất lượng.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Công thức xác suất toàn phần
Cho hai biến cố $A$ và $B$ với $0 < P(A) < 1$. Khi đó mọi kết quả làm $B$ xảy ra hoặc cùng xảy ra với $A$, hoặc cùng xảy ra với $\overline{A}$, tức $B = (B \cap A) \cup (B \cap \overline{A})$ với hai tập thành phần xung khắc nhau. Áp dụng tính chất cộng và công thức nhân xác suất, ta có **công thức xác suất toàn phần**:
$$P(B) = P(A) \cdot P(B \mid A) + P(\overline{A}) \cdot P(B \mid \overline{A})$$

- **Mở rộng cho $n$ nhánh (hệ biến cố đầy đủ):** Nếu $A_1, A_2, \dots, A_n$ đôi một xung khắc, hợp của chúng bằng $\Omega$ và $P(A_i) > 0$ với mọi $i$, thì:
  $$P(B) = \sum_{i=1}^{n} P(A_i) \cdot P(B \mid A_i)$$

### 2. Công thức Bayes
Khi biến cố $B$ đã xảy ra ($P(B) > 0$), ta muốn tính xác suất của giả thuyết $A$ (với $P(A) > 0$). Kết hợp định nghĩa xác suất có điều kiện và công thức xác suất toàn phần, ta có **công thức Bayes**:
$$P(A \mid B) = \frac{P(A) \cdot P(B \mid A)}{P(B)} = \frac{P(A) \cdot P(B \mid A)}{P(A) \cdot P(B \mid A) + P(\overline{A}) \cdot P(B \mid \overline{A})}$$

- **Ý nghĩa trực giác:**
  - $P(A)$ gọi là *xác suất tiền nghiệm* (ước lượng ban đầu trước khi có thông tin $B$).
  - $P(A \mid B)$ gọi là *xác suất hậu nghiệm* (cập nhật lại khả năng xảy ra $A$ sau khi đã quan sát thấy kết quả $B$).

### 3. Thuật ngữ trong bài toán chẩn đoán y khoa
Xét biến cố $D$: *"Người được kiểm tra mắc bệnh"*, $\overline{D}$: *"Không mắc bệnh"*; $T$: *"Kết quả xét nghiệm dương tính"*, $\overline{T}$: *"Kết quả xét nghiệm âm tính"*:

| Khái niệm | Kí hiệu xác suất | Ý nghĩa thực tế |
| :--- | :--- | :--- |
| **Tỉ lệ mắc bệnh** | $P(D)$ | Tỉ lệ người thực sự mắc bệnh trong cộng đồng |
| **Độ nhạy** | $P(T \mid D)$ | Khả năng xét nghiệm báo dương tính đúng khi người đó mắc bệnh |
| **Độ đặc hiệu** | $P(\overline{T} \mid \overline{D})$ | Khả năng xét nghiệm báo âm tính đúng khi người đó khỏe mạnh |
| **Dương tính giả** | $P(T \mid \overline{D}) = 1 - P(\overline{T} \mid \overline{D})$ | Người khỏe mạnh nhưng xét nghiệm lại báo dương tính |
| **Giá trị tiên đoán dương** | $P(D \mid T)$ | Xác suất người có kết quả dương tính thực sự mắc bệnh (tính bằng Bayes) |

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Tên công thức | Biểu thức toán học | Ghi chú sử dụng |
| :--- | :--- | :--- |
| **Xác suất toàn phần (2 nhánh)** | $$P(B) = P(A)P(B \mid A) + P(\overline{A})P(B \mid \overline{A})$$ | Dùng khi tính xác suất kết quả $B$ qua 2 trường hợp $A, \overline{A}$ |
| **Xác suất toàn phần ($n$ nhánh)** | $$P(B) = \sum_{i=1}^{n} P(A_i)P(B \mid A_i)$$ | $\{A_1, \dots, A_n\}$ là hệ biến cố đầy đủ |
| **Công thức Bayes (2 nhánh)** | $$P(A \mid B) = \frac{P(A)P(B \mid A)}{P(A)P(B \mid A) + P(\overline{A})P(B \mid \overline{A})}$$ | Tử số là tích nhánh $A \to B$; mẫu số là $P(B)$ |
| **Công thức Bayes ($n$ nhánh)** | $$P(A_k \mid B) = \frac{P(A_k)P(B \mid A_k)}{\sum_{i=1}^{n} P(A_i)P(B \mid A_i)}$$ | Dùng khi có $n$ nguồn/nguyên nhân khác nhau |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart LR
    B1["1. Phân hoạch hệ A và A đối"] --> B2["2. Đọc P(A), P(A đối) và xác suất điều kiện"]
    B2 --> B3["3. Tính P(B) bằng công thức toàn phần"]
    B3 --> B4["4. Tính ngược P(A|B) bằng công thức Bayes"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="2" y="2" width="536" height="276" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="26" fill="#f8fafc" font-size="14" font-weight="bold" text-anchor="middle">Sơ đồ hình cây: Công thức Toàn phần &amp; Công thức Bayes</text>
  <!-- Gốc -->
  <circle cx="44" cy="140" r="6" fill="#f8fafc"/>
  <text x="24" y="144" fill="#cbd5e1" font-size="12" font-weight="bold">Ω</text>
  <!-- Nhánh tầng 1 -->
  <line x1="44" y1="140" x2="170" y2="80" stroke="#38bdf8" stroke-width="2.5"/>
  <line x1="44" y1="140" x2="170" y2="200" stroke="#38bdf8" stroke-width="2.5"/>
  <text x="95" y="96" fill="#38bdf8" font-size="12">P(A)</text>
  <text x="95" y="192" fill="#38bdf8" font-size="12">P(A')</text>
  <circle cx="170" cy="80" r="6" fill="#38bdf8"/>
  <circle cx="170" cy="200" r="6" fill="#38bdf8"/>
  <text x="170" y="64" fill="#38bdf8" font-size="13" font-weight="bold" text-anchor="middle">A</text>
  <text x="170" y="222" fill="#38bdf8" font-size="13" font-weight="bold" text-anchor="middle">A'</text>
  <!-- Nhánh tầng 2 từ A -->
  <line x1="170" y1="80" x2="310" y2="54" stroke="#22c55e" stroke-width="2.5"/>
  <line x1="170" y1="80" x2="310" y2="110" stroke="#64748b" stroke-width="1.6" stroke-dasharray="4 3"/>
  <circle cx="310" cy="54" r="5" fill="#22c55e"/>
  <circle cx="310" cy="110" r="4" fill="#64748b"/>
  <text x="235" y="57" fill="#22c55e" font-size="11">P(B|A)</text>
  <text x="235" y="110" fill="#94a3b8" font-size="11">P(B'|A)</text>
  <text x="322" y="58" fill="#22c55e" font-size="12" font-weight="bold">B : P(A)P(B|A)</text>
  <text x="322" y="114" fill="#94a3b8" font-size="11">B' : P(A)P(B'|A)</text>
  <!-- Nhánh tầng 2 từ A' -->
  <line x1="170" y1="200" x2="310" y2="170" stroke="#f59e0b" stroke-width="2.5"/>
  <line x1="170" y1="200" x2="310" y2="228" stroke="#64748b" stroke-width="1.6" stroke-dasharray="4 3"/>
  <circle cx="310" cy="170" r="5" fill="#f59e0b"/>
  <circle cx="310" cy="228" r="4" fill="#64748b"/>
  <text x="235" y="174" fill="#f59e0b" font-size="11">P(B|A')</text>
  <text x="235" y="228" fill="#94a3b8" font-size="11">P(B'|A')</text>
  <text x="322" y="174" fill="#f59e0b" font-size="12" font-weight="bold">B : P(A')P(B|A')</text>
  <text x="322" y="232" fill="#94a3b8" font-size="11">B' : P(A')P(B'|A')</text>
  <!-- Hộp tóm tắt công thức -->
  <rect x="28" y="244" width="484" height="26" rx="6" fill="#1e293b" stroke="#334155" stroke-width="1"/>
  <text x="270" y="261" fill="#e2e8f0" font-size="11" text-anchor="middle">Toàn phần: P(B) = Nhánh xanh + Nhánh vàng  |  Bayes: P(A|B) = Nhánh xanh / P(B)</text>
</svg>
<br><em>Hình 1: Mô hình cây hai tầng minh họa công thức xác suất toàn phần và công thức Bayes</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính xác suất theo công thức xác suất toàn phần
- **Bước 1:** Nhận diện các tình huống phân chia theo nhóm/nguồn ban đầu ($A_1, A_2, \dots, A_n$ hoặc $A, \overline{A}$) và sự kiện xảy ra ở bước sau ($B$).
- **Bước 2:** Liệt kê xác suất tiên nghiệm $P(A_i)$ và xác suất có điều kiện $P(B \mid A_i)$.
- **Bước 3:** Cộng tích từng cặp tương ứng: $P(B) = \sum P(A_i) P(B \mid A_i)$.

### Dạng 2: Bài toán tính ngược xác suất bằng công thức Bayes
- **Bước 1:** Tính $P(B)$ theo công thức xác suất toàn phần (tổng tất cả các nhánh dẫn đến $B$).
- **Bước 2:** Xác định nhánh cụ thể cần tìm $A_k \cap B$, tính tử số $P(A_k) \cdot P(B \mid A_k)$.
- **Bước 3:** Chia tử số cho $P(B)$ để được $P(A_k \mid B)$.

### Dạng 3: Bài toán chẩn đoán y khoa (Sàng lọc bệnh)
- **Bước 1:** Đặt biến cố $D$ (*mắc bệnh*), $\overline{D}$ (*không mắc bệnh*), $T$ (*dương tính*), $\overline{T}$ (*âm tính*).
- **Bước 2:** Chuyển dữ kiện đề bài cẩn thận:
  - *Độ nhạy* $\rightarrow P(T \mid D)$.
  - *Độ đặc hiệu* $\rightarrow P(\overline{T} \mid \overline{D}) \Rightarrow$ *Dương tính giả*: $P(T \mid \overline{D}) = 1 - P(\overline{T} \mid \overline{D})$.
- **Bước 3:** Tính $P(T)$ toàn phần rồi dùng công thức Bayes tính $P(D \mid T)$ (hoặc $P(\overline{D} \mid \overline{T})$).

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Một nhà máy có hai dây chuyền sản xuất cùng một loại linh kiện. Dây chuyền I sản xuất $60\%$ tổng sản lượng với tỉ lệ phế phẩm là $2\%$; dây chuyền II sản xuất $40\%$ tổng sản lượng với tỉ lệ phế phẩm là $5\%$. Chọn ngẫu nhiên một linh kiện từ kho của nhà máy.  
a) Tính xác suất để linh kiện được chọn là phế phẩm.  
b) Biết rằng linh kiện được chọn là phế phẩm, tính xác suất để linh kiện đó do dây chuyền I sản xuất.

**Lời giải:**  
Gọi $A_1$ là biến cố *"Linh kiện do dây chuyền I sản xuất"*, $A_2 = \overline{A_1}$ là biến cố *"Linh kiện do dây chuyền II sản xuất"*, $B$ là biến cố *"Linh kiện được chọn là phế phẩm"*.  
Theo giả thiết ta có:
$$P(A_1) = 0{,}6; \quad P(A_2) = 0{,}4; \quad P(B \mid A_1) = 0{,}02; \quad P(B \mid A_2) = 0{,}05$$
a) Áp dụng công thức xác suất toàn phần, xác suất để linh kiện được chọn là phế phẩm là:
$$P(B) = P(A_1) \cdot P(B \mid A_1) + P(A_2) \cdot P(B \mid A_2) = 0{,}6 \cdot 0{,}02 + 0{,}4 \cdot 0{,}05 = 0{,}012 + 0{,}020 = 0{,}032$$

b) Áp dụng công thức Bayes, xác suất linh kiện phế phẩm đó do dây chuyền I sản xuất là:
$$P(A_1 \mid B) = \frac{P(A_1) \cdot P(B \mid A_1)}{P(B)} = \frac{0{,}012}{0{,}032} = \frac{3}{8} = 0{,}375$$

### Ví dụ 2 (Vận dụng – Chẩn đoán y khoa)
Một loại xét nghiệm nhanh dùng để tầm soát bệnh X có độ nhạy là $95\%$ (nếu người mắc bệnh thì $95\%$ cho kết quả dương tính) và độ đặc hiệu là $98\%$ (nếu người không mắc bệnh thì $98\%$ cho kết quả âm tính). Biết rằng tỉ lệ người mắc bệnh X trong cộng đồng là $1\%$. Chọn ngẫu nhiên một người đi làm xét nghiệm.  
a) Tính xác suất để người đó nhận được kết quả xét nghiệm dương tính.  
b) Giả sử người đó nhận kết quả dương tính, tính xác suất để người đó thực sự mắc bệnh X (làm tròn đến hàng phần nghìn).

**Lời giải:**  
Gọi $D$ là biến cố *"Người được chọn mắc bệnh X"*, $\overline{D}$ là biến cố *"Người được chọn không mắc bệnh X"*, $T$ là biến cố *"Kết quả xét nghiệm dương tính"*.  
Theo đề bài:
- Tỉ lệ mắc bệnh: $P(D) = 0{,}01 \Rightarrow P(\overline{D}) = 1 - 0{,}01 = 0{,}99$.
- Độ nhạy: $P(T \mid D) = 0{,}95$.
- Độ đặc hiệu: $P(\overline{T} \mid \overline{D}) = 0{,}98 \Rightarrow$ Tỉ lệ dương tính giả: $P(T \mid \overline{D}) = 1 - 0{,}98 = 0{,}02$.

a) Áp dụng công thức xác suất toàn phần, xác suất để người đó có kết quả dương tính là:
$$P(T) = P(D) \cdot P(T \mid D) + P(\overline{D}) \cdot P(T \mid \overline{D}) = 0{,}01 \cdot 0{,}95 + 0{,}99 \cdot 0{,}02 = 0{,}0095 + 0{,}0198 = 0{,}0293$$

b) Áp dụng công thức Bayes, xác suất người có kết quả dương tính thực sự mắc bệnh X là:
$$P(D \mid T) = \frac{P(D) \cdot P(T \mid D)}{P(T)} = \frac{0{,}0095}{0{,}0293} = \frac{95}{293} \approx 0{,}324$$
*(Nhận xét thực tế: Dù bộ xét nghiệm có độ chính xác cao, nhưng vì bệnh hiếm gặp nên tỉ lệ dương tính giả đáng kể, khiến người dương tính chỉ có khoảng $32{,}4\%$ khả năng thực sự mắc bệnh và cần xét nghiệm khẳng định lại.)*

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **1. Phân biệt nhanh khi đọc đề:**
> - **Xác suất toàn phần:** Biết các nhánh đầu vào $A, \overline{A}$, hỏi xác suất chung của kết quả $B$ ở cuối quá trình.
> - **Công thức Bayes:** Đã biết kết quả $B$ xảy ra, hỏi ngược lại xác suất rơi vào nhánh $A$ ban đầu: $P(A \mid B) = \frac{\text{Nhánh } A \cap B}{\text{Tổng các nhánh ra } B}$.
>
> **2. Cạm bẫy thường gặp trong bài toán y khoa:**
> - **Độ đặc hiệu** là $P(\overline{T} \mid \overline{D})$ (âm tính khi khỏe), **không phải** $P(T \mid \overline{D})$! Phải lấy $1 - \text{độ đặc hiệu}$ để ra xác suất dương tính giả $P(T \mid \overline{D})$.
> - Không được nhầm $P(D \mid T)$ (khả năng mắc bệnh khi dương tính) với $P(T \mid D)$ (độ nhạy).

---
[⬅ Quay lại danh mục chương](./README.md)
