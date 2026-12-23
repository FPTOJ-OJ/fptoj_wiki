---
title: 'Segment Tree: Cây phân đoạn và truy vấn đoạn'
description: 'Học Segment Tree qua truy vấn tổng đoạn và cập nhật điểm. Có ví dụ chạy tay, cài đặt C++ và Python, cùng liên kết đến Lazy Propagation.'
---

# Bài 21: Segment Tree (cây phân đoạn)

> **Tác giả:** FPTOJ Team<br>
> **Nội dung tham khảo từ:** VNOI Wiki - Cây Phân Đoạn, CP-Algorithms

---

## 1. Bản chất vấn đề

**Segment Tree** (cây phân đoạn) chia mảng thành các đoạn lồng nhau. Mỗi nút lưu kết quả gộp của một đoạn. Khi một phần tử thay đổi, ta cập nhật lá tương ứng và tính lại các nút tổ tiên. Với truy vấn tổng đoạn và cập nhật điểm, mỗi thao tác tốn $O(\log N)$.

### Bài toán thực tế

Giả sử ta quản lý một lớp học gồm $N$ học sinh, mỗi học sinh có một điểm số tương ứng. Ta cần thực hiện liên tục hai loại yêu cầu sau:

1. **Truy vấn tổng:** Tính tổng điểm của các học sinh từ số $L$ đến số $R$.
2. **Cập nhật điểm:** Thay đổi điểm số của học sinh tại vị trí $pos$ thành giá trị mới $val$.

### So sánh các hướng tiếp cận

Nếu sử dụng các cấu trúc dữ liệu thông thường:

*   **Mảng tĩnh (Array):** 
    *   Mỗi thao tác cập nhật điểm chỉ tốn $O(1)$.
    *   Tuy nhiên, để tính tổng điểm đoạn $[L, R]$, ta cần duyệt qua các phần tử từ $L$ đến $R$, tốn $O(N)$ trong trường hợp xấu nhất. Với $Q$ câu hỏi, tổng thời gian sẽ là $O(Q \times N)$, gây ra hiện tượng quá thời gian giới hạn (TLE) khi $N, Q \approx 10^5$.
*   **Mảng cộng dồn (Prefix Sum):**
    *   Cho phép tính tổng đoạn trong $O(1)$ bằng công thức $S[R] - S[L-1]$.
    *   Tuy nhiên, khi có một phần tử tại vị trí $pos$ thay đổi, ta buộc phải cập nhật lại toàn bộ mảng cộng dồn từ vị trí $pos$ đến cuối mảng, tốn $O(N)$. Với nhiều thao tác cập nhật, độ phức tạp vẫn là $O(Q \times N)$.

**Segment Tree** (Cây phân đoạn) ra đời để cân bằng cả hai thao tác trên: mỗi thao tác truy vấn đoạn hoặc cập nhật điểm đều chỉ mất thời gian **$O(\log N)$**, sử dụng không gian bộ nhớ là $O(N)$ (cụ thể là cấp phát mảng kích thước $4N$).

```matplotlib
import math

N_vals = [100, 1000, 10000, 100000, 1000000]
labels = ['100', '1K', '10K', '100K', '1M']

arr_query = [n for n in N_vals]
arr_update = [1] * len(N_vals)
prefix_query = [1] * len(N_vals)
prefix_update = N_vals[:]
segtree_ops = [math.log2(n) for n in N_vals]

fig, axes = plt.subplots(1, 2, figsize=(12, 4.5))

axes[0].plot(labels, arr_query, 'o-', label='Mảng thường O(N)', linewidth=2, markersize=6)
axes[0].plot(labels, prefix_query, 's--', label='Prefix Sum O(1)', linewidth=2, markersize=6)
axes[0].plot(labels, segtree_ops, '^-', label='Segment Tree O(log N)', linewidth=2.5, markersize=6)
axes[0].set_title('Thời gian Truy vấn đoạn [L, R]', fontweight='bold')
axes[0].set_xlabel('Kích thước N')
axes[0].set_ylabel('Số bước (log scale)')
axes[0].set_yscale('log')
axes[0].legend(fontsize=8)
axes[0].grid(True, alpha=0.3)

axes[1].plot(labels, arr_update, 'o--', label='Mảng thường O(1)', linewidth=2, markersize=6)
axes[1].plot(labels, prefix_update, 's-', label='Prefix Sum O(N)', linewidth=2, markersize=6)
axes[1].plot(labels, segtree_ops, '^-', label='Segment Tree O(log N)', linewidth=2.5, markersize=6)
axes[1].set_title('Thời gian Cập nhật một phần tử', fontweight='bold')
axes[1].set_xlabel('Kích thước N')
axes[1].set_ylabel('Số bước (log scale)')
axes[1].set_yscale('log')
axes[1].legend(fontsize=8)
axes[1].grid(True, alpha=0.3)

plt.suptitle('Segment Tree cân bằng cả hai thao tác về O(log N)', fontsize=12, fontweight='bold')
plt.tight_layout()
```

---


## 2. Tư duy cốt lõi: Chia để trị trên cây nhị phân

Ý tưởng chủ đạo của Segment Tree là **tính toán trước và lưu trữ kết quả của các đoạn con** trong mảng gốc, sau đó kết hợp các kết quả này lại khi có yêu cầu truy vấn.

Với mảng gốc $a$ có kích thước $N$:

*   Nút gốc của cây quản lý toàn bộ mảng, tương ứng với đoạn $[0, N-1]$.
*   Tại mỗi nút quản lý đoạn $[start, end]$ (với $start < end$), ta chia đôi đoạn này thành hai nửa:
    *   Con trái quản lý nửa đầu: $[start, mid]$
    *   Con phải quản lý nửa sau: $[mid+1, end]$
    *   Với $mid = \lfloor \frac{start + end}{2} \rfloor$.
*   Quá trình chia đôi này diễn ra liên tục cho đến khi $start = end$. Lúc này, đoạn chỉ còn lại $1$ phần tử duy nhất, tương ứng với một nút lá trên cây quản lý phần tử $a[start]$.

Ví dụ với mảng $a = [2, 5, 3, 7, 1, 4, 6, 3]$ gồm $8$ phần tử:

```mermaid
graph TD
    n1["[0, 7] : 31"] --> n2["[0, 3] : 17"]
    n1 --> n3["[4, 7] : 14"]
    n2 --> n4["[0, 1] : 7"]
    n2 --> n5["[2, 3] : 10"]
    n3 --> n6["[4, 5] : 5"]
    n3 --> n7["[6, 7] : 9"]
    n4 --> n8["[0, 0] : 2"]
    n4 --> n9["[1, 1] : 5"]
    n5 --> n10["[2, 2] : 3"]
    n5 --> n11["[3, 3] : 7"]
    n6 --> n12["[4, 4] : 1"]
    n6 --> n13["[5, 5] : 4"]
    n7 --> n14["[6, 6] : 6"]
    n7 --> n15["[7, 7] : 3"]
```

---

## 3. Cấu trúc cây và Biểu diễn mảng

Segment Tree là một **cây nhị phân đầy đủ** (mọi nút trong đều có đúng $2$ con). Ta có thể biểu diễn cấu trúc cây này dưới dạng một mảng tĩnh $tree$ một chiều (1-indexed):

*   Nút gốc nằm ở chỉ số $1$ ($tree[1]$).
*   Nếu nút cha nằm ở chỉ số $i$, thì:
    *   Nút con trái nằm ở chỉ số $2i$.
    *   Nút con phải nằm ở chỉ số $2i + 1$.
*   If mảng gốc có kích thước $N$, ta sẽ sử dụng mảng $tree$ có kích thước tối đa là $4N$ phần tử để lưu trữ toàn bộ các nút của cây.

### Chứng minh toán học về kích thước mảng $4N$
Một câu hỏi phổ biến là tại sao chúng ta cần cấp phát mảng có kích thước $4N$ để lưu trữ Segment Tree của mảng có $N$ phần tử. Dưới đây là chứng minh toán học chi tiết:

1.  **Trường hợp lý tưởng ($N$ là lũy thừa của $2$):**
    Nếu $N = 2^h$ với $h \in \mathbb{N}$, Segment Tree sẽ là một cây nhị phân đầy đủ hoàn hảo (perfect binary tree) có chiều cao $h$.

    *   Số nút lá ở tầng cuối cùng là $N = 2^h$.
    *   Số nút trong là $N - 1 = 2^h - 1$.
    *   Tổng số nút trên cây là $2N - 1 = 2^{h+1} - 1$.
    Nếu sử dụng chỉ số mảng bắt đầu từ $1$, chỉ số của nút lớn nhất là $2N - 1$. Trong trường hợp này, kích thước mảng chỉ cần $2N$ là đủ.

2.  **Trường hợp tổng quát ($N$ không phải là lũy thừa của $2$):**
    Gọi $h$ là chiều cao nhỏ nhất của cây sao cho $2^h \geq N$. Theo định nghĩa, ta có:

    $$2^{h-1} < N \leq 2^h$$

    Khi đó, ta dựng một cây nhị phân đầy đủ hoàn hảo có chiều cao $h$ để bao phủ toàn bộ $N$ phần tử. Cây này sẽ có số lá là $2^h$.
    Các phần tử thực tế của mảng sẽ được điền vào các lá bên trái, còn các lá dư thừa ở bên phải sẽ được gán giá trị mặc định ($0$ đối với phép tính tổng).

    *   Chỉ số lớn nhất của nút lá trên cây nhị phân đầy đủ hoàn hảo này nằm ở tầng $h$, tương ứng với chỉ số lớn nhất là:

        $$2^{h+1} - 1$$

    *   Từ bất đẳng thức $N > 2^{h-1}$, nhân cả hai vế với $4$, ta được:

        $$4N > 4 \cdot 2^{h-1} = 2 \cdot 2^h = 2^{h+1}$$

    *   Do đó:

        $$\text{Chỉ số lớn nhất} = 2^{h+1} - 1 < 2^{h+1} < 4N$$

Như vậy, chỉ số lớn nhất của bất kỳ nút nào trên cây Segment Tree luôn nhỏ hơn $4N$. Việc cấp phát mảng kích thước $4N$ đảm bảo an toàn tuyệt đối và tránh lỗi vượt quá chỉ số mảng (out of bounds) trong mọi trường hợp.

---

## 4. Thao tác Truy vấn tổng đoạn $[L, R]$

Để tính tổng các phần tử trong khoảng $[L, R]$, ta thực hiện duyệt đệ quy từ nút gốc đi xuống. Tại mỗi nút quản lý đoạn $[start, end]$, có $3$ trường hợp xảy ra:

1.  **Đoạn quản lý nằm ngoài hoàn toàn đoạn truy vấn:**

    $$end < L \quad \text{hoặc} \quad R < start$$

    Trường hợp này, nút hiện tại không đóng góp gì vào tổng cần tìm. Ta lập tức trả về giá trị trung hòa (đối với phép cộng là $0$, đối với phép tìm cực tiểu là $+\infty$).

2.  **Đoạn quản lý nằm trong hoàn toàn đoạn truy vấn:**

    $$L \leq start \quad \text{và} \quad end \leq R$$

    Trường hợp này, toàn bộ các phần tử thuộc đoạn $[start, end]$ đều thuộc đoạn truy vấn. Ta trả về ngay giá trị $tree[node]$ mà không cần đi sâu xuống các con.

3.  **Đoạn quản lý giao một phần với đoạn truy vấn:**
    Ta chia đôi đoạn quản lý hiện tại bằng cách tính $mid = \lfloor \frac{start + end}{2} \rfloor$, sau đó gọi đệ quy tìm kiếm trên con trái (đoạn $[start, mid]$) và con phải (đoạn $[mid+1, end]$). Kết quả trả về là tổng của cả hai lượt đệ quy này.

### Chứng minh độ phức tạp truy vấn $O(\log N)$
Khi thực hiện truy vấn tổng đoạn trong khoảng $[L, R]$, thuật toán duyệt cây từ gốc xuống theo đệ quy. Chúng ta cần chứng minh rằng tại mỗi tầng (level) của cây, số lượng nút được duyệt qua không vượt quá $4$.

Độ phức tạp thời gian phụ thuộc vào số lượng **nút giao một phần**, vì chỉ các nút này mới sinh ra các lượt gọi đệ quy xuống tầng tiếp theo.

1.  Xét một tầng bất kỳ của cây Segment Tree. Các đoạn quản lý của các nút cùng một tầng là các đoạn rời nhau (disjoint) và phủ liên tiếp nhau.
2.  Vì đoạn truy vấn $[L, R]$ là một đoạn liên tục, nó chỉ có tối đa hai điểm biên là điểm đầu $L$ và điểm cuối $R$.
3.  Một nút quản lý $[start, end]$ giao một phần với $[L, R]$ khi và chỉ khi đoạn đó chứa điểm biên $L$ hoặc điểm biên $R$ (nhưng không bao phủ hoàn toàn $[L, R]$).
4.  Do các đoạn ở cùng một tầng rời nhau, tại mỗi tầng chỉ có tối đa $1$ nút chứa $L$ và tối đa $1$ nút chứa $R$.
5.  Như vậy, ở mỗi tầng, số lượng nút giao một phần tối đa là $2$.
6.  Từ mỗi nút giao một phần ở tầng $d$, chúng ta gọi đệ quy xuống tối đa $2$ con ở tầng $d+1$. Do đó, số lượng nút được ghé thăm ở tầng $d+1$ tối đa là $2 \times 2 = 4$.
7.  Vì chiều cao của cây Segment Tree là $h = \lceil \log_2 N \rceil$, tổng số nút được ghé thăm trên toàn bộ cây là:

    $$\text{Số nút ghé thăm} \leq 4h = O(\log N)$$

Do đó, độ phức tạp thời gian của hàm truy vấn luôn là $O(\log N)$.

### Minh họa Truy vấn đoạn $[2, 5]$ trên mảng $[2, 5, 3, 7, 1, 4, 6, 3]$

Sơ đồ dưới đây biểu thị trạng thái duyệt của hàm truy vấn:

```mermaid
graph TD
    n1["[0, 7] : 31<br/>(Giao một phần -> Chia đôi)"]
    n2["[0, 3] : 17<br/>(Giao một phần -> Chia đôi)"]
    n3["[4, 7] : 14<br/>(Giao một phần -> Chia đôi)"]
    n4["[0, 1] : 7<br/>(Nằm ngoài -> Trả về 0)"]
    n5["[2, 3] : 10<br/>(Nằm trong -> Trả về 10)"]
    n6["[4, 5] : 5<br/>(Nằm trong -> Trả về 5)"]
    n7["[6, 7] : 9<br/>(Nằm ngoài -> Trả về 0)"]
    
    n1 --> n2
    n1 --> n3
    n2 --> n4
    n2 --> n5
    n3 --> n6
    n3 --> n7
```

#### Trace chi tiết từng bước đệ quy của hàm `query(node, start, end, L, R)` với $L = 2, R = 5$:

| Bước | Lời gọi hàm | Trạng thái đoạn so với $[2, 5]$ | Kết quả trả về |
|:---:|:---|:---|:---|
| 1 | `query(node=1, 0, 7, 2, 5)` | Giao một phần ($0 < 2$ và $7 > 5$) | `query(2, 0, 3, 2, 5)` + `query(3, 4, 7, 2, 5)` = $10 + 5 = 15$ |
| 2a | `query(node=2, 0, 3, 2, 5)` | Giao một phần ($0 < 2$) | `query(4, 0, 1, 2, 5)` + `query(5, 2, 3, 2, 5)` = $0 + 10 = 10$ |
| 3a | `query(node=4, 0, 1, 2, 5)` | Nằm ngoài hoàn toàn ($1 < 2$) | $0$ |
| 3b | `query(node=5, 2, 3, 2, 5)` | Nằm trong hoàn toàn ($2 \geq 2$ và $3 \leq 5$) | $tree[5] = 10$ |
| 2b | `query(node=3, 4, 7, 2, 5)` | Giao một phần ($7 > 5$) | `query(6, 4, 5, 2, 5)` + `query(7, 6, 7, 2, 5)` = $5 + 0 = 5$ |
| 3c | `query(node=6, 4, 5, 2, 5)` | Nằm trong hoàn toàn ($4 \geq 2$ và $5 \leq 5$) | $tree[6] = 5$ |
| 3d | `query(node=7, 6, 7, 2, 5)` | Nằm ngoài hoàn toàn ($6 > 5$) | $0$ |

---

## 5. Thao tác Cập nhật điểm $a[pos] = val$

Khi điểm số tại vị trí $pos$ thay đổi, ta cần cập nhật lại giá trị lưu trữ của toàn bộ các nút trên cây có chứa vị trí $pos$ này (tổng cộng $O(\log N)$ nút trên đường đi từ lá lên gốc).

### Minh họa cập nhật $a[3] = 10$ (thay đổi giá trị tại $pos = 3$ từ $7$ thành $10$)

Đường đi của quá trình cập nhật dọc theo cây được làm nổi bật như sau:

```mermaid
graph TD
    n1["[0, 7] : 31 -> 34"]
    n2["[0, 3] : 17 -> 20"]
    n3["[4, 7] : 14 (Không đổi)"]
    n4["[0, 1] : 7 (Không đổi)"]
    n5["[2, 3] : 10 -> 13"]
    n6["[2, 2] : 3 (Không đổi)"]
    n7["[3, 3] : 7 -> 10"]
    
    n1 --> n2
    n1 --> n3
    n2 --> n4
    n2 --> n5
    n5 --> n6
    n5 --> n7
```

---

## 6. Cài đặt Cây Segment Tree cơ bản

Dưới đây là mã nguồn cài đặt đầy đủ của Segment Tree hỗ trợ cập nhật điểm và truy vấn tổng đoạn:

=== "C++"

    ```cpp
    #include <iostream>
    #include <vector>

    using namespace std;

    class SegmentTree {
    private:
        int n;
        vector<long long> tree;

        // Xây dựng cây phân đoạn - O(N)
        void build(int node, int start, int end, const vector<int>& a) {
            if (start == end) {
                tree[node] = a[start];
                return;
            }
            int mid = (start + end) / 2;
            build(2 * node, start, mid, a);
            build(2 * node + 1, mid + 1, end, a);
            tree[node] = tree[2 * node] + tree[2 * node + 1];
        }

        // Truy vấn tổng đoạn [l, r] - O(log N)
        long long query(int node, int start, int end, int l, int r) {
            if (r < start || end < l) {
                return 0; // Trả về giá trị trung hòa của phép cộng
            }
            if (l <= start && end <= r) {
                return tree[node]; // Nằm hoàn toàn trong đoạn truy vấn
            }
            int mid = (start + end) / 2;
            long long left_sum = query(2 * node, start, mid, l, r);
            long long right_sum = query(2 * node + 1, mid + 1, end, l, r);
            return left_sum + right_sum;
        }

        // Cập nhật điểm: a[pos] = val - O(log N)
        void update(int node, int start, int end, int pos, long long val) {
            if (start == end) {
                tree[node] = val;
                return;
            }
            int mid = (start + end) / 2;
            if (pos <= mid) {
                update(2 * node, start, mid, pos, val);
            } else {
                update(2 * node + 1, mid + 1, end, pos, val);
            }
            tree[node] = tree[2 * node] + tree[2 * node + 1];
        }

    public:
        SegmentTree(const vector<int>& a) {
            n = a.size();
            tree.assign(4 * n, 0);
            build(1, 0, n - 1, a);
        }

        long long query(int l, int r) {
            return query(1, 0, n - 1, l, r);
        }

        void update(int pos, long long val) {
            update(1, 0, n - 1, pos, val);
        }
    };

    int main() {
        ios_base::sync_with_stdio(false);
        cin.tie(NULL);

        int n, q;
        if (!(cin >> n >> q)) return 0;

        vector<int> a(n);
        for (int i = 0; i < n; i++) {
            cin >> a[i];
        }

        SegmentTree st(a);

        while (q--) {
            int type;
            cin >> type;
            if (type == 1) {
                int pos;
                long long val;
                cin >> pos >> val;
                st.update(pos - 1, val); // Chuyển đổi sang 0-indexed
            } else if (type == 2) {
                int l, r;
                cin >> l >> r;
                cout << st.query(l - 1, r - 1) << "\n";
            }
        }
        return 0;
    }
    ```

=== "Python"

    ```python
    import sys

    class SegmentTree:
        def __init__(self, a):
            self.n = len(a)
            self.tree = [0] * (4 * self.n)
            self._build(1, 0, self.n - 1, a)

        def _build(self, node, start, end, a):
            """Khởi tạo cây phân đoạn - O(N)"""
            if start == end:
                self.tree[node] = a[start]
                return
            mid = (start + end) // 2
            self._build(2 * node, start, mid, a)
            self._build(2 * node + 1, mid + 1, end, a)
            self.tree[node] = self.tree[2 * node] + self.tree[2 * node + 1]

        def query(self, node, start, end, l, r):
            """Truy vấn tổng đoạn [l, r] - O(log N)"""
            if r < start or end < l:
                return 0
            if l <= start and end <= r:
                return self.tree[node]
            mid = (start + end) // 2
            left_sum = self.query(2 * node, start, mid, l, r)
            right_sum = self.query(2 * node + 1, mid + 1, end, l, r)
            return left_sum + right_sum

        def update(self, node, start, end, pos, val):
            """Cập nhật phần tử: a[pos] = val - O(log N)"""
            if start == end:
                self.tree[node] = val
                return
            mid = (start + end) // 2
            if pos <= mid:
                self.update(2 * node, start, mid, pos, val)
            else:
                self.update(2 * node + 1, mid + 1, end, pos, val)
            self.tree[node] = self.tree[2 * node] + self.tree[2 * node + 1]


    def main():
        input = sys.stdin.read
        data = input().split()
        if not data:
            return
        
        n = int(data[0])
        q = int(data[1])
        
        a = [int(x) for x in data[2:2+n]]
        st = SegmentTree(a)
        
        idx = 2 + n
        out = []
        for _ in range(q):
            type_q = int(data[idx])
            if type_q == 1:
                pos = int(data[idx+1])
                val = int(data[idx+2])
                st.update(1, 0, n - 1, pos - 1, val)
                idx += 3
            else:
                l = int(data[idx+1])
                r = int(data[idx+2])
                res = st.query(1, 0, n - 1, l - 1, r - 1)
                out.append(str(res))
                idx += 3
                
        print("\n".join(out))

    if __name__ == "__main__":
        main()
    ```

---

## 7. Biến thể: Segment Tree áp dụng cho Min/Max

Để tìm min trên đoạn, đổi phép gộp từ cộng sang `min`. Khi nút nằm ngoài đoạn truy vấn, trả về $+\infty$ để phép gộp bỏ qua kết quả đó. Với truy vấn max, dùng `max` và $-\infty$. Cách dựng cây, tách truy vấn và cập nhật điểm vẫn giống ví dụ tính tổng.

---

## 8. Kỹ thuật Lazy Propagation (Trì hoãn Cập nhật đoạn)

Nếu mỗi lệnh cộng vào cả đoạn $[L,R]$, cập nhật từng điểm phải đi xuống lá $R-L+1$ lần. Với Lazy Propagation, một nút được phủ kín cập nhật tổng ngay bằng lượng cộng nhân với độ dài đoạn và ghi một nhãn để áp dụng cho các con khi cần. Xem ví dụ chạy tay và cài đặt trong bài [Lazy Propagation](improved-seg-tree.md).

## 9. Cấu trúc Cây Phân Đoạn Bền Vững (Persistent Segment Tree)

Nếu một truy vấn phải đọc lại trạng thái cũ sau nhiều lần cập nhật, lưu một gốc cho mỗi phiên bản. Khi cập nhật điểm, phiên bản mới chỉ tạo các nút trên đường từ gốc đến lá cần đổi và dùng chung những nhánh còn lại. Xem cách sao chép đường đi và truy vấn phiên bản trong bài [Persistent Segment Tree](persistent-segment-tree.md).

---

## 10. Segment Tree 2 Chiều (2D Segment Tree)

### Bài toán thực tế
Cho một ma trận kích thước $N \times M$. Ta cần thực hiện:

*   Truy vấn tổng các phần tử trong hình chữ nhật con giới hạn bởi góc trái trên $(x_1, y_1)$ và góc phải dưới $(x_2, y_2)$.
*   Cập nhật phần tử tại một điểm $(x, y) = val$.

### Ý tưởng cốt lõi: "Cây lồng cây"
Ta xây dựng một Segment Tree theo chiều dọc (quản lý các hàng từ $0$ đến $N-1$). Tại mỗi nút của cây dọc này, thay vì lưu một giá trị số, ta lưu trữ **một cây Segment Tree theo chiều ngang** quản lý các cột từ $0$ đến $M-1$.

*   Để cập nhật điểm $(x, y) = val$, ta duyệt tìm các nút quản lý hàng $x$ trên Segment Tree hàng, tại mỗi nút đi qua ta tiến hành cập nhật giá trị cột $y$ tương ứng trong cây con cột.
*   Độ phức tạp cho mỗi lần cập nhật hoặc truy vấn là $O(\log N \times \log M)$.

---

## 11. Tóm tắt Độ phức tạp

Dưới đây là bảng tổng kết độ phức tạp về thời gian và không gian của các biến thể Segment Tree:

| Cấu trúc dữ liệu | Cập nhật điểm | Cập nhật đoạn | Truy vấn đoạn | Không gian bộ nhớ |
|:---|:---:|:---:|:---:|:---:|
| **Segment Tree Cơ bản** | $O(\log N)$ | $O(N \log N)$ | $O(\log N)$ | $O(N)$ (cần mảng $4N$) |
| **Lazy Segment Tree** | $O(\log N)$ | $O(\log N)$ | $O(\log N)$ | $O(N)$ (cần $2$ mảng $4N$) |
| **Persistent Segment Tree** | $O(\log N)$ | — | $O(\log N)$ | $O(N + Q \log N)$ |
| **2D Segment Tree** | $O(\log N \log M)$ | — | $O(\log N \log M)$ | $O(N \times M)$ (cần mảng $16NM$) |

---

## 12. Khi nào dùng Segment Tree so với Fenwick Tree (BIT)?

Cả hai cấu trúc dữ liệu đều có độ phức tạp thời gian cực kỳ tối ưu, tuy nhiên ta cần cân nhắc sử dụng tùy theo yêu cầu cụ thể:

*   **Nên dùng Fenwick Tree (BIT) khi:**
    *   Bài toán chỉ yêu cầu tính tổng/tích đoạn (các phép toán có tính chất nghịch đảo).
    *   Yêu cầu tiết kiệm bộ nhớ tối đa ($O(N)$ tuyệt đối).
    *   Cần tốc độ thực thi nhanh và code ngắn gọn dễ cài đặt.
*   **Nên dùng Segment Tree khi:**
    *   Phép toán cần gộp không có tính chất nghịch đảo (ví dụ: tìm giá trị nhỏ nhất/lớn nhất đoạn, tìm ước chung lớn nhất đoạn).
    *   Yêu cầu cập nhật một khoảng đoạn giá trị (Lazy Propagation).
    *   Yêu cầu lưu trữ các phiên bản lịch sử của dữ liệu (Persistent Segment Tree).

---

## 12.5 Lỗi thường gặp

**SAI — Quên cấp phát mảng $4N$:**
```cpp
// SAI: vector<long long> tree(n);          // thiếu chỗ -> ghi đè bộ nhớ, RE/WA
// ĐÚNG:
vector<long long> tree(4 * n);             // luôn cấp 4N cho segment tree đệ quy
```
Lý do $4N$ (đã chứng minh ở mục 3): cây lệch khi $N$ không phải lũy thừa của 2, chỉ số nút có thể tới gần $4N$.

**SAI — Nhầm 0-index / 1-index:** Code cây trong bài dùng đoạn $[0, n-1]$ (0-indexed) nhưng input thường cho vị trí 1-indexed. Quên `pos - 1`, `l - 1`, `r - 1` khi gọi `update`/`query` → lệch 1 ô, WA toàn bộ. Quy ước: chuyển ngay ở `main` như code mẫu (`st.update(pos - 1, val)`).

**SAI — Quên `pushDown` trước khi xuống con:** Trong Lazy ST, nếu `rangeUpdate`/`query` không gọi `pushDown(node, start, end)` ngay đầu hàm, nút con còn giữ giá trị cũ → kết quả sai sau vài lần cập nhật đoạn. Kiểm tra: mọi hàm đệ quy lazy đều bắt đầu bằng `pushDown`.

**SAI — Dùng giá trị trung hòa sai cho min/max:**
```cpp
// SAI (truy vấn min):  if (r < start || end < l) return 0;      // 0 < mọi đáp án -> min luôn = 0!
// ĐÚNG (truy vấn min): if (r < start || end < l) return INT_MAX; // trung hòa của min
// ĐÚNG (truy vấn max): ... return INT_MIN;
// ĐÚNG (truy vấn tổng): ... return 0;
```
Nhớ cặp đôi: phép gộp `+` đi với `0`; `min` đi với `+∞`; `max` đi với `-∞`; `gcd` đi với `0`.

---

## 13. Bài tập luyện tập

| Mã bài | Tên bài tập | Độ khó | Kiểu bài tập (Bản chất) |
|---|---|---|---|
| [`st-sum-query`](https://fptoj.com/problem/st-sum-query) | Truy Vấn Tổng Đoạn | ⭐ | Segment Tree tính tổng cơ bản |
| [`st-min-query`](https://fptoj.com/problem/st-min-query) | Truy Vấn Nhỏ Nhất Đoạn | ⭐⭐ | Segment Tree tìm cực tiểu |
| [`st-max-query`](https://fptoj.com/problem/st-max-query) | Truy Vấn Lớn Nhất Đoạn | ⭐⭐ | Segment Tree tìm cực đại |
| [`st-gcd-query`](https://fptoj.com/problem/st-gcd-query) | Truy Vấn Ước Chung Lớn Nhất | ⭐⭐ | Segment Tree tìm GCD |
| [`st-count-min`](https://fptoj.com/problem/st-count-min) | Tìm Min Và Đếm Tần Suất | ⭐⭐ | Lưu thông tin phức hợp tại mỗi node |
| [`st-kth-zero`](https://fptoj.com/problem/st-kth-zero) | Tìm Số Không Thứ K | ⭐⭐⭐ | Đi trên cây Segment Tree (Binary Search) |
| [`st-inverse-count`](https://fptoj.com/problem/st-inverse-count) | Đếm Số Cặp Nghịch Thế | ⭐⭐⭐ | Ứng dụng Segment Tree đếm xuôi |
| [`st-range-add`](https://fptoj.com/problem/st-range-add) | Cập Nhật Đoạn Cộng Giá Trị | ⭐⭐⭐ | Lazy Propagation cộng đoạn, truy vấn điểm |
| [`st-range-sum`](https://fptoj.com/problem/st-range-sum) | Cộng Đoạn Và Tính Tổng | ⭐⭐⭐ | Lazy Propagation đầy đủ (cộng & tính tổng) |
| [`st-range-min`](https://fptoj.com/problem/st-range-min) | Cộng Đoạn Và Tìm Nhỏ Nhất | ⭐⭐⭐ | Lazy Propagation cộng & tìm cực tiểu |
| [`st-range-set`](https://fptoj.com/problem/st-range-set) | Gán Đoạn Và Tính Tổng | ⭐⭐⭐ | Lazy Propagation gán trị & tính tổng |
| [`st-range-set-min`](https://fptoj.com/problem/st-range-set-min) | Gán Đoạn Và Tìm Nhỏ Nhất | ⭐⭐⭐ | Lazy Propagation gán trị & tìm cực tiểu |
| [`st-distinct-cnt`](https://fptoj.com/problem/st-distinct-cnt) | Đếm Giá Trị Phân Biệt Đoạn | ⭐⭐⭐ | Kết hợp Offline Queries & Segment Tree |
| [`st-max-subarray`](https://fptoj.com/problem/st-max-subarray) | Đoạn Con Tổng Lớn Nhất | ⭐⭐⭐⭐ | Quản lý tiền tố, hậu tố cực đại tại mỗi node |
| [`st-persistent-kth`](https://fptoj.com/problem/st-persistent-kth) | Tìm Phần Tử Nhỏ Thứ K | ⭐⭐⭐⭐ | Cây phân đoạn bền vững (Persistent Segment Tree) |

---

## 14. Tài liệu tham khảo

*   [CP-Algorithms - Segment Tree](https://cp-algorithms.com/data_structures/segment_tree.html)
*   [VNOI Wiki - Cây Phân Đoạn](https://wiki.vnoi.info/algo/data-structures/segment-tree-basic)
*   [Codeforces - Efficient Segment Trees](https://codeforces.com/blog/entry/18051)
*   [YouTube - Segment Tree Playlist (takeuforward)](https://www.youtube.com/playlist?list=PLtfqa971vD5GTQjH9U0H6kiq9cQlFFa5k)

**Bài liên quan:**

*   [Bài 16: Heap (Hàng đợi ưu tiên)](heap.md)
*   [Bài 17: DSU (Gộp tập hợp)](dsu.md)
*   [Bài 23: Fenwick Tree (Cây chỉ số nhị phân)](fenwick-tree.md)

---

**Bài trước:** [← Bài 20: Trie](trie.md) | **Bài tiếp theo:** [Bài 22: Cải Tiến Segment Tree →](improved-seg-tree.md)
