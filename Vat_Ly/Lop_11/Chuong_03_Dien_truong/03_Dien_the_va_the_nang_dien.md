# 📌 Chủ Đề: Công Của Lực Điện, Thế Năng Điện & Điện Thế

> **Chương trình:** Vật Lí 11 (GDPT 2018)  
> **Chương III: Điện Trường**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Thiết lập và vận dụng được công thức tính công của lực điện trường trong điện trường đều $A = qEd$, nêu được tính chất không phụ thuộc vào hình dạng đường đi.
- Nêu được khái niệm thế năng điện của một điện tích trong điện trường và mối liên hệ giữa công của lực điện với độ giảm thế năng điện.
- Định nghĩa được điện thế tại một điểm và hiệu điện thế giữa hai điểm, vận dụng được hệ thức $U = E \cdot d$ trong điện trường đều.
- Giải được bài toán chuyển động của điện tích (electron, ion) trong điện trường đều bằng phương pháp động lực học hoặc định lí động năng.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Công của lực điện trường
- Xét điện tích $q$ di chuyển từ điểm $M$ đến điểm $N$ trong **điện trường đều** $\vec{E}$:
  $$A_{MN} = qEd$$
  trong đó $d = \overline{M'N'} = MN\cos\alpha$ là độ dài đại số hình chiếu của độ dịch chuyển $\vec{MN}$ lên phương và chiều của đường sức điện ($\alpha$ là góc hợp bởi $\vec{MN}$ và $\vec{E}$).
  - Nếu hình chiếu đi **cùng chiều** $\vec{E}$ thì $d > 0$; đi **ngược chiều** $\vec{E}$ thì $d < 0$; đi **vuông góc** với $\vec{E}$ thì $d = 0 \Rightarrow A = 0$.
- **Đặc điểm quan trọng:** Công của lực điện trường khi làm dịch chuyển điện tích trong điện trường tĩnh **không phụ thuộc vào hình dạng của đường đi**, mà chỉ phụ thuộc vào vị trí điểm đầu $M$ và điểm cuối $N$. Do đó, trường tĩnh điện là một **trường thế** và lực điện là **lực thế**. Công trên đường cong kín bằng $0$.

### 2. Thế năng điện của một điện tích trong điện trường
- **Thế năng điện** $W_M$ của một điện tích $q$ tại điểm $M$ trong điện trường đặc trưng cho khả năng sinh công của điện trường khi đặt điện tích $q$ tại điểm $M$.
- Nếu chọn mốc thế năng tại vô cực ($W_\infty = 0$), thế năng tại $M$ có độ lớn bằng công của lực điện làm dịch chuyển $q$ từ $M$ ra vô cực:
  $$W_M = A_{M\infty} = V_M \cdot q$$
- **Mối liên hệ với công lực điện:** Công của lực điện làm dịch chuyển $q$ từ $M$ đến $N$ bằng **độ giảm thế năng điện** của $q$:
  $$A_{MN} = W_M - W_N$$

### 3. Điện thế và Hiệu điện thế
- **Điện thế** tại một điểm $M$ trong điện trường là đại lượng đặc trưng cho điện trường về phương diện tạo ra thế năng tại điểm đó, được xác định bằng thương số giữa thế năng điện $W_M$ (hoặc công $A_{M\infty}$) và điện tích $q$:
  $$V_M = \frac{W_M}{q} = \frac{A_{M\infty}}{q}$$
  Đơn vị điện thế trong hệ SI là **vôn** ($\text{V}$), với $1\ \text{V} = 1\ \text{J/C}$.
- **Hiệu điện thế** giữa hai điểm $M$ và $N$ là hiệu giữa điện thế tại $M$ và điện thế tại $N$:
  $$U_{MN} = V_M - V_N = \frac{A_{MN}}{q}$$
- Trong điện trường đều, nếu $M$ và $N$ nằm dọc theo đường sức (với $V_M > V_N$, khoảng cách $d > 0$ xuôi chiều $\vec{E}$):
  $$U_{MN} = E \cdot d \implies E = \frac{U}{d}$$

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Đại lượng | Biểu thức chuẩn | Kí hiệu & Đơn vị (SI) |
| :--- | :--- | :--- |
| **Công của lực điện (điện trường đều)** | $$A_{MN} = qEd = qE \cdot MN\cos\alpha$$ | $A$: công ($\text{J}$); $q$: điện tích ($\text{C}$)<br>$d$: hình chiếu đại số lên chiều $\vec{E}$ ($\text{m}$) |
| **Công và độ giảm thế năng điện** | $$A_{MN} = W_M - W_N = q(V_M - V_N)$$ | $W_M, W_N$: thế năng điện tại $M, N$ ($\text{J}$) |
| **Điện thế tại điểm $M$** | $$V_M = \frac{A_{M\infty}}{q} = \frac{W_M}{q}$$ | $V_M$: điện thế ($\text{V}$); $1\ \text{V} = 1\ \text{J/C}$ |
| **Hiệu điện thế** | $$U_{MN} = V_M - V_N = \frac{A_{MN}}{q}$$ | $U_{MN}$: hiệu điện thế giữa $M$ và $N$ ($\text{V}$) |
| **Liên hệ $U$ và $E$ (điện trường đều)** | $$U = E \cdot d \iff E = \frac{U}{d}$$ | $E$: cường độ điện trường ($\text{V/m}$)<br>$d$: khoảng cách theo phương đường sức ($\text{m}$) |
| **Định lí động năng cho điện tích** | $$\Delta W_{\text{đ}} = W_{\text{đ}N} - W_{\text{đ}M} = A_{MN} = qU_{MN}$$ | $W_{\text{đ}} = \frac{1}{2}mv^2$ ($\text{J}$) |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Năng Lượng Trong Điện Trường"] --> B["Công lực điện: A_MN = q.E.d"]
    B --> C["Không phụ thuộc hình dạng đường đi"]
    A --> D["Thế năng điện: W_M = q.V_M"]
    D --> E["A_MN = W_M - W_N"]
    A --> F["Điện thế: V_M = A_M_vocuc / q"]
    F --> G["Hiệu điện thế: U_MN = V_M - V_N = A_MN / q"]
    G --> H["Điện trường đều: U = E.d"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="arrowCyan" markerWidth="9" markerHeight="9" refX="7" refY="3" orient="auto"><path d="M0,0 L0,6 L8,3 z" fill="#38bdf8" /></marker>
    <marker id="arrowYellow" markerWidth="9" markerHeight="9" refX="7" refY="3" orient="auto"><path d="M0,0 L0,6 L8,3 z" fill="#f59e0b" /></marker>
    <marker id="arrowGreen3" markerWidth="9" markerHeight="9" refX="7" refY="3" orient="auto"><path d="M0,0 L0,6 L8,3 z" fill="#22c55e" /></marker>
  </defs>
  <rect x="0" y="0" width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2" />
  <text x="270" y="26" fill="#f8fafc" font-family="Arial, sans-serif" font-size="14" font-weight="bold" text-anchor="middle">Công của lực điện trong điện trường đều (A = q.E.d)</text>
  <rect x="75" y="55" width="12" height="175" fill="#ef4444" rx="2" />
  <rect x="453" y="55" width="12" height="175" fill="#38bdf8" rx="2" />
  <text x="81" y="48" fill="#ef4444" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">Bản + (V cao)</text>
  <text x="459" y="48" fill="#38bdf8" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">Bản - (V thấp)</text>
  <line x1="92" y1="80" x2="444" y2="80" stroke="#38bdf8" stroke-width="1.5" stroke-dasharray="6,4" marker-end="url(#arrowCyan)" />
  <line x1="92" y1="195" x2="444" y2="195" stroke="#38bdf8" stroke-width="1.5" stroke-dasharray="6,4" marker-end="url(#arrowCyan)" />
  <text x="425" y="72" fill="#38bdf8" font-family="Arial, sans-serif" font-size="12" font-weight="bold">E</text>
  <circle cx="165" cy="110" r="6" fill="#22c55e" />
  <circle cx="345" cy="175" r="6" fill="#22c55e" />
  <text x="155" y="102" fill="#f8fafc" font-family="Arial, sans-serif" font-size="13" font-weight="bold">M</text>
  <text x="352" y="170" fill="#f8fafc" font-family="Arial, sans-serif" font-size="13" font-weight="bold">N</text>
  <line x1="165" y1="110" x2="339" y2="173" stroke="#f59e0b" stroke-width="2.5" marker-end="url(#arrowYellow)" />
  <text x="262" y="132" fill="#f59e0b" font-family="Arial, sans-serif" font-size="12" font-weight="bold">s = MN</text>
  <path d="M 165 110 Q 250 65 345 175" fill="none" stroke="#94a3b8" stroke-width="1.5" stroke-dasharray="3,3" />
  <text x="260" y="92" fill="#94a3b8" font-family="Arial, sans-serif" font-size="11" text-anchor="middle">Đường đi bất kì (A không đổi)</text>
  <line x1="165" y1="110" x2="165" y2="195" stroke="#64748b" stroke-width="1.5" stroke-dasharray="3,3" />
  <line x1="345" y1="175" x2="345" y2="195" stroke="#64748b" stroke-width="1.5" stroke-dasharray="3,3" />
  <line x1="165" y1="215" x2="339" y2="215" stroke="#22c55e" stroke-width="2.5" marker-end="url(#arrowGreen3)" />
  <text x="255" y="234" fill="#22c55e" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">d = MN.cos(alpha) &gt; 0</text>
  <text x="200" y="132" fill="#e2e8f0" font-family="Arial, sans-serif" font-size="11">alpha</text>
  <line x1="165" y1="110" x2="235" y2="110" stroke="#64748b" stroke-width="1.2" />
  <text x="270" y="264" fill="#e2e8f0" font-family="Arial, sans-serif" font-size="12" text-anchor="middle">U_MN = V_M - V_N = E.d  |  A_MN = q.U_MN = W_M - W_N</text>
</svg>
<br><em>Hình 3: Minh họa hình chiếu đại số d và công của lực điện không phụ thuộc đường đi.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính công của lực điện, điện thế và hiệu điện thế
1. Xác định rõ hướng đường sức điện $\vec{E}$ (từ nơi điện thế cao sang nơi điện thế thấp).
2. Tìm hình chiếu $d$ của đoạn đường $\vec{MN}$ lên phương đường sức: cùng chiều $\vec{E} \implies d > 0$; ngược chiều $\vec{E} \implies d < 0$.
3. Dùng $A_{MN} = qEd = qU_{MN}$ (giữ nguyên dấu đại số của cả $q$, $d$ và $U_{MN}$).

### Dạng 2: Chuyển động của điện tích dọc theo đường sức (bài toán tăng/giảm tốc)
1. Sử dụng **Định lí động năng**:
   $$\frac{1}{2}mv_2^2 - \frac{1}{2}mv_1^2 = A_{12} = qU_{12}$$
2. Lưu ý dấu của hiệu điện thế: nếu hạt mang điện âm ($e^-$) đi từ bản âm sang bản dương thì $U_{-+} = V_- - V_+ = -U < 0$, dẫn tới $A = (-e)(-U) = eU > 0$ (lực điện sinh công dương làm electron tăng tốc).

### Dạng 3: Chuyển động của điện tích bay vuông góc với đường sức điện đều
1. Chọn hệ trục tọa độ: $Ox$ theo phương vận tốc ban đầu $\vec{v}_0$ (vuông góc $\vec{E}$), $Oy$ theo phương lực điện $\vec{F} = q\vec{E}$.
2. Phân tích chuyển động giống ném ngang: theo $Ox$ là chuyển động thẳng đều ($x = v_0 t$); theo $Oy$ là chuyển động thẳng nhanh dần đều với gia tốc $a_y = \frac{|q|E}{m}$ ($y = \frac{1}{2}a_y t^2$).

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Giữa hai bản kim loại phẳng đặt song song, tích điện trái dấu và cách nhau $d_0 = 4\text{ cm}$ có một hiệu điện thế $U = 200\text{ V}$.  
a) Tính cường độ điện trường đều giữa hai bản phẳng.  
b) Tính công của lực điện trường khi làm dịch chuyển một điện tích $q = +5 \times 10^{-6}\text{ C}$ từ điểm $M$ nằm trên mặt phẳng cách bản dương $1\text{ cm}$ đến điểm $N$ nằm trên mặt phẳng cách bản âm $0{,}5\text{ cm}$.

**Lời giải:**
- **Đổi đơn vị:** $d_0 = 4\text{ cm} = 0{,}04\text{ m}$.
- **a)** Cường độ điện trường đều giữa hai bản phẳng:
  $$E = \frac{U}{d_0} = \frac{200}{0{,}04} = 5000\text{ V/m}$$
- **b)** Vì các mặt song song với hai bản là các mặt đẳng thế, hình chiếu độ dịch chuyển $\vec{MN}$ lên phương và chiều đường sức điện (từ bản dương sang bản âm) là:
  $$d = d_0 - 1 - 0{,}5 = 4 - 1 - 0{,}5 = 2{,}5\text{ cm} = 0{,}025\text{ m}$$
  Công của lực điện trường:
  $$A_{MN} = qEd = 5 \times 10^{-6} \cdot 5000 \cdot 0{,}025 = 6{,}25 \times 10^{-4}\text{ J}$$

### Ví dụ 2 (Vận dụng)
Một electron ($q = -1{,}6 \times 10^{-19}\text{ C}$, $m = 9{,}1 \times 10^{-31}\text{ kg}$) bắt đầu chuyển động không vận tốc đầu từ bản âm sang bản dương của một tụ điện phẳng có hiệu điện thế $U = 45{,}5\text{ V}$, hai bản cách nhau $2\text{ cm}$. Bỏ qua tác dụng của trọng lực.  
a) Tính công của lực điện tác dụng lên electron khi đi hết khoảng cách giữa hai bản.  
b) Tính động năng và tốc độ của electron ngay trước khi chạm vào bản dương.

**Lời giải:**
- **a)** Electron dịch chuyển từ bản âm (điện thế $V_-$) sang bản dương (điện thế $V_+ > V_-$), nên hiệu điện thế $U_{-+} = V_- - V_+ = -U = -45{,}5\text{ V}$.  
  Công của lực điện tác dụng lên electron:
  $$A = q \cdot U_{-+} = (-1{,}6 \times 10^{-19}) \cdot (-45{,}5) = 7{,}28 \times 10^{-18}\text{ J}$$
- **b)** Áp dụng định lí động năng (với $v_0 = 0$):
  $$W_{\text{đ}} - 0 = A \implies W_{\text{đ}} = \frac{1}{2}mv^2 = 7{,}28 \times 10^{-18}\text{ J}$$
  Tốc độ của electron ngay trước khi chạm vào bản dương:
  $$v = \sqrt{\frac{2A}{m}} = \sqrt{\frac{2 \cdot 7{,}28 \times 10^{-18}}{9{,}1 \times 10^{-31}}} = \sqrt{16 \times 10^{12}} = 4 \times 10^6\text{ m/s}$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Ghi nhớ vàng bài Điện thế & Thế năng điện:**
> 1. **Chiều biến thiên điện thế:** Đi dọc theo chiều đường sức điện, điện thế **luôn giảm** ($V_{\text{đầu}} > V_{\text{cuối}}$).
> 2. **Quy tắc dấu đại số:** Công $A_{MN} = qEd$ và $U_{MN} = V_M - V_N$ là các đại lượng đại số; **bắt buộc thay cả dấu** của $q$ và $d$ vào công thức.
> 3. **Dịch chuyển trên mặt đẳng thế:** Nếu $V_M = V_N$ (hoặc $\vec{MN} \perp \vec{E}$) thì $U_{MN} = 0 \implies A_{MN} = 0$.
> 4. **Đơn vị năng lượng hay dùng:** $1\ \text{eV} = 1{,}6 \times 10^{-19}\text{ J}$ (1 electron đi qua hiệu điện thế $1\text{ V}$ thu được công $1\ \text{eV}$).

---
[⬅ Quay lại danh mục chương](./README.md)
