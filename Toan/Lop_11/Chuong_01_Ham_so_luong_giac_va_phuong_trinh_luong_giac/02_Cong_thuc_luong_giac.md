# 📌 Chủ Đề: Công Thức Lượng Giác

> **Chương trình:** Toán Học 11 (GDPT 2018)  
> **Chương I: Hàm Số Lượng Giác và Phương Trình Lượng Giác**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Ghi nhớ và vận dụng chính xác các công thức cộng, công thức góc nhân đôi và công thức hạ bậc.
- Sử dụng thành thạo công thức biến đổi tích thành tổng và tổng thành tích để rút gọn biểu thức lượng giác.
- Tính được giá trị lượng giác của các góc không đặc biệt (như $15^\circ, 75^\circ, \frac{\pi}{12}, \frac{5\pi}{12}$) thông qua các góc đặc biệt.
- Chứng minh được các đẳng thức lượng giác cơ bản và giải quyết bài toán liên quan đến biến đổi biểu thức.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Bản chất hình thành hệ thống công thức lượng giác
- Từ công thức gốc $\cos(a - b) = \cos a\cos b + \sin a\sin b$, thay $b$ bởi $-b$, $\frac{\pi}{2} - b$ hoặc cho $a = b$, ta suy ra toàn bộ hệ thống **công thức cộng**, **công thức góc nhân đôi** và **công thức hạ bậc**.
- Khi cộng hoặc trừ từng vế các cặp công thức $\cos(a \pm b)$ và $\sin(a \pm b)$, ta thu được **công thức biến đổi tích thành tổng** và chiều ngược lại là **công thức biến đổi tổng thành tích**.

### 2. Vai trò của từng nhóm công thức trong giải toán
| Nhóm công thức | Tác dụng chính | Dấu hiệu nhận biết khi làm bài |
| :--- | :--- | :--- |
| **Công thức cộng** | Tách góc tổng/hiệu thành góc đơn | Xuất hiện $\sin(a \pm b), \cos(a \pm b), \tan(a \pm b)$ |
| **Công thức nhân đôi & hạ bậc** | Giảm bậc lũy thừa hoặc đổi cung $2a \leftrightarrow a$ | Có $\sin 2a, \cos 2a$ hoặc $\sin^2 a, \cos^2 a$ |
| **Tích thành tổng** | Phá tích các hàm $\sin, \cos$ khác cung | Xuất hiện tích $\sin a \cos b, \cos a \cos b, \sin a \sin b$ |
| **Tổng thành tích** | Tạo nhân tử chung để rút gọn hoặc giải phương trình | Tổng/hiệu dạng $\sin A \pm \sin B$, $\cos A \pm \cos B$ |

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

### 1. Công thức cộng
$$\cos(a - b) = \cos a\cos b + \sin a\sin b \qquad\qquad \cos(a + b) = \cos a\cos b - \sin a\sin b$$
$$\sin(a - b) = \sin a\cos b - \cos a\sin b \qquad\qquad \sin(a + b) = \sin a\cos b + \cos a\sin b$$
$$\tan(a - b) = \frac{\tan a - \tan b}{1 + \tan a\tan b}, \qquad\qquad \tan(a + b) = \frac{\tan a + \tan b}{1 - \tan a\tan b} \quad (\text{khi các biểu thức có nghĩa})$$

### 2. Công thức góc nhân đôi và công thức hạ bậc
$$\sin 2a = 2\sin a\cos a, \qquad \cos 2a = \cos^2 a - \sin^2 a = 2\cos^2 a - 1 = 1 - 2\sin^2 a, \qquad \tan 2a = \frac{2\tan a}{1 - \tan^2 a}$$
$$\sin^2 a = \frac{1 - \cos 2a}{2}, \qquad\qquad \cos^2 a = \frac{1 + \cos 2a}{2}, \qquad\qquad \tan^2 a = \frac{1 - \cos 2a}{1 + \cos 2a}$$

### 3. Công thức biến đổi tích thành tổng
$$\cos a\cos b = \frac{1}{2}\big[\cos(a - b) + \cos(a + b)\big]$$
$$\sin a\sin b = \frac{1}{2}\big[\cos(a - b) - \cos(a + b)\big]$$
$$\sin a\cos b = \frac{1}{2}\big[\sin(a - b) + \sin(a + b)\big]$$

### 4. Công thức biến đổi tổng thành tích
$$\cos u + \cos v = 2\cos\frac{u + v}{2}\cos\frac{u - v}{2}, \qquad\qquad \cos u - \cos v = -2\sin\frac{u + v}{2}\sin\frac{u - v}{2}$$
$$\sin u + \sin v = 2\sin\frac{u + v}{2}\cos\frac{u - v}{2}, \qquad\qquad \sin u - \sin v = 2\cos\frac{u + v}{2}\sin\frac{u - v}{2}$$

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart LR
    A["Công thức cộng: sin(a+-b), cos(a+-b)"] --> B["Cho b = a: Góc nhân đôi"]
    B --> C["Cô lập bình phương: Hạ bậc"]
    A --> D["Cộng hoặc trừ theo vế: Tích thành tổng"]
    D --> E["Đặt u = a+b, v = a-b: Tổng thành tích"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="25" fill="#f8fafc" font-size="14" font-weight="bold" text-anchor="middle" font-family="Arial, sans-serif">LIÊN HỆ BIẾN ĐỔI CÁC NHÓM CÔNG THỨC LƯỢNG GIÁC</text>
  <!-- Box 1: Cong thuc cong -->
  <rect x="25" y="50" width="215" height="68" rx="8" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/>
  <text x="132" y="72" fill="#38bdf8" font-size="13" font-weight="bold" text-anchor="middle" font-family="Arial">1. Công thức cộng</text>
  <text x="132" y="92" fill="#e2e8f0" font-size="11" text-anchor="middle" font-family="Arial">cos(a+b) = cos a cos b - sin a sin b</text>
  <text x="132" y="108" fill="#e2e8f0" font-size="11" text-anchor="middle" font-family="Arial">sin(a+b) = sin a cos b + cos a sin b</text>
  <!-- Arrow 1 -> 2 -->
  <line x1="240" y1="84" x2="295" y2="84" stroke="#22c55e" stroke-width="2"/>
  <polygon points="295,84 287,80 287,88" fill="#22c55e"/>
  <text x="267" y="76" fill="#22c55e" font-size="10" text-anchor="middle" font-family="Arial">a = b</text>
  <!-- Box 2: Nhan doi -->
  <rect x="300" y="50" width="215" height="68" rx="8" fill="#1e293b" stroke="#22c55e" stroke-width="2"/>
  <text x="407" y="72" fill="#22c55e" font-size="13" font-weight="bold" text-anchor="middle" font-family="Arial">2. Góc nhân đôi</text>
  <text x="407" y="92" fill="#e2e8f0" font-size="11" text-anchor="middle" font-family="Arial">sin 2a = 2 sin a cos a</text>
  <text x="407" y="108" fill="#e2e8f0" font-size="11" text-anchor="middle" font-family="Arial">cos 2a = cos²a - sin²a</text>
  <!-- Arrow 2 -> 3 -->
  <line x1="407" y1="118" x2="407" y2="162" stroke="#f59e0b" stroke-width="2"/>
  <polygon points="407,162 403,154 411,154" fill="#f59e0b"/>
  <text x="442" y="144" fill="#f59e0b" font-size="10" text-anchor="middle" font-family="Arial">Cô lập bậc 2</text>
  <!-- Box 3: Ha bac -->
  <rect x="300" y="166" width="215" height="72" rx="8" fill="#1e293b" stroke="#f59e0b" stroke-width="2"/>
  <text x="407" y="188" fill="#f59e0b" font-size="13" font-weight="bold" text-anchor="middle" font-family="Arial">3. Công thức hạ bậc</text>
  <text x="407" y="208" fill="#e2e8f0" font-size="11" text-anchor="middle" font-family="Arial">sin²a = (1 - cos 2a) / 2</text>
  <text x="407" y="226" fill="#e2e8f0" font-size="11" text-anchor="middle" font-family="Arial">cos²a = (1 + cos 2a) / 2</text>
  <!-- Arrow 1 -> 4 -->
  <line x1="132" y1="118" x2="132" y2="162" stroke="#ef4444" stroke-width="2"/>
  <polygon points="132,162 128,154 136,154" fill="#ef4444"/>
  <text x="172" y="144" fill="#ef4444" font-size="10" text-anchor="middle" font-family="Arial">Cộng / trừ vế</text>
  <!-- Box 4: Tich <-> Tong -->
  <rect x="25" y="166" width="215" height="72" rx="8" fill="#1e293b" stroke="#ef4444" stroke-width="2"/>
  <text x="132" y="188" fill="#ef4444" font-size="13" font-weight="bold" text-anchor="middle" font-family="Arial">4. Tích &lt;-&gt; Tổng</text>
  <text x="132" y="208" fill="#e2e8f0" font-size="11" text-anchor="middle" font-family="Arial">2 cos a cos b = cos(a-b) + cos(a+b)</text>
  <text x="132" y="226" fill="#e2e8f0" font-size="11" text-anchor="middle" font-family="Arial">sin u + sin v = 2 sin((u+v)/2) cos((u-v)/2)</text>
  <!-- Footer note -->
  <text x="270" y="264" fill="#94a3b8" font-size="11" text-anchor="middle" font-family="Arial">Mọi công thức nhân đôi, hạ bậc, tích - tổng đều suy trực tiếp từ công thức cộng</text>
</svg>
<br><em>Hình 2.1: Sơ đồ suy dẫn logic giữa 4 nhóm công thức lượng giác trọng tâm.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

- **Dạng 1: Tính giá trị lượng giác của góc không đặc biệt hoặc góc nhân đôi**
  - **Bước 1:** Phân tích góc cần tính thành tổng/hiệu các góc đặc biệt ($30^\circ, 45^\circ, 60^\circ$ hay $\frac{\pi}{6}, \frac{\pi}{4}, \frac{\pi}{3}$) hoặc góc gấp đôi $2a$.
  - **Bước 2:** Áp dụng công thức cộng hoặc công thức góc nhân đôi tương ứng và thay số chính xác.

- **Dạng 2: Rút gọn biểu thức chứa bậc hai hoặc tích các hàm lượng giác**
  - **Bước 1:** Nếu gặp $\sin^2 a, \cos^2 a$, dùng công thức hạ bậc để đưa về bậc 1 của $\cos 2a$.
  - **Bước 2:** Nếu gặp tích $\sin a\cos b, \cos a\cos b, \sin a\sin b$, dùng công thức tích thành tổng (hoặc $\sin a\cos a = \frac{1}{2}\sin 2a$).

- **Dạng 3: Rút gọn tổng/hiệu 3 số hạng lượng giác dạng $\sin x + \sin 3x + \sin 5x$**
  - **Bước 1:** Ghép hai số hạng có tổng (hoặc hiệu) cung gấp đôi cung của số hạng ở giữa (ví dụ ghép $x$ với $5x$ vì $\frac{x+5x}{2} = 3x$).
  - **Bước 2:** Áp dụng công thức tổng thành tích cho cặp vừa ghép rồi đặt nhân tử chung.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Không dùng máy tính cầm tay, hãy tính giá trị đúng của $\cos 15^\circ$ và $\sin \frac{7\pi}{12}$.

**Lời giải:**
- Ta viết $15^\circ = 45^\circ - 30^\circ$. Áp dụng công thức cộng $\cos(a-b)$:
  $$\cos 15^\circ = \cos(45^\circ - 30^\circ) = \cos 45^\circ\cos 30^\circ + \sin 45^\circ\sin 30^\circ = \frac{\sqrt{2}}{2}\cdot\frac{\sqrt{3}}{2} + \frac{\sqrt{2}}{2}\cdot\frac{1}{2} = \frac{\sqrt{6} + \sqrt{2}}{4}.$$
- Ta viết $\frac{7\pi}{12} = \frac{\pi}{3} + \frac{\pi}{4}$. Áp dụng công thức cộng $\sin(a+b)$:
  $$\sin \frac{7\pi}{12} = \sin\left(\frac{\pi}{3} + \frac{\pi}{4}\right) = \sin\frac{\pi}{3}\cos\frac{\pi}{4} + \cos\frac{\pi}{3}\sin\frac{\pi}{4} = \frac{\sqrt{3}}{2}\cdot\frac{\sqrt{2}}{2} + \frac{1}{2}\cdot\frac{\sqrt{2}}{2} = \frac{\sqrt{6} + \sqrt{2}}{4}.$$

### Ví dụ 2 (Vận dụng)
Rút gọn biểu thức $A = \frac{\sin x + \sin 3x + \sin 5x}{\cos x + \cos 3x + \cos 5x}$ (giả sử biểu thức có nghĩa) và tính giá trị của $A$ tại $x = \frac{\pi}{12}$.

**Lời giải:**
- Nhóm cặp $(x, 5x)$ ở cả tử và mẫu vì $\frac{5x + x}{2} = 3x$:
  - Tử thức: $(\sin 5x + \sin x) + \sin 3x = 2\sin 3x\cos 2x + \sin 3x = \sin 3x(2\cos 2x + 1)$.
  - Mẫu thức: $(\cos 5x + \cos x) + \cos 3x = 2\cos 3x\cos 2x + \cos 3x = \cos 3x(2\cos 2x + 1)$.
- Với điều kiện $2\cos 2x + 1 \neq 0$ và $\cos 3x \neq 0$, ta rút gọn được:
  $$A = \frac{\sin 3x(2\cos 2x + 1)}{\cos 3x(2\cos 2x + 1)} = \frac{\sin 3x}{\cos 3x} = \tan 3x.$$
- Tại $x = \frac{\pi}{12}$, kiểm tra điều kiện: $\cos\frac{\pi}{4} = \frac{\sqrt{2}}{2} \neq 0$ và $2\cos\frac{\pi}{6} + 1 = \sqrt{3} + 1 \neq 0$. Khi đó:
  $$A = \tan\left(3 \cdot \frac{\pi}{12}\right) = \tan\frac{\pi}{4} = 1.$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Thần chú thuộc lòng công thức trong 10 giây:**
> - **Công thức cộng:** *"Sin thì sin cos cos sin; Cos thì cos cos sin sin dấu trừ"* (với $\cos(a+b)$).
> - **Tổng thành tích:** *"Cos cộng cos bằng 2 cos cos; Cos trừ cos bằng trừ 2 sin sin; Sin cộng sin bằng 2 sin cos; Sin trừ sin bằng 2 cos sin"*.
> - **Lỗi hay mắc:** Quên dấu **trừ** phía trước trong $\cos u - \cos v = -2\sin\frac{u+v}{2}\sin\frac{u-v}{2}$ và trong $\sin a\sin b = \frac{1}{2}[\cos(a-b) - \cos(a+b)]$.

---
[⬅ Quay lại danh mục chương](./README.md)
