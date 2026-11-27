# 📌 Chủ Đề: Giải Tam Giác Và Ứng Dụng Đo Đạc Thực Tế

> **Chương trình:** Toán Học 10 (GDPT 2018)  
> **Chương III: Hệ Thức Lượng Trong Tam Giác**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Hiểu rõ khái niệm giải tam giác và phân biệt được ba bài toán giải tam giác cơ bản.
- Thực hiện thành thạo các bước tính cạnh và góc còn lại của tam giác bằng định lí côsin và định lí sin.
- Vận dụng kiến thức giải tam giác để mô hình hóa và giải quyết các bài toán đo đạc chiều cao, khoảng cách trong thực tế.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Khái niệm giải tam giác
**Giải tam giác** là việc tìm số đo tất cả các cạnh và các góc còn lại của tam giác khi đã biết một số yếu tố ban đầu (thường gồm 3 yếu tố, trong đó có ít nhất 1 yếu tố độ dài cạnh).

### 2. Ba bài toán giải tam giác cơ bản
| Trường hợp | Yếu tố đã biết | Trình tự giải chuẩn |
| :--- | :--- | :--- |
| **TH1 (g-c-g / g-g-c)** | Biết 1 cạnh và 2 góc | 1. Tính góc thứ ba: $C = 180^\circ - (A + B)$.<br>2. Dùng **định lí sin** tính hai cạnh còn lại. |
| **TH2 (c-g-c)** | Biết 2 cạnh và góc xen giữa | 1. Dùng **định lí côsin** tính cạnh thứ ba.<br>2. Dùng **hệ quả định lí côsin** tính một góc còn lại, rồi lấy $180^\circ$ trừ đi để tìm góc cuối. |
| **TH3 (c-c-c)** | Biết độ dài 3 cạnh | 1. Kiểm tra bất đẳng thức tam giác.<br>2. Dùng **hệ quả định lí côsin** tính 2 góc (nên tính góc đối diện cạnh lớn nhất trước), suy ra góc thứ ba. |

### 3. Nguyên tắc mô hình hóa bài toán đo đạc thực tế
- **Bước 1:** Vẽ hình mô phỏng thực tế, chuyển vật thể cần đo (tháp, cây, khúc sông, tàu thuyền) thành các điểm và tam giác hình học.
- **Bước 2:** Phân biệt rõ **góc nâng** (góc hợp bởi tia nhìn hướng lên và phương ngang) và **góc hạ** (góc hợp bởi tia nhìn hướng xuống và phương ngang).
- **Bước 3:** Chọn tam giác phụ chứa đoạn thẳng cần đo (hoặc đoạn trung gian), giải tam giác rồi suy ra đại lượng thực tế kèm đơn vị đo.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

- **Tổng ba góc trong tam giác:** $\widehat{A} + \widehat{B} + \widehat{C} = 180^\circ$.
- **Công thức giải tam giác theo góc - cạnh:**
  $$a = \sqrt{b^2 + c^2 - 2bc\cos A} \qquad ; \qquad \cos A = \frac{b^2 + c^2 - a^2}{2bc}$$
  $$\frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C} \implies b = \frac{a\sin B}{\sin A}$$
- **Công thức tam giác vuông hỗ trợ đo chiều cao ($h$):**
  $$h = d \cdot \tan\alpha \quad (\text{khi biết khoảng cách ngang } d) \qquad ; \qquad h = l \cdot \sin\beta \quad (\text{khi biết cạnh huyền } l)$$

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Bài toán thực tế đo đạc"] --> B["Dựng hình tam giác mô phỏng"]
    B --> C{"Đo được trực tiếp hay gián tiếp?"}
    C -- "1 cạnh + 2 góc (đo khoảng cách)" --> D["Dùng tổng 3 góc và định lí sin"]
    C -- "2 cạnh + góc xen giữa (vượt chướng ngại)" --> E["Dùng định lí côsin"]
    D --> F["Tính cạnh trung gian rồi tính chiều cao h"]
    E --> F
    F --> G["Kết luận kèm đơn vị và làm tròn hợp lí"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <line x1="40" y1="230" x2="500" y2="230" stroke="#64748b" stroke-width="2"/>
  <rect x="415" y="70" width="22" height="160" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/>
  <polygon points="410,70 442,70 426,45" fill="#38bdf8"/>
  <line x1="90" y1="230" x2="426" y2="45" stroke="#f59e0b" stroke-width="2" stroke-dasharray="5,4"/>
  <line x1="250" y1="230" x2="426" y2="45" stroke="#22c55e" stroke-width="2.2"/>
  <polyline points="413,230 413,217 426,217" fill="none" stroke="#38bdf8" stroke-width="1.5"/>
  <path d="M 135 230 A 45 45 0 0 0 129 208" fill="none" stroke="#f59e0b" stroke-width="2"/>
  <path d="M 288 230 A 38 38 0 0 0 276 202" fill="none" stroke="#22c55e" stroke-width="2"/>
  <circle cx="90" cy="230" r="4.5" fill="#f59e0b"/>
  <circle cx="250" cy="230" r="4.5" fill="#22c55e"/>
  <circle cx="426" cy="230" r="4.5" fill="#38bdf8"/>
  <circle cx="426" cy="45" r="4.5" fill="#ef4444"/>
  <text x="84" y="250" fill="#f59e0b" font-size="14" font-weight="bold" font-family="sans-serif">A</text>
  <text x="244" y="250" fill="#22c55e" font-size="14" font-weight="bold" font-family="sans-serif">B</text>
  <text x="421" y="250" fill="#38bdf8" font-size="14" font-weight="bold" font-family="sans-serif">C</text>
  <text x="434" y="48" fill="#ef4444" font-size="14" font-weight="bold" font-family="sans-serif">D</text>
  <text x="155" y="248" fill="#cbd5e1" font-size="12" font-family="sans-serif">AB = d</text>
  <text x="138" y="221" fill="#f59e0b" font-size="12" font-family="sans-serif">α</text>
  <text x="292" y="218" fill="#22c55e" font-size="12" font-family="sans-serif">β &gt; α</text>
  <text x="448" y="148" fill="#38bdf8" font-size="13" font-weight="bold" font-family="sans-serif">h = CD</text>
  <text x="48" y="45" fill="#e2e8f0" font-size="13" font-weight="bold" font-family="sans-serif">Đo chiều cao tháp không tới được chân C:</text>
  <text x="48" y="68" fill="#94a3b8" font-size="12" font-family="sans-serif">1. Giải ΔABD biết AB, α, (180° - β) để tìm BD</text>
  <text x="48" y="88" fill="#94a3b8" font-size="12" font-family="sans-serif">2. Trong ΔBCD vuông tại C: h = BD . sin(β)</text>
</svg>
<br><em>Hình 3: Sơ đồ đo chiều cao tháp không tới được chân bằng hai vị trí ngắm A và B</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

- **Dạng 1: Giải tam giác thuần túy**
  + *Phương pháp:* Xác định đúng trường hợp (TH1, TH2 hay TH3). Khi đã có 3 cạnh, luôn dùng **hệ quả định lí côsin** để tìm góc nhằm xác định chính xác góc nhọn hay góc tù, tránh sai sót dấu của sin.
- **Dạng 2: Bài toán đo chiều cao vật thể không tới được chân**
  + *Phương pháp:* Chọn 2 điểm ngắm $A, B$ thẳng hàng với chân tháp $C$ cách nhau đoạn $d$. Xét tam giác phụ $ABD$ (với $\widehat{ADB} = \beta - \alpha$) để tìm cạnh $BD = \dfrac{d\sin\alpha}{\sin(\beta - \alpha)}$, sau đó tính $h = BD\sin\beta$.
- **Dạng 3: Bài toán đo khoảng cách qua chướng ngại vật (sông, hồ, núi)**
  + *Phương pháp:* Chọn một điểm quan sát thứ ba $C$ sao cho đo được khoảng cách $CA, CB$ và góc $\widehat{ACB}$, rồi áp dụng trực tiếp định lí côsin (hoặc chọn 2 điểm cùng phía $B, C$ đo được $BC$ và 2 góc rồi dùng định lí sin).

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 *(Nhận biết - Thông hiểu)*
Giải tam giác $ABC$ biết $a = 10$, $b = 16$ và $\widehat{C} = 60^\circ$ *(làm tròn số đo góc đến hai chữ số thập phân theo đơn vị độ)*.

**Lời giải:**
Áp dụng định lí côsin, ta tính độ dài cạnh $c$:
$$c^2 = a^2 + b^2 - 2ab\cos C = 10^2 + 16^2 - 2 \cdot 10 \cdot 16 \cdot \cos 60^\circ = 100 + 256 - 160 = 196 \implies c = 14.$$
Áp dụng hệ quả định lí côsin để tính $\widehat{A}$:
$$\cos A = \frac{b^2 + c^2 - a^2}{2bc} = \frac{16^2 + 14^2 - 10^2}{2 \cdot 16 \cdot 14} = \frac{256 + 196 - 100}{448} = \frac{352}{448} = \frac{11}{14} \implies \widehat{A} \approx 38{,}21^\circ.$$
Số đo góc còn lại:
$$\widehat{B} = 180^\circ - (\widehat{A} + \widehat{C}) \approx 180^\circ - (38{,}21^\circ + 60^\circ) = 81{,}79^\circ.$$
Vậy tam giác $ABC$ có $c = 14$, $\widehat{A} \approx 38{,}21^\circ$, $\widehat{B} \approx 81{,}79^\circ$.

### Ví dụ 2 *(Vận dụng - Thực tế)*
Để đo chiều cao $CD$ của một ngọn tháp không tới được chân tháp $C$, người ta chọn hai điểm $A, B$ thẳng hàng với $C$ trên mặt đất phẳng ($B$ nằm giữa $A$ và $C$) cách nhau $AB = 40\text{ m}$. Đặt giác kế tại $A$ và $B$ (bỏ qua chiều cao giác kế), người ta đo được góc nâng nhìn lên đỉnh tháp $D$ lần lượt là $\widehat{CAD} = 30^\circ$ và $\widehat{CBD} = 60^\circ$. Tính chiều cao $CD$ của ngọn tháp.

**Lời giải:**
Xét $\triangle ABD$:
- Ta có $\widehat{ABD} = 180^\circ - \widehat{CBD} = 180^\circ - 60^\circ = 120^\circ$.
- Suy ra $\widehat{ADB} = 180^\circ - (\widehat{DAB} + \widehat{ABD}) = 180^\circ - (30^\circ + 120^\circ) = 30^\circ$.

Do $\widehat{ADB} = \widehat{DAB} = 30^\circ$ nên $\triangle ABD$ cân tại $B$, suy ra $BD = AB = 40\text{ m}$.  
*(Hoặc dùng định lí sin: $\dfrac{BD}{\sin 30^\circ} = \dfrac{AB}{\sin 30^\circ} \Rightarrow BD = 40\text{ m}$).*  
Xét $\triangle BCD$ vuông tại $C$:
$$CD = BD \cdot \sin 60^\circ = 40 \cdot \frac{\sqrt{3}}{2} = 20\sqrt{3}\text{ (m)} \approx 34{,}64\text{ m}.$$
Vậy chiều cao của ngọn tháp là $20\sqrt{3}\text{ m}$ (xấp xỉ $34{,}64\text{ m}$).

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Kinh nghiệm thực chiến khi giải tam giác:**  
> 1. Nếu đề cho chiều cao giác kế $h_0$ (ví dụ mắt người cao $1{,}5\text{ m}$), nhớ **cộng thêm $h_0$** vào kết quả cuối cùng!  
> 2. Khi giải tam giác bằng định lí côsin trường hợp biết 3 cạnh, luôn ưu tiên tìm **góc đối diện với cạnh lớn nhất** trước vì tam giác có tối đa một góc tù.  
> 3. Công thức giải nhanh bài toán hai góc nâng $\alpha < \beta$ cách nhau đoạn $d$: $h = \dfrac{d}{\cot\alpha - \cot\beta}$.

---
[⬅ Quay lại danh mục chương](./README.md)
