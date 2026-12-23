---
title: 'DSU Rollback: Hoàn tác gộp tập hợp'
description: 'Cài DSU Rollback bằng stack và union by size, rồi kết hợp với Segment Tree theo thời gian để trả lời truy vấn liên thông khi thêm, xóa cạnh.'
---

# Bài 18: DSU Rollback và truy vấn liên thông động

> **Tác giả:** FPTOJ Team<br>
> **Nội dung tham khảo từ:** CP-Algorithms - DSU with Rollback

---

## 1. Bản chất vấn đề

### Bài toán: Kiểm tra liên thông theo thời gian

**DSU Rollback** mở rộng [DSU](dsu.md) bằng một stack lịch sử. Khi gộp hai tập, lưu cha và kích thước cũ cần khôi phục. Khi quay lui, lấy thay đổi mới nhất ra khỏi stack. Lưu độ dài stack trước khi vào một nhánh giúp khôi phục đúng trạng thái lúc rời nhánh đó.

Chẳng hạn, sau `unite(1,2)` rồi `unite(2,3)`, hoàn tác một lần sẽ giữ $1$ và $2$ cùng tập nhưng tách $3$ ra. Để xử lý lệnh xóa một cạnh bất kỳ trong dãy truy vấn, bài dùng Segment Tree theo thời gian và hoàn tác các phép gộp trong thứ tự ngược lúc DFS quay lui.

Cho $N$ đỉnh, thực hiện $Q$ truy vấn theo thời gian:

- **Type 1:** Thêm cạnh $(u, v)$ tại thời điểm $t$.
- **Type 2:** Xóa cạnh $(u, v)$ tại thời điểm $t$.
- **Type 3:** Kiểm tra $u$ và $v$ có liên thông tại thời điểm $t$ không.

**DSU thường** không hỗ trợ xóa cạnh (không hoàn tác gộp).

**DSU Rollback:** Hỗ trợ **hoàn tác** (undo) thao tác gộp gần nhất $\Rightarrow$ giải quyết offline bằng Divide & Conquer trên thời gian.

### So sánh

| Cấu trúc | Gộp | Tìm | Hoàn tác |
|----------|-----|-----|----------|
| DSU thường | $O(\alpha(N))$ | $O(\alpha(N))$ | Không |
| **DSU Rollback** | $O(\log N)$ | $O(\log N)$ | $O(1)$ |

---

## 2. Tư duy cốt lõi

### Ý tưởng: Không dùng path compression

DSU Rollback **không dùng path compression** (vì khó hoàn tác). Thay vào đó, chỉ dùng **union by size/rank**.

Khi gộp 2 tập, lưu lại:

- Đỉnh nào bị thay đổi (root cũ).
- Kích thước nào bị thay đổi.

Để hoàn tác: khôi phục root và kích thước.

### Trace chi tiết

**5 đỉnh:** 1, 2, 3, 4, 5

| Bước | Thao tác | Gộp | Lưu trạng thái | parent[] | size[] |
|------|----------|-----|----------------|----------|--------|
| 0 | — | — | — | $[1,2,3,4,5]$ | $[1,1,1,1,1]$ |
| 1 | Gộp(1,2) | root 2→1 | $(2, \text{parent}[2]=2, \text{size}[1]=1)$ | $[1,1,3,4,5]$ | $[2,1,1,1,1]$ |
| 2 | Gộp(3,4) | root 4→3 | $(4, \text{parent}[4]=4, \text{size}[3]=1)$ | $[1,1,3,3,5]$ | $[2,1,2,1,1]$ |
| 3 | Gộp(1,3) | root 3→1 | $(3, \text{parent}[3]=3, \text{size}[1]=2)$ | $[1,1,1,3,5]$ | $[4,1,2,1,1]$ |
| 4 | **Undo** bước 3 | Khôi phục 3 | | $[1,1,3,3,5]$ | $[2,1,2,1,1]$ |

**Kiểm tra liên thông:** `find(1) == find(4)`?

- Trước undo: có (cùng root 1).
- Sau undo bước 3: không (root 1 ≠ root 3).

---

## 3. Phân tích tính đúng đắn

### Tại sao không dùng path compression?

Path compression thay đổi **nhiều** parent trong 1 lần `find`. Để hoàn tác, cần lưu tất cả thay đổi → tốn bộ nhớ và thời gian.

Chỉ dùng union by size: mỗi lần gộp chỉ thay đổi **1** parent $\Rightarrow$ hoàn tác $O(1)$.

### Chiều cao cây

Với union by size (không path compression), chiều cao cây tối đa $O(\log N)$. Do đó `find` là $O(\log N)$.

---

## 4. Đánh giá độ phức tạp

| Thao tác | Thời gian |
|----------|-----------|
| Find | $O(\log N)$ |
| Gộp | $O(\log N)$ |
| Hoàn tác | $O(1)$ |

---

## Code minh họa

=== "C++"

    ```cpp
    #include <bits/stdc++.h>
    using namespace std;

    struct DSU_Rollback {
        vector<int> parent, sz; // parent: gốc; sz: kích thước cụm (để union by size)
        stack<tuple<int,int,int>> history; // (b, parent cũ của b, size cũ của a)
        int components; // Số cụm hiện tại

        DSU_Rollback(int n) : parent(n + 1), sz(n + 1, 1), components(n) {
            iota(parent.begin(), parent.end(), 0); // Bước 0: mỗi đỉnh một cụm
        }

        int find(int v) {
            while (v != parent[v]) v = parent[v]; // Bước 1: leo lên gốc, KHÔNG nén đường
            return v;
        }

        bool unite(int a, int b) {
            a = find(a); // Bước 2: tìm gốc 2 bên
            b = find(b);
            if (a == b) {
                history.push({-1, -1, -1}); // Bước 3: cùng cụm -> đẩy mốc rỗng giữ nhịp undo
                return false;
            }
            if (sz[a] < sz[b]) swap(a, b); // Bước 4: a luôn là cụm to hơn
            // Bước 5: gộp b vào a, lưu (b, parent cũ, size cũ của a) để undo
            history.push({b, parent[b], sz[a]});
            parent[b] = a;
            sz[a] += sz[b];
            components--; // Bước 6: mất đi 1 cụm
            return true;
        }

        void rollback() {
            auto [b, old_parent, old_sz_a] = history.top(); // Bước 7: lấy mốc gần nhất
            history.pop();
            if (b == -1) return; // Bước 8: mốc rỗng -> không có gì để gỡ
            sz[parent[b]] = old_sz_a; // Bước 9: khôi phục size của a (parent[b] vẫn là a)
            parent[b] = old_parent; // Bước 10: tách b về gốc cũ
            components++; // Bước 11: tăng lại số cụm
        }
    };

    int main() {
        ios_base::sync_with_stdio(false);
        cin.tie(NULL);

        int n, q;
        cin >> n >> q;

        DSU_Rollback dsu(n);

        while (q--) {
            int type;
            cin >> type;
            if (type == 1) {
                int u, v;
                cin >> u >> v;
                dsu.unite(u, v);
            } else if (type == 2) {
                dsu.rollback();
            } else {
                int u, v;
                cin >> u >> v;
                cout << (dsu.find(u) == dsu.find(v) ? "YES" : "NO") << "\n";
            }
        }
        return 0;
    }
    ```

=== "Python"

    ```python
    import sys
    input = sys.stdin.readline

    class DSURollback:
        def __init__(self, n):
            self.parent = list(range(n + 1))
            self.sz = [1] * (n + 1)
            self.history = []
            self.components = n

        def find(self, v):
            while v != self.parent[v]:
                v = self.parent[v]
            return v

        def unite(self, a, b):
            a = self.find(a)
            b = self.find(b)
            if a == b:
                self.history.append((-1, -1, -1))
                return False
            if self.sz[a] < self.sz[b]:
                a, b = b, a
            self.history.append((b, self.parent[b], self.sz[a]))
            self.parent[b] = a
            self.sz[a] += self.sz[b]
            self.components -= 1
            return True

        def rollback(self):
            b, old_parent, old_sz_a = self.history.pop()
            if b == -1:
                return
            self.sz[self.parent[b]] = old_sz_a
            self.parent[b] = old_parent
            self.components += 1

    n, q = map(int, input().split())
    dsu = DSURollback(n)

    for _ in range(q):
        parts = list(map(int, input().split()))
        if parts[0] == 1:
            dsu.unite(parts[1], parts[2])
        elif parts[0] == 2:
            dsu.rollback()
        else:
            print("YES" if dsu.find(parts[1]) == dsu.find(parts[2]) else "NO")
    ```

---

## 5. Ứng dụng: Dynamic Connectivity (Segment Tree trên thời gian)

Để giải các bài thêm cạnh, xóa cạnh và hỏi liên thông offline (`dsur-timeline`, `dsur-online`), mỗi cạnh tồn tại trên đoạn thời gian $[l, r]$ được gắn vào tối đa $O(\log Q)$ nút của Segment Tree trên trục thời gian $[1, Q]$. Sau đó DFS từ gốc đến các lá: khi đi xuống một nút, `unite` toàn bộ cạnh tại nút đó; tại lá $t$, trả lời truy vấn thời điểm $t$; khi quay lui khỏi nút, `rollback` về đúng `snapshot` trước đó.

> **Cách dựng các đoạn $[l, r]$ từ sự kiện:** Lưu `map<pair<int,int>, int> active` ghi nhận thời điểm bắt đầu `t` khi cạnh $(u, v)$ (với $u < v$) được thêm vào. Khi gặp lệnh xóa tại `t2`, đưa `(u, v)` vào đoạn `[t, t2 - 1]` rồi xóa khỏi `active`. Cuối timeline, mọi cạnh còn sót trong `active` vẫn tồn tại tới hết `q`, nên đưa vào đoạn `[t, q]`.

=== "C++"

    ```cpp
    // Segment Tree trên thời gian kết hợp DSU_Rollback: O((N + Q) log Q log N)
    struct DynConn {
        int q;
        DSU_Rollback dsu;
        vector<vector<pair<int,int>>> seg;
        vector<pair<int,int>> queries; // {-1, -1} nếu tại thời điểm t không có query
        vector<string> ans;

        DynConn(int n, int q) : q(q), dsu(n), seg(4 * q + 4), queries(q + 1, {-1, -1}) {}

        void addEdge(int node, int lo, int hi, int l, int r, pair<int,int> e) {
            if (r < lo || hi < l) return;
            if (l <= lo && hi <= r) { seg[node].push_back(e); return; }
            int mid = (lo + hi) / 2;
            addEdge(2 * node, lo, mid, l, r, e);
            addEdge(2 * node + 1, mid + 1, hi, l, r, e);
        }

        void dfs(int node, int lo, int hi) {
            int snap = dsu.history.size();
            for (auto [u, v] : seg[node]) dsu.unite(u, v);
            if (lo == hi) {
                auto [u, v] = queries[lo];
                if (u != -1) ans.push_back(dsu.find(u) == dsu.find(v) ? "YES" : "NO");
            } else {
                int mid = (lo + hi) / 2;
                dfs(2 * node, lo, mid);
                dfs(2 * node + 1, mid + 1, hi);
            }
            while ((int)dsu.history.size() > snap) dsu.rollback();
        }
    };

    // Minh họa thu thập sự kiện (type 1: add, type 2: remove, type 3: query):
    // map<pair<int,int>, int> active;
    // for (int t = 1; t <= q; t++) {
    //     int type, u, v; cin >> type >> u >> v;
    //     if (u > v) swap(u, v);
    //     if (type == 1) active[{u, v}] = t;
    //     else if (type == 2) { dc.addEdge(1, 1, q, active[{u, v}], t - 1, {u, v}); active.erase({u, v}); }
    //     else dc.queries[t] = {u, v};
    // }
    // for (auto &[e, start] : active) dc.addEdge(1, 1, q, start, q, e);
    // dc.dfs(1, 1, q);
    ```

=== "Python"

    ```python
    # Segment Tree trên thời gian kết hợp DSURollback: O((N + Q) log Q log N)
    class DynConn:
        def __init__(self, n, q):
            self.q = q
            self.dsu = DSURollback(n)
            self.seg = [[] for _ in range(4 * q + 4)]
            self.queries = [None] * (q + 1)
            self.ans = []

        def add_edge(self, node, lo, hi, l, r, e):
            if r < lo or hi < l:
                return
            if l <= lo and hi <= r:
                self.seg[node].append(e)
                return
            mid = (lo + hi) // 2
            self.add_edge(2 * node, lo, mid, l, r, e)
            self.add_edge(2 * node + 1, mid + 1, hi, l, r, e)

        def dfs(self, node, lo, hi):
            snap = len(self.dsu.history)
            for u, v in self.seg[node]:
                self.dsu.unite(u, v)
            if lo == hi:
                if self.queries[lo] is not None:
                    u, v = self.queries[lo]
                    self.ans.append("YES" if self.dsu.find(u) == self.dsu.find(v) else "NO")
            else:
                mid = (lo + hi) // 2
                self.dfs(2 * node, lo, mid)
                self.dfs(2 * node + 1, mid + 1, hi)
            while len(self.dsu.history) > snap:
                self.dsu.rollback()
    ```

---

## 6. Lỗi thường gặp (SAI / ĐÚNG)

### Lỗi 1: Quên đẩy mốc khi `a == b`

**SAI:** `unite` cùng cụm mà không push → số lần `rollback()` lệch khỏi số lần `unite()`.

```cpp
// SAI: bỏ qua, stack ngắn hơn số thao tác
if (a == b) return false;
```

**ĐÚNG:** luôn push mốc `(-1,-1,-1)` để mỗi `unite` ứng với đúng một `rollback`.

```cpp
// ĐÚNG: giữ nhịp 1-1 giữa unite và rollback
if (a == b) { history.push({-1, -1, -1}); return false; }
```

### Lỗi 2: Dùng path compression trong `find`

**SAI:** `parent[v] = find(parent[v])` sửa hàng loạt cha → undo phải lưu cả đường đi, vừa chậm vừa khó.

```cpp
// SAI: không hoàn tác nổi
int find(int v) { return v == parent[v] ? v : parent[v] = find(parent[v]); }
```

**ĐÚNG:** chỉ leo `while`, kết hợp union by size giữ chiều cao $O(\log N)$ mà undo chỉ $O(1)$.

```cpp
// ĐÚNG: không nén, mỗi unite chỉ đổi đúng 1 parent
int find(int v) { while (v != parent[v]) v = parent[v]; return v; }
```

### Lỗi 3: Rollback quá tay (quá số lần unite)

**SAI:** gọi `rollback()` khi stack rỗng → `top()` trên stack rỗng → crash / hành vi không xác định.

```cpp
// SAI: không kiểm tra
dsu.rollback(); // stack có thể rỗng!
```

**ĐÚNG:** lưu checkpoint `snapshot = history.size()` trước khi vào nhánh D&C, chỉ rollback về đúng mốc đó.

```cpp
// ĐÚNG: quay về đúng checkpoint
int snap = dsu.history.size();
// ... unite nhiều lần ...
while ((int)dsu.history.size() > snap) dsu.rollback();
```

---

## 7. Bài tập luyện tập

| Mã bài | Tên bài tập | Độ khó | Kiểu bài tập (Bản chất) | Bài học lý thuyết |
| :--- | :--- | :---: | :--- | :--- |
| `dsur-basic` | [Hệ Thống Quản Lý Nhóm Nghiên Cứu](https://fptoj.com/problem/dsur-basic) | ⭐⭐ | DSU Rollback cơ bản (`unite`, `rollback`, `query`) | [DSU Rollback](dsu-rollback.md) |
| `dsur-sum` | [Ngân Hàng Dữ Liệu Phân Tán](https://fptoj.com/problem/dsur-sum) | ⭐⭐ | DSU Rollback + duy trì tổng thành phần | [DSU Rollback](dsu-rollback.md) |
| `dsur-timeline` | [Dòng Thời Gian Kết Nối](https://fptoj.com/problem/dsur-timeline) | ⭐⭐ | Dynamic Connectivity + D&C trên thời gian | [DSU Rollback](dsu-rollback.md) |
| `dsur-online` | [Đồ Thị Động](https://fptoj.com/problem/dsur-online) | ⭐⭐ | Dynamic Connectivity + Segment Tree trên thời gian | [DSU Rollback](dsu-rollback.md) |
| `dsur-persistence` | [Lưu Trữ Phiên Bản Dữ Liệu](https://fptoj.com/problem/dsur-persistence) | ⭐⭐ | Persistent DSU (quay lui theo phiên bản) | [DSU Rollback](dsu-rollback.md) |
| `dsur-connect` | [Số Vùng Kết Nối](https://fptoj.com/problem/dsur-connect) | ⭐⭐ | Đếm số thành phần liên thông động | [DSU Rollback](dsu-rollback.md) |
| `dsur-bipartite` | [Đồ Thị Hai Phía Động](https://fptoj.com/problem/dsur-bipartite) | ⭐⭐⭐ | Parity DSU + kiểm tra đồ thị hai phía động | [DSU Rollback](dsu-rollback.md) |
| `dsur-mst` | [Cây Khung Động](https://fptoj.com/problem/dsur-mst) | ⭐⭐⭐ | Dynamic MST (D&C trên thời gian + Kruskal) | [DSU Rollback](dsu-rollback.md) |

---

**Bài trước:** [← Bài 17: Disjoint Set Union (DSU)](dsu.md) | **Bài tiếp theo:** [Bài 19: Deque & Sliding Window →](deque-sliding-window.md)
