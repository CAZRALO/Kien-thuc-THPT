# 📌 Chủ Đề: Chuyển Động Thẳng Biến Đổi Đều

> **Chương trình:** Vật Lí 10 (GDPT 2018)  
> **Chương II: Động Học - Mô Tả Chuyển Động**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nêu được khái niệm **gia tốc**, ý nghĩa vật lí và đơn vị đo của gia tốc ($\text{m/s}^2$).
- Phân biệt được chuyển động **thẳng nhanh dần đều** và **thẳng chậm dần đều** dựa vào dấu của tích $a \cdot v$.
- Thiết lập và vận dụng được hệ thống công thức động học: phương trình vận tốc, phương trình độ dịch chuyển (tọa độ) và công thức độc lập với thời gian.
- Đọc và phân tích được **đồ thị vận tốc – thời gian ($v - t$)** để xác định gia tốc (độ dốc) và độ dịch chuyển (diện tích hình phẳng dưới đồ thị).

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Gia tốc ($\vec{a}$)
- **Định nghĩa:** Gia tốc là đại lượng vectơ đặc trưng cho độ biến thiên của vận tốc theo thời gian, được xác định bằng thương số giữa độ biến thiên vận tốc $\Delta \vec{v}$ và khoảng thời gian $\Delta t$ xảy ra sự biến thiên đó.
- **Đơn vị SI:** $\text{m/s}^2$.

### 2. Chuyển động thẳng biến đổi đều
- **Định nghĩa:** Là chuyển động thẳng có **gia tốc không đổi** theo thời gian ($\vec{a} = \text{const}$), tức là vận tốc tăng hoặc giảm đều theo thời gian.
- **Phân loại (dựa vào chiều của $\vec{a}$ và $\vec{v}$):**
  - **Nhanh dần đều:** Vectơ $\vec{a}$ **cùng chiều** với $\vec{v}$ ($a \cdot v > 0$), tốc độ $|v|$ tăng đều theo thời gian.
  - **Chậm dần đều:** Vectơ $\vec{a}$ **ngược chiều** với $\vec{v}$ ($a \cdot v < 0$), tốc độ $|v|$ giảm đều theo thời gian.

### 3. Đồ thị vận tốc – thời gian ($v - t$)
- Với chuyển động thẳng biến đổi đều, hàm $v(t) = v_0 + at$ là hàm bậc nhất nên đồ thị $v - t$ là một **đường thẳng xiên góc** cắt trục tung tại $(0; v_0)$.
- **Các dạng đường biểu diễn thường gặp trên đồ thị $v - t$:**
  - Đường **nằm ngang** song song trục $Ot$ ($a = 0$): chuyển động **thẳng đều**.
  - Đường **tách xa trục $Ot$** ($a \cdot v > 0$): chuyển động **nhanh dần đều** (đi lên ở miền $v > 0$ hoặc đi xuống ở miền $v < 0$).
  - Đường **tiến lại gần trục $Ot$** ($a \cdot v < 0$): chuyển động **chậm dần đều**. Nếu đường cắt trục $Ot$ tại $t_{\text{dừng}}$ rồi vượt sang miền ngược dấu, tại $t_{\text{dừng}}$ vật **đổi chiều chuyển động** và sau đó chuyển động **nhanh dần đều theo chiều ngược lại**.
- **Hai ý nghĩa hình học quan trọng của đồ thị $v - t$:**
  - **Độ dốc (hệ số góc)** của đồ thị bằng **gia tốc** $a = \dfrac{v_2 - v_1}{t_2 - t_1}$.
  - **Diện tích hình phẳng** giới hạn bởi đồ thị $v - t$ và trục thời gian $Ot$:
    - Độ dịch chuyển: $d = S_{\text{trên}} - S_{\text{dưới}}$ (phần phía trên $Ot$ mang dấu $+$, phần phía dưới mang dấu $-$).
    - Quãng đường đi được: $s = S_{\text{trên}} + S_{\text{dưới}}$ (luôn cộng trị tuyệt đối).

### 4. Đồ thị độ dịch chuyển – thời gian ($d - t$) trong chuyển động biến đổi đều
- Khác với chuyển động thẳng đều (đồ thị $d - t$ là đường thẳng), trong chuyển động thẳng biến đổi đều hàm $d(t) = v_0 t + \frac{1}{2}at^2$ là hàm bậc hai nên đồ thị $d - t$ là một **nhánh parabol** đi qua gốc tọa độ $(0; 0)$:
  - Khi $a > 0$ (và $v_0 \ge 0$): parabol **cong lõm lên**, độ dốc (tiếp tuyến = vận tốc tức thời) tăng dần theo thời gian.
  - Khi $v_0 > 0, a < 0$: parabol **cong úp xuống**, độ dốc giảm dần; tại **đỉnh parabol** tiếp tuyến nằm ngang ($v = 0$, vật dừng lại tạm thời rồi đổi chiều đi xuống).

### 5. Công thức $v^2 - v_0^2 = 2as$ và giải thích các trường hợp $s = d$
- Công thức độc lập với thời gian ở dạng tổng quát viết theo **độ dịch chuyển $d$** là:
  $$v^2 - v_0^2 = 2ad$$
- **Khi nào viết thành $v^2 - v_0^2 = 2as$ (tức $s = d$)?**
  - Trong rất nhiều bài toán thực tế (xe tăng tốc từ trạng thái nghỉ, tàu hãm phanh cho đến khi dừng hẳn, vật rơi tự do...), vật **chuyển động thẳng không đổi chiều**. Khi ta **chọn chiều dương $Ox$ là chiều chuyển động**, độ dịch chuyển luôn không âm và bằng đúng quãng đường đi được: **$d = s \ge 0$**.
  - Khi đó các phương trình động học cho phép thay trực tiếp $d$ bằng $s$:
    $$s = v_0 t + \frac{1}{2}at^2 \quad \text{và} \quad v^2 - v_0^2 = 2as$$
- **Những trường hợp $s \ne d$ (cần cẩn thận khi dùng $2as$):**
  1. **Vật đi thẳng không đổi chiều nhưng ngược chiều dương:** lúc này $d = -s < 0$ (nên $s = \lvert d \rvert \ne d$). Nếu thay $s > 0$ vào $v^2 - v_0^2 = 2as$ sẽ sai dấu nếu không đổi dấu $v, v_0, a$ tương ứng.
  2. **Vật chuyển động có đổi chiều** (ví dụ: chậm dần đều rồi dừng lại và chạy lùi, hoặc ném thẳng đứng lên cao rồi rơi xuống): khi đó $s > \lvert d \rvert$. Công thức $v^2 - v_0^2 = 2ad$ vẫn đúng cho độ dịch chuyển $d$, còn muốn dùng $v^2 - v_0^2 = 2as$ **bắt buộc phải chia thành 2 giai đoạn không đổi chiều** (trước và sau thời điểm $v = 0$).

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Đại lượng / Phương trình | Công thức | Điều kiện & Giải thích kí hiệu |
| :--- | :--- | :--- |
| **Gia tốc trung bình / tức thời** | $\vec{a} = \frac{\Delta \vec{v}}{\Delta t} \Rightarrow a = \frac{v - v_0}{t - t_0}$ | $v_0$: vận tốc đầu ($\text{m/s}$); $v$: vận tốc tại $t$ ($\text{m/s}$); $a$ ($\text{m/s}^2$) |
| **Phương trình vận tốc** | $v = v_0 + a t$ | Chọn mốc thời gian $t_0 = 0$ |
| **Phương trình độ dịch chuyển** | $d = v_0 t + \frac{1}{2} a t^2$ | $d$: độ dịch chuyển ($\text{m}$); nếu đi thẳng không đổi chiều theo chiều dương thì $s = d = v_0 t + \frac{1}{2} a t^2$ |
| **Phương trình tọa độ** | $x = x_0 + v_0 t + \frac{1}{2} a t^2$ | $x_0$: tọa độ ban đầu ($\text{m}$) tại $t = 0$ |
| **Công thức độc lập thời gian** | $v^2 - v_0^2 = 2 a d$ hay $v^2 - v_0^2 = 2 a s$ | Dạng $2ad$ luôn đúng; dùng dạng $2as$ khi vật đi thẳng không đổi chiều theo chiều dương ($s = d$) |
| **Vận tốc trung bình (khi $a = \text{const}$)** | $v_{\text{tb}} = \frac{v_0 + v}{2}$ | Chỉ đúng cho chuyển động biến đổi đều trên một đoạn không đổi chiều |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Chuyển động thẳng biến đổi đều (a = const)"] --> B["Nhanh dần đều: a cùng chiều v (a*v > 0)"]
    A --> C["Chậm dần đều: a ngược chiều v (a*v < 0)"]
    A --> D["Bộ 3 công thức cốt lõi"]
    D --> D1["v = v0 + a*t"]
    D --> D2["d = v0*t + 0.5*a*t^2"]
    D --> D3["v^2 - v0^2 = 2*a*d (hoặc 2*a*s khi s = d)"]
    A --> E["Đồ thị v - t (đường thẳng)"]
    E --> E1["Độ dốc = Gia tốc a"]
    E --> E2["Diện tích = d (và s = S_trên + S_dưới)"]
    A --> F["Đồ thị d - t (parabol)"]
    F --> F1["a > 0: cong lên; a < 0: cong xuống"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="26" fill="#f8fafc" font-family="Arial, sans-serif" font-size="14" font-weight="bold" text-anchor="middle">ĐỒ THỊ VẬN TỐC - THỜI GIAN (v - t) &amp; Ý NGHĨA DIỆN TÍCH</text>
  <polygon points="80,225 80,155 340,65 340,225" fill="#38bdf8" fill-opacity="0.2"/>
  <line x1="80" y1="225" x2="490" y2="225" stroke="#94a3b8" stroke-width="2"/>
  <polygon points="496,225 486,220 486,230" fill="#94a3b8"/>
  <text x="502" y="229" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="12">t (s)</text>
  <line x1="80" y1="250" x2="80" y2="42" stroke="#94a3b8" stroke-width="2"/>
  <polygon points="80,36 75,46 85,46" fill="#94a3b8"/>
  <text x="80" y="30" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="12" text-anchor="middle">v (m/s)</text>
  <line x1="80" y1="155" x2="340" y2="155" stroke="#475569" stroke-width="1.2" stroke-dasharray="4,4"/>
  <line x1="80" y1="65" x2="340" y2="65" stroke="#475569" stroke-width="1.2" stroke-dasharray="4,4"/>
  <line x1="340" y1="65" x2="340" y2="225" stroke="#475569" stroke-width="1.2" stroke-dasharray="4,4"/>
  <line x1="80" y1="155" x2="340" y2="65" stroke="#22c55e" stroke-width="3.5"/>
  <line x1="340" y1="65" x2="455" y2="135" stroke="#ef4444" stroke-width="3" stroke-dasharray="6,4"/>
  <circle cx="80" cy="155" r="4.5" fill="#22c55e"/>
  <circle cx="340" cy="65" r="4.5" fill="#22c55e"/>
  <text x="66" y="229" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="11" text-anchor="end">0</text>
  <text x="66" y="159" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="11" text-anchor="end">v0</text>
  <text x="66" y="69" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="11" text-anchor="end">v</text>
  <text x="340" y="242" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="11" text-anchor="middle">t</text>
  <text x="210" y="188" fill="#38bdf8" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">Diện tích S = d = (v0 + v)*t / 2</text>
  <text x="200" y="95" fill="#22c55e" font-family="Arial, sans-serif" font-size="11" font-weight="bold" text-anchor="middle">a &gt; 0 (Nhanh dần đều)</text>
  <text x="420" y="92" fill="#ef4444" font-family="Arial, sans-serif" font-size="11" font-weight="bold" text-anchor="middle">a &lt; 0 (Chậm dần đều)</text>
</svg>
<br><em>Hình 3a: Đồ thị v - t biểu diễn gia tốc qua độ dốc và độ dịch chuyển qua diện tích hình thang.</em>
</div>

<div align="center">
<svg width="680" height="260" viewBox="0 0 680 260" xmlns="http://www.w3.org/2000/svg">
  <rect width="680" height="260" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="340" y="25" fill="#f8fafc" font-family="Arial, sans-serif" font-size="13.5" font-weight="bold" text-anchor="middle">CÁC DẠNG ĐỒ THỊ VẬN TỐC - THỜI GIAN (v - t) ĐẶC TRƯNG</text>

  <!-- Panel 1: Thang deu a = 0 -->
  <line x1="30" y1="165" x2="170" y2="165" stroke="#94a3b8" stroke-width="1.5"/>
  <polygon points="175,165 167,161 167,169" fill="#94a3b8"/>
  <text x="177" y="169" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="10">t</text>
  <line x1="30" y1="205" x2="30" y2="55" stroke="#94a3b8" stroke-width="1.5"/>
  <polygon points="30,49 26,57 34,57" fill="#94a3b8"/>
  <text x="30" y="45" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="10" text-anchor="middle">v</text>
  <rect x="30" y="100" width="120" height="65" fill="#38bdf8" fill-opacity="0.18"/>
  <line x1="30" y1="100" x2="150" y2="100" stroke="#38bdf8" stroke-width="2.8"/>
  <text x="24" y="104" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="9.5" text-anchor="end">v0</text>
  <text x="90" y="138" fill="#38bdf8" font-family="Arial, sans-serif" font-size="10" font-weight="bold" text-anchor="middle">s = d = v0*t</text>
  <text x="98" y="226" fill="#94a3b8" font-family="Arial, sans-serif" font-size="10.5" text-anchor="middle">1. Thẳng đều (a = 0)</text>

  <!-- Panel 2: Nhanh dan deu v0 >= 0, a > 0 -->
  <line x1="200" y1="165" x2="340" y2="165" stroke="#94a3b8" stroke-width="1.5"/>
  <polygon points="345,165 337,161 337,169" fill="#94a3b8"/>
  <text x="347" y="169" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="10">t</text>
  <line x1="200" y1="205" x2="200" y2="55" stroke="#94a3b8" stroke-width="1.5"/>
  <polygon points="200,49 196,57 204,57" fill="#94a3b8"/>
  <text x="200" y="45" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="10" text-anchor="middle">v</text>
  <line x1="200" y1="165" x2="320" y2="70" stroke="#22c55e" stroke-width="2.8"/>
  <line x1="200" y1="130" x2="320" y2="62" stroke="#22c55e" stroke-width="2" stroke-dasharray="4,3"/>
  <text x="295" y="102" fill="#22c55e" font-family="Arial, sans-serif" font-size="9.5" font-weight="bold">v0 = 0</text>
  <text x="235" y="92" fill="#22c55e" font-family="Arial, sans-serif" font-size="9.5" font-weight="bold">v0 &gt; 0</text>
  <text x="268" y="226" fill="#94a3b8" font-family="Arial, sans-serif" font-size="10.5" text-anchor="middle">2. Nhanh dần đều (a &gt; 0, v &gt; 0)</text>

  <!-- Panel 3: Cham dan deu roi doi chieu -->
  <line x1="370" y1="135" x2="510" y2="135" stroke="#94a3b8" stroke-width="1.5"/>
  <polygon points="515,135 507,131 507,139" fill="#94a3b8"/>
  <text x="517" y="139" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="10">t</text>
  <line x1="370" y1="205" x2="370" y2="55" stroke="#94a3b8" stroke-width="1.5"/>
  <polygon points="370,49 366,57 374,57" fill="#94a3b8"/>
  <text x="370" y="45" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="10" text-anchor="middle">v</text>
  <polygon points="370,135 370,70 448,135" fill="#22c55e" fill-opacity="0.22"/>
  <polygon points="448,135 495,135 495,175" fill="#ef4444" fill-opacity="0.25"/>
  <line x1="370" y1="70" x2="495" y2="175" stroke="#f59e0b" stroke-width="2.8"/>
  <circle cx="448" cy="135" r="3.5" fill="#f8fafc"/>
  <text x="364" y="74" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="9.5" text-anchor="end">v0</text>
  <text x="405" y="122" fill="#22c55e" font-family="Arial, sans-serif" font-size="10" font-weight="bold">S+</text>
  <text x="476" y="153" fill="#ef4444" font-family="Arial, sans-serif" font-size="10" font-weight="bold">S-</text>
  <text x="448" y="123" fill="#f8fafc" font-family="Arial, sans-serif" font-size="9" text-anchor="middle">đổi chiều</text>
  <text x="438" y="226" fill="#94a3b8" font-family="Arial, sans-serif" font-size="10" text-anchor="middle">3. Chậm dần rồi đổi chiều</text>
  <text x="438" y="242" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="9.5" text-anchor="middle">(d = S+ - S- ; s = S+ + S-)</text>

  <!-- Panel 4: Nhanh dan deu theo chieu am -->
  <line x1="538" y1="80" x2="655" y2="80" stroke="#94a3b8" stroke-width="1.5"/>
  <polygon points="660,80 652,76 652,84" fill="#94a3b8"/>
  <text x="662" y="84" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="10">t</text>
  <line x1="538" y1="205" x2="538" y2="55" stroke="#94a3b8" stroke-width="1.5"/>
  <polygon points="538,49 534,57 542,57" fill="#94a3b8"/>
  <text x="538" y="45" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="10" text-anchor="middle">v</text>
  <line x1="538" y1="95" x2="640" y2="180" stroke="#ef4444" stroke-width="2.8"/>
  <text x="533" y="98" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="9" text-anchor="end">v0</text>
  <text x="595" y="125" fill="#ef4444" font-family="Arial, sans-serif" font-size="9.5" font-weight="bold">a &lt; 0, v &lt; 0</text>
  <text x="595" y="139" fill="#ef4444" font-family="Arial, sans-serif" font-size="9.5" font-weight="bold">=&gt; a*v &gt; 0</text>
  <text x="600" y="226" fill="#94a3b8" font-family="Arial, sans-serif" font-size="10" text-anchor="middle">4. Nhanh dần chiều âm</text>
</svg>
<br><em>Hình 3b: Bốn trường hợp đồ thị v - t thường gặp và cách tính độ dịch chuyển d, quãng đường s khi vật đổi chiều.</em>
</div>

<div align="center">
<svg width="680" height="240" viewBox="0 0 680 240" xmlns="http://www.w3.org/2000/svg">
  <rect width="680" height="240" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="340" y="25" fill="#f8fafc" font-family="Arial, sans-serif" font-size="13.5" font-weight="bold" text-anchor="middle">ĐỒ THỊ ĐỘ DỊCH CHUYỂN - THỜI GIAN (d - t) KHI BIẾN ĐỔI ĐỀU</text>

  <!-- Panel 1: Thang deu -->
  <line x1="40" y1="185" x2="205" y2="185" stroke="#94a3b8" stroke-width="1.5"/>
  <polygon points="210,185 202,181 202,189" fill="#94a3b8"/>
  <text x="212" y="189" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="10">t</text>
  <line x1="40" y1="195" x2="40" y2="55" stroke="#94a3b8" stroke-width="1.5"/>
  <polygon points="40,49 36,57 44,57" fill="#94a3b8"/>
  <text x="40" y="45" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="10" text-anchor="middle">d</text>
  <line x1="40" y1="185" x2="185" y2="75" stroke="#38bdf8" stroke-width="2.8"/>
  <text x="120" y="102" fill="#38bdf8" font-family="Arial, sans-serif" font-size="10" font-weight="bold">d = v*t (bậc 1)</text>
  <text x="120" y="214" fill="#94a3b8" font-family="Arial, sans-serif" font-size="10.5" text-anchor="middle">1. Thẳng đều: Đường thẳng</text>

  <!-- Panel 2: Nhanh dan deu a > 0 -->
  <line x1="255" y1="185" x2="420" y2="185" stroke="#94a3b8" stroke-width="1.5"/>
  <polygon points="425,185 417,181 417,189" fill="#94a3b8"/>
  <text x="427" y="189" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="10">t</text>
  <line x1="255" y1="195" x2="255" y2="55" stroke="#94a3b8" stroke-width="1.5"/>
  <polygon points="255,49 251,57 259,57" fill="#94a3b8"/>
  <text x="255" y="45" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="10" text-anchor="middle">d</text>
  <path d="M 255 185 Q 345 178 405 65" fill="none" stroke="#22c55e" stroke-width="3"/>
  <text x="315" y="105" fill="#22c55e" font-family="Arial, sans-serif" font-size="10" font-weight="bold">Độ dốc tăng dần</text>
  <text x="315" y="120" fill="#22c55e" font-family="Arial, sans-serif" font-size="10">(a &gt; 0, s = d)</text>
  <text x="338" y="214" fill="#94a3b8" font-family="Arial, sans-serif" font-size="10.5" text-anchor="middle">2. Nhanh dần đều: Parabol cong lên</text>

  <!-- Panel 3: Cham dan deu v0 > 0, a < 0 -->
  <line x1="470" y1="185" x2="640" y2="185" stroke="#94a3b8" stroke-width="1.5"/>
  <polygon points="645,185 637,181 637,189" fill="#94a3b8"/>
  <text x="647" y="189" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="10">t</text>
  <line x1="470" y1="195" x2="470" y2="55" stroke="#94a3b8" stroke-width="1.5"/>
  <polygon points="470,49 466,57 474,57" fill="#94a3b8"/>
  <text x="470" y="45" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="10" text-anchor="middle">d</text>
  <path d="M 470 185 Q 525 65 570 85 T 635 175" fill="none" stroke="#f59e0b" stroke-width="3"/>
  <circle cx="551" cy="80" r="4" fill="#ef4444"/>
  <line x1="551" y1="80" x2="551" y2="185" stroke="#475569" stroke-width="1" stroke-dasharray="3,3"/>
  <text x="551" y="68" fill="#ef4444" font-family="Arial, sans-serif" font-size="9.5" font-weight="bold" text-anchor="middle">Đỉnh (v = 0, đổi chiều)</text>
  <text x="551" y="199" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="9.5" text-anchor="middle">t_dừng</text>
  <text x="555" y="214" fill="#94a3b8" font-family="Arial, sans-serif" font-size="10.5" text-anchor="middle">3. Chậm dần (a &lt; 0): Parabol úp xuống</text>
</svg>
<br><em>Hình 3c: So sánh đồ thị d - t của chuyển động thẳng đều (đường thẳng) và biến đổi đều (parabol).</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Xác định gia tốc, vận tốc, quãng đường và thời gian
- **Bước 1:** Chọn chiều dương (thường là chiều chuyển động ban đầu) và mốc thời gian $t_0 = 0$.
- **Bước 2:** Tóm tắt các đại lượng $v_0, v, a, d, t$ với dấu chính xác (nếu chậm dần đều theo chiều dương thì $v_0 > 0, a < 0$).
- **Bước 3:** Lựa chọn 1 trong 3 phương trình cơ bản ($v = v_0 + at$; $d = v_0 t + \frac{1}{2}at^2$; $v^2 - v_0^2 = 2ad$) phù hợp với ẩn cần tìm. Nếu vật chuyển động thẳng **không đổi chiều và theo chiều dương**, ta có $s = d$ nên có thể viết trực tiếp $s = v_0 t + \frac{1}{2}at^2$ và $v^2 - v_0^2 = 2as$.

### Dạng 2: Bài toán quãng đường đi trong giây thứ $n$ hoặc $n$ giây cuối
- **Bước 1:** Tính tổng quãng đường vật đi được trong $n$ giây đầu ($s_n$) và trong $(n - 1)$ giây đầu ($s_{n-1}$).
- **Bước 2:** Quãng đường đi được trong giây thứ $n$: $\Delta s_n = s_n - s_{n-1}$.
- **Bước 3:** Với bài toán $n$ giây cuối trước khi dừng ($v = 0$), áp dụng $\Delta s_{\text{cuối}} = s(t_{\text{dừng}}) - s(t_{\text{dừng}} - n)$, hoặc tính nhanh $\Delta s_{\text{cuối}} = \frac{1}{2}|a|n^2$.

### Dạng 3: Khai thác đồ thị vận tốc – thời gian ($v - t$)
- **Bước 1:** Tính gia tốc từng giai đoạn bằng độ dốc: $a = \dfrac{v_2 - v_1}{t_2 - t_1}$.
- **Bước 2:** Tính diện tích các hình phẳng giới hạn bởi đồ thị $v - t$ và trục $Ot$ (hình chữ nhật, tam giác, hình thang).
- **Bước 3:** Suy ra độ dịch chuyển $d = S_{\text{trên}} - S_{\text{dưới}}$ và quãng đường $s = S_{\text{trên}} + S_{\text{dưới}}$. Nếu đồ thị hoàn toàn nằm phía trên $Ot$ thì $s = d = S_{\text{trên}}$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Một ô tô đang chạy trên đường thẳng với tốc độ $15\text{ m/s}$ thì tăng tốc đều với gia tốc $2\text{ m/s}^2$ trong $5\text{ s}$. Tính vận tốc của ô tô sau $5\text{ s}$ và quãng đường ô tô đi được trong khoảng thời gian đó.

**Lời giải:**
- Chọn chiều dương là chiều chuyển động của ô tô, mốc thời gian lúc bắt đầu tăng tốc.
- Ta có: $v_0 = 15\text{ m/s}$; $a = 2\text{ m/s}^2$; $t = 5\text{ s}$.
- Vận tốc của ô tô sau $5\text{ s}$:
  $$v = v_0 + at = 15 + 2 \cdot 5 = 25\text{ m/s}$$
- Vì ô tô chuyển động thẳng không đổi chiều nên quãng đường bằng độ lớn độ dịch chuyển:
  $$s = d = v_0 t + \frac{1}{2}at^2 = 15 \cdot 5 + \frac{1}{2} \cdot 2 \cdot 5^2 = 75 + 25 = 100\text{ m}$$
- **Kết luận:** Sau $5\text{ s}$, ô tô đạt vận tốc $25\text{ m/s}$ và đi được quãng đường $100\text{ m}$.

### Ví dụ 2 (Vận dụng)
Một đoàn tàu đang chạy với tốc độ $54\text{ km/h}$ thì hãm phanh, chuyển động thẳng chậm dần đều và dừng lại hẳn sau khi đi thêm được $75\text{ m}$.
a) Tính gia tốc của đoàn tàu và thời gian từ lúc hãm phanh đến khi dừng hẳn.  
b) Tính quãng đường đoàn tàu đi được trong giây cuối cùng trước khi dừng lại.

**Lời giải:**
- Đổi đơn vị: $v_0 = 54\text{ km/h} = 15\text{ m/s}$. Chọn chiều dương là chiều chuyển động ban đầu.
- a) Khi dừng hẳn, $v = 0\text{ m/s}$. Vì tàu chạy thẳng **không đổi chiều** theo chiều dương nên $d = s = 75\text{ m}$. Áp dụng công thức độc lập với thời gian $v^2 - v_0^2 = 2as$ (hay $2ad$):
  $$v^2 - v_0^2 = 2as \Rightarrow 0^2 - 15^2 = 2 \cdot a \cdot 75 \Rightarrow a = \frac{-225}{150} = -1{,}5\text{ m/s}^2$$
- Thời gian từ lúc hãm phanh đến khi dừng lại:
  $$t = \frac{v - v_0}{a} = \frac{0 - 15}{-1{,}5} = 10\text{ s}$$
- b) Quãng đường tàu đi được trong $9\text{ s}$ đầu:
  $$s_9 = v_0 t_9 + \frac{1}{2}at_9^2 = 15 \cdot 9 + \frac{1}{2}(-1{,}5) \cdot 9^2 = 135 - 60{,}75 = 74{,}25\text{ m}$$
- Quãng đường tàu đi được trong giây cuối cùng (giây thứ $10$):
  $$\Delta s = s_{10} - s_9 = 75 - 74{,}25 = 0{,}75\text{ m}$$

### Ví dụ 3 (Vận dụng – Đồ thị $v - t$ có đổi chiều)
Một vật chuyển động thẳng với vận tốc ban đầu $v_0 = 6\text{ m/s}$ tại $t = 0$, đồ thị $v - t$ là một đường thẳng đi xuống qua điểm $(3\text{ s}; 0)$ đến điểm $(5\text{ s}; -4\text{ m/s})$.
a) Tính gia tốc của vật và nêu tính chất chuyển động trong hai khoảng thời gian $0 \to 3\text{ s}$ và $3\text{ s} \to 5\text{ s}$.  
b) Tính độ dịch chuyển $d$ và quãng đường $s$ vật đi được từ $t = 0$ đến $t = 5\text{ s}$. Kiểm chứng kết quả $d$ bằng công thức $v^2 - v_0^2 = 2ad$.

**Lời giải:**
- a) Gia tốc của vật (không đổi trên toàn đoạn thẳng):
  $$a = \frac{v - v_0}{t - t_0} = \frac{-4 - 6}{5 - 0} = -2\text{ m/s}^2$$
  - Từ $0 \to 3\text{ s}$: $v > 0, a < 0$ ($a \cdot v < 0$) $\Rightarrow$ vật **chậm dần đều theo chiều dương**, dừng tạm thời ở $t = 3\text{ s}$.
  - Từ $3\text{ s} \to 5\text{ s}$: $v < 0, a < 0$ ($a \cdot v > 0$) $\Rightarrow$ vật **đổi chiều** và **nhanh dần đều theo chiều âm**.
- b) Tính theo diện tích trên đồ thị $v - t$:
  - Diện tích tam giác phía trên trục $Ot$ ($0 \to 3\text{ s}$): $S_{\text{trên}} = \frac{1}{2} \cdot 3 \cdot 6 = 9\text{ m}$.
  - Diện tích tam giác phía dưới trục $Ot$ ($3\text{ s} \to 5\text{ s}$): $S_{\text{dưới}} = \frac{1}{2} \cdot (5 - 3) \cdot \lvert -4 \rvert = 4\text{ m}$.
  - **Độ dịch chuyển:** $d = S_{\text{trên}} - S_{\text{dưới}} = 9 - 4 = +5\text{ m}$.
  - **Quãng đường:** $s = S_{\text{trên}} + S_{\text{dưới}} = 9 + 4 = 13\text{ m}$ (lúc này $s \ne d$ do vật đã đổi chiều tại $t = 3\text{ s}$).
- Kiểm chứng bằng $v^2 - v_0^2 = 2ad$:
  $$d = \frac{v^2 - v_0^2}{2a} = \frac{(-4)^2 - 6^2}{2 \cdot (-2)} = \frac{16 - 36}{-4} = +5\text{ m}$$
  *(Lưu ý: Công thức độc lập thời gian cho ra $d = 5\text{ m}$, không phải quãng đường $s = 13\text{ m}$!)*

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo giải nhanh & Tránh bẫy:**
> - **Khi nào dùng $v^2 - v_0^2 = 2as$ thay cho $2ad$?** Chỉ khi vật đi **thẳng, không đổi chiều theo chiều dương** (lúc đó $s = d$). Nếu vật đổi chiều trên đường đi, $v^2 - v_0^2 = 2ad$ luôn trả về **độ dịch chuyển $d$**, còn muốn tính quãng đường $s$ phải tách đoạn hoặc cộng diện tích đồ thị $v - t$ ($s = S_{\text{trên}} + S_{\text{dưới}}$).
> - **Dấu của gia tốc:** $a < 0$ chưa chắc là chậm dần đều! Phải xét tích $a \cdot v$: cùng dấu $\Rightarrow$ **nhanh dần đều**, trái dấu $\Rightarrow$ **chậm dần đều**.
> - **Mẹo đọc đồ thị $v - t$:** Giao điểm với trục hoành ($v = 0$) là thời điểm vật **đổi chiều** (hoặc dừng lại), không phải lúc vật về gốc tọa độ.
> - **Mẹo tính giây cuối khi dừng hẳn:** Vật dừng ở vận tốc $0$ có tính đối xứng với vật bắt đầu chuyển động từ $v_0 = 0$, nên quãng đường đi trong $n$ giây cuối luôn là $s_{\text{cuối}} = \frac{1}{2}|a|n^2$.

---
[⬅ Quay lại danh mục chương](./README.md)
