# 📌 Chủ Đề: Ứng Dụng Thực Tế Của Đạo Hàm (Bài Toán Tối Ưu Hóa)

> **Chương trình:** Toán Học 12 (GDPT 2018)  
> **Chương I: Ứng Dụng Đạo Hàm Khảo Sát và Vẽ Đồ Thị Hàm Số**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Biết cách mô hình hóa một bài toán thực tế trong kinh tế, kỹ thuật, hình học hoặc đời sống thành bài toán tìm giá trị lớn nhất, giá trị nhỏ nhất của hàm số một biến.
- Xác định đúng biến số, miền điều kiện thực tế (ràng buộc hình học, số lượng nguyên, chi phí dương) của mô hình.
- Thành thạo quy trình 5 bước giải bài toán tối ưu hóa bằng đạo hàm và kiểm tra tính hợp lý của kết quả theo đơn vị đo.
- Hiểu ý nghĩa thực tiễn của đạo hàm như tốc độ biến thiên tức thời (vận tốc, chi phí biên, doanh thu biên).

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Bản chất của bài toán tối ưu hóa thực tế
Nhiều bài toán trong thực tiễn đòi hỏi phải tối đa hóa lợi ích (lợi nhuận, doanh thu, thể tích chứa, diện tích sử dụng) hoặc tối thiểu hóa tổn thất (chi phí sản xuất, nguyên vật liệu, quãng đường, thời gian di chuyển). Bằng cách chọn một ẩn số thích hợp $x$, ta quy đại lượng mục tiêu cần tối ưu về một hàm số $Q = f(x)$ xác định trên miền thực tế $D$.

### 2. Các mô hình ứng dụng phổ biến trong GDPT 2018
- **Tối ưu hình học & kỹ thuật:** Thiết kế bao bì (hộp, lon trụ) có thể tích lớn nhất với lượng vật liệu cố định hoặc dùng ít vật liệu nhất để đạt thể tích cho trước; bài toán tầm nhìn, đường đi ngắn nhất, thời gian di chuyển tối thiểu (kết hợp định lí Py-ta-go).
- **Tối ưu trong kinh tế:**
  - Hàm tổng chi phí sản xuất $x$ đơn vị sản phẩm: $C(x)$.
  - Chi phí trung bình cho mỗi sản phẩm: $\bar{C}(x) = \frac{C(x)}{x}$.
  - Hàm doanh thu: $R(x) = x \cdot p(x)$ (với $p(x)$ là giá bán mỗi đơn vị sản phẩm).
  - Hàm lợi nhuận: $P(x) = R(x) - C(x)$.
  - Chi phí biên $C'(x)$ và doanh thu biên $R'(x)$: Lợi nhuận đạt cực đại tại điểm dừng thỏa mãn $P'(x) = 0 \iff R'(x) = C'(x)$.
- **Động học & vật lí:** Với phương trình chuyển động $s = s(t)$, vận tốc tức thời là $v(t) = s'(t)$ và gia tốc tức thời là $a(t) = v'(t) = s''(t)$.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Lĩnh Vực | Đại Lượng / Mô Hình | Công Thức Cần Dùng | Kí Hiệu & Đơn Vị Chuẩn |
|:---|:---|:---|:---|
| **Kinh tế học** | Lợi nhuận tối đa | $P(x) = R(x) - C(x) = x \cdot p(x) - C(x)$ | $x$: sản lượng; $P, R, C$: tiền tệ (đồng, triệu đồng) |
| **Kinh tế học** | Chi phí trung bình | $\bar{C}(x) = \frac{C(x)}{x}$ | $\bar{C}(x)$: chi phí / 1 sản phẩm |
| **Hình học phẳng** | Chữ nhật, khoảng cách | $S = ab$, $C = 2(a+b)$, $d = \sqrt{\Delta x^2 + \Delta y^2}$ | Độ dài ($\text{m}, \text{cm}$); Diện tích ($\text{m}^2, \text{cm}^2$) |
| **Hình khối không gian** | Hình hộp, hình trụ | $V_{\text{hộp}} = abc$; $V_{\text{trụ}} = \pi r^2 h$; $S_{\text{tp trụ}} = 2\pi r h + 2\pi r^2$ | Thể tích ($\text{m}^3, \text{cm}^3, \text{lít}$) |
| **Chuyển động** | Quãng đường, vận tốc, thời gian | $t = \frac{s}{v}$; $v(t) = s'(t)$; $a(t) = v'(t)$ | $s$ ($\text{m}, \text{km}$); $v$ ($\text{m/s}, \text{km/h}$); $t$ ($\text{s}, \text{h}$) |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

### 1. Quy trình 5 bước giải bài toán tối ưu hóa thực tế

```mermaid
flowchart TD
    A["Bước 1: Đọc đề, chọn ẩn x và đặt điều kiện thực tế (miền D)"] --> B["Bước 2: Thiết lập hàm mục tiêu Q = f(x) chỉ còn 1 biến"]
    B --> C["Bước 3: Tính đạo hàm f'(x) và tìm nghiệm x_0 thuộc D"]
    C --> D["Bước 4: Lập bảng biến thiên hoặc so sánh biên tìm Max / Min"]
    D --> E["Bước 5: Đối chiếu điều kiện (nguyên, dương...) và kết luận kèm đơn vị"]
```

### 2. Hình biểu diễn: Mô hình cắt góc làm hộp và đồ thị hàm lợi nhuận tối ưu

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="arr6" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#94a3b8"/>
    </marker>
  </defs>
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>

  <!-- Left: Square sheet cut at 4 corners -->
  <text x="130" y="28" fill="#38bdf8" font-size="13" font-weight="bold" text-anchor="middle">Mô hình cắt tấm bìa hình vuông</text>
  <rect x="45" y="50" width="170" height="170" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/>
  <!-- 4 cut corners -->
  <rect x="45" y="50" width="35" height="35" fill="#ef4444" fill-opacity="0.35" stroke="#ef4444" stroke-dasharray="3,3"/>
  <rect x="180" y="50" width="35" height="35" fill="#ef4444" fill-opacity="0.35" stroke="#ef4444" stroke-dasharray="3,3"/>
  <rect x="45" y="185" width="35" height="35" fill="#ef4444" fill-opacity="0.35" stroke="#ef4444" stroke-dasharray="3,3"/>
  <rect x="180" y="185" width="35" height="35" fill="#ef4444" fill-opacity="0.35" stroke="#ef4444" stroke-dasharray="3,3"/>
  <!-- Fold lines -->
  <rect x="80" y="85" width="100" height="100" fill="none" stroke="#22c55e" stroke-width="1.8" stroke-dasharray="5,3"/>
  <text x="62" y="72" fill="#fca5a5" font-size="11" text-anchor="middle">x</text>
  <text x="130" y="140" fill="#22c55e" font-size="11" text-anchor="middle">Đáy: (a - 2x)²</text>
  <text x="130" y="245" fill="#cbd5e1" font-size="11" text-anchor="middle">V(x) = x(a - 2x)², 0 &lt; x &lt; a/2</text>

  <line x1="255" y1="25" x2="255" y2="255" stroke="#334155" stroke-dasharray="4,4"/>

  <!-- Right: Profit curve P(x) -->
  <text x="398" y="28" fill="#22c55e" font-size="13" font-weight="bold" text-anchor="middle">Đồ thị tối ưu lợi nhuận P(x)</text>
  <line x1="285" y1="215" x2="510" y2="215" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#arr6)"/>
  <line x1="305" y1="235" x2="305" y2="45" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#arr6)"/>
  <text x="512" y="220" fill="#cbd5e1" font-size="12">x</text>
  <text x="285" y="55" fill="#cbd5e1" font-size="12">P(x)</text>

  <!-- Parabola curve -->
  <path d="M 315 230 Q 400 10, 485 230" fill="none" stroke="#f59e0b" stroke-width="3"/>
  <line x1="400" y1="120" x2="400" y2="215" stroke="#64748b" stroke-dasharray="3,3"/>
  <line x1="340" y1="120" x2="460" y2="120" stroke="#22c55e" stroke-width="1.5" stroke-dasharray="4,4"/>
  <circle cx="400" cy="120" r="5" fill="#22c55e"/>
  <text x="400" y="102" fill="#22c55e" font-size="12" font-weight="bold" text-anchor="middle">P_max tại P'(x₀) = 0</text>
  <text x="400" y="232" fill="#e2e8f0" font-size="12" text-anchor="middle">x₀</text>
  <text x="398" y="255" fill="#cbd5e1" font-size="11" text-anchor="middle">Doanh thu biên R'(x₀) = Chi phí biên C'(x₀)</text>
</svg>
<br>
<em>Hình 6.1: Mô hình hóa hình học và hàm lợi nhuận trong bài toán tối ưu bằng đạo hàm</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Bài toán tối ưu trong hình học và thiết kế kỹ thuật
- **Phương pháp:**
  1. Đặt kích thước đặc trưng (cạnh cắt $x$, bán kính đáy $r$, chiều cao $h$) làm ẩn số; lập bất đẳng thức điều kiện dương của mọi kích thước.
  2. Dùng các công thức diện tích, thể tích, định lí Py-ta-go hoặc tam giác đồng dạng để khử các ẩn phụ, đưa biểu thức mục tiêu về hàm một biến $f(x)$.
  3. Khảo sát $f(x)$ trên khoảng mở hoặc đoạn tương ứng để tìm điểm cực trị tối ưu.

### Dạng 2: Bài toán tối ưu trong kinh tế và sản xuất
- **Phương pháp:**
  1. Thiết lập hàm giá bán $p(x)$ (thường là hàm bậc nhất theo lượng cầu hoặc mức tăng/giảm giá $x$).
  2. Tính doanh thu $R(x) = x \cdot p(x)$ và lợi nhuận $P(x) = R(x) - C(x)$.
  3. Giải $P'(x) = 0$ để tìm mức sản lượng $x_0$ tối ưu. Lưu ý: nếu sản lượng $x$ bắt buộc là **số nguyên** mà $x_0$ không nguyên thì phải so sánh giá trị tại hai số nguyên gần $x_0$ nhất ($\lfloor x_0 \rfloor$ và $\lceil x_0 \rceil$).

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Mức độ Nhận biết - Thông hiểu):
**Đề bài:** Một tấm nhôm hình vuông cạnh $12\text{ cm}$. Người ta cắt ở bốn góc bốn hình vuông bằng nhau có cạnh bằng $x$ ($\text{cm}$), rồi gập tấm nhôm lại để được một cái hộp không nắp. Tìm $x$ để thể tích của hộp là lớn nhất và tính thể tích lớn nhất đó.

**Lời giải chi tiết:**
1. **Điều kiện:** Độ dài cạnh đáy hình vuông còn lại là $12 - 2x > 0$ và chiều cao $x > 0$, suy ra $0 < x < 6$.
2. **Thiết lập hàm thể tích:**
   $$V(x) = x(12 - 2x)^2 = 4x(6 - x)^2 = 4(x^3 - 12x^2 + 36x), \quad x \in (0; 6)$$
3. **Tìm điểm tối ưu:**
   $$V'(x) = 4(3x^2 - 24x + 36) = 12(x^2 - 8x + 12) = 12(x - 2)(x - 6)$$
   Trên khoảng $(0; 6)$, $V'(x) = 0 \iff x = 2$.
4. **Bảng biến thiên trên $(0; 6)$:**

| $x$ | $0$ | | $2$ | | $6$ |
|:---:|:---:|:---:|:---:|:---:|:---:|
| $V'(x)$ | | $+$ | $0$ | $-$ | |
| $V(x)$ | $0$ | $\nearrow$ | $128$ | $\searrow$ | $0$ |

5. **Kết luận:** Thể tích hộp lớn nhất bằng $128\text{ cm}^3$ khi cắt bốn góc hình vuông có cạnh $x = 2\text{ cm}$.

---

### Ví dụ 2 (Mức độ Vận dụng):
**Đề bài:** Một doanh nghiệp sản xuất độc quyền một loại sản phẩm. Biết hàm tổng chi phí sản xuất $x$ sản phẩm là $C(x) = x^2 + 40x + 1600$ (triệu đồng, $x > 0$) và giá bán mỗi sản phẩm khi tiêu thụ $x$ sản phẩm tuân theo hàm cầu $p(x) = 200 - x$ (triệu đồng/sản phẩm, $0 < x \le 200$). Hỏi doanh nghiệp cần sản xuất bao nhiêu sản phẩm để lợi nhuận thu được là lớn nhất? Tính lợi nhuận lớn nhất đó.

**Lời giải chi tiết:**
1. **Hàm doanh thu:**
   $$R(x) = x \cdot p(x) = x(200 - x) = 200x - x^2 \quad (\text{triệu đồng})$$
2. **Hàm lợi nhuận** trên miền $x \in (0; 200]$ ($x \in \mathbb{N}^*$):
   $$P(x) = R(x) - C(x) = (200x - x^2) - (x^2 + 40x + 1600) = -2x^2 + 160x - 1600$$
3. **Đạo hàm và cực trị:**
   $$P'(x) = -4x + 160$$
   $$P'(x) = 0 \iff x = 40 \in (0; 200]$$
   Ta có $P'(x) > 0$ trên $(0; 40)$ và $P'(x) < 0$ trên $(40; 200]$, nên $P(x)$ đạt giá trị lớn nhất tại $x = 40$.
4. **Giá trị lợi nhuận lớn nhất:**
   $$P(40) = -2(40)^2 + 160(40) - 1600 = -3200 + 6400 - 1600 = 1600 \quad (\text{triệu đồng})$$
5. **Kết luận:** Doanh nghiệp cần sản xuất $40$ sản phẩm để đạt lợi nhuận lớn nhất là $1\,600$ triệu đồng ($1{,}6$ tỉ đồng).

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Đừng quên miền điều kiện thực tế:** Mọi bài toán thực tế đều có điều kiện chặn trên/chặn dưới (như $0 < x < \frac{a}{2}$, số lượng nguyên $x \in \mathbb{N}^*$, vận tốc dương).
> - **Kiểm tra tính nguyên của nghiệm:** Nếu biến đếm số sản phẩm/số người tìm được là số thập phân $x_0$, phải thử hai số nguyên kề cận $\lfloor x_0 \rfloor$ và $\lceil x_0 \rceil$ để chọn giá trị tối ưu.
> - **Đồng nhất đơn vị đo:** Đưa tất cả đại lượng về cùng hệ đơn vị trước khi lập hàm (ví dụ: $\text{cm}$ và $\text{m}$, phút và giờ, nghìn đồng và triệu đồng).
> - **Mẹo nhận diện bài toán tăng/giảm giá:** Nếu tăng giá $k$ lần (mỗi lần $a$ đồng) làm lượng khách giảm $k \cdot b$ người thì hãy đặt ẩn là số lần điều chỉnh $k$ hoặc giá bán mới $x$ để biểu thức gọn nhất.

---
[⬅ Quay lại danh mục chương](./README.md)
