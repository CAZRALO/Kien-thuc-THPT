# 📌 Chủ Đề: Cân Bằng Và Momen Lực

> **Chương trình:** Vật Lí 10 (GDPT 2018)  
> **Chương III: Động Lực Học - Các Định Luật Newton**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Phát biểu được khái niệm momen lực, cánh tay đòn và ý nghĩa vật lí của chúng trong chuyển động quay.
- Hiểu được khái niệm ngẫu lực và cách tính momen của ngẫu lực.
- Trình bày và áp dụng được quy tắc momen lực cũng như điều kiện cân bằng tổng quát của vật rắn.
- Giải thành thạo các bài toán đòn bẩy, thanh tựa tường hoặc vật rắn quay quanh trục cố định.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Momen lực đối với một trục quay
- **Ý nghĩa:** Momen lực là đại lượng vật lí đặc trưng cho tác dụng làm quay của lực quanh một trục quay cố định. Tác dụng làm quay phụ thuộc vào cả độ lớn của lực và khoảng cách từ trục quay đến giá của lực.
- **Cánh tay đòn ($d$):** Là độ dài đoạn vuông góc kẻ từ trục quay $O$ tới đường thẳng chứa giá của lực $\vec{F}$. Nếu giá của lực đi qua trục quay ($d = 0$) thì lực đó không có tác dụng làm quay ($M = 0$).

### 2. Ngẫu lực và Momen của ngẫu lực
- **Định nghĩa ngẫu lực:** Là hệ gồm hai lực song song, ngược chiều, cùng độ lớn, tác dụng vào cùng một vật rắn nhưng có giá nằm trên hai đường thẳng phân biệt.
- **Tác dụng cơ học:** Hợp lực của ngẫu lực luôn bằng không ($\vec{F}_1 + \vec{F}_2 = \vec{0}$), nên ngẫu lực không làm thay đổi chuyển động tịnh tiến mà chỉ gây ra tác dụng làm quay thuần túy (như khi vặn vô lăng xe hay mở van nước).
- **Tính chất đặc biệt:** Momen của ngẫu lực có giá trị hoàn toàn không phụ thuộc vào vị trí trục quay (miễn là trục quay vuông góc với mặt phẳng chứa hai lực).

### 3. Quy tắc momen lực và Điều kiện cân bằng của vật rắn
- **Quy tắc momen lực:** Để một vật rắn có trục quay cố định nằm cân bằng, tổng các momen lực có xu hướng làm vật quay theo chiều kim đồng hồ phải bằng tổng các momen lực có xu hướng làm vật quay theo chiều ngược kim đồng hồ.
- **Điều kiện cân bằng tổng quát của vật rắn tự do:** Một vật rắn hoàn toàn cân bằng (không tịnh tiến và không quay) khi thỏa mãn đồng thời hai điều kiện:
  1. Tổng vectơ các lực tác dụng lên vật bằng không ($\sum \vec{F} = \vec{0}$).
  2. Tổng momen lực tác dụng lên vật đối với một trục quay bất kì bằng không ($\sum M_{\text{cùng}} = \sum M_{\text{ngược}}$).

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Khái niệm / Quy tắc | Công thức chuẩn | Chú thích kí hiệu và đơn vị (SI) |
| :--- | :---: | :--- |
| **Momen lực** | $$M = F \cdot d$$ | $M$: momen lực ($\text{N}\cdot\text{m}$); $F$: độ lớn lực ($\text{N}$); $d$: cánh tay đòn ($\text{m}$) |
| **Cánh tay đòn khi lực nghiêng góc $\alpha$** | $$d = OA \cdot \sin\alpha$$ | $OA$: khoảng cách từ trục quay $O$ đến điểm đặt lực ($\text{m}$); $\alpha = (\widehat{OA, \vec{F}})$ |
| **Momen của ngẫu lực** | $$M = F \cdot d$$ | $F$: độ lớn mỗi lực ($\text{N}$); $d$: khoảng cách giữa hai giá của hai lực ($\text{m}$) |
| **Quy tắc momen lực** | $$\sum M_{\text{cùng chiều KĐH}} = \sum M_{\text{ngược chiều KĐH}}$$ | KĐH: chiều kim đồng hồ |
| **Điều kiện cân bằng tổng quát** | $$\sum \vec{F} = \vec{0} \quad \text{và} \quad \sum M = 0$$ | Đảm bảo vật đứng yên cả về tịnh tiến lẫn quay |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Cân Bằng Và Momen Lực"] --> B["Momen lực: M = F.d"]
    A --> C["Ngẫu lực"]
    A --> D["Điều kiện cân bằng vật rắn"]
    B --> B1["d là khoảng cách từ O tới giá lực"]
    B --> B2["Đơn vị: N.m"]
    C --> C1["Hai lực //, ngược chiều, cùng độ lớn"]
    C --> C2["M = F.d, chỉ gây quay"]
    D --> D1["Tổng hợp lực = 0"]
    D --> D2["Tổng momen cùng = Tổng momen ngược"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" fill="#f8fafc" font-family="sans-serif" font-size="14" font-weight="bold" text-anchor="middle">Xác Định Cánh Tay Đòn Và Quy Tắc Momen Lực</text>

  <!-- Giá đỡ & Trục quay O -->
  <polygon points="210,175 230,145 250,175" fill="#334155" stroke="#94a3b8" stroke-width="1.5"/>
  <line x1="195" y1="175" x2="265" y2="175" stroke="#64748b" stroke-width="2"/>

  <!-- Thanh AB -->
  <line x1="75" y1="145" x2="435" y2="145" stroke="#38bdf8" stroke-width="6" stroke-linecap="round"/>
  <circle cx="230" cy="145" r="5" fill="#f59e0b"/>
  <text x="230" y="132" fill="#f59e0b" font-family="sans-serif" font-size="13" font-weight="bold" text-anchor="middle">O</text>

  <!-- Điểm A & Lực F1 thẳng đứng -->
  <circle cx="95" cy="145" r="4" fill="#f8fafc"/>
  <text x="95" y="132" fill="#cbd5e1" font-family="sans-serif" font-size="12" text-anchor="middle">A</text>
  <line x1="95" y1="145" x2="95" y2="230" stroke="#ef4444" stroke-width="3"/>
  <polygon points="90,230 95,242 100,230" fill="#ef4444"/>
  <text x="72" y="218" fill="#ef4444" font-family="sans-serif" font-size="13" font-weight="bold">F1</text>

  <!-- Cánh tay đòn d1 -->
  <line x1="95" y1="195" x2="230" y2="195" stroke="#94a3b8" stroke-width="1.5" stroke-dasharray="3,3"/>
  <text x="162" y="210" fill="#cbd5e1" font-family="sans-serif" font-size="12" text-anchor="middle">d1 = OA</text>

  <!-- Điểm B & Lực F2 xiên góc -->
  <circle cx="415" cy="145" r="4" fill="#f8fafc"/>
  <text x="415" y="132" fill="#cbd5e1" font-family="sans-serif" font-size="12" text-anchor="middle">B</text>
  <!-- Đường giá kéo dài của F2 -->
  <line x1="455" y1="68" x2="360" y2="255" stroke="#475569" stroke-width="1.5" stroke-dasharray="5,4"/>
  <!-- Vectơ F2 -->
  <line x1="415" y1="145" x2="375" y2="225" stroke="#22c55e" stroke-width="3"/>
  <polygon points="370,221 370,234 380,226" fill="#22c55e"/>
  <text x="362" y="210" fill="#22c55e" font-family="sans-serif" font-size="13" font-weight="bold">F2</text>

  <!-- Đường vuông góc d2 từ O tới giá F2 -->
  <line x1="230" y1="145" x2="377" y2="221" stroke="#f59e0b" stroke-width="2" stroke-dasharray="4,2"/>
  <text x="308" y="202" fill="#f59e0b" font-family="sans-serif" font-size="12" font-weight="bold">d2 = OB.sin(α)</text>

  <!-- Góc alpha -->
  <path d="M 390 145 A 25 25 0 0 0 403 168" fill="none" stroke="#cbd5e1" stroke-width="1.5"/>
  <text x="380" y="164" fill="#cbd5e1" font-family="sans-serif" font-size="11">α</text>

  <text x="270" y="264" fill="#cbd5e1" font-family="sans-serif" font-size="11" text-anchor="middle">Cân bằng quay: F1.d1 = F2.d2 (M_ngược = M_cùng)</text>
</svg>
<br><em>Hình 1: Cách xác định cánh tay đòn vuông góc từ trục quay O đến giá của lực và cân bằng momen.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Cân bằng vật rắn có trục quay cố định (Đòn bẩy, bập bênh)
- **Bước 1:** Xác định vị trí trục quay cố định $O$ và vẽ toàn bộ các lực tác dụng lên vật (kể cả trọng lực đặt tại trọng tâm nếu thanh có khối lượng đáng kể).
- **Bước 2:** Phân loại xu hướng làm quay của từng lực đối với trục $O$ (cùng chiều hay ngược chiều kim đồng hồ). Lưu ý lực có giá đi qua $O$ có momen bằng $0$.
- **Bước 3:** Tính chính xác cánh tay đòn $d_i$ của mỗi lực và lập phương trình $\sum M_{\text{cùng}} = \sum M_{\text{ngược}}$.

### Dạng 2: Cân bằng tổng quát của thanh tựa tường, thanh treo dây có bản lề
- **Bước 1:** Chọn trục quay tạm thời tại điểm đặt của ẩn lực chưa biết (thường là bản lề hoặc điểm tựa có ma sát) để triệt tiêu momen của các phản lực tại đó.
- **Bước 2:** Áp dụng quy tắc momen lực quanh trục vừa chọn để giải trực tiếp lực căng dây hoặc lực đỡ.
- **Bước 3:** Chiếu phương trình điều kiện cân bằng lực $\sum \vec{F} = \vec{0}$ lên hai trục $Ox, Oy$ vuông góc để tìm hai thành phần $R_x, R_y$ và độ lớn phản lực $R = \sqrt{R_x^2 + R_y^2}$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Một thanh nhẹ $AB$ đồng chất dài $1{,}2\text{ m}$ (bỏ qua khối lượng của thanh) được đặt trên một giá đỡ tại điểm tựa cố định $O$ cách đầu $A$ một đoạn $OA = 0{,}4\text{ m}$. Tại đầu $A$, người ta treo một vật tạo lực kéo thẳng đứng xuống dưới $F_1 = 60\text{ N}$. Hỏi phải tác dụng vào đầu $B$ một lực $F_2$ hướng thẳng đứng xuống dưới có độ lớn bằng bao nhiêu để thanh nằm cân bằng theo phương ngang?

**Lời giải:**
- Khi thanh nằm ngang, hai lực hướng thẳng đứng xuống dưới vuông góc với thanh nên cánh tay đòn chính là khoảng cách từ điểm đặt lực tới trục quay $O$:
  - $d_1 = OA = 0{,}4\text{ m}$ (làm thanh quay ngược chiều kim đồng hồ).
  - $d_2 = OB = AB - OA = 1{,}2 - 0{,}4 = 0{,}8\text{ m}$ (làm thanh quay cùng chiều kim đồng hồ).
- Áp dụng quy tắc momen lực đối với trục quay $O$:
  $$M_1 = M_2 \Leftrightarrow F_1 \cdot d_1 = F_2 \cdot d_2$$
  $$F_2 = \frac{F_1 \cdot d_1}{d_2} = \frac{60 \cdot 0{,}4}{0{,}8} = 30\text{ N}$$

### Ví dụ 2 (Vận dụng)
Một thanh đồng chất $AB$ có chiều dài $L = 2\text{ m}$ và khối lượng $m = 4\text{ kg}$. Đầu $A$ gắn vào tường thẳng đứng bằng một bản lề, đầu $B$ được giữ nằm ngang nhờ một dây nhẹ $BC$ buộc vào tường phía trên $A$ sao cho dây hợp với thanh một góc $\alpha = 30^\circ$. Lấy $g = 10\text{ m/s}^2$. Tính lực căng dây $T$ và độ lớn phản lực $R$ của bản lề tác dụng lên thanh tại $A$.

**Lời giải:**
- Các lực tác dụng lên thanh gồm: trọng lực $\vec{P}$ đặt tại trung điểm $G$ ($AG = L/2 = 1\text{ m}$), lực căng dây $\vec{T}$ đặt tại $B$ hướng theo dây về phía $C$, và phản lực $\vec{R}$ của bản lề đặt tại $A$.
- Trọng lượng của thanh: $P = mg = 4 \cdot 10 = 40\text{ N}$.
- Chọn trục quay tại bản lề $A$ (momen của phản lực $\vec{R}$ bằng $0$):
  - Cánh tay đòn của trọng lực: $d_P = AG = 1\text{ m}$ (làm thanh quay cùng chiều kim đồng hồ).
  - Cánh tay đòn của lực căng dây: $d_T = AB \cdot \sin 30^\circ = 2 \cdot 0{,}5 = 1\text{ m}$ (làm thanh quay ngược chiều kim đồng hồ).
- Áp dụng quy tắc momen quanh $A$:
  $$T \cdot d_T = P \cdot d_P \Rightarrow T \cdot 1 = 40 \cdot 1 \Rightarrow T = 40\text{ N}$$
- Áp dụng điều kiện cân bằng lực $\vec{R} + \vec{P} + \vec{T} = \vec{0}$ trên hệ trục $Ox$ (ngang, hướng từ tường ra ngoài) và $Oy$ (thẳng đứng, hướng lên):
  - Chiếu lên $Ox$: $R_x - T\cos 30^\circ = 0 \Rightarrow R_x = 40 \cdot \frac{\sqrt{3}}{2} = 20\sqrt{3}\text{ N}$.
  - Chiếu lên $Oy$: $R_y + T\sin 30^\circ - P = 0 \Rightarrow R_y = 40 - 40 \cdot 0{,}5 = 20\text{ N}$.
- Độ lớn phản lực của bản lề tác dụng lên đầu $A$ là:
  $$R = \sqrt{R_x^2 + R_y^2} = \sqrt{(20\sqrt{3})^2 + 20^2} = \sqrt{1200 + 400} = 40\text{ N}$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo giải nhanh & Bẫy cần tránh:**
> 1. **Sai lầm hay gặp về cánh tay đòn:** Cánh tay đòn $d$ **không** phải là khoảng cách từ $O$ đến điểm đặt lực nếu lực không vuông góc với thanh; luôn phải lấy hình chiếu vuông góc $d = OA \sin\alpha$.
> 2. **Bỏ qua trọng lượng thanh:** Đọc kĩ đề xem thanh là "thanh nhẹ" (bỏ qua $\vec{P}$) hay "thanh đồng chất có khối lượng $m$" (phải vẽ thêm $\vec{P}$ tại trung điểm của thanh!).
> 3. **Mẹo chọn trục quay thông minh:** Khi có nhiều ẩn lực chưa biết (như phản lực tại bản lề gồm cả $R_x, R_y$), hãy đặt trục quay ngay tại điểm đặt của ẩn lực đó để loại bỏ chúng khỏi phương trình momen.

---
[⬅ Quay lại danh mục chương](./README.md)
