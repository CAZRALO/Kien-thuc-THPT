# 📌 Chủ Đề: Phương Trình Trạng Thái Khí Lí Tưởng

> **Chương trình:** Vật Lí 12 (GDPT 2018)  
> **Chương II: Khí Lí Tưởng**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Thiết lập và viết được **phương trình trạng thái của khí lí tưởng** cho một khối lượng khí xác định khi cả ba thông số $p, V, T$ cùng thay đổi.
- Viết và hiểu rõ ý nghĩa các đại lượng trong **phương trình Clapeyron (Clapeyron – Mendeleev)**: $pV = nRT = \frac{m}{M}RT$.
- Vận dụng thành thạo hai phương trình trên để giải các bài toán biến đổi trạng thái tổng quát, tính khối lượng, số mol và khối lượng riêng chất khí.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Phương trình trạng thái của khí lí tưởng
Khi một khối lượng khí lí tưởng xác định chuyển từ trạng thái (1) có $(p_1, V_1, T_1)$ sang trạng thái (2) có $(p_2, V_2, T_2)$ qua một quá trình bất kì, ta có thể tưởng tượng quá trình chuyển qua một trạng thái trung gian (1') bằng hai đẳng quá trình liên tiếp (ví dụ: đẳng nhiệt rồi đẳng tích):
- Từ (1) $\to$ (1') đẳng nhiệt ($T_1$): $p_1 V_1 = p' V_2 \implies p' = \frac{p_1 V_1}{V_2}$.
- Từ (1') $\to$ (2) đẳng tích ($V_2$): $\frac{p'}{T_1} = \frac{p_2}{T_2}$.
- Thay $p'$ vào ta thu được **phương trình trạng thái khí lí tưởng**:
  $$\frac{p_1 V_1}{T_1} = \frac{p_2 V_2}{T_2} \quad \text{hay} \quad \frac{pV}{T} = \text{const}$$

### 2. Phương trình Clapeyron (Clapeyron – Mendeleev)
Xét $1\ \text{mol}$ khí lí tưởng ở điều kiện chuẩn ($p_0 = 1{,}013 \times 10^5\ \text{Pa}$, $T_0 = 273{,}15\ \text{K}$, thể tích $V_0 = 22{,}4\ \text{lít} = 22{,}4 \times 10^{-3}\ \text{m}^3$), thương số $\frac{p_0 V_0}{T_0}$ có giá trị bằng hằng số khí lí tưởng $R \approx 8{,}31\ \text{J/(mol}\cdot\text{K)}$.
Với $n\ \text{mol}$ khí lí tưởng ($n = \frac{m}{M}$), thể tích tỉ lệ thuận với số mol ở cùng $p, T$, do đó:
$$pV = nRT = \frac{m}{M}RT$$

### 3. Hệ quả về khối lượng riêng của chất khí
Từ $pV = \frac{m}{M}RT$, chia hai vế cho $V$ và sử dụng $\rho = \frac{m}{V}$, ta suy ra mối liên hệ giữa khối lượng riêng với áp suất và nhiệt độ:
$$\rho = \frac{pM}{RT}$$

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Tên phương trình / Đại lượng | Công thức chuẩn | Kí hiệu & Đơn vị (SI) |
| :--- | :---: | :--- |
| **Phương trình trạng thái** | $\dfrac{p_1 V_1}{T_1} = \dfrac{p_2 V_2}{T_2}$ | $p_1, p_2$ cùng đơn vị; $V_1, V_2$ cùng đơn vị; $T_1, T_2$ đơn vị $\text{K}$ |
| **Phương trình Clapeyron** | $pV = nRT = \dfrac{m}{M}RT$ | $p$ ($\text{Pa}$); $V$ ($\text{m}^3$); $n$ ($\text{mol}$); $T$ ($\text{K}$); $m$ ($\text{kg}$ hoặc $\text{g}$ đồng bộ $M$) |
| **Hằng số khí lí tưởng** | $R = 8{,}31\ \text{J/(mol}\cdot\text{K)}$ | Dùng khi $p$ ($\text{Pa}$), $V$ ($\text{m}^3$), $T$ ($\text{K}$), $n$ ($\text{mol}$) |
| **Khối lượng riêng chất khí** | $\rho = \dfrac{pM}{RT}$ | $\rho$ ($\text{kg/m}^3$); $M$ ($\text{kg/mol}$); $p$ ($\text{Pa}$) |
| **Định luật Dalton (hỗn hợp khí)** | $p = p_1 + p_2 + \dots = (n_1 + n_2 + \dots)\dfrac{RT}{V}$ | $p_i$: áp suất riêng phần của từng khí thành phần |

$$pV = nRT = \frac{m}{M}RT, \qquad \frac{p_1 V_1}{T_1} = \frac{p_2 V_2}{T_2}$$

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Bài toán trạng thái khí lí tưởng"] --> B{"Số mol n có đổi không?"}
    B -- "n không đổi (khối khí kín)" --> C["Dùng p1.V1 / T1 = p2.V2 / T2"]
    B -- "Cần tìm m, n, M hoặc có khí vào/ra" --> D["Dùng Clapeyron: p.V = n.R.T = (m/M).R.T"]
    C --> E["Lưu ý: T tính bằng K; p, V cùng đơn vị 2 vế"]
    D --> F["Lưu ý: Đổi bắt buộc p (Pa), V (m3), T (K) khi dùng R = 8,31"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="26" text-anchor="middle" fill="#38bdf8" font-size="14" font-weight="bold" font-family="Arial, sans-serif">Thiết Lập Phương Trình Trạng Thái (1) -&gt; (1') -&gt; (2)</text>
  <!-- Trục tọa độ (p, V) -->
  <line x1="55" y1="230" x2="310" y2="230" stroke="#94a3b8" stroke-width="2"/>
  <line x1="55" y1="230" x2="55" y2="50" stroke="#94a3b8" stroke-width="2"/>
  <polygon points="310,230 302,226 302,234" fill="#94a3b8"/>
  <polygon points="55,50 51,58 59,58" fill="#94a3b8"/>
  <text x="304" y="247" fill="#cbd5e1" font-size="12" font-family="Arial, sans-serif">V</text>
  <text x="38" y="60" fill="#cbd5e1" font-size="12" font-family="Arial, sans-serif">p</text>
  <!-- Đường nét đứt gióng tọa độ -->
  <line x1="125" y1="230" x2="125" y2="95" stroke="#475569" stroke-width="1.2" stroke-dasharray="4,4"/>
  <line x1="255" y1="230" x2="255" y2="175" stroke="#475569" stroke-width="1.2" stroke-dasharray="4,4"/>
  <line x1="55" y1="175" x2="255" y2="175" stroke="#475569" stroke-width="1.2" stroke-dasharray="4,4"/>
  <line x1="55" y1="130" x2="125" y2="130" stroke="#475569" stroke-width="1.2" stroke-dasharray="4,4"/>
  <line x1="55" y1="95" x2="125" y2="95" stroke="#475569" stroke-width="1.2" stroke-dasharray="4,4"/>
  <text x="125" y="246" text-anchor="middle" fill="#cbd5e1" font-size="11" font-family="Arial, sans-serif">V₂</text>
  <text x="255" y="246" text-anchor="middle" fill="#cbd5e1" font-size="11" font-family="Arial, sans-serif">V₁</text>
  <text x="40" y="179" text-anchor="middle" fill="#cbd5e1" font-size="11" font-family="Arial, sans-serif">p₁</text>
  <text x="40" y="134" text-anchor="middle" fill="#cbd5e1" font-size="11" font-family="Arial, sans-serif">p'</text>
  <text x="40" y="99" text-anchor="middle" fill="#cbd5e1" font-size="11" font-family="Arial, sans-serif">p₂</text>
  <!-- Quá trình (1) -> (1') đẳng nhiệt T1 -->
  <path d="M 255 175 Q 190 160 125 130" fill="none" stroke="#22c55e" stroke-width="2.5"/>
  <polygon points="125,130 134,130 131,138" fill="#22c55e"/>
  <!-- Quá trình (1') -> (2) đẳng tích V2 -->
  <line x1="125" y1="130" x2="125" y2="95" stroke="#f59e0b" stroke-width="2.5"/>
  <polygon points="125,95 121,103 129,103" fill="#f59e0b"/>
  <!-- Quá trình thực (1) -> (2) -->
  <line x1="255" y1="175" x2="125" y2="95" stroke="#38bdf8" stroke-width="2" stroke-dasharray="5,3"/>
  <!-- Điểm trạng thái -->
  <circle cx="255" cy="175" r="5" fill="#38bdf8"/>
  <text x="264" y="172" fill="#38bdf8" font-size="11" font-weight="bold" font-family="Arial, sans-serif">(1)</text>
  <circle cx="125" cy="130" r="5" fill="#22c55e"/>
  <text x="134" y="135" fill="#22c55e" font-size="11" font-weight="bold" font-family="Arial, sans-serif">(1')</text>
  <circle cx="125" cy="95" r="5" fill="#ef4444"/>
  <text x="134" y="92" fill="#ef4444" font-size="11" font-weight="bold" font-family="Arial, sans-serif">(2)</text>
  <!-- Hộp giải thích bên phải -->
  <rect x="330" y="55" width="188" height="175" rx="8" fill="#1e293b" stroke="#334155" stroke-width="1.5"/>
  <text x="424" y="78" text-anchor="middle" fill="#f59e0b" font-size="12" font-weight="bold" font-family="Arial, sans-serif">Hai bước trung gian</text>
  <text x="342" y="102" fill="#22c55e" font-size="11" font-family="Arial, sans-serif">(1) -&gt; (1'): Đẳng nhiệt T₁</text>
  <text x="342" y="120" fill="#cbd5e1" font-size="11" font-family="Arial, sans-serif">p₁.V₁ = p'.V₂</text>
  <text x="342" y="148" fill="#f59e0b" font-size="11" font-family="Arial, sans-serif">(1') -&gt; (2): Đẳng tích V₂</text>
  <text x="342" y="166" fill="#cbd5e1" font-size="11" font-family="Arial, sans-serif">p'/T₁ = p₂/T₂</text>
  <text x="342" y="196" fill="#38bdf8" font-size="11" font-weight="bold" font-family="Arial, sans-serif">Kết hợp: pV / T = const</text>
  <text x="342" y="216" fill="#e2e8f0" font-size="11" font-family="Arial, sans-serif">Tổng quát: pV = nRT</text>
</svg>
<br><em>Hình 3: Sơ đồ chứng minh phương trình trạng thái từ trạng thái (1) sang trạng thái (2).</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Biến đổi trạng thái của một lượng khí kín xác định
- **Phương pháp:**
  1. Kiểm tra khối lượng khí không đổi ($m = \text{const}, n = \text{const}$).
  2. Tóm tắt $(p_1, V_1, T_1)$ và $(p_2, V_2, T_2)$, đổi $T(\text{K}) = t(^\circ\text{C}) + 273{,}15$.
  3. Áp dụng $\frac{p_1 V_1}{T_1} = \frac{p_2 V_2}{T_2}$ để rút ra ẩn cần tìm.

### Dạng 2: Tìm khối lượng, số mol, khối lượng riêng hoặc bài toán bơm/xả khí
- **Phương pháp:**
  1. Đổi toàn bộ đại lượng về **đơn vị chuẩn SI**: $p$ ($\text{Pa}$), $V$ ($\text{m}^3$), $T$ ($\text{K}$).
  2. Áp dụng phương trình Clapeyron $pV = nRT = \frac{m}{M}RT$ để tính số mol khí ở từng trạng thái.
  3. Nếu có bơm thêm hoặc xả bớt khí, dùng bảo toàn số mol: $n_{\text{sau}} = n_{\text{đầu}} \pm \Delta n$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Một khối khí lí tưởng có áp suất $p_1 = 1{,}0 \times 10^5\ \text{Pa}$, thể tích $V_1 = 6{,}0\ \text{lít}$ ở nhiệt độ $t_1 = 26{,}85^\circ\text{C}$. Sau khi nén và đun nóng, khí chuyển sang trạng thái có thể tích $V_2 = 3{,}0\ \text{lít}$ và nhiệt độ $t_2 = 176{,}85^\circ\text{C}$. Tính áp suất $p_2$ của khối khí ở trạng thái sau.

**Lời giải:**
- Đổi nhiệt độ sang thang Kelvin:
  $$T_1 = 26{,}85 + 273{,}15 = 300\ \text{K}, \qquad T_2 = 176{,}85 + 273{,}15 = 450\ \text{K}$$
- Áp dụng phương trình trạng thái của khối khí xác định:
  $$\frac{p_1 V_1}{T_1} = \frac{p_2 V_2}{T_2} \implies p_2 = p_1 \cdot \frac{V_1}{V_2} \cdot \frac{T_2}{T_1}$$
- Thay số:
  $$p_2 = 1{,}0 \times 10^5 \times \frac{6{,}0}{3{,}0} \times \frac{450}{300} = 3{,}0 \times 10^5\ (\text{Pa})$$

### Ví dụ 2 (Vận dụng)
Một bình thép dung tích $V = 30\ \text{lít}$ chứa khí oxygen ($\text{O}_2$, $M = 32\ \text{g/mol}$) ở nhiệt độ $T = 300\ \text{K}$ và áp suất $p = 8{,}31 \times 10^5\ \text{Pa}$. Tính số mol và khối lượng khí oxygen chứa trong bình. Lấy $R = 8{,}31\ \text{J/(mol}\cdot\text{K)}$.

**Lời giải:**
- Đổi thể tích sang đơn vị SI: $V = 30\ \text{lít} = 30 \times 10^{-3}\ \text{m}^3 = 0{,}03\ \text{m}^3$.
- Áp dụng phương trình Clapeyron $pV = nRT$:
  $$n = \frac{pV}{RT} = \frac{8{,}31 \times 10^5 \times 0{,}03}{8{,}31 \times 300} = 10\ (\text{mol})$$
- Khối lượng khí oxygen trong bình là:
  $$m = nM = 10 \times 32 = 320\ (\text{g}) = 0{,}32\ (\text{kg})$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Ghi nhớ cốt lõi & quy đổi đơn vị:**
> - **Khi dùng $R = 8{,}31\ \text{J/(mol}\cdot\text{K)}$**, BẮT BUỘC đổi: $p \to \text{Pa}$, $V \to \text{m}^3$, $T \to \text{K}$.
> - **Các đơn vị áp suất hay gặp:** $1\ \text{atm} = 1{,}013 \times 10^5\ \text{Pa}$; $1\ \text{bar} = 10^5\ \text{Pa}$; $760\ \text{mmHg} = 1\ \text{atm}$.
> - **Khi dùng $\frac{p_1 V_1}{T_1} = \frac{p_2 V_2}{T_2}$**, chỉ cần $p_1, p_2$ cùng đơn vị và $V_1, V_2$ cùng đơn vị; riêng $T_1, T_2$ **luôn phải tính theo Kelvin ($\text{K}$)**.
> - Nếu $\frac{pV}{T}$ không đổi với cùng một bình khí mà số mol $n$ thay đổi thì phải dùng $\frac{p_1 V_1}{n_1 T_1} = \frac{p_2 V_2}{n_2 T_2}$.

---
[⬅ Quay lại danh mục chương](./README.md)
