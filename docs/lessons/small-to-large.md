---
title: 'Small-to-Large và DSU on Tree'
description: 'So sánh cách gộp các tập nhỏ vào tập lớn với Sack dùng mảng tần suất, qua bài đếm màu trong từng cây con.'
---

# Bài 89: Small-to-Large và DSU on Tree

> **Tác giả:** FPTOJ Team<br>
> **Nội dung tham khảo từ:** Codeforces Blog (Arpa - Sack), CP-Algorithms, VNOI Wiki

---

## 1. Bản chất vấn đề

### Bài toán: Đếm thống kê trên mọi cây con

Cho một cây có $N$ đỉnh gốc tại đỉnh $1$, mỗi đỉnh $u$ có màu $c[u]$ ($1 \le c[u] \le N$). Với **mọi đỉnh $u$**, hãy đếm xem trong cây con gốc $u$ có bao nhiêu **màu khác nhau** (hoặc màu xuất hiện nhiều nhất, tổng giá trị các đỉnh có tần suất thỏa điều kiện, v.v.).

- **Cách ngây thơ:** Với mỗi đỉnh $u$, duyệt lại toàn bộ cây con của $u$ $\Rightarrow O(N^2)$ (chậm khi $N \le 2 \cdot 10^5$).
- **Cách dùng cấu trúc gộp mảng/map:** Tại mỗi đỉnh $u$, tạo một `map`/`set` rồi gộp kết quả từ các con $v$ vào cha $u$. Nếu gộp tùy ý (đổ `map` lớn vào `map` nhỏ), tổng độ phức tạp vẫn có thể đạt $O(N^2)$ khi cây suy biến.
- **Small-to-Large (DSU on Tree):** Luôn giữ lại cấu trúc dữ liệu của **con nặng nhất** (con có kích thước cây con lớn nhất) và chỉ duyệt/chép các **con nhẹ** vào đó $\Rightarrow$ giảm tổng số lần sao chép xuống **$O(N \log N)$** (hoặc $O(N \log^2 N)$ nếu dùng `std::map` / `std::set`).

---

## 2. Tư duy cốt lõi

### Nguyên lý 1: Gộp tập hợp nhỏ vào tập hợp lớn (cho `set`/`map`)

Khi cần gộp hai tập hợp $A$ và $B$, luôn đảm bảo `|A| >= |B|` (nếu `|A| < |B|` thì `swap(A, B)` trong $O(1)$ con trỏ), rồi chèn từng phần tử của $B$ vào $A$.

### Vì sao tổng số lần chèn là $O(N\log N)$?

Với hai tập rời nhau, mỗi phần tử được chuyển từ tập nhỏ sang tập có kích thước ít nhất gấp đôi. Khi các cây con có màu trùng nhau, hai tập có thể trùng khóa, nên cần tính cả các lần chèn trùng.

Gọi $b$ là số khóa trong tập nhỏ và $d$ là số khóa của nó đã có trong tập lớn. Khi gộp xong, tập nhỏ được bỏ đi.

- Nếu $d\ge b/2$, tính chi phí $b$ lần chèn vào $d$ bản ghi bị bỏ. Mỗi bản ghi bị bỏ nhiều nhất một lần.
- Nếu $d<b/2$, có $b-d>b/2$ bản ghi được giữ. Tập mới có ít nhất $b+(b-d)>3b/2$ khóa, nên mỗi bản ghi được chuyển sang một tập lớn hơn ít nhất $3/2$ lần. Tính $b$ lần chèn vào những bản ghi được giữ.

Ban đầu có $N$ bản ghi màu. Mỗi bản ghi chỉ trả cho $O(\log N)$ lần tăng kích thước và nhiều nhất một lần bị bỏ. Vì vậy có $O(N\log N)$ lần chèn. Với `std::set` hoặc `std::map`, mỗi lần chèn tốn $O(\log N)$.

### Nguyên lý 2: DSU on Tree (Sack - dùng chung 1 mảng tần suất toàn cục)

Thay vì cấp phát `N` cái `map` (tốn bộ nhớ và dính $\log N$ khi tra `map`), kỹ thuật **Sack** dùng một mảng đếm toàn cục `cnt[]` với thời gian truy cập $O(1)$:

1. Tiền xử lý kích thước cây con `sz[u]` và xác định **heavy child** `big[u]` (con có `sz` lớn nhất) bằng 1 lượt DFS.
2. Trong hàm `dfs(u, p, keep)`:
   - **Bước 1:** Duyệt hết các **con nhẹ** `v != big[u]` với `keep = false` (tính đáp án cho `v` xong rồi **xóa sạch** đóng góp của `v` khỏi `cnt[]`).
   - **Bước 2:** Duyệt **con nặng** `big[u]` với `keep = true` (tính xong **giữ nguyên** dữ liệu của `big[u]` nằm sẵn trong `cnt[]`!).
   - **Bước 3:** Thêm đỉnh `u` và duyệt lại các cây con của những **con nhẹ** `v != big[u]` để cộng vào `cnt[]` (đã có sẵn dữ liệu của `big[u]`).
   - **Bước 4:** Lúc này `cnt[]` chứa trọn vẹn cây con `u` $\Rightarrow$ ghi nhận đáp án `ans[u]`.
   - **Bước 5:** Nếu `keep == false`, xóa toàn bộ đóng góp của cây con `u` khỏi `cnt[]` trước khi thoát hàm.

```mermaid
flowchart TD
    A["dfs(u, keep)"] --> B["1. Giải tất cả con nhẹ v (keep=false → xóa sau khi xong)"]
    B --> C["2. Giải con nặng big[u] (keep=true → giữ lại cnt[])"]
    C --> D["3. Cộng thêm u + toàn bộ cây con các con nhẹ vào cnt[]"]
    D --> E["4. Lưu ans[u] từ cnt[] hiện tại"]
    E --> F{"keep == false?"}
    F -- "Có" --> G["5. Xóa sạch cây con u khỏi cnt[]"]
    F -- "Không" --> H["Giữ nguyên cho cha sử dụng"]
```

### Trace minh họa

Cây $5$ đỉnh gốc $1$: `1 -> {2, 3}`, `2 -> {4, 5}`. Kích thước: `sz[4]=1, sz[5]=1, sz[2]=3, sz[3]=1, sz[1]=5`.

- Con nặng của $1$ là $2$ (`sz[2]=3 > sz[3]=1`).
- Khi chạy `dfs(1, keep=true)`:
  1. Chạy `dfs(3, keep=false)` $\to$ tính `ans[3]` rồi xóa $3$ khỏi `cnt[]`.
  2. Chạy `dfs(2, keep=true)` $\to$ tự động giải $4$ (xóa), giữ $5$, cộng $4$ và $2$ $\to$ tính `ans[2]`, **giữ nguyên** $\{2, 4, 5\}$ trong `cnt[]`.
  3. Cộng lại đỉnh $1$ và nhánh nhẹ $\{3\}$ vào `cnt[]` $\to$ tính `ans[1]`.

Gán lần lượt màu cho các đỉnh $1$ đến $5$ là đỏ, xanh, đỏ, xanh, vàng. Cây con của đỉnh $2$ có hai màu. Nếu gộp `set`, hai bản ghi xanh của đỉnh $2$ và $4$ trở thành một khóa. Nếu dùng Sack, giữ trạng thái `xanh: 2, vàng: 1` sau khi xử lý đỉnh $2$. Khi cộng đỉnh $1$ và nhánh nhẹ $3$, ta được `đỏ: 2, xanh: 2, vàng: 1`, tức ba màu.

---

## 3. Phân tích tính đúng đắn

- **Tính đúng đắn:** Trước Bước 4 của đỉnh $u$, mọi nhánh nhẹ đã bị xóa sạch ở Bước 1, nhánh nặng `big[u]` được giữ lại ở Bước 2, rồi Bước 3 cộng đúng một lần đỉnh $u$ và mọi đỉnh thuộc các nhánh nhẹ. Do đó `cnt[]` phản ánh chính xác tập hợp đỉnh của cây con $u$ không thừa không thiếu.
- **Độ phức tạp thời gian:** Đường đi từ gốc tới một đỉnh bất kỳ chỉ đi qua tối đa $\lfloor \log_2 N \rfloor$ cạnh nhẹ (mỗi lần bước vào nhánh nhẹ, kích thước cây con giảm ít nhất một nửa). Một đỉnh chỉ bị xử lý lại ở Bước 3 & Bước 5 khi có một tổ tiên chứa nó ở nhánh nhẹ $\Rightarrow$ mỗi đỉnh bị đụng tới tối đa $O(\log N)$ lần $\Rightarrow$ tổng độ phức tạp **$O(N \log N)$**.

---

## 4. Đánh giá độ phức tạp

| Biến thể | Thời gian | Không gian | Khi nào dùng |
| :--- | :---: | :---: | :--- |
| Small-to-Large bằng `std::set` / `std::map` | $O(N \log^2 N)$ | $O(N)$ | Giá trị lớn hoặc cần `lower_bound` |
| DSU on Tree (Sack với mảng `cnt[]`) | $O(N \log N)$ | $O(N)$ | Bài toán đếm tần suất, chỉ số rời rạc |

---

## Code minh họa

### DSU on Tree (Sack) — Đếm số màu phân biệt trong mọi cây con

=== "C++"

    ```cpp
    #include <bits/stdc++.h>
    using namespace std;

    const int MAXN = 200005;
    vector<int> adj[MAXN];
    int col[MAXN], sz[MAXN], bigChild[MAXN];
    int cnt[MAXN], distinctCnt = 0, ans[MAXN];
    int tin[MAXN], tout[MAXN], ver[MAXN], timer = 0;

    // Bước 1: Euler tour phẳng (ver[tin..tout]) + tính kích thước cây con và heavy child
    void preDfs(int u, int p) {
        tin[u] = ++timer;
        ver[timer] = u;
        sz[u] = 1;
        bigChild[u] = -1;
        for (int v : adj[u]) {
            if (v == p) continue;
            preDfs(v, u);
            sz[u] += sz[v];
            if (bigChild[u] == -1 || sz[v] > sz[bigChild[u]]) {
                bigChild[u] = v;
            }
        }
        tout[u] = timer;
    }

    void addNode(int u, int delta) {
        if (delta == 1) {
            if (cnt[col[u]] == 0) distinctCnt++;
            cnt[col[u]]++;
        } else {
            cnt[col[u]]--;
            if (cnt[col[u]] == 0) distinctCnt--;
        }
    }

    // Bước 2: Sack (DSU on Tree) O(N log N)
    void dfs(int u, int p, bool keep) {
        // 1. Duyệt các con nhẹ và xóa ngay sau khi xong
        for (int v : adj[u]) {
            if (v != p && v != bigChild[u]) {
                dfs(v, u, false);
            }
        }
        // 2. Duyệt con nặng và giữ lại dữ liệu
        if (bigChild[u] != -1) {
            dfs(bigChild[u], u, true);
        }
        // 3. Cộng chính u và toàn bộ cây con của các con nhẹ (dùng Euler Tour tránh đệ quy lại)
        addNode(u, 1);
        for (int v : adj[u]) {
            if (v != p && v != bigChild[u]) {
                for (int t = tin[v]; t <= tout[v]; t++) {
                    addNode(ver[t], 1);
                }
            }
        }
        // 4. Lưu đáp án cho u
        ans[u] = distinctCnt;
        // 5. Nếu u là con nhẹ của cha -> xóa sạch đóng góp của cây con u
        if (!keep) {
            for (int t = tin[u]; t <= tout[u]; t++) {
                addNode(ver[t], -1);
            }
        }
    }

    int main() {
        ios_base::sync_with_stdio(false);
        cin.tie(nullptr);

        int n;
        cin >> n;
        vector<int> vals(n);
        for (int i = 1; i <= n; i++) {
            cin >> col[i];
            vals[i - 1] = col[i];
        }
        // Nén tọa độ màu về [0..n-1]
        sort(vals.begin(), vals.end());
        vals.erase(unique(vals.begin(), vals.end()), vals.end());
        for (int i = 1; i <= n; i++) {
            col[i] = (int)(lower_bound(vals.begin(), vals.end(), col[i]) - vals.begin());
        }

        for (int i = 0; i < n - 1; i++) {
            int u, v;
            cin >> u >> v;
            adj[u].push_back(v);
            adj[v].push_back(u);
        }

        preDfs(1, 0);
        dfs(1, 0, true);

        for (int i = 1; i <= n; i++) {
            cout << ans[i] << (i == n ? '\n' : ' ');
        }
        return 0;
    }
    ```

=== "Python"

    ```python
    import sys

    sys.setrecursionlimit(300000)
    input = sys.stdin.readline

    def solve():
        n = int(input())
        colors = [0] + list(map(int, input().split()))
        adj = [[] for _ in range(n + 1)]
        for _ in range(n - 1):
            u, v = map(int, input().split())
            adj[u].append(v)
            adj[v].append(u)

        # Cách Small-to-Large dùng set gộp trực tiếp: gọn trong Python, O(N log N) amortized
        ans = [0] * (n + 1)

        def dfs(u, p):
            cur = {colors[u]}
            for v in adj[u]:
                if v == p:
                    continue
                sub = dfs(v, u)
                if len(cur) < len(sub):
                    cur, sub = sub, cur  # Luôn đổ tập nhỏ vào tập lớn
                cur.update(sub)
            ans[u] = len(cur)
            return cur

        dfs(1, 0)
        print(*ans[1:])

    if __name__ == "__main__":
        solve()
    ```

---

## 5. Lỗi thường gặp (SAI / ĐÚNG)

```cpp
// SAI: Quên đổi chỗ để giữ tập lớn, hoặc copy map khi return theo giá trị
set<int> mergeWrong(set<int> a, set<int> b) { // copy tốn O(|a| + |b|) mỗi lần!
    for (int x : b) a.insert(x);
    return a;
}

// ĐÚNG: Truyền tham chiếu và swap O(1) khi |a| < |b|
void mergeRight(set<int>& a, set<int>& b) {
    if (a.size() < b.size()) swap(a, b);
    for (int x : b) a.insert(x);
    b.clear();
}
```

- **Xóa nhầm dữ liệu của `bigChild`:** Trong thuật toán Sack, `dfs(bigChild[u], u, true)` phải được gọi **sau cùng** (sau tất cả con nhẹ), nếu gọi trước con nhẹ thì mảng toàn cục sẽ bị nhiễu lẫn dữ liệu con nhẹ.
- **Quên xóa khi `keep == false`:** Nếu không trừ hết `tin[u]..tout[u]` trước khi trả quyền điều khiển về cha, cây con nhẹ thứ hai sẽ thấy cả phần tử thừa của cây con nhẹ thứ nhất.

---

## 6. Bài tập luyện tập

### Bài tập trên FPTOJ

| Mã bài | Tên bài tập | Độ khó | Kiểu bài tập (Bản chất) | Bài học lý thuyết |
| :--- | :--- | :---: | :--- | :--- |
| `stl-distinct-colors` | [Đếm màu phân biệt trên cây](https://fptoj.com/problem/stl-distinct-colors) | ⭐⭐⭐ | Đếm giá trị phân biệt mỗi cây con | [Small-to-Large](small-to-large.md) |
| `stl-dominant-color` | [Tổng màu chiếm đa số](https://fptoj.com/problem/stl-dominant-color) | ⭐⭐⭐⭐ | DSU on Tree + thống kê tần suất cực đại | [Small-to-Large](small-to-large.md) |
| `stl-tree-palindrome` | [Cây con Palindrome theo độ sâu](https://fptoj.com/problem/stl-tree-palindrome) | ⭐⭐⭐⭐ | Sack + bitmask theo độ sâu | [Small-to-Large](small-to-large.md) |

### Bài tập tham khảo thêm

| Bài toán | Nền tảng | Độ khó | Ý tưởng áp dụng |
| :--- | :--- | :---: | :--- |
| [CSES - Distinct Colors](https://cses.fi/problemset/task/1139) | CSES | ⭐⭐⭐ | Đếm màu khác nhau trong mỗi cây con (bài mẫu) |
| [Codeforces 600E - Lomsat gelral](https://codeforces.com/problemset/problem/600/E) | CF | ⭐⭐⭐⭐ | Tính tổng các màu xuất hiện nhiều nhất trong cây con |
| [Codeforces 570D - Tree Requests](https://codeforces.com/problemset/problem/570/D) | CF | ⭐⭐⭐⭐ | Sack kết hợp bitmask kiểm tra palindrome theo độ sâu |
| [Codeforces 208E - Blood Cousins](https://codeforces.com/problemset/problem/208/E) | CF | ⭐⭐⭐⭐ | Binary Lifting + DSU on Tree đếm họ hàng cùng độ sâu |

---

**Bài trước:** [← Bài 88: Lubenica](lubenica-rmq-tree.md) | **Bài tiếp theo:** [Bài 90: DP trên cây →](dp-on-trees.md)
