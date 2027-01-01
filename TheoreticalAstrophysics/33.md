# 光复合导致的电子气体冷却：为什么平均能量是k_B T而不是1.5 k_BT？ 2026.12.22 （ChatGPT）

## 1. 问题的提出

在讨论电子气体的冷却过程时，光复合（Radiative Recombination）造成的能量损失可以写成：

```math
L_C^R=N_eN^+\alpha^{(1)}(T)k_BT
```

其中：

- $`N_e`$：电子数密度；

- $`N^+`$：离子数密度；

- $`\alpha^{(1)}(T)`$：总光复合系数；

- $`k_BT`$：每次复合对应的平均电子动能损失。

这里容易产生一个疑问：

对于满足麦克斯韦速度分布的电子气体，其平均动能明明是

```math
\langle E\rangle=\frac{3}{2}k_BT
```

为什么光复合造成的能量损失却使用 $`k_BT`$，而不是 $`\frac{3}{2}k_BT`$？

关键在于：**参与光复合的电子并不是从整个电子系综中等概率抽取的。光复合截面与电子速度有关，因此复合过程会对电子的速度分布进行选择性加权。**

## 2. 整个电子气体的平均动能

对于温度为 $`T`$ 的麦克斯韦电子气体，归一化速度分布函数为：

```math
f(v)=4\pi\left(\frac{m_e}{2\pi k_BT}\right)^{3/2} v^2\exp\left(-\frac{m_ev^2}{2k_BT}\right)
```

满足：

```math
\int_0^\infty f(v)\,dv=1
```

电子的平均动能为：

```math
\begin{aligned} \langle E\rangle &=\int_0^\infty \frac12m_ev^2f(v)\,dv\\ &=\frac32k_BT \end{aligned}
```

这是对整个电子系综进行统计得到的结果。

但是，光复合并不会让所有电子以相同的概率发生复合。

## 3. 参与光复合的电子的平均动能

### 3.1 复合系数的定义

设电子与离子发生光复合的截面为 $`\beta_{cj}(v)`$，其中 $`j`$ 表示复合后原子所处的能级。

对于速度处于 $`v`$ 到 $`v+dv`$ 之间的电子，其参与光复合的概率与以下三个因素有关：

1. 电子的速度分布 $`f(v)`$；

2. 电子的相对速度 $`v`$；

3. 光复合截面 $`\beta_{cj}(v)`$。

因此，复合到能级 $`j`$ 的复合系数为：

```math
\alpha_j(T)=\int_0^\infty f(v)v\beta_{cj}(v)\,dv
```

总复合系数为：

```math
\alpha^{(1)}(T)=\sum_{j=1}^{\infty}\alpha_j(T)
```

### 3.2 复合电子的速度分布

由于复合概率与 $`v\beta_{cj}(v)`$ 成正比，因此，参与复合的电子并不服从原来的麦克斯韦速度分布。

对于复合到能级 $`j`$ 的电子，其归一化速度分布为：

```math
f_j^{\mathrm{rec}}(v) = \frac{f(v)v\beta_{cj}(v)}{\alpha_j(T)}
```

由此可得，参与该复合过程的电子的平均动能为：

```math
\boxed{ \langle E\rangle_j^{\mathrm{rec}} = \frac{ \displaystyle\int_0^\infty \frac12m_ev^2f(v)v\beta_{cj}(v)\,dv }{ \displaystyle\int_0^\infty f(v)v\beta_{cj}(v)\,dv } }
```

这与整个电子气体的平均动能有本质区别。

### 3.3 光复合导致的总能量损失

严格来说，电子气体因光复合损失的动能应当写为：

```math
L_C^R = N_eN^+ \sum_{j=1}^{\infty} \int_0^\infty \frac12m_ev^2f(v)v\beta_{cj}(v)\,dv
```

如果定义复合电子的整体平均动能为：

```math
\langle E\rangle^{\mathrm{rec}} = \frac{ \displaystyle\sum_j\int_0^\infty \frac12m_ev^2f(v)v\beta_{cj}(v)\,dv }{ \alpha^{(1)}(T) }
```

那么：

```math
\boxed{ L_C^R=N_eN^+\alpha^{(1)}(T) \langle E\rangle^{\mathrm{rec}} }
```

因此，问题转化为：在什么条件下，$`\langle E\rangle^{\mathrm{rec}}=k_BT`$？

## 4. 为什么在一定近似下可以得到 $`k_BT`$？

### 4.1 对光复合截面作近似

考虑一种简化的速度依赖关系：

```math
\beta_{cj}(v)\propto\frac{1}{v^2}
```

这种速度依赖关系可以在一定条件下作为光电电离与光复合之间 Milne 关系的近似结果。

将其代入复合系数的积分：

```math
\begin{aligned} f(v)v\beta_{cj}(v) &\propto v^2e^{-\frac{m_ev^2}{2k_BT}} \cdot v\cdot\frac{1}{v^2}\\ &\propto v e^{-\frac{m_ev^2}{2k_BT}} \end{aligned}
```

可以看到，参与复合的电子的速度分布已经不再是原来的麦克斯韦分布。

### 4.2 计算复合电子的平均动能

定义：

```math
a=\frac{m_e}{2k_BT}
```

那么：

```math
\begin{aligned} \langle E\rangle^{\mathrm{rec}} &= \frac{m_e}{2} \frac{\displaystyle\int_0^\infty v^3e^{-av^2}\,dv} {\displaystyle\int_0^\infty ve^{-av^2}\,dv} \end{aligned}
```

利用高斯积分公式：

```math
\int_0^\infty ve^{-av^2}\,dv =\frac{1}{2a}
```

以及：

```math
\int_0^\infty v^3e^{-av^2}\,dv =\frac{1}{2a^2}
```

得到：

```math
\begin{aligned} \langle E\rangle^{\mathrm{rec}} &=\frac{m_e}{2} \frac{\frac{1}{2a^2}}{\frac{1}{2a}}\\ &=\frac{m_e}{2a}\\ &=\frac{m_e}{2}\frac{2k_BT}{m_e} \end{aligned}
```

最终：

```math
\boxed{ \langle E\rangle^{\mathrm{rec}}=k_BT }
```

于是：

```math
\boxed{ L_C^R=N_eN^+\alpha^{(1)}(T)k_BT }
```

这就是教材中出现 $`k_BT`$ 而不是 $`\frac32k_BT`$ 的一种物理解释。

## 5. 从能量空间理解这一结果

上述结论还可以从能量分布的角度更加直观地理解。

令电子动能为：

```math
E=\frac12m_ev^2
```

对于整个麦克斯韦电子气体，其动能概率密度为：

```math
p(E)\propto\sqrt{E}e^{-E/k_BT}
```

其中的 $`\sqrt E`$ 因子来自三维速度空间的态密度。

而在 $`\beta_{cj}(v)\propto v^{-2}`$ 的近似下，参与光复合的电子的动能概率密度变为：

```math
p_{\mathrm{rec}}(E)\propto e^{-E/k_BT}
```

两者的区别在于，复合过程的速度依赖性抵消了原来动能分布中的 $`\sqrt E`$ 因子。

因此，复合电子的平均动能为：

```math
\begin{aligned} \langle E\rangle^{\mathrm{rec}} &= \frac{\displaystyle\int_0^\infty Ee^{-E/k_BT}\,dE} {\displaystyle\int_0^\infty e^{-E/k_BT}\,dE}\\ &= \frac{(k_BT)^2}{k_BT}\\ &=k_BT \end{aligned}
```

这说明，复合过程对电子的速度分布进行了选择性加权，使得参与复合的电子平均动能低于整个电子气体的平均动能。

## 6. 能不能把系数吸收到复合截面中？

数学上可以引入一个无量纲修正因子：

```math
\eta(T)= \frac{\langle E\rangle^{\mathrm{rec}}}{k_BT}
```

于是，能量损失可以统一写成：

```math
\boxed{ L_C^R=N_eN^+\alpha^{(1)}(T)\eta(T)k_BT }
```

不同情况下：

- 如果所有电子等概率参与复合，则 $`\eta=\frac32`$；

- 如果复合截面满足 $`\beta_{cj}(v)\propto v^{-2}`$，则 $`\eta=1`$；

- 对于真实的复合截面，$`\eta`$ 一般还可能依赖于温度和原子种类。

需要注意，不能直接修改 $`\beta_{cj}(v)`$ 的定义来吸收这个系数，因为它本身具有明确的物理意义，是光复合截面。

## 7. 结论与适用条件

教材使用 $`k_BT`$ 而不是 $`\frac32k_BT`$，其物理本质是：

**光复合不是从电子气体中随机抽取一个电子，而是按照电子速度相关的复合概率进行选择。由于低速电子通常具有更大的光复合截面，参与复合的电子的平均动能可以低于整个电子气体的平均动能。**

在 $`\beta_{cj}(v)\propto v^{-2}`$ 的简化近似下，恰好得到：

```math
\langle E\rangle^{\mathrm{rec}}=k_BT
```

但这并不是普适恒等式。

对于真实的光复合截面，应该从具体的 $`\beta_{cj}(v)`$ 出发计算能量加权积分。教材直接采用 $`k_BT`$，实际上包含了对复合过程的进一步近似；如果没有明确给出截面的速度依赖关系，就不能仅凭麦克斯韦分布严格推出这一结果。

---

**核心区别：**

```math
\boxed{ \begin{aligned} \text{整个电子气体：}&\quad \langle E\rangle=\frac32k_BT\\[4pt] \text{参与光复合的电子：}&\quad \langle E\rangle^{\mathrm{rec}} =\eta(T)k_BT \end{aligned} }
```

两者统计的对象不同，因此平均动能不必相同。
