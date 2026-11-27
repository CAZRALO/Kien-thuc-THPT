# 📌 Chủ Đề: Khoảng Cách Trong Không Gian

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương VIII: Quan Hệ Vuông Góc Trong Không Gian**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Xác định và tính được khoảng cách từ một điểm đến đường thẳng, từ một điểm đến mặt phẳng.
- Xác định và tính được khoảng cách giữa đường thẳng và mặt phẳng song song, giữa hai mặt phẳng song song.
- Hiểu rõ khái niệm đoạn vuông góc chung và biết cách tính khoảng cách giữa hai đường thẳng chéo nhau.
- Thành thạo kĩ thuật quy đổi khoảng cách (dời điểm) để giải nhanh các bài toán hình học không gian.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Khoảng Cách Từ Một Điểm Đến Đường Thẳng, Mặt Phẳng
- **Khoảng cách từ điểm $M$ đến đường thẳng $\Delta$**, kí hiệu $d(M, \Delta)$, là độ dài đoạn $MH$, với $H$ là hình chiếu vuông góc của $M$ lên $\Delta$.
- **Khoảng cách từ điểm $M$ đến mặt phẳng $(P)$**, kí hiệu $d(M, (P))$, là độ dài đoạn $MH$, với $H$ là hình chiếu vuông góc của $M$ lên $(P)$.
- *Quy ước:* Nếu $M \in \Delta$ thì $d(M, \Delta) = 0$; nếu $M \in (P)$ thì $d(M, (P)) = 0$.

### 2. Khoảng Cách Giữa Các Đối Tượng Song Song
- **Đường thẳng $a$ song song mặt phẳng $(P)$:** $d(a, (P)) = d(M, (P))$ với $M \in a$ bất kì.
- **Hai mặt phẳng $(P)$ và $(Q)$ song song:** $d\big((P), (Q)\big) = d(M, (Q))$ với $M \in (P)$ bất kì.

### 3. Khoảng Cách Giữa Hai Đường Thẳng Chéo Nhau
- **Đường vuông góc chung:** Đường thẳng $\Delta$ cắt cả hai đường thẳng chéo nhau $a, b$ và cùng vuông góc với cả $a, b$ gọi là đường vuông góc chung của $a$ và $b$ (duy nhất).
- **Đoạn vuông góc chung:** Nếu $\Delta$ cắt $a, b$ lần lượt tại $M, N$ thì $MN$ gọi là đoạn vuông góc chung.
- **Khoảng cách giữa hai đường thẳng chéo nhau $a$ và $b$**, kí hiệu $d(a, b)$, bằng độ dài đoạn vuông góc chung $MN$. Ngoài ra:
  + $d(a, b) = d\big(a, (P)\big)$ với $(P)$ là mặt phẳng chứa $b$ và song song với $a$.
  + $d(a, b) = d\big((P), (Q)\big)$ với $(P) \supset a$, $(Q) \supset b$ và $(P) \parallel (Q)$.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Quy tắc / Mô hình | Công thức tính nhanh | Điều kiện áp dụng |
| :--- | :--- | :--- |
| **Tỉ lệ khoảng cách (Cắt)** | $\dfrac{d(A, (P))}{d(B, (P))} = \dfrac{IA}{IB}$ | Đường thẳng $AB$ cắt $(P)$ tại $I$ |
| **Tỉ lệ khoảng cách (Song song)** | $d(A, (P)) = d(B, (P))$ | Đường thẳng $AB \parallel (P)$ |
| **Tứ diện vuông tại $O$** | $\dfrac{1}{d(O, (ABC))^2} = \dfrac{1}{OA^2} + \dfrac{1}{OB^2} + \dfrac{1}{OC^2}$ | $OA, OB, OC$ đôi một vuông góc tại $O$ |
| **Đoạn vuông góc chung đặc biệt** | $d(a, b) = d(I, b')$ | Dựng $(P) \perp a$ tại $I$; $b'$ là hình chiếu vuông góc của $b$ lên $(P)$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart LR
    A["Khoảng cách hai đường chéo nhau d(a, b)"] --> B{"a và b có vuông góc không?"}
    B -->|"Có"| C["Dựng (P) qua b và vuông góc a tại I; d(a,b) = d(I, b)"]
    B -->|"Không"| D["Dựng (P) chứa b và song song a"]
    D --> E["Chuyển về d(a, (P)) = d(M, (P)) với M trên a"]
    E --> F["Dùng tỉ lệ dời về chân đường cao H"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" fill="#f8fafc" font-size="15" font-weight="bold" text-anchor="middle">Dựng Khoảng Cách Từ Chân Đường Cao A Đến Mặt Bên (SBC)</text>
  <polygon points="105,215 390,215 305,152" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/>
  <line x1="105" y1="60" x2="105" y2="215" stroke="#22c55e" stroke-width="2.5"/>
  <line x1="105" y1="60" x2="390" y2="215" stroke="#94a3b8" stroke-width="1.8"/>
  <line x1="105" y1="60" x2="305" y2="152" stroke="#94a3b8" stroke-width="1.8"/>
  <line x1="105" y1="215" x2="347" y2="183" stroke="#f59e0b" stroke-width="2" stroke-dasharray="5,3"/>
  <line x1="105" y1="60" x2="347" y2="183" stroke="#f59e0b" stroke-width="2"/>
  <line x1="105" y1="215" x2="212" y2="115" stroke="#ef4444" stroke-width="2.6"/>
  <circle cx="105" cy="60" r="3.5" fill="#f8fafc"/><text x="90" y="58" fill="#f8fafc" font-size="13" font-weight="bold">S</text>
  <circle cx="105" cy="215" r="3.5" fill="#22c55e"/><text x="88" y="222" fill="#22c55e" font-size="13" font-weight="bold">A</text>
  <circle cx="390" cy="215" r="3.5" fill="#38bdf8"/><text x="398" y="222" fill="#38bdf8" font-size="13" font-weight="bold">B</text>
  <circle cx="305" cy="152" r="3.5" fill="#38bdf8"/><text x="312" y="148" fill="#38bdf8" font-size="13" font-weight="bold">C</text>
  <circle cx="347" cy="183" r="3.5" fill="#f59e0b"/><text x="357" y="185" fill="#f59e0b" font-size="13" font-weight="bold">K</text>
  <circle cx="212" cy="115" r="4" fill="#ef4444"/><text x="220" y="110" fill="#ef4444" font-size="13" font-weight="bold">H</text>
  <rect x="24" y="238" width="492" height="30" rx="6" fill="#1e293b" stroke="#334155"/>
  <text x="270" y="258" fill="#e2e8f0" font-size="12" text-anchor="middle">Bước 1: Kẻ AK ⊥ BC | Bước 2: Kẻ AH ⊥ SK =&gt; AH ⊥ (SBC), d(A, (SBC)) = AH</text>
</svg>
<br><em>Hình 2: Mô hình 2 nét dựng khoảng cách từ chân đường cao $A$ đến mặt phẳng $(SBC)$.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Khoảng Cách Từ Một Điểm Đến Mặt Phẳng
1. **Điểm là chân đường cao $A$ ($SA \perp \text{đáy}$):**
   - *Bước 1:* Kẻ $AK \perp BC$ ($BC$ là giao tuyến của mặt bên với đáy).
   - *Bước 2:* Nối $SK$, kẻ $AH \perp SK$. Khi đó $d\big(A, (SBC)\big) = AH$ và $\dfrac{1}{AH^2} = \dfrac{1}{SA^2} + \dfrac{1}{AK^2}$.
2. **Điểm $M$ bất kì:** Dùng tỉ lệ đoạn thẳng trên đường nối $MA$ với mặt phẳng $(P)$ để quy về chân đường cao $A$.

### Dạng 2: Khoảng Cách Giữa Hai Đường Thẳng Chéo Nhau $a$ Và $b$
- **Phương pháp phổ biến:** Chọn mặt phẳng $(P)$ chứa $b$ và song song với $a$ (qua một điểm trên $b$ kẻ đường thẳng $a' \parallel a$). Khi đó $d(a, b) = d\big(M, (P)\big)$ với $M \in a$, rồi đưa về Dạng 1.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Mức độ Nhận biết – Thông hiểu)
Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình chữ nhật tâm $O$, $AB = a$, $AD = a\sqrt{3}$, $SA \perp (ABCD)$ và $SA = a\sqrt{3}$. Tính khoảng cách từ điểm $A$ và điểm $C$ đến mặt phẳng $(SBD)$.

**Lời giải:**
1. Tứ diện $S.ABD$ có $SA, AB, AD$ đôi một vuông góc tại $A$. Kẻ $AK \perp BD$ tại $K$ và $AH \perp SK$ tại $H$. Vì $BD \perp (SAK)$ nên $BD \perp AH$, suy ra $AH \perp (SBD) \Rightarrow d\big(A, (SBD)\big) = AH$.
2. Áp dụng hệ thức lượng trong tứ diện vuông $S.ABD$:
   $$\frac{1}{AH^2} = \frac{1}{SA^2} + \frac{1}{AB^2} + \frac{1}{AD^2} = \frac{1}{3a^2} + \frac{1}{a^2} + \frac{1}{3a^2} = \frac{5}{3a^2}$$
   Suy ra $d\big(A, (SBD)\big) = AH = \frac{a\sqrt{15}}{5}$.
3. Vì $AC \cap BD = O$ và $O$ là trung điểm $AC$ nên:
   $$\frac{d\big(C, (SBD)\big)}{d\big(A, (SBD)\big)} = \frac{OC}{OA} = 1 \Rightarrow d\big(C, (SBD)\big) = \frac{a\sqrt{15}}{5}$$

### Ví dụ 2 (Mức độ Vận dụng)
Cho hình lăng trụ đứng $ABC.A'B'C'$ có đáy $ABC$ là tam giác vuông cân tại $B$, $BA = BC = a$ và cạnh bên $BB' = a$. Tính khoảng cách giữa hai đường thẳng chéo nhau $A'B$ và $AC$.

**Lời giải:**
1. Vì $AC \parallel A'C'$ và $A'C' \subset (A'BC')$ nên $AC \parallel (A'BC')$. Do đó:
   $$d(A'B, AC) = d\big(AC, (A'BC')\big) = d\big(A, (A'BC')\big)$$
2. Xét hình vuông $ABB'A'$ (vì lăng trụ đứng và $BA = BB' = a$). Hai đường chéo $A'B$ và $AB'$ cắt nhau tại trung điểm $I$ của $AB'$. Vì $I \in A'B \subset (A'BC')$ nên:
   $$d\big(A, (A'BC')\big) = d\big(B', (A'BC')\big)$$
3. Vì lăng trụ đứng và $\widehat{A'B'C'} = 90^\circ$ nên ba đoạn $B'B, B'A', B'C'$ đôi một vuông góc tại $B'$ và đều bằng $a$.
4. Áp dụng hệ thức tứ diện vuông tại $B'$ cho $B'.A'BC'$:
   $$\frac{1}{d\big(B', (A'BC')\big)^2} = \frac{1}{B'B^2} + \frac{1}{B'A'^2} + \frac{1}{B'C'^2} = \frac{1}{a^2} + \frac{1}{a^2} + \frac{1}{a^2} = \frac{3}{a^2}$$
   Vậy $d(A'B, AC) = \frac{a\sqrt{3}}{3}$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Chiến thuật tính khoảng cách nhanh:**
> - **Luôn quy về chân đường cao:** Dùng tỉ lệ đoạn cắt mặt phẳng hoặc tính chất song song để dời điểm về chân đường cao.
> - **Gặp góc vuông ở đáy + đường cao:** Nghĩ ngay đến mô hình **tứ diện vuông** để dùng công thức $\dfrac{1}{h^2} = \dfrac{1}{x^2} + \dfrac{1}{y^2} + \dfrac{1}{z^2}$.
> - **Chéo nhau khó dựng đoạn vuông góc chung:** Chuyển ngay sang khoảng cách từ đường đến mặt song song chứa đường còn lại.

---
[⬅ Quay lại danh mục chương](./README.md)
