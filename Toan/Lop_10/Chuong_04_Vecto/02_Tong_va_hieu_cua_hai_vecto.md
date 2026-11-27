# 📌 Chủ Đề: Tổng và Hiệu của Hai Vectơ

> **Chương trình:** Toán Học 10 (GDPT 2018)  
> **Chương IV: Vectơ và Các Phép Toán**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Hiểu định nghĩa tổng, hiệu của hai vectơ và khái niệm vectơ đối của một vectơ.
- Nắm vững và vận dụng thành thạo quy tắc ba điểm, quy tắc hình bình hành và quy tắc hiệu trong biến đổi biểu thức vectơ.
- Tính được độ dài của vectơ tổng, vectơ hiệu và giải quyết các bài toán thực tế về tổng hợp lực, tổng hợp vận tốc.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Tổng của hai vectơ
- **Định nghĩa:** Cho hai vectơ $\vec{a}$ và $\vec{b}$. Lấy một điểm $A$ tuỳ ý, vẽ $\vec{AB} = \vec{a}$ và $\vec{BC} = \vec{b}$. Khi đó vectơ $\vec{AC}$ được gọi là **tổng của hai vectơ** $\vec{a}$ và $\vec{b}$, kí hiệu là $\vec{a} + \vec{b}$.
- **Tính chất của phép cộng vectơ:** Với ba vectơ $\vec{a}, \vec{b}, \vec{c}$ tuỳ ý:
  - Tính chất giao hoán: $\vec{a} + \vec{b} = \vec{b} + \vec{a}$.
  - Tính chất kết hợp: $(\vec{a} + \vec{b}) + \vec{c} = \vec{a} + (\vec{b} + \vec{c})$.
  - Tính chất của vectơ không: $\vec{a} + \vec{0} = \vec{0} + \vec{a} = \vec{a}$.

### 2. Quy tắc ba điểm và quy tắc hình bình hành
- **Quy tắc ba điểm (cộng nối tiếp):** Với ba điểm $A, B, C$ bất kì, ta luôn có:
  $$\vec{AB} + \vec{BC} = \vec{AC}$$
- **Quy tắc hình bình hành:** Nếu $ABCD$ là hình bình hành thì:
  $$\vec{AB} + \vec{AD} = \vec{AC}$$

### 3. Vectơ đối và hiệu của hai vectơ
- **Vectơ đối:** Vectơ có cùng độ dài và ngược hướng với vectơ $\vec{a}$ được gọi là vectơ đối của $\vec{a}$, kí hiệu là $-\vec{a}$.
  - Vectơ đối của $\vec{AB}$ là $\vec{BA}$, tức là $-\vec{AB} = \vec{BA}$.
  - Vectơ đối của $\vec{0}$ là chính nó.
  - Tổng của hai vectơ đối nhau luôn bằng $\vec{0}$: $\vec{a} + (-\vec{a}) = \vec{0}$.
- **Hiệu của hai vectơ:** Hiệu của hai vectơ $\vec{a}$ và $\vec{b}$ là tổng của vectơ $\vec{a}$ với vectơ đối của $\vec{b}$:
  $$\vec{a} - \vec{b} = \vec{a} + (-\vec{b})$$
- **Quy tắc hiệu (chung gốc):** Với ba điểm $O, A, B$ bất kì, ta luôn có:
  $$\vec{OA} - \vec{OB} = \vec{BA}$$

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Tên Quy Tắc / Tính Chất | Công Thức Toán Học | Ý Nghĩa & Điều Kiện Áp Dụng |
|:---|:---|:---|
| **Quy tắc ba điểm** | $\vec{AB} + \vec{BC} = \vec{AC}$ | Điểm cuối vectơ trước trùng điểm đầu vectơ sau |
| **Quy tắc nối tiếp mở rộng** | $\vec{A_1A_2} + \vec{A_2A_3} + \dots + \vec{A_{n-1}A_n} = \vec{A_1A_n}$ | Dùng để rút gọn tổng nhiều vectơ nối đuôi |
| **Quy tắc hình bình hành** | $\vec{AB} + \vec{AD} = \vec{AC}$ | $ABCD$ là hình bình hành ($AC$ là đường chéo chung gốc $A$) |
| **Hai vectơ đối nhau** | $\vec{AB} + \vec{BA} = \vec{0} \iff \vec{AB} = -\vec{BA}$ | Đổi chiều vectơ cần đặt dấu trừ phía trước |
| **Quy tắc hiệu** | $\vec{OA} - \vec{OB} = \vec{BA}$ | Chung gốc $O$: lấy ngọn sau làm đầu, ngọn trước làm cuối |
| **Bất đẳng thức độ dài** | $\big\vert \,\vert \vec{a}\vert  - \vert \vec{b}\vert \,\big\vert  \le \vert \vec{a} + \vec{b}\vert  \le \vert \vec{a}\vert  + \vert \vec{b}\vert $ | Dấu $=$ bên phải khi cùng hướng; bên trái khi ngược hướng |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Phép cộng và hiệu hai vectơ"] --> B["Phép cộng: a + b"]
    A --> C["Phép trừ: a - b = a + (-b)"]
    B --> B1["Quy tắc ba điểm: AB + BC = AC"]
    B --> B2["Quy tắc hình bình hành: AB + AD = AC"]
    B --> B3["Tính chất: giao hoán, kết hợp, cộng với 0"]
    C --> C1["Vectơ đối: -AB = BA"]
    C --> C2["Quy tắc hiệu chung gốc: OA - OB = BA"]
    B1 --> D["Ứng dụng: Chứng minh đẳng thức và tính độ dài"]
    B2 --> D
    C2 --> D
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="arr-blue" viewBox="0 0 10 10" refX="7" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#38bdf8"/>
    </marker>
    <marker id="arr-green" viewBox="0 0 10 10" refX="7" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#22c55e"/>
    </marker>
    <marker id="arr-amber" viewBox="0 0 10 10" refX="7" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#f59e0b"/>
    </marker>
    <marker id="arr-red" viewBox="0 0 10 10" refX="7" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#ef4444"/>
    </marker>
  </defs>

  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>

  <!-- Bên trái: Quy tắc hình bình hành -->
  <text x="135" y="28" fill="#38bdf8" font-size="14" font-weight="bold" text-anchor="middle">Tổng Hai Vectơ (Hình Bình Hành)</text>
  <line x1="40" y1="210" x2="170" y2="210" stroke="#38bdf8" stroke-width="2.5" marker-end="url(#arr-blue)"/>
  <line x1="40" y1="210" x2="95" y2="100" stroke="#22c55e" stroke-width="2.5" marker-end="url(#arr-green)"/>
  <line x1="95" y1="100" x2="225" y2="100" stroke="#64748b" stroke-width="1.5" stroke-dasharray="4,4"/>
  <line x1="170" y1="210" x2="225" y2="100" stroke="#64748b" stroke-width="1.5" stroke-dasharray="4,4"/>
  <line x1="40" y1="210" x2="225" y2="100" stroke="#f59e0b" stroke-width="3" marker-end="url(#arr-amber)"/>
  <text x="26" y="220" fill="#f8fafc" font-size="13" font-weight="bold">A</text>
  <text x="176" y="220" fill="#f8fafc" font-size="13" font-weight="bold">B</text>
  <text x="232" y="102" fill="#f8fafc" font-size="13" font-weight="bold">C</text>
  <text x="82" y="94" fill="#f8fafc" font-size="13" font-weight="bold">D</text>
  <text x="105" y="230" fill="#38bdf8" font-size="12">AB</text>
  <text x="48" y="150" fill="#22c55e" font-size="12">AD</text>
  <text x="155" y="170" fill="#f59e0b" font-size="12" font-weight="bold">AC = AB + AD</text>
  <line x1="270" y1="20" x2="270" y2="260" stroke="#334155" stroke-width="1.5" stroke-dasharray="5,5"/>
  <!-- Bên phải: Quy tắc hiệu -->
  <text x="405" y="28" fill="#ef4444" font-size="14" font-weight="bold" text-anchor="middle">Hiệu Hai Vectơ (Quy Tắc Hiệu)</text>
  <line x1="315" y1="210" x2="485" y2="175" stroke="#38bdf8" stroke-width="2.5" marker-end="url(#arr-blue)"/>
  <line x1="315" y1="210" x2="395" y2="85" stroke="#22c55e" stroke-width="2.5" marker-end="url(#arr-green)"/>
  <line x1="395" y1="85" x2="485" y2="175" stroke="#ef4444" stroke-width="3" marker-end="url(#arr-red)"/>
  <text x="300" y="218" fill="#f8fafc" font-size="13" font-weight="bold">O</text>
  <text x="494" y="182" fill="#f8fafc" font-size="13" font-weight="bold">A</text>
  <text x="392" y="75" fill="#f8fafc" font-size="13" font-weight="bold">B</text>
  <text x="405" y="210" fill="#38bdf8" font-size="12">OA</text>
  <text x="335" y="142" fill="#22c55e" font-size="12">OB</text>
  <text x="452" y="122" fill="#ef4444" font-size="12" font-weight="bold">BA = OA - OB</text>
  <text x="405" y="254" fill="#94a3b8" font-size="11" text-anchor="middle">Chung gốc O: chiều từ ngọn B sang ngọn A</text>
</svg>
<br>
<em>Hình 2.1: Minh hoạ trực quan quy tắc hình bình hành và quy tắc hiệu hai vectơ</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Chứng minh đẳng thức vectơ
- **Phương pháp:**
  - **Cách 1 (Chèn điểm):** Sử dụng quy tắc ba điểm $\vec{XY} = \vec{XZ} + \vec{ZY}$ hoặc quy tắc hiệu $\vec{XY} = \vec{OY} - \vec{OX}$ để tách hoặc ghép các vectơ ở vế phức tạp về vế còn lại.
  - **Cách 2 (Biến đổi tương đương):** Chuyển tất cả các vectơ sang một vế rồi rút gọn thành $\vec{0}$ dựa vào tính chất vectơ đối và hình bình hành.

### Dạng 2: Tính độ dài của vectơ tổng, vectơ hiệu
- **Phương pháp:**
  - **Bước 1:** Không cộng trừ trực tiếp độ dài các vectơ thành phần. Trước tiên, dùng quy tắc ba điểm, quy tắc hình bình hành hoặc quy tắc hiệu để thu gọn biểu thức $\vec{u} \pm \vec{v}$ thành **một vectơ duy nhất** $\vec{XY}$.
  - **Bước 2:** Tính độ dài đoạn thẳng $XY$ bằng định lí Pythagore, hệ thức lượng trong tam giác hoặc tính chất hình học phẳng.

### Dạng 3: Bài toán thực tế về tổng hợp lực, vận tốc
- **Phương pháp:** Biểu diễn các lực $\vec{F_1}, \vec{F_2}$ hoặc vận tốc $\vec{v_1}, \vec{v_2}$ dưới dạng vectơ có chung điểm đặt, sau đó dùng quy tắc hình bình hành để xác định hợp lực $\vec{F} = \vec{F_1} + \vec{F_2}$ hoặc vận tốc tổng hợp.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
**Đề bài:** Cho bốn điểm $A, B, C, D$ bất kì. Chứng minh rằng:
$$\vec{AB} + \vec{CD} = \vec{AD} + \vec{CB}$$

**Lời giải chi tiết:**
- Áp dụng quy tắc ba điểm, ta chèn điểm $D$ vào $\vec{AB}$ và chèn điểm $B$ vào $\vec{CD}$ ở vế trái ($VT$):
  $$VT = \vec{AB} + \vec{CD} = (\vec{AD} + \vec{DB}) + (\vec{CB} + \vec{BD})$$
- Áp dụng tính chất giao hoán và kết hợp của phép cộng vectơ:
  $$VT = (\vec{AD} + \vec{CB}) + (\vec{DB} + \vec{BD})$$
- Vì $\vec{DB}$ và $\vec{BD}$ là hai vectơ đối nhau nên $\vec{DB} + \vec{BD} = \vec{0}$. Do đó:
  $$VT = \vec{AD} + \vec{CB} + \vec{0} = \vec{AD} + \vec{CB} = VP \quad \text{(Điều phải chứng minh)}$$

### Ví dụ 2 (Vận dụng)
**Đề bài:** Cho hình thoi $ABCD$ có cạnh bằng $a$ và $\widehat{BAD} = 60^\circ$. Tính độ dài của hai vectơ $\vec{AB} + \vec{AD}$ và $\vec{AB} - \vec{AD}$.

**Lời giải chi tiết:**
1. **Tính $|\vec{AB} + \vec{AD}|$:**
   - Vì $ABCD$ là hình thoi nên cũng là hình bình hành. Theo quy tắc hình bình hành, ta có:
     $$\vec{AB} + \vec{AD} = \vec{AC} \implies |\vec{AB} + \vec{AD}| = |\vec{AC}| = AC$$
   - Xét tam giác $ABD$ có $AB = AD = a$ và $\widehat{BAD} = 60^\circ$ nên $\Delta ABD$ là tam giác đều cạnh $a$.
   - Gọi $O$ là giao điểm hai đường chéo $AC$ và $BD$. Khi đó $AO$ là đường cao của tam giác đều $ABD$, suy ra $AO = \frac{a\sqrt{3}}{2}$.
   - Do đó $AC = 2AO = a\sqrt{3}$. Vậy $|\vec{AB} + \vec{AD}| = a\sqrt{3}$.
2. **Tính $|\vec{AB} - \vec{AD}|$:**
   - Theo quy tắc hiệu hai vectơ chung gốc $A$, ta có:
     $$\vec{AB} - \vec{AD} = \vec{DB} \implies |\vec{AB} - \vec{AD}| = |\vec{DB}| = DB$$
   - Vì $\Delta ABD$ đều cạnh $a$ nên $DB = a$. Vậy $|\vec{AB} - \vec{AD}| = a$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Bộ 3 quy tắc vàng cần nhớ:**
> 1. **Cộng nối đuôi:** $\vec{AB} + \vec{BC} = \vec{AC}$ (bỏ điểm trung gian ở giữa).
> 2. **Cộng chung gốc:** $\vec{AB} + \vec{AD} = \vec{AC}$ (đường chéo hình bình hành xuất phát từ gốc chung).
> 3. **Trừ chung gốc:** $\vec{OA} - \vec{OB} = \vec{BA}$ (viết ngược thứ tự: điểm cuối của vectơ bị trừ làm điểm cuối, điểm cuối của vectơ trừ làm điểm đầu).
>
> **Lỗi sai thường gặp:**
> - Tuyệt đối không viết $|\vec{a} + \vec{b}| = |\vec{a}| + |\vec{b}|$ hay $|\vec{a} - \vec{b}| = |\vec{a}| - |\vec{b}|$ (chỉ đúng trong trường hợp đặc biệt cùng phương).
> - Nhầm thứ tự trong quy tắc hiệu: viết nhầm $\vec{OA} - \vec{OB} = \vec{AB}$ (sai dấu!).

---
[⬅ Quay lại danh mục chương](./README.md)
