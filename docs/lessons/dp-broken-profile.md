---
title: 'Quy hoạch động lát gạch (Broken Profile)'
description: 'Dùng bitmask lưu các ô đã bị gạch nhô sang, sinh mặt nạ cột kế và chạy tay bài đếm cách lát bảng 2×3.'
---

# Bài 97: Quy hoạch động lát gạch (Broken Profile)

> **Tác giả:** FPTOJ Team<br>
> **Nội dung tham khảo từ:** CP-Algorithms - Dynamic Programming on Broken Profile, CSES Problem Set

---

## 1. Lát bảng bằng domino

Cho bảng $N$ hàng, $M$ cột. Đếm số cách phủ kín bằng domino $1\times2$ hoặc $2\times1$, lấy dư theo $10^9+7$. Ta duyệt theo cột và có thể chọn chiều nhỏ làm số hàng vì xoay bảng không đổi số cách lát.

Trước khi xử lý một cột, các ô ở bên trái đã kín. Thông tin ta cần giữ là những viên gạch ngang nhô từ cột trước sang cột hiện tại. Ta dùng $N$ bit để ghi các ô chúng chiếm.

## 2. Từ `mask` sang `next_mask`

Bit $i$ của `mask` bằng $1$ nếu ô ở hàng $i$ đã được một viên ngang từ cột trước phủ. Ta đi từ trên xuống và tìm cách lấp ô trống đầu tiên.

- Nếu ô đã được phủ, đi xuống hàng kế.
- Nếu đặt gạch ngang, lấp ô hiện tại và bật bit $i$ của `next_mask` để đánh dấu ô bị chiếm ở cột sau.
- Nếu đặt gạch dọc, hai ô cùng cột phải còn trống. Đi xuống hai hàng và giữ nguyên `next_mask`.

Khi xuống hết cột, cộng số cách của trạng thái hiện tại vào trạng thái `next_mask`. Mỗi cách lát hoàn chỉnh cho đúng một dãy lựa chọn, vì ở mỗi bước ta luôn xét ô trống đầu tiên và viên gạch phủ ô đó bắt buộc nằm ngang hoặc dọc.

### Chạy tay với bảng $2\times3$

Dùng bit thấp nhất cho hàng trên. Từ `00`, ta có thể đặt một viên dọc để sang `00`, hoặc đặt hai viên ngang để sang `11`. Từ `11`, cột đã kín và chỉ có cách sang `00`. Bảng dưới mô phỏng code. Ngay cả ở bước cuối, code vẫn sinh các mặt nạ nhô ra ngoài biên rồi loại chúng bằng cách chỉ lấy `dp[0]`.

| Số cột đã xử lý | Số cách với `00` | Số cách với `11` |
| --- | --- | --- |
| 0 | 1 | 0 |
| 1 | 1 | 1 |
| 2 | 2 | 1 |
| 3 | 3 | 2 |

Kết quả là $3$. Có một cách dùng ba viên dọc và hai cách đặt cặp viên ngang, lần lượt ở cột $1$–$2$ hoặc $2$–$3$. Hai cách dở dang với mặt nạ `11` ở bước cuối nhô ra ngoài bảng nên bị loại.

## 3. Hai cách tổ chức chuyển trạng thái

Code bên dưới dùng **DP theo cột**. Ở mỗi cột, nó duyệt `mask` rồi sinh các `next_mask` hợp lệ bằng đệ quy. Một cận trên cho cách cài đặt này là $O(M3^N)$ thời gian và $O(2^N)$ bộ nhớ. Có thể dùng hai mảng DP luân phiên vì mỗi cột chỉ phụ thuộc cột trước.

Biến thể **DP từng ô** dùng một mặt nạ cho đường biên ngay tại ô đang xét. Bit ở hàng đã đi qua mô tả cột sau, còn bit ở hàng chưa đi qua mô tả cột hiện tại. Khi xử lý một ô, cập nhật mặt nạ ngay rồi chuyển sang ô kế tiếp. Với tối đa hai chuyển tiếp từ mỗi trạng thái, biến thể này tốn $O(NM2^N)$ thời gian và $O(2^N)$ bộ nhớ.

## Code minh họa

### Đếm số cách lát gạch $1 \times 2$ và $2 \times 1$ trên lưới $N \times M$ (CSES - Counting Tilings)

=== "C++"

    ```cpp
    #include <bits/stdc++.h>
    using namespace std;

    const long long MOD = 1e9 + 7;
    int n, m;

    // Sinh tất cả next_mask hợp lệ khi điền kín phần còn lại của một cột từ `mask`
    void generateTransitions(int row, int mask, int nextMask,
                             long long ways, vector<long long>& nextDp) {
        if (row == n) {
            nextDp[nextMask] = (nextDp[nextMask] + ways) % MOD;
            return;
        }
        if (mask & (1 << row)) {
            // Ô (row) đã được lấp từ cột trước nhô sang -> bỏ qua tới row + 1
            generateTransitions(row + 1, mask, nextMask, ways, nextDp);
        } else {
            // Lựa chọn 1: Đặt gạch ngang 1x2 -> nhô sang cột tiếp theo ở vị trí `row`
            generateTransitions(row + 1, mask, nextMask | (1 << row), ways, nextDp);
            // Lựa chọn 2: Đặt gạch dọc 2x1 -> cần row + 1 < n và ô (row + 1) còn trống
            if (row + 1 < n && !(mask & (1 << (row + 1)))) {
                generateTransitions(row + 2, mask, nextMask, ways, nextDp);
            }
        }
    }

    int main() {
        ios_base::sync_with_stdio(false);
        cin.tie(nullptr);

        cin >> n >> m;
        // Lưu ý: luôn đặt chiều nhỏ làm n nếu lưới có thể xoay (khi bài toán đối xứng)
        vector<long long> dp(1 << n, 0);
        dp[0] = 1; // Trước cột đầu tiên không có gạch nào nhô từ trái sang

        for (int col = 0; col < m; col++) {
            vector<long long> nextDp(1 << n, 0);
            for (int mask = 0; mask < (1 << n); mask++) {
                if (dp[mask] == 0) continue;
                generateTransitions(0, mask, 0, dp[mask], nextDp);
            }
            dp.swap(nextDp);
        }

        // Sau cột cuối cùng, không được còn gạch nhô ra ngoài biên phải (mask = 0)
        cout << dp[0] << "\n";
        return 0;
    }
    ```

=== "Python"

    ```python
    import sys
    input = sys.stdin.readline

    MOD = 10**9 + 7

    def solve():
        n, m = map(int, input().split())
        if (n * m) % 2 == 1:
            print(0)
            return

        # Cài đặt theo từng ô (Broken Profile O(N * M * 2^N)) - nhanh trên Python
        dp = [0] * (1 << n)
        dp[0] = 1

        for _ in range(m):
            for row in range(n):
                ndp = [0] * (1 << n)
                bit = 1 << row
                for mask in range(1 << n):
                    ways = dp[mask]
                    if ways == 0:
                        continue
                    if mask & bit:
                        # Ô đã có gạch nhô từ trước -> xóa bit để mở đường cho phần mới
                        ndp[mask ^ bit] = (ndp[mask ^ bit] + ways) % MOD
                    else:
                        # Đặt gạch ngang 1x2 -> bật bit tại row (nhô sang phải)
                        ndp[mask | bit] = (ndp[mask | bit] + ways) % MOD
                        # Đặt gạch dọc 2x1 -> cần ô (row+1) đang ở trạng thái trống
                        # Lưu ý trong vòng từng ô: chỉ khi bit (row+1) == 0 mới nối dọc được!
                        if row + 1 < n and not (mask & (1 << (row + 1))):
                            nmask = mask | (1 << (row + 1))
                            ndp[nmask] = (ndp[nmask] + ways) % MOD
                dp = ndp

        print(dp[0])

    if __name__ == "__main__":
        solve()
    ```

---

## 4. Lỗi thường gặp (SAI / ĐÚNG)

- **Lấy nhầm kết quả sau cột cuối:** Tổng mọi `dp[mask]` ở cột cuối là **sai** vì các trạng thái `mask != 0` tương ứng với gạch nhô tràn ra ngoài mép bảng. Đáp án đúng **luôn là `dp[0]`**.
- **Nhầm thứ tự xét hàng trong bản từng ô:** Với vòng lặp từng ô $(0 \to N-1)$, khi đặt gạch dọc tại hàng `row`, bạn **bật bit `row + 1`** (và KHÔNG bật bit `row`) để đánh dấu ô `row + 1` đã bị chiếm trước khi con trỏ vòng lặp bước xuống `row + 1`!
- **Quên hoán đổi chiều nhỏ nếu cho phép:** Nếu đề cho $N = 1000, M = 10$, chỉ cần đổi vai trò $N \leftrightarrow M$ trước khi DP để giữ trạng thái $2^{\min(N, M)}$ luôn nhỏ!

---

## 5. Bài tập luyện tập

### Bài tập trên FPTOJ

| Mã bài | Tên bài tập | Độ khó | Kiểu bài tập (Bản chất) | Bài học lý thuyết |
| :--- | :--- | :---: | :--- | :--- |
| `bp-domino-tiling` | [Lát gạch Domino (Broken Profile)](https://fptoj.com/problem/bp-domino-tiling) | ⭐⭐⭐ | Lát domino $1 \times 2, 2 \times 1$ cơ bản | [DP on Broken Profile](dp-broken-profile.md) |
| `bp-broken-grid` | [Lát gạch trên bảng có ô hỏng](https://fptoj.com/problem/bp-broken-grid) | ⭐⭐⭐⭐ | Broken Profile trên lưới có vật cản | [DP on Broken Profile](dp-broken-profile.md) |
| `bp-l-tiling` | [Lát gạch chữ L (Tromino)](https://fptoj.com/problem/bp-l-tiling) | ⭐⭐⭐⭐⭐ | Broken Profile nhiều trạng thái gạch xoay | [DP on Broken Profile](dp-broken-profile.md) |

### Bài tập tham khảo thêm

| Bài toán | Nền tảng | Độ khó | Yêu cầu |
| :--- | :--- | :---: | :--- |
| [CSES - Counting Tilings](https://cses.fi/problemset/task/2181) | CSES | ⭐⭐⭐⭐ | Đếm số cách lát domino $1 \times 2, 2 \times 1$ trên lưới $N \times M$ |
| [SPOJ - M3TILE](https://www.spoj.com/problems/M3TILE/) | SPOJ | ⭐⭐⭐ | Lát gạch bảng $3 \times N$ |
| [Codeforces 70E / AtCoder ABC290 Ex](https://atcoder.jp/) | CF / AtCoder | ⭐⭐⭐⭐ | Các biến thể DP Bitmask trên biên / cây |

---

**Bài trước:** [← Bài 96: Tối ưu Quy Hoạch Động 1 Chiều (1D/1D DP Optimization)](dp-1d1d.md) | **Bài tiếp theo:** [Bài 98: Aho-Corasick →](aho-corasick.md)
