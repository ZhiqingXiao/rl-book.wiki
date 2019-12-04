# 《强化学习：原理与Python实现》更新与勘误

（2019年8月第1版第1次印刷）

### 行数计算方法

本勘误文档中，行数计算“第![i]行”（![i]=0,1,2,...）是从0开始计数的。小节标题、公式、内联代码、注意、本章要点记入行数，章标题、图、表、代码清单及它们的题注不计入行数。

[i]: https://latex.codecogs.com/gif.latex?i
[x]: https://latex.codecogs.com/gif.latex?x
[R]: https://latex.codecogs.com/gif.latex?R
[pi]: https://latex.codecogs.com/gif.latex?\pi
[mathsfs]: https://latex.codecogs.com/gif.latex?\text{\sffamily{\itshape{s}}}
[mathsfx]: https://latex.codecogs.com/gif.latex?\text{\sffamily{\itshape{x}}}
[mathsf_S]: https://latex.codecogs.com/gif.latex?\text{\sffamily{\itshape{S}}}
[mathsf_A]: https://latex.codecogs.com/gif.latex?\text{\sffamily{\itshape{A}}}
[mathsf_R]: https://latex.codecogs.com/gif.latex?\text{\sffamily{\itshape{R}}}
[mathbftheta]: https://latex.codecogs.com/gif.latex?\boldsymbol{\theta}
[asterisk]: https://latex.codecogs.com/gif.latex?*

## 第5页第19行

记为![mathsf_R]

### 改为

记为![R]

## 第11页第17行

动作空间是Dicrete(3)

### 改为

动作空间是Discrete(3)

## 第2.2节和第2.3节

有观点认为：用动作价值表示状态价值的表达式，或是用状态价值表示动作价值的表达式，不能称为Bellman方程；而用动作价值表示动作价值的表达式，或是用状态价值表示状态价值的表达式，才可以称为Bellman方程。

## 第20页第24-27行

![P24L4+0]吃|饿![P20L24+0]饿,![P20L24+1]吃]

![P24L4+0]不吃|饿![P20L24+0]饿,![P20L24+1]不吃]

![P24L4+0]吃|饱![P20L24+0]饱,![P20L24+1]吃]

![P24L4+0]不吃|饱![P20L24+0]饱,![P20L24+1]不吃]

### 改为

![P24L4+0]饿,吃![P20L24+0]饿,![P20L24+1]吃]

![P24L4+0]饿,不吃![P20L24+0]饿,![P20L24+1]不吃]

![P24L4+0]饱,吃![P20L24+0]饱,![P20L24+1]吃]

![P24L4+0]饱,不吃![P20L24+0]饱,![P20L24+1]不吃]

[P20L24+0]: https://latex.codecogs.com/gif.latex?\left.\right\)=\textrm{E}_\pi\left[G_t\mid\text{\sffamily{\itshape{S}}}_t=\right.
[P20L24+1]: https://latex.codecogs.com/gif.latex?\text{\sffamily{\itshape{A}}}_t=

## 第22页第18行

![P22L18-0]

[P22L18-0]: https://latex.codecogs.com/gif.latex?{q_\pi}\left({\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}\right)=\gamma&space;\sum\limits_{\text{\sffamily{\itshape{s'}}},r}{p\left(&space;{\text{\sffamily{\itshape{s'&space;}}},r|\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}\right)\left[{r&plus;\sum\limits_{\text{\sffamily{\itshape{a'}}}}{\pi\left({\text{\sffamily{\itshape{a'}}}|\text{\sffamily{\itshape{s'}}}}&space;\right){q_\pi}\left({\text{\sffamily{\itshape{s'}}},\text{\sffamily{\itshape{a'}}}}\right)}}\right]}

### 改为

![P22L18+0]

[P22L18+0]: https://latex.codecogs.com/gif.latex?{q_\pi}\left({\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}\right)=\sum\limits_{\text{\sffamily{\itshape{s'}}},r}{p\left(&space;{\text{\sffamily{\itshape{s'&space;}}},r|\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}\right)\left[{r&plus;\gamma&space;\sum\limits_{\text{\sffamily{\itshape{a'}}}}{\pi\left({\text{\sffamily{\itshape{a'}}}|\text{\sffamily{\itshape{s'}}}}&space;\right){q_\pi}\left({\text{\sffamily{\itshape{s'}}},\text{\sffamily{\itshape{a'}}}}\right)}}\right]}

## 第23页第19行

![P23L19-0]

[P23L19-0]: https://latex.codecogs.com/gif.latex?\begin{bmatrix}1&0&x-1&-x&0&0\\\\0&1&0&0&-y&y-1\\\\-\gamma&0&1&0&0&0\\\\\left(\alpha-1\right)\gamma&-\alpha\gamma&0&1&0&0\\\\-\beta\gamma&\left(\beta-1\right)\gamma&0&0&1&0\\\\0&-\gamma&0&0&0&1\end{bmatrix}\begin{bmatrix}v_\pi\left(\text{hungry}\right)\\\\v_\pi\left(\text{full}\right)\\\\q_\pi\left(\text{hungry},\text{none}\right)\\\\q_\pi\left(\text{hungry},\text{eat}\right)\\\\q_\pi\left(\text{full},\text{none}\right)\\\\q_\pi\left(\text{full},\text{eat}\right)\end{bmatrix}=\begin{bmatrix}0\\\\0\\\\2\\\\-4\alpha&plus;3\\\\4\beta-2\\\\-1\end{bmatrix}

### 改为

![P23L19+0]

[P23L19+0]: https://latex.codecogs.com/gif.latex?\begin{bmatrix}1&0&x-1&-x&0&0\\\\0&1&0&0&-y&y-1\\\\-\gamma&0&1&0&0&0\\\\\left(\alpha-1\right)\gamma&-\alpha\gamma&0&1&0&0\\\\-\beta\gamma&\left(\beta-1\right)\gamma&0&0&1&0\\\\0&-\gamma&0&0&0&1\end{bmatrix}\begin{bmatrix}v_\pi\left(\text{hungry}\right)\\\\v_\pi\left(\text{full}\right)\\\\q_\pi\left(\text{hungry},\text{none}\right)\\\\q_\pi\left(\text{hungry},\text{eat}\right)\\\\q_\pi\left(\text{full},\text{none}\right)\\\\q_\pi\left(\text{full},\text{eat}\right)\end{bmatrix}=\begin{bmatrix}0\\\\0\\\\-2\\\\4\alpha-3\\\\-4\beta&plus;2\\\\1\end{bmatrix}

## 第24页代码清单2-1

### 代码改为

```
import sympy
from sympy import symbols
sympy.init_printing()
v_hungry, v_full = symbols('v_hungry v_full')
q_hungry_eat, q_hungry_none, q_full_eat, q_full_none = \
        symbols('q_hungry_eat q_hungry_none q_full_eat q_full_none')
alpha, beta, x, y, gamma = symbols('alpha beta x y gamma')
system = sympy.Matrix((
        (1, 0, x-1, -x, 0, 0, 0),
        (0, 1, 0, 0, -y, y-1, 0),
        (-gamma, 0, 1, 0, 0, 0, -2),
        ((alpha-1)*gamma, -alpha*gamma, 0, 1, 0, 0, 4*alpha-3),
        (-beta*gamma, (beta-1)*gamma, 0, 0, 1, 0, -4*beta+2),
        (0, -gamma, 0, 0, 0, 1, 1) )) # 标准形式的系数矩阵
sympy.solve_linear_system(system,
        v_hungry, v_full,
        q_hungry_none, q_hungry_eat, q_full_none, q_full_eat)
```

## 第24页第2行~第11行

### 求解有误，更改如下

![P24L2+0]饿![P24L2+1]

![P24L2+0]饱![P24L3+0]

![P24L4+0]饿,不吃![P24L6+0]

![P24L4+0]饿,吃![P24L4+1]

![P24L5+0]

![P24L4+0]饱,不吃![P24L8+0]

![P24L9+0]

![P24L4+0]饱,吃![P24L7+0]

其中

![P24L11+0]

[P24L2+0]: https://latex.codecogs.com/gif.latex?v_\pi\left(
[P24L2+1]: https://latex.codecogs.com/gif.latex?\left.\right\)=\frac{1}{\Delta}\left(\alpha\gamma&space;xy-3\alpha\gamma&space;x&plus;4\alpha&space;x-\beta\gamma&space;xy-2\beta\gamma&space;y&plus;\gamma&space;x&plus;2\gamma-x-2\right)
[P24L3+0]: https://latex.codecogs.com/gif.latex?\left.\right\)=\frac{1}{\Delta}\left(\alpha\gamma&space;xy&plus;\alpha\gamma&space;x-\beta\gamma&space;xy&plus;2\beta\gamma&space;y-4\beta&space;y-\gamma&space;y-\gamma&plus;y&plus;1\right)
[P24L4+0]: https://latex.codecogs.com/gif.latex?q_\pi\left(
[P24L4+1]: https://latex.codecogs.com/gif.latex?\left.\right\)=\frac{1}{\Delta}\left(\alpha\gamma^2xy-\alpha\gamma^2x-\alpha\gamma^2y&plus;\alpha\gamma^2&plus;2\alpha\gamma&space;x&plus;\alpha\gamma&space;y-&space;5\alpha\gamma&plus;4\alpha-\beta\gamma^2xy&plus;\beta\gamma^2y-\right.
[P24L5+0]: https://latex.codecogs.com/gif.latex?\left.3\beta\gamma&space;y&plus;\gamma^2x-\gamma^2-\gamma&space;x&plus;4\gamma-3\right\)
[P24L6+0]: https://latex.codecogs.com/gif.latex?\left.\right\)=\frac{1}{\Delta}\left(\alpha\gamma^2xy-\alpha\gamma^2x&plus;2\alpha\gamma&space;x-\beta\gamma^2xy-2\beta\gamma&space;y&plus;\gamma^2x-\gamma&space;x&plus;2\gamma-2\right)
[P24L7+0]: https://latex.codecogs.com/gif.latex?\left.\right\)=\frac{1}{\Delta}\left(\alpha\gamma^2xy&plus;\alpha\gamma&space;x-\beta\gamma^2xy&plus;\beta\gamma^2y-3\beta\gamma&space;y-\gamma^2y&plus;\gamma&space;y-\gamma&plus;1\right)
[P24L8+0]: https://latex.codecogs.com/gif.latex?\left.\right\)=\frac{1}{\Delta}\left(\alpha\gamma^2xy-\alpha\gamma^2x&plus;2\alpha\gamma&space;x-\beta\gamma^2xy&plus;\beta\gamma^2x&plus;\beta\gamma^2y-\beta\gamma^2-\beta\gamma&space;x-3\beta\gamma&space;y&plus;\right.
[P24L9+0]: https://latex.codecogs.com/gif.latex?\left.5\beta\gamma-4\beta-\gamma^2{y}&plus;\gamma^2&plus;\gamma{y}-3\gamma&plus;2\right\)
[P24L11+0]: https://latex.codecogs.com/gif.latex?\Delta=\left(1-\gamma\right)\left(1-\left(1-\alpha{x}-\beta{y}\right)\gamma\right)

## 第25页第2行

如果对于任意![P25L2+0]，都![P25L2+1]，则称

### 改为

如果对于任意![P25L2+0]都满足![P25L2+1]，则称

[P25L2+0]: https://latex.codecogs.com/gif.latex?\text{\sffamily{\itshape{s}}}\in\mathcal{S}
[P25L2+1]: https://latex.codecogs.com/gif.latex?{v_{\pi}}\left(\text{\sffamily{\itshape{s}}}\right)\le{v_*}\left(\text{\sffamily{\itshape{s}}}\right)

## 第26页第2行和第7行

![P26L2-0]

（共2处）

[P26L2-0]: https://latex.codecogs.com/gif.latex?\gamma\sum_{\text{\sffamily{\itshape{s'}}}}{p\left(\text{\sffamily{\itshape{s'}}},r\mid\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}\right)}v_*\left(\text{\sffamily{\itshape{s'}}}\right)

### 改为

![P26L2+0]

[P26L2+0]: https://latex.codecogs.com/gif.latex?\gamma\sum_{\text{\sffamily{\itshape{s'}}}}{p\left(\text{\sffamily{\itshape{s'}}}\mid\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}\right)}v_*\left(\text{\sffamily{\itshape{s'}}}\right)

## 第27页第0~5行

所有的下标![pi]改为下标![asterisk]（共16处）。


## 第27页代码清单2-2

### 代码改为

```
import sympy
from sympy import symbols
sympy.init_printing()
alpha, beta, gamma = symbols('alpha beta gamma')
v_hungry, v_full = symbols('v_hungry v_full')
q_hungry_eat, q_hungry_none, q_full_eat, q_full_none = \
        symbols('q_hungry_eat q_hungry_none q_full_eat q_full_none')
xy_tuples = ((0, 0), (1, 0), (0, 1), (1, 1))
for x, y in xy_tuples: # 分类讨论
    system = sympy.Matrix((
            (1, 0, x-1, -x, 0, 0, 0),
            (0, 1, 0, 0, -y, y-1, 0),
            (-gamma, 0, 1, 0, 0, 0, -2),
            ((alpha-1)*gamma, -alpha*gamma, 0, 1, 0, 0, 4*alpha-3),
            (-beta*gamma, (beta-1)*gamma, 0, 0, 1, 0, -4*beta+2),
            (0, -gamma, 0, 0, 0, 1, 1) ))
    result = sympy.solve_linear_system(system,
            v_hungry, v_full,
            q_hungry_none, q_hungry_eat, q_full_none, q_full_eat, simplification=True)
    msgx = 'v(饿) = q(饿,{}吃)'.format('' if x else '不')
    msgy = 'v(饱) = q(饱,{}吃)'.format('不' if y else '')
    print('==== {}, {} ==== x = {}, y = {} ===='.format(msgx, msgy, x, y))
    display(result)
```

## 第27页第10行~第29页第8行

### 求解有误，更改如下

接下来进一步分析这个方程组。比较最优价值的方程组和一般策略的价值方程组可以发现，最优策略价值方程组的解正是在一般策略方程组的解中![P28+0]分别取(0,0)、(0,1)、(1,0)、(1,1)得到。所以，我们用一般策略价值方程组的解的形式来表示最优价值方程组的解，并比较其中![P28+1]饱,不吃![P28+2]和![P28+1]饱,吃![P28+2]的大小，以及![P28+1]饿,不吃![P28+2]和![P28+1]饿,吃![P28+2]的大小。在比较时，注意到![P28+3]并且已经假设![P28+4]。所以可以验证

![P28+5]

进而比较大小可以只比较分母部分。

首先来比较![P28+1]饿,不吃![P28+2]和![P28+1]饿,吃![P28+2]的大小。注意到![P28+1]饿,不吃![P28+6]饿,不吃![P28+2]等价于

![P28+17]

![P28+16]

即

![P28+18]

两边除以![P28+10]可得

![P28+19]

注意到![P28+81]，上述不等式等价于

![P28+83].

接下来比较![P28+1]饱,不吃![P28+2]和![P28+1]饱,吃![P28+2]的大小。注意到![P28+1]饱,不吃![P28+6]饱,吃![P28+2]等价于
![P28+8]

![P28+7]

即

![P28+9]

两边除以![P28+10]可得

![P28+11]

注意到![P28+82]，上述不等式等价于

![P28+12].

综合上述分析，有以下四种情况。

**情况I**：![P28+1]饿,不吃![P28+6.1]饿,吃![P28+2]且![P28+1]饱,不吃![P28+6]饱,吃![P28+2]。这时有![P28+13]饿![P28+14]饿,不吃![P28+2]且![P28+13]饱![P28+14]饱,吃![P28+2]，以及![P28+15]且![P28+21]。相应条件简化为![P28+1A]且![P28+1B]，最优价值简化为

![P28+1]饿,吃![P28+1P]

![P28+13]饿![P28+14]饿,不吃![P28+1Q]

![P28+13]饱![P28+14]饱,吃![P28+1R]

![P28+1]饱,不吃![P28+1S]

**情况II**：![P28+1]饿,不吃![P28+6]饿,吃![P28+2]且![P28+1]饱,不吃![P28+6]饱,吃![P28+2]。这时有![P28+13]饿![P28+14]饿,吃![P28+2]且![P28+13]饱![P28+14]饱,吃![P28+2]，以及![P28+24]且![P28+21]。相应条件简化为![P28+2A]且![P28+2B]，最优价值简化为

![P28+1]饿,不吃![P28+35]

![P28+13]饿![P28+14]饿,吃![P28+34]

![P28+1]饱,不吃![P28+37]

![P28+13]饱![P28+14]饱,吃![P28+36]

其中

![P28+2D].

**情况III**：![P28+1]饿,不吃![P28+6.1]饿,吃![P28+2]且![P28+1]饱,不吃![P28+6.1]饱,吃![P28+2]。这时有![P28+13]饿![P28+14]饿,不吃![P28+2]且![P28+13]饱![P28+14]饱,不吃![P28+2]，以及![P28+15]且![P28+21.1]。相应条件简化为![P28+3A]且![P28+3B]，最优价值简化为

![P28+13]饿![P28+14]饿,不吃![P28+1Q]

![P28+1]饿,吃![P28+3Q]

![P28+13]饱![P28+14]饱,不吃![P28+3R]

![P28+1]饱,吃![P28+3S]


其中

![P28+3D].

**情况IV**：![P28+1]饿,不吃![P28+6]饿,吃![P28+2]且![P28+1]饱,不吃![P28+6.1]饱,吃![P28+2]。这时有![P28+13]饿![P28+14]饿,吃![P28+2]且![P28+13]饱![P28+14]饱,不吃![P28+2]，以及![P28+24]且![P28+21.1]。相应条件简化为![P28+4A]且![P28+4B]，最优价值简化为

![P28+1]饿,不吃![P28+29]

![P28+13]饿![P28+14]饿,吃![P28+28]

![P28+13]饱![P28+14]饱,不吃![P28+31]。

![P28+1]饱,吃![P28+30]

其中

![P28+4D].



[P28+0]: https://latex.codecogs.com/gif.latex?\left(x,y\right)
[P28+1]: https://latex.codecogs.com/gif.latex?q_\ast\left(\right.
[P28+2]: https://latex.codecogs.com/gif.latex?\left.\right\)
[P28+3]: https://latex.codecogs.com/gif.latex?x,y\in\left[0,1\right]
[P28+4]: https://latex.codecogs.com/gif.latex?\alpha,\beta,\gamma\in\left(0,1\right)
[P28+5]: https://latex.codecogs.com/gif.latex?\Delta=\left(1-\gamma\right)\left(1-\left(1-\alpha{x}-\beta{y}\right)\right)>0
[P28+6]: https://latex.codecogs.com/gif.latex?\left.\right\)\le{q_\ast}\left(\right.
[P28+6.1]: https://latex.codecogs.com/gif.latex?\left.\right\)>{q_\ast}\left(\right.
[P28+7]: https://latex.codecogs.com/gif.latex?\alpha{\gamma^2}xy&plus;\alpha\gamma{x}-\beta{\gamma^2}xy&plus;\beta{\gamma^2}y-3\beta\gamma{y}-{\gamma^2}y&plus;\gamma{y}-\gamma&plus;1
[P28+8]: https://latex.codecogs.com/gif.latex?\alpha{\gamma^2}xy-\alpha{\gamma^2}x&plus;2\alpha\gamma{x}-\beta{\gamma^2}xy&plus;\beta{\gamma^2}x&plus;\beta{\gamma^2}y-\beta{\gamma^2}-\beta\gamma{x}-3\beta\gamma{y}&plus;5\beta\gamma-4\beta-{\gamma^2}y&plus;\gamma^2&plus;\gamma{y}-3\gamma&plus;2\le
[P28+9]: https://latex.codecogs.com/gif.latex?\alpha{\gamma^2}x-\alpha\gamma{x}-\beta{\gamma^2}x&plus;\beta\gamma{x}&plus;\beta\gamma^2-5\beta\gamma&plus;4\beta-\gamma^2&plus;2\gamma-1\ge{0}
[P28+10]: https://latex.codecogs.com/gif.latex?\left(1-\gamma\right)
[P28+11]: https://latex.codecogs.com/gif.latex?-\alpha\gamma{x}&plus;\beta\gamma{x}-\beta\gamma&plus;4\beta&plus;\gamma-1\ge{0}
[P28+12]: https://latex.codecogs.com/gif.latex?\gamma\ge\frac{1-4\beta}{1-\beta&plus;\left(\beta-\alpha\right)x}
[P28+13]: https://latex.codecogs.com/gif.latex?v_\ast\left(\right.
[P28+14]: https://latex.codecogs.com/gif.latex?\left.\right\)=q_\ast\left(\right.
[P28+15]: https://latex.codecogs.com/gif.latex?x=0
[P28+16]: https://latex.codecogs.com/gif.latex?\alpha\gamma^2xy-\alpha\gamma^2x-\alpha\gamma^2y&plus;\alpha\gamma^2&plus;2\alpha\gamma&space;x&plus;\alpha\gamma&space;y-5\alpha\gamma&plus;4\alpha-\beta\gamma^2xy&plus;\beta\gamma^2y-3\beta\gamma&space;y&plus;\gamma^2x-\gamma^2-\gamma&space;x&plus;4\gamma-3
[P28+17]: https://latex.codecogs.com/gif.latex?\alpha\gamma^2xy-\alpha\gamma^2x&plus;2\alpha\gamma&space;x-\beta\gamma^2xy-2\beta\gamma&space;y&plus;\gamma^2x-\gamma&space;x&plus;2\gamma-2\le
[P28+18]: https://latex.codecogs.com/gif.latex?-\alpha\gamma^2y&plus;\alpha\gamma^2&plus;\alpha\gamma&space;y-5\alpha\gamma&plus;4\alpha&plus;\beta\gamma^2y-\beta\gamma&space;y-\gamma^2&plus;2\gamma-1\ge0
[P28+19]: https://latex.codecogs.com/gif.latex?\alpha\gamma{y}-\alpha\gamma&plus;4\alpha-\beta\gamma&space;y&plus;\gamma-1\ge0
[P28+21]: https://latex.codecogs.com/gif.latex?y=0
[P28+21.1]: https://latex.codecogs.com/gif.latex?y=1
[P28+24]: https://latex.codecogs.com/gif.latex?x=1
[P28+24.1]: https://latex.codecogs.com/gif.latex?\gamma\ge\frac{1+4\beta}{1+\alpha+2\beta}
[P28+25]: https://latex.codecogs.com/gif.latex?\gamma<\frac{1+4\beta}{1+\alpha+2\beta} 
[P28+26]: https://latex.codecogs.com/gif.latex?\left.\right\)>q_\ast\left(\right.
[P28+27]: https://latex.codecogs.com/gif.latex?\left.\right\)<q_\ast\left(\right.
[P28+28]: https://latex.codecogs.com/gif.latex?\left.\right\)=\frac{1}{\Delta_\mathrm{IV}}{\left(-2\alpha\gamma+4\alpha-3\beta\gamma+3\gamma-3\right)}
[P28+29]: https://latex.codecogs.com/gif.latex?\left.\right\)=\frac{1}{\Delta_\mathrm{IV}}{\left(2\alpha\gamma-\beta\gamma^2-2\beta\gamma+\gamma^2+\gamma-2\right)}
[P28+30]: https://latex.codecogs.com/gif.latex?\left.\right\)=\frac{1}{\Delta_\mathrm{IV}}{\left(\alpha\gamma^2+\alpha\gamma-3\beta\gamma-\gamma^2+1\right)}
[P28+31]: https://latex.codecogs.com/gif.latex?\left.\right\)=\frac{1}{\Delta_\mathrm{IV}}{\left(2\alpha\gamma+\beta\gamma-4\beta-2\gamma+2\right)}
[P28+34]: https://latex.codecogs.com/gif.latex?\left.\right\)=\frac{1}{\Delta_\mathrm{II}}\left(-3\alpha\gamma&plus;4\alpha+3\gamma-3\right)
[P28+35]: https://latex.codecogs.com/gif.latex?\left.\right\)=\frac{1}{\Delta_\mathrm{II}}\left(-\alpha\gamma^2&plus;2\alpha\gamma&plus;\gamma^2&plus;\gamma-2\right)
[P28+36]: https://latex.codecogs.com/gif.latex?\left.\right\)=\frac{1}{1-\gamma}
[P28+37]: https://latex.codecogs.com/gif.latex?\left.\right\)=\frac{1}{\Delta_\mathrm{II}}\left(-\alpha\gamma^2&plus;2\alpha\gamma+4\beta\gamma-4\beta&plus;\gamma^2-3\gamma+2\right)
[P28+82]: https://latex.codecogs.com/gif.latex?1-\beta&plus;\left(\beta-\alpha\right)x>0
[P28+83]: https://latex.codecogs.com/gif.latex?\gamma\ge\frac{1-4\alpha}{1-\alpha&plus;\left(\alpha-\beta\right)y}
[P28+81]: https://latex.codecogs.com/gif.latex?1-\alpha&plus;\left(\alpha-\beta\right)y>0
[P28+1A]: https://latex.codecogs.com/gif.latex?\gamma<\frac{1-4\alpha}{1-\alpha}
[P28+1B]: https://latex.codecogs.com/gif.latex?\gamma\ge\frac{1-4\beta}{1-\beta}
[P28+1P]: https://latex.codecogs.com/gif.latex?\left.\right\)=\frac{1}{1-\gamma}\left(-\alpha\gamma&plus;4\alpha&plus;\gamma-3\right)
[P28+1Q]: https://latex.codecogs.com/gif.latex?\left.\right\)=\frac{-2}{1-\gamma}
[P28+1R]: https://latex.codecogs.com/gif.latex?\left.\right\)=\frac{1}{1-\gamma}
[P28+1S]: https://latex.codecogs.com/gif.latex?\left.\right\)=\frac{1}{1-\gamma}\left(\beta\gamma&plus;4\beta-\gamma+2\right)
[P28+2A]: https://latex.codecogs.com/gif.latex?\gamma\ge\frac{1-4\alpha}{1-\alpha}
[P28+2B]: https://latex.codecogs.com/gif.latex?\gamma\ge\frac{1-4\beta}{1-\alpha}
[P28+2D]: https://latex.codecogs.com/gif.latex?\Delta_\mathrm{II}=\left(1-\gamma\right)\left(1-\left(1-\alpha\right)\gamma\right)
[P28+3A]: https://latex.codecogs.com/gif.latex?\gamma<\frac{1-4\alpha}{1-\beta}
[P28+3B]: https://latex.codecogs.com/gif.latex?\gamma<\frac{1-4\beta}{1-\beta}
[P28+3P]: https://latex.codecogs.com/gif.latex?\left.\right\)=\frac{1}{\Delta_\mathrm{III}}\left(-\alpha\gamma^2&plus;2\alpha\gamma&plus;\gamam^2&plus;\gamma-2\right)
[P28+3Q]: https://latex.codecogs.com/gif.latex?\left.\right\)=\frac{1}{\Delta_\mathrm{III}}\left(-4\alpha\gamma&plus;4\alpha&plus;\beta\gamma^2-3\beta\gamma-\gamma^2&plus;4\gamma-3\right)
[P28+3R]: https://latex.codecogs.com/gif.latex?\left.\right\)=\frac{1}{\Delta_\mathrm{III}}\left(2\beta\gamma-4\beta-2\gamma&plus;2\right)
[P28+3S]: https://latex.codecogs.com/gif.latex?\left.\right\)=\frac{1}{\Delta_\mathrm{III}}\left(\beta\gamma^2-3\beta\gamma-\gamma^2&plus;1\right)
[P28+3D]: https://latex.codecogs.com/gif.latex?\Delta_\mathrm{III}=\left(1-\gamma\right)\left(1-\left(1-\beta\right)\gamma\right)
[P28+4A]: https://latex.codecogs.com/gif.latex?\gamma\ge\frac{1-4\alpha}{1-\beta}
[P28+4B]: https://latex.codecogs.com/gif.latex?\gamma<\frac{1-4\beta}{1-\alpha}
[P28+4D]: https://latex.codecogs.com/gif.latex?\Delta_\mathrm{IV}=\left(1-\gamma\right)\left(1-\left(1-\alpha-\beta\right)\gamma\right)


## 第29页第13行

![P29L13-0]

[P29L13-0]: https://latex.codecogs.com/gif.latex?v\left(&space;\text{\sffamily{\itshape{s}}}&space;\right)&space;\ge&space;r\left(&space;{\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}&space;\right)&space;&plus;&space;\gamma&space;\sum\limits_{\text{\sffamily{\itshape{s}}}'}&space;{p\left(&space;{\text{\sffamily{\itshape{s}}}'|\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}&space;\right){v_*}\left(&space;{\text{\sffamily{\itshape{s}}}'}&space;\right)}&space;,\quad&space;\text{\sffamily{\itshape{s}}}&space;\in&space;{\cal&space;S}

### 改为

![P29L13+0]

[P29L13+0]: https://latex.codecogs.com/gif.latex?v\left(&space;\text{\sffamily{\itshape{s}}}&space;\right)&space;\ge&space;r\left(&space;{\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}&space;\right)&space;&plus;&space;\gamma&space;\sum\limits_{\text{\sffamily{\itshape{s}}}'}&space;{p\left(&space;{\text{\sffamily{\itshape{s}}}'|\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}&space;\right){v}\left(&space;{\text{\sffamily{\itshape{s}}}'}&space;\right)}&space;,\quad&space;\text{\sffamily{\itshape{s}}}&space;\in&space;\mathcal{S},\text{\sffamily{\itshape{a}}}&space;\in&space;\mathcal{A}

## 第29页第21行

![P29L21-0]，![P29L21-1]

[P29L21-0]: https://latex.codecogs.com/gif.latex?v_\pi\left(\textrm{hungry}\right)=10

[P29L21-1]: https://latex.codecogs.com/gif.latex?v_\pi\left(\textrm{full}\right)=8\frac{3}{4}

### 改为

![P29L21+0]，![P29L21+1]

[P29L21+0]: https://latex.codecogs.com/gif.latex?v_\ast\left(\textrm{hungry}\right)=\frac{35}{11}

[P29L21+1]: https://latex.codecogs.com/gif.latex?v_\ast\left(\textrm{full}\right)=5

## 第29页第23行

![P29L23-0]，![P29L23-1]，![P29L23-2]，![P29L23-3]

[P29L23-0]: https://latex.codecogs.com/gif.latex?q_\pi\left(\textrm{hungry},\textrm{none}\right)=7\frac{2}{3}
[P29L23-1]: https://latex.codecogs.com/gif.latex?q_\pi\left(\textrm{hungry},\textrm{eat}\right)=10
[P29L23-2]: https://latex.codecogs.com/gif.latex?q_\pi\left(\textrm{full},\textrm{none}\right)=6
[P29L23-3]: https://latex.codecogs.com/gif.latex?q_\pi\left(\textrm{full},\textrm{eat}\right)=8\frac{3}{4}

### 改为

![P29L23+0]，![P29L23+1]，![P29L23+2]，![P29L23+3]

[P29L23+0]: https://latex.codecogs.com/gif.latex?q_\ast\left(\textrm{hungry},\textrm{none}\right)=\frac{6}{11}
[P29L23+1]: https://latex.codecogs.com/gif.latex?q_\ast\left(\textrm{hungry},\textrm{eat}\right)=\frac{35}{11}
[P29L23+2]: https://latex.codecogs.com/gif.latex?q_\ast\left(\textrm{full},\textrm{none}\right)=\frac{21}{11}
[P29L23+3]: https://latex.codecogs.com/gif.latex?q_\ast\left(\textrm{full},\textrm{eat}\right)=5

## 第30页第4行~第25行

### 求解有误，更改如下

**情况I**：![P28+1]饿,不吃![P28+6.1]饿,吃![P28+2]且![P28+1]饱,不吃![P28+6]饱,吃![P28+2]，即![P28+1A]且![P28+1B]。这种情况的最优策略是

![P30L5+0]饿![P30L5+1]不吃，![P30L5+0]饱![P30L5+1]吃.

即饿时不吃，饱时吃。

**情况II**：![P28+1]饿,不吃![P28+6]饿,吃![P28+2]且![P28+1]饱,不吃![P28+6]饱,吃![P28+2]，即![P28+2A]且![P28+2B]。这种情况的最优策略是

![P30L5+0]饿![P30L5+1]吃，![P30L5+0]饱![P30L5+1]吃.

即一直吃。

**情况III**：![P28+1]饿,不吃![P28+6.1]饿,吃![P28+2]且![P28+1]饱,不吃![P28+6.1]饱,吃![P28+2]，即![P28+3A]且![P28+3B]。这种情况的最优策略是

![P30L5+0]饿![P30L5+1]不吃，![P30L5+0]饱![P30L5+1]不吃.

即一直不吃。

**情况IV**：![P28+1]饿,不吃![P28+6]饿,吃![P28+2]且![P28+1]饱,不吃![P28+6.1]饱,吃![P28+2]，即![P28+4A]且![P28+4B]。这种情况的最优策略是

![P30L5+0]饿![P30L5+1]吃，![P30L5+0]饱![P30L5+1]不吃.

即饿时吃，饱时不吃。

对于一组特定的数值，求解则更加直接。例如，当![P30L21+0]，![P30L21+1]，![P30L21+2]时，2.3.2节已经求得了最优动作价值，此时动作价值满足![P28+1]饿,不吃![P28+27]饿,吃![P28+2]且![P28+1]饱,不吃![P28+27]饱,吃![P28+2]。所以，它对应的最优策略为![P30L5+0]饿![P30L22+0]饱![P30L5+1]吃.

[P30L5+0]: https://latex.codecogs.com/gif.latex?\pi_\ast\left(\right.
[P30L5+1]: https://latex.codecogs.com/gif.latex?\left.\right\)=
[P30L21+0]: https://latex.codecogs.com/gif.latex?\alpha=\frac{2}{3}
[P30L21+1]: https://latex.codecogs.com/gif.latex?\beta=\frac{3}{4}
[P30L21+2]: https://latex.codecogs.com/gif.latex?\gamma=\frac{4}{5}
[P30L22+0]: https://latex.codecogs.com/gif.latex?\left.\right\)=\pi_\ast\left(\right.

## 第31页第12行

回合奖励为各步奖励之。

### 改为

回合奖励为各步奖励之和。

## 第32页代码清单2-4

### 代码改为

```
def play_once(env, policy):
    total_reward = 0
    state = env.reset()
    while True:
        loc = np.unravel_index(state, env.shape)
        print('状态 = {}, 位置 = {}'.format(state, loc), end=' ')
        action = np.random.choice(env.nA, p=policy[state])
        state, reward, done, _ = env.step(action)
        print('动作 = {}, 奖励 = {}'.format(action, reward))
        total_reward += reward
        if done:
            break
    return total_reward
```

## 第33页代码清单2-6

### 代码改为

```
def evaluate_bellman(env, policy, gamma=1.):
    a, b = np.eye(env.nS), np.zeros((env.nS))
    for state in range(env.nS - 1):
        for action in range(env.nA):
            pi = policy[state][action]
            for p, next_state, reward, done in env.P[state][action]:
                a[state, next_state] -= (pi * gamma * p)
                b[state] += (pi * reward * p)
    v = np.linalg.solve(a, b)
    q = np.zeros((env.nS, env.nA))
    for state in range(env.nS - 1):
        for action in range(env.nA):
            for p, next_state, reward, done in env.P[state][action]:
                q[state][action] += ((reward + gamma * v[next_state]) * p)
    return v, q
```

## 第34页第2行

![P34L2-0]

[P34L2-0]: https://latex.codecogs.com/gif.latex?v\left(\text{\sffamily{\itshape{s}}}\right)-\gamma\sum\limits_{\text{\sffamily{\itshape{s'}}},r}{p\left(\text{\sffamily{\itshape{s'}}},r|\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}\right)v_*\left(\text{\sffamily{\itshape{s'}}}\right)}\ge\sum\limits_{\text{\sffamily{\itshape{s'}}},r}{rp\left(\text{\sffamily{\itshape{s'}}},r|\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}\right)}\qquad\text{\sffamily{\itshape{s}}}\in\mathcal{S}

### 改为

![P34L2+0]

[P34L2+0]: https://latex.codecogs.com/gif.latex?v\left(\text{\sffamily{\itshape{s}}}\right)-\gamma\sum\limits_{\text{\sffamily{\itshape{s'}}},r}{p\left(\text{\sffamily{\itshape{s'}}},r|\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}\right)v\left(\text{\sffamily{\itshape{s'}}}\right)}\ge\sum\limits_{\text{\sffamily{\itshape{s'}}},r}{rp\left(\text{\sffamily{\itshape{s'}}},r|\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}\right)}\qquad\text{\sffamily{\itshape{s}}}\in\mathcal{S},\text{\sffamily{\itshape{a}}}\in\mathcal{A}

## 第35页第25行

可以应用下列线性规划求解最优动作价值

### 改为

可以应用下列线性规划求解最优状态价值

## 第36页第2行

![P29L13-0]

### 改为

![P29L13+0]

## 第38页第11行和第14行

这里的![d]都是指![doo]（共3处）。

[d]: https://latex.codecogs.com/gif.latex?d
[doo]: https://latex.codecogs.com/gif.latex?d_\infty

## 第38页第21行

![P38L21-0]

[P38L21-0]: https://latex.codecogs.com/gif.latex?d\left(&space;{t\left(&space;{\text{\sffamily{\itshape{x}}}'}&space;\right),t\left(&space;{\text{\sffamily{\itshape{x}}}''}&space;\right)}&space;\right)&space;<&space;d\left(&space;{\text{\sffamily{\itshape{x}}}',\text{\sffamily{\itshape{x}}}''}&space;\right)

### 改为

![P38L21+0]

[P38L21+0]: https://latex.codecogs.com/gif.latex?d\left(&space;{t\left(&space;{\text{\sffamily{\itshape{x}}}'}&space;\right),t\left(&space;{\text{\sffamily{\itshape{x}}}''}&space;\right)}&space;\right)&space;<&space;\gamma&space;d\left(&space;{\text{\sffamily{\itshape{x}}}',\text{\sffamily{\itshape{x}}}''}&space;\right)

## 第38页第24~25行

用动作价值表示动作价值的形式

### 改为

用状态价值表示状态价值的形式

## 第39页第5行~第7行

![P39L5-0]

考虑到![P39L6-0]是任取的，所以有

![P39L7-0]

[P39L5-0]: https://latex.codecogs.com/gif.latex?\left|t_\pi\left(v'\right)\left(\text{\sffamily{\itshape{s}}}\right)-t_\pi\left(v''\right)\left(\text{\sffamily{\itshape{s}}}\right)\right|\le\gamma\sum\limits_\text{\sffamily{\itshape{a}}}{\pi\left({\text{\sffamily{\itshape{a}}}|\text{\sffamily{\itshape{s}}}}&space;\right)\sum\limits_{\text{\sffamily{\itshape{s'}}}}{p\left({\text{\sffamily{\itshape{s'}}}|\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}\right)}}\mathop{\max}\limits_{\text{\sffamily{\itshape{s'}}}}&space;\left|v'\left({\text{\sffamily{\itshape{s'}}}}\right)-v''\left({\text{\sffamily{\itshape{s'}}}}\right)\right|&space;=&space;\gamma&space;d\left(v',v''\right)
[P39L6-0]: https://latex.codecogs.com/gif.latex?v',v''
[P39L7-0]: https://latex.codecogs.com/gif.latex?d\left(t_\pi\left(v'\right),t_\pi\left(v''\right)\right)\le\gamma&space;d\left(v',v''\right)

### 改为

![P39L5+0]

考虑到![mathsfs]是任取的，所以有

![P39L7+0]

[P39L5+0]: https://latex.codecogs.com/gif.latex?\left|t_\pi\left(v'\right)\left(\text{\sffamily{\itshape{s}}}\right)-t_\pi\left(v''\right)\left(\text{\sffamily{\itshape{s}}}\right)\right|\le\gamma\sum\limits_\text{\sffamily{\itshape{a}}}{\pi\left({\text{\sffamily{\itshape{a}}}|\text{\sffamily{\itshape{s}}}}&space;\right)\sum\limits_{\text{\sffamily{\itshape{s'}}}}{p\left({\text{\sffamily{\itshape{s'}}}|\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}\right)}}\mathop{\max}\limits_{\text{\sffamily{\itshape{s'}}}}\left|v'\left({\text{\sffamily{\itshape{s'}}}}\right)-v''\left({\text{\sffamily{\itshape{s'}}}}\right)\right|=\gamma&space;d_\infty\left(v',v''\right)
[P39L7+0]: https://latex.codecogs.com/gif.latex?d_\infty\left(t_\pi\left(v'\right),t_\pi\left(v''\right)\right)\le\gamma&space;d_\infty\left(v',v''\right)

## 第39页第12行~第13行

![P39L12-0]

[P39L12-0]: https://latex.codecogs.com/gif.latex?\le\max_\text{\sffamily{\itshape{a}}}\left|f'\left(\text{\sffamily{\itshape{a'}}}\right)-f''\left(\text{\sffamily{\itshape{a'}}}\right)\right|

### 改为（共2处）

![P39L12+0]

[P39L12+0]: https://latex.codecogs.com/gif.latex?\le\max_\text{\sffamily{\itshape{a}}}\left|f'\left(\text{\sffamily{\itshape{a}}}\right)-f''\left(\text{\sffamily{\itshape{a}}}\right)\right|

## 第39页第15行~第19行

![P39L15+0]

![P39L16+0]

![P37L17+0]

![P37L18-0]

进而易知![P37L19-0]，所以![P37L19+1]是压缩映射。

[P37L18-0]: https://latex.codecogs.com/gif.latex?\le\gamma\left|{v'\left({\text{\sffamily{\itshape{s'}}}}\right)-v''\left(\text{\sffamily{\itshape{s'}}}\right)}\right|,

[P37L19-0]: https://latex.codecogs.com/gif.latex?\left|&space;{{t_*}\left(&space;{v'}&space;\right)\left(&space;\text{\sffamily{\itshape{s}}}&space;\right)&space;-&space;{t_*}\left(&space;{v''}&space;\right)\left(&space;\text{\sffamily{\itshape{s}}}&space;\right)}&space;\right|&space;\le&space;\gamma&space;\left|&space;{v'\left(&space;{\text{\sffamily{\itshape{s'}}}}&space;\right)&space;-&space;v''\left(&space;{\text{\sffamily{\itshape{s'}}}}&space;\right)}&space;\right|&space;\le&space;\gamma&space;d\left(&space;{v',v''}&space;\right)

### 改为

![P39L15+0]

![P39L16+0]

![P37L17+0]

![P37L18+0]

![P37L18+1]

进而易知![P37L19+0]。所以![P37L19+1]是压缩映射。

[P39L15+0]: https://latex.codecogs.com/gif.latex?{t_*}\left({v'}\right)\left(\text{\sffamily{\itshape{s}}}\right)-{t_*}\left({v''}\right)\left(\text{\sffamily{\itshape{s}}}\right)

[P39L16+0]: https://latex.codecogs.com/gif.latex?=\mathop{\max}\limits_{\text{\sffamily{\itshape{a}}}\in\mathcal{A}}\left[{r\left({\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}\right)&plus;\gamma\sum\limits_{\text{\sffamily{\itshape{s'}}}\in{\mathcal{S}}}{p\left({\text{\sffamily{\itshape{s'}}}|\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}\right)v'\left({\text{\sffamily{\itshape{s'}}}}\right)}}\right]-\mathop{\max}\limits_{\text{\sffamily{\itshape{a}}}\in{\mathcal{A}}}\left[{r\left({\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}&space;\right)&plus;\gamma\sum\limits_{\text{\sffamily{\itshape{s'}}}\in{\mathcal{S}}}}{p\left({\text{\sffamily{\itshape{s'}}}|\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}\right)v''\left({\text{\sffamily{\itshape{s'}}}}\right)}\right]

[P37L17+0]: https://latex.codecogs.com/gif.latex?\le\mathop{\max}\limits_{\text{\sffamily{\itshape{a}}}\in\mathcal{A}}\left|{\gamma\sum\limits_{\text{\sffamily{\itshape{s'}}}\in{\mathcal{S}}}{p\left({\text{\sffamily{\itshape{s'}}}|\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}\right)\left({v'\left(&space;{\text{\sffamily{\itshape{s'}}}}\right)-v''\left({\text{\sffamily{\itshape{s'}}}}\right)}\right)}}\right|

[P37L18+0]: https://latex.codecogs.com/gif.latex?\le\gamma\mathop{\max}\limits_{\text{\sffamily{\itshape{a}}}\in\mathcal{A}}\left|{\sum\limits_{\text{\sffamily{\itshape{s'}}}\in{\mathcal{S}}}{p\left({\text{\sffamily{\itshape{s'}}}|\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}\right)}}\right|\mathop{\max}\limits_{\text{\sffamily{\itshape{s'}}}\in{\mathcal{S}}}\left|{v'\left({\text{\sffamily{\itshape{s'}}}}\right)-v''\left({\text{\sffamily{\itshape{s'}}}}&space;\right)}&space;\right|

[P37L18+1]: https://latex.codecogs.com/gif.latex?\le\gamma{d}_\infty\left({v',v''}\right)

[P37L19+0]: https://latex.codecogs.com/gif.latex?\left|{{t_*}\left(v'\right)\left(\text{\sffamily{\itshape{s}}}\right)-{t_*}\left(v''\right)\left(\text{\sffamily{\itshape{s}}}\right)}\right|\le\gamma&space;d_\infty\left(v',v''\right)

[P37L19+1]: https://latex.codecogs.com/gif.latex?t_*

## 第39页第21行

如果![P39L21-0]使得![P39L21-1]，则称![x]是

[P39L21-0]: https://latex.codecogs.com/gif.latex?x\in\mathcal{X}

[P39L21-1]: https://latex.codecogs.com/gif.latex?t\left(x\right)=x

### 改为

如果![P39L21+0]使得![P39L21+1]，则称![mathsfx]是

[P39L21+0]: https://latex.codecogs.com/gif.latex?\text{\sffamily{\itshape{x}}}\in\mathcal{X}

[P39L21+1]: https://latex.codecogs.com/gif.latex?t\left(\text{\sffamily{\itshape{x}}}\right)=\text{\sffamily{\itshape{x}}}

## 第42页第8行

![P42L8-0]

[P42L8-0]: https://latex.codecogs.com/gif.latex?v_\pi\left(\text{\sffamily{\itshape{s}}}\right)\le{q}_\pi\left(\text{\sffamily{\itshape{s}}},\pi'\left(&space;\text{\sffamily{\itshape{s}}}\right)\right),\quad\text{\sffamily{\itshape{s}}}\in\mathcal{S}

### 改为

![P42L8+0]

[P42L8+0]: https://latex.codecogs.com/gif.latex?v_\pi\left(\text{\sffamily{\itshape{s}}}\right)\le\sum\limits_\text{\sffamily{\itshape{a}}}{\pi'\left(\text{\sffamily{\itshape{a}}}|\text{\sffamily{\itshape{s}}}\right)q_\pi\left(\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}\right)},\quad\text{\sffamily{\itshape{s}}}\in\mathcal{S}

## 第42页第12行~第43页第11行

### 证明更新如下

不等式（3-1）等价于

![P42L13+0]

其中的期望是针对用策略![P42L14+0]生成的轨迹中，选取![P42L14+1]的那些轨迹而言的。进而有

![P43L0+0]

考虑到

![P43L1+0]

所以

![P43L3+0]

进而有

![P43L5+0]

![P43L6+0]

![P43L7+0]

![P43L8+0]

![P43L9+0]

![P43L10+0]

![P43L11+0]

![P43L12+0]

![P43L13+0]

[P42L13+0]: https://latex.codecogs.com/gif.latex?v_\pi\left(\text{\sffamily{\itshape{s}}}\right)={\mathop{\rm{E}}\nolimits}_{\pi'}\left[v_\pi\left({\text{\sffamily{\itshape{S}}}_t}\right)|{\text{\sffamily{\itshape{S}}}_t}=\text{\sffamily{\itshape{s}}}\right]\le{\mathop{\rm{E}}\nolimits_{\pi'}}\left[&space;{q_\pi\left({{\text{\sffamily{\itshape{S}}}_t},{\text{\sffamily{\itshape{A}}}_t}}&space;\right)|{\text{\sffamily{\itshape{S}}}_t}=\text{\sffamily{\itshape{s}}}}&space;\right],\quad\text{\sffamily{\itshape{s}}}\in\mathcal{S}
[P42L14+0]: https://latex.codecogs.com/gif.latex?\pi'
[P42L14+1]: https://latex.codecogs.com/gif.latex?\text{\sffamily{\itshape{S}}}_t=\text{\sffamily{\itshape{s}}}
[P43L0+0]: https://latex.codecogs.com/gif.latex?\mathrm{E}_{\pi'}\left[v_\pi\left(\text{\sffamily{\itshape{S}}}_{t&plus;\tau}\right)|\text{\sffamily{\itshape{S}}}_t=\text{\sffamily{\itshape{s}}}\right]=\mathrm{E}_{\pi'}\left[\mathrm{E}_{\pi'}\left[v_\pi\left(\text{\sffamily{\itshape{S}}}_{t&plus;\tau}\right)|\text{\sffamily{\itshape{S}}}_{t&plus;\tau}\right]|\text{\sffamily{\itshape{S}}}_t=\text{\sffamily{\itshape{s}}}\right]\le\mathrm{E}_{\pi'}\left[\mathrm{E}_{\pi'}\left[q_\pi\left(\text{\sffamily{\itshape{S}}}_{t&plus;\tau},\text{\sffamily{\itshape{A}}}_{t&plus;\tau}\right)|\text{\sffamily{\itshape{S}}}_{t&plus;\tau}\right]|\text{\sffamily{\itshape{S}}}_t=\text{\sffamily{\itshape{s}}}\right]=\mathrm{E}_{\pi'}\left[q_\pi\left(\text{\sffamily{\itshape{S}}}_{t&plus;\tau},\text{\sffamily{\itshape{A}}}_{t&plus;\tau}\right)|\text{\sffamily{\itshape{S}}}_t=\text{\sffamily{\itshape{s}}}\right],\quad\text{\sffamily{\itshape{s}}}\in\mathcal{S},\tau=0,1,2,\ldots
[P43L1+0]: https://latex.codecogs.com/gif.latex?\mathrm{E}_{\pi'}\left[q_\pi\left(\text{\sffamily{\itshape{S}}}_{t&plus;\tau},{\text{\sffamily{\itshape{A}}}_{t&plus;\tau}}\right)|{\text{\sffamily{\itshape{S}}}_t}=\text{\sffamily{\itshape{s}}}\right]=\mathop{\rm{E}}\nolimits_{\pi'}\left[&space;{{R_{t&plus;\tau&plus;1}}&plus;\gamma{v_\pi}\left({\text{\sffamily{\itshape{S}}}_{t&plus;\tau&plus;1}}\right)|{\text{\sffamily{\itshape{S}}}_t}=\text{\sffamily{\itshape{s}}}}\right],\quad\text{\sffamily{\itshape{s}}}\in\mathcal{S},\tau=0,1,2,\ldots
[P43L3+0]: https://latex.codecogs.com/gif.latex?\mathrm{E}_{\pi'}\left[v_\pi\left(\text{\sffamily{\itshape{S}}}_{t&plus;\tau}\right)|{\text{\sffamily{\itshape{S}}}_t}=\text{\sffamily{\itshape{s}}}\right]\le\mathop{\rm{E}}\nolimits_{\pi'}\left[&space;{{R_{t&plus;\tau&plus;1}}&plus;\gamma{v_\pi}\left({\text{\sffamily{\itshape{S}}}_{t&plus;\tau&plus;1}}\right)|{\text{\sffamily{\itshape{S}}}_t}=\text{\sffamily{\itshape{s}}}}\right],\quad\text{\sffamily{\itshape{s}}}\in\mathcal{S},\tau=0,1,2,\ldots
[P43L5+0]: https://latex.codecogs.com/gif.latex?v_\pi\left(\text{\sffamily{\itshape{s}}}\right)=\mathrm{E}_{\pi'}\left[v_\pi\left(\text{\sffamily{\itshape{S}}}_t\right)|\text{\sffamily{\itshape{S}}}_t=\text{\sffamily{\itshape{s}}}\right]
[P43L6+0]: https://latex.codecogs.com/gif.latex?\le\mathrm{E}_{\pi'}\left[R_{t&plus;1}&plus;\gamma{v_\pi}\left(\text{\sffamily{\itshape{S}}}_{t&plus;1}\right)|\text{\sffamily{\itshape{S}}}_t=\text{\sffamily{\itshape{s}}}\right]
[P43L7+0]: https://latex.codecogs.com/gif.latex?\le\mathrm{E}_{\pi'}\left[R_{t&plus;1}&plus;\gamma\mathop{\rm{E}}\nolimits_{\pi'}\left[R_{t&plus;2}&plus;\gamma{v_\pi}\left(\text{\sffamily{\itshape{S}}}_{t&plus;2}\right)|\text{\sffamily{\itshape{S}}}_t=\text{\sffamily{\itshape{s}}}\right]|\text{\sffamily{\itshape{S}}}_t=\text{\sffamily{\itshape{s}}}\right]
[P43L8+0]: https://latex.codecogs.com/gif.latex?=\mathrm{E}_{\pi'}\left[R_{t&plus;1}&plus;\gamma{{R_{t&plus;2}}&plus;\gamma^2v_\pi\left(\text{\sffamily{\itshape{S}}}_{t&plus;2}}\right)|\text{\sffamily{\itshape{S}}}_t=\text{\sffamily{\itshape{s}}}\right]
[P43L9+0]: https://latex.codecogs.com/gif.latex?\le\mathrm{E}_{\pi'}\left[R_{t&plus;1}&plus;\gamma{{R_{t&plus;2}}&plus;\gamma^2R_{t&plus;3}&plus;\gamma^3v_\pi\left({{\text{\sffamily{\itshape{S}}}_{t&plus;3}}}\right)}|\text{\sffamily{\itshape{S}}}_t=\text{\sffamily{\itshape{s}}}\right]
[P43L10+0]: https://latex.codecogs.com/gif.latex?\cdots
[P43L11+0]: https://latex.codecogs.com/gif.latex?\le\mathrm{E}_{\pi'}\left[{R_{t&plus;1}}&plus;\gamma{R}_{t&plus;2}&plus;\gamma^2{R_{t&plus;3}}&plus;\gamma^3R_{t&plus;4}&plus;\cdots|{\text{\sffamily{\itshape{S}}}_t}=\text{\sffamily{\itshape{s}}}\right]
[P43L12+0]: https://latex.codecogs.com/gif.latex?=\mathrm{E}_{\pi'}\left[G_t|\text{\sffamily{\itshape{S}}}_t=\text{\sffamily{\itshape{s}}}\right]
[P43L13+0]: https://latex.codecogs.com/gif.latex?=v_{\pi'}\left(\text{\sffamily{\itshape{s}}}\right)

## 第49页第12行

这个函数使用theta作

### 改为

这个函数使用tolerant作

## 第52页代码清单3-10

### 代码改为

```
policy_vi, v_vi = iterate_value(env)
print('状态价值函数 =')
print(v_vi.reshape(4, 4))
print('最优策略 =')
print(np.argmax(policy_vi, axis=1).reshape(4, 4))
episode_rewards = [play_policy(env, policy_vi) for _ in range(100)]
print("价值迭代 平均奖励：{}".format(np.mean(episode_rewards)))
```

## 第54页第15行

![P54L15-0]

[P54L15-0]: https://latex.codecogs.com/gif.latex?\frac{1}{c}\sum\nolimits_{i=1}^c{g_c}

### 改为

![P54L15+0]

[P54L15+0]: https://latex.codecogs.com/gif.latex?\frac{1}{c}\sum\nolimits_{i=1}^c{g_i}

## 第57页算法4-2第1步，第58页算法4-4第1步（共2处）

初始化动作价值估计

### 改为

初始化状态价值估计

## 第60页第20~21行

证明：对于某个![P60L18+0]柔性策略，用

![P60L19-0]

改进后的策略为![P60L18+2]，则有

![P60L21-0]

[P60L19-0]: https://latex.codecogs.com/gif.latex?\pi\left(\text{\sffamily{\itshape{a}}}|\text{\sffamily{\itshape{s}}}\right)=\left\\{\begin{matrix}1-\varepsilon&plus;\frac{\varepsilon}{\left|\mathcal{A}\right|},&\text{\sffamily{\itshape{a}}}=\arg\max_{\text{\sffamily{\itshape{a'}}}}q_\pi\left(\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a'}}}\right)\\\\\frac{\varepsilon}{\left|\mathcal{A}\right|},&\text{\sffamily{\itshape{a}}}\ne\arg\max_\text{\sffamily{\itshape{a'}}}q_\pi\left(\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a'}}}\right)\end{matrix}\right.
[P60L21-0]: https://latex.codecogs.com/gif.latex?{q_\pi}\left({\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}\right)=\sum\limits_\text{\sffamily{\itshape{a}}}{\pi'\left({\text{\sffamily{\itshape{a}}}|\text{\sffamily{\itshape{s}}}}\right){q_\pi}\left({\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}\right)}=\frac{\varepsilon}{{\left|{{\mathcal{A}}\left(\text{\sffamily{\itshape{s}}}\right)}\right|}}\sum\limits_\text{\sffamily{\itshape{a}}}{{q_\pi&space;}\left({\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}\right)}&plus;\left({1-\varepsilon}\right)\mathop{\max&space;}\limits_\text{\sffamily{\itshape{a}}}{q_\pi}\left({\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}\right)

### 改为

证明：考虑在![P60L18+0]柔性策略![pi]上进行如下方式改进得到的![pi]柔性策略![P60L18+2]：

![P60L18+3]

在3.2.2节策略改进定理的证明过程中，我们已经证明，只要

![P60L20+1]

就有![P60L20+2]。接下来验证上述不等式。考虑到

![P60L21+0]

[P60L18+0]: https://latex.codecogs.com/gif.latex?\varepsilon
[P60L18+2]: https://latex.codecogs.com/gif.latex?\pi'
[P60L18+3]: https://latex.codecogs.com/gif.latex?\pi'\left(\text{\sffamily{\itshape{a}}}|\text{\sffamily{\itshape{s}}}\right)=\left\\{\begin{matrix}1-\varepsilon&plus;\frac{\varepsilon}{\left|\mathcal{A}\right|},&\text{\sffamily{\itshape{a}}}=\arg\max_{\text{\sffamily{\itshape{a'}}}}q_\pi\left(\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a'}}}\right)\\\\\frac{\varepsilon}{\left|\mathcal{A}\right|},&\text{\sffamily{\itshape{a}}}\ne\arg\max_\text{\sffamily{\itshape{a'}}}q_\pi\left(\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a'}}}\right)\end{matrix}\right.
[P60L20+1]: https://latex.codecogs.com/gif.latex?\sum\limits_\text{\sffamily{\itshape{a}}}{\pi'\left({\text{\sffamily{\itshape{a}}}|\text{\sffamily{\itshape{s}}}}\right){q_\pi}\left(&space;{\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}\right)}\ge{v_\pi}\left({{\text{\sffamily{\itshape{s}}}}}\right),\quad&space;\text{\sffamily{\itshape{s}}}\in\mathcal{S}
[P60L20+2]: https://latex.codecogs.com/gif.latex?\pi\le\pi'
[P60L21+0]: https://latex.codecogs.com/gif.latex?\sum\limits_\text{\sffamily{\itshape{a}}}{\pi'\left({\text{\sffamily{\itshape{a}}}|\text{\sffamily{\itshape{s}}}}\right){q_\pi}\left({\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}\right)}=\frac{\varepsilon}{{\left|{{\mathcal{A}}\left(\text{\sffamily{\itshape{s}}}\right)}\right|}}\sum\limits_\text{\sffamily{\itshape{a}}}{{q_\pi&space;}\left({\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}\right)}&plus;\left({1-\varepsilon}\right)\mathop{\max&space;}\limits_\text{\sffamily{\itshape{a}}}{q_\pi}\left({\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}\right)

## 第61页第4行

![P61L4-0]

[P61L4-0]: https://latex.codecogs.com/gif.latex?q_{\pi'}\left(\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}\right)=\frac{\varepsilon}{\left|\mathcal{A}\left(\text{\sffamily{\itshape{s}}}\right)\right|}\sum\limits_\text{\sffamily{\itshape{a}}}{q_\pi\left(\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}\right)}&plus;\left(1-\varepsilon\right)\mathop{\max}\limits_\text{\sffamily{\itshape{a}}}q_\pi\left(\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}\right)

## 改为

![P61L4+0]

[P61L4+0]: https://latex.codecogs.com/gif.latex?\sum\limits_{\text{\sffamily{\itshape{a}}}}{\pi'\left(\text{\sffamily{\itshape{a}}}|\text{\sffamily{\itshape{s}}}\right)q_\pi\left(\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}\right)}=\frac{\varepsilon}{\left|\mathcal{A}\left(\text{\sffamily{\itshape{s}}}\right)\right|}\sum\limits_\text{\sffamily{\itshape{a}}}{q_\pi\left(\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}\right)}&plus;\left(1-\varepsilon\right)\mathop{\max}\limits_\text{\sffamily{\itshape{a}}}q_\pi\left(\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}\right)

## 第63页第13行

回报是等概率出现的是。

### 改为

回报是等概率出现的。

## 第64页第3行

![P64L3-0]

[P64L3-0]: https://latex.codecogs.com/gif.latex?v\leftarrow&space;v&plus;\frac{1}{c}\left(g-v\right)

### 改为

![P64L3+0]

[P64L3+0]: https://latex.codecogs.com/gif.latex?v\leftarrow&space;v&plus;\frac{\rho}{c}\left(g-v\right)

## 第64页第9行

算法4-7给出了每次方法加权重要性采样

### 改为

算法4-7给出了每次访问加权重要性采样

## 第64页算法4-7第2.4.2步

![P64A7-0]

[P64A7-0]: https://latex.codecogs.com/gif.latex?w{\left[G-q\left({\text{\sffamily{\itshape{S}}}_t},{\text{\sffamily{\itshape{A}}}_t}\right)\right]^2}

### 改为

![P64A7+0]

[P64A7+0]: https://latex.codecogs.com/gif.latex?\rho{\left[G-q\left({\text{\sffamily{\itshape{S}}}_t},{\text{\sffamily{\itshape{A}}}_t}\right)\right]^2}

## 第65页算法4-8第2.2步

![P65A8-0]

[P65A8-0]: https://latex.codecogs.com/gif.latex?\text{\sffamily{\itshape{S}}}_0,\text{\sffamily{\itshape{A}}}_0,R_1,{\text{\sffamily{\itshape{S}}}_1},{\text{\sffamily{\itshape{A}}}_1},R_1,\ldots,\text{\sffamily{\itshape{S}}}_{T-1},\text{\sffamily{\itshape{A}}}_{T-1},R_T,\text{\sffamily{\itshape{S}}}_T

### 改为

![P65A8+0]

[P65A8+0]: https://latex.codecogs.com/gif.latex?\text{\sffamily{\itshape{S}}}_0,\text{\sffamily{\itshape{A}}}_0,R_1,{\text{\sffamily{\itshape{S}}}_1},{\text{\sffamily{\itshape{A}}}_1},R_2,\ldots,\text{\sffamily{\itshape{S}}}_{T-1},\text{\sffamily{\itshape{A}}}_{T-1},R_T,\text{\sffamily{\itshape{S}}}_T

## 第67页第6行

是有将1张A牌计算为11点。

### 改为

是否将1张A牌计算为11点。

## 第71页第7行

最优价值和最优价值函数

### 改为

最优策略和最优价值函数

## 第75页第8行

![P75L8-0]

[P75L8-0]: https://latex.codecogs.com/gif.latex?\rho_{t:T-1}=\prod\limits_{k=t}^{T-1}{\frac{{\pi\left({{\text{\sffamily{\itshape{A}}}_t}|{\text{\sffamily{\itshape{S}}}_t}}\right)}}{{b\left({{\text{\sffamily{\itshape{A}}}_t}|{\text{\sffamily{\itshape{S}}}_t}}\right)}}}

### 改为

![P75L8+0]

[P75L8+0]: https://latex.codecogs.com/gif.latex?\rho_{t:T-1}=\prod\limits_{\tau=t}^{T-1}{\frac{{\pi\left({{\text{\sffamily{\itshape{A}}}_\tau}|{\text{\sffamily{\itshape{S}}}_\tau}}\right)}}{{b\left({{\text{\sffamily{\itshape{A}}}_\tau}|{\text{\sffamily{\itshape{S}}}_\tau}}\right)}}}

## 第77页第2行

![P77L2-0]

[P77L2-0]: https://latex.codecogs.com/gif.latex?U_{t:t&plus;1}^{\left(q\right)}={R_{t&plus;1}}&plus;\gamma&space;q\left({{\text{\sffamily{\itshape{S}}}_{t&plus;1}},\text{\sffamily{\itshape{A}}}_{t&plus;n}}\right)

### 改为

![P77L2+0]

[P77L2+0]: https://latex.codecogs.com/gif.latex?U_{t:t&plus;1}^{\left(q\right)}={R_{t&plus;1}}&plus;\gamma&space;q\left({{\text{\sffamily{\itshape{S}}}_{t&plus;1}},\text{\sffamily{\itshape{A}}}_{t&plus;1}}\right)

## 第77页第15行

![P77L15-0]

[P77L15-0]: https://latex.codecogs.com/gif.latex?U_{t:t&plus;1}^{\left(q\right)}=\left\\{\begin{matrix}{R_{t&plus;1}&plus;\gamma{R}_{t&plus;2}&plus;\cdots&plus;\gamma^{n-1}{R}_{t&plus;n}&plus;{\gamma^n}q\left({{\text{\sffamily{\itshape{S}}}_{t&plus;1}},{\text{\sffamily{\itshape{A}}}_{t&plus;n}}}\right),}&t&plus;n<T,\\\\R_{t&plus;1}&plus;\gamma{R}_{t&plus;2}&plus;\cdots&plus;\gamma^{T-t-1}R_T,&t&plus;n\ge{T}.\end{matrix}\right.

### 改为

![P77L15+0]

[P77L15+0]: https://latex.codecogs.com/gif.latex?U_{t:t&plus;n}^{\left(q\right)}=\left\\{\begin{matrix}{R_{t&plus;1}&plus;\gamma{R}_{t&plus;2}&plus;\cdots&plus;\gamma^{n-1}{R}_{t&plus;n}&plus;{\gamma^n}q\left({{\text{\sffamily{\itshape{S}}}_{t&plus;n}},{\text{\sffamily{\itshape{A}}}_{t&plus;n}}}\right),}&t&plus;n<T,\\\\R_{t&plus;1}&plus;\gamma{R}_{t&plus;2}&plus;\cdots&plus;\gamma^{T-t-1}R_T,&t&plus;n\ge{T}.\end{matrix}\right.

## 第79页算法5-2第2.1步

2.1（初始化状态动作对）

### 改为
2.1（初始化状态）

## 第81页算法5-4输出

输出：动作价值估计

### 改为

输出：状态价值估计

## 第81页算法5-4第2.2.1步

![P81A4-0]

[P81A4-0]: https://latex.codecogs.com/gif.latex?U\leftarrow{R_{t&plus;1}}&plus;\gamma{R_{t&plus;2}}&plus;\cdots&plus;{\gamma^{n-1}}{R_{t&plus;n}}&plus;{\gamma^n}v\left({{\text{\sffamily{\itshape{S}}}_{t&plus;n}},{\gamma^n}v{\text{\sffamily{\itshape{S}}}_{t&plus;n}}}\right)

### 改为

![P81A4+0]

[P81A4+0]: https://latex.codecogs.com/gif.latex?U\leftarrow{R_{t&plus;1}}&plus;\gamma{R_{t&plus;2}}&plus;\cdots&plus;{\gamma^{n-1}}{R_{t&plus;n}}&plus;{\gamma^n}v\left({{\text{\sffamily{\itshape{S}}}_{t&plus;n}}}\right)

## 第84页算法5-8步骤2.2

前一个步骤2.2的编号应为2.1。

## 第85页第11行

![P85L11-0]

[P85L11-0]: https://latex.codecogs.com/gif.latex?=\prod\limits_{\tau=t}^{t&plus;n-1}{\frac{{\pi\left(\text{\sffamily{\itshape{A}}}_\tau|\text{\sffamily{\itshape{S}}}_\tau\right)}}{{b\left(\text{\sffamily{\itshape{A}}}_\tau|\text{\sffamily{\itshape{S}}}_\tau\right)}}}

### 改为

![P85L11+0]

[P85L11+0]: https://latex.codecogs.com/gif.latex?=\prod\limits_{\tau=t+1}^{t&plus;n-1}{\frac{{\pi\left(\text{\sffamily{\itshape{A}}}_\tau|\text{\sffamily{\itshape{S}}}_\tau\right)}}{{b\left(\text{\sffamily{\itshape{A}}}_\tau|\text{\sffamily{\itshape{S}}}_\tau\right)}}}

## 第85页算法5-10输出

若是最优策略控制则还是输出策略

### 改为

若是最优策略控制则还要输出策略

## 第87页算法5-11第2.1步

初始化状态动作对

### 改为

初始化状态

## 第87页第14行

使得从![mathsfs]<sub>状态</sub>更倾向于选择

### 改为

使得从![mathsfs]<sub>开始</sub>更倾向于选择

## 第88页算法5-12第2.1步

2.1（初始化状态动作对）

### 改为

2.1（初始化状态）

## 第88页算法5-12第2.2.4步

![P88A12-0]

[P88A12-0]: https://latex.codecogs.com/gif.latex?U\leftarrow{R}&plus;\gamma{q^{\left(1-i\right)}}\left(\text{\sffamily{\itshape{S}}}_{t&plus;1},\arg{{\max}_\text{\sffamily{\itshape{a}}}}{q^{\left(i\right)}}\left({\text{\sffamily{\itshape{S}}}_{t&plus;1}},\text{\sffamily{\itshape{a}}}\right)\right)

### 改为

![P88A12+0]

[P88A12+0]: https://latex.codecogs.com/gif.latex?U\leftarrow{R}&plus;\gamma{q^{\left(1-i\right)}}\left(\text{\sffamily{\itshape{S'}}},\arg{{\max}_\text{\sffamily{\itshape{a}}}}{q^{\left(i\right)}}\left({\text{\sffamily{\itshape{S'}}}},\text{\sffamily{\itshape{a}}}\right)\right)

## 第89页图5-3子图a和子图b（共2处）

![P89F3-0]

[P89F3-0]: https://latex.codecogs.com/gif.latex?\left({1-\lambda}\right){\lambda^{T-t-1}}

### 改为

![P89F3+0]

[P89F3+0]: https://latex.codecogs.com/gif.latex?\lambda^{T-t-1}

## 第90页第8行

时序差分目标![P90L8+0]的权重是![P90L8-0]。

[P90L8-0]: https://latex.codecogs.com/gif.latex?\left(1-\lambda\right)\lambda^n

### 改为

时序差分目标![P90L8+0]的权重是![P90L8+1]。

[P90L8+0]: https://latex.codecogs.com/gif.latex?U_{t-n:t}
[P90L8+1]: https://latex.codecogs.com/gif.latex?\left(1-\lambda\right)\lambda^{n-1}

## 第90页第13行

对的单步自益结果

### 改为

的单步自益结果

## 第90页第20行

![P90L20-0]，所以![P90L20-1]

[P90L20-0]: https://latex.codecogs.com/gif.latex?U_{\tau:t}=R_{\tau&plus;1}&plus;\cdots&plus;\gamma^{t-\tau-1}U_{t:t&plus;1}
[P90L20-1]: https://latex.codecogs.com/gif.latex?U_{t:t&plus;1}

### 改为

![P90L20+0]，所以![P90L20+1]

[P90L20+0]: https://latex.codecogs.com/gif.latex?U_{\tau:t}=R_{\tau&plus;1}&plus;\cdots&plus;\gamma^{t-\tau-1}U_{t-1:t}
[P90L20+1]: https://latex.codecogs.com/gif.latex?U_{t-1:t}

## 第91页算法5-13

### 将第1步的

初始化资格迹![P91A13-0]。

[P91A13-0]: https://latex.codecogs.com/gif.latex?e\left(\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}\right)\leftarrow{0},\text{\sffamily{\itshape{s}}}\in\mathcal{S},\text{\sffamily{\itshape{a}}}\in\mathcal{A}\left(\text{\sffamily{\itshape{s}}}\right)

### 移动到2.1步

## 第91页算法5-13第2.2.2步~2.2.5步

### 改为

2.2.2 根据输入策略![P91A13+0]或是迭代的最优价值函数![P91A13+1]确定动作![P91A13+2]；

2.2.3（更新资格迹）![P91A13+3]，![P91A13+4]；

2.2.4（计算回报的估计值）![P91A13+5]；

2.2.5（更新价值）更新![P91A13+6]以减小![P91A13+7]（如![P91A13+8]）;

[P91A13+0]: https://latex.codecogs.com/gif.latex?\pi\left(\cdot|\text{\sffamily{\itshape{S'}}}\right)
[P91A13+1]: https://latex.codecogs.com/gif.latex?q\left(\text{\sffamily{\itshape{S'}}},\cdot\right)
[P91A13+2]: https://latex.codecogs.com/gif.latex?\text{\sffamily{\itshape{A'}}}
[P91A13+3]: https://latex.codecogs.com/gif.latex?e\left(\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}\right)\leftarrow\gamma\lambda{e}\left(\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}\right),\text{\sffamily{\itshape{s}}}\in\mathcal{S},\text{\sffamily{\itshape{a}}}\in\mathcal{A}\left(\text{\sffamily{\itshape{s}}}\right)
[P91A13+4]: https://latex.codecogs.com/gif.latex?e\left(\text{\sffamily{\itshape{S}}},\text{\sffamily{\itshape{A}}}\right)\leftarrow{1}+\beta{e}\left(\text{\sffamily{\itshape{S}}},\text{\sffamily{\itshape{A}}}\right)
[P91A13+5]: https://latex.codecogs.com/gif.latex?U\leftarrow{R}&plus;\gamma{q}\left(\text{\sffamily{\itshape{S'}}},\text{\sffamily{\itshape{A'}}}\right)
[P91A13+6]: https://latex.codecogs.com/gif.latex?q\left(\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}\right)
[P91A13+7]: https://latex.codecogs.com/gif.latex?e\left(\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}\right){\left[U-q\left(\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}\right)\right]}^2,\text{\sffamily{\itshape{s}}}\in\mathcal{S},\text{\sffamily{\itshape{a}}}\in\mathcal{A}\left(\text{\sffamily{\itshape{s}}}\right)
[P91A13+8]: https://latex.codecogs.com/gif.latex?q\left(\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}\right)\leftarrow{q}\left(\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}\right)+\alpha{e}\left(\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}\right)\left[U-q\left(\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}\right)\right],\text{\sffamily{\itshape{s}}}\in\mathcal{S},\text{\sffamily{\itshape{a}}}\in\mathcal{A}\left(\text{\sffamily{\itshape{s}}}\right)

## 第92页算法5-14第1步

### 删去

初始化资格迹![P92A14-0]。

[P92A14-0]: https://latex.codecogs.com/gif.latex?c\left(\text{\sffamily{\itshape{s}}}\right)\leftarrow{0},\text{\sffamily{\itshape{s}}}\in\mathcal{S}

## 第92页算法5-14第2.1步

2.1（初始化状态动作对）选择状态![P92A14+1]。

### 改为

2.1（初始化状态和资格迹）选择状态![mathsf_S]，初始化资格迹![P92A14+0]。

[P92A14+0]: https://latex.codecogs.com/gif.latex?e\left(\text{\sffamily{\itshape{s}}}\right)\leftarrow{0},\text{\sffamily{\itshape{s}}}\in\mathcal{S}

## 第92页算法5-14第2.2.5步

### 改为

2.2.5（更新价值）更新![P92A14+1]以减小![P92A14+2]（如![P92A14+3]）。

[P92A14+1]: https://latex.codecogs.com/gif.latex?v\left(\text{\sffamily{\itshape{s}}}\right)
[P92A14+2]: https://latex.codecogs.com/gif.latex?e\left(\text{\sffamily{\itshape{s}}}\right){\left[U-v\left(\text{\sffamily{\itshape{s}}}\right)\right]}^2,\text{\sffamily{\itshape{s}}}\in\mathcal{S}
[P92A14+3]: https://latex.codecogs.com/gif.latex?v\left(\text{\sffamily{\itshape{s}}}\right)\leftarrow{q}\left(\text{\sffamily{\itshape{s}}}\right)+\alpha{e}\left(\text{\sffamily{\itshape{s}}}\right)\left[U-v\left(\text{\sffamily{\itshape{s}}}\right)\right],\text{\sffamily{\itshape{s}}}\in\mathcal{S}

## 第92页第11行、第93页第12行、第94页代码清单5-1第1行

Taxi-v2

### 改为

Taxi-v3

（共3处。Gym 0.15.2版本Taxi-v2变更地图为Taxi-v3）

## 第93行图5-5

```
+---------+
|R: | : :G|
| : : : : |
| : : : : |
| | : | : |
|Y| : |B: |
+---------+
```

### 改为

```
+---------+
|R: | : :G|
| : | : : |
| : : : : |
| | : | : |
|Y| : |B: |
+---------+
```

（Gym 0.15.2版本Taxi-v2变更地图为Taxi-v3）

## 第98页第2行

DoubleQLearnignAgent类

### 改为

DoubleQLearningAgent类

## 第99页代码清单5-12

### 改为

```
class SARSALambdaAgent(SARSAAgent):
    def __init__(self, env, lambd=0.5, beta=1.,
            gamma=0.9, learning_rate=0.1, epsilon=.01):
        super().__init__(env, gamma=gamma, learning_rate=learning_rate,
                epsilon=epsilon)
        self.lambd = lambd
        self.beta = beta
        self.e = np.zeros((env.observation_space.n, env.action_space.n))
        
    def learn(self, state, action, reward, next_state, done, next_action):
        # 更新资格迹
        self.e *= (self.lambd * self.gamma)
        self.e[state, action] = 1. + self.beta * self.e[state, action]
        
        # 更新价值
        u = reward + self.gamma * \
                self.q[next_state, next_action] * (1. - done)
        td_error = u - self.q[state, action]
        self.q += self.learning_rate * self.e * td_error
        
        # 为下一回合初始化资格迹
        if done:
            self.e *= 0.

agent = SARSALambdaAgent(env)
```

## 第100页第12行

![P100L12-0]

[P100L12-0]: https://latex.codecogs.com/gif.latex?U_t^{\left(i\right)}=R_{t&plus;1}&plus;\gamma{q}^{\left(i\right)}\left({\text{\sffamily{\itshape{S}}}_{t&plus;1},\arg\max_\text{\sffamily{\itshape{a}}}q^{\left(1-i\right)}\left(\text{\sffamily{\itshape{S}}}_{t&plus;1},\text{\sffamily{\itshape{a}}}\right)}&space;\right)

### 改为

![P100L12+0]

[P100L12+0]: https://latex.codecogs.com/gif.latex?U_t^{\left(i\right)}=R_{t&plus;1}&plus;\gamma{q}^{\left(1-i\right)}\left({\text{\sffamily{\itshape{S}}}_{t&plus;1},\arg\max_\text{\sffamily{\itshape{a}}}q^{\left(i\right)}\left(\text{\sffamily{\itshape{S}}}_{t&plus;1},\text{\sffamily{\itshape{a}}}\right)}&space;\right)

## 第100页第16行

形式为![P100L16-0]。

[P100L16-0]: https://latex.codecogs.com/gif.latex?U_t=R_{t&plus;1}&plus;q\left({\text{\sffamily{\itshape{S}}}_{t&plus;1}},{\text{\sffamily{\itshape{A}}}_{t&plus;1}}\right)

### 改为

形式为![P100L16+0]。

[P100L16+0]: https://latex.codecogs.com/gif.latex?U_t=R_{t&plus;1}&plus;\gamma{q}\left({\text{\sffamily{\itshape{S}}}_{t&plus;1}},{\text{\sffamily{\itshape{A}}}_{t&plus;1}}\right)


## 第102页第5行

回合的损失为![P102L5-0]。如果我们沿着![P102L5-0]

[P102L5-0]: https://latex.codecogs.com/gif.latex?\sum\nolimits_{t=0}^T{{\left[G_t-q\left(\text{\sffamily{\itshape{S}}}_t,\text{\sffamily{\itshape{A}}}_t;\mathbf{w}\right)\right]}^2}

### 改为

回合的损失为![P102L5+0]。如果我们沿着![P102L5+0]

[P102L5+0]: https://latex.codecogs.com/gif.latex?\sum\nolimits_{t=0}^{T-1}{{\left[G_t-q\left(\text{\sffamily{\itshape{S}}}_t,\text{\sffamily{\itshape{A}}}_t;\mathbf{w}\right)\right]}^2}

## 第103页第5行

![P103L5-0]

[P103L5-0]: https://latex.codecogs.com/gif.latex?\sum\nolimits_{t=0}^T{{\left[U_t-q\left(\text{\sffamily{\itshape{S}}}_t,\text{\sffamily{\itshape{A}}}_t;\mathbf{w}\right)\right]}^2}

### 改为

![P103L5+0]

[P103L5+0]: https://latex.codecogs.com/gif.latex?\sum\nolimits_{t=0}^{T-1}{{\left[U_t-q\left(\text{\sffamily{\itshape{S}}}_t,\text{\sffamily{\itshape{A}}}_t;\mathbf{w}\right)\right]}^2}

## 第104页算法6-3第2.2.4步

![P104A3-0]

[P104A3-0]: https://latex.codecogs.com/gif.latex?\mathbf{w}\leftarrow\mathbf{w}&plus;\alpha\left[G-q\left(\text{\sffamily{\itshape{S}}},\text{\sffamily{\itshape{A}}};\mathbf{w}\right)\right]\nabla{q}\left(\text{\sffamily{\itshape{S}}},\text{\sffamily{\itshape{A}}};\mathbf{w}\right)

### 改为

![P104A3+0]

[P104A3+0]: https://latex.codecogs.com/gif.latex?\mathbf{w}\leftarrow\mathbf{w}&plus;\alpha\left[U-q\left(\text{\sffamily{\itshape{S}}},\text{\sffamily{\itshape{A}}};\mathbf{w}\right)\right]\nabla{q}\left(\text{\sffamily{\itshape{S}}},\text{\sffamily{\itshape{A}}};\mathbf{w}\right)

## 第104页算法6-4第2.1步

2.1（初始化状态动作对）选择状态![mathsf_S]，再根据输入策略![pi]选择动作![mathsf_A]。

### 改为

2.1（初始化状态）选择状态![mathsf_S]。

## 第104页算法6-4第2.2.3步、第106页算法6-7第2.2.3步（共2处）

删去此步

## 第104页算法6-4第2.2.4步、第106页算法6-7第2.2.4步（共2处）

如果是动作价值评估

### 改为

如果是状态价值评估

## 第104页第5行

算法6-5

### 改为

算法6-3

## 第105页算法6-5

删去该算法

## 第105页第9~10行

![P105L9-0], 更新动作价值

![P105L10-0], 更新状态价值

[P105L9-0]: https://latex.codecogs.com/gif.latex?\mathbf{w}\leftarrow{\bf{w}}&plus;\alpha\left[{U-q\left({{\text{\sffamily{\itshape{S}}}_t},{\text{\sffamily{\itshape{A}}}_t}}\right)}\right]{\bf{z}}
[P105L10-0]: https://latex.codecogs.com/gif.latex?\mathbf{w}\leftarrow{\bf{w}}&plus;\alpha\left[{U-v\left({{\text{\sffamily{\itshape{S}}}_t}}\right)}\right]{\bf{z}}

### 改为

![P105L9+0], 更新动作价值

![P105L10+0], 更新状态价值

[P105L9+0]: https://latex.codecogs.com/gif.latex?\mathbf{w}\leftarrow{\bf{w}}&plus;\alpha\left[{U-q\left({{\text{\sffamily{\itshape{S}}}_t},{\text{\sffamily{\itshape{A}}}_t};\mathbf{w}}\right)}\right]{\bf{z}}
[P105L10+0]: https://latex.codecogs.com/gif.latex?\mathbf{w}\leftarrow{\bf{w}}&plus;\alpha\left[{U-v\left({{\text{\sffamily{\itshape{S}}}_t};\mathbf{w}}\right)}\right]{\bf{z}}


## 第106页算法6-7第2.1步

2.1（初始化状态动作对）选择状态![mathsf_S]，再根据输入策略![pi]选择动作![mathsf_A]。

### 改为

2.1（初始化状态和资格迹）选择状态![mathsf_S]，初始化资格迹![P106A6+0]。

[P106A6+0]: https://latex.codecogs.com/gif.latex?\mathbf{z}\leftarrow\mathbf{0}

## 第109页算法6-8输出和第1步

![P109A8-0]

[P109A8-0]: https://latex.codecogs.com/gif.latex?q\left(\text{\sffamily{\itshape{s}}}_t,\text{\sffamily{\itshape{a}}}_t;\mathbf{w}\right)

### 改为

![P109A8+0]

[P109A8+0]: https://latex.codecogs.com/gif.latex?q\left(\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}};\mathbf{w}\right)

## 第109页算法6-8第2.2步

决定确定性策略

### 改为

决定策略

## 第111页算法6-9第2.1步、第113页算法6-10第2.1步（共2处）

2.1（初始化状态动作对）

### 改为

2.1（初始化状态）

## 第112页第12行

![P112L12-0]

[P112L12-0]: https://latex.codecogs.com/gif.latex?P_i=\frac{p_i}{\sum_{k}{p_k}}

### 改为

![P112L12+0]

[P112L12+0]: https://latex.codecogs.com/gif.latex?\frac{p_i}{\sum_{k}{p_k}}

## 第112页第14行

其中![P112L14+0]是时序差分误差，

### 改为

其中![P112L14+0]是时序差分误差（定义为![P112L14+1]或![P112L14+2]），

[P112L14+0]: https://latex.codecogs.com/gif.latex?\delta_i
[P112L14+1]: https://latex.codecogs.com/gif.latex?\delta_t=U_t-q\left(\text{\sffamily{\itshape{S}}}_t,\text{\sffamily{\itshape{A}}}_t;\mathbf{w}\right)
[P112L14+2]: https://latex.codecogs.com/gif.latex?\delta_t=U_t-v\left(\text{\sffamily{\itshape{S}}}_t;\mathbf{w}\right)

## 第126页第10行

再配合其他一些容易活动的

### 改为

再配合其他一些容易获得的

## 第127页第18行

![P127L18-0]

[P127L18-0]: https://latex.codecogs.com/gif.latex?=\mathrm{E}\left[\gamma^t{q}_{\pi\left(\boldsymbol{\theta}\right)}\left(\text{\sffamily{\itshape{S}}}_t,\text{\sffamily{\itshape{A}}}_t\right)\nabla\pi\left(\text{\sffamily{\itshape{A}}}_t|\text{\sffamily{\itshape{S}}}_t;\boldsymbol{\theta}\right)\right]

### 改为

![P127L18+0]

[P127L18+0]: https://latex.codecogs.com/gif.latex?=\mathrm{E}\left[\gamma^t{q}_{\pi\left(\boldsymbol{\theta}\right)}\left(\text{\sffamily{\itshape{S}}}_t,\text{\sffamily{\itshape{A}}}_t\right)\nabla\ln\pi\left(\text{\sffamily{\itshape{A}}}_t|\text{\sffamily{\itshape{S}}}_t;\boldsymbol{\theta}\right)\right]

## 第127页第20行

![P127L20-0]

[P127L20-0]: https://latex.codecogs.com/gif.latex?\mathrm{E}\left[\sum\limits_\text{\sffamily{\itshape{a}}}{\gamma^t}q_{\pi\left(\boldsymbol{\theta}\right)}\left(\text{\sffamily{\itshape{S}}}_t,\text{\sffamily{\itshape{a}}}\right)\nabla\pi\left(\text{\sffamily{\itshape{a}}}|\text{\sffamily{\itshape{S}}}_t;\boldsymbol{\theta}\right)\right]=\mathrm{E}\left[\gamma^t{q}_{\pi\left(\boldsymbol{\theta}\right)}\left(\text{\sffamily{\itshape{S}}}_t,\text{\sffamily{\itshape{A}}}_t\right)\nabla\pi\left(\text{\sffamily{\itshape{A}}}_t|\text{\sffamily{\itshape{S}}}_t;\boldsymbol{\theta}\right)\right]=\mathrm{E}\left[\gamma^t{G_t}\nabla\pi\left(\text{\sffamily{\itshape{A}}}_t|\text{\sffamily{\itshape{S}}}_t;\boldsymbol{\theta}\right)\right]

### 改为

![P127L20+0]

[P127L20+0]: https://latex.codecogs.com/gif.latex?\mathrm{E}\left[\sum\limits_\text{\sffamily{\itshape{a}}}{\gamma^t}q_{\pi\left(\boldsymbol{\theta}\right)}\left(\text{\sffamily{\itshape{S}}}_t,\text{\sffamily{\itshape{a}}}\right)\nabla\pi\left(\text{\sffamily{\itshape{a}}}|\text{\sffamily{\itshape{S}}}_t;\boldsymbol{\theta}\right)\right]=\mathrm{E}\left[\gamma^t{q}_{\pi\left(\boldsymbol{\theta}\right)}\left(\text{\sffamily{\itshape{S}}}_t,\text{\sffamily{\itshape{A}}}_t\right)\nabla\ln\pi\left(\text{\sffamily{\itshape{A}}}_t|\text{\sffamily{\itshape{S}}}_t;\boldsymbol{\theta}\right)\right]=\mathrm{E}\left[\gamma^t{G_t}\nabla\ln\pi\left(\text{\sffamily{\itshape{A}}}_t|\text{\sffamily{\itshape{S}}}_t;\boldsymbol{\theta}\right)\right]


## 第128页算法7-1输入和第130页算法7-2输入（共2处）

输入：环境（无数学描述）、策略![pi]。

### 改为

输入：环境（无数学描述）。

## 第128页算法7-1第2步和第130页算法7-2第2步（共2处）

2.（时序差分更新）

### 改为

2.（回合更新）


## 第129页第10~11行

![P129L10-0]

![P129L11-0]

[P129L10-0]: https://latex.codecogs.com/gif.latex?=\sum\limits_\text{\sffamily{\itshape{a}}}{\gamma^t\left(G_t-B\left(\text{\sffamily{\itshape{S}}}_t\right)\right)\nabla\pi\left(\text{\sffamily{\itshape{A}}}_t|\text{\sffamily{\itshape{S}}}_t;\boldsymbol{\theta}\right)}
[P129L11-0]: https://latex.codecogs.com/gif.latex?=\sum\limits_\text{\sffamily{\itshape{a}}}{\gamma^tG_t\nabla\pi\left(\text{\sffamily{\itshape{A}}}_t|\text{\sffamily{\itshape{S}}}_t;\boldsymbol{\theta}\right)}

### 改为

![P129L10+0]

![P129L11+0]

[P129L10+0]: https://latex.codecogs.com/gif.latex?=\sum\limits_\text{\sffamily{\itshape{a}}}{\gamma^t\left(G_t-B\left(\text{\sffamily{\itshape{S}}}_t\right)\right)\nabla\pi\left(\text{\sffamily{\itshape{a}}}|\text{\sffamily{\itshape{S}}}_t;\boldsymbol{\theta}\right)}
[P129L11+0]: https://latex.codecogs.com/gif.latex?=\sum\limits_\text{\sffamily{\itshape{a}}}{\gamma^tG_t\nabla\pi\left(\text{\sffamily{\itshape{a}}}|\text{\sffamily{\itshape{S}}}_t;\boldsymbol{\theta}\right)}

## 第129页第24行

值函数的估计是可以得到的。

### 改为

值函数的估计。

## 第130页算法7-2第2.3.3步

更新![mathbftheta]以减小![P130A2-0]

[P130A2-0]: https://latex.codecogs.com/gif.latex?-\gamma^t\left[G-v\left(\text{\sffamily{\itshape{S}}}_t;\mathbf{w}\right)\right]\nabla\ln\pi\left({\text{\sffamily{\itshape{A}}}_t}|{\text{\sffamily{\itshape{S}}}_t};\boldsymbol{\theta}\right)$

## 改为

更新![mathbftheta]以减小![P130A2+0]

[P130A2+0]: https://latex.codecogs.com/gif.latex?-\gamma^t\left[G-v\left(\text{\sffamily{\itshape{S}}}_t;\mathbf{w}\right)\right]\ln\pi\left({\text{\sffamily{\itshape{A}}}_t}|{\text{\sffamily{\itshape{S}}}_t};\boldsymbol{\theta}\right)$

## 第130页第4行

![P130L4-0]

[P130L4-0]: https://latex.codecogs.com/gif.latex?\mathrm{E}\left[-2\gamma^t\left(G_t-B\left(\text{\sffamily{\itshape{S}}}_t\right)\right){\left[&space;{\nabla\ln\pi\left(\text{\sffamily{\itshape{A}}}_t|\text{\sffamily{\itshape{S}}}_t;\boldsymbol{\theta}\right)}&space;\right]}^2\right]

### 改为

![P130L4+0]

[P130L4+0]: https://latex.codecogs.com/gif.latex?\mathrm{E}\left[-2\gamma^{2t}\left(G_t-B\left(\text{\sffamily{\itshape{S}}}_t\right)\right){\left[&space;{\nabla\ln\pi\left(\text{\sffamily{\itshape{A}}}_t|\text{\sffamily{\itshape{S}}}_t;\boldsymbol{\theta}\right)}&space;\right]}^2\right]

## 第130页第11行

不过，由于梯度![P130L11-0]并不会预先知道，所以实际应用时

[P130L11-0]: https://latex.codecogs.com/gif.latex?\nabla\ln\pi\left(\text{\sffamily{\itshape{A}}}_t|\text{\sffamily{\itshape{S}}}_t;\boldsymbol{\theta}\right)

### 改为

但是，在实际应用中，无法事先知道这个值，所以

## 第139页第17行

减了基线![P139L17-0]

### 改为

减去基线![P139L17+0]

[P139L17-0]: https://latex.codecogs.com/gif.latex?b\left(\text{\sffamily{\itshape{s}}}\right)=v_\pi\left(\text{\sffamily{\itshape{s}}}\right)
[P139L17+0]: https://latex.codecogs.com/gif.latex?B\left(\text{\sffamily{\itshape{s}}}\right)=v_\pi\left(\text{\sffamily{\itshape{s}}}\right)

## 第139页第18行

加上基线![P139L17-0]

### 改为

减去基线![P139L17+0]

## 第139页第13行和第18行（2处）

![P139L13-0]

[P139L13-0]: https://latex.codecogs.com/gif.latex?R_t&plus;\gamma{v_\pi}\left(\text{\sffamily{\itshape{S}}}_{t&plus;1}\right)

### 改为

![P139L13+0]

[P139L13+0]: https://latex.codecogs.com/gif.latex?R_{t&plus;1}&plus;\gamma{v_\pi}\left(\text{\sffamily{\itshape{S}}}_{t&plus;1}\right)

## 第140页第4行

![P140L4-0]

[P140L4-0]: https://latex.codecogs.com/gif.latex?R_{t}&plus;v_\pi\left(\text{\sffamily{\itshape{S}}}_{t&plus;1};\mathbf{w}\right)

### 改为

![P140L4+0]

[P140L4+0]: https://latex.codecogs.com/gif.latex?R_{t&plus;1}&plus;\gamma{v_\pi}\left(\text{\sffamily{\itshape{S}}}_{t&plus;1};\mathbf{w}\right)

## 第140页算法8-1第2.2步

2.2（决定初始动作）用![P140A1+1]得到动作![mathsf_A]；

### 改为

2.2（决定初始状态动作对）选择状态![mathsf_S]，用![P140A1+1]得到动作![mathsf_A]；

[P140A1+1]: https://latex.codecogs.com/gif.latex?\pi\left(\cdot|\text{\sffamily{\itshape{S}}};\boldsymbol{\theta}\right)

## 第140页算法8-1第2.3.1步

得到采样![R]和

### 改为

得到奖励![R]和

## 第141页第4行和第5行

![P141L4-0]

[P141L4-0]: https://latex.codecogs.com/gif.latex?R_t&plus;\gamma{v_\pi}\left(\text{\sffamily{\itshape{S}}}_{t&plus;1};\mathbf{w}\right)

### 改为

![P140L4+0]

## 第141页算法8-2的第2.2步至第2.3.3步，第143页算法8-4的第2.2步至第2.3.3步

2.2（决定初始动作）用![P140A1+1]得到动作![mathsf_A]；

2.3 如果回合未结束，执行以下操作：

2.3.1（采样）根据状态![mathsf_S]和动作![mathsf_A]得到采样![P141A2+0]和下一状态![P141A2+1]；

2.3.2（执行）用![P141A2-0]得到动作![P141A2-1]

2.3.3（估计回报）![P141A2-2]

[P141A2-0]: https://latex.codecogs.com/gif.latex?\pi\left(\cdot|\text{\sffamily{\itshape{S'}}};\boldsymbol{\theta}\right)
[P141A2-1]: https://latex.codecogs.com/gif.latex?\text{\sffamily{\itshape{A'}}}
[P141A2-2]: https://latex.codecogs.com/gif.latex?U\leftarrow{R}&plus;\gamma{q}\left(\text{\sffamily{\itshape{S'}}},\text{\sffamily{\itshape{A'}}};\mathbf{w}\right)

### 改为

2.2（决定初始状态）选择状态![mathsf_S]；

2.3 如果回合未结束，执行以下操作：

2.3.1（采样）用![P140A1+1]得到动作![mathsf_A]；

2.3.2（执行）执行动作![mathsf_A]，得到奖励![P141A2+0]和观测![P141A2+1]；

2.3.3（估计回报）![P141A2+2]

[P141A2+0]: https://latex.codecogs.com/gif.latex?R
[P141A2+1]: https://latex.codecogs.com/gif.latex?\text{\sffamily{\itshape{S'}}}
[P141A2+2]: https://latex.codecogs.com/gif.latex?U\leftarrow{R}&plus;\gamma{v}\left(\text{\sffamily{\itshape{S'}}};\mathbf{w}\right)

## 第141页算法8-2的第2.3.7步，第143页算法8-4的第2.3.9步

![P141A2+3]，![P141A2-3]

[P141A2-3]: https://latex.codecogs.com/gif.latex?\text{\sffamily{\itshape{A}}}\leftarrow\text{\sffamily{\itshape{A'}}}

### 改为

![P141A2+3]

[P141A2+3]: https://latex.codecogs.com/gif.latex?\text{\sffamily{\itshape{S}}}\leftarrow\text{\sffamily{\itshape{S'}}}

## 第143页算法8-4

### 将第1步的

初始化资格迹![P143A4+0]，![P143A4+1]。

[P143A4+0]: https://latex.codecogs.com/gif.latex?\mathbf{z}^{\left({\boldsymbol{\theta}}\right)}\leftarrow\mathbf{0}
[P143A4+1]: https://latex.codecogs.com/gif.latex?\mathbf{z}^{\left(\mathbf{w}\right)}\leftarrow\mathbf{0}

### 移动到第2.1步

## 第143页算法8-4第2.2步

2.2（决定初始动作）用![P140A1+1]得到动作![mathsf_A]；

### 改为

2.2（决定初始状态）选择状态![mathsf_S]；

## 第145页算法8-5第2.4步

最小化![P145A5-0]

[P145A5-0]: https://latex.codecogs.com/gif.latex?\left[G_t-v\left(\text{\sffamily{\itshape{S}}}_t,\text{\sffamily{\itshape{A}}}_t;\mathbf{w}\right)\right]^2

### 改为

最小化![P145A5+0]

[P145A5+0]: https://latex.codecogs.com/gif.latex?\left[G_t-v\left(\text{\sffamily{\itshape{S}}}_t;\mathbf{w}\right)\right]^2

## 第148页第7行

minimize

### 改为

maximize

## 第149页第7行

如果它们满足![P149L7-0]

[P149L7-0]: https://latex.codecogs.com/gif.latex?\mathbf{p}_i\mathbf{F}\mathbf{p}_j=\mathbf{0}

### 改为

如果它们满足![P149L7+0]

[P149L7+0]: https://latex.codecogs.com/gif.latex?\mathbf{p}_i^\text{T}\mathbf{F}\mathbf{p}_j=0

## 第151页第6行

minimize

### 改为

maximize

## 第154页算法8-10第2.2步

2.2（决定初始动作）用![P154A1+1]得到动作![mathsf_A]；

### 改为

2.2（决定初始状态动作对）选择状态![mathsf_S]，用![P154A1+1]得到动作![mathsf_A]；

[P154A1+1]: https://latex.codecogs.com/gif.latex?b\left(\cdot|\text{\sffamily{\itshape{S}}}\right)

## 第154页算法8-10第2.3.2步

得到动作![P154A10-0]

[P154A10-0]: https://latex.codecogs.com/gif.latex?A'

### 改为

得到动作![P154A10+0]

[P154A10+0]: https://latex.codecogs.com/gif.latex?\text{\sffamily{\itshape{A'}}}

## 第156页第14~16行

将前式代入后式可得![P158L14-0]。由于Lagrange乘子应当大等于0，所以Lagrange乘子应

为![P158L15-0]，优化问题的最优解为

![P158L16-0]

[P158L14-0]: https://latex.codecogs.com/gif.latex?{\lambda_t}=\frac{{{\bf{k}}_t^{\textrm{T}}{{\bf{g}}}-\delta}}{{{\bf{k}}_t^{\textrm{T}}{{\bf{k}}_t}}}
[P158L15-0]: https://latex.codecogs.com/gif.latex?\max\left\\{\frac{{{\bf{k}}_t^{\textrm{T}}{{\bf{g}}}-\delta}}{{{\bf{k}}_t^{\textrm{T}}{{\bf{k}}_t}}},0\right\\}
[P158L16-0]: https://latex.codecogs.com/gif.latex?{{\bf{z}}_t}={{\bf{g}}_t}-\max\left\\{{\frac{{{\bf{k}}_t^{\textrm{T}}{{\bf{g}}}-\delta}}{{{\bf{k}}_t^{\textrm{T}}{{\bf{k}}_t}}},0}\right\\}{{\bf{k}}_t}

### 改为

将前式代入后式可得![P158L14+0]。由于Lagrange乘子应当大等于0，所以Lagrange乘子应

为![P158L15+0]，优化问题的最优解为

![P158L16+0]

[P158L14+0]: https://latex.codecogs.com/gif.latex?{\lambda_t}=\frac{{{\bf{k}}_t^{\mathop{\rm&space;T}\nolimits}{{\bf{g}}_t}-\delta}}{{{\bf{k}}_t^{\mathop{\rm&space;T}\nolimits}&space;{{\bf{k}}_t}}}
[P158L15+0]: https://latex.codecogs.com/gif.latex?\max\left\\{\frac{{{\bf{k}}_t^{\textrm{T}}{{\bf{g}}_t}-\delta}}{{{\bf{k}}_t^{\textrm{T}}{{\bf{k}}_t}}},0\right\\}
[P158L16+0]: https://latex.codecogs.com/gif.latex?{{\bf{z}}_t}={{\bf{g}}_t}-\max\left\\{{\frac{{{\bf{k}}_t^{\mathop{\rm&space;T}\nolimits}{{\bf{g}}_t}-\delta}}{{{\bf{k}}_t^{\textrm{T}}{{\bf{k}}_t}}},0}\right\\}{{\bf{k}}_t}

## 第157页算法8-11第3.2.3步

![P157A11-0]，![P157A11-1]

[P157A11-0]: https://latex.codecogs.com/gif.latex?{\bf{k}}={\nabla_{\boldsymbol{\theta}}}{d_{\textrm{KL}}}\left({\pi\left({\cdot|{\text{\sffamily{\itshape{S}}}_t};{{\boldsymbol{\theta}}^{\mathrm{EMA}}}}\right)||\pi\left({\cdot|{\text{\sffamily{\itshape{S}}}_t};{\boldsymbol{\theta}}}\right)}\right)
[P157A11-1]: https://latex.codecogs.com/gif.latex?{{\bf{z}}_t}={{\bf{g}}_t}-\max\left\\{{\frac{{{\bf{k}}_t^{\rm{T}}{\bf{g}}-\delta}}{{{\bf{k}}_t^{\rm{T}}{{\bf{k}}_t}}},0}\right\\}{{\bf{k}}_t}

### 改为

![P157A11+0]，![P157A11+1]

[P157A11+0]: https://latex.codecogs.com/gif.latex?{\bf{k}}\leftarrow{\nabla_{\boldsymbol{\theta}}}{d_{{\textrm{KL}}}}\left({\pi\left({\cdot|{\text{\sffamily{\itshape{S}}}_t};{{\boldsymbol{\theta}}^{{\mathrm{EMA}}}}}\right)||\pi\left({\cdot|{\text{\sffamily{\itshape{S}}}_t};{\boldsymbol{\theta}}'}\right)}\right)
[P157A11+1]: https://latex.codecogs.com/gif.latex?\mathbf{z}\leftarrow\mathbf{g}-\max\left\\{\frac{\bf{k}^\textrm{T}\bf{g}-\delta}{\mathbf{k}^\textrm{T}\mathbf{k}},0\right\\}\mathbf{k}

## 第157页算法8-11
将第3.3步重新编号为第3.2.4步。

## 第158页第19行，第159页第1~2行

![P158L19-0]

[P158L19-0]: https://latex.codecogs.com/gif.latex?\text{\sffamily{\itshape{A}}}_t=a

### 改为

![P158L19+0]

[P158L19+0]: https://latex.codecogs.com/gif.latex?\text{\sffamily{\itshape{A}}}_t=\text{\sffamily{\itshape{a}}}

## 第159页第8行

和最优动作价值函数。

### 改为

和最优状态价值函数。

## 第159页第27行

其中目标![P1259L27-0]；

[P1259L27-0]: https://latex.codecogs.com/gif.latex?U^{\left(q\right)}_t=R_{t&plus;1}&plus;\gamma{v}\left({\text{\sffamily{\itshape{S}}};\mathbf{w}^\left(v\right)}_\textrm{target}\right)

### 改为

其中目标![P1259L27+0]；

[P1259L27+0]: https://latex.codecogs.com/gif.latex?U^{\left(q\right)}_t=R_{t&plus;1}&plus;\gamma{v}\left({\text{\sffamily{\itshape{S'}}};\mathbf{w}^\left(v\right)}_\textrm{target}\right)

## 第160页算法8-12第2.2.2步

对应的回报![P1259L27-0]

### 改为

对应的回报![P1259L27+0]

## 第162页第7行

![P162L7-0]

[P162L7-0]: https://latex.codecogs.com/gif.latex?D''=\frac{1}{2}\cos\Theta''&plus;\frac{5}{4}

### 改为

![P162L7+0]

[P162L7+0]: https://latex.codecogs.com/gif.latex?D''_t=\frac{1}{2}\cos\Theta''_t&plus;\frac{5}{4}

## 第162页第11~12行

使得角速度有界![P162L11-0]，![P162L11-1]。

[P162L11-0]: https://latex.codecogs.com/gif.latex?\dot\Theta_1\in\left[{-4\pi,4\pi}\right]
[P162L11-1]: https://latex.codecogs.com/gif.latex?\dot\Theta_2\in\left[{-9\pi,9\pi}\right]

### 改为

使得角速度有界![P162L11+0]，![P162L11+1]。

[P162L11+0]: https://latex.codecogs.com/gif.latex?\dot\Theta'_t\in\left[{-4\pi,4\pi}\right]
[P162L11+1]: https://latex.codecogs.com/gif.latex?\dot\Theta''_t\in\left[{-9\pi,9\pi}\right]

## 第162页第17行

单5-7中的`qlearning()`函数

### 改为

单5-7中的`play_sarsa()`函数

## 第163页代码清单8-1

其中的`learn()`函数代码改为

```
def learn(self, observation, action, reward, next_observation, done,
        next_action=None):
    # 训练执行者网络
    x = observation[np.newaxis]
    u = self.critic_net.predict(x)
    q = u[0, action]
    x_tensor = tf.convert_to_tensor(x, dtype=tf.float32)
    with tf.GradientTape() as tape:
        pi_tensor = self.actor_net(x_tensor)[0, action]
        logpi_tensor = tf.math.log(tf.clip_by_value(pi_tensor,
                1e-6, 1.))
        loss_tensor = -self.discount * q * logpi_tensor
    grad_tensors = tape.gradient(loss_tensor, self.actor_net.variables)
    self.actor_net.optimizer.apply_gradients(zip(
            grad_tensors, self.actor_net.variables))
    
    # 训练评论者网络
    u[0, action] = reward
    if not done:
        q = self.critic_net.predict(
                next_observation[np.newaxis])[0, next_action]
        u[0, action] += self.gamma * q
    self.critic_net.fit(x, u, verbose=0)
    
    if done:
        self.discount = 1.
    else:
        self.discount *= self.gamma
```

## 第164页第1行

中的`qlearning()`函数

### 改为

中的`play_qlearning()`函数

## 第164页代码清单8-2

其中的`learn()`函数代码改为

```
def learn(self, observation, action, reward, next_observation, done):
    x = observation[np.newaxis] # 特征
    u = reward + (1. - done) * self.gamma * self.critic_net.predict(
            next_observation[np.newaxis]) # 评论者目标
    td_error = u - self.critic_net.predict(x)
    
    # 训练执行者网络
    x_tensor = tf.convert_to_tensor(observation[np.newaxis],
            dtype=tf.float32)
    with tf.GradientTape() as tape:
        pi_tensor = self.actor_net(x_tensor)[0, action]
        logpi_tensor = tf.math.log(tf.clip_by_value(pi_tensor, 1e-6, 1.))
        loss_tensor = -self.discount * td_error * logpi_tensor
    grad_tensors = tape.gradient(loss_tensor, self.actor_net.variables)
    self.actor_net.optimizer.apply_gradients(zip(
            grad_tensors, self.actor_net.variables)) # 更新执行者网络
    
    # 训练评论者网络
    self.critic_net.fit(x, u, verbose=0) # 更新评论者网络
    
    if done:
        self.discount = 1. # 为下一回合初始化累计折扣
    else:
        self.discount *= self.gamma # 进一步累计折扣
```

## 第168页第3行

的`qlearning()`函数联合起来

### 改为

的`play_qlearning()`函数联合起来

## 第172页第17行

![P172L17-0]

[P172L17-0]: https://latex.codecogs.com/gif.latex?{q_{\pi\left(\boldsymbol{\theta}\right)}}\left(\text{\sffamily{\itshape{s,}}}\pi\left(\text{\sffamily{\itshape{s}}};{\boldsymbol{\theta}}\right)\right)=r\left(\text{\sffamily{\itshape{s}}},\pi\left(\text{\sffamily{\itshape{s}}};\boldsymbol{\theta}\right)\right)&plus;\gamma\sum\limits_{s'}{p\left({\text{\sffamily{\itshape{s'}}}|\text{\sffamily{\itshape{s}}},\pi\left(\boldsymbol{\theta}\right)}\right){v_{\pi\left(\boldsymbol{\theta}\right)}}\left(\text{\sffamily{\itshape{s'}}}\right)},\quad\text{\sffamily{\itshape{s}}}\in\mathcal{S}

### 改为

![P172L17+0]

[P172L17+0]: https://latex.codecogs.com/gif.latex?{q_{\pi\left(\boldsymbol{\theta}\right)}}\left(\text{\sffamily{\itshape{s}}},\pi\left(\text{\sffamily{\itshape{s}}};{\boldsymbol{\theta}}\right)\right)=r\left(\text{\sffamily{\itshape{s}}},\pi\left(\text{\sffamily{\itshape{s}}};\boldsymbol{\theta}\right)\right)&plus;\gamma\sum\limits_{\text{\sffamily{\itshape{s'}}}}{p\left(\text{\sffamily{\itshape{s'}}}|\text{\sffamily{\itshape{s}}},\pi\left(\text{\sffamily{\itshape{s}}};\boldsymbol{\theta}\right)\right){v_{\pi\left(\boldsymbol{\theta}\right)}}\left(\text{\sffamily{\itshape{s'}}}\right)},\quad\text{\sffamily{\itshape{s}}}\in\mathcal{S}

## 第173页第2~4行、第6行、第9行（共5处）

![P173L2-0]

[P173L2-0]: https://latex.codecogs.com/gif.latex?\sum\limits_{\text{\sffamily{\itshape{s'}}}}{p\left(\text{\sffamily{\itshape{s'}}}|\text{\sffamily{\itshape{s}}};\pi\left(\boldsymbol{\theta}\right)\right)\nabla{v_{\pi\left(\boldsymbol{\theta}\right)}}\left(\text{\sffamily{\itshape{s'}}}\right)}

改为

![P173L2+0]

[P173L2+0]: https://latex.codecogs.com/gif.latex?\sum\limits_{\text{\sffamily{\itshape{s'}}}}{p\left(\text{\sffamily{\itshape{s'}}}|\text{\sffamily{\itshape{s}}},\pi\left(\text{\sffamily{\itshape{s}}};\boldsymbol{\theta}\right)\right)\nabla{v_{\pi\left(\boldsymbol{\theta}\right)}}\left(\text{\sffamily{\itshape{s'}}}\right)}

## 第175页算法9-1第2.2步

2.2（决定初始动作）

### 改为

2.2（初始化状态动作对）选择状态![mathsf_S]，


## 第176页第8行

方差为![P176L8-0]，

[P176L8-0]: https://latex.codecogs.com/gif.latex?\frac{\sigma^2}{2\theta}\left(1-e^{-2\theta}\right)

### 改为

方差为![P176L8+0]，

[P176L8+0]: https://latex.codecogs.com/gif.latex?\frac{\sigma^2}{2\theta}\left(1-e^{-2\theta{t}}\right)

## 第177页算法9-2第2.1步和2.2步之间

### 增加一步（新2.2步）

2.2（初始化状态）选择状态![mathsf_S]；

## 第178页算法9-3第2.2.2步

![P178A3-0]

[P178A3-0]: https://latex.codecogs.com/gif.latex?U\leftarrow{R}&plus;\gamma{q}\left(\text{\sffamily{\itshape{S'}}},\pi\left(\text{\sffamily{\itshape{S'}}};\boldsymbol{\theta}\right)\right)

### 改为

![P178A3+0]

[P178A3+0]: https://latex.codecogs.com/gif.latex?U\leftarrow{R}&plus;\gamma{q}\left(\text{\sffamily{\itshape{S'}}},\pi\left(\text{\sffamily{\itshape{S'}}};\boldsymbol{\theta}_\text{target}\right);\mathbf{w}_\text{target}\right)

## 第179页算法9-4第2.2.3步

![P179A4-0]

[P179A4-0]: https://latex.codecogs.com/gif.latex?U=R&plus;\gamma\min_{i=0,1}q\left(\text{\sffamily{\itshape{S'}}},\pi\left(\text{\sffamily{\itshape{S'}}};\boldsymbol{\theta}_\text{target}\right);\mathbf{w}^{\left(i\right)}\right)

### 改为

![P179A4+0]

[P179A4+0]: https://latex.codecogs.com/gif.latex?U\leftarrow{R}&plus;\gamma\min_{i=0,1}q\left(\text{\sffamily{\itshape{S'}}},\text{\sffamily{\itshape{A'}}};\mathbf{w}^{\left(i\right)}_\text{target}\right)

## 第180页第8行

下一观测![P180L8-0]。

[P180L8-0]: https://latex.codecogs.com/gif.latex?\left({\cos{\Theta_{t&plus;1}},\sin{\Theta_{t&plus;1}},\dot\Theta}\right)

### 改为

下一观测![P180L8+0]。

[P180L8+0]: https://latex.codecogs.com/gif.latex?\left({\cos{\Theta_{t&plus;1}},\sin{\Theta_{t&plus;1}},\dot\Theta_{t&plus;1}}\right)


## 第180页表9-1最右边一列

| 倒立摆（Pendulum-v0）|
|----------|
| ![P180T1-1] |
| ![P180T1-2] |
| ![P180T1+3] |
| ![P180T1+4] |

[P180T1-1]: https://latex.codecogs.com/gif.latex?\[-\pi,\pi\)\times\left[-4\pi,4\pi\right]\times\left[-9\pi,9\pi\right]
[P180T1-2]: https://latex.codecogs.com/gif.latex?{\left[-1,1\right]}^2\times\left[-4\pi,4\pi\right]\times\left[-9\pi,9\pi\right]

### 改为

| 倒立摆（Pendulum-v0）|
|----------|
| ![P180T1+1] |
| ![P180T1+2] |
| ![P180T1+3] |
| ![P180T1+4] |

[P180T1+1]: https://latex.codecogs.com/gif.latex?\[-\pi,\pi\)\times\left[-8,8\right]
[P180T1+2]: https://latex.codecogs.com/gif.latex?\left[-1,1\right]}^2\times\left[-8,8\right]
[P180T1+3]: https://latex.codecogs.com/gif.latex?\left[-2,2\right]
[P180T1+4]: https://latex.codecogs.com/gif.latex?\left[-\pi^2-6.404,0\right]

## 第180页第18-19行

![P180L18-0]在![P180L18+1]的主值区间

![P180L19-0]

[P180L18-0]: https://latex.codecogs.com/gif.latex?\Theta_{t&plus;1}\leftarrow{\Theta_t}&plus;0.05\left({{{\dot\Theta}}-0.75\sin{\Theta}-0.15{\text{\sffamily{\itshape{A}}}_t}}\right)
[P180L19-0]: https://latex.codecogs.com/gif.latex?\dot\Theta_{t&plus;1}\leftarrow\text{clip}\left({{{\dot\Theta_t}}-0.75\sin{\Theta_t}-0.15{\text{\sffamily{\itshape{A}}}_t}},-8,&plus;8\right)

### 改为

![P180L18+0]在![P180L18+1]的主值区间

![P180L19+0]

[P180L18+0]: https://latex.codecogs.com/gif.latex?{\Theta_{t&plus;1}}\leftarrow{\Theta_t}&plus;0.05\left({{{\dot\Theta}_t}&plus;0.75\sin{\Theta_t}&plus;0.15{\text{\sffamily{\itshape{A}}}_t}}\right)
[P180L18+1]: https://latex.codecogs.com/gif.latex?\[-\pi,&plus;\pi\)
[P180L19+0]: https://latex.codecogs.com/gif.latex?\dot\Theta_{t&plus;1}\leftarrow\text{clip}\left({{{\dot\Theta_t}}&plus;0.75\sin{\Theta_t}&plus;0.15{\text{\sffamily{\itshape{A}}}_t}},-8,&plus;8\right)

## 第181页第1行

值![P181L1-0]和

[P181L1-0]: https://latex.codecogs.com/gif.latex?\left|\dot{\Theta}\right|

### 改为

[P181L1+0]: https://latex.codecogs.com/gif.latex?\left|\dot{\Theta}_t\right|

值![P181L1+0]和

## 第189页

`gym[atari]`已官方支持Windows。在Windows、macOS、Linux系统下均只需用下列命令就可以完成`gym[atari]`的安装：

```
pip install --upgrade gym[atari]
```

## 第204页第5~6行

极大极小算法（monimax）

### 改为

极大极小算法（minimax）