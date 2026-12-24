# 1. 核心定理

对于任意整数 $a, b$，一定存在整数 $x, y$，使得：

$$a \cdot x + b \cdot y = \gcd(a, b)$$

# 2. 递归推导

设当前要求解 $a x + b y = \gcd(a, b)$：

- **递归终点**：当 $b = 0$ 时，$\gcd(a, 0) = a$，显然有一组特解：
    
    $$x = 1, \quad y = 0$$
- **回溯转移**：假设下一层 `exgcd(b, a % b)` 已经算出了一组解 $(x', y')$，满足：
    
    $$b x' + (a \bmod b) y' = \gcd(a, b)$$
    
    将 $a \bmod b = a - \left\lfloor \frac{a}{b} \right\rfloor b$ 代入并重新整理系数：
    
    $$a y' + b \left(x' - \left\lfloor \frac{a}{b} \right\rfloor y'\right) = \gcd(a, b)$$
    
    对比系数即可得到当前层的解：
    
    $$x = y', \quad y = x' - \left\lfloor \frac{a}{b} \right\rfloor y'$$


# 3. 特解、通解与防溢出性质
## 情况1：

- **通解公式**：对于方程 $a x + b y = g$，设 $g = \gcd(a, b)$，$(x_0, y_0)$ 是 `exgcd` 求出的一组特解，则方程 $a x + b y = g$ 的通解为：$$x = x_0 + k \cdot \frac{b}{g}, \quad y = y_0 - k \cdot \frac{a}{g} \quad (k \in \mathbb{Z})$$
## 情况2：

- **通解公式**：对于方程 $a x + b y = l$，设 $g = \gcd(a, b)$，$l$ 是 $g$ 的整数倍，$(x_0, y_0)$ 是 `exgcd` 求出的一组特解（满足 $a x_0 + b y_0 = g$）。先将特解还原为原方程的一组特解：
  $$x_0' = x_0 \cdot \frac{l}{g}, \quad y_0' = y_0 \cdot \frac{l}{g}$$
  则方程 $a x + b y = l$ 的通解为：
  $$x = x_0' + k \cdot \frac{b}{g}, \quad y = y_0' - k \cdot \frac{a}{g} \quad (k \in \mathbb{Z})$$


## 防溢出性质：

- **天然界限（无需在递归内取模）**：当 $a > 0, b > 0$ 时，标准 `exgcd` 回溯算出的特解严格满足：
    
    $$\vert{}x\vert{} \le \frac{b}{g} \le b, \quad \vert{}y\vert{} \le \frac{a}{g} \le a$$
    
    因此只要 $a, b$ 在 `long long` 范围内，递归内部不会溢出，**严禁在递归回溯中对** `**x, y**` **取模**（会破坏 $ax+by=g$ 的整数等式）。



# $exgcd$ 特解 + 逆元处理模板 ：

```
// 快速幂（防溢出版）
auto ksm = [&](int di, int ci, int mod) -> int {
    di %= mod;
    int res = 1;
    while (ci) {
        if (ci & 1) res = (__int128)res * di % mod;
        ci /= 2;
        di = (__int128)di * di % mod;
    }
    return res;
};

// 扩展欧几里得（返回 gcd，求出特解 x, y）
int x, y;
auto exgcd = [&](this auto&& exgcd, int a, int b) -> int {
    if (b == 0) {
        x = 1;
        y = 0;
        return a;
    }
    int g = exgcd(b, a % b);
    int px = x, py = y;
    x = py;
    y = px - py * (a / b);
    return g;
};

// exgcd 求逆元（适用于任意互质的 a, m）
auto inv_exgcd = [&](int a, int m) -> int {
    int g = exgcd(a, m);
    if (g != 1) return -1; // 不互质，无逆元
    return (x % m + m) % m; // 负数模处理
};
```