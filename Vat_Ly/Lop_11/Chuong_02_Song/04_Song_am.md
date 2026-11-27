# 📌 Chủ Đề: Sóng Âm

> **Chương trình:** Vật Lí 11 (GDPT 2018)  
> **Chương II: Sóng Cơ và Sóng Âm**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Trình bày được bản chất sóng âm, điều kiện truyền âm và phân loại hạ âm, âm nghe được, siêu âm theo tần số.
- Phân biệt được ba đặc trưng vật lí của âm (tần số, cường độ âm và mức cường độ âm, đồ thị dao động âm).
- Phân biệt được ba đặc trưng sinh lí của âm (độ cao, độ to, âm sắc) và nêu được mối liên hệ giữa chúng với các đặc trưng vật lí.
- Vận dụng được công thức tính cường độ âm và mức cường độ âm trong các bài toán nguồn âm đẳng hướng.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Sóng âm và sự truyền âm
- **Sóng âm:** Là những sóng cơ học lan truyền trong các môi trường **rắn, lỏng, khí** (không truyền được trong chân không). Vật dao động phát ra âm gọi là **nguồn âm** (tần số âm bằng tần số dao động của nguồn).
- **Phân loại theo tần số:**
  - **Âm nghe được (âm thanh):** Có tần số $16\text{ Hz} \le f \le 20\,000\text{ Hz}$ (gây cảm giác âm ở tai người).
  - **Hạ âm:** Có tần số $f < 16\text{ Hz}$ (tai người không nghe được; voi, cá voi có thể cảm nhận).
  - **Siêu âm:** Có tần số $f > 20\,000\text{ Hz}$ (dơi, cá heo sử dụng định vị; ứng dụng trong y học, kiểm tra khuyết tật vật liệu).
- **Tốc độ truyền âm:** Tăng dần theo trật tự $v_{\text{khí}} < v_{\text{lỏng}} < v_{\text{rắn}}$ và tăng khi nhiệt độ môi trường tăng.

### 2. Các đặc trưng vật lí của âm
1. **Tần số âm ($f$):** Là đại lượng đặc trưng quan trọng nhất của âm, không đổi khi truyền qua các môi trường khác nhau.
2. **Cường độ âm ($I$) và Mức cường độ âm ($L$):**
   - **Cường độ âm ($I$):** Năng lượng sóng âm truyền qua một đơn vị diện tích vuông góc với phương truyền âm trong một đơn vị thời gian ($\text{W/m}^2$).
   - **Mức cường độ âm ($L$):** Đại lượng đo theo thang logarit dùng để đánh giá độ mạnh của âm so với ngưỡng nghe chuẩn $I_0 = 10^{-12}\text{ W/m}^2$ (đơn vị thường dùng là đềxiben, kí hiệu $\text{dB}$, hoặc ben $\text{B}$).
3. **Đồ thị dao động âm (và các họa âm):** Một nhạc cụ phát ra âm có tần số cơ bản $f_0$ thường kèm theo các họa âm có tần số $2f_0, 3f_0, \dots$ Tổng hợp chúng tạo nên đồ thị dao động âm đặc trưng cho từng nguồn âm.

### 3. Các đặc trưng sinh lí của âm & Mối liên hệ
| Đặc trưng sinh lí | Đặc trưng vật lí liên quan trực tiếp | Ý nghĩa cảm nhận của tai người |
| :--- | :--- | :--- |
| **Độ cao** | Tần số âm ($f$) | $f$ càng lớn $\rightarrow$ âm nghe càng **cao (thanh)**; $f$ càng nhỏ $\rightarrow$ âm nghe càng **thấp (trầm)** |
| **Độ to** | Mức cường độ âm ($L$) (và phụ thuộc tần số) | $L$ càng lớn $\rightarrow$ âm nghe càng **to** (tai nhạy nhất ở vùng $1000\text{ Hz}$ – $5000\text{ Hz}$) |
| **Âm sắc** | Đồ thị dao động âm (biên độ và tần số các họa âm) | Giúp tai người **phân biệt** các nguồn âm khác nhau (ví dụ: đàn ghi-ta và đàn vi-ô-lông cùng nốt La) |

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Đại lượng | Công thức | Giải thích & Đơn vị |
| :--- | :--- | :--- |
| **Cường độ âm (nguồn điểm đẳng hướng)** | $$I = \frac{\mathcal{P}}{S} = \frac{\mathcal{P}}{4\pi r^2}$$ | $\mathcal{P}$ ($\text{W}$) là công suất nguồn âm; $r$ ($\text{m}$) là khoảng cách tới nguồn; $I$ ($\text{W/m}^2$) |
| **Mức cường độ âm (đơn vị $\text{dB}$)** | $$L = 10 \lg\left(\frac{I}{I_0}\right)$$ | $I_0 = 10^{-12}\text{ W/m}^2$ là cường độ âm chuẩn; $1\text{ B} = 10\text{ dB}$ |
| **Tìm $I$ khi biết $L$ ($\text{dB}$)** | $$I = I_0 \cdot 10^{\frac{L}{10}}$$ | Đổi đơn vị $\text{B} \rightarrow \text{dB}$ bằng cách nhân $10$ trước khi thay vào |
| **Hiệu mức cường độ âm tại 2 vị trí** | $$L_2 - L_1 = 10 \lg\left(\frac{I_2}{I_1}\right) = 20 \lg\left(\frac{r_1}{r_2}\right)$$ | Áp dụng khi nguồn có công suất $\mathcal{P}$ không đổi trong môi trường đẳng hướng |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Sóng âm"] --> B["Phân loại theo tần số"]
    A --> C["Đặc trưng vật lí"]
    A --> D["Đặc trưng sinh lí"]
    B --> B1["Hạ âm: f dưới 16 Hz"]
    B --> B2["Âm nghe được: 16 Hz đến 20000 Hz"]
    B --> B3["Siêu âm: f trên 20000 Hz"]
    C --> C1["Tần số f"]
    C --> C2["Cường độ âm I và mức L"]
    C --> C3["Đồ thị dao động âm"]
    D --> D1["Độ cao"]
    D --> D2["Độ to"]
    D --> D3["Âm sắc"]
    C1 --- D1
    C2 --- D2
    C3 --- D3
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="26" fill="#f8fafc" font-family="sans-serif" font-size="14" font-weight="bold" text-anchor="middle">THANG TẦN SỐ SÓNG ÂM &amp; SỰ SUY GIẢM CƯỜNG ĐỘ ÂM THEO r</text>
  <!-- Thanh tần số -->
  <rect x="40" y="55" width="130" height="34" rx="4" fill="#1e293b" stroke="#64748b"/>
  <text x="105" y="76" fill="#94a3b8" font-family="sans-serif" font-size="12" font-weight="bold" text-anchor="middle">Hạ âm (&lt; 16 Hz)</text>
  <rect x="175" y="55" width="190" height="34" rx="4" fill="#064e3b" stroke="#22c55e" stroke-width="1.5"/>
  <text x="270" y="76" fill="#4ade80" font-family="sans-serif" font-size="12" font-weight="bold" text-anchor="middle">Âm nghe được (16 - 20.000 Hz)</text>
  <rect x="370" y="55" width="130" height="34" rx="4" fill="#1e3a8a" stroke="#38bdf8"/>
  <text x="435" y="76" fill="#7dd3fc" font-family="sans-serif" font-size="12" font-weight="bold" text-anchor="middle">Siêu âm (&gt; 20.000 Hz)</text>
  <!-- Minh họa nguồn cầu đẳng hướng và mật độ tia âm -->
  <circle cx="110" cy="185" r="9" fill="#f59e0b"/>
  <text x="110" y="212" fill="#f59e0b" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">Nguồn P</text>
  <!-- Mặt cầu r1 và r2 -->
  <path d="M 180 120 A 85 85 0 0 1 180 250" fill="none" stroke="#38bdf8" stroke-width="2"/>
  <path d="M 290 105 A 185 185 0 0 1 290 265" fill="none" stroke="#22c55e" stroke-width="2"/>
  <!-- Tia truyền âm -->
  <line x1="119" y1="181" x2="310" y2="128" stroke="#94a3b8" stroke-width="1.2" stroke-dasharray="4,3"/>
  <line x1="119" y1="185" x2="320" y2="185" stroke="#94a3b8" stroke-width="1.2" stroke-dasharray="4,3"/>
  <line x1="119" y1="189" x2="310" y2="242" stroke="#94a3b8" stroke-width="1.2" stroke-dasharray="4,3"/>
  <text x="195" y="138" fill="#38bdf8" font-family="sans-serif" font-size="11" font-weight="bold">r1, I1</text>
  <text x="305" y="122" fill="#22c55e" font-family="sans-serif" font-size="11" font-weight="bold">r2 = 2r1</text>
  <!-- Hộp chú thích định luật nghịch đảo bình phương -->
  <rect x="335" y="135" width="175" height="95" rx="8" fill="#1e293b" stroke="#475569"/>
  <text x="422" y="158" fill="#f8fafc" font-family="sans-serif" font-size="12" font-weight="bold" text-anchor="middle">Quy luật khoảng cách:</text>
  <text x="422" y="180" fill="#38bdf8" font-family="sans-serif" font-size="12" text-anchor="middle">I = P / (4πr²)</text>
  <text x="422" y="202" fill="#22c55e" font-family="sans-serif" font-size="11" text-anchor="middle">r tăng 2 lần ⇒ I giảm 4 lần</text>
  <text x="422" y="220" fill="#f59e0b" font-family="sans-serif" font-size="11" text-anchor="middle">⇒ L giảm 20 lg(2) ≈ 6 dB</text>
</svg>
<br><em>Hình 4: Phổ tần số sóng âm và sự suy giảm cường độ âm theo bình phương khoảng cách $r$.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính cường độ âm $I$ và mức cường độ âm $L$
- **Phương pháp:**
  - Dùng $I = \frac{\mathcal{P}}{4\pi r^2}$ khi biết công suất nguồn âm $\mathcal{P}$ và khoảng cách $r$ (bỏ qua hấp thụ âm).
  - Tính mức cường độ âm $L = 10 \lg\left(\frac{I}{I_0}\right)\text{ (dB)}$ với $I_0 = 10^{-12}\text{ W/m}^2$.
  - Ngược lại, khi biết $L$, suy ra $I = I_0 \cdot 10^{L/10}$ rồi tính $\mathcal{P}$ hoặc $r$.

### Dạng 2: Bài toán thay đổi vị trí hoặc thay đổi số lượng nguồn âm giống nhau
- **Phương pháp:**
  - Khi di chuyển từ $M$ ($r_1$) đến $N$ ($r_2$) với cùng một nguồn âm: $L_M - L_N = 20 \lg\left(\frac{r_2}{r_1}\right)$.
  - Khi có $n$ nguồn âm giống hệt nhau đặt tại cùng một vị trí: tổng công suất $\mathcal{P}' = n\mathcal{P} \Rightarrow I' = nI \Rightarrow L' = L + 10 \lg(n)$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Một nguồn âm điểm phát âm đẳng hướng trong không gian với công suất $\mathcal{P} = 0{,}04\pi\text{ W}$. Biết ngưỡng nghe chuẩn $I_0 = 10^{-12}\text{ W/m}^2$ và bỏ qua sự hấp thụ âm của môi trường. Tính cường độ âm và mức cường độ âm tại điểm $M$ cách nguồn $r = 10\text{ m}$.

**Lời giải:**
- Cường độ âm tại $M$ cách nguồn $r = 10\text{ m}$:
  $$I = \frac{\mathcal{P}}{4\pi r^2} = \frac{0{,}04\pi}{4\pi \cdot 10^2} = \frac{0{,}01}{100} = 10^{-4}\text{ W/m}^2$$
- Mức cường độ âm tại $M$:
  $$L = 10 \lg\left(\frac{I}{I_0}\right) = 10 \lg\left(\frac{10^{-4}}{10^{-12}}\right) = 10 \lg(10^8) = 80\text{ dB}$$

### Ví dụ 2 (Vận dụng)
Một nguồn âm điểm đặt tại $O$ phát sóng âm đẳng hướng trong không khí. Tại điểm $A$ cách $O$ một khoảng $r_A = 10\text{ m}$, mức cường độ âm đo được là $L_A = 60\text{ dB}$.
a) Tại điểm $B$ cách $O$ một khoảng $r_B = 100\text{ m}$, mức cường độ âm $L_B$ bằng bao nhiêu?  
b) Cần đặt thêm tại $O$ bao nhiêu nguồn âm giống hệt nguồn ban đầu để mức cường độ âm tại $B$ tăng lên thành $50\text{ dB}$?

**Lời giải:**
- a) Áp dụng công thức hiệu mức cường độ âm cho hai vị trí:
  $$L_A - L_B = 20 \lg\left(\frac{r_B}{r_A}\right) = 20 \lg\left(\frac{100}{10}\right) = 20 \cdot 1 = 20\text{ dB}$$
  $$\Rightarrow L_B = L_A - 20 = 60 - 20 = 40\text{ dB}$$
- b) Giả sử có tổng cộng $n$ nguồn giống nhau đặt tại $O$ thì mức cường độ âm tại $B$ là $L'_B = 50\text{ dB}$:
  $$L'_B - L_B = 10 \lg(n) \Rightarrow 50 - 40 = 10 \lg(n) \Rightarrow \lg(n) = 1 \Rightarrow n = 10$$
- Tổng số nguồn cần là $10$, vậy **cần đặt thêm $10 - 1 = 9$ nguồn âm** giống nguồn ban đầu.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Cặp đặc trưng vật lí $\leftrightarrow$ sinh lí:** Tần số $\leftrightarrow$ Độ cao; Mức cường độ âm $\leftrightarrow$ Độ to; Đồ thị dao động âm $\leftrightarrow$ Âm sắc.
> - **Mẹo tính nhẩm $\text{dB}$:**
>   - Cường độ âm $I$ tăng $10^k$ lần $\Leftrightarrow$ $L$ tăng thêm $10k\text{ dB}$.
>   - Khoảng cách $r$ tăng $10$ lần $\Leftrightarrow$ $I$ giảm $100$ lần $\Leftrightarrow$ $L$ giảm $20\text{ dB}$.
> - **Cảnh giác lỗi sai:** Đề bài hỏi *"cần **đặt thêm** bao nhiêu nguồn"* thì phải lấy tổng số nguồn $n$ trừ đi $1$ nguồn có sẵn! Độ to phụ thuộc cả $L$ và $f$, **không** tỉ lệ thuận trực tiếp với $I$.

---
[⬅ Quay lại danh mục chương](./README.md)
