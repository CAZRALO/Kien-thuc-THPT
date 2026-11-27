# 📌 Chủ Đề: Các Phương Pháp Tính Nguyên Hàm

> **Chương trình:** Toán Học 12 (GDPT 2018)  
> **Chương IV: Nguyên Hàm và Tích Phân**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Hiểu bản chất và điều kiện áp dụng của phương pháp đổi biến số và phương pháp nguyên hàm từng phần.
- Nhận diện nhanh các biểu thức có cấu trúc hàm hợp $f(u(x)) \cdot u'(x)$ để chọn phép đặt ẩn phụ $t = u(x)$ phù hợp.
- Vận dụng thành thạo quy tắc ưu tiên đặt $u$ khi tính nguyên hàm từng phần cho tích hai hàm số khác loại.
- Rèn luyện kĩ năng biến đổi vi phân, xử lí tích phân bất định chính xác và kiểm tra lại kết quả bằng phép lấy đạo hàm.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Phương pháp đổi biến số
Nếu hàm số $u = u(x)$ có đạo hàm liên tục trên khoảng $K$ và hàm số $f(u)$ liên tục sao cho $f(u(x))$ xác định trên $K$, khi đó nếu $F(u)$ là một nguyên hàm của $f(u)$ thì:
$$\int f(u(x)) \cdot u'(x)\,dx = F(u(x)) + C$$

**Bản chất:** Ta chuyển bài toán tìm nguyên hàm theo biến $x$ phức tạp về bài toán tìm nguyên hàm đơn giản hơn theo biến mới $t = u(x)$ với vi phân $dt = u'(x)\,dx$. Sau khi tìm được nguyên hàm theo $t$, bắt buộc phải **trả lại biến $x$ ban đầu**.

### 2. Phương pháp nguyên hàm từng phần
Nếu hai hàm số $u = u(x)$ và $v = v(x)$ có đạo hàm liên tục trên khoảng $K$ thì từ quy tắc đạo hàm của tích $[u(x)v(x)]' = u'(x)v(x) + u(x)v'(x)$, ta suy ra công thức nguyên hàm từng phần:
$$\int u(x)v'(x)\,dx = u(x)v(x) - \int v(x)u'(x)\,dx$$

Viết gọn dưới dạng vi phân ($du = u'(x)\,dx$, $dv = v'(x)\,dx$):
$$\int u\,dv = u \cdot v - \int v\,du$$

**Nguyên tắc chọn $u$ và $dv$:** Chọn $u$ sao cho $du$ đơn giản hơn $u$, đồng thời chọn $dv$ sao cho dễ dàng tìm được nguyên hàm $v = \int dv$. Thứ tự ưu tiên đặt $u$ thường dùng là **"Nhất lô – Nhì đa – Tam lượng – Tứ mũ"**:
1. Hàm lôgarit ($\ln x$, $\log_a x$, $\ln(ax+b)$)
2. Hàm đa thức ($P(x)$)
3. Hàm lượng giác ($\sin x$, $\cos x$)
4. Hàm mũ ($e^x$, $a^x$)

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Phương Pháp | Công Thức Cốt Lõi | Dấu Hiệu Nhận Biết Thường Gặp |
|:---|:---|:---|
| **Đổi biến số** | $\int f(u(x))u'(x)\,dx = \left[\int f(t)\,dt\right]_{t = u(x)}$ | Xuất hiện biểu thức chứa căn, lũy thừa bậc cao, mẫu thức hoặc góc lượng giác có đạo hàm là phần còn lại |
| **Vi phân cơ bản** | $d(u(x)) = u'(x)\,dx$ | $x\,dx = \frac{1}{2}d(x^2+c)$; $\frac{dx}{x} = d(\ln\vert x\vert )$; $\cos x\,dx = d(\sin x)$; $e^x\,dx = d(e^x)$ |
| **Nguyên hàm từng phần** | $\int u\,dv = uv - \int v\,du$ | Tích 2 hàm khác loại: $\int P(x)\ln x\,dx$, $\int P(x)e^{ax}\,dx$, $\int P(x)\sin(ax)\,dx$ |
| **Công thức lặp (e và lượng giác)** | $\int e^{ax}\sin(bx)\,dx$, $\int e^{ax}\cos(bx)\,dx$ | Nguyên hàm từng phần 2 lần để đưa về phương trình ẩn là nguyên hàm $I$ ban đầu |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Tìm nguyên hàm I = ∫ f(x) dx"] --> B{"Có xuất hiện u'(x) đi kèm g(u(x))?"}
    B -- "Có" --> C["Phương pháp Đổi biến số"]
    C --> C1["Đặt t = u(x), tính dt = u'(x) dx"]
    C1 --> C2["Tính ∫ g(t) dt = G(t) + C"]
    C2 --> C3["Trả về biến x: G(u(x)) + C"]
    B -- "Không" --> D{"Là tích 2 hàm khác loại?"}
    D -- "Có" --> E["Phương pháp Nguyên hàm từng phần"]
    E --> E1["Chọn u theo thứ tự: Lô - Đa - Lượng - Mũ"]
    E1 --> E2["Tính du và chọn nguyên hàm v"]
    E2 --> E3["Áp dụng: I = u.v - ∫ v du"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="30" fill="#f8fafc" font-family="sans-serif" font-size="15" font-weight="bold" text-anchor="middle">THANG ƯU TIÊN ĐẶT u VÀ CHIẾN LƯỢC BIẾN ĐỔI</text>
  
  <!-- Left box: Substitution -->
  <rect x="24" y="52" width="236" height="204" rx="8" fill="#1e293b" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="142" y="76" fill="#38bdf8" font-family="sans-serif" font-size="13" font-weight="bold" text-anchor="middle">1. ĐỔI BIẾN SỐ: t = u(x)</text>
  <rect x="42" y="94" width="200" height="36" rx="6" fill="#0f172a" stroke="#334155"/>
  <text x="142" y="116" fill="#e2e8f0" font-family="monospace" font-size="12" text-anchor="middle">Căn thức √(u(x)) -&gt; t = √(u)</text>
  <rect x="42" y="140" width="200" height="36" rx="6" fill="#0f172a" stroke="#334155"/>
  <text x="142" y="162" fill="#e2e8f0" font-family="monospace" font-size="12" text-anchor="middle">Phân thức/Mũ -&gt; t = mẫu / mũ</text>
  <rect x="42" y="186" width="200" height="36" rx="6" fill="#0f172a" stroke="#334155"/>
  <text x="142" y="208" fill="#e2e8f0" font-family="monospace" font-size="12" text-anchor="middle">Chứa ln x, 1/x -&gt; t = ln x</text>
  <text x="142" y="242" fill="#22c55e" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">Nhớ trả kết quả về biến x!</text>

  <!-- Right box: Parts -->
  <rect x="280" y="52" width="236" height="204" rx="8" fill="#1e293b" stroke="#f59e0b" stroke-width="1.5"/>
  <text x="398" y="76" fill="#f59e0b" font-family="sans-serif" font-size="13" font-weight="bold" text-anchor="middle">2. TỪNG PHẦN: ∫ u dv = uv - ∫ v du</text>
  <rect x="304" y="94" width="188" height="30" rx="6" fill="#22c55e" fill-opacity="0.2" stroke="#22c55e"/>
  <text x="398" y="114" fill="#86efac" font-family="sans-serif" font-size="12" font-weight="bold" text-anchor="middle">Ưu tiên 1: Lôgarit (ln x)</text>
  <rect x="304" y="132" width="188" height="30" rx="6" fill="#38bdf8" fill-opacity="0.2" stroke="#38bdf8"/>
  <text x="398" y="152" fill="#7dd3fc" font-family="sans-serif" font-size="12" font-weight="bold" text-anchor="middle">Ưu tiên 2: Đa thức P(x)</text>
  <rect x="304" y="170" width="188" height="30" rx="6" fill="#f59e0b" fill-opacity="0.2" stroke="#f59e0b"/>
  <text x="398" y="190" fill="#fde68a" font-family="sans-serif" font-size="12" font-weight="bold" text-anchor="middle">Ưu tiên 3: Lượng giác</text>
  <rect x="304" y="208" width="188" height="30" rx="6" fill="#ef4444" fill-opacity="0.2" stroke="#ef4444"/>
  <text x="398" y="228" fill="#fca5a5" font-family="sans-serif" font-size="12" font-weight="bold" text-anchor="middle">Ưu tiên 4: Hàm mũ (e^x, a^x)</text>
</svg>
<br><em>Hình 1: Phân loại cách đặt ẩn phụ và thứ tự ưu tiên chọn $u$ trong nguyên hàm từng phần.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Tính nguyên hàm bằng phương pháp đổi biến số
- **Bước 1:** Đặt $t = u(x)$ (thường là biểu thức dưới dấu căn, trong lũy thừa bậc cao, dưới mẫu số hoặc trong $\sin, \cos, e^u$). Nếu có căn bậc $n$, nên đặt $t = \sqrt[n]{u(x)}$ để khử căn hoàn toàn.
- **Bước 2:** Lấy vi phân hai vế để biểu diễn $dx$ theo $dt$ (hoặc rút cụm $u'(x)\,dx = dt$).
- **Bước 3:** Biến đổi toàn bộ biểu thức dưới dấu tích phân sang biến $t$, tìm nguyên hàm theo $t$, rồi thay $t = u(x)$ để kết luận.

### Dạng 2: Tính nguyên hàm bằng phương pháp từng phần
- **Bước 1:** Xác định hai nhân tử $u$ và $dv$ theo thứ tự **"Nhất lô – Nhì đa – Tam lượng – Tứ mũ"**.
- **Bước 2:** Tính $du = u'(x)\,dx$ và chọn một nguyên hàm $v = \int dv$ (có thể cộng thêm hằng số $C_0$ thích hợp vào $v$ để rút gọn phân thức ở $\int v\,du$).
- **Bước 3:** Thay vào công thức $\int u\,dv = uv - \int v\,du$ và tính tiếp nguyên hàm $\int v\,du$. Nếu $P(x)$ có bậc $k$, cần thực hiện từng phần $k$ lần (hoặc dùng phương pháp múa cột).

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Tìm nguyên hàm $I = \int x\sqrt{x^2 + 1}\,dx$.

**Lời giải:**
- Đặt $t = \sqrt{x^2 + 1} \Rightarrow t^2 = x^2 + 1$.
- Lấy vi phân hai vế: $2t\,dt = 2x\,dx \Rightarrow x\,dx = t\,dt$.
- Khi đó:
  $$I = \int t \cdot t\,dt = \int t^2\,dt = \frac{t^3}{3} + C$$
- Trả về biến $x$:
  $$I = \frac{1}{3}(x^2 + 1)\sqrt{x^2 + 1} + C$$

### Ví dụ 2 (Vận dụng)
Tìm nguyên hàm $J = \int x\ln(x + 1)\,dx$ trên khoảng $(-1; +\infty)$.

**Lời giải:**
- Đặt:
  $$\begin{cases} u = \ln(x + 1) \\ dv = x\,dx \end{cases} \Rightarrow \begin{cases} du = \dfrac{1}{x + 1}\,dx \\ v = \dfrac{x^2 - 1}{2} \end{cases}$$
  *(Mẹo: Chọn $v = \frac{x^2 - 1}{2}$ thay vì $\frac{x^2}{2}$ vì $x^2 - 1 = (x - 1)(x + 1)$ giúp triệt tiêu mẫu số $x + 1$ ở tích phân sau).*
- Áp dụng công thức nguyên hàm từng phần:
  $$J = \frac{x^2 - 1}{2}\ln(x + 1) - \int \frac{x^2 - 1}{2} \cdot \frac{1}{x + 1}\,dx$$
  $$= \frac{x^2 - 1}{2}\ln(x + 1) - \frac{1}{2}\int (x - 1)\,dx$$
  $$= \frac{x^2 - 1}{2}\ln(x + 1) - \frac{1}{2}\left(\frac{x^2}{2} - x\right) + C$$
  $$= \frac{x^2 - 1}{2}\ln(x + 1) - \frac{x^2}{4} + \frac{x}{2} + C$$

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo giải nhanh và các lỗi sai thường gặp:**
> - **Mẹo kiểm tra ngược:** Khi làm trắc nghiệm tìm nguyên hàm $\int f(x)\,dx$, có thể lấy đạo hàm các đáp án $F'(x)$ tại một giá trị $x_0$ bất kì trong tập xác định và đối chiếu với $f(x_0)$.
> - **Lỗi sai kinh điển 1:** Quên đổi vi phân $dx$ sang $dt$ hoặc quên trả kết quả từ biến $t$ về lại biến $x$.
> - **Lỗi sai kinh điển 2:** Đặt nhầm $u$ khi gặp $\int x^n \ln x\,dx$: phải đặt $u = \ln x$, tuyệt đối không đặt $u = x^n$.
> - **Mẹo múa cột:** Với dạng $\int P(x)e^{ax}\,dx$ hoặc $\int P(x)\sin(ax)\,dx$, kẻ 2 cột (cột trái đạo hàm $P(x)$ liên tiếp đến $0$, cột phải lấy nguyên hàm liên tiếp) rồi nhân chéo đan dấu $(+, -, +, -)$ để ra đáp án trong 15 giây.

---
[⬅ Quay lại danh mục chương](./README.md)
