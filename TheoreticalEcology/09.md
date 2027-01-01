# 哈密顿力学与捕食模型（ChatGPT） 2026.10.13

Prompt:

请你写一段语雀markdown代码，介绍以下内容：  
1.广义坐标，广义速度，拉格朗日量，没有耗散力下的拉格朗日方程的形式。假设势能仅仅显含广义坐标。  
2.定义广义动量，由此推出动量定理，说明与牛顿第二定律的自洽性。  
3.根据定义的广义动量和原来的广义速度以及拉格朗日量，经过勒让德变换给出哈密顿量，仔细写这个过程。再根据坐标变换方程和拉格朗日方程给出哈密顿正则方程。  
4.以一维谐振子为例，重复上面的过程，最后通过哈密顿正则方程解出坐标和动量的方程，解出结果，画图给出x-p相空间代表点运动轨迹。  
5.根据4说明两种群竞争模型与哈密顿表述的相似性，可以把一个种群数量看成广义坐标，另外一个看成广义动量。

约定：考虑具有完整约束的经典力学系统，约束力为理想约束力；除由势能产生的保守力外，没有其他广义力。势能只依赖广义坐标，即 $`V=V(q)`$，不依赖广义速度和时间。这里“无耗散”还需配合上述保守力假设，才能直接使用下文的 $`L=T-V`$。

## 1. 广义坐标、广义速度与拉格朗日方程

### 1.1 广义坐标与广义速度

如果系统具有 $`n`$ 个自由度，可以用 $`n`$ 个独立变量描述其构型：

```math
q=(q_1,q_2,\ldots,q_n).
```

这些变量称为**广义坐标**，可以是位置、角度或其他能够确定构型的变量，不一定具有长度的量纲。

相应的**广义速度**为

```math
\dot q_i=\frac{dq_i}{dt}.
```

若第 $`a`$ 个质点的位置写成 $`\mathbf r_a=\mathbf r_a(q,t)`$，其实际速度为

```math
\dot{\mathbf r}_a =\sum_{i=1}^{n}\frac{\partial\mathbf r_a}{\partial q_i}\dot q_i +\frac{\partial\mathbf r_a}{\partial t}.
```

因此，广义速度是描述构型变化的变量，实际速度由坐标变换计算得到。

### 1.2 拉格朗日量与运动方程

定义**拉格朗日量**

```math
L(q,\dot q,t)=T(q,\dot q,t)-V(q).
```

在上述假设下，拉格朗日方程为

```math
\boxed{ \frac{d}{dt}\left(\frac{\partial L}{\partial\dot q_i}\right) -\frac{\partial L}{\partial q_i}=0, \qquad i=1,\ldots,n. }
```

由于势能不依赖广义速度，也可以写为

```math
\frac{d}{dt}\left(\frac{\partial T}{\partial\dot q_i}\right) =\frac{\partial T}{\partial q_i}-\frac{\partial V}{\partial q_i}.
```

## 2. 广义动量、动量定理与牛顿第二定律

### 2.1 广义动量

与 $`q_i`$ 共轭的**广义动量**定义为

```math
\boxed{p_i=\frac{\partial L}{\partial\dot q_i}.}
```

结合拉格朗日方程，得到广义动量的演化方程：

```math
\boxed{ \dot p_i=\frac{\partial L}{\partial q_i} =\frac{\partial T}{\partial q_i}-\frac{\partial V}{\partial q_i}. }
```

积分后得到广义冲量形式：

```math
p_i(t_2)-p_i(t_1) =\int_{t_1}^{t_2}\frac{\partial L}{\partial q_i}\,dt.
```

注意：势能对应的广义力为 $`Q_i=-\partial V/\partial q_i`$，但一般不能直接写成 $`\dot p_i=Q_i`$，因为动能也可能依赖 $`q_i`$。只有当 $`\partial T/\partial q_i=0`$ 时，该式才成立。

若 $`L`$ 不含某个坐标 $`q_i`$，该坐标称为循环坐标，此时

```math
\frac{\partial L}{\partial q_i}=0 \quad\Longrightarrow\quad p_i=\text{常量}.
```

### 2.2 与牛顿第二定律的一致性

以惯性系中一个质量恒定的质点为例，取笛卡尔坐标 $`q=(x,y,z)`$：

```math
T=\frac12m(\dot x^2+\dot y^2+\dot z^2), \qquad L=T-V(x,y,z).
```

于是

```math
p_x=m\dot x, \qquad \dot p_x=-\frac{\partial V}{\partial x}=F_x.
```

三个方向合起来就是

```math
\boxed{ \frac{d\mathbf p}{dt}=\mathbf F, \qquad m\ddot{\mathbf r}=\mathbf F. }
```

这正是通常的动量定理与牛顿第二定律。质量恒定时，二者完全等价。

更一般地，对 $`T=\sum_a m_a\dot{\mathbf r}_a^2/2`$，有

```math
p_i=\sum_a m_a\dot{\mathbf r}_a\cdot \frac{\partial\mathbf r_a}{\partial q_i},
```

```math
\frac{d}{dt}\frac{\partial T}{\partial\dot q_i} -\frac{\partial T}{\partial q_i} =\sum_a m_a\ddot{\mathbf r}_a\cdot \frac{\partial\mathbf r_a}{\partial q_i}.
```

牛顿方程在允许的构型变化方向上投影后，便得到拉格朗日方程；理想约束力在这些方向上的总贡献为零。

**广义动量不一定是线动量，也不一定等于 **$`m\dot q_i`$**。**例如平面极坐标下

```math
T=\frac12m(\dot r^2+r^2\dot\theta^2), \qquad p_r=m\dot r, \qquad p_\theta=mr^2\dot\theta.
```

其中 $`p_\theta`$ 是角动量，径向方程则为

```math
\dot p_r=mr\dot\theta^2-\frac{\partial V}{\partial r}.
```

这说明坐标几何带来的项必须保留。

## 3. 勒让德变换与哈密顿正则方程

### 3.1 从广义速度改用广义动量

拉格朗日量的独立变量是 $`(q,\dot q,t)`$，希望将其改写为以 $`(q,p,t)`$ 为独立变量的函数。

首先利用

```math
p_i=\frac{\partial L(q,\dot q,t)}{\partial\dot q_i}
```

建立速度与动量之间的关系。若速度 Hessian 非退化，即

```math
\det\left( \frac{\partial^2L}{\partial\dot q_i\partial\dot q_j} \right)\ne0,
```

便可以局部反解出

```math
\dot q_i=v_i(q,p,t).
```

这是把 $`(q,\dot q)`$ 换成 $`(q,p)`$ 的关键条件；若矩阵退化，需要另外处理约束。

### 3.2 勒让德变换的定义

对广义速度作勒让德变换，定义**哈密顿量**：

```math
\boxed{ H(q,p,t) =\sum_{i=1}^{n}p_i v_i(q,p,t) -L\bigl(q,v(q,p,t),t\bigr). }
```

通常简写为

```math
H=\sum_i p_i\dot q_i-L.
```

但右侧的每个 $`\dot q_i`$ 都必须替换成 $`v_i(q,p,t)`$，才能真正得到只依赖 $`(q,p,t)`$ 的哈密顿量。

### 3.3 展开全微分，推出正则方程

把 $`q,p,t`$ 看作新的独立变量，对 $`H`$ 求全微分：

```math
\begin{aligned} dH &=\sum_i v_i\,dp_i+\sum_i p_i\,dv_i-dL\\ &=\sum_i v_i\,dp_i+\sum_i p_i\,dv_i -\sum_i\frac{\partial L}{\partial q_i}\,dq_i -\sum_i\frac{\partial L}{\partial\dot q_i}\,dv_i -\frac{\partial L}{\partial t}\,dt. \end{aligned}
```

由于 $`\partial L/\partial\dot q_i=p_i`$，所有 $`dv_i`$ 项抵消：

```math
dH=\sum_i v_i\,dp_i -\sum_i\frac{\partial L}{\partial q_i}\,dq_i -\frac{\partial L}{\partial t}\,dt.
```

另一方面，直接对 $`H(q,p,t)`$ 求微分：

```math
dH=\sum_i\frac{\partial H}{\partial q_i}\,dq_i +\sum_i\frac{\partial H}{\partial p_i}\,dp_i +\frac{\partial H}{\partial t}\,dt.
```

比较系数，并使用速度—动量变换关系 $`v_i=\dot q_i`$，得到

```math
\frac{\partial H}{\partial p_i}=\dot q_i, \qquad \frac{\partial H}{\partial q_i} =-\frac{\partial L}{\partial q_i}.
```

再由拉格朗日方程 $`\dot p_i=\partial L/\partial q_i`$，得到**哈密顿正则方程**：

```math
\boxed{ \dot q_i=\frac{\partial H}{\partial p_i}, \qquad \dot p_i=-\frac{\partial H}{\partial q_i}. }
```

同时有

```math
\frac{\partial H}{\partial t}=-\frac{\partial L}{\partial t},
```

其中 $`H`$ 的偏导固定 $`(q,p)`$，$`L`$ 的偏导固定 $`(q,\dot q)`$。

沿真实运动轨迹，

```math
\frac{dH}{dt} =\sum_i\left( \frac{\partial H}{\partial q_i}\dot q_i +\frac{\partial H}{\partial p_i}\dot p_i \right)+\frac{\partial H}{\partial t} =\frac{\partial H}{\partial t}.
```

因此，若 $`H`$ 不显含时间，则 $`H`$ 守恒。

### 3.4 何时哈密顿量等于机械能？

若坐标变换不显含时间，而且动能是广义速度的二次齐次函数，

```math
T=\frac12\sum_{i,j}M_{ij}(q)\dot q_i\dot q_j,
```

则由欧拉齐次函数定理，

```math
\sum_i p_i\dot q_i =\sum_i\frac{\partial T}{\partial\dot q_i}\dot q_i=2T.
```

所以

```math
\boxed{H=2T-(T-V)=T+V.}
```

这是常见的机械能形式。若坐标变换显含时间，或存在更一般的速度依赖项，不能直接套用 $`H=T+V`$。

## 4. 一维谐振子：从拉格朗日量到相空间轨迹

设质点质量为 $`m>0`$，弹簧劲度系数为 $`k>0`$，以平衡位置为原点，并记

```math
\omega=\sqrt{\frac{k}{m}}.
```

### 4.1 广义坐标、拉格朗日量与运动方程

取广义坐标 $`q=x`$，广义速度为 $`\dot x`$：

```math
T=\frac12m\dot x^2, \qquad V=\frac12kx^2, \qquad L=\frac12m\dot x^2-\frac12kx^2.
```

拉格朗日方程给出

```math
m\ddot x+kx=0.
```

### 4.2 广义动量与动量定理

```math
p=\frac{\partial L}{\partial\dot x}=m\dot x, \qquad \dot p=\frac{\partial L}{\partial x}=-kx.
```

即 $`\dot p=F`$，其中弹簧力 $`F=-kx`$，与牛顿第二定律一致。

### 4.3 逐步进行勒让德变换

先从动量定义反解速度：

```math
\dot x=\frac{p}{m}.
```

再代入哈密顿量定义：

```math
\begin{aligned} H(x,p) &=p\dot x-L(x,\dot x)\\ &=p\frac{p}{m} -\left[\frac12m\left(\frac{p}{m}\right)^2-\frac12kx^2\right]\\ &=\boxed{\frac{p^2}{2m}+\frac12kx^2}. \end{aligned}
```

### 4.4 从哈密顿正则方程求解

正则方程为

```math
\boxed{ \dot x=\frac{p}{m}, \qquad \dot p=-kx. }
```

对第一式求时间导数，再代入第二式：

```math
\ddot x=\frac{\dot p}{m} =-\frac{k}{m}x =-\omega^2x.
```

给定初值 $`x(0)=x_0`$、$`p(0)=p_0`$，解为

```math
\boxed{ x(t)=x_0\cos(\omega t) +\frac{p_0}{m\omega}\sin(\omega t), }
```

```math
\boxed{ p(t)=p_0\cos(\omega t) -m\omega x_0\sin(\omega t). }
```

也可以用振幅和初相位表示：

```math
x(t)=A\cos(\omega t+\varphi), \qquad p(t)=-m\omega A\sin(\omega t+\varphi),
```

其中

```math
A=\sqrt{x_0^2+\left(\frac{p_0}{m\omega}\right)^2}, \quad A\cos\varphi=x_0, \quad -m\omega A\sin\varphi=p_0.
```

当 $`A=0`$ 时，系统停在原点；当 $`A>0`$ 时，周期为 $`T=2\pi/\omega`$。

### 4.5 $`x`$–$`p`$ 相空间中的轨迹

以 $`x`$ 为横轴、$`p`$ 为纵轴，系统在时刻 $`t`$ 的状态由一个代表点 $`(x(t),p(t))`$ 表示。

由于哈密顿量不显含时间，

```math
H=\frac{p^2}{2m}+\frac12kx^2=E.
```

当 $`E>0`$ 时，消去时间得到

```math
\boxed{ \frac{x^2}{A^2} +\frac{p^2}{(m\omega A)^2}=1, \qquad E=\frac12kA^2. }
```

因此，轨迹是一条以原点为中心的椭圆。它的横向半轴为 $`A`$，纵向半轴为 $`m\omega A`$；在归一化坐标 $`X=x/A`$、$`P=p/(m\omega A)`$ 下，轨迹成为单位圆。

取 $`x(0)=A>0`$、$`p(0)=0`$，此时 $`\dot p(0)=-kA<0`$，代表点从椭圆最右端向下运动，所以按上述坐标轴约定，轨迹方向为**顺时针**。

下图取 $`m=1\,\mathrm{kg}`$、$`k=4\,\mathrm{N/m}`$、$`A=1\,\mathrm m`$：

```math
\omega=2\,\mathrm{s}^{-1}, \quad x(t)=(1\,\mathrm m)\cos(\omega t), \quad p(t)=-(2\,\mathrm{kg\,m/s})\sin(\omega t), \quad T=\pi\,\mathrm s.
```

![图 522](./images/fig062.png)

语雀插图说明：将配套 PNG 图片上传到语雀，使用语雀生成的图片地址替换上面的 harmonic_phase_space.png。

## 5. 两种群模型与哈密顿表述：相似性及适用边界

### 5.1 两个种群数量可以组成二维状态空间

设两个种群数量分别为 $`N_1(t)`$、$`N_2(t)`$，一般模型写成

```math
\dot N_1=f(N_1,N_2), \qquad \dot N_2=g(N_1,N_2).
```

这与谐振子的 $`\dot x=p/m`$、$`\dot p=-kx`$ 一样，都由两个一阶方程描述，可以在二维状态空间中画出代表点的轨迹。

因此，在理解状态变量这一层面，可以把一个种群数量类比为广义坐标，另一个类比为广义动量。但要把它们严格视为正则共轭变量，还必须检验是否存在相应的哈密顿结构。

### 5.2 标准两种群竞争模型通常不是正则哈密顿系统

以经典 Lotka–Volterra 竞争模型为例：

```math
\begin{cases} \dot N_1=N_1(r_1-a_{11}N_1-a_{12}N_2),\\ \dot N_2=N_2(r_2-a_{21}N_1-a_{22}N_2), \end{cases}
```

其中所有参数取正值；交叉项均为负，表示两个种群相互抑制。

若直接令 $`q=N_1`$、$`p=N_2`$，要满足

```math
\dot q=\frac{\partial H}{\partial p}, \qquad \dot p=-\frac{\partial H}{\partial q},
```

则对光滑的 $`H`$，由混合偏导相等，必须有

```math
\frac{\partial f}{\partial N_1} +\frac{\partial g}{\partial N_2}=0.
```

然而，该竞争模型中

```math
\frac{\partial f}{\partial N_1} +\frac{\partial g}{\partial N_2} =r_1+r_2-(2a_{11}+a_{21})N_1 -(a_{12}+2a_{22})N_2,
```

通常不为零。因此，不能直接把两个种群数量当作标准正则坐标与动量。

若存在正的共存平衡点 $`(N_1^*,N_2^*)`$，该处的散度为

```math
-a_{11}N_1^*-a_{22}N_2^*<0.
```

当这个平衡点稳定时，附近轨迹会向它收敛；而无耗散谐振子的非零能量轨迹是封闭椭圆，不会向原点收敛。

### 5.3 捕食—被捕食模型给出更严格的哈密顿类比

如果希望说明“两种群相互作用产生周期轨道，并具有守恒量”，经典例子是捕食—被捕食模型：

```math
\dot X=X(a-bY), \qquad \dot Y=Y(cX-d), \qquad a,b,c,d>0.
```

这里 $`X`$ 为被捕食者数量，$`Y`$ 为捕食者数量。两种群相互作用的符号相反，因此它与上述竞争模型不同。

正平衡点为

```math
X^*=\frac dc, \qquad Y^*=\frac ab.
```

对正种群数量作可逆变换：

```math
q=\ln\frac{X}{X^*}, \qquad p=-\ln\frac{Y}{Y^*}.
```

于是 $`X=X^*e^q`$、$`Y=Y^*e^{-p}`$，原方程变为

```math
\dot q=a(1-e^{-p}), \qquad \dot p=d(1-e^q).
```

定义生态模型的哈密顿函数

```math
\boxed{ \mathcal H(q,p) =d(e^q-q-1)+a(e^{-p}+p-1). }
```

直接求偏导可验证

```math
\frac{\partial\mathcal H}{\partial p}=a(1-e^{-p})=\dot q,
```

```math
-\frac{\partial\mathcal H}{\partial q}=d(1-e^q)=\dot p.
```

因此，变换后的变量确实满足哈密顿正则方程，并且

```math
\frac{d\mathcal H}{dt}=0.
```

这里的 $`\mathcal H`$ 是生态动力学的守恒函数，不是机械能，$`p`$ 也不具有机械动量的物理含义。

在平衡点附近，$`q,p`$ 很小，对指数函数作二阶展开：

```math
\mathcal H(q,p) \approx\frac12dq^2+\frac12ap^2.
```

对应的线性化正则方程为

```math
\dot q\approx ap, \qquad \dot p\approx-dq, \qquad \ddot q+ad\,q\approx0.
```

它与一维谐振子的方程具有相同形式，角频率为 $`\sqrt{ad}`$，附近的等值线近似为椭圆。这就建立了与第 4 节的直接联系。

**准确的理解是：**两个种群数量可以组成类似 $`(x,p)`$ 的二维状态空间；标准竞争模型通常只具有这种状态空间层面的相似性，而经典捕食—被捕食模型经过适当变量变换后，可以得到严格的正则哈密顿表述。
