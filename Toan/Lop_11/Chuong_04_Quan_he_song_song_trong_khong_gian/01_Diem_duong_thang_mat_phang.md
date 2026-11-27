# 📌 Chủ Đề: Điểm, Đường Thẳng Và Mặt Phẳng Trong Không Gian

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương IV: Quan Hệ Song Song Trong Không Gian**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nhận biết được các đối tượng cơ bản trong không gian (điểm, đường thẳng, mặt phẳng) và các quy tắc vẽ hình biểu diễn của một hình không gian.
- Phát biểu và vận dụng được 5 tính chất thừa nhận về quan hệ liên thuộc giữa điểm, đường thẳng và mặt phẳng.
- Nắm vững 3 cách xác định một mặt phẳng duy nhất trong không gian.
- Nhận biết được hình chóp, hình tứ diện; giải thành thạo bài toán tìm giao tuyến của hai mặt phẳng, tìm giao điểm của đường thẳng với mặt phẳng và chứng minh ba điểm thẳng hàng.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Khái niệm mở đầu và cách biểu diễn
- **Mặt phẳng:** Không có bề dày và không có giới hạn. Kí hiệu bằng chữ cái in hoa hoặc chữ Hi Lạp đặt trong ngoặc: $(P), (Q), (\alpha), (\beta)$.
- **Quan hệ liên thuộc:**
  - Điểm $A$ thuộc mặt phẳng $(P)$: $A \in (P)$; điểm $B$ không thuộc $(P)$: $B \notin (P)$.
  - Đường thẳng $d$ nằm trong $(P)$: $d \subset (P)$; không nằm trong $(P)$: $d \not\subset (P)$.
- **Quy tắc vẽ hình biểu diễn:** Dùng **nét liền** vẽ các cạnh nhìn thấy và **nét đứt** (`---`) vẽ các cạnh bị che khuất. Hình bình hành thường dùng để biểu diễn một mặt phẳng.

### 2. Các tính chất thừa nhận của hình học không gian
1. **Tính chất 1:** Có một và chỉ một đường thẳng đi qua hai điểm phân biệt cho trước.
2. **Tính chất 2:** Có một và chỉ một mặt phẳng đi qua ba điểm không thẳng hàng cho trước.
3. **Tính chất 3:** Nếu một đường thẳng có hai điểm phân biệt thuộc một mặt phẳng thì mọi điểm của đường thẳng đều thuộc mặt phẳng đó:
   $$A \in (P), B \in (P), A \neq B \implies AB \subset (P)$$
4. **Tính chất 4:** Tồn tại bốn điểm không cùng thuộc một mặt phẳng.
5. **Tính chất 5:** Nếu hai mặt phẳng phân biệt có một điểm chung thì chúng có một đường thẳng chung duy nhất chứa tất cả các điểm chung của hai mặt phẳng đó. Đường thẳng chung đó gọi là **giao tuyến** của hai mặt phẳng, kí hiệu $d = (P) \cap (Q)$.
6. **Tính chất 6:** Trên mỗi mặt phẳng, các kết quả đã biết của hình học phẳng đều đúng.

### 3. Ba cách xác định một mặt phẳng
| Cách | Điều kiện xác định | Kí hiệu mặt phẳng |
| :--- | :--- | :--- |
| **Cách 1** | Ba điểm $A, B, C$ không thẳng hàng | $(ABC)$ |
| **Cách 2** | Một đường thẳng $d$ và một điểm $A \notin d$ | $(A, d)$ |
| **Cách 3** | Hai đường thẳng cắt nhau $a$ và $b$ | $(a, b)$ |

### 4. Hình chóp và hình tứ diện
- **Hình chóp $S.A_1A_2\dots A_n$:** Gồm đáy là đa giác lồi $A_1A_2\dots A_n$ và $n$ mặt bên là các tam giác chung đỉnh $S$ ($S$ nằm ngoài mặt phẳng đáy).
- **Hình tứ diện $ABCD$:** Là hình chóp có đáy là tam giác (gồm 4 đỉnh, 6 cạnh, 4 mặt tam giác). Hai cạnh không có điểm chung gọi là hai cạnh đối diện.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

- **Điều kiện đường thẳng nằm trong mặt phẳng:**
  $$A \in d,\; B \in d,\; A \neq B \text{ và } A, B \in (P) \implies d \subset (P)$$
- **Xác định giao tuyến hai mặt phẳng phân biệt $(P)$ và $(Q)$:**
  $$\begin{cases} A \in (P) \cap (Q) \\ B \in (P) \cap (Q) \quad (A \neq B) \end{cases} \implies (P) \cap (Q) = AB$$
- **Điều kiện ba điểm $A, B, C$ thẳng hàng trong không gian:**
  $$\begin{cases} A, B, C \in (P) \\ A, B, C \in (Q) \\ (P) \neq (Q) \end{cases} \implies A, B, C \in d = (P) \cap (Q) \text{ (thẳng hàng)}$$
- **Công thức đếm yếu tố của hình chóp $n$-giác ($n \ge 3$):**
  - Số đỉnh: $n + 1$; số mặt: $n + 1$; số cạnh: $2n$.

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Điểm - Đường thẳng - Mặt phẳng"] --> B["5 Tính chất thừa nhận"]
    A --> C["3 Cách xác định mặt phẳng"]
    A --> D["3 Bài toán cơ bản"]
    C --> C1["3 điểm không thẳng hàng"]
    C --> C2["1 điểm và 1 đường thẳng không chứa nó"]
    C --> C3["2 đường thẳng cắt nhau"]
    D --> D1["Tìm giao tuyến: tìm 2 điểm chung phân biệt"]
    D --> D2["Tìm giao điểm d và P: chọn Q chứa d, tìm giao tuyến"]
    D --> D3["Chứng minh thẳng hàng: chỉ ra cùng thuộc 2 mặt phẳng"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" fill="#f8fafc" font-size="15" font-weight="bold" text-anchor="middle">Minh họa Giao tuyến d = (P) ∩ (Q) và Giao điểm M = a ∩ (P)</text>
  <!-- Mặt phẳng (P) -->
  <polygon points="60,210 230,210 290,150 120,150" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/>
  <text x="85" y="198" fill="#38bdf8" font-size="13" font-weight="bold">(P)</text>
  <!-- Mặt phẳng (Q) -->
  <polygon points="150,180 260,180 260,65 150,65" fill="#22c55e" fill-opacity="0.15" stroke="#22c55e" stroke-width="2"/>
  <text x="240" y="85" fill="#22c55e" font-size="13" font-weight="bold">(Q)</text>
  <!-- Giao tuyến d -->
  <line x1="130" y1="180" x2="280" y2="180" stroke="#f59e0b" stroke-width="3"/>
  <circle cx="170" cy="180" r="4" fill="#f59e0b"/>
  <circle cx="240" cy="180" r="4" fill="#f59e0b"/>
  <text x="170" y="196" fill="#f59e0b" font-size="12" text-anchor="middle">A</text>
  <text x="240" y="196" fill="#f59e0b" font-size="12" text-anchor="middle">B</text>
  <text x="275" y="172" fill="#f59e0b" font-size="12" font-weight="bold">d</text>
  <!-- Đường thẳng a cắt (P) -->
  <polygon points="330,220 490,220 520,145 360,145" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/>
  <text x="355" y="208" fill="#38bdf8" font-size="13" font-weight="bold">(P)</text>
  <line x1="400" y1="70" x2="435" y2="182" stroke="#ef4444" stroke-width="2.5"/>
  <line x1="435" y1="182" x2="450" y2="230" stroke="#ef4444" stroke-width="2" stroke-dasharray="5,4"/>
  <line x1="450" y1="230" x2="462" y2="265" stroke="#ef4444" stroke-width="2.5"/>
  <circle cx="435" cy="182" r="4.5" fill="#f59e0b"/>
  <text x="450" y="178" fill="#f59e0b" font-size="13" font-weight="bold">M</text>
  <text x="410" y="85" fill="#ef4444" font-size="13" font-weight="bold">a</text>
  <text x="425" y="255" fill="#94a3b8" font-size="11" text-anchor="middle">a ∩ (P) = {M}</text>
</svg>
<br><em>Hình 1: Giao tuyến của hai mặt phẳng và giao điểm của đường thẳng với mặt phẳng</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tìm giao tuyến của hai mặt phẳng $(P)$ và $(Q)$
- **Bước 1:** Tìm điểm chung thứ nhất $A \in (P) \cap (Q)$ (thường là đỉnh chung có sẵn trên hình).
- **Bước 2:** Tìm cặp đường thẳng $a \subset (P)$ và $b \subset (Q)$ cùng nằm trong một mặt phẳng phụ $(R)$ và cắt nhau tại $B$. Khi đó $B \in (P) \cap (Q)$.
- **Bước 3:** Kết luận giao tuyến là đường thẳng $AB$.

### Dạng 2: Tìm giao điểm của đường thẳng $d$ và mặt phẳng $(P)$
- **Trường hợp 1 (có sẵn đường cắt):** Tìm đường thẳng $a \subset (P)$ đồng phẳng với $d$ sao cho $d$ cắt $a$ tại $M$. Khi đó $M = d \cap (P)$.
- **Trường hợp 2 (chưa có sẵn):**
  - **Bước 1:** Chọn một mặt phẳng phụ $(Q)$ chứa $d$.
  - **Bước 2:** Tìm giao tuyến $a = (P) \cap (Q)$.
  - **Bước 3:** Trong $(Q)$, gọi $M = d \cap a$. Kết luận $M = d \cap (P)$.

### Dạng 3: Chứng minh ba điểm thẳng hàng
- **Phương pháp:** Chứng minh ba điểm đó cùng thuộc hai mặt phẳng phân biệt $(P)$ và $(Q)$. Theo Tính chất 5, chúng cùng nằm trên giao tuyến $(P) \cap (Q)$ nên thẳng hàng.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là tứ giác lồi với các cặp cạnh đối không song song. Tìm giao tuyến của hai mặt phẳng $(SAB)$ và $(SCD)$.

**Lời giải:**
- Điểm chung thứ nhất: $S \in (SAB) \cap (SCD)$.
- Trong mặt phẳng đáy $(ABCD)$, vì $AB$ và $CD$ không song song nên chúng cắt nhau tại điểm $E = AB \cap CD$.
- Ta có:
  $$\begin{cases} E \in AB \subset (SAB) \implies E \in (SAB) \\ E \in CD \subset (SCD) \implies E \in (SCD) \end{cases} \implies E \in (SAB) \cap (SCD)$$
- Vậy $(SAB) \cap (SCD) = SE$.

### Ví dụ 2 (Vận dụng)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình bình hành tâm $O$. Gọi $M$ là trung điểm của cạnh $SC$. Tìm giao điểm $I$ của đường thẳng $AM$ và mặt phẳng $(SBD)$, từ đó tính tỉ số $\frac{IA}{IM}$.

**Lời giải:**
- Chọn mặt phẳng phụ $(SAC)$ chứa đường thẳng $AM$.
- Tìm giao tuyến $(SAC) \cap (SBD)$:
  - Ta có $S \in (SAC) \cap (SBD)$.
  - Trong $(ABCD)$, $O = AC \cap BD \implies O \in (SAC) \cap (SBD)$.
  - Suy ra $(SAC) \cap (SBD) = SO$.
- Trong mặt phẳng $(SAC)$, gọi $I = AM \cap SO$. Vì $SO \subset (SBD)$ nên $I = AM \cap (SBD)$.
- Xét $\triangle SAC$: $O$ là trung điểm $AC$ (tính chất hình bình hành) và $M$ là trung điểm $SC$ (giả thiết). Do đó $SO$ và $AM$ là hai đường trung tuyến của $\triangle SAC$, cắt nhau tại $I$ nên $I$ là trọng tâm $\triangle SAC$.
- Theo tính chất trọng tâm tam giác, ta có:
  $$\frac{IA}{IM} = 2$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Muốn chứng minh đường thẳng nằm trong mặt phẳng:** Chỉ ra **2 điểm phân biệt** của đường thẳng cùng thuộc mặt phẳng.
> - **Muốn tìm giao điểm $d \cap (P)$:** Ép $d$ vào mặt phẳng phụ $(Q)$ dễ tìm giao tuyến với $(P)$ nhất (thường là mặt bên hoặc mặt chéo của hình chóp).
> - **Lỗi sai cần tránh:** Cho hai đường thẳng cắt nhau khi chúng **không đồng phẳng** (ví dụ nối bừa $SA$ cắt $BC$ trong hình chóp là sai vì chúng chéo nhau).

[⬅ Quay lại danh mục chương](./README.md)
