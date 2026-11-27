# 📌 Chủ Đề: Biến cố hợp, biến cố giao, hai biến cố xung khắc, độc lập

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương IX: Xác Suất**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nhận biết và mô tả được **biến cố hợp**, **biến cố giao**, **biến cố đối** thông qua ngôn ngữ tập hợp và tình huống thực tiễn.
- Hiểu rõ khái niệm **hai biến cố xung khắc** và **hai biến cố độc lập**; phân biệt chính xác hai khái niệm này.
- Xác định được tập hợp các kết quả thuận lợi cho $A \cup B$, $A \cap B$ và kiểm tra tính xung khắc, tính độc lập của hai biến cố trong các bài toán xác suất.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Biến cố hợp và biến cố giao
Cho phép thử ngẫu nhiên có không gian mẫu $\Omega$, xét hai biến cố $A$ và $B$ (là các tập con của $\Omega$).
- **Biến cố hợp** của $A$ và $B$, kí hiệu là $A \cup B$, là biến cố: *"A hoặc B xảy ra"* (tức là có ít nhất một trong hai biến cố $A$, $B$ xảy ra). Tập hợp mô tả biến cố hợp là $A \cup B$.
- **Biến cố giao** của $A$ và $B$, kí hiệu là $A \cap B$ (hoặc $AB$), là biến cố: *"Cả A và B đều xảy ra"*. Tập hợp mô tả biến cố giao là $A \cap B$.
- **Biến cố đối** của $A$, kí hiệu $\overline{A}$, là biến cố: *"A không xảy ra"*, với $\overline{A} = \Omega \setminus A$.

### 2. Hai biến cố xung khắc
- **Định nghĩa:** Hai biến cố $A$ và $B$ được gọi là **xung khắc** nếu $A$ và $B$ không bao giờ đồng thời xảy ra trong cùng một phép thử.
- **Điều kiện tương đương:** $A$ và $B$ xung khắc $\Leftrightarrow A \cap B = \varnothing$.
- **Lưu ý:** Hai biến cố đối nhau ($A$ và $\overline{A}$) luôn xung khắc và có hợp bằng $\Omega$, nhưng hai biến cố xung khắc chưa chắc là hai biến cố đối nhau.

### 3. Hai biến cố độc lập và bảng so sánh
- **Định nghĩa:** Hai biến cố $A$ và $B$ được gọi là **độc lập** nếu việc xảy ra hay không xảy ra của biến cố này không làm ảnh hưởng tới xác suất xảy ra của biến cố kia.
- **Tính chất cơ bản:** Nếu $A$ và $B$ độc lập thì các cặp $(A, \overline{B})$, $(\overline{A}, B)$ và $(\overline{A}, \overline{B})$ cũng độc lập với nhau.
- **Dấu hiệu nhận biết bằng công thức:** Hai biến cố $A$ và $B$ độc lập $\Leftrightarrow P(A \cap B) = P(A) \cdot P(B)$.

| Tiêu chí | Hai biến cố xung khắc | Hai biến cố độc lập |
| :--- | :--- | :--- |
| **Bản chất** | Không thể cùng xảy ra | Không ảnh hưởng đến xác suất của nhau |
| **Biểu thức** | $A \cap B = \varnothing$ | $P(A \cap B) = P(A) \cdot P(B)$ |
| **Quan hệ với nhau** | Nếu $P(A) > 0, P(B) > 0$ và $A, B$ xung khắc thì $A, B$ **không** độc lập | Nếu $A, B$ độc lập với $P(A), P(B) > 0$ thì $A, B$ **không** xung khắc |

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ
- Biến cố hợp và giao qua ngôn ngữ tập hợp:
$$A \cup B = \{ \omega \in \Omega \mid \omega \in A \text{ hoặc } \omega \in B \}, \qquad A \cap B = \{ \omega \in \Omega \mid \omega \in A \text{ và } \omega \in B \}$$
- Điều kiện xung khắc:
$$A \text{ và } B \text{ xung khắc} \iff A \cap B = \varnothing \implies P(A \cap B) = 0$$
- Điều kiện độc lập (dấu hiệu kiểm chứng):
$$A \text{ và } B \text{ độc lập} \iff P(A \cap B) = P(A) \cdot P(B)$$
- Luật De Morgan cho biến cố đối:
$$\overline{A \cup B} = \overline{A} \cap \overline{B}, \qquad \overline{A \cap B} = \overline{A} \cup \overline{B}$$

Trong đó: $\Omega$ là không gian mẫu; $P(A), P(B) \in [0; 1]$ là xác suất của các biến cố $A, B$.

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    Root["Quan hệ giữa hai biến cố A và B"] --> Hop["Biến cố hợp A ∪ B: Ít nhất một xảy ra"]
    Root --> Giao["Biến cố giao A ∩ B: Cả hai cùng xảy ra"]
    Root --> XK["Hai biến cố xung khắc: A ∩ B = ∅"]
    Root --> DL["Hai biến cố độc lập: P(A ∩ B) = P(A).P(B)"]
    XK --> Note1["Không đồng thời xảy ra"]
    DL --> Note2["Xảy ra hay không của A không ảnh hưởng B"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="2" y="2" width="536" height="276" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="135" y="30" fill="#38bdf8" font-size="14" font-weight="bold" text-anchor="middle" font-family="sans-serif">BIẾN CỐ GIAO &amp; HỢP</text>
  <text x="405" y="30" fill="#f59e0b" font-size="14" font-weight="bold" text-anchor="middle" font-family="sans-serif">HAI BIẾN CỐ XUNG KHẮC</text>
  <line x1="270" y1="20" x2="270" y2="260" stroke="#334155" stroke-width="1.5" stroke-dasharray="5,5"/>

  <rect x="22" y="45" width="226" height="175" rx="8" fill="#1e293b" stroke="#475569" stroke-width="1.5"/>
  <text x="34" y="65" fill="#94a3b8" font-size="13" font-weight="bold" font-family="sans-serif">Ω</text>
  <circle cx="105" cy="135" r="54" fill="#38bdf8" fill-opacity="0.25" stroke="#38bdf8" stroke-width="2"/>
  <circle cx="165" cy="135" r="54" fill="#22c55e" fill-opacity="0.25" stroke="#22c55e" stroke-width="2"/>
  <text x="82" y="138" fill="#38bdf8" font-size="15" font-weight="bold" font-family="sans-serif">A</text>
  <text x="182" y="138" fill="#22c55e" font-size="15" font-weight="bold" font-family="sans-serif">B</text>
  <text x="135" y="138" fill="#f8fafc" font-size="12" font-weight="bold" text-anchor="middle" font-family="sans-serif">A ∩ B</text>
  <text x="135" y="246" fill="#cbd5e1" font-size="12" text-anchor="middle" font-family="sans-serif">Vùng phủ cả hai vòng tròn: A ∪ B</text>

  <rect x="292" y="45" width="226" height="175" rx="8" fill="#1e293b" stroke="#475569" stroke-width="1.5"/>
  <text x="304" y="65" fill="#94a3b8" font-size="13" font-weight="bold" font-family="sans-serif">Ω</text>
  <circle cx="352" cy="135" r="46" fill="#f59e0b" fill-opacity="0.25" stroke="#f59e0b" stroke-width="2"/>
  <circle cx="458" cy="135" r="46" fill="#ef4444" fill-opacity="0.25" stroke="#ef4444" stroke-width="2"/>
  <text x="352" y="140" fill="#f59e0b" font-size="15" font-weight="bold" text-anchor="middle" font-family="sans-serif">A</text>
  <text x="458" y="140" fill="#ef4444" font-size="15" font-weight="bold" text-anchor="middle" font-family="sans-serif">B</text>
  <text x="405" y="246" fill="#cbd5e1" font-size="12" text-anchor="middle" font-family="sans-serif">Không có phần chung: A ∩ B = ∅</text>
</svg>
<br><em>Hình 1: Minh họa biểu đồ Ven cho biến cố giao, biến cố hợp và hai biến cố xung khắc.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Xác định biến cố hợp, biến cố giao và kiểm tra tính xung khắc
- **Phương pháp:**
  1. Liệt kê (hoặc mô tả) không gian mẫu $\Omega$ và tập hợp các kết quả thuận lợi của $A$, $B$.
  2. Tìm $A \cup B$ (lấy tất cả phần tử thuộc ít nhất một trong hai tập) và $A \cap B$ (lấy phần tử chung).
  3. Kết luận $A, B$ xung khắc nếu $A \cap B = \varnothing$; ngược lại thì không xung khắc.

### Dạng 2: Kiểm tra hai biến cố có độc lập hay không
- **Phương pháp:**
  1. **Theo bản chất phép thử:** Nếu $A$ và $B$ gắn với hai phép thử tách biệt không tác động lẫn nhau (tung hai đồng xu, hai người bắn độc lập, rút có hoàn lại), ta kết luận ngay $A$ và $B$ độc lập.
  2. **Theo công thức xác suất:** Tính $P(A)$, $P(B)$ và $P(A \cap B)$. So sánh $P(A \cap B)$ với tích $P(A) \cdot P(B)$: bằng nhau thì độc lập, khác nhau thì không độc lập.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Gieo một con xúc xắc cân đối và đồng chất một lần. Xét các biến cố:
- $A$: "Số chấm xuất hiện là số chẵn";
- $B$: "Số chấm xuất hiện lớn hơn $4$";
- $C$: "Số chấm xuất hiện là số lẻ nhỏ hơn $4$".

a) Hãy xác định các tập hợp $A \cup B$, $A \cap B$ và $A \cap C$.  
b) Trong hai cặp biến cố $(A, C)$ và $(A, B)$, cặp nào xung khắc, cặp nào độc lập?

**Lời giải:**  
Không gian mẫu $\Omega = \{1; 2; 3; 4; 5; 6\}$, có $n(\Omega) = 6$.  
Các tập hợp mô tả biến cố là: $A = \{2; 4; 6\}$, $B = \{5; 6\}$, $C = \{1; 3\}$.

a) Ta có:
- $A \cup B = \{2; 4; 5; 6\}$ (biến cố "số chấm là số chẵn hoặc lớn hơn $4$").
- $A \cap B = \{6\}$ (biến cố "số chấm vừa chẵn vừa lớn hơn $4$").
- $A \cap C = \varnothing$.

b) Xét tính xung khắc và độc lập:
- Vì $A \cap C = \varnothing$ nên $A$ và $C$ là **hai biến cố xung khắc**. Do $P(A) = \frac{1}{2} > 0$, $P(C) = \frac{1}{3} > 0$ nên $P(A \cap C) = 0 \ne P(A) \cdot P(C)$, suy ra $A$ và $C$ **không độc lập**.
- Vì $A \cap B = \{6\} \ne \varnothing$ nên $A$ và $B$ **không xung khắc**. Mặt khác:
$$P(A) = \frac{3}{6} = \frac{1}{2}, \quad P(B) = \frac{2}{6} = \frac{1}{3}, \quad P(A \cap B) = \frac{1}{6}$$
Ta thấy $P(A \cap B) = \frac{1}{6} = \frac{1}{2} \cdot \frac{1}{3} = P(A) \cdot P(B)$. Vậy $A$ và $B$ là **hai biến cố độc lập**.

### Ví dụ 2 (Vận dụng)
Chọn ngẫu nhiên một số tự nhiên từ tập hợp $S = \{1; 2; 3; \dots; 20\}$. Xét ba biến cố:
- $A$: "Số được chọn chia hết cho $2$";
- $B$: "Số được chọn chia hết cho $5$";
- $C$: "Số được chọn chia hết cho $3$".

Chứng minh rằng cặp $(A, B)$ độc lập, nhưng cặp $(B, C)$ không độc lập.

**Lời giải:**  
Số phần tử của không gian mẫu là $n(\Omega) = 20$. Liệt kê các biến cố:
- $A = \{2; 4; 6; 8; 10; 12; 14; 16; 18; 20\} \implies n(A) = 10 \implies P(A) = \frac{10}{20} = \frac{1}{2}$.
- $B = \{5; 10; 15; 20\} \implies n(B) = 4 \implies P(B) = \frac{4}{20} = \frac{1}{5}$.
- $C = \{3; 6; 9; 12; 15; 18\} \implies n(C) = 6 \implies P(C) = \frac{6}{20} = \frac{3}{10}$.

Xét cặp $(A, B)$: Biến cố giao $A \cap B = \{10; 20\} \implies P(A \cap B) = \frac{2}{20} = \frac{1}{10}$.  
Ta có: $P(A) \cdot P(B) = \frac{1}{2} \cdot \frac{1}{5} = \frac{1}{10} = P(A \cap B)$. Vậy $A$ và $B$ **độc lập**.

Xét cặp $(B, C)$: Biến cố giao $B \cap C = \{15\} \implies P(B \cap C) = \frac{1}{20}$.  
Ta có: $P(B) \cdot P(C) = \frac{1}{5} \cdot \frac{3}{10} = \frac{3}{50} \ne \frac{1}{20} = P(B \cap C)$. Vậy $B$ và $C$ **không độc lập**.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Ghi nhớ vàng & tránh nhầm lẫn:**
> - **Từ khóa đề bài:** "Hoặc / ít nhất một" $\rightarrow$ dùng **Hợp** ($A \cup B$); "Và / đồng thời / cả hai" $\rightarrow$ dùng **Giao** ($A \cap B$).
> - **Sai lầm kinh điển:** Đồng nhất *xung khắc* với *độc lập*. Thực tế với $P(A), P(B) > 0$, hai biến cố đã xung khắc thì **chắc chắn không độc lập** (vì việc biến cố này xảy ra buộc biến cố kia không thể xảy ra).
> - **Mẹo kiểm tra độc lập:** Khi đề không cho hai phép thử tách biệt, luôn kiểm tra đẳng thức $P(A \cap B) = P(A) \cdot P(B)$.

---
[⬅ Quay lại danh mục chương](./README.md)
