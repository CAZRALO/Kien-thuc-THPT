# 📌 Chủ Đề: Ba Đường Conic Trong Mặt Phẳng Toạ Độ

> **Chương trình:** Toán Học 10 (GDPT 2018)  
> **Chương VII: Phương Pháp Toạ Độ Trong Mặt Phẳng (Oxy)**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nhận biết được định nghĩa hình học và phương trình chính tắc của ba đường conic: Elip, Hypebol và Parabol.
- Xác định được các yếu tố đặc trưng từ phương trình chính tắc: tiêu điểm, tiêu cự, bán trục, đỉnh, tâm sai, đường tiệm cận (hypebol), tham số tiêu và đường chuẩn (parabol).
- Lập được phương trình chính tắc của các đường conic khi biết một số yếu tố cơ bản.
- Vận dụng kiến thức về ba đường conic để giải quyết các bài toán thực tiễn (vòm cầu, gương parabol, quỹ đạo, định vị).

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Đường Elip (Ellipse)
- **Định nghĩa:** Cho hai điểm cố định phân biệt $F_1, F_2$ với $F_1F_2 = 2c > 0$. Tập hợp các điểm $M$ trong mặt phẳng sao cho $MF_1 + MF_2 = 2a$ (với $2a > 2c$ không đổi) được gọi là một **đường elip**.
- $F_1, F_2$ là hai **tiêu điểm**, độ dài $F_1F_2 = 2c$ là **tiêu cự**.
- Khi chọn hệ trục $Oxy$ sao cho $F_1(-c; 0)$ và $F_2(c; 0)$, đặt $b^2 = a^2 - c^2$ ($b > 0$), ta được phương trình chính tắc với $a > b > 0$.

### 2. Đường Hypebol (Hyperbola)
- **Định nghĩa:** Cho hai điểm cố định $F_1, F_2$ với $F_1F_2 = 2c > 0$. Tập hợp các điểm $M$ sao cho $|MF_1 - MF_2| = 2a$ (với $0 < 2a < 2c$ không đổi) được gọi là một **đường hypebol**.
- Khi chọn $F_1(-c; 0), F_2(c; 0)$ và đặt $b^2 = c^2 - a^2$ ($b > 0$), ta có phương trình chính tắc gồm hai nhánh đối xứng nhau qua trục tung $Oy$ và trục hoành $Ox$.

### 3. Đường Parabol (Parabola)
- **Định nghĩa:** Cho một điểm cố định $F$ và một đường thẳng cố định $\Delta$ không đi qua $F$. Tập hợp các điểm $M$ cách đều $F$ và $\Delta$, tức là $MF = d(M, \Delta)$, gọi là một **đường parabol**.
- $F$ gọi là **tiêu điểm**, $\Delta$ là **đường chuẩn**, khoảng cách $p = d(F, \Delta) > 0$ là **tham số tiêu**.
- Chọn gốc $O$ là trung điểm của hình chiếu từ $F$ xuống $\Delta$, trục $Ox$ hướng từ $\Delta$ đến $F$, ta thu được phương trình chính tắc $y^2 = 2px$.

### 4. Một số ứng dụng thực tiễn
- **Elip:** Quỹ đạo chuyển động của các hành tinh quanh Mặt Trời (định luật Kepler), kiến trúc vòm cầu, phòng hội tụ âm thanh (*Whispering Gallery*).
- **Parabol:** Chảo thu sóng vệ tinh, gương đèn pha ô tô, kính thiên văn phản xạ (mọi tia sáng song song trục đối xứng khi phản xạ đều hội tụ tại tiêu điểm $F$).
- **Hypebol:** Hệ thống định vị vô tuyến hàng hải (LORAN dựa trên hiệu khoảng cách), tháp làm mát trong nhà máy điện hạt nhân.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Đặc trưng | Elip $(E)$ | Hypebol $(H)$ | Parabol $(P)$ |
| :--- | :--- | :--- | :--- |
| **Phương trình chính tắc** | $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ ($a > b > 0$) | $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$ ($a, b > 0$) | $y^2 = 2px$ ($p > 0$) |
| **Hệ thức giữa $a, b, c$** | $a^2 = b^2 + c^2$ | $c^2 = a^2 + b^2$ | Tham số tiêu $p > 0$ |
| **Tiêu điểm** | $F_1(-c; 0),\, F_2(c; 0)$ | $F_1(-c; 0),\, F_2(c; 0)$ | $F\left(\frac{p}{2}; 0\right)$ |
| **Đỉnh** | $A_1(-a;0), A_2(a;0), B_1(0;-b), B_2(0;b)$ | $A_1(-a; 0),\, A_2(a; 0)$ | $O(0; 0)$ |
| **Trục / Đường chuẩn** | Trục lớn $2a$, trục nhỏ $2b$ | Trục thực $2a$, trục ảo $2b$ | Đường chuẩn $\Delta: x = -\frac{p}{2}$ |
| **Tâm sai / Tiệm cận** | Tâm sai $e = \frac{c}{a} \in (0; 1)$ | $e = \frac{c}{a} > 1$; Tiệm cận $y = \pm \frac{b}{a}x$ | $e = 1$ |
| **Bán kính qua tiêu** | $MF_1 = a + \frac{c}{a}x$, $MF_2 = a - \frac{c}{a}x$ | $MF_{1,2} = \left\|a \pm \frac{c}{a}x\right\|$ | $MF = x + \frac{p}{2}$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Ba đường Conic trong Oxy"] --> B["Elip: MF1 + MF2 = 2a"]
    A --> C["Hypebol: |MF1 - MF2| = 2a"]
    A --> D["Parabol: MF = d(M, Delta)"]
    B --> B1["x^2/a^2 + y^2/b^2 = 1 (a lớn nhất: a^2 = b^2 + c^2)"]
    C --> C1["x^2/a^2 - y^2/b^2 = 1 (c lớn nhất: c^2 = a^2 + b^2)"]
    D --> D1["y^2 = 2px (p &gt; 0, F(p/2; 0), Delta: x = -p/2)"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <!-- Panel 1: Ellipse -->
  <text x="68" y="32" fill="#38bdf8" font-size="14" font-weight="bold" font-family="sans-serif">ELIP (E)</text>
  <line x1="20" y1="135" x2="175" y2="135" stroke="#64748b" stroke-width="1.2"/>
  <line x1="97" y1="55" x2="97" y2="215" stroke="#64748b" stroke-width="1.2"/>
  <ellipse cx="97" cy="135" rx="64" ry="42" fill="none" stroke="#38bdf8" stroke-width="2.4"/>
  <circle cx="49" cy="135" r="3.5" fill="#ef4444"/>
  <circle cx="145" cy="135" r="3.5" fill="#ef4444"/>
  <text x="41" y="152" fill="#ef4444" font-size="11" font-family="sans-serif">F1</text>
  <text x="139" y="152" fill="#ef4444" font-size="11" font-family="sans-serif">F2</text>
  <text x="35" y="250" fill="#cbd5e1" font-size="11.5" font-family="sans-serif">x²/a² + y²/b² = 1</text>
  <!-- Divider 1 -->
  <line x1="185" y1="20" x2="185" y2="260" stroke="#334155" stroke-dasharray="4 4"/>
  <!-- Panel 2: Hyperbola -->
  <text x="235" y="32" fill="#22c55e" font-size="14" font-weight="bold" font-family="sans-serif">HYPEBOL (H)</text>
  <line x1="195" y1="135" x2="365" y2="135" stroke="#64748b" stroke-width="1.2"/>
  <line x1="280" y1="55" x2="280" y2="215" stroke="#64748b" stroke-width="1.2"/>
  <!-- Asymptotes -->
  <line x1="210" y1="65" x2="350" y2="205" stroke="#475569" stroke-dasharray="4 4"/>
  <line x1="210" y1="205" x2="350" y2="65" stroke="#475569" stroke-dasharray="4 4"/>
  <!-- Branches -->
  <path d="M 335 72 Q 285 135 335 198" fill="none" stroke="#22c55e" stroke-width="2.4"/>
  <path d="M 225 72 Q 275 135 225 198" fill="none" stroke="#22c55e" stroke-width="2.4"/>
  <circle cx="226" cy="135" r="3.5" fill="#ef4444"/>
  <circle cx="334" cy="135" r="3.5" fill="#ef4444"/>
  <text x="218" y="152" fill="#ef4444" font-size="11" font-family="sans-serif">F1</text>
  <text x="330" y="152" fill="#ef4444" font-size="11" font-family="sans-serif">F2</text>
  <text x="220" y="250" fill="#cbd5e1" font-size="11.5" font-family="sans-serif">x²/a² - y²/b² = 1</text>
  <!-- Divider 2 -->
  <line x1="375" y1="20" x2="375" y2="260" stroke="#334155" stroke-dasharray="4 4"/>
  <!-- Panel 3: Parabola -->
  <text x="415" y="32" fill="#f59e0b" font-size="14" font-weight="bold" font-family="sans-serif">PARABOL (P)</text>
  <line x1="385" y1="135" x2="525" y2="135" stroke="#64748b" stroke-width="1.2"/>
  <line x1="435" y1="55" x2="435" y2="215" stroke="#64748b" stroke-width="1.2"/>
  <!-- Directrix x = -p/2 -->
  <line x1="408" y1="55" x2="408" y2="215" stroke="#ef4444" stroke-width="1.6" stroke-dasharray="5 3"/>
  <text x="394" y="226" fill="#ef4444" font-size="11" font-family="sans-serif">Δ</text>
  <!-- Parabola y^2 = 2px -->
  <path d="M 510 65 Q 360 135 510 205" fill="none" stroke="#f59e0b" stroke-width="2.4"/>
  <circle cx="462" cy="135" r="3.5" fill="#ef4444"/>
  <text x="458" y="152" fill="#ef4444" font-size="11" font-family="sans-serif">F</text>
  <text x="424" y="250" fill="#cbd5e1" font-size="11.5" font-family="sans-serif">y² = 2px (p &gt; 0)</text>
</svg>
<br><em>Hình 1: Dạng chính tắc của ba đường conic: Elip, Hypebol và Parabol</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tìm các yếu tố của đường conic từ phương trình chính tắc
- **Phương pháp:**
  1. Đưa phương trình về đúng dạng chính tắc (vế phải bằng $1$ với Elip, Hypebol; cô lập $y^2$ ở vế trái với Parabol).
  2. Đọc $a^2, b^2$ (hoặc $2p$), suy ra $a, b, c$ (hoặc $p$).
  3. Liệt kê tiêu điểm, đỉnh, độ dài trục, tâm sai, tiệm cận hoặc đường chuẩn.

### Dạng 2: Lập phương trình chính tắc và giải bài toán thực tế
- **Phương pháp:**
  1. Chọn hệ trục toạ độ $Oxy$ gắn với hình vẽ thực tế sao cho trục đối xứng trùng với $Ox, Oy$ và tâm đối xứng (hoặc đỉnh parabol) trùng với gốc $O$.
  2. Chuyển đổi các số đo chiều rộng, chiều cao thành toạ độ các điểm thuộc đường conic.
  3. Thay toạ độ điểm vào phương trình chính tắc để tìm $a, b$ (hoặc $p$), sau đó tính giá trị yêu cầu.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
a) Cho elip $(E): \frac{x^2}{25} + \frac{y^2}{9} = 1$. Tìm độ dài hai trục, tiêu cự, toạ độ các tiêu điểm, các đỉnh và tâm sai của $(E)$.  
b) Cho parabol $(P): y^2 = 12x$. Tìm tham số tiêu $p$, tiêu điểm $F$ và phương trình đường chuẩn $\Delta$.

**Lời giải:**
a) Từ phương trình $\frac{x^2}{25} + \frac{y^2}{9} = 1$, ta có:
- $a^2 = 25 \Rightarrow a = 5$; $b^2 = 9 \Rightarrow b = 3$.
- $c = \sqrt{a^2 - b^2} = \sqrt{25 - 9} = 4$.
- Độ dài trục lớn $2a = 10$, độ dài trục nhỏ $2b = 6$, tiêu cự $2c = 8$.
- Hai tiêu điểm: $F_1(-4; 0)$ và $F_2(4; 0)$.
- Bốn đỉnh: $A_1(-5; 0)$, $A_2(5; 0)$, $B_1(0; -3)$ và $B_2(0; 3)$.
- Tâm sai: $e = \frac{c}{a} = \frac{4}{5}$.

b) Từ phương trình $y^2 = 12x$, ta có $2p = 12 \Rightarrow p = 6$.
- Tham số tiêu $p = 6$.
- Tiêu điểm $F\left(\frac{p}{2}; 0\right) = (3; 0)$.
- Phương trình đường chuẩn $\Delta: x = -\frac{p}{2} \Leftrightarrow x = -3$.

### Ví dụ 2 (Vận dụng thực tế)
Một vòm cầu có hình dạng là một nửa đường elip (phần nằm phía trên mặt nước) với bề rộng mặt nước dưới chân vòm là $10\text{ m}$ và độ cao tối đa của vòm so với mặt nước là $4\text{ m}$. Một sà lan có bề rộng $6\text{ m}$ di chuyển chính giữa gầm cầu. Hỏi chiều cao phần thân sà lan nổi trên mặt nước tối đa là bao nhiêu mét để có thể đi qua gầm cầu mà không chạm vòm?

**Lời giải:**
- Chọn hệ trục toạ độ $Oxy$ sao cho trục $Ox$ trùng với mặt nước, gốc $O$ nằm chính giữa mặt nước dưới gầm cầu, trục $Oy$ hướng thẳng đứng lên trên (đơn vị trên hai trục là mét).
- Vòm cầu là phần nằm phía trên trục $Ox$ ($y \ge 0$) của elip $(E): \frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$.
- Theo giả thiết:
  - Bề rộng mặt nước dưới chân vòm là $2a = 10 \Rightarrow a = 5$.
  - Chiều cao tối đa ở chính giữa là $b = 4$.
- Phương trình elip $(E)$ là: $\frac{x^2}{25} + \frac{y^2}{16} = 1$.
- Sà lan rộng $6\text{ m}$ đi chính giữa nên hai mép ngoài của sà lan ứng với hoành độ $x = \pm 3$.
- Thay $x = 3$ vào phương trình $(E)$ (với $y > 0$):
  $$\frac{3^2}{25} + \frac{y^2}{16} = 1 \Longleftrightarrow \frac{y^2}{16} = 1 - \frac{9}{25} = \frac{16}{25} \Longleftrightarrow y^2 = \frac{256}{25} \Longrightarrow y = \frac{16}{5} = 3{,}2\text{ m}$$
Vậy chiều cao phần thân sà lan nổi trên mặt nước phải nhỏ hơn $3{,}2\text{ m}$ (tối đa $3{,}2\text{ m}$ nếu tiếp xúc vừa khít vòm cầu).

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Phân biệt $a, b, c$ cực dễ:** Trong **Elip**, $a$ lớn nhất ($a^2 = b^2 + c^2$); trong **Hypebol**, $c$ lớn nhất ($c^2 = a^2 + b^2$).
> - **Tâm sai $e = \frac{c}{a}$:** Elip có $0 < e < 1$; Parabol có $e = 1$; Hypebol có $e > 1$.
> - **Parabol $y^2 = 2px$:** Tiêu điểm $F(\frac{p}{2}; 0)$ và đường chuẩn $x = -\frac{p}{2}$ luôn đối xứng nhau qua gốc $O$.
> - **Lỗi thường gặp:** Quên kiểm tra biến đổi phương trình về vế phải bằng $1$ (ví dụ $4x^2 + 9y^2 = 36 \Rightarrow \frac{x^2}{9} + \frac{y^2}{4} = 1$) hoặc nhầm $p$ với $\frac{p}{2}$ khi viết toạ độ tiêu điểm parabol.

---
[⬅ Quay lại danh mục chương](./README.md)
