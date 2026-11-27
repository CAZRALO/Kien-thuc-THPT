# 📌 Chủ Đề: Định Lí Côsin, Định Lí Sin Và Diện Tích Tam Giác

> **Chương trình:** Toán Học 10 (GDPT 2018)  
> **Chương III: Hệ Thức Lượng Trong Tam Giác**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Phát biểu và viết được hệ thức của định lí côsin, hệ quả định lí côsin và định lí sin trong tam giác.
- Ghi nhớ và lựa chọn linh hoạt 5 công thức tính diện tích tam giác phù hợp với dữ kiện đề bài.
- Vận dụng các định lí để tính cạnh, góc, bán kính đường tròn ngoại tiếp $R$, nội tiếp $r$ và đường cao trong tam giác.

---

## 📖 I. Lý Thuyết Trọng Tâm

Cho tam giác $ABC$ với các kí hiệu chuẩn:
- Độ dài ba cạnh đối diện các đỉnh $A, B, C$ lần lượt là $BC = a$, $AC = b$, $AB = c$.
- Nửa chu vi: $p = \dfrac{a + b + c}{2}$.
- Bán kính đường tròn ngoại tiếp là $R$; bán kính đường tròn nội tiếp là $r$.
- Độ dài các đường cao hạ từ $A, B, C$ lần lượt là $h_a, h_b, h_c$.

### 1. Định lí côsin và nhận dạng góc của tam giác
Trong tam giác bất kì, bình phương một cạnh bằng tổng bình phương hai cạnh kia trừ đi hai lần tích của chúng với côsin của góc xen giữa.
- Từ hệ quả định lí côsin ($\cos A = \dfrac{b^2 + c^2 - a^2}{2bc}$), ta xét dấu của góc $A$ dựa vào dấu của $b^2 + c^2 - a^2$:
  + Nếu $b^2 + c^2 > a^2 \Leftrightarrow \cos A > 0 \Rightarrow \widehat{A}$ là **góc nhọn**.
  + Nếu $b^2 + c^2 = a^2 \Leftrightarrow \cos A = 0 \Rightarrow \widehat{A} = 90^\circ$ (**góc vuông** - Định lí Pythagore).
  + Nếu $b^2 + c^2 < a^2 \Leftrightarrow \cos A < 0 \Rightarrow \widehat{A}$ là **góc tù**.

### 2. Định lí sin
Trong tam giác $ABC$, tỉ số giữa độ dài mỗi cạnh và sin của góc đối diện là một hằng số, đúng bằng đường kính đường tròn ngoại tiếp tam giác đó ($2R$).

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

### 1. Định lí côsin và Hệ quả
$$a^2 = b^2 + c^2 - 2bc\cos A \qquad ; \qquad \cos A = \frac{b^2 + c^2 - a^2}{2bc}$$
$$b^2 = a^2 + c^2 - 2ac\cos B \qquad ; \qquad \cos B = \frac{a^2 + c^2 - b^2}{2ac}$$
$$c^2 = a^2 + b^2 - 2ab\cos C \qquad ; \qquad \cos C = \frac{a^2 + b^2 - c^2}{2ab}$$

### 2. Định lí sin
$$\frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C} = 2R$$
*(Hệ quả nhanh: $a = 2R\sin A$, $b = 2R\sin B$, $c = 2R\sin C$).*

### 3. Năm công thức tính diện tích tam giác ($S$)
1. Theo cạnh và đường cao: $S = \dfrac{1}{2}a h_a = \dfrac{1}{2}b h_b = \dfrac{1}{2}c h_c$.
2. Theo hai cạnh và góc xen giữa: $S = \dfrac{1}{2}ab\sin C = \dfrac{1}{2}bc\sin A = \dfrac{1}{2}ca\sin B$.
3. Theo bán kính đường tròn ngoại tiếp $R$: $S = \dfrac{abc}{4R}$.
4. Theo bán kính đường tròn nội tiếp $r$: $S = p \cdot r$.
5. **Công thức Heron** (khi biết 3 cạnh): $S = \sqrt{p(p-a)(p-b)(p-c)}$ với $p = \dfrac{a+b+c}{2}$.

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart LR
    A["Dữ kiện tam giác ABC"] --> B["2 cạnh + góc xen giữa"]
    A --> C["1 cạnh + 2 góc"]
    A --> D["Biết độ dài 3 cạnh"]
    B --> B1["Định lí côsin tìm cạnh thứ 3"]
    B --> B2["Diện tích S = (1/2)ab sin(C)"]
    C --> C1["Định lí sin tìm cạnh và R"]
    D --> D1["Hệ quả côsin tìm góc"]
    D --> D2["Heron tính S suy ra r, R, ha"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <circle cx="230" cy="145" r="105" fill="none" stroke="#334155" stroke-width="1.8" stroke-dasharray="5,5"/>
  <circle cx="230" cy="145" r="3.5" fill="#94a3b8"/>
  <line x1="230" y1="145" x2="295" y2="62" stroke="#94a3b8" stroke-width="1.4" stroke-dasharray="3,3"/>
  <polygon points="180,53 135,190 334,160" fill="rgba(56, 189, 248, 0.10)" stroke="#38bdf8" stroke-width="2.5"/>
  <line x1="180" y1="53" x2="201" y2="180" stroke="#22c55e" stroke-width="2" stroke-dasharray="4,3"/>
  <polyline points="193,173 203,171 205,180" fill="none" stroke="#22c55e" stroke-width="1.5"/>
  <circle cx="180" cy="53" r="4.5" fill="#f59e0b"/>
  <circle cx="135" cy="190" r="4.5" fill="#f59e0b"/>
  <circle cx="334" cy="160" r="4.5" fill="#f59e0b"/>
  <text x="174" y="42" fill="#f59e0b" font-size="14" font-weight="bold" font-family="sans-serif">A</text>
  <text x="116" y="203" fill="#f59e0b" font-size="14" font-weight="bold" font-family="sans-serif">B</text>
  <text x="342" y="166" fill="#f59e0b" font-size="14" font-weight="bold" font-family="sans-serif">C</text>
  <text x="238" y="192" fill="#38bdf8" font-size="13" font-family="sans-serif">a</text>
  <text x="264" y="102" fill="#38bdf8" font-size="13" font-family="sans-serif">b</text>
  <text x="142" y="120" fill="#38bdf8" font-size="13" font-family="sans-serif">c</text>
  <text x="200" y="130" fill="#22c55e" font-size="12" font-family="sans-serif">ha</text>
  <text x="236" y="142" fill="#cbd5e1" font-size="12" font-family="sans-serif">O</text>
  <text x="268" y="92" fill="#cbd5e1" font-size="12" font-family="sans-serif">R</text>
  <rect x="370" y="60" width="150" height="150" rx="8" fill="#1e293b" stroke="#334155" stroke-width="1.5"/>
  <text x="384" y="88" fill="#38bdf8" font-size="13" font-weight="bold" font-family="sans-serif">Hệ thức vàng</text>
  <text x="384" y="114" fill="#e2e8f0" font-size="12" font-family="sans-serif">a/sinA = 2R</text>
  <text x="384" y="138" fill="#e2e8f0" font-size="12" font-family="sans-serif">S = (1/2)ab.sinC</text>
  <text x="384" y="162" fill="#e2e8f0" font-size="12" font-family="sans-serif">S = abc/(4R) = pr</text>
  <text x="384" y="186" fill="#22c55e" font-size="12" font-family="sans-serif">ha = 2S / a</text>
</svg>
<br><em>Hình 2: Tam giác ABC nội tiếp đường tròn (O; R) và các đại lượng cơ bản</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

- **Dạng 1: Tính cạnh, góc, bán kính $R$ bằng định lí côsin và định lí sin**
  + *Phương pháp:* Kiểm tra bộ dữ kiện: nếu có 2 cạnh và góc xen giữa (hoặc 3 cạnh) thì ưu tiên dùng **định lí côsin**; nếu có cạnh đối diện góc đã biết thì dùng **định lí sin** để tìm cạnh còn lại và $R$.
- **Dạng 2: Tính diện tích tam giác và suy ra đường cao, bán kính $r, R$**
  + *Phương pháp:* Tính diện tích $S$ trước bằng công thức $\dfrac{1}{2}ab\sin C$ hoặc Heron; sau đó khai thác các công thức còn lại: $h_a = \dfrac{2S}{a}$, $r = \dfrac{S}{p}$, $R = \dfrac{abc}{4S}$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 *(Nhận biết - Thông hiểu)*
Cho tam giác $ABC$ có $b = 6\text{ cm}$, $c = 8\text{ cm}$ và $\widehat{A} = 60^\circ$. Tính độ dài cạnh $a$, diện tích $S$ và bán kính đường tròn ngoại tiếp $R$ của tam giác $ABC$.

**Lời giải:**
Áp dụng định lí côsin trong tam giác $ABC$:
$$a^2 = b^2 + c^2 - 2bc\cos A = 6^2 + 8^2 - 2 \cdot 6 \cdot 8 \cdot \cos 60^\circ = 36 + 64 - 96 \cdot \frac{1}{2} = 52.$$
Suy ra $a = \sqrt{52} = 2\sqrt{13}\text{ (cm)} \approx 7{,}21\text{ cm}$.  
Diện tích tam giác $ABC$:
$$S = \frac{1}{2}bc\sin A = \frac{1}{2} \cdot 6 \cdot 8 \cdot \sin 60^\circ = 24 \cdot \frac{\sqrt{3}}{2} = 12\sqrt{3}\text{ (cm}^2\text{)}.$$
Áp dụng định lí sin: $\dfrac{a}{\sin A} = 2R \Rightarrow R = \dfrac{a}{2\sin A} = \dfrac{2\sqrt{13}}{2 \cdot \frac{\sqrt{3}}{2}} = \dfrac{2\sqrt{13}}{\sqrt{3}} = \dfrac{2\sqrt{39}}{3}\text{ (cm)}$.

### Ví dụ 2 *(Vận dụng)*
Cho tam giác $ABC$ có độ dài ba cạnh $a = 13$, $b = 14$, $c = 15$. Tính diện tích $S$, bán kính đường tròn nội tiếp $r$, bán kính đường tròn ngoại tiếp $R$ và độ dài đường cao $h_a$.

**Lời giải:**
Nửa chu vi tam giác: $p = \dfrac{13 + 14 + 15}{2} = 21$.  
Áp dụng công thức Heron:
$$S = \sqrt{p(p-a)(p-b)(p-c)} = \sqrt{21 \cdot (21 - 13) \cdot (21 - 14) \cdot (21 - 15)} = \sqrt{21 \cdot 8 \cdot 7 \cdot 6} = \sqrt{7056} = 84.$$
Từ giá trị diện tích $S = 84$, ta tính được:
- Bán kính đường tròn nội tiếp: $r = \dfrac{S}{p} = \dfrac{84}{21} = 4$.
- Bán kính đường tròn ngoại tiếp: $R = \dfrac{abc}{4S} = \dfrac{13 \cdot 14 \cdot 15}{4 \cdot 84} = \dfrac{65}{8} = 8{,}125$.
- Độ dài đường cao hạ từ $A$: $h_a = \dfrac{2S}{a} = \dfrac{2 \cdot 84}{13} = \dfrac{168}{13} \approx 12{,}92$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Chọn công thức nhanh:**  
> - Biết 3 cạnh $\rightarrow$ **Heron** tính $S$, rồi suy ra $r = \dfrac{S}{p}$, $R = \dfrac{abc}{4S}$, $h_a = \dfrac{2S}{a}$.  
> - Nhận dạng nhanh tam giác có cạnh lớn nhất $a$: chỉ cần so sánh $a^2$ với $b^2 + c^2$ ($a^2 > b^2 + c^2 \Rightarrow$ tam giác tù).  
> - **Cảnh báo:** Nếu dùng định lí sin tính góc (ví dụ $\sin B = \dfrac{1}{2}$), cần kiểm tra xem góc $B$ có thể nhận giá trị tù ($150^\circ$) hay chỉ nhọn ($30^\circ$) dựa vào nguyên tắc góc đối diện cạnh nhỏ hơn thì không thể tù!

---
[⬅ Quay lại danh mục chương](./README.md)
