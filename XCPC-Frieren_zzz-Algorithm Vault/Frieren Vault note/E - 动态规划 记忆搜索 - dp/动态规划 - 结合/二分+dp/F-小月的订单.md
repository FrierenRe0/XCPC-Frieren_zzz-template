## 相关链接：

- **题目链接 ：** [F-小月的订单_牛客周赛 Round 166](https://ac.nowcoder.com/acm/contest/141877/F) 

## 核心思路：

### 一、 分界点拆分 + 二分答案

题目有两个核心约束：

1. **两批顺序隔离**：第一批所有编号都严格小于第二批所有编号。这意味着一定存在一个分界点 $i$，使得：
    
    - 第一批的 $k$ 份订单全部选自前缀 $[1, i]$；
        
    - 第二批的 $k$ 份订单全部选自后缀 $[i + 1, n]$。
        
    
2. **全局不相邻**：任何被选中的两份订单编号差都不能为 $1$，**包括分界点两侧的** **$i$** **和** **$i+1$**。
    

此外，总费用随 $k$ 具有单调性吗？

- 虽然费用不严格单调（或者说“存在可行方案”这件事满足单调性：如果能选 $k$ 对满足预算 $\le s$，那么少选 $1$ 对在非负费用下同样满足预算 $\le s$）。
    
- 因此可以**二分答案** **$k$**，每次 `check(mid)` 只需枚举分界点 $i$，看是否有某个分界点能凑出“前 $mid$ 个 + 后 $mid$ 个”且总费用 $\le s$。
    

### 二、 状态定义与三维压缩

为了同时处理“选了多少个”以及“不能相邻”的限制，前后缀各定义一个类似“打家劫舍”的 DP 状态：

- `**pre(i, k, state)**`：在前 $i$ 个订单中选 $k$ 个（使用第一批费用 $a$），且第 $i$ 个订单状态为 `state`（`0` 不选 / `1` 选）时的最小总费用。
    
- `**back(i, k, state)**`：在后 $[i, n]$ 个订单中选 $k$ 个（使用第二批费用 $b$），且第 $i$ 个订单状态为 `state`（`0` 不选 / `1` 选）时的最小总费用。
    

#### 1. 转移方程

- **前缀** `**pre**`**（从** **$1 \to n$****）**：
    
    - 不选 $i$：`pre(i, k, 0) = min(pre(i - 1, k, 0), pre(i - 1, k, 1))`
        
    - 选 $i$（要求 $k \ge 1$ 且 $i-1$ 不能选）：`pre(i, k, 1) = pre(i - 1, k - 1, 0) + a[i]`
        
    
- **后缀** `**back**`**（从** **$n \to 1$****）**：
    
    - 不选 $i$：`back(i, k, 0) = min(back(i + 1, k, 0), back(i + 1, k, 1))`
        
    - 选 $i$（要求 $k \ge 1$ 且 $i+1$ 不能选）：`back(i, k, 1) = back(i + 1, k - 1, 0) + b[i]`
        
    

#### 2. 一维下标压缩（你的 `get_idx` 写法）

为了防止 `vector<vector<vector<int>>>` 带来的内存碎片和寻址开销，将 `(i, k, state)` 压平到一维数组：

```
int dim_k = mx + 1;
int dim_state = 2;
auto get_idx = [&](int i, int k, int state) {
    return (i * dim_k + k) * dim_state + state;
};
```

这样所有状态在堆上连续排布，缓存友好且不会爆栈。

### 三、 关键边界：分界点合并与二分上界

#### 1. 二分上界 `mx`

在长度为 $n$ 的序列中，互不相邻最多能选出 $m = \lfloor \frac{n + 1}{2} \rfloor$ 个位置。由于两批必须各选相同的 $k$ 个，所以最大可能的 $k$ 一定是：

$$mx = \lfloor \frac{m}{2} \rfloor$$

#### 2. 枚举分界点 $i$（`check(mid)`）

因为前缀 $[1, i]$ 要选出 $mid$ 个不相邻元素，至少需要 $2 \cdot mid - 1$ 个位置，所以 $i$ 从 `mid * 2 - 1` 开始枚举到 `n - 1`（留出后缀至少一个位置，后缀不足时 `back` 本身就是 `INF`）。

在分界点 $i$ 和 $i + 1$ 之间，为了保证**跨批次不相邻**，有且仅有两种合法组合：

1. 第 $i$ 个选了（`pre(i, mid, 1)`）$\implies$ 第 $i + 1$ 个**绝不能选**（`back(i + 1, mid, 0)`）；
    
2. 第 $i$ 个没选（`pre(i, mid, 0)`）$\implies$ 第 $i + 1$ 个**可选可不选**（`min(back(i + 1, mid, 0), back(i + 1, mid, 1))`）。
    

即你代码中的合并式：

```
int cur = min(pre[get_idx(i, mid, 1)] + back[get_idx(i + 1, mid, 0)],
              pre[get_idx(i, mid, 0)] + min(back[get_idx(i + 1, mid, 1)], back[get_idx(i + 1, mid, 0)]));
```

_(注：_`_cur_` _的最小值只要满足_ `_mi <= s_`_，就说明_ `_mid_` _可行。)_

### 四、 复杂度分析

- **时间复杂度**：
    
    - 前后缀 DP 预处理：$O(n \cdot mx) = O(n^2)$。
        
    - 二分 + `check`：$O(n \log n)$。
        
    - 总时间复杂度为 **$O(n^2)$**。
        
    
- **空间复杂度**：
    
    - `pre` 和 `back` 两个扁平数组大小均为 $(n + 3) \cdot (mx + 1) \cdot 2 \approx \frac{n^2}{2}$ 个 `long long`。
        
    - 总体空间复杂度为 **$O(n^2)$**。


## 补题代码 

```c++
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define endl '\n'
#define ctz __builtin_ctzll         // 二进制表示中末尾连续0的个数
#define clz __builtin_clzll         // 二进制表示中先导0的个数
#define count1 __builtin_popcountll // 二进制表示中1的个数

const int mod = 1e9 + 7;
const int MOD = 998244353;
const int N = 2e5 + 7;
const int INF = 1e18;

void solve() {
    int n, s;
    cin >> n >> s;
    vector<int> a(n + 1), b(n + 1);
    for (int i = 1; i <= n; i++) cin >> a[i];
    for (int i = 1; i <= n; i++) cin >> b[i];
    
    int m = (n + 1) / 2;
    int mx = m / 2;
    
    //3维下标压缩 防止内存爆炸
    // 寻址公式: idx(i, k, state) = (i * (mx + 1) + k) * 2 + state
    int dim_k = mx + 1;
    int dim_state = 2;
    auto get_idx = [&](int i, int k, int state) {  // based -> 0;
        return (i * dim_k + k) * dim_state + state;
    };
    
    int total_size = (n + 3) * dim_k * dim_state;
    vector<int> pre(total_size, INF);
    vector<int> back(total_size, INF);
    
    // pre 预处理
    pre[get_idx(0, 0, 0)] = 0;
    for (int i = 1; i <= n; i++) {
        for (int k = 0; k <= mx; k++) {
            // no choose :      
            pre[get_idx(i, k, 0)] = min(pre[get_idx(i - 1, k, 0)], pre[get_idx(i - 1, k, 1)]);
            // choose :
            if (k >= 1) {
                pre[get_idx(i, k, 1)] = pre[get_idx(i - 1, k - 1, 0)] + a[i];
            }
        }
    }
        
    // back 预处理
    back[get_idx(n + 1, 0, 0)] = 0;
    for (int i = n; i >= 1; i--) {
        for (int k = 0; k <= mx; k++) {
            // no choose :
            back[get_idx(i, k, 0)] = min(back[get_idx(i + 1, k, 0)], back[get_idx(i + 1, k, 1)]);
            // choose :
            if (k >= 1) {
                back[get_idx(i, k, 1)] = back[get_idx(i + 1, k - 1, 0)] + b[i];
            }
        }
    }
    
    auto check = [&](int mid) -> bool {
        if (mid == 0) return true;
        int mi = INF;
        for (int i = mid * 2 - 1; i < n; i++) {
            int cur = min(pre[get_idx(i, mid, 1)] + back[get_idx(i + 1, mid, 0)], 
                          pre[get_idx(i, mid, 0)] + min(back[get_idx(i + 1, mid, 1)], back[get_idx(i + 1, mid, 0)]));
            mi = min(mi, cur);
        }
        return mi <= s;
    };
    
    int l = 0, r = mx;
    int ans = 0;
    while (l <= r) {
        int mid = (l + r) >> 1;
        if (check(mid)) {
            ans = mid;
            l = mid + 1;
        } else {
            r = mid - 1;
        }
    }
    cout << ans;
    return;
}

signed main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(0);
    int T = 1;
    // cin >> T;
    while (T--) {
        solve();
    }
    return 0;
}
```