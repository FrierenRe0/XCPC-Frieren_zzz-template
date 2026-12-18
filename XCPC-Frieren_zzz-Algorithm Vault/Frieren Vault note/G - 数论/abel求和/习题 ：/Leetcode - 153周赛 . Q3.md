
## 题目链接 ： 

- 题目链接 : [3500. 将数组分割为子数组的最小代价](https://leetcode.cn/problems/minimum-cost-to-divide-array-into-subarrays/)

### 1. 暴力做法：二维 DP — $O(n^3)$  -  超时

第 $t$ 段是 $[l, r]$（即 $(j, i]$，其中 $j = l - 1$），题目给的代价是：

$$\big(\text{pre}[i] + k \cdot t\big) \cdot \big(\text{pre\_cost}[i] - \text{pre\_cost}[j]\big)$$

- **状态定义**：`dp[i][t]` 表示把前 $i$ 个元素（`0..i-1`）分成 $t$ 段的最小总代价。
    
- **状态转移**：枚举最后一段的起点 $j$（$t - 1 \le j < i$）：
    
    $$dp[i][t] = \min_{t-1 \le j < i} \Big\{ dp[j][t-1] + (\text{pre}[i] + k \cdot t) \cdot (\text{pre\_cost}[i] - \text{pre\_cost}[j]) \Big\}$$
    
- **初始与答案**：`dp[0][0] = 0`，其余 `INF`；答案为 $\min_{1 \le t \le n} dp[n][t]$。
  


### 2. 优化到一维：费用提前计算（贡献重组） — $O(n^2)$

把代价里的 $k \cdot t$ 拆出来单独看：

- 第 $1$ 段每个元素的 `cost` 被乘了 $1$ 个 $k$；
    
- 第 $2$ 段每个元素的 `cost` 被乘了 $2$ 个 $k$；
    
- 第 $3$ 段每个元素的 `cost` 被乘了 $3$ 个 $k$；
    
- ……
    

换个角度**横着看**（这就是你之前感受到的“像 Abel 求和 / 差分重组”的那一下）：

- 全体 `cost[0..n-1]` 至少都要乘 $1$ 个 $k$；
    
- 每多切一刀在位置 $j$（即新开一段 $(j, \dots]$），**从** **$j$** **到末尾** **$n$** **的所有剩余** `**cost**`，都会因为段号集体 $+1$ 而**多贡献一个** **$k$**：
    
    $$k \cdot (\text{cost}[j] + \text{cost}[j+1] + \dots + \text{cost}[n-1]) = k \cdot (\text{all} - \text{pre\_cost}[j])$$
    

这样就把 $t$ 彻底消掉了：

- **状态定义**：`dp[i]` 表示前 $i$ 个元素的最小总代价（第一段从 $j=0$ 开始切，刚好自动加上了 $1 \cdot k \cdot (\text{all} - 0)$）。
    
- **转移方程**：
    $$dp[i] = \min_{0 \le j < i} \Big\{ dp[j] + (\text{pre\_cost}[i] - \text{pre\_cost}[j]) \cdot \text{pre}[i] + (\text{all} - \text{pre\_cost}[j]) \cdot k \Big\}$$


## 代码展示 ：

```c++
class Solution {
public:
    long long minimumCost(vector<int>& nums, vector<int>& cost, int k) {
        const long long INF = 1e18;
        int n = nums.size();
        // cost -> 前缀和
        vector<int> pre_cost(n + 1);
        for(int i = 0;i < n;i++) pre_cost[i + 1] = pre_cost[i] + cost[i];
        
        // nums -> 前缀和
        vector<int> pre(n + 1);
        for(int i = 0;i < n;i++) pre[i + 1] = pre[i] + nums[i];

        int all = pre_cost[n];

        vector<long long> dp(n + 1,INF);
        dp[0] = 0;
        for(int i = 1;i <= n;i++) {
            int p = pre[i];
            for(int j = i - 1;j >= 0;j--) {
                dp[i] = min(dp[i] , 1LL * dp[j] + 1LL * (pre_cost[i] - pre_cost[j]) * p + 1LL * (all - pre_cost[j]) * k);
            }
        }
        return dp[n];
    }
};
```