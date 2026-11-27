# 📌 Chủ Đề: Số Gần Đúng Và Sai Số

> **Chương trình:** Toán Học 10 (GDPT 2018)  
> **Chương V: Các Số Đặc Trưng Đo Xu Thế Trung Tâm và Mức Độ Phân Tán**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Hiểu được khái niệm số gần đúng, sai số tuyệt đối, độ chính xác của một số gần đúng và sai số tương đối.
- Biết cách xác định số quy tròn của một số gần đúng với độ chính xác cho trước.
- Nhận biết và xác định được các chữ số chắc (chữ số đáng tin) trong một số gần đúng.
- Vận dụng kiến thức về sai số để đánh giá độ chính xác của phép đo đạc, tính toán trong thực tiễn.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Số gần đúng
Trong đo đạc và tính toán thực tế, nhiều khi ta không biết được giá trị chính xác (gọi là **số đúng**, kí hiệu $\overline{a}$) mà chỉ thu được giá trị xấp xỉ nó (gọi là **số gần đúng**, kí hiệu $a$).
- Ví dụ: $\pi \approx 3,14$; $\sqrt{2} \approx 1,414$; chiều dài bàn học đo được là $1,2\text{ m}$.

### 2. Sai số tuyệt đối và sai số tương đối
- **Sai số tuyệt đối** của số gần đúng $a$ cho biết mức độ chênh lệch giữa $a$ và số đúng $\overline{a}$, nhưng thường không tính được chính xác vì không biết $\overline{a}$.
- Trong thực tế, ta ước lượng sao cho sai số tuyệt đối không vượt quá một số dương $d$ cho trước. Số $d$ được gọi là **độ chính xác** của số gần đúng $a$, và ta viết quy ước: $\overline{a} = a \pm d$.
- **Sai số tương đối** dùng để so sánh chất lượng của các phép đo có độ lớn khác nhau. Phép đo có sai số tương đối càng nhỏ thì độ chính xác càng cao.

### 3. Quy tròn số gần đúng và chữ số chắc (đáng tin)
- **Quy tròn số gần đúng $a$ với độ chính xác $d$ cho trước:** Tìm hàng của chữ số khác $0$ đầu tiên từ trái sang phải của $d$, rồi quy tròn $a$ đến **hàng lớn hơn một bậc** (hàng liền trước bên trái).
  - Nếu chữ số ngay sau hàng quy tròn $< 5$: giữ nguyên chữ số hàng quy tròn; thay các chữ số sau hàng quy tròn bởi số $0$ (ở phần nguyên) hoặc bỏ đi (ở phần thập phân).
  - Nếu chữ số ngay sau hàng quy tròn $\ge 5$: tăng chữ số hàng quy tròn lên $1$ đơn vị, rồi thực hiện tương tự phần còn lại.
- **Chữ số chắc (chữ số đáng tin):** Cho số gần đúng $a$ với độ chính xác $d$. Trong dạng biểu diễn thập phân của $a$, một chữ số ở hàng $10^k$ ($k \in \mathbb{Z}$) gọi là **chữ số chắc** nếu độ chính xác $d$ không vượt quá nửa đơn vị của hàng đó ($d \le 0,5 \cdot 10^k$). Khi một chữ số là chữ số chắc thì mọi chữ số khác $0$ (và các số $0$ nằm giữa) bên trái nó đều là chữ số chắc.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Khái niệm | Công thức | Ý nghĩa kí hiệu & Ghi chú |
| :--- | :---: | :--- |
| **Sai số tuyệt đối** | $$\Delta_a = \lvert \overline{a} - a \rvert$$ | $\overline{a}$: số đúng; $a$: số gần đúng |
| **Độ chính xác $d$** | $$\Delta_a \le d \Leftrightarrow a - d \le \overline{a} \le a + d$$ | Viết gọn: $\overline{a} = a \pm d$ ($d > 0$) |
| **Sai số tương đối** | $$\delta_a = \frac{\Delta_a}{\lvert a \rvert} \le \frac{d}{\lvert a \rvert}$$ | Thường biểu diễn dưới dạng phần trăm ($\%$) |
| **Điều kiện chữ số chắc hàng $10^k$** | $$d \le 0,5 \cdot 10^k$$ | $k \in \mathbb{Z}$ là bậc của hàng đang xét |
| **Sai số khi quy tròn** | $$\Delta_{a'} \le \Delta_a + \lvert a' - a \rvert$$ | $a'$ là số thu được sau khi quy tròn $a$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Số đúng a_ngang và Số gần đúng a"] --> B["Sai số tuyệt đối: Delta_a = |a_ngang - a|"]
    B --> C["Độ chính xác d: |a_ngang - a| ≤ d"]
    B --> D["Sai số tương đối: delta_a ≤ d / |a|"]
    C --> E["Quy tròn a theo d"]
    C --> F["Xác định chữ số chắc"]
    E --> E1["Tìm hàng khác 0 đầu tiên của d: 10^m"]
    E1 --> E2["Quy tròn a đến hàng 10^(m+1)"]
    F --> F1["Chữ số hàng 10^k chắc nếu d ≤ 0,5 · 10^k"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="2" y="2" width="536" height="276" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="34" fill="#38bdf8" font-family="Arial, sans-serif" font-size="16" font-weight="bold" text-anchor="middle">KHOẢNG CHỨA SỐ ĐÚNG VÀ ĐỘ CHÍNH XÁC d</text>
  <line x1="60" y1="140" x2="480" y2="140" stroke="#94a3b8" stroke-width="2.5"/>
  <polygon points="480,140 470,135 470,145" fill="#94a3b8"/>
  <rect x="135" y="128" width="270" height="24" rx="4" fill="#22c55e" fill-opacity="0.2" stroke="#22c55e" stroke-width="1.5"/>
  <circle cx="135" cy="140" r="5" fill="#f59e0b"/>
  <circle cx="270" cy="140" r="6" fill="#38bdf8"/>
  <circle cx="405" cy="140" r="5" fill="#f59e0b"/>
  <circle cx="325" cy="140" r="6" fill="#ef4444"/>
  <line x1="135" y1="100" x2="270" y2="100" stroke="#f59e0b" stroke-width="1.5" stroke-dasharray="4,3"/>
  <line x1="270" y1="100" x2="405" y2="100" stroke="#f59e0b" stroke-width="1.5" stroke-dasharray="4,3"/>
  <text x="202" y="92" fill="#f59e0b" font-family="Arial, sans-serif" font-size="13" text-anchor="middle">d</text>
  <text x="338" y="92" fill="#f59e0b" font-family="Arial, sans-serif" font-size="13" text-anchor="middle">d</text>
  <text x="135" y="175" fill="#f59e0b" font-family="Arial, sans-serif" font-size="14" text-anchor="middle">a - d</text>
  <text x="270" y="175" fill="#38bdf8" font-family="Arial, sans-serif" font-size="14" font-weight="bold" text-anchor="middle">a (gần đúng)</text>
  <text x="405" y="175" fill="#f59e0b" font-family="Arial, sans-serif" font-size="14" text-anchor="middle">a + d</text>
  <text x="325" y="118" fill="#ef4444" font-family="Arial, sans-serif" font-size="13" font-weight="bold" text-anchor="middle">ā (số đúng)</text>
  <rect x="65" y="205" width="410" height="50" rx="8" fill="#1e293b" stroke="#334155" stroke-width="1"/>
  <text x="270" y="226" fill="#e2e8f0" font-family="Arial, sans-serif" font-size="13" text-anchor="middle">Điều kiện: |ā - a| &lt;= d  ⇔  a - d &lt;= ā &lt;= a + d</text>
  <text x="270" y="245" fill="#22c55e" font-family="Arial, sans-serif" font-size="12" text-anchor="middle">Chữ số hàng 10^k là chữ số chắc khi d &lt;= 0,5 · 10^k</text>
</svg>
<br><em>Hình 1: Biểu diễn khoảng giá trị của số đúng $\overline{a}$ quanh số gần đúng $a$ với độ chính xác $d$.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Đánh giá sai số tuyệt đối, sai số tương đối
- **Bước 1:** Xác định số gần đúng $a$ và độ chính xác $d$ (hoặc tìm khoảng chặn $m \le \overline{a} \le M$, khi đó nếu chọn $a = \frac{m+M}{2}$ thì $d = \frac{M-m}{2}$).
- **Bước 2:** Tính cận trên sai số tương đối $\delta_a \le \frac{d}{|a|}$ và đổi sang đơn vị $\%$.
- **Bước 3:** Muốn so sánh độ chính xác của hai phép đo, ta so sánh $\frac{d_1}{|a_1|}$ và $\frac{d_2}{|a_2|}$; giá trị nào nhỏ hơn thì phép đo đó chính xác hơn.

### Dạng 2: Quy tròn số gần đúng với độ chính xác cho trước
- **Bước 1:** Xác định hàng của chữ số khác $0$ đầu tiên từ trái sang của độ chính xác $d$.
- **Bước 2:** Quy tròn số $a$ đến hàng **cao hơn một bậc** (hàng liền kề bên trái).
- **Bước 3:** Nếu đề yêu cầu ước lượng sai số của số quy tròn $a'$, áp dụng $\Delta_{a'} \le d + |a' - a|$.

### Dạng 3: Tìm chữ số chắc (chữ số đáng tin)
- **Bước 1:** So sánh độ chính xác $d$ với nửa đơn vị của từng hàng: $0,5 \cdot 10^k$.
- **Bước 2:** Xác định giá trị $k$ nhỏ nhất thỏa mãn $d \le 0,5 \cdot 10^k$.
- **Bước 3:** Tất cả các chữ số từ chữ số khác $0$ đầu tiên bên trái của $a$ đến hết chữ số hàng $10^k$ đều là các chữ số chắc.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Đo chiều dài và chiều rộng của một tấm bảng hình chữ nhật, ta thu được các kết quả gần đúng là $a = 12,48\text{ m}$ với độ chính xác $d_a = 0,04\text{ m}$ và $b = 5,12\text{ m}$ với độ chính xác $d_b = 0,02\text{ m}$.  
a) Hãy viết số quy tròn của $a$ và $b$.  
b) Phép đo nào có độ chính xác cao hơn (xét theo sai số tương đối)?

**Lời giải:**
a) Quy tròn các số gần đúng:
- Với $a = 12,48$ và $d_a = 0,04$: chữ số khác $0$ đầu tiên của $d_a$ nằm ở hàng phần trăm ($0,04$). Do đó, ta quy tròn $a$ đến hàng phần chục (hàng phần mười). Vì chữ số hàng phần trăm của $a$ là $8 \ge 5$, số quy tròn của $a$ là $12,5\text{ m}$.
- Với $b = 5,12$ và $d_b = 0,02$: chữ số khác $0$ đầu tiên của $d_b$ nằm ở hàng phần trăm ($0,02$). Ta quy tròn $b$ đến hàng phần chục. Vì chữ số hàng phần trăm của $b$ là $2 < 5$, số quy tròn của $b$ là $5,1\text{ m}$.

b) Đánh giá sai số tương đối:
- Sai số tương đối của phép đo $a$:
$$\delta_a \le \frac{d_a}{|a|} = \frac{0,04}{12,48} \approx 0,003205 \approx 0,32\%.$$
- Sai số tương đối của phép đo $b$:
$$\delta_b \le \frac{d_b}{|b|} = \frac{0,02}{5,12} \approx 0,003906 \approx 0,39\%.$$
Vì $0,32\% < 0,39\%$ nên phép đo chiều dài $a$ có độ chính xác cao hơn (mặc dù $d_a > d_b$).

---

### Ví dụ 2 (Vận dụng)
Biết $1,7320 < \sqrt{3} < 1,7321$. Cho giá trị gần đúng của $\sqrt{3}$ là $a = 1,73205$.  
a) Hãy ước lượng sai số tuyệt đối của $a$ và xác định các chữ số chắc của $a$.  
b) Tìm số quy tròn của $a$ theo độ chính xác vừa tìm được và đánh giá sai số tuyệt đối của số quy tròn đó.

**Lời giải:**
a) Vì $1,7320 < \sqrt{3} < 1,7321$ và $a = 1,73205$ là trung điểm của đoạn $[1,7320;\ 1,7321]$, nên sai số tuyệt đối của $a$ thỏa mãn:
$$\Delta_a = |\sqrt{3} - 1,73205| < \frac{1,7321 - 1,7320}{2} = 0,00005.$$
Ta chọn độ chính xác $d = 0,00005 = 0,5 \cdot 10^{-4}$.
- Xét chữ số $0$ ở hàng phần chục nghìn ($10^{-4}$): vì $d = 0,5 \cdot 10^{-4} \le 0,5 \cdot 10^{-4}$, nên chữ số $0$ này là **chữ số chắc**.
- Xét chữ số $5$ ở hàng phần trăm nghìn ($10^{-5}$): vì $d = 0,00005 > 0,5 \cdot 10^{-5} = 0,000005$, nên chữ số $5$ không chắc.
Vậy các chữ số chắc của $a = 1,73205$ là $1,\ 7,\ 3,\ 2,\ 0$ ($5$ chữ số đầu).

b) Với độ chính xác $d = 0,00005$, chữ số khác $0$ đầu tiên của $d$ ở hàng phần trăm nghìn. Ta quy tròn $a = 1,73205$ đến hàng phần chục nghìn: vì chữ số ngay sau hàng phần chục nghìn là $5 \ge 5$, ta tăng chữ số $0$ lên $1$, thu được số quy tròn là $a' = 1,7321$.  
Sai số tuyệt đối của số quy tròn $a'$ thỏa mãn:
$$\Delta_{a'} \le \Delta_a + |a' - a| < 0,00005 + |1,7321 - 1,73205| = 0,0001.$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo giải nhanh & Lỗi thường gặp:**
> 1. **Quy tắc "nhảy 1 bậc" khi quy tròn:** Hàng khác $0$ đầu tiên của $d$ là $10^m$ $\Rightarrow$ quy tròn $a$ đến hàng $10^{m+1}$ (bên trái 1 hàng). Ví dụ: $d = 0,03$ (hàng phần trăm) $\Rightarrow$ quy tròn $a$ đến **hàng phần chục**.
> 2. **Phân biệt $d$ và chữ số chắc:** Chữ số hàng $10^k$ chắc khi $d \le 0,5 \cdot 10^k$. Đừng nhầm lẫn với quy tắc quy tròn! Ví dụ với $d = 0,04$: hàng phần chục ($k = -1$) có $0,5 \cdot 10^{-1} = 0,05 \ge 0,04$ nên chữ số hàng phần chục là chắc; hàng phần trăm ($k = -2$) có $0,5 \cdot 10^{-2} = 0,005 < 0,04$ nên không chắc.
> 3. **So sánh độ chính xác:** Không bao giờ chỉ nhìn độ chính xác $d$ (sai số tuyệt đối) mà phải so sánh **sai số tương đối** $\frac{d}{|a|}$.
> 4. **Quy tròn số lớn ở phần nguyên:** Khi quy tròn đến hàng trăm, hàng nghìn..., phải thay các chữ số bỏ đi bên phải bằng chữ số $0$ (ví dụ: quy tròn $12\,345$ đến hàng trăm là $12\,300$, không phải $123$).

---
[⬅ Quay lại danh mục chương](./README.md)
