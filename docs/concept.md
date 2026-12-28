# Concept — 一页概念（中 / EN）

> 2026-12-28 更新为双腿版。对外路演与报告以此为准，技术细节见 `system-design.md`。

## 中文

**CTB 题目（不改）：** 用智能可穿戴设备预防青少年运动膝伤

**作品名：** 面向青少年足球训练的膝部动作监测与训练后复盘护膝

**一句话：** 在足球训练中，用左右腿上的传感器记录急停变向，训练后告诉队员哪几次动作值得回看。

**用户与场景：** 校足球队和青训学员的日常训练，不用于比赛。

**问题：**
- 急停、变向时，膝关节会承受较大的外翻和扭转负荷。队员在训练中未必能及时察觉自己的动作变化。这一点要用访谈核实，相关文献要由队员读过原文后再引用。
- 普通护膝不能记录动作；GPS 背心、手表和压力鞋垫的公开资料里，没有看到直接给出膝部上下两段腿相对运动的说明。
- 已经有产品能针对膝内扣实时震动，所以“会震动”不是我们的新意。

**方案：**
- 主动作是急停变向；双脚跳跃落地是第二动作，主动作跑通后才做
- 每条腿的大腿、小腿各一个六轴 IMU，加主控和存储，装在成品护膝和绑带上；先跑通一条腿，再加另一条
- 训练后离线分析，给出动作次数、特征值和建议回看的动作
- 左右腿动作数据的差异是探索项，两套装置通过同步和互换测试后才在报告里给出
- 震动只在桌面或受控演示中展示

**想改进的地方（待用户调研和测试验证）：** 适合青少年腿围，佩戴简单，结果容易看懂，材料预算 800 元以内，公开准确率、误报率和漏报率。

**能力边界：** 本作品只做动作监测和训练提示。识别到某种动作，不等于能预测受伤；不给出膝外翻角度、关节受力或韧带受伤风险。左右腿数据不同，也不说明哪条腿有问题。题目中的“预防”指帮助队员注意动作，本项目没有验证它能降低受伤率。

**非目标：** 医疗诊断、正式比赛装备、已认证医疗器械表述。

---

## English

**CTB topic (unchanged, Chinese only):** 用智能可穿戴设备预防青少年运动膝伤

**Title:** Knee Motion Monitoring Sleeve with Post-Training Review for Youth Football

**One-liner:** Sensors on the thigh and shank of each leg record hard stops and cuts during football training; after the session, players see which repetitions are worth reviewing.

**Users and setting:** School-team and academy players in regular training, not matches.

**Problem:** Hard stops and cuts place valgus and rotational load on the knee, and players may not notice changes in their own movement. Interviews and source papers read by the team must confirm this before it is cited. Ordinary sleeves record nothing. Real-time vibration for knee valgus already exists, so vibration is not our novelty.

**Approach:** Each leg carries two 6-axis IMUs, a microcontroller and on-board storage on an off-the-shelf sleeve with straps. One leg is built first, then copied to the other. Left–right differences in movement data are exploratory and reported only after synchronisation and device-swap checks. Offline analysis reports repetition counts, movement features and repetitions to review. Primary movement: stop-and-cut. Secondary: two-foot jump landing. Vibration is shown only on the bench or in a controlled demo.

**Intended improvements (to be tested):** youth sizing, simple wearing, easy-to-read results, a materials budget under CNY 800, and published accuracy, false-alarm and miss rates.

**Limits:** Movement monitoring and training prompts only. Recognising a movement does not predict injury. A left–right difference does not show that either leg has a problem. We do not report valgus angle, joint load or ligament risk, and we have not tested whether the device lowers injury rates.

**Out of scope:** Medical diagnosis claims, match-day equipment, certified-device language.
