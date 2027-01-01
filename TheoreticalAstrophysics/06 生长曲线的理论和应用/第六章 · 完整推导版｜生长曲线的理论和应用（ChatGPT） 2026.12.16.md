# 第六章 · 完整推导版｜生长曲线的理论和应用（ChatGPT） 2026.12.16

刘富坤《理论天体物理》课件，PDF 第 291–314 页。读这一章，先想一个问题：视线上能吸收光的原子增加到 4 倍，吸收线的面积也会增加到 4 倍吗？

**只有弱线近似如此。** 线心饱和后，面积增长很慢。等到阻尼翼主导，原子数增加到 4 倍，面积约变成 2 倍。这里假定是同一条线，其他大气参数不变。

### 阅读约定

课件里的 $`\tau_\nu^\sigma`$ 在下文简写为 $`\tau_\nu`$，$`a_\nu`$ 写作 $`\alpha_\nu`$，以免和阻尼参数 $`a`$ 混淆。$`\log`$ 为常用对数，$`\ln`$ 为自然对数。密度用 $`\mathrm{cm}^{-3}`$，柱密度用 $`\mathrm{cm}^{-2}`$。频率与波长的换算均按窄线近似处理。

推导从本章采用的物理模型出发。第四章的纯散射解、第五章的微电场分布是已知输入。闵纳特公式是满足两个极限的经验插值。下面也补出课件略过的渐近积分和温度反演步骤。

## 1. 从观测出发，为什么量面积？（§6.1）

摄谱仪会把窄线摊宽，使线心变浅。只要仪器响应归一化、局部连续谱近似平坦、积分覆盖整条孤立谱线，缺失的总面积就基本不变。这让我们在看不清轮廓细节时仍能测量吸收。

设连续谱流量为 $`F_c`$，实测流量为 $`F_\lambda`$。剩余流量比 $`r_\lambda`$、线深 $`R_\lambda`$ 和等值宽度依次为

```math
r_\lambda=\frac{F_\lambda}{F_c},\quad R_\lambda=1-r_\lambda,\quad W_\lambda=\int R_\lambda\,d\lambda .
```

![图 223](./images/fig108.png)

图 1｜两块绿色面积相等。右图矩形高为 1，宽就等于面积。比如平均线深为 0.2，覆盖 0.5 Å，则等值宽度为 0.1 Å。它和半高全宽是两个不同的量。

### 1.1 仪器展宽为什么近似保面积？

令归一化线深为 $`R`$，仪器响应为 $`G`$，满足 $`\int G(x)\,dx=1`$。在连续谱近似为常数时，卷积后

```math
R_{\mathrm{obs}}(\lambda)=1-\frac{\int F(t)G(\lambda-t)\,dt}{F_c} =\int R(t)G(\lambda-t)\,dt .
```

先对观测波长积分，再交换积分次序，

```math
W_{\mathrm{obs}}=\int R(t)\left[\int G(\lambda-t)\,d\lambda\right]dt =\int R(t)\,dt=W_{\mathrm{true}}.
```

若只积分线心附近，方括号就可能小于 1。这也是展宽后要重新检查积分窗口的原因。

### 1.2 从频率宽度换到波长宽度（页 298）

同一波段包含的能量相同，故 $`F_\lambda |d\lambda|=F_\nu |d\nu|`$。由 $`\nu=c/\lambda`$，

```math
\frac{d\nu}{d\lambda}=-\frac{c}{\lambda^2},\qquad F_\lambda=\frac{c}{\lambda^2}F_\nu,\qquad F_\lambda^0=\frac{c}{\lambda^2}F_\nu^0 .
```

比值中雅可比因子抵消，故对应位置的 $`R_\lambda=R_\nu`$。积分时波长增大对应频率减小，交换上下限后负号消失。

```math
W_\lambda=\int R_\nu\frac{c}{\nu^2}\,d\nu \simeq\frac{c}{\nu_0^2}W_\nu =\frac{\lambda_0^2}{c}W_\nu .
```

于是 $`W_\lambda/\lambda_0\simeq W_\nu/\nu_0`$。多普勒宽度也按同样比例换算，故 $`W_\lambda/\Delta\lambda_D\simeq W_\nu/\Delta\nu_D`$。

## 2. 把原子数变成线深（§6.2，页 292–295）

### 起点：反变层的辐射转移

设 $`\mu=\cos\theta>0`$，光深 $`t`$ 从表面向内增加，底部为 $`t=\tau_\nu`$。转移方程乘积分因子后为

```math
\mu\frac{dI_\nu}{dt}=I_\nu-S_\nu,\qquad \frac{d}{dt}(I_\nu e^{-t/\mu})=-\frac{S_\nu(t)}{\mu}e^{-t/\mu}.
```

从表面到层底积分，代入 $`I_\nu(\tau_\nu,\mu)=I_\nu^0(\mu)`$，移项得

```math
I_\nu(0,\mu)=I_\nu^0(\mu)e^{-\tau_\nu/\mu} +\int_0^{\tau_\nu}S_\nu(t)e^{-t/\mu}\frac{dt}{\mu}.
```

若源函数恒定，第二项为 $`S_\nu(1-e^{-\tau_\nu/\mu})`$。光深足够大时，底部光被挡住，表层发射仍然可见。一般情形还需用 $`F_\nu=2\pi\int_0^1I_\nu(0,\mu)\mu\,d\mu`$ 作角度积分。

课件接着引用舒斯特–史瓦西（S–S）纯选择散射模型的通量解，

```math
r_\nu=\frac1{1+\tau_\nu\varphi(\tau_\nu)},\quad \varphi(0)\simeq1,\quad \varphi(\infty)\to\frac34 .
```

取 $`\varphi\simeq1`$，则 $`R_\nu=1-r_\nu=\tau_\nu/(1+\tau_\nu)`$。小光深展开为 $`\tau_\nu-\tau_\nu^2+\cdots`$，大光深时趋于 1。下面保留前一个极限，修改后一个极限。

### 第一步：数清哪些原子能吸收

跃迁 $`i\to k`$ 要求原子起初就在低能级 $`i`$。沿视线把体密度 $`n_i`$ 累加，得到单位面积上的原子数，即柱密度 $`\mathcal N_i`$。

```math
\mathcal N_i=\int n_i\,dh,\qquad \tau_\nu=\int \alpha_\nu n_i\,dh\simeq\alpha_\nu\mathcal N_i .
```

最后一步假定单原子吸收截面沿途近似不变。振子强度 $`f_{ik}`$ 衡量跃迁的吸收能力。**原子多、跃迁强，都能让光学厚度增大。** 因此要由一条线求柱密度，必须知道它的振子强度。

### 第二步：给线深设一个物理上限

S–S 反变层模型的简单近似给出 $`r_\nu\simeq1/(1+\tau_\nu)`$。这样一来，光学厚度很大时线心会全黑。实际大气表层也能发射辐射，所以强线通常仍有剩余流量。课件用闵纳特插值公式描述这一点。

```math
\frac1{R_\nu}=\frac1{R_c}+\frac1{\tau_\nu} \quad\Longrightarrow\quad R_\nu=R_c\frac{\tau_\nu}{R_c+\tau_\nu}.
```

- 光学薄时，$`R_\nu\simeq\tau_\nu`$，多一个吸收原子就多一份贡献。

- 光学厚时，$`R_\nu\simeq R_c`$，再增加原子，线心也很难继续变深。

- 令 $`\tau_\nu=R_c`$，便有 $`R_\nu=R_c/2`$。这里的 $`R_c`$ 是饱和线深上限，和连续谱流量 $`F_c`$ 要分清。

**插值式如何构造？** 按课件的通量归一化约定，取饱和剩余通量 $`F_{\min}\simeq S_\nu(0)`$，在局部热动平衡下表层源函数为 $`B_\nu[T(0)]`$。于是 $`R_c=(F_c-F_{\min})/F_c`$。试取最简单的有理式 $`R=A\tau/(1+B\tau)`$。小光深斜率为 $`A=1`$，大光深极限为 $`A/B=R_c`$，所以 $`B=1/R_c`$，正好得到上式。

表层源函数与饱和深度 

![图 224](./images/fig109.png)

插图 A · 课件第 300 页｜两条线宽度相近，右图表层发射较弱，线底更低，能达到的最大吸收深度更大。

### 第三步：把不同谱线放在同一张图上

用多普勒宽度作尺度。下式中 $`\zeta_D`$ 是多普勒速度参数，$`\Gamma`$ 是总阻尼常数，电荷采用高斯 cgs 制。

```math
\frac{\Delta\nu_D}{\nu_0}=\frac{\Delta\lambda_D}{\lambda_0} =\frac{\zeta_D}{c},\quad u=\frac{\nu-\nu_0}{\Delta\nu_D},\quad a=\frac{\Gamma}{4\pi\Delta\nu_D}.
```

```math
X_0=\frac{\sqrt{\pi}e^2}{m_e c} \frac{\mathcal N_i f_{ik}}{\Delta\nu_D},\qquad D_0=\frac{X_0}{R_c}.
```

$`X_0`$ 是按纯多普勒轮廓计算的线心光学厚度。计入阻尼后，令 $`\tau_\nu=X_0 H(a,u)`$，其中福格特函数满足 $`H(0,u)=e^{-u^2}`$。代入线深，再对整条线积分，得到本章的核心式。

```math
w\equiv\frac{W_\lambda}{R_c\Delta\lambda_D} \simeq\int_{-\infty}^{+\infty} \frac{D_0 H(a,u)}{1+D_0 H(a,u)}\,du .
```

### 从卷积到上式的每一步（页 294–296）

记 $`\delta=\Gamma/(4\pi)`$，$`\Gamma=\gamma_i+\gamma_k+\gamma_c`$，三项分别来自下能级、上能级和碰撞阻尼。令 $`x=\nu-\nu_0`$，$`s`$ 表示原子运动造成的频移。两种归一化分布为

```math
G(s)=\frac{e^{-(s/\Delta\nu_D)^2}}{\sqrt{\pi}\Delta\nu_D}, \qquad L(x)=\frac{\delta}{\pi(x^2+\delta^2)} .
```

将每个速度群的洛伦兹轮廓加权平均，令 $`y=s/\Delta\nu_D`$，$`u=x/\Delta\nu_D`$，

```math
\phi_\nu=\int_{-\infty}^{\infty}G(s)L(x-s)\,ds =\frac{H(a,u)}{\sqrt{\pi}\Delta\nu_D},
```

```math
H(a,u)=\frac a\pi\int_{-\infty}^{\infty} \frac{e^{-y^2}}{(u-y)^2+a^2}\,dy .
```

由于 $`\int L\,dx=\int G\,ds=1`$，卷积面积为 1，故 $`\int H\,du=\sqrt{\pi}`$。用振子强度定义的积分截面，

```math
\int\alpha_\nu\,d\nu=\frac{\pi e^2}{m_ec}f_{ik},\qquad \alpha_\nu=\frac{\pi e^2}{m_ec}f_{ik}\phi_\nu =\underbrace{\frac{\sqrt{\pi}e^2 f_{ik}}{m_ec\Delta\nu_D}}_{\alpha_D}H(a,u).
```

注意 $`\alpha_D`$ 是纯多普勒中心截面。阻尼存在时实际中心截面为 $`\alpha_D H(a,0)`$。逐次代入，

```math
\frac{\tau_\nu}{R_c}=\frac{\alpha_D\mathcal N_i}{R_c}H=D_0H,\qquad \frac{R_\nu}{R_c}=\frac{\tau_\nu/R_c}{1+\tau_\nu/R_c} =\frac{D_0H}{1+D_0H}.
```

利用偶对称性及 $`d\nu=\Delta\nu_D\,du`$，

```math
\frac{W_\nu}{R_c}=2\int_0^\infty\frac{dx}{1+(D_0\alpha_\nu/\alpha_D)^{-1}} =2\Delta\nu_D\int_0^\infty\frac{D_0H(a,u)}{1+D_0H(a,u)}\,du .
```

**读式子的方法**：分子很小时，吸收随原子数增长。分子很大时，被积函数接近 1。此后面积能长多少，取决于还有多宽的频率范围能进入饱和。

## 3. 一张图读懂三个区间（页 296–301）

两种阻尼参数下的理论生长曲线 

![图 225](./images/fig110.png)

图 2｜按上式数值积分重绘。横轴为 $`\log_{10}D_0`$，纵轴为 $`\log_{10}w`$。两条曲线左侧几乎重合，右侧橙线更高，因为较大的阻尼把更多吸收分配到了远翼。课件另有纵轴用 $`w/2`$ 的图，只差一个固定的竖直平移。

| 区间 | 面积主要怎样增加 | $`w`$ 的首项近似 | 双对数斜率 |
| --- | --- | --- | --- |
| 弱线，$`D_0\ll1`$ | 整条线一起变深 | $`\sqrt{\pi}D_0`$ | 1 |
| 饱和段，多普勒核主导 | 线心已深，饱和区缓慢变宽 | $`2\sqrt{\ln D_0}`$ | 接近 0 |
| 强线，阻尼翼主导 | 两侧远翼明显扩展 | $`\pi^{3/4}\sqrt{aD_0}`$ | 1/2 |

### 3.1 弱线段：为什么分母有根号 2、根号 3？

多普勒核主导时 $`H\simeq e^{-u^2}`$。为简洁起见写 $`D=D_0`$，则

```math
w=2D\int_0^\infty\frac{du}{D+e^{u^2}} =2\int_0^\infty\frac{De^{-u^2}}{1+De^{-u^2}}\,du .
```

当 $`D<1`$，令 $`q=De^{-u^2}`$，有 $`q/(1+q)=q-q^2+q^3-\cdots`$。逐项积分，令 $`v=\sqrt j\,u`$，

```math
2\int_0^\infty e^{-ju^2}\,du =\frac2{\sqrt j}\int_0^\infty e^{-v^2}\,dv =\sqrt{\frac\pi j}.
```

```math
w=\sqrt\pi\sum_{j=1}^\infty\frac{(-1)^{j-1}D^j}{\sqrt j} =\sqrt\pi D\left(1-\frac{D}{\sqrt2}+\frac{D^2}{\sqrt3}-\frac{D^3}2+\cdots\right).
```

课件在 $`D\lesssim0.5`$ 时使用弱线展开。只取第一项还要求 $`D\ll1`$。恢复单位，

```math
W_\nu\simeq R_c\Delta\nu_D\sqrt\pi \frac{\sqrt\pi e^2\mathcal N_i f_{ik}}{R_cm_ec\Delta\nu_D} =\frac{\pi e^2}{m_ec}\mathcal N_i f_{ik},
```

```math
W_\lambda\simeq\frac{\lambda_0^2}{c}W_\nu =\frac{\pi e^2}{m_ec^2}\lambda_0^2\mathcal N_i f_{ik}.
```

这里抵消的是 $`W_\lambda`$ 中的 $`R_c`$ 和多普勒宽度。若再除以 $`\Delta\lambda_D`$ 就会重新出现宽度依赖。即使保留完整福格特轮廓，首项也相同，因为 $`\int H\,du=\sqrt\pi`$。

### 3.2 饱和段：从积分推到四阶修正（页 297）

先估计量级。令 $`De^{-u_*^2}=1`$，得 $`u_*=\sqrt{\ln D}`$。在 $`|u|<u_*`$ 内线深接近上限，所以 $`w\sim2u_*`$。要计算边界变平滑带来的修正，令 $`b=\ln D`$，$`t=u^2`$，

```math
du=\frac{dt}{2\sqrt t},\qquad w=2\int_0^\infty\frac{du}{1+e^{u^2-b}} =\int_0^\infty\frac{t^{-1/2}}{1+e^{t-b}}\,dt .
```

再令 $`z=t/b`$，便得到课件的形式 $`w=\sqrt b\int_0^\infty z^{-1/2}/[1+e^{b(z-1)}]\,dz`$。下面补出课件引用的渐近展开。

**第一步，分离阶跃部分。** 写 $`f(t)=t^{-1/2}`$，在 $`t=b`$ 分开积分。左边令 $`x=b-t`$，右边令 $`x=t-b`$，利用 $`1/(1+e^{-x})=1-1/(1+e^x)`$，

```math
w=\int_0^b f(t)\,dt+ \int_0^\infty\frac{f(b+x)}{1+e^x}\,dx- \int_0^b\frac{f(b-x)}{1+e^x}\,dx .
```

第一项等于 $`2\sqrt b`$。当 $`b\gg1`$，修正主要来自 $`x`$ 为 1 左右的区域，远处受指数压低。

**第二步，留下奇数阶导数。** 在 $`x=0`$ 附近展开，只将展开后的多项式项积分至无穷，

```math
f(b+x)-f(b-x)=2xf'(b)+\frac{x^3}{3}f'''(b)+\cdots .
```

**第三步，求两个权重积分。** 由 $`1/(1+e^x)=\sum_{j\ge1}(-1)^{j-1}e^{-jx}`$，换元 $`v=jx`$，

```math
I_p=\int_0^\infty\frac{x^p}{1+e^x}\,dx =p!\sum_{j=1}^\infty\frac{(-1)^{j-1}}{j^{p+1}} =p!(1-2^{-p})\zeta(p+1).
```

这里 $`\zeta`$ 是黎曼 zeta 函数。取 $`\zeta(2)=\pi^2/6`$ 和 $`\zeta(4)=\pi^4/90`$，有 $`I_1=\pi^2/12`$、$`I_3=7\pi^4/120`$。

**第四步，代回并提取公因子。** 由 $`f'(b)=-b^{-3/2}/2`$、$`f'''(b)=-15b^{-7/2}/8`$，

```math
w\sim2\sqrt b+2f'(b)I_1+\frac{f'''(b)}3I_3+\cdots =2\sqrt b-\frac{\pi^2}{12b^{3/2}}-\frac{7\pi^4}{192b^{7/2}}+\cdots .
```

```math
w\sim2\sqrt{\ln D}\left[1-\frac{\pi^2}{24(\ln D)^2} -\frac{7\pi^4}{384(\ln D)^4}+\cdots\right].
```

课件取 $`b\gtrsim4`$，即 $`D\gtrsim e^4\simeq55`$，同时要求阻尼翼贡献仍小。由首项 $`\ln w\simeq\ln2+\tfrac12\ln\ln D`$，得到斜率 $`d\ln w/d\ln D\simeq1/(2\ln D)`$。这就解释了平台为什么仍缓慢上升。

### 3.3 过渡区怎样算？

课件在 $`0.5\lesssim D<55`$ 建议用完整轮廓数值积分。平台向阻尼段过渡时也可用同一方法。取 $`u_j=jh`$，$`U=Mh`$，记 $`Q_j=DH(a,u_j)/(1+DH(a,u_j))`$。两侧对称后用梯形法，

```math
w\simeq h\left(Q_0+2\sum_{j=1}^{M-1}Q_j+Q_M\right) +\frac{2Da}{\sqrt\pi U}.
```

最后一项由下一节的远翼近似积分得到，仅当 $`U`$ 足够大且 $`Q_M\ll1`$ 才适用。减小步长并增大截断范围，直到结果稳定。图 2 直接在对数间距的网格上积分完整轮廓。

### 3.4 阻尼段：推导系数 $`\pi^{3/4}`$

远离线心时，福格特积分中主要贡献来自 $`|y|\lesssim`$ 几个单位。若 $`|u|\gg1,a`$，分母可近似为 $`u^2`$，

```math
H(a,u)\simeq\frac{a}{\pi u^2}\int_{-\infty}^\infty e^{-y^2}\,dy =\frac{a}{\sqrt\pi u^2}.
```

也可从课件的洛伦兹截面直接看出这一点，

```math
\alpha_\nu=\frac{e^2}{m_ec}\frac{\delta f_{ik}}{x^2+\delta^2}, \quad \frac{\alpha_\nu}{\alpha_D}\simeq \frac{\delta\Delta\nu_D}{\sqrt\pi x^2} =\frac{a}{\sqrt\pi u^2}.
```

当决定面积的饱和边界已进入远翼，核心区无论采用哪一种轮廓都近乎全饱和。令 $`B^2=Da/\sqrt\pi`$，再令 $`v=u/B`$，

```math
w\simeq2\int_0^\infty\frac{du}{1+u^2/B^2} =2B[\arctan v]_0^\infty =\pi B=\pi^{3/4}\sqrt{aD}.
```

恢复有量纲的宽度，

```math
\frac{W_\nu}{R_c}\simeq\pi^{3/4}\sqrt{D_0\delta\Delta\nu_D}, \quad W_\nu^2\simeq\frac{\pi e^2}{4m_ec}R_c\Gamma f_{ik}\mathcal N_i .
```

因此在其余参数固定时，双对数斜率为 $`1/2`$。比较 $`aD/(\sqrt\pi\ln D)`$ 和 1 的大小，可粗略判断阻尼翼在多普勒饱和边界是否已重要。

### 3.5 与课件的通用曲线对齐（页 299–301）

三段公式左端都可写成

```math
w=\frac{cW_\lambda}{R_c\lambda_0\zeta_D} =\frac{W_\lambda}{R_c\Delta\lambda_D},\qquad D_0=\frac{X_0}{R_c}.
```

温索德图取纵坐标 $`w/2`$。三段首项依次为 $`\sqrt\pi D_0/2`$、$`\sqrt{\ln D_0}`$、$`\pi^{3/4}\sqrt{aD_0}/2`$。前两段不显含 $`a`$，只有强线端随 $`a`$ 明显分叉。

## 4. 从观测曲线反推恒星大气（§6.3，页 302–306）

精细结构能级间的多条跃迁 

![图 226](./images/fig111.png)

图 3｜课件第 302 页。上下两组横线各代表一组精细结构能级，竖线代表不同跃迁。同一多重线的下能级能量很接近，玻尔兹曼因子近似相同，因此各下能级布居近似正比于统计权重 $`g_i`$。

### 4.1 横向平移为什么可行？

设同一电离级总柱密度为 $`\mathcal N_r`$，配分函数为 $`U_r`$。单温近似下

```math
\frac{\mathcal N_i}{g_i}=\frac{\mathcal N_r}{U_r(T)}e^{-E_i/(k_BT)} .
```

同一多重线内 $`|E_i-E_j|\ll k_BT`$，两者的 $`\mathcal N_i/g_i`$ 因而近似相同。令 $`K=\sqrt\pi e^2/(m_ec)`$，将统计权重乘入再除去，

```math
D_0=\frac{K}{R_c\Delta\nu_D}(g_i f_{ik})\frac{\mathcal N_i}{g_i},
```

```math
\log D_0-\log(g_i f_{ik}) =\log\frac{K}{R_c\Delta\nu_D}+\log\frac{\mathcal N_i}{g_i}.
```

右边在同组内近似恒定。若各组波长相差较大，用 $`\Delta\nu_D=\zeta_D/\lambda_0`$，将横坐标改取 $`\log(g_if_{ik}\lambda_0)`$ 并统一波长单位，即可消去这部分差异。

### 拟合顺序

1. 选同一元素、同一电离级的多重线。测各分量的 $`W_\lambda`$，以 $`\log(W_\lambda/\lambda)`$ 为纵坐标。波长相近时，横坐标可用 $`\log(g_i f_{ik})`$，波长跨度大时应保留 $`\lambda`$ 因子。

2. 同一多重线内保持各点相对位置不变，水平移动各组，使它们连成一条曲线。不同组的低能级激发能不同，移动量也可能不同。

3. 与理论曲线匹配。强线端的形状约束 $`a`$。若理论纵坐标取 $`\log w`$，它减去观测纵坐标就是 $`\log[c/(R_c\zeta_D)]`$。由最强线估计 $`R_c`$ 后，就能求 $`\zeta_D`$，进而求 $`\Gamma=4\pi a\Delta\nu_D`$。

4. 读出各线的 $`D_0`$，用第 2 节的定义反解 $`\mathcal N_i`$。再用玻尔兹曼公式修正激发分布、萨哈公式修正电离分布，才能推到元素总丰度。

### 4.2 从平移量逐项反解（页 304–305）

取理论减观测的纵向差为 $`\Delta y`$。这里使用课件拟合时的 $`w/2`$ 约定，

```math
\Delta y=\log\frac{W_\lambda}{2R_c\Delta\lambda_D} -\log\frac{W_\lambda}{\lambda_0} =\log\frac{c}{2R_c\zeta_D}.
```

```math
\zeta_D=\frac{c}{2R_c}10^{-\Delta y},\qquad \frac{\Gamma}{\nu_0}=4\pi a\frac{\Delta\nu_D}{\nu_0} =\frac{4\pi a\zeta_D}{c}.
```

若用图 2 的 $`\log w`$，上式中的 2 要去掉。两种约定混用会造成一倍的速度差。再由横坐标 $`D_0`$ 得

```math
\mathcal N_i=\frac{R_c\Delta\nu_D D_0}{K f_{ik}},\qquad \mathcal N_r=\mathcal N_i\frac{U_r(T)}{g_i}e^{E_i/(k_BT)} .
```

**补充：怎样从一个电离级推到总丰度？** 假设层内温度、电子密度近似均匀且满足局部热动平衡。以 $`\chi_r`$ 为电离能，萨哈公式给出

```math
s_r=\frac{\mathcal N_{r+1}}{\mathcal N_r} =\frac{2U_{r+1}}{N_eU_r} \left(\frac{2\pi m_ek_BT}{h^2}\right)^{3/2} e^{-\chi_r/(k_BT)} .
```

若只需考虑中性、一次和二次电离，逐级相乘再相加，

```math
\mathcal N_X=\mathcal N_0(1+s_0+s_0s_1),\qquad \log\epsilon_X=12+\log(\mathcal N_X/\mathcal N_{\mathrm{H}}).
```

若实测的是一次电离线，可先用 $`\mathcal N_0=\mathcal N_1/s_0`$。这里 $`\mathcal N_{\mathrm{H}}`$ 为全部氢核柱密度。

### 两种温度分别怎么测？

**运动温度**来自速度分布。若轻、重两种原子处于同一温度并共享微观湍流速度 $`\xi_t`$，则

```math
\zeta_D^2=\frac{2k_BT}{m}+\xi_t^2,\qquad T=\frac{\zeta_1^2-\zeta_2^2}{2k_B(1/m_1-1/m_2)} .
```

轻原子热运动更快，两式相减可消去共同的湍流项。若只有一种原子，单靠这一条速度关系无法分开两项。

把课件中的碳和铁分别作为 1、2，平方速度相减，

```math
\zeta_{\mathrm{C}}^2-\zeta_{\mathrm{Fe}}^2= 2R_{\mathrm{gas}}T\left(\frac1{\mu_{\mathrm{C}}}-\frac1{\mu_{\mathrm{Fe}}}\right).
```

这里 $`\mu`$ 为摩尔质量，$`R_{\mathrm{gas}}/\mu=k_B/m`$。再将两式分别乘摩尔质量相减，热运动项消去，

```math
\xi_t^2=\frac{\mu_{\mathrm{Fe}}\zeta_{\mathrm{Fe}}^2-\mu_{\mathrm{C}}\zeta_{\mathrm{C}}^2} {\mu_{\mathrm{Fe}}-\mu_{\mathrm{C}}} .
```

若得到负的平方速度，应检查测量误差和两种原子共用同一温度及湍流的假设。

**激发温度**来自能级布居。对同一电离级，若布居服从玻尔兹曼分布，则

```math
\ln\frac{\mathcal N_i}{g_i}=\text{常数}-\frac{E_i}{k_BT_{\mathrm{exc}}} .
```

以激发能为横轴，拟合直线斜率即可得到激发温度。两种温度描述的物理过程不同，在局部热动平衡下才预期一致。

课件第 306 页略去了具体反演。取 $`E_j>E_i`$，两式相减消去配分函数与总柱密度，

```math
\ln\frac{\mathcal N_i/g_i}{\mathcal N_j/g_j} =\frac{E_j-E_i}{k_BT_{\mathrm{exc}}},\qquad T_{\mathrm{exc}}=\frac{E_j-E_i}{k_B\ln[(\mathcal N_i g_j)/(\mathcal N_j g_i)]}.
```

若用常用对数作图，斜率为 $`-1/(k_BT_{\mathrm{exc}}\ln10)`$。能量用 eV 时约为 $`-5040/T_{\mathrm{exc}}`$。同一多重线内能量太接近，因此测温要选激发能有足够差别的多组谱线。

## 5. 氢线为什么要单独处理？（§6.4，页 307–313）

巴耳末系的下能级都是 $`n=2`$。恒星大气中的带电粒子产生微电场，氢线受线性斯塔克效应显著影响。它的远翼规律改变了，因此前面普通阻尼翼的平方根律不能直接套用。

### 方法一：看最后还能分清哪一条线

高能级越来越密，相邻能级间距约按 $`n^{-3}`$ 缩小，斯塔克分裂却约按 $`n^2F`$ 增大。两者相当时开始重叠。典型微电场 $`F\propto N^{2/3}`$，所以 $`n^5N^{2/3}`$ 近似为常数。这就是下面指数 7.5 的来源。

```math
\log_{10}(N/\mathrm{cm}^{-3})=23.26-7.5\log_{10}n_u .
```

### 5.1 逐步算出 23.26（页 307–309）

氢原子束缚态能量取负值，课件用其绝对值。故相邻能级间距为

```math
E_n=-\frac{e^2}{2a_0n^2},\quad E_{n+1}-E_n=\frac{e^2}{2a_0}\frac{2n+1}{n^2(n+1)^2} \simeq\frac{e^2}{a_0n^3}.
```

线性斯塔克位移为 $`\Delta E=\tfrac32 a_0en n_F F`$。取最大 $`|n_F|=n-1`$，则

```math
|\Delta E|_{\max}=\frac32 a_0en(n-1)F\simeq\frac32 a_0en^2F .
```

相邻两组分量向彼此靠近，近似各移半个间距。取霍尔茨马克微电场最概然值 $`F=3.7eN^{2/3}`$，代入重叠条件，

```math
\frac32a_0en_u^2(3.7eN^{2/3})=\frac{e^2}{2a_0n_u^3} \quad\Rightarrow\quad 11.1a_0^2n_u^5N^{2/3}=1 .
```

两侧取 $`3/2`$ 次方，

```math
Nn_u^{15/2}=\frac{11.1^{-3/2}}{a_0^3}\simeq\frac{0.0270}{a_0^3}.
```

用 $`a_0=5.292\times10^{-9}\,\mathrm{cm}`$，常数项 $`\log(0.0270)-3\log(5.292\times10^{-9})\simeq23.26`$。课件采用全体带电粒子的最概然场强，若换为最近邻场强 $`2.60eN^{2/3}`$，常数项会变。

英格利斯–特勒公式中的 $`n_u`$ 是最后可辨认的巴耳末线的**上能级主量子数**。若最后一条为 H₁₀，则 $`\log_{10}(N/\mathrm{cm}^{-3})=15.76`$。密度越高，谱线越早混合，能辨认的线越少。

课件中 $`N`$ 指有效扰动粒子密度。按其近似，$`T<10^5\,\mathrm K/n_u`$ 时电子与离子均有贡献，$`N\simeq2N_e`$。较高温度下以离子贡献为主，$`N\simeq N_e`$。实际观测还要排除分辨率不足造成的提前混合。

### 方法二：用强线和弱线分别测两个量

记 $`\mathcal N_{0,2}`$ 为中性氢第一激发态的柱密度，$`\bar N_e`$ 为按该态布居加权的平均电子密度。

**低序强线**的斯塔克翼满足 $`\tau_\lambda\simeq C_1\bar N_e\mathcal N_{0,2}/|\Delta\lambda|^{5/2}`$。令光学厚度与 $`R_c`$ 相当，就能看出特征宽度随密度乘积的 $`2/5`$ 次方增长。完整积分给出

```math
W_\lambda\simeq2.642(C_1\bar N_e\mathcal N_{0,2})^{2/5}R_c^{3/5}, \qquad W_\lambda^{5/2}=C_2\bar N_e\mathcal N_{0,2}R_c^{3/2}.
```

$`C_2`$ 随谱线而变。强线只给出两个未知量的乘积，所以还需要第二个独立观测。

### 5.2 从斯塔克翼积分得到 2.642（页 310–311）

写 $`s=|\lambda-\lambda_0|`$，课件给出的远翼截面是 $`\alpha_\lambda=C_1N_e/s^{5/2}`$，其中 $`C_1=(2.61e)^{3/2}C`$。沿高度积分，

```math
\mathcal N_{0,2}=\int n_{0,2}\,dh,\qquad \bar N_e=\frac{\int N_e n_{0,2}\,dh}{\int n_{0,2}\,dh},
```

```math
\tau_\lambda=\frac{C_1}{s^{5/2}}\int N_e n_{0,2}\,dh =\frac{A}{s^{5/2}},\qquad A=C_1\bar N_e\mathcal N_{0,2}.
```

强线中心已饱和，延用翼近似到中心对面积影响较小。代入闵纳特式，利用对称性，

```math
W_\lambda\simeq2R_c\int_0^\infty \frac{A/(R_cs^{5/2})}{1+A/(R_cs^{5/2})}\,ds .
```

令 $`x=A/(R_cs^{5/2})`$，则

```math
s=(A/R_c)^{2/5}x^{-2/5},\qquad ds=-\frac25(A/R_c)^{2/5}x^{-7/5}\,dx.
```

$`s`$ 从零到无穷时 $`x`$ 从无穷到零。反转积分限消去负号，分子 $`x`$ 使幂次从 $`-7/5`$ 变为 $`-2/5`$，

```math
W_\lambda=\frac45 A^{2/5}R_c^{3/5} \int_0^\infty\frac{x^{-2/5}}{1+x}\,dx .
```

令 $`t=x/(1+x)`$，用贝塔积分和欧拉反射公式，$`0<p<1`$ 时

```math
\int_0^\infty\frac{x^{p-1}}{1+x}\,dx =\int_0^1 t^{p-1}(1-t)^{-p}\,dt =\Gamma(p)\Gamma(1-p)=\frac{\pi}{\sin(\pi p)} .
```

这里 $`\Gamma(p)`$ 表示伽马函数。取 $`p=3/5`$，又 $`\sin(3\pi/5)=\sin(2\pi/5)`$，所以

```math
W_\lambda=\frac{4\pi}{5\sin(2\pi/5)}A^{2/5}R_c^{3/5} \simeq2.642 A^{2/5}R_c^{3/5}.
```

两侧取 $`5/2`$ 次方，得 $`C_2=(2.642)^{5/2}C_1`$。下表按课件第 311 页的 cgs 约定列出，使用时 $`W_\lambda`$ 以 cm 计。

| 谱线 | Hα | Hβ | Hγ | Hδ |
| --- | --- | --- | --- | --- |
| $`\log C_2`$ | −27.80 | −28.35 | −28.65 | −28.81 |

### 5.3 用高序弱线解除两个未知量的简并（页 312–313）

若全线 $`\tau_\lambda/R_c\ll1`$，则 $`R_\lambda\simeq\tau_\lambda`$。对每一层先对波长积分，利用积分截面与致宽无关，

```math
W_n\simeq\int n_{0,2}(h)\left[\int\alpha_\lambda(h)\,d\lambda\right]dh \simeq\mathcal N_{0,2}\frac{\lambda_n^2}{c}\int\alpha_\nu\,d\nu =\frac{\pi e^2}{m_ec^2}\lambda_n^2 f_{2n}\mathcal N_{0,2}.
```

**高序弱线**的振子强度逐渐减小。若整条线光学薄且尚未混合，就可以直接用弱线积分式。

```math
\mathcal N_{0,2}\simeq \frac{m_ec^2 W_n}{\pi e^2\lambda_n^2 f_{2n}}, \qquad \bar N_e\simeq\frac{W_\lambda^{5/2}}{C_2\mathcal N_{0,2}R_c^{3/2}} .
```

前式用高序弱线，后式用低序强线。采用 cgs 数值常数时要把波长和等值宽度统一换为 cm。若另知均匀大气中该态体密度，厚度可由 $`L=\mathcal N_{0,2}/n_{0,2}`$ 求出。

将弱线结果代回强线式，记强线宽度为 $`W_s`$，则

```math
\bar N_e=\frac{\pi e^2\lambda_n^2 f_{2n}}{m_ec^2C_{2,s}R_c^{3/2}} \frac{W_s^{5/2}}{W_n}.
```

**均匀层厚度的补充推导。** 若已知温度且可用局部热动平衡，定义 $`\Phi_{\mathrm{H}}(T)=n_pN_e/n_{\mathrm{H^0}}`$ 为氢的萨哈因子。先求 $`n_{\mathrm{H^0}}=n_pN_e/\Phi_{\mathrm{H}}`$，再用玻尔兹曼公式，

```math
n_{0,2}=n_{\mathrm{H^0}}\frac{g_2}{U_{\mathrm{H^0}}}e^{-E_{21}/(k_BT)},\quad L=\frac{\mathcal N_{0,2}\Phi_{\mathrm{H}}U_{\mathrm{H^0}}}{n_pN_eg_2} e^{E_{21}/(k_BT)} .
```

只有氢电离主导电子来源时才可再取 $`n_p\simeq N_e`$。若没有温度、布居或等价的额外信息，仅凭两个等值宽度无法唯一确定层厚。

![图 227](./images/fig112.png)

 逐条巴耳末线反演的柱密度

图 4｜课件第 313 页。横轴是上能级主量子数，纵轴是逐条线用弱线公式估得的对数柱密度。**读图时找顶部是否有多点平台。**

- 左侧偏低，因为低序线仍饱和，弱线公式低估柱密度。

- 右侧偏低，因为高序线混合，连续谱容易被估低，测出的面积偏小。

- 中间若有多条线给出一致结果，可据此估计柱密度。若只有孤立峰值，按课件将最大估计值视为下限。

## 6. 作业逐步代入（页 314）

按课件印出的公式计算。这里 $`Z`$ 表示核电荷数，$`g_i`$ 按含电子自旋的氢能级总统计权重处理。下表是该题给定近似式的计算值，不作为实测振子强度表使用。

```math
f_{ik}=\frac{Z^6}{3\sqrt3\pi g_i} \frac{1}{(1/i^2-1/k^2)^3i^3k^3}.
```

对氢，$`Z=1`$，巴耳末系 $`i=2`$。将各轨道的磁简并和电子自旋计入，$`g_i=2\sum_{\ell=0}^{i-1}(2\ell+1)=2i^2`$，故 $`g_2=8`$。

```math
\frac14-\frac1{k^2}=\frac{k^2-4}{4k^2},\qquad \frac1{(1/4-1/k^2)^3\,2^3 k^3} =\frac{8k^3}{(k^2-4)^3}.
```

```math
f_{2k}=\frac{k^3}{3\sqrt3\pi(k^2-4)^3}.
```

以 Hα 为例，$`k=3`$，得 $`f_{23}=27/(375\sqrt3\pi)\simeq0.01323`$。其余谱线按同一方法代入。

| 谱线 | 上能级 $`k`$ | $`k^2-4`$ | 题给式 $`f_{2k}`$ |
| --- | --- | --- | --- |
| Hα | 3 | 5 | 0.0132319 |
| Hβ | 4 | 12 | 0.00226884 |
| Hγ | 5 | 21 | 0.000826838 |
| Hδ | 6 | 32 | 0.000403805 |
| H12 | 12 | 140 | 3.85769e-05 |
| H13 | 13 | 165 | 2.99603e-05 |
| H14 | 14 | 192 | 2.37492e-05 |
| H16 | 16 | 252 | 1.56793e-05 |
| H17 | 17 | 285 | 1.30011e-05 |
| H18 | 18 | 320 | 1.09027e-05 |
| H23 | 23 | 525 | 5.15079e-06 |
| H24 | 24 | 572 | 4.52495e-06 |
| H25 | 25 | 621 | 3.99681e-06 |

高序检验：提出分母中的 $`k^6`$，有 $`f_{2k}=k^{-3}(1-4/k^2)^{-3}/(3\sqrt3\pi)`$，所以 $`k^3f_{2k}\to1/(3\sqrt3\pi)`$。这说明高序线趋弱的速度。

## 7. 复习检查

**合上笔记试答**

1. 线心已经不再变深，为什么等值宽度还能增加？——线心两侧仍能吸收，饱和范围和线翼都可以扩展。

2. 哪一段最适合测柱密度？——弱线段。面积和柱密度成正比，且对多普勒宽度不敏感。

3. 为什么普通强线出现 $`1/2`$，氢线出现 $`2/5`$？——远翼光学厚度分别按偏移量的负二次方和负五分之二次方下降，达到饱和边界所需的宽度因此不同。
