# 📌 Chủ Đề: Sóng Dừng

> **Chương trình:** Vật Lí 11 (GDPT 2018)  
> **Chương II: Sóng Cơ và Sóng Âm**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Trình bày được quy luật phản xạ sóng tại vật cản cố định và vật cản tự do.
- Giải thích được sự hình thành sóng dừng là kết quả giao thoa giữa sóng tới và sóng phản xạ trên cùng một phương truyền.
- Nhận biết được nút sóng, bụng sóng và quy luật phân bố khoảng cách giữa chúng trên dây.
- Viết và vận dụng được điều kiện để có sóng dừng trên dây hai đầu cố định và một đầu cố định – một đầu tự do.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Sự phản xạ sóng
Khi sóng truyền tới gặp vật cản sẽ xảy ra hiện tượng phản xạ sóng. Sóng phản xạ luôn có **cùng tần số** và **cùng bước sóng** với sóng tới, nhưng pha thay đổi tùy loại vật cản:
- **Vật cản cố định:** Tại điểm phản xạ, sóng phản xạ luôn **ngược pha** với sóng tới (triệt tiêu nhau tạo nút sóng).
- **Vật cản tự do:** Tại điểm phản xạ, sóng phản xạ luôn **cùng pha** với sóng tới (tăng cường nhau tạo bụng sóng).

### 2. Khái niệm sóng dừng, nút sóng và bụng sóng
- **Sóng dừng:** Là sóng có các nút và các bụng cố định trong không gian, được hình thành do sự **giao thoa giữa sóng tới và sóng phản xạ** truyền theo cùng một phương nhưng ngược chiều nhau.
- **Nút sóng:** Là những điểm luôn đứng yên (biên độ dao động bằng $0$). Hai phần tử ở hai bên một nút sóng gần nhau dao động **ngược pha** với nhau.
- **Bụng sóng:** Là những điểm dao động với biên độ cực đại ($A_{\text{bụng}} = 2A$, với $A$ là biên độ sóng tới). Các phần tử thuộc cùng một bó sóng (giữa hai nút liên tiếp) dao động **cùng pha** với nhau.

### 3. Đặc điểm phân bố nút và bụng sóng
- Khoảng cách giữa **hai nút sóng liên tiếp** hoặc **hai bụng sóng liên tiếp** bằng nửa bước sóng ($\frac{\lambda}{2}$).
- Khoảng cách giữa **một nút sóng và một bụng sóng kề nhau** bằng một phần tư bước sóng ($\frac{\lambda}{4}$).
- Một bó sóng có chiều dài $\frac{\lambda}{2}$, tương ứng với nửa chu kì thời gian giữa hai lần dây duỗi thẳng ($\Delta t = \frac{T}{2}$).

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Trường hợp | Điều kiện chiều dài dây $l$ | Số bụng & Số nút | Tần số tạo sóng dừng |
| :--- | :--- | :--- | :--- |
| **Hai đầu cố định** | $$l = k \frac{\lambda}{2} \quad (k \in \mathbb{N}^*)$$ | Số bụng $= k$ <br> Số nút $= k + 1$ | $$f = k \frac{v}{2l} = k f_{\min}$$ |
| **Một đầu cố định, một đầu tự do** | $$l = (2k + 1) \frac{\lambda}{4} \quad (k \in \mathbb{N})$$ | Số bụng $= k + 1$ <br> Số nút $= k + 1$ | $$f = (2k + 1) \frac{v}{4l} = (2k + 1) f_{\min}$$ |

**Công thức bổ trợ:**
- **Biên độ sóng dừng tại điểm $M$ cách nút gần nhất đoạn $d$:**
  $$A_M = A_{\text{bụng}} \left\lvert \sin\left(\frac{2\pi d}{\lambda}\right) \right\rvert$$
- **Biên độ sóng dừng tại điểm $M$ cách bụng gần nhất đoạn $d'$:**
  $$A_M = A_{\text{bụng}} \left\lvert \cos\left(\frac{2\pi d'}{\lambda}\right) \right\rvert$$
- **Khoảng thời gian giữa hai lần liên tiếp sợi dây duỗi thẳng:** $\Delta t = \frac{T}{2}$.

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Sóng dừng"] --> B["Nguyên nhân: Giao thoa sóng tới và sóng phản xạ"]
    A --> C["Cấu trúc sóng dừng"]
    A --> D["Điều kiện có sóng dừng"]
    C --> C1["Nút sóng: Biên độ bằng 0; vật cản cố định"]
    C --> C2["Bụng sóng: Biên độ 2A; vật cản tự do"]
    C --> C3["Khoảng cách: 2 nút liên tiếp = lambda/2; nút đến bụng kề = lambda/4"]
    D --> D1["Hai đầu cố định: l = k.lambda/2"]
    D --> D2["Một đầu cố định một đầu tự do: l = 2k+1 . lambda/4"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="26" fill="#f8fafc" font-family="sans-serif" font-size="14" font-weight="bold" text-anchor="middle">HÌNH ẢNH SÓNG DỪNG TRÊN DÂY HAI ĐẦU CỐ ĐỊNH (k = 3 BÓ SÓNG)</text>
  <!-- Trục cân bằng -->
  <line x1="60" y1="145" x2="480" y2="145" stroke="#64748b" stroke-width="1.5" stroke-dasharray="4,4"/>
  <!-- Hai đầu cố định -->
  <rect x="52" y="95" width="8" height="100" fill="#94a3b8"/>
  <rect x="480" y="95" width="8" height="100" fill="#94a3b8"/>
  <!-- Đường sóng dừng trên (3 bó: 60->200->340->480) -->
  <path d="M 60 145 Q 130 55 200 145 Q 270 235 340 145 Q 410 55 480 145" fill="none" stroke="#38bdf8" stroke-width="3"/>
  <!-- Đường sóng dừng đối xứng (nét đứt) -->
  <path d="M 60 145 Q 130 235 200 145 Q 270 55 340 145 Q 410 235 480 145" fill="none" stroke="#38bdf8" stroke-width="2" stroke-dasharray="5,4" opacity="0.6"/>
  <!-- Các nút sóng -->
  <circle cx="60" cy="145" r="5" fill="#ef4444"/>
  <circle cx="200" cy="145" r="5" fill="#ef4444"/>
  <circle cx="340" cy="145" r="5" fill="#ef4444"/>
  <circle cx="480" cy="145" r="5" fill="#ef4444"/>
  <text x="200" y="166" fill="#ef4444" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">Nút</text>
  <text x="340" y="166" fill="#ef4444" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">Nút</text>
  <!-- Các bụng sóng -->
  <circle cx="130" cy="100" r="4.5" fill="#22c55e"/>
  <circle cx="270" cy="190" r="4.5" fill="#22c55e"/>
  <circle cx="410" cy="100" r="4.5" fill="#22c55e"/>
  <text x="130" y="88" fill="#22c55e" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">Bụng</text>
  <text x="270" y="212" fill="#22c55e" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">Bụng</text>
  <text x="410" y="88" fill="#22c55e" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">Bụng</text>
  <!-- Đánh dấu lambda/2 và lambda/4 -->
  <line x1="200" y1="242" x2="340" y2="242" stroke="#f59e0b" stroke-width="2"/>
  <line x1="200" y1="152" x2="200" y2="250" stroke="#f59e0b" stroke-dasharray="2,2"/>
  <line x1="340" y1="152" x2="340" y2="250" stroke="#f59e0b" stroke-dasharray="2,2"/>
  <text x="270" y="262" fill="#f59e0b" font-family="sans-serif" font-size="12" font-weight="bold" text-anchor="middle">1 bó sóng = λ/2</text>
  <line x1="60" y1="56" x2="130" y2="56" stroke="#a855f7" stroke-width="2"/>
  <text x="95" y="48" fill="#c084fc" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">Nút - Bụng = λ/4</text>
</svg>
<br><em>Hình 3: Sóng dừng trên dây hai đầu cố định với $3$ bó sóng ($4$ nút, $3$ bụng), chiều dài $l = 3\frac{\lambda}{2}$.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Xác định bước sóng, tốc độ truyền sóng, số nút, số bụng
- **Phương pháp:**
  - Xác định loại dây: hai đầu cố định hay một đầu cố định – một đầu tự do.
  - Từ số bụng (hoặc số nút, số bó sóng) suy ra bậc $k$, từ đó tính $\lambda$ theo $l = k\frac{\lambda}{2}$ hoặc $l = (2k + 1)\frac{\lambda}{4}$.
  - Tính $v = \lambda \cdot f$. Lưu ý một đầu gắn vào cần rung có biên độ rất nhỏ thường được coi gần đúng là một **nút sóng**.

### Dạng 2: Thay đổi tần số để tạo sóng dừng (Họa âm)
- **Phương pháp:**
  - Với dây hai đầu cố định: các tần số tạo sóng dừng là bội nguyên của tần số cơ bản $f_1 = \frac{v}{2l}$ ($f_k = k f_1$). Hiệu hai tần số liên tiếp cho sóng dừng là $\Delta f = f_{k+1} - f_k = f_1$.
  - Với dây một đầu cố định – một đầu tự do: các tần số là bội số lẻ của $f_1 = \frac{v}{4l}$ ($f_k = (2k + 1) f_1$). Hiệu hai tần số liên tiếp là $\Delta f = 2 f_1$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Một sợi dây đàn hồi dài $l = 1{,}2\text{ m}$ có hai đầu cố định. Khi rung với tần số $f = 50\text{ Hz}$, trên dây hình thành sóng dừng ổn định với $4$ bụng sóng. Tính bước sóng và tốc độ truyền sóng trên dây.

**Lời giải:**
- Dây hai đầu cố định có $4$ bụng sóng $\Rightarrow k = 4$ (ứng với $4$ bó sóng và $5$ nút sóng).
- Áp dụng điều kiện sóng dừng hai đầu cố định:
  $$l = k \frac{\lambda}{2} \Rightarrow \lambda = \frac{2l}{k} = \frac{2 \cdot 1{,}2}{4} = 0{,}6\text{ m}$$
- Tốc độ truyền sóng trên dây:
  $$v = \lambda \cdot f = 0{,}6 \cdot 50 = 30\text{ m/s}$$

### Ví dụ 2 (Vận dụng)
Một ống sáo (một đầu bịt kín đóng vai trò nút sóng, một đầu hở đóng vai trò bụng sóng) dài $l = 0{,}68\text{ m}$. Biết tốc độ truyền âm trong không khí là $v = 340\text{ m/s}$.
a) Tính tần số âm cơ bản (tần số nhỏ nhất) mà ống sáo phát ra.  
b) Nếu tần số kích thích thay đổi trong khoảng từ $300\text{ Hz}$ đến $800\text{ Hz}$, có những tần số nào tạo được sóng dừng trong ống sáo?

**Lời giải:**
- Ống sáo tương ứng với trường hợp **một đầu cố định, một đầu tự do**: $l = (2k + 1)\frac{\lambda}{4} \Rightarrow f = (2k + 1)\frac{v}{4l}$.
- a) Tần số âm cơ bản ứng với $k = 0$:
  $$f_{\min} = \frac{v}{4l} = \frac{340}{4 \cdot 0{,}68} = 125\text{ Hz}$$
- b) Các tần số tạo sóng dừng thỏa mãn $f = (2k + 1) \cdot 125\text{ Hz}$. Theo đề bài:
  $$300 < 125(2k + 1) < 800 \Leftrightarrow 2{,}4 < 2k + 1 < 6{,}4$$
  Vì $2k + 1$ là số nguyên lẻ nên $2k + 1 \in \{3; 5\}$:
  - Với $2k + 1 = 3 \Rightarrow f_1 = 3 \cdot 125 = 375\text{ Hz}$.
  - Với $2k + 1 = 5 \Rightarrow f_2 = 5 \cdot 125 = 625\text{ Hz}$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Phản xạ sóng:** Cố định $\rightarrow$ **ngược pha** (tạo nút); Tự do $\rightarrow$ **cùng pha** (tạo bụng).
> - **Đếm nút và bụng (2 đầu cố định):** Số nút $= k + 1$, số bụng $= k$ (tính cả 2 đầu dây).
> - **Đếm nút và bụng (1 cố định, 1 tự do):** Số nút $=$ số bụng $= k + 1$.
> - **Khoảng thời gian dây duỗi thẳng liên tiếp:** $\Delta t = \frac{T}{2}$ (mọi điểm đồng thời đi qua vị trí cân bằng).
> - **Mẹo trắc nghiệm pha sóng dừng:** Các điểm trong **cùng một bó** dao động **cùng pha**; hai điểm thuộc **hai bó kề nhau** dao động **ngược pha**.

---
[⬅ Quay lại danh mục chương](./README.md)
