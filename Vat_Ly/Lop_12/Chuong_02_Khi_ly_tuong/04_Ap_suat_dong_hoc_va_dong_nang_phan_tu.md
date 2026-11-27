# 📌 Chủ Đề: Áp Suất Chất Khí Theo Mô Hình Động Học Phân Tử & Động Năng Phân Tử

> **Chương trình:** Vật Lí 12 (GDPT 2018)  
> **Chương II: Khí Lí Tưởng**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Giải thích được cơ chế gây áp suất chất khí và thiết lập/vận dụng được công thức áp suất động học: $p = \frac{1}{3}\mu m_0 \overline{v^2} = \frac{1}{3}\rho \overline{v^2}$.
- Trình bày được biểu thức **động năng tịnh tiến trung bình của phân tử khí lí tưởng**: $\overline{E_{\text{đ}}} = \frac{3}{2}kT$ và ý nghĩa vật lí của nhiệt độ tuyệt đối.
- Liên hệ được các đại lượng vi mô ($m_0, \overline{v^2}, \overline{E_{\text{đ}}}, \mu$) với các thông số vĩ mô ($p, V, T, \rho$).

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Áp suất chất khí theo mô hình động học phân tử
Xét khối khí lí tưởng chứa $N$ phân tử (mỗi phân tử có khối lượng $m_0$) trong bình lập phương thể tích $V$, chuyển động hỗn loạn đẳng hướng theo mọi phương ($v_x^2 + v_y^2 + v_z^2 = v^2$, suy ra $\overline{v_x^2} = \overline{v_y^2} = \overline{v_z^2} = \frac{1}{3}\overline{v^2}$).
- Mỗi va chạm đàn hồi vuông góc vào thành bình làm động lượng phân tử biến thiên một lượng $\Delta p_x = 2m_0 v_x$.
- Tổng hợp lực va chạm trung bình của các phân tử lên diện tích thành bình, ta thu được **công thức áp suất chất khí**:
  $$p = \frac{1}{3}\mu m_0 \overline{v^2} = \frac{1}{3}\rho \overline{v^2} = \frac{2}{3}\mu \overline{E_{\text{đ}}}$$
  trong đó $\mu = \frac{N}{V}$ là mật độ phân tử, $\rho = \mu m_0$ là khối lượng riêng chất khí, $\overline{v^2}$ là trung bình của bình phương tốc độ phân tử và $\overline{E_{\text{đ}}} = \frac{1}{2}m_0 \overline{v^2}$ là động năng tịnh tiến trung bình của một phân tử.

### 2. Động năng trung bình của phân tử và ý nghĩa của nhiệt độ tuyệt đối
So sánh phương trình áp suất động học $pV = \frac{2}{3}N \overline{E_{\text{đ}}}$ với phương trình Clapeyron $pV = nRT = \frac{N}{N_{\text{A}}}RT$, đặt **hằng số Boltzmann** $k = \frac{R}{N_{\text{A}}} \approx 1{,}38 \times 10^{-23}\ \text{J/K}$, ta rút ra:
$$\overline{E_{\text{đ}}} = \frac{3}{2}kT$$
- **Kết luận quan trọng:** Động năng tịnh tiến trung bình của phân tử khí lí tưởng **chỉ phụ thuộc vào nhiệt độ tuyệt đối $T$**, không phụ thuộc vào bản chất khí hay áp suất, thể tích. Nhiệt độ tuyệt đối là thước đo trực tiếp động năng tịnh tiến trung bình của các phân tử khí.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Đại lượng / Nội dung | Công thức chuẩn | Kí hiệu & Đơn vị (SI) |
| :--- | :---: | :--- |
| **Áp suất chất khí (theo $\mu, m_0$)** | $p = \dfrac{1}{3}\mu m_0 \overline{v^2} = \dfrac{2}{3}\mu \overline{E_{\text{đ}}}$ | $p$ ($\text{Pa}$); $\mu = \frac{N}{V}$ ($\text{m}^{-3}$); $m_0$ ($\text{kg}$); $\overline{v^2}$ ($\text{m}^2/\text{s}^2$) |
| **Áp suất chất khí (theo $\rho$)** | $p = \dfrac{1}{3}\rho \overline{v^2}$ | $\rho$: khối lượng riêng ($\text{kg/m}^3$) |
| **Động năng trung bình phân tử** | $\overline{E_{\text{đ}}} = \dfrac{1}{2}m_0 \overline{v^2} = \dfrac{3}{2}kT$ | $\overline{E_{\text{đ}}}$ ($\text{J}$); $k = 1{,}38 \times 10^{-23}\ \text{J/K}$; $T$ ($\text{K}$) |
| **Phương trình khí theo $\mu, k$** | $p = \mu k T \iff pV = N k T$ | $N$: tổng số phân tử khí |
| **Căn quân phương tốc độ** | $v_{\text{rms}} = \sqrt{\overline{v^2}} = \sqrt{\dfrac{3kT}{m_0}} = \sqrt{\dfrac{3RT}{M}}$ | $v_{\text{rms}}$ ($\text{m/s}$); $M$ ($\text{kg/mol}$); $R = 8{,}31\ \text{J/(mol}\cdot\text{K)}$ |

$$p = \frac{1}{3}\rho \overline{v^2} = \frac{2}{3}\mu \overline{E_{\text{đ}}}, \qquad \overline{E_{\text{đ}}} = \frac{3}{2}kT, \qquad v_{\text{rms}} = \sqrt{\frac{3RT}{M}}$$

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart LR
    A["Mô hình vi mô"] --> B["Mật độ phân tử mu = N/V"]
    A --> C["Bình phương tốc độ TB v^2"]
    B --> D["Áp suất p = 1/3 . mu . m0 . v^2"]
    C --> D
    C --> E["Động năng TB E_d = 1/2 . m0 . v^2"]
    E --> F["Nhiệt độ tuyệt đối T: E_d = 3/2 . k . T"]
    D --> G["Liên hệ vĩ mô: p = mu . k . T"]
    F --> G
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="26" text-anchor="middle" fill="#38bdf8" font-size="14" font-weight="bold" font-family="Arial, sans-serif">Cầu Nối Vi Mô (m₀, v, E_đ) &amp; Vĩ Mô (p, ρ, T)</text>
  <!-- Khối vi mô bên trái -->
  <rect x="30" y="52" width="170" height="190" rx="10" fill="#1e293b" stroke="#22c55e" stroke-width="2"/>
  <text x="115" y="75" text-anchor="middle" fill="#22c55e" font-size="12" font-weight="bold" font-family="Arial, sans-serif">Đại lượng VI MÔ</text>
  <text x="44" y="104" fill="#e2e8f0" font-size="11" font-family="Arial, sans-serif">• Khối lượng hạt: m₀</text>
  <text x="44" y="130" fill="#e2e8f0" font-size="11" font-family="Arial, sans-serif">• Mật độ: μ = N / V</text>
  <text x="44" y="156" fill="#e2e8f0" font-size="11" font-family="Arial, sans-serif">• Tốc độ quân phương:</text>
  <text x="54" y="174" fill="#f59e0b" font-size="11" font-weight="bold" font-family="Arial, sans-serif">v_rms = √(3kT / m₀)</text>
  <text x="44" y="202" fill="#e2e8f0" font-size="11" font-family="Arial, sans-serif">• Động năng TB:</text>
  <text x="54" y="220" fill="#38bdf8" font-size="11" font-weight="bold" font-family="Arial, sans-serif">E_đ = (1/2)m₀v²</text>
  <!-- Cầu nối ở giữa -->
  <line x1="205" y1="115" x2="330" y2="115" stroke="#ef4444" stroke-width="2.5"/>
  <polygon points="330,115 322,110 322,120" fill="#ef4444"/>
  <rect x="215" y="88" width="105" height="22" rx="4" fill="#0f172a"/>
  <text x="267" y="103" text-anchor="middle" fill="#ef4444" font-size="11" font-weight="bold" font-family="Arial, sans-serif">p = (1/3)ρv²</text>
  <line x1="205" y1="192" x2="330" y2="192" stroke="#38bdf8" stroke-width="2.5"/>
  <polygon points="330,192 322,187 322,197" fill="#38bdf8"/>
  <rect x="215" y="165" width="105" height="22" rx="4" fill="#0f172a"/>
  <text x="267" y="180" text-anchor="middle" fill="#38bdf8" font-size="11" font-weight="bold" font-family="Arial, sans-serif">E_đ = (3/2)kT</text>
  <!-- Khối vĩ mô bên phải -->
  <rect x="335" y="52" width="175" height="190" rx="10" fill="#1e293b" stroke="#f59e0b" stroke-width="2"/>
  <text x="422" y="75" text-anchor="middle" fill="#f59e0b" font-size="12" font-weight="bold" font-family="Arial, sans-serif">Đại lượng VĨ MÔ</text>
  <text x="350" y="108" fill="#e2e8f0" font-size="11" font-family="Arial, sans-serif">• Áp suất: p (Pa)</text>
  <text x="350" y="134" fill="#e2e8f0" font-size="11" font-family="Arial, sans-serif">• Khối lượng riêng: ρ = μm₀</text>
  <text x="350" y="162" fill="#e2e8f0" font-size="11" font-family="Arial, sans-serif">• Nhiệt độ tuyệt đối: T (K)</text>
  <text x="350" y="194" fill="#22c55e" font-size="11" font-weight="bold" font-family="Arial, sans-serif">p = μkT  &amp;  pV = NkT</text>
  <text x="350" y="220" fill="#cbd5e1" font-size="11" font-family="Arial, sans-serif">T₁ &lt; T₂ =&gt; E_đ1 &lt; E_đ2</text>
  <text x="270" y="264" text-anchor="middle" fill="#cbd5e1" font-size="11" font-family="Arial, sans-serif">Lưu ý: Ở cùng T, mọi khí lí tưởng đều có cùng E_đ trung bình</text>
</svg>
<br><em>Hình 4: Sơ đồ liên hệ các đại lượng vi mô và vĩ mô trong thuyết động học phân tử chất khí.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính động năng trung bình và tốc độ căn quân phương của phân tử
- **Phương pháp:**
  1. Đổi nhiệt độ sang Kelvin: $T(\text{K}) = t(^\circ\text{C}) + 273{,}15$.
  2. Tính động năng trung bình bằng $\overline{E_{\text{đ}}} = \frac{3}{2}kT$.
  3. Tính căn quân phương tốc độ $v_{\text{rms}} = \sqrt{\overline{v^2}} = \sqrt{\frac{3RT}{M}}$ (chú ý đổi $M$ sang $\text{kg/mol}$!).

### Dạng 2: Liên hệ áp suất, khối lượng riêng, mật độ phân tử và nhiệt độ
- **Phương pháp:**
  1. Tùy dữ kiện đề bài cho $\rho, \overline{v^2}$ hay $\mu, \overline{E_{\text{đ}}}$, chọn đúng dạng của công thức áp suất: $p = \frac{1}{3}\rho \overline{v^2} = \frac{2}{3}\mu \overline{E_{\text{đ}}} = \mu k T$.
  2. Kiểm tra đồng bộ toàn bộ đơn vị theo hệ SI ($\text{Pa}, \text{kg/m}^3, \text{m/s}, \text{kg/mol}, \text{K}$).

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Tính động năng tịnh tiến trung bình của một phân tử khí lí tưởng ở nhiệt độ $t = 26{,}85^\circ\text{C}$. Lấy hằng số Boltzmann $k = 1{,}38 \times 10^{-23}\ \text{J/K}$.

**Lời giải:**
- Đổi nhiệt độ sang thang Kelvin:
  $$T = 26{,}85 + 273{,}15 = 300\ \text{K}$$
- Động năng tịnh tiến trung bình của phân tử khí là:
  $$\overline{E_{\text{đ}}} = \frac{3}{2}kT = \frac{3}{2} \times 1{,}38 \times 10^{-23} \times 300 = 6{,}21 \times 10^{-21}\ (\text{J})$$

### Ví dụ 2 (Vận dụng)
Một bình kín chứa khí helium ($\text{He}$, khối lượng mol $M = 4\ \text{g/mol}$) có khối lượng riêng $\rho = 0{,}16\ \text{kg/m}^3$ và căn quân phương tốc độ phân tử là $v_{\text{rms}} = \sqrt{\overline{v^2}} = 1350\ \text{m/s}$. Lấy $R = 8{,}31\ \text{J/(mol}\cdot\text{K)}$.  
a) Tính áp suất $p$ của khí helium tác dụng lên thành bình.  
b) Tính nhiệt độ tuyệt đối $T$ của khối khí.

**Lời giải:**
- a) Áp suất của khí helium lên thành bình là:
  $$p = \frac{1}{3}\rho \overline{v^2} = \frac{1}{3} \times 0{,}16 \times 1350^2 = 0{,}16 \times 607\,500 = 97\,200\ (\text{Pa}) = 9{,}72 \times 10^4\ \text{Pa}$$
- b) Đổi khối lượng mol sang đơn vị SI: $M = 4\ \text{g/mol} = 4 \times 10^{-3}\ \text{kg/mol}$.  
  Từ công thức $v_{\text{rms}} = \sqrt{\frac{3RT}{M}} \implies \overline{v^2} = \frac{3RT}{M}$, hoặc từ $p = \frac{\rho RT}{M}$, ta có:
  $$T = \frac{M \overline{v^2}}{3R} = \frac{4 \times 10^{-3} \times 1\,822\,500}{3 \times 8{,}31} = \frac{7290}{24{,}93} \approx 292{,}4\ (\text{K})$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Ghi nhớ cốt lõi & lỗi sai hay gặp:**
> - **Cùng nhiệt độ $T$**, mọi khí lí tưởng (dù $\text{H}_2$ nhẹ hay $\text{O}_2$ nặng) đều có **cùng động năng trung bình $\overline{E_{\text{đ}}} = \frac{3}{2}kT$**, nhưng khí có $M$ nhỏ hơn sẽ có tốc độ $v_{\text{rms}}$ **lớn hơn** ($v_{\text{rms}} \propto \frac{1}{\sqrt{M}}$).
> - **Lỗi sai kinh điển:** Quên đổi $M$ từ $\text{g/mol}$ sang $\text{kg/mol}$ ($1\ \text{g/mol} = 10^{-3}\ \text{kg/mol}$) khi tính $v_{\text{rms}} = \sqrt{\frac{3RT}{M}}$.
> - **Liên hệ các hằng số:** $k = \frac{R}{N_{\text{A}}} = \frac{8{,}31}{6{,}02 \times 10^{23}} \approx 1{,}38 \times 10^{-23}\ \text{J/K}$.

---
[⬅ Quay lại danh mục chương](./README.md)
