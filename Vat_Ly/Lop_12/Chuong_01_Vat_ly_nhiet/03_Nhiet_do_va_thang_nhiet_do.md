# 📌 Chủ Đề: Nhiệt Độ & Thang Nhiệt Độ

> **Chương trình:** Vật Lí 12 (GDPT 2018)  
> **Chương I: Vật Lí Nhiệt**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Hiểu được bản chất vật lí của nhiệt độ và nguyên lí truyền năng lượng nhiệt giữa các vật đến trạng thái cân bằng nhiệt.
- Trình bày được quy ước xây dựng thang nhiệt độ Celsius và thang nhiệt độ Kelvin (nhiệt giai tuyệt đối).
- Viết và vận dụng chính xác công thức chuyển đổi giữa thang Celsius và thang Kelvin: $T(\text{K}) = t(^{\circ}\text{C}) + 273{,}15$.
- Phân biệt được giá trị nhiệt độ và độ biến thiên nhiệt độ ($\Delta T = \Delta t$) trong các bài toán thực tế và hiệu chuẩn nhiệt kế.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Nhiệt độ và sự truyền nhiệt
- **Khái niệm nhiệt độ:** Nhiệt độ là đại lượng vật lí đặc trưng cho mức độ chuyển động nhiệt hỗn loạn của các phân tử cấu tạo nên vật. Nhiệt độ càng cao, động năng trung bình của các phân tử càng lớn.
- **Chiều truyền năng lượng nhiệt:** Khi cho hai vật có nhiệt độ khác nhau tiếp xúc nhau, năng lượng nhiệt tự truyền từ vật có nhiệt độ cao hơn sang vật có nhiệt độ thấp hơn.
- **Trạng thái cân bằng nhiệt:** Quá trình truyền nhiệt dừng lại khi hai vật đạt cùng một nhiệt độ; khi đó chúng ở trạng thái **cân bằng nhiệt**. Đây là cơ sở để chế tạo và sử dụng nhiệt kế.

### 2. Các thang nhiệt độ chuẩn

| Thang nhiệt độ | Kí hiệu & Đơn vị | Điểm mốc dưới | Điểm mốc trên | Số khoảng chia |
|:---|:---:|:---|:---|:---:|
| **Thang Celsius** | $t\,(^{\circ}\text{C})$ | Nước đá đang tan ở $1\text{ atm}$: $0\,^{\circ}\text{C}$ | Nước tinh khiết đang sôi ở $1\text{ atm}$: $100\,^{\circ}\text{C}$ | $100$ phần ($1\,^{\circ}\text{C}$/vạch) |
| **Thang Kelvin (SI)** | $T\,(\text{K})$ | Độ không tuyệt đối: $0\text{ K}$ ($-273{,}15\,^{\circ}\text{C}$) | Điểm ba của nước: $273{,}16\text{ K}$ ($0{,}01\,^{\circ}\text{C}$) | Độ lớn $1\text{ K} = 1\,^{\circ}\text{C}$ |
| **Thang Fahrenheit** | $t_F\,(^{\circ}\text{F})$ | Nước đá đang tan ở $1\text{ atm}$: $32\,^{\circ}\text{F}$ | Nước tinh khiết đang sôi ở $1\text{ atm}$: $212\,^{\circ}\text{F}$ | $180$ phần ($1\,^{\circ}\text{F}$/vạch) |

- **Ý nghĩa của độ không tuyệt đối ($0\text{ K}$):** Là nhiệt độ thấp nhất có thể về mặt lí thuyết trong tự nhiên, tại đó động năng chuyển động nhiệt của các phân tử bằng $0$ và mọi vật chất không thể tiếp tục giảm nhiệt độ thêm được nữa.
- **Nhiệt kế:** Dụng cụ đo nhiệt độ dựa trên sự biến đổi đều theo nhiệt độ của một đại lượng vật lí (như thể tích thủy ngân/rượu, điện trở kim loại, bức xạ hồng ngoại...).

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Nội dung | Công thức chuẩn | Ghi chú quan trọng |
|:---|:---:|:---|
| **Chuyển đổi Celsius $\leftrightarrow$ Kelvin** | $$T(\text{K}) = t(^{\circ}\text{C}) + 273{,}15$$ | Theo chuẩn GDPT 2018 dùng hằng số $273{,}15$ (chỉ làm tròn $273$ khi đề bài cho phép) |
| **Độ biến thiên nhiệt độ (Celsius & Kelvin)** | $$\Delta T(\text{K}) = \Delta t(^{\circ}\text{C})$$ | Khoảng chia độ lớn $1\text{ K}$ bằng đúng $1\,^{\circ}\text{C}$ |
| **Chuyển đổi Celsius $\leftrightarrow$ Fahrenheit** | $$t(^{\circ}\text{F}) = 1{,}8 \cdot t(^{\circ}\text{C}) + 32$$ | Tương ứng với độ biến thiên: $\Delta t(^{\circ}\text{F}) = 1{,}8 \cdot \Delta t(^{\circ}\text{C})$ |
| **Phương trình nhiệt kế tuyến tính** | $$\frac{t - t_0}{t_{100} - t_0} = \frac{X - X_0}{X_{100} - X_0}$$ | $X$: giá trị chỉ trên nhiệt kế (chiều dài cột thủy ngân, số chỉ vạch sai...) tại nhiệt độ $t$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

### 1. Sơ đồ hệ thống kiến thức thang nhiệt độ (Mermaid)

```mermaid
flowchart TD
    A["Nhiệt độ & Cân bằng nhiệt"] --> B["Nguyên lí truyền nhiệt: Vật nóng -> Vật lạnh"]
    A --> C["Các thang đo nhiệt độ"]
    C --> D["Thang Celsius: 0°C đến 100°C"]
    C --> E["Thang Kelvin SI: 0 K là độ không tuyệt đối"]
    C --> F["Thang Fahrenheit: 32°F đến 212°F"]
    D --> G["Liên hệ: T(K) = t(°C) + 273,15"]
    E --> G
    G --> H["Độ biến thiên: ΔT = Δt"]
```

### 2. Đối chiếu trực quan 3 thang nhiệt độ (SVG)

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="26" fill="#e2e8f0" font-size="14" font-weight="bold" text-anchor="middle">ĐỐI CHIẾU CÁC MỐC NHIỆT ĐỘ CHUẨN</text>

  <!-- Đường gióng ngang các mốc -->
  <line x1="65" y1="65" x2="475" y2="65" stroke="#ef4444" stroke-width="1.5" stroke-dasharray="5,4"/>
  <line x1="65" y1="140" x2="475" y2="140" stroke="#38bdf8" stroke-width="1.5" stroke-dasharray="5,4"/>
  <line x1="65" y1="225" x2="475" y2="225" stroke="#94a3b8" stroke-width="1.5" stroke-dasharray="5,4"/>

  <!-- Nhãn mốc bên trái -->
  <text x="58" y="69" fill="#ef4444" font-size="11" font-weight="bold" text-anchor="end">Nước sôi</text>
  <text x="58" y="144" fill="#38bdf8" font-size="11" font-weight="bold" text-anchor="end">Đóng băng</text>
  <text x="58" y="229" fill="#94a3b8" font-size="11" font-weight="bold" text-anchor="end">0 tuyệt đối</text>

  <!-- Cột Kelvin -->
  <rect x="125" y="45" width="12" height="195" rx="6" fill="#1e293b" stroke="#22c55e" stroke-width="2"/>
  <circle cx="131" cy="65" r="5" fill="#ef4444"/><circle cx="131" cy="140" r="5" fill="#38bdf8"/><circle cx="131" cy="225" r="5" fill="#22c55e"/>
  <text x="131" y="258" fill="#22c55e" font-size="12" font-weight="bold" text-anchor="middle">KELVIN (K)</text>
  <text x="148" y="69" fill="#e2e8f0" font-size="11">373,15 K</text>
  <text x="148" y="144" fill="#e2e8f0" font-size="11">273,15 K</text>
  <text x="148" y="229" fill="#22c55e" font-size="11" font-weight="bold">0 K</text>

  <!-- Cột Celsius -->
  <rect x="265" y="45" width="12" height="195" rx="6" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/>
  <circle cx="271" cy="65" r="5" fill="#ef4444"/><circle cx="271" cy="140" r="5" fill="#38bdf8"/><circle cx="271" cy="225" r="5" fill="#94a3b8"/>
  <text x="271" y="258" fill="#38bdf8" font-size="12" font-weight="bold" text-anchor="middle">CELSIUS (°C)</text>
  <text x="288" y="69" fill="#e2e8f0" font-size="11">100 °C</text>
  <text x="288" y="144" fill="#e2e8f0" font-size="11">0 °C</text>
  <text x="288" y="229" fill="#94a3b8" font-size="11">-273,15 °C</text>

  <!-- Cột Fahrenheit -->
  <rect x="405" y="45" width="12" height="195" rx="6" fill="#1e293b" stroke="#f59e0b" stroke-width="2"/>
  <circle cx="411" cy="65" r="5" fill="#ef4444"/><circle cx="411" cy="140" r="5" fill="#38bdf8"/><circle cx="411" cy="225" r="5" fill="#94a3b8"/>
  <text x="411" y="258" fill="#f59e0b" font-size="12" font-weight="bold" text-anchor="middle">FAHRENHEIT (°F)</text>
  <text x="428" y="69" fill="#e2e8f0" font-size="11">212 °F</text>
  <text x="428" y="144" fill="#e2e8f0" font-size="11">32 °F</text>
  <text x="428" y="229" fill="#94a3b8" font-size="11">-459,67 °F</text>
</svg>
<br>
<em>Hình 1.2: Tương quan giữa thang nhiệt độ Kelvin, Celsius và Fahrenheit</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

1. **Dạng 1: Quy đổi nhiệt độ và độ biến thiên nhiệt độ**
   - Khi đổi *giá trị nhiệt độ*: dùng $T = t + 273{,}15$ hoặc $t_F = 1{,}8t + 32$.
   - Khi đổi *độ chênh lệch / độ tăng giảm nhiệt độ*: dùng trực tiếp $\Delta T = \Delta t$ (tuyệt đối không cộng thêm $273{,}15$ vào độ biến thiên).
2. **Dạng 2: Bài toán hiệu chuẩn nhiệt kế có vạch chia sai hoặc thang đo tự quy ước**
   - *Bước 1:* Xác định hai cặp giá trị tương ứng tại điểm đóng băng ($t_0 = 0\,^{\circ}\text{C} \leftrightarrow X_0$) và điểm sôi của nước ở $1\text{ atm}$ ($t_{100} = 100\,^{\circ}\text{C} \leftrightarrow X_{100}$).
   - *Bước 2:* Lập tỉ lệ tuyến tính $\frac{t - 0}{100 - 0} = \frac{X - X_0}{X_{100} - X_0}$ để tìm nhiệt độ thực tế $t$, sau đó đổi sang $T(\text{K})$ nếu đề yêu cầu.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
**Đề bài:** Nhiệt độ cơ thể người bình thường là $37{,}0\,^{\circ}\text{C}$. Khi bị sốt, nhiệt độ cơ thể tăng lên tới $39{,}5\,^{\circ}\text{C}$. Hãy tính:
a) Nhiệt độ bình thường của cơ thể theo thang Kelvin.  
b) Độ tăng nhiệt độ của cơ thể theo thang Celsius và thang Kelvin.

**Lời giải:**
a) Áp dụng công thức chuyển đổi từ thang Celsius sang thang Kelvin:
   $$T_1 = t_1 + 273{,}15 = 37{,}0 + 273{,}15 = 310{,}15\text{ K}$$
b) Độ tăng nhiệt độ theo thang Celsius:
   $$\Delta t = t_2 - t_1 = 39{,}5 - 37{,}0 = 2{,}5\,^{\circ}\text{C}$$
   Vì khoảng chia $1\text{ K}$ có độ lớn bằng đúng $1\,^{\circ}\text{C}$, độ tăng nhiệt độ theo thang Kelvin là:
   $$\Delta T = \Delta t = 2{,}5\text{ K}$$
   *(Kiểm tra lại: $T_2 = 39{,}5 + 273{,}15 = 312{,}65\text{ K} \implies \Delta T = 312{,}65 - 310{,}15 = 2{,}5\text{ K}$).*

### Ví dụ 2 (Vận dụng)
**Đề bài:** Một nhiệt kế thủy ngân có thang chia đều nhưng bị sai vạch gốc. Ở áp suất chuẩn $1\text{ atm}$, khi đặt vào nước đá đang tan, nhiệt kế chỉ $-2\,^{\circ}\text{C}$; khi đặt vào hơi nước đang sôi, nhiệt kế chỉ $103\,^{\circ}\text{C}$. Dùng nhiệt kế này đo nhiệt độ một cốc nước ấm thấy chỉ $61\,^{\circ}\text{C}$. Xác định nhiệt độ thực của cốc nước theo thang Celsius và thang Kelvin.

**Lời giải:**
- Gọi $t$ là nhiệt độ thực ($^{\circ}\text{C}$) và $X$ là số chỉ tương ứng trên nhiệt kế bị sai.
- Ta có hai mốc chuẩn ở $1\text{ atm}$:
  - Điểm đóng băng ($t_0 = 0\,^{\circ}\text{C}$): $X_0 = -2\,^{\circ}\text{C}$.
  - Điểm sôi ($t_{100} = 100\,^{\circ}\text{C}$): $X_{100} = 103\,^{\circ}\text{C}$.
- Do độ giãn nở của thủy ngân tỉ lệ tuyến tính với nhiệt độ:
  $$\frac{t - 0}{100 - 0} = \frac{X - X_0}{X_{100} - X_0} \implies \frac{t}{100} = \frac{61 - (-2)}{103 - (-2)} = \frac{63}{105} = 0{,}6$$
- Suy ra nhiệt độ thực của cốc nước theo thang Celsius:
  $$t = 0{,}6 \times 100 = 60{,}0\,^{\circ}\text{C}$$
- Chuyển sang thang nhiệt độ Kelvin:
  $$T = t + 273{,}15 = 60{,}0 + 273{,}15 = 333{,}15\text{ K}$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo ghi nhớ & Tránh bẫy trắc nghiệm:**
> - **Đơn vị SI của nhiệt độ là Kelvin ($\text{K}$)**, viết là $\text{K}$ (không có dấu $^{\circ}$ trước chữ $\text{K}$).
> - **Công thức vàng:** $T(\text{K}) = t(^{\circ}\text{C}) + 273{,}15$.
> - **Bẫy kinh điển:** Độ tăng nhiệt độ $\Delta T = 10\text{ K}$ tương ứng với $\Delta t = 10\,^{\circ}\text{C}$ (KHÔNG phải $-263{,}15\,^{\circ}\text{C}$!).
> - Trong thang Kelvin **không có giá trị nhiệt độ âm** ($T \ge 0\text{ K}$).

---
[⬅ Quay lại danh mục chương](./README.md)
