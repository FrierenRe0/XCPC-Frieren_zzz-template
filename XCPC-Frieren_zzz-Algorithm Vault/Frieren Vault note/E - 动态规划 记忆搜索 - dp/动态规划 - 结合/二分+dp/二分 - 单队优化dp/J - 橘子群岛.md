## 相关链接 ：

- 题目链接 ：[J-橘子群岛_湖南工业大学第十四届大学生程序设计竞赛（同步赛）](https://ac.nowcoder.com/acm/contest/145566/J)


## 题目简述

在数轴的 $1, 2, \dots, n$ 位置中，选择至少 $1$ 个、至多 $k$ 个位置建设信标，第 $i$ 个位置花费 $a_i$。加上两个无花费的虚拟信标 $0$ 和 $n+1$ 后，将所有信标按坐标升序排列。

给定预算 $P$，求最小的非负整数 $X$，使得存在一种总花费 $\le P$ 的方案，满足任意两个相邻信标的间距 $\le X$。若无解输出 `-1`。

## 核心思路：二分答案 + 单调队列优化 DP

### 1. 为什么可以二分答案 $X$？

答案 $X$ 具有明显的**单调性**：如果最大允许间距为 $X$ 时存在总花费 $\le P$ 的合法方案，那么当允许间距放宽到 $X' > X$ 时，原方案依然合法，总花费仍 $\le P$。

因此可以二分 $X \in [1, n]$（至少选 $1$ 个点时，间距下界至少为 $1$；当 $k \ge 1$ 时，任意选 $1$ 个点最大间距不超过 $n$，故上界为 $n$），将最优化问题转化为判定问题 `check(x)`：

> 固定相邻信标最大距离为 $x$ 时，选 $1 \sim \min(k, n)$ 个信标的最小总花费是否 $\le P$。

### 2. 状态定义与转移方程

如果把状态定义为“前 $i$ 个位置选 $j$ 个（$i$ 可选可不选）”，后续计算距离时无法确定上一个真实信标的位置。因此，令状态直接锚定在**真实信标位置**上：

- **状态定义**：$dp[i][j]$ 表示恰好选了 $j$ 个信标，且**第** **$j$** **个信标建在位置** **$i$** 的最小总花费。
    
- **初始状态**：虚拟起点 $0$ 视为第 $0$ 个信标，$dp[0][0] = 0$。
    
- **转移方程**（对于 $i \in [1, n]$，$j \in [1, \min(k, i)]$）： 第 $j - 1$ 个信标所在位置 $t$ 必须满足 $i - t \le x$ 且 $t < i$，即 $t \in [\max(0, i - x), i - 1]$：
    
    $$dp[i][j] = a_i + \min_{\max(0, i - x) \le t \le i - 1} dp[t][j - 1]$$
    
- **合法答案统计**： 最后一个信标建在位置 $i$ 时，它到虚拟终点 $n+1$ 的距离需满足 $(n + 1) - i \le x$，即 $i \ge n + 1 - x$。因此：
    
    $$\text{cur} = \min_{n + 1 - x \le i \le n,\; 1 \le j \le k} dp[i][j]$$
    
    只要 $\text{cur} \le P$，`check(x)` 就返回 `true`。
    

### 3. 单调队列优化与空间压缩

观察转移方程中的 $\min_{\max(0, i - x) \le t \le i - 1} dp[t][j - 1]$：

- 随着 $i$ 从 $1$ 到 $n$ 递增，候选前驱区间 $[\max(0, i - x), i - 1]$ 的左右端点都**单调不减**，是典型的定长滑动窗口最小值问题。
    
- 可以为每个信标数量 $j \in [0, k]$ 维护一个**单调递增队列** `**m[j]**`，存储 `{花费 val, 信标下标 pos}`，队头始终是当前窗口内花费最小的合法状态。
    

**两个关键实现细节：**

1. **省去二维** `dp` **数组**：由于 `m[j]` 本身只存“在某个位置确实建了第 $j$ 个信标”的合法状态，不需要再维护 `no choose` 转移，也不用显式开 $dp[n][k]$ 数组。
    
2. **倒序枚举** **$j$**：在同一轮 $i$ 中，从 $\min(k, i)$ 倒序枚举到 $1$。这样刚算出的“在 $i$ 处建第 $j$ 个信标”的状态推入 `m[j]` 后，不会在同一轮 $i$ 里被 `j + 1` 层提前当成前驱使用，保证了每个位置最多只选一次。
    

## 复杂度分析

- **时间复杂度**：$O(NK \log N)$
    
    - 单次 `check(x)` 外层枚举 $i$（$n$ 次），内层枚举 $j$（最多 $k$ 次）。每个位置在每一层 `m[j]` 中最多入队、出队各一次，单次判定为 $O(NK)$。
        
    - 外层二分 $X \in [1, n]$，共 $O(\log N)$ 次。
        
    
- **空间复杂度**：$O(N + K)$
    
    - 只保存输入数组 $a$ 和 $k + 1$ 个单调队列。



## 补题代码 ：

```c++
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define endl '\n'
#define ctz __builtin_ctzll         // 二进制表示中末尾连续0的个数
#define clz __builtin_clzll         // 二进驻表示中先导0的个数
#define count1 __builtin_popcountll // 二进制表示中1的个数
const int mod = 1e9 + 7;
const int MOD = 998244353;
const int N = 2e5 + 7;
const int INF = 1e18;

void solve() { 
    int n,k,p;
    cin >> n >> k >> p;
    vector<int> a(n + 1);
    for(int i = 1;i <= n;i++) cin >> a[i];
    k = min(k, n);

    auto check = [&](int x) -> bool {
        vector<deque<pair<int,int>>> m(k + 1);
        // m[i] -> cnt == i，维护选的min
        // first -> val, second -> 下标
        m[0].emplace_back(0, 0);
        
        int cur = INF;
        int can_i = n + 1 - x;
        for(int i = 1;i <= n;i++) {
            int l = max(0LL, i - x);

            for(int j = min(k, i);j >= 1;j--) {
                auto& b_dq = m[j - 1];
                //出队，维护上层区间
                while(!b_dq.empty() && b_dq.front().second < l) {
                    b_dq.pop_front();
                }
                
                if(b_dq.empty()) continue;
                int val = b_dq.front().first + a[i];
                if(i >= can_i) {
                    cur = min(cur, val);
                }

                //入队，维护当前区间：
                auto& dq = m[j];
                while(!dq.empty() && dq.back().first >= val) {
                    dq.pop_back();
                }
                dq.emplace_back(val, i);
            }
        }

        if(cur == INF) return false;
        else return cur <= p;
    };
    
    int l = 1,r = n;
    int ans = n + 1;
    while(l <= r) {
        int mid = (l + r) >> 1;
        if(check(mid)) {
            ans = mid;
            r = mid - 1;
        }
        else l = mid + 1;
    }
    cout << (ans == n + 1 ? -1 : ans) << endl;
    return;
}
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(0);
    int T = 1;
    //cin >> T;
    while (T--) {
        solve();
    }
    return 0;
}
```