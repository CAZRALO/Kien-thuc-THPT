# 📌 Chủ Đề: Tích của Một Số với Một Vectơ

> **Chương trình:** Toán Học 10 (GDPT 2018)  
> **Chương IV: Vectơ và Các Phép Toán**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nắm vững định nghĩa và các tính chất của phép nhân một số thực với một vectơ.
- Hiểu rõ điều kiện để hai vectơ cùng phương và điều kiện để ba điểm thẳng hàng.
- Vận dụng thành thạo hệ thức vectơ của trung điểm đoạn thẳng, trọng tâm tam giác và kĩ năng phân tích một vectơ theo hai vectơ không cùng phương.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Định nghĩa và tính chất tích của một số với một vectơ
- **Định nghĩa:** Cho số thực $k \ne 0$ và vectơ $\vec{a} \ne \vec{0}$. Tích của số $k$ với vectơ $\vec{a}$ là một vectơ, kí hiệu là $k\vec{a}$, được xác định như sau:
  - **Hướng:** Cùng hướng với $\vec{a}$ nếu $k > 0$; ngược hướng với $\vec{a}$ nếu $k < 0$.
  - **Độ dài:** $|k\vec{a}| = |k| \cdot |\vec{a}|$.
  - **Quy ước:** $0\vec{a} = \vec{0}$ và $k\vec{0} = \vec{0}$ với mọi số thực $k$.
- **Tính chất:** Với hai vectơ $\vec{a}, \vec{b}$ bất kì và hai số thực $h, k$:
  - $k(\vec{a} + \vec{b}) = k\vec{a} + k\vec{b}$; $\quad k(\vec{a} - \vec{b}) = k\vec{a} - k\vec{b}$.
  - $(h + k)\vec{a} = h\vec{a} + k\vec{a}$; $\quad h(k\vec{a}) = (hk)\vec{a}$.
  - $1\vec{a} = \vec{a}$; $\quad (-1)\vec{a} = -\vec{a}$.

### 2. Điều kiện hai vectơ cùng phương và ba điểm thẳng hàng
- **Hai vectơ cùng phương:** Vectơ $\vec{b}$ cùng phương với vectơ $\vec{a}$ ($\vec{a} \ne \vec{0}$) khi và chỉ khi tồn tại một số thực $k$ sao cho $\vec{b} = k\vec{a}$.
- **Ba điểm thẳng hàng:** Ba điểm phân biệt $A, B, C$ thẳng hàng khi và chỉ khi tồn tại số thực $k \ne 0$ sao cho $\vec{AB} = k\vec{AC}$.

### 3. Trung điểm đoạn thẳng, trọng tâm tam giác và phân tích vectơ
- **Trung điểm đoạn thẳng:** $I$ là trung điểm của $AB \iff \vec{IA} + \vec{IB} = \vec{0} \iff \vec{MA} + \vec{MB} = 2\vec{MI}$ (với mọi điểm $M$).
- **Trọng tâm tam giác:** $G$ là trọng tâm $\Delta ABC \iff \vec{GA} + \vec{GB} + \vec{GC} = \vec{0} \iff \vec{MA} + \vec{MB} + \vec{MC} = 3\vec{MG}$ (với mọi điểm $M$).
- **Phân tích một vectơ:** Cho hai vectơ $\vec{a}$ và $\vec{b}$ không cùng phương. Khi đó mọi vectơ $\vec{x}$ đều phân tích được một cách **duy nhất** dưới dạng $\vec{x} = m\vec{a} + n\vec{b}$ ($m, n \in \mathbb{R}$).

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Nội Dung | Công Thức / Hệ Thức | Ghi Chú Quan Trọng |
|:---|:---|:---|
| **Độ dài vectơ $k\vec{a}$** | $\vert k\vec{a}\vert  = \vert k\vert  \cdot \vert \vec{a}\vert $ | Luôn lấy giá trị tuyệt đối $\vert k\vert $ |
| **Điều kiện cùng phương** | $\vec{b} \parallel \vec{a} \iff \vec{b} = k\vec{a} \quad (\vec{a} \ne \vec{0})$ | $k > 0$: cùng hướng; $k < 0$: ngược hướng |
| **Ba điểm thẳng hàng** | $A, B, C \text{ thẳng hàng} \iff \vec{AB} = k\vec{AC}$ | Có thể thay bằng cặp vectơ chung gốc khác như $\vec{BA} = k\vec{BC}$ |
| **Trung điểm $I$ của $AB$** | $\vec{MA} + \vec{MB} = 2\vec{MI}$ | Đúng với mọi điểm $M$ bất kì trong mặt phẳng |
| **Trọng tâm $G$ của $\Delta ABC$** | $\vec{MA} + \vec{MB} + \vec{MC} = 3\vec{MG}$ | Hệ quả: $\vec{AG} = \frac{2}{3}\vec{AM}$ ($M$ là trung điểm $BC$) |
| **Đồng nhất hệ số** | $m\vec{a} + n\vec{b} = m'\vec{a} + n'\vec{b} \iff \begin{cases} m = m' \\ n = n' \end{cases}$ | Điều kiện bắt buộc: $\vec{a}, \vec{b}$ **không cùng phương** |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Tích của số k với vectơ a"] --> B["k > 0: cùng hướng, dài k|a|"]
    A --> C["k < 0: ngược hướng, dài |k||a|"]
    A --> D["k = 0 hoặc a = 0: vectơ 0"]
    A --> E["Ứng dụng trọng tâm"]
    E --> E1["Cùng phương & thẳng hàng: AB = k AC"]
    E --> E2["Trung điểm I: MA + MB = 2 MI"]
    E --> E3["Trọng tâm G: MA + MB + MC = 3 MG"]
    E --> E4["Phân tích duy nhất: x = m a + n b"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="v-blue" viewBox="0 0 10 10" refX="7" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#38bdf8"/>
    </marker>
    <marker id="v-green" viewBox="0 0 10 10" refX="7" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#22c55e"/>
    </marker>
    <marker id="v-red" viewBox="0 0 10 10" refX="7" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#ef4444"/>
    </marker>
    <marker id="v-amber" viewBox="0 0 10 10" refX="7" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#f59e0b"/>
    </marker>
  </defs>

  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>

  <!-- Trái: Phép nhân k với vectơ a -->
  <text x="135" y="28" fill="#38bdf8" font-size="14" font-weight="bold" text-anchor="middle">Tích k · a Theo Dấu Của k</text>
  <line x1="45" y1="75" x2="125" y2="75" stroke="#38bdf8" stroke-width="2.5" marker-end="url(#v-blue)"/>
  <text x="85" y="64" fill="#38bdf8" font-size="12" font-weight="bold" text-anchor="middle">a</text>
  <line x1="45" y1="130" x2="205" y2="130" stroke="#22c55e" stroke-width="2.5" marker-end="url(#v-green)"/>
  <text x="125" y="118" fill="#22c55e" font-size="12" font-weight="bold" text-anchor="middle">2a (k = 2 &gt; 0, cùng hướng)</text>
  <line x1="205" y1="185" x2="85" y2="185" stroke="#ef4444" stroke-width="2.5" marker-end="url(#v-red)"/>
  <text x="145" y="173" fill="#ef4444" font-size="12" font-weight="bold" text-anchor="middle">-1.5a (k = -1.5 &lt; 0, ngược hướng)</text>
  <text x="135" y="235" fill="#94a3b8" font-size="11" text-anchor="middle">Độ dài mới bằng |k| lần độ dài vectơ ban đầu</text>
  <line x1="270" y1="20" x2="270" y2="260" stroke="#334155" stroke-width="1.5" stroke-dasharray="5,5"/>
  <!-- Phải: Trọng tâm G của tam giác ABC -->
  <text x="405" y="28" fill="#f59e0b" font-size="14" font-weight="bold" text-anchor="middle">Trọng Tâm G Của Tam Giác</text>
  <polygon points="405,60 315,220 495,220" fill="none" stroke="#64748b" stroke-width="1.5"/>
  <line x1="405" y1="60" x2="405" y2="220" stroke="#38bdf8" stroke-width="1.5" stroke-dasharray="4,3"/>
  <line x1="405" y1="60" x2="405" y2="167" stroke="#f59e0b" stroke-width="3" marker-end="url(#v-amber)"/>
  <circle cx="405" cy="167" r="4" fill="#f59e0b"/>
  <circle cx="405" cy="220" r="3.5" fill="#38bdf8"/>
  <text x="405" y="52" fill="#f8fafc" font-size="13" font-weight="bold" text-anchor="middle">A</text>
  <text x="302" y="228" fill="#f8fafc" font-size="13" font-weight="bold">B</text>
  <text x="502" y="228" fill="#f8fafc" font-size="13" font-weight="bold">C</text>
  <text x="405" y="238" fill="#38bdf8" font-size="12" font-weight="bold" text-anchor="middle">M (trung điểm BC)</text>
  <text x="422" y="165" fill="#f59e0b" font-size="12" font-weight="bold">G</text>
  <text x="428" y="120" fill="#f59e0b" font-size="11">AG = (2/3) AM</text>
  <text x="405" y="260" fill="#94a3b8" font-size="11" text-anchor="middle">GA + GB + GC = 0</text>
</svg>
<br>
<em>Hình 3.1: Minh hoạ phép nhân số thực với vectơ và tính chất trọng tâm tam giác</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Biểu diễn (phân tích) một vectơ theo hai vectơ không cùng phương
- **Phương pháp:**
  - **Bước 1:** Xác định cặp vectơ cơ sở $\vec{a}, \vec{b}$ không cùng phương (thường là hai cạnh xuất phát từ một đỉnh của tam giác hoặc hình bình hành, ví dụ $\vec{AB}, \vec{AC}$).
  - **Bước 2:** Dùng quy tắc ba điểm, quy tắc hiệu, hệ thức trung điểm hoặc trọng tâm để biến đổi vectơ cần tìm về biểu thức chỉ chứa $\vec{a}$ và $\vec{b}$.

### Dạng 2: Chứng minh ba điểm thẳng hàng
- **Phương pháp:**
  - Chọn hai vectơ cơ sở không cùng phương $\vec{a}, \vec{b}$.
  - Phân tích hai vectơ $\vec{AB}$ và $\vec{AC}$ theo $\vec{a}, \vec{b}$:
    $$\vec{AB} = m\vec{a} + n\vec{b}, \qquad \vec{AC} = p\vec{a} + q\vec{b}$$
  - Chỉ ra tỉ lệ $\frac{m}{p} = \frac{n}{q} = k$, từ đó kết luận $\vec{AB} = k\vec{AC}$ nên $A, B, C$ thẳng hàng.

### Dạng 3: Xác định điểm thoả mãn đẳng thức vectơ
- **Phương pháp:** Thu gọn tổng các vectơ chứa điểm cần tìm $M$ về một vectơ duy nhất (bằng quy tắc trung điểm $\vec{MA} + \vec{MB} = 2\vec{MI}$ hoặc trọng tâm $\vec{MA} + \vec{MB} + \vec{MC} = 3\vec{MG}$), từ đó suy ra vị trí hình học của $M$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
**Đề bài:** Cho tam giác $ABC$ có trọng tâm $G$, gọi $M$ là trung điểm của cạnh $BC$. Hãy biểu diễn vectơ $\vec{AG}$ theo hai vectơ $\vec{AB}$ và $\vec{AC}$.

**Lời giải chi tiết:**
- Vì $M$ là trung điểm của cạnh $BC$ nên theo hệ thức trung điểm (với điểm $A$):
  $$\vec{AB} + \vec{AC} = 2\vec{AM} \implies \vec{AM} = \frac{1}{2}(\vec{AB} + \vec{AC})$$
- Vì $G$ là trọng tâm của tam giác $ABC$ nên $G$ thuộc trung tuyến $AM$ và $\vec{AG} = \frac{2}{3}\vec{AM}$.
- Thay $\vec{AM}$ vào, ta được:
  $$\vec{AG} = \frac{2}{3} \cdot \frac{1}{2}(\vec{AB} + \vec{AC}) = \frac{1}{3}\vec{AB} + \frac{1}{3}\vec{AC}$$

### Ví dụ 2 (Vận dụng)
**Đề bài:** Cho tam giác $ABC$. Gọi $N$ là trung điểm của cạnh $AC$, $I$ là trung điểm của đoạn thẳng $BN$, và $M$ là điểm nằm trên cạnh $BC$ sao cho $\vec{BM} = \frac{1}{3}\vec{BC}$. Chứng minh rằng ba điểm $A, I, M$ thẳng hàng.

**Lời giải chi tiết:**
- Ta chọn hai vectơ không cùng phương là $\vec{AB}$ và $\vec{AC}$ làm gốc để biểu diễn $\vec{AI}$ và $\vec{AM}$:
  1. **Biểu diễn $\vec{AI}$:**
     Vì $I$ là trung điểm của $BN$ và $N$ là trung điểm của $AC$ nên:
     $$\vec{AI} = \frac{1}{2}(\vec{AB} + \vec{AN}) = \frac{1}{2}\left(\vec{AB} + \frac{1}{2}\vec{AC}\right) = \frac{1}{2}\vec{AB} + \frac{1}{4}\vec{AC}$$
  2. **Biểu diễn $\vec{AM}$:**
     Theo quy tắc ba điểm và giả thiết $\vec{BM} = \frac{1}{3}\vec{BC}$:
     $$\vec{AM} = \vec{AB} + \vec{BM} = \vec{AB} + \frac{1}{3}\vec{BC} = \vec{AB} + \frac{1}{3}(\vec{AC} - \vec{AB}) = \frac{2}{3}\vec{AB} + \frac{1}{3}\vec{AC}$$
- So sánh hai biểu thức, ta thấy:
  $$\vec{AI} = \frac{3}{4}\left(\frac{2}{3}\vec{AB} + \frac{1}{3}\vec{AC}\right) = \frac{3}{4}\vec{AM}$$
- Vậy $\vec{AI}$ và $\vec{AM}$ cùng phương, suy ra ba điểm $A, I, M$ thẳng hàng.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Công thức giải nhanh trắc nghiệm:**
> - **Trung điểm $I$ của $AB$:** $\vec{MI} = \frac{1}{2}(\vec{MA} + \vec{MB})$.
> - **Trọng tâm $G$ của $\Delta ABC$:** $\vec{MG} = \frac{1}{3}(\vec{MA} + \vec{MB} + \vec{MC})$.
> - **Điểm $M$ chia đoạn $BC$ theo tỉ lệ $\vec{MB} = k\vec{MC}$ ($k \ne 1$):** $\vec{AM} = \frac{\vec{AB} - k\vec{AC}}{1 - k}$ (hay dùng quy tắc hiệu tách $\vec{MB} = \vec{AB} - \vec{AM}$).
>
> **Lỗi sai thường gặp:**
> - Quên dấu giá trị tuyệt đối khi tính độ dài: viết $|k\vec{a}| = k|\vec{a}|$ (sai khi $k < 0$, phải là $|k||\vec{a}|$).
> - Kết luận hai vectơ cùng phương chỉ dựa vào $\vec{b} = k\vec{a}$ mà quên kiểm tra $\vec{a} \ne \vec{0}$.

---
[⬅ Quay lại danh mục chương](./README.md)
