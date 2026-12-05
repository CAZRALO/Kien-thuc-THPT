# 📌 Chủ Đề: Độ Dịch Chuyển Và Quãng Đường

> **Chương trình:** Vật Lí 10 (GDPT 2018)  
> **Chương II: Động Học - Mô Tả Chuyển Động**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Xác định được vị trí của vật tại một thời điểm dựa vào hệ quy chiếu (vật làm mốc, hệ tọa độ và mốc thời gian).
- Nêu được định nghĩa độ dịch chuyển và hiểu rõ bản chất đại lượng vectơ của độ dịch chuyển.
- Phân biệt chính xác giữa **quãng đường đi được** và **độ dịch chuyển** trong các chuyển động thẳng và chuyển động đổi hướng.
- Biết tổng hợp các độ dịch chuyển bằng phương pháp hình học (quy tắc cộng vectơ) và phương pháp đại số trên một trục tọa độ.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Vị trí và Hệ quy chiếu
Để xác định chính xác vị trí và trạng thái chuyển động của một vật (chất điểm), ta cần thiết lập **hệ quy chiếu** gồm:
- **Hệ tọa độ** gắn với một **vật làm mốc** (thường chọn trục $Ox$ cho chuyển động thẳng hoặc hệ $Oxy$ cho chuyển động phẳng).
- **Đồng hồ** và **mốc thời gian** để đo thời điểm $t$.

### 2. Quãng đường đi được ($s$)
- **Định nghĩa:** Quãng đường là độ dài quỹ đạo mà vật đi được trong khoảng thời gian khảo sát.
- **Tính chất:** Là đại lượng **vô hướng**, luôn không âm ($s \ge 0$) và chỉ tăng hoặc giữ nguyên theo thời gian (khi vật đứng yên).

### 3. Độ dịch chuyển ($\vec{d}$)
- **Định nghĩa:** Độ dịch chuyển là đại lượng vectơ nối từ **vị trí đầu** đến **vị trí cuối** của vật chuyển động, cho biết cả độ dài và hướng của sự thay đổi vị trí.
- **Tính chất:** Là đại lượng **vectơ**, có độ lớn bằng khoảng cách theo đường thẳng giữa điểm đầu và điểm cuối. Khi xét trên một trục tọa độ $Ox$, độ dịch chuyển đại số $d = x_2 - x_1$ có thể dương ($d > 0$), âm ($d < 0$) hoặc bằng không ($d = 0$).

### 4. Bảng so sánh Quãng đường và Độ dịch chuyển

| Tiêu chí so sánh | Quãng đường ($s$) | Độ dịch chuyển ($\vec{d}$) |
| :--- | :--- | :--- |
| **Bản chất toán học** | Đại lượng vô hướng | Đại lượng vectơ |
| **Dấu giá trị (trên trục $Ox$)** | Luôn không âm ($s \ge 0$) | Có thể dương, âm hoặc bằng $0$ |
| **Phụ thuộc quỹ đạo** | Phụ thuộc toàn bộ hình dạng quỹ đạo | Chỉ phụ thuộc vị trí đầu và vị trí cuối |
| **Khi vật đi rồi quay lại vị trí đầu** | $s > 0$ | $\vec{d} = \vec{0}$ ($d = 0$) |
| **Trường hợp $s = \lvert d \rvert$** | Khi vật chuyển động thẳng **không đổi chiều** (dù theo chiều dương hay chiều âm) | Khi vật chuyển động thẳng **không đổi chiều** (dù theo chiều dương hay chiều âm) |
| **Trường hợp $s = d$** | Khi vật chuyển động thẳng **không đổi chiều và theo chiều dương** ($d \ge 0$) | Khi vật chuyển động thẳng **không đổi chiều và theo chiều dương** ($d \ge 0$) |

### 5. Giải thích chi tiết: Khi nào quãng đường bằng độ dịch chuyển ($s = d$)?
Trong các bài tập Động học, học sinh thường gặp cả hai cách viết: dùng độ dịch chuyển $d$ và dùng quãng đường $s$. Cần phân biệt rõ:
- **Trường hợp $s = \lvert d \rvert$:** Xảy ra khi vật **chuyển động thẳng không đổi chiều** (đi theo một chiều duy nhất trên đường thẳng).
- **Trường hợp $s = d$ (bằng nhau hoàn toàn cả về giá trị đại số):** Chỉ xảy ra khi thỏa mãn **đồng thời 2 điều kiện**:
  1. Vật **chuyển động thẳng, không đổi chiều** (không quay đầu lại trong suốt thời gian khảo sát).
  2. Vật **chuyển động theo chiều dương** của trục tọa độ $Ox$ (nên $d \ge 0$).
- **Vì sao trong nhiều bài toán ta hay viết $s = d$?**  
  Khi giải bài toán chuyển động thẳng một chiều (như ô tô tăng tốc, tàu hãm phanh đến khi dừng hẳn, vật rơi tự do...), ta thường **chủ động chọn chiều dương $Ox$ là chiều chuyển động** và vật không đổi chiều trong giai đoạn đó $\Rightarrow d = s \ge 0$. Nhờ vậy có thể thay trực tiếp $d$ bằng $s$ vào các công thức như $d = v_0 t + \frac{1}{2}at^2$ hay $v^2 - v_0^2 = 2ad \Rightarrow v^2 - v_0^2 = 2as$.
- **Các trường hợp $s \ne d$ (tuyệt đối không thay $d$ bằng $s$):**
  - *Đi thẳng không đổi chiều nhưng ngược chiều dương:* $d = -s < 0$ (ví dụ $s = 50\text{ m}$ nhưng $d = -50\text{ m}$).
  - *Đi thẳng nhưng có đổi chiều:* ví dụ đi tới $100\text{ m}$ rồi lùi lại $40\text{ m}$ thì $s = 140\text{ m}$ còn $d = +60\text{ m}$ ($s > \lvert d \rvert$).
  - *Chuyển động theo quỹ đạo cong* (chuyển động tròn, ném ngang, ném xiên): đường đi thực tế dài hơn đoạn thẳng nối đầu–cuối nên luôn có $s > \lvert d \rvert$.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Đại lượng / Quy tắc | Công thức | Giải thích kí hiệu & Đơn vị (SI) |
| :--- | :--- | :--- |
| **Độ dịch chuyển trên trục $Ox$** | $d = x_2 - x_1 = \Delta x$ | $x_1, x_2$: tọa độ đầu và cuối ($\text{m}$); $d$: độ dịch chuyển đại số ($\text{m}$) |
| **Tổng hợp độ dịch chuyển (vectơ)** | $\vec{d} = \vec{d}_1 + \vec{d}_2 + \dots + \vec{d}_n$ | $\vec{d}_i$: các độ dịch chuyển thành phần ($\text{m}$) |
| **Hai độ dịch chuyển cùng phương** | $d = d_1 + d_2$ | Chiếu lên trục $Ox$: cùng chiều lấy dấu $+$, ngược chiều lấy dấu $-$ |
| **Hai độ dịch chuyển vuông góc** | $d = \sqrt{d_1^2 + d_2^2}$ | Góc lệch $\alpha$ so với $\vec{d}_1$: $\tan\alpha = \dfrac{\lvert d_2 \rvert}{\lvert d_1 \rvert}$ |
| **Quan hệ với quãng đường** | $s \ge \lvert \vec{d} \rvert$ | Dấu "$=$" ($s = \lvert d \rvert$) xảy ra khi đi thẳng không đổi chiều; $s = d$ khi đi thẳng không đổi chiều **theo chiều dương** |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Chuyển động của vật từ M1 đến M2"] --> B["Quãng đường s"]
    A --> C["Độ dịch chuyển d"]
    B --> B1["Độ dài đường đi thực tế"]
    B --> B2["Vô hướng, luôn s >= 0"]
    C --> C1["Vectơ nối từ M1 đến M2"]
    C --> C2["Đại số trên Ox: d = x2 - x1"]
    C1 --> D["Tổng hợp: d = d1 + d2 theo quy tắc vectơ"]
    B2 --> E["So sánh: luôn có s >= độ lớn d"]
    C2 --> E
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" fill="#f8fafc" font-family="Arial, sans-serif" font-size="14" font-weight="bold" text-anchor="middle">PHÂN BIỆT QUÃNG ĐƯỜNG (s) VÀ ĐỘ DỊCH CHUYỂN (d)</text>
  <line x1="40" y1="220" x2="500" y2="220" stroke="#64748b" stroke-width="1.5" stroke-dasharray="4,4"/>
  <circle cx="90" cy="180" r="6" fill="#22c55e"/>
  <text x="90" y="203" fill="#22c55e" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">A (Điểm đầu)</text>
  <circle cx="290" cy="70" r="6" fill="#f59e0b"/>
  <text x="290" y="55" fill="#f59e0b" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">B (Đổi hướng)</text>
  <circle cx="440" cy="180" r="6" fill="#ef4444"/>
  <text x="440" y="203" fill="#ef4444" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">C (Điểm cuối)</text>
  <path d="M 90 180 Q 170 65 290 70 T 440 180" fill="none" stroke="#f59e0b" stroke-width="3" stroke-dasharray="7,5"/>
  <text x="285" y="102" fill="#f59e0b" font-family="Arial, sans-serif" font-size="12" text-anchor="middle">Quãng đường s (độ dài cung cong ABC)</text>
  <line x1="96" y1="180" x2="426" y2="180" stroke="#38bdf8" stroke-width="3.5"/>
  <polygon points="434,180 422,174 422,186" fill="#38bdf8"/>
  <text x="265" y="170" fill="#38bdf8" font-family="Arial, sans-serif" font-size="13" font-weight="bold" text-anchor="middle">Vectơ độ dịch chuyển d = AC</text>
  <text x="270" y="252" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="12" text-anchor="middle">Nhận xét: Độ dài đường cong s &gt; Độ lớn độ dịch chuyển |d|</text>
</svg>
<br><em>Hình 1: Minh họa quãng đường s dọc theo quỹ đạo cong và vectơ độ dịch chuyển d từ A đến C.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính quãng đường và độ dịch chuyển khi vật chuyển động trên đường thẳng đổi chiều
- **Bước 1:** Chọn trục tọa độ $Ox$, xác định gốc $O$ và chiều dương quy ước.
- **Bước 2:** Tính độ dịch chuyển từng giai đoạn $d_1, d_2, \dots$ (cùng chiều dương mang dấu $+$, ngược chiều dương mang dấu $-$).
- **Bước 3:** Quãng đường tổng cộng: $s = |d_1| + |d_2| + \dots$; độ dịch chuyển tổng hợp: $d = d_1 + d_2 + \dots$

### Dạng 2: Tổng hợp hai độ dịch chuyển theo hai phương khác nhau
- **Bước 1:** Vẽ giản đồ vectơ biểu diễn các độ dịch chuyển thành phần $\vec{d}_1, \vec{d}_2$ theo quy tắc nối tiếp (ngọn $\vec{d}_1$ nối với gốc $\vec{d}_2$).
- **Bước 2:** Xác định vectơ tổng $\vec{d} = \vec{d}_1 + \vec{d}_2$ nối từ gốc $\vec{d}_1$ đến ngọn $\vec{d}_2$.
- **Bước 3:** Áp dụng định lí Pythagore (nếu $\vec{d}_1 \perp \vec{d}_2$) hoặc định lí hàm số cosin: $d = \sqrt{d_1^2 + d_2^2 + 2d_1 d_2 \cos\theta}$ để tìm độ lớn và hướng.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Một học sinh đi xe đạp từ nhà đến trường theo đường thẳng dài $1{,}2\text{ km}$ về hướng Đông, sau đó quay đầu đi thêm $400\text{ m}$ về hướng Tây để vào hiệu sách. Tính quãng đường đi được và độ dịch chuyển của học sinh từ nhà đến hiệu sách.

**Lời giải:**
- Đổi đơn vị: $1{,}2\text{ km} = 1200\text{ m}$.
- Chọn trục tọa độ $Ox$ nằm dọc theo đường đi, gốc $O$ tại nhà, chiều dương hướng về phía Đông.
- Quãng đường tổng cộng học sinh đã đi được:
  $$s = s_1 + s_2 = 1200 + 400 = 1600\text{ m} = 1{,}6\text{ km}$$
- Độ dịch chuyển trong hai chặng lần lượt là $d_1 = +1200\text{ m}$ và $d_2 = -400\text{ m}$.
- Độ dịch chuyển tổng hợp từ nhà đến hiệu sách:
  $$d = d_1 + d_2 = 1200 + (-400) = +800\text{ m}$$
- **Kết luận:** Học sinh đi được quãng đường $1600\text{ m}$ và có độ dịch chuyển có độ lớn $800\text{ m}$ theo hướng Đông.

### Ví dụ 2 (Vận dụng)
Một ca nô chạy trên mặt hồ phẳng lặng từ bến $A$ hướng thẳng về phía Bắc được quãng đường $300\text{ m}$, sau đó rẽ vuông góc sang hướng Đông chạy thêm $400\text{ m}$ để đến đảo $C$. Tính quãng đường và xác định độ dịch chuyển (độ lớn và hướng) của ca nô.

**Lời giải:**
- Quãng đường ca nô đã đi được:
  $$s = d_1 + d_2 = 300 + 400 = 700\text{ m}$$
- Vì hai độ dịch chuyển $\vec{d}_1$ (hướng Bắc) và $\vec{d}_2$ (hướng Đông) vuông góc với nhau nên độ lớn độ dịch chuyển $\vec{d} = \vec{d}_1 + \vec{d}_2$ là:
  $$d = \sqrt{d_1^2 + d_2^2} = \sqrt{300^2 + 400^2} = 500\text{ m}$$
- Góc $\alpha$ hợp bởi vectơ độ dịch chuyển $\vec{d}$ và hướng Bắc thỏa mãn:
  $$\tan\alpha = \frac{d_2}{d_1} = \frac{400}{300} = \frac{4}{3} \Rightarrow \alpha \approx 53{,}1^\circ$$
- **Kết luận:** Ca nô đi được quãng đường $700\text{ m}$; độ dịch chuyển có độ lớn $500\text{ m}$, hướng lệch về phía Đông $53{,}1^\circ$ so với hướng Bắc.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Công thức vàng & Lưu ý tránh sai sót:**
> - **Quãng đường ($s$):** Cộng dồn mọi đoạn đường đi được, **luôn dương**, không phụ thuộc chiều chuyển động.
> - **Độ dịch chuyển ($\vec{d}$):** Chỉ quan tâm **điểm đầu và điểm cuối**. Khi vật chuyển động khép kín về lại vị trí ban đầu thì $d = 0$, nhưng $s > 0$.
> - **Khi nào $s = d$?** Chỉ khi vật đi **thẳng, không đổi chiều và theo chiều dương** (thường đạt được bằng cách chọn chiều dương trùng chiều chuyển động). Nếu vật quay đầu hoặc đi ngược chiều dương thì $s \ne d$.
> - **Lỗi sai thường gặp:** Quên đổi dấu âm cho đoạn chuyển động ngược chiều dương khi tính $d = d_1 + d_2$, hoặc nhầm lẫn cộng đại số trực tiếp $d_1 + d_2$ khi hai chuyển động vuông góc (phải dùng Pythagore $\sqrt{d_1^2 + d_2^2}$).

---
[⬅ Quay lại danh mục chương](./README.md)
