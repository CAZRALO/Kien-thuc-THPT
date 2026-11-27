# 📌 Chủ Đề: Tập Hợp Và Các Phép Toán Giao, Hợp, Hiệu, Phần Bù

> **Chương trình:** Toán Học 10 (GDPT 2018)  
> **Chương I: Mệnh Đề và Tập Hợp**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Biểu diễn được tập hợp bằng hai cách (liệt kê các phần tử và chỉ ra tính chất đặc trưng); nhận biết tập rỗng, tập con và hai tập hợp bằng nhau.
- Biểu diễn được các tập con thường dùng của tập số thực $\mathbb{R}$ (khoảng, đoạn, nửa khoảng) trên trục số.
- Thực hiện thành thạo các phép toán giao, hợp, hiệu, phần bù của các tập hợp và vận dụng biểu đồ Ven giải quyết bài toán thực tế.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Tập hợp, tập con và hai tập hợp bằng nhau
- **Cách xác định tập hợp:** Liệt kê các phần tử (ví dụ $A = \{1; 2; 3\}$) hoặc chỉ ra tính chất đặc trưng (ví dụ $A = \{x \in \mathbb{N}^* \mid x \le 3\}$). Tập không chứa phần tử nào gọi là **tập rỗng**, kí hiệu $\varnothing$.
- **Tập con ($A \subset B$):** Mọi phần tử thuộc $A$ đều thuộc $B$, tức là $\forall x, x \in A \Rightarrow x \in B$. Quy ước: $\varnothing \subset A$ và $A \subset A$ với mọi tập $A$.
- **Hai tập hợp bằng nhau ($A = B$):** Khi $A \subset B$ và $B \subset A$.

### 2. Các tập hợp số và tập con thường dùng của $\mathbb{R}$
- Quan hệ bao hàm giữa các tập số: $\mathbb{N}^* \subset \mathbb{N} \subset \mathbb{Z} \subset \mathbb{Q} \subset \mathbb{R}$.
- Bảng các tập con của $\mathbb{R}$ (với $a < b$):

| Tên gọi | Kí hiệu | Tập hợp | Biểu diễn trục số |
| :--- | :---: | :---: | :--- |
| Khoảng | $(a; b)$ | $\{x \in \mathbb{R} \mid a < x < b\}$ | Ngoặc tròn tại $a$ và $b$ |
| Đoạn | $[a; b]$ | $\{x \in \mathbb{R} \mid a \le x \le b\}$ | Ngoặc vuông tại $a$ và $b$ |
| Nửa khoảng | $[a; b)$ hoặc $(a; b]$ | $\{x \in \mathbb{R} \mid a \le x < b\}$ hoặc $\{x \in \mathbb{R} \mid a < x \le b\}$ | Một đầu vuông, một đầu tròn |
| Khoảng vô cực | $(-\infty; a)$ hoặc $(a; +\infty)$ | $\{x \in \mathbb{R} \mid x < a\}$ hoặc $\{x \in \mathbb{R} \mid x > a\}$ | Mũi tên về phía vô cực |

### 3. Các phép toán trên tập hợp
- **Phép giao ($A \cap B$):** Tập hợp gồm các phần tử thuộc **cả $A$ và $B$**.
- **Phép hợp ($A \cup B$):** Tập hợp gồm các phần tử thuộc **$A$ hoặc $B$** (lấy cả phần chung lẫn phần riêng).
- **Phép hiệu ($A \setminus B$):** Tập hợp gồm các phần tử **thuộc $A$ nhưng không thuộc $B$**.
- **Phần bù ($C_E A$):** Khi $A \subset E$, phần bù của $A$ trong $E$ là hiệu $E \setminus A$, kí hiệu $C_E A$.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

**Định nghĩa đại số các phép toán tập hợp:**
$$A \cap B = \{x \mid x \in A \text{ và } x \in B\} \qquad A \cup B = \{x \mid x \in A \text{ hoặc } x \in B\}$$
$$A \setminus B = \{x \mid x \in A \text{ và } x \notin B\} \qquad C_E A = E \setminus A \quad (\text{với } A \subset E)$$

**Công thức đếm số tập con và số phần tử:**
- Tập hợp $A$ có $n$ phần tử ($n(A) = n$) thì có đúng **$2^n$ tập con** (kể cả $\varnothing$ và chính $A$).
- **Nguyên lý bù trừ cho hai tập hợp hữu hạn $A, B$:**
$$n(A \cup B) = n(A) + n(B) - n(A \cap B)$$
- Mở rộng cho ba tập hợp: $n(A \cup B \cup C) = n(A) + n(B) + n(C) - n(A \cap B) - n(B \cap C) - n(C \cap A) + n(A \cap B \cap C)$.

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart LR
    T["Phép toán tập hợp"] --> G["Giao: A ∩ B (lấy phần CHUNG)"]
    T --> H["Hợp: A ∪ B (lấy TẤT CẢ)"]
    T --> E["Hiệu: A \ B (thuộc A, bỏ B)"]
    E -- "Khi A ⊂ E" --> P["Phần bù: C_E(A) = E \ A"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="26" fill="#38bdf8" font-size="14" font-weight="bold" text-anchor="middle" font-family="sans-serif">BIỂU ĐỒ VEN &amp; TRỤC SỐ MINH HỌA PHÉP TOÁN TẬP HỢP</text>
  <rect x="20" y="42" width="245" height="145" rx="8" fill="#1e293b" stroke="#334155"/>
  <text x="142" y="60" fill="#cbd5e1" font-size="12" font-weight="bold" text-anchor="middle" font-family="sans-serif">Biểu đồ Ven (Giao &amp; Hiệu)</text>
  <circle cx="112" cy="116" r="46" fill="#38bdf8" fill-opacity="0.28" stroke="#38bdf8" stroke-width="2"/>
  <circle cx="172" cy="116" r="46" fill="#22c55e" fill-opacity="0.28" stroke="#22c55e" stroke-width="2"/>
  <text x="84" y="120" fill="#38bdf8" font-size="12" font-weight="bold" text-anchor="middle" font-family="sans-serif">A \ B</text>
  <text x="142" y="120" fill="#f59e0b" font-size="12" font-weight="bold" text-anchor="middle" font-family="sans-serif">A ∩ B</text>
  <text x="200" y="120" fill="#22c55e" font-size="12" font-weight="bold" text-anchor="middle" font-family="sans-serif">B \ A</text>
  <text x="142" y="177" fill="#94a3b8" font-size="11" text-anchor="middle" font-family="sans-serif">A ∪ B = toàn bộ phần tô màu</text>
  <rect x="278" y="42" width="242" height="145" rx="8" fill="#1e293b" stroke="#334155"/>
  <text x="399" y="60" fill="#cbd5e1" font-size="12" font-weight="bold" text-anchor="middle" font-family="sans-serif">Trục số: A = [-3; 4), B = (1; 6]</text>
  <line x1="295" y1="95" x2="505" y2="95" stroke="#64748b" stroke-width="2"/>
  <line x1="325" y1="95" x2="435" y2="95" stroke="#38bdf8" stroke-width="5"/>
  <text x="325" y="99" fill="#38bdf8" font-size="16" font-weight="bold" text-anchor="middle" font-family="monospace">[</text>
  <text x="435" y="99" fill="#38bdf8" font-size="16" font-weight="bold" text-anchor="middle" font-family="monospace">)</text>
  <text x="325" y="82" fill="#cbd5e1" font-size="11" text-anchor="middle" font-family="sans-serif">-3</text>
  <text x="435" y="82" fill="#cbd5e1" font-size="11" text-anchor="middle" font-family="sans-serif">4</text>
  <line x1="295" y1="142" x2="505" y2="142" stroke="#64748b" stroke-width="2"/>
  <line x1="385" y1="142" x2="480" y2="142" stroke="#22c55e" stroke-width="5"/>
  <text x="385" y="146" fill="#22c55e" font-size="16" font-weight="bold" text-anchor="middle" font-family="monospace">(</text>
  <text x="480" y="146" fill="#22c55e" font-size="16" font-weight="bold" text-anchor="middle" font-family="monospace">]</text>
  <text x="385" y="129" fill="#cbd5e1" font-size="11" text-anchor="middle" font-family="sans-serif">1</text>
  <text x="480" y="129" fill="#cbd5e1" font-size="11" text-anchor="middle" font-family="sans-serif">6</text>
  <text x="399" y="177" fill="#f59e0b" font-size="11.5" font-weight="bold" text-anchor="middle" font-family="sans-serif">A ∩ B = (1; 4)  |  A ∪ B = [-3; 6]</text>
  <rect x="20" y="198" width="500" height="66" rx="8" fill="#1e293b" stroke="#334155"/>
  <text x="270" y="222" fill="#ef4444" font-size="12.5" font-weight="bold" text-anchor="middle" font-family="sans-serif">Quy tắc đổi ngoặc khi lấy Hiệu / Phần bù trên trục số:</text>
  <text x="270" y="246" fill="#cbd5e1" font-size="12" text-anchor="middle" font-family="sans-serif">Đầu mút thuộc B bị bỏ đi =&gt; "(" đổi thành "[", ")" đổi thành "]" (và ngược lại)</text>
</svg>
<br><em>Hình 1: Biểu đồ Ven và biểu diễn các phép toán khoảng, đoạn trên trục số thực.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

- **Dạng 1: Xác định tập hợp và thực hiện phép toán trên tập hữu hạn**
  - *Bước 1:* Chuyển các tập hợp từ dạng tính chất đặc trưng sang dạng liệt kê (chú ý tập số: $\mathbb{N}, \mathbb{Z}, \mathbb{R}$).
  - *Bước 2:* Lần lượt xác định phần chung ($A \cap B$), gộp phần tử không trùng ($A \cup B$), gạch bỏ phần tử của $B$ trong $A$ ($A \setminus B$).
- **Dạng 2: Phép toán trên tập con của $\mathbb{R}$ và bài toán tham số**
  - *Bước 1:* Biểu diễn các khoảng, đoạn trên trục số theo đúng thứ tự tăng dần các đầu mút.
  - *Bước 2:* Với $A \cap B$: lấy phần **không bị gạch** ở cả hai trục; với $A \cup B$: lấy phần được **tô ở ít nhất một trục**; với $A \setminus B$: lấy $A$ và **gạch bỏ** phần của $B$ (lưu ý đổi ngoặc tại điểm biên của $B$).
  - *Bước 3:* Với bài toán tham số ($A \subset B$, $A \cap B = \varnothing$), luôn kiểm tra điều kiện để tập hợp khác rỗng trước khi so sánh các đầu mút.
- **Dạng 3: Giải bài toán thực tế bằng biểu đồ Ven**
  - *Bước 1:* Đặt biến cho các tập hợp và tóm tắt $n(A), n(B), n(A \cap B)$ hoặc $n(A \cup B)$.
  - *Bước 2:* Áp dụng công thức $n(A \cup B) = n(A) + n(B) - n(A \cap B)$ để tìm đại lượng còn thiếu.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Cho hai tập hợp số thực $A = [-3; 4)$ và $B = (1; 6]$. Xác định các tập hợp $A \cap B$, $A \cup B$, $A \setminus B$ và $C_{\mathbb{R}} A$.

**Lời giải:**
Biểu diễn $A$ và $B$ trên trục số thực theo thứ tự các đầu mút $-3 < 1 < 4 < 6$:
- $A \cap B = [-3; 4) \cap (1; 6] = (1; 4)$.
- $A \cup B = [-3; 4) \cup (1; 6] = [-3; 6]$.
- $A \setminus B = [-3; 4) \setminus (1; 6] = [-3; 1]$ (vì $1 \in A$ và $1 \notin B$ nên $1 \in A \setminus B$, dùng ngoặc vuông tại $1$).
- $C_{\mathbb{R}} A = \mathbb{R} \setminus [-3; 4) = (-\infty; -3) \cup [4; +\infty)$ (vì $-3 \in A$ nên bị bỏ, $4 \notin A$ nên được giữ lại).

### Ví dụ 2 (Vận dụng)
a) Lớp $10\text{A}$ có $45$ học sinh, trong đó có $25$ em thích môn Toán, $20$ em thích môn Vật Lí và $8$ em không thích cả hai môn. Hỏi có bao nhiêu học sinh thích cả hai môn Toán và Vật Lí?  
b) Cho $A = [m - 1; m + 3]$ và $B = (-2; 5)$. Tìm tất cả các giá trị thực của tham số $m$ để $A \subset B$.

**Lời giải:**
- **Câu a:** Gọi $T$ là tập học sinh thích Toán, $L$ là tập học sinh thích Vật Lí. Số học sinh thích ít nhất một trong hai môn là:
  $$n(T \cup L) = 45 - 8 = 37 \text{ (học sinh)}$$
  Áp dụng công thức bù trừ $n(T \cup L) = n(T) + n(L) - n(T \cap L)$, ta có:
  $$n(T \cap L) = n(T) + n(L) - n(T \cup L) = 25 + 20 - 37 = 8 \text{ (học sinh)}$$
  Vậy có $8$ học sinh thích cả hai môn Toán và Vật Lí.
- **Câu b:** Vì $m - 1 < m + 3$ với mọi $m \in \mathbb{R}$ nên tập $A$ luôn khác rỗng. Để $A \subset B$, hai đầu mút của đoạn $A$ phải nằm hoàn toàn bên trong khoảng $B$:
  $$\begin{cases} m - 1 > -2 \\ m + 3 < 5 \end{cases} \iff \begin{cases} m > -1 \\ m < 2 \end{cases} \iff -1 < m < 2$$
  Vậy giá trị cần tìm là $m \in (-1; 2)$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Ghi nhớ nhanh & Lỗi sai cần tránh:**
> - **Đổi ngoặc khi lấy hiệu/phần bù:** Điểm đầu mút thuộc tập bị trừ ($B$) thì kết quả dùng ngoặc tròn; không thuộc $B$ thì giữ ngoặc vuông.
> - **Quan hệ tập con chứa tham số:** Nếu đề cho đoạn $[a; b] \subset (c; d)$ thì điều kiện biên là dấu ngặt ($c < a$ và $b < d$); nếu $(a; b) \subset [c; d]$ thì được lấy dấu bằng ($c \le a$ và $b \le d$).
> - **Tổng số tập con:** Đừng quên tính cả tập rỗng $\varnothing$ và chính tập đó khi đếm số tập con ($2^n$).

---
[⬅ Quay lại danh mục chương](./README.md)
