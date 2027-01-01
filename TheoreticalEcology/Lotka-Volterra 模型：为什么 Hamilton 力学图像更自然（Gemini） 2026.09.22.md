# Lotka-Volterra 模型：为什么 Hamilton 力学图像更自然（Gemini） 2026.09.22

经典 Lotka-Volterra 捕食-被捕食模型为：

```math
\dot x=\alpha x-\beta xy
```

```math
\dot y=-\gamma y+\delta xy
```

其中：

- $`x`$ 表示猎物种群

- $`y`$ 表示捕食者种群

- $`\alpha`$ 是猎物自然增长率

- $`\beta`$ 是捕食率

- $`\gamma`$ 是捕食者自然死亡率

- $`\delta`$ 是捕食者由捕食获得的增长效率

这个系统的相空间分析，确实比 Lagrange 力学更自然地对应 Hamilton 力学。

---

## 1. 相空间中的守恒量

经典 Lotka-Volterra 系统有守恒量：

```math
H(x,y)=\delta x-\gamma \ln x+\beta y-\alpha \ln y
```

沿着系统轨道有：

```math
\frac{dH}{dt}=0
```

因此轨道被限制在 $`H(x,y)`$ 的等值线上。

这意味着系统不会像耗散系统那样趋向稳定平衡点，而是在相空间中沿闭合轨道运动。这一点非常接近 Hamilton 力学中“能量守恒曲线”上的运动。

---

## 2. 对数变量变换

令：

```math
q=\ln x
```

```math
p=\ln y
```

则有：

```math
\dot q=\frac{\dot x}{x}=\alpha-\beta e^p
```

```math
\dot p=\frac{\dot y}{y}=-\gamma+\delta e^q
```

这时系统可以写成 Hamilton 形式。

取 Hamiltonian：

```math
\mathcal H(q,p)=\alpha p-\beta e^p+\gamma q-\delta e^q
```

于是：

```math
\dot q=\frac{\partial \mathcal H}{\partial p}
```

```math
\dot p=-\frac{\partial \mathcal H}{\partial q}
```

因为：

```math
\frac{\partial \mathcal H}{\partial p}=\alpha-\beta e^p
```

```math
-\frac{\partial \mathcal H}{\partial q}=-\gamma+\delta e^q
```

所以在变量 $`(q,p)=(\ln x,\ln y)`$ 下，经典 Lotka-Volterra 模型就是一个二维 Hamilton 系统。

---

## 3. 原变量中的非正则 Hamilton 形式

在原变量 $`(x,y)`$ 中，也可以写成非正则 Hamilton 形式：

```math
\begin{pmatrix} \dot x\\ \dot y \end{pmatrix} = J(x,y)\nabla H(x,y)
```

其中：

```math
J(x,y)=xy \begin{pmatrix} 0 & -1\\ 1 & 0 \end{pmatrix}
```

这里的 $`J(x,y)`$ 不是常数辛矩阵，而是依赖于状态变量的 Poisson 结构。

因此，在原始种群变量中，Lotka-Volterra 不是标准正则 Hamilton 系统，但仍然是 Hamilton 型系统。

---

## 4. 为什么比 Lagrange 图像更自然？

Lagrange 力学通常强调路径的驻值：

```math
\delta S=0
```

其中：

```math
S=\int L(q,\dot q,t)\,dt
```

它更关注“轨道作为路径如何由作用量决定”。

而 Hamilton 力学更关注相空间结构：

- 状态变量成对出现

- 系统沿守恒量等值线运动

- 相空间体积结构被保留

- 动力学由 Hamiltonian 生成

- 轨道是相空间中的流

Lotka-Volterra 模型的核心特征恰恰是相空间中的闭合轨道、守恒量和 Poisson 结构，所以它更自然地类比 Hamilton 力学。

---

## 5. 需要注意的限制

这种 Hamilton 结构主要适用于经典无耗散 Lotka-Volterra 模型。

如果加入环境容量或密度制约，例如：

```math
\dot x=\alpha x\left(1-\frac{x}{K}\right)-\beta xy
```

系统通常不再保持 Hamilton 结构。

这时会出现耗散、吸引子、稳定螺旋或极限环，模型就更接近一般非保守动力系统，而不是经典 Hamilton 系统。

---

## 6. 总结

经典 Lotka-Volterra 模型可以看作一种 Hamilton 型生态动力系统。

在对数变量中：

```math
q=\ln x,\qquad p=\ln y
```

它具有正则 Hamilton 形式：

```math
\dot q=\frac{\partial \mathcal H}{\partial p}
```

```math
\dot p=-\frac{\partial \mathcal H}{\partial q}
```

因此，Lotka-Volterra 的相空间分析确实比 Lagrange 力学图像更自然。

简言之：

```math
\text{Lagrange 图像强调路径的变分原理}
```

```math
\text{Hamilton 图像强调相空间流、守恒量和结构}
```

而经典 Lotka-Volterra 模型最突出的特征，正是相空间中的守恒结构。
