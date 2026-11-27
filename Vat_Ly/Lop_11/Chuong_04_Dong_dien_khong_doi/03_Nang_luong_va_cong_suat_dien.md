# 📌 Chủ Đề: Năng Lượng Điện, Công Suất Điện và Định Luật Joule - Lenz

> **Chương trình:** Vật Lí 11 (GDPT 2018)  
> **Chương IV: Dòng Điện Không Đổi**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Viết và giải thích được công thức tính năng lượng điện tiêu thụ $A = UIt$ và công suất tiêu thụ điện $\mathcal{P} = UI$ của một đoạn mạch.
- Phát biểu được định luật Joule - Lenz và vận dụng tính nhiệt lượng tỏa ra trên vật dẫn thuần trở.
- Phân biệt được công, công suất của nguồn điện với công, công suất của mạch ngoài; thiết lập được công thức hiệu suất nguồn điện $H$.
- Giải được bài toán cực trị công suất mạch ngoài ($\mathcal{P}_{N\max}$ khi $R_N = r$) và tính tiền điện sinh hoạt theo đơn vị $\text{kW}\cdot\text{h}$.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Năng lượng điện và công suất điện của một đoạn mạch
- **Năng lượng điện tiêu thụ (công của dòng điện)** trên một đoạn mạch đo bằng công của lực điện thực hiện khi dịch chuyển các điện tích qua đoạn mạch trong thời gian $t$: $A = U \cdot q = U \cdot I \cdot t$.
- **Công suất điện** ($\mathcal{P}$) đặc trưng cho tốc độ tiêu thụ năng lượng điện của đoạn mạch, có giá trị bằng năng lượng điện tiêu thụ trong một đơn vị thời gian: $\mathcal{P} = \frac{A}{t} = U \cdot I$.
- **Đơn vị:** Năng lượng điện có đơn vị SI là Jun ($\text{J}$). Trong đời sống, điện năng còn đo bằng kilôoát giờ ($\text{kW}\cdot\text{h}$): $1\,\text{kW}\cdot\text{h} = 3{,}6 \cdot 10^6\,\text{J}$. Công suất điện có đơn vị là Oát ($\text{W}$), $1\,\text{W} = 1\,\text{J/s}$.
- **Giá trị định mức:** Trên các thiết bị điện thường ghi $(U_{\text{đm}} - \mathcal{P}_{\text{đm}})$, cho biết hiệu điện thế định mức cần đặt vào để thiết bị hoạt động bình thường và công suất tiêu thụ tương ứng khi đó.

### 2. Định luật Joule - Lenz (Jun - Len-xơ)
- Nếu đoạn mạch chỉ chứa điện trở thuần $R$ (như bàn là, ấm điện, dây đốt nóng), toàn bộ năng lượng điện tiêu thụ chuyển hóa thành nhiệt năng.
- **Phát biểu:** Nhiệt lượng tỏa ra trên vật dẫn tỉ lệ thuận với điện trở của vật dẫn, bình phương cường độ dòng điện và thời gian dòng điện chạy qua:
  $$Q = I^2 R t = \frac{U^2}{R} t$$

### 3. Công, công suất của nguồn điện và hiệu suất nguồn
- **Công và công suất toàn phần của nguồn điện:** Là công của lực lạ thực hiện trong thời gian $t$:
  $$A_{\text{ng}} = E \cdot I \cdot t \qquad \bigg| \qquad \mathcal{P}_{\text{ng}} = E \cdot I$$
- **Sự phân bố năng lượng trong mạch kín:** Theo định luật bảo toàn năng lượng, $\mathcal{P}_{\text{ng}} = \mathcal{P}_N + \mathcal{P}_r$, tức là $EI = U_N I + I^2 r$:
  - Phần có ích đưa ra mạch ngoài: $\mathcal{P}_N = U_N I$ (nếu mạch ngoài thuần trở $R_N$ thì $\mathcal{P}_N = I^2 R_N$).
  - Phần hao phí tỏa nhiệt bên trong nguồn: $\mathcal{P}_r = I^2 r$.
- **Hiệu suất của nguồn điện ($H$):** Tỉ số giữa công (hoặc công suất) có ích mạch ngoài và công (hoặc công suất) toàn phần của nguồn điện.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

$$A = U I t \qquad \bigg| \qquad \mathcal{P} = \frac{A}{t} = U I$$

$$Q = I^2 R t = \frac{U^2}{R} t \qquad \bigg| \qquad \mathcal{P}_{\text{tỏa}} = I^2 R = \frac{U^2}{R}$$

$$A_{\text{ng}} = E I t \qquad \bigg| \qquad \mathcal{P}_{\text{ng}} = E I$$

$$H = \frac{A_N}{A_{\text{ng}}} = \frac{\mathcal{P}_N}{\mathcal{P}_{\text{ng}}} = \frac{U_N}{E} \qquad \text{(mạch ngoài thuần trở } R_N\text{: } H = \frac{R_N}{R_N + r}\text{)}$$

$$\mathcal{P}_N = \frac{E^2 R_N}{(R_N + r)^2} \le \mathcal{P}_{N\max} = \frac{E^2}{4r} \quad \text{khi } R_N = r$$

- $A, Q$: năng lượng điện tiêu thụ, nhiệt lượng tỏa ra ($\text{J}$); $\mathcal{P}$: công suất ($\text{W}$); $t$: thời gian ($\text{s}$).
- $U$: hiệu điện thế hai đầu đoạn mạch ($\text{V}$); $R$: điện trở ($\Omega$); $H$: hiệu suất nguồn điện ($0 &lt; H &lt; 1$ hoặc tính theo $\%$).

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Công suất nguồn: P_ng = E.I"] --> B["Công suất mạch ngoài: P_N = U_N.I"]
    A --> C["Công suất hao phí trong nguồn: P_r = I^2.r"]
    B --> D["Hiệu suất: H = P_N / P_ng = U_N / E"]
    B --> E["Mạch thuần trở R_N: P_N = I^2.R_N"]
    E --> F["Cực đại khi R_N = r: P_max = E^2 / (4r)"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="2" y="2" width="536" height="276" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="26" fill="#38bdf8" font-family="sans-serif" font-size="14" font-weight="bold" text-anchor="middle">CHUYỂN HÓA NĂNG LƯỢNG &amp; ĐỒ THỊ CÔNG SUẤT MẠCH NGOÀI</text>
  <!-- Sơ đồ dòng năng lượng bên trái -->
  <rect x="20" y="48" width="228" height="212" rx="8" fill="#1e293b" stroke="#334155" stroke-width="1.5"/>
  <text x="134" y="70" fill="#e2e8f0" font-family="sans-serif" font-size="12" font-weight="bold" text-anchor="middle">Bảo toàn công suất toàn mạch</text>
  <rect x="44" y="88" width="180" height="36" rx="6" fill="#0f172a" stroke="#f59e0b" stroke-width="2"/>
  <text x="134" y="111" fill="#f59e0b" font-family="sans-serif" font-size="12" font-weight="bold" text-anchor="middle">P_ng = E . I (100%)</text>
  <line x1="100" y1="124" x2="78" y2="162" stroke="#22c55e" stroke-width="2"/>
  <polygon points="78,162 79,152 87,157" fill="#22c55e"/>
  <line x1="168" y1="124" x2="190" y2="162" stroke="#ef4444" stroke-width="2"/>
  <polygon points="190,162 181,157 189,152" fill="#ef4444"/>
  <rect x="30" y="166" width="98" height="44" rx="6" fill="#0f172a" stroke="#22c55e" stroke-width="2"/>
  <text x="79" y="185" fill="#22c55e" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">Có ích (ngoài)</text>
  <text x="79" y="201" fill="#e2e8f0" font-family="sans-serif" font-size="11" text-anchor="middle">P_N = U_N . I</text>
  <rect x="140" y="166" width="98" height="44" rx="6" fill="#0f172a" stroke="#ef4444" stroke-width="2"/>
  <text x="189" y="185" fill="#ef4444" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">Hao phí (trong)</text>
  <text x="189" y="201" fill="#e2e8f0" font-family="sans-serif" font-size="11" text-anchor="middle">P_r = I^2 . r</text>
  <text x="134" y="240" fill="#38bdf8" font-family="sans-serif" font-size="11" text-anchor="middle">H = P_N / P_ng = U_N / E</text>
  <!-- Đồ thị P_N(R_N) bên phải -->
  <rect x="262" y="48" width="258" height="212" rx="8" fill="#1e293b" stroke="#334155" stroke-width="1.5"/>
  <text x="391" y="70" fill="#e2e8f0" font-family="sans-serif" font-size="12" font-weight="bold" text-anchor="middle">Đồ thị công suất P_N theo R_N</text>
  <line x1="296" y1="226" x2="496" y2="226" stroke="#94a3b8" stroke-width="2"/>
  <polygon points="496,226 488,222 488,230" fill="#94a3b8"/>
  <line x1="296" y1="226" x2="296" y2="90" stroke="#94a3b8" stroke-width="2"/>
  <polygon points="296,90 292,98 300,98" fill="#94a3b8"/>
  <text x="278" y="98" fill="#e2e8f0" font-family="sans-serif" font-size="11">P_N</text>
  <text x="492" y="242" fill="#e2e8f0" font-family="sans-serif" font-size="11">R_N</text>
  <!-- Đường cong P_N(R_N) đạt đỉnh tại x=366, y=120 -->
  <path d="M 296 226 Q 332 120 366 120 T 488 186" fill="none" stroke="#38bdf8" stroke-width="3"/>
  <line x1="366" y1="120" x2="366" y2="226" stroke="#f59e0b" stroke-width="1.5" stroke-dasharray="4,4"/>
  <line x1="296" y1="120" x2="366" y2="120" stroke="#f59e0b" stroke-width="1.5" stroke-dasharray="4,4"/>
  <circle cx="366" cy="120" r="4" fill="#f59e0b"/>
  <text x="366" y="243" fill="#f59e0b" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">R_N = r</text>
  <text x="330" y="112" fill="#f59e0b" font-family="sans-serif" font-size="11" font-weight="bold">P_max = E^2/(4r)</text>
</svg>
<br><em>Hình 1: Phân bố công suất toàn mạch và sự phụ thuộc của công suất mạch ngoài P_N theo điện trở R_N</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính điện năng tiêu thụ và nhiệt lượng tỏa ra trên dụng cụ điện
- **Bước 1:** Từ thông số định mức $(U_{\text{đm}}, \mathcal{P}_{\text{đm}})$, tính điện trở thiết bị $R = \frac{U_{\text{đm}}^2}{\mathcal{P}_{\text{đm}}}$ và dòng định mức $I_{\text{đm}} = \frac{\mathcal{P}_{\text{đm}}}{U_{\text{đm}}}$.
- **Bước 2:** Tính công suất thực tế $\mathcal{P} = I^2 R = \frac{U^2}{R}$ (nếu hoạt động đúng hiệu điện thế định mức thì $\mathcal{P} = \mathcal{P}_{\text{đm}}$).
- **Bước 3:** Tính nhiệt lượng $Q = \mathcal{P} t$ (đơn vị $\text{J}$) hoặc đổi công suất sang $\text{kW}$, thời gian sang $\text{h}$ để tính điện năng theo $\text{kW}\cdot\text{h}$.

### Dạng 2: Công suất nguồn điện, hiệu suất và bài toán cực đại công suất
- **Bước 1:** Áp dụng định luật Ohm toàn mạch tính $I = \frac{E}{R_N + r}$.
- **Bước 2:** Tính $\mathcal{P}_{\text{ng}} = EI$, $\mathcal{P}_N = I^2 R_N$ và hiệu suất $H = \frac{R_N}{R_N + r}$.
- **Bước 3:** Biến đổi $\mathcal{P}_N = \frac{E^2 R_N}{(R_N + r)^2} = \frac{E^2}{\left(\sqrt{R_N} + \frac{r}{\sqrt{R_N}}\right)^2}$. Theo bất đẳng thức Cauchy, $\mathcal{P}_N$ đạt cực đại bằng $\frac{E^2}{4r}$ khi $R_N = r$ (lúc này $H = 50\%$).

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Một ấm điện có ghi $220\,\text{V} - 1100\,\text{W}$ hoạt động bình thường ở hiệu điện thế $220\,\text{V}$ trong thời gian $t = 10\,\text{phút}$.
a) Tính điện trở của dây đốt nóng trong ấm và cường độ dòng điện chạy qua ấm.
b) Tính nhiệt lượng tỏa ra trên dây đốt nóng (theo đơn vị $\text{kJ}$) và điện năng tiêu thụ theo đơn vị $\text{kW}\cdot\text{h}$.

**Lời giải:**
a) Vì ấm hoạt động bình thường ở $U = U_{\text{đm}} = 220\,\text{V}$ nên công suất tiêu thụ là $\mathcal{P} = 1100\,\text{W}$:
   $$I = \frac{\mathcal{P}}{U} = \frac{1100}{220} = 5\,\text{A} \qquad \bigg| \qquad R = \frac{U^2}{\mathcal{P}} = \frac{220^2}{1100} = 44\,\Omega$$
b) Đổi $t = 10\,\text{phút} = 600\,\text{s}$. Nhiệt lượng tỏa ra trên dây đốt nóng là:
   $$Q = \mathcal{P} \cdot t = 1100 \cdot 600 = 660\,000\,\text{J} = 660\,\text{kJ}$$
   Đổi $\mathcal{P} = 1{,}1\,\text{kW}$, $t = \frac{10}{60}\,\text{h} = \frac{1}{6}\,\text{h}$. Điện năng tiêu thụ là:
   $$A = 1{,}1 \cdot \frac{1}{6} = \frac{11}{60} \approx 0{,}183\,\text{kW}\cdot\text{h}$$

### Ví dụ 2 (Vận dụng)
Cho mạch điện kín gồm nguồn điện có suất điện động $E = 12\,\text{V}$, điện trở trong $r = 2\,\Omega$ nối với một biến trở $R$.
a) Điều chỉnh biến trở đến giá trị $R = 4\,\Omega$. Tính công suất tiêu thụ mạch ngoài $\mathcal{P}_N$, công suất của nguồn $\mathcal{P}_{\text{ng}}$ và hiệu suất của nguồn $H$.
b) Điều chỉnh $R$ đến giá trị $R_0$ để công suất tiêu thụ trên biến trở đạt cực đại. Tìm $R_0$ và giá trị cực đại $\mathcal{P}_{\max}$ đó.

**Lời giải:**
a) Cường độ dòng điện trong mạch khi $R = 4\,\Omega$ là:
   $$I = \frac{E}{R + r} = \frac{12}{4 + 2} = 2\,\text{A}$$
   Công suất mạch ngoài: $\mathcal{P}_N = I^2 R = 2^2 \cdot 4 = 16\,\text{W}$.
   Công suất toàn phần của nguồn: $\mathcal{P}_{\text{ng}} = E I = 12 \cdot 2 = 24\,\text{W}$.
   Hiệu suất của nguồn: $H = \frac{\mathcal{P}_N}{\mathcal{P}_{\text{ng}}} = \frac{16}{24} = \frac{2}{3} \approx 66{,}7\%$.
b) Ta có $\mathcal{P}_N = \frac{E^2 R}{(R + r)^2} = \frac{E^2}{\left(\sqrt{R} + \frac{r}{\sqrt{R}}\right)^2}$. Theo bất đẳng thức Cauchy, $\left(\sqrt{R} + \frac{r}{\sqrt{R}}\right)^2 \ge 4r$, dấu bằng xảy ra khi $\sqrt{R_0} = \frac{r}{\sqrt{R_0}} \implies R_0 = r = 2\,\Omega$.
   Khi đó công suất cực đại trên biến trở là:
   $$\mathcal{P}_{\max} = \frac{E^2}{4r} = \frac{12^2}{4 \cdot 2} = \frac{144}{8} = 18\,\text{W}$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Đổi đơn vị điện năng:** $1\,\text{kW}\cdot\text{h} = 3\,600\,000\,\text{J} = 3{,}6 \cdot 10^6\,\text{J}$ (1 "số" điện).
> - **Phân biệt nhanh:** $Q = I^2 R t$ chỉ bằng $A = UIt$ đối với vật dẫn **thuần trở**; nếu mạch ngoài có động cơ điện hoặc bình điện phân thì $A &gt; Q$.
> - **Mẹo cực trị công suất mạch ngoài:** Khi điện trở ngoài bằng điện trở trong ($R_N = r$), công suất mạch ngoài đạt cực đại $\mathcal{P}_{\max} = \frac{E^2}{4r}$ và hiệu suất nguồn đúng bằng $H = 50\%$.

---
[⬅ Quay lại danh mục chương](./README.md)
