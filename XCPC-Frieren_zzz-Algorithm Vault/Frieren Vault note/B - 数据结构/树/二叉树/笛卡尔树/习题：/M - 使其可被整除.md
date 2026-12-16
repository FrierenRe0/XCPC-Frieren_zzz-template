# 相关链接 ： 

- 题目链接 ：[使其可被整除 - 题目 - QOJ.ac](https://qoj.ac/contest/1893/problem/9738/statement/zh_cn)

# 核心条件转化

设原序列为 $a_1, a_2, \dots, a_n$，加上整数 $x$ 后得到新序列 $b_i = a_i + x$。

要让整个序列成为“可整除序列”，必须保证**每一个子区间** **$[l, r]$** **都满足整除条件**。对于任意子区间 $[l, r]$，设其最小值为 $b_m = a_m + x$（$l \le m \le r$）：

1. **子区间最小值决定整除门槛**：区间 $[l, r]$ 内所有元素都能被 $b_m$ 整除，意味着区间内所有元素以及它们的相邻差值都必须是 $b_m$ 的倍数。
    
2. **加上** **$x$** **不改变相对大小与相邻差值**：整体加上同一个常数 $x$ 后，元素之间的大小关系和相邻差值均保持不变：
    $$\vert{}b_i - b_{i+1}\vert{} = \vert{}(a_i + x) - (a_{i+1} + x)\vert{} = \vert{}a_i - a_{i+1}\vert{}$$
    
对于整个序列 $[1, n]$，其最小值为 $a_{\min} + x$。要使整段区间（以及所有子区间）满足条件，$a_{\min} + x$ **必须是全局相邻差值** **$\gcd$** **的因数**。因此，先统计所有非零相邻差值 `abs(a[i] - a[i + 1])` 的最大公约数（记为 $G$）：

```
int x = -1;
for (int i = 1; i < n; i++) {
    int c = abs(a[i] - a[i + 1]);
    if (!c) continue;

    if (x == -1) x = c;
    else x = gcd(x, c);
}
```

于是只需分解这个 $\gcd$ 的因数，反推出候选 $x$（满足 $1 \le x \le k$），再逐一检查每个候选 $x$ 的合法性即可。


## 强调 ：为什么会想到用笛卡尔树？且 `check` 只看父子关系就能覆盖所有子区间？

1. **由最小值划分区间**： 由于整体加 $x$ 不改变元素的相对大小，原序列的**小根笛卡尔树结构固定不变**。树上每个节点 $u$ 恰好代表以 $a_u$ 为最小值的极大区间 $[L_u, R_u]$，且以 $a_u$ 为根裂开成**左子区间** **$[L_u, u-1]$**（对应左儿子 `left[u]`）和**右子区间** **$[u+1, R_u]$**（对应右儿子 `right[u]`）。
    
2. **整除的传递性（向上合并 / 向下分裂）**：
    
    - **向上看（父节点覆盖子节点）**：在笛卡尔树中，父节点的值一定小于子节点的值。如果当前节点 $u$ 能被父节点 $p$ 整除，且父节点 $p$ 能被祖父节点 $g$ 整除，那么由整除的传递性（$g \mid p$ 且 $p \mid u \implies g \mid u$），祖父节点 $g$ 必然也能整除 $u$。因此，**任何跨越并包含父节点的子区间，其整除关系都是天然满足的**。
        
    - **向下看（只需递归检查左右子区间）**：对于当前节点 $u$ 统治的区间，只要满足：
        
        1. $u$ 能整除左子区间最小值 `left[u]`，且左子树内部递归合法（说明左子区间所有元素都是 `left[u]` 的倍数 $\implies$ 也都是 $u$ 的倍数）；
            
        2. $u$ 能整除右子区间最小值 `right[u]`，且右子树内部递归合法（说明右子区间所有元素都是 `right[u]` 的倍数 $\implies$ 也都是 $u$ 的倍数）；
            
        
        那么整个区间 $[L_u, R_u]$ 内的**所有元素**就都是 $a_u + x$ 的倍数，从而该节点统治下的所有子区间全部合法！
        
    

**结论**：根本不需要 ST 表求区间差值 $\gcd$，直接沿笛卡尔树做一次 $O(n)$ 的 `dfs`，检查每个节点是否整除其左右儿子即可覆盖全部 $O(n^2)$ 个子区间。


## 复杂度分析

- **时间复杂度**：
    
    - 求全局差分 $\gcd$ 并分解因数：$O(n \log V + \sqrt{V})$（$V \le 10^9$）。
        
    - 单调栈建笛卡尔树：$O(n)$。
        
    - 枚举候选 $x$ 验证：$10^9$ 以内最多有 $f = 1344$ 个因数，单次 `dfs` 遍历 $n$ 个节点，耗时 $O(n \cdot f)$（遇到不整除立刻剪枝返回 `false`）。
        
    - 单组总复杂度：$O\big(\sqrt{V} + n \log V + n \cdot f\big)$。
        
    
- **空间复杂度**：$O(n)$。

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
    int n,k;
    cin >> n >> k;
    vector<int> a(n + 1);
    int mi = INF,mx = -INF;
    int fa;
    for(int i = 1;i <= n;i++) {
        cin >> a[i];
        if(a[i] < mi) {
            fa = i;
        }
        mi = min(a[i],mi);
        mx = max(a[i],mx);
    }
    if(n == 1 || mi == mx) {
        cout << k << " " << (long long)(k + 1) * k / 2 << endl;
        return;
    }

    int x = -1;
    for(int i = 1;i < n;i++) {
        int c = abs(a[i] - a[i + 1]);
        if(!c) continue;

        if(x == -1) x = c;
        else x = gcd(x,c);
    }
    //笛卡尔树 - 用left,right来建立笛卡尔树（图）的信息；
    //left , right 对应是每个节点的左右孩子的下标；
    vector<int> left(n + 1),right(n + 1);
    auto build = [&]() -> void {
        stack<pair<int,int>> st;
        for(int i = 1;i <= n;i++) {
            int k = 0;
            while(!st.empty() && st.top().second > a[i]) {
                k = st.top().first;
                st.pop();
            }
            if(!st.empty()) {
                right[st.top().first] = i;
            }
            if(k) {
                left[i] = k;
            }
            st.push(make_pair(i,a[i]));
        }
    };
    build();
    
    auto get_prime = [&](int x) -> vector<int> {
        int c = x;
        vector<int> p;
        for (int i = 1; i * i <= c; i++)
        {
            if (c % i == 0)
            {
                p.push_back(i);
                if(c / i != i) p.push_back(c / i);
            }
        }
        return p;
    };

    auto dfs = [&](this auto&& dfs,int add,int i) -> bool {
        int cur = a[i] + add;
        if(left[i]) {
            int l = a[left[i]] + add;
            if(l % cur != 0) return false;
            auto vis1 = dfs(add,left[i]);
            if(!vis1) return false;
        }
        if(right[i]) {
            int r = a[right[i]] + add;
            if(r % cur != 0) return false;
            auto vis2 = dfs(add,right[i]);
            if(!vis2) return false;
        }
        return true;
    };

    auto p = get_prime(x);
    int cnt = 0 , sum = 0;
    for(auto& i : p) {
        if(i <= mi) continue;
        int add = i - mi;
        if(add > k) continue;
        if(dfs(add,fa)) {
            cnt++;
            sum += add;
        }
    }
    cout << cnt << " " << sum << endl;
    return;
}
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(0);
    int T = 1;
    cin >> T;
    while (T--) {
        solve();
    }
    return 0;
}
```