---
title: 'Thuật toán Manacher: Tìm xâu đối xứng dài nhất'
description: 'Tìm xâu con đối xứng dài nhất trong O(n) bằng thuật toán Manacher. Bài giải thích bán kính, tâm đối xứng và cách lấy kết quả với ví dụ abba.'
---

# Bài 47: Thuật toán Manacher tìm xâu đối xứng dài nhất

> **Tác giả:** FPTOJ Team<br>
> **Nội dung tham khảo từ:** VNOI Wiki - Thuật toán Manacher

## Bản chất vấn đề

**Thuật toán Manacher** tìm xâu con liên tiếp đối xứng dài nhất trong $O(N)$ thời gian. Nó dùng bán kính đã tính ở vị trí đối xứng để tránh so sánh lại những ký tự nằm trong biên phải đã biết. Ví dụ, với xâu `cabbad`, kết quả là `abba`.

**Palindrome** là xâu đọc xuôi ngược đều giống nhau, ví dụ `aba`, `abba`, `racecar`.

Palindrome có hai loại:

| Loại | Ví dụ | Tâm |
|------|-------|-----|
| Lẻ | `aba` | Ký tự `b` ở giữa |
| Chẵn | `abba` | Khoảng giữa hai ký tự `b` |

Cách cài đặt trong bài chèn một ký tự phân cách để dùng chung công thức cho cả hai loại tâm. Nếu cần đếm các xâu đối xứng phân biệt, xem bài [Palindrome Tree](palindrome-tree.md).

So sánh các phương pháp:

| Phương pháp | Độ phức tạp | Ghi chú |
|-------------|-------------|---------|
| Duyệt cặp $(i,j)$, kiểm tra palindrome | $O(N^3)$ | Quá chậm |
| Hash xâu + Binary Search | $O(N \log N)$ | Khá tốt |
| Manacher | $O(N)$ | Tuyến tính, tốt nhất |

---

## Tư duy cốt lõi

### Bước 1: Chèn ký tự đặc biệt

Chèn ký tự `#` giữa mỗi ký tự, thêm `^` ở đầu và `$` ở cuối để tránh kiểm tra biên.

Xâu $S$ = `abba` trở thành $T$ = `^#a#b#b#a#$`.

Sau khi chèn, mọi palindrome đều có độ dài lẻ. Bán kính palindrome tại vị trí $i$ trong $T$ chính là độ dài palindrome gốc trong $S$.

| Xâu gốc | Xâu đã chèn $T$ | Bán kính |
|----------|-------------------|----------|
| `aba` (3 ký tự) | `#a#b#a#` | 3 |
| `abba` (4 ký tự) | `#a#b#b#a#` | 4 |

Công thức: palindrome dài $L$ trong $S$ có bán kính $L$ trong $T$.

### Bước 2: Mảng $P$ và kỹ thuật nhân đôi thông tin

Định nghĩa $P[i]$ = bán kính palindrome lớn nhất có tâm tại $i$ trong $T$.

Ví dụ với $T$ = `^#a#b#b#a#$`:

| Chỉ số $i$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|------------|---|---|---|---|---|---|---|---|---|---|---|
| $T[i]$ | `^` | `#` | `a` | `#` | `b` | `#` | `b` | `#` | `a` | `#` | `$` |
| $P[i]$ | 0 | 0 | 1 | 0 | 1 | 4 | 1 | 0 | 1 | 0 | 0 |

$P[5]=4$ nghĩa là palindrome dài nhất có tâm tại index 5 có bán kính 4, tức là `abba` dài 4 ký tự trong xâu gốc.

### Bước 3: Tận dụng thông tin đã tính

Khi tính $P[i]$, giả sử ta đã biết palindrome bao quanh tâm $C$ với biên phải $R$. Gọi $i_{mirror} = 2C - i$ là điểm đối xứng của $i$ qua $C$.

Nếu $P[i_{mirror}]$ đã biết, ta có thể khởi tạo $P[i]$ mà không cần so sánh lại từ đầu. Có ba trường hợp:

| Trường hợp | Điều kiện | Kết luận |
|------------|-----------|----------|
| 1 | $i \geq R$ | Không có thông tin reuse, $P[i]=0$, mở rộng từ đầu |
| 2 | $i < R$ và $P[i_{mirror}] < R - i$ | Palindrome tại $i_{mirror}$ nằm trong palindrome tại $C$, nên $P[i] = P[i_{mirror}]$ |
| 3 | $i < R$ và $P[i_{mirror}] \geq R - i$ | Palindrome tại $i_{mirror}$ tràn ra ngoài, $P[i] \geq R-i$, cần mở rộng thêm |

Sau khi tính xong $P[i]$, nếu $i + P[i] > R$ thì cập nhật $C = i$, $R = i + P[i]$.

---

## Phân tích tính đúng đắn

**Tại sao kỹ thuật nhân đôi thông tin đúng?**

Palindrome đối xứng qua tâm $C$, nên mọi vị trí $i$ nằm trong palindrome tâm $C$ đều có "bản sao" tại $i_{mirror} = 2C - i$.

Trường hợp 2: $P[i_{mirror}] < R - i$ nghĩa là toàn bộ palindrome tại $i_{mirror}$ nằm trong phạm vi $[C-(R-C), R]$. Do đối xứng, palindrome tại $i$ có ít nhất cùng bán kính, và không thể lớn hơn vì ký tự ngay bên ngoài biên đã khác.

Trường hợp 3: $P[i_{mirror}] \geq R - i$ nghĩa là palindrome tại $i_{mirror}$ chạm hoặc vượt biên phải $R$. Do đối xứng, palindrome tại $i$ có ít nhất bán kính $R-i$. Phần vượt ra ngoài chưa được kiểm tra, nên cần mở rộng thêm.

**Tại sao duyệt từ trái sang phải đảm bảo đúng?**

Khi duyệt $i$ từ 1 đến $n-2$, mỗi vị trí chỉ cập nhật $C$ và $R$ khi mở rộng ra ngoài. Biên phải $R$ chỉ tăng, không giảm. Mọi $i < R$ đều có thể reuse thông tin từ $i_{mirror} < i$ (vì $i_{mirror} = 2C - i < C < i$).

---

## Đánh giá độ phức tạp

| Yếu tố | Phân tích |
|---------|-----------|
| Thời gian | $O(N)$ - mỗi vị trí $i$ chỉ mở rộng khi $R$ tăng, mà $R$ tối đa tăng $2N+1$ lần |
| Không gian | $O(N)$ - mảng $P$ độ dài $2N+1$ |

**Chứng minh thời gian tuyến tính:** Biên phải $R$ bắt đầu từ 0, chỉ tăng khi mở rộng. Tổng số lần tăng $R$ qua toàn bộ vòng lặp là $O(N)$. Mọi lần gán $P[i] = P[i_{mirror}]$ hoặc $P[i] = R-i$ đều là $O(1)$. Do đó tổng thời gian là $O(N)$.

---

## Code triển khai

=== "C++"

    ```cpp
    #include <bits/stdc++.h>
    using namespace std;

    string preprocess(string s) {
        string t = "^";
        for (char c : s) {
            t += '#';
            t += c;
        }
        t += "#$";
        return t;
    }

    pair<int,int> manacher(string s) {
        string t = preprocess(s);   // chèn ký tự # để chuyển về palindrome lẻ
        int n = t.length();
        vector<int> P(n, 0);
        int C = 0, R = 0;            // tâm C và biên phải R

        for (int i = 1; i < n - 1; i++) {
            int i_mirror = 2 * C - i; // vị trí đối xứng của i qua C

            if (i < R)                 // tận dụng thông tin đã tính
                P[i] = min(R - i, P[i_mirror]);

            while (t[i + P[i] + 1] == t[i - P[i] - 1])  // mở rộng palindrome
                P[i]++;

            if (i + P[i] > R) {        // cập nhật tâm và biên phải
                C = i;
                R = i + P[i];
            }
        }

        int maxLen = 0, center = 0;
        for (int i = 1; i < n - 1; i++) {
            if (P[i] > maxLen) {
                maxLen = P[i];
                center = i;
            }
        }

        int start = (center - maxLen) / 2;  // chuyển về chỉ số trong xâu gốc
        return {start, maxLen};
    }

    int main() {
        string s = "babad";
        auto [start, len] = manacher(s);
        cout << s.substr(start, len) << endl;
    }
    ```

=== "Python"

    ```python
    def manacher(s):
        t = '^#' + '#'.join(s) + '#$'  # chèn ký tự # để chuyển về palindrome lẻ
        n = len(t)
        p = [0] * n
        c, r = 0, 0                      # tâm C và biên phải R
        for i in range(1, n - 1):
            if i < r:                    # tận dụng thông tin đã tính
                p[i] = min(r - i, p[2 * c - i])
            while t[i + p[i] + 1] == t[i - p[i] - 1]:  # mở rộng palindrome
                p[i] += 1
            if i + p[i] > r:             # cập nhật tâm và biên phải
                c, r = i, i + p[i]
        max_len = max(p)
        center = p.index(max_len)
        start = (center - max_len) // 2  # chuyển về chỉ số trong xâu gốc
        return s[start:start + max_len]
    ```

---

## Bước chạy chi tiết

Ví dụ với xâu $S$ = `abba`, xâu đã chèn $T$ = `^#a#b#b#a#$`.

| $i$ | $T[i]$ | $i < R$? | Khởi tạo $P[i]$ | Mở rộng | $P[i]$ | $C$ | $R$ |
|-----|---------|----------|------------------|---------|---------|-----|-----|
| 1 | `#` | Không | 0 | `t[2]=a` vs `t[0]=^` khác | 0 | 1 | 1 |
| 2 | `a` | Không | 0 | `t[3]=#` vs `t[1]=#` bằng, `t[4]=b` vs `t[0]=^` khác | 1 | 2 | 3 |
| 3 | `#` | Không | 0 | `t[4]=b` vs `t[2]=a` khác | 0 | 2 | 3 |
| 4 | `b` | Không | 0 | `t[5]=#` vs `t[3]=#` bằng, `t[6]=b` vs `t[2]=a` khác | 1 | 4 | 5 |
| 5 | `#` | Không | 0 | `t[6]=b` vs `t[4]=b` bằng, `t[7]=#` vs `t[3]=#` bằng, `t[8]=a` vs `t[2]=a` bằng, `t[9]=#` vs `t[1]=#` bằng, `t[10]=$` vs `t[0]=^` khác | 4 | 5 | 9 |
| 6 | `b` | Có ($6<9$) | $\min(3, P[4])=\min(3,1)=1$ | `t[8]=a` vs `t[4]=b` khác | 1 | 5 | 9 |
| 7 | `#` | Có ($7<9$) | $\min(2, P[3])=\min(2,0)=0$ | `t[8]=a` vs `t[6]=b` khác | 0 | 5 | 9 |
| 8 | `a` | Có ($8<9$) | $\min(1, P[2])=\min(1,1)=1$ | Mở rộng ra ngoài $R$, kiểm tra thêm | 1 | 5 | 9 |
| 9 | `#` | Không | 0 | `t[10]=$` vs `t[8]=a` khác | 0 | 5 | 9 |

Kết quả: $P[5]=4$, palindrome dài nhất có tâm tại index 5 trong $T$, vị trí bắt đầu trong $S$ là $(5-4)/2=0$, độ dài 4, tức là `abba`.

---

## Ứng dụng

| Bài toán | Độ phức tạp | Ghi chú |
|----------|-------------|---------|
| Tìm palindrome dài nhất | $O(N)$ | Bài toán cơ bản |
| Đếm số palindrome con | $O(N)$ | Tổng $\sum P[i] / 2$ |
| Kiểm tra xâu có palindrome độ dài $K$ | $O(N)$ | Kiểm tra $\max(P) \geq K$ |
| Tìm tất cả palindrome | $O(N^2)$ | Duyệt và in từ mảng $P$ |
| Palindrome dài nhất chứa ký tự tại vị trí $i$ | $O(N)$ | Dùng $P[i]$ |

---

## Lưu ý

- Manacher chỉ áp dụng cho xâu, không áp dụng cho mảng số
- Nếu chỉ cần kiểm tra palindrome: Hash xâu cũng được ($O(N)$)
- Khi chèn `#`, độ dài xâu tăng gấp đôi, chú ý bộ nhớ
- Không cần chèn `^` và `$` nếu cẩn thận kiểm tra biên trong code
- Manacher là thuật toán "hai con trỏ" kết hợp "tận dụng thông tin đã tính"

### Lỗi thường gặp: SAI / ĐÚNG

**Lỗi 1: Nhầm $P[i]$ trên $T$ với độ dài trên $S$**

$P[i]$ là bán kính trên xâu đã chèn $T$ (đếm cả `#`), nhưng may mắn là con số này **bằng đúng** độ dài palindrome trên xâu gốc $S$. Ví dụ $T$ = `^#a#b#b#a#$`, $P[5] = 4$ → palindrome gốc dài $4$ (`abba`).

```cpp
// SAI: tưởng P[i] là độ dài trên T nên chia 2
int len = P[center] / 2;  // ra 2, sai! đáp án đúng là 4

// ĐÚNG: P[i] dùng trực tiếp làm độ dài trên S
int len = P[center];  // = 4, đúng
```

**Lỗi 2: Không hiểu công thức `start = (center - maxLen) / 2`**

Vì $T$ = `^` + (`#` + ký tự) lặp lại, nên vị trí $i$ trong $T$ ứng với vị trí $(i - 2) / 2$ trong $S$ (trừ 1 ký tự `^` đầu và chia 2 do mỗi ký tự gốc chiếm 2 ô trong $T$). Biên trái palindrome trong $T$ là $center - maxLen$, nên vị trí bắt đầu trong $S$ là $(center - maxLen) / 2$ (số 2 ở mẫu số triệt tiêu `^` và `#`).

Kiểm tra số: $center = 5$, $maxLen = 4$ → $start = (5 - 4) / 2 = 0$ (đúng, `abba` bắt đầu tại 0). Với $S$ = `babad`, palindrome `bab` có $center = 4$, $maxLen = 3$ → $start = (4-3)/2 = 0$ (đúng).

```cpp
// SAI: quên chia 2 hoặc trừ sai offset
int start = center - maxLen;  // ra 1, sai!

// ĐÚNG:
int start = (center - maxLen) / 2;
```

**Lỗi 3: Quên `^` và `$` (lính gác 2 đầu)**

Không có `^$`, vòng `while (t[i+P[i]+1] == t[i-P[i]-1])` sẽ đọc ra ngoài mảng khi palindrome chạm biên → crash hoặc rác.

```cpp
// SAI: không có lính gác, phải kiểm tra biên thủ công
string t = "#";
for (char c : s) { t += c; t += '#'; }  // while cần thêm i-P[i]-1 >= 0 && i+P[i]+1 < n

// ĐÚNG: thêm ^$ thì while không bao giờ tràn vì ^ != $ chặn 2 đầu
string t = "^";
for (char c : s) { t += '#'; t += c; }
t += "#$";
```

---

## Bài tập luyện tập

| Bài | FPTOJ | Độ khó | Chủ đề |
|-----|-------|--------|--------|
| `stra-mana` | [Palindrome dài nhất](https://fptoj.com/problem/stra-mana) | ⭐⭐⭐ | Manacher cơ bản |
| `stra-cntpal` | [Đếm palindrome con](https://fptoj.com/problem/stra-cntpal) | ⭐⭐⭐ | Đếm palindrome |
| `strh-palind` | [Palindrome với Hash](https://fptoj.com/problem/strh-palind) | ⭐⭐⭐ | Palindrome + Hash |
| `strk-kmp` | [Tìm xâu mẫu KMP](https://fptoj.com/problem/strk-kmp) | ⭐⭐ | KMP tìm xâu |
| `stra-lcp` | [LCP trên SA](https://fptoj.com/problem/stra-lcp) | ⭐⭐⭐⭐ | SA + LCP |
| `man-pk` | [Đếm palindrome độ dài K](https://fptoj.com/problem/man-pk) | ⭐⭐⭐ | Manacher + đếm |
| `man-cmn` | [Palindrome chung hai vị trí](https://fptoj.com/problem/man-cmn) | ⭐⭐⭐ | Manacher + RMQ |
| `man-cnt` | [Đếm cặp palindrome](https://fptoj.com/problem/man-cnt) | ⭐⭐⭐ | Manacher + đếm |
| `man-even` | [Palindrome độ dài chẵn](https://fptoj.com/problem/man-even) | ⭐⭐⭐ | Manacher + chẵn |
| `man-pos` | [Palindrome chứa vị trí](https://fptoj.com/problem/man-pos) | ⭐⭐⭐ | Manacher + vị trí |
| `man-com` | [Palindrome chung hai xâu](https://fptoj.com/problem/man-com) | ⭐⭐⭐⭐ | Manacher + hai xâu |
| `man-odd3` | [Liệt kê palindrome độ dài 3](https://fptoj.com/problem/man-odd3) | ⭐⭐ | Manacher + O(N) |
| `man-dst` | [Đếm palindrome phân biệt](https://fptoj.com/problem/man-dst) | ⭐⭐⭐ | Manacher + Hash |

## Bài viết liên quan

- [Bài 45: KMP & Z-Algorithm](kmp-tim-xau.md)
- [Bài 46: Hash xâu](hash-xau-z-algorithm.md)

## Tài liệu tham khảo

- [VNOI Wiki - Manacher](https://wiki.vnoi.info/algo/string/manacher)
- [CP-Algorithms - Manacher's Algorithm](https://cp-algorithms.com/string/manacher.html)
- [GeeksforGeeks - Manacher's Algorithm](https://www.geeksforgeeks.org/dsa/manachers-algorithm-linear-time-longest-palindrome-substring-part-1/)
- [YouTube - Manacher's Algorithm (takeuforward)](https://www.youtube.com/watch?v=nbTSfr1HFKs)

---

**Bài trước:** [← Bài 46: Hash Xâu & Z-Algorithm](hash-xau-z-algorithm.md) | **Bài tiếp theo:** [Bài 48: Suffix Array →](suffix-array.md)
