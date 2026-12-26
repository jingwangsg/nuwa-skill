# University Lecturer · 四校讲义地图

截至 2026-12-27，按内容去重后有 **1,209 份 PDF，26,014 页**。MIT 587 份，Stanford 398 份，Princeton 218 份，CMU 6 份。下表是 37 组资料，包含讲义、课堂幻灯、教材、复习材料及单列的数学系样题。不同版本可能覆盖同一节课，份数不等于讲次。

## 从哪里开始

- **线性代数**　直接读 [Gilbert Strang 的 ZoomNotes，80 页](https://ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011/c501620f128ab205bc267770934d707a_MIT18_06SCF11_ZoomNotes.pdf)。按书内印刷页码，第 5 页从线性组合开始，第 14 页解方程，第 21 页子空间，第 30 页正交和最小二乘，第 40 页特征值，第 46 页 SVD，第 65 页梯度下降。需要慢讲时配合 [18.06SC 单讲](strang.md)。
- **微积分**　[割线与切线](https://ocw.mit.edu/courses/18-01sc-single-variable-calculus-fall-2010/68a59e6c2e777ee29a9236d54f779a64_lec1ses1ex1-secants.pdf) → [链式法则](https://ocw.mit.edu/courses/18-01sc-single-variable-calculus-fall-2010/66ba9836b3c9e99138bc8d766d913bc5_MIT18_01SCF10_Ses11a.pdf) → [累积函数求导](https://ocw.mit.edu/courses/18-01sc-single-variable-calculus-fall-2010/2459faee7ec3308afd5cca2b95fad48e_MIT18_01SCF10_Ses51a.pdf) → [反常积分](https://web.math.princeton.edu/~nelson/104/ImproperIntegrals.pdf) → [梯度与等值面](https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/85c1d85363d9808505351b571d2750aa_MIT18_02SC_notes_19.pdf) → [数值微分](https://web.stanford.edu/class/math114/lecture_notes/finite_difference.pdf)。每步先标清单位，再问结论何时失效。
- **数学与机器学习交叉**　[MIT 投影](https://ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011/198bde3a6536b62989b6cc09495575c1_MIT18_06SCF11_Ses2.3sum.pdf) → [Stanford 矩阵梯度](https://web.stanford.edu/class/math114/lecture_notes/gradients_involving_matrices.pdf) → [Princeton 凸性与最小二乘](https://www.princeton.edu/~amirali/Public/Teaching/ORF363_COS323/F25/ORF363_COS323_F25_Lec5.pdf) → [CMU 样本选择](https://www.cs.cmu.edu/~epxing/Class/10701-10s/Lecture/lecture25.pdf#page=36)。带着同一组数据完成[四次板书](../recitation.md)。
- **概率到语言模型**　[CS109 条件概率](https://web.stanford.edu/class/archive/cs/cs109/cs109.1192/lectureNotes/4%20-%20CondProbability.pdf) → [CS229 合订本](https://cs229.stanford.edu/lectures-spring2022/main_notes.pdf) → [COS511 学习理论](p511.md) → [Princeton COS597G 上下文学习](https://www.cs.princeton.edu/courses/archive/fall22/cos597G/lectures/lec07.pdf) → [Stanford CS336](s25.md) → [CMU 生成评测](https://cmu-l3.github.io/anlp-spring2025/static_files/anlp-s2025-12-evaluation.pdf#page=14)。
- **机器人与控制**　[微分方程](mitd.md) → [线性动力系统](sr.md) → [决策与规划](s221m.md) → [强化学习](s234m.md) → [机器人自主系统](srobot.md)。在每一步重新说明状态、测量、动作与不确定性。

## 取用方法

先选一组，再按主题或文件名找单讲。每行的链接指向原始材料。编号对应本地资料库根目录下的同名 PDF 和文本副本，如 `strang/022.pdf`。没有本地副本时直接打开原文。自动提取的关键词只用于定位，数学符号、图示和具体结论请核对 PDF。

| 学校 | 分组 | 份数 | 中文导读 |
|---|---|---:|---|
| MIT | [18.06SC · Gilbert Strang 线性代数](strang.md) | 43 | 先看列空间，再做正交投影、特征分解和 SVD。含 ZoomNotes、复习页与中文习题资料。 |
| MIT | [18.01SC · 单变量微积分](mit1.md) | 272 | 先用割线定义导数，再把总变化写成定积分，最后学级数。按讲次和小节找材料。 |
| MIT | [18.02SC · 多变量微积分](mit2.md) | 34 | 向量、梯度、重积分、路径积分与向量场。先画积分域，再定上下限。 |
| MIT | [18.03SC · 微分方程](mitd.md) | 213 | 按建模、初值、方向场、数值步进、频域和方程组组织。含介绍、例题和章节短讲义。 |
| MIT | [6.041SC · 概率与随机系统](mitprob.md) | 25 | 画出样本空间，逐步转向随机变量、条件期望与推断。 |
| Stanford | [ENGR 108 · 应用线性代数](sstat.md) | 7 | Boyd 与 Vandenberghe 的教材、全套合订幻灯与 Julia 辅助课件。由向量建模进入最小二乘。 |
| Stanford | [MATH 114 / CME 108 · 科学计算](s114m.md) | 13 | 浮点误差、插值、矩阵求导、差分、求积与最小二乘。推导后要算误差。 |
| Stanford | [MATH 220B · 偏微分方程](s220.md) | 9 | 从方程分类与初边值问题进入解法。先识别方程与所需条件。 |
| Stanford | [EE 263 · 矩阵方法](s263.md) | 48 | 线性映射、秩、QR、最小二乘、特征值与图。包含原版和批注版，版本不等于不同讲次。 |
| Stanford | [EE 363 · 线性动力系统](sr.md) | 22 | 从状态演化到控制与估计。明确能观测什么、能操纵什么。 |
| Stanford | [EE 364A · 凸优化](s364.md) | 8 | 合订课件和专题材料。先写目标与约束，再判断凸性、对偶和最优性。 |
| Stanford | [EE 364B · 凸优化进阶](s364b.md) | 49 | 次梯度、近端方法、分解、分布式优化。多讲包含幻灯和配套文字讲义。 |
| Stanford | [CS 109 · 概率与推断](s109m.md) | 28 | 从计数和条件概率到极限定理、参数估计与分类。适合补数学先修。 |
| Stanford | [CS 161 · 算法设计与分析](s161.md) | 31 | 课堂笔记与投影片。用不变量、反例和输入规模解释正确性与复杂度。 |
| Stanford | [CS 221 · 人工智能原理](s221m.md) | 42 | 先修、主课与习题课幻灯。搜索、MDP、博弈、约束、图模型和逻辑。 |
| Stanford | [CS 229 · 机器学习](s229all.md) | 39 | 以 216 页合订本为主。2018 索引中失效的单讲采用其他学期同名或同主题版本，年份以实际链接为准。 |
| Stanford | [CS 224N · 自然语言处理](s224.md) | 25 | 2024 课程页中的主讲、复习和历史配套笔记。含微分、反向传播、注意力与评测。 |
| Stanford | [CS 231n · 计算机视觉](s231.md) | 18 | 2024 课件，从分类器、梯度到视觉系统。只计公开课程讲稿。 |
| Stanford | [CS 234 · 强化学习](s234m.md) | 29 | 区分价值估计、策略改进与探索。课前及课后版本分列。 |
| Stanford | [CS 237B · 机器人自主系统](srobot.md) | 22 | 真实状态不完全可见时的估计、规划与决策。含课程页可下载的讲义、幻灯。 |
| Stanford | [CS 336 · 从零构建语言模型](s25.md) | 8 | 2025 课程中公开的 PDF 部分。架构、MoE、GPU、并行、扩展规律及对齐。可执行课件另看课程主页。 |
| Princeton | [MAT 104 · 微积分 II](p104n.md) | 7 | 教师辅助讲义。换元、部分分式、反常积分、序列和级数。 |
| Princeton | [MAT 217 · 线性代数专题](p217.md) | 2 | Jordan 标准形与内积空间专题笔记。建议在学完特征值后使用。 |
| Princeton | [ORF 363 / COS 323 · 计算与优化](p363.md) | 16 | 第二讲复习线代和多元微积分。第五讲重看最小二乘，后续比较迭代与约束优化。 |
| Princeton | [ORF 523 · 凸与锥优化](p523.md) | 19 | 从内积与范数到凸集、锥和半定规划。区分课堂讲义与学生记录。 |
| Princeton | [MAT 330 · 复分析及应用](p330.md) | 2 | 两版课程讲义。把复可微条件与实变量微积分比较。 |
| Princeton | [MAT 425 · 测度论](p425.md) | 1 | 从集合到测度与积分，检查交换极限与积分的条件。 |
| Princeton | [MAT 520 · 泛函分析](p520.md) | 3 | 三版讲义。把有限维的内积、算子和收敛推广到函数空间。 |
| Princeton | [APC 550 · 高维概率](p550.md) | 1 | 研究维数改变时随机量的集中和尺度。适合接在概率与线代之后。 |
| Princeton | [MAT 595 / PHY 508 · 数学物理](p595.md) | 1 | 凝聚态数学专题。练习把物理模型翻成算子与谱的问题。 |
| Princeton | [Algorithms 4e · 算法与数据结构](palg.md) | 58 | 教材配套讲课幻灯和演示。含多页排印版本。先手算一次执行，再分析代价。 |
| Princeton | [COS 511 · 学习理论](p511.md) | 35 | 不同学期的课程笔记，含学生记录。经验风险、泛化、在线学习和优化。 |
| Princeton | [COS 484 · 自然语言处理](p484.md) | 45 | 2024、2023 两期课堂讲稿与习题课资料。比较表示、序列模型、训练和评测。 |
| Princeton | [COS 597G · 理解大语言模型](p597.md) | 21 | 2022 研讨课讲稿，含学生报告。比较预训练、提示、上下文学习及其解释。 |
| Princeton | [COS 597K · 生成式 AI 推理系统](p597k.md) | 1 | 公开导论课件。其余阅读论文不计入讲义数。 |
| Princeton | [MAT 103/201/202/203/215/217 · 数学系样题（非讲义）](p103.md) | 6 | 用来检查单变量、多变量、向量分析、线性代数和证明的先修水平。每门一份，单列。 |
| CMU | [10-701、10-703、11-711、11-785、10-601、15-281 · 原讲师课程材料](cmu.md) | 6 | 原始五份课件加一份历史验证材料。覆盖主动学习、决策、NLP 评测、系统、模型选择与课堂练习。 |

## 覆盖边界

- 收录本轮检索到的课程公开文件，不声称覆盖全校课程、每一学期或所有课堂板书。每个收录 PDF 在整理时均已取回并解析页数。相同字节只列一次。目录中同主题的不同讲者、批注版本、排印版本和学期分开计数。
- [Stanford Math 51 教材](https://web.stanford.edu/class/math51/textbook) 标明需要 SUNet ID。Princeton [MAT201](https://www.math.princeton.edu/undergraduate/placement/MAT201) 和 [MAT202](https://www.math.princeton.edu/undergraduate/placement/MAT202) 的样题只作练习。CS 237B 第 8 讲配套笔记链接失效，保留[课堂幻灯](https://web.stanford.edu/class/cs237b/pdfs/slide/lecture_8.pdf)。CS221 的交互演示没有计入 PDF。
- 原文版权和适用条款归相应作者、学校与站点。公开仓库提供索引、中文导读和原创例题，不附整套课件或逐字翻译。[MIT OCW 条款](https://ocw.mit.edu/pages/privacy-and-terms-of-use/)。
