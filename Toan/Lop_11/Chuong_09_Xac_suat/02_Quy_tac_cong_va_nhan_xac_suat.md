# 📌 Chủ Đề: Công thức cộng xác suất, công thức nhân xác suất cho biến cố độc lập

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương IX: Xác Suất**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nắm vững và vận dụng chính xác **công thức cộng xác suất** cho hai biến cố bất kì và trường hợp hai biến cố xung khắc.
- Nắm vững và vận dụng **công thức nhân xác suất cho hai (hoặc nhiều) biến cố độc lập**.
- Biết kết hợp linh hoạt quy tắc cộng, quy tắc nhân và **biến cố đối** để giải các bài toán xác suất thực tiễn (đặc biệt là bài toán "có ít nhất một...").

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Công thức cộng xác suất
Khi tính xác suất của biến cố hợp $A \cup B$ ("A hoặc B xảy ra"), ta cần cộng xác suất của từng biến cố nhưng phải trừ đi phần giao đã bị đếm lặp hai lần:
- **Trường hợp tổng quát:** Với hai biến cố $A$ và $B$ bất kì, ta luôn có:
  $$P(A \cup B) = P(A) + P(B) - P(A \cap B)$$
- **Trường hợp xung khắc:** Nếu $A$ và $B$ xung khắc ($A \cap B = \varnothing$ nên $P(A \cap B) = 0$) thì:
  $$P(A \cup B) = P(A) + P(B)$$

### 2. Công thức nhân xác suất cho hai biến cố độc lập
Khi tính xác suất của biến cố giao $A \cap B$ ("cả A và B cùng xảy ra"):
- Nếu $A$ và $B$ là **hai biến cố độc lập**, xác suất của biến cố giao bằng tích xác suất của hai biến cố thành phần:
  $$P(A \cap B) = P(A) \cdot P(B)$$
- **Mở rộng:** Nếu $n$ biến cố $A_1, A_2, \dots, A_n$ độc lập toàn phần (chẳng hạn kết quả của $n$ phép thử độc lập nhau) thì:
  $$P(A_1 \cap A_2 \cap \dots \cap A_n) = P(A_1) \cdot P(A_2) \cdots P(A_n)$$
- *(Lưu ý theo chương trình GDPT 2018: Trường hợp hai biến cố không độc lập sẽ được giải quyết bằng công thức nhân xác suất có điều kiện ở lớp 12).*

### 3. Chiến lược kết hợp biến cố đối
Để tính xác suất biến cố "có ít nhất một biến cố trong $A_1, A_2, \dots, A_n$ xảy ra" (khi các biến cố độc lập), thay vì chia nhiều trường hợp rời nhau, ta thường dùng biến cố đối:
- Gọi $E = A_1 \cup A_2 \cup \dots \cup A_n \implies \overline{E} = \overline{A_1} \cap \overline{A_2} \cap \dots \cap \overline{A_n}$ ("tất cả đều không xảy ra").
- Vì $\overline{A_1}, \overline{A_2}, \dots, \overline{A_n}$ cũng độc lập nên $P(E) = 1 - P(\overline{A_1}) \cdot P(\overline{A_2}) \cdots P(\overline{A_n})$.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ
- **Công thức cộng xác suất tổng quát:**
$$P(A \cup B) = P(A) + P(B) - P(A \cap B)$$
- **Công thức cộng cho hai biến cố xung khắc ($A \cap B = \varnothing$):**
$$P(A \cup B) = P(A) + P(B)$$
- **Công thức xác suất biến cố đối:**
$$P(\overline{A}) = 1 - P(A)$$
- **Công thức nhân xác suất cho các biến cố độc lập:**
$$P(A \cap B) = P(A) \cdot P(B), \qquad P(A \cap \overline{B}) = P(A) \cdot [1 - P(B)]$$
- **Công thức "ít nhất một" với hai biến cố độc lập $A, B$:**
$$P(A \cup B) = 1 - P(\overline{A} \cap \overline{B}) = 1 - [1 - P(A)] \cdot [1 - P(B)]$$

Trong đó: $P(A), P(B) \in [0; 1]$ là xác suất xảy ra của các biến cố $A, B$; $\overline{A}, \overline{B}$ là các biến cố đối tương ứng.

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart LR
    Q["Bài toán tính P"] --> H{"Hỏi biến cố dạng nào?"}
    H -->|"Hợp: A hoặc B"| C1["Kiểm tra A, B xung khắc?"]
    H -->|"Giao: Cả A và B"| N1["Kiểm tra A, B độc lập?"]
    C1 -->|"Có"| F1["P(A ∪ B) = P(A) + P(B)"]
    C1 -->|"Không"| F2["P(A ∪ B) = P(A) + P(B) - P(A ∩ B)"]
    N1 -->|"Có"| F3["P(A ∩ B) = P(A) . P(B)"]
    N1 -->|"Dạng ít nhất một"| F4["Dùng biến cố đối: 1 - P(A̅).P(B̅)"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect x="2" y="2" width="536" height="276" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="135" y="28" fill="#38bdf8" font-size="13" font-weight="bold" text-anchor="middle" font-family="sans-serif">QUY TẮC CỘNG XÁC SUẤT</text>
  <text x="405" y="28" fill="#22c55e" font-size="13" font-weight="bold" text-anchor="middle" font-family="sans-serif">CÂY XÁC SUẤT (ĐỘC LẬP)</text>
  <line x1="270" y1="18" x2="270" y2="262" stroke="#334155" stroke-width="1.5" stroke-dasharray="5,5"/>

  <circle cx="105" cy="120" r="52" fill="#38bdf8" fill-opacity="0.22" stroke="#38bdf8" stroke-width="2"/>
  <circle cx="165" cy="120" r="52" fill="#f59e0b" fill-opacity="0.22" stroke="#f59e0b" stroke-width="2"/>
  <text x="80" y="124" fill="#38bdf8" font-size="14" font-weight="bold" font-family="sans-serif">P(A)</text>
  <text x="172" y="124" fill="#f59e0b" font-size="14" font-weight="bold" font-family="sans-serif">P(B)</text>
  <text x="135" y="124" fill="#ef4444" font-size="11" font-weight="bold" text-anchor="middle" font-family="sans-serif">P(A∩B)</text>
  <text x="135" y="205" fill="#e2e8f0" font-size="12" text-anchor="middle" font-family="sans-serif">Trừ đi P(A ∩ B) bị đếm 2 lần</text>
  <text x="135" y="232" fill="#38bdf8" font-size="12" font-weight="bold" text-anchor="middle" font-family="sans-serif">P(A∪B) = P(A) + P(B) - P(A∩B)</text>

  <circle cx="300" cy="140" r="5" fill="#e2e8f0"/>
  <line x1="305" y1="140" x2="380" y2="85" stroke="#38bdf8" stroke-width="2"/>
  <line x1="305" y1="140" x2="380" y2="195" stroke="#ef4444" stroke-width="2"/>
  <text x="336" y="103" fill="#38bdf8" font-size="11" font-family="sans-serif">P(A)</text>
  <text x="336" y="185" fill="#ef4444" font-size="11" font-family="sans-serif">P(Ā)</text>
  <text x="388" y="89" fill="#f8fafc" font-size="12" font-weight="bold" font-family="sans-serif">A</text>
  <text x="388" y="199" fill="#f8fafc" font-size="12" font-weight="bold" font-family="sans-serif">Ā</text>

  <line x1="402" y1="85" x2="465" y2="58" stroke="#22c55e" stroke-width="2"/>
  <line x1="402" y1="85" x2="465" y2="112" stroke="#f59e0b" stroke-width="2"/>
  <text x="434" y="64" fill="#22c55e" font-size="11" font-family="sans-serif">P(B)</text>
  <text x="434" y="112" fill="#f59e0b" font-size="11" font-family="sans-serif">P(B̄)</text>
  <text x="472" y="62" fill="#22c55e" font-size="11" font-weight="bold" font-family="sans-serif">P(A∩B)</text>
  <text x="472" y="116" fill="#f59e0b" font-size="11" font-weight="bold" font-family="sans-serif">P(A∩B̄)</text>

  <line x1="402" y1="195" x2="465" y2="168" stroke="#22c55e" stroke-width="2"/>
  <line x1="402" y1="195" x2="465" y2="222" stroke="#ef4444" stroke-width="2"/>
  <text x="434" y="174" fill="#22c55e" font-size="11" font-family="sans-serif">P(B)</text>
  <text x="434" y="222" fill="#ef4444" font-size="11" font-family="sans-serif">P(B̄)</text>
  <text x="472" y="172" fill="#22c55e" font-size="11" font-weight="bold" font-family="sans-serif">P(Ā∩B)</text>
  <text x="472" y="226" fill="#ef4444" font-size="11" font-weight="bold" font-family="sans-serif">P(Ā∩B̄)</text>
</svg>
<br><em>Hình 1: Minh họa công thức cộng xác suất và sơ đồ cây cho hai biến cố độc lập.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính xác suất biến cố hợp bằng công thức cộng
- **Phương pháp:**
  1. Gọi tên các biến cố thành phần $A, B$ sao cho biến cố cần tìm là $A \cup B$ (hoặc phân tách biến cố phức tạp thành hợp các biến cố xung khắc).
  2. Tính $P(A)$, $P(B)$ và $P(A \cap B)$ (nếu không xung khắc).
  3. Thay vào $P(A \cup B) = P(A) + P(B) - P(A \cap B)$.

### Dạng 2: Bài toán kết hợp quy tắc cộng và quy tắc nhân cho biến cố độc lập
- **Phương pháp:**
  1. Xác định các biến cố thành phần độc lập $A, B, C, \dots$ và xác suất của chúng cùng biến cố đối.
  2. Biểu diễn biến cố cần tính dưới dạng hợp các trường hợp **xung khắc**, mỗi trường hợp là giao của các biến cố **độc lập**.
  3. Áp dụng công thức nhân cho từng trường hợp rồi cộng các kết quả lại (hoặc dùng biến cố đối cho dạng *"ít nhất một"*).

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Trong một lớp học có $40$ học sinh, có $25$ học sinh thích môn Toán, $20$ học sinh thích môn Vật lí và $10$ học sinh thích cả hai môn Toán và Vật lí. Chọn ngẫu nhiên $1$ học sinh của lớp đó. Tính xác suất để học sinh được chọn:  
a) Thích ít nhất một trong hai môn Toán hoặc Vật lí.  
b) Không thích cả hai môn Toán và Vật lí.

**Lời giải:**  
Gọi $A$ là biến cố "Học sinh được chọn thích môn Toán", $B$ là biến cố "Học sinh được chọn thích môn Vật lí".  
Theo giả thiết, ta có:
$$P(A) = \frac{25}{40} = \frac{5}{8}, \qquad P(B) = \frac{20}{40} = \frac{1}{2}, \qquad P(A \cap B) = \frac{10}{40} = \frac{1}{4}$$

a) Biến cố "Học sinh được chọn thích ít nhất một trong hai môn" là $A \cup B$. Áp dụng công thức cộng xác suất:
$$P(A \cup B) = P(A) + P(B) - P(A \cap B) = \frac{5}{8} + \frac{1}{2} - \frac{1}{4} = \frac{7}{8}$$

b) Biến cố "Học sinh không thích cả hai môn" là biến cố đối $\overline{A \cup B}$. Do đó:
$$P(\overline{A \cup B}) = 1 - P(A \cup B) = 1 - \frac{7}{8} = \frac{1}{8}$$

### Ví dụ 2 (Vận dụng)
Hai xạ thủ $X$ và $Y$ cùng bắn độc lập vào một bia, mỗi người bắn $1$ viên đạn. Xác suất bắn trúng bia của xạ thủ $X$ là $0{,}7$ và của xạ thủ $Y$ là $0{,}8$. Tính xác suất để:  
a) Cả hai xạ thủ đều bắn trúng bia.  
b) Có đúng một xạ thủ bắn trúng bia.  
c) Bia bị bắn trúng (có ít nhất một xạ thủ bắn trúng).

**Lời giải:**  
Gọi $A$: "Xạ thủ $X$ bắn trúng bia" $\implies P(A) = 0{,}7$ và $P(\overline{A}) = 1 - 0{,}7 = 0{,}3$.  
Gọi $B$: "Xạ thủ $Y$ bắn trúng bia" $\implies P(B) = 0{,}8$ và $P(\overline{B}) = 1 - 0{,}8 = 0{,}2$.  
Vì hai xạ thủ bắn độc lập nên $A$ và $B$ độc lập; kéo theo $(A, \overline{B})$, $(\overline{A}, B)$, $(\overline{A}, \overline{B})$ cũng là các cặp biến cố độc lập.

a) Biến cố "Cả hai đều bắn trúng" là $A \cap B$. Áp dụng công thức nhân xác suất:
$$P(A \cap B) = P(A) \cdot P(B) = 0{,}7 \cdot 0{,}8 = 0{,}56$$

b) Biến cố "Có đúng một xạ thủ bắn trúng" là $C = (A \cap \overline{B}) \cup (\overline{A} \cap B)$.  
Vì $A \cap \overline{B}$ và $\overline{A} \cap B$ xung khắc nên:
$$P(C) = P(A \cap \overline{B}) + P(\overline{A} \cap B) = P(A)P(\overline{B}) + P(\overline{A})P(B) = 0{,}7 \cdot 0{,}2 + 0{,}3 \cdot 0{,}8 = 0{,}14 + 0{,}24 = 0{,}38$$

c) Biến cố "Bia bị bắn trúng" là $D = A \cup B$, biến cố đối là $\overline{D} = \overline{A} \cap \overline{B}$ ("cả hai cùng bắn trượt").
$$P(D) = 1 - P(\overline{A} \cap \overline{B}) = 1 - P(\overline{A}) \cdot P(\overline{B}) = 1 - 0{,}3 \cdot 0{,}2 = 1 - 0{,}06 = 0{,}94$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo giải nhanh trắc nghiệm & tránh lỗi sai:**
> - **Không quên trừ phần giao:** Chỉ được dùng $P(A \cup B) = P(A) + P(B)$ khi chắc chắn $A, B$ **xung khắc**. Nếu không xung khắc, luôn trừ $P(A \cap B)$.
> - **Cấm nhân bừa:** Chỉ dùng $P(A \cap B) = P(A) \cdot P(B)$ khi $A, B$ **độc lập**.
> - **Thấy cụm từ "ít nhất một":** Gần như luôn tính qua biến cố đối $P = 1 - P(\text{tất cả không xảy ra})$ để tránh tính sót hoặc trùng trường hợp.
> - **Kiểm tra tổng xác suất:** Với hai biến cố $A, B$, tổng xác suất 4 biến cố rời nhau $A \cap B$, $A \cap \overline{B}$, $\overline{A} \cap B$, $\overline{A} \cap \overline{B}$ luôn bằng $1$.

---
[⬅ Quay lại danh mục chương](./README.md)
