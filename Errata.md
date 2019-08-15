# 《强化学习：原理与Python实现》勘误

### 行数计算方法

本勘误文档中，行数计算“第![i]行”（![i]=0,1,2,...）是从0开始计数的。标题、公式、内联代码记入行数，图、表、代码清单及它们的题注不计入行数。

[i]: https://latex.codecogs.com/gif.latex?i

## 第5页第19行

记为![P5L19-0]

[P5L19-0]: https://latex.codecogs.com/gif.latex?\text{\sffamily{\itshape{R}}}

### 改为

记为![P5L19+0]

[P5L19+0]: https://latex.codecogs.com/gif.latex?R

## 第11页第17行

动作空间是Dicrete(3)

### 改为

动作空间是Discrete(3)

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
ystem = sympy.Matrix((
        (1, 0, x-1, -x, 0, 0, 0),
        (0, 1, 0, 0, -y, y-1, 0),
        (-gamma, 0, 1, 0, 0, 0, -2),
        ((alpha-1)*gamma, -alpha*gamma, 0, 1, 0, 0, 4*alpha-3),
        (-beta*gamma, (beta-1)*gamma, 0, 0, 1, 0, -4*beta+2),
        (0, -gamma, 0, 0, 0, 1, 1) ))
sympy.solve_linear_system(system,
        v_hungry, v_full,
        q_hungry_eat, q_hungry_none, q_full_eat, q_full_none)
```

## 第24页第11行

![P24L11-0]

[P24L11-0]: https://latex.codecogs.com/gif.latex?\Delta=\alpha\gamma^2x-\alpha\gamma&space;x&plus;\alpha\gamma&space;x&plus;\beta\gamma^2y-\beta\gamma&space;y-\gamma^2&plus;2\gamma-1

### 改为

![P24L11+0]

[P24L11+0]: https://latex.codecogs.com/gif.latex?\Delta=\left(1-\gamma\right)\left(1-\left(1-\alpha&space;x-\beta&space;y\right)\gamma\right)

## 第25页第2行

如果对于任意![P25L2+0]，都![P25L2+1]，则称

### 改为

如果对于任意![P25L2+0]都满足![P25L2+1]，则称

[P25L2+0]: https://latex.codecogs.com/gif.latex?\text{\sffamily{\itshape{s}}}\in\mathcal{S}
[P25L2+1]: https://latex.codecogs.com/gif.latex?{v_{\pi}}\left(\text{\sffamily{\itshape{s}}}\right)\le{v_*}\left(\text{\sffamily{\itshape{s}}}\right)

## 第27页第0~5行

所有的下标![pi]改为下标![asterisk]（共16处）。

[pi]: https://latex.codecogs.com/gif.latex?\pi

[asterisk]: https://latex.codecogs.com/gif.latex?*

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
xy_tuples = ((0, 1), (0, 0), (1, 1), (1, 0))
for x, y in xy_tuples:
    system = sympy.Matrix((
            (1, 0, x-1, -x, 0, 0, 0),
            (0, 1, 0, 0, -y, y-1, 0),
            (-gamma, 0, 1, 0, 0, 0, -2),
            ((alpha-1)*gamma, -alpha*gamma, 0, 1, 0, 0, 4*alpha-3),
            (-beta*gamma, (beta-1)*gamma, 0, 0, 1, 0, -4*beta+2),
            (0, -gamma, 0, 0, 0, 1, 1) ))
    result = sympy.solve_linear_system(system,
            v_hungry, v_full,
            q_hungry_eat, q_hungry_none, q_full_eat, q_full_none, simplification=True)
    msgx = 'v(饿) = q(饿,{}吃)'.format('' if x else '不')
    msgy = 'v(饱) = q(饱,{}吃)'.format('不' if y else '')
    print('==== {}, {} ==== x = {}, y = {} ===='.format(msgx, msgy, x, y))
    display(result)
    print('q(饿,不吃) - q(饿,吃) =')
    display(sympy.simplify(result[q_hungry_none] - result[q_hungry_eat]))
    print('q(饱,不吃) - q(饱,吃) =')
    display(sympy.simplify(result[q_full_none] - result[q_full_eat]))
```

## 第28~29页

4种情况求解数值错误，以Jupyter Notebook里记载为准

## 第29页第13行

![P29L13-0]

[P29L13-0]: https://latex.codecogs.com/gif.latex?v\left(&space;\text{\sffamily{\itshape{s}}}&space;\right)&space;\ge&space;r\left(&space;{\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}&space;\right)&space;&plus;&space;\gamma&space;\sum\limits_{\text{\sffamily{\itshape{s}}}'}&space;{p\left(&space;{\text{\sffamily{\itshape{s}}}'|\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}&space;\right){v_*}\left(&space;{\text{\sffamily{\itshape{s}}}'}&space;\right)}&space;,\quad&space;\text{\sffamily{\itshape{s}}}&space;\in&space;{\cal&space;S}

### 改为

![P29L13+0]

[P29L13+0]: https://latex.codecogs.com/gif.latex?v\left(&space;\text{\sffamily{\itshape{s}}}&space;\right)&space;\ge&space;r\left(&space;{\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}&space;\right)&space;&plus;&space;\gamma&space;\sum\limits_{\text{\sffamily{\itshape{s}}}'}&space;{p\left(&space;{\text{\sffamily{\itshape{s}}}'|\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}&space;\right){v}\left(&space;{\text{\sffamily{\itshape{s}}}'}&space;\right)}&space;,\quad&space;\text{\sffamily{\itshape{s}}}&space;\in&space;\mathcal{S},\text{\sffamily{\itshape{a}}}&space;\in&space;\mathcal{A}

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
        next_state, reward, done, _ = env.step(action)
        print('动作 = {}, 奖励 = {}'.format(action, reward))
        total_reward += reward
        if done:
            break
        state = next_state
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

[P34L2-0]: https://latex.codecogs.com/gif.latex?\text{\sffamily{\itshape{s}}}\in\mathcal{S}

### 改为

![P34L2+0]

[P34L2+0]: https://latex.codecogs.com/gif.latex?\text{\sffamily{\itshape{s}}}\in\mathcal{S},\text{\sffamily{\itshape{a}}}\in\mathcal{A}


## 第36页第2行

![P29L13-0]

### 改为

![P29L13+0]

## 第38页第21行

![P38L21-0]

[P38L21-0]: https://latex.codecogs.com/gif.latex?d\left(&space;{t\left(&space;{\text{\sffamily{\itshape{x}}}'}&space;\right),t\left(&space;{\text{\sffamily{\itshape{x}}}''}&space;\right)}&space;\right)&space;<&space;d\left(&space;{\text{\sffamily{\itshape{x}}}',\text{\sffamily{\itshape{x}}}''}&space;\right)

### 改为

![P38L21+0]

[P38L21+0]: https://latex.codecogs.com/gif.latex?d\left(&space;{t\left(&space;{\text{\sffamily{\itshape{x}}}'}&space;\right),t\left(&space;{\text{\sffamily{\itshape{x}}}''}&space;\right)}&space;\right)&space;<&space;\gamma&space;d\left(&space;{\text{\sffamily{\itshape{x}}}',\text{\sffamily{\itshape{x}}}''}&space;\right)

## 第39页第15行~第19行

![P39L15+0]

![P39L16+0]

![P37L17+0]

![P37L18-0]

进而易知![P37L19-0]，所以![P37L19+1]是压缩映射。

[P37L18-0]: https://latex.codecogs.com/gif.latex?\le&space;\gamma&space;\left|&space;{v'\left(&space;{\text{\sffamily{\itshape{s'}}}}&space;\right)&space;-&space;v''\left(&space;{\text{\sffamily{\itshape{s'}}}}&space;\right)}&space;\right|,

[P37L19-0]: https://latex.codecogs.com/gif.latex?\left|&space;{{t_*}\left(&space;{v'}&space;\right)\left(&space;\text{\sffamily{\itshape{s}}}&space;\right)&space;-&space;{t_*}\left(&space;{v''}&space;\right)\left(&space;\text{\sffamily{\itshape{s}}}&space;\right)}&space;\right|&space;\le&space;\gamma&space;\left|&space;{v'\left(&space;{\text{\sffamily{\itshape{s'}}}}&space;\right)&space;-&space;v''\left(&space;{\text{\sffamily{\itshape{s'}}}}&space;\right)}&space;\right|&space;\le&space;\gamma&space;d\left(&space;{v',v''}&space;\right)

### 改为

![P39L15+0]

![P39L16+0]

![P37L17+0]

![P37L18+0]

![P37L18+1]

进而易知![P37L19+0]。所以![P37L19+1]是压缩映射。

[P39L15+0]: https://latex.codecogs.com/gif.latex?{t_*}\left({v'}\right)\left(\text{\sffamily{\itshape{s}}}\right)-{t_*}\left({v''}\right)\left(\text{\sffamily{\itshape{s}}}\right)

[P39L16+0]: https://latex.codecogs.com/gif.latex?=\mathop{\max}\limits_{\text{\sffamily{\itshape{a}}}&space;\in&space;{\cal&space;A}}&space;\left[&space;{r\left(&space;{\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}&space;\right)&space;&plus;&space;\gamma&space;\sum\limits_{\text{\sffamily{\itshape{s'}}}&space;\in&space;{\mathcal&space;S}}&space;{p\left(&space;{\text{\sffamily{\itshape{s'}}}|\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}&space;\right)v'\left(&space;{\text{\sffamily{\itshape{s'}}}}&space;\right)}&space;}&space;\right]&space;-&space;\mathop&space;{\max&space;}\limits_{\text{\sffamily{\itshape{s'}}}&space;\in&space;{\cal&space;A}}&space;\left[&space;{r\left(&space;{\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}&space;\right)&space;&plus;&space;\gamma&space;\sum\limits_{\text{\sffamily{\itshape{s'}}}&space;\in&space;{\mathcal&space;S}}}&space;{p\left(&space;{\text{\sffamily{\itshape{s'}}}|\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}&space;\right)v''\left(&space;{\text{\sffamily{\itshape{s'}}}}&space;\right)}&space;\right]

[P37L17+0]: https://latex.codecogs.com/gif.latex?\le&space;\mathop&space;{\max&space;}\limits_{\text{\sffamily{\itshape{a'}}}&space;\in&space;{\mathcal&space;A}}&space;\left|&space;{\gamma&space;\sum\limits_{\text{\sffamily{\itshape{s'}}}&space;\in&space;{\mathcal&space;S}}&space;{p\left(&space;{\text{\sffamily{\itshape{s'}}}|\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a'}}}}&space;\right)\left(&space;{v'\left(&space;{\text{\sffamily{\itshape{s'}}}}&space;\right)&space;-&space;v''\left(&space;{\text{\sffamily{\itshape{s'}}}}&space;\right)}&space;\right)}&space;}&space;\right|

[P37L18+0]: https://latex.codecogs.com/gif.latex?\le\gamma\mathop{\max}\limits_{\text{\sffamily{\itshape{a'&space;}}}\in&space;{\mathcal&space;A}}&space;\left|&space;{\sum\limits_{\text{\sffamily{\itshape{s'}}}\in&space;{\mathcal&space;S}}&space;{p\left(&space;{\text{\sffamily{\itshape{s'}}}|\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}&space;\right)}&space;}&space;\right|\mathop&space;{\max}\limits_{\text{\sffamily{\itshape{s'}}}&space;\in&space;{\mathcal&space;S}}&space;\left|&space;{v'\left(&space;{\text{\sffamily{\itshape{s'}}}}&space;\right)-v''\left(&space;{\text{\sffamily{\itshape{s'}}}}&space;\right)}&space;\right|

[P37L18+1]: https://latex.codecogs.com/gif.latex?\le\gamma&space;d\left({v',v''}\right)

[P37L19+0]: https://latex.codecogs.com/gif.latex?\left|&space;{{t_*}\left(&space;{v'}&space;\right)\left(&space;\text{\sffamily{\itshape{s}}}&space;\right)-{t_*}\left(&space;{v''}&space;\right)\left(&space;\text{\sffamily{\itshape{s}}}&space;\right)}&space;\right|&space;\le&space;\gamma&space;d\left(&space;{v',v''}&space;\right)

[P37L19+1]: https://latex.codecogs.com/gif.latex?t_*

## 第39页第21行

如果![P39L21-0]使得![P39L21-1]，则称![P39L21-2]是

[P39L21-0]: https://latex.codecogs.com/gif.latex?x\in\mathcal{X}

[P39L21-1]: https://latex.codecogs.com/gif.latex?t\left(x\right)=x

[P39L21-2]: https://latex.codecogs.com/gif.latex?x

### 改为

如果![P39L21+0]使得![P39L21+1]，则称![P39L21+2]是

[P39L21+0]: https://latex.codecogs.com/gif.latex?\text{\sffamily{\itshape{x}}}\in\mathcal{X}

[P39L21+1]: https://latex.codecogs.com/gif.latex?t\left(\text{\sffamily{\itshape{x}}}\right)=\text{\sffamily{\itshape{x}}}

[P39L21+2]: https://latex.codecogs.com/gif.latex?\text{\sffamily{\itshape{x}}}

## 第60页第20~21行

证明：对于某个![P60L18+0]柔性策略，用

![P60L19-0]

改进后的策略为![P60L18+2]，则有

![P60L21-0]

[P60L19-0]: https://latex.codecogs.com/gif.latex?\pi\left(\text{\sffamily{\itshape{a}}}|\text{\sffamily{\itshape{s}}}\right)=...
[P60L21-0]: https://latex.codecogs.com/gif.latex?{q_\pi}\left({\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}\right)=\sum\limits_\text{\sffamily{\itshape{a}}}{\pi'\left({\text{\sffamily{\itshape{a}}}|\text{\sffamily{\itshape{s}}}}\right){q_\pi}\left({\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}\right)}=\frac{\varepsilon}{{\left|{{\mathcal{A}}\left(\text{\sffamily{\itshape{s}}}\right)}\right|}}\sum\limits_\text{\sffamily{\itshape{a}}}{{q_\pi&space;}\left({\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}\right)}&plus;\left({1-\varepsilon}\right)\mathop{\max&space;}\limits_\text{\sffamily{\itshape{a}}}{q_\pi}\left({\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}\right)

### 改为

证明：考虑在![P60L18+0]柔性策略![P60L18+1]上进行如下方式改进得到的![P60L18+1]柔性策略![P60L18+2]：

![P60L18+3]

在3.2.2节策略改进定理的证明过程中，我们已经证明，只要

![P60L20+1]

就有![P60L20+2]。接下来验证上述不等式。考虑到

![P60L21+0]

[P60L18+0]: https://latex.codecogs.com/gif.latex?\varepsilon
[P60L18+1]: https://latex.codecogs.com/gif.latex?\pi
[P60L18+2]: https://latex.codecogs.com/gif.latex?\pi'
[P60L18+3]: https://latex.codecogs.com/gif.latex?\pi'\left(\text{\sffamily{\itshape{a}}}|\text{\sffamily{\itshape{s}}}\right)=...
[P60L20+1]: https://latex.codecogs.com/gif.latex?\sum\limits_\text{\sffamily{\itshape{a}}}{\pi'\left({\text{\sffamily{\itshape{a}}}|\text{\sffamily{\itshape{s}}}}\right){q_\pi}\left(&space;{\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}\right)}\ge{v_\pi}\left({{\text{\sffamily{\itshape{S}}}_t}}\right)
[P60L20+2]: https://latex.codecogs.com/gif.latex?\pi\le\pi'
[P60L21+0]: https://latex.codecogs.com/gif.latex?\sum\limits_\text{\sffamily{\itshape{a}}}{\pi'\left({\text{\sffamily{\itshape{a}}}|\text{\sffamily{\itshape{s}}}}\right){q_\pi}\left({\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}\right)}=\frac{\varepsilon}{{\left|{{\mathcal{A}}\left(\text{\sffamily{\itshape{s}}}\right)}\right|}}\sum\limits_\text{\sffamily{\itshape{a}}}{{q_\pi&space;}\left({\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}\right)}&plus;\left({1-\varepsilon}\right)\mathop{\max&space;}\limits_\text{\sffamily{\itshape{a}}}{q_\pi}\left({\text{\sffamily{\itshape{s}}},\text{\sffamily{\itshape{a}}}}\right)

## 第64页第3行

![P64L3-0]

[P64L3-0]: https://latex.codecogs.com/gif.latex?v\leftarrow&space;v&plus;\frac{1}{c}\left(g-v\right)

### 改为

![P64L3+0]

[P64L3+0]: https://latex.codecogs.com/gif.latex?v\leftarrow&space;v&plus;\frac{\rho}{c}\left(g-v\right)

## 第77页第2行

![P77L2-0]

[P77L2-0]: https://latex.codecogs.com/gif.latex?U_{t:t&plus;1}^{\left(q\right)}={R_{t&plus;1}}&plus;\gamma&space;q\left({{\text{\sffamily{\itshape{S}}}_{t&plus;1}},\text{\sffamily{\itshape{A}}}_{t&plus;n}}\right)

### 改为

![P77L2+0]

[P77L2+0]: https://latex.codecogs.com/gif.latex?U_{t:t&plus;1}^{\left(q\right)}={R_{t&plus;1}}&plus;\gamma&space;q\left({{\text{\sffamily{\itshape{S}}}_{t&plus;1}},\text{\sffamily{\itshape{A}}}_{t&plus;1}}\right)

## 第81页算法5-4第2.2.1步

![P81A4-0]

[P81A4-0]: https://latex.codecogs.com/gif.latex?U\leftarrow{R_{t&plus;1}}&plus;\gamma{R_{t&plus;2}}&plus;\cdots&plus;{\gamma^{n-1}}{R_{t&plus;n}}&plus;{\gamma^n}v\left({{\text{\sffamily{\itshape{S}}}_{t&plus;n}},{\gamma^n}v{\text{\sffamily{\itshape{S}}}_{t&plus;n}}}\right)

### 改为

![P81A4+0]

[P81A4+0]: https://latex.codecogs.com/gif.latex?U\leftarrow{R_{t&plus;1}}&plus;\gamma{R_{t&plus;2}}&plus;\cdots&plus;{\gamma^{n-1}}{R_{t&plus;n}}&plus;{\gamma^n}v\left({{\text{\sffamily{\itshape{S}}}_{t&plus;n}}}\right)

## 第89页图5-3子图a和子图b（共2处）

![P89F3-0]

[P89F3-0]: https://latex.codecogs.com/gif.latex?\left({1-\lambda}\right){\lambda^{T-t-1}}

### 改为

![P89F3+0]

[P89F3+0]: https://latex.codecogs.com/gif.latex?\lambda^{T-t-1}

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

[P157A11+0]: https://latex.codecogs.com/gif.latex?{\bf{k}}\leftarrow{\nabla_{\boldsymbol{\theta}}}{d_{{\textrm{KL}}}}\left({\pi\left({\cdot|{\text{\sffamily{\itshape{S}}}_t};{{\boldsymbol{\theta}}^{{\mathrm{EMA}}}}}\right)||\pi\left(&space;{&space;\cdot&space;|{\text{\sffamily{\itshape{S}}}_t};{\boldsymbol{\theta}}}\right)}\right)
[P157A11+1]: https://latex.codecogs.com/gif.latex?\bf{z}\leftarrow{\bf{g}}-\max\left\\{{\frac{{{{\bf{k}}^{\textrm{T}}}{\bf{g}}-\delta}}{{{{\bf{k}}^{\textrm{T}}}{\bf{k}}}},0}\right\\}{\bf{k}}

## 第158页第19行，第159页第1~2行

![P158L19-0]

[P158L19-0]: https://latex.codecogs.com/gif.latex?\text{\sffamily{\itshape{A}}}_t=a

### 改为

![P158L19+0]

[P158L19+0]: https://latex.codecogs.com/gif.latex?\text{\sffamily{\itshape{A}}}_t=\text{\sffamily{\itshape{a}}}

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

## 第180页第8行

下一观测![P180L8-0]。

[P180L8-0]: https://latex.codecogs.com/gif.latex?\left({\cos{\Theta_{t&plus;1}},\sin{\Theta_{t&plus;1}},\dot\Theta}\right)

### 改为

下一观测![P180L8+0]。

[P180L8+0]: https://latex.codecogs.com/gif.latex?\left({\cos{\Theta_{t&plus;1}},\sin{\Theta_{t&plus;1}},\dot\Theta_{t&plus;1}}\right)

## 第180页第18行

![P180L18-0]在![P180L18+1]的主值区间

[P180L18-0]: https://latex.codecogs.com/gif.latex?{\Theta_{t&plus;1}}\leftarrow{\Theta_t}&plus;0.05\left({{{\dot\Theta}}-0.75\sin{\Theta}-0.15{\text{\sffamily{\itshape{A}}}_t}}\right)

### 改为

![P180L18+0]在![P180L18+1]的主值区间

[P180L18+0]: https://latex.codecogs.com/gif.latex?{\Theta_{t&plus;1}}\leftarrow{\Theta_t}&plus;0.05\left({{{\dot\Theta}_t}-0.75\sin{\Theta_t}-0.15{\text{\sffamily{\itshape{A}}}_t}}\right)
[P180L18+1]: https://latex.codecogs.com/gif.latex?\[-\pi,&plus;\pi\)

## 第204页第5~6行

极大极小算法（monimax）

### 改为

极大极小算法（minimax）