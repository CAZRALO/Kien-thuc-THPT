# 📌 Chủ Đề: Hiệu Suất và Năng Lượng Hao Phí

> **Chương trình:** Vật Lí 10 (GDPT 2018)  
> **Chương IV: Năng Lượng - Công và Công Suất**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Phát biểu được định luật bảo toàn năng lượng và phân tích được sự chuyển hóa năng lượng trong các thiết bị, máy móc.
- Phân biệt rõ năng lượng toàn phần (năng lượng đầu vào), năng lượng có ích và năng lượng hao phí.
- Viết và vận dụng được công thức tính hiệu suất theo năng lượng, theo công hoặc theo công suất.
- Giải thích được vì sao hiệu suất luôn nhỏ hơn $100\%$ trong thực tế và đề xuất biện pháp nâng cao hiệu suất, tiết kiệm năng lượng.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Sự chuyển hóa và bảo toàn năng lượng
- **Định luật bảo toàn năng lượng:** Năng lượng không tự nhiên sinh ra và cũng không tự nhiên mất đi; nó chỉ truyền từ vật này sang vật khác hoặc chuyển hóa từ dạng này sang dạng khác.
- Trong mọi máy móc, động cơ hay quá trình vật lí thực tế, một phần năng lượng đầu vào luôn chuyển hóa thành dạng năng lượng không mong muốn (như nhiệt năng do ma sát, nhiệt tỏa trên dây dẫn, âm thanh...), gọi là **năng lượng hao phí**.

### 2. Năng lượng có ích, năng lượng toàn phần và năng lượng hao phí
- **Năng lượng toàn phần ($W_{\text{tp}}$ hoặc $A_{\text{tp}}$):** Tổng năng lượng cung cấp cho hệ thống hoặc thiết bị hoạt động (ví dụ: điện năng tiêu thụ, hóa năng từ nhiên liệu xăng/dầu).
- **Năng lượng có ích ($W_{\text{ci}}$ hoặc $A_{\text{ci}}$):** Phần năng lượng thực hiện đúng mục đích sử dụng của thiết bị (ví dụ: tăng thế năng của nước khi bơm lên cao, công thắng lực cản giúp xe chạy).
- **Năng lượng hao phí ($W_{\text{hp}}$ hoặc $A_{\text{hp}}$):** Phần năng lượng bị thất thoát ra môi trường do ma sát, tỏa nhiệt, tiếng ồn. Theo bảo toàn năng lượng: $W_{\text{tp}} = W_{\text{ci}} + W_{\text{hp}}$.

### 3. Hiệu suất
- **Khái niệm:** Hiệu suất ($H$) đặc trưng cho tỉ lệ giữa phần năng lượng (hoặc công, công suất) có ích thu được so với năng lượng toàn phần cung cấp cho thiết bị.
- **Đặc điểm:** Vì trong thực tế luôn tồn tại năng lượng hao phí ($W_{\text{hp}} > 0$) nên năng lượng có ích luôn nhỏ hơn năng lượng toàn phần. Do đó, hiệu suất của mọi thiết bị thực tế luôn thỏa mãn $0 < H < 1$ (tức là $0\% < H < 100\%$).
- Các giải pháp nâng cao hiệu suất: giảm ma sát (bôi trơn, dùng ổ bi, thiết kế khí động học), cách nhiệt tốt, sử dụng vật liệu dẫn điện tốt giảm hao phí tỏa nhiệt.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Đại lượng | Công thức chuẩn | Giải thích & Lưu ý |
| :--- | :--- | :--- |
| **Bảo toàn năng lượng toàn phần** | $$W_{\text{tp}} = W_{\text{ci}} + W_{\text{hp}}$$ | Đơn vị chuẩn SI là jun ($\text{J}$); tương tự với công: $A_{\text{tp}} = A_{\text{ci}} + A_{\text{hp}}$ |
| **Hiệu suất theo năng lượng / công** | $$H = \frac{W_{\text{ci}}}{W_{\text{tp}}} \cdot 100\% = \frac{A_{\text{ci}}}{A_{\text{tp}}} \cdot 100\%$$ | $H$ là đại lượng không thứ nguyên, biểu diễn theo số thập phân ($0 < H < 1$) hoặc phần trăm ($\%$) |
| **Hiệu suất theo công suất** | $$H = \frac{P_{\text{ci}}}{P_{\text{tp}}} \cdot 100\%$$ | $P_{\text{ci}}$: công suất có ích ($\text{W}$); $P_{\text{tp}}$: công suất toàn phần tiêu thụ ($\text{W}$) |
| **Hiệu suất theo phần hao phí** | $$H = \frac{W_{\text{tp}} - W_{\text{hp}}}{W_{\text{tp}}} \cdot 100\% = \left(1 - \frac{W_{\text{hp}}}{W_{\text{tp}}}\right) \cdot 100\%$$ | Dùng khi biết trước phần năng lượng hoặc công suất hao phí |
| **Hiệu suất hệ nối tiếp** | $$H = H_1 \cdot H_2 \cdots H_n$$ | Với các máy móc truyền năng lượng nối tiếp nhau ($H_i$ tính theo số thập phân) |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart LR
    A["Năng lượng toàn phần W_tp cung cấp"] --> B["Thiết bị / Động cơ thực hiện chuyển hóa"]
    B --> C["Năng lượng có ích W_ci"]
    B --> D["Năng lượng hao phí W_hp: Nhiệt, âm thanh"]
    C --> E["Hiệu suất H = W_ci / W_tp"]
    D --> F["Bảo toàn năng lượng: W_tp = W_ci + W_hp"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="2" y="2" width="536" height="276" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" fill="#f8fafc" font-size="15" font-weight="bold" text-anchor="middle">SƠ ĐỒ DÒNG NĂNG LƯỢNG (SANKEY) TRONG ĐỘNG CƠ</text>
  <!-- Năng lượng toàn phần đầu vào -->
  <rect x="25" y="95" width="145" height="90" rx="8" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/>
  <text x="97" y="132" fill="#38bdf8" font-size="13" font-weight="bold" text-anchor="middle">Toàn phần (100%)</text>
  <text x="97" y="155" fill="#e2e8f0" font-size="12" text-anchor="middle">Wtp = Wci + Whp</text>
  <!-- Đường dẫn chung -->
  <path d="M 170 118 L 240 118 C 280 118, 290 78, 340 78 L 365 78" fill="none" stroke="#22c55e" stroke-width="26"/>
  <polygon points="378,78 358,64 358,92" fill="#22c55e"/>
  <!-- Đường dẫn hao phí -->
  <path d="M 170 162 L 240 162 C 280 162, 290 205, 340 205 L 365 205" fill="none" stroke="#ef4444" stroke-width="18"/>
  <polygon points="378,205 360,193 360,217" fill="#ef4444"/>
  <!-- Hộp Có ích -->
  <rect x="382" y="48" width="135" height="62" rx="8" fill="#1e293b" stroke="#22c55e" stroke-width="2"/>
  <text x="449" y="74" fill="#22c55e" font-size="13" font-weight="bold" text-anchor="middle">Có ích (Wci)</text>
  <text x="449" y="95" fill="#e2e8f0" font-size="12" text-anchor="middle">H = Wci / Wtp</text>
  <!-- Hộp Hao phí -->
  <rect x="382" y="174" width="135" height="62" rx="8" fill="#1e293b" stroke="#ef4444" stroke-width="2"/>
  <text x="449" y="200" fill="#ef4444" font-size="13" font-weight="bold" text-anchor="middle">Hao phí (Whp)</text>
  <text x="449" y="221" fill="#e2e8f0" font-size="12" text-anchor="middle">Nhiệt, ma sát, ồn</text>
  <!-- Ghi chú điều kiện -->
  <text x="270" y="262" fill="#f59e0b" font-size="12" font-weight="bold" text-anchor="middle">Thực tế luôn có hao phí (Whp &gt; 0) nên 0 &lt; H &lt; 100%</text>
</svg>
<br><em>Hình 1: Sơ đồ phân chia dòng năng lượng toàn phần thành phần có ích và phần hao phí.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính hiệu suất của động cơ, máy nâng hoặc máy bơm
1. **Bước 1:** Xác định rõ mục đích hoạt động của máy để tính **công có ích** $A_{\text{ci}}$ (nâng vật/bơm nước lên cao $h$: $A_{\text{ci}} = mgh$; kéo vật chuyển động đều: $A_{\text{ci}} = F_{\text{ci}} \cdot s$) hoặc công suất có ích $P_{\text{ci}} = \frac{A_{\text{ci}}}{t}$.
2. **Bước 2:** Tính **năng lượng toàn phần** $W_{\text{tp}}$ (điện năng $A_{\text{tp}} = P_{\text{đm}} \cdot t$ hoặc nhiệt lượng đốt cháy nhiên liệu $Q = m_{\text{nl}} \cdot q$).
3. **Bước 3:** Áp dụng công thức $H = \frac{A_{\text{ci}}}{A_{\text{tp}}} \cdot 100\% = \frac{P_{\text{ci}}}{P_{\text{tp}}} \cdot 100\%$ và suy ra phần hao phí $W_{\text{hp}} = W_{\text{tp}} - W_{\text{ci}}$.

### Dạng 2: Bài toán hiệu suất mặt phẳng nghiêng và tính lượng nhiên liệu tiêu thụ
1. **Bước 1:** Trên mặt phẳng nghiêng góc $\theta$, dài $l$, cao $h$: công có ích khi đưa vật khối lượng $m$ lên cao là $A_{\text{ci}} = mgh$; công toàn phần của lực kéo dọc dốc là $A_{\text{tp}} = F_k \cdot l$.
2. **Bước 2:** Trong bài toán động cơ nhiệt tiêu thụ nhiên liệu có năng suất tỏa nhiệt $q$ ($\text{J/kg}$), năng lượng toàn phần là $W_{\text{tp}} = m_{\text{nl}} \cdot q = \frac{A_{\text{ci}}}{H}$ (với $H$ viết ở dạng số thập phân).

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Một máy bơm nước dùng động cơ điện đưa $1{,}8\text{ m}^3$ nước lên bồn chứa ở độ cao $h = 10\text{ m}$ trong thời gian $t = 5\text{ phút}$. Biết khối lượng riêng của nước là $\rho = 1000\text{ kg/m}^3$, lấy $g = 10\text{ m/s}^2$, công suất tiêu thụ điện của máy bơm là $P_{\text{tp}} = 1000\text{ W}$. Tính:
a) Công có ích và công suất có ích của máy bơm.  
b) Hiệu suất của máy bơm và năng lượng hao phí trong $5\text{ phút}$.

**Lời giải:**
- Khối lượng nước được bơm lên: $m = \rho \cdot V = 1000 \cdot 1{,}8 = 1800\text{ kg}$. Đổi $t = 5\text{ phút} = 300\text{ s}$.
- a) Công có ích để đưa nước lên độ cao $h = 10\text{ m}$:
  $$A_{\text{ci}} = mgh = 1800 \cdot 10 \cdot 10 = 180\,000\text{ J} = 180\text{ kJ}$$
  Công suất có ích của máy bơm:
  $$P_{\text{ci}} = \frac{A_{\text{ci}}}{t} = \frac{180\,000}{300} = 600\text{ W}$$
- b) Hiệu suất của máy bơm:
  $$H = \frac{P_{\text{ci}}}{P_{\text{tp}}} \cdot 100\% = \frac{600}{1000} \cdot 100\% = 60\%$$
  Năng lượng toàn phần tiêu thụ trong $5\text{ phút}$ là $A_{\text{tp}} = P_{\text{tp}} \cdot t = 1000 \cdot 300 = 300\,000\text{ J}$.  
  Năng lượng hao phí trong $5\text{ phút}$:
  $$W_{\text{hp}} = A_{\text{tp}} - A_{\text{ci}} = 300\,000 - 180\,000 = 120\,000\text{ J} = 120\text{ kJ}$$

### Ví dụ 2 (Vận dụng)
Một ô tô chạy với tốc độ đều $v = 72\text{ km/h}$ trên đường nằm ngang. Công suất có ích giúp xe thắng lực cản là $P_{\text{ci}} = 12\text{ kW}$. Biết hiệu suất của động cơ ô tô là $H = 30\%$ và năng suất tỏa nhiệt của xăng là $q = 4{,}6 \cdot 10^7\text{ J/kg}$. Tính khối lượng xăng ô tô tiêu thụ khi đi hết quãng đường $s = 138\text{ km}$.

**Lời giải:**
- Đổi đơn vị: $v = 72\text{ km/h} = 20\text{ m/s}$; $s = 138\text{ km} = 138\,000\text{ m}$; $P_{\text{ci}} = 12\text{ kW} = 12\,000\text{ W}$; $H = 0{,}3$.
- Thời gian ô tô đi hết quãng đường $138\text{ km}$:
  $$t = \frac{s}{v} = \frac{138\,000}{20} = 6900\text{ s}$$
- Công có ích mà động cơ thực hiện được:
  $$A_{\text{ci}} = P_{\text{ci}} \cdot t = 12\,000 \cdot 6900 = 8{,}28 \cdot 10^7\text{ J}$$
- Năng lượng toàn phần do đốt cháy xăng cung cấp:
  $$W_{\text{tp}} = \frac{A_{\text{ci}}}{H} = \frac{8{,}28 \cdot 10^7}{0{,}3} = 2{,}76 \cdot 10^8\text{ J}$$
- Khối lượng xăng tiêu thụ:
  $$m = \frac{W_{\text{tp}}}{q} = \frac{2{,}76 \cdot 10^8}{4{,}6 \cdot 10^7} = 6\text{ kg}$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Công thức vàng cần nhớ:**
> - $W_{\text{tp}} = W_{\text{ci}} + W_{\text{hp}}$; $\quad H = \frac{A_{\text{ci}}}{A_{\text{tp}}} \cdot 100\% = \frac{P_{\text{ci}}}{P_{\text{tp}}} \cdot 100\%$.
> - Công thức suy nhanh: $A_{\text{ci}} = H \cdot A_{\text{tp}}$ (với $H$ viết ở dạng số thập phân).
>
> **Lỗi sai thường gặp & Mẹo giải nhanh:**
> 1. Chia nhầm $H = \frac{W_{\text{tp}}}{W_{\text{ci}}}$ khiến hiệu suất vượt quá $100\%$. Luôn nhớ tử số là **có ích**, mẫu số là **toàn phần** ($H < 100\%$).
> 2. Quên đổi đơn vị thời gian từ phút/giờ sang giây ($\text{s}$) hoặc quên đổi $\text{kW}$ sang $\text{W}$ trước khi tính năng lượng theo jun ($\text{J}$).
> 3. Khi dùng mặt phẳng nghiêng nâng vật, phần công hao phí chính là độ lớn công của lực ma sát: $W_{\text{hp}} = F_{\text{ms}} \cdot l$.

---
[⬅ Quay lại danh mục chương](./README.md)
