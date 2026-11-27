# 📌 Chủ Đề: Biến Dạng Cơ Của Vật Rắn – Định Luật Hooke

> **Chương trình:** Vật Lí 10 (GDPT 2018)  
> **Chương VII: Biến Dạng Vật Rắn và Áp Suất Chất Lưu**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Phân biệt được biến dạng kéo và biến dạng nén của vật rắn qua các ví dụ thực tế.
- Nêu được khái niệm biến dạng đàn hồi, biến dạng không đàn hồi (dẻo) và giới hạn đàn hồi.
- Phát biểu và viết được công thức của định luật Hooke; nêu rõ ý nghĩa và đơn vị của độ cứng $k$.
- Vận dụng định luật Hooke để giải các bài toán cân bằng của vật gắn với lò xo và phân tích đồ thị lực – độ biến dạng.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Biến Dạng Kéo Và Biến Dạng Nén
- Khi chịu tác dụng của ngoại lực, vật rắn có thể bị thay đổi hình dạng và kích thước; hiện tượng đó gọi là **biến dạng cơ**.
- **Biến dạng kéo:** Ngoại lực tác dụng dọc theo trục vật có xu hướng làm tăng chiều dài ($l > l_0$), ví dụ: dây cáp treo cầu, lò xo treo vật nặng.
- **Biến dạng nén:** Ngoại lực tác dụng dọc theo trục vật có xu hướng làm giảm chiều dài ($l < l_0$), ví dụ: cột trụ đỡ mái nhà, giảm xóc xe máy khi chở nặng.

### 2. Đặc Tính Đàn Hồi Và Giới Hạn Đàn Hồi
- **Biến dạng đàn hồi:** Vật rắn tự lấy lại hình dạng và kích thước ban đầu khi ngoại lực ngừng tác dụng.
- **Biến dạng không đàn hồi (biến dạng dẻo):** Vật rắn không thể khôi phục hoàn toàn hình dạng ban đầu sau khi thôi tác dụng lực.
- **Giới hạn đàn hồi:** Giới hạn lực (hoặc độ biến dạng) lớn nhất mà vật còn giữ được tính chất đàn hồi. Nếu vượt quá giới hạn này, vật bị biến dạng dẻo hoặc đứt gãy.

### 3. Định Luật Hooke
- **Phát biểu:** Trong giới hạn đàn hồi, độ lớn lực đàn hồi của lò xo tỉ lệ thuận với độ biến dạng của lò xo.
- **Đặc điểm vectơ lực đàn hồi:**
  - **Điểm đặt:** Tại đầu lò xo tiếp xúc với vật gây biến dạng.
  - **Phương:** Trùng với trục của lò xo.
  - **Chiều:** Ngược chiều với chiều biến dạng của lò xo (có xu hướng kéo lò xo về chiều dài tự nhiên $l_0$).

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Đại lượng / Công thức | Biểu thức | Giải thích kí hiệu & Đơn vị SI |
| :--- | :---: | :--- |
| **Độ biến dạng của lò xo** | $\Delta l = l - l_0$ | $l_0$: chiều dài tự nhiên ($\text{m}$); $l$: chiều dài khi biến dạng ($\text{m}$)<br>Dãn: $\Delta l > 0$; Nén: $\Delta l < 0$ |
| **Định luật Hooke** | $F_{\text{đh}} = k\,\lvert \Delta l \rvert$ | $F_{\text{đh}}$: độ lớn lực đàn hồi ($\text{N}$)<br>$k$: độ cứng (hệ số đàn hồi) của lò xo ($\text{N/m}$) |
| **Vật treo thẳng đứng cân bằng** | $k\,\lvert \Delta l_0 \rvert = m g$ | $m$: khối lượng vật ($\text{kg}$); $g$: gia tốc rơi tự do ($\text{m/s}^2$)<br>$\Delta l_0$: độ biến dạng tại vị trí cân bằng ($\text{m}$) |
| **Độ cứng hệ 2 lò xo (tham khảo)** | Nối tiếp: $\dfrac{1}{k_{\text{nt}}} = \dfrac{1}{k_1} + \dfrac{1}{k_2}$<br>Song song: $k_{\text{ss}} = k_1 + k_2$ | Độ cứng tương đương khi ghép cùng trục hai lò xo có độ cứng $k_1, k_2$ ($\text{N/m}$) |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Ngoại lực tác dụng lên vật rắn"] --> B["Biến dạng kéo (chiều dài tăng)"]
    A --> C["Biến dạng nén (chiều dài giảm)"]
    B --> D{"Trong giới hạn đàn hồi?"}
    C --> D
    D -- "Có" --> E["Biến dạng đàn hồi: vật tự phục hồi"]
    D -- "Không" --> F["Biến dạng dẻo / Đứt gãy"]
    E --> G["Định luật Hooke: F_dh = k . |delta l|"]
    G --> H["Đồ thị F_dh theo |delta l| là đoạn thẳng qua gốc O"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="10" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="135" y="26" fill="#e2e8f0" font-size="13" font-weight="bold" text-anchor="middle">Mô hình lò xo treo vật cân bằng</text>
  <line x1="40" y1="45" x2="230" y2="45" stroke="#94a3b8" stroke-width="3"/>
  <path d="M90,45 L90,62 L80,68 L100,76 L80,84 L100,92 L80,100 L100,108 L90,114 L90,130" fill="none" stroke="#38bdf8" stroke-width="2.5"/>
  <text x="90" y="150" fill="#94a3b8" font-size="11" text-anchor="middle">Tự nhiên (l0)</text>
  <line x1="70" y1="130" x2="210" y2="130" stroke="#475569" stroke-dasharray="4 3" stroke-width="1"/>
  <path d="M180,45 L180,62 L168,72 L192,84 L168,96 L192,108 L168,120 L192,132 L168,144 L192,156 L180,164 L180,185" fill="none" stroke="#38bdf8" stroke-width="2.5"/>
  <rect x="162" y="185" width="36" height="30" rx="4" fill="#1e293b" stroke="#f59e0b" stroke-width="2"/>
  <text x="180" y="204" fill="#f59e0b" font-size="12" font-weight="bold" text-anchor="middle">m</text>
  <line x1="180" y1="185" x2="180" y2="145" stroke="#22c55e" stroke-width="2.5"/>
  <polygon points="180,140 175,150 185,150" fill="#22c55e"/>
  <text x="207" y="158" fill="#22c55e" font-size="11" font-weight="bold">F_dh</text>
  <line x1="180" y1="215" x2="180" y2="255" stroke="#ef4444" stroke-width="2.5"/>
  <polygon points="180,260 175,250 185,250" fill="#ef4444"/>
  <text x="195" y="248" fill="#ef4444" font-size="11" font-weight="bold">P = mg</text>
  <line x1="215" y1="130" x2="215" y2="185" stroke="#f59e0b" stroke-width="1.5"/>
  <text x="223" y="162" fill="#f59e0b" font-size="11">Δl</text>
  <line x1="270" y1="25" x2="270" y2="255" stroke="#334155" stroke-width="1.5"/>
  <text x="405" y="26" fill="#e2e8f0" font-size="13" font-weight="bold" text-anchor="middle">Đồ thị F_dh theo |Δl|</text>
  <line x1="305" y1="225" x2="510" y2="225" stroke="#94a3b8" stroke-width="2"/>
  <polygon points="515,225 505,220 505,230" fill="#94a3b8"/>
  <line x1="305" y1="225" x2="305" y2="55" stroke="#94a3b8" stroke-width="2"/>
  <polygon points="305,50 300,60 310,60" fill="#94a3b8"/>
  <text x="505" y="244" fill="#94a3b8" font-size="11" text-anchor="end">|Δl| (m)</text>
  <text x="313" y="62" fill="#94a3b8" font-size="11">F_dh (N)</text>
  <text x="295" y="238" fill="#94a3b8" font-size="11">O</text>
  <line x1="305" y1="225" x2="435" y2="95" stroke="#38bdf8" stroke-width="3"/>
  <path d="M435,95 Q465,70 495,75" fill="none" stroke="#ef4444" stroke-width="2.5" stroke-dasharray="5 3"/>
  <circle cx="435" cy="95" r="4.5" fill="#f59e0b"/>
  <line x1="435" y1="95" x2="435" y2="225" stroke="#f59e0b" stroke-dasharray="3 3" stroke-width="1.2"/>
  <text x="415" y="175" fill="#38bdf8" font-size="11" text-anchor="middle">Độ dốc = k</text>
  <text x="452" y="112" fill="#f59e0b" font-size="10">Giới hạn</text>
  <text x="452" y="124" fill="#f59e0b" font-size="10">đàn hồi</text>
  <text x="475" y="65" fill="#ef4444" font-size="10" text-anchor="middle">Biến dạng dẻo</text>
</svg>
<br><em>Hình 1: Lực tác dụng lên vật treo lò xo cân bằng (trái) và đồ thị lực đàn hồi theo độ biến dạng (phải).</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tìm Lực Đàn Hồi, Độ Cứng Và Chiều Dài Lò Xo
- **Bước 1:** Quy đổi tất cả chiều dài về đơn vị chuẩn $\text{m}$, khối lượng về $\text{kg}$.
- **Bước 2:** Xác định điều kiện cân bằng lực tác dụng lên vật: $\vec{F}_{\text{đh}} + \vec{P} = \vec{0} \Rightarrow F_{\text{đh}} = P = mg$ (với lò xo treo thẳng đứng) hoặc $F_{\text{đh}} = F_{\text{ngoại}}$.
- **Bước 3:** Áp dụng công thức $F_{\text{đh}} = k|\Delta l|$ với $|\Delta l| = |l - l_0|$ để tính đại lượng chưa biết.

### Dạng 2: Bài Toán Treo Nhiều Lần Hoặc Phân Tích Đồ Thị $F_{\text{đh}} - |\Delta l|$
- **Bước 1:** Với hai trạng thái cân bằng $(m_1, l_1)$ và $(m_2, l_2)$, lập hệ phương trình:
  $$k(l_1 - l_0) = m_1 g \quad \text{và} \quad k(l_2 - l_0) = m_2 g$$
- **Bước 2:** Trừ vế theo vế để khử $l_0$: $k(l_2 - l_1) = (m_2 - m_1)g \Rightarrow k = \dfrac{(m_2 - m_1)g}{l_2 - l_1}$.
- **Bước 3:** Thay $k$ vào một trong hai phương trình để suy ra $l_0$. Nếu đề cho đồ thị thẳng đi qua gốc $O$, tính $k = \dfrac{F_1}{|\Delta l_1|} = \tan\alpha$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví Dụ 1 (Nhận biết – Thông hiểu)
Một lò xo nhẹ có chiều dài tự nhiên $l_0 = 20\text{ cm}$ và độ cứng $k = 50\text{ N/m}$. Treo một vật có khối lượng $m = 200\text{ g}$ vào đầu dưới của lò xo (đầu trên cố định), lấy $g = 10\text{ m/s}^2$. Khi hệ cân bằng, tính độ dãn và chiều dài của lò xo.

**Lời giải:**
- Đổi đơn vị: $m = 200\text{ g} = 0{,}2\text{ kg}$; $l_0 = 20\text{ cm} = 0{,}20\text{ m}$.
- Trọng lượng của vật: $P = mg = 0{,}2 \times 10 = 2\text{ N}$.
- Khi vật nằm cân bằng, lực đàn hồi cân bằng với trọng lực:
  $$F_{\text{đh}} = P \Leftrightarrow k\,\Delta l = 2 \Rightarrow \Delta l = \frac{2}{50} = 0{,}04\text{ m} = 4\text{ cm}.$$
- Chiều dài của lò xo khi cân bằng là: $l = l_0 + \Delta l = 20 + 4 = 24\text{ cm}$.

### Ví Dụ 2 (Vận dụng)
Một lò xo treo thẳng đứng. Khi treo vật khối lượng $m_1 = 100\text{ g}$ thì lò xo có chiều dài $l_1 = 22\text{ cm}$. Nếu treo thêm vật khối lượng $m_2 = 150\text{ g}$ vào cùng vật $m_1$ (hệ vẫn trong giới hạn đàn hồi) thì lò xo dài $l_2 = 25\text{ cm}$. Lấy $g = 10\text{ m/s}^2$. Tìm độ cứng $k$ và chiều dài tự nhiên $l_0$ của lò xo.

**Lời giải:**
- Tổng khối lượng ở lần treo thứ hai là $m' = m_1 + m_2 = 100 + 150 = 250\text{ g} = 0{,}25\text{ kg}$.
- Ở trạng thái cân bằng thứ nhất: $k(l_1 - l_0) = m_1 g = 0{,}1 \times 10 = 1\text{ N}$ (1).
- Ở trạng thái cân bằng thứ hai: $k(l_2 - l_0) = m' g = 0{,}25 \times 10 = 2{,}5\text{ N}$ (2).
- Lấy (2) trừ (1) theo vế:
  $$k(l_2 - l_1) = 2{,}5 - 1 = 1{,}5\text{ N}.$$
- Với $l_2 - l_1 = 25 - 22 = 3\text{ cm} = 0{,}03\text{ m}$, suy ra độ cứng lò xo:
  $$k = \frac{1{,}5}{0{,}03} = 50\text{ N/m}.$$
- Thay $k = 50\text{ N/m}$ vào (1): $50(0{,}22 - l_0) = 1 \Rightarrow 0{,}22 - l_0 = 0{,}02\text{ m} \Rightarrow l_0 = 0{,}20\text{ m} = 20\text{ cm}$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Công thức vàng & Lưu ý tránh mất điểm:**
> - **Định luật Hooke:** $F_{\text{đh}} = k|\Delta l| = k|l - l_0|$ (chỉ đúng **trong giới hạn đàn hồi**).
> - **Cân bằng treo thẳng đứng:** $k|\Delta l| = mg \Rightarrow \Delta l \propto m$ (độ dãn tỉ lệ thuận với khối lượng vật treo).
> - **Lỗi sai thường gặp:** Quên đổi chiều dài từ $\text{cm}$ sang $\text{m}$ khi dùng $k$ tính theo $\text{N/m}$, hoặc nhầm chiều dài $l$ với độ biến dạng $\Delta l$.
> - **Mẹo trắc nghiệm nhanh:** Treo thêm khối lượng $\Delta m$ thì lò xo dãn thêm $\Delta l_{\text{thêm}} = \dfrac{\Delta m \cdot g}{k}$, giúp tính ngay $k$ mà không cần tìm $l_0$ trước.

---
[⬅ Quay lại danh mục chương](./README.md)
