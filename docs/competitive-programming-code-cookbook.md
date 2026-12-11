# Competitive Programming — Python Code Cookbook

> **Python 3.10+ · ICPC / Codeforces / CSES**
>
> Bộ mã bổ sung cho các mục trong *Competitive Programming Encyclopedia* đang giải thích thuật toán nhưng chưa có implementation Python độc lập. Mỗi template ghi rõ giả định đầu vào và độ phức tạp. Các hàm nhận dữ liệu đã parse; chỉ những ví dụ ghi rõ stdin mới là chương trình hoàn chỉnh.
>
> This companion cookbook supplies reusable Python implementations for explanation-first topics in the encyclopedia. Preconditions and complexity are stated for each template.

## How to use / Cách sử dụng

- Read the corresponding theory section in [Competitive Programming Encyclopedia](competitive-programming-encyclopedia.md).
- Check indexing carefully: graph vertices are 0-indexed; range queries use half-open intervals [l, r), unless stated otherwise.
- Adapt parsing, constraints, and output format to the original problem statement.
- Python integers do not overflow, but time and memory limits still apply.
- Do not copy a template blindly: prove that its preconditions match the problem.

---

# 1. Number theory / Số học

## 1.1 Extended Euclidean algorithm and generalized CRT / Euclid mở rộng và CRT

The extended GCD returns (g, x, y) such that a*x + b*y = g = gcd(a,b). CRT merges two congruences, including non-coprime moduli; it returns None if they are inconsistent.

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

## 1.2 Modular inverse

An inverse exists iff gcd(a, mod) = 1. Complexity: O(log mod).

~~~python
def mod_inverse(a, mod):
    g, x, _ = extended_gcd(a, mod)
    if g != 1:
        return None
    return x % mod
~~~

# 2. String algorithms / Thuật toán chuỗi

## 2.1 Rolling hash

Single-modulus polynomial hash. Hash collisions are possible; for adversarial inputs prefer deterministic KMP/Z or use two independent moduli. Preprocessing O(n), substring hash O(1).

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

## 2.2 KMP and Z-function

KMP finds all pattern occurrences in O(n+m). Z[i] is the longest prefix matching the suffix starting at i; it is computed in O(n).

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
    pi = prefix_function(pattern)
    ans, j = [], 0
    for i, ch in enumerate(text):
        while j and ch != pattern[j]:
            j = pi[j - 1]
        if ch == pattern[j]:
            j += 1
        if j == len(pattern):
            ans.append(i - len(pattern) + 1)
            j = pi[j - 1]
    return ans


def z_function(s):
    n = len(s)
    z = [0] * n
    left = right = 0
    for i in range(1, n):
        if i < right:
            z[i] = min(right - i, z[i - left])
        while i + z[i] < n and s[z[i]] == s[i + z[i]]:
            z[i] += 1
        if i + z[i] > right:
            left, right = i, i + z[i]
    if n:
        z[0] = n
    return z
~~~


## 2.3 Suffix array by doubling

Returns suffix starting indices in lexicographic order. This clear Python implementation uses O(n log² n) time due to sorting tuples; use optimized counting/radix sorting for very large strings.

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

## 2.4 Manacher's algorithm

Returns the longest palindromic substring length in O(n).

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

# 3. Arrays, intervals, and searching / Mảng, đoạn và tìm kiếm

## 3.1 Two pointers and sliding window

The pair-sum routine requires a sorted array. The sliding-window routine requires non-negative values. Both run in O(n).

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

## 3.2 Meet in the middle: subset sum existence

For n around 40, enumerate subset sums of both halves. Complexity O(2^(n/2) log 2^(n/2)).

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

## 3.3 Sweep line: maximum overlap of half-open intervals

Intervals are [start, end). End events are processed before start events at the same coordinate. Complexity O(n log n).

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

## 3.4 Activity selection and Huffman merge cost

Activity selection returns a maximum-size set of non-overlapping half-open intervals. Huffman merge cost repeatedly combines the two smallest weights. Both take O(n log n).

~~~python
import heapq


def activity_selection(intervals):
    chosen = []
    for start, end in sorted(intervals, key=lambda item: item[1]):
        if not chosen or start >= chosen[-1][1]:
            chosen.append((start, end))
    return chosen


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

## 3.5 Binary search on a monotone predicate

Find the first feasible integer in [lo, hi]. The predicate must be monotone and hi must be feasible.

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

# 4. Dynamic programming / Quy hoạch động

## 4.1 LCS and edit distance

LCS returns the length of the longest common subsequence. Edit distance uses insertion, deletion, and substitution cost 1. Both take O(nm) time and O(min(n,m)) memory.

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

## 4.2 Interval DP: matrix-chain multiplication

Given matrix dimensions p[0..n], minimize scalar multiplications. O(n^3) time and O(n^2) memory.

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

## 4.3 Tree DP: maximum-weight independent set

For a connected tree, choose vertices with no adjacent pair and maximize the sum of weights. O(n), iterative traversal avoids recursion-depth issues.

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

## 4.4 Bitmask DP: minimum-cost assignment

Assign n workers to n jobs, where cost[i][j] is the assignment cost. O(n*2^n).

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

## 4.5 Digit DP: binary numbers without consecutive ones

Count integers in [0, x] whose binary representation has no adjacent 1 bits. O(log x).

~~~python
from functools import lru_cache


def count_no_consecutive_ones(x):
    if x < 0:
        return 0
    bits = bin(x)[2:]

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


## 4.6 Divide-and-conquer DP optimization template

For DP of the form dp[i][j] = min over k in [optL,optR] of prev[k] + cost(k,j), this optimization requires monotone optimal split points (the quadrangle/Monge conditions depend on the problem). It reduces a layer from O(n²) to O(n log n) or O(n log range) typical, but correctness is problem-dependent.

~~~python
def compute_layer(prev, n, cost):
    cur = [float("inf")] * (n + 1)

    def solve(left, right, opt_left, opt_right):
        if left > right:
            return
        mid = (left + right) // 2
        best_value = float("inf")
        best_k = -1
        end = min(mid, opt_right)
        for k in range(opt_left, end + 1):
            value = prev[k] + cost(k, mid)
            if value < best_value:
                best_value, best_k = value, k
        cur[mid] = best_value
        solve(left, mid - 1, opt_left, best_k)
        solve(mid + 1, right, best_k, opt_right)

    solve(1, n, 0, n - 1)
    return cur
~~~

# 5. Data structures / Cấu trúc dữ liệu


## 5.0 Stack, queue, deque, and heap / Ngăn xếp, hàng đợi, deque, heap

Python's list is an efficient stack, collections.deque is suitable for queues and double-ended queues, and heapq provides a min-heap. The following shows the core operations used in contest solutions.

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

## 5.0.1 Monotonic deque: sliding-window minimum

For every window of length k, return its minimum. Complexity: O(n).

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



## 5.1 Monotonic stack: next greater element

For each index, find the next strictly greater value to its right. O(n).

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

## 5.2 Fenwick tree / Binary Indexed Tree

Point addition and prefix sum on 0-based indices. range_sum(l,r) covers [l,r). Each operation takes O(log n).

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

## 5.3 Lazy segment tree: range add and range sum

Range addition and range-sum queries on half-open intervals [l,r). Build O(n); each update/query O(log n).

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

## 5.4 Sparse table for range minimum query

Static array, no updates. Preprocessing O(n log n), query O(1), non-empty half-open ranges.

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

## 5.5 Square-root decomposition: range sum

Point updates and range sums. O(sqrt(n)) per operation.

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

# 6. Graph algorithms / Thuật toán đồ thị

All vertices are 0-indexed. Adjacency-list and edge-list formats are specified per algorithm.

## 6.1 0-1 BFS, Bellman–Ford, and Floyd–Warshall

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

## 6.2 Topological sorting and shortest paths in a DAG

Kahn's algorithm detects cycles. DAG shortest paths allow negative edge weights. O(V+E).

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


def dag_shortest_paths(graph, source):
    dist = [float("inf")] * len(graph)
    dist[source] = 0
    for u in topological_order(graph):
        if dist[u] != float("inf"):
            for v, w in graph[u]:
                dist[v] = min(dist[v], dist[u] + w)
    return dist
~~~

## 6.3 Strongly connected components: iterative Kosaraju

Directed graph; returns (component_id, number_of_components). O(V+E). Iterative DFS avoids recursion limits.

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

## 6.4 Bridges and articulation points in an undirected multigraph

Tracks edge IDs so parallel edges are handled correctly. O(V+E); iterative DFS.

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

## 6.5 Kruskal minimum spanning tree

Undirected weighted graph. Returns None if disconnected; otherwise returns the total weight. O(E log E).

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

## 6.6 Maximum flow: Dinic

Directed non-negative capacities. Returns maximum flow. General worst-case O(V^2 E).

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


## 6.7 Bipartite matching: Hopcroft–Karp

The left side has n_left vertices and the right side has n_right vertices. graph[u] lists right-side neighbors. Returns the matching size and the left-to-right matching. Complexity O(E*sqrt(V)); recursive DFS is used, so the recursion limit is raised for contest-sized inputs.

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

## 6.8 Eulerian trail in an undirected multigraph

Hierholzer's algorithm. Returns a vertex sequence or None. O(V+E).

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


## 6.9 Directed Eulerian trail: Hierholzer

For a directed multigraph, returns a vertex sequence using every edge exactly once, or None when degree/connectivity conditions fail. O(V+E).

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

## 6.10 2-SAT using SCC

Each clause is a pair of signed literals. Positive k means x[k-1], negative k means not x[k-1]. Returns a Boolean assignment or None.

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

# 7. Tree algorithms / Thuật toán trên cây

## 7.1 Iterative Euler tour and binary lifting LCA

For a connected tree rooted at root. The Euler-tour interval [tin[v], tout[v]) represents v's subtree. LCA preprocessing O(n log n), query O(log n).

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

## 7.2 Rerooting DP: sum of distances from every vertex

For an unweighted tree, computes the sum of distances from each vertex to all other vertices in O(n).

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

# 8. Computational geometry / Hình học tính toán

## 8.1 Orientation, segment intersection, and polygon area

Integer coordinates avoid floating-point errors. Segment intersection includes touching endpoints and collinear overlap.

~~~python
def cross(a, b, c):
    return ((b[0] - a[0]) * (c[1] - a[1])
            - (b[1] - a[1]) * (c[0] - a[0]))


def on_segment(a, b, p):
    return (cross(a, b, p) == 0
            and min(a[0], b[0]) <= p[0] <= max(a[0], b[0])
            and min(a[1], b[1]) <= p[1] <= max(a[1], b[1]))


def segments_intersect(a, b, c, d):
    o1, o2 = cross(a, b, c), cross(a, b, d)
    o3, o4 = cross(c, d, a), cross(c, d, b)
    if o1 == 0 and on_segment(a, b, c): return True
    if o2 == 0 and on_segment(a, b, d): return True
    if o3 == 0 and on_segment(c, d, a): return True
    if o4 == 0 and on_segment(c, d, b): return True
    return o1 * o2 < 0 and o3 * o4 < 0


def polygon_area2(points):
    total = 0
    for i, (x1, y1) in enumerate(points):
        x2, y2 = points[(i + 1) % len(points)]
        total += x1 * y2 - y1 * x2
    return total  # signed double area
~~~

## 8.2 Convex hull: monotonic chain

Returns extreme hull vertices counter-clockwise; collinear points on hull edges are omitted. O(n log n).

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

## 8.3 Point in polygon: ray casting

Returns (inside, on_boundary). Polygon must be a simple polygon.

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

# 9. Offline and advanced techniques / Truy vấn offline và kỹ thuật nâng cao

## 9.1 Mo's algorithm: range distinct count

Queries use half-open intervals [l,r). Coordinate compression is performed internally. Typical complexity O((n+q)*sqrt(n)).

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

## 9.2 Rollback DSU

No path compression; union by size keeps tree height logarithmic. snapshot() and rollback() support undo operations.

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

## 9.3 Parallel binary search framework

The problem-specific callback evaluates all queries sharing a midpoint. It must return a mapping from query index to feasibility. Initially low[i] is infeasible and high[i] is feasible.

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

## 9.4 Game theory: Nim and Sprague–Grundy

For a sum of Nim heaps, the first player wins iff the XOR of heap sizes is non-zero. The Grundy routine handles a subtraction game with a fixed set of legal reductions.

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


## 9.6 Randomized quickselect

Find the k-th smallest element (0-based) in expected O(n) time. Worst-case O(n²); random pivoting protects against fixed adversarial input order but is not a deterministic worst-case guarantee.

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

## 9.7 Suffix automaton: count distinct substrings

Builds a suffix automaton and counts distinct non-empty substrings in O(n) expected/amortized time with dictionary transitions.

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

---

## Coverage map / Bảng đối chiếu

This supplement adds runnable implementations for explanation-first topics, including:

| Encyclopedia topic | Added code |
|---|---|
| Extended Euclid, modular inverse, CRT | Extended GCD, inverse, generalized CRT |
| Rolling hash, advanced strings | Rolling hash, KMP, Z-function, Manacher |
| Two pointers, sliding window, meet in the middle, sweep line | Pair sum, longest window, subset sum, interval overlap |
| Greedy | Activity selection, Huffman merge cost |
| Binary search | First feasible answer, floating-point square-root search |
| LCS, edit distance, interval DP, tree DP, bitmask DP, digit DP | Runnable DP templates |
| Monotonic stack, Fenwick, lazy segment tree, sparse table, sqrt decomposition | Data-structure templates |
| 0-1 BFS, Bellman–Ford, Floyd–Warshall, DAG paths, SCC, bridges, MST, max flow, Euler trail, 2-SAT | Graph templates |
| Tree traversal, Euler tour, LCA, rerooting | Tree templates |
| Orientation, segment intersection, polygon area, convex hull, point-in-polygon | Geometry templates |
| Mo's algorithm, rollback DSU, parallel binary search, game theory, suffix automaton | Advanced templates |
| Order statistics, HLD, centroid decomposition, virtual trees, closest pair, rotating calipers | Additional tree, data-structure, and geometry templates |

**Some advanced topics intentionally remain without a generic implementation.** Bentley–Ottmann segment intersection, link-cut trees, Euler-tour trees, and specialized DP optimizations depend heavily on the exact query/update model. A short incomplete snippet would be misleading; each should be added with a precise interface, invariants, and tests for a concrete problem variant.

# Additional data structures, tree decompositions, and geometry templates / Bổ sung cấu trúc dữ liệu, phân rã cây và hình học


## 5.6 Order statistics with coordinate compression and Fenwick tree

When all possible values are known in advance, coordinate compression plus a Fenwick tree supports insertions, deletions, and the k-th smallest element in O(log n).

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

## 7.3 Heavy-Light Decomposition: vertex-value path sum

Supports point assignment and path-sum queries on a tree. Uses the Fenwick class above. Preprocessing O(n), point update and path query O(log² n).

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

## 7.4 Centroid decomposition: nearest marked vertex

For an unweighted tree, supports marking vertices and querying the distance to the nearest marked vertex. Each operation takes O(log n) after O(n log n) preprocessing. The decomposition recursion depth is O(log n).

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

## 7.5 Virtual tree construction

Given a rooted tree, an LCA structure, and a small set of important vertices, add LCAs of adjacent vertices in DFS order and connect each node to its nearest selected ancestor. Returns the virtual-tree node list and edges. O(k log k + k log n).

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

## 8.4 Closest pair of points

Returns the minimum squared Euclidean distance. Divide and conquer runs in O(n log n); duplicate points are handled explicitly.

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

## 8.5 Rotating calipers: diameter of a convex polygon

Input must be a convex polygon in counter-clockwise order without a repeated endpoint. Returns the maximum squared distance between two vertices. O(n).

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

## Validation checklist / Checklist kiểm chứng

- [ ] Verify directed versus undirected edges.
- [ ] Verify 0-based versus 1-based vertices and inclusive versus half-open ranges.
- [ ] Test disconnected graphs, parallel edges, self-loops, negative weights, and unreachable vertices where relevant.
- [ ] Test empty, singleton, duplicate, and maximum-size inputs.
- [ ] Check time and memory complexity against judge constraints.
- [ ] Understand collision/probability assumptions in hashing and randomized methods.


---
