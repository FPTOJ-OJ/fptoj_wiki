---
title: 'NTT và nhân đa thức modulo'
description: 'Biểu diễn đa thức bằng dãy hệ số, dùng biến đổi số học cho phép tích chập và kiểm tra điều kiện của môđun.'
---

# Bài 65: NTT và nhân đa thức modulo

> **Tác giả:** FPTOJ Team<br>
> **Nội dung tham khảo từ:** CP-Algorithms, VNOI Wiki

## 1. Bài Toán Nhân Đa Thức

### 1.1 Phát biểu

Cho hai đa thức $A(x) = a_0 + a_1 x + \cdots + a_n x^n$ và $B(x) = b_0 + b_1 x + \cdots + b_m x^m$. Tính tích $C(x) = A(x) \cdot B(x)$.

### 1.2 Cách thường: $O(nm)$

Nhân trực tiếp → quá chậm khi $n, m \sim 10^5$.

### 1.3 Cách nhanh: FFT / NTT $O(n \log n)$

Sử dụng biến đổi Fourier nhanh (FFT) hoặc biến đổi số nguyên tố (NTT) để nhân đa thức trong $O(n \log n)$.

### 1.4 Ví dụ làm tay: $(1 + 2x)(3 + 4x)$

Nhân trực tiếp: $3 + 4x + 6x + 8x^2 = 3 + 10x + 8x^2$. Ý tưởng FFT/NTT: thay vì nhân hệ số, ta **đánh giá** 2 đa thức tại cùng $n = 4$ điểm, nhân từng cặp giá trị (4 phép nhân), rồi **nội suy** ngược ra hệ số. Đánh giá + nội suy naive tốn $O(n^2)$, nhưng chọn điểm đặc biệt (căn đơn vị / căn nguyên thủy) thì đệ quy chia đôi được → $O(n \log n)$. Phần còn lại của bài là chi tiết "điểm đặc biệt" và code.

---

## 2. FFT (Fast Fourier Transform) - Tổng quan

### 2.1 Ý tưởng

1. Chuyển đa thức từ **không gian hệ số** sang **không gian giá trị** (tại các căn đơn vị bậc $N$) trong $O(n \log n)$ bằng phép biến đổi thuận (DFT).
2. Nhân từng cặp giá trị tương ứng $C(\omega_k) = A(\omega_k) \cdot B(\omega_k)$ trong $O(n)$.
3. Chuyển ngược lại về hệ số trong $O(n \log n)$ bằng phép biến đổi nghịch đảo (IDFT).

Vì sao chọn **căn đơn vị phức** $\omega_n = e^{2\pi i / n}$? Vì chúng tạo thành cấu trúc đối xứng trên đường tròn đơn vị ($\omega_n^{k + n/2} = -\omega_n^k$), giúp gộp các số mũ chẵn và lẻ của đa thức để chia đôi bài toán từ cỡ $n$ xuống $n/2$ (Cooley-Tukey butterfly), giảm độ phức tạp từ $O(n^2)$ xuống $O(n \log n)$.

### 2.2 Cài đặt FFT số phức (nhân đa thức không modulo)

=== "C++"

    ```cpp
    #include <bits/stdc++.h>
    using namespace std;

    using cd = complex<double>;
    const double PI = acos(-1.0);

    void fft(vector<cd>& a, bool invert) {
        int n = (int)a.size();
        for (int i = 1, j = 0; i < n; i++) {
            int bit = n >> 1;
            for (; j & bit; bit >>= 1) j ^= bit;
            j ^= bit;
            if (i < j) swap(a[i], a[j]);
        }
        for (int len = 2; len <= n; len <<= 1) {
            double ang = 2 * PI / len * (invert ? -1 : 1);
            cd wlen(cos(ang), sin(ang));
            for (int i = 0; i < n; i += len) {
                cd w(1);
                for (int j = 0; j < len / 2; j++) {
                    cd u = a[i + j], v = a[i + j + len / 2] * w;
                    a[i + j] = u + v;
                    a[i + j + len / 2] = u - v;
                    w *= wlen;
                }
            }
        }
        if (invert) {
            for (cd& x : a) x /= n;
        }
    }

    vector<long long> multiplyFFT(const vector<int>& a, const vector<int>& b) {
        vector<cd> fa(a.begin(), a.end()), fb(b.begin(), b.end());
        int n = 1;
        while (n < (int)(a.size() + b.size())) n <<= 1;
        fa.resize(n);
        fb.resize(n);

        fft(fa, false);
        fft(fb, false);
        for (int i = 0; i < n; i++) fa[i] *= fb[i];
        fft(fa, true);

        vector<long long> res(n);
        for (int i = 0; i < n; i++) res[i] = llround(fa[i].real());
        return res;
    }
    ```

=== "Python"

    ```python
    import cmath

    def fft(a, invert=False):
        n = len(a)
        j = 0
        for i in range(1, n):
            bit = n >> 1
            while j & bit:
                j ^= bit
                bit >>= 1
            j ^= bit
            if i < j:
                a[i], a[j] = a[j], a[i]

        length = 2
        while length <= n:
            ang = 2 * cmath.pi / length * (-1 if invert else 1)
            wlen = complex(cmath.cos(ang), cmath.sin(ang))
            for i in range(0, n, length):
                w = 1 + 0j
                half = length // 2
                for j in range(half):
                    u = a[i + j]
                    v = a[i + j + half] * w
                    a[i + j] = u + v
                    a[i + j + half] = u - v
                    w *= wlen
            length <<= 1

        if invert:
            for i in range(n):
                a[i] /= n

    def multiply_fft(a, b):
        n = 1
        while n < len(a) + len(b):
            n <<= 1
        fa = [complex(x, 0) for x in a] + [0j] * (n - len(a))
        fb = [complex(x, 0) for x in b] + [0j] * (n - len(b))
        fft(fa, False)
        fft(fb, False)
        for i in range(n):
            fa[i] *= fb[i]
        fft(fa, True)
        return [round(x.real) for x in fa]
    ```

```matplotlib
import numpy as np

A = np.array([1, 2, 3])
B = np.array([4, 5])

n = max(len(A), len(B))
N = 1
while N < len(A) + len(B):
    N <<= 1

A_pad = np.zeros(N)
B_pad = np.zeros(N)
A_pad[:len(A)] = A
B_pad[:len(B)] = B

fft_A = np.fft.fft(A_pad)
fft_B = np.fft.fft(B_pad)
fft_C = fft_A * fft_B
C = np.real(np.fft.ifft(fft_C))

fig, axes = plt.subplots(3, 1, figsize=(12, 7))

x_A = np.arange(len(A))
x_B = np.arange(len(B))
x_C = np.arange(len(A) + len(B) - 1)

ax = axes[0]
ax.bar(x_A - 0.15, A, 0.3, label='A(x) = 1 + 2x + 3x²', color='#3498db', alpha=0.85, edgecolor='white')
ax.bar(x_B + 0.15, B, 0.3, label='B(x) = 4 + 5x', color='#e74c3c', alpha=0.85, edgecolor='white')
for i, v in enumerate(A):
    ax.text(i - 0.15, v + 0.15, str(v), ha='center', fontsize=12, fontweight='bold', color='#3498db')
for i, v in enumerate(B):
    ax.text(i + 0.15, v + 0.15, str(v), ha='center', fontsize=12, fontweight='bold', color='#e74c3c')
ax.set_title('Không gian hệ số (Coefficient Domain)', fontsize=13, fontweight='bold')
ax.set_xlabel('Bậc x^i', fontsize=11)
ax.set_ylabel('Hệ số', fontsize=11)
ax.legend(fontsize=11)
ax.grid(True, alpha=0.3, axis='y')

ax = axes[1]
x_fft = np.arange(N)
w = 0.35
ax.bar(x_fft - w/2, np.abs(fft_A), w, label='|FFT(A)|', color='#3498db', alpha=0.85, edgecolor='white')
ax.bar(x_fft + w/2, np.abs(fft_B), w, label='|FFT(B)|', color='#e74c3c', alpha=0.85, edgecolor='white')
ax.set_title('Không gian giá trị (Value Domain) — Nhân điểm tại đây!', fontsize=13, fontweight='bold')
ax.set_xlabel('Điểm mẫu', fontsize=11)
ax.set_ylabel('|Giá trị|', fontsize=11)
ax.legend(fontsize=11)
ax.grid(True, alpha=0.3, axis='y')

ax = axes[2]
ax.bar(x_C, C[:len(x_C)], 0.6, color='#2ecc71', alpha=0.85, edgecolor='white')
for i, v in enumerate(C[:len(x_C)]):
    ax.text(i, v + 0.3, str(int(round(v))), ha='center', fontsize=13, fontweight='bold', color='#2ecc71')
ax.set_title('Kết quả: C(x) = A(x)·B(x) = 4 + 13x + 17x² + 15x³', fontsize=13, fontweight='bold')
ax.set_xlabel('Bậc x^i', fontsize=11)
ax.set_ylabel('Hệ số', fontsize=11)
ax.grid(True, alpha=0.3, axis='y')

fig.suptitle('NTT/FFT: Nhân đa thức qua không gian giá trị', fontsize=14, fontweight='bold')
plt.tight_layout()
```

### 2.2 Sử dụng trong thi đấu

Trong thi đấu, thường dùng **NTT** (Number Theoretic Transform) thay vì FFT để tránh lỗi số thực.

---

## 3. NTT (Number Theoretic Transform)

### 3.1 Tại sao NTT?

FFT dùng số phức → sai số dấu phẩy động. NTT dùng **số nguyên modulo** → chính xác 100%.

### 3.2 Điều kiện

Cần modulo $p$ sao cho tồn tại căn nguyên thủy bậc $2^k$ (với $2^k \geq 2n$).

!!! info "Căn nguyên thủy là gì?"
    Số $g$ là **căn nguyên thủy** modulo $p$ nếu mọi số từ $1$ đến $p-1$ đều biểu diễn được dưới dạng $g^j \bmod p$ (với $j$ từ $1$ đến $p-1$). Nói cách khác, $g$ "sinh ra" toàn bộ nhóm nhân modulo $p$.
    
    Khi đó, $\omega = g^{(p-1)/2^k}$ đóng vai trò tương tự "căn đơn vị" trong FFT — nó chia vòng tròn đơn vị thành $2^k$ phần bằng nhau trong trường số nguyên modulo. Cụ thể: $\omega^{2^k} \equiv 1 \pmod{p}$ nhưng $\omega^j \not\equiv 1$ cho $0 < j < 2^k$.

Các modulo thường dùng:

- $p = 998244353 = 119 \times 2^{23} + 1$ → căn nguyên thủy $g = 3$, tối đa $2^{23}$ phần tử
- $p = 985661441 = 235 \times 2^{22} + 1$ → $g = 3$
- $p = 754974721 = 45 \times 2^{24} + 1$ → $g = 11$

### 3.3 Căn nguyên thủy bậc $2^k$

Nếu $g$ là căn nguyên thủy modulo $p$, thì $\omega = g^{(p-1)/2^k}$ là căn nguyên thủy bậc $2^k$ (tức $\omega^{2^k} = 1$ và $\omega^j \neq 1$ cho $0 < j < 2^k$).

---

## 4. Cài đặt NTT

=== "C++"

    ```cpp
    const long long MOD = 998244353;
    const long long G = 3; // căn nguyên thủy

    long long powerMod(long long a, long long b, long long mod) {
        long long res = 1;
        a %= mod;
        while (b > 0) {
            if (b & 1) res = res * a % mod;
            a = a * a % mod;
            b >>= 1;
        }
        return res;
    }

    void ntt(vector<long long>& a, bool invert) {
        int n = a.size();
        // Bước 1: đảo bit (bit-reversal) — đưa a[i] về vị trí lá đúng của cây đệ quy.
        // VD n=8: i=1 (001) ↔ j=4 (100). Không đảo thì các tầng butterfly đọc sai cặp.
        for (int i = 1, j = 0; i < n; i++) {
            int bit = n >> 1;
            for (; j & bit; bit >>= 1) j ^= bit;
            j ^= bit;
            if (i < j) swap(a[i], a[j]);
        }

        // Bước 2: gộp dần các đoạn dài 2, 4, 8, ..., n (butterfly)
        for (int len = 2; len <= n; len <<= 1) {
            // wlen = căn nguyên thủy bậc len: "bước nhảy" góc cho đoạn dài len
            long long wlen = powerMod(G, (MOD - 1) / len, MOD);
            if (invert) wlen = powerMod(wlen, MOD - 2, MOD); // biến đổi ngược: dùng nghịch đảo

            for (int i = 0; i < n; i += len) {
                long long w = 1; // w = wlen^j, lũy thừa hiện tại
                for (int j = 0; j < len / 2; j++) {
                    long long u = a[i + j];
                    long long v = a[i + j + len / 2] * w % MOD;
                    a[i + j] = (u + v) % MOD; // nhánh cộng
                    a[i + j + len / 2] = (u - v + MOD) % MOD; // nhánh trừ
                    w = w * wlen % MOD;
                }
            }
        }

        // Bước 3 (chỉ khi invert): mỗi hệ số bị nhân n lần → chia n để trả đúng thang
        if (invert) {
            long long invN = powerMod(n, MOD - 2, MOD);
            for (auto& x : a) x = x * invN % MOD;
        }
    }

    vector<long long> multiply(vector<long long> a, vector<long long> b) {
        // Pad lên lũy thừa 2 ≥ deg(A)+deg(B): NTT chỉ chạy với n = 2^k
        int n = 1;
        while (n < (int)a.size() + (int)b.size()) n <<= 1;
        a.resize(n); b.resize(n);

        ntt(a, false);
        ntt(b, false);
        for (int i = 0; i < n; i++) a[i] = a[i] * b[i] % MOD; // nhân từng điểm
        ntt(a, true); // nội suy ngược → hệ số (độ dài n, cắt bớt số 0 cuối khi dùng)
        return a;
    }
    ```

=== "Python"

    ```python
    MOD = 998244353
    G = 3

    def power_mod(a, b, mod):
        res = 1
        a %= mod
        while b > 0:
            if b & 1:
                res = res * a % mod
            a = a * a % mod
            b >>= 1
        return res

    def ntt(a, invert):
        n = len(a)
        j = 0
        for i in range(1, n):
            bit = n >> 1
            while j & bit:
                j ^= bit
                bit >>= 1
            j ^= bit
            if i < j:
                a[i], a[j] = a[j], a[i]

        length = 2
        while length <= n:
            wlen = power_mod(G, (MOD - 1) // length, MOD)
            if invert:
                wlen = power_mod(wlen, MOD - 2, MOD)
            for i in range(0, n, length):
                w = 1
                for j in range(length // 2):
                    u = a[i + j]
                    v = a[i + j + length // 2] * w % MOD
                    a[i + j] = (u + v) % MOD
                    a[i + j + length // 2] = (u - v + MOD) % MOD
                    w = w * wlen % MOD
            length <<= 1

        if invert:
            inv_n = power_mod(n, MOD - 2, MOD)
            for i in range(n):
                a[i] = a[i] * inv_n % MOD

    def multiply(a, b):
        n = 1
        while n < len(a) + len(b):
            n <<= 1
        a = a + [0] * (n - len(a))
        b = b + [0] * (n - len(b))

        ntt(a, False)
        ntt(b, False)
        for i in range(n):
            a[i] = a[i] * b[i] % MOD
        ntt(a, True)
        return a
    ```

---

## 5. Ứng dụng

### 5.1 Nhân số lớn

Mỗi chữ số là một hệ số đa thức → nhân 2 số trong $O(n \log n)$.

### 5.2 Đếm cặp có tổng cho trước

Cho mảng $a$, đếm số cặp $(i, j)$ sao cho $a_i + a_j = k$.

Tạo đa thức $A(x) = \sum x^{a_i}$, tính $A(x)^2$, hệ số của $x^k$ là đáp án.

!!! info "Tại sao cách này hoạt động?"
    Mỗi phần tử $a_i$ tương ứng với một "cột mốc" $x^{a_i}$ trong đa thức. Khi nhân $A(x) \times A(x)$, hệ số của $x^k$ bằng tổng số cách chọn hai số mũ $a_i, a_j$ sao cho $a_i + a_j = k$ — chính là số cặp có tổng bằng $k$.

### 5.3 Tổ hợp với convolution

Nhiều bài toán tổ hợp có thể giải bằng convolution (nhân đa thức).

---

## 6. Đánh giá độ phức tạp & So sánh FFT và NTT

| Thao tác | Thời gian | Không gian |
|----------|-----------|------------|
| FFT / NTT (1 chiều) | $O(N \log N)$ | $O(N)$ |
| Nhân hai đa thức | $O((n+m) \log(n+m))$ | $O(n+m)$ |
| Nhân với modulo bất kỳ (3-mod NTT + CRT) | $O(N \log N)$ (gấp ~3x hằng số) | $O(N)$ |

| Tiêu chí | FFT | NTT |
|-----------|-----|-----|
| Loại số | Số phức (`double`) | Số nguyên modulo |
| Sai số | Có thể sai nếu hệ số > $10^{14}$ | Chính xác 100% |
| Điều kiện | Không cần modulo đặc biệt | Cần $p = c \cdot 2^k + 1$ (như $998244353$) |
| Khi dùng mod $10^9+7$ | Chia tách hệ số thành nửa cao/thấp ($2^{15}$) | Chạy NTT với 3 mod NTT rồi ghép bằng [CRT / Garner](crt.md) |

---

## 7. Lỗi thường gặp

```cpp
// SAI: quên pad lên lũy thừa 2 (NTT chỉ đúng khi n = 2^k)
ntt(a, false); // a.size() = 5 → butterfly đọc ngoài mảng / sai

// ĐÚNG: pad trước (xem multiply)
int n = 1;
while (n < a.size() + b.size()) n <<= 1;
```

- **Quên `invN` sau biến đổi ngược:** kết quả lớn gấp $n$ lần. Kiểm tra nhanh: `multiply([1],[1])` phải ra `[1]`, nếu ra `[2]` (với $n=2$) là quên chia.
- **Sai MOD:** code trên gắn cứng $998244353$. Dùng MOD khác (vd $10^9+7$) mà không có căn bậc $2^k$ → `wlen` sai, ra kết quả rác. Muốn $10^9+7$ phải dùng 3-mod CRT (nâng cao).
- **Python TLE:** NTT Python thuần $O(n \log n)$ với hằng số lớn — chỉ dùng để học/hiểu; thi đấu dùng C++ hoặc `numpy.fft` (sai số nhỏ, round lại).
- **Quên cắt số 0 cuối:** `multiply` trả vector dài $n$ (lũy thừa 2), đáp án thật chỉ `len(a)+len(b)-1` phần tử đầu.

## 8. Bài tập luyện tập

| Mã bài | Tên bài tập | Độ khó | Kiểu bài tập (Bản chất) | Bài học lý thuyết |
| :--- | :--- | :---: | :--- | :--- |
| `ntt-basic` | [NTT nhân đa thức](https://fptoj.com/problem/ntt-basic) | ⭐⭐⭐ | NTT cơ bản | [NTT & Nhân Đa Thức](ntt-nhan-da-thuc.md) |
| `ntt-pair` | [Đếm cặp tổng K](https://fptoj.com/problem/ntt-pair) | ⭐⭐⭐ | Convolution đếm | [NTT & Nhân Đa Thức](ntt-nhan-da-thuc.md) |
| `ntt-self` | [Bình phương đa thức](https://fptoj.com/problem/ntt-self) | ⭐⭐⭐ | NTT tự nhân | [NTT & Nhân Đa Thức](ntt-nhan-da-thuc.md) |
| `ntt-bigint` | [Nhân số lớn NTT](https://fptoj.com/problem/ntt-bigint) | ⭐⭐⭐⭐ | NTT big integer | [NTT & Nhân Đa Thức](ntt-nhan-da-thuc.md) |
| `ntt-mul3` | [Nhân ba đa thức](https://fptoj.com/problem/ntt-mul3) | ⭐⭐⭐⭐ | NTT 3 đa thức | [NTT & Nhân Đa Thức](ntt-nhan-da-thuc.md) |

---

**Bài trước:** [← Bài 64: Căn Nguyên Thủy & Dấu Hiệu Bình Phương](can-nguyen-thuy.md) | **Bài tiếp theo:** [Bài 66: Khử Gauss & Đại Số Tuyến Tính →](khu-gauss.md)
