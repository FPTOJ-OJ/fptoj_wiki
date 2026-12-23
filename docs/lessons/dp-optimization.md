---
title: 'Tối ưu quy hoạch động: Knuth, chia để trị và CHT'
description: 'Đọc dạng truy hồi để chọn kỹ thuật tối ưu và kiểm tra điều kiện áp dụng trước khi thu hẹp các điểm chuyển.'
---

# Bài 93: Tối ưu quy hoạch động: Knuth, chia để trị và CHT

> **Tác giả:** FPTOJ Team<br>
> **Nội dung tham khảo từ:** VNOI Wiki, CP-Algorithms

---

## Bạn sẽ học được gì?

- **Knuth's Optimization:** Tối ưu độ phức tạp từ $O(N^3)$ về $O(N^2)$ cho quy hoạch động trên đoạn (Interval DP).
- **Divide & Conquer DP:** Giảm độ phức tạp từ $O(N^2 \cdot K)$ về $O(N \cdot K \log N)$ nhờ tính đơn điệu của điểm tối ưu.
- **Convex Hull Trick (CHT):** Quản lý bao lồi của các đường thẳng để tối ưu hóa trong $O(N)$ hoặc $O(N \log N)$.
- **Li Chao Tree:** Giải pháp CHT động mạnh mẽ khi hệ số góc và giá trị truy vấn không đơn điệu.
- **Alien's Trick (WQS Binary Search):** Sử dụng nhân tử Lagrange để biến quy hoạch động 2D có ràng buộc số lượng đoạn thành quy hoạch động 1D.
- **Slope Trick:** Biểu diễn hàm chi phí lồi bằng các điểm gãy (breakpoints) thông qua cấu trúc dữ liệu Heap.

---

## 1. Nhận dạng truy hồi trước khi chọn kỹ thuật

Cho dãy $a_1,\ldots,a_N$. Ta cần chia dãy thành đúng $K$ nhóm liên tiếp sao cho tổng bình phương tổng từng nhóm nhỏ nhất. Gọi $S[i]$ là tổng tiền tố. Dòng $k$ của bảng DP tính từ dòng $k-1$:

$$
dp[k][i]=\min_{j<i}\{dp[k-1][j]+(S[i]-S[j])^2\}.
$$

Duyệt mọi $j$ tốn $O(KN^2)$. Khai triển bình phương, phần phụ thuộc vào cả $i$ và $j$ là $-2S[j]S[i]$. Vì thế mỗi điểm cắt $j$ cho một đường thẳng có hệ số góc $-2S[j]$ và tung độ gốc $dp[k-1][j]+S[j]^2$. Tại $x=S[i]$, tìm đường thẳng nhỏ nhất rồi cộng $S[i]^2$. Nếu dãy có số âm, $S[i]$ có thể đổi chiều, nên phải kiểm tra thứ tự hệ số góc và truy vấn trước khi dùng CHT bằng deque.

| Kỹ thuật | Ví dụ dùng được | Điều kiện dễ bỏ sót |
| --- | --- | --- |
| Knuth | Gộp các đống đá có trọng lượng không âm với chi phí bằng tổng đoạn. | Truy hồi tách thành hai đoạn con và hàm chi phí thỏa cả bất đẳng thức tứ giác lẫn tính đơn điệu theo bao hàm đoạn. |
| Chia để trị | Chia dãy số không âm thành $K$ nhóm với chi phí bình phương tổng. | Trên mỗi dòng DP, điểm cắt tối ưu phải không giảm. Chi phí có số âm có thể phá bất đẳng thức tứ giác, nên cần chứng minh tính đơn điệu bằng cách khác nếu vẫn muốn dùng. |
| CHT bằng deque | Bài chia nhóm trên khi $S[i]$ không giảm, với cách cài đặt phù hợp chiều hệ số góc. | Cả hệ số góc thêm vào và giá trị truy vấn phải đi theo thứ tự mà deque yêu cầu. |
| Li Chao Tree | Cùng phép khai triển thành đường thẳng khi $S[i]$ qua lại giữa các giá trị. | Chọn miền $x$ chứa mọi truy vấn. Nếu biết trước các tọa độ, có thể dựng cây trên tập tọa độ đó. |
| Alien's Trick | Phân hoạch đúng $K$ đoạn nếu chi phí tốt nhất theo số đoạn lồi rời rạc. | Một nghiệm của bài có phụ phí có thể nhảy qua $K$ khi hòa. Phải chứng minh cách khôi phục giá trị đúng $K$. |
| Slope Trick | Chỉnh dãy thành không giảm với chi phí tuyệt đối. | Trạng thái phải giữ được cấu trúc lồi tuyến tính từng đoạn. Một hàm có đoạn độ dốc giảm không còn thỏa điều kiện này. |

## 2. Knuth's Optimization

### 2.1 Tư duy cốt lõi

Knuth's Optimization được áp dụng cho các bài toán quy hoạch động trên đoạn (Interval DP) có công thức:

$$dp[l][r] = \min_{l < k < r} \{ dp[l][k] + dp[k][r] + \text{cost}(l, r) \}$$

Gọi $opt[l][r]$ là chỉ số $k$ nhỏ nhất đạt được giá trị tối ưu cho trạng thái $dp[l][r]$.

#### Định lý Knuth:
Nếu hàm $\text{cost}(l, r)$ thỏa mãn hai điều kiện sau với mọi $a \le b \le c \le d$:

1. **Bất đẳng thức tứ giác (Quadrangle Inequality):**

    $$\text{cost}(a, c) + \text{cost}(b, d) \le \text{cost}(a, d) + \text{cost}(b, c)$$

2. **Tính đơn điệu (Monotonicity):**

    $$\text{cost}(b, c) \le \text{cost}(a, d)$$

Thì ta có tính chất đơn điệu của điểm chia tối ưu:

$$opt[l][r-1] \le opt[l][r] \le opt[l+1][r]$$

#### Ý nghĩa thực tế:
Thay vì phải duyệt biến $k$ trong toàn bộ khoảng từ $l+1$ tới $r-1$ (tốn $O(N)$ bước), ta chỉ cần tìm kiếm $k$ trong khoảng giới hạn hẹp:

$$k \in [opt[l][r-1], opt[l+1][r]]$$

Tổng số bước lặp trên toàn bộ bảng DP khi áp dụng giới hạn này sẽ giảm từ $O(N^3)$ xuống $O(N^2)$.

**Vì sao tổng chỉ còn $O(N^2)$? (đếm bằng số, không cần tin mù):** Xét một đường chéo cố định (độ dài đoạn $len$ không đổi). Tổng số giá trị $k$ phải duyệt trên đường chéo này là $\sum_l (opt[l+1][r] - opt[l][r-1] + 1)$. Viết vài số hạng đầu ($l, l+1, l+2, \dots$): các $opt$ trung gian **triệt tiêu lẫn nhau** (telescoping) — tổng còn lại $\le (opt_{cuối} - opt_{đầu}) + (\text{số trạng thái}) \le 2N$. Mỗi đường chéo $O(N)$, có $N$ đường chéo → $O(N^2)$. Ví dụ $N = 400$: naive $400^3 = 6.4\times 10^7$ phép tính biên (có thể TLE), Knuth $\approx 400^2 = 1.6\times 10^5$ (chạy tức thì).

### 2.2 Chứng minh trực giác

- Khi ta cố định điểm đầu $l$ và mở rộng điểm cuối từ $r-1$ sang $r$, điểm chia tối ưu $opt[l][r]$ sẽ không dịch chuyển sang bên trái.
- Khi ta cố định điểm cuối $r$ và dịch chuyển điểm đầu từ $l$ sang $l+1$, điểm chia tối ưu $opt[l][r]$ sẽ không dịch chuyển sang bên trái.

Do đó, $opt[l][r]$ bị kẹp chặt giữa hai giá trị đã được tính toán ở các trạng thái trước đó có độ dài đoạn nhỏ hơn.

=== "C++"

    ```cpp
    #include <bits/stdc++.h>
    using namespace std;
    
    const int MAXN = 5005;
    const long long INF = 1e18;
    
    int n;
    long long cost[MAXN][MAXN];
    long long dp[MAXN][MAXN];
    int opt[MAXN][MAXN];
    
    void solve() {
        // Khởi tạo trường hợp cơ sở: đoạn độ dài 1 có chi phí bằng 0
        for (int i = 1; i <= n + 1; i++) {
            for (int j = 1; j <= n + 1; j++) {
                dp[i][j] = INF;
            }
            dp[i][i + 1] = 0;
            opt[i][i + 1] = i;
        }
    
        // Duyệt theo độ dài tăng dần của đoạn
        for (int len = 2; len <= n; len++) {
            for (int l = 1; l + len <= n + 1; l++) {
                int r = l + len;
                int left_bound = opt[l][r - 1];
                int right_bound = opt[l + 1][r];
    
                for (int k = left_bound; k <= right_bound; k++) {
                    long long val = dp[l][k] + dp[k][r] + cost[l][r];
                    if (val < dp[l][r]) {
                        dp[l][r] = val;
                        opt[l][r] = k;
                    }
                }
            }
        }
    
        cout << dp[1][n + 1] << "\n";
    }
    ```

=== "Python"

    ```python
    import sys

    INF = float('inf')
    
    def solve(n, cost):
        # dp[l][r] và opt[l][r]
        dp = [[INF] * (n + 2) for _ in range(n + 2)]
        opt = [[0] * (n + 2) for _ in range(n + 2)]
    
        for i in range(1, n + 2):
            dp[i][i + 1] = 0
            opt[i][i + 1] = i
    
        for length in range(2, n + 1):
            for l in range(1, n + 2 - length):
                r = l + length
                left_bound = opt[l][r - 1]
                right_bound = opt[l + 1][r]
                for k in range(left_bound, right_bound + 1):
                    val = dp[l][k] + dp[k][r] + cost[l][r]
                    if val < dp[l][r]:
                        dp[l][r] = val
                        opt[l][r] = k
    
        return dp[1][n + 1]
    ```

---

## 3. Divide & Conquer DP (Quy hoạch động Chia để trị)

### 3.1 Tư duy cốt lõi

Chia để trị áp dụng cho bài toán phân hoạch một dãy phần tử thành $K$ nhóm liên tiếp sao cho tổng chi phí nhỏ nhất:

$$dp[i][j] = \min_{k < j} \{ dp[i-1][k] + C[k][j] \}$$

Trong đó $dp[i][j]$ là chi phí tối ưu khi phân chia $j$ phần tử đầu tiên thành $i$ nhóm.

#### Ràng buộc áp dụng:
Nếu hàm chi phí đoạn $C[k][j]$ thỏa mãn bất đẳng thức tứ giác (Quadrangle Inequality):

$$C[a, c] + C[b, d] \le C[a, d] + C[b, c], \quad \forall a \le b \le c \le d$$

Thì ta có tính chất đơn điệu của điểm tối ưu:

$$opt[i][j-1] \le opt[i][j] \le opt[i][j+1]$$

Nói cách khác, điểm cắt tối ưu $opt[i][j]$ là một hàm không giảm theo $j$ khi cố định dòng $i$.

### 3.2 Thuật toán chia để trị
Khi tính toán dòng $i$ của bảng quy hoạch động, thay vì tính tuần tự từ $1$ tới $N$, ta tính giá trị tại vị trí trung lộ $mid = \lfloor (lo + hi)/2 \rfloor$ trước. 

Giả sử ta biết điểm chia tối ưu của $dp[i][mid]$ chỉ có thể nằm trong đoạn $[optL, optR]$. Sau khi tìm được điểm tối ưu $k^*$ của $mid$ bằng cách quét tuyến tính trong $[optL, optR]$:

1. Đối với các trạng thái ở nửa bên trái ($j < mid$): điểm tối ưu của chúng chắc chắn thuộc đoạn $[optL, k^*]$.
2. Đối với các trạng thái ở nửa bên phải ($j > mid$): điểm tối ưu của chúng chắc chắn thuộc đoạn $[k^*, optR]$.

Ta đệ quy giải quyết hai nửa.

```mermaid
graph TD
    A["solve(i, lo, hi, optL, optR)"] --> B{lo > hi?}
    B -->|"Đúng"| C["Kết thúc đệ quy"]
    B -->|"Sai"| D["mid = (lo + hi) / 2"]
    D --> E["Tìm k* trong [optL, min(mid-1, optR)] cực tiểu hóa dp[i-1][k] + C[k][mid]"]
    E --> F["dp[i][mid] = dp[i-1][k*] + C[k*][mid]"]
    F --> G["solve(i, lo, mid-1, optL, k*)"]
    F --> H["solve(i, mid+1, hi, k*, optR)"]
```

=== "C++"

    ```cpp
    #include <bits/stdc++.h>
    using namespace std;
    
    const int MAXN = 50005;
    const int MAXK = 105;
    const long long INF = 4e18;
    
    int n, K;
    long long pref[MAXN];      // Tổng tiền tố của dãy a[1..n]
    long long dp[MAXK][MAXN];
    
    // Chi phí đoạn [k+1..j] tính trong O(1), tránh cấp phát mảng 2D C[N][N] quá lớn
    long long cost(int k, int j) {
        long long s = pref[j] - pref[k];
        return s * s;          // Ví dụ: chi phí bình phương tổng nhóm
    }
    
    // Tính dp[row][lo..hi] với khoảng tìm kiếm điểm tối ưu trong [optL, optR]
    void solve(int row, int lo, int hi, int optL, int optR) {
        if (lo > hi) return;
    
        int mid = (lo + hi) / 2;
        dp[row][mid] = INF;
        int best_k = optL;
    
        // Điểm cắt k chỉ có thể tối đa là mid - 1
        for (int k = optL; k <= min(mid - 1, optR); k++) {
            if (dp[row - 1][k] >= INF) continue;
            long long val = dp[row - 1][k] + cost(k, mid);
            if (val < dp[row][mid]) {
                dp[row][mid] = val;
                best_k = k;
            }
        }
    
        // Đệ quy xử lý hai nửa trái và phải
        solve(row, lo, mid - 1, optL, best_k);
        solve(row, mid + 1, hi, best_k, optR);
    }
    
    int main() {
        ios_base::sync_with_stdio(false);
        cin.tie(nullptr);
    
        if (!(cin >> n >> K)) return 0;
        for (int i = 1; i <= n; i++) {
            long long x;
            cin >> x;
            pref[i] = pref[i - 1] + x;
        }
        // Base case: 
        dp[0][0] = 0;
        for (int j = 1; j <= n; j++) dp[0][j] = INF;
    
        for (int i = 1; i <= K; i++) {
            solve(i, 1, n, 0, n - 1);
        }
    
        cout << dp[K][n] << "\n";
        return 0;
    }
    ```

=== "Python"

    ```python
    import sys
    
    INF = 10**18
    
    def solve_dc(row, lo, hi, opt_l, opt_r, dp, pref):
        if lo > hi:
            return
    
        mid = (lo + hi) // 2
        dp[row][mid] = INF
        best_k = opt_l
    
        for k in range(opt_l, min(mid, opt_r + 1)):
            if dp[row - 1][k] >= INF:
                continue
            s = pref[mid] - pref[k]
            val = dp[row - 1][k] + s * s
            if val < dp[row][mid]:
                dp[row][mid] = val
                best_k = k
    
        solve_dc(row, lo, mid - 1, opt_l, best_k, dp, pref)
        solve_dc(row, mid + 1, hi, best_k, opt_r, dp, pref)
    
    def compute_dp(n, K, a):
        pref = [0] * (n + 1)
        for i in range(1, n + 1):
            pref[i] = pref[i - 1] + a[i - 1]
        dp = [[INF] * (n + 1) for _ in range(K + 1)]
        dp[0][0] = 0
        
        for i in range(1, K + 1):
            solve_dc(i, 1, n, 0, n - 1, dp, pref)
            
        return dp[K][n]
    ```

**Độ phức tạp thời gian:** Mỗi tầng đệ quy của hàm chia để trị mất tổng thời gian là $O(\text{optR} - \text{optL})$ trên tất cả các lời gọi. Tổng độ phức tạp tính toán cho một dòng là $O(N \log N)$. Khi tính toàn bộ $K$ dòng, tổng thời gian là $O(K \cdot N \log N)$.

!!! tip "Đọc thêm"
    Một biến thể khác của chia để trị trên DP là **CDQ phân trị (online-to-offline)** kèm tối ưu deque/tìm kiếm nhị phân — xem chi tiết tại [Tối ưu DP 1 chiều (1D1D)](dp-1d1d.md).

---

## 4. Convex Hull Trick (CHT - Biểu diễn bao lồi đường thẳng)

!!! tip "Bài chuyên sâu"
    Mục này chỉ tóm tắt ý tưởng để bạn đối chiếu với các kỹ thuật khác trong bài. Học kỹ CHT/Li Chao tại [Convex Hull Trick & Li Chao Tree](convex-hull-trick.md), và xem quy trình áp dụng vào DP tại [Kĩ thuật Bao lồi trong QHĐ](dp-convex-hull.md).

### 4.1 Ý tưởng toán học

Khi công thức quy hoạch động có dạng:

$$dp[i] = \min_{j < i} \{ dp[j] + m[j] \cdot x[i] + b[j] \} + c[i]$$

Ta có thể coi mỗi lựa chọn $j$ tương ứng với một đường thẳng $y = m[j] \cdot x + b[j]$ với biến số $x$. 
Giá trị tối ưu tại trạng thái $i$ tương ứng với việc tìm đường thẳng có giá trị $y$ nhỏ nhất tại hoành độ $x = x[i]$.

Nếu ta vẽ tất cả các đường thẳng lên hệ trục tọa độ, đường bao dưới cùng của chúng tạo thành một **bao lồi dưới** (Lower Envelope) gồm tập hợp các đoạn thẳng có hệ số góc giảm dần (hoặc tăng dần).

```mermaid
graph LR
    A["Đường thẳng y = m[j]*x + b[j]"] --> B["Duy trì bao lồi dưới (Lower Envelope)"]
    B --> C["Tìm giá trị nhỏ nhất tại x = x[i]"]
    C --> D["dp[i] = y_min + c[i]"]
```

### 4.2 Trường hợp 1: Hệ số góc $m$ và truy vấn $x$ đơn điệu ($O(N)$)
Nếu:

1. Hệ số góc $m[j]$ được thêm vào theo thứ tự đơn điệu giảm dần.
2. Hoành độ truy vấn $x[i]$ tăng dần.

Ta có thể duy trì bao lồi bằng một hàng đợi hai đầu (`std::deque`). 

- Khi thêm đường thẳng mới: Ta loại bỏ các đường thẳng ở cuối deque không còn đóng góp vào bao lồi.
- Khi truy vấn: Ta tịnh tiến đầu hàng đợi bằng cách loại bỏ các đường thẳng không còn tối ưu tại hoành độ $x$ hiện tại (do $x$ tăng đơn điệu).

#### Điều kiện loại bỏ đường thẳng:
Xét ba đường thẳng liên tiếp $A$, $B$, $C$. Giao điểm của $A$ và $C$ nằm bên trái giao điểm của $A$ và $B$ chứng tỏ đường thẳng $B$ hoàn toàn vô dụng.
Hoành độ giao điểm của hai đường thẳng $L_1(m_1, b_1)$ và $L_2(m_2, b_2)$ là:

$$x_{\text{intersect}} = \frac{b_2 - b_1}{m_1 - m_2}$$

=== "C++"

    ```cpp
    #include <bits/stdc++.h>
    using namespace std;
    
    struct Line {
        long long m, b;
        long long eval(long long x) const {
            return m * x + b;
        }
    };
    
    // Kiểm tra đường thẳng B có trở nên vô dụng sau khi thêm C vào sau A không
    // Tránh dùng số thực để ngăn lỗi sai số bằng cách nhân chéo
    bool is_bad(const Line& A, const Line& B, const Line& C) {
        return (__int128)(C.b - A.b) * (A.m - B.m) <= (__int128)(B.b - A.b) * (A.m - C.m);
    }
    
    struct CHT_Deque {
        deque<Line> dq;
    
        // Thêm đường thẳng mới (yêu cầu m giảm dần)
        void add(long long m, long long b) {
            Line nw = {m, b};
            while (dq.size() >= 2 && is_bad(dq[dq.size() - 2], dq[dq.size() - 1], nw)) {
                dq.pop_back();
            }
            dq.push_back(nw);
        }
    
        // Tìm giá trị cực tiểu tại x (yêu cầu x tăng dần)
        long long query(long long x) {
            while (dq.size() >= 2 && dq[1].eval(x) <= dq[0].eval(x)) {
                dq.pop_front();
            }
            return dq[0].eval(x);
        }
    };
    ```

=== "Python"

    ```python
    from collections import deque

    class CHT_Deque:
        def __init__(self):
            self.dq = deque()
    
        def _is_bad(self, A, B, C):
            # A, B, C đại diện cho các đường thẳng dạng (m, b)
            # Nhân chéo tránh phép chia số thực
            return (C[1] - A[1]) * (A[0] - B[0]) <= (B[1] - A[1]) * (A[0] - C[0])
    
        def add(self, m, b):
            nw = (m, b)
            while len(self.dq) >= 2 and self._is_bad(self.dq[-2], self.dq[-1], nw):
                self.dq.pop()
            self.dq.append(nw)
    
        def query(self, x):
            while len(self.dq) >= 2 and (self.dq[1][0]*x + self.dq[1][1]) <= (self.dq[0][0]*x + self.dq[0][1]):
                self.dq.popleft()
            return self.dq[0][0]*x + self.dq[0][1]
    ```

---

### 4.3 Trường hợp 2: Hệ số góc đơn điệu, truy vấn $x$ không đơn điệu ($O(N \log N)$)
Khi hoành độ truy vấn $x$ nhảy tự do, ta không thể loại bỏ các đường thẳng ở đầu deque. Tuy nhiên, do hệ số góc đơn điệu, các đoạn thẳng tối ưu trên bao lồi sắp xếp tăng dần theo hoành độ giao điểm của chúng. Ta sử dụng Tìm kiếm nhị phân để xác định đường thẳng tốt nhất trong bao lồi.

=== "C++"

    ```cpp
    #include <bits/stdc++.h>
    using namespace std;
    
    struct Line {
        long long m, b;
        long long eval(long long x) const {
            return m * x + b;
        }
    };
    
    bool is_bad(Line A, Line B, Line C) {
        return (__int128)(C.b - A.b) * (A.m - B.m) <= (__int128)(B.b - A.b) * (A.m - C.m);
    }
    
    struct CHT_BinarySearch {
        vector<Line> lines;
    
        void add(long long m, long long b) {
            Line nw = {m, b};
            while (lines.size() >= 2 && is_bad(lines[lines.size() - 2], lines[lines.size() - 1], nw)) {
                lines.pop_back();
            }
            lines.push_back(nw);
        }
    
        // Tìm kiếm nhị phân trên bao lồi để tìm đường thẳng tối ưu tại x
        long long query(long long x) {
            int lo = 0, hi = (int)lines.size() - 1;
            while (lo < hi) {
                int mid = (lo + hi) / 2;
                if (lines[mid].eval(x) <= lines[mid + 1].eval(x)) {
                    hi = mid;
                } else {
                    lo = mid + 1;
                }
            }
            return lines[lo].eval(x);
        }
    };
    ```

=== "Python"

    ```python
    class CHT_BinarySearch:
        def __init__(self):
            self.lines = []
    
        def _is_bad(self, A, B, C):
            return (C[1] - A[1]) * (A[0] - B[0]) <= (B[1] - A[1]) * (A[0] - C[0])
    
        def add(self, m, b):
            nw = (m, b)
            while len(self.lines) >= 2 and self._is_bad(self.lines[-2], self.lines[-1], nw):
                self.lines.pop()
            self.lines.append(nw)
    
        def query(self, x):
            lo, hi = 0, len(self.lines) - 1
            while lo < hi:
                mid = (lo + hi) // 2
                val1 = self.lines[mid][0] * x + self.lines[mid][1]
                val2 = self.lines[mid + 1][0] * x + self.lines[mid + 1][1]
                if val1 <= val2:
                    hi = mid
                else:
                    lo = mid + 1
            return self.lines[lo][0] * x + self.lines[lo][1]
    ```

---

## 5. Li Chao Tree (Cây phân đoạn quản lý đường thẳng)

### 5.1 Tư duy cốt lõi
Khi cả hệ số góc $m$ và truy vấn $x$ đều **không đơn điệu** (đường thẳng được chèn vào một cách ngẫu nhiên và truy vấn tại các điểm ngẫu nhiên), cấu trúc bao lồi cổ điển sẽ thất bại. **Li Chao Tree** là một cây phân đoạn Segment Tree được thiết kế để giải quyết bài toán này.

Cây quản lý một miền giá trị hoành độ nguyên $[L, R]$. Mỗi nút quản lý một đoạn con $[lo, hi]$ và lưu trữ duy nhất **đường thẳng tốt nhất tại tọa độ trung tâm $mid = \lfloor (lo + hi)/2 \rfloor$** của đoạn đó.

#### Thuật toán thêm đường thẳng mới $nw$:
Tại nút đang quản lý đoạn $[lo, hi]$ với trung tâm là $mid$:

1. So sánh giá trị của đường thẳng mới $nw$ và đường thẳng hiện tại của nút $tree[node]$ tại hoành độ $mid$.
2. Nếu $nw$ tối ưu hơn tại $mid$, ta hoán đổi đường thẳng của nút và $nw$ (để nút luôn giữ đường thẳng tốt nhất tại điểm trung tâm).
3. Tại điểm biên $lo$ hoặc $hi$, ta so sánh xem đường thẳng nào tối ưu hơn để quyết định đẩy đường thẳng yếu hơn xuống đệ quy ở nút con bên trái hay con bên phải.

```mermaid
graph TD
    A["So sánh nw và tree[node] tại mid"] --> B{nw tốt hơn tại mid?}
    B -->|"Đúng"| C["swap(tree[node], nw)"]
    B -->|"Sai"| D["Không đổi"]
    C --> E{nw tốt hơn tại biên lo?}
    D --> E
    E -->|"Đúng"| F["Đệ quy đẩy nw sang con trái"]
    E -->|"Sai"| G["Đệ quy đẩy nw sang con phải"]
```

=== "C++"

    ```cpp
    #include <bits/stdc++.h>
    using namespace std;
    
    const long long INF = 1e18;
    
    struct Line {
        long long m = 0, b = INF;
        long long eval(long long x) const {
            return m * x + b;
        }
    };
    
    struct LiChaoTree {
        int n;
        vector<Line> tree;
    
        LiChaoTree(int size) : n(size), tree(4 * size) {}
    
        void add_line(Line nw, int node = 1, int lo = 0, int hi = -1) {
            if (hi < 0) hi = n - 1;
            int mid = (lo + hi) / 2;
    
            bool left_better = nw.eval(lo) < tree[node].eval(lo);
            bool mid_better = nw.eval(mid) < tree[node].eval(mid);
    
            if (mid_better) {
                swap(tree[node], nw);
            }
    
            if (lo == hi) return;
    
            if (left_better != mid_better) {
                add_line(nw, 2 * node, lo, mid);
            } else {
                add_line(nw, 2 * node + 1, mid + 1, hi);
            }
        }
    
        long long query(int x, int node = 1, int lo = 0, int hi = -1) {
            if (hi < 0) hi = n - 1;
            long long res = tree[node].eval(x);
            if (lo == hi) return res;
    
            int mid = (lo + hi) / 2;
            if (x <= mid) {
                res = min(res, query(x, 2 * node, lo, mid));
            } else {
                res = min(res, query(x, 2 * node + 1, mid + 1, hi));
            }
            return res;
        }
    };
    ```

=== "Python"

    ```python
    INF = float('inf')
    
    class Line:
        def __init__(self, m=0, b=INF):
            self.m = m
            self.b = b
        def eval(self, x):
            return self.m * x + self.b
            
    class LiChaoTree:
        def __init__(self, size):
            self.n = size
            self.tree = [Line() for _ in range(4 * size)]
    
        def add_line(self, nw, node=1, lo=0, hi=None):
            if hi is None:
                hi = self.n - 1
            mid = (lo + hi) // 2
    
            left_better = nw.eval(lo) < self.tree[node].eval(lo)
            mid_better = nw.eval(mid) < self.tree[node].eval(mid)
    
            if mid_better:
                self.tree[node], nw = nw, self.tree[node]
    
            if lo == hi:
                return
    
            if left_better != mid_better:
                self.add_line(nw, 2 * node, lo, mid)
            else:
                self.add_line(nw, 2 * node + 1, mid + 1, hi)
    
        def query(self, x, node=1, lo=0, hi=None):
            if hi is None:
                hi = self.n - 1
            res = self.tree[node].eval(x)
            if lo == hi:
                return res
            mid = (lo + hi) // 2
            if x <= mid:
                res = min(res, self.query(x, 2 * node, lo, mid))
            else:
                res = min(res, self.query(x, 2 * node + 1, mid + 1, hi))
            return res
    ```

**Độ phức tạp:** $O(\log C)$ cho mỗi thao tác thêm đường thẳng hoặc truy vấn, với $C$ là kích thước miền giá trị của $x$.

---

## 6. Alien's Trick (WQS Binary Search)

### 6.1 Tư duy cốt lõi

Alien's Trick (hay tối ưu hóa Lambda) được áp dụng khi cần giải quyết bài toán tìm cấu hình tối ưu với ràng buộc chọn **đúng $K$ thành phần** (ví dụ chia dãy thành đúng $K$ đoạn). 
Gọi $f(k)$ là giá trị tối ưu của bài toán khi có ràng buộc chọn đúng $k$ thành phần.

#### Ràng buộc toán học:
Với bài toán tìm min, ta cần $f(k)$ lồi rời rạc để khôi phục nghiệm đúng $K$ bằng phụ phí. Nghĩa là hiệu $f(k+1)-f(k)$ không giảm theo $k$. Với bài toán tìm max, xét điều kiện tương ứng sau khi đổi dấu hàm mục tiêu.

#### Ý tưởng kỹ thuật:
Ta gỡ bỏ ràng buộc "chọn đúng $K$ thành phần" bằng cách thêm một hình phạt (penalty) có giá trị $\lambda$ cho mỗi thành phần được chọn. 
Khi đó, ta giải bài toán quy hoạch động không ràng buộc mới:

$$dp_{\lambda}[i] = \min_{j < i} \{ dp_{\lambda}[j] + \text{cost}(j+1, i) + \lambda \}$$

- Nếu hình phạt $\lambda$ rất lớn, ta sẽ chọn rất ít thành phần để giảm thiểu chi phí phạt.
- Nếu hình phạt $\lambda$ rất nhỏ (thậm chí âm), ta sẽ chọn rất nhiều thành phần để thu được lợi ích.

Số đoạn tối ưu không tăng theo $\lambda$ nếu dùng một quy tắc nhất quán khi có nhiều nghiệm cùng giá trị. Tính chất này cho phép tìm ngưỡng phụ phí bằng tìm kiếm nhị phân. Tính lồi rời rạc còn bảo đảm có một phụ phí tại đó $K$ là một số đoạn tối ưu, dù quy tắc xử lý hòa có thể trả về số đoạn khác. Ở phụ phí đó, lấy giá trị tối ưu đã cộng phí rồi trừ $K\lambda$ để thu được $f(K)$.

Chẳng hạn, chia dãy `[1,1,1,1]` với chi phí bình phương tổng. Với $k=1,2,3,4$, các chi phí lần lượt là $16,8,6,4$. Khi $\lambda=2$, ba phương án dùng $2$, $3$ hoặc $4$ đoạn cùng có chi phí đã cộng phí bằng $12$. Nếu cần đúng $3$ đoạn, ta vẫn thu được $12-3\cdot2=6$ dù code chọn $2$ đoạn khi hòa.

Code minh họa duyệt các điểm cắt trong $O(N^2)$ cho mỗi lần thử phụ phí. Khi áp dụng, cần chọn khoảng tìm kiếm đủ chứa ngưỡng và kiểm tra kiểu số phù hợp với chi phí.

=== "C++"

    ```cpp
    #include <bits/stdc++.h>
    using namespace std;

    const long long INF = 1e18;

    // Bài toán mẫu: Chia mảng a[1..n] thành đúng K đoạn liên tiếp,
    // chi phí mỗi đoạn [l, r] là cost(l, r) = (prefix[r] - prefix[l - 1])^2 (tính O(1)).
    // Trả về {tổng chi phí tối ưu (đã cộng K*lambda), số đoạn tối thiểu để đạt giá trị đó}
    pair<long long, int> solve_dp(int n, const vector<long long>& pref, long long lambda) {
        vector<long long> dp(n + 1, INF);
        vector<int> cnt(n + 1, 0);

        dp[0] = 0;
        for (int i = 1; i <= n; i++) {
            for (int j = 0; j < i; j++) {
                long long sumSeg = pref[i] - pref[j];
                long long val = dp[j] + sumSeg * sumSeg + lambda;
                // Khi bằng nhau, ưu tiên ít đoạn hơn để kiểm soát biên hàm lồi không nghiêm ngặt
                if (val < dp[i] || (val == dp[i] && cnt[j] + 1 < cnt[i])) {
                    dp[i] = val;
                    cnt[i] = cnt[j] + 1;
                }
            }
        }
        return {dp[n], cnt[n]};
    }

    long long get_min_cost(int n, int K, const vector<long long>& a) {
        vector<long long> pref(n + 1, 0);
        for (int i = 1; i <= n; i++) pref[i] = pref[i - 1] + a[i - 1];

        // Phạm vi tìm kiếm lambda: có thể âm nếu chi phí cộng thêm cần khuyến khích tăng số đoạn
        long long lo = -1e12, hi = 1e12;
        long long ans = -1;

        while (lo <= hi) {
            long long mid = lo + (hi - lo) / 2;
            auto [cost, segments] = solve_dp(n, pref, mid);

            if (segments <= K) {
                // Chọn ít hơn hoặc bằng K đoạn -> có thể giảm phạt lambda để tăng số đoạn,
                // đồng thời cập nhật kết quả bằng (tổng phạt - K * lambda)
                ans = cost - 1LL * K * mid;
                hi = mid - 1;
            } else {
                // Chọn nhiều hơn K đoạn -> tăng hình phạt lambda để ép giảm số đoạn
                lo = mid + 1;
            }
        }
        return ans;
    }
    ```

=== "Python"

    ```python
    def solve_dp_lambda(n, pref, lam):
        """Giải DP không ràng buộc với chi phí phạt lam cho mỗi đoạn."""
        INF = 10**18
        dp = [INF] * (n + 1)
        cnt = [0] * (n + 1)
        dp[0] = 0

        for i in range(1, n + 1):
            for j in range(i):
                seg_sum = pref[i] - pref[j]
                val = dp[j] + seg_sum * seg_sum + lam
                if val < dp[i] or (val == dp[i] and cnt[j] + 1 < cnt[i]):
                    dp[i] = val
                    cnt[i] = cnt[j] + 1
        return dp[n], cnt[n]

    def alien_trick(n, K, a):
        pref = [0] * (n + 1)
        for i in range(n):
            pref[i + 1] = pref[i] + a[i]

        lo, hi = -10**12, 10**12
        ans = -1
        while lo <= hi:
            mid = (lo + hi) // 2
            cost, segments = solve_dp_lambda(n, pref, mid)
            if segments <= K:
                ans = cost - K * mid
                hi = mid - 1
            else:
                lo = mid + 1
        return ans
    ```

*(Lưu ý: Trong thực tế khi $N$ lớn tới $10^5$, bước `solve_dp` bên trong sẽ được tăng tốc từ $O(N^2)$ xuống $O(N)$ hoặc $O(N \log N)$ bằng Convex Hull Trick / Deque để tổng thời gian đạt $O(N \log C)$.)*

---

## 7. Slope Trick (Kỹ thuật quản lý hàm lồi phân đoạn)

### 7.1 Ý tưởng toán học
Slope Trick được áp dụng khi hàm trạng thái quy hoạch động $f(x)$ là một **hàm lồi liên tục phân đoạn tuyến tính** (Piecewise Linear Convex Function). 
Một hàm như vậy được đặc trưng hoàn toàn bởi:

1. Giá trị nhỏ nhất của hàm số: $\text{min\_val}$.
2. Tập hợp các **điểm gãy** (breakpoints) tại đó hệ số góc thay đổi.

Hệ số góc của hàm số chỉ nhận các giá trị nguyên, tăng dần từ trái sang phải. Ta thường lưu các điểm gãy bằng Priority Queue:

- `left_heap` (Max-Heap): lưu các điểm gãy bên trái điểm tối ưu (nơi hệ số góc $< 0$).
- `right_heap` (Min-Heap): lưu các điểm gãy bên phải điểm tối ưu (nơi hệ số góc $> 0$, dùng khi bài toán có nhánh tăng bên phải).

### 7.2 Ví dụ bài toán: Biến đổi dãy không giảm (Chi phí $\min \sum |x_i - a_i|$)
Xét bài toán kinh điển: Cho dãy $a_1, \dots, a_n$. Ta muốn chọn dãy $x_1 \le x_2 \le \dots \le x_n$ sao cho tổng $\sum_{i=1}^n |x_i - a_i|$ nhỏ nhất. Công thức quy hoạch động:

$$dp_i(x) = \min_{y \le x} \{ dp_{i-1}(y) \} + |x - a_i|$$

- **Phép lấy $\min_{y \le x}$ (Prefix Min):** San phẳng toàn bộ nhánh phải có hệ số góc $> 0$ về $0$ (chỉ cần duy trì một Max-Heap `left_heap` cho phần hệ số góc $\le 0$).
- **Phép cộng thêm $|x - a_i|$:** Làm hệ số góc bên trái $a_i$ giảm $1$ và bên phải $a_i$ tăng $1$, tương đương đẩy $a_i$ **hai lần** vào tập điểm gãy rồi cắt bỏ điểm lớn nhất để đưa hệ số góc tối đa về $0$:
  - Đẩy `a_i` vào `left_heap`.
  - Nếu `a_i < left_heap.top()`, ta phải chuyển đỉnh lớn nhất của `left_heap` sang nhánh phải và cộng phần chênh lệch `left_heap.top() - a_i` vào `min_val`, sau đó `pop` đỉnh đó và đẩy thêm một bản sao của `a_i` vào `left_heap` (gộp lại thành: đẩy `a_i` vào `left_heap` hai lần, nếu vẫn muốn giữ tổng quát: `left_heap.push(a); left_heap.push(a); min_val += left_heap.top() - a; left_heap.pop();` chú ý nếu `a >= top` thì `top == a` nên hiệu bằng $0$).

=== "C++"

    ```cpp
    #include <bits/stdc++.h>
    using namespace std;

    int main() {
        ios_base::sync_with_stdio(false);
        cin.tie(nullptr);

        int n;
        if (!(cin >> n)) return 0;

        // Chỉ cần Max-Heap vì bài toán prefix-min ép nhánh phải luôn có hệ số góc = 0
        priority_queue<long long> left_heap;
        long long min_val = 0;

        for (int i = 0; i < n; i++) {
            long long a;
            cin >> a;

            // Cộng hàm |x - a|: đẩy a vào 2 lần (một lần để chuyển bậc góc, một lần thay thế)
            left_heap.push(a);
            left_heap.push(a);

            // Đỉnh cao nhất bị đẩy sang nhánh phẳng (> opt) nên min_val tăng thêm (opt - a)
            min_val += left_heap.top() - a;
            left_heap.pop();
        }

        cout << min_val << "\n";
        return 0;
    }
    ```

=== "Python"

    ```python
    import heapq
    import sys

    def solve():
        data = sys.stdin.read().split()
        if not data:
            return

        n = int(data[0])
        left_heap = []  # Max-Heap lưu bằng giá trị âm
        min_val = 0

        for i in range(1, n + 1):
            a = int(data[i])

            # Đẩy a vào 2 lần; heapq dùng số âm để giả lập Max-Heap
            heapq.heappush(left_heap, -a)
            heapq.heappush(left_heap, -a)

            top_val = -heapq.heappop(left_heap)
            min_val += top_val - a

        print(min_val)

    if __name__ == '__main__':
        solve()
    ```

---

## 8. Cạm bẫy và Kiểm tra Bất đẳng thức Tứ giác

> [!WARNING]
> ### 1. Kiểm tra tính đúng đắn của Bất đẳng thức Tứ giác
> Bất đẳng thức tứ giác:
>
> $$\text{cost}(a, c) + \text{cost}(b, d) \le \text{cost}(a, d) + \text{cost}(b, c), \quad \forall a \le b \le c \le d$$
>
> Nếu hàm $\text{cost}$ của bạn không thỏa mãn tính chất này, việc sử dụng Knuth hoặc Divide & Conquer sẽ cho ra **kết quả sai** chứ không chỉ chạy chậm.  
> *Mẹo nhỏ:* Hãy lập trình một đoạn mã kiểm tra nhỏ (brute force) chạy qua mọi bộ $a, b, c, d$ trên tập mẫu nhỏ để kiểm nghiệm bất đẳng thức trước khi viết thuật chính.

> [!IMPORTANT]
> ### 2. Tràn số khi tính Giao điểm (CHT Intersection Overflow)
> Khi so sánh giao điểm của hai đường thẳng:
>
> $$(C.b - A.b) \cdot (A.m - B.m) \le (B.b - A.b) \cdot (A.m - C.m)$$
>
> Tích của hiệu hệ số tự do và hiệu hệ số góc có thể vượt quá giới hạn của số nguyên $64\text{-bit}$ (`long long` trong C++).  
> **Giải pháp:** Sử dụng kiểu số nguyên lớn `__int128` trong C++ để tính toán tích trung gian này một cách an toàn.

> [!CAUTION]
> ### 3. Nhiều giá trị $\lambda$ tương ứng với cùng một số lượng đoạn (Alien's Trick)
> Khi hàm $f(k)$ có các đoạn thẳng nằm ngang song song trục hoành (hàm không lồi nghiêm ngặt), tìm kiếm nhị phân số nguyên $\lambda$ có thể không bao giờ đạt được chính xác giá trị $K$.  
> **Giải pháp:** Trong hàm quy hoạch động, ta luôn lưu lại đồng thời cả số lượng đoạn tối thiểu và số lượng đoạn tối đa có thể chọn tại mỗi trạng thái tối ưu.

---

## Bài tập luyện tập

| Mã bài | Tên bài tập | Độ khó | Kiểu bài tập (Bản chất) | Bài học lý thuyết |
| :--- | :--- | :---: | :--- | :--- |
| `opt-knuth-basic` | [Trộn đoạn](https://fptoj.com/problem/opt-knuth-basic) | ⭐⭐ | Knuth's Optimization cơ bản | [Tối ưu DP](dp-optimization.md) |
| `opt-knuth-merge` | [Trộn đá](https://fptoj.com/problem/opt-knuth-merge) | ⭐⭐⭐ | Knuth's Optimization trên đoạn | [Tối ưu DP](dp-optimization.md) |
| `opt-dc-basic` | [Chia Để Trị Cơ Bản](https://fptoj.com/problem/opt-dc-basic) | ⭐⭐⭐⭐ | Divide & Conquer DP cơ bản | [Tối ưu DP](dp-optimization.md) |
| `opt-dc-factory` | [Xây nhà máy](https://fptoj.com/problem/opt-dc-factory) | ⭐⭐⭐ | Divide & Conquer DP | [Tối ưu DP](dp-optimization.md) |
| `opt-dc-xor` | [Mã hóa XOR](https://fptoj.com/problem/opt-dc-xor) | ⭐⭐⭐ | Divide & Conquer DP với XOR | [Tối ưu DP](dp-optimization.md) |
| `opt-cht-basic` | [Sản xuất dây chuyền](https://fptoj.com/problem/opt-cht-basic) | ⭐⭐ | Convex Hull Trick cơ bản | [Tối ưu DP](dp-optimization.md) |
| `opt-cht-fence` | [Hàng rào](https://fptoj.com/problem/opt-cht-fence) | ⭐⭐⭐ | Convex Hull Trick | [Tối ưu DP](dp-optimization.md) |
| `opt-cht-land` | [Mua đất](https://fptoj.com/problem/opt-cht-land) | ⭐⭐⭐ | Convex Hull Trick | [Tối ưu DP](dp-optimization.md) |
| `opt-bookshelf` | [Kệ sách](https://fptoj.com/problem/opt-bookshelf) | ⭐⭐ | Tối ưu DP theo phân hoạch | [Tối ưu DP](dp-optimization.md) |
| `opt-alien` | [Chia việc](https://fptoj.com/problem/opt-alien) | ⭐⭐⭐ | Alien's Trick cơ bản | [Tối ưu DP](dp-optimization.md) |
| `opt-alien-pro` | [Alien Nâng Cao](https://fptoj.com/problem/opt-alien-pro) | ⭐⭐⭐⭐⭐ | Alien's Trick nâng cao | [Tối ưu DP](dp-optimization.md) |
| `opt-slope-nondec` | [Biến đổi dãy không giảm (Slope Trick)](https://fptoj.com/problem/opt-slope-nondec) | ⭐⭐⭐ | Slope Trick cơ bản ($b_1 \le \dots \le b_N$) | [Tối ưu DP](dp-optimization.md) |
| `opt-slope-inc` | [Biến đổi dãy tăng nghiêm ngặt (Slope Trick)](https://fptoj.com/problem/opt-slope-inc) | ⭐⭐⭐⭐ | Slope Trick + biến đổi $a'_i = a_i - i$ | [Tối ưu DP](dp-optimization.md) |

---

## 9. Tổng kết quy trình lựa chọn tối ưu

```mermaid
graph TD
    A["Viết DP brute-force O(N^2) hoặc O(N^3)"] --> B{"Cost có dạng tuyến tính m*x + b?"}
    B -->|"Đúng"| C{"Độ đơn điệu của m và x?"}
    C -->|"m đơn điệu, x đơn điệu"| D["Convex Hull Trick Deque: O(N)"]
    C -->|"m đơn điệu, x bất kỳ"| E["Convex Hull Trick Binary Search: O(N log N)"]
    C -->|"m bất kỳ, x bất kỳ"| F["Li Chao Tree: O(N log C)"]
    B -->|"Sai"| G{"Ràng buộc phân hoạch và Bất đẳng thức Tứ giác?"}
    G -->|"Quy hoạch phân hoạch"| H["Divide & Conquer DP: O(KN log N)"]
    G -->|"Quy hoạch đoạn"| I["Knuth's Optimization: O(N^2)"]
```

Hãy thực hiện tuần tự việc viết lời giải quy hoạch động ngây thơ trước để kiểm nghiệm tính đúng đắn của công thức chuyển trạng thái, sau đó mới áp dụng các công cụ tối ưu toán học/hình học để nâng cao hiệu năng chạy chương trình.

---

**Bài trước:** [← Bài 92: Interval DP](interval-dp.md) | **Bài tiếp theo:** [Bài 94: Quy Hoạch Động SOS (Sum Over Subsets) →](sos-dp.md)
