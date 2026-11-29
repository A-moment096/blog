---
title: "连续介质力学笔记 I"
description: 应力与应变
date: 2026-11-30
categories:
- Mathematics
- Phase Field
tags:
- Mechanics
- Stress
- Strain
- Note
image: 
math: true
comments: true
draft: true
---

*相场模拟中经常遇到需要耦合力学的情况，之前的线性代数笔记系列还是太墨迹了，直接快进到连续介质力学吧（）*

## 连续介质力学

力学，一门古老而深刻的学科，在工程领域更是绕不开的话题。从研究对象上看，在讨论过最经典的质点力学与考虑刚体转动的刚体力学后，我们很自然地可以将目光放在更复杂的状况，研究某个材料内部的力学行为，即固体力学或流体力学。在这其中，固体力学更是经典力学的重要发展方向，在材料领域最常遇到的情况便是考虑材料是一个连续的介质，而材料中的所有量都是连续变化的，在这样的简化下得到的力学研究框架便是所谓的 *连续介质力学*。

任何一个学说都有其基本假设，这里我们简单总结，随后的一些基本定义和定理的证明都需要依靠这些基本假设。事实上这些基本假设将成为研究过程中的公理。

### 连续介质力学的基本假设

在连续介质力学中，有以下几条基本假设：

- 物质守恒；
- 能量守恒；
- 动量守恒；
- 角动量守恒。

其实都是非常基本的假设，但它们的作用都相当大。值得一提的是后两者，即动量与角动量守恒，他们在牛顿的质点力学框架下表示为：

$$
\frac{\mathrm{d}}{\mathrm{d} t} \sum_i m_i \vect{v_i} = 0;\quad
\frac{\mathrm{d}}{\mathrm{d} t} \sum_i \vect{x_i} \times m_i \vect{v_i} = 0,
$$

其中，$t$ 是时间，$m_i$ 代表第 $i$ 个质点的质量，$\vect{v_i}$ 为对应的速度，$\vect{x_i}$ 则是对应的位置矢量。角动量守恒这里值得多聊一句，我们知道角动量的计算是要针对某个轴/某个点的，这里计算角动量时参考的点则是参考坐标系的原点 $\vect{O}$。这两者在连续介质力学中，由于我们考虑的对象从质点转移到了连续介质，需要考虑材料内部与外部受力的总和，因此我们需要对这两者的数学表达形式进行一些改动。然而在这之前，我们先介绍一些基础数学工具，另外再介绍几个基本概念。

## 数学工具

由于连续介质力学非常依赖对位置、空间的描述，和材料的几何体强相关，处理这些问题必须要用到一些微分几何以及张量代数的工具，因此我们简单介绍一些本节要用到的内容。

### Einstein 求和约定

由于需要进行大量的相乘后相加的操作，Albert Einstein 给出了一套求和约定，又称指标记号。如果两个量相乘后相加，如矩阵乘法

$$ \mat{A}\vect{x} = \sum_j A_{ij}x_j, $$

在求和约定下上式简记为

$$ A_{ij}x_j, $$

即出现两次 $j$ 就将这个式子对 $j$ 进行求和。在连续介质力学中我们几乎总是在三维空间中进行操作，因此求和总是从 $1$ 加到 $3$。而这样的指标记号就要求在书写乘法时不能任意取指标记号，但它的优势在于记号中每个量实际上是向量/矩阵/张量中的分量，而分量的乘法即为标量乘法，是符合交换律的，代价是不能随意交换指标的顺序，非交换性完全蕴含在了指标顺序中。

求和约定的主要处理对象是张量。

### 张量

我们这里暂时不纠结张量到底是什么（因为这本来是应该由线性代数和张量代数解释的），直接将它们表述为：零阶张量就是标量，一阶张量是我们熟悉的三维向量，而二阶张量是一个 $3\times 3$ 的方阵。之后谈到的四阶张量可以认为是一个 $3\times 3\times 3\times 3$ 的大型复合数表。

有两个特殊的张量，分别是 Kronecker（克罗内克）符号 $\delta_ij$ 和 Levi-Civita（列维-奇维塔）符号 $\epsilon_{ijk}$。

- Kronecker 符号：一个二阶张量，只有两个坐标相等时得到 $1$，不相等时得到 $0$。
- Levi-Civita 符号：一个三阶张量，当 $ijk$ 指标中有重复时为 $0$，没有重复时若为奇排列则为 $-1$，偶排列则为 $1$。

其中的奇排列与偶排列可以根据交换次数的奇偶性来定义，以 $123$ 为起点，此时交换次数为 $0$，是偶数，即为偶排列；我们交换两个位置的数，比如得到 $213$，交换次数为 $1$，是奇数，则为奇排列。在指标只有 $123$ 的情况下，所有的偶排列有：$123, 312, 231$，奇排列则有：$213, 132, 321$。

这两个张量在后面会用到。

### 张量乘法

张量之间可以进行加法和乘法，加法自然是对应位置相加即可，我们主要关心乘法。

对张量而言，乘法主要考虑指标间如何缩并，也就是怎么应用 Einstein 求和约定。一般称张量的相邻指标缩并为 *点积*。如二阶张量的点积 $\mat{A}\cdot \mat{B}$ 的指标记号为 $A_{ij}B_{jk}$；可以定义双点积 $\mat{A}:\mat{B}$ 的指标为 $A_{ij} B_{ij}$，$\mat{A}\cdotp\cdotp\mat{B}$ 的指标为 $A_{ij}B_{ji}$；

对一阶张量可以定义叉积，如 $\vect{a}$ 与 $\vect{b}$ 之间的叉积 $\vect{a}\times\vect{b}$ 可以用指标记为 $\epsilon_{ijk}a_j b_k$。

此外，任何两个张量都可以做并积，即不缩并任何指标，这里就不写出指标记号了。这样做也被称为张量积。

### 张量对坐标的导数

张量对坐标的求导，或者 $\nabla$ 算符可以抽象为一个单独的张量，其指标记为 $\partial_i$，由此张量的梯度、旋度与散度可以表达为张量不同的缩并规则：

- 梯度：张量并积，如一阶张量场 $\vect{a}$ 的梯度 $\nabla\vect{a}$ 的指标记号为 $\partial_j a_i$，需要注意的是这样得到的是二阶张量 $A_{ij}$，求导的位置在后一个指标上。
- 散度：张量点积，和张量的最后一个指标缩并一次，如二阶张量场 $\mat{A}$ 的散度 $\nabla\cdot\mat{A}$ 的指标记为 $\partial_j A_{ij}$。
- 旋度：张量叉积。如张量场 $\mat{A}$ 的旋度 $\nabla\times\mat{A}$ 为 $\epsilon_{ijk}\partial_j A_{kl}$。

## 面力与体力

我们生活中经常受到/进行各种各样力的作用。在连续介质力学中我们可以大致将这些力的作用形式分为两类，即 *面力* 与 *体力*。它们的具体区别在于，面力的作用位置是材料的某个面（不一定是表面，也可以是剖面），而体力的作用位置则是材料内的某个三维区域。非常有趣的是，几乎生活中各种形形色色的力，都是面力，而只有若干个力是体力。接下来我们详细介绍。

### 面力

我们可以先举几个例子来直观了解面力的形式。小到推拉房门，捧着一碗饭 ~~行行好吧~~，踢了一下球，双手撑地（？）等，大到建筑物承重，船舶所受的浮力，内燃机活塞受到的推力等，都属于面力。面力的关键在于作用点只在被考察物体的某个表面，不直接作用在材料内部的三维区域中。

在连续介质力学中，我们常常将面力记作 $\vect{t}$，意为 traction 如果直译的话就是牵引力。相信从它的英文译名也可以了解到平时我们做的推拉作用都是面力。它是一个面密度量，单位是 $\mathrm{N}/\mathrm{m}^2$。当我们将研究对象剖分为若干部分后，它们新增的表面上应该也有大小相等，方向相反的一对面力，从而在我们重新将两部分合起来的时候让合力为 $0$。

值得注意的是，当我们考察材料体内部的一个点的时候，经过该点剖分材料的方式会影响这个材料点当前所受到的面力。由于我们考虑的是单个点，剖分方式的不同在该点处可以约化到该点处法方向的不同。通常，我们可以认为 $\vect{t}$ 是位置和法方向的函数：

$$ \vect{t} = \vect{t}(\vect{x},\vect{n}),$$

其中 $\vect{x}$ 是位置矢量，$\vect{n}$ 则是法方向，一个单位矢量。这个关系将会在后面进一步阐明，进而得到我们常听的另一个概念，现在先卖个关子。

### 体力

不管多少次看这个词，都感觉是红色的血条……但是体力在连续介质力学中代表的正如上面所说，是作用在某个三维体内部的力。这样的例子中最常见的应该是重力，其次电磁力也是一种体力，但除了这些之外就没有太多常见的体力了。事实上更合适的称呼应该是 *体积力*，但为了和面力保持一致我们还是用体力吧（）

和面力相似，体力也是一种密度量，我们记为 $\vect{b}$，意为 body force，单位为 $\mathrm{N}/\mathrm{m}^3$。由于体力是作用在某个三维区域上的，对某个材料点而言，从这个点的某个邻域按照不同的趋近方式得到的体力的模长和方向都应该是不变的，不像面力通过不同的法向趋近会得到不同的结果。那么也是因为这样的原因，体力可以认为是和材料点位置相关的函数：

$$ \vect{b} = \vect{b}(\vect{x}), $$

其中记号的含义如前文所述。

在定义了面力和体力之后，一个连续介质会受到的外力作用基本就定义好了。接下来我们便借助这两个概念，考察在连续介质力学框架下动量守恒和角动量守恒都应该怎么表示吧。

## 动量与角动量守恒

首先我们考察动量守恒，它的形式稍微简单一些。

### 动量守恒

由于要考察的对象是连续介质，我们不能再从单独的质点出发，而应该重新构建整个动量守恒方程，而我们的计划是从宏观的牛顿第二定律（的原始版本）出发，得到用面力和体力表达的动量守恒方程。根据牛顿第二定律，物体动量的变化率的值就是合外力，而对于静止不动的一个材料块而言，它的合外力构成为外部的体力与面力的作用：

$$ F_{\mathrm{ext}} = \int_{\partial V} \vect{t} \,\mathrm{d} A + \int_{V} \vect{b} \,\mathrm{d} V, $$

而物体动量的变化率则表达为：

$$ \frac{\mathrm{d}}{\mathrm{d}t} \int_V \rho \vect{v} \,\mathrm{d} V, $$ 

其中 $\rho$ 是材料体的密度，而 $\vect{v}$ 则是材料的速度场。我们假设密度和速度是连续的且积分可以与求导换序，由上式可以得到：

$$ \frac{\mathrm{d}}{\mathrm{d}t} \int_V \rho \vect{v} \,\mathrm{d} V = \int_V ( \frac{\mathrm{d} \rho}{\mathrm{d}t}   \vect{v} + \frac{\mathrm{d} \vect{v}}{\mathrm{d}t}   \rho ) \,\mathrm{d} V, $$

在这里我们进一步假设密度不随时间发生变化，并且记速度对时间的求导（加速度）为 $\vect{a}$，上式得到：

$$ \frac{\mathrm{d}}{\mathrm{d}t} \int_V \rho \vect{v} \,\mathrm{d} V = \int_V \rho \vect{a} \,\mathrm{d} V, $$

那么根据牛顿第二定律，我们将上面的公式进一步组合，让动量变化率等于合外力，就有：

$$ \int_V \rho \vect{a} \,\mathrm{d} V =  \int_{\partial V} \vect{t} \,\mathrm{d} A + \int_{V} \vect{b} \,\mathrm{d} V, $$

这便是适合于连续介质力学的动量守恒表达式。

相信您很快会提出这样的问题：这个式子中含有积分，那能不能脱掉积分号？答案是肯定的，但是目前遇到了一点困难：体力的积分是在考察材料体表面 $\partial V$ 上积分的，而其他的积分都是直接在 $V$ 中积分的。我们必须想办法把 $\partial V$ 的积分化到 $V$ 上的积分，才能一起脱去积分号。关于这一点，我们稍后再详细描述，因为我们还缺少一个连续介质力学中的关键概念。

我们再来看看角动量守恒吧。

### 角动量守恒

其实角动量守恒的公式应该和动量守恒的公式很像，因为都是讲物体的总角动量对时间求偏导等于 $0$。而对于受到外力（面力和体力）作用下的一个具有速度场 $\vect{v}$ 的材料，它关于原点 $\vect{O}$ 的角动量变化率很容易写出：

$$ \frac{\mathrm{d}}{\mathrm{d} t}\int_V \rho \vect{x} \times \vect{v} \, \mathrm{d} V, $$

这里的符号我们也都定义过了。我们依旧考虑积分和求导互换，然后拆开求导，由于材料体的密度不随时间变化，位置 $\vect{x}$ 对时间的求导得到速度 $\vect{v}$，而速度对时间的偏导则是加速度 $\vect{a}$，我们得到：

$$ \frac{\mathrm{d}}{\mathrm{d} t}\int_V \rho \vect{x} \times \vect{v} \, \mathrm{d} V = \int_V \rho \vect{v} \times \vect{v} \, \mathrm{d} V + \int_V \rho \vect{x} \times \vect{a} \, \mathrm{d} V,  $$

而向量对自己做叉乘得到的结果则是零向量 $\vect{O}$，上面的公式进一步可以得到：

$$ \frac{\mathrm{d}}{\mathrm{d} t}\int_V \rho \vect{x} \times \vect{v} \, \mathrm{d} V = \int_V \rho \vect{x} \times \vect{a} \, \mathrm{d} V, $$

接下来便是针对同一点 $\vect{x}$ 的力矩：

$$ \int_{\partial V} \vect{x}\times \vect{t} \,\mathrm{d}A + \int_V \vect{x}\times \vect{b}\,\mathrm{d}V. $$

把上面两个式子连起来，就得到：

$$ \int_V \rho \vect{x} \times \vect{a} \, \mathrm{d} V = \int_{\partial V} \vect{x}\times \vect{t} \,\mathrm{d}A + \int_V \vect{x}\times \vect{b}\,\mathrm{d}V.$$

我们又面对了那个问题，即怎么将积分号去掉，或者说，怎么将面力部分的面积分化成体积分。为了解决这个问题，我们要引入重要的概念以及一个重要定理，即 *应力* 与 *Cauchy 应力定理*。

## Cauchy 应力定理，以及更多

相信稍微了解过材料力学的朋友应该很熟悉 *应力* 这个概念了，它可以说是对 *压强* 这个物理概念的进一步延伸，而它的出现可以说是为了联系我们后面要提的 *应变*，从而解释材料的应力与应变的线性关系。

但是要怎么定义应力呢？我们的计划是从一个定理出发，而不是先定义应力是什么。这个定理便是大名鼎鼎的 *Cauchy 应力定理*（柯西应力定理）。

### Cauchy 应力定理与应力

我们直接抛出这个定理吧：

> [!THM] Cauchy 应力定理
>
> 材料体内部截面上的面力 $\vect{t}$ 只取决于该面的法向 $\vect{n}$，且呈线性关系：
>
> $$ \vect{t} = \cvect{\sigma}(\vect{n}) = \cvect{\sigma} \vect{n}.$$

这里第一个等号的含义是 $\vect{t}$ 只取决于 $\vect{n}$，这里的 $\cvect{\sigma}$ 是一个只接收 $\vect{n}$ 的映射，而第二个等号则表明 $\cvect{\sigma}$ 是一个线性映射，因此可以直接写作 $\cvect{\sigma} \vect{n}$。我们也不多卖关子，实际上我们可以就这样定义 *应力*：

> [!DEF] Cauchy 应力张量
>
> 称 Cauchy 应力定理中的线性映射 $\cvect{\sigma}$ 为 Cauchy 应力张量。

怎么定义得到的是所谓的 *Cauchy 应力张量*？这是因为应力有许多种定义方法，或者说在不同的情况下有不同的表示。这里用这种方式表达出的是经典的 Cauchy 应力张量。

既然上面的公式是个定理，就一定可以证明，那么要怎么证明呢？

### Cauchy 应力定理的证明

为了证明这个定理，我们需要有一个参考图（如下，AI大人还是太好用了）：

![Cauchy 应力定理](cauchy-stress-theorem.png){width="50%"}

我们考虑材料中的一个四面体微元，它的一个顶点置于原点 $O$，另外三个顶点 $A, B, C$ 在三条坐标轴上，三个面与三条坐标轴相垂直，而最后一个面 $ABC$ 则是 “倾斜” 的，记面 $ABC$ 的法向量为 $\vect{n}$，从原点到 $ABC$ 的距离为 $h$，$ABC$ 的面积为 $\mathrm{d}A$，与三个轴垂直的面的面积则可以用 $\vect{n}$ 在三条轴上的投影与 $\mathrm{d}A$ 来表示，这里记为 $\mathrm{d}A_{i} = n_i\mathrm{d}A$，其中 $n_i$ 是斜面法向量 $\vect{n}$ 在第 $i$ 个坐标轴下的分量。最后记四面体 $OABC$ 的体积为 $\mathrm{d} V$，密度为 $\rho$，则该四面体材料的质量为 $\mathrm{d}m = \rho \mathrm{d} V$。

接下来我们开始证明。

> [!PROOF] Cauchy 应力定理
> 检查这个四面体受到外力情况。这里列出来了每个面受到的面力，斜面上的面力为 $\vect{t}^{(\vect{n})} \mathrm{d} A$，其余三个面的面力分别为 $\vect{t}^{(-\vect{e}_i)}\mathrm{d}A_i = \vect{t}^{(-\vect{e}_i)}n_i \mathrm{d}A$。由于牛顿第三定律，$\vect{t}^{(-\vect{e}_i)} = -\vect{t}^{(\vect{e}_i)}$，则整个四面体受到的总面力为：
>
> $$ \int_{\partial V} \vect{t}\,\mathrm{d} A = \vect{t}^{(\vect{n})} - \sum_{i} n_i \vect{t}^{(\vect{e}_i)} \mathrm{d} A$$
>
> 利用动量守恒，我们有：
>
> $$ \int_V \rho \vect{a} \,\mathrm{d} V =  \int_{\partial V} \vect{t} \,\mathrm{d} A + \int_{V} \vect{b} \,\mathrm{d} V,$$
> 
> 考虑到四面体微元内的体力与动量，得到：
> 
> $$ \rho \vect{a}\,\mathrm{d}V = \vect{t}^{(\vect{n})} - \sum_{i} n_i \vect{t}^{(\vect{e}_i)} \mathrm{d} A + \vect{b}\,\mathrm{d}V,$$
> 
> 我们将含有体积元 $\mathrm{d} V$ 的项挪到一边，有：
> 
> $$ (\rho \vect{a} - \vect{b})\,\mathrm{d}V = \vect{t}^{(\vect{n})} - \sum_{i} n_i \vect{t}^{(\vect{e}_i)} \mathrm{d} A.$$
> 
> 现在，考虑该四面体的体积，$\mathrm{d} V = h \mathrm{d}A / 3$，我们就可以在等式两边约去 $\mathrm{d} A$，得到：
> 
> $$ \frac{h}{3}(\rho \vect{a} - \vect{b}) = \vect{t}^{(\vect{n})} - \sum_{i} n_i \vect{t}^{(\vect{e}_i)}.$$
> 
> 最后我们需要让 $h$ 趋近于 $0$，此时等式左侧得到 $\vect{0}$，就说明：
> 
> $$ \vect{t}^{(\vect{n})} = \sum_{i} n_i \vect{t}^{(\vect{e}_i)}.$$
> 
> 这说明材料内部某个点沿着法向 $\vect{n}$ 的面力唯一地由这一点处三个坐标面上的面力决定，而每个面力都是一个向量，我们将上面的式子按分量写出，就得到：
> 
> $$ t^{(\vect{n})}_i = \sum_j t^{(\vect{e}_j)}_i n_j，$$
> 
> 自此，我们将 $t^{(\vect{e}_j)}_i$ 写作 $\sigma_{ij}$，就得到了：
> 
> $$ \vect{t}^{(\vect{n})} = \cvect{\sigma}\vect{n},$$
> 
> Cauchy 应力定理得证。

上面证明中的一个重要的点在于体积元与面积元之间相差的 $h$ 因子，这样和体积相关的部分比面积相关的部分消失地更快。另外上面我们默认使用了牛顿第三定律，然而这个定律也是可以证明的，证明思路和这里的 Cauchy 应力定理类似，也是选取一个特殊的体积元（圆柱体），然后根据体积和面积之间相差的 $h$ 因子从而判断得到高度无穷小的圆柱体上下两个面的面力大小相等，方向相反。这里就不具体写出了。

实际上 Cauchy 应力定理的证明有许多种形式，各式证明希望能解决的问题主要在于这里的四面体无穷小过程不够严谨。最新的一些证明会用到更复杂的数学工具，比如测度论、泛函分析等，能得到更加一般的定理，这里就不多讲了。

### 动量定理的化简

有了这个定理，我们终于可以摘掉动量守恒中的积分号了。将这个结论代回动量守恒的积分表达式中，我们得到：

$$
\int_V \rho \vect{a} \,\mathrm{d} V =  \int_{\partial V} \cvect{\sigma}\vect{n} \,\mathrm{d} A + \int_{V} \vect{b} \,\mathrm{d} V,
$$

注意到这里对材料表面积分的项中显式地乘了法向量，我们知道对向量场而言有经典高斯散度定理：

$$ \int_{\partial V} \vect{v}\cdot\vect{n} \,\mathrm{d} A =  \int_{V} \nabla \cdot \vect{v} \,\mathrm{d} V $$

那么对于一个线性映射 $\cvect{\sigma}$ 而言，还有类似的散度定理吗？有的！这里我们不加证明地给出 *张量场* 的散度定理：

> [!THM] 散度定理
>
> 对于在三维开集 $S$ 上定义的二阶张量场 $\vect{T}$，有：
>
> $$ \int_{\partial S} \vect{Tn} \,\mathrm{d} A = \int_{S} \nabla \cdot \vect{T} \,\mathrm{d} V,$$
>
> 用分量表示为：
> 
> $$ \int_{\partial S} T_{ij}n_{j}\,\mathrm{d} A = \int_{S} \partial_j T_{ij} \,\mathrm{d} V.$$


那么，由张量的散度定理，上面动量守恒的表达式可以进一步化为：

$$ \int_V \rho \vect{a} \,\mathrm{d} V =  \int_{V} \nabla \cdot \cvect{\sigma} \,\mathrm{d} V + \int_{V} \vect{b} \,\mathrm{d} V, $$

至此，摘掉积分号就有：

$$ \rho \vect{a} = \nabla\cdot\cvect{\sigma} + \vect{b},$$

写作指标记号则有：

$$ \rho a_i = \partial_j \sigma_{ij} + b_i. $$

### 角动量定理与 Cauchy 应力张量

对角动量守恒而言，我们也可以采用类似的推导：

$$ \int_V \rho \vect{x} \times \vect{a} \, \mathrm{d} V = \int_{\partial V} \vect{x}\times \vect{t} \,\mathrm{d}A + \int_V \vect{x}\times \vect{b}\,\mathrm{d}V.$$

应用 Cauchy 应力定理，就有：

$$ \int_V \rho \vect{x} \times \vect{a} \, \mathrm{d} V = \int_{\partial V} \vect{x}\times (\cvect{\sigma}\vect{n}) \,\mathrm{d}A + \int_V \vect{x}\times \vect{b}\,\mathrm{d}V.$$

我们将面力相关的部分摘出来，此时我们遇到一个问题：怎么在有叉乘的情况下使用散度定理？好消息是，我们可以将被积的部分进行一些改造：

$$ \vect{x}\times(\cvect{\sigma}\vect{n}) = (\vect{x}\times\cvect{\sigma}) \vect{n},$$

等号右侧括号内是由位置矢量 $\vect{x}$ 与 Cauchy 应力张量 $\cvect{\sigma}$ 组合形成的一个新的二阶张量，此时我们可以对这个整体应用散度定理：

$$ \int_{\partial V} \vect{x}\times (\cvect{\sigma}\vect{n}) \,\mathrm{d}A = \int_{V} \nabla\cdot(\vect{x}\times\cvect{\sigma}) \,\mathrm{d}V $$

此时我们代回原来的角动量守恒表达式中，就可以脱去积分号，得到：

$$ \rho \vect{x} \times \vect{a} = \nabla\cdot(\vect{x}\times\cvect{\sigma}) + \vect{x}\times \vect{b}.$$

这个表达式的形式很像我们前面通过动量守恒得到的结果，区别在于这里散度部分没有展开。

这一步要怎么展开呢？一个向量场叉乘上张量场，它的散度要怎么表达？这里我们必须将它写成分量表达式：

$$ \partial_l (\epsilon_{ijk}x_j \sigma_{kl}),$$

其中 $\epsilon_{ijk}$ 就是前面所说的 Levi-Civita（列维-奇维塔）符号。将上式展开，由于 $\epsilon_{ijk}$ 和位置无关可以提出来，因此得到：

$$ \epsilon_{ijk} (\partial_l x_j) \sigma_{kl} + \epsilon_{ijk}  x_j \partial_l \sigma_{kl},$$

由于第二项明显是 $\vect{x}$ 与 $\cvect{\sigma}$ 的叉积，我们把这个式子写回张量记号，得到：

$$ \nabla\cdot(\vect{x}\times\cvect{\sigma}) = \cvect{\epsilon}\colon(\tran{(\nabla\vect{x})} \cvect{\sigma}) + \vect{x} \times \nabla\cdot\cvect{\sigma},$$

我们可以先暂时不管右侧第一项，看看带回去会发生什么。将上式代回脱去积分号的角动量表达式中，做一下移项，将和位置矢量叉乘相关的项移到一边，将上面不知道什么东西的项移到另一边，就有：

$$ \cvect{\epsilon}\colon(\tran{(\nabla\vect{x})} \cvect{\sigma}) =  \rho \vect{x} \times \vect{a} - (\vect{x} \times \nabla\cdot\cvect{\sigma} + \vect{x}\times \vect{b}), $$

提出叉乘后，我们发现：

$$ \cvect{\epsilon}\colon(\tran{(\nabla\vect{x})} \cvect{\sigma}) = \vect{x}\times(\rho \vect{a} - \nabla\cdot\cvect{\sigma} - \vect{b}) $$

哦！括号里的东西很像是动量定理！那它其实是 $\vect{0}$ 诶！于是我们得到：

$$ \cvect{\epsilon}\colon(\tran{(\nabla\vect{x})} \cvect{\sigma}) = \vect{0}. $$

最后，我们把它展开成指标记号来看。此时有：

$$ \epsilon_{ijk} (\partial_l x_j) \sigma_{kl} = \epsilon_{ijk} \delta_{jl} \sigma_{kl} = \epsilon_{ijk} \sigma_{kj}.$$

我们将 Levi-Civita 符号展开，对于某一个 $i$ 而言，如 $i = 1$，注意到此时如果 $j$ 或 $k$ 有 某个是 $1$，Levi-Civita 符号在此时成为 $0$，因此我们忽略不写，而只写出 $j$ 和 $k$ 都不等于 $1$ 的时候的情况，即：

$$ \epsilon_{1jk}\sigma_{jk} = \sigma_{23} - \sigma_{32} = 0$$

则 $\sigma_{23} = \sigma_{32}$，如此还可以得到 $\sigma_{13} = \sigma_{31}$，$\sigma_{12} = \sigma_{21}$。将上面的结果总结为指标形式，就是：

$$ \sigma_{ij} = \sigma_{ji},$$

或者说，Cauchy 应力张量是对称的。这就是角动量定理给出的结论。

## 变形与应变张量

在连续介质力学中，我们经常需要考虑材料体的变形情况。衡量材料变形最简单的方式便是查看每个材料点的位移，但更好的数学表达形式则是我们接下来要定义的 *应变张量*。但在谈及应变之前，我们还是从位移出发，最后给出应变的含义。

### 位移与变形梯度

考虑材料体内一点 $p$ 在时刻 $t = t_0$ 时的位置 $\vect{x}_0$，它在经过时间 $\Delta t$ 的变形后得到了在 $t = t_1$ 时的位置 $\vect{x}_1$，则我们说 $p$ 的位移 $\vect{u}$ 为 

$$\vect{u} = \vect{x}_1 - \vect{x}_0.$$


