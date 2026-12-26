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
