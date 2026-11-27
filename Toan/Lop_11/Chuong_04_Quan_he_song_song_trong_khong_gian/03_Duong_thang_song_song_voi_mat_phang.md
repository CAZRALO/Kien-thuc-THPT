# 📌 Chủ Đề: Đường Thẳng Song Song Với Mặt Phẳng

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương IV: Quan Hệ Song Song Trong Không Gian**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nhận biết được 3 vị trí tương đối giữa đường thẳng và mặt phẳng dựa vào số điểm chung.
- Phát biểu và vận dụng được dấu hiệu nhận biết đường thẳng song song với mặt phẳng.
- Áp dụng thành thạo định lí và hệ quả về tính chất của đường thẳng song song với mặt phẳng để tìm giao tuyến và dựng thiết diện.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Vị trí tương đối của đường thẳng và mặt phẳng
Cho đường thẳng $d$ và mặt phẳng $(P)$ trong không gian. Dựa vào số điểm chung giữa $d$ và $(P)$, ta có 3 vị trí tương đối:
| Vị trí tương đối | Kí hiệu | Số điểm chung |
| :--- | :--- | :--- |
| $d$ nằm trong $(P)$ | $d \subset (P)$ | Vô số điểm chung |
| $d$ cắt $(P)$ | $d \cap (P) = \{M\}$ | Đúng 1 điểm chung |
| $d$ song song với $(P)$ | $d \parallel (P)$ | Không có điểm chung ($d \cap (P) = \varnothing$) |

### 2. Điều kiện để đường thẳng song song với mặt phẳng (Định lí 1)
Nếu đường thẳng $d$ không nằm trong mặt phẳng $(P)$ và $d$ song song với đường thẳng $d'$ nằm trong $(P)$ thì $d$ song song với $(P)$.

### 3. Tính chất của đường thẳng song song với mặt phẳng
- **Định lí 2 (Định lí giao tuyến):** Cho đường thẳng $a$ song song với mặt phẳng $(P)$. Nếu mặt phẳng $(Q)$ chứa $a$ và cắt $(P)$ theo giao tuyến $b$ thì $b$ song song với $a$.
- **Hệ quả:** Nếu hai mặt phẳng phân biệt cùng song song với một đường thẳng thì giao tuyến của chúng (nếu có) cũng song song với đường thẳng đó.
- **Định lí 3 (Mối liên hệ với hai đường thẳng chéo nhau):** Cho hai đường thẳng chéo nhau $a$ và $b$. Có duy nhất một mặt phẳng chứa $a$ và song song với $b$.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

- **Dấu hiệu nhận biết đường thẳng song song với mặt phẳng:**
  $$\begin{cases} d \not\subset (P) \\ d' \subset (P) \\ d \parallel d' \end{cases} \implies d \parallel (P)$$
- **Tính chất giao tuyến:**
  $$\begin{cases} a \parallel (P) \\ a \subset (Q) \\ (P) \cap (Q) = b \end{cases} \implies b \parallel a$$
- **Hệ quả hai mặt phẳng cùng song song với một đường thẳng:**
  $$\begin{cases} d \parallel (P),\; d \parallel (Q) \\ (P) \neq (Q) \\ (P) \cap (Q) = c \end{cases} \implies c \parallel d$$

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Đường thẳng d và mặt phẳng P"] --> B["3 vị trí tương đối: nằm trong, cắt, song song"]
    A --> C["Dấu hiệu nhận biết"]
    A --> D["Tính chất giao tuyến"]
    C --> C1["d không nằm trong P"]
    C --> C2["d song song d' nằm trong P"]
    D --> D1["a song song P và a nằm trong Q"]
    D1 --> D2["Giao tuyến b của P và Q song song với a"]
    D --> D3["Hai mặt phẳng cắt nhau cùng song song d thì giao tuyến song song d"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" fill="#f8fafc" font-size="15" font-weight="bold" text-anchor="middle">Dấu hiệu và Tính chất của d ∥ (P)</text>
  <!-- Mặt phẳng (P) -->
  <polygon points="60,225 460,225 505,155 105,155" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/>
  <text x="90" y="212" fill="#38bdf8" font-size="14" font-weight="bold">(P)</text>
  <!-- Mặt phẳng (Q) cắt (P) -->
  <polygon points="145,190 420,190 420,75 145,75" fill="#22c55e" fill-opacity="0.14" stroke="#22c55e" stroke-width="2"/>
  <text x="400" y="96" fill="#22c55e" font-size="14" font-weight="bold">(Q)</text>
  <!-- Đường thẳng a ⊂ (Q) -->
  <line x1="160" y1="105" x2="405" y2="105" stroke="#ef4444" stroke-width="3"/>
  <text x="280" y="96" fill="#ef4444" font-size="13" font-weight="bold">a ⊂ (Q), a ∥ (P)</text>
  <!-- Giao tuyến b = (P) ∩ (Q) -->
  <line x1="130" y1="190" x2="440" y2="190" stroke="#f59e0b" stroke-width="3"/>
  <text x="280" y="182" fill="#f59e0b" font-size="13" font-weight="bold">b = (P) ∩ (Q) ⇒ b ∥ a</text>
  <!-- Đường d' phụ trong (P) -->
  <line x1="150" y1="208" x2="420" y2="208" stroke="#38bdf8" stroke-width="2" stroke-dasharray="6,4"/>
  <text x="380" y="220" fill="#38bdf8" font-size="11">d' ⊂ (P), a ∥ d'</text>
  <text x="270" y="258" fill="#cbd5e1" font-size="12" text-anchor="middle">Kẻ đường song song với a trong mặt phẳng cắt để xác định giao tuyến b</text>
</svg>
<br><em>Hình 3: Minh họa dấu hiệu nhận biết và tính chất giao tuyến khi đường thẳng song song với mặt phẳng</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Chứng minh đường thẳng $d$ song song với mặt phẳng $(P)$
- **Bước 1:** Kiểm tra $d \not\subset (P)$ (thường hiển nhiên từ giả thiết).
- **Bước 2:** Chọn một đường thẳng $d' \subset (P)$ (thường là giao tuyến của $(P)$ với mặt phẳng chứa $d$, hoặc một cạnh/đường trung tuyến/đường nối hai trung điểm trong $(P)$).
- **Bước 3:** Chứng minh $d \parallel d'$ bằng đường trung bình, định lí Thales đảo hoặc tính chất hình bình hành/hình thang, rồi kết luận $d \parallel (P)$.

### Dạng 2: Tìm giao tuyến chứa yếu tố song song (định lí 2)
- **Bước 1:** Xác định mặt phẳng $(Q)$ chứa đường thẳng $a$ sao cho $a \parallel (P)$.
- **Bước 2:** Tìm một điểm chung $M \in (P) \cap (Q)$.
- **Bước 3:** Giao tuyến $(P) \cap (Q)$ là đường thẳng $b$ đi qua $M$ và song song với $a$.

### Dạng 3: Dựng thiết diện của hình chóp cắt bởi mặt phẳng $(\alpha)$ song song với đường thẳng cho trước
- **Phương pháp:** Từ một điểm chung $M \in (\alpha)$ nằm trên một mặt của hình chóp, nếu mặt phẳng đó chứa đường thẳng $a$ mà $(\alpha) \parallel a$, thì giao tuyến của $(\alpha)$ với mặt đó là đường thẳng qua $M$ và song song với $a$. Tiếp tục mở rộng sang các mặt kế tiếp cho đến khi tạo thành đa giác khép kín.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình bình hành tâm $O$. Gọi $M, N$ lần lượt là trung điểm của $SA$ và $SD$. Chứng minh:
a) $MN \parallel (SBC)$.  
b) $OM \parallel (SCD)$.

**Lời giải:**
- **a)** Trong $\triangle SAD$, $M, N$ là trung điểm của $SA, SD$ nên $MN$ là đường trung bình $\implies MN \parallel AD$.
  - Vì $ABCD$ là hình bình hành nên $AD \parallel BC \implies MN \parallel BC$.
  - Ta có $MN \not\subset (SBC)$, $BC \subset (SBC)$ và $MN \parallel BC$. Suy ra $MN \parallel (SBC)$.
- **b)** Trong $\triangle SAC$, $O$ là trung điểm $AC$ và $M$ là trung điểm $SA$ nên $OM$ là đường trung bình $\implies OM \parallel SC$.
  - Ta có $OM \not\subset (SCD)$, $SC \subset (SCD)$ và $OM \parallel SC$. Suy ra $OM \parallel (SCD)$.

### Ví dụ 2 (Vận dụng)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình thang ($AB \parallel CD$, $AB = 2a$, $CD = a$). Lấy điểm $M$ trên cạnh $AD$ sao cho $MA = 2MD$. Gọi $(\alpha)$ là mặt phẳng đi qua $M$ và song song với cả $AB$ và $SC$. Xác định thiết diện của hình chóp cắt bởi $(\alpha)$ và tính độ dài các cạnh đáy của thiết diện theo $a$.

**Lời giải:**
- Vì $(\alpha) \parallel AB$, $M \in (\alpha) \cap (ABCD)$ và $AB \subset (ABCD)$ nên giao tuyến $(\alpha) \cap (ABCD)$ là đường thẳng qua $M$ song song với $AB$, cắt $BC$ tại $N$. Suy ra $MN \parallel AB \parallel CD$.
- Vì $(\alpha) \parallel SC$, $N \in (\alpha) \cap (SBC)$ và $SC \subset (SBC)$ nên giao tuyến $(\alpha) \cap (SBC)$ là đường thẳng qua $N$ song song với $SC$, cắt $SB$ tại $P$ ($NP \parallel SC$).
- Vì $(\alpha) \parallel AB$, $P \in (\alpha) \cap (SAB)$ và $AB \subset (SAB)$ nên giao tuyến $(\alpha) \cap (SAB)$ là đường thẳng qua $P$ song song với $AB$, cắt $SA$ tại $Q$ ($PQ \parallel AB$).
- Nối $Q$ với $M$ ta được giao tuyến $(\alpha) \cap (SAD) = QM$. Vì $MN \parallel PQ$ (cùng song song với $AB$), thiết diện là hình thang $MNPQ$ (hai đáy là $MN$ và $PQ$).
- Tính độ dài hai đáy $MN$ và $PQ$:
  - Theo giả thiết $MA = 2MD \implies \frac{MD}{AD} = \frac{1}{3}$ và $\frac{MA}{AD} = \frac{2}{3}$.
  - Trong hình thang $ABCD$, gọi $I = AC \cap MN$. Theo định lí Thales:
    $$\frac{MI}{CD} = \frac{AM}{AD} = \frac{2}{3} \implies MI = \frac{2}{3}a; \quad \frac{IN}{AB} = \frac{CN}{CB} = \frac{DM}{DA} = \frac{1}{3} \implies IN = \frac{2a}{3}$$
    Suy ra $MN = MI + IN = \frac{2a}{3} + \frac{2a}{3} = \frac{4a}{3}$.
  - Trong $\triangle SBC$ có $NP \parallel SC \implies \frac{SP}{SB} = \frac{CN}{CB} = \frac{1}{3}$. Trong $\triangle SAB$ có $PQ \parallel AB \implies PQ = \frac{1}{3}AB = \frac{2a}{3}$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Không bao giờ quên điều kiện $d \not\subset (P)$** khi trình bày chứng minh $d \parallel (P)$.
> - **Mẹo dựng giao tuyến với $(\alpha) \parallel a$:** Ở mặt phẳng nào có chứa $a$ (hoặc đường song song với $a$) và đã có điểm chung $M \in (\alpha)$, lập tức kẻ qua $M$ đường thẳng song song với $a$.
> - **Tính chất bắc cầu không có cho đường và mặt:** Nếu $a \parallel (P)$ và $b \parallel (P)$ thì $a$ và $b$ **không nhất thiết song song** (chúng có thể cắt nhau, song song, trùng nhau hoặc chéo nhau).

[⬅ Quay lại danh mục chương](./README.md)
