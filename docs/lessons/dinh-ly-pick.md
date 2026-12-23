---
title: 'Định lý Pick: Đếm điểm nguyên trong đa giác'
description: 'Dùng định lý Pick để tính diện tích hoặc đếm điểm nguyên trong đa giác. Bài hướng dẫn tính số điểm trên biên bằng GCD và có ví dụ tam giác.'
---

# Bài 70: Định lý Pick và cách đếm điểm nguyên

> **Tác giả:** FPTOJ Team<br>
> **Nội dung tham khảo từ:** CP-Algorithms, VNOI Wiki

## 1. Định Lý Pick

### 1.1 Phát biểu

**Định lý Pick** liên hệ diện tích của một đa giác đơn có các đỉnh là điểm nguyên với số điểm nguyên trong lòng đa giác và trên biên. Đa giác có thể lõm, miễn là các cạnh không tự cắt. Gọi $I$ là số điểm ở trong, $B$ là số điểm trên biên và $S$ là diện tích.

$$
S = I + \frac{B}{2} - 1.
$$

Khi cần đếm điểm ở trong, tính $I=S-B/2+1$. Có thể tính $S$ bằng công thức dây giày và tính $B$ bằng cách cộng $\gcd(|\Delta x|,|\Delta y|)$ trên các cạnh. Cách cộng này đếm mỗi đỉnh đúng một lần.

!!! note "Tại sao Định lý Pick luôn đúng? (Trực giác Euler)"
    Chia đa giác đơn bằng các đường chéo (cũng đi qua các đỉnh nguyên) thành các **tam giác sơ cấp** (primitive triangle — tức chỉ có đúng 3 đỉnh trên biên và $I = 0$ điểm bên trong). Theo công thức Euler $V - E + F = 2$ và tính chất cộng tính khi ghép hai đa giác chung cạnh (trừ 2 lần số điểm nội tại cạnh ghép chia 2, triệt tiêu vừa khít $-1$), mỗi tam giác sơ cấp đều có diện tích đúng $\frac{1}{2} = 0 + \frac{3}{2} - 1$. Cộng tất cả tam giác sơ cấp lại ra đúng $S = I + \frac{B}{2} - 1$.

!!! tip "Đếm $B$ bằng gcd"
    Số điểm nguyên trên đoạn thẳng nối $(x_1, y_1)$–$(x_2, y_2)$ (tính cả 2 đầu mút) là $\gcd(|x_2-x_1|,\, |y_2-y_1|) + 1$. Cộng trên mọi cạnh rồi trừ số đỉnh bị đếm trùng để được $B$.

### 1.2 Ví dụ

Tam giác $(0,0), (4,0), (0,3)$:

- Diện tích: $S = \frac{1}{2} \cdot 4 \cdot 3 = 6$
- Cạnh $(0,0)-(4,0)$: $\gcd(4, 0) + 1 = 5$ điểm
- Cạnh $(4,0)-(0,3)$: $\gcd(4, 3) + 1 = 2$ điểm
- Cạnh $(0,3)-(0,0)$: $\gcd(0, 3) + 1 = 4$ điểm
- $B = 5 + 2 + 4 - 3 = 8$ (trừ 3 đỉnh bị đếm trùng)
- $I = 6 - 8/2 + 1 = 3$

```matplotlib
fig, ax = plt.subplots(figsize=(7, 6))

tri = np.array([[0, 0], [4, 0], [0, 3], [0, 0]])
ax.fill(tri[:,0], tri[:,1], alpha=0.12, color='#2196F3')
ax.plot(tri[:,0], tri[:,1], '-', color='#2196F3', linewidth=2.5)

for gx in range(0, 5):
    ax.axvline(gx, color='#555', linewidth=0.5, alpha=0.4)
for gy in range(0, 4):
    ax.axhline(gy, color='#555', linewidth=0.5, alpha=0.4)

boundary = set()
for (x1, y1), (x2, y2) in [((0,0),(4,0)), ((4,0),(0,3)), ((0,3),(0,0))]:
    from math import gcd
    g = gcd(abs(x2-x1), abs(y2-y1))
    for t in range(g + 1):
        boundary.add((x1 + t*(x2-x1)//g, y1 + t*(y2-y1)//g))

interior = []
for x in range(5):
    for y in range(4):
        if (x, y) in boundary:
            continue
        d1 = (x - 0)*(0 - 0) - (y - 0)*(4 - 0)
        d2 = (x - 4)*(3 - 0) - (y - 0)*(0 - 4)
        d3 = (x - 0)*(0 - 3) - (y - 3)*(0 - 0)
        if d1 >= 0 and d2 >= 0 and d3 >= 0:
            interior.append((x, y))

bx, by = zip(*boundary)
ax.scatter(bx, by, s=100, color='#2196F3', zorder=5, edgecolors='white', linewidths=1.5, label=f'Boundary B = {len(boundary)}')
if interior:
    ix, iy = zip(*interior)
    ax.scatter(ix, iy, s=100, color='#f44336', zorder=5, edgecolors='white', linewidths=1.5, marker='D', label=f'Interior I = {len(interior)}')

ax.annotate('I = 3', (1, 1), fontsize=13, fontweight='bold', color='#f44336', ha='center')
ax.annotate('B = 8', (2, -0.35), fontsize=13, fontweight='bold', color='#2196F3', ha='center')

for vx, vy in [(0, 0), (4, 0), (0, 3)]:
    ax.plot(vx, vy, 'ko', markersize=7, zorder=6)
    ax.annotate(f'({vx},{vy})', (vx, vy), textcoords='offset points', xytext=(8, 8), fontsize=9, fontweight='bold')

ax.set_xlim(-0.5, 4.8); ax.set_ylim(-0.7, 3.8)
ax.set_aspect('equal')
ax.set_title("Định lý Pick: S = I + B/2 - 1 = 3 + 4 - 1 = 6", fontsize=12, fontweight='bold')
ax.legend(loc='upper right', fontsize=10)
plt.tight_layout()
```

---

## 2. Đếm điểm nguyên trên đoạn

### 2.1 Công thức

Cho đoạn từ $(x_1, y_1)$ đến $(x_2, y_2)$, số điểm nguyên **trên đoạn** (bao gồm 2 đầu):

$$\gcd(|x_2 - x_1|, |y_2 - y_1|) + 1$$

### 2.2 Chứng minh

Gọi $dx = |x_2 - x_1|, dy = |y_2 - y_1|$. Các điểm nguyên trên đoạn có dạng:

$$(x_1 + t \cdot \frac{dx}{g}, y_1 + t \cdot \frac{dy}{g}) \quad \text{với } t = 0, 1, \ldots, g$$

với $g = \gcd(dx, dy)$. Có $g + 1$ điểm.

=== "C++"

    ```cpp
    long long latticePointsOnSegment(Point A, Point B) {
        long long dx = llabs(llround(B.x) - llround(A.x));
        long long dy = llabs(llround(B.y) - llround(A.y));
        return std::gcd(dx, dy) + 1;
    }
    ```

=== "Python"

    ```python
    from math import gcd

    def lattice_points_on_segment(A, B):
        dx = abs(B[0] - A[0])
        dy = abs(B[1] - A[1])
        return gcd(dx, dy) + 1
    ```

---

## 3. Đếm điểm nguyên trên chu vi đa giác

### 3.1 Công thức

Tổng số điểm nguyên trên tất cả cạnh, trừ đi các đỉnh bị đếm trùng:

$$B = \sum_{i=0}^{n-1} \gcd(|x_{i+1} - x_i|, |y_{i+1} - y_i|)$$

(không cộng 1 vì mỗi đỉnh được đếm bởi 2 cạnh kề)

=== "C++"

    ```cpp
    long long latticePointsOnBoundary(const vector<Point>& poly) {
        int n = poly.size();
        long long B = 0;
        for (int i = 0; i < n; i++) {
            int j = (i + 1) % n;
            long long dx = llabs(llround(poly[j].x) - llround(poly[i].x));
            long long dy = llabs(llround(poly[j].y) - llround(poly[i].y));
            B += std::gcd(dx, dy);
        }
        return B;
    }
    ```

=== "Python"

    ```python
    def lattice_points_on_boundary(poly):
        n = len(poly)
        B = 0
        for i in range(n):
            j = (i + 1) % n
            dx = abs(poly[j][0] - poly[i][0])
            dy = abs(poly[j][1] - poly[i][1])
            B += gcd(dx, dy)
        return B
    ```

---

## 4. Áp dụng Định lý Pick

### 4.1 Đếm điểm nguyên trong đa giác

!!! warning "Không dùng double ở đây"
    `area - B/2.0` với `double` có thể cho $5.9999999$ thay vì $6$ → ép `int` thành $5$ (sai 1 đơn vị!). Vì đỉnh nguyên nên $2S$ luôn là số nguyên — tính mọi thứ trên số nguyên:

$$I = \frac{2S - B + 2}{2} \quad \text{(với } 2S = \left|\sum x_i y_{i+1} - x_{i+1} y_i\right|\text{)}$$

=== "C++"

    ```cpp
    // Đếm điểm nguyên trong đa giác (đỉnh nguyên) — toàn số nguyên, không double
    long long latticePointsInside(const vector<Point>& poly) {
        int n = poly.size();
        long long area2 = 0; // 2 lần diện tích (luôn nguyên vì đỉnh nguyên)
        long long B = 0;     // điểm nguyên trên biên
        for (int i = 0; i < n; i++) {
            int j = (i + 1) % n;
            long long xi = llround(poly[i].x), yi = llround(poly[i].y);
            long long xj = llround(poly[j].x), yj = llround(poly[j].y);
            area2 += xi * yj - xj * yi; // cộng dồn cross từng cạnh
            B += std::gcd(llabs(xj - xi), llabs(yj - yi)); // điểm trên cạnh (trừ đỉnh trùng)
        }
        area2 = llabs(area2);
        return (area2 - B + 2) / 2; // I = (2S - B + 2)/2, chia hết vì 2S-B luôn chẵn
    }
    ```

=== "Python"

    ```python
    from math import gcd

    def lattice_points_inside(poly):
        n = len(poly)
        area2 = 0
        B = 0
        for i in range(n):
            j = (i + 1) % n
            xi, yi = poly[i]
            xj, yj = poly[j]
            area2 += xi * yj - xj * yi
            B += gcd(abs(xj - xi), abs(yj - yi))
        area2 = abs(area2)
        return (area2 - B + 2) // 2
    ```

### 4.2 Tổng hợp: Diện tích, điểm trong, điểm biên

=== "C++"

    ```cpp
    struct PickResult {
        double area;
        long long interior;  // điểm nguyên bên trong
        long long boundary;  // điểm nguyên trên cạnh
    };

    PickResult pickTheorem(const vector<Point>& poly) {
        PickResult res;
        int n = poly.size();
        long long area2 = 0; // 2 lần diện tích (số nguyên)
        res.boundary = 0;
        for (int i = 0; i < n; i++) {
            int j = (i + 1) % n;
            long long xi = llround(poly[i].x), yi = llround(poly[i].y);
            long long xj = llround(poly[j].x), yj = llround(poly[j].y);
            area2 += xi * yj - xj * yi;
            res.boundary += std::gcd(llabs(xj - xi), llabs(yj - yi));
        }
        area2 = llabs(area2);
        res.area = area2 / 2.0; // chỉ đổi sang double khi trình bày
        res.interior = (area2 - res.boundary + 2) / 2;
        return res;
    }
    ```

=== "Python"

    ```python
    def pick_theorem(poly):
        n = len(poly)
        area2 = 0
        boundary = 0
        for i in range(n):
            j = (i + 1) % n
            xi, yi = poly[i]
            xj, yj = poly[j]
            area2 += xi * yj - xj * yi
            boundary += gcd(abs(xj - xi), abs(yj - yi))
        area2 = abs(area2)
        interior = (area2 - boundary + 2) // 2
        return area2 / 2.0, interior, boundary
    ```

---

## 5. Bài toán đếm điểm nguyên trong tam giác

### 5.1 Tam giác có đỉnh nguyên

Áp dụng trực tiếp Định lý Pick.

### 5.2 Tam giác có đỉnh không nguyên

Cần dùng phương pháp khác. Một cách: tính diện tích chính xác bằng cross product, rồi đếm điểm nguyên bằng thuật toán sweep.

### 5.3 Công thức cho tam giác gốc

Tam giác $(0,0), (a,0), (0,b)$ với $a, b > 0$:

Số điểm nguyên bên trong (không tính trên cạnh):

$$I = \frac{(a-1)(b-1) - \gcd(a,b) + 1}{2}$$

---

## 6. Bài toán nâng cao

### 6.1 Đếm điểm nguyên trong hình tròn

Đếm số cặp $(x, y)$ nguyên sao cho $x^2 + y^2 \leq r^2$.

Duyệt $x$ từ $-r$ đến $r$, tính $y_{\max} = \lfloor\sqrt{r^2 - x^2}\rfloor$, đếm $2y_{\max} + 1$.

=== "C++"

    ```cpp
    long long latticePointsInCircle(long long r) {
        long long cnt = 0;
        long long r2 = r * r;
        for (long long x = -r; x <= r; x++) {
            long long rem = r2 - x * x;
            long long ymax = (long long)sqrtl((long double)rem);
            // Hiệu chỉnh sai số số thực quanh căn chính xác
            while ((ymax + 1) * (ymax + 1) <= rem) ymax++;
            while (ymax * ymax > rem) ymax--;
            cnt += 2 * ymax + 1;
        }
        return cnt;
    }
    ```

=== "Python"

    ```python
    from math import isqrt

    def lattice_points_in_circle(r):
        cnt = 0
        r2 = r * r
        for x in range(-r, r + 1):
            ymax = isqrt(r2 - x * x)
            cnt += 2 * ymax + 1
        return cnt
    ```

### 6.2 Đếm điểm nguyên trong hình chữ nhật

Hình chữ nhật từ $(x_1, y_1)$ đến $(x_2, y_2)$:

$$(x_2 - x_1 + 1) \times (y_2 - y_1 + 1)$$

---

## 7. Lỗi thường gặp

```cpp
// std::gcd(0, 0) trả về 0. Nếu hai đỉnh trùng nhau, cạnh bị suy biến.
// Kiểm tra đa giác hợp lệ trước khi áp dụng định lý Pick.

// ĐÚNG: bỏ qua cạnh suy biến
if (dx == 0 && dy == 0) continue; // không đóng góp điểm biên
```

- **Dùng `double` cho $I$:** $5.9999999 \to$ ép `int` thành $5$. Luôn tính trên số nguyên ($2S$, $B$) như §4.
- **Quên trừ đỉnh trùng:** cộng $\gcd+1$ mỗi cạnh rồi quên trừ $n$ đỉnh → $B$ thừa $n$ đơn vị. Công thức §3 ($B = \sum \gcd$) đã trừ sẵn — đừng cộng 1 thêm.
- **Pick chỉ đúng với đa giác đơn:** đa giác tự cắt (hình sao) hoặc có lỗ thì công thức sai. Kiểm tra input trước.
- **Tọa độ lớn:** $x_i y_j$ với $|x|,|y| \le 10^9$ → tích tới $10^{18}$, tổng $n$ cạnh tràn `long long` → dùng `__int128` cho `area2`.

## 8. Bài tập luyện tập (FPTOJ)

| Bài | Nền tảng | Độ khó | Kiểu bài tập (Bản chất) |
|-----|----------|--------|------------------------|
| `pick-triangle` | [Đếm điểm nguyên trong tam giác](https://fptoj.com/problem/pick-triangle) | ⭐ | Định lý Pick |
| `pick-segment` | [Đếm điểm nguyên trên đoạn thẳng](https://fptoj.com/problem/pick-segment) | ⭐ | GCD trên đoạn |
| `pick-polygon` | [Diện tích đa giác và điểm nguyên](https://fptoj.com/problem/pick-polygon) | ⭐⭐ | Shoelace + Pick |
| `pick-rectangle-int` | [Điểm nguyên bên trong hình chữ nhật](https://fptoj.com/problem/pick-rectangle-int) | ⭐ | Đếm điểm nguyên |
| `pick-grid-tri` | [Điểm nguyên trong tam giác vuông](https://fptoj.com/problem/pick-grid-tri) | ⭐⭐ | Pick + GCD |
| `pick-lattice-cnt` | [Đếm cặp điểm nhìn thấy từ gốc](https://fptoj.com/problem/pick-lattice-cnt) | ⭐⭐⭐ | Lưới nguyên + GCD |
| `pick-trapezoid` | [Điểm nguyên trong hình thang](https://fptoj.com/problem/pick-trapezoid) | ⭐⭐ | Pick's theorem |
| `pick-poly-boundary` | [Điểm nguyên trên biên đa giác](https://fptoj.com/problem/pick-poly-boundary) | ⭐⭐ | GCD trên cạnh |
| `pick-star-poly` | [Đa giác hình sao và định lý Pick](https://fptoj.com/problem/pick-star-poly) | ⭐⭐⭐ | Pick mở rộng |
| `pick-triple` | [Giao ba tam giác và điểm nguyên](https://fptoj.com/problem/pick-triple) | ⭐⭐⭐⭐ | Pick + giao đa giác |

## 9. Bài tập tự luận

### Bài 1: Đếm điểm nguyên trong tam giác

**Đề bài:** Cho tam giác có 3 đỉnh tại điểm nguyên $(x_1,y_1), (x_2,y_2), (x_3,y_3)$. Đếm số điểm nguyên nằm **bên trong** tam giác (không tính trên cạnh và đỉnh).

**Input:** 6 số nguyên $x_1, y_1, x_2, y_2, x_3, y_3$ $(|x_i|, |y_i| \leq 10^6)$

**Output:** Số điểm nguyên bên trong.

**Ví dụ:**

| Input | Output |
|-------|--------|
| `0 0 4 0 0 3` | `3` |

**Giải thích:** Tam giác (0,0)-(4,0)-(0,3). Diện tích = 6. Điểm trên cạnh: B = 8. I = 6 - 8/2 + 1 = 3.

??? tip "Lời giải"
    Áp dụng Pick's theorem: $I = S - B/2 + 1$.
    
    === "C++"
    
        ```cpp
        #include <numeric>
        #include <bits/stdc++.h>
        using namespace std;
    
        long long cross(long long x1, long long y1, long long x2, long long y2) {
            return x1 * y2 - x2 * y1;
        }
    
        int main() {
            long long x1, y1, x2, y2, x3, y3;
            cin >> x1 >> y1 >> x2 >> y2 >> x3 >> y3;
            long long area2 = abs(cross(x2 - x1, y2 - y1, x3 - x1, y3 - y1));
            long long B = std::gcd(abs(x2 - x1), abs(y2 - y1))
                         + std::gcd(abs(x3 - x2), abs(y3 - y2))
                         + std::gcd(abs(x1 - x3), abs(y1 - y3));
            long long I = (area2 - B + 2) / 2;
            cout << I << "\n";
        }
        ```

    === "Python"
    
        ```python
        from math import gcd

        x1, y1, x2, y2, x3, y3 = map(int, input().split())
        area2 = abs((x2 - x1) * (y3 - y1) - (x3 - x1) * (y2 - y1))
        B = (gcd(abs(x2 - x1), abs(y2 - y1))
             + gcd(abs(x3 - x2), abs(y3 - y2))
             + gcd(abs(x1 - x3), abs(y1 - y3)))
        print((area2 - B + 2) // 2)
        ```
---

### Bài 2: Đếm điểm nguyên trên đoạn

**Đề bài:** Cho $q$ truy vấn. Mỗi truy vấn cho 2 điểm nguyên $A(x_1,y_1)$ và $B(x_2,y_2)$. Đếm số điểm nguyên nằm trên đoạn $AB$ (bao gồm cả 2 đầu).

**Input:**

- Dòng 1: số nguyên $q$ $(1 \leq q \leq 10^5)$
- $q$ dòng: 4 số nguyên $x_1, y_1, x_2, y_2$ $(|x_i|, |y_i| \leq 10^9)$

**Output:** Với mỗi truy vấn, in ra số điểm nguyên.

**Ví dụ:**

| Input | Output |
|-------|--------|
| `3`<br>`0 0 4 0`<br>`0 0 3 3`<br>`1 1 4 4` | `5`<br>`4`<br>`4` |

??? tip "Lời giải"
    Số điểm nguyên trên đoạn = $\gcd(|x_2-x_1|, |y_2-y_1|) + 1$.
    
    === "C++"
    
        ```cpp
        #include <numeric>
        #include <bits/stdc++.h>
        using namespace std;
        int main() {
            int q; cin >> q;
            while (q--) {
                long long x1, y1, x2, y2;
                cin >> x1 >> y1 >> x2 >> y2;
                cout << std::gcd(abs(x2 - x1), abs(y2 - y1)) + 1 << "\n";
            }
        }
        ```

    === "Python"
    
        ```python
        from math import gcd
        import sys
        input = sys.stdin.readline

        q = int(input())
        for _ in range(q):
            x1, y1, x2, y2 = map(int, input().split())
            print(gcd(abs(x2 - x1), abs(y2 - y1)) + 1)
        ```
---

### Bài 3: Diện tích và điểm nguyên

**Đề bài:** Cho đa giác lồi $n$ đỉnh (tọa độ nguyên). Tính: (1) diện tích, (2) số điểm nguyên trên cạnh, (3) số điểm nguyên bên trong.

**Input:**

- Dòng 1: số nguyên $n$ $(3 \leq n \leq 10^5)$
- $n$ dòng: 2 số nguyên $x_i, y_i$ $(|x_i|, |y_i| \leq 10^6)$

**Output:** 3 số: diện tích (có thể là .5), điểm trên cạnh, điểm bên trong.

**Ví dụ:**

| Input | Output |
|-------|--------|
| `4`<br>`0 0`<br>`4 0`<br>`4 3`<br>`0 3` | `12.0 14 3` |

??? tip "Lời giải"
    Shoelace cho diện tích, $\gcd$ cho điểm trên cạnh, Pick cho điểm bên trong.
    
    === "C++"
    
        ```cpp
        #include <numeric>
        #include <bits/stdc++.h>
        using namespace std;
    
        int main() {
            int n; cin >> n;
            vector<long long> x(n), y(n);
            for (int i = 0; i < n; i++) cin >> x[i] >> y[i];
    
            long long area2 = 0, B = 0;
            for (int i = 0; i < n; i++) {
                int j = (i + 1) % n;
                area2 += x[i] * y[j] - x[j] * y[i];
                B += std::gcd(abs(x[j] - x[i]), abs(y[j] - y[i]));
            }
            area2 = abs(area2);
            long long I = (area2 - B + 2) / 2;
    
            if (area2 % 2 == 0)
                cout << area2 / 2 << ".0 ";
            else
                cout << area2 / 2 << ".5 ";
            cout << B << " " << I << "\n";
        }
        ```

    === "Python"
    
        ```python
        from math import gcd
        import sys
        input = sys.stdin.readline

        n = int(input())
        pts = [tuple(map(int, input().split())) for _ in range(n)]
        area2 = 0
        B = 0
        for i in range(n):
            x1, y1 = pts[i]
            x2, y2 = pts[(i + 1) % n]
            area2 += x1 * y2 - x2 * y1
            B += gcd(abs(x2 - x1), abs(y2 - y1))
        area2 = abs(area2)
        I = (area2 - B + 2) // 2
        area_str = f"{area2 // 2}.0" if area2 % 2 == 0 else f"{area2 // 2}.5"
        print(area_str, B, I)
        ```
---

### Bài 4: Điểm nguyên trong hình chữ nhật

**Đề bài:** Cho hình chữ nhật có 2 đỉnh đối diện $(x_1,y_1)$ và $(x_2,y_2)$. Đếm số điểm nguyên nằm bên trong (không tính trên cạnh).

**Input:** 4 số nguyên $x_1, y_1, x_2, y_2$ $(|x_i|, |y_i| \leq 10^9, x_1 < x_2, y_1 < y_2)$

**Output:** Số điểm nguyên bên trong.

**Ví dụ:**

| Input | Output |
|-------|--------|
| `0 0 3 3` | `4` |
| `1 1 4 5` | `6` |

??? tip "Lời giải"
    $(x_2 - x_1 - 1) \times (y_2 - y_1 - 1)$.

---

**Bài trước:** [← Bài 69: Hình Học Đường Tròn](hinh-hoc-duong-tron.md) | **Bài tiếp theo:** [Bài 71: Góc & Phép Quay →](goc-phep-quay.md)
