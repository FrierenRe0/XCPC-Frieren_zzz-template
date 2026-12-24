### 1.1 核心定理

对于任意整数 $a, b$，一定存在整数 $x, y$，使得：

$$a \cdot x + b \cdot y = \gcd(a, b)$$

### 1.2 递归推导

设当前要求解 $a x + b y = \gcd(a, b)$：

- **递归终点**：当 $b = 0$ 时，$\gcd(a, 0) = a$，显然有一组特解：
    
    $$x = 1, \quad y = 0$$
- **回溯转移**：假设下一层 `exgcd(b, a % b)` 已经算出了一组解 $(x', y')$，满足：
    
    $$b x' + (a \bmod b) y' = \gcd(a, b)$$
    
    将 $a \bmod b = a - \left\lfloor \frac{a}{b} \right\rfloor b$ 代入并重新整理系数：
    
    $$a y' + b \left(x' - \left\lfloor \frac{a}{b} \right\rfloor y'\right) = \gcd(a, b)$$
    
    对比系数即可得到当前层的解：
    
    $$x = y', \quad y = x' - \left\lfloor \frac{a}{b} \right\rfloor y'$$

### 1.3 特解、通解与防溢出性质

- **通解公式**：设 $g = \gcd(a, b)$，$(x_0, y_0)$ 是 `exgcd` 求出的一组特解，则方程 $a x + b y = g$ 的通解为：
    
    $$x = x_0 + k \cdot \frac{b}{g}, \quad y = y_0 - k \cdot \frac{a}{g} \quad (k \in \mathbb{Z})$$
- **天然界限（无需在递归内取模）**：当 $a > 0, b > 0$ 时，标准 `exgcd` 回溯算出的特解严格满足：
    
    $$\vert{}x\vert{} \le \frac{b}{g} \le b, \quad \vert{}y\vert{} \le \frac{a}{g} \le a$$
    
    因此只要 $a, b$ 在 `long long` 范围内，递归内部不会溢出，**严禁在递归回溯中对** `**x, y**` **取模**（会破坏 $ax+by=g$ 的整数等式）。