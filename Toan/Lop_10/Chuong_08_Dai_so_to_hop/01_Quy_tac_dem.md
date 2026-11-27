# 📌 Chủ Đề: Quy Tắc Đếm (Quy Tắc Cộng, Quy Tắc Nhân, Sơ Đồ Cây)

> **Chương trình:** Toán Học 10 (GDPT 2018)  
> **Chương VIII: Đại Số Tổ Hợp**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Phát biểu và hiểu rõ bản chất của quy tắc cộng, quy tắc nhân trong các bài toán đếm.
- Sử dụng thành thạo sơ đồ hình cây để mô tả các bước lựa chọn, tránh đếm trùng hoặc bỏ sót trường hợp.
- Phân biệt chính xác khi nào dùng quy tắc cộng (chia phương án rời nhau), khi nào dùng quy tắc nhân (liên tiếp các công đoạn).
- Vận dụng linh hoạt quy tắc cộng, quy tắc nhân và sơ đồ cây vào giải quyết các bài toán lập số tự nhiên, chọn phương án thực tế.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Quy tắc cộng
Giả sử một công việc được thực hiện theo một trong $k$ phương án khác nhau (các phương án **đôi một rời nhau**, không có cách nào trùng giữa hai phương án):
- Phương án $1$ có $n_1$ cách thực hiện.
- Phương án $2$ có $n_2$ cách thực hiện.
- $\dots$
- Phương án $k$ có $n_k$ cách thực hiện.

Khi đó, số cách thực hiện công việc là: $n_1 + n_2 + \dots + n_k$ cách.

> **Lưu ý mở rộng (khi hai phương án giao nhau):** Nếu công việc thực hiện theo tập phương án $A$ hoặc $B$ nhưng có phần giao $A \cap B$, thì số cách thực hiện là $n(A \cup B) = n(A) + n(B) - n(A \cap B)$.

### 2. Quy tắc nhân
Giả sử một công việc gồm $k$ công đoạn liên tiếp $C_1, C_2, \dots, C_k$ (phải thực hiện **đầy đủ tất cả các công đoạn** mới hoàn thành công việc):
- Công đoạn $C_1$ có $n_1$ cách thực hiện; ứng với mỗi cách đó, $C_2$ có $n_2$ cách; $\dots$; ứng với mỗi cách thực hiện $k-1$ công đoạn trước, $C_k$ có $n_k$ cách.
- Khi đó, số cách hoàn thành công việc là: $n_1 \cdot n_2 \cdots n_k$ cách.

### 3. Sơ đồ hình cây & So sánh Quy tắc cộng – Quy tắc nhân
- **Sơ đồ hình cây (Tree Diagram):** Biểu diễn trực quan mọi khả năng qua từng bước nối tiếp từ một gốc, giúp kiểm soát chặt chẽ trường hợp khi bước sau phụ thuộc bước trước.

| Tiêu chí | Quy tắc cộng | Quy tắc nhân |
| :--- | :--- | :--- |
| **Từ khóa nhận diện** | "**Hoặc**", "một trong các phương án", "chia trường hợp" | "**Và**", "lần lượt", "liên tiếp các bước/công đoạn" |
| **Trạng thái hoàn thành** | Chọn **1 phương án** là xong ngay công việc | Phải xong **tất cả các công đoạn** mới xong công việc |
| **Phép toán áp dụng** | Phép cộng: $n_1 + n_2 + \dots + n_k$ | Phép nhân: $n_1 \cdot n_2 \cdots n_k$ |

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Tên quy tắc / Mô hình | Công thức toán học | Giải thích kí hiệu |
| :--- | :--- | :--- |
| **Quy tắc cộng ($k$ phương án rời nhau)** | $$N = n_1 + n_2 + \dots + n_k$$ | $n_i$: số cách của phương án thứ $i$ ($n_i \in \mathbb{N}^*$) |
| **Quy tắc cộng (2 tập có giao)** | $$n(A \cup B) = n(A) + n(B) - n(A \cap B)$$ | $n(A), n(B)$: số phần tử của $A, B$; $n(A \cap B)$: phần tử chung |
| **Quy tắc nhân ($k$ công đoạn)** | $$N = n_1 \cdot n_2 \cdots n_k$$ | $n_i$: số cách chọn ở công đoạn thứ $i$ (ứng với các bước trước) |
| **Phương pháp phần bù** | $$N_{\text{thỏa mãn}} = N_{\text{tất cả}} - N_{\text{không thỏa mãn}}$$ | Dùng khi bài toán yêu cầu "ít nhất một..." hoặc tránh nhiều trường hợp |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Bài toán Đếm số cách thực hiện công việc"] --> B{"Xác định cấu trúc thực hiện"}
    B -->|"Các phương án ĐỘC LẬP, rời nhau (HOẶC)"| C["Quy tắc cộng: N = n1 + n2 + ... + nk"]
    B -->|"Các công đoạn LIÊN TIẾP (VÀ)"| D["Quy tắc nhân: N = n1 × n2 × ... × nk"]
    B -->|"Vừa chia trường hợp, vừa có nhiều bước"| E["Kết hợp: Chia trường hợp (Cộng), mỗi trường hợp dùng (Nhân)"]
    D --> F["Minh họa chi tiết bằng Sơ đồ hình cây"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="26" fill="#f8fafc" font-size="14" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">Sơ đồ cây: Lập số có 2 chữ số khác nhau từ {1, 2, 3}</text>
  
  <!-- Gốc -->
  <circle cx="60" cy="150" r="20" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/>
  <text x="60" y="155" fill="#38bdf8" font-size="12" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">Bắt đầu</text>

  <!-- Nhánh cấp 1: chữ số hàng chục -->
  <line x1="80" y1="142" x2="175" y2="65" stroke="#38bdf8" stroke-width="2"/>
  <line x1="80" y1="150" x2="175" y2="150" stroke="#22c55e" stroke-width="2"/>
  <line x1="80" y1="158" x2="175" y2="235" stroke="#f59e0b" stroke-width="2"/>

  <circle cx="195" cy="65" r="16" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/>
  <text x="195" y="70" fill="#38bdf8" font-size="13" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">1</text>

  <circle cx="195" cy="150" r="16" fill="#1e293b" stroke="#22c55e" stroke-width="2"/>
  <text x="195" y="155" fill="#22c55e" font-size="13" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">2</text>

  <circle cx="195" cy="235" r="16" fill="#1e293b" stroke="#f59e0b" stroke-width="2"/>
  <text x="195" y="240" fill="#f59e0b" font-size="13" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">3</text>

  <!-- Nhánh cấp 2: chữ số hàng đơn vị -->
  <line x1="211" y1="58" x2="320" y2="48" stroke="#38bdf8" stroke-width="1.5"/>
  <line x1="211" y1="72" x2="320" y2="84" stroke="#38bdf8" stroke-width="1.5"/>
  <circle cx="335" cy="48" r="13" fill="#1e293b" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="335" y="53" fill="#e2e8f0" font-size="12" text-anchor="middle" font-family="Arial, sans-serif">2</text>
  <text x="415" y="53" fill="#38bdf8" font-size="13" font-weight="bold" font-family="Arial, sans-serif">→ Số 12</text>
  <circle cx="335" cy="84" r="13" fill="#1e293b" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="335" y="89" fill="#e2e8f0" font-size="12" text-anchor="middle" font-family="Arial, sans-serif">3</text>
  <text x="415" y="89" fill="#38bdf8" font-size="13" font-weight="bold" font-family="Arial, sans-serif">→ Số 13</text>
  <line x1="211" y1="143" x2="320" y2="132" stroke="#22c55e" stroke-width="1.5"/>
  <line x1="211" y1="157" x2="320" y2="168" stroke="#22c55e" stroke-width="1.5"/>
  <circle cx="335" cy="132" r="13" fill="#1e293b" stroke="#22c55e" stroke-width="1.5"/>
  <text x="335" y="137" fill="#e2e8f0" font-size="12" text-anchor="middle" font-family="Arial, sans-serif">1</text>
  <text x="415" y="137" fill="#22c55e" font-size="13" font-weight="bold" font-family="Arial, sans-serif">→ Số 21</text>
  <circle cx="335" cy="168" r="13" fill="#1e293b" stroke="#22c55e" stroke-width="1.5"/>
  <text x="335" y="173" fill="#e2e8f0" font-size="12" text-anchor="middle" font-family="Arial, sans-serif">3</text>
  <text x="415" y="173" fill="#22c55e" font-size="13" font-weight="bold" font-family="Arial, sans-serif">→ Số 23</text>
  <line x1="211" y1="228" x2="320" y2="216" stroke="#f59e0b" stroke-width="1.5"/>
  <line x1="211" y1="242" x2="320" y2="252" stroke="#f59e0b" stroke-width="1.5"/>
  <circle cx="335" cy="216" r="13" fill="#1e293b" stroke="#f59e0b" stroke-width="1.5"/>
  <text x="335" y="221" fill="#e2e8f0" font-size="12" text-anchor="middle" font-family="Arial, sans-serif">1</text>
  <text x="415" y="221" fill="#f59e0b" font-size="13" font-weight="bold" font-family="Arial, sans-serif">→ Số 31</text>
  <circle cx="335" cy="252" r="13" fill="#1e293b" stroke="#f59e0b" stroke-width="1.5"/>
  <text x="335" y="257" fill="#e2e8f0" font-size="12" text-anchor="middle" font-family="Arial, sans-serif">2</text>
  <text x="415" y="257" fill="#f59e0b" font-size="13" font-weight="bold" font-family="Arial, sans-serif">→ Số 32</text>

  <text x="195" y="272" fill="#94a3b8" font-size="11" text-anchor="middle" font-family="Arial, sans-serif">Hàng chục (3 cách)</text>
  <text x="335" y="272" fill="#94a3b8" font-size="11" text-anchor="middle" font-family="Arial, sans-serif">Hàng đơn vị (2 cách)</text>
  <text x="450" y="272" fill="#ef4444" font-size="11" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">Tổng: 3 × 2 = 6 số</text>
</svg>
<br><em>Hình 1: Sơ đồ hình cây minh họa quy tắc nhân khi lập số có 2 chữ số khác nhau</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Đếm phương án lựa chọn thực tế (áp dụng trực tiếp quy tắc cộng, quy tắc nhân)
- **Bước 1:** Xác định rõ mục tiêu công việc cần hoàn thành.
- **Bước 2:** Kiểm tra xem công việc có thể phân thành các phương án độc lập (dùng **quy tắc cộng**) hay phải thực hiện qua nhiều bước liên tiếp (dùng **quy tắc nhân**).
- **Bước 3:** Tính số cách ở từng phương án/công đoạn và tổng hợp kết quả.

### Dạng 2: Lập số tự nhiên thỏa mãn điều kiện cho trước
- **Bước 1:** Gọi số cần lập có dạng $\overline{a_1a_2\dots a_k}$ (với điều kiện $a_1 \ne 0$).
- **Bước 2:** **Ưu tiên chọn vị trí có ràng buộc chặt nhất trước** (ví dụ: chữ số tận cùng nếu yêu cầu chẵn/lẻ/chia hết cho $5$; chữ số đầu $a_1 \ne 0$; hoặc chữ số bị giới hạn miền giá trị).
- **Bước 3:** Nếu điều kiện ở vị trí đặc biệt ảnh hưởng đến số cách chọn ở vị trí khác (ví dụ số chẵn khác nhau lấy từ tập có chứa chữ số $0$), **chia các trường hợp rời nhau** (quy tắc cộng), trong mỗi trường hợp áp dụng quy tắc nhân.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Mức độ Nhận biết – Thông hiểu)
Một tủ sách có $5$ quyển sách Toán khác nhau, $4$ quyển sách Vật Lí khác nhau và $3$ quyển sách Hóa Học khác nhau. Hỏi:
a) Có bao nhiêu cách chọn **một** quyển sách bất kì từ tủ sách đó?
b) Có bao nhiêu cách chọn **ba** quyển sách gồm đủ cả ba môn (mỗi môn $1$ quyển)?

**Lời giải:**
a) Chọn $1$ quyển sách có $3$ phương án rời nhau (chọn $1$ quyển Toán: $5$ cách; Vật Lí: $4$ cách; Hóa Học: $3$ cách).
Theo quy tắc cộng, số cách chọn là:
$$5 + 4 + 3 = 12 \text{ (cách)}$$

b) Chọn $3$ quyển sách đủ cả ba môn gồm $3$ công đoạn liên tiếp (Toán: $5$ cách; Vật Lí: $4$ cách; Hóa Học: $3$ cách).
Theo quy tắc nhân, số cách chọn là:
$$5 \cdot 4 \cdot 3 = 60 \text{ (cách)}$$

### Ví dụ 2 (Mức độ Vận dụng)
Từ tập chữ số $X = \{0; 1; 2; 3; 4; 5\}$, có thể lập được bao nhiêu số tự nhiên **chẵn** gồm $3$ chữ số **đôi một khác nhau**?

**Lời giải:**
Gọi số cần lập là $\overline{abc}$ ($a, b, c \in X$; $a \ne 0$; $a, b, c$ đôi một khác nhau; $c \in \{0; 2; 4\}$).
Chia $2$ trường hợp rời nhau theo chữ số $c$:
- **Trường hợp 1 ($c = 0$):** Chọn $c$ có $1$ cách; chọn $a \in X \setminus \{0\}$ có $5$ cách; chọn $b \in X \setminus \{0; a\}$ có $4$ cách $\Rightarrow$ có $1 \cdot 5 \cdot 4 = 20$ (số).
- **Trường hợp 2 ($c \in \{2; 4\}$):** Chọn $c$ có $2$ cách; chọn $a \in X \setminus \{0; c\}$ có $4$ cách; chọn $b \in X \setminus \{a; c\}$ có $4$ cách $\Rightarrow$ có $2 \cdot 4 \cdot 4 = 32$ (số).

Theo quy tắc cộng, tổng số các số tự nhiên thỏa mãn đề bài là:
$$20 + 32 = 52 \text{ (số)}$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> - **Cộng hay Nhân?** Tự hỏi: *"Làm xong một nhánh này thì công việc đã kết thúc chưa?"* — **Rồi $\Rightarrow$ Cộng**; **Chưa, phải làm bước tiếp theo $\Rightarrow$ Nhân**.
> - **Mẹo lập số có chữ số $0$:** Luôn xét riêng trường hợp chữ số $0$ đứng ở vị trí đặc biệt (như hàng đơn vị đối với số chẵn/chia hết cho $5$) để tránh sai số cách chọn chữ số đầu $a_1 \ne 0$.
> - **Lỗi sai kinh điển:** Đếm thiếu bước hoặc đếm lặp phần giao giữa các trường hợp; quên điều kiện chữ số đầu khác $0$ hoặc quên loại các chữ số đã chọn khi đề yêu cầu "đôi một khác nhau".

---
[⬅ Quay lại danh mục chương](./README.md)
