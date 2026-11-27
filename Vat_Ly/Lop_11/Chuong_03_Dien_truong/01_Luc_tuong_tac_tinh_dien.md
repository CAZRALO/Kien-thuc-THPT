# 📌 Chủ Đề: Lực Tương Tác Tĩnh Điện (Định Luật Coulomb)

> **Chương trình:** Vật Lí 11 (GDPT 2018)  
> **Chương III: Điện Trường**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Phát biểu và viết được biểu thức định luật Coulomb về lực tương tác tĩnh điện giữa hai điện tích điểm trong chân không và trong điện môi đồng chất.
- Xác định được phương, chiều và độ lớn của lực tương tác giữa hai điện tích điểm.
- Vận dụng nguyên lí chồng chất lực tĩnh điện để tìm hợp lực tác dụng lên một điện tích điểm và giải quyết bài toán cân bằng của điện tích.
- Thực hiện được phép tính quy đổi đơn vị điện tích, khoảng cách và kiểm soát hằng số điện môi trong các bài toán thực tế.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Điện tích điểm và sự tương tác giữa các điện tích
- **Điện tích điểm** là một vật tích điện có kích thước rất nhỏ so với khoảng cách tới điểm mà ta xét.
- Có hai loại điện tích là **điện tích dương** ($q > 0$) và **điện tích âm** ($q < 0$). Các điện tích **cùng dấu thì đẩy nhau**, **trái dấu thì hút nhau**.
- Trong hệ SI, đơn vị đo điện tích là **coulomb** (kí hiệu: $\text{C}$). Điện tích nguyên tố có độ lớn $e = 1{,}6 \times 10^{-19}\text{ C}$.

### 2. Định luật Coulomb (Cu-lông)
- **Nội dung:** Lực hút hay đẩy giữa hai điện tích điểm đặt trong chân không có phương trùng với đường thẳng nối hai điện tích điểm đó, có độ lớn tỉ lệ thuận với tích độ lớn của hai điện tích và tỉ lệ nghịch với bình phương khoảng cách giữa chúng.
- **Đặc điểm vectơ lực $\vec{F}_{12}$** (lực do $q_1$ tác dụng lên $q_2$):
  - **Điểm đặt:** Tại điện tích chịu lực ($q_2$).
  - **Phương:** Trùng với đường thẳng nối hai điện tích.
  - **Chiều:** Hướng ra xa $q_1$ nếu $q_1 q_2 > 0$ (đẩy nhau); hướng về phía $q_1$ nếu $q_1 q_2 < 0$ (hút nhau).
  - Theo định luật III Newton: $\vec{F}_{12} = -\vec{F}_{21}$ (hai lực trực đối).

### 3. Ảnh hưởng của môi trường điện môi
- **Điện môi** là môi trường cách điện (như không khí khô, nước tinh khiết, dầu hỏa, thủy tinh...).
- Khi đặt hai điện tích điểm trong một môi trường điện môi đồng chất có **hằng số điện môi** $\varepsilon$ ($\varepsilon \ge 1$), lực tương tác giữa chúng giảm đi $\varepsilon$ lần so với khi đặt trong chân không. Với chân không: $\varepsilon = 1$; với không khí ở điều kiện chuẩn: $\varepsilon \approx 1{,}0006 \approx 1$.

### 4. Nguyên lí chồng chất lực tĩnh điện
- Nếu một điện tích điểm $q_0$ chịu tác dụng đồng thời của nhiều điện tích điểm $q_1, q_2, \dots, q_n$ thì hợp lực tác dụng lên $q_0$ bằng tổng vectơ các lực thành phần do từng điện tích gây ra (khi không có mặt các điện tích khác):
  $$\vec{F} = \vec{F}_1 + \vec{F}_2 + \dots + \vec{F}_n$$

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Đại lượng / Định luật | Biểu thức chuẩn | Kí hiệu & Đơn vị (SI) |
| :--- | :--- | :--- |
| **Định luật Coulomb trong chân không** | $F = \frac{\vert q_1 q_2\vert }{4\pi\varepsilon_0 r^2} = k\frac{\vert q_1 q_2\vert }{r^2}$ | $F$: độ lớn lực tĩnh điện ($\text{N}$)<br>$q_1, q_2$: giá trị điện tích ($\text{C}$)<br>$r$: khoảng cách hai điện tích ($\text{m}$) |
| **Hằng số Coulomb $k$** | $k = \frac{1}{4\pi\varepsilon_0} \approx 9 \times 10^9\ \frac{\text{N}\cdot\text{m}^2}{\text{C}^2}$ | $\varepsilon_0 \approx 8{,}85 \times 10^{-12}\ \frac{\text{C}^2}{\text{N}\cdot\text{m}^2}$ (hằng số điện) |
| **Định luật Coulomb trong điện môi** | $F = k\frac{\vert q_1 q_2\vert }{\varepsilon r^2}$ | $\varepsilon$: hằng số điện môi (không đơn vị, $\varepsilon \ge 1$) |
| **Tổng hợp hai lực đồng quy** | $F = \sqrt{F_1^2 + F_2^2 + 2F_1 F_2 \cos\alpha}$ | $\alpha = (\vec{F}_1, \vec{F}_2)$: góc hợp bởi hai vectơ lực thành phần |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Lực Tương Tác Tĩnh Điện"] --> B["Hai điện tích điểm q1, q2"]
    B --> C{"Xét dấu tích q1.q2"}
    C -- "q1.q2 > 0" --> D["Cùng dấu: Lực đẩy"]
    C -- "q1.q2 < 0" --> E["Trái dấu: Lực hút"]
    B --> F["Độ lớn: F = k.|q1.q2| / (epsilon.r^2)"]
    A --> G["Nhiều điện tích tác dụng lên q0"]
    G --> H["Nguyên lí chồng chất: F_tong = F1 + F2 + ..."]
    H --> I["Quy tắc hình bình hành / Chiếu tọa độ"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="arrowBlue" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#38bdf8" />
    </marker>
    <marker id="arrowGreen" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#22c55e" />
    </marker>
    <marker id="arrowAmber" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#f59e0b" />
    </marker>
  </defs>
  <rect x="0" y="0" width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2" />
  <text x="270" y="28" fill="#f8fafc" font-family="Arial, sans-serif" font-size="15" font-weight="bold" text-anchor="middle">Tương tác tĩnh điện giữa hai điện tích điểm</text>

  <!-- Trường hợp 1: Cùng dấu đẩy nhau -->
  <text x="270" y="58" fill="#94a3b8" font-family="Arial, sans-serif" font-size="13" text-anchor="middle">1. Hai điện tích cùng dấu (q1.q2 &gt; 0): Đẩy nhau</text>
  <line x1="110" y1="95" x2="430" y2="95" stroke="#475569" stroke-width="1.5" stroke-dasharray="5,5" />
  <line x1="190" y1="95" x2="105" y2="95" stroke="#38bdf8" stroke-width="3" marker-end="url(#arrowBlue)" />
  <line x1="350" y1="95" x2="435" y2="95" stroke="#38bdf8" stroke-width="3" marker-end="url(#arrowBlue)" />
  <circle cx="190" cy="95" r="14" fill="#ef4444" stroke="#fca5a5" stroke-width="2" />
  <circle cx="350" cy="95" r="14" fill="#ef4444" stroke="#fca5a5" stroke-width="2" />
  <text x="190" y="100" fill="#ffffff" font-family="Arial, sans-serif" font-size="13" font-weight="bold" text-anchor="middle">+</text>
  <text x="350" y="100" fill="#ffffff" font-family="Arial, sans-serif" font-size="13" font-weight="bold" text-anchor="middle">+</text>
  <text x="190" y="126" fill="#e2e8f0" font-family="Arial, sans-serif" font-size="12" text-anchor="middle">q1 &gt; 0</text>
  <text x="350" y="126" fill="#e2e8f0" font-family="Arial, sans-serif" font-size="12" text-anchor="middle">q2 &gt; 0</text>
  <text x="135" y="83" fill="#38bdf8" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">F21</text>
  <text x="405" y="83" fill="#38bdf8" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">F12</text>
  <text x="270" y="114" fill="#f59e0b" font-family="Arial, sans-serif" font-size="12" text-anchor="middle">r</text>

  <!-- Đường phân cách -->
  <line x1="40" y1="148" x2="500" y2="148" stroke="#1e293b" stroke-width="2" />

  <!-- Trường hợp 2: Trái dấu hút nhau -->
  <text x="270" y="176" fill="#94a3b8" font-family="Arial, sans-serif" font-size="13" text-anchor="middle">2. Hai điện tích trái dấu (q1.q2 &lt; 0): Hút nhau</text>
  <line x1="110" y1="215" x2="430" y2="215" stroke="#475569" stroke-width="1.5" stroke-dasharray="5,5" />
  <line x1="170" y1="215" x2="245" y2="215" stroke="#22c55e" stroke-width="3" marker-end="url(#arrowGreen)" />
  <line x1="370" y1="215" x2="295" y2="215" stroke="#22c55e" stroke-width="3" marker-end="url(#arrowGreen)" />
  <circle cx="170" cy="215" r="14" fill="#ef4444" stroke="#fca5a5" stroke-width="2" />
  <circle cx="370" cy="215" r="14" fill="#38bdf8" stroke="#bae6fd" stroke-width="2" />
  <text x="170" y="220" fill="#ffffff" font-family="Arial, sans-serif" font-size="13" font-weight="bold" text-anchor="middle">+</text>
  <text x="370" y="220" fill="#ffffff" font-family="Arial, sans-serif" font-size="15" font-weight="bold" text-anchor="middle">-</text>
  <text x="170" y="246" fill="#e2e8f0" font-family="Arial, sans-serif" font-size="12" text-anchor="middle">q1 &gt; 0</text>
  <text x="370" y="246" fill="#e2e8f0" font-family="Arial, sans-serif" font-size="12" text-anchor="middle">q2 &lt; 0</text>
  <text x="220" y="203" fill="#22c55e" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">F21</text>
  <text x="320" y="203" fill="#22c55e" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">F12</text>
  <text x="270" y="262" fill="#f59e0b" font-family="Arial, sans-serif" font-size="12" text-anchor="middle">F12 = F21 = k.|q1.q2| / (epsilon.r^2)</text>
</svg>
<br><em>Hình 1: Chiều và độ lớn lực tương tác Coulomb giữa hai điện tích điểm.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính lực tương tác giữa hai điện tích điểm
1. Đổi toàn bộ đại lượng về hệ SI: khoảng cách $r$ ($\text{cm} \to \text{m}$), điện tích $q$ ($\mu\text{C} \to 10^{-6}\text{ C}$, $\text{nC} \to 10^{-9}\text{ C}$, $\text{pC} \to 10^{-12}\text{ C}$).
2. Xác định hằng số điện môi $\varepsilon$ (chân không/không khí $\varepsilon = 1$).
3. Áp dụng công thức $F = k\frac{|q_1 q_2|}{\varepsilon r^2}$ và kết luận hướng (đẩy hay hút).

### Dạng 2: Tổng hợp lực tĩnh điện tác dụng lên một điện tích
1. Vẽ hình xác định đúng điểm đặt và chiều của từng lực thành phần $\vec{F}_1, \vec{F}_2, \dots$ tác dụng lên điện tích cần xét.
2. Tính độ lớn từng lực thành phần theo định luật Coulomb.
3. Tổng hợp lực $\vec{F} = \vec{F}_1 + \vec{F}_2$ bằng các trường hợp đặc biệt ($\alpha = 0^\circ, 180^\circ, 90^\circ$) hoặc công thức tổng quát $F = \sqrt{F_1^2 + F_2^2 + 2F_1F_2\cos\alpha}$.

### Dạng 3: Điều kiện cân bằng của điện tích điểm
1. Thiết lập điều kiện cân bằng: $\vec{F}_{13} + \vec{F}_{23} = \vec{0} \Rightarrow \vec{F}_{13} = -\vec{F}_{23}$ (hai lực cùng giá, ngược chiều, cùng độ lớn).
2. Dựa vào dấu của $q_1, q_2$ để xác định vị trí $q_3$:
   - Nếu $q_1, q_2$ **cùng dấu**: điểm đặt $q_3$ nằm **trong đoạn** nối $q_1, q_2$.
   - Nếu $q_1, q_2$ **trái dấu**: điểm đặt $q_3$ nằm **ngoài đoạn** nối và gần điện tích có độ lớn nhỏ hơn.
3. Giải phương trình độ lớn $F_{13} = F_{23}$ kết hợp hệ thức khoảng cách để tìm tọa độ chính xác.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Hai điện tích điểm $q_1 = +4 \times 10^{-8}\text{ C}$ và $q_2 = -6 \times 10^{-8}\text{ C}$ đặt cách nhau $r = 12\text{ cm}$ trong dầu hỏa có hằng số điện môi $\varepsilon = 2$. Lấy $k = 9 \times 10^9\ \text{N}\cdot\text{m}^2/\text{C}^2$.  
a) Lực tương tác giữa chúng là lực hút hay lực đẩy? Vì sao?  
b) Tính độ lớn lực tương tác tĩnh điện giữa hai điện tích.

**Lời giải:**
- **Đổi đơn vị:** $r = 12\text{ cm} = 0{,}12\text{ m}$.
- **a)** Vì $q_1 > 0$ và $q_2 < 0$ (hai điện tích trái dấu) nên lực tương tác giữa chúng là **lực hút**.
- **b)** Áp dụng định luật Coulomb trong điện môi:
  $$F = k\frac{|q_1 q_2|}{\varepsilon r^2} = 9 \times 10^9 \cdot \frac{|4 \times 10^{-8} \cdot (-6 \times 10^{-8})|}{2 \cdot (0{,}12)^2} = \frac{2{,}16 \times 10^{-5}}{0{,}0288} = 7{,}5 \times 10^{-4}\text{ N}$$

### Ví dụ 2 (Vận dụng)
Trong chân không ($\varepsilon = 1$), đặt hai điện tích điểm $q_1 = +4\ \mu\text{C}$ tại $A$ và $q_2 = +9\ \mu\text{C}$ tại $B$ cách nhau $AB = 10\text{ cm}$. Xác định vị trí điểm $C$ để đặt điện tích điểm $q_3$ tại đó thì $q_3$ nằm cân bằng.

**Lời giải:**
- Điều kiện cân bằng của điện tích $q_3$:
  $$\vec{F}_{13} + \vec{F}_{23} = \vec{0} \Leftrightarrow \vec{F}_{13} = -\vec{F}_{23}$$
- Để $\vec{F}_{13}$ và $\vec{F}_{23}$ cùng giá và ngược chiều khi $q_1, q_2$ cùng dấu dương, điểm $C$ bắt buộc phải nằm trên **đoạn thẳng $AB$** (giữa $A$ và $B$):
  $$CA + CB = AB = 10\text{ cm} \quad (1)$$
- Điều kiện cùng độ lớn:
  $$F_{13} = F_{23} \Leftrightarrow k\frac{|q_1 q_3|}{CA^2} = k\frac{|q_2 q_3|}{CB^2} \Rightarrow \frac{CA}{CB} = \sqrt{\frac{|q_1|}{|q_2|}} = \sqrt{\frac{4}{9}} = \frac{2}{3} \quad (2)$$
- Từ $(1)$ và $(2)$, ta có $CB = 1{,}5 CA \Rightarrow CA + 1{,}5 CA = 10 \Rightarrow CA = 4\text{ cm}$ và $CB = 6\text{ cm}$.
- **Kết luận:** Điểm $C$ nằm trên đoạn $AB$, cách $A$ một đoạn $4\text{ cm}$ và cách $B$ một đoạn $6\text{ cm}$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Ghi nhớ vàng khi làm bài tập Định luật Coulomb:**
> 1. **Công thức tỉ lệ:** Nếu khoảng cách $r$ tăng $n$ lần thì lực $F$ **giảm $n^2$ lần** ($F \sim \frac{1}{r^2}$). Nếu đưa vào điện môi $\varepsilon$, lực giảm $\varepsilon$ lần.
> 2. **Lỗi hay gặp:** Quên dấu giá trị tuyệt đối $|q_1 q_2|$ khi tính độ lớn lực; quên đổi $\text{cm} \to \text{m}$ và quên bình phương $r^2$.
> 3. **Quy ước đổi nhanh:** $1\ \mu\text{C} = 10^{-6}\text{ C}$; $1\ \text{nC} = 10^{-9}\text{ C}$; $1\ \text{pC} = 10^{-12}\text{ C}$.
> 4. **Mẹo trắc nghiệm cân bằng $q_3$:** "Cùng dấu ở trong, trái dấu ở ngoài; luôn gần điện tích có độ lớn $|q|$ nhỏ hơn."

---
[⬅ Quay lại danh mục chương](./README.md)
