# 📌 Chủ Đề: Tụ Điện & Năng Lượng Điện Trường

> **Chương trình:** Vật Lí 11 (GDPT 2018)  
> **Chương III: Điện Trường**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nêu được cấu tạo, công dụng và kí hiệu của tụ điện trong mạch điện.
- Định nghĩa và viết được công thức tính điện dung của tụ điện $C = \frac{Q}{U}$, nắm vững đơn vị fara và các ước số thông dụng.
- Vận dụng được công thức tính điện dung tương đương của bộ tụ ghép nối tiếp và ghép song song.
- Viết và vận dụng được công thức tính năng lượng điện trường dự trữ trong tụ điện.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Tụ điện và cách tích điện cho tụ điện
- **Tụ điện** là một hệ gồm hai vật dẫn đặt gần nhau và ngăn cách nhau bằng một lớp cách điện (điện môi). Mỗi vật dẫn được gọi là một **bản tụ**.
- **Tụ điện phẳng** gồm hai bản kim loại phẳng đặt song song, diện tích đối diện $S$, cách nhau khoảng $d$, ở giữa là lớp điện môi có hằng số điện môi $\varepsilon$.
- **Tích điện cho tụ điện:** Nối hai bản tụ vào hai cực của nguồn điện một chiều có hiệu điện thế $U$. Bản nối với cực dương tích điện $+Q$, bản nối với cực âm tích điện $-Q$. Giá trị $|Q|$ gọi là **điện tích của tụ điện**.

### 2. Điện dung của tụ điện
- **Điện dung** của tụ điện là đại lượng đặc trưng cho khả năng tích điện của tụ điện ở một hiệu điện thế nhất định, được đo bằng thương số giữa điện tích $Q$ của tụ và hiệu điện thế $U$ giữa hai bản tụ:
  $$C = \frac{Q}{U}$$
- Điện dung $C$ **chỉ phụ thuộc vào cấu tạo** của tụ (hình dạng, kích thước hai bản, khoảng cách giữa chúng và chất điện môi), **không phụ thuộc** vào $Q$ hay $U$.
- **Đơn vị:** Trong hệ SI, đơn vị điện dung là **fara** (kí hiệu: $\text{F}$). Một tụ điện có điện dung $1\text{ F}$ nếu dưới hiệu điện thế $1\text{ V}$ nó tích được điện tích $1\text{ C}$. Các ước số thường dùng: $1\ \mu\text{F} = 10^{-6}\text{ F}$ (microfara); $1\ \text{nF} = 10^{-9}\text{ F}$ (nanofara); $1\ \text{pF} = 10^{-12}\text{ F}$ (picofara).
- **Thông số ghi trên vỏ tụ điện:** Ví dụ "$10\ \mu\text{F} - 250\text{ V}$" cho biết điện dung của tụ là $10\ \mu\text{F}$ và hiệu điện thế tối đa tụ chịu được (hiệu điện thế giới hạn) là $250\text{ V}$. Vượt quá giá trị này, điện môi bị đánh thủng và tụ hỏng.

### 3. Ghép tụ điện (Nối tiếp và Song song)
- **Ghép nối tiếp:** Điện tích các tụ bằng nhau; hiệu điện thế bộ tụ bằng tổng các hiệu điện thế thành phần; nghịch đảo điện dung tương đương bằng tổng nghịch đảo các điện dung thành phần ($C_b < C_{\text{min}}$).
- **Ghép song song:** Hiệu điện thế trên các tụ bằng nhau; điện tích bộ tụ bằng tổng các điện tích thành phần; điện dung tương đương bằng tổng các điện dung thành phần ($C_b > C_{\text{max}}$).

### 4. Năng lượng của tụ điện
- Khi tụ điện được tích điện, trong không gian giữa hai bản tụ tồn tại một điện trường mang năng lượng, gọi là **năng lượng điện trường** của tụ điện. Năng lượng này bằng công của nguồn điện thực hiện để đưa điện tích lên các bản tụ.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Đại lượng / Nội dung | Biểu thức chuẩn | Kí hiệu & Đơn vị (SI) |
| :--- | :--- | :--- |
| **Điện dung của tụ điện** | $$C = \frac{Q}{U} \implies Q = C \cdot U$$ | $C$: điện dung ($\text{F}$)<br>$Q$: điện tích ($\text{C}$); $U$: hiệu điện thế ($\text{V}$) |
| **Điện dung tụ điện phẳng** | $$C = \frac{\varepsilon S}{4\pi k d} = \frac{\varepsilon \varepsilon_0 S}{d}$$ | $S$: diện tích phần đối diện hai bản ($\text{m}^2$)<br>$d$: khoảng cách hai bản ($\text{m}$); $\varepsilon$: hằng số điện môi |
| **Ghép nối tiếp ($n$ tụ)** | $$Q_b = Q_1 = Q_2 = \dots$$<br>$$U_b = U_1 + U_2 + \dots$$<br>$$\frac{1}{C_b} = \frac{1}{C_1} + \frac{1}{C_2} + \dots$$ | $C_b = \frac{C_1 C_2}{C_1 + C_2}$ (với 2 tụ)<br>Khi mắc nối tiếp, $U_i$ tỉ lệ nghịch với $C_i$ |
| **Ghép song song ($n$ tụ)** | $$U_b = U_1 = U_2 = \dots$$<br>$$Q_b = Q_1 + Q_2 + \dots$$<br>$$C_b = C_1 + C_2 + \dots$$ | Khi mắc song song, $Q_i$ tỉ lệ thuận với $C_i$ |
| **Năng lượng điện trường trong tụ** | $$W = \frac{1}{2}QU = \frac{1}{2}CU^2 = \frac{Q^2}{2C}$$ | $W$: năng lượng của tụ điện ($\text{J}$) |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Tụ Điện"] --> B["Điện dung: C = Q / U"]
    B --> C["Đơn vị: F, microF, nF, pF"]
    B --> D["Tụ phẳng: C = epsilon.S / (4.pi.k.d)"]
    A --> E["Bộ tụ điện"]
    E --> F["Nối tiếp: Q bằng nhau, 1/Cb = 1/C1 + 1/C2"]
    E --> G["Song song: U bằng nhau, Cb = C1 + C2"]
    A --> H["Năng lượng: W = 1/2 Q.U = 1/2 C.U^2 = Q^2 / (2C)"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2" />
  <text x="270" y="26" fill="#f8fafc" font-family="Arial, sans-serif" font-size="14" font-weight="bold" text-anchor="middle">Hai cách ghép tụ điện cơ bản và đồ thị Q theo U</text>
  <text x="140" y="54" fill="#38bdf8" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">1. Ghép nối tiếp (Q1 = Q2)</text>
  <line x1="35" y1="88" x2="90" y2="88" stroke="#e2e8f0" stroke-width="2" />
  <line x1="90" y1="70" x2="90" y2="106" stroke="#38bdf8" stroke-width="3" /><line x1="102" y1="70" x2="102" y2="106" stroke="#38bdf8" stroke-width="3" />
  <line x1="102" y1="88" x2="178" y2="88" stroke="#e2e8f0" stroke-width="2" />
  <line x1="178" y1="70" x2="178" y2="106" stroke="#38bdf8" stroke-width="3" /><line x1="190" y1="70" x2="190" y2="106" stroke="#38bdf8" stroke-width="3" />
  <line x1="190" y1="88" x2="245" y2="88" stroke="#e2e8f0" stroke-width="2" />
  <circle cx="35" cy="88" r="3" fill="#f59e0b" /><circle cx="245" cy="88" r="3" fill="#f59e0b" />
  <text x="96" y="124" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="12" text-anchor="middle">C1</text>
  <text x="184" y="124" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="12" text-anchor="middle">C2</text>
  <text x="140" y="146" fill="#94a3b8" font-family="Arial, sans-serif" font-size="11" text-anchor="middle">1/Cb = 1/C1 + 1/C2 | U = U1 + U2</text>
  <line x1="30" y1="162" x2="255" y2="162" stroke="#1e293b" stroke-width="2" />
  <text x="140" y="184" fill="#22c55e" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">2. Ghép song song (U1 = U2)</text>
  <line x1="35" y1="222" x2="75" y2="222" stroke="#e2e8f0" stroke-width="2" /><line x1="75" y1="202" x2="75" y2="242" stroke="#e2e8f0" stroke-width="2" />
  <line x1="75" y1="202" x2="132" y2="202" stroke="#e2e8f0" stroke-width="2" /><line x1="75" y1="242" x2="132" y2="242" stroke="#e2e8f0" stroke-width="2" />
  <line x1="132" y1="190" x2="132" y2="214" stroke="#22c55e" stroke-width="3" /><line x1="144" y1="190" x2="144" y2="214" stroke="#22c55e" stroke-width="3" />
  <line x1="132" y1="230" x2="132" y2="254" stroke="#22c55e" stroke-width="3" /><line x1="144" y1="230" x2="144" y2="254" stroke="#22c55e" stroke-width="3" />
  <line x1="144" y1="202" x2="205" y2="202" stroke="#e2e8f0" stroke-width="2" /><line x1="144" y1="242" x2="205" y2="242" stroke="#e2e8f0" stroke-width="2" />
  <line x1="205" y1="202" x2="205" y2="242" stroke="#e2e8f0" stroke-width="2" /><line x1="205" y1="222" x2="245" y2="222" stroke="#e2e8f0" stroke-width="2" />
  <text x="160" y="198" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="11">C1</text>
  <text x="160" y="255" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="11">C2</text>
  <text x="140" y="270" fill="#94a3b8" font-family="Arial, sans-serif" font-size="11" text-anchor="middle">Cb = C1 + C2 | Q = Q1 + Q2</text>
  <line x1="275" y1="45" x2="275" y2="265" stroke="#334155" stroke-width="1.5" stroke-dasharray="4,4" />
  <text x="410" y="54" fill="#f59e0b" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">3. Đồ thị Q(U) &amp; Năng lượng W</text>
  <line x1="315" y1="225" x2="505" y2="225" stroke="#94a3b8" stroke-width="2" />
  <line x1="315" y1="225" x2="315" y2="75" stroke="#94a3b8" stroke-width="2" />
  <polygon points="315,225 465,225 465,105" fill="#f59e0b" fill-opacity="0.22" />
  <line x1="315" y1="225" x2="475" y2="97" stroke="#f59e0b" stroke-width="2.5" />
  <line x1="465" y1="105" x2="465" y2="225" stroke="#f59e0b" stroke-width="1.5" stroke-dasharray="4,4" />
  <line x1="315" y1="105" x2="465" y2="105" stroke="#f59e0b" stroke-width="1.5" stroke-dasharray="4,4" />
  <text x="505" y="242" fill="#e2e8f0" font-family="Arial, sans-serif" font-size="12" text-anchor="end">U (V)</text>
  <text x="308" y="80" fill="#e2e8f0" font-family="Arial, sans-serif" font-size="12" text-anchor="end">Q (C)</text>
  <text x="308" y="109" fill="#f59e0b" font-family="Arial, sans-serif" font-size="11" text-anchor="end">Q</text>
  <text x="465" y="240" fill="#f59e0b" font-family="Arial, sans-serif" font-size="11" text-anchor="middle">U</text>
  <text x="308" y="238" fill="#94a3b8" font-family="Arial, sans-serif" font-size="11" text-anchor="end">O</text>
  <text x="415" y="190" fill="#fde68a" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">W = 1/2 Q.U</text>
  <text x="410" y="264" fill="#94a3b8" font-family="Arial, sans-serif" font-size="11" text-anchor="middle">Diện tích tam giác = Năng lượng tụ</text>
</svg>
<br><em>Hình 4: Sơ đồ ghép tụ điện và ý nghĩa hình học của năng lượng điện trường trong tụ.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính điện tích, điện dung và năng lượng của một tụ điện
1. Đổi $C$ về fara ($\text{F}$), kiểm tra điều kiện an toàn $U \le U_{\text{giới hạn}}$.
2. Áp dụng $Q = CU$ và $W = \frac{1}{2}CU^2 = \frac{1}{2}QU = \frac{Q^2}{2C}$.

### Dạng 2: Bài toán ghép bộ tụ điện
1. Phân tích cấu trúc mạch (nối tiếp, song song hoặc hỗn hợp), tính điện dung tương đương $C_b$.
2. Tính điện tích tổng $Q_b = C_b U_b$, sau đó phân tách ngược lại theo quy tắc:
   - Nhánh **nối tiếp**: chung $Q$ ($Q = Q_1 = Q_2$), chia $U$ ($U_i = Q/C_i$).
   - Nhánh **song song**: chung $U$ ($U = U_1 = U_2$), chia $Q$ ($Q_i = C_i U$).
3. Lưu ý hiệu điện thế giới hạn của bộ tụ: mỗi tụ phải thỏa mãn $U_i \le U_{\text{max}, i}$.

### Dạng 3: Thay đổi cấu tạo tụ điện (khoảng cách $d$, điện môi $\varepsilon$)
- **Tụ vẫn nối với nguồn:** Hiệu điện thế $U$ **không đổi** ($U = \text{const}$), dùng $Q = CU$ và $W = \frac{1}{2}CU^2$ để xét sự biến thiên.
- **Tụ đã ngắt khỏi nguồn:** Điện tích $Q$ **không đổi** ($Q = \text{const}$), dùng $U = \frac{Q}{C}$ và $W = \frac{Q^2}{2C}$ để xét sự biến thiên.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Trên vỏ một tụ điện có ghi $20\ \mu\text{F} - 220\text{ V}$. Tụ điện được mắc vào nguồn điện không đổi có hiệu điện thế $U = 110\text{ V}$.  
a) Giải thích ý nghĩa các thông số ghi trên vỏ tụ điện.  
b) Tính điện tích tụ tích được và năng lượng điện trường dự trữ trong tụ điện.

**Lời giải:**
- **a)** Ý nghĩa thông số:
  - $20\ \mu\text{F} = 20 \times 10^{-6}\text{ F}$ là điện dung của tụ điện.
  - $220\text{ V}$ là hiệu điện thế giới hạn (tối đa) đặt vào hai bản tụ để tụ hoạt động an toàn mà không bị đánh thủng.
- **b)** Vì $U = 110\text{ V} < 220\text{ V}$ nên tụ hoạt động bình thường.  
  Điện tích tụ tích được:
  $$Q = C \cdot U = 20 \times 10^{-6} \cdot 110 = 2{,}2 \times 10^{-3}\text{ C} = 2{,}2\text{ mC}$$
  Năng lượng điện trường trong tụ:
  $$W = \frac{1}{2}CU^2 = \frac{1}{2} \cdot 20 \times 10^{-6} \cdot 110^2 = 0{,}121\text{ J}$$

### Ví dụ 2 (Vận dụng)
Cho hai tụ điện có điện dung lần lượt là $C_1 = 3\ \mu\text{F}$ và $C_2 = 6\ \mu\text{F}$. Mắc hai tụ điện nối tiếp nhau rồi nối vào nguồn điện có hiệu điện thế $U = 120\text{ V}$.  
a) Tính điện dung tương đương của bộ tụ, điện tích và hiệu điện thế trên mỗi tụ điện.  
b) Tính tổng năng lượng điện trường của bộ tụ điện.

**Lời giải:**
- **a)** Hai tụ mắc nối tiếp, điện dung tương đương của bộ tụ là:
  $$\frac{1}{C_b} = \frac{1}{C_1} + \frac{1}{C_2} = \frac{1}{3} + \frac{1}{6} = \frac{1}{2} \implies C_b = 2\ \mu\text{F} = 2 \times 10^{-6}\text{ F}$$
  Điện tích của bộ tụ và mỗi tụ điện:
  $$Q_1 = Q_2 = Q_b = C_b \cdot U = 2 \times 10^{-6} \cdot 120 = 2{,}4 \times 10^{-4}\text{ C}$$
  Hiệu điện thế trên mỗi tụ điện:
  $$U_1 = \frac{Q_1}{C_1} = \frac{2{,}4 \times 10^{-4}}{3 \times 10^{-6}} = 80\text{ V}; \qquad U_2 = \frac{Q_2}{C_2} = \frac{2{,}4 \times 10^{-4}}{6 \times 10^{-6}} = 40\text{ V}$$
  *(Kiểm tra lại: $U_1 + U_2 = 80 + 40 = 120\text{ V} = U$, chính xác).*
- **b)** Tổng năng lượng điện trường của bộ tụ điện:
  $$W_b = \frac{1}{2}C_b U^2 = \frac{1}{2} \cdot 2 \times 10^{-6} \cdot 120^2 = 0{,}0144\text{ J} = 14{,}4\text{ mJ}$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Ghi nhớ vàng bài Tụ điện:**
> 1. **Bản chất của $C$:** $C$ là hằng số đặc trưng cho tụ, **không tỉ lệ thuận với $Q$ hay tỉ lệ nghịch với $U$**; khi $U$ tăng gấp đôi thì $Q$ tăng gấp đôi để $C = Q/U$ không đổi.
> 2. **Quy tắc ghép tụ ngược với điện trở:** Nối tiếp thì cộng nghịch đảo ($\frac{1}{C_b} = \sum \frac{1}{C_i}$); Song song thì cộng trực tiếp ($C_b = \sum C_i$).
> 3. **Mẹo nhớ 2 trạng thái tụ:** "Nối nguồn thì $U$ không đổi; Ngắt nguồn thì $Q$ không đổi".
> 4. **Năng lượng tụ điện:** Nếu quên hệ số $\frac{1}{2}$, nhớ ngay diện tích tam giác đồ thị $Q(U)$ là $W = \frac{1}{2}QU$.

---
[⬅ Quay lại danh mục chương](./README.md)
