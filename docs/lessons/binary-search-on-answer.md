---
title: 'Tìm kiếm nhị phân trên đáp án'
description: 'Dựng phép kiểm tra đơn điệu, chọn khoảng tìm kiếm và dùng nó để tìm đáp án hợp lệ nhỏ nhất hoặc lớn nhất.'
---

# Bài 43: Tìm kiếm nhị phân trên đáp án

> **Tác giả:** FPTOJ Team<br>
> **Nội dung tham khảo từ:** VNOI Wiki - Tìm kiếm nhị phân

## 1. Đây là gì?

### Ẩn dụ: Đoán số

Bạn nghĩ 1 con số từ 1 đến 100. Bạn hỏi: "Số đó ≥ 50 không?" → "Có" → "≥ 75 không?" → "Không" → ... Chỉ cần ~7 câu hỏi!

**Binary Search on Answer** = áp dụng binary search để tìm **giá trị min/max** thỏa mãn điều kiện nào đó.

---

## 2. Nhận biết bài Binary Search on Answer

### Dấu hiệu:
- Đề hỏi tìm **giá trị min/max** thỏa mãn điều kiện
- Có thể viết hàm `check(x)` trả về true/false
- Hàm `check(x)` có tính **đơn điệu**: nếu `check(x) = true` thì `check(x+1) = true` (hoặc ngược lại)

### Ví dụ kinh điển:

> Có N gói hàng, cần chuyển trong D ngày. Mỗi ngày chỉ chở được MAX kg. Tìm MAX nhỏ nhất!

```
check(MAX): Với sức chở MAX, chuyển được trong D ngày không?
- MAX tăng → số ngày giảm → đơn điệu!
- Binary search trên MAX từ max(weights) đến sum(weights)
```

---

## 3. Template

=== "C++"

    ```cpp
    int binarySearchOnAnswer(int lo, int hi) {
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (check(mid))
                hi = mid;       // mid thỏa mãn → thử nhỏ hơn
            else
                lo = mid + 1;   // mid không thỏa → cần lớn hơn
        }
        return lo;
    }
    ```

=== "Python"

    ```python
    def binary_search_on_answer(lo, hi, check):
        while lo < hi:
            mid = lo + (hi - lo) // 2
            if check(mid):
                hi = mid       # mid thỏa mãn → thử nhỏ hơn
            else:
                lo = mid + 1   # mid không thỏa → cần lớn hơn
        return lo
    ```

---

## 4. Các bài toán kinh điển

```matplotlib
iterations = list(range(1, 9))
search_space = [100, 50, 25, 12, 6, 3, 2, 1]
lo_vals = [1, 1, 1, 1, 1, 1, 2, 2]
hi_vals = [100, 50, 25, 12, 6, 3, 2, 2]
mid_vals = [50, 25, 12, 6, 3, 2, 2, 2]

fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(12, 5))

ax1.fill_between(iterations, lo_vals, hi_vals, alpha=0.3, color='#3498db', label='Khoảng tìm kiếm [lo, hi]')
ax1.plot(iterations, mid_vals, 'ro-', linewidth=2, markersize=6, label='mid (giá trị thử)')
ax1.set_xlabel('Lần lặp')
ax1.set_ylabel('Giá trị')
ax1.set_title('Binary Search on Answer: Khoảng tìm kiếm thu hẹp')
ax1.legend(fontsize=9)
ax1.grid(True, alpha=0.3)

ax2.plot(iterations, search_space, 's-', color='#e74c3c', linewidth=2, markersize=6)
ax2.set_xlabel('Lần lặp')
ax2.set_ylabel('Kích thước khoảng tìm kiếm')
ax2.set_title('Kích thước khoảng tìm kiếm giảm một nửa mỗi bước')
ax2.set_yscale('log')
ax2.grid(True, alpha=0.3)
for i, v in enumerate(search_space):
    ax2.text(i + 1, v * 1.2, str(v), ha='center', fontsize=8)

plt.tight_layout()
```

### Bài 1: Capacity To Ship Packages

=== "C++"

    ```cpp
    bool check(vector<int>& weights, int capacity, int days) {
        int cur = 0, daysUsed = 1;
        for (int w : weights) {
            if (cur + w <= capacity) cur += w;
            else { daysUsed++; cur = w; }
        }
        return daysUsed <= days;
    }
    
    int shipWithinDays(vector<int>& weights, int days) {
        int lo = *max_element(weights.begin(), weights.end());
        int hi = accumulate(weights.begin(), weights.end(), 0);
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (check(weights, mid, days)) hi = mid;
            else lo = mid + 1;
        }
        return lo;
    }
    ```

=== "Python"

    ```python
    def ship_within_days(weights, days):
        def check(capacity):
            cur, used = 0, 1
            for w in weights:
                if cur + w <= capacity:
                    cur += w
                else:
                    used += 1
                    cur = w
            return used <= days
    
        lo, hi = max(weights), sum(weights)
        while lo < hi:
            mid = lo + (hi - lo) // 2
            if check(mid):
                hi = mid
            else:
                lo = mid + 1
        return lo
    ```

**Trace số cụ thể:** `weights = [3,2,2,4,1,4]`, `days = 3` → `lo = 4`, `hi = 16`, đáp án đúng là `6`.

| Vòng | `lo` | `hi` | `mid` | `check(mid)` | Giải thích | `lo,hi` mới |
|------|------|------|-------|--------------|------------|--------------|
| 1 | 4 | 16 | 10 | true (2 ngày ≤ 3) | `mid` dư sức → thu hẹp trên | `lo=4, hi=10` |
| 2 | 4 | 10 | 7 | true (3 ngày ≤ 3) | vừa đủ → thử nhỏ hơn | `lo=4, hi=7` |
| 3 | 4 | 7 | 5 | false (4 ngày > 3) | quá nhỏ → nâng dưới | `lo=6, hi=7` |
| 4 | 6 | 7 | 6 | true (3 ngày ≤ 3) | thỏa → thu hẹp trên | `lo=6, hi=6` → dừng |

Kết quả `lo = 6`.

### Bài 2: Koko Eating Bananas

=== "C++"

    ```cpp
    bool check(vector<int>& piles, int speed, int h) {
        long long hours = 0;
        for (int p : piles)
            hours += (p + speed - 1) / speed;  // Làm tròn lên
        return hours <= h;
    }
    
    int minEatingSpeed(vector<int>& piles, int h) {
        int lo = 1, hi = *max_element(piles.begin(), piles.end());
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (check(piles, mid, h)) hi = mid;
            else lo = mid + 1;
        }
        return lo;
    }
    ```

=== "Python"

    ```python
    import math
    
    def min_eating_speed(piles, h):
        def check(speed):
            hours = sum(math.ceil(p / speed) for p in piles)
            return hours <= h
    
        lo, hi = 1, max(piles)
        while lo < hi:
            mid = lo + (hi - lo) // 2
            if check(mid):
                hi = mid
            else:
                lo = mid + 1
        return lo
    ```

**Trace số cụ thể:** `piles = [3,6,7,11]`, `h = 8` → `lo = 1`, `hi = 11`, đáp án đúng là `4`.

| Vòng | `lo` | `hi` | `mid` | `check(mid)` (giờ cần) | Kết quả | `lo,hi` mới |
|------|------|------|-------|-------------------------|---------|--------------|
| 1 | 1 | 11 | 6 | 1+1+2+2 = 6 ≤ 8 | true | `lo=1, hi=6` |
| 2 | 1 | 6 | 3 | 1+2+3+4 = 10 > 8 | false | `lo=4, hi=6` |
| 3 | 4 | 6 | 5 | 1+2+2+3 = 8 ≤ 8 | true | `lo=4, hi=5` |
| 4 | 4 | 5 | 4 | 1+2+2+3 = 8 ≤ 8 | true | `lo=4, hi=4` → dừng |

Kết quả `lo = 4`.

### Bài 3: Aggressive Cows

=== "C++"

    ```cpp
    bool check(vector<int>& stalls, int cows, int minDist) {
        int count = 1, last = stalls[0];
        for (int i = 1; i < stalls.size(); i++) {
            if (stalls[i] - last >= minDist) {
                count++;
                last = stalls[i];
            }
        }
        return count >= cows;
    }
    
    int maxMinDistance(vector<int>& stalls, int cows) {
        sort(stalls.begin(), stalls.end());
        int lo = 1, hi = stalls.back() - stalls[0];
        while (lo < hi) {
            int mid = lo + (hi - lo + 1) / 2;  // +1 để tránh lặp vô hạn
            if (check(stalls, cows, mid)) lo = mid;
            else hi = mid - 1;
        }
        return lo;
    }
    ```

=== "Python"

    ```python
    def aggressive_cows(n, c, stalls):
        stalls.sort()
        lo, hi = 1, stalls[-1] - stalls[0]
        
        def can_place(gap):
            count = 1
            last = stalls[0]
            for i in range(1, n):
                if stalls[i] - last >= gap:
                    count += 1
                    last = stalls[i]
            return count >= c
        
        while lo < hi:
            mid = lo + (hi - lo + 1) // 2
            if can_place(mid):
                lo = mid
            else:
                hi = mid - 1
        return lo
    ```

---

## 5. Lưu ý / Cạm bẫy hay gặp

### Bẫy 1: Lặp vô hạn khi lo + 1 = hi

```cpp
// SAI: Có thể lặp vô hạn khi tìm max mà check(mid) = true
while (lo < hi) {
    int mid = lo + (hi - lo) / 2;  // mid luôn = lo khi hi = lo + 1
    if (check(mid)) lo = mid;       // lo không đổi → lặp vô hạn!
    else hi = mid - 1;
}

// ĐÚNG: Dùng mid = lo + (hi - lo + 1) / 2 khi tìm max
while (lo < hi) {
    int mid = lo + (hi - lo + 1) / 2;  // Làm tròn lên
    if (check(mid)) lo = mid;
    else hi = mid - 1;
}
```

**Quy tắc:** Tìm min → `hi = mid`, Tìm max → `lo = mid` → cần `+1` để tránh lặp vô hạn.

**Ví dụ số kẹt lặp vô hạn:** mẫu tìm max, `lo = 4, hi = 5`, giả sử `check(4) = true`.

| Vòng | `lo` | `hi` | `mid = lo+(hi-lo)/2` | Nhánh | Mới |
|------|------|------|----------------------|-------|-----|
| 1 (SAI) | 4 | 5 | 4 | `check(4)=true` → `lo = mid = 4` | `lo=4, hi=5` — y hệt ban đầu → **kẹt mãi** |
| 1 (ĐÚNG) | 4 | 5 | `4+(5-4+1)/2 = 5` | `check(5)?` nếu true → `lo=5`; nếu false → `hi=4` | Thoát ngay vòng sau |

Bài học: khi `hi = lo + 1`, công thức không `+1` cho `mid = lo`, nên `lo = mid` không tiến triển. Công thức `+1` cho `mid = hi`, đảm bảo khoảng luôn thu hẹp.

### Bẫy 2: Chọn cận sai hoặc để tràn số

Khi tìm đáp án nhỏ nhất, khoảng ban đầu phải chứa đáp án và cận phải phải thỏa phép kiểm tra. Với bài chở gói hàng, chọn gói nặng nhất làm cận trái và tổng trọng lượng làm cận phải. Một khoảng rộng hơn chỉ làm tăng số lần kiểm tra theo logarit, nhưng dùng sai kiểu số có thể làm mất cận ngay từ lúc tính.

```cpp
long long lo = *std::max_element(weights.begin(), weights.end());
long long hi = std::accumulate(weights.begin(), weights.end(), 0LL);
```

Giá trị đầu `0LL` giúp phép cộng dồn dùng `long long` ngay từ đầu. Nếu ngay cả cận ép bởi đề cũng vượt kiểu này, cần một kiểu lớn hơn hoặc cách biểu diễn khác.

### Bẫy 3: Dùng mẫu số nguyên cho đáp án thực

Với miền thực, mỗi lần chia đôi đặt `lo = mid` hoặc `hi = mid` theo tính đơn điệu. Dừng sau số vòng đủ cho sai số yêu cầu, hoặc khi khoảng ngắn hơn ngưỡng sai số. Không dùng bước dịch $1$ như tìm kiếm trên các số nguyên. Chỉ đổi sang số nguyên nếu đề quy định sẵn một lưới giá trị rời rạc và phép đổi không làm thay đổi điều kiện hợp lệ.

### Bẫy 4: Hàm check không đơn điệu

```cpp
// SAI: check không có tính đơn điệu → binary search không áp dụng được
bool check(int x) {
    return x * x - 5 * x + 6 <= 0;  // Parabol → không đơn điệu!
}

// ĐÚNG: Chỉ dùng binary search khi check có tính chất:
// Nếu check(x) = true thì mọi y > x cũng = true (hoặc ngược lại)
```

### Bẫy 5: Quên kiểm tra kết quả cuối cùng

```cpp
// SAI: Trả về lo mà không kiểm tra
return lo;  // Có thể lo không thỏa mãn nếu không có nghiệm!

// ĐÚNG: Kiểm tra sau khi binary search
if (check(lo)) return lo;
return -1;  // Không có nghiệm
```

### Các mẫu bài toán phổ biến

| Mẫu | Mô tả | Ví dụ |
|-----|-------|-------|
| Minimize the maximum | Tìm giá trị max nhỏ nhất | Capacity To Ship, Split Array |
| Maximize the minimum | Tìm giá trị min lớn nhất | Aggressive Cows, Magnetic Balls |
| Find threshold | Tìm giá trị ngưỡng | Koko Eating Bananas, Minimum Speed |
| Min days/time | Tìm thời gian ngắn nhất | Factory Machines, Minimum Time |
| Max distance | Tìm khoảng cách lớn nhất | Magnetic Balls, Minimum Limit |

### Template nhanh: Minimize Maximum

```cpp
int minimizeMaximum(int lo, int hi) {
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (check(mid)) hi = mid;    // mid thỏa mãn → thử nhỏ hơn
        else lo = mid + 1;           // mid không thỏa → cần lớn hơn
    }
    return lo;
}
```

### Template nhanh: Maximize Minimum

```cpp
int maximizeMinimum(int lo, int hi) {
    while (lo < hi) {
        int mid = lo + (hi - lo + 1) / 2;  // +1 tránh lặp vô hạn
        if (check(mid)) lo = mid;           // mid thỏa mãn → thử lớn hơn
        else hi = mid - 1;                  // mid không thỏa → cần nhỏ hơn
    }
    return lo;
}
```

---

## 6. Bài tập luyện tập trên FPTOJ

| # | Bài | Điểm | Độ khó |
|:-:|------|:----:|:------:|
| 1 | [bsa-01 - Xe Tải Chở Hàng](https://fptoj.com/problem/bsa-01) | 10 | ⭐⭐ |
| 2 | [bsa-02 - Khỉ Ăn Chuối](https://fptoj.com/problem/bsa-02) | 10 | ⭐⭐ |
| 3 | [bsa-03 - Bò Trong Chuồng](https://fptoj.com/problem/bsa-03) | 15 | ⭐⭐ |
| 4 | [bsa-04 - Thả Lưới Cá](https://fptoj.com/problem/bsa-04) | 15 | ⭐⭐ |
| 5 | [bsa-05 - Chia Mảng Lớn](https://fptoj.com/problem/bsa-05) | 15 | ⭐⭐ |
| 6 | [bsa-06 - Nhà Máy $K$ Máy](https://fptoj.com/problem/bsa-06) | 20 | ⭐⭐⭐ |
| 7 | [bsa-07 - Căn Bậc Hai Chính Xác](https://fptoj.com/problem/bsa-07) | 20 | ⭐⭐ |
| 8 | [bsa-08 - Hàng Rào Bảo Vệ](https://fptoj.com/problem/bsa-08) | 20 | ⭐⭐⭐ |
| 9 | [bsa-09 - Phân Sách Cho $K$ Sinh Viên](https://fptoj.com/problem/bsa-09) | 25 | ⭐⭐⭐ |
| 10 | [bsa-10 - Đo Dây Cho Đèn Đường](https://fptoj.com/problem/bsa-10) | 25 | ⭐⭐⭐ |
| 11 | [bsa-11 - Robot Cắt Cỏ](https://fptoj.com/problem/bsa-11) | 30 | ⭐⭐⭐⭐ |
| 12 | [bsa-12 - Trạm Phát Sóng](https://fptoj.com/problem/bsa-12) | 30 | ⭐⭐⭐⭐ |

## Bài viết liên quan

- [Bài 4: Tìm kiếm nhị phân](tim-kiem-nhi-phan.md)
- [Bài 8: Kĩ thuật hai con trỏ](ky-thuat-hai-con-tro.md)
- [Bài 40: Quy hoạch động](quy-hoach-dong.md)

## Tài liệu tham khảo

- [VNOI Wiki - Tìm kiếm nhị phân](https://wiki.vnoi.info/algo/basic/binary-search)
- [Topcoder - Binary Search](https://www.topcoder.com/thrive/articles/Binary%20Search)
- [USACO Guide - Binary Search on Answer](https://usaco.guide/silver/binary-search)
- [YouTube - Binary Search on Answer (takeuforward)](https://www.youtube.com/watch?v=MHf6awe89xw)

---

**Bài trước:** [← Bài 42: Quy Hoạch Động Trên DAG](dp-on-dag.md) | **Bài tiếp theo:** [Bài 44: Xâu Ký Tự Cơ Bản →](xau-co-ban.md)
