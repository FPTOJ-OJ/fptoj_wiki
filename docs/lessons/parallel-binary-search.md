---
title: 'Tìm kiếm nhị phân song song'
description: 'Gom truy vấn theo điểm giữa và dùng chung một lượt xử lý sự kiện để tìm thời điểm đầu tiên thỏa điều kiện.'
---

# Bài 102: Tìm kiếm nhị phân song song

> **Tác giả:** FPTOJ Team<br>
> **Nội dung tham khảo từ:** Codeforces Blog, USACO Guide - Parallel Binary Search

---

## 1. Tìm mốc liên thông đầu tiên

Ban đầu có $N$ đỉnh và chưa có cạnh. Tại mốc $t$ ta thêm cạnh thứ $t$, với $1\le t\le M$. Mỗi truy vấn $(u,v)$ hỏi mốc đầu tiên hai đỉnh liên thông. Trả về $0$ nếu $u=v$, hoặc $-1$ nếu sau khi thêm hết cạnh hai đỉnh vẫn chưa liên thông.

Một khi $u$ và $v$ đã liên thông, việc thêm cạnh không thể tách chúng ra. Ta có thể tìm nhị phân theo thời gian. Nếu làm riêng từng truy vấn, mỗi lần thử mốc $t$ lại phải dựng một DSU chứa $t$ cạnh đầu. Tìm kiếm nhị phân song song gom những lần thử đó để dùng chung một lượt dựng DSU trong mỗi vòng.

## 2. Gom truy vấn theo mốc giữa

Mỗi truy vấn giữ đoạn ứng viên đóng $[L,R]$, ban đầu là $[1,M]$, và đáp án tạm `ans=-1`. Nếu $u=v$, gán `ans=0` và bỏ qua truy vấn.

1. Với mỗi truy vấn còn $L\le R$, tính `mid = (L+R)//2` rồi đưa chỉ số truy vấn vào `bucket[mid]`. Điều kiện $L\le R$ cho phép kiểm tra cả khi chỉ còn một mốc.
2. Khởi tạo lại DSU. Quét $t$ từ $1$ đến $M$, thêm cạnh thứ $t$ rồi xử lý các truy vấn trong `bucket[t]`.
3. Nếu hai đỉnh liên thông, lưu `ans=t` và đặt `R=t-1` để tìm một mốc sớm hơn. Nếu chúng chưa liên thông, đặt `L=t+1`.
4. Lặp lại cho đến khi tất cả các đoạn ứng viên đều rỗng.

### Ví dụ chạy từng vòng

Có sáu đỉnh. Bốn cạnh được thêm theo thứ tự $(1,2)$, $(3,4)$, $(2,3)$, $(4,5)$. Xét ba truy vấn $(1,2)$, $(1,4)$, $(1,6)$. Cả ba bắt đầu với $[1,4]$.

| Vòng | Mốc và truy vấn | Điều kiện tại mốc đó | Khoảng sau khi kiểm tra |
| --- | --- | --- | --- |
| 1 | Mốc 2, $(1,2)$ | Liên thông, lưu 2 | $[1,1]$ |
| 1 | Mốc 2, $(1,4)$ và $(1,6)$ | Chưa liên thông | Cả hai còn $[3,4]$ |
| 2 | Mốc 1, $(1,2)$ | Liên thông, thay 2 bằng 1 | Rỗng |
| 2 | Mốc 3, $(1,4)$ | Liên thông, lưu 3 | Rỗng |
| 2 | Mốc 3, $(1,6)$ | Chưa liên thông | $[4,4]$ |
| 3 | Mốc 4, $(1,6)$ | Chưa liên thông | Rỗng, giữ $-1$ |

Ở vòng 2, DSU bắt đầu lại từ đồ thị rỗng. Sau khi trả lời $(1,2)$ ở mốc 1, ta giữ cạnh vừa thêm và tiếp tục đến mốc 3 để xử lý hai truy vấn còn lại.

## 3. Tính đúng đắn và độ phức tạp

Khi xử lý `bucket[t]`, DSU chứa đúng $t$ cạnh đầu. Một lần kiểm tra loại được cả nửa khoảng nhờ tính đơn điệu. Khi khoảng rỗng, `ans` là mốc thỏa nhỏ nhất đã gặp, hoặc vẫn là $-1$ nếu không có mốc nào.

Với $Q$ truy vấn, mỗi vòng tốn $O(N)$ để khởi tạo lại DSU, $O(M)$ để duyệt các mốc và tối đa $M$ phép gộp cùng $Q$ phép kiểm tra. Tổng thời gian là $O(N+M+Q+(N+(M+Q)\alpha(N))\log(M+1))$ kể cả đọc dữ liệu. Bộ nhớ là $O(N+M+Q)$.

Có thể dùng Fenwick Tree hoặc Segment Tree thay DSU nếu áp dụng được các sự kiện theo thứ tự và điều kiện của mỗi truy vấn vẫn đơn điệu. Khi đó cần tính lại chi phí khởi tạo, cập nhật và kiểm tra.

## Code minh họa

### Tìm thời điểm sớm nhất hai đỉnh $(u_k, v_k)$ liên thông trên cây/đồ thị động

=== "C++"

    ```cpp
    #include <bits/stdc++.h>
    using namespace std;

    struct DSU {
        vector<int> p, sz;
        DSU(int n) { reset(n); }
        void reset(int n) {
            p.resize(n + 1);
            sz.assign(n + 1, 1);
            iota(p.begin(), p.end(), 0);
        }
        int find(int x) { return p[x] == x ? x : p[x] = find(p[x]); }
        void unite(int a, int b) {
            a = find(a); b = find(b);
            if (a == b) return;
            if (sz[a] < sz[b]) swap(a, b);
            p[b] = a; sz[a] += sz[b];
        }
        bool same(int a, int b) { return find(a) == find(b); }
    };

    int main() {
        ios_base::sync_with_stdio(false);
        cin.tie(nullptr);

        int n, m, q;
        cin >> n >> m >> q;
        vector<pair<int, int>> edges(m + 1);
        for (int i = 1; i <= m; i++) {
            cin >> edges[i].first >> edges[i].second;
        }
        vector<pair<int, int>> queries(q);
        for (int i = 0; i < q; i++) {
            cin >> queries[i].first >> queries[i].second;
        }

        vector<int> lo(q, 1), hi(q, m), ans(q, -1);
        // Trường hợp u == v liên thông ngay tại thời điểm 0
        for (int i = 0; i < q; i++) {
            if (queries[i].first == queries[i].second) {
                ans[i] = 0;
                hi[i] = 0;
            }
        }

        DSU dsu(n);
        vector<vector<int>> bucket(m + 1);

        // Chạy tối đa ceil(log2(m)) + 1 vòng tìm kiếm song song
        while (true) {
            bool changed = false;
            for (int t = 1; t <= m; t++) bucket[t].clear();
            for (int i = 0; i < q; i++) {
                if (lo[i] <= hi[i]) {
                    int mid = lo[i] + (hi[i] - lo[i]) / 2;
                    bucket[mid].push_back(i);
                    changed = true;
                }
            }
            if (!changed) break;

            dsu.reset(n);
            for (int t = 1; t <= m; t++) {
                dsu.unite(edges[t].first, edges[t].second);
                for (int idx : bucket[t]) {
                    if (dsu.same(queries[idx].first, queries[idx].second)) {
                        ans[idx] = t;
                        hi[idx] = t - 1;
                    } else {
                        lo[idx] = t + 1;
                    }
                }
            }
        }

        for (int i = 0; i < q; i++) {
            cout << ans[i] << "\n";
        }
        return 0;
    }
    ```

=== "Python"

    ```python
    import sys
    input = sys.stdin.readline

    class DSU:
        def __init__(self, n):
            self.n = n
            self.reset()

        def reset(self):
            self.p = list(range(self.n + 1))
            self.sz = [1] * (self.n + 1)

        def find(self, x):
            while self.p[x] != x:
                self.p[x] = self.p[self.p[x]]
                x = self.p[x]
            return x

        def unite(self, a, b):
            a, b = self.find(a), self.find(b)
            if a != b:
                if self.sz[a] < self.sz[b]:
                    a, b = b, a
                self.p[b] = a
                self.sz[a] += self.sz[b]

    def solve():
        n, m, q = map(int, input().split())
        edges = [(0, 0)] + [tuple(map(int, input().split())) for _ in range(m)]
        queries = [tuple(map(int, input().split())) for _ in range(q)]

        lo = [1] * q
        hi = [m] * q
        ans = [-1] * q
        for i, (u, v) in enumerate(queries):
            if u == v:
                ans[i] = 0
                hi[i] = 0

        dsu = DSU(n)
        while True:
            buckets = [[] for _ in range(m + 1)]
            any_left = False
            for i in range(q):
                if lo[i] <= hi[i]:
                    mid = (lo[i] + hi[i]) // 2
                    buckets[mid].append(i)
                    any_left = True
            if not any_left:
                break

            dsu.reset()
            for t in range(1, m + 1):
                u, v = edges[t]
                dsu.unite(u, v)
                for idx in buckets[t]:
                    qu, qv = queries[idx]
                    if dsu.find(qu) == dsu.find(qv):
                        ans[idx] = t
                        hi[idx] = t - 1
                    else:
                        lo[idx] = t + 1

        print("\n".join(map(str, ans)))

    if __name__ == "__main__":
        solve()
    ```

---

## 4. Lỗi thường gặp (SAI / ĐÚNG)

- **Quên reset cấu trúc dữ liệu đầu mỗi vòng:** Nếu không gọi `dsu.reset(n)` (hoặc `fill(bit, 0)`) trước vòng lặp `t = 1..M`, trạng thái từ vòng trước bị giữ nguyên khiến mọi truy vấn sai hoàn toàn.
- **Không xử lý trường hợp $t = 0$ hoặc vô nghiệm:** Khi $u = v$ ngay từ đầu (hoặc điều kiện thỏa ở thời điểm 0 trước mọi sự kiện), cần xử lý trước khi vào vòng lặp tìm kiếm trong `[1, M]`.
- **Dùng `vector<vector<int>>` cấp phát lại nhiều lần trong vòng `while`:** Để tiết kiệm bộ nhớ/thời gian, khai báo `bucket` kích thước $M+1$ ngoài vòng `while` rồi `.clear()` từng phần tử sau mỗi vòng (hoặc dùng danh sách liên kết chỉ số).

---

## 5. Bài tập luyện tập

### Bài tập trên FPTOJ

| Mã bài | Tên bài tập | Độ khó | Kiểu bài tập (Bản chất) | Bài học lý thuyết |
| :--- | :--- | :---: | :--- | :--- |
| `pbs-connect-time` | [Thời điểm liên thông (Parallel Binary Search)](https://fptoj.com/problem/pbs-connect-time) | ⭐⭐⭐ | Parallel BS + DSU cơ bản | [Parallel Binary Search](parallel-binary-search.md) |
| `pbs-meteors` | [Mưa sao băng (Parallel Binary Search)](https://fptoj.com/problem/pbs-meteors) | ⭐⭐⭐⭐ | Parallel BS + Fenwick Tree (BIT) | [Parallel Binary Search](parallel-binary-search.md) |
| `pbs-stamp-rally` | [Hành trình thu thập tem (Stamp Rally)](https://fptoj.com/problem/pbs-stamp-rally) | ⭐⭐⭐⭐ | Parallel BS + DSU đếm kích thước | [Parallel Binary Search](parallel-binary-search.md) |

### Bài tập tham khảo thêm

| Bài toán | Nền tảng | Độ khó | Ý tưởng |
| :--- | :--- | :---: | :--- |
| [SPOJ - METEORS](https://www.spoj.com/problems/METEORS/) | SPOJ | ⭐⭐⭐⭐ | Bài kinh điển: Fenwick Tree + Parallel Binary Search |
| [AtCoder AGC002 D - Stamp Rally](https://atcoder.jp/contests/agc002/tasks/agc002_d) | AtCoder | ⭐⭐⭐⭐ | DSU đếm số đỉnh đã thăm + Parallel Binary Search |
| [CSES - New Roads Queries](https://cses.fi/problemset/task/2101) | CSES | ⭐⭐⭐ | Có thể giải bằng Parallel BS + DSU hoặc Kruskal Reconstruction Tree |

---

**Bài trước:** [← Bài 101: Treap & PBDS](treap-pbds.md) | **Bài tiếp theo:** [Bài 103: Convex Hull Trick & Li Chao Tree →](convex-hull-trick.md)
