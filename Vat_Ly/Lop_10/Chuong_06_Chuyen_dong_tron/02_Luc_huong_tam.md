# 📌 Chủ Đề: Lực Hướng Tâm

> **Chương trình:** Vật Lí 10 (GDPT 2018)  
> **Chương VI: Chuyển Động Tròn Đều**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Phát biểu được khái niệm **lực hướng tâm** và viết được biểu thức xác định độ lớn $F_{ht} = m a_{ht} = m\frac{v^2}{r} = m\omega^2 r$.
- Nhận thức được lực hướng tâm **không phải là một loại lực mới**, mà là lực (hoặc hợp lực) giữ cho vật chuyển động theo quỹ đạo tròn.
- Phân tích được vai trò của lực hướng tâm trong các tình huống thực tế: xe chạy trên đường vòng phẳng, đường vòng nghiêng, cầu vồng và chuyển động của vệ tinh/hành tinh.
- Vận dụng định luật II Newton theo phương hướng tâm để giải các bài toán thực tiễn.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Khái niệm lực hướng tâm
- Theo định luật II Newton, khi một vật chuyển động tròn đều với gia tốc hướng tâm $\vec{a}_{ht}$, hợp lực tác dụng lên vật phải cùng hướng với $\vec{a}_{ht}$, tức là luôn hướng vào tâm quỹ đạo.
- **Định nghĩa:** Lực (hay hợp lực của các lực) tác dụng vào một vật chuyển động tròn đều và gây ra cho vật gia tốc hướng tâm gọi là **lực hướng tâm** ($\vec{F}_{ht}$).
- **Đặc điểm của $\vec{F}_{ht}$:**
  - **Phương:** Trùng với bán kính quỹ đạo tại vị trí của vật.
  - **Chiều:** Luôn hướng vào **tâm quỹ đạo tròn** (vuông góc với vectơ vận tốc $\vec{v}$).
  - **Tác dụng:** Chỉ làm thay đổi **hướng** của vectơ vận tốc, không làm thay đổi độ lớn của vận tốc trong chuyển động tròn đều.

### 2. Bản chất và các ví dụ thực tế của lực hướng tâm
Lực hướng tâm **không phải một loại lực cơ học mới** (như trọng lực, lực đàn hồi, lực ma sát...). Tùy trường hợp, một lực hoặc hợp lực cụ thể đóng vai trò là lực hướng tâm:

| Tình huống thực tế | Lực đóng vai trò lực hướng tâm | Phương trình động lực học hướng tâm |
| :--- | :--- | :--- |
| **Vệ tinh bay quanh Trái Đất** | Lực hấp dẫn giữa Trái Đất và vệ tinh | $F_{hd} = m\frac{v^2}{r}$ |
| **Ô tô rẽ trên đường vòng phẳng** | Lực ma sát nghỉ giữa lốp xe và mặt đường | $F_{msn} = m\frac{v^2}{r} \le \mu_n m g$ |
| **Xe chạy trên đường vòng nghiêng góc $\alpha$** | Hợp lực của trọng lực $\vec{P}$ và phản lực $\vec{N}$ (khi không cần ma sát ngang) | $P\tan\alpha = m\frac{v^2}{r} \Rightarrow v = \sqrt{gr\tan\alpha}$ |
| **Vật nhỏ đặt trên đĩa quay đều** | Lực ma sát nghỉ giữ vật quay theo đĩa | $F_{msn} = m\omega^2 r \le \mu_n m g$ |
| **Ô tô đi qua đỉnh cầu vồng (lồi)** | Hợp lực của trọng lực $\vec{P}$ và phản lực $\vec{N}$ | $P - N = m\frac{v^2}{R}$ |

### 3. Lưu ý về hiện tượng "văng ra ngoài" khi vào cua
- Trong hệ quy chiếu gắn với mặt đất (hệ quy chiếu quán tính), **không có lực nào đẩy vật văng ra khỏi tâm** (không phải lực thực).
- Khi xe vào cua quá nhanh, lực ma sát nghỉ cực đại $F_{msn,\max} = \mu_n mg$ nhỏ hơn lực hướng tâm cần thiết $m\frac{v^2}{r}$, nên theo **quán tính**, xe có xu hướng chuyển động thẳng theo phương tiếp tuyến và bị trượt văng ra khỏi quỹ đạo tròn.

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Tên công thức | Biểu thức chuẩn | Giải thích kí hiệu & Đơn vị |
| :--- | :--- | :--- |
| **Lực hướng tâm** | $F_{ht} = m a_{ht} = m\frac{v^2}{r} = m\omega^2 r$ | $F_{ht}$: lực hướng tâm ($\text{N}$); $m$: khối lượng ($\text{kg}$); $r$: bán kính ($\text{m}$) |
| **Tốc độ tối đa trên đường vòng phẳng** | $v_{\max} = \sqrt{\mu_n \cdot g \cdot r}$ | $\mu_n$: hệ số ma sát nghỉ; $g$: gia tốc trọng trường ($\text{m/s}^2$) |
| **Tốc độ tối ưu trên đường nghiêng góc $\alpha$** | $v_0 = \sqrt{g \cdot r \cdot \tan\alpha}$ | $\alpha$: góc nghiêng mặt đường so với phương ngang |
| **Áp lực lên đỉnh cầu vồng bán kính $R$** | $N = m\left(g - \frac{v^2}{R}\right)$ | $N$: phản lực / áp lực ($\text{N}$); xe không rời cầu khi $v \le \sqrt{gR}$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Vật chuyển động tròn đều"] --> B["Xác định các lực thực tế: P, N, F_msn, T, F_hd"]
    B --> C["Chiếu lên trục hướng tâm (chiều hướng vào tâm O)"]
    C --> D["Viết phương trình: F_hợp_lực_hướng_tâm = m.v²/r = m.ω².r"]
    D --> E["Giải tìm ẩn số: v_max, N, góc nghiêng α hoặc bán kính r"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="arrBlue" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0,1 L7,4 L0,7 Z" fill="#38bdf8"/></marker>
    <marker id="arrAmber" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0,1 L7,4 L0,7 Z" fill="#f59e0b"/></marker>
    <marker id="arrRed" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0,1 L7,4 L0,7 Z" fill="#ef4444"/></marker>
  </defs>
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="26" fill="#f8fafc" font-size="14" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">PHÂN TÍCH LỰC HƯỚNG TÂM TRONG HAI TÌNH HUỐNG THỰC TẾ</text>
  <rect x="16" y="42" width="246" height="222" rx="8" fill="#1e293b" stroke="#334155" stroke-width="1.5"/>
  <text x="139" y="64" fill="#38bdf8" font-size="12.5" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">1. Đường vòng phẳng (nhìn từ sau)</text>
  <line x1="30" y1="205" x2="248" y2="205" stroke="#64748b" stroke-width="2.5"/>
  <circle cx="48" cy="175" r="3" fill="#94a3b8"/>
  <text x="35" y="164" fill="#94a3b8" font-size="11" font-family="Arial, sans-serif">Tâm O</text>
  <rect x="148" y="165" width="54" height="34" rx="5" fill="#334155" stroke="#94a3b8" stroke-width="1.5"/>
  <circle cx="175" cy="182" r="3" fill="#f8fafc"/>
  <line x1="175" y1="182" x2="175" y2="112" stroke="#38bdf8" stroke-width="2.5" marker-end="url(#arrBlue)"/>
  <text x="184" y="122" fill="#38bdf8" font-size="13" font-weight="bold" font-family="Arial, sans-serif">N</text>
  <line x1="175" y1="182" x2="175" y2="248" stroke="#f59e0b" stroke-width="2.5" marker-end="url(#arrAmber)"/>
  <text x="184" y="244" fill="#f59e0b" font-size="13" font-weight="bold" font-family="Arial, sans-serif">P</text>
  <line x1="175" y1="205" x2="92" y2="205" stroke="#ef4444" stroke-width="2.8" marker-end="url(#arrRed)"/>
  <text x="86" y="194" fill="#ef4444" font-size="12" font-weight="bold" font-family="Arial, sans-serif">F_ht = F_msn</text>
  <rect x="278" y="42" width="246" height="222" rx="8" fill="#1e293b" stroke="#334155" stroke-width="1.5"/>
  <text x="401" y="64" fill="#22c55e" font-size="12.5" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">2. Đường vòng nghiêng góc α</text>
  <line x1="295" y1="215" x2="505" y2="215" stroke="#64748b" stroke-width="1.5" stroke-dasharray="4,3"/>
  <line x1="295" y1="215" x2="505" y2="152" stroke="#94a3b8" stroke-width="2.5"/>
  <path d="M 340,215 A 45,45 0 0,0 338,202" fill="none" stroke="#22c55e" stroke-width="1.8"/>
  <text x="348" y="210" fill="#22c55e" font-size="12" font-weight="bold" font-family="Arial, sans-serif">α</text>
  <g transform="translate(415, 165) rotate(-16.7)"><rect x="-24" y="-22" width="48" height="28" rx="4" fill="#334155" stroke="#94a3b8" stroke-width="1.5"/></g>
  <circle cx="415" cy="165" r="3" fill="#f8fafc"/>
  <line x1="415" y1="165" x2="415" y2="235" stroke="#f59e0b" stroke-width="2.5" marker-end="url(#arrAmber)"/>
  <text x="424" y="232" fill="#f59e0b" font-size="13" font-weight="bold" font-family="Arial, sans-serif">P</text>
  <line x1="415" y1="165" x2="394" y2="95" stroke="#38bdf8" stroke-width="2.5" marker-end="url(#arrBlue)"/>
  <text x="378" y="102" fill="#38bdf8" font-size="13" font-weight="bold" font-family="Arial, sans-serif">N</text>
  <line x1="394" y1="95" x2="394" y2="165" stroke="#64748b" stroke-width="1.2" stroke-dasharray="3,3"/>
  <line x1="415" y1="235" x2="394" y2="165" stroke="#64748b" stroke-width="1.2" stroke-dasharray="3,3"/>
  <line x1="415" y1="165" x2="342" y2="165" stroke="#ef4444" stroke-width="2.8" marker-end="url(#arrRed)"/>
  <text x="312" y="154" fill="#ef4444" font-size="12" font-weight="bold" font-family="Arial, sans-serif">F_ht = P + N</text>
</svg>
<br><em>Hình 2: Cơ chế tạo lực hướng tâm trên đường vòng phẳng (trái) và đường vòng nghiêng (phải).</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Xe chuyển động trên đường vòng phẳng hoặc đĩa quay ngang
- **Bước 1:** Phân tích lực gồm trọng lực $\vec{P}$, phản lực $\vec{N}$ và lực ma sát nghỉ $\vec{F}_{msn}$ (hướng vào tâm).
- **Bước 2:** Theo phương thẳng đứng: $N = P = mg$. Theo phương hướng tâm: $F_{ht} = F_{msn} = m\frac{v^2}{r} = m\omega^2 r$.
- **Bước 3:** Điều kiện để vật không bị trượt văng ra ngoài: $F_{msn} \le \mu_n N \Rightarrow \frac{v^2}{r} \le \mu_n g$ (hoặc $\omega^2 r \le \mu_n g$).

### Dạng 2: Chuyển động tròn trong mặt phẳng thẳng đứng (cầu vồng, cầu lõm, dây treo)
- **Bước 1:** Xác định vị trí xét (thường là đỉnh cầu lồi hoặc đáy cầu lõm).
- **Bước 2:** Chọn chiều dương hướng vào tâm quỹ đạo tròn:
  - Tại **đỉnh cầu lồi** (tâm ở phía dưới): $P - N = m\frac{v^2}{R} \Rightarrow N = m\left(g - \frac{v^2}{R}\right)$.
  - Tại **đáy cầu lõm** (tâm ở phía trên): $N - P = m\frac{v^2}{R} \Rightarrow N = m\left(g + \frac{v^2}{R}\right)$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Một ô tô có khối lượng $m = 1200\text{ kg}$ chuyển động đều qua một khúc cua nằm ngang có bán kính cong $r = 50\text{ m}$ với tốc độ $v = 36\text{ km/h}$. Lấy $g = 10\text{ m/s}^2$.  
a) Tính gia tốc hướng tâm và lực hướng tâm tác dụng lên ô tô.  
b) Tìm hệ số ma sát nghỉ tối thiểu $\mu_{\min}$ giữa lốp xe và mặt đường để xe không bị trượt ngang.

**Lời giải:**
Đổi đơn vị: $v = 36\text{ km/h} = 10\text{ m/s}$.

a) Gia tốc hướng tâm của ô tô:
$$a_{ht} = \frac{v^2}{r} = \frac{10^2}{50} = 2\text{ m/s}^2$$
Lực hướng tâm tác dụng lên ô tô:
$$F_{ht} = m a_{ht} = 1200 \cdot 2 = 2400\text{ N}$$

b) Trên đường vòng phẳng, lực ma sát nghỉ $\vec{F}_{msn}$ đóng vai trò lực hướng tâm ($F_{msn} = F_{ht}$), còn theo phương thẳng đứng $N = mg$. Để xe không trượt:
$$F_{ht} \le F_{msn,\max} = \mu mg \Rightarrow \mu \ge \frac{F_{ht}}{mg} = \frac{2400}{1200 \cdot 10} = 0{,}2$$
Vậy hệ số ma sát nghỉ tối thiểu là $\mu_{\min} = 0{,}2$.

### Ví dụ 2 (Vận dụng)
Một ô tô khối lượng $m = 1200\text{ kg}$ chạy qua đỉnh một chiếc cầu vồng (mặt cầu cong lồi hướng lên) có bán kính cong $R = 50\text{ m}$. Lấy $g = 10\text{ m/s}^2$.  
a) Khi xe chạy qua đỉnh cầu với tốc độ $v = 54\text{ km/h}$, tính áp lực $N$ của xe nén lên mặt cầu.  
b) Xác định tốc độ tối đa $v_{\max}$ để xe không bị tách khỏi mặt cầu tại đỉnh.

**Lời giải:**
Đổi đơn vị: $v = 54\text{ km/h} = 15\text{ m/s}$.

a) Tại đỉnh cầu vồng, xe chịu tác dụng của trọng lực $\vec{P}$ (hướng xuống tâm quỹ đạo) và phản lực $\vec{N}$ của mặt cầu (hướng lên). Hợp lực đóng vai trò lực hướng tâm:
$$P - N = F_{ht} = m\frac{v^2}{R} \Rightarrow N = m\left(g - \frac{v^2}{R}\right)$$
Thay số:
$$N = 1200 \cdot \left(10 - \frac{15^2}{50}\right) = 1200 \cdot (10 - 4{,}5) = 1200 \cdot 5{,}5 = 6600\text{ N}$$
Theo định luật III Newton, áp lực của xe lên mặt cầu tại đỉnh là $6600\text{ N}$.

b) Điều kiện để xe không bị tách khỏi mặt cầu tại đỉnh là phản lực $N \ge 0$:
$$m\left(g - \frac{v^2}{R}\right) \ge 0 \Rightarrow v \le \sqrt{gR} = \sqrt{10 \cdot 50} = 10\sqrt{5} \approx 22{,}36\text{ m/s}$$
Đổi sang $\text{km/h}$: $v_{\max} = 22{,}36 \cdot 3{,}6 \approx 80{,}5\text{ km/h}$.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Ghi nhớ nhanh về Lực hướng tâm:**
> 1. **Công thức:** $F_{ht} = m\frac{v^2}{r} = m\omega^2 r$ — luôn hướng vào tâm và vuông góc với $\vec{v}$.
> 2. **Bản chất:** Lực hướng tâm là **hợp lực theo phương hướng tâm**, không phải một loại lực mới.
> 3. **Mẹo trắc nghiệm nhanh:**
>    - Đường phẳng: $v_{\max} = \sqrt{\mu_n g r}$ (tỉ lệ với $\sqrt{r}$, **không phụ thuộc vào khối lượng $m$** của xe!).
>    - Cầu lồi (đỉnh): $N = m\left(g - \frac{v^2}{R}\right) < P$; Cầu lõm (đáy): $N = m\left(g + \frac{v^2}{R}\right) > P$.
>    - Đường đua nghiêng góc $\alpha$: thiết kế nghiêng vào phía tâm cua để phản lực $\vec{N}$ góp phần tạo lực hướng tâm, giúp xe ôm cua an toàn ở tốc độ cao.

---
[⬅ Quay lại danh mục chương](./README.md)
