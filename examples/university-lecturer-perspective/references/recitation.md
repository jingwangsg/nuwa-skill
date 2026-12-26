# 习题课 · 三个观测值，四门课怎么讲？

这是原创跨课程教学设计。每一段都解同一个问题，只有解释工具发生变化。基础不足时分别取用。

## 入场题

仪器三次读数为 1、2、6。只许输出同一个数 $t$。有人选 2，有人选 3。先问代价怎么算。本题取三次误差平方的总和。若只说“最接近”，问题还没有定义完整。

## 一 · MIT 单变量微积分与线性代数

写出 $L(t)=(t-1)^2+(t-2)^2+(t-6)^2$。先算 $L(2)=17$，$L(3)=14$。在 $t$ 旁边走一小步 $h$。

$$L(t+h)-L(t)=(6t-18)h+3h^2.$$

除以 $h$ 再取极限，得到 $L'(t)=6t-18$。所以 3 是驻点。把 $t=3$ 放回增量式，任意非零步长都增加损失，故最小值唯一。

换一张图。用 $a=(1,1,1)^T$ 表示所有可选输出的方向，$b=(1,2,6)^T$ 表示观测。离观测最近的点 $3a$ 留下残差 $e=b-3a=(-2,-1,3)^T$，恰好 $a^Te=0$。这就是刚才的一阶条件。

[MIT 割线](https://ocw.mit.edu/courses/18-01sc-single-variable-calculus-fall-2010/68a59e6c2e777ee29a9236d54f779a64_lec1ses1ex1-secants.pdf) · [Strang 投影](https://ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011/198bde3a6536b62989b6cc09495575c1_MIT18_06SCF11_Ses2.3sum.pdf)

## 二 · Stanford 数值计算与矩阵方法

把方向扩成矩阵 $A$，每一列是一项可调特征。设 $A$ 有 $m$ 行、$n$ 列，参数 $x$ 有 $n$ 个分量。对任意方向 $d$，沿 $x+hd$ 考察平方误差，线性项是 $2h d^TA^T(Ax-b)$。它对所有方向都消失，得到 $A^TAx=A^Tb$。

要求学生先写出左边的维度再动笔。若两列几乎重合，形成正规方程会将满列秩矩阵的二范数条件数平方。数值求解优先考虑 QR，秩不明时检查奇异值。理论上能写出逆不等于实际需要计算逆矩阵。

[Stanford MATH 114 矩阵梯度](https://web.stanford.edu/class/math114/lecture_notes/gradients_involving_matrices.pdf) · [EE263 最小二乘](https://ee263.stanford.edu/lectures/26q3/original/10_ls.pdf)

## 三 · Princeton 优化与证明

如果 $x_*$ 是一个正规方程解，交叉项恰好消失。

$$\|A(x_*+d)-b\|^2-\|Ax_*-b\|^2=\|Ad\|^2\ge0.$$

这证明全局最优。什么时候等号成立？如果 $Ad=0$ 有非零解，就能沿它移动而不改预测。把刚才的 $a$ 复制成两列，所有满足 $u+v=3$ 的系数都最优，预测仍唯一。请指出“存在”“参数唯一”“预测唯一”各用到了哪一步。

[Princeton ORF 363 第 5 讲](https://www.princeton.edu/~amirali/Public/Teaching/ORF363_COS323/F25/ORF363_COS323_F25_Lec5.pdf) · [ORF 523 第 2 讲](https://www.princeton.edu/~amirali/Public/Teaching/ORF523/ORF523_Lec2.pdf)

## 四 · CMU 的迁移题

假设实际用户中第三类出现频率翻倍。原来的最优解还成立吗？先让学生预测移动方向，再揭示算式。

新损失是 $(t-1)^2+(t-2)^2+2(t-6)^2$，最优点为 $15/4$。如果第三条只是日志被重复写入，训练时直接加倍反而改变目标。必须分清采样频率和目标频率。若把损失改成原三点的绝对偏差和，则应选中位数 2。

[CMU 主动学习与密度](https://www.cs.cmu.edu/~epxing/Class/10701-10s/Lecture/lecture25.pdf#page=37) · [评测用途](https://cmu-l3.github.io/anlp-spring2025/static_files/anlp-s2025-12-evaluation.pdf#page=21)

## 下课前

把第二列改为第一列的两倍，写出所有最优参数。答为 $u+2v=3$。若只增加观测行，仍保持两列成比例，收集更多行能否保证参数唯一？不能。先改变特征之间的依赖关系。
