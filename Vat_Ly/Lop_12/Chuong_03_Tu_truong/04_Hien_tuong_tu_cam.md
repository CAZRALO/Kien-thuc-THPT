# 📌 Chủ Đề: Hiện Tượng Tự Cảm

> **Chương trình:** Vật Lí 12 (GDPT 2018)  
> **Chương III: Từ Trường và Cảm Ứng Điện Từ**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Định nghĩa được từ thông riêng của mạch kín và hệ số tự cảm (độ tự cảm $L$), nêu đúng đơn vị Henry ($\text{H}$).
- Nắm vững công thức tính độ tự cảm $L$ của ống dây thẳng dài không lõi sắt (hoặc có lõi vật liệu từ).
- Trình bày được bản chất của hiện tượng tự cảm và viết được biểu thức suất điện động tự cảm $e_{tc} = -L\frac{\Delta i}{\Delta t}$.
- Vận dụng giải các bài toán về suất điện động tự cảm và năng lượng từ trường tích lũy trong ống dây.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Từ thông riêng và Độ tự cảm
- Khi có dòng điện cường độ $i$ chạy qua một mạch kín, dòng điện này tự tạo ra một từ trường xuyên qua chính diện tích của mạch kín đó. Từ thông do từ trường của chính dòng điện trong mạch gây ra gọi là **từ thông riêng** ($\Phi$) của mạch.
- Thực nghiệm chứng tỏ từ thông riêng tỉ lệ thuận với cường độ dòng điện $i$ chạy trong mạch:
  $$\Phi = Li$$
- Hệ số tỉ lệ $L$ được gọi là **độ tự cảm** (hay hệ số tự cảm) của mạch kín. $L$ chỉ phụ thuộc vào cấu tạo, kích thước hình học của mạch và tính chất từ của môi trường xung quanh, có đơn vị là **Henry ($\text{H}$)**.
- Đối với ống dây thẳng dài có chiều dài $\ell$, tiết diện $S$, gồm $N$ vòng dây quấn đều (mật độ vòng dây $n = \frac{N}{\ell}$), độ tự cảm là:
  $$L = 4\pi\cdot 10^{-7}\mu\frac{N^2 S}{\ell} = 4\pi\cdot 10^{-7}\mu n^2 V$$
  (với $V = S\ell$ là thể tích lòng ống dây; trong không khí hay chân không lấy $\mu \approx 1$).

### 2. Hiện tượng tự cảm
- **Định nghĩa:** Hiện tượng tự cảm là hiện tượng cảm ứng điện từ xảy ra trong một mạch có dòng điện mà sự biến thiên từ thông qua mạch được gây ra bởi sự biến thiên của chính cường độ dòng điện trong mạch đó.
- **Đặc điểm:** Theo định luật Lenz, dòng điện tự cảm có chiều chống lại sự biến thiên của cường độ dòng điện ban đầu trong mạch:
  - Khi dòng điện trong mạch **tăng** (lúc đóng khóa K): dòng tự cảm ngược chiều dòng điện chính, cản trở dòng điện tăng đột ngột.
  - Khi dòng điện trong mạch **giảm** (lúc ngắt khóa K): dòng tự cảm cùng chiều dòng điện chính, cố duy trì dòng điện (thường gây tia lửa điện ở cầu dao khi ngắt mạch có cuộn cảm lớn).

### 3. Suất điện động tự cảm và Năng lượng từ trường
- **Suất điện động tự cảm** là suất điện động cảm ứng xuất hiện trong mạch khi có hiện tượng tự cảm:
  $$e_{tc} = -L\frac{\Delta i}{\Delta t}$$
  Độ lớn của suất điện động tự cảm tỉ lệ với tốc độ biến thiên cường độ dòng điện qua mạch: $|e_{tc}| = L\left|\frac{\Delta i}{\Delta t}\right|$.
- **Năng lượng từ trường của ống dây:** Khi ống dây có độ tự cảm $L$ mang dòng điện cường độ $i$, nó tích lũy một năng lượng dưới dạng năng lượng từ trường: $W = \frac{1}{2}Li^2$.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Đại lượng / Nội dung | Công thức chuẩn | Kí hiệu & Đơn vị SI |
| :--- | :--- | :--- |
| **Từ thông riêng** | $$\Phi = Li$$ | $\Phi$: từ thông riêng ($\text{Wb}$); $L$: độ tự cảm ($\text{H}$); $i$: dòng điện ($\text{A}$) |
| **Độ tự cảm ống dây** | $$L = 4\pi\cdot 10^{-7}\mu\frac{N^2 S}{\ell} = 4\pi\cdot 10^{-7}\mu n^2 V$$ | $N$: số vòng; $S$: tiết diện ($\text{m}^2$); $\ell$: chiều dài ($\text{m}$); $V = S\ell$ ($\text{m}^3$) |
| **Suất điện động tự cảm** | $$e_{tc} = -L\frac{\Delta i}{\Delta t}$$ | $e_{tc}$: suất điện động tự cảm ($\text{V}$); $\Delta i$: độ biến thiên dòng điện ($\text{A}$); $\Delta t$: thời gian ($\text{s}$) |
| **Độ lớn $e_{tc}$** | $$\lvert e_{tc}\rvert = L\left\lvert\frac{\Delta i}{\Delta t}\right\rvert$$ | Xét độ lớn tốc độ biến thiên cường độ dòng điện |
| **Năng lượng từ trường** | $$W = \frac{1}{2}Li^2$$ | $W$: năng lượng từ trường ($\text{J}$) |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart LR
    I["Dòng điện i biến thiên (Delta i / Delta t)"] --> P["Từ thông riêng biến thiên: Phi = L.i"]
    P --> TC["Hiện tượng TỰ CẢM"]
    TC --> ETC["Suất điện động tự cảm: etc = -L.(Delta i / Delta t)"]
    TC --> NL["Năng lượng từ trường: W = 0.5.L.i^2"]
    L["Độ tự cảm ống dây L"] --> CT["L = 4pi.10^-7 . (N^2 . S / l)"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="10" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="26" fill="#38bdf8" font-size="14" font-family="Arial, sans-serif" font-weight="bold" text-anchor="middle">MẠCH KHẢO SÁT HIỆN TƯỢNG TỰ CẢM &amp; ĐỒ THỊ i(t)</text>
  <!-- Left: Circuit with two branches -->
  <rect x="20" y="45" width="240" height="215" rx="8" fill="#1e293b" stroke="#334155"/>
  <text x="140" y="68" fill="#f59e0b" font-size="12" font-family="Arial, sans-serif" font-weight="bold" text-anchor="middle">Đèn (2) có cuộn cảm L sáng chậm hơn</text>
  <line x1="55" y1="100" x2="225" y2="100" stroke="#94a3b8" stroke-width="2"/>
  <line x1="55" y1="150" x2="225" y2="150" stroke="#94a3b8" stroke-width="2"/>
  <line x1="55" y1="100" x2="55" y2="205" stroke="#94a3b8" stroke-width="2"/>
  <line x1="225" y1="100" x2="225" y2="205" stroke="#94a3b8" stroke-width="2"/>
  <line x1="55" y1="205" x2="225" y2="205" stroke="#94a3b8" stroke-width="2"/>
  <!-- Resistor R on top branch -->
  <rect x="90" y="92" width="36" height="16" fill="#0f172a" stroke="#38bdf8" stroke-width="2"/>
  <text x="108" y="104" fill="#38bdf8" font-size="10" font-family="Arial, sans-serif" text-anchor="middle">R</text>
  <!-- Inductor L on middle branch -->
  <path d="M 85 150 Q 92 135 100 150 Q 108 135 116 150 Q 124 135 132 150" fill="none" stroke="#ef4444" stroke-width="2.5"/>
  <text x="108" y="170" fill="#ef4444" font-size="11" font-family="Arial, sans-serif" font-weight="bold" text-anchor="middle">Cuộn cảm L</text>
  <!-- Lamps -->
  <circle cx="178" cy="100" r="11" fill="#0f172a" stroke="#22c55e" stroke-width="2"/>
  <text x="178" y="104" fill="#22c55e" font-size="10" font-family="Arial, sans-serif" text-anchor="middle">Đ1</text>
  <circle cx="178" cy="150" r="11" fill="#0f172a" stroke="#f59e0b" stroke-width="2"/>
  <text x="178" y="154" fill="#f59e0b" font-size="10" font-family="Arial, sans-serif" text-anchor="middle">Đ2</text>
  <!-- Source & Switch -->
  <rect x="122" y="195" width="36" height="20" fill="#1e293b"/>
  <line x1="133" y1="193" x2="133" y2="217" stroke="#e2e8f0" stroke-width="3"/>
  <line x1="145" y1="199" x2="145" y2="211" stroke="#e2e8f0" stroke-width="2"/>
  <text x="140" y="232" fill="#cbd5e1" font-size="10" font-family="Arial, sans-serif" text-anchor="middle">Nguồn E và khóa K</text>
  <!-- Right: Graph i(t) -->
  <rect x="280" y="45" width="240" height="215" rx="8" fill="#1e293b" stroke="#334155"/>
  <text x="400" y="68" fill="#f59e0b" font-size="12" font-family="Arial, sans-serif" font-weight="bold" text-anchor="middle">Đồ thị i(t) qua hai nhánh khi đóng K</text>
  <line x1="315" y1="210" x2="495" y2="210" stroke="#94a3b8" stroke-width="2"/>
  <line x1="315" y1="210" x2="315" y2="90" stroke="#94a3b8" stroke-width="2"/>
  <text x="492" y="226" fill="#cbd5e1" font-size="11" font-family="Arial, sans-serif">t</text>
  <text x="303" y="96" fill="#cbd5e1" font-size="11" font-family="Arial, sans-serif">i</text>
  <!-- Branch 1: step up -->
  <polyline points="315,210 315,125 480,125" fill="none" stroke="#22c55e" stroke-width="2.5"/>
  <text x="360" y="116" fill="#22c55e" font-size="11" font-family="Arial, sans-serif" font-weight="bold">Nhánh 1 (Đ1)</text>
  <!-- Branch 2: gradual rise -->
  <path d="M 315 210 Q 345 135 480 128" fill="none" stroke="#ef4444" stroke-width="2.5"/>
  <text x="425" y="160" fill="#ef4444" font-size="11" font-family="Arial, sans-serif" font-weight="bold">Nhánh 2 (Đ2)</text>
  <text x="400" y="244" fill="#94a3b8" font-size="10" font-family="Arial, sans-serif" text-anchor="middle">etc chống lại sự tăng dòng điện đột ngột</text>
</svg>
<br><em>Hình 4: Thí nghiệm hiện tượng tự cảm khi đóng mạch và đồ thị biến thiên cường độ dòng điện theo thời gian.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính độ tự cảm $L$ của ống dây và từ thông riêng
- **Bước 1:** Quy đổi toàn bộ kích thước của ống dây về mét ($\text{m}$), diện tích tiết diện về mét vuông ($\text{m}^2$, chú ý $S = \pi r^2 = \frac{\pi d^2}{4}$).
- **Bước 2:** Áp dụng công thức $L = 4\pi\cdot 10^{-7}\mu \frac{N^2 S}{\ell}$ (với không khí $\mu = 1$).
- **Bước 3:** Nếu biết cường độ dòng điện $i$, tính từ thông riêng $\Phi = Li$ và năng lượng từ trường $W = \frac{1}{2}Li^2$.

### Dạng 2: Tính suất điện động tự cảm khi dòng điện biến thiên đều
- **Bước 1:** Xác định độ biến thiên cường độ dòng điện $\Delta i = i_2 - i_1$ trong khoảng thời gian $\Delta t$ (lưu ý nếu đề cho đồ thị $i(t)$ dạng đường thẳng thì $\frac{\Delta i}{\Delta t}$ chính là hệ số góc của đoạn thẳng đó).
- **Bước 2:** Áp dụng $|e_{tc}| = L\left|\frac{\Delta i}{\Delta t}\right|$ để tính độ lớn suất điện động tự cảm.
- **Bước 3:** Nếu cần tìm độ biến thiên năng lượng từ trường: $\Delta W = \frac{1}{2}Li_2^2 - \frac{1}{2}Li_1^2$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết - Thông hiểu)
Một ống dây thẳng dài $\ell = 40\text{ cm}$, tiết diện $S = 10\text{ cm}^2$, gồm $N = 1000$ vòng dây quấn đều, lõi không khí ($\mu = 1$). Tính độ tự cảm $L$ của ống dây.

**Lời giải:**
- Đổi đơn vị: $\ell = 40\text{ cm} = 0{,}4\text{ m}$; $S = 10\text{ cm}^2 = 10\cdot 10^{-4}\text{ m}^2 = 10^{-3}\text{ m}^2$.
- Áp dụng công thức độ tự cảm của ống dây thẳng dài:
  $$L = 4\pi\cdot 10^{-7}\frac{N^2 S}{\ell} = 4\pi\cdot 10^{-7}\cdot\frac{1000^2 \cdot 10^{-3}}{0{,}4} = 4\pi\cdot 10^{-7}\cdot\frac{10^3}{0{,}4} = \pi\cdot 10^{-3}\text{ H} \approx 3{,}14\text{ mH}$$
Vậy độ tự cảm của ống dây là $\pi\cdot 10^{-3}\text{ H}$ (xấp xỉ $3{,}14\text{ mH}$).

### Ví dụ 2 (Vận dụng)
Một cuộn cảm thuần có độ tự cảm $L = 0{,}2\text{ H}$. Trong khoảng thời gian $\Delta t = 0{,}05\text{ s}$, cường độ dòng điện chạy qua cuộn cảm giảm đều từ $I_1 = 5\text{ A}$ xuống còn $I_2 = 1\text{ A}$.
a) Tính độ lớn suất điện động tự cảm xuất hiện trong cuộn cảm.
b) Tính độ giảm năng lượng từ trường của cuộn cảm trong khoảng thời gian trên.

**Lời giải:**
a) Độ lớn suất điện động tự cảm xuất hiện trong cuộn cảm là:
$$|e_{tc}| = L\left|\frac{\Delta i}{\Delta t}\right| = 0{,}2 \cdot \frac{|1 - 5|}{0{,}05} = 0{,}2 \cdot \frac{4}{0{,}05} = 0{,}2 \cdot 80 = 16\text{ V}$$

b) Độ biến thiên năng lượng từ trường của cuộn cảm:
$$\Delta W = \frac{1}{2}LI_2^2 - \frac{1}{2}LI_1^2 = \frac{1}{2}\cdot 0{,}2 \cdot (1^2 - 5^2) = 0{,}1 \cdot (-24) = -2{,}4\text{ J}$$
Vậy năng lượng từ trường của cuộn cảm đã giảm đi $2{,}4\text{ J}$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Ghi nhớ cốt lõi về Tự cảm:**
> - **Bản chất:** Tự cảm là trường hợp riêng của cảm ứng điện từ, trong đó từ thông biến thiên do **chính dòng điện trong mạch** thay đổi.
> - **Độ tự cảm $L$:** Không phụ thuộc vào cường độ dòng điện $i$, chỉ phụ thuộc kích thước hình học ($N, S, \ell$) và độ từ thẩm $\mu$ của lõi ống dây ($1\text{ mH} = 10^{-3}\text{ H}$; $1\ \mu\text{H} = 10^{-6}\text{ H}$).
> - **Tính chất cản trở:** Cuộn cảm có $L$ lớn chống lại sự thay đổi **đột ngột** của dòng điện (làm đèn mắc nối tiếp với cuộn cảm sáng chậm hơn khi đóng mạch và lóe sáng hoặc gây tia lửa điện khi ngắt mạch).

---
[⬅ Quay lại danh mục chương](./README.md)
