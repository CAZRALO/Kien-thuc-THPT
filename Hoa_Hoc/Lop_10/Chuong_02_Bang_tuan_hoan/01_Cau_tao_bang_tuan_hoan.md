# 📌 Chủ Đề: Ô Nguyên Tố, Chu Kì, Nhóm A, Nhóm B

> **Chương trình:** Hóa Học 10 (GDPT 2018)  
> **Chương II: Bảng Tuần Hoàn Các Nguyên Tố Hóa Học**  
> **Mức độ:** Nhận biết - Thông hiểu - Vận dụng

---

## 🎯 Mục Tiêu Bài Học
- Nêu được ba nguyên tắc sắp xếp các nguyên tố trong bảng tuần hoàn hiện đại.
- Mô tả được cấu tạo bảng tuần hoàn gồm **ô nguyên tố**, **chu kì** và **nhóm nguyên tố** (nhóm A, nhóm B).
- Phân biệt được nguyên tố $s, p, d, f$ dựa vào cấu hình electron nguyên tử.
- Xác định được vị trí (ô, chu kì, nhóm) của một nguyên tố từ số hiệu nguyên tử $Z$ hoặc cấu hình electron và ngược lại.

---

## 📖 I. Lý Thuyết Trọng Tâm

### 1. Nguyên tắc sắp xếp bảng tuần hoàn
Các nguyên tố hoá học được sắp xếp dựa trên 3 nguyên tắc:
1. Theo chiều tăng dần của **điện tích hạt nhân** nguyên tử ($Z$).
2. Các nguyên tố có **cùng số lớp electron** trong nguyên tử được xếp thành một hàng (**chu kì**).
3. Các nguyên tố có **cùng số electron hoá trị** (tính chất hoá học tương tự nhau) được xếp thành một cột (**nhóm**).

### 2. Ô nguyên tố và chu kì
- **Ô nguyên tố:** Mỗi nguyên tố chiếm một ô, ghi các thông tin cơ bản: số hiệu nguyên tử ($Z$), kí hiệu hoá học, tên nguyên tố và nguyên tử khối trung bình (ví dụ: Sodium, $\text{Na}$, $Z=11$, $A_r \approx 22{,}99$).
- **Chu kì:** Là dãy các nguyên tố mà nguyên tử của chúng có **cùng số lớp electron**, xếp theo chiều tăng $Z$. Bảng tuần hoàn có **7 chu kì**:

| Phân loại | Chu kì | Số nguyên tố | Đặc điểm cấu hình lớp ngoài |
| :--- | :---: | :---: | :--- |
| **Chu kì nhỏ** | 1 | 2 | Chỉ điền vào phân lớp $1s$ |
| **Chu kì nhỏ** | 2, 3 | 8 (mỗi chu kì) | Chỉ gồm nguyên tố $s$ và $p$ |
| **Chu kì lớn** | 4, 5 | 18 (mỗi chu kì) | Gồm nguyên tố $s, p$ và $d$ |
| **Chu kì lớn** | 6, 7 | 32 (mỗi chu kì) | Gồm nguyên tố $s, p, d$ và $f$ |

### 3. Nhóm nguyên tố (Nhóm A và Nhóm B)
Bảng tuần hoàn gồm **18 cột** chia thành **8 nhóm A** (IA đến VIIIA) và **8 nhóm B** (IB đến VIIIB, riêng VIIIB gồm 3 cột):

| Tiêu chí | Nhóm A (8 nhóm: IA $\rightarrow$ VIIIA) | Nhóm B (8 nhóm: IB $\rightarrow$ VIIIB) |
| :--- | :--- | :--- |
| **Khối nguyên tố** | Nguyên tố $s$ và nguyên tố $p$ | Nguyên tố $d$ và nguyên tố $f$ |
| **Electron hoá trị** | Electron lớp ngoài cùng ($ns^a np^b$) | $ns$ và $(n-1)d$ (chưa bão hoà) |
| **Vị trí chu kì** | Xuất hiện ở cả chu kì nhỏ và lớn | Chỉ xuất hiện từ chu kì 4 trở đi |

---

## 🔢 II. Hệ Thống Công Thức Cần Nhớ

| Đại lượng xác định | Công thức / Quy tắc liên hệ | Điều kiện áp dụng & Lưu ý |
| :--- | :--- | :--- |
| **Số thứ tự ô** | $\text{STT ô} = Z = p = e$ | Nguyên tử trung hoà điện |
| **Số thứ tự chu kì** | $\text{STT chu kì} = n$ (số lớp electron) | Mọi nguyên tố ($1 \le n \le 7$) |
| **Số thứ tự nhóm A** | $\text{STT nhóm A} = \text{số } e \text{ lớp ngoài cùng}$ | Trừ Helium ($\text{He}$: $1s^2$) thuộc nhóm **VIIIA** |
| **Số thứ tự nhóm B** | $\text{Cấu hình: } (n-1)d^a ns^b \quad (a \in [1,10], b \in [1,2])$ | Xét tổng $S = a + b$: |
| $\hookrightarrow$ Khi $S < 8$ | $\text{STT nhóm B} = a + b$ | Nhóm IIIB $\rightarrow$ VIIB |
| $\hookrightarrow$ Khi $S \in \{8, 9, 10\}$ | $\text{Thuộc nhóm VIIIB}$ | 3 cột của nhóm VIIIB |
| $\hookrightarrow$ Khi $S > 10$ | $\text{STT nhóm B} = (a + b) - 10 = b$ | Nhóm IB ($b=1$) hoặc IIB ($b=2$) |

---

## 📊 III. Sơ Đồ Tư Duy & Hình Biểu Diễn Trực Quan

```mermaid
flowchart TD
    A["Cấu Tạo Bảng Tuần Hoàn"] --> B["Ô Nguyên Tố: STT = Z"]
    A --> C["Chu Kì: 7 hàng"]
    A --> D["Nhóm Nguyên Tố: 18 cột"]
    C --> C1["Chu kì nhỏ 1, 2, 3"]
    C --> C2["Chu kì lớn 4, 5, 6, 7"]
    D --> D1["Nhóm A: nguyên tố s, p"]
    D --> D2["Nhóm B: nguyên tố d, f"]
    D1 --> E1["STT nhóm A = e lớp ngoài cùng"]
    D2 --> E2["Xét tổng e phân lớp n-1 d và ns"]
```

<div align="center">
<svg width="540" height="280" viewBox="0 0 540 280" xmlns="http://www.w3.org/2000/svg">
  <rect width="540" height="280" rx="12" fill="#0f172a" stroke="#334155" stroke-width="2"/>
  <text x="270" y="26" fill="#f8fafc" font-size="14" font-weight="bold" text-anchor="middle" font-family="sans-serif">SƠ ĐỒ CÁC KHỐI NGUYÊN TỐ &amp; Ô NGUYÊN TỐ</text>
  <!-- Periodic table schematic -->
  <rect x="28" y="48" width="44" height="140" rx="4" fill="#1e3a8a" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="50" y="122" fill="#38bdf8" font-size="13" font-weight="bold" text-anchor="middle" font-family="sans-serif">Khối s</text>
  <text x="50" y="140" fill="#cbd5e1" font-size="10" text-anchor="middle" font-family="sans-serif">IA - IIA</text>
  <rect x="76" y="108" width="160" height="80" rx="4" fill="#14532d" stroke="#22c55e" stroke-width="1.5"/>
  <text x="156" y="146" fill="#22c55e" font-size="13" font-weight="bold" text-anchor="middle" font-family="sans-serif">Khối d (Nhóm B)</text>
  <text x="156" y="164" fill="#cbd5e1" font-size="10" text-anchor="middle" font-family="sans-serif">IIIB - VIIIB - IB - IIB</text>
  <rect x="240" y="48" width="110" height="140" rx="4" fill="#78350f" stroke="#f59e0b" stroke-width="1.5"/>
  <text x="295" y="114" fill="#f59e0b" font-size="13" font-weight="bold" text-anchor="middle" font-family="sans-serif">Khối p</text>
  <text x="295" y="132" fill="#cbd5e1" font-size="10" text-anchor="middle" font-family="sans-serif">IIIA - VIIIA</text>
  <rect x="76" y="202" width="274" height="44" rx="4" fill="#7f1d1d" stroke="#ef4444" stroke-width="1.5"/>
  <text x="213" y="228" fill="#ef4444" font-size="12" font-weight="bold" text-anchor="middle" font-family="sans-serif">Khối f (Lanthanide &amp; Actinide - chu kì 6, 7)</text>
  <!-- Element Cell example -->
  <rect x="378" y="54" width="136" height="162" rx="8" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/>
  <text x="392" y="78" fill="#38bdf8" font-size="16" font-weight="bold" font-family="sans-serif">11</text>
  <text x="500" y="78" fill="#f59e0b" font-size="12" text-anchor="end" font-family="sans-serif">0,93</text>
  <text x="446" y="128" fill="#f8fafc" font-size="34" font-weight="bold" text-anchor="middle" font-family="sans-serif">Na</text>
  <text x="446" y="154" fill="#22c55e" font-size="14" font-weight="bold" text-anchor="middle" font-family="sans-serif">Sodium</text>
  <text x="446" y="178" fill="#cbd5e1" font-size="12" text-anchor="middle" font-family="sans-serif">[Ne] 3s1</text>
  <text x="446" y="200" fill="#94a3b8" font-size="12" text-anchor="middle" font-family="sans-serif">Ar = 22,99</text>
  <text x="446" y="236" fill="#cbd5e1" font-size="11" text-anchor="middle" font-family="sans-serif">Mẫu ô nguyên tố (Z = 11)</text>
</svg>
<br><em>Hình 1: Phân bố các khối nguyên tố s, p, d, f và cấu trúc một ô nguyên tố điển hình.</em>
</div>

---

## 💡 IV. Các Dạng Bài Tập & Phương Pháp Giải

### Dạng 1: Xác định vị trí nguyên tố từ số hiệu nguyên tử $Z$ (hoặc cấu hình electron)
- **Phương pháp:**
  1. Viết cấu hình electron đầy đủ của nguyên tử theo thứ tự mức năng lượng rồi sắp xếp lại theo từng lớp.
  2. Suy ra **STT ô** $= Z$; **STT chu kì** $=$ số lớp electron.
  3. Dựa vào electron cuối cùng điền vào phân lớp nào để phân loại nguyên tố $s, p$ (nhóm A) hay $d, f$ (nhóm B) và tính số electron hoá trị để kết luận STT nhóm.

### Dạng 2: Tìm hai nguyên tố dựa vào vị trí liên tiếp trong bảng tuần hoàn
- **Phương pháp:**
  - Nếu $X$ và $Y$ đứng kế tiếp nhau trong cùng một chu kì ($Z_X < Z_Y$): $Z_Y - Z_X = 1$.
  - Nếu $X$ và $Y$ đứng kế tiếp nhau trong cùng một nhóm A ở hai chu kì liên tiếp: độ chênh lệch $\Delta Z = Z_Y - Z_X$ thường nhận các giá trị $8$ (giữa chu kì 2–3 hoặc 3–4 với IA, IIA), $18$ (từ chu kì 3–4 với IIIA–VIIIA trở đi) hoặc $2$ (H và Li). Kết hợp dữ kiện tổng số proton ($Z_X + Z_Y$) để lập hệ phương trình giải $Z_X, Z_Y$.

---

## 📝 V. Ví Dụ Minh Họa Có Lời Giải Chi Tiết

### Ví dụ 1 (Nhận biết – Thông hiểu)
Xác định vị trí (ô, chu kì, nhóm) trong bảng tuần hoàn của hai nguyên tố Calcium ($\text{Ca}$, $Z = 20$) và Iron ($\text{Fe}$, $Z = 26$).

**Lời giải:**
- **Với Calcium ($Z = 20$):**
  - Cấu hình electron: $1s^2 2s^2 2p^6 3s^2 3p^6 4s^2$ hay $[\text{Ar}]\,4s^2$.
  - Số hiệu nguyên tử $Z = 20 \Rightarrow$ **ô thứ 20**.
  - Có 4 lớp electron $\Rightarrow$ **chu kì 4**.
  - Electron cuối điền vào phân lớp $4s$ (nguyên tố $s$) $\Rightarrow$ thuộc nhóm A, có 2 electron lớp ngoài cùng $\Rightarrow$ **nhóm IIA**.
- **Với Iron ($Z = 26$):**
  - Cấu hình electron: $1s^2 2s^2 2p^6 3s^2 3p^6 3d^6 4s^2$ hay $[\text{Ar}]\,3d^6 4s^2$.
  - Số hiệu nguyên tử $Z = 26 \Rightarrow$ **ô thứ 26**.
  - Có 4 lớp electron $\Rightarrow$ **chu kì 4**.
  - Electron cuối điền vào phân lớp $3d$ chưa bão hoà (nguyên tố $d$) $\Rightarrow$ thuộc nhóm B. Tổng số electron hoá trị là $6 + 2 = 8 \Rightarrow$ **nhóm VIIIB**.

### Ví dụ 2 (Vận dụng)
Hai nguyên tố $X$ và $Y$ đứng kế tiếp nhau trong cùng một chu kì nhỏ và có tổng số hạt proton trong hai hạt nhân là $27$ ($Z_X < Z_Y$). Xác định hai nguyên tố $X, Y$ và vị trí của chúng trong bảng tuần hoàn.

**Lời giải:**
- Vì $X$ và $Y$ đứng kế tiếp nhau trong một chu kì ($Z_X < Z_Y$) nên: $Z_Y - Z_X = 1$.
- Theo đề bài, tổng số proton của hai nguyên tử là: $Z_X + Z_Y = 27$.
- Cộng vế theo vế hai phương trình:
  $$2Z_Y = 28 \Rightarrow Z_Y = 14 \Rightarrow Z_X = 13$$
- **$X$ ($Z = 13$):** Cấu hình electron $1s^2 2s^2 2p^6 3s^2 3p^1 \Rightarrow X$ là Aluminium ($\text{Al}$), ở **ô 13, chu kì 3, nhóm IIIA**.
- **$Y$ ($Z = 14$):** Cấu hình electron $1s^2 2s^2 2p^6 3s^2 3p^2 \Rightarrow Y$ là Silicon ($\text{Si}$), ở **ô 14, chu kì 3, nhóm IVA**.

---

## ⚡ VI. Tóm Tắt Ghi Nhớ Nhanh (Cheat Sheet)

> [!TIP]
> **Mẹo ghi nhớ nhanh & Tránh bẫy trắc nghiệm:**
> - **Bẫy Helium ($\text{He}$):** Có $2e$ lớp ngoài cùng ($1s^2$) nhưng thuộc nhóm **VIIIA** (khí hiếm), không phải IIA.
> - **Bẫy nhóm B:** Luôn viết $3d^a 4s^b$ sau khi điền theo mức năng lượng ($4s$ trước $3d$). Nếu $a + b \in \{8, 9, 10\}$ thì đều xếp vào **nhóm VIIIB**; nếu $a + b = 11$ (ví dụ $\text{Cu}$: $3d^{10}4s^1$) thì thuộc nhóm **IB**; nếu $a + b = 12$ (ví dụ $\text{Zn}$: $3d^{10}4s^2$) thì thuộc nhóm **IIB**.
> - Chu kì 1, 2, 3 chỉ có nguyên tố nhóm A; **chu kì 4 trở đi mới có nhóm B**.

---
[⬅ Quay lại danh mục chương](./README.md)
