# 📌 Chủ Đề: Nguồn Điện Hóa Học (Pin Galvani, Acquy Chì, Pin Nhiên Liệu)

> **Chương trình:** Hóa Học 12 (GDPT 2018)  
> **Chương V: Pin Điện và Điện Phân**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Mô tả được cấu tạo, vai trò của cầu muối và nguyên tắc hoạt động của pin điện hóa Galvani (pin Daniell).
- Viết được các bán phản ứng tại anode, cathode, phương trình phản ứng tổng quát và tính sức điện động chuẩn của pin Galvani.
- Trình bày được nguyên tắc hoạt động, ưu nhược điểm và ứng dụng thực tiễn của acquy chì và pin nhiên liệu hydrogen – oxygen.
- Vận dụng bảo toàn electron và các đại lượng điện lượng để giải quyết bài toán liên quan đến nguồn điện hóa học.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Pin điện hóa Galvani (Pin Daniell)
- **Khái niệm:** Pin Galvani là thiết bị chuyển hóa trực tiếp năng lượng của phản ứng oxi hóa – khử tự diễn biến thành điện năng.
- **Cấu tạo pin Daniell ($\text{Zn} - \text{Cu}$):**
  - **Anode (cực âm):** Thanh kẽm ($\text{Zn}$) nhúng trong dung dịch $\text{ZnSO}_4\ 1\text{ M}$ ($E^\circ_{\text{Zn}^{2+}/\text{Zn}} = -0,76\text{ V}$). Tại đây xảy ra **quá trình oxi hóa**:
    $$\text{Zn}(s) \longrightarrow \text{Zn}^{2+}(aq) + 2e$$
  - **Cathode (cực dương):** Thanh đồng ($\text{Cu}$) nhúng trong dung dịch $\text{CuSO}_4\ 1\text{ M}$ ($E^\circ_{\text{Cu}^{2+}/\text{Cu}} = +0,34\text{ V}$). Tại đây xảy ra **quá trình khử**:
    $$\text{Cu}^{2+}(aq) + 2e \longrightarrow \text{Cu}(s)$$
  - **Cầu muối:** Ống chữ U chứa dung dịch chất điện li mạnh ($\text{KCl}$ hoặc $\text{KNO}_3$ bão hòa trong thạch agar), giúp **khép kín mạch điện** và **trung hòa điện tích** của hai dung dịch nửa pin (cation $\text{K}^+$ di chuyển sang ngăn cathode, anion $\text{Cl}^-$/$\text{NO}_3^-$ di chuyển sang ngăn anode).
  - **Dòng electron:** Di chuyển qua dây dẫn mạch ngoài từ **anode ($\text{Zn}$, cực âm)** sang **cathode ($\text{Cu}$, cực dương)**.
  - **Phản ứng tổng quát khi pin hoạt động:**
    $$\text{Zn}(s) + \text{Cu}^{2+}(aq) \longrightarrow \text{Zn}^{2+}(aq) + \text{Cu}(s) \qquad (E^\circ_{\text{pin}} = +0,34 - (-0,76) = 1,10\text{ V})$$

### 2. Một số nguồn điện hóa học phổ biến trong thực tiễn

| Tiêu chí | Acquy chì (Lead-acid battery) | Pin nhiên liệu ($\text{H}_2 - \text{O}_2$ fuel cell) |
| :--- | :--- | :--- |
| **Bản chất** | Nguồn điện thứ cấp (sạc lại được nhiều lần) | Hệ chuyển hóa liên tục nhiên liệu ($\text{H}_2$) và chất oxi hóa ($\text{O}_2$) thành điện năng |
| **Anode (-)** | $\text{Pb}(s) + \text{SO}_4^{2-}(aq) \longrightarrow \text{PbSO}_4(s) + 2e$ | $2\text{H}_2(g) + 4\text{OH}^-(aq) \longrightarrow 4\text{H}_2\text{O}(l) + 4e$ *(môi trường kiềm)* |
| **Cathode (+)** | $\text{PbO}_2(s) + 4\text{H}^+(aq) + \text{SO}_4^{2-}(aq) + 2e \longrightarrow \text{PbSO}_4(s) + 2\text{H}_2\text{O}(l)$ | $\text{O}_2(g) + 2\text{H}_2\text{O}(l) + 4e \longrightarrow 4\text{OH}^-(aq)$ *(môi trường kiềm)* |
| **Phản ứng tổng** | $\text{Pb}(s) + \text{PbO}_2(s) + 2\text{H}_2\text{SO}_4(aq) \rightleftharpoons 2\text{PbSO}_4(s) + 2\text{H}_2\text{O}(l)$ | $2\text{H}_2(g) + \text{O}_2(g) \longrightarrow 2\text{H}_2\text{O}(l)$ |
| **Ưu điểm** | Giá thành rẻ, dòng phóng lớn, dễ tái chế | Hiệu suất cao ($\sim 60\%$), sản phẩm chỉ là nước ($\text{H}_2\text{O}$), thân thiện môi trường |
| **Nhược điểm** | Khối lượng nặng, chứa chì ($\text{Pb}$) và acid độc hại | Giá thành catalyst ($\text{Pt}$) cao, lưu trữ khí $\text{H}_2$ phức tạp |

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

1. **Sức điện động chuẩn của pin Galvani:**
   $$E^\circ_{\text{pin}} = E^\circ_{\text{cathode}} - E^\circ_{\text{anode}}$$
   *(Kí hiệu sơ đồ pin chuẩn: $(-) \ \text{Anode} \mid \text{Dung dịch điện cực} \parallel \text{Dung dịch điện cực} \mid \text{Cathode} \ (+)$).*

2. **Liên hệ giữa điện lượng, cường độ dòng điện và số mol electron trao đổi:**
   $$Q = I \cdot t = n_e \cdot F \implies n_e = \frac{I \cdot t}{F}$$
   - Trong đó: $Q$ là điện lượng ($\text{C}$); $I$ là cường độ dòng điện ($\text{A}$); $t$ là thời gian phóng điện ($\text{s}$); $n_e$ là số mol electron trao đổi ($\text{mol}$); $F \approx 96\,500\text{ C/mol}$ là hằng số Faraday.

3. **Độ biến thiên khối lượng điện cực trong pin Galvani:**
   $$\Delta m_{\text{anode (giảm)}} = n_{\text{M tan}} \cdot M_{\text{anode}} \qquad ; \qquad \Delta m_{\text{cathode (tăng)}} = n_{\text{M bám}} \cdot M_{\text{cathode}}$$

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Nguồn điện hóa học"] --> B["Pin sơ cấp và pin Galvani"]
    A --> C["Pin thứ cấp: Acquy chì, Li-ion"]
    A --> D["Pin nhiên liệu H2 - O2"]
    B --> B1["Anode (-): Oxi hóa kim loại mạnh hơn"]
    B --> B2["Cathode (+): Khử ion kim loại yếu hơn"]
    B --> B3["Cầu muối: Khép mạch, trung hòa điện tích"]
    C --> C1["Phóng điện tạo PbSO4, nạp điện tái tạo Pb và PbO2"]
    D --> D1["H2 bị oxi hóa ở anode, O2 bị khử ở cathode"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="2" y="2" width="536" height="276" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="26" fill="#38bdf8" font-size="15" font-weight="bold" text-anchor="middle">SƠ ĐỒ PIN GALVANI Zn - Cu (PIN DANIELL)</text>
  <rect x="55" y="135" width="140" height="115" rx="6" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/>
  <rect x="60" y="170" width="130" height="75" fill="#0ea5e9" fill-opacity="0.2"/>
  <rect x="345" y="135" width="140" height="115" rx="6" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/>
  <rect x="350" y="170" width="130" height="75" fill="#38bdf8" fill-opacity="0.3"/>
  <rect x="85" y="100" width="22" height="125" rx="2" fill="#94a3b8" stroke="#cbd5e1"/>
  <text x="96" y="92" fill="#ef4444" font-size="12" font-weight="bold" text-anchor="middle">Zn (-)</text>
  <rect x="433" y="100" width="22" height="125" rx="2" fill="#f59e0b" stroke="#fde68a"/>
  <text x="444" y="92" fill="#22c55e" font-size="12" font-weight="bold" text-anchor="middle">Cu (+)</text>
  <path d="M 155 190 L 155 120 L 385 120 L 385 190" fill="none" stroke="#22c55e" stroke-width="14" stroke-linecap="round"/>
  <path d="M 155 190 L 155 120 L 385 120 L 385 190" fill="none" stroke="#0f172a" stroke-width="10" stroke-linecap="round"/>
  <text x="270" y="124" fill="#22c55e" font-size="11" font-weight="bold" text-anchor="middle">Cầu muối (KCl)</text>
  <polyline points="96,100 96,55 245,55" fill="none" stroke="#f59e0b" stroke-width="2.5"/>
  <polyline points="295,55 444,55 444,100" fill="none" stroke="#f59e0b" stroke-width="2.5"/>
  <circle cx="270" cy="55" r="22" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/>
  <text x="270" y="59" fill="#38bdf8" font-size="11" font-weight="bold" text-anchor="middle">1,10 V</text>
  <polygon points="195,55 185,50 185,60" fill="#f59e0b"/>
  <text x="175" y="45" fill="#f59e0b" font-size="11" font-weight="bold" text-anchor="middle">Dòng e (-&gt;)</text>
  <text x="125" y="235" fill="#cbd5e1" font-size="11" text-anchor="middle">Zn -&gt; Zn2+ + 2e</text>
  <text x="415" y="235" fill="#cbd5e1" font-size="11" text-anchor="middle">Cu2+ + 2e -&gt; Cu</text>
  <text x="125" y="268" fill="#ef4444" font-size="11" text-anchor="middle">Anode (Oxi hóa)</text>
  <text x="415" y="268" fill="#22c55e" font-size="11" text-anchor="middle">Cathode (Khử)</text>
</svg>
<br><em>Hình 1: Cấu tạo và cơ chế hoạt động của pin Galvani Zn - Cu</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Thiết lập sơ đồ pin Galvani và xác định sự biến đổi tại điện cực
- **Bước 1:** So sánh $E^\circ$ hai cặp: cặp có $E^\circ$ nhỏ hơn là **Anode (-)**, cặp có $E^\circ$ lớn hơn là **Cathode (+)**.
- **Bước 2:** Viết bán phản ứng oxi hóa tại anode và bán phản ứng khử tại cathode; cộng hai bán phản ứng (cân bằng số electron) để được phương trình tổng quát.
- **Bước 3:** Nhận xét biến đổi: khối lượng anode giảm dần do kim loại tan ra, nồng độ ion ở ngăn anode tăng; khối lượng cathode tăng dần do kim loại bám vào, nồng độ cation ở ngăn cathode giảm.

### Dạng 2: Tính toán định lượng điện lượng, khối lượng điện cực và nhiên liệu
- **Bước 1:** Từ số mol chất phản ứng ở điện cực, suy ra số mol electron trao đổi $n_e$. Nếu cho $I$ và $t$, tính $n_e = \frac{I \cdot t}{F}$.
- **Bước 2:** Áp dụng bảo toàn electron: $n_e\text{ (anode)} = n_e\text{ (cathode)} = n_e\text{ (mạch ngoài)}$.
- **Bước 3:** Tính lượng chất tiêu thụ/sinh ra theo hiệu suất thực tế (nếu bài cho hiệu suất $H < 100\%$).

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Xét pin Galvani $\text{Zn} - \text{Cu}$ hoạt động ở điều kiện chuẩn ($E^\circ_{\text{Zn}^{2+}/\text{Zn}} = -0,76\text{ V}$; $E^\circ_{\text{Cu}^{2+}/\text{Cu}} = +0,34\text{ V}$).
1. Viết sơ đồ pin, chỉ rõ cực âm, cực dương, chiều dòng electron ở mạch ngoài và tính $E^\circ_{\text{pin}}$.
2. Sau một thời gian hoạt động, khối lượng thanh $\text{Zn}$ giảm $1,30\text{ g}$. Tính khối lượng $\text{Cu}$ bám lên thanh $\text{Cu}$ (giả sử toàn bộ $\text{Cu}$ sinh ra bám hết lên điện cực và không có phản ứng phụ).

**Lời giải:**
1. Vì $E^\circ_{\text{Zn}^{2+}/\text{Zn}} = -0,76\text{ V} < E^\circ_{\text{Cu}^{2+}/\text{Cu}} = +0,34\text{ V}$:
   - $\text{Zn}$ là **anode (cực âm)**, $\text{Cu}$ là **cathode (cực dương)**.
   - Sơ đồ pin: $(-) \ \text{Zn}(s) \mid \text{Zn}^{2+}(aq, 1\text{ M}) \parallel \text{Cu}^{2+}(aq, 1\text{ M}) \mid \text{Cu}(s) \ (+)$.
   - Dòng electron di chuyển ở dây dẫn mạch ngoài từ thanh $\text{Zn}$ sang thanh $\text{Cu}$.
   - Sức điện động chuẩn: $E^\circ_{\text{pin}} = +0,34 - (-0,76) = 1,10\text{ V}$.
2. Số mol $\text{Zn}$ bị oxi hóa tan vào dung dịch:
   $$n_{\text{Zn}} = \frac{1,30}{65} = 0,02\text{ mol}$$
   Theo phản ứng tổng quát $\text{Zn}(s) + \text{Cu}^{2+}(aq) \longrightarrow \text{Zn}^{2+}(aq) + \text{Cu}(s)$:
   $$n_{\text{Cu}} = n_{\text{Zn}} = 0,02\text{ mol} \implies m_{\text{Cu}} = 0,02 \times 64 = 1,28\text{ g}$$

### Ví dụ 2 (Vận dụng)
Một pin nhiên liệu $\text{H}_2 - \text{O}_2$ dùng chất điện li kiềm cung cấp dòng điện không đổi cường độ $I = 5\text{ A}$ trong thời gian $t = 3\,860\text{ s}$. Cho hằng số Faraday $F = 96\,500\text{ C/mol}$ và thể tích mol khí ở điều kiện chuẩn ($25^\circ\text{C}$, $1\text{ bar}$) là $V_m = 24,79\text{ L/mol}$.
1. Viết các bán phản ứng ở hai điện cực và phản ứng tổng quát trong pin.
2. Tính thể tích khí $\text{H}_2$ (ở đkc) cần cấp vào thực tế, biết hiệu suất sử dụng nhiên liệu $\text{H}_2$ cho quá trình điện hóa là $80\%$.

**Lời giải:**
1. Trong môi trường kiềm ($\text{KOH}$):
   - Anode (-): $2\text{H}_2(g) + 4\text{OH}^-(aq) \longrightarrow 4\text{H}_2\text{O}(l) + 4e$
   - Cathode (+): $\text{O}_2(g) + 2\text{H}_2\text{O}(l) + 4e \longrightarrow 4\text{OH}^-(aq)$
   - Phản ứng tổng quát: $2\text{H}_2(g) + \text{O}_2(g) \longrightarrow 2\text{H}_2\text{O}(l)$
2. Số mol electron trao đổi ở mạch ngoài:
   $$n_e = \frac{I \cdot t}{F} = \frac{5 \times 3\,860}{96\,500} = 0,20\text{ mol}$$
   Số mol $\text{H}_2$ tham gia phản ứng tại anode:
   $$n_{\text{H}_2\text{ (phản ứng)}} = \frac{n_e}{2} = \frac{0,20}{2} = 0,10\text{ mol}$$
   Do hiệu suất sử dụng khí $\text{H}_2$ là $80\%$, lượng $\text{H}_2$ cần cấp vào thực tế là:
   $$n_{\text{H}_2\text{ (cấp)}} = \frac{0,10}{0,80} = 0,125\text{ mol}$$
   Thể tích khí $\text{H}_2$ ở đkc:
   $$V_{\text{H}_2} = 0,125 \times 24,79 = 3,09875\text{ L} \approx 3,10\text{ L}$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Quy tắc bất biến cho mọi pin điện hóa:**
> - **Anode là cực âm (-):** Nơi xảy ra sự **oxi hóa** (nhường $e$), electron đi **ra** từ anode.
> - **Cathode là cực dương (+):** Nơi xảy ra sự **khử** (nhận $e$), electron đi **vào** cathode.
> - **Cầu muối:** Trong dung dịch, **anion** đi về phía ngăn anode, **cation** đi về phía ngăn cathode để bảo đảm trung hòa điện.
> - **Acquy chì:** Khi phóng điện tạo $\text{PbSO}_4$ kết tủa ở **cả hai cực**, nồng độ $\text{H}_2\text{SO}_4$ giảm dần. Khi nạp điện, quá trình đảo ngược lại.

---
[⬅ Quay lại danh mục chương](./README.md)
