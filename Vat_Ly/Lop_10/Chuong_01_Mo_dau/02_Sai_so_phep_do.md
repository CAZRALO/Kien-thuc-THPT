# 📌 Chủ Đề: Sai Số Hệ Thống, Sai Số Ngẫu Nhiên và Cách Viết Kết Quả Đo

> **Chương trình:** Vật Lí 10 (GDPT 2018)  
> **Chương I: Mở Đầu và Sai Số Trong Thực Hành**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Phân biệt được phép đo trực tiếp và phép đo gián tiếp trong thực hành Vật lí.
- Phân biệt được **sai số hệ thống** và **sai số ngẫu nhiên**, nêu được nguyên nhân và cách hạn chế mỗi loại sai số.
- Tính được giá trị trung bình, sai số tuyệt đối, sai số tỉ đối của phép đo trực tiếp và phép đo gián tiếp.
- Biết làm tròn số và viết đúng kết quả phép đo theo quy ước của Chương trình GDPT 2018.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Phép đo trực tiếp và phép đo gián tiếp
- **Phép đo trực tiếp:** Đọc giá trị của đại lượng cần đo trực tiếp trên dụng cụ đo (ví dụ: đo chiều dài bằng thước, đo khối lượng bằng cân, đo thời gian bằng đồng hồ bấm giây).
- **Phép đo gián tiếp:** Xác định đại lượng cần đo thông qua một công thức liên hệ với các đại lượng được đo trực tiếp (ví dụ: đo $s$ và $t$ để tính tốc độ trung bình $v = \frac{s}{t}$ hoặc gia tốc rơi tự do $g = \frac{2s}{t^2}$).

### 2. Phân loại sai số trong phép đo

| Đặc điểm | Sai số hệ thống | Sai số ngẫu nhiên |
| :--- | :--- | :--- |
| **Biểu hiện** | Kết quả đo luôn **lệch về một phía** (lớn hơn hoặc nhỏ hơn giá trị thực một lượng không đổi). | Kết quả các lần đo lặp lại **phân tán ngẫu nhiên** (lúc lớn hơn, lúc nhỏ hơn giá trị trung bình). |
| **Nguyên nhân** | Do đặc điểm cấu tạo dụng cụ (chưa chỉnh điểm $0$, độ chia kém chính xác) hoặc sai sót cố định của người đo. | Do hạn chế khả năng giác quan của người đo, thao tác bấm đồng hồ, sự thay đổi nhẹ của môi trường (gió, rung động). |
| **Cách khắc phục** | Hiệu chỉnh dụng cụ trước khi đo, chọn dụng cụ có độ chia nhỏ nhất (ĐCNN) phù hợp, thao tác đúng chuẩn. | Đo lặp lại nhiều lần ($n \ge 5$) trong cùng điều kiện và lấy **giá trị trung bình**. |

- **Sai số dụng cụ ($\Delta A_{\text{dc}}$):** Là một dạng sai số hệ thống do giới hạn cấu tạo của dụng cụ đo. Thông thường, $\Delta A_{\text{dc}}$ được lấy bằng **một nửa** hoặc **một** độ chia nhỏ nhất ($\frac{1}{2}\text{ ĐCNN}$ đối với thước, cân có vạch chia; $1\text{ ĐCNN}$ đối với đồng hồ hiện số hoặc theo quy định của đề bài).

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

### 1. Sai số của phép đo trực tiếp (đo $n$ lần thu được $A_1, A_2, \dots, A_n$)
- **Giá trị trung bình:**
$$\bar{A} = \frac{A_1 + A_2 + \dots + A_n}{n}$$
- **Sai số tuyệt đối ứng với mỗi lần đo:** $\Delta A_i = |\bar{A} - A_i|$
- **Sai số tuyệt đối trung bình (sai số ngẫu nhiên):**
$$\overline{\Delta A} = \frac{\Delta A_1 + \Delta A_2 + \dots + \Delta A_n}{n}$$
- **Sai số tuyệt đối của phép đo:**
$$\Delta A = \overline{\Delta A} + \Delta A_{\text{dc}}$$
- **Sai số tỉ đối (sai số tương đối):**
$$\delta A = \frac{\Delta A}{\bar{A}} \cdot 100\%$$
*(Sai số tỉ đối càng nhỏ thì phép đo càng chính xác.)*

### 2. Sai số của phép đo gián tiếp
- **Phép cộng hoặc trừ** ($F = A \pm B$): Sai số tuyệt đối bằng **tổng** các sai số tuyệt đối:
$$\Delta F = \Delta A + \Delta B$$
- **Phép nhân, chia hoặc luỹ thừa** ($F = k \cdot \frac{A^m \cdot B^n}{C^p}$): Sai số tỉ đối bằng **tổng** các sai số tỉ đối có nhân hệ số luỹ thừa:
$$\delta F = m\,\delta A + n\,\delta B + p\,\delta C$$
Ví dụ: Với $v = \frac{s}{t}$ thì $\delta v = \delta s + \delta t$; với $g = \frac{2s}{t^2}$ thì $\delta g = \delta s + 2\,\delta t$.

### 3. Quy tắc viết kết quả phép đo
$$A = \bar{A} \pm \Delta A \quad (\text{đơn vị})$$
- **Làm tròn $\Delta A$:** Sai số tuyệt đối $\Delta A$ thường chỉ viết đến **1 chữ số có nghĩa** (hoặc tối đa 2 chữ số có nghĩa nếu chữ số đầu tiên là $1$).
- **Làm tròn $\bar{A}$:** Giá trị trung bình $\bar{A}$ phải được làm tròn đến **cùng bậc chữ số thập phân** với $\Delta A$.

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Sai Số Phép Đo"] --> B["Sai số hệ thống"]
    A --> C["Sai số ngẫu nhiên"]
    B --> B1["Lệch về 1 phía, gồm sai số dụng cụ"]
    C --> C1["Phân tán ngẫu nhiên quanh giá trị thực"]
    A --> D["Xử lí số liệu đo"]
    D --> D1["Tính giá trị trung bình A_tb"]
    D1 --> D2["Tính sai số tuyệt đối Delta_A"]
    D2 --> D3["Làm tròn và viết A = A_tb +/- Delta_A"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="28" fill="#38bdf8" font-size="14" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">PHÂN BỐ KẾT QUẢ ĐO: SAI SỐ HỆ THỐNG vs SAI SỐ NGẪU NHIÊN</text>
  <text x="35" y="68" fill="#22c55e" font-size="12" font-weight="bold" font-family="Arial, sans-serif">1. Chủ yếu sai số ngẫu nhiên (chính xác trung bình)</text>
  <line x1="60" y1="110" x2="480" y2="110" stroke="#64748b" stroke-width="2"/>
  <line x1="270" y1="78" x2="270" y2="132" stroke="#22c55e" stroke-width="2" stroke-dasharray="4,3"/>
  <text x="270" y="146" fill="#22c55e" font-size="11" text-anchor="middle" font-family="Arial, sans-serif">Giá trị thực A0 &amp; A_tb</text>
  <circle cx="240" cy="110" r="5" fill="#38bdf8"/>
  <circle cx="258" cy="110" r="5" fill="#38bdf8"/>
  <circle cx="275" cy="110" r="5" fill="#38bdf8"/>
  <circle cx="288" cy="110" r="5" fill="#38bdf8"/>
  <circle cx="295" cy="110" r="5" fill="#38bdf8"/>
  <text x="35" y="178" fill="#f59e0b" font-size="12" font-weight="bold" font-family="Arial, sans-serif">2. Có sai số hệ thống (lệch về một phía so với A0)</text>
  <line x1="60" y1="220" x2="480" y2="220" stroke="#64748b" stroke-width="2"/>
  <line x1="270" y1="188" x2="270" y2="242" stroke="#22c55e" stroke-width="2" stroke-dasharray="4,3"/>
  <text x="270" y="256" fill="#22c55e" font-size="11" text-anchor="middle" font-family="Arial, sans-serif">Giá trị thực A0</text>
  <line x1="395" y1="194" x2="395" y2="242" stroke="#ef4444" stroke-width="2"/>
  <text x="395" y="256" fill="#ef4444" font-size="11" text-anchor="middle" font-family="Arial, sans-serif">A_tb (bị lệch)</text>
  <circle cx="378" cy="220" r="5" fill="#f59e0b"/>
  <circle cx="389" cy="220" r="5" fill="#f59e0b"/>
  <circle cx="396" cy="220" r="5" fill="#f59e0b"/>
  <circle cx="404" cy="220" r="5" fill="#f59e0b"/>
  <circle cx="411" cy="220" r="5" fill="#f59e0b"/>
  <line x1="270" y1="196" x2="395" y2="196" stroke="#ef4444" stroke-width="1.5"/>
  <text x="332" y="191" fill="#ef4444" font-size="10" text-anchor="middle" font-family="Arial, sans-serif">Độ lệch hệ thống</text>
</svg>
<br><em>Hình 1: So sánh phân bố các lần đo khi có sai số ngẫu nhiên và sai số hệ thống</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Xử lí bảng số liệu của phép đo trực tiếp
- **Phương pháp:**
  1. Tính giá trị trung bình $\bar{A}$ từ $n$ lần đo.
  2. Tính các sai số tuyệt đối từng lần $\Delta A_i = |\bar{A} - A_i|$ rồi suy ra $\overline{\Delta A}$.
  3. Cộng thêm sai số dụng cụ: $\Delta A = \overline{\Delta A} + \Delta A_{\text{dc}}$.
  4. Làm tròn $\Delta A$ (1 chữ số có nghĩa), đối chiếu hàng thập phân để làm tròn $\bar{A}$ và viết $A = \bar{A} \pm \Delta A$.

### Dạng 2: Tính sai số của phép đo gián tiếp
- **Phương pháp:**
  1. Từ kết quả đo trực tiếp $A = \bar{A} \pm \Delta A$ và $B = \bar{B} \pm \Delta B$, tính giá trị trung bình $\bar{F}$ theo công thức liên hệ.
  2. Nếu công thức chỉ có phép cộng/trừ: tính thẳng $\Delta F = \Delta A + \Delta B$.
  3. Nếu công thức có phép nhân/chia/luỹ thừa: tính $\delta A, \delta B \rightarrow \delta F \rightarrow \Delta F = \bar{F} \cdot \delta F$.
  4. Làm tròn $\Delta F$ và $\bar{F}$ cùng bậc thập phân, ghi kết quả kèm đơn vị.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Một học sinh dùng thước đo chiều dài một cuốn sách $5$ lần thu được các kết quả lần lượt là: $24{,}1\text{ cm}$; $24{,}2\text{ cm}$; $24{,}0\text{ cm}$; $24{,}1\text{ cm}$; $24{,}1\text{ cm}$. Biết sai số dụng cụ của thước là $\Delta l_{\text{dc}} = 0{,}05\text{ cm}$. Hãy viết kết quả phép đo chiều dài và tính sai số tỉ đối.

- **Lời giải chi tiết:**
  - Giá trị trung bình chiều dài cuốn sách:
    $$\bar{l} = \frac{24{,}1 + 24{,}2 + 24{,}0 + 24{,}1 + 24{,}1}{5} = \frac{120{,}5}{5} = 24{,}1\text{ cm}$$
  - Sai số tuyệt đối ứng với mỗi lần đo: $\Delta l_1 = 0{,}0\text{ cm}$; $\Delta l_2 = 0{,}1\text{ cm}$; $\Delta l_3 = 0{,}1\text{ cm}$; $\Delta l_4 = 0{,}0\text{ cm}$; $\Delta l_5 = 0{,}0\text{ cm}$.
  - Sai số tuyệt đối trung bình:
    $$\overline{\Delta l} = \frac{0{,}0 + 0{,}1 + 0{,}1 + 0{,}0 + 0{,}0}{5} = 0{,}04\text{ cm}$$
  - Sai số tuyệt đối của phép đo:
    $$\Delta l = \overline{\Delta l} + \Delta l_{\text{dc}} = 0{,}04 + 0{,}05 = 0{,}09\text{ cm} \approx 0{,}1\text{ cm}$$
  - Vì $\Delta l$ lấy đến hàng phần chục ($0{,}1\text{ cm}$) nên giữ $\bar{l} = 24{,}1\text{ cm}$. Kết quả đo:
    $$l = (24{,}1 \pm 0{,}1)\text{ cm}$$
  - Sai số tỉ đối của phép đo:
    $$\delta l = \frac{\Delta l}{\bar{l}} \cdot 100\% = \frac{0{,}1}{24{,}1} \cdot 100\% \approx 0{,}41\%$$

### Ví dụ 2 (Vận dụng)
Trong thí nghiệm đo gia tốc rơi tự do $g = \frac{2s}{t^2}$, một nhóm học sinh đo được quãng đường rơi $s = (1{,}00 \pm 0{,}01)\text{ m}$ và thời gian rơi $t = (0{,}45 \pm 0{,}01)\text{ s}$. Hãy viết kết quả đo gia tốc rơi tự do $g$.

- **Lời giải chi tiết:**
  - Giá trị trung bình của gia tốc rơi tự do:
    $$\bar{g} = \frac{2\bar{s}}{\bar{t}^2} = \frac{2 \cdot 1{,}00}{0{,}45^2} = \frac{2{,}00}{0{,}2025} \approx 9{,}8765\text{ m/s}^2$$
  - Sai số tỉ đối của các phép đo trực tiếp:
    $$\delta s = \frac{0{,}01}{1{,}00} \cdot 100\% = 1{,}00\%; \qquad \delta t = \frac{0{,}01}{0{,}45} \cdot 100\% \approx 2{,}22\%$$
  - Sai số tỉ đối của $g$:
    $$\delta g = \delta s + 2\,\delta t = 1{,}00\% + 2 \cdot 2{,}22\% = 5{,}44\%$$
  - Sai số tuyệt đối của $g$:
    $$\Delta g = \bar{g} \cdot \delta g = 9{,}8765 \cdot \frac{5{,}44}{100} \approx 0{,}537\text{ m/s}^2 \approx 0{,}5\text{ m/s}^2$$
  - Làm tròn $\bar{g}$ đến cùng hàng phần chục với $\Delta g$ ta được $\bar{g} \approx 9{,}9\text{ m/s}^2$. Kết quả đo:
    $$g = (9{,}9 \pm 0{,}5)\text{ m/s}^2$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Ghi nhớ cốt lõi Bài 2:**
> - **Sai số hệ thống:** Lệch một phía $\rightarrow$ hiệu chỉnh dụng cụ; $\Delta A_{\text{dc}}$ thường bằng $\frac{1}{2}$ hoặc $1\text{ ĐCNN}$.
> - **Sai số ngẫu nhiên:** Phân tán hai phía $\rightarrow$ đo nhiều lần ($n \ge 5$) lấy trung bình $\bar{A}$.
> - **Phép đo gián tiếp:** Tổng/hiệu $\rightarrow$ **cộng sai số tuyệt đối**; tích/thương/luỹ thừa $\rightarrow$ **cộng sai số tỉ đối** (nhớ nhân số mũ!).
> - **Lỗi thường gặp:** Quên nhân hệ số $2$ cho $\delta t$ trong công thức có $t^2$; viết lệch bậc thập phân giữa $\bar{A}$ và $\Delta A$ (ví dụ viết $9{,}88 \pm 0{,}5$ là **sai quy tắc**).

---
[⬅ Quay lại danh mục chương](./README.md)
