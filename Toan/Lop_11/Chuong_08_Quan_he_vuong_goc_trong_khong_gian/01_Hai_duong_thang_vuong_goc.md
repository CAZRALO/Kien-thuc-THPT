# 📌 Chủ Đề: Hai Đường Thẳng Vuông Góc

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương VIII: Quan Hệ Vuông Góc Trong Không Gian**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Xác định và tính được góc giữa hai đường thẳng bất kì (cắt nhau hoặc chéo nhau) trong không gian.
- Hiểu định nghĩa hai đường thẳng vuông góc trong không gian và phân biệt được trường hợp vuông góc cắt nhau với vuông góc chéo nhau.
- Vận dụng linh hoạt phương pháp tịnh tiến (kẻ đường thẳng song song) và phương pháp tích vô hướng của hai vectơ để chứng minh hai đường thẳng vuông góc.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Góc giữa hai đường thẳng trong không gian
- **Định nghĩa:** Góc giữa hai đường thẳng $a$ và $b$ trong không gian, kí hiệu $(a, b)$, là góc giữa hai đường thẳng $a'$ và $b'$ cùng đi qua một điểm $O$ bất kì và lần lượt song song (hoặc trùng) với $a$ và $b$.
- **Miền giá trị:** Với mọi đường thẳng $a, b$ trong không gian, ta luôn có:
  $$0^\circ \le (a, b) \le 90^\circ$$
- **Chú ý:**
  + Nếu $a \parallel b$ hoặc $a \equiv b$ thì $(a, b) = 0^\circ$.
  + Góc giữa hai đường thẳng không phụ thuộc vào việc chọn điểm $O$ (thường chọn $O \in a$ hoặc $O \in b$ để việc dựng hình đơn giản nhất).

### 2. Hai đường thẳng vuông góc trong không gian
- **Định nghĩa:** Hai đường thẳng $a$ và $b$ được gọi là **vuông góc** với nhau, kí hiệu $a \perp b$, nếu góc giữa chúng bằng $90^\circ$.
- **So sánh quan hệ vuông góc và song song:**
  + Hai đường thẳng vuông góc với nhau có thể **cắt nhau** hoặc **chéo nhau**.
  + **Tính chất bắc cầu với quan hệ song song:** Nếu một đường thẳng vuông góc với một trong hai đường thẳng song song thì nó cũng vuông góc với đường thẳng còn lại:
    $$\begin{cases} a \parallel b \\ c \perp a \end{cases} \Rightarrow c \perp b$$
  + **Lưu ý quan trọng:** Trong không gian, hai đường thẳng cùng vuông góc với một đường thẳng thứ ba thì **không nhất thiết** song song với nhau (chúng có thể cắt nhau, song song hoặc chéo nhau).

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Nội dung | Công thức / Điều kiện | Giải thích kí hiệu |
| :--- | :--- | :--- |
| **Góc giữa hai đường thẳng qua vectơ chỉ phương** | $\cos(a, b) = \lvert \cos(\vec{u}, \vec{v}) \rvert = \frac{\lvert \vec{u} \cdot \vec{v} \rvert}{\lvert \vec{u} \rvert \cdot \lvert \vec{v} \rvert}$ | $\vec{u}, \vec{v}$ lần lượt là vectơ chỉ phương của $a$ và $b$ ($\vec{u}, \vec{v} \ne \vec{0}$) |
| **Điều kiện vuông góc bằng vectơ** | $a \perp b \Leftrightarrow \vec{u} \cdot \vec{v} = 0$ | Tích vô hướng hai vectơ chỉ phương bằng $0$ |
| **Định lí côsin trong tam giác** | $\cos A = \frac{AB^2 + AC^2 - BC^2}{2 \cdot AB \cdot AC}$ | Tính góc $(AB, AC)$ khi biết độ dài ba cạnh của $\triangle ABC$ |

> **Ghi nhớ về dấu giá trị tuyệt đối:** Góc giữa hai vectơ $(\vec{u}, \vec{v})$ nằm trong $[0^\circ; 180^\circ]$, còn góc giữa hai đường thẳng $(a, b)$ luôn nằm trong $[0^\circ; 90^\circ]$, do đó luôn có giá trị tuyệt đối $\lvert \vec{u} \cdot \vec{v} \rvert$ ở tử số.

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Góc giữa hai đường thẳng a và b"] --> B["Cách 1: Dựng hình học"]
    A --> C["Cách 2: Vectơ chỉ phương u, v"]
    B --> B1["Chọn điểm O thuộc a hoặc b"]
    B1 --> B2["Kẻ a' song song a, b' song song b qua O"]
    B2 --> B3["Tính góc nhọn hoặc vuông tạo bởi a', b'"]
    C --> C1["Tính tích vô hướng u.v"]
    C1 --> C2{"Tích u.v bằng 0?"}
    C2 -- "Đúng" --> D["Kết luận a vuông góc b (góc 90 độ)"]
    C2 -- "Sai" --> E["cos(a,b) = |u.v| / (|u|.|v|)"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" fill="#e2e8f0" font-size="15" font-weight="bold" text-anchor="middle">Dựng Góc Giữa Hai Đường Thẳng Chéo Nhau a và b</text>
  <polygon points="60,210 190,130 480,130 350,210" fill="#1e293b" stroke="#334155" stroke-width="1.5"/>
  <text x="86" y="200" fill="#94a3b8" font-size="13">(P)</text>
  <line x1="155" y1="185" x2="365" y2="155" stroke="#38bdf8" stroke-width="2.5"/>
  <text x="374" y="160" fill="#38bdf8" font-size="14" font-weight="bold">b</text>
  <line x1="185" y1="90" x2="310" y2="55" stroke="#f59e0b" stroke-width="2.5"/>
  <text x="318" y="60" fill="#f59e0b" font-size="14" font-weight="bold">a</text>
  <line x1="205" y1="198" x2="335" y2="142" stroke="#22c55e" stroke-width="2" stroke-dasharray="6,4"/>
  <text x="342" y="140" fill="#22c55e" font-size="13" font-weight="bold">a' // a</text>
  <circle cx="257" cy="171" r="4" fill="#ef4444"/>
  <text x="255" y="192" fill="#ef4444" font-size="13" font-weight="bold">O</text>
  <path d="M 278,168 A 22,22 0 0,0 274,162" fill="none" stroke="#ef4444" stroke-width="2"/>
  <text x="288" y="162" fill="#ef4444" font-size="12">(a, b) &lt;= 90°</text>
  <text x="270" y="252" fill="#cbd5e1" font-size="12" text-anchor="middle">Chọn O thuộc b, dựng a' // a đi qua O =&gt; (a, b) = (a', b)</text>
</svg>
<br><em>Hình 1: Xác định góc giữa hai đường thẳng chéo nhau bằng phép tịnh tiến đường thẳng</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính góc giữa hai đường thẳng bằng phương pháp hình học (tịnh tiến)
- **Bước 1:** Chọn một điểm $O$ thuận lợi (thường là đỉnh hoặc trung điểm nằm trên một trong hai đường thẳng đã cho).
- **Bước 2:** Dựng đường thẳng song song với đường thẳng còn lại đi qua $O$ (thường dùng đường trung bình của tam giác hoặc cạnh đối của hình bình hành).
- **Bước 3:** Đưa về tính góc trong một tam giác bằng tỉ số lượng giác (nếu vuông) hoặc định lí côsin. Nếu góc tìm được là góc tù $\alpha > 90^\circ$ thì góc giữa hai đường thẳng là $180^\circ - \alpha$.

### Dạng 2: Chứng minh hai đường thẳng vuông góc bằng phương pháp vectơ
- **Bước 1:** Chọn ba vectơ gốc $\vec{a}, \vec{b}, \vec{c}$ không đồng phẳng, xuất phát từ một đỉnh sao cho biết rõ độ dài và các góc giữa từng cặp vectơ.
- **Bước 2:** Biểu diễn hai vectơ chỉ phương $\vec{u}, \vec{v}$ của hai đường thẳng cần chứng minh theo $\vec{a}, \vec{b}, \vec{c}$.
- **Bước 3:** Tính tích vô hướng $\vec{u} \cdot \vec{v}$. Nếu $\vec{u} \cdot \vec{v} = 0$ thì kết luận hai đường thẳng vuông góc.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Cho hình lập phương $ABCD.A'B'C'D'$ cạnh $a$. Tính góc giữa các cặp đường thẳng sau:
a) $AB$ và $B'C'$.  
b) $AC$ và $B'D'$.  
c) $AB'$ và $BC'$.

**Lời giải:**
a) Trong hình lập phương, ta có $B'C' \parallel BC$. Do đó:
$$(AB, B'C') = (AB, BC) = \widehat{ABC} = 90^\circ$$
b) Ta có $B'D' \parallel BD$ (vì $BB'D'D$ là hình chữ nhật). Suy ra:
$$(AC, B'D') = (AC, BD) = 90^\circ \quad (\text{hai đường chéo của hình vuông } ABCD)$$
c) Ta có $\overrightarrow{BC'} = \overrightarrow{AD'}$ (vì $ABC'D'$ là hình bình hành), nên $BC' \parallel AD'$. Suy ra:
$$(AB', BC') = (AB', AD')$$
Xét $\triangle AB'D'$, ta thấy $AB', AD', B'D'$ đều là đường chéo của các mặt hình vuông cạnh $a$, nên:
$$AB' = AD' = B'D' = a\sqrt{2}$$
Vậy $\triangle AB'D'$ là tam giác đều, suy ra $\widehat{B'AD'} = 60^\circ$. Do đó $(AB', BC') = 60^\circ$.

---

### Ví dụ 2 (Vận dụng)
Cho tứ diện $ABCD$ có $AB = AC = AD = a$, $\widehat{BAC} = \widehat{BAD} = 60^\circ$ và $\widehat{CAD} = 90^\circ$. Gọi $M, N$ lần lượt là trung điểm của $AB$ và $CD$.
a) Chứng minh $AB \perp CD$.  
b) Tính góc giữa hai đường thẳng $MN$ và $AD$.

**Lời giải:**
a) Ta biểu diễn $\overrightarrow{CD} = \overrightarrow{AD} - \overrightarrow{AC}$. Xét tích vô hướng:
$$\overrightarrow{AB} \cdot \overrightarrow{CD} = \overrightarrow{AB} \cdot (\overrightarrow{AD} - \overrightarrow{AC}) = \overrightarrow{AB} \cdot \overrightarrow{AD} - \overrightarrow{AB} \cdot \overrightarrow{AC}$$
$$= AB \cdot AD \cdot \cos 60^\circ - AB \cdot AC \cdot \cos 60^\circ = \frac{a^2}{2} - \frac{a^2}{2} = 0$$
Vậy $\overrightarrow{AB} \cdot \overrightarrow{CD} = 0 \Rightarrow AB \perp CD$.

b) Vì $M, N$ là trung điểm của $AB, CD$ nên $\overrightarrow{AM} = \frac{1}{2}\overrightarrow{AB}$ và $\overrightarrow{AN} = \frac{1}{2}(\overrightarrow{AC} + \overrightarrow{AD})$. Do đó:
$$\overrightarrow{MN} = \overrightarrow{AN} - \overrightarrow{AM} = \frac{1}{2}(\overrightarrow{AC} + \overrightarrow{AD} - \overrightarrow{AB})$$
Tính độ dài $MN$:
$$4MN^2 = (\overrightarrow{AC} + \overrightarrow{AD} - \overrightarrow{AB})^2 = AC^2 + AD^2 + AB^2 + 2\overrightarrow{AC}\cdot\overrightarrow{AD} - 2\overrightarrow{AC}\cdot\overrightarrow{AB} - 2\overrightarrow{AD}\cdot\overrightarrow{AB}$$
Vì $\widehat{CAD} = 90^\circ \Rightarrow \overrightarrow{AC}\cdot\overrightarrow{AD} = 0$, còn $\overrightarrow{AC}\cdot\overrightarrow{AB} = \overrightarrow{AD}\cdot\overrightarrow{AB} = \frac{a^2}{2}$. Suy ra:
$$4MN^2 = a^2 + a^2 + a^2 + 0 - a^2 - a^2 = a^2 \Rightarrow MN = \frac{a}{2}$$
Tính tích vô hướng $\overrightarrow{MN} \cdot \overrightarrow{AD}$:
$$\overrightarrow{MN} \cdot \overrightarrow{AD} = \frac{1}{2}(\overrightarrow{AC}\cdot\overrightarrow{AD} + AD^2 - \overrightarrow{AB}\cdot\overrightarrow{AD}) = \frac{1}{2}\left(0 + a^2 - \frac{a^2}{2}\right) = \frac{a^2}{4}$$
Khi đó:
$$\cos(MN, AD) = \frac{\lvert \overrightarrow{MN} \cdot \overrightarrow{AD} \rvert}{MN \cdot AD} = \frac{\frac{a^2}{4}}{\frac{a}{2} \cdot a} = \frac{1}{2} \Rightarrow (MN, AD) = 60^\circ$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo giải nhanh & Lỗi sai cần tránh:**
> - **Góc luôn không tù:** $(a, b) \in [0^\circ; 90^\circ]$. Nếu tính $\cos\alpha < 0$ khi dùng vectơ, phải lấy trị tuyệt đối trước khi suy ra góc!
> - **Đường trung bình là trợ thủ số 1:** Gặp bài toán có trung điểm hai cạnh, hãy nghĩ ngay tới việc gọi thêm trung điểm cạnh thứ ba để tạo tam giác có các cạnh song song với hai đường thẳng đề bài.
> - **Cảnh giác bẫy trắc nghiệm:** Mệnh đề *"Trong không gian, hai đường thẳng cùng vuông góc với đường thẳng thứ ba thì song song với nhau"* là **SAI** (ví dụ: ba cạnh xuất phát từ một đỉnh của hình lập phương).

---
[⬅ Quay lại danh mục chương](./README.md)
