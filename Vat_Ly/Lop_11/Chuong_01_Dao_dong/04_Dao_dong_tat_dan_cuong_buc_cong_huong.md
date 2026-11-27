# 📌 Chủ Đề: Dao Động Tắt Dần, Dao Động Cưỡng Bức & Hiện Tượng Cộng Hưởng Cơ

> **Chương trình:** Vật Lí 11 (GDPT 2018)  
> **Chương I: Dao Động Cơ Học**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Trình bày được định nghĩa, nguyên nhân, đặc điểm và ứng dụng của **dao động tắt dần** và **dao động duy trì**.
- Phân tích được đặc điểm của **dao động cưỡng bức** (tần số bằng tần số ngoại lực, biên độ phụ thuộc vào $F_0$, lực cản và $|f - f_0|$).
- Giải thích được **hiện tượng cộng hưởng cơ**, điều kiện cộng hưởng ($f = f_0$) và vai trò hai mặt (có lợi – có hại) trong đời sống, kĩ thuật.
- Vận dụng điều kiện cộng hưởng và độ giảm cơ năng để giải các bài toán thực tiễn.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Dao động tắt dần và dao động duy trì
- **Dao động tắt dần:** Là dao động có **biên độ và cơ năng giảm dần theo thời gian**.
  - *Nguyên nhân:* Do **lực ma sát và lực cản** của môi trường sinh công âm, làm cơ năng chuyển hoá dần thành nhiệt năng.
  - *Đặc điểm & ứng dụng:* Lực cản càng lớn (môi trường càng nhớt) thì tắt dần càng nhanh. Ứng dụng: giảm xóc ô tô, xe máy; bộ phận đóng cửa tự động.
- **Dao động duy trì:** Là dao động giữ cho biên độ không đổi bằng cách bù phần năng lượng cho vật sau mỗi chu kì **đúng bằng phần đã tiêu hao** do ma sát, mà **không làm thay đổi chu kì riêng** $T_0$ của hệ (ví dụ: đồng hồ quả lắc).

### 2. Dao động cưỡng bức
- **Định nghĩa:** Là dao động chịu tác dụng của một **ngoại lực cưỡng bức tuần hoàn** $F = F_0\cos(\omega t + \varphi)$.
- **Đặc điểm khi dao động đã ổn định:**
  1. Là dao động điều hoà với biên độ không đổi.
  2. **Tần số của dao động cưỡng bức luôn bằng tần số $f$ của ngoại lực** (không phụ thuộc vào tần số riêng $f_0$ của hệ).
  3. **Biên độ $A$** phụ thuộc vào biên độ $F_0$ của ngoại lực, lực cản môi trường và **độ chênh lệch $|f - f_0|$** (tần số $f$ càng gần $f_0$ thì biên độ $A$ càng lớn).

### 3. Hiện tượng cộng hưởng cơ
- **Định nghĩa & điều kiện:** Khi tần số $f$ của ngoại lực tiến đến bằng tần số riêng $f_0$ của hệ ($f = f_0$ hay $T = T_0$), biên độ dao động cưỡng bức tăng nhanh đến giá trị cực đại $A_{\max}$. Lực cản càng nhỏ thì đỉnh cộng hưởng càng cao và nhọn.
- **Ý nghĩa thực tiễn:** *Có lợi:* hộp cộng hưởng đàn ghi-ta, vi-ô-lông; máy đo địa chấn. *Có hại:* rung lắc mạnh làm hỏng bệ máy hoặc sập cầu treo (khi bộ đội đi đều bước hay gió bão trùng tần số riêng); khắc phục bằng cách thay đổi tần số riêng/ngoại lực hoặc tăng giảm chấn.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

### 1. Bảng so sánh 3 loại dao động thực tế

| Tiêu Chí | Dao Động Tắt Dần | Dao Động Duy Trì | Dao Động Cưỡng Bức |
|:---|:---|:---|:---|
| **Nguồn năng lượng** | Không được bù năng lượng | Bù năng lượng đúng bằng phần tiêu hao | Ngoại lực tuần hoàn $F = F_0\cos(\omega t + \varphi)$ |
| **Biên độ $A$** | Giảm dần theo thời gian | Không đổi theo thời gian | Không đổi (khi ổn định), cực đại khi $f = f_0$ |
| **Tần số dao động** | Xấp xỉ $f_0$ (khi cản nhỏ) | Đúng bằng tần số riêng $f_0$ | Bằng tần số ngoại lực $f$ |
| **Ví dụ thực tế** | Con lắc trong không khí, giảm xóc | Đồng hồ quả lắc, xích đu đẩy nhịp | Rung động khung xe khi động cơ quay |

### 2. Công thức định lượng cơ bản
- **Điều kiện cộng hưởng cơ:** $f = f_0 \iff \omega = \omega_0 \iff T = T_0$ (với con lắc đơn $T_0 = 2\pi\sqrt{\frac{\ell}{g}}$, con lắc lò xo $T_0 = 2\pi\sqrt{\frac{m}{k}}$).
- **Ngoại lực tuần hoàn theo quãng đường chu kì $L$ (gờ giảm tốc, mối nối ray):**
  $$T = \frac{L}{v} \implies \text{Cộng hưởng xảy ra khi } \frac{L}{v} = T_0 \implies v = \frac{L}{T_0}$$
- **Độ giảm cơ năng và phần trăm năng lượng mất đi trong dao động tắt dần:**
  $$\Delta E = E_0 - E = \frac{1}{2}k(A_0^2 - A^2) = |A_{\text{cản}}|; \quad H_{\text{mất}} = \frac{E_0 - E}{E_0} = 1 - \left(\frac{A}{A_0}\right)^2$$

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

### 1. Sơ đồ phân loại dao động khi có lực cản môi trường

```mermaid
flowchart TD
    A["Dao động thực tế có lực cản"] --> B["Không cung cấp thêm năng lượng"]
    A --> C["Cung cấp thêm năng lượng"]
    B --> D["Dao động tắt dần (A, E giảm dần)"]
    C --> E["Bù đúng phần tiêu hao mỗi chu kì"]
    C --> F["Ngoại lực tuần hoàn F = F0.cos(omega.t + phi)"]
    E --> G["Dao động duy trì (A không đổi, f = f0)"]
    F --> H["Dao động cưỡng bức (f = f_ngoại lực)"]
    H -->|"Khi f = f0"| I["Cộng hưởng cơ (A đạt A_max)"]
```

### 2. Đường cong cộng hưởng cơ phụ thuộc lực cản (SVG)

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <defs><marker id="res-arrow" viewBox="0 0 10 10" refX="7" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M 0 0 L 10 5 L 0 10 z" fill="#94a3b8"/></marker></defs>
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <line x1="250" y1="45" x2="250" y2="230" stroke="#22c55e" stroke-width="2" stroke-dasharray="5 4"/>
  <line x1="60" y1="230" x2="495" y2="230" stroke="#94a3b8" stroke-width="2" marker-end="url(#res-arrow)"/>
  <line x1="70" y1="245" x2="70" y2="25" stroke="#94a3b8" stroke-width="2" marker-end="url(#res-arrow)"/>
  <path d="M 70 198 C 160 194, 215 170, 232 95 C 242 52, 246 48, 250 48 C 254 48, 258 52, 268 95 C 285 170, 340 212, 470 224" fill="none" stroke="#38bdf8" stroke-width="3"/>
  <path d="M 70 205 C 150 202, 200 185, 225 148 C 238 130, 245 125, 250 125 C 255 125, 262 130, 275 148 C 300 185, 355 216, 470 226" fill="none" stroke="#f59e0b" stroke-width="3"/>
  <circle cx="250" cy="48" r="5" fill="#ef4444"/><circle cx="250" cy="125" r="4" fill="#f59e0b"/>
  <text x="502" y="235" fill="#e2e8f0" font-size="13" font-weight="bold">f</text>
  <text x="80" y="32" fill="#e2e8f0" font-size="13" font-weight="bold">A (Biên độ)</text>
  <text x="56" y="245" fill="#e2e8f0" font-size="12">O</text>
  <text x="245" y="248" fill="#22c55e" font-size="13" font-weight="bold">f₀</text>
  <text x="262" y="45" fill="#ef4444" font-size="12" font-weight="bold">A_max (Cộng hưởng: f = f₀)</text>
  <text x="315" y="92" fill="#38bdf8" font-size="12" font-weight="bold">Lực cản nhỏ (đỉnh nhọn)</text>
  <text x="315" y="152" fill="#f59e0b" font-size="12" font-weight="bold">Lực cản lớn (đỉnh tù)</text>
  <text x="270" y="268" fill="#94a3b8" font-size="11" text-anchor="middle">Khi f tiến gần f₀ thì biên độ A tăng; lực cản càng nhỏ thì A_max càng lớn</text>
</svg>
<br><em>Hình 4.1: Đồ thị cộng hưởng cơ biểu diễn sự phụ thuộc của biên độ A theo tần số ngoại lực f</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Bài toán xác định điều kiện cộng hưởng cơ
1. Tính tần số riêng $f_0$ hoặc chu kì riêng $T_0$ của hệ dao động.
2. Thiết lập chu kì $T$ hoặc tần số $f$ của ngoại lực (như $T = \frac{L}{v}$ khi qua các gờ/mối nối cách đều $L$).
3. Cho $f = f_0$ (hoặc $T = T_0$) để tìm đại lượng cần xác định và đánh giá biến thiên biên độ khi $f$ lệch khỏi $f_0$.

### Dạng 2: Bài toán phần năng lượng tiêu hao trong dao động tắt dần
1. Tính cơ năng ban đầu $E_0 = \frac{1}{2}kA_0^2$ và cơ năng lúc sau $E = \frac{1}{2}kA^2$.
2. Phần cơ năng chuyển thành nhiệt năng là $\Delta E = E_0 - E$ (đổi $A, A_0$ về $\text{m}$ để tính ra $\text{J}$).

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu):
**Đề bài:** Một hệ cơ học có tần số riêng $f_0 = 4\text{ Hz}$ chịu tác dụng ngoại lực $F = 2\cos\left(10\pi t + \frac{\pi}{4}\right)\text{ (N)}$ ($t$ tính bằng giây).
1. Xác định tần số và chu kì dao động của hệ khi dao động cưỡng bức ổn định.
2. Để xảy ra hiện tượng cộng hưởng cơ thì phải điều chỉnh tần số góc $\omega$ của ngoại lực bằng bao nhiêu?

**Lời giải chi tiết:**
1. **Tần số và chu kì dao động cưỡng bức:**
   - Từ phương trình ngoại lực có $\omega = 10\pi\text{ rad/s}$. Khi ổn định, hệ dao động với tần số của ngoại lực:
     $$f = \frac{\omega}{2\pi} = \frac{10\pi}{2\pi} = 5\text{ Hz}; \quad T = \frac{1}{f} = \frac{1}{5} = 0{,}2\text{ s}$$
2. **Tần số góc để xảy ra cộng hưởng:** Điều kiện $f = f_0 = 4\text{ Hz} \implies \omega = \omega_0 = 2\pi f_0 = 8\pi\text{ rad/s}$.

### Ví dụ 2 (Vận dụng):
**Đề bài:** Một con lắc đơn chiều dài $\ell = 1\text{ m}$ treo trên trần toa tàu. Các thanh ray dài $L = 12{,}5\text{ m}$ nối tiếp nhau; mỗi lần bánh tàu qua mối nối, con lắc nhận một xung kích thích. Lấy $g = \pi^2\text{ m/s}^2$.
1. Tính chu kì riêng $T_0$ của con lắc đơn.
2. Tàu chạy với tốc độ $v$ bằng bao nhiêu ($\text{m/s}$ và $\text{km/h}$) thì con lắc dao động mạnh nhất?
3. Khi tàu chạy $36\text{ km/h}$, biên độ dao động của con lắc thay đổi thế nào so với lúc cộng hưởng?

**Lời giải chi tiết:**
1. **Chu kì riêng của con lắc:** $T_0 = 2\pi\sqrt{\frac{\ell}{g}} = 2\pi\sqrt{\frac{1}{\pi^2}} = 2\text{ s}$.
2. **Tốc độ tàu để xảy ra cộng hưởng:**
   - Chu kì ngoại lực khi tàu chạy qua các mối nối ray là $T = \frac{L}{v}$. Cộng hưởng xảy ra khi $T = T_0$:
     $$\frac{L}{v} = T_0 \implies v = \frac{L}{T_0} = \frac{12{,}5}{2} = 6{,}25\text{ m/s} = 22{,}5\text{ km/h}$$
3. **Khi tàu chạy $v' = 36\text{ km/h} = 10\text{ m/s}$:** Chu kì ngoại lực $T' = \frac{12{,}5}{10} = 1{,}25\text{ s} \ne T_0$ ($f' = 0{,}8\text{ Hz}$ lệch khỏi $f_0 = 0{,}5\text{ Hz}$), nên biên độ dao động cưỡng bức của con lắc **giảm đi** so với lúc cộng hưởng.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Ghi nhớ cốt lõi về dao động thực tế:**
> - **Dao động tắt dần:** Do ma sát/lực cản $\implies$ biên độ $A$ và cơ năng $E$ giảm dần (chuyển thành nhiệt năng).
> - **Dao động duy trì:** Bù đúng phần tiêu hao $\implies A$ không đổi, tần số vẫn bằng $f_0$.
> - **Dao động cưỡng bức:** Tần số luôn bằng tần số ngoại lực $f$; biên độ $A$ phụ thuộc vào $F_0$, lực cản và $|f - f_0|$.
> - **Cộng hưởng cơ:** Xảy ra khi $f = f_0$ ($T = T_0$) $\implies A$ cực đại. Lực cản càng nhỏ, $A_{\max}$ càng lớn.
> - **Lỗi sai hay gặp:** Cho rằng tần số dao động cưỡng bức phụ thuộc vào $f_0$ (thực tế tần số luôn bằng $f$ của ngoại lực; chỉ biên độ mới phụ thuộc $|f - f_0|$).

---
[⬅ Quay lại danh mục chương](./README.md)
