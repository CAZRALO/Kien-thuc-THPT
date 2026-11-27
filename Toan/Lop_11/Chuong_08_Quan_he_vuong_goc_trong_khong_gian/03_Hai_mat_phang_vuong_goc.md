# 📌 Chủ Đề: Hai Mặt Phẳng Vuông Góc, Hình Lăng Trụ Đứng Và Hình Chóp Đều

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương VIII: Quan Hệ Vuông Góc Trong Không Gian**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nắm vững khái niệm góc nhị diện, góc phẳng nhị diện và góc giữa hai mặt phẳng.
- Nhận biết điều kiện hai mặt phẳng vuông góc và vận dụng các tính chất liên quan để chứng minh vuông góc.
- Hiểu và vận dụng công thức diện tích hình chiếu vuông góc của một đa giác.
- Nhận biết cấu trúc, tính chất của hình lăng trụ đứng, hình lăng trụ đều, hình hộp chữ nhật, hình lập phương, hình chóp đều và hình chóp cụt đều.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Góc Nhị Diện Và Góc Giữa Hai Mặt Phẳng
- **Góc nhị diện** $[P, d, Q]$ gồm hai nửa mặt phẳng $(P)$ và $(Q)$ có chung bờ là đường thẳng $d$.
- **Góc phẳng nhị diện:** Chọn $O \in d$, kẻ tia $Ox \subset (P)$ và $Oy \subset (Q)$ sao cho $Ox \perp d, Oy \perp d$. Khi đó $\widehat{xOy}$ là góc phẳng nhị diện, có số đo từ $0^\circ$ đến $180^\circ$.
- **Góc giữa hai mặt phẳng** $(P)$ và $(Q)$ là góc giữa hai đường thẳng lần lượt vuông góc với $(P)$ và $(Q)$, có số đo $\varphi \in [0^\circ; 90^\circ]$.

### 2. Hai Mặt Phẳng Vuông Góc
- **Định nghĩa:** Hai mặt phẳng $(P)$ và $(Q)$ vuông góc với nhau, kí hiệu $(P) \perp (Q)$, nếu góc giữa chúng bằng $90^\circ$.
- **Định lí (Dấu hiệu nhận biết):** Nếu mặt phẳng $(P)$ chứa một đường thẳng $a$ vuông góc với mặt phẳng $(Q)$ thì $(P) \perp (Q)$: $\big(a \subset (P),\; a \perp (Q)\big) \Rightarrow (P) \perp (Q)$.
- **Tính chất cốt lõi:**
  1. Nếu $(P) \perp (Q)$ theo giao tuyến $d$, đường thẳng $a \subset (P)$ và $a \perp d$ thì $a \perp (Q)$.
  2. Nếu $(P)$ và $(Q)$ cắt nhau theo giao tuyến $d$ và cùng vuông góc với $(R)$ thì $d \perp (R)$.

### 3. Hình Lăng Trụ Đứng, Hình Chóp Đều Và Hình Chóp Cụt Đều
| Hình khối đặc biệt | Điều kiện định nghĩa | Tính chất hình học quan trọng |
| :--- | :--- | :--- |
| **Hình lăng trụ đứng** | Cạnh bên vuông góc với mặt đáy | Các mặt bên là hình chữ nhật; chiều cao $h$ bằng độ dài cạnh bên |
| **Hình lăng trụ đều** | Lăng trụ đứng có đáy là đa giác đều | Các mặt bên là những hình chữ nhật bằng nhau |
| **Hình hộp chữ nhật / Lập phương** | Lăng trụ đứng có đáy là hình chữ nhật / hình vuông (cạnh bên bằng cạnh đáy với lập phương) | Các mặt đều là hình chữ nhật / hình vuông; các đường chéo cắt nhau tại trung điểm |
| **Hình chóp đều** | Đáy là đa giác đều, các cạnh bên bằng nhau | Chân đường cao trùng với tâm đường tròn ngoại tiếp đáy; mặt bên là các tam giác cân bằng nhau |
| **Hình chóp cụt đều** | Cắt hình chóp đều bởi mặt phẳng song song đáy | Hai đáy là hai đa giác đều đồng dạng; mặt bên là các hình thang cân bằng nhau |

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Đại lượng / Quan hệ | Công thức chuẩn | Giải thích kí hiệu |
| :--- | :--- | :--- |
| **Góc giữa hai mặt phẳng** | $\cos \varphi = \|\cos \widehat{xOy}\|$ | $\varphi \in [0^\circ; 90^\circ]$; $\widehat{xOy}$ là góc phẳng nhị diện |
| **Diện tích hình chiếu vuông góc** | $S' = S \cdot \cos \varphi$ | $S$: diện tích đa giác thuộc $(P)$; $S'$: diện tích hình chiếu lên $(Q)$ |
| **Đường chéo hình hộp chữ nhật** | $d = \sqrt{a^2 + b^2 + c^2}$ | $a, b, c$ là ba kích thước (dài, rộng, cao) |
| **Đường chéo hình lập phương** | $d = a\sqrt{3}$ | $a$ là độ dài cạnh hình lập phương |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Hai mặt phẳng (P) và (Q) cắt nhau theo giao tuyến d"] --> B["Tìm điểm O trên d"]
    B --> C["Dựng Ox trong (P) và Oy trong (Q) cùng vuông góc d"]
    C --> D["Góc phẳng nhị diện là góc xOy"]
    D --> E{"Số đo góc giữa (P) và (Q)"}
    E -->|"Góc = 90 độ"| F["Hai mặt phẳng vuông góc: (P) vuông góc (Q)"]
    E -->|"0 <= phi <= 90 độ"| G["Diện tích hình chiếu: S' = S cos(phi)"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" fill="#f8fafc" font-size="15" font-weight="bold" text-anchor="middle">Góc Phẳng Nhị Diện &amp; Hai Mặt Phẳng Vuông Góc</text>
  <polygon points="90,220 350,220 430,150 170,150" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/>
  <text x="395" y="172" fill="#38bdf8" font-size="13" font-weight="bold">(Q)</text>
  <polygon points="170,150 350,220 390,95 210,45" fill="#1e293b" fill-opacity="0.72" stroke="#22c55e" stroke-width="2"/>
  <text x="225" y="68" fill="#22c55e" font-size="13" font-weight="bold">(P)</text>
  <line x1="150" y1="142" x2="375" y2="230" stroke="#f59e0b" stroke-width="2.5"/>
  <text x="382" y="238" fill="#f59e0b" font-size="13" font-weight="bold">d</text>
  <circle cx="260" cy="185" r="4" fill="#ef4444"/>
  <text x="247" y="198" fill="#f8fafc" font-size="12" font-weight="bold">O</text>
  <line x1="260" y1="185" x2="335" y2="165" stroke="#38bdf8" stroke-width="2.2"/>
  <text x="340" y="164" fill="#38bdf8" font-size="12" font-weight="bold">y</text>
  <line x1="260" y1="185" x2="292" y2="92" stroke="#22c55e" stroke-width="2.2"/>
  <text x="296" y="88" fill="#22c55e" font-size="12" font-weight="bold">x</text>
  <path d="M 271,153 A 34,34 0 0,1 293,176" fill="none" stroke="#ef4444" stroke-width="2.2"/>
  <text x="296" y="152" fill="#ef4444" font-size="13" font-weight="bold">φ</text>
  <rect x="24" y="236" width="492" height="30" rx="6" fill="#1e293b" stroke="#334155"/>
  <text x="270" y="256" fill="#e2e8f0" font-size="12" text-anchor="middle">Ox ⊥ d, Oy ⊥ d =&gt; φ = xOy | (P) ⊥ (Q) &lt;=&gt; φ = 90° | S' = S · cos(φ)</text>
</svg>
<br><em>Hình 1: Minh họa giao tuyến $d$, góc phẳng nhị diện $\widehat{xOy}$ và công thức hình chiếu.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Chứng Minh Hai Mặt Phẳng Vuông Góc
1. **Bước 1:** Tìm một đường thẳng $a$ nằm trong mặt phẳng $(P)$ (thường là đường cao hình chóp hoặc cạnh bên lăng trụ đứng).
2. **Bước 2:** Chứng minh $a$ vuông góc với hai đường thẳng cắt nhau nằm trong $(Q)$.
3. **Bước 3:** Suy ra $a \perp (Q)$ và kết luận $(P) \perp (Q)$.

### Dạng 2: Xác Định Góc Giữa Hai Mặt Phẳng Và Diện Tích Hình Chiếu
- **Cách 1 (Dựng góc phẳng nhị diện):** Tìm giao tuyến $d = (P) \cap (Q)$; từ chân đường cao $H$ kẻ $HM \perp d$ ($M \in d$), nối đỉnh $S$ với $M$ thì góc giữa hai mặt phẳng là $\widehat{SMH}$.
- **Cách 2 (Dùng diện tích hình chiếu):** Tính diện tích đa giác $S$ và diện tích hình chiếu $S'$ lên mặt đáy, rồi suy ra $\cos \varphi = \dfrac{S'}{S}$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Mức độ Nhận biết – Thông hiểu)
Cho hình chóp tứ giác đều $S.ABCD$ có cạnh đáy $AB = a$ và cạnh bên $SA = a\sqrt{2}$. Tính côsin góc giữa mặt bên $(SBC)$ và mặt đáy $(ABCD)$, từ đó kiểm chứng diện tích hình chiếu của $\Delta SBC$ lên $(ABCD)$.

**Lời giải:**
1. Gọi $O$ là tâm hình vuông $ABCD$. Vì $S.ABCD$ là hình chóp đều nên $SO \perp (ABCD)$.
2. Ta có $OA = \frac{AC}{2} = \frac{a\sqrt{2}}{2}$. Trong $\Delta SOA$ vuông tại $O$:
   $$SO = \sqrt{SA^2 - OA^2} = \sqrt{2a^2 - \frac{a^2}{2}} = \frac{a\sqrt{6}}{2}$$
3. Gọi $M$ là trung điểm $BC$. Ta có $OM \perp BC$ ($OM = \frac{a}{2}$) và $SO \perp BC \Rightarrow BC \perp (SOM) \Rightarrow SM \perp BC$. Vậy góc giữa $(SBC)$ và $(ABCD)$ là $\varphi = \widehat{SMO}$.
4. Trong $\Delta SOM$ vuông tại $O$:
   $$SM = \sqrt{SO^2 + OM^2} = \sqrt{\frac{6a^2}{4} + \frac{a^2}{4}} = \frac{a\sqrt{7}}{2} \Rightarrow \cos \varphi = \frac{OM}{SM} = \frac{a/2}{a\sqrt{7}/2} = \frac{\sqrt{7}}{7}$$
5. Hình chiếu của $\Delta SBC$ lên $(ABCD)$ là $\Delta OBC$ có $S' = \frac{1}{4} S_{ABCD} = \frac{a^2}{4}$. Ta có $S_{\Delta SBC} = \frac{1}{2} \cdot BC \cdot SM = \frac{a^2\sqrt{7}}{4}$, nên $S_{\Delta SBC} \cdot \cos \varphi = \frac{a^2\sqrt{7}}{4} \cdot \frac{1}{\sqrt{7}} = \frac{a^2}{4} = S'$.

### Ví dụ 2 (Mức độ Vận dụng)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình vuông cạnh $a$, $SA \perp (ABCD)$ và $SA = \frac{a\sqrt{6}}{2}$.  
a) Chứng minh $(SAC) \perp (SBD)$.  
b) Tính góc giữa hai mặt phẳng $(SBD)$ và $(ABCD)$, rồi tính diện tích $\Delta SBD$.

**Lời giải:**
a) Trong hình vuông $ABCD$ có $BD \perp AC$. Lại có $SA \perp (ABCD)$ nên $SA \perp BD$. Vì $AC \cap SA = A$ trong $(SAC)$, suy ra $BD \perp (SAC)$. Do $BD \subset (SBD)$ nên $(SBD) \perp (SAC)$.  
b) Gọi $O = AC \cap BD$. Theo câu a, $BD \perp (SAC)$ nên $SO \perp BD$ và $AO \perp BD$, suy ra góc giữa $(SBD)$ và $(ABCD)$ là $\varphi = \widehat{SOA}$.  
Với $AO = \frac{a\sqrt{2}}{2}$, trong $\Delta SAO$ vuông tại $A$:
$$\tan \varphi = \frac{SA}{AO} = \frac{a\sqrt{6}/2}{a\sqrt{2}/2} = \sqrt{3} \Rightarrow \varphi = 60^\circ$$
Hình chiếu của $\Delta SBD$ lên $(ABCD)$ là $\Delta ABD$ có $S_{\Delta ABD} = \frac{a^2}{2}$, suy ra:
$$S_{\Delta SBD} = \frac{S_{\Delta ABD}}{\cos 60^\circ} = \frac{a^2/2}{1/2} = a^2$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo giải nhanh & lỗi sai cần tránh:**
> - **Mẹo 3 bước dựng góc mặt bên và đáy:** Từ chân đường cao $H$, kẻ $HM \perp \text{giao tuyến } d$, nối đỉnh $S$ với $M$ $\Rightarrow$ góc cần tìm là $\widehat{SMH}$.
> - **Phân biệt góc nhị diện và góc hai mặt phẳng:** Góc phẳng nhị diện $\in [0^\circ; 180^\circ]$, còn góc giữa hai mặt phẳng $\in [0^\circ; 90^\circ]$.
> - **Lỗi hay gặp:** Quên kiểm tra điều kiện vuông góc với giao tuyến trước khi kết luận góc.

---
[⬅ Quay lại danh mục chương](./README.md)
