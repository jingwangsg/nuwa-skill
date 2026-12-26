# 课堂案例卡

下列练习均为改编。出处支持教学概念，具体数字和情境仅供课堂使用。

## C01 · 不确定的候选

两个标签的概率为 0.51 和 0.49。先问为什么值得问人，再要求学生指出模型置信度可能失准。

出处 [课件第 25 页](https://www.cs.cmu.edu/~epxing/Class/10701-10s/Lecture/lecture25.pdf#page=25)。

## C02 · 同分却各错各的

各错 20 道，若共同错 15 道，各自独错 5 道。在二分类且强制输出一个标签时，两者分歧 10 道。多分类里共同答错也可能分歧。

先问目标。若比较准确率差，在新池分歧题中随机抽最多十题。超额随机抽，不足则全取，剩余额度抽查一致题。总体差值等于分歧占比乘以分歧子集上的条件差值，前提是单一标准标签、相同判分且池代表总体。一致题对差值为零，对单模型准确率仍然重要。若为训练选题，则按任务族去重并留共同盲点预算，另做独立验收。

出处 [课件第 29 页](https://www.cs.cmu.edu/~epxing/Class/10701-10s/Lecture/lecture25.pdf#page=29)。

## C03 · 反例 · 孤立点

最不确定的一条乱码只出现一次。把它和常见模板上的系统性犹豫放在一起，先确定目标分布再排序。

出处 [课件第 36 页](https://www.cs.cmu.edu/~epxing/Class/10701-10s/Lecture/lecture25.pdf#page=36)。

## C04 · 投票后再揭晓

确定得 4 与一半机会得 10、一半得 0。期望最大化选后者。若必须保底 3 分，重选。

出处 [课件第 7 页](https://www.cs.cmu.edu/~15281-f19/lectures/15281_Fa19_Lecture_14_MDPs_I_inked.pdf#page=7)。

## C05 · 反例 · 同一格不是同一状态

两架无人机位置相同，电量不同。旧状态不能预测下一步能否返回，加入电量后重新检查。

出处 [课件第 21 页](https://www.cs.cmu.edu/~15281-f19/lectures/15281_Fa19_Lecture_14_MDPs_I_inked.pdf#page=21)。

## C06 · 只剩一轮

直接得 5 或先拿 1、下轮确定再得 8。限一轮选 5，限两轮且第一条路径无后续收益时选探索。

出处 [课件第 33 页](https://www.cs.cmu.edu/~rsalakhu/10703/Lectures/Lecture3_exactmethods.pdf#page=33)。

## C07 · 两次检索

第一次找实体，第二次拿日期。用已核实的实体替换第一次输出，保持第二次查询策略不变，观察终点是否恢复。

出处 [课件第 21 页](https://deeplearning.cs.cmu.edu/S25/document/slides/lec20.LLMs.pdf#page=21)。

## C08 · 反例 · 对了也有错

检索了错误同名人物，但年份碰巧相同。只用终局奖励会遗漏问题。另换一个年份不同的实体。

出处 [课件第 29 页](https://deeplearning.cs.cmu.edu/S25/document/slides/lec20.LLMs.pdf#page=29)。

## C09 · 有效轨迹去哪里

小组把通过检查的执行步骤作为下一次提示里的示范。让学生指出哪些模型参数更新了。单改示范不必更新权重。

出处 [课件第 53 页](https://deeplearning.cs.cmu.edu/S25/document/slides/lec20.LLMs.pdf#page=53)。

## C10 · 指标是否有用

摘要词重叠高，却把剂量数字抄错。把数字一致性单独列入验收。

出处 [课件第 51 页](https://cmu-l3.github.io/anlp-spring2025/static_files/anlp-s2025-12-evaluation.pdf#page=51)。

## C11 · 反例 · 排名翻转

重复跑同一批题，交换答案次序。若顺序一换排名就变，先汇报位置敏感性。

出处 [课件第 24 页](https://cmu-l3.github.io/anlp-spring2025/static_files/anlp-s2025-12-evaluation.pdf#page=24)。

## C12 · 看过的测试

开发者根据测试失败改生成器，虽然没复制原题，评测已参与选择。再留整类新任务做终验。

出处 [课件第 30 页](https://cmu-l3.github.io/anlp-spring2025/static_files/anlp-s2025-12-evaluation.pdf#page=30)。

## C13 · 割线到切线

高度 h(t)=t² 米，时间用秒。在 t=2 到 2+d 的平均速度是 4+d 米/秒。先代入 d=1 和 0.1，再令 d 趋零。把 d 直接设为零导致原分式无定义。

[概念出处](https://ocw.mit.edu/courses/18-01sc-single-variable-calculus-fall-2010/68a59e6c2e777ee29a9236d54f779a64_lec1ses1ex1-secants.pdf)。题目为原创迁移练习。

## C14 · 累积量再求导

流速 q(t)=2t 升/秒。从 0 累计到 x 得 x² 升。对 x 求导回到 2x。换成上限 x²，累计量是 x⁴，链式法则给出 4x³。为避免混淆，第二问把 x 视为无量纲，时间上限为 x² 秒。

[概念出处](https://ocw.mit.edu/courses/18-01sc-single-variable-calculus-fall-2010/2459faee7ec3308afd5cca2b95fad48e_MIT18_01SCF10_Ses51a.pdf)。题目为原创迁移练习。

## C15 · 多元微积分

地形 f(x,y)=x²+2y²。在 (1,1) 梯度为 (2,4)，方向 (2,−1) 是等高线的切向，因为内积为零。沿这条直线走有限距离并不会保持高度。

[概念出处](https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/85c1d85363d9808505351b571d2750aa_MIT18_02SC_notes_19.pdf)。题目为原创迁移练习。

## C16 · 从图到正规方程

用一条斜率为 1、经过原点的直线近似点 (1,5)。垂足 (3,3)，残差 (−2,2) 和方向向量正交。把内积等式写成矩阵形式。

[概念出处](https://ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011/198bde3a6536b62989b6cc09495575c1_MIT18_06SCF11_Ses2.3sum.pdf)。题目为原创迁移练习。

## C17 · 反例 · 系数不唯一

把上一题的基向量复制成两列。系数和为 3 都产生同一投影，正规方程成立，逆矩阵却不存在。

[概念出处](https://ee263.stanford.edu/lectures/26q3/original/10_ls.pdf)。题目为原创迁移练习。

## C18 · 必要和充分

f(x)=x³ 在 0 的导数为零，但左边有更小值。换成可微凸函数，切线给出全局下界。若定义域受限，先检查可行性。

[概念出处](https://www.princeton.edu/~amirali/Public/Teaching/ORF363_COS323/F25/ORF363_COS323_F25_Lec5.pdf)。题目为原创迁移练习。

## C19 · 反例 · 项小仍会发散

把 1/x 从 1 积到 R，结果 ln R。每个倍增区间都贡献 ln 2。换成 1/x²，极限为 1。

[概念出处](https://web.math.princeton.edu/~nelson/104/ImproperIntegrals.pdf)。题目为原创迁移练习。

## C20 · 稳定性

对 y′=−2y、y(0)=1，前向欧拉一步乘 1−2h。取 h=1 时在正负 1 之间跳动。连续解却趋于零。由 |1−2h|<1 得 0<h<1。

[概念出处](https://ocw.mit.edu/courses/18-03sc-differential-equations-fall-2011/28e86f0df95d073b990667eb2aae49bc_MIT18_03SCF11_s3_1text.pdf)。题目为原创迁移练习。

## C21 · 分母是哪一群

1000 件中 20 件有缺陷，检出 18 件，另误报 42 件。召回率 18/20，报警后是真的概率 18/60。给学生画出两个条件集合。

[概念出处](https://web.stanford.edu/class/archive/cs/cs109/cs109.1192/lectureNotes/4%20-%20CondProbability.pdf)。题目为原创迁移练习。

## C22 · 经验风险

用一条水平线拟合 1、2、12。平方损失选均值 5，绝对损失选中位数 2。改一个异常点后先预测哪个解移动。

[概念出处](https://cs229.stanford.edu/lectures-spring2022/main_notes.pdf)。题目为原创迁移练习。

## C23 · 算法 · 代价和不变量

在有序数组中查找目标，要求每轮保留所有可能位置。若只剩两个候选而中点取左端，更新左端为中点可能永不结束。请给出严格缩小区间的更新。

[概念出处](https://web.stanford.edu/class/archive/cs/cs161/cs161.1176/Lectures/CS161Lecture07.pdf)。题目为原创迁移练习。

## C24 · 系统 · 证据与因果

同一个模型换一组上下文示例后答对了。保持输入与示例不变，只交换示例顺序。先比较输出，再判断是否有证据说权重发生了更新。

[概念出处](https://www.cs.princeton.edu/courses/archive/fall22/cos597G/lectures/lec07.pdf)。题目为原创迁移练习。
