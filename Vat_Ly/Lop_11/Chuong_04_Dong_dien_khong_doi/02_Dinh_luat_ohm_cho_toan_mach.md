# 📌 Chủ Đề: Định Luật Ohm cho Toàn Mạch và Hiện Tượng Đoản Mạch

> **Chương trình:** Vật Lí 11 (GDPT 2018)  
> **Chương IV: Dòng Điện Không Đổi**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Phát biểu và viết được biểu thức định luật Ohm cho đoạn mạch chứa điện trở và cho toàn mạch kín $I = \frac{E}{R_N + r}$.
- Phân biệt được suất điện động $E$ và hiệu điện thế giữa hai cực nguồn điện $U_N = E - Ir$.
- Giải thích được hiện tượng đoản mạch, nguyên nhân gây nguy hiểm và các biện pháp phòng tránh an toàn trong mạng điện.
- Vận dụng định luật Ohm và đọc hiểu đồ thị $U_N(I)$ để xác định suất điện động $E$ và điện trở trong $r$ của nguồn điện.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Định luật Ohm cho đoạn mạch chứa điện trở
- Cường độ dòng điện chạy qua một dây dẫn kim loại (ở nhiệt độ không đổi) tỉ lệ thuận với hiệu điện thế đặt vào hai đầu dây dẫn và tỉ lệ nghịch với điện trở của nó: $I = \frac{U}{R}$.
- **Đặc trưng Vôn - Ampe ($I - U$):** Với vật dẫn tuân theo định luật Ohm (điện trở thuần), đồ thị $I(U)$ là đường thẳng đi qua gốc tọa độ với độ dốc $\tan\alpha = \frac{1}{R}$. Với đèn sợi đốt hay điốt bán dẫn, đường đặc trưng là đường cong phi tuyến.

### 2. Định luật Ohm cho toàn mạch
- Xét mạch điện kín gồm nguồn điện có suất điện động $E$, điện trở trong $r$ nối với mạch ngoài có điện trở tương đương $R_N$.
- **Phát biểu:** Cường độ dòng điện chạy trong mạch điện kín tỉ lệ thuận với suất điện động của nguồn điện và tỉ lệ nghịch với tổng điện trở toàn phần (gồm điện trở mạch ngoài và điện trở trong) của mạch:
  $$I = \frac{E}{R_N + r}$$
- **Mối liên hệ giữa $E$ và hiệu điện thế mạch ngoài $U_N$:**
  - Theo định luật bảo toàn năng lượng, $E = U_N + Ir = I(R_N + r)$, trong đó $U_N = I R_N$ là độ giảm thế mạch ngoài (cũng chính là hiệu điện thế giữa hai cực nguồn điện) và $Ir$ là độ giảm thế mạch trong.
  - Suy ra: $U_N = E - Ir$. Khi mạch hở ($I = 0$) hoặc $r \approx 0$, ta có $U_N = E$.

### 3. Hiện tượng đoản mạch (ngắn mạch)
- **Định nghĩa:** Hiện tượng đoản mạch xảy ra khi hai cực của nguồn điện được nối trực tiếp với nhau bằng dây dẫn có điện trở rất nhỏ ($R_N \approx 0$).
- **Hệ quả:** Khi $R_N \to 0$, cường độ dòng điện trong mạch tăng vọt lên giá trị cực đại $I_{\text{đm}} = \frac{E}{r}$. Vì $r$ thường rất nhỏ (đặc biệt với acquy hay lưới điện), dòng $I_{\text{đm}}$ cực lớn làm dây dẫn và nguồn điện nóng lên nhanh chóng, gây hỏng nguồn hoặc hỏa hoạn.
- **Phòng tránh:** Mắc cầu chì hoặc aptomat (CB) nối tiếp với mạch điện để tự động ngắt mạch khi dòng điện vượt quá giới hạn an toàn.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

$$I = \frac{E}{R_N + r}$$

$$U_N = I \cdot R_N = E - I \cdot r$$

$$I_{\text{đm}} = \frac{E}{r} \qquad \text{(khi } R_N = 0\text{)}$$

$$R_{\text{nt}} = R_1 + R_2 + \dots \qquad \bigg| \qquad \frac{1}{R_{//}} = \frac{1}{R_1} + \frac{1}{R_2} + \dots$$

- $E$: suất điện động của nguồn điện ($\text{V}$); $r$: điện trở trong của nguồn ($\Omega$).
- $R_N$: điện trở tương đương của mạch ngoài ($\Omega$); $U_N$: hiệu điện thế hai đầu mạch ngoài ($\text{V}$).
- $I$: cường độ dòng điện trong mạch chính ($\text{A}$); $I_{\text{đm}}$: cường độ dòng điện đoản mạch ($\text{A}$).

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart LR
    A["Mạch điện kín: Nguồn (E, r) và Mạch ngoài R_N"] --> B["Tính điện trở tương đương R_N"]
    B --> C["Định luật Ohm: I = E / (R_N + r)"]
    C --> D["Hiệu điện thế mạch ngoài: U_N = E - I.r"]
    C --> E["Nếu R_N tiến về 0"]
    E --> F["Đoản mạch: I_đm = E / r rất lớn"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="2" y="2" width="536" height="276" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="26" fill="#38bdf8" font-family="sans-serif" font-size="14" font-weight="bold" text-anchor="middle">MẠCH KÍN VÀ ĐỒ THỊ ĐẶC TRƯNG U_N(I) CỦA NGUỒN</text>
  <!-- Sơ đồ mạch bên trái -->
  <rect x="24" y="48" width="215" height="210" rx="8" fill="#1e293b" stroke="#334155" stroke-width="1.5"/>
  <text x="132" y="70" fill="#e2e8f0" font-family="sans-serif" font-size="12" font-weight="bold" text-anchor="middle">Sơ đồ mạch toàn phần</text>
  <rect x="52" y="92" width="160" height="120" fill="none" stroke="#94a3b8" stroke-width="2.5"/>
  <!-- Nguồn (E, r) ở cạnh dưới -->
  <rect x="85" y="196" width="94" height="30" rx="4" fill="#0f172a" stroke="#f59e0b" stroke-width="1.5"/>
  <text x="132" y="216" fill="#f59e0b" font-family="sans-serif" font-size="12" font-weight="bold" text-anchor="middle">Nguồn (E, r)</text>
  <!-- Mạch ngoài R_N ở cạnh trên -->
  <rect x="92" y="78" width="80" height="26" rx="4" fill="#0f172a" stroke="#38bdf8" stroke-width="2"/>
  <text x="132" y="96" fill="#38bdf8" font-family="sans-serif" font-size="12" font-weight="bold" text-anchor="middle">R_N</text>
  <!-- Mũi tên I -->
  <polygon points="52,140 47,152 57,152" fill="#22c55e"/>
  <text x="38" y="152" fill="#22c55e" font-family="sans-serif" font-size="12" font-weight="bold">I</text>
  <text x="132" y="246" fill="#94a3b8" font-family="sans-serif" font-size="11" text-anchor="middle">I = E / (R_N + r)</text>
  <!-- Đồ thị bên phải -->
  <rect x="256" y="48" width="260" height="210" rx="8" fill="#1e293b" stroke="#334155" stroke-width="1.5"/>
  <text x="386" y="70" fill="#e2e8f0" font-family="sans-serif" font-size="12" font-weight="bold" text-anchor="middle">Đồ thị U_N = E - rI</text>
  <!-- Trục tọa độ -->
  <line x1="300" y1="225" x2="490" y2="225" stroke="#94a3b8" stroke-width="2"/>
  <polygon points="490,225 482,221 482,229" fill="#94a3b8"/>
  <line x1="300" y1="225" x2="300" y2="90" stroke="#94a3b8" stroke-width="2"/>
  <polygon points="300,90 296,98 304,98" fill="#94a3b8"/>
  <text x="284" y="100" fill="#e2e8f0" font-family="sans-serif" font-size="11">U_N</text>
  <text x="486" y="242" fill="#e2e8f0" font-family="sans-serif" font-size="11">I</text>
  <text x="290" y="238" fill="#94a3b8" font-family="sans-serif" font-size="11">0</text>
  <!-- Đường thẳng U_N = E - rI -->
  <line x1="300" y1="115" x2="465" y2="225" stroke="#38bdf8" stroke-width="3"/>
  <circle cx="300" cy="115" r="4" fill="#f59e0b"/>
  <text x="284" y="120" fill="#f59e0b" font-family="sans-serif" font-size="12" font-weight="bold">E</text>
  <circle cx="465" cy="225" r="4" fill="#ef4444"/>
  <text x="458" y="245" fill="#ef4444" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">I_đm = E/r</text>
  <text x="415" y="150" fill="#38bdf8" font-family="sans-serif" font-size="11" text-anchor="middle">Hệ số góc = -r</text>
</svg>
<br><em>Hình 1: Mạch điện kín toàn phần và đồ thị phụ thuộc của hiệu điện thế mạch ngoài U_N theo cường độ dòng điện I</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính dòng điện, hiệu điện thế và dòng đoản mạch
- **Bước 1:** Quy gọn mạch ngoài thành một điện trở tương đương $R_N$ (dùng quy tắc ghép nối tiếp và song song).
- **Bước 2:** Tính cường độ dòng điện mạch chính $I = \frac{E}{R_N + r}$.
- **Bước 3:** Tính $U_N = I R_N = E - Ir$, từ đó suy ra cường độ dòng điện qua từng nhánh của mạch ngoài. Khi có đoản mạch ($R_N = 0$), dùng $I_{\text{đm}} = \frac{E}{r}$.

### Dạng 2: Xác định $(E, r)$ từ hai trạng thái mạch hoặc từ đồ thị $U_N(I)$
- **Bước 1:** Thiết lập hệ 2 phương trình dạng $E = U_{N1} + I_1 r$ và $E = U_{N2} + I_2 r$ (với $I_k = \frac{U_{Nk}}{R_{Nk}}$).
- **Bước 2:** Giải hệ phương trình để tìm $r = \frac{U_{N1} - U_{N2}}{I_2 - I_1}$ và $E$. Nếu có đồ thị $U_N(I)$, đọc giao điểm trục tung là $E$ và độ lớn hệ số góc là $r = \frac{E - U_N}{I}$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Cho mạch điện kín gồm nguồn điện có suất điện động $E = 9\,\text{V}$, điện trở trong $r = 1\,\Omega$ nối với điện trở mạch ngoài $R_N = 8\,\Omega$.
a) Tính cường độ dòng điện $I$ trong mạch và hiệu điện thế mạch ngoài $U_N$.
b) Nếu hai cực của nguồn bị nối tắt (đoản mạch) bởi dây dẫn có điện trở không đáng kể, cường độ dòng điện đoản mạch $I_{\text{đm}}$ bằng bao nhiêu?

**Lời giải:**
a) Áp dụng định luật Ohm cho toàn mạch:
   $$I = \frac{E}{R_N + r} = \frac{9}{8 + 1} = 1\,\text{A}$$
   Hiệu điện thế mạch ngoài:
   $$U_N = I \cdot R_N = 1 \cdot 8 = 8\,\text{V}$$
b) Khi đoản mạch ($R_N \approx 0$), cường độ dòng điện qua nguồn là:
   $$I_{\text{đm}} = \frac{E}{r} = \frac{9}{1} = 9\,\text{A}$$

### Ví dụ 2 (Vận dụng)
Một nguồn điện $(E, r)$ được mắc với mạch ngoài gồm hai điện trở $R_1 = 6\,\Omega$ và $R_2 = 12\,\Omega$ mắc song song. Khi đó vôn kế lí tưởng đo hiệu điện thế mạch ngoài chỉ $U_N = 4\,\text{V}$. Nếu tháo bỏ $R_2$ (mạch ngoài chỉ còn $R_1$) thì hiệu điện thế mạch ngoài là $U'_N = 4{,}5\,\text{V}$. Tìm suất điện động $E$ và điện trở trong $r$ của nguồn điện.

**Lời giải:**
- **Trường hợp 1 ($R_1 // R_2$):** Điện trở tương đương mạch ngoài là:
  $$R_{N1} = \frac{R_1 R_2}{R_1 + R_2} = \frac{6 \cdot 12}{6 + 12} = 4\,\Omega$$
  Cường độ dòng điện mạch chính: $I_1 = \frac{U_N}{R_{N1}} = \frac{4}{4} = 1\,\text{A}$.
  Ta có phương trình toàn mạch: $E = U_N + I_1 r = 4 + r \quad (1)$.
- **Trường hợp 2 (chỉ có $R_1 = 6\,\Omega$):**
  Cường độ dòng điện mạch chính: $I_2 = \frac{U'_N}{R_1} = \frac{4{,}5}{6} = 0{,}75\,\text{A}$.
  Ta có phương trình toàn mạch: $E = U'_N + I_2 r = 4{,}5 + 0{,}75 r \quad (2)$.
- Từ (1) và (2): $4 + r = 4{,}5 + 0{,}75 r \implies 0{,}25 r = 0{,}5 \implies r = 2\,\Omega$.
- Thay vào (1) ta được: $E = 4 + 2 = 6\,\text{V}$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Bộ ba công thức vàng:** $I = \frac{E}{R_N + r}$; $U_N = E - Ir = I R_N$; $I_{\text{đm}} = \frac{E}{r}$.
> - **Lỗi thường gặp:** Nhầm $U_N = E$ khi mạch đang kín có dòng chạy qua ($r \ne 0$), hoặc quên tính $r$ ở mẫu số trong định luật Ohm toàn mạch.
> - **Mẹo đọc đồ thị $U_N(I)$:** Giao điểm với trục tung $U_N$ là suất điện động $E$; giao điểm với trục hoành $I$ là dòng đoản mạch $I_{\text{đm}} = \frac{E}{r}$; độ dốc đường thẳng cho giá trị điện trở trong $r = \frac{E - U_N}{I}$.

---
[⬅ Quay lại danh mục chương](./README.md)
