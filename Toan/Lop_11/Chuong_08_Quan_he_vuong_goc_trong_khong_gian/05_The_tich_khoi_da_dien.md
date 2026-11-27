# 📌 Chủ Đề: Thể Tích Khối Chóp, Khối Lăng Trụ Và Khối Hộp

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương VIII: Quan Hệ Vuông Góc Trong Không Gian**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nắm vững các công thức tính thể tích khối chóp, khối chóp cụt đều, khối lăng trụ, khối hộp chữ nhật và khối lập phương.
- Xác định chính xác đường cao và diện tích đáy trong nhiều mô hình hình học không gian khác nhau.
- Biết sử dụng phương pháp chia nhỏ khối đa diện và tỉ số thể tích (Simson) để giải các bài toán tổng hợp.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Khái Niệm Và Tính Chất Thể Tích Khối Đa Diện
- Mỗi khối đa diện có một **thể tích** là một số dương $V > 0$, đặc trưng cho phần không gian mà khối đa diện chiếm giữ.
- **Tính chất cơ bản:**
  + Hai khối đa diện bằng nhau thì có thể tích bằng nhau.
  + Nếu khối đa diện được chia thành nhiều khối nhỏ không có điểm trong chung thì thể tích bằng tổng thể tích các khối nhỏ.
  + Khối lập phương có cạnh bằng $1$ (đơn vị độ dài) có thể tích bằng $1$ (đơn vị thể tích).

### 2. Khối Lăng Trụ Và Khối Hộp
- **Chiều cao $h$ của khối lăng trụ** là khoảng cách giữa hai mặt phẳng đáy: $h = d\big((A'B'C'\dots), (ABC\dots)\big)$.
- Với **lăng trụ đứng**, chiều cao bằng độ dài cạnh bên; với **lăng trụ xiên**, cần hạ đường vuông góc từ một đỉnh của đáy này xuống mặt phẳng đáy kia.
- **Khối hộp** là khối lăng trụ có đáy là hình bình hành; khối hộp chữ nhật có các mặt là hình chữ nhật; khối lập phương có các mặt là hình vuông.

### 3. Khối Chóp Và Khối Chóp Cụt Đều
- **Chiều cao $h$ của khối chóp** là khoảng cách từ đỉnh $S$ đến mặt phẳng đáy: $h = d\big(S, (\text{đáy})\big)$.
- *Các vị trí chân đường cao $H$ thường gặp:*
  + Cạnh bên $SA \perp \text{đáy} \Rightarrow H \equiv A$; mặt bên $(SAB) \perp \text{đáy} \Rightarrow$ hạ $SH \perp AB$.
  + Hai mặt bên cùng vuông góc đáy $\Rightarrow$ giao tuyến hai mặt bên đó là đường cao; hình chóp đều $\Rightarrow H$ là tâm đáy.
- **Khối chóp cụt đều:** Có hai đáy song song là hai đa giác đều đồng dạng, chiều cao $h$ là khoảng cách giữa hai mặt đáy.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Khối đa diện | Công thức thể tích | Giải thích kí hiệu |
| :--- | :--- | :--- |
| **Khối chóp** | $V = \dfrac{1}{3} B \cdot h$ | $B$: diện tích đáy; $h$: chiều cao |
| **Khối lăng trụ** | $V = B \cdot h$ | $B$: diện tích đáy; $h$: chiều cao giữa hai đáy |
| **Khối hộp chữ nhật** | $V = a \cdot b \cdot c$ | $a, b, c$: độ dài ba kích thước xuất phát từ một đỉnh |
| **Khối lập phương** | $V = a^3$ | $a$: độ dài cạnh hình lập phương |
| **Khối chóp cụt đều** | $V = \dfrac{1}{3} h \left(B + \sqrt{B \cdot B'} + B'\right)$ | $B, B'$: diện tích hai đáy; $h$: chiều cao |
| **Tỉ số thể tích (Simson)** | $\dfrac{V_{S.A'B'C'}}{V_{S.ABC}} = \dfrac{SA'}{SA} \cdot \dfrac{SB'}{SB} \cdot \dfrac{SC'}{SC}$ | $A', B', C'$ lần lượt thuộc các tia $SA, SB, SC$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Bài toán tính thể tích V"] --> B["Bước 1: Tính diện tích đáy B"]
    A --> C["Bước 2: Xác định đường cao h"]
    C --> C1["SA vuông góc đáy -> h = SA"]
    C --> C2["Mặt bên vuông góc đáy -> hạ SH vuông góc giao tuyến"]
    C --> C3["Chóp đều -> h = SO với O là tâm đáy"]
    B & C1 & C2 & C3 --> D{"Chọn đúng công thức"}
    D -->|"Khối chóp"| E["V = 1/3 B.h"]
    D -->|"Khối lăng trụ"| F["V = B.h"]
    D -->|"Chóp cụt đều"| G["V = 1/3 h(B + sqrt(B.B') + B')"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" fill="#f8fafc" font-size="15" font-weight="bold" text-anchor="middle">So Sánh Khối Chóp Và Khối Lăng Trụ Cùng Đáy B, Chiều Cao h</text>
  <polygon points="65,205 215,205 170,158" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/>
  <line x1="145" y1="58" x2="65" y2="205" stroke="#94a3b8" stroke-width="1.8"/>
  <line x1="145" y1="58" x2="215" y2="205" stroke="#94a3b8" stroke-width="1.8"/>
  <line x1="145" y1="58" x2="170" y2="158" stroke="#94a3b8" stroke-width="1.4" stroke-dasharray="4,3"/>
  <line x1="145" y1="58" x2="145" y2="188" stroke="#ef4444" stroke-width="2.4"/>
  <circle cx="145" cy="58" r="3.5" fill="#f8fafc"/><text x="145" y="49" fill="#f8fafc" font-size="12" text-anchor="middle" font-weight="bold">S</text>
  <text x="155" y="132" fill="#ef4444" font-size="12" font-weight="bold">h</text>
  <text x="140" y="232" fill="#38bdf8" font-size="13" text-anchor="middle" font-weight="bold">V = (1/3) · B · h</text>
  <polygon points="310,205 460,205 415,158" fill="#1e293b" stroke="#22c55e" stroke-width="2"/>
  <polygon points="335,88 485,88 440,52" fill="#1e293b" stroke="#22c55e" stroke-width="2"/>
  <line x1="310" y1="205" x2="335" y2="88" stroke="#94a3b8" stroke-width="1.8"/>
  <line x1="460" y1="205" x2="485" y2="88" stroke="#94a3b8" stroke-width="1.8"/>
  <line x1="415" y1="158" x2="440" y2="52" stroke="#94a3b8" stroke-width="1.4" stroke-dasharray="4,3"/>
  <line x1="335" y1="88" x2="335" y2="205" stroke="#f59e0b" stroke-width="2.4"/>
  <text x="345" y="146" fill="#f59e0b" font-size="12" font-weight="bold">h</text>
  <text x="395" y="232" fill="#22c55e" font-size="13" text-anchor="middle" font-weight="bold">V = B · h</text>
  <rect x="24" y="246" width="492" height="24" rx="6" fill="#1e293b" stroke="#334155"/>
  <text x="270" y="262" fill="#e2e8f0" font-size="11.5" text-anchor="middle">Chú ý: Lăng trụ tam giác bất kì có thể chia thành 3 khối chóp tam giác bằng nhau về thể tích</text>
</svg>
<br><em>Hình 3: Đối chiếu trực quan công thức thể tích khối chóp và khối lăng trụ.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính Thể Tích Khối Chóp Và Khối Lăng Trụ Trực Tiếp
- **Bước 1:** Tính diện tích đáy $B$ (tam giác đều cạnh $a$: $S = \frac{a^2\sqrt{3}}{4}$; tam giác vuông; hình thoi; hình thang...).
- **Bước 2:** Xác định chân đường cao $H$ và tính $h$ qua định lí Pythagore, tỉ số lượng giác (góc giữa cạnh bên/mặt bên với đáy) hoặc khoảng cách.
- **Bước 3:** Thay vào công thức $V = \frac{1}{3}Bh$ (chóp) hoặc $V = Bh$ (lăng trụ).

### Dạng 2: Phân Chia Khối Đa Diện Và Tỉ Số Thể Tích
- Khi khối cần tính không có đường cao dễ thấy, tách thành tổng hoặc hiệu các khối chóp/lăng trụ đơn giản hơn.
- Với lăng trụ $ABC.A'B'C'$ có thể tích $V$: khối chóp $A'.ABC$ có thể tích $\frac{1}{3}V$, nên khối chóp tứ giác $A'.BCC'B'$ có thể tích $\frac{2}{3}V$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Mức độ Nhận biết – Thông hiểu)
Cho khối chóp tứ giác đều $S.ABCD$ có cạnh đáy bằng $a$ và góc giữa cạnh bên và mặt phẳng đáy bằng $60^\circ$. Tính thể tích khối chóp $S.ABCD$.

**Lời giải:**
1. Đáy $ABCD$ là hình vuông cạnh $a$ nên diện tích đáy là $B = S_{ABCD} = a^2$.
2. Gọi $O = AC \cap BD$. Vì $S.ABCD$ là hình chóp đều nên $SO \perp (ABCD)$, suy ra $OA$ là hình chiếu vuông góc của $SA$ lên $(ABCD)$, do đó $\widehat{(SA, (ABCD))} = \widehat{SAO} = 60^\circ$.
3. Ta có $OA = \frac{AC}{2} = \frac{a\sqrt{2}}{2}$. Trong $\Delta SOA$ vuông tại $O$:
   $$SO = OA \cdot \tan 60^\circ = \frac{a\sqrt{2}}{2} \cdot \sqrt{3} = \frac{a\sqrt{6}}{2}$$
4. Thể tích khối chóp $S.ABCD$ là:
   $$V = \frac{1}{3} B \cdot SO = \frac{1}{3} \cdot a^2 \cdot \frac{a\sqrt{6}}{2} = \frac{a^3\sqrt{6}}{6}$$

### Ví dụ 2 (Mức độ Vận dụng)
Cho khối lăng trụ tam giác $ABC.A'B'C'$ có đáy $ABC$ là tam giác đều cạnh $a$. Hình chiếu vuông góc của $A'$ lên $(ABC)$ là trung điểm $H$ của $AB$. Biết góc giữa mặt phẳng $(AA'C'C)$ và $(ABC)$ bằng $60^\circ$. Tính thể tích khối lăng trụ $ABC.A'B'C'$ và thể tích khối chóp $B.ACC'A'$.

**Lời giải:**
1. Đáy $ABC$ là tam giác đều cạnh $a$ nên $B = S_{\Delta ABC} = \frac{a^2\sqrt{3}}{4}$.
2. Gọi $I$ là trung điểm $AC$, ta có $BI \perp AC$ và $BI = \frac{a\sqrt{3}}{2}$. Kẻ $HK \perp AC$ tại $K$; vì $A'H \perp (ABC)$ nên $AC \perp (A'HK) \Rightarrow A'K \perp AC$. Do đó góc giữa $(AA'C'C)$ và $(ABC)$ là $\widehat{A'KH} = 60^\circ$.
3. Trong $\Delta ABI$, $H$ là trung điểm $AB$ và $HK \parallel BI$ nên $HK = \frac{1}{2} BI = \frac{a\sqrt{3}}{4}$.
4. Trong $\Delta A'HK$ vuông tại $H$:
   $$A'H = HK \cdot \tan 60^\circ = \frac{a\sqrt{3}}{4} \cdot \sqrt{3} = \frac{3a}{4}$$
5. Thể tích khối lăng trụ là:
   $$V_{ABC.A'B'C'} = B \cdot A'H = \frac{a^2\sqrt{3}}{4} \cdot \frac{3a}{4} = \frac{3a^3\sqrt{3}}{16}$$
6. Ta có $V_{B.A'B'C'} = \frac{1}{3} V_{ABC.A'B'C'}$, suy ra thể tích khối chóp $B.ACC'A'$ là:
   $$V_{B.ACC'A'} = V_{ABC.A'B'C'} - V_{B.A'B'C'} = \frac{2}{3} V_{ABC.A'B'C'} = \frac{2}{3} \cdot \frac{3a^3\sqrt{3}}{16} = \frac{a^3\sqrt{3}}{8}$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Công thức vàng & lưu ý tránh mất điểm:**
> - **Đừng quên hệ số $\dfrac{1}{3}$** ở khối chóp và khối chóp cụt đều; **không có $\dfrac{1}{3}$** ở khối lăng trụ và khối hộp!
> - **Nhớ nhanh diện tích tam giác đều cạnh $a$:** $S = \dfrac{a^2\sqrt{3}}{4}$; **tứ diện đều cạnh $a$:** $V = \dfrac{a^3\sqrt{2}}{12}$.
> - **Cảnh giác với tỉ số Simson:** Công thức $\dfrac{V_{S.A'B'C'}}{V_{S.ABC}} = \dfrac{SA'}{SA} \cdot \dfrac{SB'}{SB} \cdot \dfrac{SC'}{SC}$ **CHỈ đúng cho khối chóp tam giác**, không áp dụng trực tiếp cho khối chóp tứ giác!

---
[⬅ Quay lại danh mục chương](./README.md)
