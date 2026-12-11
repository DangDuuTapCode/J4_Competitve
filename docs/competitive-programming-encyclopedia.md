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
> **Bộ code bổ sung:** các chủ đề giải thích nhưng chưa có implementation độc lập được nối với [phụ lục code bổ sung / implementation appendix](#phụ-lục-code-bổ-sung--additional-implementation-appendix), gồm tiền xử lý số học, chuỗi, DP, cấu trúc dữ liệu, đồ thị, cây, hình học và truy vấn offline.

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
    out.append(str`x`)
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


**Dùng để giải quyết:** các bài có input lớn hoặc giới hạn thời gian/bộ nhớ chặt. Đây là cách giảm overhead triển khai, không thay thế việc chọn thuật toán đúng.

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


~~~python
def extended_gcd(a, b):
    if b == 0:
        return abs(a), (1 if a >= 0 else -1), 0
    g, x1, y1 = extended_gcd(b, a % b)
    return g, y1, x1 - (a // b) * y1


def crt_pair(a, m, b, n):
    # x = a (mod m), x = b (mod n), with m,n > 0
    g, x, _ = extended_gcd(m, n)
    delta = b - a
    if delta % g:
        return None
    modulus = m // g * n
    k = (delta // g * x) % (n // g)
    return (a + m * k) % modulus, modulus
~~~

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


~~~python
class RollingHash:
    def __init__(self, s, base=911382323, mod=1_000_000_007):
        self.mod = mod
        self.power = [1] * (len(s) + 1)
        self.pref = [0] * (len(s) + 1)
        for i, ch in enumerate(s):
            self.power[i + 1] = self.power[i] * base % mod
            self.pref[i + 1] = (self.pref[i] * base + ord(ch)) % mod

    def get(self, left, right):
        return (self.pref[right] -
                self.pref[left] * self.power[right - left]) % self.mod
~~~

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


## 3.7. Mô hình chuỗi và xử lý cơ bản

**Dùng để giải quyết:** chuẩn hóa và phân tích văn bản, đếm ký tự, kiểm tra anagram/palindrome, subsequence, nén các đoạn ký tự liên tiếp và tìm cửa sổ thỏa điều kiện.

- **String (chuỗi):** dãy ký tự có thứ tự; Python str immutable và chỉ số theo Unicode code point.
- **Substring (xâu con):** đoạn liên tiếp.
- **Subsequence (dãy con):** giữ thứ tự, không bắt buộc liên tiếp.
- **Prefix (tiền tố), suffix (hậu tố):** đoạn bắt đầu/kết thúc tại biên chuỗi.
- **Border (viền):** vừa là prefix vừa là suffix; proper border ngắn hơn toàn chuỗi.
- **Period (chu kỳ):** p sao cho s[i] = s[i-p] với mọi i >= p.
- **Lexicographical order (thứ tự từ điển):** so sánh tại ký tự khác nhau đầu tiên.

~~~python
from collections import Counter

def are_anagrams(a, b):
    return Counter(a) == Counter(b)

def is_palindrome(s):
    return s == s[::-1]

def is_subsequence(pattern, text):
    j = 0
    for ch in text:
        if j < len(pattern) and pattern[j] == ch:
            j += 1
    return j == len(pattern)

def run_length_encode(s):
    out = []
    for ch in s:
        if out and out[-1][0] == ch:
            out[-1] = (ch, out[-1][1] + 1)
        else:
            out.append((ch, 1))
    return out

def minimum_window(s, required):
    if not required:
        return ""
    need = Counter(required)
    missing, left, best = sum(need.values()), 0, None
    for right, ch in enumerate(s):
        if need[ch] > 0:
            missing -= 1
        need[ch] -= 1
        while missing == 0:
            if best is None or right + 1 - left < best[1] - best[0]:
                best = (left, right + 1)
            need[s[left]] += 1
            if need[s[left]] > 0:
                missing += 1
            left += 1
    return "" if best is None else s[best[0]:best[1]]
~~~

**Độ phức tạp:** anagram, palindrome, RLE và subsequence đều O(n) kỳ vọng/thời gian; minimum window O(n) kỳ vọng.

## 3.8. Prefix function, border, period và KMP

**Dùng để giải quyết:** tìm mọi vị trí xuất hiện của một pattern; tìm border dài nhất/tất cả border; tìm chu kỳ nhỏ nhất. KMP tận dụng prefix đã khớp để không so sánh lại từ đầu sau mismatch.

~~~python
def prefix_function(s):
    pi = [0] * len(s)
    for i in range(1, len(s)):
        j = pi[i - 1]
        while j and s[i] != s[j]:
            j = pi[j - 1]
        if s[i] == s[j]:
            j += 1
        pi[i] = j
    return pi

def kmp_search(text, pattern):
    if not pattern:
        return list(range(len(text) + 1))
    pi, result, j = prefix_function(pattern), [], 0
    for i, ch in enumerate(text):
        while j and ch != pattern[j]:
            j = pi[j - 1]
        if ch == pattern[j]:
            j += 1
        if j == len(pattern):
            result.append(i - len(pattern) + 1)
            j = pi[j - 1]
    return result

def all_borders(s):
    if not s:
        return []
    pi, result = prefix_function(s), []
    k = pi[-1]
    while k:
        result.append(k)
        k = pi[k - 1]
    return result[::-1]

def smallest_period(s):
    if not s:
        return 0
    p = len(s) - prefix_function(s)[-1]
    return p if len(s) % p == 0 else len(s)
~~~

**Độ phức tạp:** prefix function O(n), KMP O(n+m), liệt kê border O(n + số border).

## 3.9. Z-function

**Dùng để giải quyết:** tìm độ dài prefix khớp tại từng vị trí; pattern matching; đếm số lần từng prefix xuất hiện. Z[i] là độ dài prefix của chuỗi khớp với suffix bắt đầu tại i.

~~~python
def z_function(s):
    n = len(s)
    z = [0] * n
    left = right = 0
    for i in range(1, n):
        if i <= right:
            z[i] = min(right - i + 1, z[i - left])
        while i + z[i] < n and s[z[i]] == s[i + z[i]]:
            z[i] += 1
        if i + z[i] - 1 > right:
            left, right = i, i + z[i] - 1
    return z

def z_search(text, pattern):
    if not pattern:
        return list(range(len(text) + 1))
    sep = object()
    a = list(pattern) + [sep] + list(text)
    z = z_function(a)
    m = len(pattern)
    return [i - m - 1 for i in range(m + 1, len(a)) if z[i] >= m]

def prefix_occurrence_counts(s):
    z, n = z_function(s), len(s)
    count = [0] * (n + 1)
    for x in z:
        count[x] += 1
    for length in range(n - 1, 0, -1):
        count[length] += count[length + 1]
    for length in range(1, n + 1):
        count[length] += 1
    return count
~~~

**Độ phức tạp:** Z-array O(n), tìm pattern O(n+m).

## 3.10. Rolling hash, Rabin–Karp và palindrome queries

**Dùng để giải quyết:** so sánh substring nhanh, tìm pattern bằng hash, kiểm tra palindrome trên nhiều truy vấn đoạn và phát hiện substring trùng. Hash có xác suất collision; double hash giảm rủi ro nhưng không bảo đảm tuyệt đối.

~~~python
class DoubleRollingHash:
    MODS = (1_000_000_007, 1_000_000_009)
    BASE = 911_382_323

    def __init__(self, s):
        self.n = len(s)
        self.powers, self.prefix = [], []
        for mod in self.MODS:
            power, pref = [1] * (self.n + 1), [0] * (self.n + 1)
            for i, ch in enumerate(s):
                power[i + 1] = power[i] * self.BASE % mod
                pref[i + 1] = (pref[i] * self.BASE + ord(ch) + 1) % mod
            self.powers.append(power)
            self.prefix.append(pref)

    def get(self, l, r):
        return tuple((p[r] - p[l] * pw[r-l]) % mod
                     for mod, p, pw in zip(self.MODS, self.prefix, self.powers))

def rabin_karp(text, pattern):
    n, m = len(text), len(pattern)
    if m == 0:
        return list(range(n + 1))
    if m > n:
        return []
    ht, hp = DoubleRollingHash(text), DoubleRollingHash(pattern)
    target = hp.get(0, m)
    return [i for i in range(n - m + 1) if ht.get(i, i + m) == target]

def palindrome_queries(s, queries):
    fwd, rev, n = DoubleRollingHash(s), DoubleRollingHash(s[::-1]), len(s)
    return [fwd.get(l, r) == rev.get(n-r, n-l) for l, r in queries]
~~~

**Độ phức tạp:** tiền xử lý O(n), mỗi hash query O(1), Rabin–Karp O(n+m) kỳ vọng. Nếu cần chắc chắn đúng, xác minh trực tiếp các đoạn có hash bằng nhau.

## 3.11. Trie và Word Break

**Dùng để giải quyết:** từ điển tiền tố, autocomplete, tìm từ, kiểm tra prefix và phân đoạn chuỗi thành các từ hợp lệ. Trie chia sẻ các prefix chung của nhiều từ.

~~~python
class Trie:
    def __init__(self):
        self.next = [{}]
        self.terminal = [False]

    def insert(self, word):
        v = 0
        for ch in word:
            if ch not in self.next[v]:
                self.next[v][ch] = len(self.next)
                self.next.append({})
                self.terminal.append(False)
            v = self.next[v][ch]
        self.terminal[v] = True

    def search(self, word):
        v = 0
        for ch in word:
            if ch not in self.next[v]:
                return False
            v = self.next[v][ch]
        return self.terminal[v]

    def starts_with(self, prefix):
        v = 0
        for ch in prefix:
            if ch not in self.next[v]:
                return False
            v = self.next[v][ch]
        return True

def word_break(text, words):
    trie = Trie()
    for word in words:
        trie.insert(word)
    dp = [False] * (len(text) + 1)
    dp[0] = True
    for i in range(len(text)):
        if not dp[i]:
            continue
        v = 0
        for j in range(i, len(text)):
            if text[j] not in trie.next[v]:
                break
            v = trie.next[v][text[j]]
            if trie.terminal[v]:
                dp[j + 1] = True
    return dp[-1]
~~~

**Độ phức tạp:** dựng Trie O(tổng độ dài từ); lookup O(độ dài từ); Word Break O(nL), L là độ dài từ tối đa.

## 3.12. Manacher – palindrome substring

**Dùng để giải quyết:** tìm palindrome substring dài nhất, lấy bán kính palindrome lẻ/chẵn tại mọi tâm và đếm tổng số palindrome substring theo vị trí. Dùng khi cần xử lý toàn bộ tâm trong O(n), thay vì mở rộng từng tâm với O(n²).

~~~python
def manacher(s):
    n = len(s)
    odd = [0] * n
    l, r = 0, -1
    for i in range(n):
        k = 1 if i > r else min(odd[l + r - i], r - i + 1)
        while i-k >= 0 and i+k < n and s[i-k] == s[i+k]:
            k += 1
        odd[i] = k
        if i+k-1 > r:
            l, r = i-k+1, i+k-1
    even = [0] * n
    l, r = 0, -1
    for i in range(n):
        k = 0 if i > r else min(even[l + r - i + 1], r-i+1)
        while i-k-1 >= 0 and i+k < n and s[i-k-1] == s[i+k]:
            k += 1
        even[i] = k
        if i+k-1 > r:
            l, r = i-k, i+k-1
    return odd, even

def longest_palindromic_substring(s):
    if not s:
        return ""
    odd, even = manacher(s)
    best_l, best_len = 0, 1
    for i, k in enumerate(odd):
        if 2*k-1 > best_len:
            best_l, best_len = i-k+1, 2*k-1
    for i, k in enumerate(even):
        if 2*k > best_len:
            best_l, best_len = i-k, 2*k
    return s[best_l:best_l+best_len]
~~~

**Độ phức tạp:** O(n) thời gian và O(n) bộ nhớ; số palindrome substring theo vị trí bằng sum(odd) + sum(even).

## 3.13. Suffix Array và LCP (Kasai)

**Dùng để giải quyết:** sắp xếp suffix theo thứ tự từ điển; tìm substring lặp dài nhất; đếm substring phân biệt; làm nền cho truy vấn LCP và thứ tự substring. Suffix Array + LCP là lựa chọn phù hợp khi bài toán phụ thuộc thứ tự suffix.

~~~python
def suffix_array(s):
    n = len(s)
    if not n:
        return []
    sa, rank, k = list(range(n)), [ord(ch) for ch in s], 1
    while k < n:
        sa.sort(key=lambda i: (rank[i], rank[i+k] if i+k < n else -1))
        nr = [0] * n
        for j in range(1, n):
            a, b = sa[j-1], sa[j]
            x = (rank[a], rank[a+k] if a+k < n else -1)
            y = (rank[b], rank[b+k] if b+k < n else -1)
            nr[b] = nr[a] + (x != y)
        rank = nr
        if rank[sa[-1]] == n-1:
            break
        k *= 2
    return sa

def kasai_lcp(s, sa):
    n = len(s)
    rank = [0] * n
    for i, p in enumerate(sa):
        rank[p] = i
    lcp, k = [0] * n, 0
    for i in range(n):
        r = rank[i]
        if r == 0:
            continue
        j = sa[r-1]
        while i+k < n and j+k < n and s[i+k] == s[j+k]:
            k += 1
        lcp[r] = k
        if k:
            k -= 1
    return lcp

def count_distinct_substrings(s):
    sa = suffix_array(s)
    lcp = kasai_lcp(s, sa)
    return len(s) * (len(s)+1) // 2 - sum(lcp)

def longest_repeated_substring(s):
    sa = suffix_array(s)
    lcp = kasai_lcp(s, sa)
    if not lcp or max(lcp) == 0:
        return ""
    i = max(range(len(lcp)), key=lcp.__getitem__)
    return s[sa[i]:sa[i]+lcp[i]]
~~~

**Độ phức tạp:** code dựng suffix array bằng sort O(n log² n); Kasai O(n); các hàm trên O(n log² n). Có thể dùng counting-sort doubling/SA-IS để đạt O(n log n) hoặc O(n).

## 3.14. Suffix Automaton (SAM)

**Dùng để giải quyết:** kiểm tra substring, đếm substring phân biệt và tìm longest common substring giữa hai chuỗi. SAM biểu diễn tập substring bằng O(n) states.

~~~python
class SuffixAutomaton:
    def __init__(self, s=""):
        self.next, self.link, self.length = [{}], [-1], [0]
        self.last = 0
        for ch in s:
            self.extend(ch)

    def extend(self, ch):
        cur = len(self.next)
        self.next.append({})
        self.length.append(self.length[self.last] + 1)
        self.link.append(0)
        p = self.last
        while p != -1 and ch not in self.next[p]:
            self.next[p][ch] = cur
            p = self.link[p]
        if p == -1:
            self.link[cur] = 0
        else:
            q = self.next[p][ch]
            if self.length[p] + 1 == self.length[q]:
                self.link[cur] = q
            else:
                clone = len(self.next)
                self.next.append(self.next[q].copy())
                self.length.append(self.length[p] + 1)
                self.link.append(self.link[q])
                while p != -1 and self.next[p].get(ch) == q:
                    self.next[p][ch] = clone
                    p = self.link[p]
                self.link[q] = self.link[cur] = clone
        self.last = cur

    def contains(self, pattern):
        v = 0
        for ch in pattern:
            if ch not in self.next[v]:
                return False
            v = self.next[v][ch]
        return True

    def count_distinct_substrings(self):
        return sum(self.length[v] - self.length[self.link[v]]
                   for v in range(1, len(self.next)))

def longest_common_substring(a, b):
    sam = SuffixAutomaton(a)
    v = length = best = end = 0
    for i, ch in enumerate(b):
        while v and ch not in sam.next[v]:
            v = sam.link[v]
            length = sam.length[v]
        if ch in sam.next[v]:
            v = sam.next[v][ch]
            length += 1
        else:
            v, length = 0, 0
        if length > best:
            best, end = length, i
    return b[end-best+1:end+1]
~~~

**Độ phức tạp:** O(n) states; dựng và truy vấn O(n)/O(m) kỳ vọng với dictionary transitions; distinct substrings O(n); longest common substring O(n+m) kỳ vọng.

## 3.15. Aho–Corasick – multiple pattern matching

**Dùng để giải quyết:** tìm đồng thời nhiều từ khóa trong một văn bản, đếm số lần xuất hiện của từng pattern và bài toán dictionary matching. Thuật toán kết hợp Trie với failure links tương tự KMP.

~~~python
from collections import deque

class AhoCorasick:
    def __init__(self, patterns):
        self.next, self.fail, self.out = [{}], [0], [[]]
        for pid, word in enumerate(patterns):
            v = 0
            for ch in word:
                if ch not in self.next[v]:
                    self.next[v][ch] = len(self.next)
                    self.next.append({})
                    self.fail.append(0)
                    self.out.append([])
                v = self.next[v][ch]
            self.out[v].append(pid)
        q = deque(self.next[0].values())
        while q:
            v = q.popleft()
            for ch, u in self.next[v].items():
                f = self.fail[v]
                while f and ch not in self.next[f]:
                    f = self.fail[f]
                self.fail[u] = self.next[f].get(ch, 0)
                self.out[u].extend(self.out[self.fail[u]])
                q.append(u)

    def search(self, text):
        v, matches = 0, []
        for i, ch in enumerate(text):
            while v and ch not in self.next[v]:
                v = self.fail[v]
            v = self.next[v].get(ch, 0)
            for pid in self.out[v]:
                matches.append((i, pid))
        return matches
~~~

**Độ phức tạp:** dựng O(tổng độ dài pattern) kỳ vọng; quét O(text length + số match) kỳ vọng. Kết quả là (end_index, pattern_id).

## 3.16. Palindromic Tree (Eertree)

**Dùng để giải quyết:** đếm palindrome substring phân biệt và duy trì các palindrome mới khi nối thêm ký tự. Khác Manacher (lưu bán kính tại các tâm), Eertree tạo một node cho mỗi palindrome khác nhau.

~~~python
class Eertree:
    def __init__(self):
        self.s = []
        self.next = [{}, {}]
        self.length = [-1, 0]
        self.link = [0, 0]
        self.last = 1

    def add(self, ch):
        pos = len(self.s)
        self.s.append(ch)
        cur = self.last
        while pos-1-self.length[cur] < 0 or self.s[pos-1-self.length[cur]] != ch:
            cur = self.link[cur]
        if ch in self.next[cur]:
            self.last = self.next[cur][ch]
            return self.last, False
        node = len(self.next)
        self.next.append({})
        self.length.append(self.length[cur] + 2)
        self.link.append(1)
        self.next[cur][ch] = node
        if self.length[node] > 1:
            p = self.link[cur]
            while pos-1-self.length[p] < 0 or self.s[pos-1-self.length[p]] != ch:
                p = self.link[p]
            self.link[node] = self.next[p][ch]
        self.last = node
        return node, True

def distinct_palindrome_count(s):
    tree = Eertree()
    for ch in s:
        tree.add(ch)
    return len(tree.next) - 2
~~~

**Độ phức tạp:** O(n) kỳ vọng với dictionary transitions; số palindrome substring phân biệt không vượt quá n.

## 3.17. Minimal Rotation và Lyndon factorization

**Dùng để giải quyết:** tìm phép xoay vòng nhỏ nhất theo thứ tự từ điển, chuẩn hóa chuỗi vòng và phân rã chuỗi thành Lyndon words. Gặp trong bài toán chuỗi tuần hoàn và cấu trúc từ.

~~~python
def minimal_rotation(s):
    n = len(s)
    if not n:
        return ""
    t, i, j, k = s + s, 0, 1, 0
    while i < n and j < n and k < n:
        a, b = t[i+k], t[j+k]
        if a == b:
            k += 1
        else:
            if a > b:
                i = i+k+1
                if i <= j:
                    i = j+1
            else:
                j = j+k+1
                if j <= i:
                    j = i+1
            k = 0
    start = min(i, j)
    return t[start:start+n]

def lyndon_factorization(s):
    n, i, factors = len(s), 0, []
    while i < n:
        j, k = i+1, i
        while j < n and s[k] <= s[j]:
            k = i if s[k] < s[j] else k+1
            j += 1
        length = j-k
        while i <= k:
            factors.append(s[i:i+length])
            i += length
    return factors
~~~

**Độ phức tạp:** cả hai O(n); các Lyndon factors ghép lại đúng chuỗi ban đầu.

## 3.18. Dynamic Programming trên chuỗi

**Dùng để giải quyết:** tìm longest common subsequence (LCS), số phép chèn/xóa/thay thế tối thiểu (Edit Distance) và đếm số cách chọn subsequence bằng chỉ số. Subsequence không yêu cầu liên tiếp, khác substring.

~~~python
def lcs_length(a, b):
    if len(b) > len(a):
        a, b = b, a
    dp = [0] * (len(b)+1)
    for x in a:
        prev = 0
        for j, y in enumerate(b, 1):
            old = dp[j]
            dp[j] = prev+1 if x == y else max(dp[j], dp[j-1])
            prev = old
    return dp[-1]

def edit_distance(a, b):
    if len(b) > len(a):
        a, b = b, a
    dp = list(range(len(b)+1))
    for i, x in enumerate(a, 1):
        cur = [i] + [0] * len(b)
        for j, y in enumerate(b, 1):
            cur[j] = min(dp[j]+1, cur[j-1]+1, dp[j-1]+(x != y))
        dp = cur
    return dp[-1]

def count_subsequence_ways(source, target, mod=None):
    dp = [0] * (len(target)+1)
    dp[0] = 1
    for ch in source:
        for j in range(len(target), 0, -1):
            if ch == target[j-1]:
                dp[j] += dp[j-1]
                if mod:
                    dp[j] %= mod
    return dp[-1]
~~~

**Độ phức tạp:** LCS/Edit Distance O(nm) thời gian, O(min(n,m)) bộ nhớ; đếm subsequence O(nm) thời gian, O(m) bộ nhớ.

## 3.19. Chọn thuật toán chuỗi theo dạng bài

| Kỹ thuật | Bài toán giải quyết | Độ phức tạp thường gặp |
|---|---|---|
| KMP / prefix function | pattern matching, border, period | O(n+m) |
| Z-function | prefix matching tại mọi vị trí | O(n+m) |
| Rolling hash / Rabin–Karp | so sánh substring, tìm đoạn trùng | O(1) mỗi hash query sau tiền xử lý; xác suất |
| Trie | từ điển, prefix, Word Break | theo tổng độ dài từ |
| Aho–Corasick | tìm nhiều pattern trong một text | O(total pattern + text + matches) |
| Manacher | longest palindromic substring | O(n) |
| Suffix Array + LCP | suffix order, repeated substring, distinct substring | O(n log² n) với code trên |
| Suffix Automaton | substring membership, distinct/common substring | O(n) kỳ vọng |
| Eertree | palindrome phân biệt | O(n) kỳ vọng |
| Duval / Lyndon | minimal rotation, Lyndon factorization | O(n) |
| LCS / Edit Distance DP | so sánh và biến đổi hai chuỗi | O(nm) |
| Suffix Tree | truy vấn substring nâng cao | O(n) dựng với Ukkonen; cài đặt phức tạp |
| BWT / FM-index | nén và tìm kiếm văn bản lớn | phụ thuộc rank structure |
| Suffix Array + Wavelet Tree | range counting/order statistics trên suffix positions | thường O(log n) mỗi truy vấn |



### Thuật ngữ thi đấu Anh–Việt

| English term thường dùng | Thuật ngữ tiếng Việt | Cách dùng trong đề thi |
|---|---|---|
| String Matching / Pattern Matching | Khớp mẫu chuỗi | Tìm vị trí pattern trong text |
| Prefix Function | Hàm tiền tố | Mảng border dài nhất của từng prefix |
| Border | Viền (tiền tố đồng thời là hậu tố) | Finding Borders |
| Period | Chu kỳ | Finding Periods / Repeating Substring |
| Z-function | Hàm Z | Độ dài prefix khớp tại từng vị trí |
| Rolling Hash / String Hashing | Băm chuỗi | So sánh substring xác suất |
| Trie | Cây tiền tố | Từ điển và prefix queries |
| Suffix Array | Mảng hậu tố | Sắp xếp suffix theo thứ tự từ điển |
| LCP Array | Mảng tiền tố chung dài nhất | LCP giữa các suffix kề |
| Suffix Automaton | Ô-tô-mát hậu tố | Substring membership / distinct substrings |
| Aho–Corasick | Thuật toán Aho–Corasick | Multiple pattern matching |
| Palindromic Tree (Eertree) | Cây palindrome | Đếm palindrome phân biệt |
| Minimal Rotation | Phép xoay vòng nhỏ nhất | Chuỗi vòng có thứ tự từ điển nhỏ nhất |
| Longest Common Subsequence (LCS) | Dãy con chung dài nhất | Hai chuỗi, không yêu cầu liên tiếp |
| Edit Distance | Khoảng cách chỉnh sửa | Chèn, xóa, thay thế ký tự |

**Quy tắc chọn:** một pattern → KMP/Z; nhiều pattern → Aho–Corasick; từ điển prefix → Trie; substring queries → hash (chấp nhận collision) hoặc suffix structures; palindrome → Manacher/Eertree; distinct substrings → Suffix Array + LCP hoặc SAM; so sánh/biến đổi hai chuỗi → DP.

---

# 4. Mảng, sắp xếp, tìm kiếm và kỹ thuật đoạn


~~~python
def suffix_array(s):
    n = len(s)
    sa = list(range(n))
    rank = [ord(ch) for ch in s]
    k = 1
    while k < n:
        sa.sort(key=lambda i: (rank[i], rank[i + k] if i + k < n else -1))
        new_rank = [0] * n
        for j in range(1, n):
            a, b = sa[j - 1], sa[j]
            prev = (rank[a], rank[a + k] if a + k < n else -1)
            cur = (rank[b], rank[b + k] if b + k < n else -1)
            new_rank[b] = new_rank[a] + (prev != cur)
        rank = new_rank
        if rank[sa[-1]] == n - 1:
            break
        k *= 2
    return sa
~~~

~~~python
def longest_palindrome_length(s):
    # Unique object sentinels avoid collisions with input characters.
    left_sentinel, separator, right_sentinel = object(), object(), object()
    t = [left_sentinel, separator]
    for ch in s:
        t.extend((ch, separator))
    t.append(right_sentinel)

    p = [0] * len(t)
    center = right = best = 0
    for i in range(1, len(t) - 1):
        mirror = 2 * center - i
        if i < right:
            p[i] = min(right - i, p[mirror])
        while t[i + 1 + p[i]] == t[i - 1 - p[i]]:
            p[i] += 1
        if i + p[i] > right:
            center, right = i, i + p[i]
        best = max(best, p[i])
    return best
~~~

~~~python
def count_distinct_substrings(s):
    transitions = [{}]
    link = [-1]
    length = [0]
    last = 0

    for ch in s:
        cur = len(transitions)
        transitions.append({})
        length.append(length[last] + 1)
        link.append(0)
        p = last
        while p != -1 and ch not in transitions[p]:
            transitions[p][ch] = cur
            p = link[p]
        if p == -1:
            link[cur] = 0
        else:
            q = transitions[p][ch]
            if length[p] + 1 == length[q]:
                link[cur] = q
            else:
                clone = len(transitions)
                transitions.append(transitions[q].copy())
                length.append(length[p] + 1)
                link.append(link[q])
                while p != -1 and transitions[p].get(ch) == q:
                    transitions[p][ch] = clone
                    p = link[p]
                link[q] = link[cur] = clone
        last = cur

    return sum(length[v] - length[link[v]]
               for v in range(1, len(length)))
~~~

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


~~~python
def two_sum_sorted(a, target):
    left, right = 0, len(a) - 1
    while left < right:
        total = a[left] + a[right]
        if total == target:
            return left, right
        if total < target:
            left += 1
        else:
            right -= 1
    return None


def longest_window_sum_at_most_k(a, k):
    left = total = best = 0
    for right, value in enumerate(a):
        total += value
        while left <= right and total > k:
            total -= a[left]
            left += 1
        best = max(best, right - left + 1)
    return best
~~~

## 4.7. Sliding window

Dùng cho đoạn liên tiếp khi có thể mở rộng/thu hẹp cửa sổ mà vẫn duy trì điều kiện. Với tổng đoạn và số không âm, cửa sổ có tính đơn điệu. Với số âm, thường phải chuyển sang prefix sum + hashmap/monotonic deque.


~~~python
from collections import deque


def sliding_window_minimum(a, k):
    if not 1 <= k <= len(a):
        raise ValueError("k must be between 1 and len(a)")
    dq = deque()
    result = []
    for i, value in enumerate(a):
        while dq and dq[0] <= i - k:
            dq.popleft()
        while dq and a[dq[-1]] >= value:
            dq.pop()
        dq.append(i)
        if i >= k - 1:
            result.append(a[dq[0]])
    return result
~~~

## 4.8. Meet in the middle

Khi `N` khoảng 40, chia mảng thành hai nửa, liệt kê tổng subset từng nửa (`2^(N/2)`), rồi kết hợp bằng binary search hoặc two pointers. Đây là cầu nối giữa brute force `2^N` và DP theo tổng.


~~~python
from bisect import bisect_left


def subset_sums(values):
    sums = [0]
    for value in values:
        sums += [x + value for x in sums]
    return sums


def subset_sum_exists(a, target):
    mid = len(a) // 2
    left = subset_sums(a[:mid])
    right = sorted(subset_sums(a[mid:]))
    for x in left:
        pos = bisect_left(right, target - x)
        if pos < len(right) and right[pos] == target - x:
            return True
    return False
~~~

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


~~~python
def max_overlapping_intervals(intervals):
    events = []
    for start, end in intervals:
        if start > end:
            raise ValueError("start must not exceed end")
        if start == end:
            continue  # Empty half-open interval.
        events.append((start, 1))
        events.append((end, -1))
    events.sort()
    active = best = 0
    for _, delta in events:
        active += delta
        best = max(best, active)
    return best
~~~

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
        seen.add`x`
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


~~~python
import heapq

def activity_selection(intervals):
    chosen = []
    for start, end in sorted(intervals, key=lambda item: item[1]):
        if not chosen or start >= chosen[-1][1]:
            chosen.append((start, end))
    return chosen


~~~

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


~~~python
import heapq

def huffman_cost(weights):
    heap = list(weights)
    heapq.heapify(heap)
    total = 0
    while len(heap) > 1:
        a = heapq.heappop(heap)
        b = heapq.heappop(heap)
        merged = a + b
        total += merged
        heapq.heappush(heap, merged)
    return total
~~~

## 6.4. Greedy cần chứng minh

Một lựa chọn trông có vẻ tốt chưa đủ. Hãy tìm:
- exchange argument;
- cut property;
- matroid structure;
- invariant đảm bảo lựa chọn cục bộ có thể mở rộng thành nghiệm tối ưu.

---

# 7. Binary search nâng cao và parametric search


**Dùng để giải quyết:** bài toán tối ưu có thể xây dựng nghiệm bằng các quyết định cục bộ, như chọn lịch không giao nhau, dựng MST hoặc mã hóa Huffman. Chỉ dùng greedy sau khi chứng minh được exchange argument, cut property hoặc cấu trúc matroid; xem code ở mục 6.1 và 11.12.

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


~~~python
def first_true(lo, hi, feasible):
    if not feasible(hi):
        raise ValueError("No feasible answer in the search interval")
    while lo < hi:
        mid = (lo + hi) // 2
        if feasible(mid):
            hi = mid
        else:
            lo = mid + 1
    return lo


def sqrt_binary_search(target, iterations=100):
    if target < 0:
        raise ValueError("target must be non-negative")
    lo, hi = 0.0, max(1.0, target)
    for _ in range(iterations):
        mid = (lo + hi) / 2
        if mid * mid >= target:
            hi = mid
        else:
            lo = mid
    return hi
~~~

## 7.4. Tìm kiếm trên số thực

Dừng sau số vòng cố định hoặc khi `hi - lo <= eps`. Cẩn thận sai số và điều kiện biên.

---

# 8. Dynamic Programming — quy hoạch động


~~~python
def sqrt_binary_search(target, iterations=100):
    if target < 0:
        raise ValueError("target must be non-negative")
    lo, hi = 0.0, max(1.0, target)
    for _ in range(iterations):
        mid = (lo + hi) / 2
        if mid * mid >= target:
            hi = mid
        else:
            lo = mid
    return hi
~~~

## 8.1. Thiết kế trạng thái

Một trạng thái phải trả lời một câu hỏi chính xác. Ví dụ `dp[i]` có thể là đáp án tối ưu trên prefix kết thúc ở i, nhưng phải định nghĩa rõ.


~~~python
# dp[s] is the minimum number of coins needed to make sum s.
def min_coins(coins, target):
    inf = target + 1
    dp = [inf] * (target + 1)
    dp[0] = 0
    for total in range(1, target + 1):
        for coin in coins:
            if coin <= total:
                dp[total] = min(dp[total], dp[total - coin] + 1)
    return -1 if dp[target] == inf else dp[target]
~~~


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
        tails.append`x`
    else:
        tails[i] = x
```

`O(n log n)`, trả độ dài. Muốn khôi phục dãy cần lưu predecessor và chỉ số.

## 8.5. Longest Common Subsequence

DP chuẩn `O(nm)` thời gian. Nếu chuỗi lớn, xem xét bitset optimization, Hunt–Szymanski khi số cặp ký tự khớp ít, hoặc thuật toán chuyên biệt.


~~~python
def lcs_length(a, b):
    if len(b) > len(a):
        a, b = b, a
    dp = [0] * (len(b) + 1)
    for x in a:
        previous = 0
        for j, y in enumerate(b, 1):
            old = dp[j]
            dp[j] = previous + 1 if x == y else max(dp[j], dp[j - 1])
            previous = old
    return dp[-1]


~~~

## 8.6. Edit distance

DP `O(nm)`; có thể giảm bộ nhớ xuống `O(min(n,m))` nếu chỉ cần giá trị, không cần khôi phục thao tác.


~~~python
def edit_distance(a, b):
    if len(b) > len(a):
        a, b = b, a
    dp = list(range(len(b) + 1))
    for i, x in enumerate(a, 1):
        cur = [i] + [0] * len(b)
        for j, y in enumerate(b, 1):
            cost = 0 if x == y else 1
            cur[j] = min(dp[j] + 1, cur[j - 1] + 1, dp[j - 1] + cost)
        dp = cur
    return dp[-1]
~~~

## 8.7. Interval DP

Trạng thái thường là `dp[l][r]`, xét điểm chia k. Ví dụ matrix chain multiplication, merge stones, palindrome partitioning.


~~~python
def matrix_chain_min_cost(p):
    n = len(p) - 1
    if n <= 1:
        return 0
    inf = float("inf")
    dp = [[0] * n for _ in range(n)]
    for length in range(2, n + 1):
        for left in range(n - length + 1):
            right = left + length - 1
            dp[left][right] = inf
            for mid in range(left, right):
                cost = (dp[left][mid] + dp[mid + 1][right]
                        + p[left] * p[mid + 1] * p[right + 1])
                dp[left][right] = min(dp[left][right], cost)
    return dp[0][n - 1]
~~~

## 8.8. Tree DP

DP trên cây theo thứ tự hậu duyệt. Mỗi node kết hợp thông tin từ các con. Cần phân biệt rooted tree và rerooting.


~~~python
def tree_max_independent_set(weights, graph, root=0):
    n = len(weights)
    parent = [-1] * n
    order = [root]
    parent[root] = root
    for v in order:
        for to in graph[v]:
            if to != parent[v]:
                parent[to] = v
                order.append(to)

    take = [0] * n
    skip = [0] * n
    for v in reversed(order):
        take[v] = weights[v]
        for to in graph[v]:
            if parent[to] == v:
                take[v] += skip[to]
                skip[v] += max(take[to], skip[to])
    return max(take[root], skip[root])
~~~

## 8.9. Bitmask DP

`dp[mask]` hoặc `dp[mask][last]`; thường dùng cho TSP, assignment, subset partition khi `N` nhỏ.


~~~python
def assignment_min_cost(cost):
    n = len(cost)
    dp = [float("inf")] * (1 << n)
    dp[0] = 0
    for mask in range(1 << n):
        worker = mask.bit_count()
        if worker == n:
            continue
        for job in range(n):
            if not (mask >> job) & 1:
                nxt = mask | (1 << job)
                dp[nxt] = min(dp[nxt], dp[mask] + cost[worker][job])
    return dp[-1]
~~~

## 8.10. Digit DP

Đếm số trong đoạn `[0, X]` thỏa điều kiện chữ số. Trạng thái thường gồm vị trí, tight, started và trạng thái phụ như tổng chữ số/số lần xuất hiện.


~~~python
from functools import lru_cache


def count_no_consecutive_ones`x`:
    if x < 0:
        return 0
    bits = bin`x`[2:]

    @lru_cache(None)
    def dp(pos, tight, previous_one):
        if pos == len(bits):
            return 1
        limit = int(bits[pos]) if tight else 1
        total = 0
        for bit in range(limit + 1):
            if previous_one and bit:
                continue
            total += dp(pos + 1, tight and bit == limit, bit == 1)
        return total

    return dp(0, True, False)
~~~

## 8.11. DP tối ưu hóa

| Kỹ thuật | Điều kiện/cấu trúc thường gặp | Dùng để giải quyết bài toán gì? |
|---|---|---|
| Divide and Conquer DP optimization | Vị trí tối ưu của các trạng thái tăng đơn điệu theo chỉ số; thường có dạng chuyển \(dp[i][j] = \min_{k < j}(dp[i-1][k] + C(k,j))\). | DP chia dãy thành `K` nhóm/đoạn liên tiếp để tối thiểu hóa tổng chi phí, khi điểm chia tối ưu có tính đơn điệu. |
| Knuth optimization | DP đoạn với \(opt[l][r-1] \le opt[l][r] \le opt[l+1][r]\), thường đi cùng quadrangle inequality. | Bài toán gộp các đoạn hoặc vật thể theo thứ tự, như optimal merge của các đoạn kề nhau hay tối ưu chi phí ghép đoạn/đặt ngoặc khi thỏa điều kiện Knuth. |
| Convex Hull Trick | Chuyển trạng thái thành truy vấn min/max của hàm tuyến tính `mx+b`. | DP dạng \(dp[i] = \min_j(m_jx_i+b_j)\): mỗi trạng thái trước tạo một đường thẳng, trạng thái hiện tại hỏi đường cho giá trị nhỏ/lớn nhất tại `x_i`. |
| Li Chao Tree | Thêm đường thẳng và truy vấn min/max tại `x`; hệ số góc và thứ tự truy vấn không cần đơn điệu. | Bài toán DP đường thẳng như CHT nhưng đường được thêm và điểm truy vấn xuất hiện theo thứ tự bất kỳ trong một miền `x` xác định. |
| Monotone queue optimization | Ứng viên có thể bị loại bỏ vĩnh viễn nhờ tính đơn điệu; thường là min/max trên cửa sổ chỉ số trượt. | DP dạng \(dp[i] = a[i] + \min_{j \in [i-W,i)}dp[j]\) hoặc max tương ứng, khi mỗi ứng viên chỉ vào và rời cửa sổ một lần. |
| SMAWK | Ma trận totally monotone; cần tìm cực tiểu/cực đại của từng hàng hoặc cột. | Tìm điểm chia tốt nhất cho nhiều trạng thái DP khi ma trận chi phí chuyển trạng thái totally monotone, tránh duyệt mọi ô của ma trận. |
| Bitset DP | Tập trạng thái/khả năng đạt được mã hóa bằng bit; shift và OR xử lý nhiều trạng thái song song. | Subset sum, boolean knapsack, truy vấn tổng có thể đạt, reachability trên miền nhỏ và DP tập hợp khi miền trạng thái đủ nhỏ để biểu diễn bằng bitset. |

Không áp dụng tối ưu DP chỉ vì công thức trông giống. Phải xác minh điều kiện toán học.

---


~~~python
# D&C DP: prev[k] + cost(k, j), assuming optimal split points are monotone.
def compute_layer_dnc(prev, n, cost, inf=float("inf")):
    cur = [inf] * (n + 1)
    def solve(left, right, opt_left, opt_right):
        if left > right:
            return
        mid = (left + right) // 2
        best, best_k = inf, -1
        for k in range(opt_left, min(mid - 1, opt_right) + 1):
            value = prev[k] + cost(k, mid)
            if value < best:
                best, best_k = value, k
        cur[mid] = best
        if best_k != -1:
            solve(left, mid - 1, opt_left, best_k)
            solve(mid + 1, right, best_k, opt_right)
    solve(1, n, 0, n - 1)
    return cur


# Knuth optimization: minimum cost to merge adjacent non-negative weights.
def knuth_optimal_merge(weights):
    n = len(weights)
    if n <= 1:
        return 0
    pref = [0]
    for w in weights:
        pref.append(pref[-1] + w)
    dp = [[0] * n for _ in range(n)]
    opt = [[0] * n for _ in range(n)]
    for i in range(n):
        opt[i][i] = i
    for length in range(2, n + 1):
        for l in range(n - length + 1):
            r = l + length - 1
            lo, hi = opt[l][r - 1], min(r - 1, opt[l + 1][r])
            total = pref[r + 1] - pref[l]
            best, best_k = float("inf"), lo
            for k in range(lo, hi + 1):
                v = dp[l][k] + dp[k + 1][r] + total
                if v < best:
                    best, best_k = v, k
            dp[l][r], opt[l][r] = best, best_k
    return dp[0][n - 1]


# Monotone CHT for min queries: add slopes decreasing, query x increasing.
from collections import deque
class MonotoneMinHull:
    def __init__(self):
        self.lines = deque()
    @staticmethod
    def val(line, x):
        return line[0] * x + line[1]
    def add(self, m, b):
        if self.lines and self.lines[-1][0] == m:
            if self.lines[-1][1] <= b:
                return
            self.lines.pop()
        while len(self.lines) >= 2:
            m1, b1 = self.lines[-2]
            m2, b2 = self.lines[-1]
            if (b2 - b1) * (m2 - m) >= (b - b2) * (m1 - m2):
                self.lines.pop()
            else:
                break
        self.lines.append((m, b))
    def query(self, x):
        if not self.lines:
            raise ValueError("empty hull")
        while len(self.lines) > 1 and self.val(self.lines[1], x) <= self.val(self.lines[0], x):
            self.lines.popleft()
        return self.val(self.lines[0], x)


# Li Chao tree: arbitrary line insertion and query order on declared x values.
class LiChaoMin:
    def __init__(self, xs):
        self.xs = sorted(set(xs))
        self.n = len(self.xs)
        self.tree = [None] * max(1, 4 * self.n)
    def value(self, line, i):
        return line[0] * self.xs[i] + line[1]
    def add_line(self, m, b):
        if self.n:
            self._add((m, b), 1, 0, self.n - 1)
    def _add(self, line, node, l, r):
        if self.tree[node] is None:
            self.tree[node] = line
            return
        mid = (l + r) // 2
        if self.value(line, mid) < self.value(self.tree[node], mid):
            self.tree[node], line = line, self.tree[node]
        if l == r:
            return
        if self.value(line, l) < self.value(self.tree[node], l):
            self._add(line, node * 2, l, mid)
        elif self.value(line, r) < self.value(self.tree[node], r):
            self._add(line, node * 2 + 1, mid + 1, r)
    def query(self, x):
        from bisect import bisect_left
        i = bisect_left(self.xs, x)
        if i == self.n or self.xs[i] != x:
            raise ValueError("x is outside the declared coordinate set")
        node, l, r, ans = 1, 0, self.n - 1, float("inf")
        while l <= r:
            line = self.tree[node]
            if line is not None:
                ans = min(ans, self.value(line, i))
            if l == r:
                break
            mid = (l + r) // 2
            if i <= mid:
                node, r = node * 2, mid
            else:
                node, l = node * 2 + 1, mid + 1
        return ans


# Sliding-window DP: dp[i] = cost[i-1] + min(dp[j]) for i-W <= j < i.
def sliding_window_min_dp(cost, window):
    from collections import deque
    if window <= 0:
        raise ValueError("window must be positive")
    dp = [float("inf")] * (len(cost) + 1)
    dp[0] = 0
    q = deque([0])
    for i in range(1, len(dp)):
        while q and q[0] < i - window:
            q.popleft()
        dp[i] = dp[q[0]] + cost[i - 1]
        while q and dp[q[-1]] >= dp[i]:
            q.pop()
        q.append(i)
    return dp[-1]


# SMAWK row minima for a totally monotone matrix.
def smawk_row_minima(rows, cols, value):
    if not rows:
        return {}
    reduced = []
    for col in cols:
        while reduced and value(rows[len(reduced) - 1], col) < value(rows[len(reduced) - 1], reduced[-1]):
            reduced.pop()
        if len(reduced) < len(rows):
            reduced.append(col)
    ans = smawk_row_minima(rows[1::2], reduced, value)
    pos = {col: i for i, col in enumerate(reduced)}
    for i in range(0, len(rows), 2):
        row = rows[i]
        lo = 0 if i == 0 else pos[ans[rows[i - 1]]]
        hi = len(reduced) - 1 if i + 1 == len(rows) else pos[ans[rows[i + 1]]]
        best = reduced[lo]
        for j in range(lo + 1, hi + 1):
            if value(row, reduced[j]) < value(row, best):
                best = reduced[j]
        ans[row] = best
    return ans


# Bitset subset sum; values and target must be non-negative integers.
def subset_sum_bitset(values, target):
    bits = 1
    mask = (1 << (target + 1)) - 1
    for x in values:
        if x < 0:
            raise ValueError("values must be non-negative")
        bits = (bits | (bits << x)) & mask
    return bool((bits >> target) & 1)
~~~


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


~~~python
from collections import deque
import heapq

### Stack: append / pop at the end, amortized O(1).
stack = []
stack.append(10)
stack.append(20)
top = stack.pop()

### Queue: append at the right, pop from the left, O(1).
queue = deque([1, 2])
queue.append(3)
first = queue.popleft()

### Deque: efficient operations at both ends.
dq = deque([2, 3])
dq.appendleft(1)
dq.append(4)
leftmost = dq.popleft()
rightmost = dq.pop()

### Min-heap: push and pop take O(log n).
heap = [7, 2, 5]
heapq.heapify(heap)
heapq.heappush(heap, 1)
smallest = heapq.heappop(heap)
~~~

~~~python
from collections import deque


def sliding_window_minimum(a, k):
    if not 1 <= k <= len(a):
        raise ValueError("k must be between 1 and len(a)")
    dq = deque()
    result = []
    for i, value in enumerate(a):
        while dq and dq[0] <= i - k:
            dq.popleft()
        while dq and a[dq[-1]] >= value:
            dq.pop()
        dq.append(i)
        if i >= k - 1:
            result.append(a[dq[0]])
    return result
~~~

## 10.2. Heap

`heapq` là min-heap. Dùng cho Dijkstra, scheduling, k phần tử nhỏ nhất/lớn nhất, Huffman.


~~~python
from collections import deque
import heapq

# Stack: append / pop at the end, amortized O(1).
stack = []
stack.append(10)
stack.append(20)
top = stack.pop()

# Queue: append at the right, pop from the left, O(1).
queue = deque([1, 2])
queue.append(3)
first = queue.popleft()

# Deque: efficient operations at both ends.
dq = deque([2, 3])
dq.appendleft(1)
dq.append(4)
leftmost = dq.popleft()
rightmost = dq.pop()

# Min-heap: push and pop take O(log n).
heap = [7, 2, 5]
heapq.heapify(heap)
heapq.heappush(heap, 1)
smallest = heapq.heappop(heap)
~~~

## 10.3. Monotonic stack

Mỗi phần tử vào/ra stack tối đa một lần, do đó O(n). Dùng next greater/smaller, histogram lớn nhất, contribution counting.


~~~python
def next_greater_values(a):
    ans = [-1] * len(a)
    stack = []
    for i, value in enumerate(a):
        while stack and a[stack[-1]] < value:
            ans[stack.pop()] = value
        stack.append(i)
    return ans
~~~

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


~~~python
class Fenwick:
    def __init__(self, n):
        self.n = n
        self.bit = [0] * (n + 1)

    def add(self, index, delta):
        i = index + 1
        while i <= self.n:
            self.bit[i] += delta
            i += i & -i

    def prefix_sum(self, end):
        result = 0
        i = end
        while i:
            result += self.bit[i]
            i -= i & -i
        return result

    def range_sum(self, left, right):
        return self.prefix_sum(right) - self.prefix_sum(left)
~~~

## 10.6. Segment Tree

Truy vấn đoạn và cập nhật điểm trong `O(log n)`. Phép gộp phải có tính kết hợp (associative operation), ví dụ sum/min/max/gcd.


~~~python
class LazySegmentTree:
    def __init__(self, values):
        self.n = len(values)
        self.tree = [0] * max(1, 4 * self.n)
        self.lazy = [0] * max(1, 4 * self.n)
        if self.n:
            self._build(1, 0, self.n, values)

    def _build(self, v, l, r, a):
        if r - l == 1:
            self.tree[v] = a[l]
            return
        m = (l + r) // 2
        self._build(v * 2, l, m, a)
        self._build(v * 2 + 1, m, r, a)
        self.tree[v] = self.tree[v * 2] + self.tree[v * 2 + 1]

    def _apply(self, v, l, r, x):
        self.tree[v] += (r - l) * x
        self.lazy[v] += x

    def _push(self, v, l, r):
        if self.lazy[v] and r - l > 1:
            m = (l + r) // 2
            self._apply(v * 2, l, m, self.lazy[v])
            self._apply(v * 2 + 1, m, r, self.lazy[v])
            self.lazy[v] = 0

    def add(self, ql, qr, x):
        if not (0 <= ql <= qr <= self.n):
            raise IndexError("invalid range")
        if ql < qr:
            self._add(1, 0, self.n, ql, qr, x)

    def _add(self, v, l, r, ql, qr, x):
        if ql <= l and r <= qr:
            self._apply(v, l, r, x)
            return
        self._push(v, l, r)
        m = (l + r) // 2
        if ql < m:
            self._add(v * 2, l, m, ql, qr, x)
        if m < qr:
            self._add(v * 2 + 1, m, r, ql, qr, x)
        self.tree[v] = self.tree[v * 2] + self.tree[v * 2 + 1]

    def sum(self, ql, qr):
        if not (0 <= ql <= qr <= self.n):
            raise IndexError("invalid range")
        return self._sum(1, 0, self.n, ql, qr) if ql < qr else 0

    def _sum(self, v, l, r, ql, qr):
        if ql <= l and r <= qr:
            return self.tree[v]
        self._push(v, l, r)
        m = (l + r) // 2
        ans = 0
        if ql < m:
            ans += self._sum(v * 2, l, m, ql, qr)
        if m < qr:
            ans += self._sum(v * 2 + 1, m, r, ql, qr)
        return ans
~~~

## 10.7. Lazy Propagation

Khi cập nhật cả đoạn, lưu lazy tag ở node để trì hoãn đẩy xuống. Thường `O(log n)` cho range update/range query, nhưng cách ghép tag phụ thuộc phép cập nhật.


~~~python
class LazySegmentTree:
    def __init__(self, values):
        self.n = len(values)
        self.tree = [0] * max(1, 4 * self.n)
        self.lazy = [0] * max(1, 4 * self.n)
        if self.n:
            self._build(1, 0, self.n, values)

    def _build(self, v, l, r, a):
        if r - l == 1:
            self.tree[v] = a[l]
            return
        m = (l + r) // 2
        self._build(v * 2, l, m, a)
        self._build(v * 2 + 1, m, r, a)
        self.tree[v] = self.tree[v * 2] + self.tree[v * 2 + 1]

    def _apply(self, v, l, r, x):
        self.tree[v] += (r - l) * x
        self.lazy[v] += x

    def _push(self, v, l, r):
        if self.lazy[v] and r - l > 1:
            m = (l + r) // 2
            self._apply(v * 2, l, m, self.lazy[v])
            self._apply(v * 2 + 1, m, r, self.lazy[v])
            self.lazy[v] = 0

    def add(self, ql, qr, x):
        if not (0 <= ql <= qr <= self.n):
            raise IndexError("invalid range")
        if ql < qr:
            self._add(1, 0, self.n, ql, qr, x)

    def _add(self, v, l, r, ql, qr, x):
        if ql <= l and r <= qr:
            self._apply(v, l, r, x)
            return
        self._push(v, l, r)
        m = (l + r) // 2
        if ql < m:
            self._add(v * 2, l, m, ql, qr, x)
        if m < qr:
            self._add(v * 2 + 1, m, r, ql, qr, x)
        self.tree[v] = self.tree[v * 2] + self.tree[v * 2 + 1]

    def sum(self, ql, qr):
        if not (0 <= ql <= qr <= self.n):
            raise IndexError("invalid range")
        return self._sum(1, 0, self.n, ql, qr) if ql < qr else 0

    def _sum(self, v, l, r, ql, qr):
        if ql <= l and r <= qr:
            return self.tree[v]
        self._push(v, l, r)
        m = (l + r) // 2
        ans = 0
        if ql < m:
            ans += self._sum(v * 2, l, m, ql, qr)
        if m < qr:
            ans += self._sum(v * 2 + 1, m, r, ql, qr)
        return ans
~~~

## 10.8. Sparse Table

Cho mảng tĩnh, không cập nhật. Min/max/GCD trên đoạn trong O(1) sau tiền xử lý O(n log n) nhờ idempotent operation. Sum không dùng công thức O(1) kiểu overlapping sparse table vì phép cộng không idempotent.


~~~python
class SparseTableMin:
    def __init__(self, a):
        if not a:
            raise ValueError("array must not be empty")
        n = len(a)
        self.logs = [0] * (n + 1)
        for i in range(2, n + 1):
            self.logs[i] = self.logs[i // 2] + 1
        self.st = [a[:]]
        k = 1
        while (1 << k) <= n:
            prev = self.st[-1]
            span = 1 << (k - 1)
            self.st.append([
                min(prev[i], prev[i + span])
                for i in range(n - (1 << k) + 1)
            ])
            k += 1

    def query(self, left, right):
        if not (0 <= left < right <= len(self.st[0])):
            raise IndexError("invalid or empty range")
        k = self.logs[right - left]
        return min(self.st[k][left],
                   self.st[k][right - (1 << k)])
~~~

## 10.9. Sqrt decomposition

Chia mảng thành block kích thước xấp xỉ √n. Dễ cài, hữu ích khi segment tree quá phức tạp hoặc truy vấn/cập nhật có dạng phù hợp.


~~~python
from math import isqrt


class SqrtRangeSum:
    def __init__(self, a):
        self.a = list(a)
        self.block = max(1, isqrt(len(a)) + 1)
        self.sums = [0] * ((len(a) + self.block - 1) // self.block)
        for i, x in enumerate(a):
            self.sums[i // self.block] += x

    def add(self, i, delta):
        self.a[i] += delta
        self.sums[i // self.block] += delta

    def query(self, left, right):
        result = 0
        while left < right and left % self.block:
            result += self.a[left]
            left += 1
        while left + self.block <= right:
            result += self.sums[left // self.block]
            left += self.block
        while left < right:
            result += self.a[left]
            left += 1
        return result
~~~

## 10.10. Ordered set / order statistics

Python không có balanced tree ordered set tích hợp. Có thể dùng:
- coordinate compression + Fenwick/segment tree;
- `sortedcontainers` nếu môi trường cho phép thư viện ngoài;
- treap tự cài;
- balanced BST trong C++ khi đề ICPC cho phép C++.

---

# 11. Đồ thị


~~~python
from bisect import bisect_left


class OrderStatisticMultiset:
    def __init__(self, possible_values):
        self.values = sorted(set(possible_values))
        self.bit = Fenwick(len(self.values))
        self.size = 0

    def add(self, value, delta=1):
        i = bisect_left(self.values, value)
        if i == len(self.values) or self.values[i] != value:
            raise ValueError("value was not included in compression")
        current = self.bit.range_sum(i, i + 1)
        if current + delta < 0:
            raise ValueError("cannot remove a missing element")
        self.bit.add(i, delta)
        self.size += delta

    def kth(self, k):
        # 0-based order statistic
        if not 0 <= k < self.size:
            raise IndexError("k is outside the multiset")
        idx = 0
        step = 1 << (len(self.values).bit_length() - 1)
        while step:
            nxt = idx + step
            if nxt <= len(self.values) and self.bit.bit[nxt] <= k:
                idx = nxt
                k -= self.bit.bit[nxt]
            step >>= 1
        return self.values[idx]
~~~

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


~~~python
from collections import deque

def zero_one_bfs(graph, source):
    inf = 10**30
    dist = [inf] * len(graph)
    dist[source] = 0
    dq = deque([source])
    while dq:
        v = dq.popleft()
        for to, w in graph[v]:
            if w not in (0, 1):
                raise ValueError("edge weights must be 0 or 1")
            nd = dist[v] + w
            if nd < dist[to]:
                dist[to] = nd
                (dq.appendleft if w == 0 else dq.append)(to)
    return dist


~~~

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


~~~python
from collections import deque

def bellman_ford(n, edges, source):
    inf = float("inf")
    dist = [inf] * n
    dist[source] = 0
    for _ in range(n - 1):
        changed = False
        for u, v, w in edges:
            if dist[u] != inf and dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                changed = True
        if not changed:
            break
    for u, v, w in edges:
        if dist[u] != inf and dist[u] + w < dist[v]:
            raise ValueError("reachable negative cycle")
    return dist


~~~

## 11.7. Floyd–Warshall

All-pairs shortest paths, `O(V^3)` và `O(V^2)` bộ nhớ. Phù hợp n nhỏ.


~~~python
from collections import deque

def floyd_warshall(dist):
    d = [row[:] for row in dist]
    n = len(d)
    for k in range(n):
        for i in range(n):
            if d[i][k] == float("inf"):
                continue
            for j in range(n):
                d[i][j] = min(d[i][j], d[i][k] + d[k][j])
    return d
~~~

## 11.8. DAG shortest/longest path

Topological sort rồi relax cạnh theo thứ tự topo: `O(V+E)`, có thể xử lý trọng số âm vì không có chu trình.


~~~python
from collections import deque

def dag_shortest_paths(graph, source):
    dist = [float("inf")] * len(graph)
    dist[source] = 0
    for u in topological_order(graph):
        if dist[u] != float("inf"):
            for v, w in graph[u]:
                dist[v] = min(dist[v], dist[u] + w)
    return dist
~~~

## 11.9. Topological sorting

Kahn (indegree queue) hoặc DFS. Nếu số node trong order < V thì có chu trình.


~~~python
from collections import deque

def topological_order(graph):
    n = len(graph)
    indeg = [0] * n
    for u in range(n):
        for v, _ in graph[u]:
            indeg[v] += 1
    q = deque(v for v in range(n) if indeg[v] == 0)
    order = []
    while q:
        u = q.popleft()
        order.append(u)
        for v, _ in graph[u]:
            indeg[v] -= 1
            if indeg[v] == 0:
                q.append(v)
    if len(order) != n:
        raise ValueError("directed cycle")
    return order


~~~

## 11.10. SCC — strongly connected components

- Kosaraju: hai DFS, `O(V+E)`.
- Tarjan: một DFS với discovery/low-link, `O(V+E)`.


~~~python
def kosaraju_scc(graph):
    n = len(graph)
    rev = [[] for _ in range(n)]
    for u in range(n):
        for v in graph[u]:
            rev[v].append(u)

    seen = [False] * n
    order = []
    for start in range(n):
        if seen[start]:
            continue
        seen[start] = True
        stack = [(start, 0)]
        while stack:
            v, i = stack[-1]
            if i < len(graph[v]):
                to = graph[v][i]
                stack[-1] = (v, i + 1)
                if not seen[to]:
                    seen[to] = True
                    stack.append((to, 0))
            else:
                order.append(v)
                stack.pop()

    comp = [-1] * n
    cid = 0
    for start in reversed(order):
        if comp[start] != -1:
            continue
        comp[start] = cid
        stack = [start]
        while stack:
            v = stack.pop()
            for to in rev[v]:
                if comp[to] == -1:
                    comp[to] = cid
                    stack.append(to)
        cid += 1
    return comp, cid
~~~

## 11.11. Bridges và articulation points

Dựa trên DFS discovery time và low-link. Dùng để tìm cạnh/cầu và đỉnh khớp trong đồ thị vô hướng.


~~~python
def bridges_and_articulation_points(n, edges):
    graph = [[] for _ in range(n)]
    for eid, (u, v) in enumerate(edges):
        graph[u].append((v, eid))
        graph[v].append((u, eid))

    tin = [-1] * n
    low = [0] * n
    parent = [-1] * n
    parent_edge = [-1] * n
    children = [0] * n
    articulation = [False] * n
    bridges = []
    timer = 0

    for root in range(n):
        if tin[root] != -1:
            continue
        tin[root] = low[root] = timer
        timer += 1
        stack = [(root, 0)]
        while stack:
            v, i = stack[-1]
            if i < len(graph[v]):
                to, eid = graph[v][i]
                stack[-1] = (v, i + 1)
                if eid == parent_edge[v]:
                    continue
                if tin[to] == -1:
                    parent[to] = v
                    parent_edge[to] = eid
                    children[v] += 1
                    tin[to] = low[to] = timer
                    timer += 1
                    stack.append((to, 0))
                else:
                    low[v] = min(low[v], tin[to])
            else:
                stack.pop()
                p = parent[v]
                if p != -1:
                    low[p] = min(low[p], low[v])
                    if low[v] > tin[p]:
                        bridges.append(parent_edge[v])
                    if parent[p] != -1 and low[v] >= tin[p]:
                        articulation[p] = True
                elif children[v] > 1:
                    articulation[v] = True
    return bridges, [v for v in range(n) if articulation[v]]
~~~

## 11.12. MST

- Kruskal: sort edges + DSU, `O(E log E)`.
- Prim: heap, thường `O(E log V)` với adjacency list.
- Chọn theo biểu diễn và mật độ đồ thị.


~~~python
class DSU:
    def __init__(self, n):
        self.parent = list(range(n))
        self.size = [1] * n

    def find(self, x):
        while self.parent[x] != x:
            self.parent[x] = self.parent[self.parent[x]]
            x = self.parent[x]
        return x

    def union(self, a, b):
        a, b = self.find(a), self.find(b)
        if a == b:
            return False
        if self.size[a] < self.size[b]:
            a, b = b, a
        self.parent[b] = a
        self.size[a] += self.size[b]
        return True


def kruskal(n, edges):
    dsu = DSU(n)
    total = used = 0
    for u, v, w in sorted(edges, key=lambda e: e[2]):
        if dsu.union(u, v):
            total += w
            used += 1
    return total if used == n - 1 else None
~~~

## 11.13. Maximum flow / minimum cut

- Edmonds–Karp: `O(VE^2)`, dễ hiểu.
- Dinic: thường hiệu quả hơn, worst-case tổng quát `O(V^2E)`, tốt trên nhiều cấu trúc thực tế.
- Push–Relabel: mạnh trong nhiều bài flow.
- Min-cost max-flow: successive shortest augmenting path + potentials; cần xử lý cạnh âm đúng cách.


~~~python
from collections import deque
import sys

sys.setrecursionlimit(1_000_000)  # DFS in a residual network may be deep.


class Dinic:
    def __init__(self, n):
        self.n = n
        self.g = [[] for _ in range(n)]

    def add_edge(self, u, v, cap):
        fwd = [v, cap, None]
        rev = [u, 0, fwd]
        fwd[2] = rev
        self.g[u].append(fwd)
        self.g[v].append(rev)

    def max_flow(self, source, sink):
        flow = 0
        while True:
            level = [-1] * self.n
            level[source] = 0
            q = deque([source])
            while q:
                v = q.popleft()
                for to, cap, rev in self.g[v]:
                    if cap > 0 and level[to] < 0:
                        level[to] = level[v] + 1
                        q.append(to)
            if level[sink] < 0:
                return flow
            ptr = [0] * self.n

            def dfs(v, pushed):
                if v == sink:
                    return pushed
                while ptr[v] < len(self.g[v]):
                    edge = self.g[v][ptr[v]]
                    to, cap, rev = edge
                    if cap > 0 and level[to] == level[v] + 1:
                        sent = dfs(to, min(pushed, cap))
                        if sent:
                            edge[1] -= sent
                            rev[1] += sent
                            return sent
                    ptr[v] += 1
                return 0

            while True:
                sent = dfs(source, 10**30)
                if not sent:
                    break
                flow += sent
~~~

## 11.14. Matching

- Bipartite matching: Kuhn O(VE) cho bài vừa; Hopcroft–Karp O(E√V).
- Hungarian algorithm: assignment problem, O(n³).
- Flow reduction: matching có capacity/constraint phức tạp.


~~~python
import sys
from collections import deque

sys.setrecursionlimit(1_000_000)


def hopcroft_karp(graph, n_right):
    n_left = len(graph)
    pair_left = [-1] * n_left
    pair_right = [-1] * n_right
    dist = [0] * n_left
    inf = 10**30

    shortest = [inf]

    def bfs():
        q = deque()
        found = inf
        for u in range(n_left):
            if pair_left[u] == -1:
                dist[u] = 0
                q.append(u)
            else:
                dist[u] = inf
        while q:
            u = q.popleft()
            if dist[u] >= found:
                continue
            for v in graph[u]:
                nxt = pair_right[v]
                if nxt == -1:
                    found = dist[u] + 1
                elif dist[nxt] == inf:
                    dist[nxt] = dist[u] + 1
                    q.append(nxt)
        shortest[0] = found
        return found != inf

    def dfs(u):
        for v in graph[u]:
            nxt = pair_right[v]
            if ((nxt == -1 and dist[u] + 1 == shortest[0]) or
                    (nxt != -1 and dist[nxt] == dist[u] + 1 and dfs(nxt))):
                pair_left[u] = v
                pair_right[v] = u
                return True
        dist[u] = inf
        return False

    matching = 0
    while bfs():
        for u in range(n_left):
            if pair_left[u] == -1 and dfs(u):
                matching += 1
    return matching, pair_left
~~~

## 11.15. Eulerian path/circuit

Hierholzer `O(V+E)`. Phải kiểm tra điều kiện bậc và liên thông trên các đỉnh có cạnh.


~~~python
def euler_trail_undirected(n, edges):
    if not edges:
        return [0] if n else []
    graph = [[] for _ in range(n)]
    degree = [0] * n
    for eid, (u, v) in enumerate(edges):
        graph[u].append((v, eid))
        graph[v].append((u, eid))
        degree[u] += 1
        degree[v] += 1
    odd = [v for v in range(n) if degree[v] % 2]
    if len(odd) not in (0, 2):
        return None
    start = odd[0] if odd else next(v for v in range(n) if degree[v])
    used = [False] * len(edges)
    ptr = [0] * n
    stack, path = [start], []
    while stack:
        v = stack[-1]
        while ptr[v] < len(graph[v]) and used[graph[v][ptr[v]][1]]:
            ptr[v] += 1
        if ptr[v] == len(graph[v]):
            path.append(stack.pop())
        else:
            to, eid = graph[v][ptr[v]]
            ptr[v] += 1
            if not used[eid]:
                used[eid] = True
                stack.append(to)
    return path[::-1] if len(path) == len(edges) + 1 else None
~~~

~~~python
def euler_trail_directed(n, edges):
    if not edges:
        return [0] if n else []
    graph = [[] for _ in range(n)]
    indeg = [0] * n
    outdeg = [0] * n
    for eid, (u, v) in enumerate(edges):
        graph[u].append((v, eid))
        outdeg[u] += 1
        indeg[v] += 1

    starts = [v for v in range(n) if outdeg[v] - indeg[v] == 1]
    ends = [v for v in range(n) if indeg[v] - outdeg[v] == 1]
    if not ((len(starts) == len(ends) == 1) or
            (len(starts) == len(ends) == 0)):
        return None
    if any(abs(outdeg[v] - indeg[v]) > 1 for v in range(n)):
        return None

    start = starts[0] if starts else next(
        (v for v in range(n) if outdeg[v]), 0
    )
    ptr = [0] * n
    stack, path = [start], []
    while stack:
        v = stack[-1]
        if ptr[v] == len(graph[v]):
            path.append(stack.pop())
        else:
            to, _ = graph[v][ptr[v]]
            ptr[v] += 1
            stack.append(to)
    path.reverse()
    return path if len(path) == len(edges) + 1 else None
~~~

## 11.16. 2-SAT

Biến Boolean x thành hai literal `x` và `¬x`; mệnh đề `(a OR b)` thành cạnh `¬a -> b`, `¬b -> a`. Tìm SCC; nếu x và ¬x cùng SCC thì vô nghiệm.

---

# 12. Cây và truy vấn trên cây


~~~python
def solve_2sat(n, clauses):
    graph = [[] for _ in range(2 * n)]

    def node(lit):
        return 2 * (abs(lit) - 1) + (lit < 0)

    for a, b in clauses:
        u, v = node(a), node(b)
        graph[u ^ 1].append(v)
        graph[v ^ 1].append(u)

    comp, _ = kosaraju_scc(graph)
    answer = [False] * n
    for i in range(n):
        if comp[2 * i] == comp[2 * i + 1]:
            return None
        answer[i] = comp[2 * i] > comp[2 * i + 1]
    return answer
~~~

## 12.1. Tree traversal

DFS/BFS để tìm parent, depth, subtree size. Với cây lớn Python nên dùng DFS stack.


~~~python
class TreeLCA:
    def __init__(self, graph, root=0):
        n = len(graph)
        self.depth = [0] * n
        self.tin = [0] * n
        self.tout = [0] * n
        self.order = []
        parent = [-1] * n
        parent[root] = root
        timer = 0
        stack = [(root, 0)]
        self.tin[root] = timer
        self.order.append(root)
        timer += 1

        while stack:
            v, i = stack[-1]
            if i < len(graph[v]):
                to = graph[v][i]
                stack[-1] = (v, i + 1)
                if to == parent[v]:
                    continue
                parent[to] = v
                self.depth[to] = self.depth[v] + 1
                self.tin[to] = timer
                self.order.append(to)
                timer += 1
                stack.append((to, 0))
            else:
                self.tout[v] = timer
                stack.pop()

        self.log = max(1, n.bit_length())
        self.up = [parent]
        for _ in range(1, self.log):
            prev = self.up[-1]
            self.up.append([prev[prev[v]] for v in range(n)])

    def lca(self, a, b):
        if self.depth[a] < self.depth[b]:
            a, b = b, a
        diff = self.depth[a] - self.depth[b]
        for k in range(self.log):
            if diff >> k & 1:
                a = self.up[k][a]
        if a == b:
            return a
        for k in range(self.log - 1, -1, -1):
            if self.up[k][a] != self.up[k][b]:
                a, b = self.up[k][a], self.up[k][b]
        return self.up[0][a]
~~~

## 12.2. Binary lifting / LCA

Tiền xử lý `up[k][v]`, ancestor cách `2^k`. Truy vấn LCA `O(log n)`, tiền xử lý `O(n log n)`.

```python
# Outline: root tree at 0, build parent/depth and up table.
# Lift deeper node, then lift both from highest power downward.
```

## 12.3. Euler Tour

Gán `tin[v]`, `tout[v]`; subtree của v tương ứng đoạn liên tục trong thứ tự DFS. Dùng Fenwick/segment tree để truy vấn subtree.


~~~python
class TreeLCA:
    def __init__(self, graph, root=0):
        n = len(graph)
        self.depth = [0] * n
        self.tin = [0] * n
        self.tout = [0] * n
        self.order = []
        parent = [-1] * n
        parent[root] = root
        timer = 0
        stack = [(root, 0)]
        self.tin[root] = timer
        self.order.append(root)
        timer += 1

        while stack:
            v, i = stack[-1]
            if i < len(graph[v]):
                to = graph[v][i]
                stack[-1] = (v, i + 1)
                if to == parent[v]:
                    continue
                parent[to] = v
                self.depth[to] = self.depth[v] + 1
                self.tin[to] = timer
                self.order.append(to)
                timer += 1
                stack.append((to, 0))
            else:
                self.tout[v] = timer
                stack.pop()

        self.log = max(1, n.bit_length())
        self.up = [parent]
        for _ in range(1, self.log):
            prev = self.up[-1]
            self.up.append([prev[prev[v]] for v in range(n)])

    def lca(self, a, b):
        if self.depth[a] < self.depth[b]:
            a, b = b, a
        diff = self.depth[a] - self.depth[b]
        for k in range(self.log):
            if diff >> k & 1:
                a = self.up[k][a]
        if a == b:
            return a
        for k in range(self.log - 1, -1, -1):
            if self.up[k][a] != self.up[k][b]:
                a, b = self.up[k][a], self.up[k][b]
        return self.up[0][a]
~~~

## 12.4. Rerooting DP

Tính đáp án cho mọi gốc bằng hai lượt:
1. DP từ con lên cha.
2. Truyền thông tin từ cha xuống con, loại đóng góp của chính nhánh con rồi thêm thông tin ngoài nhánh.


~~~python
def sum_distances_all_roots(graph, root=0):
    n = len(graph)
    parent = [-1] * n
    depth = [0] * n
    order = [root]
    parent[root] = root
    for v in order:
        for to in graph[v]:
            if to != parent[v]:
                parent[to] = v
                depth[to] = depth[v] + 1
                order.append(to)

    size = [1] * n
    for v in reversed(order[1:]):
        size[parent[v]] += size[v]

    answer = [0] * n
    answer[root] = sum(depth)
    for v in order[1:]:
        p = parent[v]
        answer[v] = answer[p] + n - 2 * size[v]
    return answer
~~~

## 12.5. Heavy-Light Decomposition (HLD)

Chia đường đi cây thành O(log n) chain nặng. Kết hợp segment tree để truy vấn/cập nhật trên path trong O(log² n) thường gặp.


~~~python
class HLDPathSum:
    def __init__(self, graph, values, root=0):
        n = len(graph)
        self.graph = graph
        self.parent = [-1] * n
        self.depth = [0] * n
        self.size = [1] * n
        self.heavy = [-1] * n
        self.parent[root] = root
        order = [root]

        for v in order:
            for to in graph[v]:
                if to != self.parent[v]:
                    self.parent[to] = v
                    self.depth[to] = self.depth[v] + 1
                    order.append(to)

        for v in reversed(order[1:]):
            p = self.parent[v]
            self.size[p] += self.size[v]
            if (self.heavy[p] == -1 or
                    self.size[v] > self.size[self.heavy[p]]):
                self.heavy[p] = v

        self.head = [0] * n
        self.pos = [0] * n
        timer = 0
        chains = [(root, root)]
        while chains:
            start, chain_head = chains.pop()
            v = start
            while v != -1:
                self.head[v] = chain_head
                self.pos[v] = timer
                timer += 1
                for to in graph[v]:
                    if self.parent[to] == v and to != self.heavy[v]:
                        chains.append((to, to))
                v = self.heavy[v]

        self.bit = Fenwick(n)
        for v, value in enumerate(values):
            self.bit.add(self.pos[v], value)

    def set_value(self, v, new_value):
        current = self.bit.range_sum(self.pos[v], self.pos[v] + 1)
        self.bit.add(self.pos[v], new_value - current)

    def path_sum(self, u, v):
        result = 0
        while self.head[u] != self.head[v]:
            if self.depth[self.head[u]] < self.depth[self.head[v]]:
                u, v = v, u
            h = self.head[u]
            result += self.bit.range_sum(self.pos[h], self.pos[u] + 1)
            u = self.parent[h]
        if self.depth[u] > self.depth[v]:
            u, v = v, u
        return result + self.bit.range_sum(self.pos[u], self.pos[v] + 1)
~~~

## 12.6. Centroid decomposition

Chọn centroid, chia cây thành các thành phần nhỏ hơn một nửa, đệ quy. Dùng cho truy vấn khoảng cách, đếm cặp node, nearest marked node.


~~~python
class CentroidNearestMarked:
    def __init__(self, graph):
        self.graph = graph
        n = len(graph)
        self.removed = [False] * n
        self.paths = [[] for _ in range(n)]
        self.best = [float("inf")] * n
        self._build(0)

    def _build(self, start):
        # Collect the current component iteratively.
        parent = {start: -1}
        order = [start]
        for v in order:
            for to in self.graph[v]:
                if not self.removed[to] and to != parent[v]:
                    parent[to] = v
                    order.append(to)

        size = {v: 1 for v in order}
        for v in reversed(order[1:]):
            size[parent[v]] += size[v]
        total = len(order)
        centroid = start
        for v in order:
            largest = total - size[v]
            for to in self.graph[v]:
                if not self.removed[to] and parent.get(to) == v:
                    largest = max(largest, size[to])
            if largest * 2 <= total:
                centroid = v
                break

        # Record distance from every vertex in this component to centroid.
        stack = [(centroid, -1, 0)]
        while stack:
            v, p, d = stack.pop()
            self.paths[v].append((centroid, d))
            for to in self.graph[v]:
                if to != p and not self.removed[to]:
                    stack.append((to, v, d + 1))

        self.removed[centroid] = True
        for to in self.graph[centroid]:
            if not self.removed[to]:
                self._build(to)

    def mark(self, v):
        for centroid, distance in self.paths[v]:
            self.best[centroid] = min(self.best[centroid], distance)

    def nearest(self, v):
        return min((self.best[c] + d for c, d in self.paths[v]),
                   default=float("inf"))
~~~

## 12.7. Virtual tree

Nén một tập node quan trọng thành cây nhỏ bằng DFS order + LCA. Hữu ích khi mỗi truy vấn chỉ liên quan một tập node đặc biệt.

---

# 13. Hình học tính toán


~~~python
def build_virtual_tree(vertices, lca_structure):
    if not vertices:
        return [], []

    tin = lca_structure.tin
    tout = lca_structure.tout

    def is_ancestor(u, v):
        return tin[u] <= tin[v] and tout[v] <= tout[u]

    nodes = sorted(set(vertices), key=lambda v: tin[v])
    extra = [lca_structure.lca(nodes[i], nodes[i + 1])
             for i in range(len(nodes) - 1)]
    nodes = sorted(set(nodes + extra), key=lambda v: tin[v])

    stack = []
    edges = []
    for v in nodes:
        while stack and not is_ancestor(stack[-1], v):
            stack.pop()
        if stack:
            edges.append((stack[-1], v))
        stack.append(v)
    return nodes, edges
~~~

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


~~~python
def cross(a, b, c):
    return ((b[0] - a[0]) * (c[1] - a[1])
            - (b[1] - a[1]) * (c[0] - a[0]))


~~~

## 13.3. Segment intersection

Cần xử lý riêng:
- giao cắt thực sự;
- chạm đầu mút;
- thẳng hàng và chồng lấn;
- đoạn suy biến thành điểm.


~~~python
def segments_intersect(a, b, c, d):
    o1, o2 = cross(a, b, c), cross(a, b, d)
    o3, o4 = cross(c, d, a), cross(c, d, b)
    if o1 == 0 and on_segment(a, b, c): return True
    if o2 == 0 and on_segment(a, b, d): return True
    if o3 == 0 and on_segment(c, d, a): return True
    if o4 == 0 and on_segment(c, d, b): return True
    return o1 * o2 < 0 and o3 * o4 < 0


~~~

## 13.4. Polygon area

Shoelace formula, O(n).


~~~python
def polygon_area2(points):
    total = 0
    for i, (x1, y1) in enumerate(points):
        x2, y2 = points[(i + 1) % len(points)]
        total += x1 * y2 - y1 * x2
    return total  # signed double area
~~~

## 13.5. Convex hull

Monotonic chain, O(n log n). Phải quyết định có giữ điểm thẳng hàng trên biên hay chỉ giữ đỉnh cực biên.


~~~python
def convex_hull(points):
    pts = sorted(set(points))
    if len(pts) <= 1:
        return pts

    def build(seq):
        hull = []
        for p in seq:
            while len(hull) >= 2:
                a, b = hull[-2], hull[-1]
                cross_value = ((b[0] - a[0]) * (p[1] - a[1])
                               - (b[1] - a[1]) * (p[0] - a[0]))
                if cross_value > 0:
                    break
                hull.pop()
            hull.append(p)
        return hull

    lower = build(pts)
    upper = build(reversed(pts))
    return lower[:-1] + upper[:-1]
~~~

## 13.6. Point in polygon

Ray casting hoặc winding number. Xử lý điểm nằm trên biên trước.


~~~python
def point_in_polygon(point, polygon):
    x, y = point
    inside = False
    n = len(polygon)
    for i in range(n):
        a, b = polygon[i], polygon[(i + 1) % n]
        if on_segment(a, b, point):
            return False, True
        if (a[1] > y) != (b[1] > y):
            side = cross(a, b, point)
            if (b[1] > a[1] and side > 0) or (b[1] < a[1] and side < 0):
                inside = not inside
    return inside, False
~~~

## 13.7. Closest pair of points

Divide and conquer O(n log n), không so sánh mọi cặp O(n²) khi n lớn.


~~~python
def closest_pair_squared(points):
    pts = sorted(points)
    n = len(pts)
    if n < 2:
        return None
    for i in range(1, n):
        if pts[i] == pts[i - 1]:
            return 0

    def dist2(a, b):
        return (a[0] - b[0]) ** 2 + (a[1] - b[1]) ** 2

    def solve(px):
        if len(px) <= 3:
            best = float("inf")
            for i in range(len(px)):
                for j in range(i + 1, len(px)):
                    best = min(best, dist2(px[i], px[j]))
            return best, sorted(px, key=lambda p: p[1])

        mid = len(px) // 2
        mid_x = px[mid][0]
        left_best, left_y = solve(px[:mid])
        right_best, right_y = solve(px[mid:])
        best = min(left_best, right_best)

        merged = []
        i = j = 0
        while i < len(left_y) and j < len(right_y):
            if left_y[i][1] <= right_y[j][1]:
                merged.append(left_y[i])
                i += 1
            else:
                merged.append(right_y[j])
                j += 1
        merged.extend(left_y[i:])
        merged.extend(right_y[j:])

        strip = [p for p in merged if (p[0] - mid_x) ** 2 < best]
        for i in range(len(strip)):
            for j in range(i + 1, min(i + 8, len(strip))):
                if (strip[j][1] - strip[i][1]) ** 2 >= best:
                    break
                best = min(best, dist2(strip[i], strip[j]))
        return best, merged

    return solve(pts)[0]
~~~

## 13.8. Rotating calipers

Dùng trên convex polygon/hull cho đường kính, cặp điểm xa nhất, bề rộng và một số bài tiếp tuyến.


~~~python
def convex_diameter_squared(hull):
    n = len(hull)
    if n <= 1:
        return 0
    if n == 2:
        return ((hull[0][0] - hull[1][0]) ** 2
                + (hull[0][1] - hull[1][1]) ** 2)

    def area2(a, b, c):
        return ((b[0] - a[0]) * (c[1] - a[1])
                - (b[1] - a[1]) * (c[0] - a[0]))

    def dist2(a, b):
        return ((a[0] - b[0]) ** 2 + (a[1] - b[1]) ** 2)

    j = 1
    best = 0
    for i in range(n):
        ni = (i + 1) % n
        current_area = abs(area2(hull[i], hull[ni], hull[j]))
        next_area = abs(area2(hull[i], hull[ni], hull[(j + 1) % n]))
        while next_area > current_area:
            j = (j + 1) % n
            current_area = next_area
            next_area = abs(area2(hull[i], hull[ni], hull[(j + 1) % n]))
        best = max(best, dist2(hull[i], hull[j]),
                   dist2(hull[ni], hull[j]))
        if next_area == current_area:
            nxt = (j + 1) % n
            best = max(best, dist2(hull[i], hull[nxt]),
                       dist2(hull[ni], hull[nxt]))
    return best
~~~

## 13.9. Sweep line và geometry nâng cao

- Bentley–Ottmann: tìm toàn bộ giao điểm của nhiều đoạn thẳng trong mặt phẳng.
- Line/circle intersection: xác định giao điểm giữa đường thẳng/đoạn thẳng và đường tròn để giải bài toán va chạm, tiếp xúc.
- Half-plane intersection: tìm miền lồi thỏa đồng thời nhiều bất đẳng thức tuyến tính.
- Voronoi diagram / Delaunay triangulation: truy vấn điểm gần nhất, phân vùng theo điểm đại diện và dựng tam giác lân cận.
- Minkowski sum: tính miền vị trí tương đối/va chạm của hai vật thể, thường dùng trong bài toán robot motion.
- Separating Axis Theorem: kiểm tra hai đa giác lồi có giao nhau hay không.
- Spatial hashing / R-tree: lọc nhanh các cặp đối tượng có khả năng ở gần hoặc va chạm trong dữ liệu không gian lớn.


~~~python
# Separating Axis Theorem for two convex polygons.
def convex_polygons_intersect(a, b):
    def separated(source, other):
        for i, p in enumerate(source):
            q = source[(i + 1) % len(source)]
            ax, ay = -(q[1] - p[1]), q[0] - p[0]
            x = [px * ax + py * ay for px, py in source]
            y = [px * ax + py * ay for px, py in other]
            if max(x) < min(y) or max(y) < min(x):
                return True
        return False
    if not a or not b:
        return False
    return not separated(a, b) and not separated(b, a)


# Infinite line through p and q intersecting a circle.
def line_circle_intersections(p, q, center, radius):
    dx, dy = q[0] - p[0], q[1] - p[1]
    length2 = dx * dx + dy * dy
    if length2 == 0:
        raise ValueError("p and q must be distinct")
    t = ((center[0] - p[0]) * dx + (center[1] - p[1]) * dy) / length2
    foot = (p[0] + t * dx, p[1] + t * dy)
    d2 = (center[0] - foot[0]) ** 2 + (center[1] - foot[1]) ** 2
    rem = radius * radius - d2
    eps = 1e-12 * max(1.0, radius * radius, d2)
    if rem < -eps:
        return []
    if rem <= eps:
        return [foot]
    scale = (rem / length2) ** 0.5
    return [(foot[0] - scale * dx, foot[1] - scale * dy),
            (foot[0] + scale * dx, foot[1] + scale * dy)]
~~~


## 13.10. Sai số số thực

- Dùng integer geometry khi tọa độ nguyên cho phép.
- So sánh số thực với epsilon có chủ đích.
- Không dùng epsilon tùy tiện trong sort comparator vì có thể phá tính nhất quán.
- Tách predicate hình học (đúng/sai) khỏi phép tính diện tích/khoảng cách.

**Dùng để giải quyết:** bài toán hình học có kết quả không nguyên, như giao điểm đường tròn, khoảng cách, góc và kiểm tra tiếp xúc; mục tiêu là tránh kết luận sai do sai số dấu phẩy động.

---


~~~python
def almost_equal(a, b, abs_eps=1e-9, rel_eps=1e-12):
    return abs(a - b) <= max(abs_eps, rel_eps * max(abs(a), abs(b)))


def sign_with_tolerance(value, eps=1e-12):
    if value < -eps:
        return -1
    if value > eps:
        return 1
    return 0
~~~


# 14. Các thuật toán nâng cao khác

## 14.1. Divide and Conquer

Giải các phần con độc lập, rồi kết hợp. Ví dụ merge sort, closest pair, divide-and-conquer DP optimization.


~~~python
# Merge sort: recursively sort halves and merge them in linear time.
def merge_sort(a):
    if len(a) <= 1:
        return a[:]
    mid = len(a) // 2
    left, right = merge_sort(a[:mid]), merge_sort(a[mid:])
    out = []
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            out.append(left[i]); i += 1
        else:
            out.append(right[j]); j += 1
    out.extend(left[i:])
    out.extend(right[j:])
    return out
~~~


# Merge sort: recursively sort halves and merge them in linear time.
def merge_sort(a):
    if len(a) <= 1:
        return a[:]
    mid = len(a) // 2
    left, right = merge_sort(a[:mid]), merge_sort(a[mid:])
    out = []
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            out.append(left[i]); i += 1
        else:
            out.append(right[j]); j += 1
    out.extend(left[i:])
    out.extend(right[j:])
    return out
~~~


## 14.2. Mo's Algorithm

Sắp xếp truy vấn đoạn theo block của đầu trái và di chuyển hai đầu, thường O((N+Q)√N) với add/remove O(1). Dùng khi không có cấu trúc dữ liệu online đơn giản.


~~~python
from math import isqrt


def mo_distinct_count(a, queries):
    vals = {x: i for i, x in enumerate(sorted(set(a)))}
    arr = [vals[x] for x in a]
    n, q = len(a), len(queries)
    block = max(1, isqrt(max(1, n)))
    order = sorted(
        range(q),
        key=lambda i: (queries[i][0] // block,
                       queries[i][1] if (queries[i][0] // block) % 2 == 0
                       else -queries[i][1])
    )
    freq = [0] * len(vals)
    left = right = distinct = 0
    ans = [0] * q

    def add(i):
        nonlocal distinct
        x = arr[i]
        if freq[x] == 0:
            distinct += 1
        freq[x] += 1

    def remove(i):
        nonlocal distinct
        x = arr[i]
        freq[x] -= 1
        if freq[x] == 0:
            distinct -= 1

    for qi in order:
        ql, qr = queries[qi]
        while left > ql:
            left -= 1
            add(left)
        while right < qr:
            add(right)
            right += 1
        while left < ql:
            remove(left)
            left += 1
        while right > qr:
            right -= 1
            remove(right)
        ans[qi] = distinct
    return ans
~~~

## 14.3. Offline queries

Đọc toàn bộ truy vấn, sắp xếp theo một thứ tự thuận lợi rồi trả lời cùng một lượt. Ví dụ sweep line, DSU offline, parallel binary search.


~~~python
# For each (X, L, R), count points (x, y) with x <= X and L <= y <= R.
from bisect import bisect_left, bisect_right

def offline_rectangle_counts(points, queries):
    ys = sorted({y for _, y in points})
    bit = [0] * (len(ys) + 1)
    def add(i):
        i += 1
        while i < len(bit):
            bit[i] += 1
            i += i & -i
    def prefix(end):
        total = 0
        while end:
            total += bit[end]
            end -= end & -end
        return total

    points = sorted(points)
    ordered = sorted(enumerate(queries), key=lambda z: z[1][0])
    ans, p = [0] * len(queries), 0
    for qi, (x_limit, low_y, high_y) in ordered:
        if low_y > high_y:
            ans[qi] = 0
            continue
        while p < len(points) and points[p][0] <= x_limit:
            add(bisect_left(ys, points[p][1]))
            p += 1
        ans[qi] = prefix(bisect_right(ys, high_y)) - prefix(bisect_left(ys, low_y))
    return ans
~~~


# For each (X, L, R), count points (x, y) with x <= X and L <= y <= R.
from bisect import bisect_left, bisect_right

def offline_rectangle_counts(points, queries):
    ys = sorted({y for _, y in points})
    bit = [0] * (len(ys) + 1)
    def add(i):
        i += 1
        while i < len(bit):
            bit[i] += 1
            i += i & -i
    def prefix(end):
        total = 0
        while end:
            total += bit[end]
            end -= end & -end
        return total

    points = sorted(points)
    ordered = sorted(enumerate(queries), key=lambda z: z[1][0])
    ans, p = [0] * len(queries), 0
    for qi, (x_limit, low_y, high_y) in ordered:
        if low_y > high_y:
            ans[qi] = 0
            continue
        while p < len(points) and points[p][0] <= x_limit:
            add(bisect_left(ys, points[p][1]))
            p += 1
        ans[qi] = prefix(bisect_right(ys, high_y)) - prefix(bisect_left(ys, low_y))
    return ans
~~~


## 14.4. Parallel Binary Search

Chạy binary search đồng thời cho nhiều truy vấn, gom các truy vấn có cùng mid để xử lý offline. Thường kết hợp DSU hoặc cấu trúc dữ liệu có thể rollback.


~~~python
def parallel_binary_search(low, high, evaluate_batch):
    low, high = low[:], high[:]
    q = len(low)
    while True:
        buckets = {}
        for i in range(q):
            if high[i] - low[i] > 1:
                mid = (low[i] + high[i]) // 2
                buckets.setdefault(mid, []).append(i)
        if not buckets:
            return high
        for mid in sorted(buckets):
            result = evaluate_batch(mid, buckets[mid])
            for i in buckets[mid]:
                if result[i]:
                    high[i] = mid
                else:
                    low[i] = mid
~~~

## 14.5. Rollback DSU

DSU không path compression (hoặc biến thể kiểm soát được), lưu lịch sử thay đổi để undo. Dùng trong divide-and-conquer trên thời gian và dynamic connectivity offline.


~~~python
class RollbackDSU:
    def __init__(self, n):
        self.parent = list(range(n))
        self.size = [1] * n
        self.history = []

    def find(self, x):
        while self.parent[x] != x:
            x = self.parent[x]
        return x

    def snapshot(self):
        return len(self.history)

    def union(self, a, b):
        a, b = self.find(a), self.find(b)
        if a == b:
            self.history.append(None)
            return False
        if self.size[a] < self.size[b]:
            a, b = b, a
        self.history.append((b, a, self.size[a]))
        self.parent[b] = a
        self.size[a] += self.size[b]
        return True

    def rollback(self, snap):
        while len(self.history) > snap:
            change = self.history.pop()
            if change is not None:
                b, a, old_size = change
                self.parent[b] = b
                self.size[a] = old_size
~~~

## 14.6. Randomization

Randomized hashing, treap, randomized pivot. Cần phân biệt kỳ vọng với worst-case; tránh phụ thuộc seed cố định dễ bị hack trong contest adversarial.


~~~python
import random


def quickselect(a, k):
    if not 0 <= k < len(a):
        raise IndexError("k is outside the array")
    a = list(a)
    left, right = 0, len(a) - 1
    while left <= right:
        pivot = a[random.randrange(left, right + 1)]
        i, j = left, right
        while i <= j:
            while a[i] < pivot:
                i += 1
            while a[j] > pivot:
                j -= 1
            if i <= j:
                a[i], a[j] = a[j], a[i]
                i += 1
                j -= 1
        if k <= j:
            right = j
        elif k >= i:
            left = i
        else:
            return a[k]
    return a[k]
~~~

## 14.7. Game theory

- Nim và Sprague–Grundy.
- Minimax, alpha-beta pruning.
- Grundy number cho impartial games.
- DP trạng thái trò chơi.
- Winning/losing positions.


~~~python
def nim_winner(heaps):
    xor_sum = 0
    for size in heaps:
        xor_sum ^= size
    return "First" if xor_sum else "Second"


def grundy_numbers(max_n, moves):
    grundy = [0] * (max_n + 1)
    for n in range(1, max_n + 1):
        reachable = {grundy[n - move] for move in moves if move <= n}
        mex = 0
        while mex in reachable:
            mex += 1
        grundy[n] = mex
    return grundy
~~~

## 14.8. String/graph/geometry data structures

- Suffix automaton/tree: truy vấn substring, số substring phân biệt, hoặc cấu trúc xuất hiện của chuỗi.
- Link-Cut Tree: cập nhật cạnh và truy vấn đường đi trên dynamic forest.
- Euler Tour Tree: duy trì liên thông và truy vấn thành phần trong dynamic forest.
- Persistent segment tree: giữ nhiều phiên bản mảng/cây và truy vấn lịch sử, ví dụ k-th smallest trong đoạn.
- Wavelet tree/matrix: range k-th, đếm số phần tử nhỏ hơn một ngưỡng và truy vấn tần suất trong đoạn.
- K-d tree: truy vấn láng giềng gần nhất/range search trong không gian nhiều chiều.
- Li Chao tree: duy trì tập đường thẳng để truy vấn min/max tại một tọa độ.
- Treap và implicit treap: ordered set hoặc chuỗi động hỗ trợ split/merge, chèn/xóa và đảo đoạn.

---


~~~python
# Persistent segment tree: k-th smallest in values[l:r], where r is exclusive.
from bisect import bisect_left

class PersistentKth:
    def __init__(self, values):
        self.values = sorted(set(values))
        if not self.values:
            raise ValueError("values must be non-empty")
        self.left, self.right, self.count = [0], [0], [0]
        self.roots = [0]
        for value in values:
            rank = bisect_left(self.values, value)
            self.roots.append(self._update(self.roots[-1], 0, len(self.values) - 1, rank))

    def _update(self, old, lo, hi, pos):
        node = len(self.count)
        self.left.append(self.left[old])
        self.right.append(self.right[old])
        self.count.append(self.count[old] + 1)
        if lo < hi:
            mid = (lo + hi) // 2
            if pos <= mid:
                self.left[node] = self._update(self.left[old], lo, mid, pos)
            else:
                self.right[node] = self._update(self.right[old], mid + 1, hi, pos)
        return node

    def kth(self, l, r, k):
        if not (0 <= l < r <= len(self.roots) - 1 and 1 <= k <= r - l):
            raise ValueError("invalid range or k")
        a, b, lo, hi = self.roots[l], self.roots[r], 0, len(self.values) - 1
        while lo < hi:
            mid = (lo + hi) // 2
            count_left = self.count[self.left[b]] - self.count[self.left[a]]
            if k <= count_left:
                a, b, hi = self.left[a], self.left[b], mid
            else:
                k -= count_left
                a, b, lo = self.right[a], self.right[b], mid + 1
        return self.values[lo]
~~~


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
> **Implementation companion:** topics that need a standalone implementation are linked to the [implementation appendix](#phụ-lục-code-bổ-sung--additional-implementation-appendix), covering number theory, strings, dynamic programming, data structures, graphs, trees, geometry, and offline queries.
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
    out.append(str`x`)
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


**Use case:** large-input problems or problems with tight time and memory limits. These techniques reduce implementation overhead; they do not replace choosing the right algorithm.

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


~~~python
def extended_gcd(a, b):
    if b == 0:
        return abs(a), (1 if a >= 0 else -1), 0
    g, x1, y1 = extended_gcd(b, a % b)
    return g, y1, x1 - (a // b) * y1


def crt_pair(a, m, b, n):
    # x = a (mod m), x = b (mod n), with m,n > 0
    g, x, _ = extended_gcd(m, n)
    delta = b - a
    if delta % g:
        return None
    modulus = m // g * n
    k = (delta // g * x) % (n // g)
    return (a + m * k) % modulus, modulus
~~~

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


~~~python
class RollingHash:
    def __init__(self, s, base=911382323, mod=1_000_000_007):
        self.mod = mod
        self.power = [1] * (len(s) + 1)
        self.pref = [0] * (len(s) + 1)
        for i, ch in enumerate(s):
            self.power[i + 1] = self.power[i] * base % mod
            self.pref[i + 1] = (self.pref[i] * base + ord(ch)) % mod

    def get(self, left, right):
        return (self.pref[right] -
                self.pref[left] * self.power[right - left]) % self.mod
~~~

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


## 3.7. String model and basic processing

**Use cases:** normalize and inspect text, count characters, test anagrams and palindromes, check subsequences, run-length encode text, and find a window satisfying character-frequency constraints.

- **String:** an ordered character sequence; Python str is immutable and indexes Unicode code points.
- **Substring:** a contiguous segment.
- **Subsequence:** preserves order but need not be contiguous.
- **Prefix / suffix:** a segment beginning/ending at a string boundary.
- **Border:** both a prefix and suffix; a proper border is shorter than the whole string.
- **Period:** p such that s[i] = s[i-p] for every i >= p.
- **Lexicographical order:** comparison decided by the first differing character.

~~~python
from collections import Counter

def are_anagrams(a, b):
    return Counter(a) == Counter(b)

def is_palindrome(s):
    return s == s[::-1]

def is_subsequence(pattern, text):
    j = 0
    for ch in text:
        if j < len(pattern) and pattern[j] == ch:
            j += 1
    return j == len(pattern)

def run_length_encode(s):
    out = []
    for ch in s:
        if out and out[-1][0] == ch:
            out[-1] = (ch, out[-1][1] + 1)
        else:
            out.append((ch, 1))
    return out

def minimum_window(s, required):
    need = Counter(required)
    missing, left, best = sum(need.values()), 0, None
    for right, ch in enumerate(s):
        if need[ch] > 0:
            missing -= 1
        need[ch] -= 1
        while missing == 0:
            if best is None or right + 1 - left < best[1] - best[0]:
                best = (left, right + 1)
            need[s[left]] += 1
            if need[s[left]] > 0:
                missing += 1
            left += 1
    return "" if best is None else s[best[0]:best[1]]
~~~

**Complexity:** anagram, palindrome, run-length encoding, and subsequence checks are O(n) expected/time; minimum-window search is O(n) expected.

## 3.8. Prefix function, borders, periods, and KMP

**Use cases:** find all pattern occurrences; find the longest or all borders; and determine the smallest period. KMP reuses the already-matched prefix after a mismatch instead of restarting from the beginning.

~~~python
def prefix_function(s):
    pi = [0] * len(s)
    for i in range(1, len(s)):
        j = pi[i - 1]
        while j and s[i] != s[j]:
            j = pi[j - 1]
        if s[i] == s[j]:
            j += 1
        pi[i] = j
    return pi

def kmp_search(text, pattern):
    if not pattern:
        return list(range(len(text) + 1))
    pi, result, j = prefix_function(pattern), [], 0
    for i, ch in enumerate(text):
        while j and ch != pattern[j]:
            j = pi[j - 1]
        if ch == pattern[j]:
            j += 1
        if j == len(pattern):
            result.append(i - len(pattern) + 1)
            j = pi[j - 1]
    return result

def all_borders(s):
    if not s:
        return []
    pi, result = prefix_function(s), []
    k = pi[-1]
    while k:
        result.append(k)
        k = pi[k - 1]
    return result[::-1]

def smallest_period(s):
    if not s:
        return 0
    p = len(s) - prefix_function(s)[-1]
    return p if len(s) % p == 0 else len(s)
~~~

**Complexity:** prefix function O(n), KMP O(n+m), border enumeration O(n + number of borders).

## 3.9. Z-function

**Use cases:** compute the prefix-match length at every position; pattern matching; count occurrences of every prefix. Z[i] is the length of the prefix matching the suffix that starts at i.

~~~python
def z_function(s):
    n = len(s)
    z = [0] * n
    left = right = 0
    for i in range(1, n):
        if i <= right:
            z[i] = min(right - i + 1, z[i - left])
        while i + z[i] < n and s[z[i]] == s[i + z[i]]:
            z[i] += 1
        if i + z[i] - 1 > right:
            left, right = i, i + z[i] - 1
    return z

def z_search(text, pattern):
    if not pattern:
        return list(range(len(text) + 1))
    sep = object()
    a = list(pattern) + [sep] + list(text)
    z = z_function(a)
    m = len(pattern)
    return [i - m - 1 for i in range(m + 1, len(a)) if z[i] >= m]

def prefix_occurrence_counts(s):
    z, n = z_function(s), len(s)
    count = [0] * (n + 1)
    for x in z:
        count[x] += 1
    for length in range(n - 1, 0, -1):
        count[length] += count[length + 1]
    for length in range(1, n + 1):
        count[length] += 1
    return count
~~~

**Complexity:** Z-array O(n); pattern matching O(n+m).

## 3.10. Rolling hash, Rabin–Karp, and palindrome queries

**Use cases:** fast substring comparison, hash-based pattern search, palindrome checks across many range queries, and duplicate-substring detection. Hashing is probabilistic: double hashing reduces collision risk but does not eliminate it.

~~~python
class DoubleRollingHash:
    MODS = (1_000_000_007, 1_000_000_009)
    BASE = 911_382_323

    def __init__(self, s):
        self.n = len(s)
        self.powers, self.prefix = [], []
        for mod in self.MODS:
            power, pref = [1] * (self.n + 1), [0] * (self.n + 1)
            for i, ch in enumerate(s):
                power[i + 1] = power[i] * self.BASE % mod
                pref[i + 1] = (pref[i] * self.BASE + ord(ch) + 1) % mod
            self.powers.append(power)
            self.prefix.append(pref)

    def get(self, l, r):
        return tuple((p[r] - p[l] * pw[r-l]) % mod
                     for mod, p, pw in zip(self.MODS, self.prefix, self.powers))

def rabin_karp(text, pattern):
    n, m = len(text), len(pattern)
    if m == 0:
        return list(range(n + 1))
    if m > n:
        return []
    ht, hp = DoubleRollingHash(text), DoubleRollingHash(pattern)
    target = hp.get(0, m)
    return [i for i in range(n - m + 1) if ht.get(i, i + m) == target]

def palindrome_queries(s, queries):
    fwd, rev, n = DoubleRollingHash(s), DoubleRollingHash(s[::-1]), len(s)
    return [fwd.get(l, r) == rev.get(n-r, n-l) for l, r in queries]
~~~

**Complexity:** preprocessing O(n), each hash query O(1), Rabin–Karp O(n+m) expected. Verify equal hashes directly when deterministic correctness is required.

## 3.11. Trie and Word Break

**Use cases:** prefix dictionaries, autocomplete, word lookup, prefix checks, and segmenting a string into valid dictionary words. A Trie shares common prefixes among stored words.

~~~python
class Trie:
    def __init__(self):
        self.next = [{}]
        self.terminal = [False]

    def insert(self, word):
        v = 0
        for ch in word:
            if ch not in self.next[v]:
                self.next[v][ch] = len(self.next)
                self.next.append({})
                self.terminal.append(False)
            v = self.next[v][ch]
        self.terminal[v] = True

    def search(self, word):
        v = 0
        for ch in word:
            if ch not in self.next[v]:
                return False
            v = self.next[v][ch]
        return self.terminal[v]

    def starts_with(self, prefix):
        v = 0
        for ch in prefix:
            if ch not in self.next[v]:
                return False
            v = self.next[v][ch]
        return True

def word_break(text, words):
    trie = Trie()
    for word in words:
        trie.insert(word)
    dp = [False] * (len(text) + 1)
    dp[0] = True
    for i in range(len(text)):
        if not dp[i]:
            continue
        v = 0
        for j in range(i, len(text)):
            if text[j] not in trie.next[v]:
                break
            v = trie.next[v][text[j]]
            if trie.terminal[v]:
                dp[j + 1] = True
    return dp[-1]
~~~

**Complexity:** Trie construction O(total word length); lookup O(word length); Word Break O(nL), where L is the maximum word length.

## 3.12. Manacher – palindromic substrings

**Use cases:** find the longest palindromic substring, obtain odd/even palindrome radii at every center, and count palindromic substring occurrences. It processes all centers in O(n), unlike independent center expansion in O(n²).

~~~python
def manacher(s):
    n = len(s)
    odd = [0] * n
    l, r = 0, -1
    for i in range(n):
        k = 1 if i > r else min(odd[l + r - i], r - i + 1)
        while i-k >= 0 and i+k < n and s[i-k] == s[i+k]:
            k += 1
        odd[i] = k
        if i+k-1 > r:
            l, r = i-k+1, i+k-1
    even = [0] * n
    l, r = 0, -1
    for i in range(n):
        k = 0 if i > r else min(even[l + r - i + 1], r-i+1)
        while i-k-1 >= 0 and i+k < n and s[i-k-1] == s[i+k]:
            k += 1
        even[i] = k
        if i+k-1 > r:
            l, r = i-k, i+k-1
    return odd, even

def longest_palindromic_substring(s):
    if not s:
        return ""
    odd, even = manacher(s)
    best_l, best_len = 0, 1
    for i, k in enumerate(odd):
        if 2*k-1 > best_len:
            best_l, best_len = i-k+1, 2*k-1
    for i, k in enumerate(even):
        if 2*k > best_len:
            best_l, best_len = i-k, 2*k
    return s[best_l:best_l+best_len]
~~~

**Complexity:** O(n) time and O(n) space; the number of palindromic substring occurrences is sum(odd) + sum(even).

## 3.13. Suffix Array and LCP (Kasai)

**Use cases:** sort suffixes lexicographically; find the longest repeated substring; count distinct substrings; and build LCP or substring-order queries. Suffix Array + LCP is useful when suffix order is central to the problem.

~~~python
def suffix_array(s):
    n = len(s)
    if not n:
        return []
    sa, rank, k = list(range(n)), [ord(ch) for ch in s], 1
    while k < n:
        sa.sort(key=lambda i: (rank[i], rank[i+k] if i+k < n else -1))
        nr = [0] * n
        for j in range(1, n):
            a, b = sa[j-1], sa[j]
            x = (rank[a], rank[a+k] if a+k < n else -1)
            y = (rank[b], rank[b+k] if b+k < n else -1)
            nr[b] = nr[a] + (x != y)
        rank = nr
        if rank[sa[-1]] == n-1:
            break
        k *= 2
    return sa

def kasai_lcp(s, sa):
    n = len(s)
    rank = [0] * n
    for i, p in enumerate(sa):
        rank[p] = i
    lcp, k = [0] * n, 0
    for i in range(n):
        r = rank[i]
        if r == 0:
            continue
        j = sa[r-1]
        while i+k < n and j+k < n and s[i+k] == s[j+k]:
            k += 1
        lcp[r] = k
        if k:
            k -= 1
    return lcp

def count_distinct_substrings(s):
    sa = suffix_array(s)
    lcp = kasai_lcp(s, sa)
    return len(s) * (len(s)+1) // 2 - sum(lcp)

def longest_repeated_substring(s):
    sa = suffix_array(s)
    lcp = kasai_lcp(s, sa)
    if not lcp or max(lcp) == 0:
        return ""
    i = max(range(len(lcp)), key=lcp.__getitem__)
    return s[sa[i]:sa[i]+lcp[i]]
~~~

**Complexity:** this sort-based suffix-array construction is O(n log² n); Kasai is O(n); complete routines above are O(n log² n). Counting-sort doubling or SA-IS can improve construction to O(n log n) or O(n).

## 3.14. Suffix Automaton (SAM)

**Use cases:** substring membership, distinct-substring counting, and longest common substring between two strings. A SAM represents the set of substrings with O(n) states.

~~~python
class SuffixAutomaton:
    def __init__(self, s=""):
        self.next, self.link, self.length = [{}], [-1], [0]
        self.last = 0
        for ch in s:
            self.extend(ch)

    def extend(self, ch):
        cur = len(self.next)
        self.next.append({})
        self.length.append(self.length[self.last] + 1)
        self.link.append(0)
        p = self.last
        while p != -1 and ch not in self.next[p]:
            self.next[p][ch] = cur
            p = self.link[p]
        if p == -1:
            self.link[cur] = 0
        else:
            q = self.next[p][ch]
            if self.length[p] + 1 == self.length[q]:
                self.link[cur] = q
            else:
                clone = len(self.next)
                self.next.append(self.next[q].copy())
                self.length.append(self.length[p] + 1)
                self.link.append(self.link[q])
                while p != -1 and self.next[p].get(ch) == q:
                    self.next[p][ch] = clone
                    p = self.link[p]
                self.link[q] = self.link[cur] = clone
        self.last = cur

    def contains(self, pattern):
        v = 0
        for ch in pattern:
            if ch not in self.next[v]:
                return False
            v = self.next[v][ch]
        return True

    def count_distinct_substrings(self):
        return sum(self.length[v] - self.length[self.link[v]]
                   for v in range(1, len(self.next)))

def longest_common_substring(a, b):
    sam = SuffixAutomaton(a)
    v = length = best = end = 0
    for i, ch in enumerate(b):
        while v and ch not in sam.next[v]:
            v = sam.link[v]
            length = sam.length[v]
        if ch in sam.next[v]:
            v = sam.next[v][ch]
            length += 1
        else:
            v, length = 0, 0
        if length > best:
            best, end = length, i
    return b[end-best+1:end+1]
~~~

**Complexity:** O(n) states; construction and membership O(n)/O(m) expected with dictionary transitions; distinct-substring count O(n); longest common substring O(n+m) expected.

## 3.15. Aho–Corasick – multiple pattern matching

**Use cases:** find many keywords in one text, count each pattern's occurrences, and solve dictionary-matching problems. It combines a Trie with KMP-like failure links.

~~~python
from collections import deque

class AhoCorasick:
    def __init__(self, patterns):
        self.next, self.fail, self.out = [{}], [0], [[]]
        for pid, word in enumerate(patterns):
            v = 0
            for ch in word:
                if ch not in self.next[v]:
                    self.next[v][ch] = len(self.next)
                    self.next.append({})
                    self.fail.append(0)
                    self.out.append([])
                v = self.next[v][ch]
            self.out[v].append(pid)
        q = deque(self.next[0].values())
        while q:
            v = q.popleft()
            for ch, u in self.next[v].items():
                f = self.fail[v]
                while f and ch not in self.next[f]:
                    f = self.fail[f]
                self.fail[u] = self.next[f].get(ch, 0)
                self.out[u].extend(self.out[self.fail[u]])
                q.append(u)

    def search(self, text):
        v, matches = 0, []
        for i, ch in enumerate(text):
            while v and ch not in self.next[v]:
                v = self.fail[v]
            v = self.next[v].get(ch, 0)
            for pid in self.out[v]:
                matches.append((i, pid))
        return matches
~~~

**Complexity:** construction O(total pattern length) expected; scanning O(text length + number of matches) expected. Each result is (end_index, pattern_id).

## 3.16. Palindromic Tree (Eertree)

**Use cases:** count distinct palindromic substrings and maintain newly discovered palindromes as characters are appended. Manacher stores radii at centers; an Eertree creates one node per distinct palindrome.

~~~python
class Eertree:
    def __init__(self):
        self.s = []
        self.next = [{}, {}]
        self.length = [-1, 0]
        self.link = [0, 0]
        self.last = 1

    def add(self, ch):
        pos = len(self.s)
        self.s.append(ch)
        cur = self.last
        while pos-1-self.length[cur] < 0 or self.s[pos-1-self.length[cur]] != ch:
            cur = self.link[cur]
        if ch in self.next[cur]:
            self.last = self.next[cur][ch]
            return self.last, False
        node = len(self.next)
        self.next.append({})
        self.length.append(self.length[cur] + 2)
        self.link.append(1)
        self.next[cur][ch] = node
        if self.length[node] > 1:
            p = self.link[cur]
            while pos-1-self.length[p] < 0 or self.s[pos-1-self.length[p]] != ch:
                p = self.link[p]
            self.link[node] = self.next[p][ch]
        self.last = node
        return node, True

def distinct_palindrome_count(s):
    tree = Eertree()
    for ch in s:
        tree.add(ch)
    return len(tree.next) - 2
~~~

**Complexity:** O(n) expected with dictionary transitions; there are at most n distinct palindromic substrings.

## 3.17. Minimal Rotation and Lyndon factorization

**Use cases:** find the lexicographically smallest cyclic rotation, canonicalize cyclic strings, and factor a string into Lyndon words. These techniques appear in cyclic-string and word-structure problems.

~~~python
def minimal_rotation(s):
    n = len(s)
    if not n:
        return ""
    t, i, j, k = s+s, 0, 1, 0
    while i < n and j < n and k < n:
        a, b = t[i+k], t[j+k]
        if a == b:
            k += 1
        else:
            if a > b:
                i = i+k+1
                if i <= j:
                    i = j+1
            else:
                j = j+k+1
                if j <= i:
                    j = i+1
            k = 0
    start = min(i, j)
    return t[start:start+n]

def lyndon_factorization(s):
    n, i, factors = len(s), 0, []
    while i < n:
        j, k = i+1, i
        while j < n and s[k] <= s[j]:
            k = i if s[k] < s[j] else k+1
            j += 1
        length = j-k
        while i <= k:
            factors.append(s[i:i+length])
            i += length
    return factors
~~~

**Complexity:** both O(n); Lyndon factors concatenate to the original string.

## 3.18. Dynamic Programming on strings

**Use cases:** find the longest common subsequence (LCS), compute minimum insert/delete/replace operations (Edit Distance), and count index-distinct ways to form a target subsequence. A subsequence need not be contiguous, unlike a substring.

~~~python
def lcs_length(a, b):
    if len(b) > len(a):
        a, b = b, a
    dp = [0] * (len(b)+1)
    for x in a:
        prev = 0
        for j, y in enumerate(b, 1):
            old = dp[j]
            dp[j] = prev+1 if x == y else max(dp[j], dp[j-1])
            prev = old
    return dp[-1]

def edit_distance(a, b):
    if len(b) > len(a):
        a, b = b, a
    dp = list(range(len(b)+1))
    for i, x in enumerate(a, 1):
        cur = [i] + [0] * len(b)
        for j, y in enumerate(b, 1):
            cur[j] = min(dp[j]+1, cur[j-1]+1, dp[j-1]+(x != y))
        dp = cur
    return dp[-1]

def count_subsequence_ways(source, target, mod=None):
    dp = [0] * (len(target)+1)
    dp[0] = 1
    for ch in source:
        for j in range(len(target), 0, -1):
            if ch == target[j-1]:
                dp[j] += dp[j-1]
                if mod:
                    dp[j] %= mod
    return dp[-1]
~~~

**Complexity:** LCS/Edit Distance O(nm) time and O(min(n,m)) space; subsequence counting O(nm) time and O(m) space.

## 3.19. Choosing a string algorithm by problem type

| Technique | Problem solved | Common complexity |
|---|---|---|
| KMP / prefix function | pattern matching, borders, periods | O(n+m) |
| Z-function | prefix matching at every position | O(n+m) |
| Rolling hash / Rabin–Karp | substring comparison and duplicate search | O(1) per hash query after preprocessing; probabilistic |
| Trie | dictionary, prefixes, Word Break | proportional to total word length |
| Aho–Corasick | search many patterns in one text | O(total pattern + text + matches) |
| Manacher | longest palindromic substring | O(n) |
| Suffix Array + LCP | suffix order, repeated/distinct substrings | O(n log² n) with the implementation above |
| Suffix Automaton | substring membership, distinct/common substrings | O(n) expected |
| Eertree | distinct palindromes | O(n) expected |
| Duval / Lyndon | minimal rotation, Lyndon factorization | O(n) |
| LCS / Edit Distance DP | compare and transform two strings | O(nm) |
| Suffix Tree | advanced substring queries | O(n) construction with Ukkonen; complex implementation |
| BWT / FM-index | compression and large-text search | depends on rank structure |
| Suffix Array + Wavelet Tree | range counting/order statistics on suffix positions | often O(log n) per query |



### Competitive-programming terminology

| Standard English term | Vietnamese equivalent | Typical task wording |
|---|---|---|
| String Matching / Pattern Matching | Khớp mẫu chuỗi | Find pattern occurrences in a text |
| Prefix Function | Hàm tiền tố | Longest border of every prefix |
| Border | Viền (prefix that is also a suffix) | Finding Borders |
| Period | Chu kỳ | Finding Periods / Repeating Substring |
| Z-function | Hàm Z | Prefix-match length at every position |
| Rolling Hash / String Hashing | Băm chuỗi | Probabilistic substring comparison |
| Trie | Cây tiền tố | Dictionary and prefix queries |
| Suffix Array | Mảng hậu tố | Lexicographically sorted suffixes |
| LCP Array | Mảng tiền tố chung dài nhất | LCP of adjacent suffixes |
| Suffix Automaton | Ô-tô-mát hậu tố | Substring membership / distinct substrings |
| Aho–Corasick | Thuật toán Aho–Corasick | Multiple pattern matching |
| Palindromic Tree (Eertree) | Cây palindrome | Count distinct palindromic substrings |
| Minimal Rotation | Phép xoay vòng nhỏ nhất | Lexicographically smallest cyclic rotation |
| Longest Common Subsequence (LCS) | Dãy con chung dài nhất | Two strings; not necessarily contiguous |
| Edit Distance | Khoảng cách chỉnh sửa | Character insertions, deletions, and replacements |

The English names follow the conventional terminology used in competitive-programming materials and task titles; they are not claimed to be an official unified glossary issued by ICPC, CSES, or Codeforces.

**Selection guide:** one pattern → KMP/Z; many patterns → Aho–Corasick; prefix dictionary → Trie; substring queries → hashing (if collision risk is acceptable) or suffix structures; palindromes → Manacher/Eertree; distinct substrings → Suffix Array + LCP or SAM; comparing/transforming two strings → DP.

---

# 4. Arrays, Sorting, Searching, and Range Techniques


~~~python
def suffix_array(s):
    n = len(s)
    sa = list(range(n))
    rank = [ord(ch) for ch in s]
    k = 1
    while k < n:
        sa.sort(key=lambda i: (rank[i], rank[i + k] if i + k < n else -1))
        new_rank = [0] * n
        for j in range(1, n):
            a, b = sa[j - 1], sa[j]
            prev = (rank[a], rank[a + k] if a + k < n else -1)
            cur = (rank[b], rank[b + k] if b + k < n else -1)
            new_rank[b] = new_rank[a] + (prev != cur)
        rank = new_rank
        if rank[sa[-1]] == n - 1:
            break
        k *= 2
    return sa
~~~

~~~python
def longest_palindrome_length(s):
    # Unique object sentinels avoid collisions with input characters.
    left_sentinel, separator, right_sentinel = object(), object(), object()
    t = [left_sentinel, separator]
    for ch in s:
        t.extend((ch, separator))
    t.append(right_sentinel)

    p = [0] * len(t)
    center = right = best = 0
    for i in range(1, len(t) - 1):
        mirror = 2 * center - i
        if i < right:
            p[i] = min(right - i, p[mirror])
        while t[i + 1 + p[i]] == t[i - 1 - p[i]]:
            p[i] += 1
        if i + p[i] > right:
            center, right = i, i + p[i]
        best = max(best, p[i])
    return best
~~~

~~~python
def count_distinct_substrings(s):
    transitions = [{}]
    link = [-1]
    length = [0]
    last = 0

    for ch in s:
        cur = len(transitions)
        transitions.append({})
        length.append(length[last] + 1)
        link.append(0)
        p = last
        while p != -1 and ch not in transitions[p]:
            transitions[p][ch] = cur
            p = link[p]
        if p == -1:
            link[cur] = 0
        else:
            q = transitions[p][ch]
            if length[p] + 1 == length[q]:
                link[cur] = q
            else:
                clone = len(transitions)
                transitions.append(transitions[q].copy())
                length.append(length[p] + 1)
                link.append(link[q])
                while p != -1 and transitions[p].get(ch) == q:
                    transitions[p][ch] = clone
                    p = link[p]
                link[q] = link[cur] = clone
        last = cur

    return sum(length[v] - length[link[v]]
               for v in range(1, len(length)))
~~~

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


~~~python
def two_sum_sorted(a, target):
    left, right = 0, len(a) - 1
    while left < right:
        total = a[left] + a[right]
        if total == target:
            return left, right
        if total < target:
            left += 1
        else:
            right -= 1
    return None


def longest_window_sum_at_most_k(a, k):
    left = total = best = 0
    for right, value in enumerate(a):
        total += value
        while left <= right and total > k:
            total -= a[left]
            left += 1
        best = max(best, right - left + 1)
    return best
~~~

## 4.7. Sliding window

Use a sliding window for contiguous subarrays when the window can be expanded or contracted while maintaining the required condition. For sums with non-negative elements, the window condition is monotonic. With negative values, prefix sums combined with a hash map or monotonic deque are often needed.


~~~python
from collections import deque


def sliding_window_minimum(a, k):
    if not 1 <= k <= len(a):
        raise ValueError("k must be between 1 and len(a)")
    dq = deque()
    result = []
    for i, value in enumerate(a):
        while dq and dq[0] <= i - k:
            dq.popleft()
        while dq and a[dq[-1]] >= value:
            dq.pop()
        dq.append(i)
        if i >= k - 1:
            result.append(a[dq[0]])
    return result
~~~

## 4.8. Meet in the middle

For `N` around 40, split the array into two halves, enumerate subset sums (`2^(N/2)`), and combine them using binary search or two pointers. This bridges full brute force and sum-indexed DP.


~~~python
from bisect import bisect_left


def subset_sums(values):
    sums = [0]
    for value in values:
        sums += [x + value for x in sums]
    return sums


def subset_sum_exists(a, target):
    mid = len(a) // 2
    left = subset_sums(a[:mid])
    right = sorted(subset_sums(a[mid:]))
    for x in left:
        pos = bisect_left(right, target - x)
        if pos < len(right) and right[pos] == target - x:
            return True
    return False
~~~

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


~~~python
def max_overlapping_intervals(intervals):
    events = []
    for start, end in intervals:
        if start > end:
            raise ValueError("start must not exceed end")
        if start == end:
            continue  # Empty half-open interval.
        events.append((start, 1))
        events.append((end, -1))
    events.sort()
    active = best = 0
    for _, delta in events:
        active += delta
        best = max(best, active)
    return best
~~~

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
        seen.add`x`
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


~~~python
import heapq

def activity_selection(intervals):
    chosen = []
    for start, end in sorted(intervals, key=lambda item: item[1]):
        if not chosen or start >= chosen[-1][1]:
            chosen.append((start, end))
    return chosen


~~~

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


~~~python
import heapq

def huffman_cost(weights):
    heap = list(weights)
    heapq.heapify(heap)
    total = 0
    while len(heap) > 1:
        a = heapq.heappop(heap)
        b = heapq.heappop(heap)
        merged = a + b
        total += merged
        heapq.heappush(heap, merged)
    return total
~~~

## 6.4. Proving a greedy algorithm

A locally attractive choice is not automatically correct. Look for:
- an exchange argument;
- a cut property;
- a matroid structure;
- an invariant showing that the local choice can be extended to an optimal solution.

---

# 7. Advanced Binary Search and Parametric Search


**Use case:** optimization problems built from local decisions, such as interval scheduling, minimum spanning trees, and Huffman coding. Use greedy only after proving an exchange argument, cut property, or matroid structure; see Sections 6.1 and 11.12 for implementations.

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


~~~python
def first_true(lo, hi, feasible):
    if not feasible(hi):
        raise ValueError("No feasible answer in the search interval")
    while lo < hi:
        mid = (lo + hi) // 2
        if feasible(mid):
            hi = mid
        else:
            lo = mid + 1
    return lo


def sqrt_binary_search(target, iterations=100):
    if target < 0:
        raise ValueError("target must be non-negative")
    lo, hi = 0.0, max(1.0, target)
    for _ in range(iterations):
        mid = (lo + hi) / 2
        if mid * mid >= target:
            hi = mid
        else:
            lo = mid
    return hi
~~~

## 7.4. Floating-point binary search

Stop after a fixed number of iterations or when `hi - lo <= eps`. Handle numerical precision and boundary conditions carefully.

---

# 8. Dynamic Programming


~~~python
def sqrt_binary_search(target, iterations=100):
    if target < 0:
        raise ValueError("target must be non-negative")
    lo, hi = 0.0, max(1.0, target)
    for _ in range(iterations):
        mid = (lo + hi) / 2
        if mid * mid >= target:
            hi = mid
        else:
            lo = mid
    return hi
~~~

## 8.1. Define states precisely

A state must answer a precise question. For example, `dp[i]` may represent the optimal answer for a prefix ending at `i`, but its meaning must be stated explicitly.


~~~python
# dp[s] is the minimum number of coins needed to make sum s.
def min_coins(coins, target):
    inf = target + 1
    dp = [inf] * (target + 1)
    dp[0] = 0
    for total in range(1, target + 1):
        for coin in coins:
            if coin <= total:
                dp[total] = min(dp[total], dp[total - coin] + 1)
    return -1 if dp[target] == inf else dp[target]
~~~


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
        tails.append`x`
    else:
        tails[i] = x
```

Complexity: `O(n log n)`. This computes the length. To reconstruct an actual subsequence, store predecessor and index information.

## 8.5. Longest Common Subsequence

The standard DP takes `O(nm)` time. For larger strings, consider bitset optimization, Hunt–Szymanski when matching character pairs are sparse, or specialized algorithms.


~~~python
def lcs_length(a, b):
    if len(b) > len(a):
        a, b = b, a
    dp = [0] * (len(b) + 1)
    for x in a:
        previous = 0
        for j, y in enumerate(b, 1):
            old = dp[j]
            dp[j] = previous + 1 if x == y else max(dp[j], dp[j - 1])
            previous = old
    return dp[-1]


~~~

## 8.6. Edit distance

The standard DP takes `O(nm)` time. Memory can be reduced to `O(min(n,m))` when only the distance is required and no edit script must be reconstructed.


~~~python
def edit_distance(a, b):
    if len(b) > len(a):
        a, b = b, a
    dp = list(range(len(b) + 1))
    for i, x in enumerate(a, 1):
        cur = [i] + [0] * len(b)
        for j, y in enumerate(b, 1):
            cost = 0 if x == y else 1
            cur[j] = min(dp[j] + 1, cur[j - 1] + 1, dp[j - 1] + cost)
        dp = cur
    return dp[-1]
~~~

## 8.7. Interval DP

States often have the form `dp[l][r]`, considering a split point k. Examples include matrix chain multiplication, merge-stones problems, and palindrome partitioning.


~~~python
def matrix_chain_min_cost(p):
    n = len(p) - 1
    if n <= 1:
        return 0
    inf = float("inf")
    dp = [[0] * n for _ in range(n)]
    for length in range(2, n + 1):
        for left in range(n - length + 1):
            right = left + length - 1
            dp[left][right] = inf
            for mid in range(left, right):
                cost = (dp[left][mid] + dp[mid + 1][right]
                        + p[left] * p[mid + 1] * p[right + 1])
                dp[left][right] = min(dp[left][right], cost)
    return dp[0][n - 1]
~~~

## 8.8. Tree DP

Compute subtree states in postorder. Each node combines information from its children. Distinguish ordinary rooted-tree DP from rerooting DP.


~~~python
def tree_max_independent_set(weights, graph, root=0):
    n = len(weights)
    parent = [-1] * n
    order = [root]
    parent[root] = root
    for v in order:
        for to in graph[v]:
            if to != parent[v]:
                parent[to] = v
                order.append(to)

    take = [0] * n
    skip = [0] * n
    for v in reversed(order):
        take[v] = weights[v]
        for to in graph[v]:
            if parent[to] == v:
                take[v] += skip[to]
                skip[v] += max(take[to], skip[to])
    return max(take[root], skip[root])
~~~

## 8.9. Bitmask DP

Use `dp[mask]` or `dp[mask][last]`. Common applications include TSP, assignment, and subset partitioning when N is small.


~~~python
def assignment_min_cost(cost):
    n = len(cost)
    dp = [float("inf")] * (1 << n)
    dp[0] = 0
    for mask in range(1 << n):
        worker = mask.bit_count()
        if worker == n:
            continue
        for job in range(n):
            if not (mask >> job) & 1:
                nxt = mask | (1 << job)
                dp[nxt] = min(dp[nxt], dp[mask] + cost[worker][job])
    return dp[-1]
~~~

## 8.10. Digit DP

Count integers in `[0, X]` satisfying digit constraints. Typical state dimensions include position, `tight`, `started`, and additional properties such as digit sum or frequency.


~~~python
from functools import lru_cache


def count_no_consecutive_ones`x`:
    if x < 0:
        return 0
    bits = bin`x`[2:]

    @lru_cache(None)
    def dp(pos, tight, previous_one):
        if pos == len(bits):
            return 1
        limit = int(bits[pos]) if tight else 1
        total = 0
        for bit in range(limit + 1):
            if previous_one and bit:
                continue
            total += dp(pos + 1, tight and bit == limit, bit == 1)
        return total

    return dp(0, True, False)
~~~

## 8.11. DP optimizations

| Technique | Typical required structure | What problems does it solve? |
|---|---|---|
| Divide-and-Conquer DP optimization | Optimal split positions are monotone; a common recurrence is \(dp[i][j] = \min_{k < j}(dp[i-1][k] + C(k,j))\). | Partitioning an array into `K` contiguous groups or segments to minimize total cost, when the optimal split point moves monotonically with the endpoint. |
| Knuth optimization | Interval DP satisfying \(opt[l][r-1] \le opt[l][r] \le opt[l+1][r]\), usually supported by a quadrangle inequality. | Ordered merging problems, such as optimally merging adjacent intervals or finding the minimum cost of combining/parenthesizing intervals when Knuth's conditions hold. |
| Convex Hull Trick | The transition becomes a minimum/maximum query over linear functions `mx+b`. | DP of the form \(dp[i] = \min_j(m_jx_i+b_j)\): each previous state contributes a line, and the current state queries the best line at `x_i`. |
| Li Chao Tree | Insert lines and query min/max at `x`; slopes and query coordinates need not be monotone. | Line-based DP like Convex Hull Trick when lines are inserted and query points arrive in arbitrary order over a known `x`-domain. |
| Monotone queue optimization | Candidates can be permanently discarded by monotonicity; typically a sliding-window minimum or maximum. | DP such as \(dp[i] = a[i] + \min_{j \in [i-W,i)}dp[j]\), or its maximum variant, when each candidate enters and leaves the window once. |
| SMAWK | A totally monotone matrix where the minimum or maximum of each row or column is required. | Finding the best split for many DP states when the transition-cost matrix is totally monotone, without scanning every matrix entry. |
| Bitset DP | Reachable states or subsets are encoded as bits; shifts and OR process many states in parallel. | Subset sum, boolean knapsack, reachable-sum queries, reachability on a small universe, and set-based DP when the state domain fits in a bitset. |

Do not apply an optimization merely because the recurrence looks familiar. Verify its mathematical assumptions.

---


~~~python
# D&C DP: prev[k] + cost(k, j), assuming optimal split points are monotone.
def compute_layer_dnc(prev, n, cost, inf=float("inf")):
    cur = [inf] * (n + 1)
    def solve(left, right, opt_left, opt_right):
        if left > right:
            return
        mid = (left + right) // 2
        best, best_k = inf, -1
        for k in range(opt_left, min(mid - 1, opt_right) + 1):
            value = prev[k] + cost(k, mid)
            if value < best:
                best, best_k = value, k
        cur[mid] = best
        if best_k != -1:
            solve(left, mid - 1, opt_left, best_k)
            solve(mid + 1, right, best_k, opt_right)
    solve(1, n, 0, n - 1)
    return cur


# Knuth optimization: minimum cost to merge adjacent non-negative weights.
def knuth_optimal_merge(weights):
    n = len(weights)
    if n <= 1:
        return 0
    pref = [0]
    for w in weights:
        pref.append(pref[-1] + w)
    dp = [[0] * n for _ in range(n)]
    opt = [[0] * n for _ in range(n)]
    for i in range(n):
        opt[i][i] = i
    for length in range(2, n + 1):
        for l in range(n - length + 1):
            r = l + length - 1
            lo, hi = opt[l][r - 1], min(r - 1, opt[l + 1][r])
            total = pref[r + 1] - pref[l]
            best, best_k = float("inf"), lo
            for k in range(lo, hi + 1):
                v = dp[l][k] + dp[k + 1][r] + total
                if v < best:
                    best, best_k = v, k
            dp[l][r], opt[l][r] = best, best_k
    return dp[0][n - 1]


# Monotone CHT for min queries: add slopes decreasing, query x increasing.
from collections import deque
class MonotoneMinHull:
    def __init__(self):
        self.lines = deque()
    @staticmethod
    def val(line, x):
        return line[0] * x + line[1]
    def add(self, m, b):
        if self.lines and self.lines[-1][0] == m:
            if self.lines[-1][1] <= b:
                return
            self.lines.pop()
        while len(self.lines) >= 2:
            m1, b1 = self.lines[-2]
            m2, b2 = self.lines[-1]
            if (b2 - b1) * (m2 - m) >= (b - b2) * (m1 - m2):
                self.lines.pop()
            else:
                break
        self.lines.append((m, b))
    def query(self, x):
        if not self.lines:
            raise ValueError("empty hull")
        while len(self.lines) > 1 and self.val(self.lines[1], x) <= self.val(self.lines[0], x):
            self.lines.popleft()
        return self.val(self.lines[0], x)


# Li Chao tree: arbitrary line insertion and query order on declared x values.
class LiChaoMin:
    def __init__(self, xs):
        self.xs = sorted(set(xs))
        self.n = len(self.xs)
        self.tree = [None] * max(1, 4 * self.n)
    def value(self, line, i):
        return line[0] * self.xs[i] + line[1]
    def add_line(self, m, b):
        if self.n:
            self._add((m, b), 1, 0, self.n - 1)
    def _add(self, line, node, l, r):
        if self.tree[node] is None:
            self.tree[node] = line
            return
        mid = (l + r) // 2
        if self.value(line, mid) < self.value(self.tree[node], mid):
            self.tree[node], line = line, self.tree[node]
        if l == r:
            return
        if self.value(line, l) < self.value(self.tree[node], l):
            self._add(line, node * 2, l, mid)
        elif self.value(line, r) < self.value(self.tree[node], r):
            self._add(line, node * 2 + 1, mid + 1, r)
    def query(self, x):
        from bisect import bisect_left
        i = bisect_left(self.xs, x)
        if i == self.n or self.xs[i] != x:
            raise ValueError("x is outside the declared coordinate set")
        node, l, r, ans = 1, 0, self.n - 1, float("inf")
        while l <= r:
            line = self.tree[node]
            if line is not None:
                ans = min(ans, self.value(line, i))
            if l == r:
                break
            mid = (l + r) // 2
            if i <= mid:
                node, r = node * 2, mid
            else:
                node, l = node * 2 + 1, mid + 1
        return ans


# Sliding-window DP: dp[i] = cost[i-1] + min(dp[j]) for i-W <= j < i.
def sliding_window_min_dp(cost, window):
    from collections import deque
    if window <= 0:
        raise ValueError("window must be positive")
    dp = [float("inf")] * (len(cost) + 1)
    dp[0] = 0
    q = deque([0])
    for i in range(1, len(dp)):
        while q and q[0] < i - window:
            q.popleft()
        dp[i] = dp[q[0]] + cost[i - 1]
        while q and dp[q[-1]] >= dp[i]:
            q.pop()
        q.append(i)
    return dp[-1]


# SMAWK row minima for a totally monotone matrix.
def smawk_row_minima(rows, cols, value):
    if not rows:
        return {}
    reduced = []
    for col in cols:
        while reduced and value(rows[len(reduced) - 1], col) < value(rows[len(reduced) - 1], reduced[-1]):
            reduced.pop()
        if len(reduced) < len(rows):
            reduced.append(col)
    ans = smawk_row_minima(rows[1::2], reduced, value)
    pos = {col: i for i, col in enumerate(reduced)}
    for i in range(0, len(rows), 2):
        row = rows[i]
        lo = 0 if i == 0 else pos[ans[rows[i - 1]]]
        hi = len(reduced) - 1 if i + 1 == len(rows) else pos[ans[rows[i + 1]]]
        best = reduced[lo]
        for j in range(lo + 1, hi + 1):
            if value(row, reduced[j]) < value(row, best):
                best = reduced[j]
        ans[row] = best
    return ans


# Bitset subset sum; values and target must be non-negative integers.
def subset_sum_bitset(values, target):
    bits = 1
    mask = (1 << (target + 1)) - 1
    for x in values:
        if x < 0:
            raise ValueError("values must be non-negative")
        bits = (bits | (bits << x)) & mask
    return bool((bits >> target) & 1)
~~~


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


~~~python
from collections import deque
import heapq

### Stack: append / pop at the end, amortized O(1).
stack = []
stack.append(10)
stack.append(20)
top = stack.pop()

### Queue: append at the right, pop from the left, O(1).
queue = deque([1, 2])
queue.append(3)
first = queue.popleft()

### Deque: efficient operations at both ends.
dq = deque([2, 3])
dq.appendleft(1)
dq.append(4)
leftmost = dq.popleft()
rightmost = dq.pop()

### Min-heap: push and pop take O(log n).
heap = [7, 2, 5]
heapq.heapify(heap)
heapq.heappush(heap, 1)
smallest = heapq.heappop(heap)
~~~

~~~python
from collections import deque


def sliding_window_minimum(a, k):
    if not 1 <= k <= len(a):
        raise ValueError("k must be between 1 and len(a)")
    dq = deque()
    result = []
    for i, value in enumerate(a):
        while dq and dq[0] <= i - k:
            dq.popleft()
        while dq and a[dq[-1]] >= value:
            dq.pop()
        dq.append(i)
        if i >= k - 1:
            result.append(a[dq[0]])
    return result
~~~

## 10.2. Heap

Python's `heapq` is a min-heap. Applications include Dijkstra, scheduling, k smallest/largest elements, and Huffman coding.


~~~python
from collections import deque
import heapq

# Stack: append / pop at the end, amortized O(1).
stack = []
stack.append(10)
stack.append(20)
top = stack.pop()

# Queue: append at the right, pop from the left, O(1).
queue = deque([1, 2])
queue.append(3)
first = queue.popleft()

# Deque: efficient operations at both ends.
dq = deque([2, 3])
dq.appendleft(1)
dq.append(4)
leftmost = dq.popleft()
rightmost = dq.pop()

# Min-heap: push and pop take O(log n).
heap = [7, 2, 5]
heapq.heapify(heap)
heapq.heappush(heap, 1)
smallest = heapq.heappop(heap)
~~~

## 10.3. Monotonic stack

Each element enters and leaves the stack at most once, giving O(n) total time. Applications include next greater/smaller element, largest histogram rectangle, and contribution counting.


~~~python
def next_greater_values(a):
    ans = [-1] * len(a)
    stack = []
    for i, value in enumerate(a):
        while stack and a[stack[-1]] < value:
            ans[stack.pop()] = value
        stack.append(i)
    return ans
~~~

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


~~~python
class Fenwick:
    def __init__(self, n):
        self.n = n
        self.bit = [0] * (n + 1)

    def add(self, index, delta):
        i = index + 1
        while i <= self.n:
            self.bit[i] += delta
            i += i & -i

    def prefix_sum(self, end):
        result = 0
        i = end
        while i:
            result += self.bit[i]
            i -= i & -i
        return result

    def range_sum(self, left, right):
        return self.prefix_sum(right) - self.prefix_sum(left)
~~~

## 10.6. Segment Tree

Supports range queries and point updates in `O(log n)`. The merge operation must be associative, such as sum, min, max, or gcd.


~~~python
class LazySegmentTree:
    def __init__(self, values):
        self.n = len(values)
        self.tree = [0] * max(1, 4 * self.n)
        self.lazy = [0] * max(1, 4 * self.n)
        if self.n:
            self._build(1, 0, self.n, values)

    def _build(self, v, l, r, a):
        if r - l == 1:
            self.tree[v] = a[l]
            return
        m = (l + r) // 2
        self._build(v * 2, l, m, a)
        self._build(v * 2 + 1, m, r, a)
        self.tree[v] = self.tree[v * 2] + self.tree[v * 2 + 1]

    def _apply(self, v, l, r, x):
        self.tree[v] += (r - l) * x
        self.lazy[v] += x

    def _push(self, v, l, r):
        if self.lazy[v] and r - l > 1:
            m = (l + r) // 2
            self._apply(v * 2, l, m, self.lazy[v])
            self._apply(v * 2 + 1, m, r, self.lazy[v])
            self.lazy[v] = 0

    def add(self, ql, qr, x):
        if not (0 <= ql <= qr <= self.n):
            raise IndexError("invalid range")
        if ql < qr:
            self._add(1, 0, self.n, ql, qr, x)

    def _add(self, v, l, r, ql, qr, x):
        if ql <= l and r <= qr:
            self._apply(v, l, r, x)
            return
        self._push(v, l, r)
        m = (l + r) // 2
        if ql < m:
            self._add(v * 2, l, m, ql, qr, x)
        if m < qr:
            self._add(v * 2 + 1, m, r, ql, qr, x)
        self.tree[v] = self.tree[v * 2] + self.tree[v * 2 + 1]

    def sum(self, ql, qr):
        if not (0 <= ql <= qr <= self.n):
            raise IndexError("invalid range")
        return self._sum(1, 0, self.n, ql, qr) if ql < qr else 0

    def _sum(self, v, l, r, ql, qr):
        if ql <= l and r <= qr:
            return self.tree[v]
        self._push(v, l, r)
        m = (l + r) // 2
        ans = 0
        if ql < m:
            ans += self._sum(v * 2, l, m, ql, qr)
        if m < qr:
            ans += self._sum(v * 2 + 1, m, r, ql, qr)
        return ans
~~~

## 10.7. Lazy Propagation

Store a lazy tag at a node to postpone applying an update to its children. Range updates and range queries are commonly supported in `O(log n)`, but tag composition depends on the update operation.


~~~python
class LazySegmentTree:
    def __init__(self, values):
        self.n = len(values)
        self.tree = [0] * max(1, 4 * self.n)
        self.lazy = [0] * max(1, 4 * self.n)
        if self.n:
            self._build(1, 0, self.n, values)

    def _build(self, v, l, r, a):
        if r - l == 1:
            self.tree[v] = a[l]
            return
        m = (l + r) // 2
        self._build(v * 2, l, m, a)
        self._build(v * 2 + 1, m, r, a)
        self.tree[v] = self.tree[v * 2] + self.tree[v * 2 + 1]

    def _apply(self, v, l, r, x):
        self.tree[v] += (r - l) * x
        self.lazy[v] += x

    def _push(self, v, l, r):
        if self.lazy[v] and r - l > 1:
            m = (l + r) // 2
            self._apply(v * 2, l, m, self.lazy[v])
            self._apply(v * 2 + 1, m, r, self.lazy[v])
            self.lazy[v] = 0

    def add(self, ql, qr, x):
        if not (0 <= ql <= qr <= self.n):
            raise IndexError("invalid range")
        if ql < qr:
            self._add(1, 0, self.n, ql, qr, x)

    def _add(self, v, l, r, ql, qr, x):
        if ql <= l and r <= qr:
            self._apply(v, l, r, x)
            return
        self._push(v, l, r)
        m = (l + r) // 2
        if ql < m:
            self._add(v * 2, l, m, ql, qr, x)
        if m < qr:
            self._add(v * 2 + 1, m, r, ql, qr, x)
        self.tree[v] = self.tree[v * 2] + self.tree[v * 2 + 1]

    def sum(self, ql, qr):
        if not (0 <= ql <= qr <= self.n):
            raise IndexError("invalid range")
        return self._sum(1, 0, self.n, ql, qr) if ql < qr else 0

    def _sum(self, v, l, r, ql, qr):
        if ql <= l and r <= qr:
            return self.tree[v]
        self._push(v, l, r)
        m = (l + r) // 2
        ans = 0
        if ql < m:
            ans += self._sum(v * 2, l, m, ql, qr)
        if m < qr:
            ans += self._sum(v * 2 + 1, m, r, ql, qr)
        return ans
~~~

## 10.8. Sparse Table

For a static array with no updates, idempotent operations such as min, max, and gcd can be queried in O(1) after O(n log n) preprocessing. The overlapping sparse-table trick does not provide O(1) range sums because addition is not idempotent.


~~~python
class SparseTableMin:
    def __init__(self, a):
        if not a:
            raise ValueError("array must not be empty")
        n = len(a)
        self.logs = [0] * (n + 1)
        for i in range(2, n + 1):
            self.logs[i] = self.logs[i // 2] + 1
        self.st = [a[:]]
        k = 1
        while (1 << k) <= n:
            prev = self.st[-1]
            span = 1 << (k - 1)
            self.st.append([
                min(prev[i], prev[i + span])
                for i in range(n - (1 << k) + 1)
            ])
            k += 1

    def query(self, left, right):
        if not (0 <= left < right <= len(self.st[0])):
            raise IndexError("invalid or empty range")
        k = self.logs[right - left]
        return min(self.st[k][left],
                   self.st[k][right - (1 << k)])
~~~

## 10.9. Square-root decomposition

Partition the array into blocks of approximately √n elements. It is relatively easy to implement and useful when the query/update structure fits block processing.


~~~python
from math import isqrt


class SqrtRangeSum:
    def __init__(self, a):
        self.a = list(a)
        self.block = max(1, isqrt(len(a)) + 1)
        self.sums = [0] * ((len(a) + self.block - 1) // self.block)
        for i, x in enumerate(a):
            self.sums[i // self.block] += x

    def add(self, i, delta):
        self.a[i] += delta
        self.sums[i // self.block] += delta

    def query(self, left, right):
        result = 0
        while left < right and left % self.block:
            result += self.a[left]
            left += 1
        while left + self.block <= right:
            result += self.sums[left // self.block]
            left += self.block
        while left < right:
            result += self.a[left]
            left += 1
        return result
~~~

## 10.10. Ordered sets and order statistics

Python has no built-in balanced ordered set. Options include:
- coordinate compression with a Fenwick or segment tree;
- `sortedcontainers`, if external libraries are allowed;
- a custom treap;
- a balanced BST in C++ when the contest language permits it.

---

# 11. Graph Algorithms


~~~python
from bisect import bisect_left


class OrderStatisticMultiset:
    def __init__(self, possible_values):
        self.values = sorted(set(possible_values))
        self.bit = Fenwick(len(self.values))
        self.size = 0

    def add(self, value, delta=1):
        i = bisect_left(self.values, value)
        if i == len(self.values) or self.values[i] != value:
            raise ValueError("value was not included in compression")
        current = self.bit.range_sum(i, i + 1)
        if current + delta < 0:
            raise ValueError("cannot remove a missing element")
        self.bit.add(i, delta)
        self.size += delta

    def kth(self, k):
        # 0-based order statistic
        if not 0 <= k < self.size:
            raise IndexError("k is outside the multiset")
        idx = 0
        step = 1 << (len(self.values).bit_length() - 1)
        while step:
            nxt = idx + step
            if nxt <= len(self.values) and self.bit.bit[nxt] <= k:
                idx = nxt
                k -= self.bit.bit[nxt]
            step >>= 1
        return self.values[idx]
~~~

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


~~~python
from collections import deque

def zero_one_bfs(graph, source):
    inf = 10**30
    dist = [inf] * len(graph)
    dist[source] = 0
    dq = deque([source])
    while dq:
        v = dq.popleft()
        for to, w in graph[v]:
            if w not in (0, 1):
                raise ValueError("edge weights must be 0 or 1")
            nd = dist[v] + w
            if nd < dist[to]:
                dist[to] = nd
                (dq.appendleft if w == 0 else dq.append)(to)
    return dist


~~~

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


~~~python
from collections import deque

def bellman_ford(n, edges, source):
    inf = float("inf")
    dist = [inf] * n
    dist[source] = 0
    for _ in range(n - 1):
        changed = False
        for u, v, w in edges:
            if dist[u] != inf and dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                changed = True
        if not changed:
            break
    for u, v, w in edges:
        if dist[u] != inf and dist[u] + w < dist[v]:
            raise ValueError("reachable negative cycle")
    return dist


~~~

## 11.7. Floyd–Warshall

All-pairs shortest paths in `O(V^3)` time and `O(V^2)` memory. Suitable for small graphs.


~~~python
from collections import deque

def floyd_warshall(dist):
    d = [row[:] for row in dist]
    n = len(d)
    for k in range(n):
        for i in range(n):
            if d[i][k] == float("inf"):
                continue
            for j in range(n):
                d[i][j] = min(d[i][j], d[i][k] + d[k][j])
    return d
~~~

## 11.8. Shortest and longest paths in a DAG

Topologically sort the graph and relax edges in topological order. Complexity: `O(V+E)`. Negative edge weights are safe because a DAG has no directed cycles.


~~~python
from collections import deque

def dag_shortest_paths(graph, source):
    dist = [float("inf")] * len(graph)
    dist[source] = 0
    for u in topological_order(graph):
        if dist[u] != float("inf"):
            for v, w in graph[u]:
                dist[v] = min(dist[v], dist[u] + w)
    return dist
~~~

## 11.9. Topological sorting

Use Kahn's algorithm with indegrees or DFS. If fewer than V vertices are output, the directed graph contains a cycle.


~~~python
from collections import deque

def topological_order(graph):
    n = len(graph)
    indeg = [0] * n
    for u in range(n):
        for v, _ in graph[u]:
            indeg[v] += 1
    q = deque(v for v in range(n) if indeg[v] == 0)
    order = []
    while q:
        u = q.popleft()
        order.append(u)
        for v, _ in graph[u]:
            indeg[v] -= 1
            if indeg[v] == 0:
                q.append(v)
    if len(order) != n:
        raise ValueError("directed cycle")
    return order


~~~

## 11.10. Strongly Connected Components

- Kosaraju: two DFS passes, `O(V+E)`.
- Tarjan: one DFS with discovery and low-link values, `O(V+E)`.


~~~python
def kosaraju_scc(graph):
    n = len(graph)
    rev = [[] for _ in range(n)]
    for u in range(n):
        for v in graph[u]:
            rev[v].append(u)

    seen = [False] * n
    order = []
    for start in range(n):
        if seen[start]:
            continue
        seen[start] = True
        stack = [(start, 0)]
        while stack:
            v, i = stack[-1]
            if i < len(graph[v]):
                to = graph[v][i]
                stack[-1] = (v, i + 1)
                if not seen[to]:
                    seen[to] = True
                    stack.append((to, 0))
            else:
                order.append(v)
                stack.pop()

    comp = [-1] * n
    cid = 0
    for start in reversed(order):
        if comp[start] != -1:
            continue
        comp[start] = cid
        stack = [start]
        while stack:
            v = stack.pop()
            for to in rev[v]:
                if comp[to] == -1:
                    comp[to] = cid
                    stack.append(to)
        cid += 1
    return comp, cid
~~~

## 11.11. Bridges and articulation points

Use DFS discovery times and low-link values to identify bridges and articulation points in an undirected graph.


~~~python
def bridges_and_articulation_points(n, edges):
    graph = [[] for _ in range(n)]
    for eid, (u, v) in enumerate(edges):
        graph[u].append((v, eid))
        graph[v].append((u, eid))

    tin = [-1] * n
    low = [0] * n
    parent = [-1] * n
    parent_edge = [-1] * n
    children = [0] * n
    articulation = [False] * n
    bridges = []
    timer = 0

    for root in range(n):
        if tin[root] != -1:
            continue
        tin[root] = low[root] = timer
        timer += 1
        stack = [(root, 0)]
        while stack:
            v, i = stack[-1]
            if i < len(graph[v]):
                to, eid = graph[v][i]
                stack[-1] = (v, i + 1)
                if eid == parent_edge[v]:
                    continue
                if tin[to] == -1:
                    parent[to] = v
                    parent_edge[to] = eid
                    children[v] += 1
                    tin[to] = low[to] = timer
                    timer += 1
                    stack.append((to, 0))
                else:
                    low[v] = min(low[v], tin[to])
            else:
                stack.pop()
                p = parent[v]
                if p != -1:
                    low[p] = min(low[p], low[v])
                    if low[v] > tin[p]:
                        bridges.append(parent_edge[v])
                    if parent[p] != -1 and low[v] >= tin[p]:
                        articulation[p] = True
                elif children[v] > 1:
                    articulation[v] = True
    return bridges, [v for v in range(n) if articulation[v]]
~~~

## 11.12. Minimum Spanning Tree

- Kruskal: sort edges and use DSU, `O(E log E)`.
- Prim: priority queue, commonly `O(E log V)` with adjacency lists.
- Choose based on the graph representation and density.


~~~python
class DSU:
    def __init__(self, n):
        self.parent = list(range(n))
        self.size = [1] * n

    def find(self, x):
        while self.parent[x] != x:
            self.parent[x] = self.parent[self.parent[x]]
            x = self.parent[x]
        return x

    def union(self, a, b):
        a, b = self.find(a), self.find(b)
        if a == b:
            return False
        if self.size[a] < self.size[b]:
            a, b = b, a
        self.parent[b] = a
        self.size[a] += self.size[b]
        return True


def kruskal(n, edges):
    dsu = DSU(n)
    total = used = 0
    for u, v, w in sorted(edges, key=lambda e: e[2]):
        if dsu.union(u, v):
            total += w
            used += 1
    return total if used == n - 1 else None
~~~

## 11.13. Maximum flow and minimum cut

- Edmonds–Karp: `O(VE^2)`, conceptually straightforward.
- Dinic: often faster; general worst-case `O(V^2E)`, with better behavior on many graph families.
- Push–Relabel: strong practical performance on many flow instances.
- Min-cost max-flow: successive shortest augmenting paths with potentials; negative costs require careful handling.


~~~python
from collections import deque
import sys

sys.setrecursionlimit(1_000_000)  # DFS in a residual network may be deep.


class Dinic:
    def __init__(self, n):
        self.n = n
        self.g = [[] for _ in range(n)]

    def add_edge(self, u, v, cap):
        fwd = [v, cap, None]
        rev = [u, 0, fwd]
        fwd[2] = rev
        self.g[u].append(fwd)
        self.g[v].append(rev)

    def max_flow(self, source, sink):
        flow = 0
        while True:
            level = [-1] * self.n
            level[source] = 0
            q = deque([source])
            while q:
                v = q.popleft()
                for to, cap, rev in self.g[v]:
                    if cap > 0 and level[to] < 0:
                        level[to] = level[v] + 1
                        q.append(to)
            if level[sink] < 0:
                return flow
            ptr = [0] * self.n

            def dfs(v, pushed):
                if v == sink:
                    return pushed
                while ptr[v] < len(self.g[v]):
                    edge = self.g[v][ptr[v]]
                    to, cap, rev = edge
                    if cap > 0 and level[to] == level[v] + 1:
                        sent = dfs(to, min(pushed, cap))
                        if sent:
                            edge[1] -= sent
                            rev[1] += sent
                            return sent
                    ptr[v] += 1
                return 0

            while True:
                sent = dfs(source, 10**30)
                if not sent:
                    break
                flow += sent
~~~

## 11.14. Matching

- Bipartite matching: Kuhn's algorithm in O(VE) for moderate instances; Hopcroft–Karp in `O(E√V)`.
- Hungarian algorithm: assignment problem in O(n³).
- Flow reductions: useful for capacity-constrained or more complex matching problems.


~~~python
import sys
from collections import deque

sys.setrecursionlimit(1_000_000)


def hopcroft_karp(graph, n_right):
    n_left = len(graph)
    pair_left = [-1] * n_left
    pair_right = [-1] * n_right
    dist = [0] * n_left
    inf = 10**30

    shortest = [inf]

    def bfs():
        q = deque()
        found = inf
        for u in range(n_left):
            if pair_left[u] == -1:
                dist[u] = 0
                q.append(u)
            else:
                dist[u] = inf
        while q:
            u = q.popleft()
            if dist[u] >= found:
                continue
            for v in graph[u]:
                nxt = pair_right[v]
                if nxt == -1:
                    found = dist[u] + 1
                elif dist[nxt] == inf:
                    dist[nxt] = dist[u] + 1
                    q.append(nxt)
        shortest[0] = found
        return found != inf

    def dfs(u):
        for v in graph[u]:
            nxt = pair_right[v]
            if ((nxt == -1 and dist[u] + 1 == shortest[0]) or
                    (nxt != -1 and dist[nxt] == dist[u] + 1 and dfs(nxt))):
                pair_left[u] = v
                pair_right[v] = u
                return True
        dist[u] = inf
        return False

    matching = 0
    while bfs():
        for u in range(n_left):
            if pair_left[u] == -1 and dfs(u):
                matching += 1
    return matching, pair_left
~~~

## 11.15. Eulerian paths and circuits

Hierholzer's algorithm runs in `O(V+E)`. Verify degree conditions and connectivity among vertices with edges.


~~~python
def euler_trail_undirected(n, edges):
    if not edges:
        return [0] if n else []
    graph = [[] for _ in range(n)]
    degree = [0] * n
    for eid, (u, v) in enumerate(edges):
        graph[u].append((v, eid))
        graph[v].append((u, eid))
        degree[u] += 1
        degree[v] += 1
    odd = [v for v in range(n) if degree[v] % 2]
    if len(odd) not in (0, 2):
        return None
    start = odd[0] if odd else next(v for v in range(n) if degree[v])
    used = [False] * len(edges)
    ptr = [0] * n
    stack, path = [start], []
    while stack:
        v = stack[-1]
        while ptr[v] < len(graph[v]) and used[graph[v][ptr[v]][1]]:
            ptr[v] += 1
        if ptr[v] == len(graph[v]):
            path.append(stack.pop())
        else:
            to, eid = graph[v][ptr[v]]
            ptr[v] += 1
            if not used[eid]:
                used[eid] = True
                stack.append(to)
    return path[::-1] if len(path) == len(edges) + 1 else None
~~~

~~~python
def euler_trail_directed(n, edges):
    if not edges:
        return [0] if n else []
    graph = [[] for _ in range(n)]
    indeg = [0] * n
    outdeg = [0] * n
    for eid, (u, v) in enumerate(edges):
        graph[u].append((v, eid))
        outdeg[u] += 1
        indeg[v] += 1

    starts = [v for v in range(n) if outdeg[v] - indeg[v] == 1]
    ends = [v for v in range(n) if indeg[v] - outdeg[v] == 1]
    if not ((len(starts) == len(ends) == 1) or
            (len(starts) == len(ends) == 0)):
        return None
    if any(abs(outdeg[v] - indeg[v]) > 1 for v in range(n)):
        return None

    start = starts[0] if starts else next(
        (v for v in range(n) if outdeg[v]), 0
    )
    ptr = [0] * n
    stack, path = [start], []
    while stack:
        v = stack[-1]
        if ptr[v] == len(graph[v]):
            path.append(stack.pop())
        else:
            to, _ = graph[v][ptr[v]]
            ptr[v] += 1
            stack.append(to)
    path.reverse()
    return path if len(path) == len(edges) + 1 else None
~~~

## 11.16. 2-SAT

Represent each Boolean variable by two literals, x and ¬x. A clause `(a OR b)` adds implications `¬a -> b` and `¬b -> a`. Compute SCCs; if x and ¬x belong to the same SCC, the formula is unsatisfiable.

---

# 12. Trees and Tree Queries


~~~python
def solve_2sat(n, clauses):
    graph = [[] for _ in range(2 * n)]

    def node(lit):
        return 2 * (abs(lit) - 1) + (lit < 0)

    for a, b in clauses:
        u, v = node(a), node(b)
        graph[u ^ 1].append(v)
        graph[v ^ 1].append(u)

    comp, _ = kosaraju_scc(graph)
    answer = [False] * n
    for i in range(n):
        if comp[2 * i] == comp[2 * i + 1]:
            return None
        answer[i] = comp[2 * i] > comp[2 * i + 1]
    return answer
~~~

## 12.1. Tree traversal

Use DFS or BFS to compute parents, depths, and subtree sizes. For large trees in Python, iterative DFS is safer.


~~~python
class TreeLCA:
    def __init__(self, graph, root=0):
        n = len(graph)
        self.depth = [0] * n
        self.tin = [0] * n
        self.tout = [0] * n
        self.order = []
        parent = [-1] * n
        parent[root] = root
        timer = 0
        stack = [(root, 0)]
        self.tin[root] = timer
        self.order.append(root)
        timer += 1

        while stack:
            v, i = stack[-1]
            if i < len(graph[v]):
                to = graph[v][i]
                stack[-1] = (v, i + 1)
                if to == parent[v]:
                    continue
                parent[to] = v
                self.depth[to] = self.depth[v] + 1
                self.tin[to] = timer
                self.order.append(to)
                timer += 1
                stack.append((to, 0))
            else:
                self.tout[v] = timer
                stack.pop()

        self.log = max(1, n.bit_length())
        self.up = [parent]
        for _ in range(1, self.log):
            prev = self.up[-1]
            self.up.append([prev[prev[v]] for v in range(n)])

    def lca(self, a, b):
        if self.depth[a] < self.depth[b]:
            a, b = b, a
        diff = self.depth[a] - self.depth[b]
        for k in range(self.log):
            if diff >> k & 1:
                a = self.up[k][a]
        if a == b:
            return a
        for k in range(self.log - 1, -1, -1):
            if self.up[k][a] != self.up[k][b]:
                a, b = self.up[k][a], self.up[k][b]
        return self.up[0][a]
~~~

## 12.2. Binary lifting and LCA

Precompute `up[k][v]`, the ancestor of v at distance `2^k`. LCA queries take `O(log n)` after `O(n log n)` preprocessing.


~~~python
class TreeLCA:
    def __init__(self, graph, root=0):
        n = len(graph)
        self.depth = [0] * n
        self.tin = [0] * n
        self.tout = [0] * n
        self.order = []
        parent = [-1] * n
        parent[root] = root
        timer = 0
        stack = [(root, 0)]
        self.tin[root] = timer
        self.order.append(root)
        timer += 1

        while stack:
            v, i = stack[-1]
            if i < len(graph[v]):
                to = graph[v][i]
                stack[-1] = (v, i + 1)
                if to == parent[v]:
                    continue
                parent[to] = v
                self.depth[to] = self.depth[v] + 1
                self.tin[to] = timer
                self.order.append(to)
                timer += 1
                stack.append((to, 0))
            else:
                self.tout[v] = timer
                stack.pop()

        self.log = max(1, n.bit_length())
        self.up = [parent]
        for _ in range(1, self.log):
            prev = self.up[-1]
            self.up.append([prev[prev[v]] for v in range(n)])

    def lca(self, a, b):
        if self.depth[a] < self.depth[b]:
            a, b = b, a
        diff = self.depth[a] - self.depth[b]
        for k in range(self.log):
            if diff >> k & 1:
                a = self.up[k][a]
        if a == b:
            return a
        for k in range(self.log - 1, -1, -1):
            if self.up[k][a] != self.up[k][b]:
                a, b = self.up[k][a], self.up[k][b]
        return self.up[0][a]
~~~

## 12.3. Euler Tour

Assign `tin[v]` and `tout[v]`. The subtree of v becomes a contiguous interval in DFS order, allowing Fenwick or segment-tree queries.


~~~python
class TreeLCA:
    def __init__(self, graph, root=0):
        n = len(graph)
        self.depth = [0] * n
        self.tin = [0] * n
        self.tout = [0] * n
        self.order = []
        parent = [-1] * n
        parent[root] = root
        timer = 0
        stack = [(root, 0)]
        self.tin[root] = timer
        self.order.append(root)
        timer += 1

        while stack:
            v, i = stack[-1]
            if i < len(graph[v]):
                to = graph[v][i]
                stack[-1] = (v, i + 1)
                if to == parent[v]:
                    continue
                parent[to] = v
                self.depth[to] = self.depth[v] + 1
                self.tin[to] = timer
                self.order.append(to)
                timer += 1
                stack.append((to, 0))
            else:
                self.tout[v] = timer
                stack.pop()

        self.log = max(1, n.bit_length())
        self.up = [parent]
        for _ in range(1, self.log):
            prev = self.up[-1]
            self.up.append([prev[prev[v]] for v in range(n)])

    def lca(self, a, b):
        if self.depth[a] < self.depth[b]:
            a, b = b, a
        diff = self.depth[a] - self.depth[b]
        for k in range(self.log):
            if diff >> k & 1:
                a = self.up[k][a]
        if a == b:
            return a
        for k in range(self.log - 1, -1, -1):
            if self.up[k][a] != self.up[k][b]:
                a, b = self.up[k][a], self.up[k][b]
        return self.up[0][a]
~~~

## 12.4. Rerooting DP

Use two passes:
1. Compute child-to-parent contributions in postorder.
2. Propagate parent-to-child information, excluding the child's own contribution and adding information from the rest of the tree.


~~~python
def sum_distances_all_roots(graph, root=0):
    n = len(graph)
    parent = [-1] * n
    depth = [0] * n
    order = [root]
    parent[root] = root
    for v in order:
        for to in graph[v]:
            if to != parent[v]:
                parent[to] = v
                depth[to] = depth[v] + 1
                order.append(to)

    size = [1] * n
    for v in reversed(order[1:]):
        size[parent[v]] += size[v]

    answer = [0] * n
    answer[root] = sum(depth)
    for v in order[1:]:
        p = parent[v]
        answer[v] = answer[p] + n - 2 * size[v]
    return answer
~~~

## 12.5. Heavy-Light Decomposition

Split tree paths into O(log n) heavy chains. Combine HLD with a segment tree to support path queries and updates, commonly in `O(log² n)`.


~~~python
class HLDPathSum:
    def __init__(self, graph, values, root=0):
        n = len(graph)
        self.graph = graph
        self.parent = [-1] * n
        self.depth = [0] * n
        self.size = [1] * n
        self.heavy = [-1] * n
        self.parent[root] = root
        order = [root]

        for v in order:
            for to in graph[v]:
                if to != self.parent[v]:
                    self.parent[to] = v
                    self.depth[to] = self.depth[v] + 1
                    order.append(to)

        for v in reversed(order[1:]):
            p = self.parent[v]
            self.size[p] += self.size[v]
            if (self.heavy[p] == -1 or
                    self.size[v] > self.size[self.heavy[p]]):
                self.heavy[p] = v

        self.head = [0] * n
        self.pos = [0] * n
        timer = 0
        chains = [(root, root)]
        while chains:
            start, chain_head = chains.pop()
            v = start
            while v != -1:
                self.head[v] = chain_head
                self.pos[v] = timer
                timer += 1
                for to in graph[v]:
                    if self.parent[to] == v and to != self.heavy[v]:
                        chains.append((to, to))
                v = self.heavy[v]

        self.bit = Fenwick(n)
        for v, value in enumerate(values):
            self.bit.add(self.pos[v], value)

    def set_value(self, v, new_value):
        current = self.bit.range_sum(self.pos[v], self.pos[v] + 1)
        self.bit.add(self.pos[v], new_value - current)

    def path_sum(self, u, v):
        result = 0
        while self.head[u] != self.head[v]:
            if self.depth[self.head[u]] < self.depth[self.head[v]]:
                u, v = v, u
            h = self.head[u]
            result += self.bit.range_sum(self.pos[h], self.pos[u] + 1)
            u = self.parent[h]
        if self.depth[u] > self.depth[v]:
            u, v = v, u
        return result + self.bit.range_sum(self.pos[u], self.pos[v] + 1)
~~~

## 12.6. Centroid decomposition

Choose a centroid, split the tree into components of at most half the size, and recurse. Applications include distance queries, pair counting, and nearest marked vertex queries.


~~~python
class CentroidNearestMarked:
    def __init__(self, graph):
        self.graph = graph
        n = len(graph)
        self.removed = [False] * n
        self.paths = [[] for _ in range(n)]
        self.best = [float("inf")] * n
        self._build(0)

    def _build(self, start):
        # Collect the current component iteratively.
        parent = {start: -1}
        order = [start]
        for v in order:
            for to in self.graph[v]:
                if not self.removed[to] and to != parent[v]:
                    parent[to] = v
                    order.append(to)

        size = {v: 1 for v in order}
        for v in reversed(order[1:]):
            size[parent[v]] += size[v]
        total = len(order)
        centroid = start
        for v in order:
            largest = total - size[v]
            for to in self.graph[v]:
                if not self.removed[to] and parent.get(to) == v:
                    largest = max(largest, size[to])
            if largest * 2 <= total:
                centroid = v
                break

        # Record distance from every vertex in this component to centroid.
        stack = [(centroid, -1, 0)]
        while stack:
            v, p, d = stack.pop()
            self.paths[v].append((centroid, d))
            for to in self.graph[v]:
                if to != p and not self.removed[to]:
                    stack.append((to, v, d + 1))

        self.removed[centroid] = True
        for to in self.graph[centroid]:
            if not self.removed[to]:
                self._build(to)

    def mark(self, v):
        for centroid, distance in self.paths[v]:
            self.best[centroid] = min(self.best[centroid], distance)

    def nearest(self, v):
        return min((self.best[c] + d for c, d in self.paths[v]),
                   default=float("inf"))
~~~

## 12.7. Virtual trees

Compress a set of important vertices into a smaller tree using DFS order and LCA. Useful when each query involves only a small subset of vertices.

---

# 13. Computational Geometry


~~~python
def build_virtual_tree(vertices, lca_structure):
    if not vertices:
        return [], []

    tin = lca_structure.tin
    tout = lca_structure.tout

    def is_ancestor(u, v):
        return tin[u] <= tin[v] and tout[v] <= tout[u]

    nodes = sorted(set(vertices), key=lambda v: tin[v])
    extra = [lca_structure.lca(nodes[i], nodes[i + 1])
             for i in range(len(nodes) - 1)]
    nodes = sorted(set(nodes + extra), key=lambda v: tin[v])

    stack = []
    edges = []
    for v in nodes:
        while stack and not is_ancestor(stack[-1], v):
            stack.pop()
        if stack:
            edges.append((stack[-1], v))
        stack.append(v)
    return nodes, edges
~~~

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


~~~python
def cross(a, b, c):
    return ((b[0] - a[0]) * (c[1] - a[1])
            - (b[1] - a[1]) * (c[0] - a[0]))


~~~

## 13.3. Segment intersection

Handle these cases explicitly:
- proper intersection;
- endpoint touching;
- collinear overlap;
- degenerate segments consisting of a single point.


~~~python
def segments_intersect(a, b, c, d):
    o1, o2 = cross(a, b, c), cross(a, b, d)
    o3, o4 = cross(c, d, a), cross(c, d, b)
    if o1 == 0 and on_segment(a, b, c): return True
    if o2 == 0 and on_segment(a, b, d): return True
    if o3 == 0 and on_segment(c, d, a): return True
    if o4 == 0 and on_segment(c, d, b): return True
    return o1 * o2 < 0 and o3 * o4 < 0


~~~

## 13.4. Polygon area

Use the shoelace formula in O(n).


~~~python
def polygon_area2(points):
    total = 0
    for i, (x1, y1) in enumerate(points):
        x2, y2 = points[(i + 1) % len(points)]
        total += x1 * y2 - y1 * x2
    return total  # signed double area
~~~

## 13.5. Convex hull

The monotonic-chain algorithm runs in `O(n log n)`. Decide whether collinear boundary points should be retained or only extreme vertices.


~~~python
def convex_hull(points):
    pts = sorted(set(points))
    if len(pts) <= 1:
        return pts

    def build(seq):
        hull = []
        for p in seq:
            while len(hull) >= 2:
                a, b = hull[-2], hull[-1]
                cross_value = ((b[0] - a[0]) * (p[1] - a[1])
                               - (b[1] - a[1]) * (p[0] - a[0]))
                if cross_value > 0:
                    break
                hull.pop()
            hull.append(p)
        return hull

    lower = build(pts)
    upper = build(reversed(pts))
    return lower[:-1] + upper[:-1]
~~~

## 13.6. Point in polygon

Use ray casting or the winding-number method. Check whether the point lies on the boundary separately.


~~~python
def point_in_polygon(point, polygon):
    x, y = point
    inside = False
    n = len(polygon)
    for i in range(n):
        a, b = polygon[i], polygon[(i + 1) % n]
        if on_segment(a, b, point):
            return False, True
        if (a[1] > y) != (b[1] > y):
            side = cross(a, b, point)
            if (b[1] > a[1] and side > 0) or (b[1] < a[1] and side < 0):
                inside = not inside
    return inside, False
~~~

## 13.7. Closest pair of points

Divide and conquer in `O(n log n)`, rather than checking all pairs in `O(n²)` for large inputs.


~~~python
def closest_pair_squared(points):
    pts = sorted(points)
    n = len(pts)
    if n < 2:
        return None
    for i in range(1, n):
        if pts[i] == pts[i - 1]:
            return 0

    def dist2(a, b):
        return (a[0] - b[0]) ** 2 + (a[1] - b[1]) ** 2

    def solve(px):
        if len(px) <= 3:
            best = float("inf")
            for i in range(len(px)):
                for j in range(i + 1, len(px)):
                    best = min(best, dist2(px[i], px[j]))
            return best, sorted(px, key=lambda p: p[1])

        mid = len(px) // 2
        mid_x = px[mid][0]
        left_best, left_y = solve(px[:mid])
        right_best, right_y = solve(px[mid:])
        best = min(left_best, right_best)

        merged = []
        i = j = 0
        while i < len(left_y) and j < len(right_y):
            if left_y[i][1] <= right_y[j][1]:
                merged.append(left_y[i])
                i += 1
            else:
                merged.append(right_y[j])
                j += 1
        merged.extend(left_y[i:])
        merged.extend(right_y[j:])

        strip = [p for p in merged if (p[0] - mid_x) ** 2 < best]
        for i in range(len(strip)):
            for j in range(i + 1, min(i + 8, len(strip))):
                if (strip[j][1] - strip[i][1]) ** 2 >= best:
                    break
                best = min(best, dist2(strip[i], strip[j]))
        return best, merged

    return solve(pts)[0]
~~~

## 13.8. Rotating calipers

Apply it to convex polygons or convex hulls for diameter, farthest pair, width, and certain tangent problems.


~~~python
def convex_diameter_squared(hull):
    n = len(hull)
    if n <= 1:
        return 0
    if n == 2:
        return ((hull[0][0] - hull[1][0]) ** 2
                + (hull[0][1] - hull[1][1]) ** 2)

    def area2(a, b, c):
        return ((b[0] - a[0]) * (c[1] - a[1])
                - (b[1] - a[1]) * (c[0] - a[0]))

    def dist2(a, b):
        return ((a[0] - b[0]) ** 2 + (a[1] - b[1]) ** 2)

    j = 1
    best = 0
    for i in range(n):
        ni = (i + 1) % n
        current_area = abs(area2(hull[i], hull[ni], hull[j]))
        next_area = abs(area2(hull[i], hull[ni], hull[(j + 1) % n]))
        while next_area > current_area:
            j = (j + 1) % n
            current_area = next_area
            next_area = abs(area2(hull[i], hull[ni], hull[(j + 1) % n]))
        best = max(best, dist2(hull[i], hull[j]),
                   dist2(hull[ni], hull[j]))
        if next_area == current_area:
            nxt = (j + 1) % n
            best = max(best, dist2(hull[i], hull[nxt]),
                       dist2(hull[ni], hull[nxt]))
    return best
~~~

## 13.9. Sweep-line and advanced geometry

- Bentley–Ottmann segment intersection: report all intersections among a set of line segments.
- Line-circle and circle-circle intersection: compute geometric contact points for collision and tangency problems.
- Half-plane intersection: find the convex region satisfying a set of linear inequalities.
- Voronoi diagrams and Delaunay triangulation: nearest-site queries, spatial partitioning, and proximity graphs.
- Minkowski sums: compute configuration-space obstacles and relative-position regions.
- Separating Axis Theorem: test whether two convex polygons overlap.
- Spatial hashing and R-trees: filter nearby object pairs efficiently in large spatial datasets.


~~~python
# Separating Axis Theorem for two convex polygons.
def convex_polygons_intersect(a, b):
    def separated(source, other):
        for i, p in enumerate(source):
            q = source[(i + 1) % len(source)]
            ax, ay = -(q[1] - p[1]), q[0] - p[0]
            x = [px * ax + py * ay for px, py in source]
            y = [px * ax + py * ay for px, py in other]
            if max(x) < min(y) or max(y) < min(x):
                return True
        return False
    if not a or not b:
        return False
    return not separated(a, b) and not separated(b, a)


# Infinite line through p and q intersecting a circle.
def line_circle_intersections(p, q, center, radius):
    dx, dy = q[0] - p[0], q[1] - p[1]
    length2 = dx * dx + dy * dy
    if length2 == 0:
        raise ValueError("p and q must be distinct")
    t = ((center[0] - p[0]) * dx + (center[1] - p[1]) * dy) / length2
    foot = (p[0] + t * dx, p[1] + t * dy)
    d2 = (center[0] - foot[0]) ** 2 + (center[1] - foot[1]) ** 2
    rem = radius * radius - d2
    eps = 1e-12 * max(1.0, radius * radius, d2)
    if rem < -eps:
        return []
    if rem <= eps:
        return [foot]
    scale = (rem / length2) ** 0.5
    return [(foot[0] - scale * dx, foot[1] - scale * dy),
            (foot[0] + scale * dx, foot[1] + scale * dy)]
~~~


## 13.10. Floating-point robustness

- Prefer integer geometry when integer coordinates permit it.
- Compare floating-point values using a deliberate tolerance.
- Do not use an arbitrary epsilon in a sorting comparator if it can violate comparator consistency.
- Separate geometric predicates from numerical measurements such as area and distance.

**Use case:** computational-geometry problems with non-integer results, such as circle intersections, distances, angles, and tangency tests; the goal is to avoid incorrect decisions caused by floating-point error.

---


~~~python
def almost_equal(a, b, abs_eps=1e-9, rel_eps=1e-12):
    return abs(a - b) <= max(abs_eps, rel_eps * max(abs(a), abs(b)))


def sign_with_tolerance(value, eps=1e-12):
    if value < -eps:
        return -1
    if value > eps:
        return 1
    return 0
~~~


# 14. Additional Advanced Techniques

## 14.1. Divide and Conquer

Solve independent subproblems and combine their results. Examples include merge sort, closest pair of points, and divide-and-conquer DP optimization.

**Use case:** problems that can be split into smaller subproblems and combined, such as sorting, inversion counting, closest-pair geometry, and certain DP optimizations.


~~~python
# Merge sort: recursively sort halves and merge them in linear time.
def merge_sort(a):
    if len(a) <= 1:
        return a[:]
    mid = len(a) // 2
    left, right = merge_sort(a[:mid]), merge_sort(a[mid:])
    out = []
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            out.append(left[i]); i += 1
        else:
            out.append(right[j]); j += 1
    out.extend(left[i:])
    out.extend(right[j:])
    return out
~~~


## 14.2. Mo's Algorithm

Sort range queries by blocks of their left endpoints and move the current interval. It commonly takes `O((N+Q)√N)` when add/remove operations are O(1). Use it when simpler online data structures do not fit.


~~~python
from math import isqrt


def mo_distinct_count(a, queries):
    vals = {x: i for i, x in enumerate(sorted(set(a)))}
    arr = [vals[x] for x in a]
    n, q = len(a), len(queries)
    block = max(1, isqrt(max(1, n)))
    order = sorted(
        range(q),
        key=lambda i: (queries[i][0] // block,
                       queries[i][1] if (queries[i][0] // block) % 2 == 0
                       else -queries[i][1])
    )
    freq = [0] * len(vals)
    left = right = distinct = 0
    ans = [0] * q

    def add(i):
        nonlocal distinct
        x = arr[i]
        if freq[x] == 0:
            distinct += 1
        freq[x] += 1

    def remove(i):
        nonlocal distinct
        x = arr[i]
        freq[x] -= 1
        if freq[x] == 0:
            distinct -= 1

    for qi in order:
        ql, qr = queries[qi]
        while left > ql:
            left -= 1
            add(left)
        while right < qr:
            add(right)
            right += 1
        while left < ql:
            remove(left)
            left += 1
        while right > qr:
            right -= 1
            remove(right)
        ans[qi] = distinct
    return ans
~~~

## 14.3. Offline queries

Read all queries, reorder them advantageously, and answer them in one pass. Examples include sweep line, offline DSU, and parallel binary search.

**Use case:** batches of known-in-advance queries that can be reordered by coordinate, time, or candidate answer, avoiding independent online processing of every query.


~~~python
# For each (X, L, R), count points (x, y) with x <= X and L <= y <= R.
from bisect import bisect_left, bisect_right

def offline_rectangle_counts(points, queries):
    ys = sorted({y for _, y in points})
    bit = [0] * (len(ys) + 1)
    def add(i):
        i += 1
        while i < len(bit):
            bit[i] += 1
            i += i & -i
    def prefix(end):
        total = 0
        while end:
            total += bit[end]
            end -= end & -end
        return total
    points = sorted(points)
    ordered = sorted(enumerate(queries), key=lambda z: z[1][0])
    ans, p = [0] * len(queries), 0
    for qi, (x_limit, low_y, high_y) in ordered:
        if low_y > high_y:
            ans[qi] = 0
            continue
        while p < len(points) and points[p][0] <= x_limit:
            add(bisect_left(ys, points[p][1]))
            p += 1
        ans[qi] = prefix(bisect_right(ys, high_y)) - prefix(bisect_left(ys, low_y))
    return ans
~~~


## 14.4. Parallel Binary Search

Run binary search for many queries simultaneously. Group queries by their current midpoint and process each group offline. It is often combined with DSU or rollback-capable data structures.


~~~python
def parallel_binary_search(low, high, evaluate_batch):
    low, high = low[:], high[:]
    q = len(low)
    while True:
        buckets = {}
        for i in range(q):
            if high[i] - low[i] > 1:
                mid = (low[i] + high[i]) // 2
                buckets.setdefault(mid, []).append(i)
        if not buckets:
            return high
        for mid in sorted(buckets):
            result = evaluate_batch(mid, buckets[mid])
            for i in buckets[mid]:
                if result[i]:
                    high[i] = mid
                else:
                    low[i] = mid
~~~

## 14.5. Rollback DSU

Use a DSU variant that records changes so operations can be undone. It is useful for offline dynamic connectivity and divide-and-conquer over time.


~~~python
class RollbackDSU:
    def __init__(self, n):
        self.parent = list(range(n))
        self.size = [1] * n
        self.history = []

    def find(self, x):
        while self.parent[x] != x:
            x = self.parent[x]
        return x

    def snapshot(self):
        return len(self.history)

    def union(self, a, b):
        a, b = self.find(a), self.find(b)
        if a == b:
            self.history.append(None)
            return False
        if self.size[a] < self.size[b]:
            a, b = b, a
        self.history.append((b, a, self.size[a]))
        self.parent[b] = a
        self.size[a] += self.size[b]
        return True

    def rollback(self, snap):
        while len(self.history) > snap:
            change = self.history.pop()
            if change is not None:
                b, a, old_size = change
                self.parent[b] = b
                self.size[a] = old_size
~~~

## 14.6. Randomization

Randomized hashing, treaps, and randomized pivots can improve expected performance. Distinguish expected complexity from worst-case guarantees, especially under adversarial contest tests.


~~~python
import random


def quickselect(a, k):
    if not 0 <= k < len(a):
        raise IndexError("k is outside the array")
    a = list(a)
    left, right = 0, len(a) - 1
    while left <= right:
        pivot = a[random.randrange(left, right + 1)]
        i, j = left, right
        while i <= j:
            while a[i] < pivot:
                i += 1
            while a[j] > pivot:
                j -= 1
            if i <= j:
                a[i], a[j] = a[j], a[i]
                i += 1
                j -= 1
        if k <= j:
            right = j
        elif k >= i:
            left = i
        else:
            return a[k]
    return a[k]
~~~

## 14.7. Game theory

- Nim and Sprague–Grundy theory.
- Minimax and alpha-beta pruning.
- Grundy numbers for impartial games.
- DP over game states.
- Winning and losing positions.


~~~python
def nim_winner(heaps):
    xor_sum = 0
    for size in heaps:
        xor_sum ^= size
    return "First" if xor_sum else "Second"


def grundy_numbers(max_n, moves):
    grundy = [0] * (max_n + 1)
    for n in range(1, max_n + 1):
        reachable = {grundy[n - move] for move in moves if move <= n}
        mex = 0
        while mex in reachable:
            mex += 1
        grundy[n] = mex
    return grundy
~~~

## 14.8. Advanced structures

- Suffix automaton/tree: substring queries, distinct-substring counting, and occurrence-related string queries.
- Link-Cut Tree: edge updates and path queries in a dynamic forest.
- Euler Tour Tree: connectivity and component queries in a dynamic forest.
- Persistent segment tree: historical versions and range order statistics such as k-th smallest.
- Wavelet tree/matrix: range k-th, threshold counting, and frequency queries.
- K-d tree: nearest-neighbor and orthogonal range queries in multidimensional space.
- Li Chao tree: maintain lines and answer minimum/maximum-at-x queries.
- Treap and implicit treap: ordered sets or dynamic sequences with split/merge, insertion/deletion, and range reversal.

---


~~~python
# Persistent segment tree: k-th smallest in values[l:r], where r is exclusive.
from bisect import bisect_left

class PersistentKth:
    def __init__(self, values):
        self.values = sorted(set(values))
        self.left, self.right, self.count = [0], [0], [0]
        self.roots = [0]
        for value in values:
            rank = bisect_left(self.values, value)
            self.roots.append(self._update(self.roots[-1], 0, len(self.values) - 1, rank))

    def _update(self, old, lo, hi, pos):
        node = len(self.count)
        self.left.append(self.left[old])
        self.right.append(self.right[old])
        self.count.append(self.count[old] + 1)
        if lo < hi:
            mid = (lo + hi) // 2
            if pos <= mid:
                self.left[node] = self._update(self.left[old], lo, mid, pos)
            else:
                self.right[node] = self._update(self.right[old], mid + 1, hi, pos)
        return node

    def kth(self, l, r, k):
        if not (0 <= l < r <= len(self.roots) - 1 and 1 <= k <= r - l):
            raise ValueError("invalid range or k")
        a, b, lo, hi = self.roots[l], self.roots[r], 0, len(self.values) - 1
        while lo < hi:
            mid = (lo + hi) // 2
            count_left = self.count[self.left[b]] - self.count[self.left[a]]
            if k <= count_left:
                a, b, hi = self.left[a], self.left[b], mid
            else:
                k -= count_left
                a, b, lo = self.right[a], self.right[b], mid + 1
        return self.values[lo]
~~~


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
