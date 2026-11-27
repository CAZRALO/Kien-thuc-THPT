# 📌 Chủ Đề: Sự Rơi Tự Do Và Chuyển Động Ném

> **Chương trình:** Vật Lí 10 (GDPT 2018)  
> **Chương II: Động Học - Mô Tả Chuyển Động**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Phát biểu được định nghĩa và nêu được các đặc điểm của **sự rơi tự do** và **gia tốc rơi tự do $g$**.
- Vận dụng được các công thức của sự rơi tự do để tính thời gian rơi, quãng đường và vận tốc chạm đất.
- Phân tích được **chuyển động ném ngang** và **chuyển động ném xiên** thành hai chuyển động thành phần độc lập theo phương ngang ($Ox$) và phương thẳng đứng ($Oy$).
- Viết được phương trình quỹ đạo, tính được tầm cao cực đại, thời gian bay và tầm ném xa của vật bị ném.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Sự rơi tự do và Gia tốc rơi tự do ($g$)
- **Định nghĩa:** Sự rơi tự do là sự rơi chỉ dưới tác dụng của **trọng lực** (bỏ qua lực cản của không khí).
- **Đặc điểm:** Rơi tự do là chuyển động **thẳng nhanh dần đều** theo phương thẳng đứng, chiều từ trên xuống dưới, với vận tốc ban đầu $v_0 = 0$ và gia tốc không đổi bằng gia tốc trọng trường $\vec{g}$.
- **Gia tốc rơi tự do ($g$):** Tại một nơi nhất định trên Trái Đất và ở gần mặt đất, mọi vật rơi tự do với cùng một gia tốc $g$ (thường lấy $g \approx 9{,}8\text{ m/s}^2$ hoặc $10\text{ m/s}^2$). Giá trị $g$ thay đổi theo vĩ độ và độ cao.

### 2. Chuyển động ném ngang
- Là chuyển động của vật được ném theo phương ngang với vận tốc đầu $v_0$ từ độ cao $h$, chỉ chịu tác dụng của trọng lực.
- **Phân tích theo 2 trục tọa độ** (gốc $O$ tại vị trí ném, $Ox$ nằm ngang cùng chiều $\vec{v}_0$, $Oy$ thẳng đứng hướng xuống):
  - Theo phương ngang ($Ox$): Không có lực tác dụng $\Rightarrow$ **chuyển động thẳng đều** với $v_x = v_0$.
  - Theo phương thẳng đứng ($Oy$): Chịu tác dụng trọng lực $\Rightarrow$ **rơi tự do** với $v_{0y} = 0$, $a_y = g$.
- **Quỹ đạo:** Là một nhánh **parabol** có phương trình $y = \frac{g}{2v_0^2}x^2$. Thời gian rơi của vật ném ngang **bằng** thời gian rơi tự do từ cùng độ cao $h$.

### 3. Chuyển động ném xiên (từ mặt đất)
- Vật được ném từ mặt đất với vận tốc đầu $\vec{v}_0$ hợp với phương ngang góc $\alpha$ (chọn $Ox$ ngang, $Oy$ hướng lên):
  - Theo $Ox$: **thẳng đều** với $v_x = v_0\cos\alpha$.
  - Theo $Oy$: **thẳng biến đổi đều** với $v_{0y} = v_0\sin\alpha$ và $a_y = -g$.
- **Quỹ đạo:** Đường **parabol** đối xứng. Tầm ném xa đạt giá trị cực đại khi góc ném $\alpha = 45^\circ$ (trong điều kiện bỏ qua sức cản không khí).

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Dạng chuyển động | Công thức trọng tâm | Giải thích kí hiệu & Lưu ý |
| :--- | :--- | :--- |
| **Rơi tự do** ($v_0 = 0, a = g$) | $$v = gt ; \quad h = \frac{1}{2}gt^2 ; \quad v^2 = 2gh$$ | $h$: độ cao rơi ($\text{m}$); $t_{\text{rơi}} = \sqrt{\dfrac{2h}{g}}$ ($\text{s}$) |
| **Ném ngang (theo $Ox, Oy$)** | $$x = v_0 t ; \quad y = \frac{1}{2}gt^2 ; \quad y = \frac{g}{2v_0^2}x^2$$ | $v = \sqrt{v_x^2 + v_y^2} = \sqrt{v_0^2 + (gt)^2}$ |
| **Tầm xa ném ngang** | $$L = v_0 \cdot t_{\text{bay}} = v_0\sqrt{\frac{2h}{g}}$$ | $h$: độ cao ban đầu nơi ném vật ($\text{m}$) |
| **Ném xiên (từ mặt đất)** | $$x = (v_0\cos\alpha)t ; \quad y = (v_0\sin\alpha)t - \frac{1}{2}gt^2$$ | $\alpha$: góc ném so với phương ngang |
| **Tầm cao & Tầm xa ném xiên** | $$H_{\max} = \frac{v_0^2\sin^2\alpha}{2g} ; \quad L = \frac{v_0^2\sin(2\alpha)}{g}$$ | Thời gian bay lên-xuống: $t_{\text{bay}} = \dfrac{2v_0\sin\alpha}{g}$ |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Chuyển động chỉ chịu trọng lực"] --> B["Rơi tự do (v0 = 0)"]
    A --> C["Ném ngang (v0 ngang)"]
    A --> D["Ném xiên (v0 nghiêng góc alpha)"]
    B --> B1["Thẳng nhanh dần đều, a = g"]
    C --> C1["Ox: thẳng đều vx = v0"]
    C --> C2["Oy: rơi tự do y = 0.5*g*t^2"]
    D --> D1["Ox: thẳng đều vx = v0*cos(alpha)"]
    D --> D2["Oy: lên chậm dần, xuống nhanh dần"]
    C1 --> E["Quỹ đạo Parabol, tầm xa L phụ thuộc h và v0"]
    D1 --> F["Tầm xa cực đại tại alpha = 45 độ"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="26" fill="#f8fafc" font-family="Arial, sans-serif" font-size="14" font-weight="bold" text-anchor="middle">PHÂN TÍCH CHUYỂN ĐỘNG NÉM NGANG &amp; RƠI TỰ DO</text>
  <line x1="80" y1="60" x2="480" y2="60" stroke="#94a3b8" stroke-width="1.5"/>
  <polygon points="486,60 476,55 476,65" fill="#94a3b8"/>
  <text x="495" y="64" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="12">x</text>
  <line x1="80" y1="60" x2="80" y2="235" stroke="#94a3b8" stroke-width="1.5"/>
  <polygon points="80,242 75,232 85,232" fill="#94a3b8"/>
  <text x="80" y="258" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="12" text-anchor="middle">y</text>
  <line x1="60" y1="220" x2="465" y2="220" stroke="#64748b" stroke-width="2"/>
  <text x="465" y="236" fill="#94a3b8" font-family="Arial, sans-serif" font-size="11" text-anchor="end">Mặt đất</text>
  <path d="M 80 60 Q 240 60 390 220" fill="none" stroke="#38bdf8" stroke-width="3.5"/>
  <line x1="80" y1="60" x2="155" y2="60" stroke="#22c55e" stroke-width="3"/>
  <polygon points="163,60 153,55 153,65" fill="#22c55e"/>
  <text x="120" y="49" fill="#22c55e" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">v0</text>
  <circle cx="80" cy="60" r="5" fill="#f59e0b"/>
  <circle cx="235" cy="100" r="4.5" fill="#f59e0b"/>
  <line x1="235" y1="100" x2="295" y2="100" stroke="#22c55e" stroke-width="2"/>
  <polygon points="301,100 293,96 293,104" fill="#22c55e"/>
  <text x="275" y="92" fill="#22c55e" font-family="Arial, sans-serif" font-size="11">vx = v0</text>
  <line x1="235" y1="100" x2="235" y2="150" stroke="#ef4444" stroke-width="2"/>
  <polygon points="235,156 231,148 239,148" fill="#ef4444"/>
  <text x="228" y="140" fill="#ef4444" font-family="Arial, sans-serif" font-size="11" text-anchor="end">vy = gt</text>
  <line x1="235" y1="100" x2="295" y2="150" stroke="#f59e0b" stroke-width="2.5"/>
  <polygon points="301,155 291,152 296,145" fill="#f59e0b"/>
  <text x="306" y="156" fill="#f59e0b" font-family="Arial, sans-serif" font-size="11" font-weight="bold">v</text>
  <text x="58" y="145" fill="#cbd5e1" font-family="Arial, sans-serif" font-size="12" text-anchor="end">h</text>
  <line x1="80" y1="220" x2="390" y2="220" stroke="#38bdf8" stroke-width="2" stroke-dasharray="5,3"/>
  <circle cx="390" cy="220" r="5" fill="#ef4444"/>
  <text x="235" y="238" fill="#38bdf8" font-family="Arial, sans-serif" font-size="12" font-weight="bold" text-anchor="middle">Tầm ném xa L = v0 * t</text>
</svg>
<br><em>Hình 4: Quỹ đạo parabol và sự phân tích vectơ vận tốc v thành hai thành phần vx và vy trong chuyển động ném ngang.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Bài toán Rơi tự do
- **Bước 1:** Xác định $h$, $g$ và áp dụng ngay công thức $t = \sqrt{\frac{2h}{g}}$, $v = gt = \sqrt{2gh}$.
- **Bước 2:** Nếu hỏi quãng đường rơi trong giây cuối cùng hoặc $n$ giây đầu, tính $h(t) - h(t - \Delta t)$ tương tự chuyển động thẳng nhanh dần đều với $v_0 = 0, a = g$.

### Dạng 2: Bài toán Chuyển động ném ngang
- **Bước 1:** Tính thời gian chạm đất từ phương thẳng đứng: $t = \sqrt{\frac{2h}{g}}$ (chỉ phụ thuộc $h$ và $g$, không phụ thuộc $v_0$).
- **Bước 2:** Tính tầm ném xa $L = v_0 \cdot t$.
- **Bước 3:** Tính vận tốc tại thời điểm $t$: $v_x = v_0$, $v_y = gt \Rightarrow v = \sqrt{v_0^2 + (gt)^2}$ và hướng $\tan\beta = \frac{v_y}{v_x}$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Thả rơi tự do một hòn đá từ độ cao $h = 45\text{ m}$ so với mặt đất tại nơi có gia tốc rơi tự do $g = 10\text{ m/s}^2$. Bỏ qua lực cản của không khí. Tính thời gian rơi và vận tốc của hòn đá ngay trước khi chạm đất.

**Lời giải:**
- Thời gian rơi tự do từ độ cao $h = 45\text{ m}$:
  $$t = \sqrt{\frac{2h}{g}} = \sqrt{\frac{2 \cdot 45}{10}} = \sqrt{9} = 3\text{ s}$$
- Vận tốc của hòn đá ngay trước khi chạm đất:
  $$v = gt = 10 \cdot 3 = 30\text{ m/s}$$
- **Kết luận:** Hòn đá rơi mất $3\text{ s}$ và chạm đất với vận tốc $30\text{ m/s}$.

### Ví dụ 2 (Vận dụng)
Từ một vách đá cao $h = 20\text{ m}$ so với mặt biển, một người ném ngang một viên sỏi với vận tốc ban đầu $v_0 = 15\text{ m/s}$. Lấy $g = 10\text{ m/s}^2$ và bỏ qua lực cản không khí.  
a) Tính thời gian bay và tầm ném xa của viên sỏi.  
b) Tính độ lớn vận tốc của viên sỏi ngay trước khi chạm mặt nước và góc hợp bởi vectơ vận tốc lúc đó với phương ngang.

**Lời giải:**
- a) Thời gian viên sỏi bay cho đến khi chạm mặt nước (bằng thời gian rơi tự do từ độ cao $20\text{ m}$):
  $$t = \sqrt{\frac{2h}{g}} = \sqrt{\frac{2 \cdot 20}{10}} = \sqrt{4} = 2\text{ s}$$
- Tầm ném xa của viên sỏi:
  $$L = v_0 t = 15 \cdot 2 = 30\text{ m}$$
- b) Tại thời điểm chạm nước ($t = 2\text{ s}$), hai thành phần vận tốc là:
  $$v_x = v_0 = 15\text{ m/s} ; \quad v_y = gt = 10 \cdot 2 = 20\text{ m/s}$$
- Độ lớn vận tốc ngay trước khi chạm mặt nước:
  $$v = \sqrt{v_x^2 + v_y^2} = \sqrt{15^2 + 20^2} = \sqrt{625} = 25\text{ m/s}$$
- Góc $\beta$ hợp bởi vectơ vận tốc $\vec{v}$ và phương ngang thỏa mãn:
  $$\tan\beta = \frac{v_y}{v_x} = \frac{20}{15} = \frac{4}{3} \Rightarrow \beta \approx 53{,}1^\circ$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Bí quyết ghi điểm tuyệt đối phần Rơi tự do & Chuyển động ném:**
> - **Tính độc lập của chuyển động ném ngang:** Hai vật ở cùng độ cao $h$, một vật thả rơi tự do, một vật ném ngang với bất kì $v_0$ nào thì **chạm đất cùng một lúc** (khi bỏ qua sức cản không khí).
> - **Chú ý góc ném xiên:** Khi ném vật lên xiên góc $\alpha$, tại điểm cao nhất $v_y = 0$ nhưng **vận tốc không bằng $0$**, mà đạt cực tiểu $v_{\min} = v_0\cos\alpha$.
> - **Hai góc bù nhau ($\alpha_1 + \alpha_2 = 90^\circ$):** Ném với cùng $v_0$ từ mặt đất sẽ cho **cùng một tầm ném xa $L$**, trong đó $\alpha = 45^\circ$ cho tầm xa lớn nhất.

---
[⬅ Quay lại danh mục chương](./README.md)
