---
description: Lộ trình học Lập trình thi đấu từ zero đến ICPC/VOI — 100+ bài học thuật toán có code mẫu và bài tập
---
# 🌟 Hành trình Lập trình Thi đấu: Từ Zero đến Hero

Chào mừng bạn đến với **Vũ trụ Lập trình Thi đấu** của FPTOJ! Bạn có thể xem đây như một trò chơi nhập vai (RPG), nơi bạn bắt đầu từ một "Tân thủ" và rèn luyện kỹ năng qua từng thử thách để trở thành một "Đại cao thủ" (Grandmaster). 

!!! warning "Lưu ý sống còn: Hãy trang bị vũ khí trước khi ra trận!"
    Nếu bạn **chưa từng viết code** hoặc chưa tự tin với kỹ năng lập trình, hãy mài dũa "vũ khí" của mình trước tiên:
    👉 Học [**Chương 1: Python cho Thi Đấu**](../coding/python/index.md) 
    👉 Hoặc [**Chương 2: C++ cho Thi Đấu**](../coding/cpp/index.md) 
    
    *Tuyệt đối không lao vào học thuật toán khi chưa nắm vững cú pháp ngôn ngữ!*

---

## Bài học thường được tra cứu

| Chủ đề | Bài học |
| --- | --- |
| Cây và truy vấn đoạn | [Cây tìm kiếm nhị phân (BST)](bst.md), [Segment Tree](segment-tree.md), [BIT 2D](bit-2d.md) |
| Truy vấn trên đồ thị và cây | [DSU Rollback](dsu-rollback.md), [Euler Tour trên cây](euler-tour-tree.md) |
| Xử lý xâu | [Thuật toán Manacher](manacher.md) |
| Hình học và đại số tuyến tính | [Định lý Pick](dinh-ly-pick.md), [Khử Gauss](khu-gauss.md), [Nhân ma trận](nhan-ma-tran.md) |

## 🗺️ Bản đồ Thăng cấp (Roadmap)

Dưới đây là sa bàn chiến lược giúp bạn định hướng lộ trình. Hãy kiên nhẫn đi từng bước, xây chắc móng nhà trước khi lên tầng cao!

```mermaid
graph TD
    Start((Khởi hành)) --> N1
    
    subgraph Giai_doan_Tan_thu[Giai đoạn: Tân thủ]
        N1["🟢 Nhóm 1: Nhập môn<br/>(Nền tảng sống còn)"]:::level1
        N2["🔵 Nhóm 2: Kỹ thuật cơ bản<br/>(Vũ khí thiết yếu)"]:::level2
        N3["🔵 Nhóm 3: CTDL cơ bản<br/>(Túi đồ sinh tồn)"]:::level2
        N1 --> N2 --> N3
    end

    subgraph Giai_doan_Dot_pha[Giai đoạn: Đột phá]
        N4["🟡 Nhóm 4: Đồ thị cơ bản"]:::level3
        N5["🟡 Nhóm 5: Quy hoạch động"]:::level3
        N3 --> N4
        N3 --> N5
    end

    subgraph Giai_doan_Cao_thu[Giai đoạn: Cao thủ]
        N6["🟠 Nhóm 6: Xử lý xâu"]:::level4
        N7["🟠 Nhóm 7: Toán & Số học"]:::level4
        N8["🟠 Nhóm 8: Hình học"]:::level4
        N5 --> N6
        N3 --> N7
        N3 --> N8
    end
    
    subgraph Giai_doan_Truyen_thuyet[Giai đoạn: Truyền thuyết]
        N10["🔴 Nhóm 10, 11, 12, 13, 14<br/>(Đỉnh cao Thuật toán)"]:::level4
        N4 --> N10
        N5 --> N10
    end
```
*(Bạn muốn xem gợi ý mốc thời gian cụ thể cho từng giai đoạn? [Xem Lộ trình chi tiết tại đây](roadmap.md))*

---

## 🎒 Giai đoạn 1: Những bước chân đầu tiên (Tân thủ)

> **Mục tiêu:** Xây dựng tư duy thuật toán cơ bản. Sau khi cày xong khu vực này, bạn có thể "solo" được 60-70% các bài toán mức độ dễ.

### 🟢 Nhóm 1: Nhập môn (Bài 1 - 7)
| # | Bài học | Mô tả ngắn gọn | Độ khó |
|---|---------|-------|--------|
| 01 | [Setup môi trường thi đấu](setup-moi-truong.md) | Cài đặt VS Code, Template C++/Python chuẩn. | ⭐ |
| 02 | [Độ phức tạp thời gian](do-phuc-tap-thoi-gian.md) | Cách ước lượng xem code của bạn có bị Time Limit Exceeded (TLE) không. | ⭐ |
| 03 | [Thuật toán sắp xếp](thuat-toan-sap-xep.md) | Cách để biến một đống hỗn độn thành có trật tự. | ⭐⭐ |
| 04 | [Tìm kiếm nhị phân](tim-kiem-nhi-phan.md) | Tuyệt kỹ tìm đồ cực nhanh như cách lật từ điển. | ⭐⭐ |
| 05 | [Phép toán bit](phep-toan-bit.md) | Trực tiếp điều khiển bộ nhớ với AND, OR, XOR. | ⭐⭐ |
| 06 | [Fun with Bits](fun-with-bits.md) | Các mẹo vặt ma thuật thao tác trên Bit. | ⭐⭐ |
| 07 | [Đệ quy và quay lui](de-quy-va-quay-lui.md) | Cách giải quyết một vấn đề lớn bằng cách chia nó thành các phiên bản nhỏ hơn của chính nó. | ⭐⭐ |

### 🔵 Nhóm 2: Kỹ thuật cơ bản (Bài 8 - 12)
| # | Bài học | Mô tả ngắn gọn | Độ khó |
|---|---------|-------|--------|
| 08 | [Kĩ thuật hai con trỏ](ky-thuat-hai-con-tro.md) | Mẹo dùng 2 ngón tay chỉ vào mảng để tìm đáp án cực nhanh. | ⭐⭐ |
| 09 | [Mảng, Stack, Prefix Sum](mang-stack-prefix-sum.md) | Những cấu trúc dữ liệu nền tảng bạn sẽ dùng hằng ngày. | ⭐⭐ |
| 10 | [Lũy thừa nhị phân & Sàng nguyên tố](luy-thua-nhi-phan-sang-nguyen-to.md) | Tính toán nhanh như chớp và sàng lọc các số nguyên tố. | ⭐⭐ |
| 11 | [Chia đôi tập (Meet in the Middle)](meet-in-the-middle.md) | Phương pháp bẻ đôi bài toán để vượt rào giới hạn thời gian. | ⭐⭐ |
| 12 | [Rời rạc hoá (Nén số)](discretization.md) | Mẹo thu nhỏ các con số khổng lồ về một không gian dễ quản lý. | ⭐ |

### 🔵 Nhóm 3: Cấu trúc dữ liệu (CTDL) cơ bản (Bài 13 - 30)
| # | Bài học | Mô tả ngắn gọn | Độ khó |
|---|---------|-------|--------|
| 13 | [Linked List chi tiết](linked-list.md) | Danh sách liên kết - linh hoạt hơn mảng truyền thống. | ⭐⭐ |
| 14 | [Queue cơ bản](queue.md) | Xếp hàng chờ đến lượt (FIFO - First In First Out). | ⭐⭐ |
| 15 | [Hash Table](hash-table.md) | Bảng băm giúp truy xuất dữ liệu trong chớp mắt (O(1)). | ⭐⭐ |
| 16 | [Heap (Hàng đợi ưu tiên)](heap.md) | Hàng đợi dành riêng cho "VIP" - giá trị lớn/nhỏ luôn đứng đầu. | ⭐⭐ |
| 17 | [DSU (Gộp tập hợp)](dsu.md) | Kỹ năng liên kết các nhóm bạn và kiểm tra xem ai quen ai. | ⭐⭐ |
| 18 | [DSU Rollback](dsu-rollback.md) | Gộp nhóm rồi nhưng lại muốn "quay xe". | ⭐⭐⭐ |
| 19 | [Deque & Sliding Window](deque-sliding-window.md) | Xếp hàng nhưng có thể chen ngang cả đầu lẫn cuối. | ⭐⭐⭐ |
| 20 | [Trie](trie.md) | Cây tiền tố - cứu tinh cho các bài toán tìm kiếm từ vựng. | ⭐⭐⭐ |
| 21 | [Segment Tree](segment-tree.md) | Cây phân đoạn - Vũ khí tối thượng xử lý truy vấn trên mảng. | ⭐⭐⭐ |
| 22 | [Cải tiến Segment Tree](improved-seg-tree.md) | Nâng cấp Segment Tree để cập nhật hàng loạt siêu tốc (Lazy). | ⭐⭐⭐ |
| 23 | [Fenwick Tree (BIT)](fenwick-tree.md) | Nhỏ gọn, chạy nhanh, dễ code - thay thế hoàn hảo cho Segment Tree. | ⭐⭐⭐ |
| 24 | [BIT 2D](bit-2d.md) | Nâng cấp Fenwick Tree lên không gian 2 chiều. | ⭐⭐⭐ |
| 26 | [Persistent Segment Tree](persistent-segment-tree.md) | Giữ lại các phiên bản lịch sử để "du hành thời gian" lúc cần. | ⭐⭐⭐ |
| 27 | [Skip List](skip-list.md) | Cấu trúc dữ liệu nhảy vọt đầy tính xác suất. | ⭐⭐⭐ |
| 28 | ["Nhảy nhị phân" O(n)](binary-lifting-array.md) | Nhảy cóc bậc 2^k để tìm đường đi siêu tốc. | ⭐⭐⭐ |
| 29 | [Static Wavelet Tree](wavelet-tree.md) | CTDL cực mạnh để đếm số lượng phần tử nhỏ hơn X trong khoảng. | ⭐⭐⭐ |
| 30 | [Interval Tree](interval-tree.md) | Truy vấn tìm sự giao nhau của các đoạn thẳng. | ⭐⭐⭐⭐ |

---

## Giai đoạn 2: Đột phá ranh giới (Trung cấp)

> **Mục tiêu:** Mở khóa hai kỹ năng khó nhằn nhất nhưng mạnh mẽ nhất: Đồ thị và Quy hoạch động. Đây là nơi phân loại giữa tân thủ và cao thủ!

### Nhóm 4: Thuật toán đồ thị (Bài 31 - 37)
| # | Bài học | Mô tả ngắn gọn | Độ khó |
|---|---------|-------|--------|
| 31 | [BFS/DFS trên đồ thị](bfs-dfs-do-thi.md) | Các kỹ năng dò đường cơ bản nhất trong mê cung. | ⭐⭐ |
| 32 | [BFS 0-1](bfs-01.md) | Dò đường cực nhanh khi con đường chỉ dài 0 hoặc 1 mét. | ⭐⭐ |
| 33 | [MST, Dijkstra, Topo Sort](mst-dijkstra-topo-sort.md) | Tìm đường đi ngắn nhất như Google Maps. | ⭐⭐⭐ |
| 34 | [Floyd-Warshall & Bellman-Ford](floyd-warshall-bellman-ford.md) | Xử lý những con đường xuyên không có trọng số âm. | ⭐⭐⭐ |
| 35 | [SPFA](spfa.md) | Phiên bản tối ưu của Bellman-Ford (rất hay bị TLE, cẩn thận!). | ⭐⭐⭐ |
| 36 | [Chu trình Euler](euler-circuit.md) | Đường đi qua tất cả cây cầu mà không bị lặp lại. | ⭐⭐ |
| 37 | [LCA & Binary Lifting](lca-binary-lifting.md) | Tìm Tổ tiên chung gần nhất trên gia phả họ hàng (Cây). | ⭐⭐⭐ |

### Nhóm 5: Quy hoạch động & Tham lam (Bài 38 - 43)
| # | Bài học | Mô tả ngắn gọn | Độ khó |
|---|---------|-------|--------|
| 38 | [Greedy](greedy.md) | Tham lam một cách thông minh để giành lợi ích lớn nhất. | ⭐⭐⭐ |
| 39 | [Matroid](matroid.md) | Lý thuyết toán học bảo chứng cho tính đúng đắn của Tham lam. | ⭐⭐⭐⭐ |
| 40 | [Quy hoạch động (DP)](quy-hoach-dong.md) | Đỉnh cao tư duy thuật toán - Nhớ lại quá khứ để kiến tạo tương lai. | ⭐⭐⭐⭐ |
| 41 | [Quy hoạch động Bitmask](bitmask-dp.md) | Quy hoạch động kết hợp với Phép toán Bit để tối ưu bộ nhớ. | ⭐⭐⭐ |
| 42 | [Quy hoạch động trên DAG](dp-on-dag.md) | Truyền trạng thái trên đồ thị không có vòng lặp. | ⭐⭐ |
| 43 | [Binary Search on Answer](binary-search-on-answer.md) | Khi không thể tìm trực tiếp, hãy đoán mò đáp án một cách có học thức. | ⭐⭐⭐ |

---

## Giai đoạn 3: Rèn luyện Bí kíp (Cao thủ)

> **Mục tiêu:** Trở thành chuyên gia xử lý các bài toán đặc thù về Chuỗi, Toán học và Hình học. Rất cần thiết cho các kỳ thi học sinh giỏi cấp Quốc gia!

### Nhóm 6: Xử lý xâu ký tự (Bài 44 - 49)
| # | Bài học | Mô tả | Độ khó |
|---|---------|-------|--------|
| 44 | [Xâu ký tự cơ bản](xau-co-ban.md) | Thao tác nền tảng với xâu: đếm tần số, palindrome, chuẩn hoá. | ⭐⭐ |
| 45 | [KMP - Tìm xâu](kmp-tim-xau.md) | Tìm kiếm một đoạn văn bị giấu kín cực nhanh mà không cần đối chiếu lại từ đầu. | ⭐⭐⭐ |
| 46 | [Hash xâu & Z-algorithm](hash-xau-z-algorithm.md) | Biến chữ thành số để kiểm tra sự giống nhau trong vòng O(1). | ⭐⭐⭐ |
| 47 | [Manacher](manacher.md) | Truy tìm xâu đối xứng (đọc ngược xuôi như nhau) dài nhất. | ⭐⭐⭐⭐ |
| 48 | [Suffix Array](suffix-array.md) | Mảng chứa tất cả các hậu tố - cẩm nang bách khoa toàn thư của xâu. | ⭐⭐⭐⭐ |
| 49 | [Palindrome Tree](palindrome-tree.md) | Cây lưu trữ sự đối xứng (Eertree) siêu việt. | ⭐⭐⭐⭐ |

### Nhóm 7: Toán học & Số học (Bài 50 - 66)
| # | Bài học | Mô tả | Độ khó |
|---|---------|-------|--------|
| 50 | [Euclid & Modular Inverse](euclid-modular-inverse.md) | Thuật toán kinh điển nhất của nhân loại và phép chia lấy dư. | ⭐⭐⭐ |
| 53 | [Hàm Phi Euler](phi-euler.md) | Đếm số lượng những con số không có chung ước với $N$. | ⭐⭐ |
| 54 | [Định lý Wilson & Lucas](wilson-lucas.md) | Bí kíp giải quyết số lớn của Tổ hợp Toán học. | ⭐⭐ |
| 55 | [Định lý Thặng dư (CRT)](crt.md) | Thặng dư Trung Hoa - Giải hệ phương trình chia lấy dư. | ⭐⭐ |
| 56 | [Hàm Mobius & Nhân tính](mobius-multiplicative.md) | Bước vào thế giới ảo diệu của Hàm Nhân tính. | ⭐⭐⭐⭐ |
| 57 | [Giai thừa & Căn bậc 2 mod](factorial-sqrt-mod.md) | Tính căn bậc 2 trong thế giới phần dư. | ⭐⭐⭐ |
| 51 | [Tổ hợp & Xác suất](to-hop-xac-suat.md) | Các bài toán bốc bi, gieo xúc xắc và Hoán vị/Chỉnh hợp/Tổ hợp. | ⭐⭐⭐ |
| 52 | [Số học nâng cao](so-hoc-nang-cao.md) | Cẩm nang Toán Số tổng hợp mức độ khó. | ⭐⭐⭐⭐ |
| 58 | [Lý thuyết trò chơi](ly-thuyet-tro-choi.md) | Chơi Nim và tính chỉ số Grundy để luôn luôn chiến thắng. | ⭐⭐⭐⭐ |
| 59 | [Sàng nâng cao & Hàm ước](sang-nang-cao-ham-uoc.md) | Tối ưu hóa việc phân tích thừa số bằng Linear Sieve. | ⭐⭐⭐ |
| 60 | [Bao hàm - Loại trừ](nguyen-ly-bao-ham-loai-tru.md) | Kỹ thuật bù trừ đếm các trường hợp bị trùng lặp. | ⭐⭐⭐ |
| 61 | [Đếm đường đi trên lưới](dem-duong-di-luoi.md) | Toán Tổ hợp trên mặt phẳng tọa độ (Catalan number). | ⭐⭐⭐ |
| 62 | [Nhân ma trận](nhan-ma-tran.md) | Tính số Fibonacci thứ 1 tỷ trong vòng 1 nốt nhạc. | ⭐⭐⭐ |
| 63 | [Logarithm rời rạc](logarithm-roi-rac.md) | Bước tiến nhỏ, nhảy vọt lớn (Baby-Step Giant-Step). | ⭐⭐⭐⭐ |
| 64 | [Căn nguyên thủy](can-nguyen-thuy.md) | Nền tảng mật mã học - Primitive root. | ⭐⭐⭐⭐ |
| 65 | [NTT & Nhân đa thức](ntt-nhan-da-thuc.md) | Phép biến đổi Fourier trong thế giới Số nguyên (Siêu phép nhân). | ⭐⭐⭐⭐ |
| 66 | [Khử Gauss](khu-gauss.md) | Đại số tuyến tính, giải hệ phương trình nhiều biến. | ⭐⭐⭐⭐ |

### Nhóm 8: Hình học tính toán (Bài 67 - 76)
| # | Bài học | Mô tả | Độ khó |
|---|---------|-------|--------|
| 67 | [Hình học cơ bản](hinh-hoc-co-ban.md) | Tọa độ phẳng, Tích vô hướng, Tích có hướng. | ⭐⭐⭐ |
| 68 | [Phương trình đường thẳng](phuong-trinh-duong-thang.md) | Giao điểm và khoảng cách các đường thẳng hình học. | ⭐⭐⭐ |
| 69 | [Hình học đường tròn](hinh-hoc-duong-tron.md) | Tương tác giữa các đường tròn trên hệ tọa độ phẳng. | ⭐⭐⭐⭐ |
| 70 | [Định lý Pick](dinh-ly-pick.md) | Đếm số lượng điểm nguyên nằm bên trong đa giác. | ⭐⭐⭐ |
| 71 | [Góc & Phép quay](goc-phep-quay.md) | Xoay vần thế giới bằng Toán học (Hàm `atan2`). | ⭐⭐⭐ |
| 72 | [Sắp xếp cực & Quét góc](sap-xep-cuc.md) | Duyệt các điểm xoay quanh một tâm điểm. | ⭐⭐⭐⭐ |
| 73 | [Bao lồi (Convex Hull)](bao-loi.md) | Tìm sợi dây chun bọc kín toàn bộ các cây cọc. | ⭐⭐⭐⭐ |
| 74 | [Đường quét (Sweep Line)](sweep-line.md) | Lướt một cây thước qua hệ tọa độ để giải bài siêu nhanh. | ⭐⭐⭐ |
| 75 | [Stack nâng cao](stack-nang-cao.md) | Tìm Hình chữ nhật lớn nhất trong biểu đồ cột. | ⭐⭐⭐ |
| 76 | [Binary Search Tree (BST)](bst.md) | Cây nhị phân tự cân bằng, cốt lõi của `std::set`. | ⭐⭐⭐ |
| 25 | [Sparse Table (RMQ)](sparse-table.md) | Tra cứu Min/Max trên mảng không thay đổi ở tốc độ ánh sáng O(1). | ⭐⭐⭐ |

---

## Kỹ năng "Thực chiến" (Soft Skills)

!!! tip "Kiến thức chỉ là sức mạnh tiềm năng, Kỹ năng thực chiến mới đem lại huy chương!"
    Biết thuật toán nhưng không biết debug, không biết phân bổ thời gian thì vẫn TLE/WA như thường. Đừng bỏ qua mục này!

| Bài học | Mô tả cực chất | Độ khó |
|---------|-------|--------|
| [Kỹ năng thi đấu](ky-nang-thi-dau.md) | Tuyệt kỹ đọc đề, chiến thuật tâm lý phòng thi, phân bổ thời gian không để bị "cháy máy". | ⭐ |
| [Sinh testcase & Stress test](sinh-testcase.md) | Tự tạo đối thủ (testcase) đấm vào code của mình để tìm bug trước khi máy chấm làm điều đó. | ⭐⭐ |
| [Debug & Mẹo thi đấu](debug-meo.md) | Fix bug thần tốc, dùng `#define` thông minh, các bùa chú gỡ rối. | ⭐⭐ |
| [Tổ chức code & Nộp bài](to-chuc-code.md) | Setup thư mục khoa học, tránh thảm họa nộp nhầm file phút 89. | ⭐⭐ |

---

## Giai đoạn 4: Vùng đất của những Huyền thoại (Đỉnh cao)

> **Mục tiêu:** Nếu bạn đọc tới đây và muốn chinh phục những tấm Huy chương Vàng danh giá nhất (ICPC, APIO, IOI), hãy đối mặt với chúng.

### Nhóm 10: Đồ thị nâng cao (Bài 81 - 84)
| # | Bài học | Nội dung | Độ khó |
|---|---------|-------|--------|
| 81 | [SCC & Cầu & Khớp](scc-bridges.md) | Tarjan, Kosaraju, tìm các điểm yếu chết người của mạng lưới. | ⭐⭐⭐⭐ |
| 82 | [Network Flow](network-flow.md) | Luồng cực đại trên mạng - Edmonds-Karp, Dinic siêu cấp. | ⭐⭐⭐⭐ |
| 83 | [Bipartite Matching](bipartite-matching.md) | Bài toán ghép đôi hoàn hảo (Cặp đôi hoàn cảnh). | ⭐⭐⭐⭐ |
| 84 | [2-SAT](2sat.md) | Giải hệ logic phức tạp Bằng Đồ thị có hướng. | ⭐⭐⭐⭐ |

### Nhóm 11: Cây nâng cao (Bài 85 - 89)
| # | Bài học | Nội dung | Độ khó |
|---|---------|-------|--------|
| 85 | [Euler Tour trên cây](euler-tour-tree.md) | San phẳng một cái Cây thành Mảng 1 chiều. | ⭐⭐⭐⭐ |
| 86 | [Centroid Decomposition](centroid-decomposition.md) | Phân tách trọng tâm, kỹ thuật xử lý siêu hạn trên Cây. | ⭐⭐⭐⭐ |
| 87 | [Heavy-Light Decomposition](hld.md) | Chặt Cây thành những sợi xích để cắm Segment Tree lên. | ⭐⭐⭐⭐ |
| 88 | [RMQ trên cây (Lubenica)](lubenica-rmq-tree.md) | Trượt lên xuống trên Cây để tìm khoảng lớn nhất. | ⭐⭐⭐ |
| 89 | [Small-to-Large (DSU on Tree)](small-to-large.md) | Gộp tập từ nhỏ sang lớn (Sack) thống kê mọi cây con trong $O(N \log N)$. | ⭐⭐⭐⭐ |

### Nhóm 12: DP Siêu cấp (Bài 90 - 97)
| # | Bài học | Nội dung | Độ khó |
|---|---------|-------|--------|
| 90 | [DP trên cây](dp-on-trees.md) | Tổ hợp Quy hoạch động và cấu trúc gia phả Cây. | ⭐⭐⭐⭐ |
| 91 | [Digit DP](digit-dp.md) | Đếm số lượng các con số thỏa mãn điều kiện kì quái ở hệ thập phân. | ⭐⭐⭐⭐ |
| 92 | [Interval DP](interval-dp.md) | DP trên từng khoảng, chia để trị. | ⭐⭐⭐⭐ |
| 93 | [Tối ưu DP](dp-optimization.md) | Knuth's, Divide & Conquer DP, CHT, Alien's trick. Đỉnh cao hack não. | ⭐⭐⭐⭐⭐ |
| 94 | [Quy hoạch động SOS](sos-dp.md) | Sum Over Subsets, thuật toán chạy O(N·2^N) ảo diệu. | ⭐⭐⭐ |
| 95 | [Tối ưu bằng Bao lồi](dp-convex-hull.md) | Tối ưu DP bằng Hình học (Convex Hull Trick). | ⭐⭐⭐ |
| 96 | [Tối ưu 1D1D](dp-1d1d.md) | Tối ưu Divide & Conquer siêu tốc độ. | ⭐⭐⭐ |
| 97 | [DP on Broken Profile](dp-broken-profile.md) | Quy hoạch động trạng thái lát gạch $O(N \cdot M \cdot 2^N)$. | ⭐⭐⭐⭐ |

### Nhóm 13: Xâu Siêu cấp & Nhóm 14: Kỹ thuật Kỳ lạ
| # | Bài học | Nội dung | Độ khó |
|---|---------|-------|--------|
| 98 | [Aho-Corasick](aho-corasick.md) | Cỗ máy tìm kiếm hàng nghìn từ vựng cùng lúc (Dictionary Matching). | ⭐⭐⭐⭐ |
| 99 | [Suffix Automaton](suffix-automaton.md) | Máy trạng thái hữu hạn cực mạnh giải quyết mọi vấn đề về Hậu tố. | ⭐⭐⭐⭐⭐ |
| 100 | [Mo's Algorithm (Chia Căn)](sqrt-mo.md) | Kỹ thuật Sqrt Decomposition làm bốc hơi mọi giới hạn truy vấn offline. | ⭐⭐⭐⭐ |
| 101 | [Treap & PBDS (`ordered_set`)](treap-pbds.md) | Cây cân bằng ngẫu nhiên (Implicit Treap) & GNU PBDS. | ⭐⭐⭐⭐ |
| 102 | [Parallel Binary Search](parallel-binary-search.md) | Tìm kiếm nhị phân song song cho nhiều truy vấn cùng lúc. | ⭐⭐⭐⭐ |
| 103 | [Convex Hull Trick Động](convex-hull-trick.md) | Li Chao Tree - Cây phân đoạn quản lý đường thẳng. | ⭐⭐⭐⭐ |
| 104 | [Ternary Search](ternary-search.md) | Tìm kiếm tam phân đỉnh cao trên hàm Parabol lồi/lõm. | ⭐⭐⭐ |
| 105 | [Alpha-Beta Pruning](alpha-beta.md) | Cắt tỉa cây Trí tuệ Nhân tạo trong Game (Minimax). | ⭐⭐⭐ |
| 106 | [Local Search](local-search.md) | Leo đồi (Hill Climbing) và Luyện kim (Simulated Annealing) để phá vỡ bế tắc. | ⭐⭐⭐ |

---

## "Bãi Farm" Quái Vật (Nơi rèn luyện)

Sau khi trang bị kỹ năng, bạn phải đem chúng ra thực chiến. Hãy tham gia cày cuốc tại các bãi farm sau:

- **[CSES Problem Set](https://cses.fi/problemset/)** - Bãi tân thủ hoàn hảo, sắp xếp gọn gàng theo từng chủ đề.
- **[VNOJ (Vietnam Online Judge)](https://oj.vnoi.info/)** - Đấu trường quốc nội, tổng hợp đề thi HSG, VOI các năm.
- **[Codeforces](https://codeforces.com/)** - Đấu trường quốc tế, cứ mỗi tuần lại có event (contest) xếp hạng căng thẳng.
- **[AtCoder](https://atcoder.jp/)** - Nơi các bài toán siêu trong sáng nhưng siêu đau đầu từ Nhật Bản.

## Tàng Kinh Các (Tài liệu mượn đọc)

Nếu bài học ở FPTOJ chưa đủ đã, bạn có thể tham khảo thêm các bộ bách khoa toàn thư khác:

- [VNOI Wiki](https://wiki.vnoi.info/) - Kho tàng bằng Tiếng Việt vĩ đại nhất.
- [CP-Algorithms](https://cp-algorithms.com/) - Bản gốc bằng Tiếng Anh, chuyên sâu, chuẩn chỉ.
- [USACO Guide](https://usaco.guide/) - Lộ trình cực kỳ bài bản của Mỹ.
