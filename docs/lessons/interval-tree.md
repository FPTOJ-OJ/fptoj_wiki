---
title: 'Interval Tree: Liệt kê các đoạn giao nhau'
description: 'Dựng cây theo trung vị đầu trái, rồi dùng các danh sách đã sắp xếp để tìm những đoạn giao với đoạn truy vấn.'
---

# Bài 30: Interval Tree: Liệt kê các đoạn giao nhau

> **Tác giả:** FPTOJ Team<br>
> **Nội dung tham khảo từ:** CP-Algorithms - Interval Tree

---

## 1. Bài toán

Cho $N$ đoạn đóng $[l_i,r_i]$. Với mỗi truy vấn $[a,b]$, hãy liệt kê các đoạn giao với nó. Hai đoạn chạm nhau tại đầu mút vẫn tính là giao. Duyệt từng đoạn tốn $O(N)$ cho mỗi truy vấn.

## 2. Dựng cây theo trung vị

Ở mỗi nút, chọn $m$ là trung vị của các đầu trái $l_i$. Chia các đoạn thành ba nhóm.

- Nếu $r_i<m$, đưa đoạn xuống cây con trái.
- Nếu $l_i>m$, đưa đoạn xuống cây con phải.
- Nếu $l_i\le m\le r_i$, giữ đoạn tại nút hiện tại.

Nút giữ hai bản sắp xếp của nhóm chứa $m$. Danh sách $S_1$ tăng theo đầu trái $l_i$, còn $S_2$ giảm theo đầu phải $r_i$. Hai danh sách lưu cùng các đoạn. Khi truy vấn, chỉ đọc một danh sách tại mỗi nút.

Mỗi cây con nhận nhiều nhất một nửa số đoạn. Mọi đoạn đi trái có $l_i\le r_i<m$, còn mọi đoạn đi phải có $l_i>m$. Luôn có ít nhất một đoạn chứa $m$, vì $m$ là đầu trái của một đoạn trong nhóm.

## 3. Liệt kê các đoạn giao

| Vị trí của $[a,b]$ | Đoạn cần lấy tại nút | Cây con cần xét |
| --- | --- | --- |
| $b<m$ | Đọc $S_1$ từ đầu đến khi gặp $l_i>b$. Mọi đoạn trong $S_1$ đã có $r_i\ge m>b$. | Chỉ trái |
| $a>m$ | Đọc $S_2$ từ đầu đến khi gặp $r_i<a$. Mọi đoạn trong $S_2$ đã có $l_i\le m<a$. | Chỉ phải |
| $a\le m\le b$ | Lấy toàn bộ $S_1$ vì mọi đoạn trong đó cùng chứa $m$. | Cả hai |

### Ví dụ dựng cây và truy vấn

Dùng năm đoạn $[0,1]$, $[2,3]$, $[4,8]$, $[5,7]$, $[9,10]$. Trung vị ở gốc là $4$. Gốc lưu $[4,8]$. Cây con trái có trung vị $2$ và giữ $[2,3]$, với $[0,1]$ ở dưới. Cây con phải có trung vị $9$ và giữ $[9,10]$, với $[5,7]$ ở dưới.

| Truy vấn | Cách duyệt | Các đoạn giao |
| --- | --- | --- |
| $[1,2]$ | Ở gốc đi trái. Nút $m=2$ nằm trong truy vấn nên lấy $[2,3]$ rồi xét tiếp cả hai nhánh. | $[2,3]$, $[0,1]$ |
| $[7,9]$ | Ở gốc lấy $[4,8]$ từ $S_2$ rồi đi phải. Nút $m=9$ nằm trong truy vấn, nhánh trái của nó còn $[5,7]$. | $[4,8]$, $[9,10]$, $[5,7]$ |
| $[3,5]$ | Ở gốc lấy $[4,8]$ rồi xét cả hai nhánh. Hai đoạn còn lại chạm truy vấn tại $3$ và $5$. | $[4,8]$, $[2,3]$, $[5,7]$ |

## 4. Độ phức tạp

Mỗi đoạn nằm tại đúng một nút, nên cây dùng $O(N)$ bộ nhớ. Việc phân nhóm mất $O(N)$ trên mỗi tầng nếu chọn trung vị trong thời gian tuyến tính hoặc giữ sẵn thứ tự đầu trái. Tổng thời gian sắp xếp các danh sách tại các nút là $O(N\log N)$. Bản C++ dùng `nth_element`, có thời gian tuyến tính trung bình cho mỗi lần chọn trung vị. Bản Python sắp xếp đầu trái một lần rồi giữ thứ tự khi chia nhóm.

Với truy vấn trả về $k$ đoạn, mỗi nút có $m\in[a,b]$ trả về ít nhất một đoạn. Các nút có $m$ nằm ngoài truy vấn chỉ nằm trên hai đường tìm biên, tổng cộng $O(\log N)$ nút. Ở mỗi nút, quét danh sách dừng ngay sau phần tử cuối cùng thỏa điều kiện. Vì vậy toàn bộ truy vấn tốn $O(\log N+k)$ thời gian, $O(\log N)$ bộ nhớ ngăn xếp và $O(k)$ để lưu kết quả.

## Code minh họa

=== "C++"

    ```cpp
    #include <bits/stdc++.h>
    using namespace std;

    struct IntervalTree {
        struct Node {
            int median;
            vector<pair<int,int>> S1; // tăng dần theo l
            vector<pair<int,int>> S2; // giảm dần theo r
            int left = -1, right = -1;
        };

        vector<Node> nodes;
        int root = -1;

        int build(vector<pair<int,int>>& intervals) {
            if (intervals.empty()) return -1;

            int id = nodes.size();
            nodes.emplace_back();

            // Tìm median của l_i
            vector<int> lvals;
            lvals.reserve(intervals.size());
            for (auto& [l, r] : intervals) lvals.push_back(l);
            nth_element(lvals.begin(), lvals.begin() + lvals.size() / 2, lvals.end());
            int med = lvals[lvals.size() / 2];
            nodes[id].median = med;

            vector<pair<int,int>> leftSet, rightSet;
            for (auto& [l, r] : intervals) {
                if (r < med) leftSet.push_back({l, r});
                else if (l > med) rightSet.push_back({l, r});
                else {
                    nodes[id].S1.push_back({l, r});
                    nodes[id].S2.push_back({l, r});
                }
            }

            sort(nodes[id].S1.begin(), nodes[id].S1.end());
            sort(nodes[id].S2.begin(), nodes[id].S2.end(), [](const auto& a, const auto& b) {
                return a.second > b.second;
            });

            int lChild = build(leftSet);
            int rChild = build(rightSet);
            nodes[id].left = lChild;
            nodes[id].right = rChild;
            return id;
        }

        IntervalTree(vector<pair<int,int>>& intervals) {
            root = build(intervals);
        }

        void query(int id, int a, int b, vector<pair<int,int>>& result) const {
            if (id == -1) return;
            const Node& node = nodes[id];

            if (b < node.median) {
                for (const auto& seg : node.S1) {
                    if (seg.first > b) break;
                    result.push_back(seg);
                }
                query(node.left, a, b, result);
            } else if (a > node.median) {
                for (const auto& seg : node.S2) {
                    if (seg.second < a) break;
                    result.push_back(seg);
                }
                query(node.right, a, b, result);
            } else {
                // [a, b] chứa median → tất cả đoạn ở nút này đều giao
                result.insert(result.end(), node.S1.begin(), node.S1.end());
                query(node.left, a, b, result);
                query(node.right, a, b, result);
            }
        }
    };

    int main() {
        ios_base::sync_with_stdio(false);
        cin.tie(NULL);
        int n, q;
        cin >> n >> q;
        vector<pair<int,int>> intervals(n);
        for (int i = 0; i < n; i++)
            cin >> intervals[i].first >> intervals[i].second;

        IntervalTree tree(intervals);

        while (q--) {
            int a, b;
            cin >> a >> b;
            vector<pair<int,int>> result;
            tree.query(tree.root, a, b, result);
            cout << result.size() << "\n";
            for (auto& [l, r] : result)
                cout << l << " " << r << "\n";
        }
        return 0;
    }
    ```

=== "Python"

    ```python
    import sys
    input = sys.stdin.readline

    class IntervalTree:
        def __init__(self, intervals):
            self.root = self._build(sorted(intervals))

        def _build(self, intervals):
            if not intervals:
                return None
            median = intervals[len(intervals) // 2][0]

            left_set, right_set, mid_set = [], [], []
            for l, r in intervals:
                if r < median:
                    left_set.append((l, r))
                elif l > median:
                    right_set.append((l, r))
                else:
                    mid_set.append((l, r))

            s2 = sorted(mid_set, key=lambda x: -x[1])
            return {
                'median': median,
                'S1': mid_set,
                'S2': s2,
                'left': self._build(left_set),
                'right': self._build(right_set)
            }

        def query(self, a, b):
            result = []
            self._query(self.root, a, b, result)
            return result

        def _query(self, node, a, b, result):
            if not node:
                return
            m = node['median']
            if b < m:
                for seg in node['S1']:
                    if seg[0] > b:
                        break
                    result.append(seg)
                self._query(node['left'], a, b, result)
            elif a > m:
                for seg in node['S2']:
                    if seg[1] < a:
                        break
                    result.append(seg)
                self._query(node['right'], a, b, result)
            else:
                result.extend(node['S1'])
                self._query(node['left'], a, b, result)
                self._query(node['right'], a, b, result)

    n, q = map(int, input().split())
    intervals = [tuple(map(int, input().split())) for _ in range(n)]
    tree = IntervalTree(intervals)

    for _ in range(q):
        a, b = map(int, input().split())
        result = tree.query(a, b)
        print(len(result))
        for l, r in result:
            print(l, r)
    ```

---

## 5. Lưu ý & Lỗi thường gặp

### Nhầm lẫn giữa Interval Tree và Segment Tree

| Tiêu chí | Segment Tree | Interval Tree (tập đoạn thẳng) |
|---|---|---|
| Đầu vào | Mảng $A[1..N]$ cố định | Tập $N$ đoạn $[l_i, r_i]$ bất kỳ |
| Truy vấn chính | Tổng / Min / Max trên $[L, R]$ | Liệt kê / Đếm các đoạn giao $[a, b]$ |
| Bộ nhớ | $O(4N)$ | $O(N \log N)$ |

### Đầu mút trùng nhau

Nếu mọi đoạn đều có cùng đầu trái $m$, tất cả sẽ nằm ngay tại gốc. Khi truy vấn có $b=m$ hoặc $a=m$, vẫn phải tính những đoạn chạm tại $m$. Trong hai vòng quét, chỉ dừng khi `seg.first > b` hoặc `seg.second < a`.

---

## 6. Bài tập luyện tập

| Mã bài | Tên bài tập | Độ khó | Kiểu bài tập (Bản chất) |
|---|---|---|---|
| [`it-any-intersect`](https://fptoj.com/problem/it-any-intersect) | Tồn Tại Đoạn Giao Nhau | ⭐ | Kiểm tra tồn tại giao điểm bằng Interval Tree |
| [`it-find-all`](https://fptoj.com/problem/it-find-all) | Liệt Kê Các Đoạn Giao Nhau | ⭐⭐ | Trả về danh sách và checksum các đoạn thẳng giao $[A, B]$ |
| [`it-count-intersect`](https://fptoj.com/problem/it-count-intersect) | Đếm Số Lượng Đoạn Giao Nhau | ⭐⭐ | Đếm số lượng đoạn giao bằng Binary Search |
| [`it-point-query`](https://fptoj.com/problem/it-point-query) | Truy Vấn Điểm Thuộc Đoạn | ⭐⭐ | Tìm các đoạn chứa điểm $X$ bằng Interval Tree |
| [`it-max-right-int`](https://fptoj.com/problem/it-max-right-int) | Đoạn Giao Có Mút Phải Lớn Nhất | ⭐⭐⭐ | RMQ tiền tố kết hợp Binary Search |
| [`it-min-len-int`](https://fptoj.com/problem/it-min-len-int) | Độ Dài Giao Nhỏ Nhất | ⭐⭐⭐⭐ | Xử lý offline kết hợp Segment Tree RMQ |
| [`it-largest-overlap`](https://fptoj.com/problem/it-largest-overlap) | Phần Giao Nhau Lớn Nhất | ⭐⭐⭐⭐ | Bài toán hình học quét tuyến tính tối ưu |
| [`it-superset-query`](https://fptoj.com/problem/it-superset-query) | Truy Vấn Bao Phủ Hoàn Toàn | ⭐⭐⭐⭐⭐ | Phép bao phủ 2D: Offline Sweep-line + Segment Tree |

---

**Bài liên quan:**

*   [Segment Tree](segment-tree.md)
*   [Static Wavelet Tree](wavelet-tree.md)

---

**Bài trước:** [← Bài 29: Static Wavelet Tree](wavelet-tree.md) | **Bài tiếp theo:** [Bài 31: BFS & DFS →](bfs-dfs-do-thi.md)
