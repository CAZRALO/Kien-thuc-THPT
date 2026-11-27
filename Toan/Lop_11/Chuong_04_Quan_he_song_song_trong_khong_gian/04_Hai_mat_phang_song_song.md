# 📌 Chủ Đề: Hai Mặt Phẳng Song Song

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương IV: Quan Hệ Song Song Trong Không Gian**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Phát biểu được định nghĩa, dấu hiệu nhận biết và các tính chất của hai mặt phẳng song song.
- Hiểu và vận dụng được định lí Thales trong không gian.
- Nhận biết và mô tả được các tính chất cơ bản của hình lăng trụ, hình hộp và hình chóp cụt.
- Chứng minh được hai mặt phẳng song song và sử dụng tính chất hai mặt phẳng song song để tìm giao tuyến, chứng minh đường thẳng song song mặt phẳng.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Định nghĩa và dấu hiệu nhận biết
- **Định nghĩa:** Hai mặt phẳng $(P)$ và $(Q)$ gọi là song song với nhau nếu chúng không có điểm chung, kí hiệu $(P) \parallel (Q)$.
- **Định lí 1 (Dấu hiệu nhận biết):** Nếu mặt phẳng $(P)$ chứa hai đường thẳng cắt nhau $a, b$ và cả hai đường thẳng đó đều song song với mặt phẳng $(Q)$ thì $(P) \parallel (Q)$.

### 2. Tính chất của hai mặt phẳng song song
- **Tính chất 1:** Qua một điểm nằm ngoài một mặt phẳng cho trước, có một và chỉ một mặt phẳng song song với mặt phẳng đã cho.
  - *Hệ quả 1:* Nếu đường thẳng $d$ song song với $(P)$ thì có duy nhất một mặt phẳng chứa $d$ và song song với $(P)$.
  - *Hệ quả 2:* Hai mặt phẳng phân biệt cùng song song với mặt phẳng thứ ba thì song song với nhau.
- **Tính chất 2 (Giao tuyến song song):** Cho hai mặt phẳng song song $(P)$ và $(Q)$. Nếu mặt phẳng $(R)$ cắt $(P)$ theo giao tuyến $a$ thì $(R)$ cũng cắt $(Q)$ theo giao tuyến $b$ và $a \parallel b$.
- **Định lí Thales trong không gian:** Ba mặt phẳng đôi một song song chắn trên hai cát tuyến bất kì những đoạn thẳng tương ứng tỉ lệ.

### 3. Hình lăng trụ, hình hộp và hình chóp cụt
- **Hình lăng trụ:** Là hình gồm hai đáy là hai đa giác bằng nhau nằm trên hai mặt phẳng song song; các cạnh bên song song và bằng nhau; các mặt bên là các hình bình hành.
- **Hình hộp:** Là hình lăng trụ có đáy là hình bình hành (6 mặt đều là hình bình hành).
- **Hình chóp cụt:** Khi cắt một hình chóp bởi mặt phẳng song song với đáy (không đi qua đỉnh), phần nằm giữa mặt phẳng đó và mặt phẳng đáy là hình chóp cụt.
  - Hai đáy nằm trên hai mặt phẳng song song và là hai đa giác đồng dạng.
  - Các mặt bên là các hình thang; các đường thẳng chứa các cạnh bên đồng quy tại đỉnh $S$.
  - **Hình chóp cụt đều:** Tạo bởi hình chóp đều cắt bởi mặt phẳng song song đáy; hai đáy là hai đa giác đều, các mặt bên là các hình thang cân bằng nhau.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

- **Dấu hiệu nhận biết $(P) \parallel (Q)$:**
  $$\begin{cases} a, b \subset (P),\; a \cap b = \{I\} \\ a \parallel (Q),\; b \parallel (Q) \end{cases} \implies (P) \parallel (Q)$$
- **Suy ra đường song song mặt từ hai mặt phẳng song song:**
  $$\begin{cases} (P) \parallel (Q) \\ d \subset (P) \end{cases} \implies d \parallel (Q)$$
- **Định lí giao tuyến:**
  $$\begin{cases} (P) \parallel (Q) \\ (R) \cap (P) = a \end{cases} \implies \exists b = (R) \cap (Q) \text{ và } a \parallel b$$
- **Định lí Thales trong không gian:** Ba mặt phẳng $(P) \parallel (Q) \parallel (R)$ lần lượt cắt hai cát tuyến $d_1, d_2$ tại $A, B, C$ và $A', B', C'$:
  $$\frac{AB}{A'B'} = \frac{BC}{B'C'} = \frac{AC}{A'C'}$$

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Hai mặt phẳng song song"] --> B["Dấu hiệu: 2 đường cắt nhau cùng song song mặt kia"]
    A --> C["Tính chất giao tuyến: mặt phẳng thứ 3 cắt tạo 2 giao tuyến song song"]
    A --> D["Định lí Thales: 3 mặt song song chắn đoạn tỉ lệ"]
    A --> E["Các khối đa diện"]
    E --> E1["Hình lăng trụ & Hình hộp"]
    E --> E2["Hình chóp cụt"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="26" fill="#f8fafc" font-size="15" font-weight="bold" text-anchor="middle">Định lí Thales trong không gian và Hình lăng trụ tam giác</text>
  <!-- 3 mặt phẳng song song -->
  <polygon points="45,95 235,95 265,65 75,65" fill="#1e293b" stroke="#38bdf8" stroke-width="1.6"/>
  <polygon points="45,165 235,165 265,135 75,135" fill="#1e293b" stroke="#38bdf8" stroke-width="1.6"/>
  <polygon points="45,235 235,235 265,205 75,205" fill="#1e293b" stroke="#38bdf8" stroke-width="1.6"/>
  <text x="58" y="88" fill="#38bdf8" font-size="11">(P)</text>
  <text x="58" y="158" fill="#38bdf8" font-size="11">(Q)</text>
  <text x="58" y="228" fill="#38bdf8" font-size="11">(R)</text>
  <!-- 2 cát tuyến -->
  <line x1="125" y1="55" x2="105" y2="245" stroke="#22c55e" stroke-width="2.2"/>
  <line x1="185" y1="55" x2="215" y2="245" stroke="#f59e0b" stroke-width="2.2"/>
  <circle cx="122" cy="82" r="3.5" fill="#22c55e"/><text x="110" y="80" fill="#22c55e" font-size="11">A</text>
  <circle cx="115" cy="150" r="3.5" fill="#22c55e"/><text x="102" y="148" fill="#22c55e" font-size="11">B</text>
  <circle cx="108" cy="220" r="3.5" fill="#22c55e"/><text x="96" y="218" fill="#22c55e" font-size="11">C</text>
  <circle cx="189" cy="82" r="3.5" fill="#f59e0b"/><text x="196" y="80" fill="#f59e0b" font-size="11">A'</text>
  <circle cx="200" cy="150" r="3.5" fill="#f59e0b"/><text x="208" y="148" fill="#f59e0b" font-size="11">B'</text>
  <circle cx="211" cy="220" r="3.5" fill="#f59e0b"/><text x="219" y="218" fill="#f59e0b" font-size="11">C'</text>
  <text x="155" y="262" fill="#cbd5e1" font-size="12" text-anchor="middle">AB/A'B' = BC/B'C' = AC/A'C'</text>
  <!-- Hình lăng trụ ABC.A'B'C' -->
  <polygon points="340,215 470,215 415,240" fill="#22c55e" fill-opacity="0.15" stroke="#22c55e" stroke-width="2"/>
  <line x1="340" y1="215" x2="470" y2="215" stroke="#22c55e" stroke-width="1.8" stroke-dasharray="5,4"/>
  <polygon points="355,80 485,80 430,105" fill="#38bdf8" fill-opacity="0.18" stroke="#38bdf8" stroke-width="2"/>
  <line x1="340" y1="215" x2="355" y2="80" stroke="#f59e0b" stroke-width="2"/>
  <line x1="470" y1="215" x2="485" y2="80" stroke="#f59e0b" stroke-width="2"/>
  <line x1="415" y1="240" x2="430" y2="105" stroke="#f59e0b" stroke-width="2"/>
  <text x="342" y="75" fill="#38bdf8" font-size="11">A'</text>
  <text x="490" y="75" fill="#38bdf8" font-size="11">B'</text>
  <text x="435" y="116" fill="#38bdf8" font-size="11">C'</text>
  <text x="326" y="220" fill="#22c55e" font-size="11">A</text>
  <text x="476" y="220" fill="#22c55e" font-size="11">B</text>
  <text x="415" y="255" fill="#22c55e" font-size="11">C</text>
  <text x="415" y="270" fill="#cbd5e1" font-size="11" text-anchor="middle">Lăng trụ tam giác ABC.A'B'C'</text>
</svg>
<br><em>Hình 4: Định lí Thales trong không gian và mô hình hình lăng trụ tam giác</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Chứng minh hai mặt phẳng song song
- **Bước 1:** Chọn hai đường thẳng cắt nhau $a, b$ nằm trong mặt phẳng $(P)$.
- **Bước 2:** Chứng minh $a \parallel (Q)$ và $b \parallel (Q)$ (thường chỉ ra $a \parallel a' \subset (Q)$ và $b \parallel b' \subset (Q)$).
- **Bước 3:** Kết luận $(P) \parallel (Q)$.

### Dạng 2: Chứng minh đường thẳng song song mặt phẳng bằng mặt phẳng phụ
- **Phương pháp:** Để chứng minh $d \parallel (Q)$, ta đưa $d$ vào một mặt phẳng $(P)$ rồi chứng minh $(P) \parallel (Q)$. Suy ra $d \parallel (Q)$.

### Dạng 3: Dựng thiết diện của lăng trụ hoặc hình chóp khi cắt bởi mặt phẳng song song với một mặt phẳng cho trước
- **Phương pháp:** Áp dụng Tính chất 2: Nếu $(\alpha) \parallel (P)$ và $(\alpha)$ có điểm chung $M$ thuộc một mặt phẳng $(R)$ cắt $(P)$ theo giao tuyến $a$, thì $(\alpha) \cap (R)$ là đường thẳng đi qua $M$ và song song với $a$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình bình hành tâm $O$. Gọi $M, N$ lần lượt là trung điểm của các cạnh $SA$ và $SD$. Chứng minh $(OMN) \parallel (SBC)$.

**Lời giải:**
- Trong $\triangle SAC$, $O$ là trung điểm $AC$ và $M$ là trung điểm $SA$ nên $OM$ là đường trung bình $\implies OM \parallel SC$. Vì $OM \not\subset (SBC)$ và $SC \subset (SBC)$ nên $OM \parallel (SBC)$.
- Trong $\triangle SAD$, $M, N$ là trung điểm $SA, SD$ nên $MN \parallel AD$. Mà $AD \parallel BC$ nên $MN \parallel BC$. Vì $MN \not\subset (SBC)$ và $BC \subset (SBC)$ nên $MN \parallel (SBC)$.
- Trong $(OMN)$, hai đường thẳng $OM$ và $MN$ cắt nhau tại $M$ và cùng song song với $(SBC)$. Vậy $(OMN) \parallel (SBC)$.

### Ví dụ 2 (Vận dụng)
Cho hai hình bình hành $ABCD$ và $ABEF$ không cùng nằm trong một mặt phẳng.
a) Chứng minh $(ADF) \parallel (BCE)$.  
b) Lấy các điểm $M \in AC$ và $N \in BF$ sao cho $\frac{CM}{CA} = \frac{BN}{BF} = \frac{1}{3}$. Chứng minh $MN \parallel (ADF)$.

**Lời giải:**
- **a)** Do $ABCD$ là hình bình hành nên $AD \parallel BC \implies AD \parallel (BCE)$.
  - Do $ABEF$ là hình bình hành nên $AF \parallel BE \implies AF \parallel (BCE)$.
  - Trong $(ADF)$, $AD$ và $AF$ cắt nhau tại $A$ và cùng song song với $(BCE)$. Vậy $(ADF) \parallel (BCE)$.
- **b)** Trong $(ABCD)$, qua $M$ kẻ $MK \parallel BC$ cắt $AB$ tại $K$.
  - Theo định lí Thales trong $\triangle ABC$:
    $$\frac{BK}{BA} = \frac{CM}{CA} = \frac{1}{3}$$
  - Trong $\triangle BAF$, ta có $\frac{BK}{BA} = \frac{BN}{BF} = \frac{1}{3}$. Theo định lí Thales đảo, suy ra $KN \parallel AF$.
  - Ta có $MK \parallel BC \parallel AD \implies MK \parallel (ADF)$ và $KN \parallel AF \implies KN \parallel (ADF)$.
  - Vì $MK, KN \subset (MKN)$ cắt nhau tại $K$ nên $(MKN) \parallel (ADF)$. Mà $MN \subset (MKN)$ nên $MN \parallel (ADF)$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Điều kiện sống còn của Định lí 1:** Hai đường thẳng $a, b \subset (P)$ cùng song song với $(Q)$ bắt buộc phải **cắt nhau** (nếu $a \parallel b$ thì không kết luận được $(P) \parallel (Q)$).
> - **Mẹo chứng minh $MN \parallel (P)$ khi không thấy đường song song trực tiếp:** Hãy tìm một điểm $K$ thích hợp (kẻ song song trên một cạnh chung) để dựng mặt phẳng $(MKN) \parallel (P)$ (hoặc dùng định lí Thales trong không gian).
> - **Hình lăng trụ** có các mặt bên là **hình bình hành**; **hình chóp cụt** có các mặt bên là **hình thang**.

[⬅ Quay lại danh mục chương](./README.md)
