# 📌 Chủ Đề: Hai Đường Thẳng Song Song

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương IV: Quan Hệ Song Song Trong Không Gian**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Phân biệt được 4 vị trí tương đối của hai đường thẳng trong không gian (trùng nhau, cắt nhau, song song, chéo nhau).
- Nắm vững tính chất cơ bản về hai đường thẳng song song (tiên đề Euclid trong không gian, tính chất bắc cầu).
- Phát biểu và vận dụng định lí về giao tuyến của ba mặt phẳng để tìm giao tuyến và chứng minh song song.
- Chứng minh được hai đường thẳng song song hoặc chéo nhau trong không gian.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Vị trí tương đối của hai đường thẳng trong không gian
Xét hai đường thẳng $a$ và $b$ trong không gian, có hai trường hợp lớn:
- **Trường hợp 1: $a$ và $b$ đồng phẳng** (cùng nằm trong một mặt phẳng):
  1. $a$ và $b$ **cắt nhau**: có đúng một điểm chung ($a \cap b = \{I\}$).
  2. $a$ và $b$ **song song**: không có điểm chung ($a \parallel b$).
  3. $a$ và $b$ **trùng nhau**: có vô số điểm chung ($a \equiv b$).
- **Trường hợp 2: $a$ và $b$ chéo nhau** (không đồng phẳng):
  - Không có mặt phẳng nào chứa cả $a$ và $b$ (tất nhiên $a \cap b = \varnothing$).

### 2. Tính chất cơ bản về hai đường thẳng song song
- **Tính chất 1 (Tiên đề Euclid trong không gian):** Trong không gian, qua một điểm nằm ngoài một đường thẳng cho trước, có một và chỉ một đường thẳng song song với đường thẳng đã cho.
- **Hệ quả xác định mặt phẳng:** Hai đường thẳng song song $a$ và $b$ xác định duy nhất một mặt phẳng, kí hiệu $(a, b)$.
- **Tính chất 2 (Tính chất bắc cầu):** Hai đường thẳng phân biệt cùng song song với đường thẳng thứ ba thì song song với nhau:
  $$\begin{cases} a \parallel c \\ b \parallel c \\ a \neq b \end{cases} \implies a \parallel b$$
- **Định lí về giao tuyến của ba mặt phẳng:** Nếu ba mặt phẳng phân biệt đôi một cắt nhau theo ba giao tuyến phân biệt thì ba giao tuyến ấy **hoặc đồng quy**, **hoặc đôi một song song**.
- **Hệ quả quan trọng (Giao tuyến song song):** Nếu hai mặt phẳng phân biệt lần lượt chứa hai đường thẳng song song thì giao tuyến của chúng (nếu có) cũng song song với hai đường thẳng đó hoặc trùng với một trong hai đường thẳng đó.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

- **Định nghĩa hai đường thẳng song song:**
  $$a \parallel b \iff \exists (P): a \subset (P), b \subset (P) \text{ và } a \cap b = \varnothing$$
- **Hệ quả giao tuyến của hai mặt phẳng chứa hai đường thẳng song song:**
  $$\begin{cases} a \subset (P),\; b \subset (Q) \\ a \parallel b \\ (P) \cap (Q) = c \end{cases} \implies c \parallel a \parallel b \quad (\text{hoặc } c \equiv a \text{ hay } c \equiv b)$$
- **Định lí giao tuyến ba mặt phẳng $(P), (Q), (R)$:**
  $$\begin{cases} (P) \cap (Q) = a \\ (Q) \cap (R) = b \\ (R) \cap (P) = c \end{cases} \implies \left[ \begin{array}{l} a \parallel b \parallel c \\ a, b, c \text{ đồng quy tại } I \end{array} \right.$$

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart LR
    A["Hai đường thẳng a và b"] --> B{"Có đồng phẳng không?"}
    B -- "Không" --> C["Chéo nhau"]
    B -- "Có" --> D{"Số điểm chung?"}
    D -- "Vô số" --> E["Trùng nhau"]
    D -- "1 điểm" --> F["Cắt nhau"]
    D -- "0 điểm" --> G["Song song"]
    G --> H["Tính chất bắc cầu & Hệ quả giao tuyến"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" fill="#f8fafc" font-size="15" font-weight="bold" text-anchor="middle">Hệ quả giao tuyến song song và Hai đường thẳng chéo nhau</text>
  <!-- Hình 1: Hệ quả giao tuyến -->
  <polygon points="50,220 220,220 260,165 90,165" fill="#1e293b" stroke="#38bdf8" stroke-width="1.8"/>
  <polygon points="80,140 250,140 210,70 40,70" fill="#22c55e" fill-opacity="0.15" stroke="#22c55e" stroke-width="1.8"/>
  <!-- Giao tuyến d -->
  <line x1="70" y1="115" x2="265" y2="115" stroke="#f59e0b" stroke-width="3"/>
  <text x="255" y="106" fill="#f59e0b" font-size="13" font-weight="bold">d</text>
  <!-- Hai đường a, b song song -->
  <line x1="75" y1="195" x2="235" y2="195" stroke="#38bdf8" stroke-width="2.5"/>
  <text x="155" y="210" fill="#38bdf8" font-size="12" font-weight="bold">a ⊂ (P)</text>
  <line x1="65" y1="88" x2="215" y2="88" stroke="#22c55e" stroke-width="2.5"/>
  <text x="140" y="82" fill="#22c55e" font-size="12" font-weight="bold">b ⊂ (Q)</text>
  <text x="155" y="252" fill="#cbd5e1" font-size="12" text-anchor="middle">a ∥ b ⇒ d = (P) ∩ (Q) ∥ a ∥ b</text>
  <!-- Hình 2: Chéo nhau -->
  <polygon points="315,215 485,215 515,155 345,155" fill="#1e293b" stroke="#38bdf8" stroke-width="1.8"/>
  <text x="338" y="205" fill="#38bdf8" font-size="12" font-weight="bold">(P)</text>
  <line x1="350" y1="185" x2="475" y2="185" stroke="#22c55e" stroke-width="2.5"/>
  <text x="462" y="177" fill="#22c55e" font-size="12" font-weight="bold">b</text>
  <line x1="395" y1="65" x2="425" y2="165" stroke="#ef4444" stroke-width="2.5"/>
  <line x1="425" y1="165" x2="435" y2="200" stroke="#ef4444" stroke-width="2" stroke-dasharray="4,4"/>
  <line x1="435" y1="200" x2="445" y2="235" stroke="#ef4444" stroke-width="2.5"/>
  <circle cx="425" cy="165" r="4" fill="#f59e0b"/>
  <text x="440" y="165" fill="#f59e0b" font-size="12">M ∉ b</text>
  <text x="412" y="82" fill="#ef4444" font-size="12" font-weight="bold">a</text>
  <text x="415" y="252" fill="#cbd5e1" font-size="12" text-anchor="middle">a và b chéo nhau</text>
</svg>
<br><em>Hình 2: Giao tuyến hai mặt phẳng chứa hai đường song song và hai đường thẳng chéo nhau</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Chứng minh hai đường thẳng song song trong không gian
- **Cách 1 (Hình học phẳng):** Đưa hai đường thẳng vào cùng một mặt phẳng rồi dùng đường trung bình, định lí Thales đảo, tính chất hình bình hành, hình thang.
- **Cách 2 (Tính chất bắc cầu):** Chứng minh cả hai đường thẳng cùng song song với đường thẳng thứ ba.
- **Cách 3 (Giao tuyến):** Chứng minh một đường là giao tuyến của hai mặt phẳng lần lượt chứa hai đường thẳng song song với đường còn lại.

### Dạng 2: Tìm giao tuyến bằng hệ quả song song
- **Bước 1:** Tìm một điểm chung $S \in (P) \cap (Q)$.
- **Bước 2:** Chỉ ra hai đường thẳng $a \subset (P)$ và $b \subset (Q)$ sao cho $a \parallel b$.
- **Bước 3:** Kết luận $(P) \cap (Q) = Sx$ đi qua $S$ và $Sx \parallel a \parallel b$.

### Dạng 3: Chứng minh hai đường thẳng $a, b$ chéo nhau
- **Phương pháp phản chứng:** Giả sử $a$ và $b$ đồng phẳng trong $(P)$. Dùng các điểm thuộc $a, b$ suy ra tất cả các điểm (hoặc bốn điểm không đồng phẳng của tứ diện) đều nằm trong $(P)$ — dẫn đến mâu thuẫn với Tính chất thừa nhận 4.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình thang với đáy lớn $AB$. Gọi $M, N$ lần lượt là trung điểm của các cạnh $SA$ và $SB$. Chứng minh $MN \parallel CD$ và tìm giao tuyến của hai mặt phẳng $(SAB)$ và $(SCD)$.

**Lời giải:**
- Trong $\triangle SAB$, $M$ và $N$ lần lượt là trung điểm của $SA$ và $SB$, nên $MN$ là đường trung bình của $\triangle SAB$. Suy ra $MN \parallel AB$.
- Vì $ABCD$ là hình thang đáy lớn $AB$ nên $AB \parallel CD$.
- Từ $MN \parallel AB$ và $CD \parallel AB$ (với $MN \neq CD$), theo tính chất bắc cầu ta có $MN \parallel CD$.
- Tìm giao tuyến $(SAB) \cap (SCD)$:
  $$\begin{cases} S \in (SAB) \cap (SCD) \\ AB \subset (SAB),\; CD \subset (SCD) \\ AB \parallel CD \end{cases} \implies (SAB) \cap (SCD) = Sx \parallel AB \parallel CD$$

### Ví dụ 2 (Vận dụng)
Cho tứ diện $ABCD$. Gọi $M, N, P, Q$ lần lượt là trung điểm của các cạnh $AB, BC, CD, DA$. Chứng minh $MNPQ$ là hình bình hành. Biết $AC = 6\text{ cm}$ và $BD = 8\text{ cm}$, tính chu vi của tứ giác $MNPQ$.

**Lời giải:**
- Trong $\triangle ABC$, $MN$ là đường trung bình nên $MN \parallel AC$ và $MN = \frac{1}{2}AC = \frac{1}{2} \cdot 6 = 3\text{ cm}$.
- Trong $\triangle ADC$, $PQ$ là đường trung bình nên $PQ \parallel AC$ và $PQ = \frac{1}{2}AC = 3\text{ cm}$.
- Do $MN \parallel AC$ và $PQ \parallel AC$ ($MN, PQ$ phân biệt) nên $MN \parallel PQ$; đồng thời $MN = PQ = 3\text{ cm}$. Suy ra tứ giác $MNPQ$ là hình bình hành.
- Tương tự, trong $\triangle ABD$ có $MQ$ là đường trung bình nên $MQ = \frac{1}{2}BD = \frac{1}{2} \cdot 8 = 4\text{ cm}$.
- Chu vi hình bình hành $MNPQ$ là:
  $$C_{MNPQ} = 2(MN + MQ) = 2(3 + 4) = 14\text{ (cm)}$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Mẹo tìm giao tuyến nhanh:** Khi thấy hai mặt phẳng có sẵn **1 điểm chung** và chứa **2 cạnh đáy song song**, đừng cố kéo dài cạnh đáy để tìm điểm cắt — giao tuyến đi qua điểm chung và **song song với hai cạnh đáy đó**!
> - **Dấu hiệu hai đường thẳng chéo nhau kinh điển:** Một đường nằm trong mặt phẳng $(P)$, đường còn lại cắt $(P)$ tại một điểm $M$ không nằm trên đường thứ nhất.
> - **Cẩn thận:** Hai đường thẳng không có điểm chung trong không gian chưa chắc đã song song (chúng có thể **chéo nhau**).

[⬅ Quay lại danh mục chương](./README.md)
