# 📌 Chủ Đề: Đường Thẳng Vuông Góc Với Mặt Phẳng

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương VIII: Quan Hệ Vuông Góc Trong Không Gian**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nắm vững định nghĩa, điều kiện cần và đủ để một đường thẳng vuông góc với một mặt phẳng.
- Hiểu rõ mối liên hệ giữa quan hệ song song và quan hệ vuông góc của đường thẳng với mặt phẳng.
- Phát biểu và vận dụng thành thạo định lí ba đường vuông góc trong chứng minh và dựng hình.
- Xác định và tính được góc giữa đường thẳng và mặt phẳng thông qua phép chiếu vuông góc.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Đường thẳng vuông góc với mặt phẳng
- **Định nghĩa:** Đường thẳng $d$ gọi là **vuông góc** với mặt phẳng $(P)$, kí hiệu $d \perp (P)$, nếu $d$ vuông góc với **mọi** đường thẳng nằm trong $(P)$.
- **Điều kiện cần và đủ (Định lí cốt lõi):** Nếu một đường thẳng vuông góc với **hai đường thẳng cắt nhau** cùng nằm trong một mặt phẳng thì nó vuông góc với mặt phẳng ấy:
  $$\begin{cases} d \perp a,\; d \perp b \\ a, b \subset (P),\; a \cap b = I \end{cases} \Rightarrow d \perp (P)$$
- **Tính chất tồn tại và duy nhất:**
  + Có duy nhất một mặt phẳng đi qua một điểm cho trước và vuông góc với một đường thẳng cho trước.
  + Có duy nhất một đường thẳng đi qua một điểm cho trước và vuông góc với một mặt phẳng cho trước.

### 2. Liên hệ giữa tính song song và tính vuông góc
| Mối liên hệ | Phát biểu kí hiệu |
| :--- | :--- |
| Hai đường thẳng phân biệt cùng vuông góc với một mặt phẳng thì song song | $\begin{cases} a \perp (P) \\ b \perp (P) \end{cases} \Rightarrow a \parallel b$ |
| Nếu một đường thẳng vuông góc với một trong hai mặt phẳng song song thì vuông góc với mặt phẳng kia | $\begin{cases} (P) \parallel (Q) \\ d \perp (P) \end{cases} \Rightarrow d \perp (Q)$ |
| Hai mặt phẳng phân biệt cùng vuông góc với một đường thẳng thì song song | $\begin{cases} (P) \perp d \\ (Q) \perp d \end{cases} \Rightarrow (P) \parallel (Q)$ |

### 3. Định lí ba đường vuông góc & Góc giữa đường thẳng và mặt phẳng
- **Phép chiếu vuông góc:** Chiếu mọi điểm $M$ lên $(P)$ theo phương đường thẳng $d \perp (P)$ được gọi là phép chiếu vuông góc lên $(P)$.
- **Định lí ba đường vuông góc:** Cho đường thẳng $a$ nằm trong mặt phẳng $(P)$ và đường thẳng $b$ không nằm trong $(P)$, không vuông góc với $(P)$. Gọi $b'$ là hình chiếu vuông góc của $b$ trên $(P)$. Khi đó:
  $$a \perp b \Leftrightarrow a \perp b'$$
- **Góc giữa đường thẳng và mặt phẳng:**
  + Nếu $d \perp (P)$ thì $(d, (P)) = 90^\circ$.
  + Nếu $d$ không vuông góc với $(P)$ thì góc giữa $d$ và $(P)$ là góc giữa $d$ và hình chiếu vuông góc $d'$ của $d$ lên $(P)$. Miền giá trị: $0^\circ \le (d, (P)) \le 90^\circ$.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Đại lượng / Quan hệ | Công thức chuẩn | Ghi chú |
| :--- | :--- | :--- |
| **Góc giữa đường $SM$ và đáy $(P)$** | $\sin\varphi = \frac{SH}{SM}$, $\tan\varphi = \frac{SH}{HM}$ | $H$ là hình chiếu vuông góc của $S$ lên $(P)$, $M = SM \cap (P)$, $\varphi = \widehat{SMH}$ |
| **Mặt phẳng trung trực của đoạn $AB$** | Tập hợp điểm $M$ sao cho $MA = MB$ | Đi qua trung điểm $I$ của $AB$ và vuông góc với $AB$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Đường thẳng d vuông góc mặt phẳng P"] --> B["Chứng minh d vuông góc hai đường cắt nhau a, b trong P"]
    A --> C["Suy ra d vuông góc mọi đường c nằm trong P"]
    B --> D["Ứng dụng 1: Định lí ba đường vuông góc"]
    C --> E["Ứng dụng 2: Góc giữa đường thẳng và mặt phẳng"]
    E --> E1["Bước 1: Tìm giao điểm M của d và P"]
    E1 --> E2["Bước 2: Chọn điểm S trên d, tìm hình chiếu H lên P"]
    E2 --> E3["Bước 3: Góc cần tìm là góc SMH"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" fill="#e2e8f0" font-size="15" font-weight="bold" text-anchor="middle">Định Lí Ba Đường Vuông Góc &amp; Góc Giữa Đường Và Mặt</text>
  <polygon points="50,230 160,155 490,155 380,230" fill="#1e293b" stroke="#334155" stroke-width="1.5"/>
  <text x="80" y="220" fill="#94a3b8" font-size="13">(P)</text>
  <line x1="170" y1="65" x2="170" y2="195" stroke="#22c55e" stroke-width="2.5" stroke-dasharray="5,4"/>
  <line x1="170" y1="195" x2="355" y2="195" stroke="#38bdf8" stroke-width="2.5"/>
  <line x1="170" y1="65" x2="355" y2="195" stroke="#f59e0b" stroke-width="2.5"/>
  <line x1="305" y1="222" x2="405" y2="168" stroke="#ef4444" stroke-width="2.5"/>
  <polyline points="170,183 182,183 182,195" fill="none" stroke="#22c55e" stroke-width="1.5"/>
  <polyline points="342,195 349,191 362,191" fill="none" stroke="#ef4444" stroke-width="1.5"/>
  <circle cx="170" cy="65" r="4" fill="#f59e0b"/>
  <circle cx="170" cy="195" r="4" fill="#22c55e"/>
  <circle cx="355" cy="195" r="4" fill="#ef4444"/>
  <text x="155" y="65" fill="#f59e0b" font-size="13" font-weight="bold">S</text>
  <text x="155" y="205" fill="#22c55e" font-size="13" font-weight="bold">H</text>
  <text x="365" y="208" fill="#ef4444" font-size="13" font-weight="bold">M</text>
  <text x="412" y="172" fill="#ef4444" font-size="13" font-weight="bold">a</text>
  <text x="275" y="122" fill="#f59e0b" font-size="13" font-weight="bold">b</text>
  <text x="255" y="187" fill="#38bdf8" font-size="13" font-weight="bold">b'</text>
  <path d="M 326,195 A 30,30 0 0,0 331,178" fill="none" stroke="#38bdf8" stroke-width="2"/>
  <text x="308" y="178" fill="#38bdf8" font-size="12">φ</text>
  <text x="270" y="256" fill="#cbd5e1" font-size="12" text-anchor="middle">SH vuông góc (P): a vuông góc b &lt;=&gt; a vuông góc b' (HM); góc (SM, (P)) = góc SMH</text>
</svg>
<br><em>Hình 1: Mô hình hình chiếu vuông góc, góc giữa đường thẳng và mặt phẳng, định lí ba đường vuông góc</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Chứng minh đường thẳng $d$ vuông góc với mặt phẳng $(P)$ (hoặc $d \perp a$)
- **Bước 1:** Tìm trong $(P)$ hai đường thẳng $a, b$ cắt nhau tại một điểm sao cho dễ chứng minh $d \perp a$ và $d \perp b$.
- **Bước 2:** Để chứng minh hai đường thẳng chéo nhau $d$ và $c$ vuông góc với nhau, ta chọn một mặt phẳng $(P)$ chứa $c$ rồi chứng minh $d \perp (P) \Rightarrow d \perp c$.

### Dạng 2: Xác định và tính góc giữa đường thẳng $d$ và mặt phẳng $(P)$
- **Bước 1:** Tìm giao điểm $M = d \cap (P)$.
- **Bước 2:** Chọn một điểm $S \in d$ ($S \ne M$), dựng hoặc xác định hình chiếu vuông góc $H$ của $S$ lên $(P)$.
- **Bước 3:** Khi đó $HM$ là hình chiếu của $SM$ trên $(P)$, góc cần tìm là $\varphi = \widehat{SMH}$. Tính $\varphi$ bằng tỉ số lượng giác trong $\triangle SHM$ vuông tại $H$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình vuông cạnh $a$, cạnh bên $SA \perp (ABCD)$ và $SA = a\sqrt{6}$.
a) Chứng minh $BD \perp (SAC)$ và $BC \perp (SAB)$.  
b) Tính góc giữa đường thẳng $SC$ và mặt phẳng $(ABCD)$.

**Lời giải:**
a)
- Vì $ABCD$ là hình vuông nên $BD \perp AC$. Mặt khác $SA \perp (ABCD) \Rightarrow SA \perp BD$.
  Trong $(SAC)$, hai đường thẳng $SA$ và $AC$ cắt nhau tại $A$, suy ra $BD \perp (SAC)$.
- Tương tự, $BC \perp AB$ (góc hình vuông) và $BC \perp SA$ (vì $SA \perp (ABCD)$).
  Trong $(SAB)$, $SA \cap AB = A$, suy ra $BC \perp (SAB)$.

b) Đường thẳng $SC$ cắt $(ABCD)$ tại $C$. Vì $SA \perp (ABCD)$ nên $A$ là hình chiếu vuông góc của $S$ lên $(ABCD)$, do đó $AC$ là hình chiếu vuông góc của $SC$ lên $(ABCD)$.
Suy ra góc giữa $SC$ và $(ABCD)$ là $\widehat{SCA}$.
Trong hình vuông $ABCD$ cạnh $a$, ta có $AC = a\sqrt{2}$.
Xét $\triangle SAC$ vuông tại $A$:
$$\tan\widehat{SCA} = \frac{SA}{AC} = \frac{a\sqrt{6}}{a\sqrt{2}} = \sqrt{3} \Rightarrow \widehat{SCA} = 60^\circ$$
Vậy góc giữa đường thẳng $SC$ và mặt phẳng $(ABCD)$ bằng $60^\circ$.

---

### Ví dụ 2 (Vận dụng)
Cho hình chóp $S.ABC$ có đáy $ABC$ là tam giác vuông tại $B$, $AB = a$, $BC = a\sqrt{3}$, $SA \perp (ABC)$ và $SA = 2a$. Gọi $H, K$ lần lượt là hình chiếu vuông góc của $A$ lên $SB$ và $SC$.
a) Chứng minh $SC \perp (AHK)$.  
b) Tính $\sin$ của góc giữa đường thẳng $SB$ và mặt phẳng $(SAC)$.

**Lời giải:**
a) Ta có $BC \perp AB$ (do $\triangle ABC$ vuông tại $B$) và $BC \perp SA$ (do $SA \perp (ABC)$), nên $BC \perp (SAB)$.
Vì $AH \subset (SAB)$ nên $BC \perp AH$. Lại có $AH \perp SB$ (giả thiết), mà $SB \cap BC = B$ trong $(SBC)$, suy ra $AH \perp (SBC) \Rightarrow AH \perp SC$.
Kết hợp với $AK \perp SC$ và $AH \cap AK = A$ trong $(AHK)$, ta được $SC \perp (AHK)$.

b) Trong mặt phẳng $(ABC)$, kẻ $BM \perp AC$ tại $M$.
Vì $SA \perp (ABC)$ nên $SA \perp BM$. Kết hợp $BM \perp AC$ và $SA \cap AC = A$, suy ra $BM \perp (SAC)$.
Do đó $SM$ là hình chiếu vuông góc của $SB$ lên $(SAC)$, suy ra $(SB, (SAC)) = \widehat{BSM}$.
Trong $\triangle ABC$ vuông tại $B$:
$$AC = \sqrt{AB^2 + BC^2} = \sqrt{a^2 + 3a^2} = 2a, \qquad BM = \frac{AB \cdot BC}{AC} = \frac{a \cdot a\sqrt{3}}{2a} = \frac{a\sqrt{3}}{2}$$
Trong $\triangle SAB$ vuông tại $A$:
$$SB = \sqrt{SA^2 + AB^2} = \sqrt{(2a)^2 + a^2} = a\sqrt{5}$$
Xét $\triangle BSM$ vuông tại $M$:
$$\sin\widehat{BSM} = \frac{BM}{SB} = \frac{\frac{a\sqrt{3}}{2}}{a\sqrt{5}} = \frac{\sqrt{15}}{10}$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Bộ 3 "Vũ khí" chứng minh vuông góc trong hình chóp có $SA \perp (ABC)$:**
> - **Mô hình đáy vuông tại $B$:** $BC \perp (SAB)$ (mẫu mực để dựng $AH \perp SB \Rightarrow AH \perp (SBC)$).
> - **Đường cao hạ từ $A$ lên mặt bên $(SBC)$:** Luôn nhớ quy trình 2 bước: kẻ $AE \perp BC$ (chân $E$ có sẵn nếu đáy vuông tại $B$), rồi kẻ $AH \perp SE \Rightarrow AH \perp (SBC)$.
> - **Lỗi thường gặp:** Quên chỉ ra *"hai đường thẳng cắt nhau trong mặt phẳng"* khi suy ra $d \perp (P)$ trong bài tự luận sẽ bị mất điểm lập luận.

---
[⬅ Quay lại danh mục chương](./README.md)
