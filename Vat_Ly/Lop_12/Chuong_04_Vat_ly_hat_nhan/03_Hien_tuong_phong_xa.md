# 📌 Chủ Đề: Hiện Tượng Phóng Xạ Và Định Luật Phóng Xạ

> **Chương trình:** Vật Lí 12 (GDPT 2018)  
> **Chương IV: Vật Lí Hạt Nhân**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nêu được bản chất tự phát, ngẫu nhiên của hiện tượng phóng xạ và nhận biết các loại tia phóng xạ $\alpha$, $\beta^-$, $\beta^+$, $\gamma$ qua bản chất, tính chất đâm xuyên và khả năng ion hóa.
- Viết được phương trình phân rã cho các loại phóng xạ $\alpha$, $\beta^-$, $\beta^+$ và $\gamma$.
- Trình bày được định nghĩa chu kì bán rã $T$, hằng số phóng xạ $\lambda$, độ phóng xạ $H$ (đơn vị $\text{Bq}$) và định luật phóng xạ.
- Vận dụng định luật phóng xạ để tính số hạt còn lại, số hạt bị phân rã, độ phóng xạ và xác định tuổi của mẫu vật.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Hiện Tượng Phóng Xạ Và Bản Chất
- **Định nghĩa:** Hiện tượng phóng xạ là hiện tượng một hạt nhân không bền vững tự phát phân rã, phát ra các tia phóng xạ và biến đổi thành hạt nhân khác.
- **Đặc điểm cơ bản:**
  - Có bản chất là một quá trình biến đổi hạt nhân.
  - Có tính **tự phát** và **ngẫu nhiên**: không chịu sự chi phối của các tác động vật lí hay hóa học bên ngoài như nhiệt độ, áp suất, từ trường...

### 2. Các Tia Phóng Xạ

| Loại tia | Bản chất hạt | Phương trình tổng quát | Khả năng ion hóa & Đâm xuyên | Lệch trong điện, từ trường |
| :--- | :--- | :--- | :--- | :--- |
| **Tia $\alpha$** | Dòng hạt nhân $^4_2\text{He}$ | $^A_Z X \to ^{A-4}_{Z-2}Y + ^4_2\text{He}$ | Ion hóa rất mạnh; đâm xuyên yếu (bị tờ giấy dày vài mm hoặc lớp không khí vài cm chặn lại) | Lệch về bản âm tụ điện |
| **Tia $\beta^-$** | Dòng electron $^0_{-1}e$ | $^A_Z X \to ^A_{Z+1}Y + ^0_{-1}e + \bar{\nu}_e$ | Ion hóa yếu hơn $\alpha$; đâm xuyên mạnh hơn $\alpha$ (qua được lá nhôm dày vài mm) | Lệch mạnh về bản dương tụ điện |
| **Tia $\beta^+$** | Dòng positron $^0_{+1}e$ | $^A_Z X \to ^A_{Z-1}Y + ^0_{+1}e + \nu_e$ | Ion hóa và đâm xuyên tương tự tia $\beta^-$ | Lệch mạnh về bản âm tụ điện |
| **Tia $\gamma$** | Sóng điện từ bước sóng rất ngắn ($\lambda < 10^{-11}\ \text{m}$) | $^A_Z X^* \to ^A_Z X + \gamma$ | Ion hóa yếu nhất; đâm xuyên rất mạnh (qua được vài cm chì hoặc lớp bê tông dày) | **Không bị lệch** vì không mang điện |

### 3. Định Luật Phóng Xạ Và Độ Phóng Xạ
- **Chu kì bán rã ($T$):** Là khoảng thời gian để một nửa số hạt nhân của một mẫu chất phóng xạ phân rã thành hạt nhân khác.
- **Định luật phóng xạ:** Trong quá trình phân rã, số hạt nhân chất phóng xạ còn lại giảm theo quy luật hàm số mũ theo thời gian.
- **Độ phóng xạ ($H$):** Là đại lượng đặc trưng cho tính phóng xạ mạnh hay yếu của một lượng chất phóng xạ, được đo bằng số phân rã xảy ra trong một giây. Đơn vị SI của độ phóng xạ là **Becquerel ($\text{Bq}$)**: $1\ \text{Bq} = 1\ \text{phân rã/s}$. Trong thực tế còn dùng đơn vị Curie ($\text{Ci}$): $1\ \text{Ci} = 3{,}7 \cdot 10^{10}\ \text{Bq}$.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Đại lượng | Công thức | Ý nghĩa & Đơn vị |
| :--- | :--- | :--- |
| **Hằng số phóng xạ** | $$\lambda = \frac{\ln 2}{T} \approx \frac{0{,}693}{T}$$ | $T$: chu kì bán rã ($\text{s}$); $\lambda$ ($\text{s}^{-1}$) |
| **Số hạt còn lại sau thời gian $t$** | $$N(t) = N_0 e^{-\lambda t} = N_0 \cdot 2^{-t/T}$$ | $N_0$: số hạt ban đầu |
| **Khối lượng còn lại** | $$m(t) = m_0 e^{-\lambda t} = m_0 \cdot 2^{-t/T}$$ | $m_0$: khối lượng ban đầu |
| **Số hạt đã phân rã** | $$\Delta N = N_0 - N(t) = N_0\left(1 - 2^{-t/T}\right)$$ | Nếu hạt nhân con bền: $N_{\text{con}} = \Delta N$ |
| **Khối lượng hạt nhân con tạo thành** | $$m_{\text{con}} = m_0 \frac{A_{\text{con}}}{A_{\text{mẹ}}} \left(1 - 2^{-t/T}\right)$$ | $A_{\text{con}}, A_{\text{mẹ}}$: số khối hạt con, hạt mẹ |
| **Độ phóng xạ tại thời điểm $t$** | $$H(t) = \lambda N(t) = H_0 e^{-\lambda t} = H_0 \cdot 2^{-t/T}$$ | $H_0 = \lambda N_0$ ($\text{Bq}$) |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Hiện tượng phóng xạ (Tự phát, ngẫu nhiên)"] --> B["Các tia phóng xạ"]
    A --> C["Định luật phóng xạ"]
    B --> B1["Tia alpha (He-4): Z giảm 2, A giảm 4"]
    B --> B2["Tia beta- (e-): Z tăng 1, A không đổi"]
    B --> B3["Tia beta+ (e+): Z giảm 1, A không đổi"]
    B --> B4["Tia gamma (photon): Z, A không đổi"]
    C --> C1["Chu kì bán rã T và lambda = ln2 / T"]
    C --> C2["N = N0 . 2^(-t/T) và H = lambda . N"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="10" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <!-- Left: Deflection in Electric Field -->
  <text x="130" y="25" fill="#f8fafc" font-size="13" font-weight="bold" text-anchor="middle">Sự Lệch Trong Điện Trường</text>
  <rect x="35" y="45" width="190" height="12" fill="#ef4444" rx="2"/>
  <text x="130" y="55" fill="#fff" font-size="10" font-weight="bold" text-anchor="middle">+ + + Bản dương + + +</text>
  <rect x="35" y="235" width="190" height="12" fill="#38bdf8" rx="2"/>
  <text x="130" y="245" fill="#0f172a" font-size="10" font-weight="bold" text-anchor="middle">- - - Bản âm - - -</text>
  <!-- Source -->
  <rect x="20" y="135" width="24" height="24" fill="#64748b" rx="3"/>
  <text x="32" y="151" fill="#fff" font-size="10" text-anchor="middle">Nguồn</text>
  <!-- Gamma -->
  <line x1="44" y1="147" x2="230" y2="147" stroke="#22c55e" stroke-width="2.5" stroke-dasharray="5,3"/>
  <text x="235" y="151" fill="#22c55e" font-size="11">gamma</text>
  <!-- Beta- -->
  <path d="M 44 147 Q 130 140 190 65" fill="none" stroke="#38bdf8" stroke-width="2.5"/>
  <text x="195" y="75" fill="#38bdf8" font-size="11">beta-</text>
  <!-- Alpha -->
  <path d="M 44 147 Q 140 155 215 225" fill="none" stroke="#f59e0b" stroke-width="3"/>
  <text x="218" y="220" fill="#f59e0b" font-size="11">alpha</text>
  <!-- Divider -->
  <line x1="275" y1="20" x2="275" y2="260" stroke="#334155" stroke-width="1.5"/>
  <!-- Right: Decay Curve -->
  <text x="408" y="25" fill="#f8fafc" font-size="13" font-weight="bold" text-anchor="middle">Đồ Thị Phân Rã N(t)</text>
  <line x1="305" y1="230" x2="515" y2="230" stroke="#94a3b8" stroke-width="1.5"/>
  <line x1="305" y1="230" x2="305" y2="45" stroke="#94a3b8" stroke-width="1.5"/>
  <text x="518" y="234" fill="#cbd5e1" font-size="11">t</text>
  <text x="312" y="52" fill="#cbd5e1" font-size="11">N</text>
  <!-- Exponential points: (0, N0)=305,65; (T, N0/2)=365,147.5; (2T, N0/4)=425,188.75; (3T, N0/8)=485,209.4 -->
  <path d="M 305 65 Q 335 118 365 148 T 425 189 T 485 209 L 505 216" fill="none" stroke="#38bdf8" stroke-width="3"/>
  <circle cx="305" cy="65" r="3.5" fill="#f59e0b"/>
  <circle cx="365" cy="148" r="3.5" fill="#f59e0b"/>
  <circle cx="425" cy="189" r="3.5" fill="#f59e0b"/>
  <circle cx="485" cy="209" r="3.5" fill="#f59e0b"/>
  <!-- Dashed guides -->
  <line x1="365" y1="148" x2="365" y2="230" stroke="#475569" stroke-dasharray="3,3"/>
  <line x1="305" y1="148" x2="365" y2="148" stroke="#475569" stroke-dasharray="3,3"/>
  <line x1="425" y1="189" x2="425" y2="230" stroke="#475569" stroke-dasharray="3,3"/>
  <line x1="305" y1="189" x2="425" y2="189" stroke="#475569" stroke-dasharray="3,3"/>
  <line x1="485" y1="209" x2="485" y2="230" stroke="#475569" stroke-dasharray="3,3"/>
  <!-- Labels -->
  <text x="300" y="69" fill="#cbd5e1" font-size="10" text-anchor="end">N0</text>
  <text x="300" y="151" fill="#cbd5e1" font-size="10" text-anchor="end">N0/2</text>
  <text x="300" y="192" fill="#cbd5e1" font-size="10" text-anchor="end">N0/4</text>
  <text x="365" y="245" fill="#cbd5e1" font-size="10" text-anchor="middle">T</text>
  <text x="425" y="245" fill="#cbd5e1" font-size="10" text-anchor="middle">2T</text>
  <text x="485" y="245" fill="#cbd5e1" font-size="10" text-anchor="middle">3T</text>
</svg>
<br><em>Hình 1: Sự lệch các tia phóng xạ trong điện trường và đường cong phân rã phóng xạ.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính Số Hạt, Khối Lượng Và Độ Phóng Xạ Theo Thời Gian
- **Phương pháp:**
  1. Đưa $t$ và $T$ về **cùng đơn vị** khi tính $2^{-t/T}$; riêng khi tính $\lambda = \frac{\ln 2}{T}$ để tìm độ phóng xạ $H$ theo $\text{Bq}$, bắt buộc đổi $T$ sang **giây ($\text{s}$)**.
  2. Tính số hạt ban đầu $N_0 = \frac{m_0}{M} N_A$ rồi áp dụng $N(t) = N_0 \cdot 2^{-t/T}$ hoặc $H(t) = \lambda N(t)$.

### Dạng 2: Bài Toán Tỉ Lệ Hạt Nhân Con / Hạt Nhân Mẹ (Định Tuổi Cổ Vật)
- **Phương pháp:**
  1. Nếu ban đầu mẫu nguyên chất chỉ có chất mẹ, số hạt nhân con sinh ra bằng số hạt nhân mẹ đã phân rã: $N_{\text{con}} = \Delta N = N_0(1 - 2^{-t/T})$.
  2. Lập tỉ số số hạt: $\frac{N_{\text{con}}}{N_{\text{mẹ}}} = 2^{t/T} - 1$.
  3. Lập tỉ số khối lượng: $\frac{m_{\text{con}}}{m_{\text{mẹ}}} = \frac{A_{\text{con}}}{A_{\text{mẹ}}}\left(2^{t/T} - 1\right)$. Từ đó dùng logarit cơ số $2$ để tìm $t$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Đồng vị phóng xạ $^{131}_{53}\text{I}$ dùng trong y học có chu kì bán rã $T = 8\ \text{ngày}$ và phóng xạ $\beta^-$ biến thành hạt nhân Xenon ($\text{Xe}$).  
a) Viết phương trình phân rã của $^{131}_{53}\text{I}$.  
b) Ban đầu có $m_0 = 20\ \text{g}$ chất phóng xạ $^{131}_{53}\text{I}$. Tính độ phóng xạ ban đầu $H_0$ (theo $\text{Bq}$) và khối lượng $^{131}_{53}\text{I}$ còn lại sau $t = 24\ \text{ngày}$. Cho $N_A = 6{,}022 \cdot 10^{23}\ \text{mol}^{-1}$, khối lượng mol $M_{\text{I}} = 131\ \text{g/mol}$.

**Lời giải:**
- a) Phương trình phân rã $\beta^-$:
  $$^{131}_{53}\text{I} \to ^{131}_{54}\text{Xe} + ^0_{-1}e + \bar{\nu}_e$$
- b) Số hạt nhân $^{131}_{53}\text{I}$ ban đầu:
  $$N_0 = \frac{m_0}{M_{\text{I}}} N_A = \frac{20}{131} \cdot 6{,}022 \cdot 10^{23} \approx 9{,}194 \cdot 10^{22}\ \text{hạt}$$
  Hằng số phóng xạ (đổi $T = 8\ \text{ngày} = 8 \cdot 86\,400 = 691\,200\ \text{s}$):
  $$\lambda = \frac{\ln 2}{T} = \frac{\ln 2}{691\,200} \approx 1{,}003 \cdot 10^{-6}\ \text{s}^{-1}$$
  Độ phóng xạ ban đầu:
  $$H_0 = \lambda N_0 = 1{,}003 \cdot 10^{-6} \cdot 9{,}194 \cdot 10^{22} \approx 9{,}22 \cdot 10^{16}\ \text{Bq}$$
  Khối lượng $^{131}_{53}\text{I}$ còn lại sau $t = 24\ \text{ngày}$:
  $$m = m_0 \cdot 2^{-t/T} = 20 \cdot 2^{-24/8} = 20 \cdot 2^{-3} = 2{,}5\ \text{g}$$

### Ví dụ 2 (Vận dụng)
Hạt nhân $^{210}_{84}\text{Po}$ phóng xạ $\alpha$ với chu kì bán rã $T = 138\ \text{ngày}$, tạo thành hạt nhân chì $^{206}_{82}\text{Pb}$ bền. Ban đầu mẫu chất chỉ chứa $^{210}_{84}\text{Po}$ nguyên chất. Sau khoảng thời gian $t$, tỉ số giữa khối lượng chì tạo thành và khối lượng polonium còn lại trong mẫu là $0{,}6$. Tính thời gian $t$.

**Lời giải:**
- Ta có $N_{\text{Pb}} = \Delta N = N_0\left(1 - 2^{-t/T}\right)$ và $N_{\text{Po}} = N_0 \cdot 2^{-t/T}$, suy ra:
  $$\frac{N_{\text{Pb}}}{N_{\text{Po}}} = 2^{t/T} - 1$$
- Tỉ số khối lượng giữa chì tạo thành và polonium còn lại:
  $$\frac{m_{\text{Pb}}}{m_{\text{Po}}} = \frac{N_{\text{Pb}} \cdot A_{\text{Pb}}}{N_{\text{Po}} \cdot A_{\text{Po}}} = \frac{206}{210}\left(2^{t/T} - 1\right) = 0{,}6$$
- Suy ra:
  $$2^{t/T} - 1 = 0{,}6 \cdot \frac{210}{206} = \frac{63}{103} \implies 2^{t/T} = \frac{166}{103} \approx 1{,}61165$$
- Lấy logarit cơ số $2$ hai vế:
  $$\frac{t}{T} = \log_2\left(\frac{166}{103}\right) \approx 0{,}6885 \implies t = 138 \cdot 0{,}6885 \approx 95{,}0\ \text{ngày}$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Ghi nhớ cốt lõi về phóng xạ:**
> - **Vị trí sau phân rã:** $\alpha$ (lùi 2 ô), $\beta^-$ (tiến 1 ô), $\beta^+$ (lùi 1 ô), $\gamma$ (không đổi vị trí, chỉ giảm năng lượng kích thích).
> - **Mẹo tính độ phóng xạ:** Đừng quên đổi $T$ sang **giây** khi tính $\lambda = \frac{\ln 2}{T}$ để $H = \lambda N$ ra đơn vị $\text{Bq}$!
> - **Công thức tỉ số nhanh:** $\frac{\Delta N}{N} = 2^{t/T} - 1$; $\frac{m_{\text{con}}}{m_{\text{mẹ}}} = \frac{A_{\text{con}}}{A_{\text{mẹ}}}\left(2^{t/T} - 1\right)$.

---
[⬅ Quay lại danh mục chương](./README.md)
