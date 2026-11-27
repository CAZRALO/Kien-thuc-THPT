# 📌 Chủ Đề: Giao Thoa Sóng

> **Chương trình:** Vật Lí 11 (GDPT 2018)  
> **Chương II: Sóng Cơ và Sóng Âm**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Mô tả được hiện tượng giao thoa sóng qua thí nghiệm trên mặt nước và giải thích được sự tạo thành các vân giao thoa cực đại, cực tiểu.
- Phát biểu được điều kiện để hai sóng giao thoa được với nhau (hai nguồn kết hợp).
- Viết được công thức xác định vị trí các điểm cực đại, cực tiểu giao thoa khi hai nguồn dao động cùng pha (và mở rộng trường hợp ngược pha).
- Vận dụng tính toán biên độ sóng tổng hợp và đếm số vân cực đại, cực tiểu trong vùng giao thoa.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Hiện tượng giao thoa sóng
- **Khái niệm:** Giao thoa sóng là hiện tượng hai sóng kết hợp gặp nhau, tại một số vị trí hai sóng tăng cường lẫn nhau tạo nên **cực đại giao thoa**, tại một số vị trí khác hai sóng triệt tiêu lẫn nhau tạo nên **cực tiểu giao thoa**.
- **Hình ảnh vân giao thoa:** Trên mặt nước với hai nguồn điểm $S_1, S_2$, các đường nối những điểm dao động cực đại (hoặc cực tiểu) tạo thành các đường **hyperbol** nhận $S_1, S_2$ làm tiêu điểm (trừ đường trung trực khi hai nguồn cùng pha là đường thẳng).

### 2. Điều kiện giao thoa (Hai nguồn kết hợp)
Để xảy ra hiện tượng giao thoa ổn định, hai nguồn sóng phải là **hai nguồn kết hợp**, nghĩa là chúng phải:
1. Dao động **cùng phương**.
2. Có **cùng tần số** (cùng chu kì).
3. Có **hiệu số pha không đổi theo thời gian**.

*(Hai nguồn có cùng tần số và cùng pha ban đầu là trường hợp đặc biệt phổ biến của hai nguồn kết hợp, gọi là hai nguồn đồng bộ).*

### 3. Bản chất vật lí tại điểm $M$ trong vùng giao thoa
Xét hai nguồn kết hợp $S_1, S_2$ dao động cùng pha với phương trình $u_1 = u_2 = A \cos(\omega t)$. Điểm $M$ cách hai nguồn những khoảng $d_1 = MS_1$ và $d_2 = MS_2$:
- Hai sóng truyền tới $M$ có độ lệch pha $\Delta\varphi_M = \frac{2\pi(d_2 - d_1)}{\lambda}$.
- **Nếu hai sóng tới $M$ cùng pha** ($\Delta\varphi_M = 2k\pi$): chúng tăng cường lẫn nhau $\Rightarrow$ $M$ là **cực đại giao thoa**.
- **Nếu hai sóng tới $M$ ngược pha** ($\Delta\varphi_M = (2k+1)\pi$): chúng triệt tiêu lẫn nhau $\Rightarrow$ $M$ là **cực tiểu giao thoa**.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

Cho hai nguồn kết hợp $S_1, S_2$ **cùng pha**, cùng biên độ $A$, bước sóng $\lambda$:

| Nội dung | Công thức | Điều kiện & Ghi chú |
| :--- | :--- | :--- |
| **Phương trình giao thoa tại $M$** | $$u_M = 2A \cos\left[\frac{\pi(d_2 - d_1)}{\lambda}\right] \cos\left[\omega t - \frac{\pi(d_1 + d_2)}{\lambda}\right]$$ | $d_1, d_2$ ($\text{m}$) là khoảng cách từ $M$ đến $S_1, S_2$ |
| **Biên độ sóng tổng hợp tại $M$** | $$A_M = 2A \left\lvert \cos\left[\frac{\pi(d_2 - d_1)}{\lambda}\right] \right\rvert$$ | Trường hợp tổng quát $A_1 \neq A_2$: $A_M = \sqrt{A_1^2 + A_2^2 + 2A_1 A_2 \cos\Delta\varphi_M}$ |
| **Vị trí cực đại giao thoa** | $$d_2 - d_1 = k\lambda$$ | $k \in \mathbb{Z}$ ($k = 0, \pm 1, \pm 2, \dots$), $A_{\max} = 2A$ |
| **Vị trí cực tiểu giao thoa** | $$d_2 - d_1 = \left(k + \frac{1}{2}\right)\lambda$$ | $k \in \mathbb{Z}$ ($k = 0, \pm 1, \pm 2, \dots$), $A_{\min} = 0$ |
| **Khoảng cách giữa các vân trên $S_1 S_2$** | $$\Delta x_{\text{CĐ-CĐ}} = \Delta x_{\text{CT-CT}} = \frac{\lambda}{2}$$ | Khoảng cách giữa cực đại và cực tiểu kề nhau là $\frac{\lambda}{4}$ |

*(Mở rộng: Nếu hai nguồn **ngược pha**, điều kiện cực đại là $d_2 - d_1 = \left(k + \frac{1}{2}\right)\lambda$ và cực tiểu là $d_2 - d_1 = k\lambda$).*

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart LR
    A["Hai nguồn kết hợp S1, S2"] --> B["Cùng phương, cùng tần số, hiệu pha không đổi"]
    B --> C["Xét điểm M có hiệu đường đi d2 - d1"]
    C --> D["Hai nguồn cùng pha"]
    D --> D1["Cực đại: d2 - d1 = k.lambda"]
    D --> D2["Cực tiểu: d2 - d1 = k+0.5 lambda"]
    C --> E["Trên đoạn nối S1S2"]
    E --> E1["Hai cực đại liên tiếp cách nhau lambda/2"]
    E --> E2["Đếm số vân: d2 - d1 nằm trong khoảng (-S1S2, S1S2)"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="26" fill="#f8fafc" font-family="sans-serif" font-size="14" font-weight="bold" text-anchor="middle">HÌNH ẢNH VÂN GIAO THOA (HAI NGUỒN CÙNG PHA S1, S2)</text>
  <!-- Trục S1S2 -->
  <line x1="60" y1="220" x2="480" y2="220" stroke="#64748b" stroke-width="1.5"/>
  <!-- Trung trực k = 0 (cực đại) -->
  <line x1="270" y1="45" x2="270" y2="235" stroke="#22c55e" stroke-width="2.5"/>
  <text x="270" y="254" fill="#22c55e" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">CĐ (k=0)</text>
  <!-- Các đường hyperbol cực đại k = +-1, +-2 -->
  <path d="M 225 220 Q 210 130 165 45" fill="none" stroke="#22c55e" stroke-width="2"/>
  <path d="M 315 220 Q 330 130 375 45" fill="none" stroke="#22c55e" stroke-width="2"/>
  <path d="M 180 220 Q 150 140 85 55" fill="none" stroke="#22c55e" stroke-width="2"/>
  <path d="M 360 220 Q 390 140 455 55" fill="none" stroke="#22c55e" stroke-width="2"/>
  <!-- Các đường hyperbol cực tiểu (nét đứt) -->
  <path d="M 247.5 220 Q 240 130 218 45" fill="none" stroke="#ef4444" stroke-width="1.8" stroke-dasharray="5,4"/>
  <path d="M 292.5 220 Q 300 130 322 45" fill="none" stroke="#ef4444" stroke-width="1.8" stroke-dasharray="5,4"/>
  <path d="M 202.5 220 Q 180 135 125 48" fill="none" stroke="#ef4444" stroke-width="1.8" stroke-dasharray="5,4"/>
  <path d="M 337.5 220 Q 360 135 415 48" fill="none" stroke="#ef4444" stroke-width="1.8" stroke-dasharray="5,4"/>
  <!-- Nguồn S1 và S2 -->
  <circle cx="150" cy="220" r="6" fill="#38bdf8"/>
  <text x="150" y="244" fill="#38bdf8" font-family="sans-serif" font-size="13" font-weight="bold" text-anchor="middle">S1</text>
  <circle cx="390" cy="220" r="6" fill="#38bdf8"/>
  <text x="390" y="244" fill="#38bdf8" font-family="sans-serif" font-size="13" font-weight="bold" text-anchor="middle">S2</text>
  <!-- Điểm M minh họa d1, d2 -->
  <circle cx="210" cy="115" r="5" fill="#f59e0b"/>
  <text x="200" y="108" fill="#f59e0b" font-family="sans-serif" font-size="12" font-weight="bold">M</text>
  <line x1="150" y1="220" x2="210" y2="115" stroke="#f59e0b" stroke-width="1.2" stroke-dasharray="3,2"/>
  <line x1="390" y1="220" x2="210" y2="115" stroke="#f59e0b" stroke-width="1.2" stroke-dasharray="3,2"/>
  <text x="163" y="165" fill="#f59e0b" font-family="sans-serif" font-size="11">d1</text>
  <text x="315" y="165" fill="#f59e0b" font-family="sans-serif" font-size="11">d2</text>
  <!-- Chú thích -->
  <line x1="30" y1="48" x2="55" y2="48" stroke="#22c55e" stroke-width="2.5"/>
  <text x="62" y="52" fill="#cbd5e1" font-family="sans-serif" font-size="11">Vân cực đại</text>
  <line x1="30" y1="68" x2="55" y2="68" stroke="#ef4444" stroke-width="1.8" stroke-dasharray="5,4"/>
  <text x="62" y="72" fill="#cbd5e1" font-family="sans-serif" font-size="11">Vân cực tiểu</text>
</svg>
<br><em>Hình 2: Hệ vân hyperbol cực đại (nét liền) và cực tiểu (nét đứt) của hai nguồn đồng bộ $S_1, S_2$.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Xác định tính chất cực đại/cực tiểu và biên độ tại điểm $M$
- **Phương pháp:**
  - Tính bước sóng $\lambda = \frac{v}{f}$.
  - Lập tỉ số $k = \frac{d_2 - d_1}{\lambda}$ (với hai nguồn cùng pha).
  - Nếu $k$ là số nguyên $\Rightarrow M$ thuộc vân cực đại bậc $|k|$. Nếu $k$ là số bán nguyên ($\pm 0{,}5; \pm 1{,}5; \dots$) $\Rightarrow M$ thuộc vân cực tiểu.
  - Trường hợp bất kì: tính $A_M = 2A \left|\cos\frac{\pi(d_2 - d_1)}{\lambda}\right|$.

### Dạng 2: Đếm số điểm cực đại, cực tiểu trên đoạn thẳng $S_1 S_2$ (hoặc trên đoạn $MN$)
- **Phương pháp:**
  - Với mọi điểm thuộc đoạn $S_1 S_2$ (không tính hai nguồn): $-S_1 S_2 < d_2 - d_1 < S_1 S_2$.
  - **Cực đại:** $-S_1 S_2 < k\lambda < S_1 S_2 \Leftrightarrow -\frac{S_1 S_2}{\lambda} < k < \frac{S_1 S_2}{\lambda}$. Đếm các giá trị $k \in \mathbb{Z}$.
  - **Cực tiểu:** $-\frac{S_1 S_2}{\lambda} - 0{,}5 < k < \frac{S_1 S_2}{\lambda} - 0{,}5$. Đếm các giá trị $k \in \mathbb{Z}$.
  - Tổng quát trên đoạn $AB$ bất kì: kẹp giá trị $d_2 - d_1$ giữa $(d_{2A} - d_{1A})$ và $(d_{2B} - d_{1B})$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Trong thí nghiệm giao thoa sóng trên mặt nước, hai nguồn kết hợp $S_1, S_2$ dao động cùng pha với tần số $f = 20\text{ Hz}$. Tốc độ truyền sóng trên mặt nước là $v = 40\text{ cm/s}$. Điểm $M$ trên mặt nước cách $S_1$ và $S_2$ lần lượt là $d_1 = 15\text{ cm}$ và $d_2 = 21\text{ cm}$. Hỏi $M$ nằm trên vân cực đại hay cực tiểu thứ mấy kể từ đường trung trực?

**Lời giải:**
- Bước sóng: $\lambda = \frac{v}{f} = \frac{40}{20} = 2\text{ cm}$.
- Xét tỉ số hiệu đường đi trên bước sóng:
  $$k = \frac{d_2 - d_1}{\lambda} = \frac{21 - 15}{2} = 3$$
- Vì $k = 3 \in \mathbb{Z}$ và hai nguồn cùng pha nên $M$ nằm trên **vân cực đại bậc $3$** kể từ đường trung trực ($k = 0$).

### Ví dụ 2 (Vận dụng)
Hai nguồn kết hợp $S_1, S_2$ trên mặt nước cách nhau $S_1 S_2 = 13\text{ cm}$, dao động cùng pha với bước sóng $\lambda = 3\text{ cm}$.
a) Tính số điểm dao động với biên độ cực đại và số điểm đứng yên (cực tiểu) trên đoạn thẳng $S_1 S_2$ (không kể hai nguồn).  
b) Tìm khoảng cách ngắn nhất từ một điểm cực đại trên $S_1 S_2$ đến nguồn $S_1$.

**Lời giải:**
- a) Với các điểm trên đoạn $S_1 S_2$ (không kể $S_1, S_2$), ta có $-13 < d_2 - d_1 < 13\text{ (cm)}$.
  - Số cực đại: $-13 < 3k < 13 \Leftrightarrow -4{,}33 < k < 4{,}33$.
    Vì $k \in \mathbb{Z} \Rightarrow k \in \{-4; -3; -2; -1; 0; 1; 2; 3; 4\} \Rightarrow$ Có **$9$ điểm cực đại**.
  - Số cực tiểu: $-13 < (k + 0{,}5)\cdot 3 < 13 \Leftrightarrow -4{,}83 < k < 3{,}83$.
    Vì $k \in \mathbb{Z} \Rightarrow k \in \{-4; -3; -2; -1; 0; 1; 2; 3\} \Rightarrow$ Có **$8$ điểm cực tiểu**.
- b) Cực đại gần $S_1$ nhất ứng với $k_{\max} = 4$ (khi $d_2 - d_1 = 4\lambda = 12\text{ cm}$):
  Ta có hệ: $\begin{cases} d_2 + d_1 = 13 \\ d_2 - d_1 = 12 \end{cases} \Rightarrow d_1 = \frac{13 - 12}{2} = 0{,}5\text{ cm}$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Hai nguồn cùng pha:** Đường trung trực là **cực đại bậc $0$**; số cực đại trên đoạn $S_1 S_2$ luôn là **số lẻ**, số cực tiểu luôn là **số chẵn**.
> - **Khoảng cách trên đoạn nối hai nguồn:** Hai cực đại (hoặc hai cực tiểu) liên tiếp cách nhau $\frac{\lambda}{2}$; cực đại và cực tiểu kề nhau cách nhau $\frac{\lambda}{4}$.
> - **Lỗi thường gặp:** Quên kiểm tra xem đề cho hai nguồn **cùng pha** hay **ngược pha** (ngược pha thì điều kiện cực đại và cực tiểu đảo ngược nhau); hoặc lấy dấu $\le$ ở hai đầu $S_1, S_2$ khi đếm vân (thường không tính hai nguồn).

---
[⬅ Quay lại danh mục chương](./README.md)
