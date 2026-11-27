# 📌 Chủ Đề: Hiện Tượng Cảm Ứng Điện Từ

> **Chương trình:** Vật Lí 12 (GDPT 2018)  
> **Chương III: Từ Trường và Cảm Ứng Điện Từ**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Định nghĩa được từ thông qua một diện tích phẳng, nắm vững ý nghĩa của góc $\alpha$ và đơn vị Weber ($\text{Wb}$).
- Trình bày được bản chất của hiện tượng cảm ứng điện từ và điều kiện xuất hiện dòng điện cảm ứng.
- Phát biểu và vận dụng được định luật Lenz để xác định chiều của dòng điện cảm ứng.
- Áp dụng được định luật Faraday để tính suất điện động cảm ứng và cường độ dòng điện cảm ứng trong mạch kín.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Từ thông
- Xét một vòng dây dẫn kín phẳng có diện tích $S$ đặt trong từ trường đều $\vec{B}$. Gọi $\vec{n}$ là vectơ pháp tuyến dương của mặt phẳng vòng dây và $\alpha = (\vec{n}, \vec{B})$.
- **Định nghĩa:** Từ thông qua diện tích $S$ là đại lượng vô hướng được xác định bởi công thức $\Phi = BS\cos\alpha$. Nếu khung dây có $N$ vòng dây thì $\Phi = NBS\cos\alpha$.
- **Ý nghĩa:** Từ thông tỉ lệ với số đường sức từ xuyên qua diện tích đang xét.
  - Khi $\alpha = 0^\circ$ ($\vec{B} \perp$ mặt phẳng khung): $\Phi_{\max} = NBS$.
  - Khi $\alpha = 90^\circ$ ($\vec{B} \parallel$ mặt phẳng khung): $\Phi = 0$.

### 2. Hiện tượng cảm ứng điện từ và Định luật Lenz
- **Hiện tượng cảm ứng điện từ:** Khi từ thông qua một mạch kín biến thiên theo thời gian, trong mạch xuất hiện một dòng điện gọi là **dòng điện cảm ứng**. Hiện tượng này chỉ tồn tại trong khoảng thời gian từ thông qua mạch biến thiên.
- **Định luật Lenz:** *Dòng điện cảm ứng xuất hiện trong mạch kín có chiều sao cho từ trường cảm ứng ($\vec{B}_c$) có tác dụng chống lại sự biến thiên của từ thông ban đầu qua mạch kín đó.*
  - Nếu từ thông **tăng** ($\Delta\Phi > 0$): $\vec{B}_c$ **ngược chiều** với $\vec{B}$ ban đầu.
  - Nếu từ thông **giảm** ($\Delta\Phi < 0$): $\vec{B}_c$ **cùng chiều** với $\vec{B}$ ban đầu.

### 3. Định luật Faraday về suất điện động cảm ứng
- **Suất điện động cảm ứng** ($e_c$) là suất điện động sinh ra dòng điện cảm ứng trong mạch kín.
- **Định luật Faraday:** Độ lớn của suất điện động cảm ứng xuất hiện trong mạch kín tỉ lệ với tốc độ biến thiên từ thông qua mạch kín đó:
  $$e_c = -\frac{\Delta\Phi}{\Delta t} \quad \Rightarrow \quad |e_c| = \left|\frac{\Delta\Phi}{\Delta t}\right|$$
  (Dấu trừ trong biểu thức đại số biểu thị định luật Lenz).
- **Trường hợp đoạn dây chuyển động trong từ trường:** Khi đoạn dây dẫn dài $\ell$ chuyển động với vận tốc $\vec{v}$ cắt các đường sức từ $\vec{B}$ (góc giữa $\vec{v}$ và $\vec{B}$ là $\theta$, $\vec{\ell} \perp \vec{v}$ và $\vec{\ell} \perp \vec{B}$), độ lớn suất điện động cảm ứng xuất hiện trên đoạn dây là $|e_c| = B\ell v\sin\theta$.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Đại lượng / Định luật | Công thức chuẩn | Kí hiệu & Đơn vị SI |
| :--- | :--- | :--- |
| **Từ thông qua $N$ vòng dây** | $$\Phi = NBS\cos\alpha$$ | $\Phi$: từ thông ($\text{Wb}$); $B$: cảm ứng từ ($\text{T}$); $S$: diện tích ($\text{m}^2$); $\alpha = (\vec{n}, \vec{B})$ |
| **Định luật Faraday** | $$e_c = -\frac{\Delta\Phi}{\Delta t} = -N\frac{\Delta(BS\cos\alpha)}{\Delta t}$$ | $e_c$: suất điện động cảm ứng ($\text{V}$); $\Delta t$: thời gian biến thiên ($\text{s}$) |
| **Độ lớn suất điện động cảm ứng** | $$\lvert e_c\rvert = \left\lvert\frac{\Delta\Phi}{\Delta t}\right\rvert$$ | Xét độ lớn tốc độ biến thiên từ thông |
| **Cường độ dòng điện cảm ứng** | $$I_c = \frac{\lvert e_c\rvert}{R}$$ | $R$: điện trở toàn phần của mạch kín ($\Omega$); $I_c$: dòng cảm ứng ($\text{A}$) |
| **Suất điện động trên dây chuyển động** | $$\lvert e_c\rvert = B\ell v\sin\theta$$ | $\ell$: chiều dài dây ($\text{m}$); $v$: tốc độ ($\text{m/s}$); $\theta = (\vec{v}, \vec{B})$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    TT["Từ thông: Phi = N.B.S.cos(alpha)"] --> BT["Từ thông biến thiên theo thời gian"]
    BT --> CU["Hiện tượng cảm ứng điện từ"]
    CU --> LENZ["Định luật Lenz (Chiều dòng Ic)"]
    CU --> FAR["Định luật Faraday (Độ lớn ec)"]
    LENZ --> TANG["Phi tăng =&gt; Bc ngược chiều B"]
    LENZ --> GIAM["Phi giảm =&gt; Bc cùng chiều B"]
    FAR --> CT["|ec| = |Delta Phi / Delta t| =&gt; Ic = |ec| / R"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="10" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="26" fill="#38bdf8" font-size="14" font-family="Arial, sans-serif" font-weight="bold" text-anchor="middle">TỪ THÔNG &amp; ĐỊNH LUẬT LENZ KHI ĐƯA NAM CHÂM LẠI GẦN KHUNG DÂY</text>
  <!-- Left: Flux geometry -->
  <rect x="20" y="45" width="240" height="215" rx="8" fill="#1e293b" stroke="#334155"/>
  <text x="140" y="68" fill="#f59e0b" font-size="12" font-family="Arial, sans-serif" font-weight="bold" text-anchor="middle">Góc alpha trong công thức Từ thông</text>
  <polygon points="85,180 125,115 195,125 155,190" fill="none" stroke="#94a3b8" stroke-width="2.5"/>
  <circle cx="140" cy="152" r="3" fill="#e2e8f0"/>
  <line x1="140" y1="152" x2="105" y2="95" stroke="#22c55e" stroke-width="2.5"/>
  <polygon points="102,90 103,103 113,97" fill="#22c55e"/>
  <text x="92" y="96" fill="#22c55e" font-size="12" font-family="Arial, sans-serif" font-weight="bold">n</text>
  <line x1="140" y1="152" x2="180" y2="92" stroke="#38bdf8" stroke-width="2.5"/>
  <polygon points="184,86 173,94 183,99" fill="#38bdf8"/>
  <text x="190" y="98" fill="#38bdf8" font-size="12" font-family="Arial, sans-serif" font-weight="bold">B</text>
  <path d="M 124 126 A 28 28 0 0 1 156 128" fill="none" stroke="#f59e0b" stroke-width="2"/>
  <text x="140" y="116" fill="#f59e0b" font-size="12" font-family="Arial, sans-serif" font-weight="bold">alpha</text>
  <text x="140" y="220" fill="#cbd5e1" font-size="11" font-family="Arial, sans-serif" text-anchor="middle">alpha là góc giữa pháp tuyến n và B</text>
  <text x="140" y="238" fill="#94a3b8" font-size="11" font-family="Arial, sans-serif" text-anchor="middle">Phi = N.B.S.cos(alpha)</text>
  <!-- Right: Lenz's law -->
  <rect x="280" y="45" width="240" height="215" rx="8" fill="#1e293b" stroke="#334155"/>
  <text x="400" y="68" fill="#f59e0b" font-size="12" font-family="Arial, sans-serif" font-weight="bold" text-anchor="middle">Đưa cực N lại gần (Phi tăng)</text>
  <rect x="305" y="125" width="75" height="34" rx="4" fill="#334155" stroke="#94a3b8"/>
  <rect x="345" y="125" width="35" height="34" rx="2" fill="#ef4444"/>
  <text x="325" y="147" fill="#cbd5e1" font-size="12" font-family="Arial, sans-serif" font-weight="bold" text-anchor="middle">S</text>
  <text x="362" y="147" fill="#ffffff" font-size="12" font-family="Arial, sans-serif" font-weight="bold" text-anchor="middle">N</text>
  <line x1="385" y1="142" x2="418" y2="142" stroke="#f59e0b" stroke-width="2.5"/>
  <polygon points="424,142 414,137 414,147" fill="#f59e0b"/>
  <text x="402" y="132" fill="#f59e0b" font-size="11" font-family="Arial, sans-serif" font-weight="bold">v</text>
  <ellipse cx="465" cy="142" rx="22" ry="45" fill="none" stroke="#22c55e" stroke-width="3"/>
  <line x1="465" y1="142" x2="430" y2="142" stroke="#38bdf8" stroke-width="2.5"/>
  <polygon points="425,142 435,137 435,147" fill="#38bdf8"/>
  <text x="442" y="160" fill="#38bdf8" font-size="11" font-family="Arial, sans-serif" font-weight="bold">Bc</text>
  <text x="400" y="215" fill="#cbd5e1" font-size="11" font-family="Arial, sans-serif" text-anchor="middle">B hướng phải, Phi tăng =&gt; Bc hướng trái</text>
  <text x="400" y="233" fill="#22c55e" font-size="11" font-family="Arial, sans-serif" text-anchor="middle">Nắm tay phải theo Bc =&gt; chiều Ic</text>
</svg>
<br><em>Hình 3: Cách xác định góc $\alpha$ của từ thông và chiều từ trường cảm ứng theo định luật Lenz.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính từ thông và độ biến thiên từ thông
- **Bước 1:** Xác định đúng góc $\alpha = (\vec{n}, \vec{B})$. Chú ý nếu đề bài cho góc $\beta$ hợp bởi $\vec{B}$ và **mặt phẳng khung dây** thì $\alpha = 90^\circ - \beta$.
- **Bước 2:** Tính $\Phi_1 = N B_1 S_1 \cos\alpha_1$ và $\Phi_2 = N B_2 S_2 \cos\alpha_2$, từ đó suy ra $\Delta\Phi = \Phi_2 - \Phi_1$.

### Dạng 2: Tính suất điện động cảm ứng và dòng điện cảm ứng
- **Bước 1:** Tính độ biến thiên từ thông $\Delta\Phi$ trong khoảng thời gian $\Delta t$.
- **Bước 2:** Áp dụng công thức $|e_c| = \left|\frac{\Delta\Phi}{\Delta t}\right|$ để tìm độ lớn suất điện động cảm ứng.
- **Bước 3:** Tính cường độ dòng điện cảm ứng $I_c = \frac{|e_c|}{R}$ và điện lượng chuyển qua tiết diện dây $q = I_c \Delta t = \frac{|\Delta\Phi|}{R}$.

### Dạng 3: Xác định chiều dòng điện cảm ứng bằng định luật Lenz
- **Bước 1:** Xác định chiều của $\vec{B}$ ban đầu xuyên qua khung dây.
- **Bước 2:** Xét từ thông $\Phi$ đang tăng hay giảm để suy ra chiều của $\vec{B}_c$ ($\Phi$ tăng $\Rightarrow \vec{B}_c \uparrow\downarrow \vec{B}$; $\Phi$ giảm $\Rightarrow \vec{B}_c \uparrow\uparrow \vec{B}$).
- **Bước 3:** Áp dụng quy tắc nắm tay phải cho $\vec{B}_c$ (ngón cái chỉ $\vec{B}_c$) $\Rightarrow$ chiều 4 ngón tay là chiều dòng điện cảm ứng $I_c$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết - Thông hiểu)
Một khung dây phẳng gồm $N = 100$ vòng dây, diện tích mỗi vòng là $S = 20\text{ cm}^2$, đặt trong từ trường đều có cảm ứng từ $B = 0{,}2\text{ T}$. Mặt phẳng khung dây hợp với vectơ cảm ứng từ $\vec{B}$ một góc $\beta = 30^\circ$. Tính từ thông qua khung dây.

**Lời giải:**
- Đổi đơn vị: $S = 20\text{ cm}^2 = 20\cdot 10^{-4}\text{ m}^2 = 2\cdot 10^{-3}\text{ m}^2$.
- Vì mặt phẳng khung dây hợp với $\vec{B}$ góc $\beta = 30^\circ$ nên góc giữa pháp tuyến $\vec{n}$ và $\vec{B}$ là:
  $$\alpha = 90^\circ - 30^\circ = 60^\circ$$
- Từ thông qua khung dây là:
  $$\Phi = NBS\cos\alpha = 100 \cdot 0{,}2 \cdot 2\cdot 10^{-3} \cdot \cos 60^\circ = 0{,}04 \cdot 0{,}5 = 0{,}02\text{ Wb}$$
Vậy từ thông qua khung dây có giá trị bằng $0{,}02\text{ Wb}$.

### Ví dụ 2 (Vận dụng)
Một khung dây dẫn hình vuông cạnh $a = 10\text{ cm}$ gồm $N = 50$ vòng dây, điện trở toàn phần của khung là $R = 6\ \Omega$, được đặt cố định sao cho mặt phẳng khung vuông góc với đường sức của một từ trường đều ($\alpha = 0^\circ$). Trong khoảng thời gian $\Delta t = 0{,}1\text{ s}$, cảm ứng từ giảm đều từ $B_1 = 0{,}8\text{ T}$ xuống $B_2 = 0{,}2\text{ T}$. Tính độ lớn suất điện động cảm ứng và cường độ dòng điện cảm ứng chạy trong khung dây.

**Lời giải:**
- Diện tích một vòng dây: $S = a^2 = (0{,}1)^2 = 0{,}01\text{ m}^2$.
- Độ biến thiên từ thông qua khung dây trong thời gian $\Delta t = 0{,}1\text{ s}$:
  $$\Delta\Phi = NS(B_2 - B_1)\cos 0^\circ = 50 \cdot 0{,}01 \cdot (0{,}2 - 0{,}8) \cdot 1 = -0{,}3\text{ Wb}$$
- Độ lớn suất điện động cảm ứng xuất hiện trong khung:
  $$|e_c| = \left|\frac{\Delta\Phi}{\Delta t}\right| = \frac{|-0{,}3|}{0{,}1} = 3\text{ V}$$
- Cường độ dòng điện cảm ứng chạy trong khung dây:
  $$I_c = \frac{|e_c|}{R} = \frac{3}{6} = 0{,}5\text{ A}$$
Vậy suất điện động cảm ứng có độ lớn $3\text{ V}$ và dòng điện cảm ứng là $0{,}5\text{ A}$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Bẫy đề thi thường gặp & Mẹo xử lí:**
> - **Góc $\alpha$:** Công thức $\Phi = NBS\cos\alpha$ dùng $\alpha = (\vec{n}, \vec{B})$. Nếu đề cho góc giữa $\vec{B}$ và **mặt phẳng khung** là $\beta$ thì $\cos\alpha = \sin\beta$.
> - **Đơn vị diện tích:** $1\text{ cm}^2 = 10^{-4}\text{ m}^2$; $1\text{ mm}^2 = 10^{-6}\text{ m}^2$. Rất nhiều học sinh quên bình phương hệ số đổi!
> - **Dòng điện Foucault:** Dòng điện cảm ứng sinh ra trong **khối kim loại** khi chuyển động trong từ trường hoặc đặt trong từ trường biến thiên; ứng dụng trong phanh điện từ, bếp từ nhưng gây tỏa nhiệt hao phí trong lõi máy biến áp.

---
[⬅ Quay lại danh mục chương](./README.md)
