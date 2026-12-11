# BÁCH KHOA TOÀN THƯ LẬP TRÌNH THI ĐẤU
## Competitive Programming Encyclopedia
### Python 3 · ICPC · Codeforces · CSES
**Ấn bản song ngữ: Tiếng Việt trước, English edition ở phần sau**

> Mục tiêu của tài liệu này là làm sổ tay tra cứu có thể dùng lâu dài: từ kỹ thuật cơ bản đến thuật toán nâng cao, kèm điều kiện áp dụng, độ phức tạp, cảnh báo sai lầm, mẫu code Python và bài tập theo chuẩn lập trình thi đấu.
>
> **Nguyên tắc quan trọng:** không tồn tại một thuật toán “tối ưu nhất” cho mọi bài. Thuật toán tốt nhất phụ thuộc ràng buộc, cấu trúc dữ liệu, loại truy vấn, tính chất dữ liệu và giới hạn thời gian/bộ nhớ. Tài liệu ghi rõ khi nào nên dùng từng phương pháp.
>
> **Quy ước lịch sử:** các bài CSES và chủ đề được xác nhận từng trao đổi được gom riêng. Các bài ví dụ mới được đánh dấu là bài luyện tập biên soạn thêm. Không suy diễn rằng mọi template trong sách đều từng được học.
>
> **Bộ code bổ sung:** các chủ đề giải thích nhưng chưa có implementation độc lập được nối với [Python Code Cookbook](competitive-programming-code-cookbook.md), gồm tiền xử lý số học, chuỗi, DP, cấu trúc dữ liệu, đồ thị, cây, hình học và truy vấn offline.

---

# PHẦN I — BẢN TIẾNG VIỆT

# 0. Cách dùng bách khoa thư

## 0.1. Quy trình giải một bài thi đấu

1. Đọc toàn bộ đề, đặc biệt là giới hạn `N`, `M`, `Q`, miền giá trị và số test.
2. Viết lại bài toán bằng ngôn ngữ của mình: đầu vào, đầu ra, mục tiêu.
3. Nhận diện cấu trúc: mảng, chuỗi, cây, đồ thị, truy vấn đoạn, tối ưu, đếm số cách...
4. Ước lượng độ phức tạp trước khi code.
5. Chọn thuật toán đơn giản nhất vẫn đáp ứng giới hạn. Không dùng segment tree nếu prefix sum đã đủ.
6. Chứng minh tính đúng: invariant, quy nạp, exchange argument, cut property, hoặc lập luận tương ứng.
7. Cài đặt, kiểm thử biên, phân tích thời gian và bộ nhớ.
8. Đối chiếu định dạng output chính xác.

## 0.2. Ước lượng độ phức tạp

| Ràng buộc gần đúng | Hướng thường xem xét |
|---:|---|
| `N ≤ 10` | vét cạn, hoán vị, quay lui |
| `N ≤ 20` | bitmask, `2^N` |
| `N ≤ 40` | meet-in-the-middle |
| `N ≤ 500` | `O(N^3)` đôi khi khả thi |
| `N ≤ 5,000` | `O(N^2)` tùy giới hạn |
| `N ≤ 2×10^5` | `O(N log N)` hoặc `O(N)` |
| `N ≤ 10^6` | thường cần gần tuyến tính |
| `N` rất lớn | `O(log N)`, công thức, ma trận, toán học |

Đây là quy tắc kinh nghiệm, không phải cam kết thời gian. Python có hằng số lớn hơn C++ trong nhiều tác vụ.

## 0.3. Chứng minh thuật toán: các khuôn mẫu

- **Loop invariant:** sau mỗi vòng lặp, một mệnh đề luôn đúng.
- **Induction:** chứng minh đúng ở cơ sở, rồi chứng minh bước chuyển.
- **Exchange argument:** đổi lựa chọn của nghiệm tối ưu thành lựa chọn greedy mà không làm nghiệm xấu đi.
- **Contradiction:** giả sử thuật toán sai rồi chỉ ra mâu thuẫn.
- **Amortized analysis:** một thao tác có thể đắt, nhưng tổng chi phí cả chuỗi thao tác vẫn nhỏ.
- **Cut/cycle property:** thường dùng trong MST.

---

# 1. Python thi đấu: nền tảng và tối ưu

## 1.1. Template nhiều test

```python
import sys
input = sys.stdin.readline

def solve():
    # Read input
    n = int(input())
    a = list(map(int, input().split()))

    # Process
    print(sum(a))

if __name__ == "__main__":
    t = int(input())
    for _ in range(t):
        solve()
```

Nếu đề chỉ có một test, bỏ phần đọc `t`.

## 1.2. Đọc toàn bộ input

```python
import sys
data = list(map(int, sys.stdin.buffer.read().split()))
```

Dùng khi input hoàn toàn là token số và muốn đọc nhanh. Với input hỗn hợp chuỗi/số hoặc cấu trúc dòng phức tạp, `readline()` thường dễ kiểm soát hơn.

## 1.3. Output lớn

```python
out = []
for x in answers:
    out.append(str(x))
sys.stdout.write("\n".join(out))
```

## 1.4. Các công cụ thư viện cần thuộc

```python
from collections import Counter, defaultdict, deque
from bisect import bisect_left, bisect_right
from heapq import heappush, heappop, heapify
from itertools import accumulate, combinations, permutations
from math import gcd, lcm, isqrt
```

- `Counter`: tần suất.
- `defaultdict(list)`: gom nhóm.
- `deque`: queue hai đầu.
- `bisect`: tìm vị trí trong dãy đã sắp xếp.
- `heapq`: priority queue min-heap.
- `accumulate`: prefix aggregation.
- `gcd`, `lcm`, `isqrt`: số học chính xác.

## 1.5. Python performance

- Dùng `sys.stdin.buffer.readline` cho input lớn.
- Dùng `deque.popleft()` thay `list.pop(0)`.
- Dùng `set`/`dict` khi cần tra cứu trung bình O(1).
- Dùng `bytearray` hoặc `list` tùy bài; `bytearray` tiết kiệm bộ nhớ cho trạng thái boolean.
- Tránh tạo nhiều list trung gian không cần thiết.
- Dùng `''.join(parts)` để ghép chuỗi.
- Dùng `pow(a, b, mod)` cho lũy thừa modulo.
- Tránh đệ quy sâu; ưu tiên stack tường minh cho DFS trên cây/đồ thị lớn.
- Đừng tối ưu vi mô trước khi chọn đúng thuật toán.
- `sys.setrecursionlimit` không tự tăng stack hệ điều hành; DFS đệ quy sâu vẫn có thể gây lỗi.

---

# 2. Toán học và xử lý chữ số

## 2.1. Chữ số cuối, bỏ chữ số cuối

```python
last_digit = n % 10
n //= 10
```

Với số âm, hãy xử lý `abs(n)` nếu đề muốn chữ số theo trị tuyệt đối.

## 2.2. Chữ số thứ k từ phải (k bắt đầu từ 0)

```python
digit = (abs(n) // (10 ** k)) % 10
```

## 2.3. Đếm chữ số và tổng chữ số

```python
def digit_count(n):
    return len(str(abs(n)))  # n = 0 gives 1

def digit_sum(n):
    n = abs(n)
    total = 0
    while n:
        total += n % 10
        n //= 10
    return total
```

## 2.4. Đảo ngược số nguyên

```python
def reverse_integer(n):
    sign = -1 if n < 0 else 1
    n = abs(n)
    rev = 0
    while n:
        rev = rev * 10 + n % 10
        n //= 10
    return sign * rev
```

Ví dụ `1200 -> 21`; số 0 đầu không được giữ trong biểu diễn số nguyên.

## 2.5. Số đối xứng

```python
def is_palindrome_number(n):
    if n < 0:
        return False
    return str(n) == str(n)[::-1]
```

## 2.6. GCD và LCM

```python
from math import gcd

def lcm(a, b):
    if a == 0 or b == 0:
        return 0
    return abs(a // gcd(a, b) * b)
```

Euclid có độ phức tạp `O(log min(a,b))`.

## 2.7. Số nguyên tố

```python
from math import isqrt

def is_prime(n):
    if n < 2:
        return False
    if n % 2 == 0:
        return n == 2
    d = 3
    while d <= isqrt(n):
        if n % d == 0:
            return False
        d += 2
    return True
```

Độ phức tạp `O(√n)`. Dùng `isqrt` để tránh sai số số thực.

## 2.8. Sàng Eratosthenes

```python
def sieve(n):
    prime = bytearray(b"\x01") * (n + 1)
    if n >= 0:
        prime[0] = 0
    if n >= 1:
        prime[1] = 0

    p = 2
    while p * p <= n:
        if prime[p]:
            start = p * p
            count = (n - start) // p + 1
            prime[start:n + 1:p] = b"\x00" * count
        p += 1
    return prime
```

`O(N log log N)` thời gian, `O(N)` bộ nhớ. Dùng khi cần nhiều truy vấn nguyên tố trong miền giới hạn vừa phải.

## 2.9. Linear sieve và SPF

Smallest Prime Factor (SPF) cho phép phân tích thừa số nhanh sau tiền xử lý.

```python
def build_spf(n):
    spf = list(range(n + 1))
    for i in range(2, isqrt(n) + 1):
        if spf[i] == i:
            for j in range(i * i, n + 1, i):
                if spf[j] == j:
                    spf[j] = i
    return spf

def factorize_with_spf(x, spf):
    result = []
    while x > 1:
        p = spf[x]
        count = 0
        while x % p == 0:
            x //= p
            count += 1
        result.append((p, count))
    return result
```

Sàng SPF ở trên là biến thể Eratosthenes. Phân tích một số có `O(log x)` lần chia sau tiền xử lý.

## 2.10. Lũy thừa modulo, nghịch đảo modulo

```python
value = pow(a, b, mod)
```

Nếu `mod` là số nguyên tố và `a % mod != 0`:

```python
inverse = pow(a, mod - 2, mod)
```

Đây là Fermat's Little Theorem. Không áp dụng công thức này nếu modulus không phải số nguyên tố.

## 2.11. Tổ hợp modulo

Với `MOD` nguyên tố và `N` đủ nhỏ để tiền xử lý factorial:

```python
MOD = 1_000_000_007
fact = [1] * (N + 1)
for i in range(1, N + 1):
    fact[i] = fact[i - 1] * i % MOD

inv_fact = [1] * (N + 1)
inv_fact[N] = pow(fact[N], MOD - 2, MOD)
for i in range(N, 0, -1):
    inv_fact[i - 1] = inv_fact[i] * i % MOD

def nCr(n, r):
    if r < 0 or r > n:
        return 0
    return fact[n] * inv_fact[r] % MOD * inv_fact[n-r] % MOD
```

## 2.12. Số học mở rộng

Các chủ đề cần nhận diện:
- Extended Euclidean Algorithm: tìm `x, y` sao cho `ax + by = gcd(a,b)`.
- Chinese Remainder Theorem: giải hệ đồng dư.
- Euler totient `φ(n)`.
- Möbius function và Möbius inversion.
- Prime factorization, divisor count/sum.
- Miller–Rabin: kiểm tra nguyên tố xác suất/có cơ sở xác định cho miền 64-bit.
- Pollard Rho: phân tích thừa số số lớn.
- Linear Diophantine equations.
- Fibonacci bằng fast doubling / matrix exponentiation.

---

# 3. Chuỗi và thuật toán văn bản

## 3.1. Thao tác cơ bản

```python
rev = s[::-1]
words = s.split()
joined = "".join(parts)
freq = Counter(s)
```

Python string là immutable. Nếu cần sửa nhiều ký tự, chuyển sang list rồi ghép lại.

## 3.2. KMP prefix function

Tìm pattern trong text trong `O(n + m)`:

```python
def prefix_function(s):
    pi = [0] * len(s)
    for i in range(1, len(s)):
        j = pi[i - 1]
        while j > 0 and s[i] != s[j]:
            j = pi[j - 1]
        if s[i] == s[j]:
            j += 1
        pi[i] = j
    return pi

def kmp_search(text, pattern):
    if not pattern:
        return list(range(len(text) + 1))
    pi = prefix_function(pattern)
    result = []
    j = 0
    for i, ch in enumerate(text):
        while j > 0 and ch != pattern[j]:
            j = pi[j - 1]
        if ch == pattern[j]:
            j += 1
        if j == len(pattern):
            result.append(i - len(pattern) + 1)
            j = pi[j - 1]
    return result
```

## 3.3. Z-function

`z[i]` là độ dài prefix của chuỗi khớp với đoạn bắt đầu tại i.

```python
def z_function(s):
    n = len(s)
    z = [0] * n
    l = r = 0
    for i in range(1, n):
        if i <= r:
            z[i] = min(r - i + 1, z[i - l])
        while i + z[i] < n and s[z[i]] == s[i + z[i]]:
            z[i] += 1
        if i + z[i] - 1 > r:
            l, r = i, i + z[i] - 1
    return z
```

## 3.4. Rolling hash

Dùng để so sánh substring nhanh, nhưng có xác suất collision. Khi cần độ đúng tuyệt đối, ưu tiên KMP/Z/Suffix Array hoặc dùng double hash và hiểu rủi ro.

## 3.5. Trie

```python
class TrieNode:
    __slots__ = ("next", "end")
    def __init__(self):
        self.next = {}
        self.end = False

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word):
        node = self.root
        for ch in word:
            if ch not in node.next:
                node.next[ch] = TrieNode()
            node = node.next[ch]
        node.end = True

    def search(self, word):
        node = self.root
        for ch in word:
            if ch not in node.next:
                return False
            node = node.next[ch]
        return node.end
```

## 3.6. Thuật toán chuỗi nâng cao

| Thuật toán | Mục đích | Độ phức tạp điển hình |
|---|---|---|
| Manacher | palindrome substring dài nhất | O(n) |
| Suffix Array | sắp xếp suffix, truy vấn chuỗi | O(n log n) với cách dựng phổ biến |
| LCP / Kasai | LCP giữa suffix kề | O(n) sau suffix array |
| Suffix Automaton | substring, số substring khác nhau | O(n) trạng thái/thời gian kỳ vọng |
| Aho–Corasick | tìm nhiều pattern cùng lúc | O(total pattern + text + matches) |
| Palindromic Tree (Eertree) | quản lý palindrome distinct | O(n) |
| Lyndon factorization | cấu trúc từ và thuật toán chuỗi | tùy thuật toán |

---

# 4. Mảng, sắp xếp, tìm kiếm và kỹ thuật đoạn

## 4.1. Sorting

```python
a.sort()
a.sort(reverse=True)
b = sorted(a)
```

Python sort ổn định, Timsort, `O(n log n)` worst-case.

## 4.2. Binary search

```python
from bisect import bisect_left, bisect_right
left = bisect_left(a, x)    # first index with a[i] >= x
right = bisect_right(a, x)  # first index with a[i] > x
```

## 4.3. Prefix sum

```python
pref = [0]
for x in a:
    pref.append(pref[-1] + x)

# inclusive interval [l, r], 0-based
answer = pref[r + 1] - pref[l]
```

## 4.4. Difference array

Cộng `v` vào đoạn `[l,r]`:

```python
diff[l] += v
diff[r + 1] -= v
```

Sau mọi cập nhật, lấy prefix sum để dựng mảng.

## 4.5. 2D prefix sum

```python
P = [[0] * (m + 1) for _ in range(n + 1)]
for i in range(1, n + 1):
    row_sum = 0
    for j in range(1, m + 1):
        row_sum += a[i - 1][j - 1]
        P[i][j] = P[i - 1][j] + row_sum

def rectangle_sum(x1, y1, x2, y2):  # 1-based inclusive
    return (P[x2][y2] - P[x1 - 1][y2]
            - P[x2][y1 - 1] + P[x1 - 1][y1 - 1])
```

## 4.6. Two pointers

Dùng khi có một cấu trúc đơn điệu giúp hai đầu di chuyển một chiều, ví dụ mảng đã sort và tìm cặp tổng X.

## 4.7. Sliding window

Dùng cho đoạn liên tiếp khi có thể mở rộng/thu hẹp cửa sổ mà vẫn duy trì điều kiện. Với tổng đoạn và số không âm, cửa sổ có tính đơn điệu. Với số âm, thường phải chuyển sang prefix sum + hashmap/monotonic deque.

## 4.8. Meet in the middle

Khi `N` khoảng 40, chia mảng thành hai nửa, liệt kê tổng subset từng nửa (`2^(N/2)`), rồi kết hợp bằng binary search hoặc two pointers. Đây là cầu nối giữa brute force `2^N` và DP theo tổng.

## 4.9. Coordinate compression

```python
vals = sorted(set(a))
rank = {x: i for i, x in enumerate(vals)}
compressed = [rank[x] for x in a]
```

Giữ thứ tự tương đối nhưng ánh xạ giá trị lớn/âm về miền chỉ số nhỏ.

## 4.10. Sweep line

Sắp xếp sự kiện theo tọa độ/thời gian rồi quét một chiều, cập nhật cấu trúc dữ liệu đang hoạt động. Dùng trong interval overlap, geometry, đếm giao cắt, rectangle union.

---

# 5. Hashing, đếm tần suất và xác suất

## 5.1. Frequency map

```python
from collections import Counter
freq = Counter(a)
```

## 5.2. Two Sum

```python
def has_pair_sum(a, target):
    seen = set()
    for x in a:
        if target - x in seen:
            return True
        seen.add(x)
    return False
```

## 5.3. Đếm subarray sum K

```python
def count_subarrays_sum_k(a, k):
    freq = {0: 1}
    prefix = answer = 0
    for x in a:
        prefix += x
        answer += freq.get(prefix - k, 0)
        freq[prefix] = freq.get(prefix, 0) + 1
    return answer
```

Hash table có O(1) trung bình, không phải bảo đảm worst-case tuyệt đối trong mọi môi trường.

---

# 6. Greedy, interval và scheduling

## 6.1. Activity selection

Sắp xếp theo thời điểm kết thúc, chọn hoạt động tương thích kết thúc sớm nhất. `O(n log n)`.

## 6.2. Interval merging

```python
def merge_intervals(intervals):
    intervals.sort()
    result = []
    for l, r in intervals:
        if not result or l > result[-1][1]:
            result.append([l, r])
        else:
            result[-1][1] = max(result[-1][1], r)
    return result
```

Nếu hai đoạn chạm nhau cần gộp hay không phụ thuộc định nghĩa đề.

## 6.3. Huffman coding

Luôn ghép hai trọng số nhỏ nhất bằng min-heap. `O(n log n)`.

## 6.4. Greedy cần chứng minh

Một lựa chọn trông có vẻ tốt chưa đủ. Hãy tìm:
- exchange argument;
- cut property;
- matroid structure;
- invariant đảm bảo lựa chọn cục bộ có thể mở rộng thành nghiệm tối ưu.

---

# 7. Binary search nâng cao và parametric search

## 7.1. First true

```python
lo, hi = low, high
while lo < hi:
    mid = (lo + hi) // 2
    if check(mid):
        hi = mid
    else:
        lo = mid + 1
answer = lo
```

## 7.2. Last true

```python
lo, hi = low, high
while lo < hi:
    mid = (lo + hi + 1) // 2
    if check(mid):
        lo = mid
    else:
        hi = mid - 1
answer = lo
```

## 7.3. Binary search on answer

Thay vì tối ưu trực tiếp một giá trị, hỏi: “Có thể đạt đáp án X không?” Nếu `check(X)` đơn điệu, binary search trên X.

Các ví dụ:
- chia mảng thành K đoạn để tối thiểu hóa tổng lớn nhất;
- tối đa hóa khoảng cách tối thiểu;
- tìm tốc độ/thời gian nhỏ nhất để hoàn thành;
- tìm ngưỡng khả thi trong bài scheduling.

## 7.4. Tìm kiếm trên số thực

Dừng sau số vòng cố định hoặc khi `hi - lo <= eps`. Cẩn thận sai số và điều kiện biên.

---

# 8. Dynamic Programming — quy hoạch động

## 8.1. Thiết kế trạng thái

Một trạng thái phải trả lời một câu hỏi chính xác. Ví dụ `dp[i]` có thể là đáp án tối ưu trên prefix kết thúc ở i, nhưng phải định nghĩa rõ.

## 8.2. 0/1 Knapsack

```python
dp = [0] * (capacity + 1)
for w, v in items:
    for c in range(capacity, w - 1, -1):
        dp[c] = max(dp[c], dp[c - w] + v)
```

Duyệt giảm để mỗi vật dùng tối đa một lần. `O(NC)`.

## 8.3. Unbounded Knapsack

```python
dp = [0] * (capacity + 1)
for w, v in items:
    for c in range(w, capacity + 1):
        dp[c] = max(dp[c], dp[c - w] + v)
```

Duyệt tăng để cho phép dùng vật nhiều lần.

## 8.4. Longest Increasing Subsequence

```python
from bisect import bisect_left
tails = []
for x in a:
    i = bisect_left(tails, x)
    if i == len(tails):
        tails.append(x)
    else:
        tails[i] = x
```

`O(n log n)`, trả độ dài. Muốn khôi phục dãy cần lưu predecessor và chỉ số.

## 8.5. Longest Common Subsequence

DP chuẩn `O(nm)` thời gian. Nếu chuỗi lớn, xem xét bitset optimization, Hunt–Szymanski khi số cặp ký tự khớp ít, hoặc thuật toán chuyên biệt.

## 8.6. Edit distance

DP `O(nm)`; có thể giảm bộ nhớ xuống `O(min(n,m))` nếu chỉ cần giá trị, không cần khôi phục thao tác.

## 8.7. Interval DP

Trạng thái thường là `dp[l][r]`, xét điểm chia k. Ví dụ matrix chain multiplication, merge stones, palindrome partitioning.

## 8.8. Tree DP

DP trên cây theo thứ tự hậu duyệt. Mỗi node kết hợp thông tin từ các con. Cần phân biệt rooted tree và rerooting.

## 8.9. Bitmask DP

`dp[mask]` hoặc `dp[mask][last]`; thường dùng cho TSP, assignment, subset partition khi `N` nhỏ.

## 8.10. Digit DP

Đếm số trong đoạn `[0, X]` thỏa điều kiện chữ số. Trạng thái thường gồm vị trí, tight, started và trạng thái phụ như tổng chữ số/số lần xuất hiện.

## 8.11. DP tối ưu hóa

| Kỹ thuật | Điều kiện/cấu trúc thường gặp |
|---|---|
| Divide and Conquer DP optimization | tính đơn điệu của vị trí tối ưu |
| Knuth optimization | điều kiện quadrangle inequality/monotonicity cụ thể |
| Convex Hull Trick | chuyển trạng thái là min/max các đường thẳng |
| Li Chao Tree | truy vấn min/max đường thẳng trên miền x |
| Monotone queue optimization | cửa sổ ứng viên trượt |
| SMAWK | tìm cực trị hàng trong ma trận totally monotone |
| Bitset DP | miền trạng thái nhỏ theo bit, thao tác song song theo word |

Không áp dụng tối ưu DP chỉ vì công thức trông giống. Phải xác minh điều kiện toán học.

---

# 9. Bitmask và bitwise

```python
is_set = (mask >> k) & 1
mask |= 1 << k
mask &= ~(1 << k)
mask ^= 1 << k
lowest_bit = mask & -mask
count_ones = mask.bit_count()
```

Duyệt submask:

```python
sub = mask
while sub:
    # process sub
    sub = (sub - 1) & mask
```

Duyệt mọi submask của mọi mask có thể tốn `O(3^N)`.

---

# 10. Cấu trúc dữ liệu

## 10.1. Stack, queue, deque

- Stack: DFS, ngoặc, monotonic stack.
- Queue: BFS.
- Deque: sliding window minimum/maximum, 0-1 BFS.

## 10.2. Heap

`heapq` là min-heap. Dùng cho Dijkstra, scheduling, k phần tử nhỏ nhất/lớn nhất, Huffman.

## 10.3. Monotonic stack

Mỗi phần tử vào/ra stack tối đa một lần, do đó O(n). Dùng next greater/smaller, histogram lớn nhất, contribution counting.

## 10.4. DSU

```python
class DSU:
    def __init__(self, n):
        self.p = list(range(n))
        self.sz = [1] * n

    def find(self, x):
        while self.p[x] != x:
            self.p[x] = self.p[self.p[x]]
            x = self.p[x]
        return x

    def union(self, a, b):
        a, b = self.find(a), self.find(b)
        if a == b:
            return False
        if self.sz[a] < self.sz[b]:
            a, b = b, a
        self.p[b] = a
        self.sz[a] += self.sz[b]
        return True
```

Path compression + union by size/rank cho thời gian gần hằng số amortized `O(α(n))`.

## 10.5. Fenwick Tree

Điểm cập nhật, prefix sum, range sum trong `O(log n)`. Có thể dùng cho inversion count sau coordinate compression.

## 10.6. Segment Tree

Truy vấn đoạn và cập nhật điểm trong `O(log n)`. Phép gộp phải có tính kết hợp (associative operation), ví dụ sum/min/max/gcd.

## 10.7. Lazy Propagation

Khi cập nhật cả đoạn, lưu lazy tag ở node để trì hoãn đẩy xuống. Thường `O(log n)` cho range update/range query, nhưng cách ghép tag phụ thuộc phép cập nhật.

## 10.8. Sparse Table

Cho mảng tĩnh, không cập nhật. Min/max/GCD trên đoạn trong O(1) sau tiền xử lý O(n log n) nhờ idempotent operation. Sum không dùng công thức O(1) kiểu overlapping sparse table vì phép cộng không idempotent.

## 10.9. Sqrt decomposition

Chia mảng thành block kích thước xấp xỉ √n. Dễ cài, hữu ích khi segment tree quá phức tạp hoặc truy vấn/cập nhật có dạng phù hợp.

## 10.10. Ordered set / order statistics

Python không có balanced tree ordered set tích hợp. Có thể dùng:
- coordinate compression + Fenwick/segment tree;
- `sortedcontainers` nếu môi trường cho phép thư viện ngoài;
- treap tự cài;
- balanced BST trong C++ khi đề ICPC cho phép C++.

---

# 11. Đồ thị

## 11.1. Biểu diễn

```python
adj = [[] for _ in range(n)]
for u, v in edges:
    adj[u].append(v)
    adj[v].append(u)
```

Đồ thị có hướng chỉ thêm `u -> v`. Đồ thị có trọng số lưu `(v, w)`.

## 11.2. DFS lặp

```python
def dfs(start, adj):
    seen = [False] * len(adj)
    stack = [start]
    seen[start] = True
    while stack:
        u = stack.pop()
        for v in adj[u]:
            if not seen[v]:
                seen[v] = True
                stack.append(v)
    return seen
```

## 11.3. BFS và shortest path không trọng số

```python
from collections import deque

def bfs(s, adj):
    dist = [-1] * len(adj)
    dist[s] = 0
    q = deque([s])
    while q:
        u = q.popleft()
        for v in adj[u]:
            if dist[v] == -1:
                dist[v] = dist[u] + 1
                q.append(v)
    return dist
```

## 11.4. 0-1 BFS

Dùng khi trọng số cạnh chỉ là 0 hoặc 1. Dùng deque: cạnh 0 appendleft, cạnh 1 append.

## 11.5. Dijkstra

Dùng trọng số không âm, `O((V+E) log V)` với heap.

```python
def dijkstra(s, adj):
    import heapq
    INF = 10**30
    dist = [INF] * len(adj)
    dist[s] = 0
    pq = [(0, s)]
    while pq:
        d, u = heapq.heappop(pq)
        if d != dist[u]:
            continue
        for v, w in adj[u]:
            nd = d + w
            if nd < dist[v]:
                dist[v] = nd
                heapq.heappush(pq, (nd, v))
    return dist
```

## 11.6. Bellman–Ford

Cho phép cạnh âm, phát hiện chu trình âm có thể đi tới. `O(VE)`. Với đồ thị lớn, cân nhắc SPFA chỉ khi dữ liệu phù hợp; SPFA không có bảo đảm worst-case tốt.

## 11.7. Floyd–Warshall

All-pairs shortest paths, `O(V^3)` và `O(V^2)` bộ nhớ. Phù hợp n nhỏ.

## 11.8. DAG shortest/longest path

Topological sort rồi relax cạnh theo thứ tự topo: `O(V+E)`, có thể xử lý trọng số âm vì không có chu trình.

## 11.9. Topological sorting

Kahn (indegree queue) hoặc DFS. Nếu số node trong order < V thì có chu trình.

## 11.10. SCC — strongly connected components

- Kosaraju: hai DFS, `O(V+E)`.
- Tarjan: một DFS với discovery/low-link, `O(V+E)`.

## 11.11. Bridges và articulation points

Dựa trên DFS discovery time và low-link. Dùng để tìm cạnh/cầu và đỉnh khớp trong đồ thị vô hướng.

## 11.12. MST

- Kruskal: sort edges + DSU, `O(E log E)`.
- Prim: heap, thường `O(E log V)` với adjacency list.
- Chọn theo biểu diễn và mật độ đồ thị.

## 11.13. Maximum flow / minimum cut

- Edmonds–Karp: `O(VE^2)`, dễ hiểu.
- Dinic: thường hiệu quả hơn, worst-case tổng quát `O(V^2E)`, tốt trên nhiều cấu trúc thực tế.
- Push–Relabel: mạnh trong nhiều bài flow.
- Min-cost max-flow: successive shortest augmenting path + potentials; cần xử lý cạnh âm đúng cách.

## 11.14. Matching

- Bipartite matching: Kuhn O(VE) cho bài vừa; Hopcroft–Karp O(E√V).
- Hungarian algorithm: assignment problem, O(n³).
- Flow reduction: matching có capacity/constraint phức tạp.

## 11.15. Eulerian path/circuit

Hierholzer `O(V+E)`. Phải kiểm tra điều kiện bậc và liên thông trên các đỉnh có cạnh.

## 11.16. 2-SAT

Biến Boolean x thành hai literal `x` và `¬x`; mệnh đề `(a OR b)` thành cạnh `¬a -> b`, `¬b -> a`. Tìm SCC; nếu x và ¬x cùng SCC thì vô nghiệm.

---

# 12. Cây và truy vấn trên cây

## 12.1. Tree traversal

DFS/BFS để tìm parent, depth, subtree size. Với cây lớn Python nên dùng DFS stack.

## 12.2. Binary lifting / LCA

Tiền xử lý `up[k][v]`, ancestor cách `2^k`. Truy vấn LCA `O(log n)`, tiền xử lý `O(n log n)`.

```python
# Outline: root tree at 0, build parent/depth and up table.
# Lift deeper node, then lift both from highest power downward.
```

## 12.3. Euler Tour

Gán `tin[v]`, `tout[v]`; subtree của v tương ứng đoạn liên tục trong thứ tự DFS. Dùng Fenwick/segment tree để truy vấn subtree.

## 12.4. Rerooting DP

Tính đáp án cho mọi gốc bằng hai lượt:
1. DP từ con lên cha.
2. Truyền thông tin từ cha xuống con, loại đóng góp của chính nhánh con rồi thêm thông tin ngoài nhánh.

## 12.5. Heavy-Light Decomposition (HLD)

Chia đường đi cây thành O(log n) chain nặng. Kết hợp segment tree để truy vấn/cập nhật trên path trong O(log² n) thường gặp.

## 12.6. Centroid decomposition

Chọn centroid, chia cây thành các thành phần nhỏ hơn một nửa, đệ quy. Dùng cho truy vấn khoảng cách, đếm cặp node, nearest marked node.

## 12.7. Virtual tree

Nén một tập node quan trọng thành cây nhỏ bằng DFS order + LCA. Hữu ích khi mỗi truy vấn chỉ liên quan một tập node đặc biệt.

---

# 13. Hình học tính toán

## 13.1. Điểm, khoảng cách, cross product

```python
from math import hypot

def dist(a, b):
    return hypot(a[0] - b[0], a[1] - b[1])

def cross(a, b, c):
    return ((b[0] - a[0]) * (c[1] - a[1])
            - (b[1] - a[1]) * (c[0] - a[0]))
```

## 13.2. Orientation

Dấu của cross product xác định trái/phải/thẳng hàng. Với tọa độ nguyên, giữ phép tính nguyên để tránh sai số.

## 13.3. Segment intersection

Cần xử lý riêng:
- giao cắt thực sự;
- chạm đầu mút;
- thẳng hàng và chồng lấn;
- đoạn suy biến thành điểm.

## 13.4. Polygon area

Shoelace formula, O(n).

## 13.5. Convex hull

Monotonic chain, O(n log n). Phải quyết định có giữ điểm thẳng hàng trên biên hay chỉ giữ đỉnh cực biên.

## 13.6. Point in polygon

Ray casting hoặc winding number. Xử lý điểm nằm trên biên trước.

## 13.7. Closest pair of points

Divide and conquer O(n log n), không so sánh mọi cặp O(n²) khi n lớn.

## 13.8. Rotating calipers

Dùng trên convex polygon/hull cho đường kính, cặp điểm xa nhất, bề rộng và một số bài tiếp tuyến.

## 13.9. Sweep line và geometry nâng cao

- Bentley–Ottmann: giao cắt đoạn thẳng.
- Line/circle intersection.
- Half-plane intersection.
- Voronoi diagram / Delaunay triangulation.
- Minkowski sum.
- Separating Axis Theorem cho đa giác lồi.
- Spatial hashing / R-tree để lọc cặp đối tượng gần nhau.

## 13.10. Sai số số thực

- Dùng integer geometry khi tọa độ nguyên cho phép.
- So sánh số thực với epsilon có chủ đích.
- Không dùng epsilon tùy tiện trong sort comparator vì có thể phá tính nhất quán.
- Tách predicate hình học (đúng/sai) khỏi phép tính diện tích/khoảng cách.

---

# 14. Các thuật toán nâng cao khác

## 14.1. Divide and Conquer

Giải các phần con độc lập, rồi kết hợp. Ví dụ merge sort, closest pair, divide-and-conquer DP optimization.

## 14.2. Mo's Algorithm

Sắp xếp truy vấn đoạn theo block của đầu trái và di chuyển hai đầu, thường O((N+Q)√N) với add/remove O(1). Dùng khi không có cấu trúc dữ liệu online đơn giản.

## 14.3. Offline queries

Đọc toàn bộ truy vấn, sắp xếp theo một thứ tự thuận lợi rồi trả lời cùng một lượt. Ví dụ sweep line, DSU offline, parallel binary search.

## 14.4. Parallel Binary Search

Chạy binary search đồng thời cho nhiều truy vấn, gom các truy vấn có cùng mid để xử lý offline. Thường kết hợp DSU hoặc cấu trúc dữ liệu có thể rollback.

## 14.5. Rollback DSU

DSU không path compression (hoặc biến thể kiểm soát được), lưu lịch sử thay đổi để undo. Dùng trong divide-and-conquer trên thời gian và dynamic connectivity offline.

## 14.6. Randomization

Randomized hashing, treap, randomized pivot. Cần phân biệt kỳ vọng với worst-case; tránh phụ thuộc seed cố định dễ bị hack trong contest adversarial.

## 14.7. Game theory

- Nim và Sprague–Grundy.
- Minimax, alpha-beta pruning.
- Grundy number cho impartial games.
- DP trạng thái trò chơi.
- Winning/losing positions.

## 14.8. String/graph/geometry data structures

- Suffix automaton/tree.
- Link-Cut Tree cho dynamic forest.
- Euler Tour Tree.
- Persistent segment tree.
- Wavelet tree/matrix.
- K-d tree.
- Li Chao tree.
- Treap và implicit treap.

---

# 15. Bài đã từng học/trao đổi và bài biên soạn mới

## 15.1. Các dấu mốc xác nhận được

### CSES — Weird Algorithm
Mô phỏng Collatz: chẵn chia 2, lẻ nhân 3 cộng 1, dừng ở 1.

**Input**
```text
3
```
**Output**
```text
3 10 5 16 8 4 2 1
```

### CSES — Missing Number
Dãy gồm các số phân biệt từ 1 đến N, thiếu một số. Có thể dùng tổng hoặc XOR.

**Input**
```text
5
2 3 1 5
```
**Output**
```text
4
```

### CSES — Repetitions
Tìm đoạn ký tự liên tiếp giống nhau dài nhất.

**Input**
```text
ATTCGGGA
```
**Output**
```text
3
```

### Two Sum / pair sum
Đã trao đổi hướng hash map/set và sort + two pointers. Không gán lại một statement cũ khi không còn nguyên văn đề.

### Prefix sum 1D/2D
Đã trao đổi truy vấn tổng đoạn và tổng vùng ma trận.

### Xếp đa giác không đều
Đã trao đổi bài tối ưu xếp chi tiết lên tấm vật liệu, có giới hạn hình học và khoảng hở. Các hướng gồm polygon intersection, SAT, bounding boxes, spatial index, greedy placement, local search và simulated annealing. Đây là bài tối ưu/heuristic, không phải bài ICPC chuẩn chỉ có một đáp án thuật toán.

## 15.2. Các chủ đề từng xuất hiện trong lộ trình

Binary search, DP, segment tree/lazy, DFS/BFS, DSU/MST, Floyd–Warshall, sieve, prefix sum, two pointers, hashmap và bit manipulation.

## 15.3. Bài biên soạn thêm

Các statement mẫu trong phần 16 là bài luyện tập mới, không phải bài lịch sử.

---

# 16. Bộ bài luyện tập theo chuẩn ICPC

Tất cả bài dưới đây là **bài biên soạn thêm**, đọc từ standard input và ghi standard output. Không in lời nhắc nhập dữ liệu. Các ví dụ được thiết kế để kiểm tra đúng format và thuật toán.

## Problem 1 — Digit Sum
Cho số nguyên không âm N. In tổng các chữ số.

**Input**
```text
50831
```
**Output**
```text
17
```
**Constraints:** `0 ≤ N ≤ 10^18`.  
**Expected:** O(number of digits).

## Problem 2 — Prime Queries
Cho T số nguyên. Với mỗi N, in YES nếu N nguyên tố, ngược lại NO.

**Input**
```text
5
1
2
9
17
25
```
**Output**
```text
NO
YES
NO
YES
NO
```
**Constraints:** `1 ≤ T ≤ 10^4`, `0 ≤ N ≤ 10^12`.  
**Expected:** O(√N) mỗi truy vấn.

## Problem 3 — Prime Listing
In mọi số nguyên tố không vượt quá N.

**Input**
```text
20
```
**Output**
```text
2 3 5 7 11 13 17 19
```
**Constraints:** `2 ≤ N ≤ 10^6`.  
**Expected:** Sieve of Eratosthenes.

## Problem 4 — Range Sum Queries
Cho mảng và Q truy vấn tổng đoạn đóng 1-based.

**Input**
```text
5 3
2 4 1 7 3
1 3
2 5
4 4
```
**Output**
```text
7
15
7
```
**Constraints:** `N,Q ≤ 2×10^5`.  
**Expected:** O(N+Q) bằng prefix sum.

## Problem 5 — Pair Sum
Có tồn tại hai vị trí khác nhau có tổng bằng X không?

**Input**
```text
5 9
2 7 4 1 5
```
**Output**
```text
YES
```
**Constraints:** `N ≤ 2×10^5`, giá trị có thể âm.  
**Expected:** O(N) trung bình bằng hash set.

## Problem 6 — Longest Window
Mảng không âm, tìm đoạn liên tiếp dài nhất có tổng không vượt K.

**Input**
```text
6 7
2 1 3 2 1 1
```
**Output**
```text
4
```
**Constraints:** `N ≤ 2×10^5`, `A[i] ≥ 0`.  
**Expected:** O(N), sliding window.

## Problem 7 — Subarray Sum K
Đếm đoạn con liên tiếp có tổng đúng K; phần tử có thể âm.

**Input**
```text
5 3
1 2 -1 2 -1
```
**Output**
```text
3
```
**Constraints:** `N ≤ 2×10^5`.  
**Expected:** O(N) trung bình, prefix sum + hashmap.

## Problem 8 — Longest Increasing Subsequence
Tìm độ dài dãy con tăng nghiêm ngặt dài nhất.

**Input**
```text
8
7 3 5 3 6 2 9 8
```
**Output**
```text
4
```
**Constraints:** `N ≤ 2×10^5`.  
**Expected:** O(N log N).

## Problem 9 — Knapsack
N món đồ, mỗi món có weight/value. Tìm giá trị lớn nhất với capacity C, mỗi món chọn tối đa một lần.

**Input**
```text
4 7
3 4
4 5
2 3
5 8
```
**Output**
```text
11
```
**Constraints:** `N ≤ 100`, `C ≤ 100000`.  
**Expected:** O(NC) 0/1 DP.

## Problem 10 — Unweighted Shortest Path
Đồ thị vô hướng, tìm số cạnh ít nhất từ S đến T.

**Input**
```text
5 5
1 2
1 3
2 4
3 4
4 5
1 5
```
**Output**
```text
3
```
**Constraints:** `N ≤ 2×10^5`, `M ≤ 3×10^5`.  
**Expected:** BFS O(N+M).

## Problem 11 — Dijkstra
Đồ thị có hướng, trọng số không âm. Tìm khoảng cách ngắn nhất S đến T, -1 nếu không tới được.

**Input**
```text
5 6
1 2 2
1 3 5
2 3 1
2 4 4
3 4 1
4 5 3
1 5
```
**Output**
```text
7
```
**Constraints:** `N ≤ 2×10^5`, `M ≤ 3×10^5`, `w ≥ 0`.  
**Expected:** O((N+M) log N).

## Problem 12 — Minimum Spanning Tree
Tìm tổng trọng số cây khung nhỏ nhất, hoặc IMPOSSIBLE nếu đồ thị không liên thông.

**Input**
```text
4 5
1 2 1
2 3 2
3 4 3
1 4 10
1 3 5
```
**Output**
```text
6
```
**Constraints:** `N ≤ 2×10^5`, `M ≤ 3×10^5`.  
**Expected:** Kruskal + DSU.

## Problem 13 — Rectangle Sum
Cho ma trận và truy vấn tổng hình chữ nhật, chỉ số 1-based.

**Input**
```text
3 4 2
1 2 3 4
5 6 7 8
9 10 11 12
1 2 2 3
2 1 3 4
```
**Output**
```text
18
68
```
**Constraints:** `N,M ≤ 2000`, `Q ≤ 2×10^5`.  
**Expected:** O(NM+Q), 2D prefix sum.

---

# 17. Checklist contest

## Trước khi code
- [ ] Đọc constraints và số test.
- [ ] Chọn thuật toán đủ nhanh.
- [ ] Chứng minh thuật toán đúng.
- [ ] Xác định chỉ số và kiểu dữ liệu.

## Trong khi code
- [ ] Tách `solve()` nếu phù hợp.
- [ ] Không dùng recursion sâu tùy tiện.
- [ ] Không tạo cấu trúc dữ liệu lớn không cần thiết.
- [ ] Kiểm tra cập nhật trạng thái và điều kiện biên.

## Trước khi submit
- [ ] Sample pass.
- [ ] Minimum case pass.
- [ ] Maximum-size complexity hợp lý.
- [ ] Có xét duplicate, negative, disconnected, unreachable.
- [ ] Output không có debug text.
- [ ] Không dựa vào một giả định đề không nêu.

---

# PHẦN II — ENGLISH EDITION

# COMPETITIVE PROGRAMMING ENCYCLOPEDIA
## Python 3 · ICPC · Codeforces · CSES

> This reference is designed as a long-term contest handbook. It covers fundamental techniques and advanced algorithms, with applicability conditions, complexity, implementation patterns, pitfalls, and ICPC-style exercises.
>
> **Important:** There is no universally optimal algorithm. The best choice depends on constraints, input structure, query types, memory limits, and time limits. Each technique should be selected only when its assumptions are satisfied.
>
> **Implementation companion:** topics that need a standalone implementation are linked to the [Python Code Cookbook](competitive-programming-code-cookbook.md), covering number theory, strings, dynamic programming, data structures, graphs, trees, geometry, and offline queries.
>
> **History policy:** confirmed previously discussed problems are listed separately from newly authored exercises. The handbook does not claim that every included algorithm was part of the user's earlier study history.

---

# 0. How to Use This Encyclopedia

## 0.1. A contest problem-solving workflow

1. Read the entire statement, especially `N`, `M`, `Q`, value ranges, and the number of test cases.
2. Restate the task in your own words: input, output, and objective.
3. Identify the structure: array, string, tree, graph, range query, optimization, counting, and so on.
4. Estimate the required time complexity before coding.
5. Choose the simplest algorithm that meets the constraints. Do not use a segment tree when prefix sums are sufficient.
6. Prove correctness using an invariant, induction, an exchange argument, a cut property, or another suitable argument.
7. Implement, test edge cases, and analyze time and memory usage.
8. Match the required output format exactly.

## 0.2. Rough complexity guidelines

| Approximate constraint | Common approaches to consider |
|---:|---|
| `N ≤ 10` | brute force, permutations, backtracking |
| `N ≤ 20` | bitmask DP, `2^N` |
| `N ≤ 40` | meet in the middle |
| `N ≤ 500` | `O(N^3)` may be feasible |
| `N ≤ 5,000` | `O(N^2)` depending on the time limit |
| `N ≤ 2×10^5` | `O(N log N)` or `O(N)` |
| `N ≤ 10^6` | usually near-linear algorithms |
| Very large `N` | `O(log N)`, formulas, matrices, or number theory |

These are rules of thumb, not runtime guarantees. Python often has larger constant factors than C++.

## 0.3. Common proof techniques

- **Loop invariant:** a statement that remains true after every iteration.
- **Induction:** prove the base case and then the transition.
- **Exchange argument:** transform an optimal solution to include a greedy choice without making it worse.
- **Contradiction:** assume the algorithm is incorrect and derive a contradiction.
- **Amortized analysis:** an individual operation may be expensive, while the total cost over a sequence remains small.
- **Cut/cycle properties:** commonly used in minimum spanning tree proofs.

---

# 1. Python for Competitive Programming

## 1.1. Multiple-test-case template

```python
import sys
input = sys.stdin.readline

def solve():
    n = int(input())
    a = list(map(int, input().split()))
    print(sum(a))

if __name__ == "__main__":
    t = int(input())
    for _ in range(t):
        solve()
```

Remove the test-case loop when the statement contains only one test case.

## 1.2. Read all input at once

```python
import sys
data = list(map(int, sys.stdin.buffer.read().split()))
```

Use this when the input consists entirely of numeric tokens and token-based parsing is convenient. For mixed strings and complex line structures, `readline()` may be easier to manage.

## 1.3. Efficient output

```python
out = []
for x in answers:
    out.append(str(x))
sys.stdout.write("\n".join(out))
```

## 1.4. Standard-library tools

```python
from collections import Counter, defaultdict, deque
from bisect import bisect_left, bisect_right
from heapq import heappush, heappop, heapify
from itertools import accumulate, combinations, permutations
from math import gcd, lcm, isqrt
```

- `Counter`: frequency counting.
- `defaultdict(list)`: grouping.
- `deque`: double-ended queue.
- `bisect`: binary search in sorted sequences.
- `heapq`: min-priority queue.
- `accumulate`: prefix aggregation.
- `gcd`, `lcm`, `isqrt`: exact integer arithmetic.

## 1.5. Python performance notes

- Use `sys.stdin.buffer.readline` for large input.
- Use `deque.popleft()` instead of `list.pop(0)`.
- Use `set` and `dict` for average O(1) lookup.
- Consider `bytearray` for compact boolean-like storage.
- Avoid unnecessary intermediate lists.
- Use `"".join(parts)` for repeated string concatenation.
- Use `pow(a, b, mod)` for modular exponentiation.
- Avoid deep recursion; iterative DFS is safer for large graphs and trees.
- Choose the right algorithm before attempting micro-optimizations.
- Increasing `sys.setrecursionlimit` does not automatically increase the operating-system stack size.

---

# 2. Mathematics and Digit Processing

## 2.1. Last digit and removing the last digit

```python
last_digit = n % 10
n //= 10
```

For negative integers, apply `abs(n)` first if the statement defines digits using the absolute value.

## 2.2. The k-th digit from the right

Here, `k` is zero-based:

```python
digit = (abs(n) // (10 ** k)) % 10
```

## 2.3. Digit count and digit sum

```python
def digit_count(n):
    return len(str(abs(n)))  # zero has one digit

def digit_sum(n):
    n = abs(n)
    total = 0
    while n:
        total += n % 10
        n //= 10
    return total
```

## 2.4. Reverse an integer

```python
def reverse_integer(n):
    sign = -1 if n < 0 else 1
    n = abs(n)
    rev = 0
    while n:
        rev = rev * 10 + n % 10
        n //= 10
    return sign * rev
```

For example, `1200` becomes `21`; leading zeroes are not preserved in an integer representation.

## 2.5. Palindrome number

```python
def is_palindrome_number(n):
    if n < 0:
        return False
    return str(n) == str(n)[::-1]
```

## 2.6. GCD and LCM

```python
from math import gcd

def lcm(a, b):
    if a == 0 or b == 0:
        return 0
    return abs(a // gcd(a, b) * b)
```

The Euclidean algorithm runs in `O(log min(a,b))`.

## 2.7. Primality testing

```python
from math import isqrt

def is_prime(n):
    if n < 2:
        return False
    if n % 2 == 0:
        return n == 2
    d = 3
    while d <= isqrt(n):
        if n % d == 0:
            return False
        d += 2
    return True
```

Time complexity: `O(√n)`. `isqrt` avoids floating-point precision issues.

## 2.8. Sieve of Eratosthenes

```python
def sieve(n):
    prime = bytearray(b"\x01") * (n + 1)
    if n >= 0:
        prime[0] = 0
    if n >= 1:
        prime[1] = 0

    p = 2
    while p * p <= n:
        if prime[p]:
            start = p * p
            count = (n - start) // p + 1
            prime[start:n + 1:p] = b"\x00" * count
        p += 1
    return prime
```

Time complexity: `O(N log log N)`. Space complexity: `O(N)`. Use it when many primality queries are restricted to a manageable upper bound.

## 2.9. Smallest Prime Factor (SPF)

An SPF table makes repeated factorization efficient.

```python
def build_spf(n):
    spf = list(range(n + 1))
    for i in range(2, isqrt(n) + 1):
        if spf[i] == i:
            for j in range(i * i, n + 1, i):
                if spf[j] == j:
                    spf[j] = i
    return spf

def factorize_with_spf(x, spf):
    result = []
    while x > 1:
        p = spf[x]
        count = 0
        while x % p == 0:
            x //= p
            count += 1
        result.append((p, count))
    return result
```

The SPF construction above is an Eratosthenes-style sieve. After preprocessing, a number can be factorized in `O(log x)` divisions.

## 2.10. Modular exponentiation and modular inverse

```python
value = pow(a, b, mod)
```

If `mod` is prime and `a % mod != 0`:

```python
inverse = pow(a, mod - 2, mod)
```

This follows from Fermat's Little Theorem. Do not use this inverse formula for a non-prime modulus.

## 2.11. Binomial coefficients modulo a prime

Precompute factorials and inverse factorials:

```python
MOD = 1_000_000_007
fact = [1] * (N + 1)
for i in range(1, N + 1):
    fact[i] = fact[i - 1] * i % MOD

inv_fact = [1] * (N + 1)
inv_fact[N] = pow(fact[N], MOD - 2, MOD)
for i in range(N, 0, -1):
    inv_fact[i - 1] = inv_fact[i] * i % MOD

def nCr(n, r):
    if r < 0 or r > n:
        return 0
    return fact[n] * inv_fact[r] % MOD * inv_fact[n-r] % MOD
```

## 2.12. Advanced number theory

Topics to recognize:
- Extended Euclidean Algorithm.
- Chinese Remainder Theorem.
- Euler's totient function.
- Möbius function and Möbius inversion.
- Divisor counting and divisor sums.
- Miller–Rabin primality testing.
- Pollard Rho factorization.
- Linear Diophantine equations.
- Fast doubling and matrix exponentiation for Fibonacci-like recurrences.

---

# 3. Strings and Text Algorithms

## 3.1. Basic operations

```python
rev = s[::-1]
words = s.split()
joined = "".join(parts)
freq = Counter(s)
```

Python strings are immutable. Convert to a list if many character updates are required.

## 3.2. KMP prefix function

Find all occurrences of a pattern in a text in `O(n + m)`:

```python
def prefix_function(s):
    pi = [0] * len(s)
    for i in range(1, len(s)):
        j = pi[i - 1]
        while j > 0 and s[i] != s[j]:
            j = pi[j - 1]
        if s[i] == s[j]:
            j += 1
        pi[i] = j
    return pi

def kmp_search(text, pattern):
    if not pattern:
        return list(range(len(text) + 1))
    pi = prefix_function(pattern)
    result = []
    j = 0
    for i, ch in enumerate(text):
        while j > 0 and ch != pattern[j]:
            j = pi[j - 1]
        if ch == pattern[j]:
            j += 1
        if j == len(pattern):
            result.append(i - len(pattern) + 1)
            j = pi[j - 1]
    return result
```

## 3.3. Z-function

`z[i]` is the length of the longest prefix of the string matching the substring starting at `i`.

```python
def z_function(s):
    n = len(s)
    z = [0] * n
    l = r = 0
    for i in range(1, n):
        if i <= r:
            z[i] = min(r - i + 1, z[i - l])
        while i + z[i] < n and s[z[i]] == s[i + z[i]]:
            z[i] += 1
        if i + z[i] - 1 > r:
            l, r = i, i + z[i] - 1
    return z
```

## 3.4. Rolling hash

Rolling hash supports fast substring comparisons but has collision risk. For deterministic correctness, prefer KMP, Z-function, or suffix structures where appropriate. Double hashing reduces, but does not mathematically eliminate, collision risk.

## 3.5. Trie

```python
class TrieNode:
    __slots__ = ("next", "end")
    def __init__(self):
        self.next = {}
        self.end = False

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word):
        node = self.root
        for ch in word:
            if ch not in node.next:
                node.next[ch] = TrieNode()
            node = node.next[ch]
        node.end = True

    def search(self, word):
        node = self.root
        for ch in word:
            if ch not in node.next:
                return False
            node = node.next[ch]
        return node.end
```

## 3.6. Advanced string algorithms

| Algorithm | Purpose | Typical complexity |
|---|---|---|
| Manacher | longest palindromic substring | O(n) |
| Suffix Array | suffix ordering and substring queries | O(n log n) with common construction |
| LCP / Kasai | LCP of adjacent suffixes | O(n) after suffix array |
| Suffix Automaton | substring queries and distinct substrings | O(n) states/time in standard construction |
| Aho–Corasick | search many patterns simultaneously | O(total pattern length + text + matches) |
| Palindromic Tree (Eertree) | maintain distinct palindromic substrings | O(n) |
| Lyndon factorization | word structure and string algorithms | algorithm-dependent |

---

# 4. Arrays, Sorting, Searching, and Range Techniques

## 4.1. Sorting

```python
a.sort()
a.sort(reverse=True)
b = sorted(a)
```

Python uses stable Timsort with `O(n log n)` worst-case time.

## 4.2. Binary search

```python
from bisect import bisect_left, bisect_right
left = bisect_left(a, x)    # first index with a[i] >= x
right = bisect_right(a, x)  # first index with a[i] > x
```

## 4.3. Prefix sums

```python
pref = [0]
for x in a:
    pref.append(pref[-1] + x)

# inclusive interval [l, r], zero-based
answer = pref[r + 1] - pref[l]
```

## 4.4. Difference arrays

To add `v` to every element in `[l, r]`:

```python
diff[l] += v
diff[r + 1] -= v
```

After processing all updates, take prefix sums to reconstruct the array.

## 4.5. Two-dimensional prefix sums

```python
P = [[0] * (m + 1) for _ in range(n + 1)]
for i in range(1, n + 1):
    row_sum = 0
    for j in range(1, m + 1):
        row_sum += a[i - 1][j - 1]
        P[i][j] = P[i - 1][j] + row_sum

def rectangle_sum(x1, y1, x2, y2):  # 1-based inclusive
    return (P[x2][y2] - P[x1 - 1][y2]
            - P[x2][y1 - 1] + P[x1 - 1][y1 - 1])
```

## 4.6. Two pointers

Use two pointers when a monotonic structure allows each pointer to move in only one direction. A classic example is finding a pair with a target sum in a sorted array.

## 4.7. Sliding window

Use a sliding window for contiguous subarrays when the window can be expanded or contracted while maintaining the required condition. For sums with non-negative elements, the window condition is monotonic. With negative values, prefix sums combined with a hash map or monotonic deque are often needed.

## 4.8. Meet in the middle

For `N` around 40, split the array into two halves, enumerate subset sums (`2^(N/2)`), and combine them using binary search or two pointers. This bridges full brute force and sum-indexed DP.

## 4.9. Coordinate compression

```python
vals = sorted(set(a))
rank = {x: i for i, x in enumerate(vals)}
compressed = [rank[x] for x in a]
```

Compression preserves relative order while mapping large or negative values to a compact index range.

## 4.10. Sweep line

Sort events by coordinate or time and scan in one direction while maintaining the active set. Applications include interval overlap, computational geometry, intersection counting, and rectangle union.

---

# 5. Hashing and Frequency Counting

## 5.1. Frequency map

```python
from collections import Counter
freq = Counter(a)
```

## 5.2. Two Sum

```python
def has_pair_sum(a, target):
    seen = set()
    for x in a:
        if target - x in seen:
            return True
        seen.add(x)
    return False
```

## 5.3. Count subarrays with sum K

```python
def count_subarrays_sum_k(a, k):
    freq = {0: 1}
    prefix = answer = 0
    for x in a:
        prefix += x
        answer += freq.get(prefix - k, 0)
        freq[prefix] = freq.get(prefix, 0) + 1
    return answer
```

Hash-table operations are O(1) on average, not an unconditional worst-case guarantee.

---

# 6. Greedy Algorithms and Interval Scheduling

## 6.1. Activity selection

Sort by finishing time and repeatedly select the earliest-finishing compatible activity. Complexity: `O(n log n)`.

## 6.2. Merge intervals

```python
def merge_intervals(intervals):
    intervals.sort()
    result = []
    for l, r in intervals:
        if not result or l > result[-1][1]:
            result.append([l, r])
        else:
            result[-1][1] = max(result[-1][1], r)
    return result
```

Whether touching intervals should be merged depends on the statement's interval convention.

## 6.3. Huffman coding

Repeatedly merge the two smallest weights using a min-heap. Complexity: `O(n log n)`.

## 6.4. Proving a greedy algorithm

A locally attractive choice is not automatically correct. Look for:
- an exchange argument;
- a cut property;
- a matroid structure;
- an invariant showing that the local choice can be extended to an optimal solution.

---

# 7. Advanced Binary Search and Parametric Search

## 7.1. First true

```python
lo, hi = low, high
while lo < hi:
    mid = (lo + hi) // 2
    if check(mid):
        hi = mid
    else:
        lo = mid + 1
answer = lo
```

## 7.2. Last true

```python
lo, hi = low, high
while lo < hi:
    mid = (lo + hi + 1) // 2
    if check(mid):
        lo = mid
    else:
        hi = mid - 1
answer = lo
```

## 7.3. Binary search on the answer

Instead of optimizing a value directly, ask whether a candidate answer X is feasible. If `check(X)` is monotonic, binary search over X.

Examples:
- partition an array into K groups while minimizing the maximum group sum;
- maximize the minimum distance;
- find the minimum speed or time required;
- search for a feasibility threshold in scheduling problems.

## 7.4. Floating-point binary search

Stop after a fixed number of iterations or when `hi - lo <= eps`. Handle numerical precision and boundary conditions carefully.

---

# 8. Dynamic Programming

## 8.1. Define states precisely

A state must answer a precise question. For example, `dp[i]` may represent the optimal answer for a prefix ending at `i`, but its meaning must be stated explicitly.

## 8.2. 0/1 Knapsack

```python
dp = [0] * (capacity + 1)
for w, v in items:
    for c in range(capacity, w - 1, -1):
        dp[c] = max(dp[c], dp[c - w] + v)
```

Iterate capacities downward so each item is used at most once. Complexity: `O(NC)`.

## 8.3. Unbounded Knapsack

```python
dp = [0] * (capacity + 1)
for w, v in items:
    for c in range(w, capacity + 1):
        dp[c] = max(dp[c], dp[c - w] + v)
```

Iterate upward to allow repeated use of an item.

## 8.4. Longest Increasing Subsequence

```python
from bisect import bisect_left
tails = []
for x in a:
    i = bisect_left(tails, x)
    if i == len(tails):
        tails.append(x)
    else:
        tails[i] = x
```

Complexity: `O(n log n)`. This computes the length. To reconstruct an actual subsequence, store predecessor and index information.

## 8.5. Longest Common Subsequence

The standard DP takes `O(nm)` time. For larger strings, consider bitset optimization, Hunt–Szymanski when matching character pairs are sparse, or specialized algorithms.

## 8.6. Edit distance

The standard DP takes `O(nm)` time. Memory can be reduced to `O(min(n,m))` when only the distance is required and no edit script must be reconstructed.

## 8.7. Interval DP

States often have the form `dp[l][r]`, considering a split point k. Examples include matrix chain multiplication, merge-stones problems, and palindrome partitioning.

## 8.8. Tree DP

Compute subtree states in postorder. Each node combines information from its children. Distinguish ordinary rooted-tree DP from rerooting DP.

## 8.9. Bitmask DP

Use `dp[mask]` or `dp[mask][last]`. Common applications include TSP, assignment, and subset partitioning when N is small.

## 8.10. Digit DP

Count integers in `[0, X]` satisfying digit constraints. Typical state dimensions include position, `tight`, `started`, and additional properties such as digit sum or frequency.

## 8.11. DP optimizations

| Technique | Typical required structure |
|---|---|
| Divide-and-Conquer DP optimization | monotonicity of optimal split positions |
| Knuth optimization | specific quadrangle inequality and monotonicity conditions |
| Convex Hull Trick | transitions involving min/max of lines |
| Li Chao Tree | minimum/maximum line queries over an x-domain |
| Monotone queue optimization | sliding candidate window |
| SMAWK | row extrema in a totally monotone matrix |
| Bitset DP | compact bit-addressable state space |

Do not apply an optimization merely because the recurrence looks familiar. Verify its mathematical assumptions.

---

# 9. Bitmasks and Bitwise Operations

```python
is_set = (mask >> k) & 1
mask |= 1 << k
mask &= ~(1 << k)
mask ^= 1 << k
lowest_bit = mask & -mask
count_ones = mask.bit_count()
```

Enumerate all non-empty submasks:

```python
sub = mask
while sub:
    # process sub
    sub = (sub - 1) & mask
```

Enumerating every submask of every mask may take `O(3^N)` time.

---

# 10. Data Structures

## 10.1. Stack, queue, and deque

- Stack: DFS, bracket matching, monotonic stack.
- Queue: BFS.
- Deque: sliding-window minimum/maximum and 0-1 BFS.

## 10.2. Heap

Python's `heapq` is a min-heap. Applications include Dijkstra, scheduling, k smallest/largest elements, and Huffman coding.

## 10.3. Monotonic stack

Each element enters and leaves the stack at most once, giving O(n) total time. Applications include next greater/smaller element, largest histogram rectangle, and contribution counting.

## 10.4. Disjoint Set Union

```python
class DSU:
    def __init__(self, n):
        self.p = list(range(n))
        self.sz = [1] * n

    def find(self, x):
        while self.p[x] != x:
            self.p[x] = self.p[self.p[x]]
            x = self.p[x]
        return x

    def union(self, a, b):
        a, b = self.find(a), self.find(b)
        if a == b:
            return False
        if self.sz[a] < self.sz[b]:
            a, b = b, a
        self.p[b] = a
        self.sz[a] += self.sz[b]
        return True
```

Path compression and union by size/rank provide amortized `O(α(n))` operations.

## 10.5. Fenwick Tree

Supports point updates, prefix sums, and range sums in `O(log n)`. It can also count inversions after coordinate compression.

## 10.6. Segment Tree

Supports range queries and point updates in `O(log n)`. The merge operation must be associative, such as sum, min, max, or gcd.

## 10.7. Lazy Propagation

Store a lazy tag at a node to postpone applying an update to its children. Range updates and range queries are commonly supported in `O(log n)`, but tag composition depends on the update operation.

## 10.8. Sparse Table

For a static array with no updates, idempotent operations such as min, max, and gcd can be queried in O(1) after O(n log n) preprocessing. The overlapping sparse-table trick does not provide O(1) range sums because addition is not idempotent.

## 10.9. Square-root decomposition

Partition the array into blocks of approximately √n elements. It is relatively easy to implement and useful when the query/update structure fits block processing.

## 10.10. Ordered sets and order statistics

Python has no built-in balanced ordered set. Options include:
- coordinate compression with a Fenwick or segment tree;
- `sortedcontainers`, if external libraries are allowed;
- a custom treap;
- a balanced BST in C++ when the contest language permits it.

---

# 11. Graph Algorithms

## 11.1. Graph representation

```python
adj = [[] for _ in range(n)]
for u, v in edges:
    adj[u].append(v)
    adj[v].append(u)
```

For a directed graph, add only `u -> v`. For weighted graphs, store `(v, w)`.

## 11.2. Iterative DFS

```python
def dfs(start, adj):
    seen = [False] * len(adj)
    stack = [start]
    seen[start] = True
    while stack:
        u = stack.pop()
        for v in adj[u]:
            if not seen[v]:
                seen[v] = True
                stack.append(v)
    return seen
```

## 11.3. BFS and unweighted shortest paths

```python
from collections import deque

def bfs(s, adj):
    dist = [-1] * len(adj)
    dist[s] = 0
    q = deque([s])
    while q:
        u = q.popleft()
        for v in adj[u]:
            if dist[v] == -1:
                dist[v] = dist[u] + 1
                q.append(v)
    return dist
```

## 11.4. 0-1 BFS

Use it when every edge weight is either 0 or 1. Push a vertex to the front of the deque for a zero-weight edge and to the back for a one-weight edge.

## 11.5. Dijkstra

Use Dijkstra only when all edge weights are non-negative. With a binary heap, the typical complexity is `O((V+E) log V)`.

```python
def dijkstra(s, adj):
    import heapq
    INF = 10**30
    dist = [INF] * len(adj)
    dist[s] = 0
    pq = [(0, s)]
    while pq:
        d, u = heapq.heappop(pq)
        if d != dist[u]:
            continue
        for v, w in adj[u]:
            nd = d + w
            if nd < dist[v]:
                dist[v] = nd
                heapq.heappush(pq, (nd, v))
    return dist
```

## 11.6. Bellman–Ford

Supports negative edge weights and can detect reachable negative cycles. Complexity: `O(VE)`. SPFA may perform well on some inputs but has poor worst-case guarantees.

## 11.7. Floyd–Warshall

All-pairs shortest paths in `O(V^3)` time and `O(V^2)` memory. Suitable for small graphs.

## 11.8. Shortest and longest paths in a DAG

Topologically sort the graph and relax edges in topological order. Complexity: `O(V+E)`. Negative edge weights are safe because a DAG has no directed cycles.

## 11.9. Topological sorting

Use Kahn's algorithm with indegrees or DFS. If fewer than V vertices are output, the directed graph contains a cycle.

## 11.10. Strongly Connected Components

- Kosaraju: two DFS passes, `O(V+E)`.
- Tarjan: one DFS with discovery and low-link values, `O(V+E)`.

## 11.11. Bridges and articulation points

Use DFS discovery times and low-link values to identify bridges and articulation points in an undirected graph.

## 11.12. Minimum Spanning Tree

- Kruskal: sort edges and use DSU, `O(E log E)`.
- Prim: priority queue, commonly `O(E log V)` with adjacency lists.
- Choose based on the graph representation and density.

## 11.13. Maximum flow and minimum cut

- Edmonds–Karp: `O(VE^2)`, conceptually straightforward.
- Dinic: often faster; general worst-case `O(V^2E)`, with better behavior on many graph families.
- Push–Relabel: strong practical performance on many flow instances.
- Min-cost max-flow: successive shortest augmenting paths with potentials; negative costs require careful handling.

## 11.14. Matching

- Bipartite matching: Kuhn's algorithm in O(VE) for moderate instances; Hopcroft–Karp in `O(E√V)`.
- Hungarian algorithm: assignment problem in O(n³).
- Flow reductions: useful for capacity-constrained or more complex matching problems.

## 11.15. Eulerian paths and circuits

Hierholzer's algorithm runs in `O(V+E)`. Verify degree conditions and connectivity among vertices with edges.

## 11.16. 2-SAT

Represent each Boolean variable by two literals, x and ¬x. A clause `(a OR b)` adds implications `¬a -> b` and `¬b -> a`. Compute SCCs; if x and ¬x belong to the same SCC, the formula is unsatisfiable.

---

# 12. Trees and Tree Queries

## 12.1. Tree traversal

Use DFS or BFS to compute parents, depths, and subtree sizes. For large trees in Python, iterative DFS is safer.

## 12.2. Binary lifting and LCA

Precompute `up[k][v]`, the ancestor of v at distance `2^k`. LCA queries take `O(log n)` after `O(n log n)` preprocessing.

## 12.3. Euler Tour

Assign `tin[v]` and `tout[v]`. The subtree of v becomes a contiguous interval in DFS order, allowing Fenwick or segment-tree queries.

## 12.4. Rerooting DP

Use two passes:
1. Compute child-to-parent contributions in postorder.
2. Propagate parent-to-child information, excluding the child's own contribution and adding information from the rest of the tree.

## 12.5. Heavy-Light Decomposition

Split tree paths into O(log n) heavy chains. Combine HLD with a segment tree to support path queries and updates, commonly in `O(log² n)`.

## 12.6. Centroid decomposition

Choose a centroid, split the tree into components of at most half the size, and recurse. Applications include distance queries, pair counting, and nearest marked vertex queries.

## 12.7. Virtual trees

Compress a set of important vertices into a smaller tree using DFS order and LCA. Useful when each query involves only a small subset of vertices.

---

# 13. Computational Geometry

## 13.1. Points, distance, and cross product

```python
from math import hypot

def dist(a, b):
    return hypot(a[0] - b[0], a[1] - b[1])

def cross(a, b, c):
    return ((b[0] - a[0]) * (c[1] - a[1])
            - (b[1] - a[1]) * (c[0] - a[0]))
```

## 13.2. Orientation

The sign of the cross product determines whether a turn is left, right, or collinear. With integer coordinates, keep calculations in integer arithmetic whenever possible.

## 13.3. Segment intersection

Handle these cases explicitly:
- proper intersection;
- endpoint touching;
- collinear overlap;
- degenerate segments consisting of a single point.

## 13.4. Polygon area

Use the shoelace formula in O(n).

## 13.5. Convex hull

The monotonic-chain algorithm runs in `O(n log n)`. Decide whether collinear boundary points should be retained or only extreme vertices.

## 13.6. Point in polygon

Use ray casting or the winding-number method. Check whether the point lies on the boundary separately.

## 13.7. Closest pair of points

Divide and conquer in `O(n log n)`, rather than checking all pairs in `O(n²)` for large inputs.

## 13.8. Rotating calipers

Apply it to convex polygons or convex hulls for diameter, farthest pair, width, and certain tangent problems.

## 13.9. Sweep-line and advanced geometry

- Bentley–Ottmann segment intersection.
- Line-circle and circle-circle intersection.
- Half-plane intersection.
- Voronoi diagrams and Delaunay triangulation.
- Minkowski sums.
- Separating Axis Theorem for convex polygons.
- Spatial hashing and R-trees for filtering nearby objects.

## 13.10. Floating-point robustness

- Prefer integer geometry when integer coordinates permit it.
- Compare floating-point values using a deliberate tolerance.
- Do not use an arbitrary epsilon in a sorting comparator if it can violate comparator consistency.
- Separate geometric predicates from numerical measurements such as area and distance.

---

# 14. Additional Advanced Techniques

## 14.1. Divide and Conquer

Solve independent subproblems and combine their results. Examples include merge sort, closest pair of points, and divide-and-conquer DP optimization.

## 14.2. Mo's Algorithm

Sort range queries by blocks of their left endpoints and move the current interval. It commonly takes `O((N+Q)√N)` when add/remove operations are O(1). Use it when simpler online data structures do not fit.

## 14.3. Offline queries

Read all queries, reorder them advantageously, and answer them in one pass. Examples include sweep line, offline DSU, and parallel binary search.

## 14.4. Parallel Binary Search

Run binary search for many queries simultaneously. Group queries by their current midpoint and process each group offline. It is often combined with DSU or rollback-capable data structures.

## 14.5. Rollback DSU

Use a DSU variant that records changes so operations can be undone. It is useful for offline dynamic connectivity and divide-and-conquer over time.

## 14.6. Randomization

Randomized hashing, treaps, and randomized pivots can improve expected performance. Distinguish expected complexity from worst-case guarantees, especially under adversarial contest tests.

## 14.7. Game theory

- Nim and Sprague–Grundy theory.
- Minimax and alpha-beta pruning.
- Grundy numbers for impartial games.
- DP over game states.
- Winning and losing positions.

## 14.8. Advanced structures

- Suffix automaton and suffix tree.
- Link-Cut Tree for dynamic forests.
- Euler Tour Tree.
- Persistent segment tree.
- Wavelet tree/matrix.
- K-d tree.
- Li Chao tree.
- Treap and implicit treap.

---

# 15. Previously Discussed Problems and Topics

## 15.1. Confirmed milestones

### CSES — Weird Algorithm
Simulate the Collatz sequence: if n is even, divide by two; otherwise multiply by three and add one. Stop at one.

**Input**
```text
3
```
**Output**
```text
3 10 5 16 8 4 2 1
```

### CSES — Missing Number
An array contains distinct numbers from 1 to N with one number missing. Use the arithmetic sum or XOR.

**Input**
```text
5
2 3 1 5
```
**Output**
```text
4
```

### CSES — Repetitions
Find the longest contiguous run of equal characters.

**Input**
```text
ATTCGGGA
```
**Output**
```text
3
```

### Two Sum / Pair Sum
Hash maps/sets and sorting plus two pointers were discussed. The original full statement is not reconstructed where it is no longer available.

### One- and two-dimensional prefix sums
Range-sum queries and rectangle-sum queries were discussed.

### Irregular polygon packing
A geometry optimization task involving placing polygonal parts on a sheet with clearance constraints was discussed. Approaches included polygon intersection, SAT, bounding boxes, spatial indexing, greedy placement, local search, and simulated annealing. This is a heuristic optimization problem, not a conventional ICPC problem with one standard algorithm.

## 15.2. Topics in the learning roadmap

Binary search, DP, segment trees and lazy propagation, DFS/BFS, DSU/MST, Floyd–Warshall, sieve, prefix sums, two pointers, hash maps, and bit manipulation.

## 15.3. Newly authored exercises

The statements in Section 16 are newly written practice problems, not claims about the user's historical submissions.

---

# 16. ICPC-Style Practice Set

All problems in this section are **newly authored practice problems**. Read from standard input and write to standard output. Do not print prompts.

## Problem 1 — Digit Sum

Given a non-negative integer N, output the sum of its digits.

**Input**
```text
50831
```
**Output**
```text
17
```
**Constraints:** `0 ≤ N ≤ 10^18`.  
**Expected:** O(number of digits).

## Problem 2 — Prime Queries

Given T integers, print YES if each number is prime and NO otherwise.

**Input**
```text
5
1
2
9
17
25
```
**Output**
```text
NO
YES
NO
YES
NO
```
**Constraints:** `1 ≤ T ≤ 10^4`, `0 ≤ N ≤ 10^12`.  
**Expected:** O(√N) per query.

## Problem 3 — Prime Listing

Print all prime numbers not greater than N in increasing order.

**Input**
```text
20
```
**Output**
```text
2 3 5 7 11 13 17 19
```
**Constraints:** `2 ≤ N ≤ 10^6`.  
**Expected:** Sieve of Eratosthenes.

## Problem 4 — Range Sum Queries

Given an array and Q inclusive, 1-based range-sum queries, output each sum.

**Input**
```text
5 3
2 4 1 7 3
1 3
2 5
4 4
```
**Output**
```text
7
15
7
```
**Constraints:** `N,Q ≤ 2×10^5`.  
**Expected:** O(N+Q) using prefix sums.

## Problem 5 — Pair Sum

Determine whether two distinct positions have values whose sum equals X.

**Input**
```text
5 9
2 7 4 1 5
```
**Output**
```text
YES
```
**Constraints:** `N ≤ 2×10^5`; values may be negative.  
**Expected:** O(N) average time using a hash set.

## Problem 6 — Longest Window

Given a non-negative array, find the longest contiguous subarray whose sum does not exceed K.

**Input**
```text
6 7
2 1 3 2 1 1
```
**Output**
```text
4
```
**Constraints:** `N ≤ 2×10^5`, `A[i] ≥ 0`.  
**Expected:** O(N), sliding window.

## Problem 7 — Subarray Sum K

Count contiguous subarrays whose sum equals K. Array elements may be negative.

**Input**
```text
5 3
1 2 -1 2 -1
```
**Output**
```text
3
```
**Constraints:** `N ≤ 2×10^5`.  
**Expected:** O(N) average time using prefix sums and a hash map.

## Problem 8 — Longest Increasing Subsequence

Find the length of the longest strictly increasing subsequence.

**Input**
```text
8
7 3 5 3 6 2 9 8
```
**Output**
```text
4
```
**Constraints:** `N ≤ 2×10^5`.  
**Expected:** O(N log N).

## Problem 9 — Knapsack

There are N items, each with a weight and a value. Maximize total value without exceeding capacity C. Each item can be selected at most once.

**Input**
```text
4 7
3 4
4 5
2 3
5 8
```
**Output**
```text
11
```
**Constraints:** `N ≤ 100`, `C ≤ 100000`.  
**Expected:** O(NC), 0/1 knapsack DP.

## Problem 10 — Unweighted Shortest Path

Given an undirected graph, find the minimum number of edges on a path from S to T.

**Input**
```text
5 5
1 2
1 3
2 4
3 4
4 5
1 5
```
**Output**
```text
3
```
**Constraints:** `N ≤ 2×10^5`, `M ≤ 3×10^5`.  
**Expected:** BFS, O(N+M).

## Problem 11 — Dijkstra

Given a directed graph with non-negative edge weights, find the shortest distance from S to T. Output -1 if T is unreachable.

**Input**
```text
5 6
1 2 2
1 3 5
2 3 1
2 4 4
3 4 1
4 5 3
1 5
```
**Output**
```text
7
```
**Constraints:** `N ≤ 2×10^5`, `M ≤ 3×10^5`, `w ≥ 0`.  
**Expected:** O((N+M) log N).

## Problem 12 — Minimum Spanning Tree

Find the total weight of a minimum spanning tree. Output IMPOSSIBLE if the graph is disconnected.

**Input**
```text
4 5
1 2 1
2 3 2
3 4 3
1 4 10
1 3 5
```
**Output**
```text
6
```
**Constraints:** `N ≤ 2×10^5`, `M ≤ 3×10^5`.  
**Expected:** Kruskal with DSU.

## Problem 13 — Rectangle Sum

Given a matrix and rectangle-sum queries, where coordinates are 1-based, output each rectangle sum.

**Input**
```text
3 4 2
1 2 3 4
5 6 7 8
9 10 11 12
1 2 2 3
2 1 3 4
```
**Output**
```text
18
68
```
**Constraints:** `N,M ≤ 2000`, `Q ≤ 2×10^5`.  
**Expected:** O(NM+Q), 2D prefix sums.

---

# 17. Contest Submission Checklist

## Before coding
- [ ] Read all constraints and the number of test cases.
- [ ] Choose an algorithm with sufficient complexity.
- [ ] Prove correctness.
- [ ] Identify indexing conventions and numeric ranges.

## While coding
- [ ] Use a `solve()` function when appropriate.
- [ ] Avoid unsafe deep recursion.
- [ ] Avoid unnecessarily large data structures.
- [ ] Verify state transitions and boundary conditions.

## Before submitting
- [ ] Sample tests pass.
- [ ] Minimum-size cases pass.
- [ ] Maximum-size complexity is acceptable.
- [ ] Duplicates, negative values, disconnected graphs, and unreachable states are handled when applicable.
- [ ] No debugging output remains.
- [ ] The solution does not rely on assumptions absent from the statement.

---

# 18. Final Study Roadmap

1. Language fundamentals, loops, conditions, functions.
2. Digit processing, strings, arrays.
3. Sorting, searching, frequency maps.
4. Prefix sums and difference arrays.
5. Two pointers, sliding window, hashing.
6. Binary search and binary search on the answer.
7. Greedy algorithms.
8. Recursion, backtracking, bitmasks.
9. Basic DP, knapsack, LIS.
10. Stack, queue, heap.
11. DFS, BFS, DSU.
12. Dijkstra, Floyd–Warshall, topological sorting, MST.
13. Fenwick Tree, Segment Tree, Lazy Propagation.
14. Advanced number theory, string algorithms, tree algorithms, flows, matching, and computational geometry.

**Recommended learning loop:** understand the idea → explain the algorithm in plain language → implement a simple version → create edge cases → analyze complexity → solve variations. Do not memorize templates without understanding their states, invariants, and update rules.

---

# GHI CHÚ HIỆU ĐÍNH / EDITORIAL NOTES

- Một số ví dụ ở bản sổ tay trước được hiệu chỉnh trong ấn bản này: bài đếm subarray sum K có output đúng là `3`; truy vấn hình chữ nhật thứ hai có output đúng là `68`.
- Các template nâng cao là khung tham khảo, không phải lời giải hoàn chỉnh cho mọi biến thể đề. Luôn điều chỉnh theo constraints và định nghĩa trong statement.
- Python integer không tràn số, nhưng bộ nhớ và thời gian vẫn có giới hạn.
- Với Codeforces, ICPC và CSES, hãy tuân thủ đúng input/output, indexing, modulo, giới hạn recursion và yêu cầu ngôn ngữ của từng bài.