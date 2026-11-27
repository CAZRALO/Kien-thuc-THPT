# 📌 Chủ Đề: Mệnh Đề Toán Học, Phủ Định, Kéo Theo Và Tương Đương

> **Chương trình:** Toán Học 10 (GDPT 2018)  
> **Chương I: Mệnh Đề và Tập Hợp**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nhận biết được thế nào là một mệnh đề toán học, mệnh đề chứa biến và xác định được tính đúng – sai của mệnh đề.
- Thiết lập được mệnh đề phủ định, mệnh đề kéo theo, mệnh đề đảo và mệnh đề tương đương; phát biểu đúng các thuật ngữ *điều kiện cần*, *điều kiện đủ*, *điều kiện cần và đủ*.
- Sử dụng thành thạo hai kí hiệu $\forall$ (*với mọi*) và $\exists$ (*tồn tại*) để viết mệnh đề và lập được mệnh đề phủ định của chúng.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Mệnh đề và mệnh đề chứa biến
- **Mệnh đề** (gọi tắt của *mệnh đề logic*) là một câu khẳng định **có tính đúng hoặc sai xác định** (không thể vừa đúng vừa sai). Mệnh đề liên quan đến toán học gọi là **mệnh đề toán học**. Câu hỏi, câu cảm thán, câu mệnh lệnh không phải mệnh đề.
- **Mệnh đề chứa biến** là một câu khẳng định chứa một hoặc nhiều biến (ví dụ $P(x): "x + 2 > 5"$). Bản thân $P(x)$ chưa phải mệnh đề, nhưng khi thay giá trị cụ thể của biến vào thì ta thu được một mệnh đề đúng hoặc sai.

### 2. Mệnh đề phủ định ($\overline{P}$)
- Cho mệnh đề $P$. Mệnh đề **"Không phải $P$"** (hoặc *"không có chuyện $P$"*) được gọi là **mệnh đề phủ định** của $P$, kí hiệu là $\overline{P}$.
- Quy tắc tính đúng – sai: $\overline{P}$ **đúng** khi $P$ **sai**; $\overline{P}$ **sai** khi $P$ **đúng**.

### 3. Mệnh đề kéo theo ($P \Rightarrow Q$) và mệnh đề đảo ($Q \Rightarrow P$)
- Mệnh đề **"Nếu $P$ thì $Q$"** gọi là **mệnh đề kéo theo**, kí hiệu $P \Rightarrow Q$.
- $P \Rightarrow Q$ **chỉ sai** trong duy nhất trường hợp **$P$ đúng và $Q$ sai**; các trường hợp còn lại đều đúng.
- Khi $P \Rightarrow Q$ là định lí (mệnh đề đúng), ta nói: $P$ là **giả thiết**, $Q$ là **kết luận**; **$P$ là điều kiện đủ để có $Q$**; **$Q$ là điều kiện cần để có $P$**.
- Mệnh đề $Q \Rightarrow P$ được gọi là **mệnh đề đảo** của mệnh đề $P \Rightarrow Q$. Lưu ý: $P \Rightarrow Q$ đúng không suy ra $Q \Rightarrow P$ đúng.

### 4. Mệnh đề tương đương ($P \Leftrightarrow Q$)
- Mệnh đề **"$P$ nếu và chỉ nếu $Q$"** (hoặc *"$P$ khi và chỉ khi $Q$"*) gọi là **mệnh đề tương đương**, kí hiệu $P \Leftrightarrow Q$.
- $P \Leftrightarrow Q$ **đúng** khi cả $P \Rightarrow Q$ và $Q \Rightarrow P$ đều đúng (tức $P$ và $Q$ **cùng đúng** hoặc **cùng sai**). Khi đó, $P$ là **điều kiện cần và đủ** để có $Q$ (và ngược lại).

### 5. Mệnh đề với kí hiệu $\forall$ và $\exists$
- **"$\forall x \in X, P(x)$"**: Đọc là *"Với mọi $x$ thuộc $X$, $P(x)$ đúng"*. Mệnh đề này **đúng** nếu mọi $x_0 \in X$ đều làm $P(x_0)$ đúng; **sai** nếu tồn tại ít nhất một $x_0 \in X$ làm $P(x_0)$ sai (gọi là *phản ví dụ*).
- **"$\exists x \in X, P(x)$"**: Đọc là *"Tồn tại ít nhất một $x$ thuộc $X$ để $P(x)$ đúng"*. Mệnh đề này **đúng** nếu có ít nhất một $x_0 \in X$ làm $P(x_0)$ đúng; **sai** nếu mọi $x_0 \in X$ đều làm $P(x_0)$ sai.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| $P$ | $Q$ | $\overline{P}$ | $P \Rightarrow Q$ | $Q \Rightarrow P$ | $P \Leftrightarrow Q$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| Đúng | Đúng | Sai | **Đúng** | **Đúng** | **Đúng** |
| Đúng | Sai | Sai | **Sai** | Đúng | **Sai** |
| Sai | Đúng | Đúng | Đúng | **Sai** | **Sai** |
| Sai | Sai | Đúng | Đúng | Đúng | **Đúng** |

**Quy tắc lập mệnh đề phủ định chuẩn:**
$$\overline{\forall x \in X, P(x)} \iff \exists x \in X, \overline{P(x)}$$
$$\overline{\exists x \in X, P(x)} \iff \forall x \in X, \overline{P(x)}$$
- Đổi cặp quan hệ so sánh khi phủ định: $=$ thành $\neq$; $>$ thành $\le$; $<$ thành $\ge$ (và ngược lại).
- Phủ định của *"A và B"* là *"không A hoặc không B"*; phủ định của *"ít nhất một"* là *"không có nào / tất cả đều không"*.

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Câu khẳng định toán học"] --> B{"Xác định được Đúng/Sai?"}
    B -- "Có" --> C["Mệnh đề toán học"]
    B -- "Phụ thuộc biến x" --> D["Mệnh đề chứa biến P(x)"]
    C --> E["Phủ định: ¬P"]
    C --> F["Kéo theo: P ⇒ Q"]
    C --> G["Tương đương: P ⇔ Q"]
    D -- "Gắn lượng từ ∀ hoặc ∃" --> C
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" fill="#38bdf8" font-size="15" font-weight="bold" text-anchor="middle" font-family="sans-serif">QUAN HỆ LOGIC GIỮA HAI MỆNH ĐỀ P VÀ Q</text>
  <rect x="35" y="60" width="140" height="70" rx="10" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/>
  <text x="105" y="90" fill="#f8fafc" font-size="14" font-weight="bold" text-anchor="middle" font-family="sans-serif">Mệnh đề P</text>
  <text x="105" y="112" fill="#38bdf8" font-size="12" text-anchor="middle" font-family="sans-serif">(Điều kiện ĐỦ)</text>
  <rect x="365" y="60" width="140" height="70" rx="10" fill="#1e293b" stroke="#22c55e" stroke-width="2"/>
  <text x="435" y="90" fill="#f8fafc" font-size="14" font-weight="bold" text-anchor="middle" font-family="sans-serif">Mệnh đề Q</text>
  <text x="435" y="112" fill="#22c55e" font-size="12" text-anchor="middle" font-family="sans-serif">(Điều kiện CẦN)</text>
  <line x1="180" y1="82" x2="358" y2="82" stroke="#f59e0b" stroke-width="2.5"/>
  <polygon points="362,82 352,77 352,87" fill="#f59e0b"/>
  <text x="270" y="74" fill="#f59e0b" font-size="12" font-weight="bold" text-anchor="middle" font-family="sans-serif">Thuận: P =&gt; Q</text>
  <line x1="360" y1="112" x2="182" y2="112" stroke="#94a3b8" stroke-width="2" stroke-dasharray="5,4"/>
  <polygon points="178,112 188,107 188,117" fill="#94a3b8"/>
  <text x="270" y="130" fill="#cbd5e1" font-size="12" text-anchor="middle" font-family="sans-serif">Đảo: Q =&gt; P</text>
  <rect x="35" y="162" width="470" height="96" rx="10" fill="#1e293b" stroke="#334155" stroke-width="1.5"/>
  <text x="270" y="185" fill="#22c55e" font-size="13" font-weight="bold" text-anchor="middle" font-family="sans-serif">Tương đương (P &lt;=&gt; Q): Cả thuận và đảo đều ĐÚNG</text>
  <text x="270" y="210" fill="#ef4444" font-size="12.5" font-weight="bold" text-anchor="middle" font-family="sans-serif">Cảnh báo: P =&gt; Q CHỈ SAI khi P Đúng và Q Sai</text>
  <text x="270" y="234" fill="#cbd5e1" font-size="12" text-anchor="middle" font-family="sans-serif">Phủ định lượng từ: ¬(∀x, P(x)) &lt;=&gt; ∃x, ¬P(x)   |   ¬(∃x, P(x)) &lt;=&gt; ∀x, ¬P(x)</text>
</svg>
<br><em>Hình 1: Sơ đồ quan hệ kéo theo, mệnh đề đảo, tương đương và quy tắc phủ định.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

- **Dạng 1: Nhận biết mệnh đề và xét tính đúng – sai**
  - *Bước 1:* Kiểm tra câu có phải câu khẳng định không (loại bỏ câu hỏi, cảm thán, mệnh lệnh).
  - *Bước 2:* Nếu chứa lượng từ $\forall$, muốn chứng minh **đúng** phải chứng minh tổng quát; muốn chứng minh **sai** chỉ cần chỉ ra **1 phản ví dụ**. Ngược lại với $\exists$, chỉ ra **1 ví dụ thỏa mãn** là đủ kết luận đúng.
- **Dạng 2: Lập mệnh đề phủ định**
  - *Bước 1:* Đổi $\forall \leftrightarrow \exists$ (giữ nguyên tập xác định $X$, ví dụ $x \in \mathbb{R}$).
  - *Bước 2:* Phủ định biểu thức $P(x)$ bằng cách đổi dấu so sánh ($= \leftrightarrow \neq$, $> \leftrightarrow \le$, $< \leftrightarrow \ge$) hoặc phủ định tính chất (*chia hết $\leftrightarrow$ không chia hết*).
- **Dạng 3: Mệnh đề kéo theo, đảo và điều kiện cần – đủ**
  - *Bước 1:* Tách rõ mệnh đề giả thiết $P$ và kết luận $Q$.
  - *Bước 2:* Xét riêng tính đúng – sai của $P \Rightarrow Q$ và $Q \Rightarrow P$. Nếu cả hai đúng thì $P \Leftrightarrow Q$ đúng (dùng cụm *"điều kiện cần và đủ"*).

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Xét tính đúng – sai và lập mệnh đề phủ định của các mệnh đề sau:  
a) $A$: "$\forall x \in \mathbb{R}, x^2 + 2x + 3 > 0$".  
b) $B$: "$\exists n \in \mathbb{N}, n^2 + 1$ chia hết cho $4$".

**Lời giải:**
- **Câu a:** Ta có $x^2 + 2x + 3 = (x + 1)^2 + 2 \ge 2 > 0$ với mọi $x \in \mathbb{R}$. Do đó mệnh đề $A$ **đúng**.  
  Mệnh đề phủ định: $\overline{A}$: "$\exists x \in \mathbb{R}, x^2 + 2x + 3 \le 0$" (mệnh đề $\overline{A}$ sai).
- **Câu b:** Với $n \in \mathbb{N}$: nếu $n = 2k$ thì $n^2 + 1 = 4k^2 + 1$ chia $4$ dư $1$; nếu $n = 2k + 1$ thì $n^2 + 1 = 4k^2 + 4k + 2$ chia $4$ dư $2$. Vậy không tồn tại $n \in \mathbb{N}$ để $n^2 + 1 \vdots 4$, nên mệnh đề $B$ **sai**.  
  Mệnh đề phủ định: $\overline{B}$: "$\forall n \in \mathbb{N}, n^2 + 1$ không chia hết cho $4$" (mệnh đề $\overline{B}$ đúng).

### Ví dụ 2 (Vận dụng)
a) Cho $P(x)$: "$x > 2$" và $Q(x)$: "$x^2 > 4$" ($x \in \mathbb{R}$). Xét tính đúng – sai của mệnh đề $P(x) \Rightarrow Q(x)$ và mệnh đề đảo $Q(x) \Rightarrow P(x)$, từ đó rút ra nhận xét về $P(x) \Leftrightarrow Q(x)$.  
b) Tìm tất cả các giá trị thực của tham số $m$ để mệnh đề $M$: "$\forall x \in \mathbb{R}, x^2 - 2mx + m + 2 > 0$" là mệnh đề **đúng**.

**Lời giải:**
- **Câu a:** Với $x > 2 > 0$, bình phương hai vế ta được $x^2 > 4$, suy ra $P(x) \Rightarrow Q(x)$ **đúng**.  
  Mệnh đề đảo $Q(x) \Rightarrow P(x)$ là *"Nếu $x^2 > 4$ thì $x > 2$"*. Chọn phản ví dụ $x = -3$: $(-3)^2 = 9 > 4$ (đúng) nhưng $-3 > 2$ (sai). Vậy $Q(x) \Rightarrow P(x)$ **sai**, kéo theo $P(x) \Leftrightarrow Q(x)$ **sai**.
- **Câu b:** Tam thức bậc hai $f(x) = x^2 - 2mx + m + 2$ có hệ số $a = 1 > 0$. Để $f(x) > 0, \forall x \in \mathbb{R}$ thì:
  $$\Delta' = (-m)^2 - 1\cdot(m + 2) < 0 \iff m^2 - m - 2 < 0 \iff (m + 1)(m - 2) < 0 \iff -1 < m < 2$$
  Vậy với $m \in (-1; 2)$ thì mệnh đề $M$ đúng.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo ghi nhớ vàng & Tránh bẫy trắc nghiệm:**
> - **Cần vs Đủ:** $P \Rightarrow Q$ đúng $\Rightarrow$ $P$ là **Đủ** để có $Q$ (*"có $P$ là đủ có $Q$"*); $Q$ là **Cần** để có $P$.
> - **Bẫy phủ định:** Phủ định của $>$ là $\le$ (không phải $<$); khi phủ định $\forall x \in X$ phải giữ nguyên điều kiện $x \in X$, chỉ đổi $\forall \leftrightarrow \exists$ và phủ định mệnh đề phía sau.
> - **Bẫy kéo theo:** $P \Rightarrow Q$ chỉ sai khi $P$ **đúng** mà $Q$ **sai**. Nếu $P$ sai thì $P \Rightarrow Q$ luôn **đúng**.

---
[⬅ Quay lại danh mục chương](./README.md)
