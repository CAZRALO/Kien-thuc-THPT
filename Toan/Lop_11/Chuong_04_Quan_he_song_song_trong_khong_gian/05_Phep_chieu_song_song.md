# 📌 Chủ Đề: Phép Chiếu Song Song Và Hình Biểu Diễn

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương IV: Quan Hệ Song Song Trong Không Gian**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nắm vững định nghĩa phép chiếu song song lên một mặt phẳng theo một phương chiếu cho trước.
- Phát biểu và vận dụng được các tính chất bảo toàn của phép chiếu song song (thẳng hàng, song song, tỉ số độ dài).
- Vận dụng quy tắc phép chiếu song song để vẽ đúng và đọc chính xác hình biểu diễn của một hình không gian (tam giác, hình bình hành, hình thang, đường tròn, hình chóp, hình lăng trụ).

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Định nghĩa phép chiếu song song
Cho mặt phẳng $(\alpha)$ và đường thẳng $\Delta$ cắt $(\alpha)$. Với mỗi điểm $M$ trong không gian, đường thẳng đi qua $M$ và song song (hoặc trùng) với $\Delta$ cắt $(\alpha)$ tại điểm $M'$ xác định duy nhất.
- $M'$ được gọi là **hình chiếu song song** của điểm $M$ trên mặt phẳng $(\alpha)$ theo phương chiếu $\Delta$.
- $(\alpha)$ gọi là **mặt phẳng chiếu**; $\Delta$ gọi là **phương chiếu**.
- Với một hình $\mathcal{H}$, tập hợp hình chiếu $M'$ của mọi điểm $M \in \mathcal{H}$ gọi là **hình chiếu song song** của $\mathcal{H}$ trên $(\alpha)$ theo phương $\Delta$.

### 2. Tính chất của phép chiếu song song
*Lưu ý: Xét các đường thẳng không song song với phương chiếu $\Delta$.*
1. **Bảo toàn sự thẳng hàng:** Biến ba điểm thẳng hàng thành ba điểm thẳng hàng và không làm thay đổi thứ tự của ba điểm đó.
2. **Bảo toàn hình dạng thẳng:** Biến đường thẳng thành đường thẳng, tia thành tia, đoạn thẳng thành đoạn thẳng.
3. **Bảo toàn quan hệ song song:** Biến hai đường thẳng song song thành hai đường thẳng song song hoặc trùng nhau.
4. **Bảo toàn tỉ số độ dài:** Biến tỉ số độ dài của hai đoạn thẳng nằm trên cùng một đường thẳng hoặc trên hai đường thẳng song song thành tỉ số bằng chính nó (tức $\frac{A'B'}{C'D'} = \frac{AB}{CD}$). Đặc biệt, hình chiếu của trung điểm một đoạn thẳng là trung điểm của đoạn thẳng hình chiếu.

### 3. Hình biểu diễn của một hình không gian
Hình biểu diễn của một hình không gian $\mathcal{H}$ là hình chiếu song song của $\mathcal{H}$ lên một mặt phẳng (hoặc hình đồng dạng với hình chiếu đó):
| Hình trong không gian | Hình biểu diễn chuẩn |
| :--- | :--- |
| Tam giác (đều, cân, vuông, thường) | Một tam giác bất kì |
| Hình bình hành, hình chữ nhật, hình thoi, hình vuông | Một hình bình hành |
| Hình thang ($AB \parallel CD$, tỉ số $\frac{AB}{CD} = k$) | Một hình thang ($A'B' \parallel C'D'$, giữ nguyên $\frac{A'B'}{C'D'} = k$) |
| Đường tròn | Một đường elip (hoặc đường tròn nếu mặt phẳng chứa đường tròn song song mặt phẳng chiếu) |

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

- **Kí hiệu phép chiếu song song:** $p_{(\alpha), \Delta}(M) = M'$ với $MM' \parallel \Delta$ (hoặc $MM' \equiv \Delta$) và $M' \in (\alpha)$.
- **Bảo toàn tỉ số đoạn thẳng cùng phương:** Nếu $AB \parallel CD$ (hoặc $A, B, C, D$ thẳng hàng) và đường thẳng chứa chúng không song song với $\Delta$ thì:
  $$\frac{A'B'}{C'D'} = \frac{AB}{CD}$$
- **Bảo toàn trung điểm và trọng tâm:**
  - $M$ là trung điểm $AB \implies M'$ là trung điểm $A'B'$.
  - $G$ là trọng tâm $\triangle ABC$ (không cùng phương chiếu $\Delta$) $\implies G'$ là trọng tâm $\triangle A'B'C'$.

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart LR
    A["Phép chiếu song song"] --> B["Thành phần: Mặt phẳng chiếu alpha và Phương chiếu Delta"]
    A --> C["Tính chất bảo toàn"]
    A --> D["Hình biểu diễn"]
    C --> C1["Thẳng hàng và thứ tự điểm"]
    C --> C2["Quan hệ song song"]
    C --> C3["Tỉ số đoạn thẳng cùng phương"]
    D --> D1["Tứ giác đặc biệt thành Hình bình hành"]
    D --> D2["Đường tròn thành Hình elip"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="26" fill="#f8fafc" font-size="15" font-weight="bold" text-anchor="middle">Phép chiếu song song lên mặt phẳng (α) theo phương Δ</text>
  <!-- Phương chiếu Delta -->
  <line x1="65" y1="50" x2="45" y2="125" stroke="#ef4444" stroke-width="2.5"/>
  <polygon points="45,125 43,115 52,118" fill="#ef4444"/>
  <text x="72" y="75" fill="#ef4444" font-size="13" font-weight="bold">Δ (phương chiếu)</text>
  <!-- Mặt phẳng chiếu (alpha) -->
  <polygon points="45,230 465,230 510,165 90,165" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/>
  <text x="75" y="218" fill="#38bdf8" font-size="14" font-weight="bold">(α)</text>
  <!-- Tam giác ABC trong không gian -->
  <polygon points="185,70 305,65 255,112" fill="#22c55e" fill-opacity="0.18" stroke="#22c55e" stroke-width="2.2"/>
  <circle cx="185" cy="70" r="3.5" fill="#22c55e"/><text x="172" y="68" fill="#22c55e" font-size="12" font-weight="bold">A</text>
  <circle cx="305" cy="65" r="3.5" fill="#22c55e"/><text x="312" y="68" fill="#22c55e" font-size="12" font-weight="bold">B</text>
  <circle cx="255" cy="112" r="3.5" fill="#22c55e"/><text x="262" y="114" fill="#22c55e" font-size="12" font-weight="bold">C</text>
  <!-- Tia chiếu song song Delta -->
  <line x1="185" y1="70" x2="155" y2="185" stroke="#94a3b8" stroke-width="1.5" stroke-dasharray="4,4"/>
  <line x1="305" y1="65" x2="275" y2="180" stroke="#94a3b8" stroke-width="1.5" stroke-dasharray="4,4"/>
  <line x1="255" y1="112" x2="225" y2="215" stroke="#94a3b8" stroke-width="1.5" stroke-dasharray="4,4"/>
  <!-- Hình chiếu A'B'C' -->
  <polygon points="155,185 275,180 225,215" fill="#f59e0b" fill-opacity="0.22" stroke="#f59e0b" stroke-width="2.2"/>
  <circle cx="155" cy="185" r="3.5" fill="#f59e0b"/><text x="138" y="190" fill="#f59e0b" font-size="12" font-weight="bold">A'</text>
  <circle cx="275" cy="180" r="3.5" fill="#f59e0b"/><text x="282" y="185" fill="#f59e0b" font-size="12" font-weight="bold">B'</text>
  <circle cx="225" cy="215" r="3.5" fill="#f59e0b"/><text x="233" y="222" fill="#f59e0b" font-size="12" font-weight="bold">C'</text>
  <!-- Hình tròn -> Elip minh họa bên phải -->
  <ellipse cx="405" cy="198" rx="45" ry="16" fill="#38bdf8" fill-opacity="0.15" stroke="#38bdf8" stroke-width="2"/>
  <line x1="360" y1="198" x2="450" y2="198" stroke="#38bdf8" stroke-width="1.2" stroke-dasharray="3,3"/>
  <circle cx="405" cy="198" r="3" fill="#f59e0b"/>
  <text x="405" y="176" fill="#cbd5e1" font-size="11" text-anchor="middle">Elip biểu diễn đường tròn</text>
  <text x="270" y="258" fill="#cbd5e1" font-size="12" text-anchor="middle">AA' ∥ BB' ∥ CC' ∥ Δ và giữ nguyên tỉ số đoạn thẳng cùng phương</text>
</svg>
<br><em>Hình 5: Phép chiếu song song tam giác và hình biểu diễn elip của đường tròn</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tìm hình chiếu song song của một điểm, đoạn thẳng hoặc hình phẳng
- **Bước 1:** Xác định mặt phẳng chiếu $(\alpha)$ và phương chiếu $\Delta$.
- **Bước 2:** Với điểm thuộc $(\alpha)$, hình chiếu là chính nó. Với điểm $S \notin (\alpha)$, kẻ đường thẳng qua $S$ song song với $\Delta$ cắt $(\alpha)$ tại $S'$.
- **Bước 3:** Vận dụng tính chất bảo toàn trung điểm, trọng tâm và tỉ số đoạn thẳng để xác định hình chiếu của các điểm chia đoạn còn lại.

### Dạng 2: Vẽ hình biểu diễn và xác định các yếu tố hình học trên hình biểu diễn
- **Phương pháp:** Không vẽ đúng độ lớn góc vuông hay độ dài bằng nhau của hai cạnh không song song; chỉ cần giữ đúng tính chất song song, cắt nhau và tỉ số độ dài trên các đường thẳng song song hoặc trùng nhau (ví dụ: vẽ tâm đường tròn nội/ngoại tiếp hình vuông là giao điểm hai đường chéo của hình bình hành biểu diễn).

### Dạng 3: Tính tỉ số hoặc độ dài thông qua hình chiếu song song
- **Phương pháp:** Chuyển bài toán không gian về bài toán hình học phẳng trên mặt phẳng chiếu $(\alpha)$, sử dụng định lí Thales và tỉ số đồng dạng trên $(\alpha)$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình bình hành tâm $O$ với $AC = 12\text{ cm}$. Gọi $M$ là trung điểm của cạnh $SA$. Xét phép chiếu song song lên mặt phẳng $(ABCD)$ theo phương chiếu $SO$.
a) Tìm hình chiếu của các điểm $S, A, M$ trên $(ABCD)$.  
b) Tính độ dài đoạn thẳng $OM'$ (với $M'$ là hình chiếu của $M$).

**Lời giải:**
- **a)** Đường thẳng $SO$ cắt mặt phẳng $(ABCD)$ tại $O$, nên hình chiếu của $S$ là $S' = O$.
  - Điểm $A \in (ABCD)$ nên hình chiếu của $A$ là $A' = A$.
  - Phép chiếu song song bảo toàn trung điểm: $M$ là trung điểm của $SA$ nên hình chiếu $M'$ là trung điểm của đoạn $S'A' = OA$.
- **b)** Vì $ABCD$ là hình bình hành tâm $O$ nên $OA = \frac{1}{2}AC = \frac{1}{2} \cdot 12 = 6\text{ cm}$.
  - Vì $M'$ là trung điểm của $OA$ nên:
    $$OM' = \frac{1}{2}OA = \frac{1}{2} \cdot 6 = 3\text{ (cm)}$$

### Ví dụ 2 (Vận dụng)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình thang ($AB \parallel CD$, $AB = 2CD$) và $AC = 15\text{ cm}$. Gọi $M$ là trung điểm của $SA$ và $G$ là trọng tâm của $\triangle SCD$. Xét phép chiếu song song lên mặt phẳng $(ABCD)$ theo phương chiếu $SB$.
a) Xác định hình chiếu $M'$ của $M$ và $G'$ của $G$ trên $(ABCD)$.  
b) Chứng minh ba điểm $M', G', D$ thẳng hàng và tính độ dài đoạn thẳng $M'G'$.

**Lời giải:**
- **a)** Vì phương chiếu là $SB$ và $SB \cap (ABCD) = \{B\}$ nên hình chiếu của $S$ là $S' = B$. Các điểm $A, C, D \in (ABCD)$ có hình chiếu là chính chúng.
  - $M$ là trung điểm $SA \implies M'$ là trung điểm của $BA$.
  - Gọi $N$ là trung điểm của $CD$. Trong $\triangle SCD$, $G$ thuộc $SN$ và $\frac{SG}{SN} = \frac{2}{3}$. Do đó $G'$ thuộc $BN$ sao cho $\frac{BG'}{BN} = \frac{2}{3}$, tức $G'$ là **trọng tâm $\triangle BCD$**.
- **b)** Ta có $M'$ là trung điểm $AB$ nên $AM' = M'B = \frac{1}{2}AB = CD$.
  - Vì $M'B \parallel CD$ và $M'B = CD$ nên $BM'DC$ là hình bình hành. Gọi $I$ là giao điểm hai đường chéo $BC$ và $M'D$, suy ra $I$ là trung điểm của $BC$ và $M'D$.
  - Trong $\triangle BCD$, $DI$ là đường trung tuyến nên trọng tâm $G'$ nằm trên $DI$ và $\frac{DG'}{DI} = \frac{2}{3}$. Suy ra ba điểm $M', G', D$ thẳng hàng.
  - Do $I$ là trung điểm $M'D$ nên $DI = \frac{1}{2}M'D \implies DG' = \frac{2}{3} \cdot \frac{1}{2}M'D = \frac{1}{3}M'D \implies M'G' = \frac{2}{3}M'D$.
  - Mặt khác, tứ giác $AM'DC$ có $AM' \parallel CD$ và $AM' = CD$ nên là hình bình hành, suy ra $M'D = AC = 15\text{ cm}$.
  - Vậy:
    $$M'G' = \frac{2}{3} \cdot 15 = 10\text{ (cm)}$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Không bảo toàn góc và độ dài chung:** Phép chiếu song song **KHÔNG** bảo toàn độ lớn góc (góc vuông có thể thành góc nhọn hoặc góc tù) và **KHÔNG** bảo toàn tỉ số hai đoạn thẳng không song song.
> - **Chìa khóa nhận dạng hình biểu diễn:** Mọi hình bình hành đặc biệt (vuông, chữ nhật, thoi) đều vẽ thành **hình bình hành**; hình tròn vẽ thành **elip**; hình chiếu điểm cắt mặt chiếu thì đứng yên tại chỗ.
> - **Mẹo kiểm tra hình biểu diễn sai:** Kiểm tra xem hai đoạn thẳng song song hoặc trung điểm có còn song song / là trung điểm trên hình vẽ hay không.

[⬅ Quay lại danh mục chương](./README.md)
