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
- **Hai ý nghĩa hình học quan trọng của đồ thị $v - t$:**
  - **Độ dốc (hệ số góc)** của đồ thị bằng **gia tốc** $a = \dfrac{v_2 - v_1}{t_2 - t_1}$.
  - **Diện tích hình phẳng** giới hạn bởi đồ thị $v - t$ và trục thời gian $Ot$ có giá trị đại số bằng **độ dịch chuyển $d$** (phần phía trên trục $Ot$ mang dấu $+$, phần phía dưới mang dấu $-$).

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Đại lượng / Phương trình | Công thức | Điều kiện & Giải thích kí hiệu |
| :--- | :--- | :--- |
| **Gia tốc trung bình / tức thời** | $$\vec{a} = \frac{\Delta \vec{v}}{\Delta t} \Rightarrow a = \frac{v - v_0}{t - t_0}$$ | $v_0$: vận tốc đầu ($\text{m/s}$); $v$: vận tốc tại $t$ ($\text{m/s}$); $a$ ($\text{m/s}^2$) |
| **Phương trình vận tốc** | $$v = v_0 + a t$$ | Chọn mốc thời gian $t_0 = 0$ |
| **Phương trình độ dịch chuyển** | $$d = v_0 t + \frac{1}{2} a t^2$$ | $d$: độ dịch chuyển ($\text{m}$); nếu không đổi chiều thì $s = |d|$ |
| **Phương trình tọa độ** | $$x = x_0 + v_0 t + \frac{1}{2} a t^2$$ | $x_0$: tọa độ ban đầu ($\text{m}$) tại $t = 0$ |
| **Công thức độc lập thời gian** | $$v^2 - v_0^2 = 2 a d$$ | Không chứa biến thời gian $t$ |
| **Vận tốc trung bình (khi $a = \text{const}$)** | $$v_{\text{tb}} = \frac{v_0 + v}{2}$$ | Chỉ đúng cho chuyển động biến đổi đều trên một đoạn không đổi chiều |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Chuyển động thẳng biến đổi đều (a = const)"] --> B["Nhanh dần đều: a cùng chiều v (a*v > 0)"]
    A --> C["Chậm dần đều: a ngược chiều v (a*v < 0)"]
    A --> D["Bộ 3 công thức cốt lõi"]
    D --> D1["v = v0 + a*t"]
    D --> D2["d = v0*t + 0.5*a*t^2"]
    D --> D3["v^2 - v0^2 = 2*a*d"]
    A --> E["Đồ thị v - t"]
    E --> E1["Độ dốc = Gia tốc a"]
    E --> E2["Diện tích hình thang = Độ dịch chuyển d"]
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
<br><em>Hình 3: Đồ thị v - t biểu diễn gia tốc qua độ dốc và độ dịch chuyển qua diện tích hình thang.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Xác định gia tốc, vận tốc, quãng đường và thời gian
- **Bước 1:** Chọn chiều dương (thường là chiều chuyển động ban đầu) và mốc thời gian $t_0 = 0$.
- **Bước 2:** Tóm tắt các đại lượng $v_0, v, a, d, t$ với dấu chính xác (nếu chậm dần đều theo chiều dương thì $v_0 > 0, a < 0$).
- **Bước 3:** Lựa chọn 1 trong 3 phương trình cơ bản ($v = v_0 + at$; $d = v_0 t + \frac{1}{2}at^2$; $v^2 - v_0^2 = 2ad$) phù hợp với ẩn cần tìm.

### Dạng 2: Bài toán quãng đường đi trong giây thứ $n$ hoặc $n$ giây cuối
- **Bước 1:** Tính tổng quãng đường vật đi được trong $n$ giây đầu ($s_n$) và trong $(n - 1)$ giây đầu ($s_{n-1}$).
- **Bước 2:** Quãng đường đi được trong giây thứ $n$: $\Delta s_n = s_n - s_{n-1}$.
- **Bước 3:** Với bài toán $n$ giây cuối trước khi dừng ($v = 0$), áp dụng $\Delta s_{\text{cuối}} = s(t_{\text{dừng}}) - s(t_{\text{dừng}} - n)$, hoặc tính nhanh $\Delta s_{\text{cuối}} = \frac{1}{2}|a|n^2$.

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
- a) Khi dừng hẳn, $v = 0\text{ m/s}$ và $d = 75\text{ m}$. Áp dụng công thức độc lập với thời gian:
  $$v^2 - v_0^2 = 2ad \Rightarrow 0^2 - 15^2 = 2 \cdot a \cdot 75 \Rightarrow a = \frac{-225}{150} = -1{,}5\text{ m/s}^2$$
- Thời gian từ lúc hãm phanh đến khi dừng lại:
  $$t = \frac{v - v_0}{a} = \frac{0 - 15}{-1{,}5} = 10\text{ s}$$
- b) Quãng đường tàu đi được trong $9\text{ s}$ đầu:
  $$s_9 = v_0 t_9 + \frac{1}{2}at_9^2 = 15 \cdot 9 + \frac{1}{2}(-1{,}5) \cdot 9^2 = 135 - 60{,}75 = 74{,}25\text{ m}$$
- Quãng đường tàu đi được trong giây cuối cùng (giây thứ $10$):
  $$\Delta s = s_{10} - s_9 = 75 - 74{,}25 = 0{,}75\text{ m}$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo giải nhanh & Tránh bẫy:**
> - **Dấu của gia tốc:** $a < 0$ chưa chắc là chậm dần đều! Phải xét tích $a \cdot v$: cùng dấu $\Rightarrow$ **nhanh dần đều**, trái dấu $\Rightarrow$ **chậm dần đều**.
> - **Mẹo đọc đồ thị $v - t$:** Giao điểm với trục hoành ($v = 0$) là thời điểm vật **đổi chiều** (hoặc dừng lại), không phải lúc vật về gốc tọa độ.
> - **Mẹo tính giây cuối khi dừng hẳn:** Vật dừng ở vận tốc $0$ có tính đối xứng với vật bắt đầu chuyển động từ $v_0 = 0$, nên quãng đường đi trong $n$ giây cuối luôn là $s_{\text{cuối}} = \frac{1}{2}|a|n^2$.

---
[⬅ Quay lại danh mục chương](./README.md)
