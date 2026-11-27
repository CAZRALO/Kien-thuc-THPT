# 📌 Chủ Đề: Bất Phương Trình Bậc Nhất Hai Ẩn và Miền Nghiệm

> **Chương trình:** Toán Học 10 (GDPT 2018)  
> **Chương II: Bất Phương Trình và Hệ Bất Phương Trình Bậc Nhất Hai Ẩn**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nhận biết được bất phương trình bậc nhất hai ẩn và kiểm tra được một cặp số $(x_0; y_0)$ có phải là nghiệm của bất phương trình hay không.
- Biểu diễn được miền nghiệm của bất phương trình bậc nhất hai ẩn trên mặt phẳng tọa độ $Oxy$ (phân biệt chính xác trường hợp kể bờ và không kể bờ).
- Vận dụng kiến thức về bất phương trình bậc nhất hai ẩn để mô hình hóa và giải quyết một số bài toán thực tiễn (chi tiêu, sản xuất, dinh dưỡng).

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Định nghĩa bất phương trình bậc nhất hai ẩn
**Bất phương trình bậc nhất hai ẩn** $x, y$ là bất phương trình có dạng tổng quát là một trong bốn dạng sau:
$$ax + by \le c, \quad ax + by \ge c, \quad ax + by < c, \quad ax + by > c$$
trong đó $a, b, c$ là những số thực đã cho, với $a$ và $b$ không đồng thời bằng $0$ (tức là $a^2 + b^2 \ne 0$).

### 2. Nghiệm và miền nghiệm
- Cặp số thực $(x_0; y_0)$ thỏa mãn bất phương trình $ax + by \le c$ (tức là $ax_0 + by_0 \le c$ là mệnh đề đúng) được gọi là một **nghiệm** của bất phương trình đó.
- Trên mặt phẳng tọa độ $Oxy$, tập hợp các điểm $M(x_0; y_0)$ sao cho $(x_0; y_0)$ là nghiệm của bất phương trình được gọi là **miền nghiệm** của bất phương trình đó.
- Đường thẳng $d: ax + by = c$ chia mặt phẳng tọa độ $Oxy$ thành hai nửa mặt phẳng có bờ $d$. Một trong hai nửa mặt phẳng đó (kể cả bờ $d$ hoặc không kể bờ $d$) chính là miền nghiệm của bất phương trình.

### 3. Quy tắc biểu diễn miền nghiệm và phân loại đường bờ
| Dạng bất phương trình | Đường bờ $d: ax + by = c$ | Cách vẽ đường bờ $d$ | Miền nghiệm trên mặt phẳng $Oxy$ |
| :--- | :--- | :--- | :--- |
| $ax + by \le c$ hoặc $ax + by \ge c$ | **Có kể bờ $d$** | Vẽ bằng **nét liền** | Nửa mặt phẳng thỏa mãn bất phương trình, **bao gồm cả** $d$ |
| $ax + by < c$ hoặc $ax + by > c$ | **Không kể bờ $d$** | Vẽ bằng **nét đứt** | Nửa mặt phẳng thỏa mãn bất phương trình, **không bao gồm** $d$ |

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Nội dung | Công thức / Điều kiện | Giải thích kí hiệu |
| :--- | :--- | :--- |
| **Điều kiện tồn tại BPT bậc nhất hai ẩn** | $a^2 + b^2 > 0$ | $a, b$ không đồng thời bằng $0$ |
| **Phương trình đường thẳng bờ $d$** | $ax + by = c$ | Đường thẳng phân chia mặt phẳng $Oxy$ |
| **Giao điểm của $d$ với hai trục tọa độ** | $A\left(\dfrac{c}{a}; 0\right)$ với $a \ne 0$; $B\left(0; \dfrac{c}{b}\right)$ với $b \ne 0$ | Dùng để vẽ nhanh đường thẳng $d$ khi $a, b, c \ne 0$ |
| **Quy tắc chọn điểm thử $M(x_0; y_0)$** | Chọn $M(x_0; y_0) \notin d$, thường chọn $O(0; 0)$ nếu $c \ne 0$ | Nếu $O(0;0)$ thỏa mãn BPT thì miền nghiệm là nửa mặt phẳng chứa $O$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Bất phương trình ax + by <= c (a^2 + b^2 > 0)"] --> B["Bước 1: Vẽ đường thẳng bờ d: ax + by = c"]
    B --> C{"Dấu bất đẳng thức?"}
    C -- "<= hoặc >=" --> D["Vẽ d bằng nét liền (kể bờ)"]
    C -- "< hoặc >" --> E["Vẽ d bằng nét đứt (không kể bờ)"]
    D --> F["Bước 2: Chọn điểm thử M(x0; y0) không thuộc d"]
    E --> F
    F --> G["Bước 3: Thay vào vế trái ax0 + by0 và so sánh với c"]
    G -- "Mệnh đề đúng" --> H["Miền nghiệm là nửa mặt phẳng chứa M"]
    G -- "Mệnh đề sai" --> I["Miền nghiệm là nửa mặt phẳng không chứa M"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="540" height="280" rx="10" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="20" y="26" fill="#f8fafc" font-size="14" font-family="sans-serif" font-weight="bold">Biểu diễn miền nghiệm của BPT: 2x + y &lt;= 4</text>
  <polygon points="80,40 199,40 293,228 80,228" fill="#38bdf8" fill-opacity="0.22"/>
  <line x1="70" y1="190" x2="365" y2="190" stroke="#94a3b8" stroke-width="1.5"/>
  <polygon points="365,190 357,186 357,194" fill="#94a3b8"/>
  <text x="370" y="194" fill="#cbd5e1" font-size="12" font-family="sans-serif">x</text>
  <line x1="210" y1="245" x2="210" y2="38" stroke="#94a3b8" stroke-width="1.5"/>
  <polygon points="210,38 206,46 214,46" fill="#94a3b8"/>
  <text x="216" y="46" fill="#cbd5e1" font-size="12" font-family="sans-serif">y</text>
  <line x1="199" y1="40" x2="293" y2="228" stroke="#38bdf8" stroke-width="2.5"/>
  <circle cx="210" cy="190" r="4" fill="#22c55e"/>
  <text x="190" y="206" fill="#22c55e" font-size="11" font-family="sans-serif">O(0;0)</text>
  <circle cx="274" cy="190" r="4" fill="#38bdf8"/>
  <text x="266" y="206" fill="#38bdf8" font-size="11" font-family="sans-serif">A(2;0)</text>
  <circle cx="210" cy="62" r="4" fill="#38bdf8"/>
  <text x="218" y="66" fill="#38bdf8" font-size="11" font-family="sans-serif">B(0;4)</text>
  <circle cx="306" cy="158" r="4" fill="#ef4444"/>
  <text x="312" y="162" fill="#ef4444" font-size="11" font-family="sans-serif">M(3;1)</text>
  <text x="278" y="110" fill="#38bdf8" font-size="12" font-family="sans-serif" font-weight="bold">d: 2x + y = 4</text>
  <rect x="382" y="50" width="144" height="150" rx="8" fill="#1e293b" stroke="#334155" stroke-width="1"/>
  <text x="392" y="72" fill="#f8fafc" font-size="12" font-family="sans-serif" font-weight="bold">Chú thích</text>
  <rect x="392" y="86" width="14" height="14" fill="#38bdf8" fill-opacity="0.35" stroke="#38bdf8"/>
  <text x="412" y="97" fill="#e2e8f0" font-size="11" font-family="sans-serif">Miền nghiệm</text>
  <line x1="392" y1="120" x2="410" y2="120" stroke="#38bdf8" stroke-width="2.5"/>
  <text x="416" y="124" fill="#e2e8f0" font-size="11" font-family="sans-serif">Bờ d (nét liền)</text>
  <circle cx="399" cy="148" r="4" fill="#22c55e"/>
  <text x="412" y="152" fill="#22c55e" font-size="11" font-family="sans-serif">0 &lt;= 4 (Thuộc)</text>
  <circle cx="399" cy="176" r="4" fill="#ef4444"/>
  <text x="412" y="180" fill="#ef4444" font-size="11" font-family="sans-serif">7 &gt; 4 (Loại)</text>
  <text x="105" y="135" fill="#7dd3fc" font-size="12" font-family="sans-serif" font-weight="bold">2x + y &lt;= 4</text>
</svg>
<br><em>Hình 1: Miền nghiệm của bất phương trình 2x + y ≤ 4 là nửa mặt phẳng bờ d chứa điểm O(0; 0) (kể cả bờ d)</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Kiểm tra nghiệm và tìm điều kiện tham số
- **Phương pháp:** Thay trực tiếp tọa độ $(x_0; y_0)$ vào bất phương trình:
  - Nếu thu được bất đẳng thức đúng thì $(x_0; y_0)$ là một nghiệm (điểm $M(x_0; y_0)$ thuộc miền nghiệm).
  - Nếu bài toán yêu cầu tìm tham số $m$ để $(x_0; y_0)$ là nghiệm, thay $x = x_0, y = y_0$ rồi giải bất phương trình một ẩn theo $m$.

### Dạng 2: Biểu diễn miền nghiệm trên mặt phẳng tọa độ $Oxy$
- **Bước 1:** Vẽ đường thẳng $d: ax + by = c$ bằng cách tìm hai điểm thuộc $d$ (thường lấy giao điểm với $Ox$ và $Oy$). Chú ý vẽ nét liền nếu có dấu $=$, vẽ nét đứt nếu là dấu $<, >$.
- **Bước 2:** Chọn một điểm thử $M(x_0; y_0) \notin d$. Nếu $c \ne 0$, ưu tiên chọn gốc tọa độ $O(0; 0)$.
- **Bước 3:** Tính $ax_0 + by_0$ và so sánh với $c$ để kết luận nửa mặt phẳng cần giữ lại (hoặc gạch bỏ phần không phải miền nghiệm).

### Dạng 3: Mô hình hóa bài toán thực tiễn
- **Phương pháp:**
  - Đặt hai ẩn $x, y$ cho hai đại lượng cần tìm kèm điều kiện thực tế (thường là $x, y \ge 0$ hoặc $x, y \in \mathbb{N}$).
  - Biểu diễn đại lượng ràng buộc (tổng tiền, tổng khối lượng, tổng thời gian) thành biểu thức $ax + by$ và thiết lập bất phương trình so với ngưỡng cho trước $c$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Biểu diễn miền nghiệm của bất phương trình $3x - 2y > 6$ trên mặt phẳng tọa độ $Oxy$ và xét xem các điểm $A(3; 1)$, $B(0; 1)$ có thuộc miền nghiệm hay không.

**Lời giải:**
1. Vẽ đường thẳng $d: 3x - 2y = 6$:
   - Cho $x = 0 \Rightarrow y = -3$, ta được điểm $(0; -3)$.
   - Cho $y = 0 \Rightarrow x = 2$, ta được điểm $(2; 0)$.
   - Vì bất phương trình có dấu $>$ nên đường thẳng $d$ đi qua $(0; -3)$ và $(2; 0)$ được vẽ bằng **nét đứt**.
2. Chọn điểm thử $O(0; 0) \notin d$, thay vào vế trái: $3(0) - 2(0) = 0$.
   - So sánh với $6$: $0 > 6$ là mệnh đề **sai**.
   - Do đó, miền nghiệm của bất phương trình là nửa mặt phẳng có bờ $d$ **không chứa** gốc tọa độ $O(0; 0)$ (và **không kể** đường thẳng bờ $d$).
3. Kiểm tra hai điểm:
   - Với $A(3; 1)$: $3(3) - 2(1) = 7 > 6$ (đúng) $\Rightarrow A(3; 1)$ **thuộc** miền nghiệm.
   - Với $B(0; 1)$: $3(0) - 2(1) = -2 > 6$ (sai) $\Rightarrow B(0; 1)$ **không thuộc** miền nghiệm.

### Ví dụ 2 (Vận dụng)
Bạn An có $120\,000$ đồng để mua vở viết giá $8\,000$ đồng/quyển và bút bi giá $5\,000$ đồng/cây.
a) Lập bất phương trình bậc nhất hai ẩn biểu thị số quyển vở $x$ và số cây bút $y$ mà bạn An có thể mua.  
b) Nếu An mua $10$ quyển vở thì có thể mua tối đa bao nhiêu cây bút bi?

**Lời giải:**
a) Gọi $x$ là số quyển vở và $y$ là số cây bút bi cần mua ($x, y \in \mathbb{N}$).  
Tổng số tiền phải trả là $8\,000x + 5\,000y$ (đồng). Vì số tiền tối đa là $120\,000$ đồng nên ta có bất phương trình:
$$8\,000x + 5\,000y \le 120\,000 \Leftrightarrow 8x + 5y \le 120 \quad (x, y \in \mathbb{N}).$$
b) Khi An mua $10$ quyển vở ($x = 10$), thay vào bất phương trình trên ta được:
$$8 \cdot 10 + 5y \le 120 \Leftrightarrow 80 + 5y \le 120 \Leftrightarrow 5y \le 40 \Leftrightarrow y \le 8.$$
Vì $y \in \mathbb{N}$ nên bạn An có thể mua tối đa **$8$ cây bút bi**.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Quy tắc 3 từ khóa khi vẽ miền nghiệm:** **Bờ** (liền $\le, \ge$ hay đứt $<, >$) $\rightarrow$ **Thử** (lấy $O(0;0)$ nếu $c \ne 0$) $\rightarrow$ **Chọn** (giữ phần đúng, gạch phần sai).
>
> **Lỗi sai thường gặp:**
> - Khi $c = 0$ (đường thẳng $d$ đi qua gốc tọa độ $O$), **không được** dùng $O(0;0)$ làm điểm thử; phải chọn điểm khác như $(1; 0)$ hoặc $(0; 1)$.
> - Quên vẽ nét đứt với dấu $<, >$ hoặc lấy nhầm điểm nằm trên đường bờ khi dấu không có $=$.
>
> **Mẹo trắc nghiệm nhanh:** Để nhận diện đồ thị miền nghiệm, đọc nhanh hệ số đường bờ qua $2$ giao điểm trục tọa độ rồi thay ngay tọa độ $O(0;0)$ vào đáp án để loại $50\%$ phương án sai.

---
[⬅ Quay lại danh mục chương](./README.md)
