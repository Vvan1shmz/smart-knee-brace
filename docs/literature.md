# 文献笔记（初稿 · 全部待队员核对）

> 第二版，2026-12-27，按评审意见修改。由 AI 检索和摘录，**队员尚未阅读，不能在报告里写成"我们读过"**。
> 本项目是训练辅助，以下内容不构成医疗诊断依据，也不证明本项目的护膝能预防损伤。
> 2026-12-28 AI 补了第 6、18、25、28、31、37 条的作者或期刊信息，并把优先读的第 3、8、10、25、29、30、32、33 条重新和网页对了一遍（第 29 条只有摘要，第 3、33 条的页面没有读到末尾）。这不代替队员读原文。
> 第 1–24 条编号不变，新增第 25–39 条。主动作暂按"急停变向"、第二动作按"双脚跳跃落地"整理，等队员确定。

## 怎么核对

1. 点开链接，用 Ctrl+F 搜"原文摘录"里的英文。摘录是 AI 通过网页抓取工具取得的短句，AI 没有逐页通读原文，**引用前必须对照原文逐字确认**。
2. 确认后把"核对"栏改成"姓名 + 日期"。对不上的条目直接删掉。
3. "原文写明"是论文里的内容，"我们的推断"是 AI 的推断，写报告时不能混用。

阅读范围标记：**[全文页]** 链接能看到全文，AI 只读了摘录；**[仅摘要]** AI 只看到摘要或书目页，方法和局限没有核实。

**时间紧先读这 8 篇：** 3、10、25（为什么关注变向），29、30（两个 IMU 能测什么），32（怎么算误报），33（为什么用训练后反馈），8（为什么不说预测受伤）。

## 对方案的影响

| # | 问题 | 查到的情况 | 报告里能站住的说法 |
|---|---|---|---|
| 1 | 选哪两个动作 | 变向与膝负荷的研究最多（3、6、25–28）；跳跃落地有 223 名青少年男球员的研究（34） | 急停变向为主、双脚落地为辅，有文献依据；最终还要看访谈 |
| 2 | 大腿和小腿各一个 IMU 能测什么 | 屈伸方向一致性好（30），但 29 不建议用 IMU 估计膝**内扣方向**的角度；37 在跳落中内扣方向相关性只有 0.25。17 的误差较小，结论并不一致 | 直接测：两段腿的加速度和角速度。估算：屈膝角度变化。**不报告内扣角度、关节负荷或韧带风险** |
| 3 | 只用一个 IMU 行不行 | 31 中小腿 IMU 的角速度与屈膝范围相关性强；32 用背部一个 IMU 就能识别变向 | 一个 IMU 可能够做"动作识别"，不够算膝角度。值得比较"只用小腿""只用大腿""两个都用" |
| 4 | 应变差能否反映扭转 | 没找到直接验证的论文（20、21 最接近） | 只写成待验证的探索项 |
| 5 | 震动还是训练后反馈 | 33 的综述认为快速动作中很难利用同步反馈，动作后反馈加提示更能保持；39 有相反的结果。15 指出 ACL 撕裂通常在触地后 40 毫秒内 | 以训练后复盘为主；震动只作可选演示，不说能拦住当次受伤 |
| 6 | 识别准确率怎么报 | 32 在比赛中灵敏度 0.941，但作者估计误报会使变向次数多报约 89% | 误报率、漏报率和次数偏差一起报，不能只报准确率 |
| 7 | 能不能说预测受伤 | 7 支持，8、9 不支持；25 校正后也没有显著差异 | 风险因素不等于预测损伤，不设"危险阈值" |
| 8 | 实验室结果能否搬到球场 | 27、28 都发现青少年女球员在实验室和球场上的动作有差别 | 我们的标准化动作结果不能推广到比赛 |
| 9 | "左右剪切""磨损预警" | 文献讲的是膝外翻、胫骨内旋和**向前**剪切；没找到护膝能测磨损的依据 | 两个说法都不用 |

## 适用性一览（先看年龄和场景）

适用性是 AI 按"青少年 + 足球 + 变向或落地"判断的，**高**=三项基本对上，**中**=对上两项，**低**=只能作原理或背景。"未核到"表示 AI 看到的内容里没有。

| 条 | 对象与年龄 | 传感器或测量 | 实验条件 | 适用性 |
|---|---|---|---|---|
| 1 | 意大利成年职业男足，134 例 | 比赛录像 | 真实比赛 | 中 |
| 2 | 卡塔尔成年职业男足，15 例 | 比赛录像，角度目测 | 真实比赛 | 中 |
| 3 | 综述 23 篇，多为健康团队项目运动员；年龄未核到 | 三维动作捕捉加测力台 | 实验室，110° 以内变向 | 中 |
| 4 | 尸体膝 15 个，平均 70.4 岁 | 韧带应变计 | 离体，屈膝 15° | 低 |
| 5 | 尸体下肢 19 个，平均 45 岁 | 韧带应变计 | 离体，屈膝 25° | 低 |
| 6 | 31 名运动员，平均 23.1 岁 | 光学动捕、测力台加模型 | 人工草皮，90° 变向和减速 | 中 |
| 7 | 205 名女运动员；年龄未核到 | 落地时的三维膝力学（仅摘要） | 跳落 | 中 |
| 8 | 710 名女子精英足球、手球，平均 21 岁 | 光学动捕加测力台 | 30 cm 跳落 | 中 |
| 9 | 756 名女子精英手球、足球，平均 20.8 岁 | 光学动捕加测力台 | 实验室变向 | 中 |
| 10 | 美国高中运动员，多个项目 | 伤病登记，无传感器 | 训练和比赛 | 中 |
| 11 | 儿童青少年综述 | 无 | 临床综述 | 低 |
| 12 | 丹麦 U17 男足 15–17 岁；综述 10–18 岁 | 问卷、伤病登记 | 一个赛季 | 中（背景） |
| 13 | 女子足球、手球，平均 16.9 岁 | 光学动捕、测力台、肌电 | 实验室侧切 | 高（但全为女性） |
| 14 | 7–13 岁足球，3,895 人 | 伤病登记 | 热身随机试验 | 中（背景） |
| 15 | 女子手球，平均 16.7 岁 | 光学动捕加测力台 | 实验室变向，动作后反馈 | 中 |
| 16 | 30 人；年龄未核到 | IMU（位置未核到）加震动 | 步行再训练 | 低 |
| 17 | 14 名健康人；年龄未核到 | 大腿、小腿共 4 个 IMU | 双脚、单脚跳落和变向 | 中 |
| 18 | 30 名健康成人，平均 31 岁 | 大腿、小腿 IMU（Xsens DOT），比较固定方式 | 跑步机步行 | 低 |
| 19 | 10 名男性足球爱好者，招募者平均 22.4 岁 | 5 个 IMU：双大腿、双小腿、骨盆 | 蹲、跳、跑、传球、射门 | 中 |
| 20 | 2 名健康人；年龄未写明 | 护膝上 3 个织物电容传感器 | 屈伸、走、跑、蹲 | 低 |
| 21 | 4 名疑似 ACL 撕裂者；年龄未写明 | 3 个拉伸传感器加 2 个 IMU | 医生做的膝松弛检查 | 低 |
| 22 | 14 名健康成人，平均 30.8 岁 | 3 个 IMU：骶部、大腿、小腿 | 单腿蹲 | 低 |
| 23 | 综述（年龄未核到）；意大利女职业球员 20–31 岁 | 动作捕捉 | 疲劳后侧切；180° 折返 | 中 |
| 24 | 22–26 岁健康人；女大学生运动员平均 19.6 岁 | 动作测试 | 变向敏捷；跳落 | 低 |
| **25** | 加拿大 U15–U17 足球，平均 16.4 岁，男女 | 双侧小腿各 1 个 IMU，200 Hz | 室内，90°、135° 变向和 180° 折返 | **高** |
| **26** | 意大利男足 10–11 岁，18 人 | 7 个 IMU：双脚、小腿、大腿、腰 | 球场，竖跳、敏捷梯、90° 变向 | **高**（年龄偏小） |
| **27** | 女足，平均 14.9 岁，24 人 | Xsens 惯性动捕；实验室另有光学动捕 | 实验室、球场练习和 11 对 11 | **高** |
| **28** | 女足，平均 14.9 岁，28 人 | Xsens Link 惯性动捕 | 同上三种场景 | **高** |
| **29** | 27 人；年龄未核到 | IMU 系统，型号未核到 | 五种变向和落地动作 | 中 |
| **30** | 34 名运动员，平均 22.8 岁 | 全身 15 个 IMU，对照光学动捕 | 跳落、急停、90° 变向 | 中 |
| **31** | 19 名男性场地球类运动员，18–35 岁 | 每条腿大腿外侧、小腿远端各 1 个 | 双脚、单脚跳落和 90° 变向 | 中 |
| **32** | 英超俱乐部青训，U18 和 U23 比赛 | 背部 1 个（含 GPS） | 真实比赛，录像人工标注 | **高** |
| **33** | 综述 18 篇，13–28 岁 | 多为录像或动作捕捉 | 跳跃落地 | 中 |
| **34** | 西班牙男足 223 人，平均 14.0 岁 | 两台 2D 摄像机 | 跳落、团身跳 | **高**（无 IMU） |
| **35** | 英国职业俱乐部 U17、U18 男足，19 人 | 三台高速摄像机人工评分 | 70° 侧切 | **高**（无 IMU） |
| **36** | ACL 重建后约 10 个月，平均约 15 岁，34 人 | 大腿、小腿 IMU | 单脚跳、急停、45° 变向 | 中（术后人群） |
| **37** | 8 名成人，平均 29 岁 | 大腿外侧、小腿内侧各 1 个，双腿 | 30 cm 双脚跳落 | 中 |
| **38** | 美国高中运动员 14–18 岁，34 名受伤者 | 手环 | 日常佩戴 | 低（佩戴参考） |
| **39** | 24 名青少年女子体操运动员 | Kinect 体感相机 | 31 cm 跳落训练四周 | 中 |

---

## 一、足球里膝伤怎么发生

### 1. 职业男足 134 例 ACL 损伤视频分析 [全文页]
- Della Villa F 等，2020，British Journal of Sports Medicine 54(23)。DOI 10.1136/bjsports-2019-101247
- 链接：[期刊页](https://bjsm.bmj.com/content/early/2020/06/19/bjsports-2019-101247) · [书目与摘要](https://cris.unibo.it/handle/11585/799960)
- 原文写明：88% 的损伤没有膝部直接接触；膝外翻负荷是主要模式。
- 原文摘录："Knee valgus loading (n=83, 81%) was the dominant injury pattern"
- 局限：意大利成年职业男球员，不是青少年；研究的是 ACL，不是半月板。
- 我们的推断：可以支撑"膝内扣值得在训练里关注"，不能推出青少年的比例。
- 核对：待队员核对

### 2. 卡塔尔职业联赛 15 例 ACL 损伤视频分析 [全文页]
- Rekik RN 等，2023，Biology of Sport 40(2):575–586。DOI 10.5114/biolsport.2023.118024
- 链接：[PMC10108748](https://pmc.ncbi.nlm.nih.gov/articles/PMC10108748/)
- 原文写明：约三分之二病例出现膝外翻；最常见情境是逼抢（6/15）。
- 原文摘录："A knee valgus mechanism was observed in two-thirds of the cases"
- 局限：只有 15 例，成年男性，角度靠肉眼估计。
- 核对：待队员核对

### 3. 变向动作与膝负荷的系统综述 [全文页]
- Donelon TA 等，2020，Sports Medicine - Open 6:53。DOI 10.1186/s40798-020-00276-5
- 链接：[PMC7606399](https://pmc.ncbi.nlm.nih.gov/articles/PMC7606399)
- 原文写明：汇总 30°–110° 变向中哪些技术因素会增大膝外展力矩；膝接近伸直时向前剪切力增大；作者认为这些技术问题可以通过训练和反馈改变。
- 原文摘录："A knee valgus position is problematic, by placing the knee more medial to the GRF vector"
- 局限：作者说明 110°–180° 变向的证据不足，动作库若含折返要注意。
- 我们的推断：可以用来选动作库（角度、落脚位置）。
- 核对：待队员核对

## 二、膝内扣加扭转为什么受关注

### 4. 旋转着地时什么在拉扯 ACL [全文页]
- Oh YK 等，2012，American Journal of Sports Medicine 40(3):574–583。DOI 10.1177/0363546511432544
- 链接：[PMC4800974](https://pmc.ncbi.nlm.nih.gov/articles/PMC4800974)
- 原文写明：15 个尸体膝加模型；胫骨内旋力矩加膝外翻力矩是最不利的组合。
- 原文摘录："An internal tibial torque combined with a knee valgus moment is the worst-case ACL loading condition."
- 局限：离体实验，供体平均 70.4 岁；测的是韧带应变，不是皮肤或面料应变。
- 我们的推断：只能说明内扣和扭转为什么受关注，**不能**证明我们的识别规则有效。
- 核对：待队员核对

### 5. 外翻与胫骨旋转的耦合 [全文页]
- Kiapour AM 等，2015，Journal of Biomechanics 48(10):1745–1751。DOI 10.1016/j.jbiomech.2015.05.017
- 链接：[PMC4492862](https://pmc.ncbi.nlm.nih.gov/articles/PMC4492862)
- 原文写明：19 个尸体下肢，外翻力矩和胫骨内旋力矩都会显著增大 ACL 应变。
- 原文摘录："Valgus torque significantly increased knee valgus rotation and ACL strain (p<0.02)"
- 局限：准静态离体实验，固定屈膝 25°。
- 核对：待队员核对

### 6. 90° 变向时的膝关节接触力 [全文页]
- Cassiolas G 等，2023，Bioengineering 10(2):179（期刊名和卷期由 DOI 和文中图片编号推断）。DOI 10.3390/bioengineering10020179
- 链接：[PMC9952676](https://pmc.ncbi.nlm.nih.gov/articles/PMC9952676)
- 原文写明：31 名运动员做 90° 变向和减速，用动作捕捉加模型估算；初始制动阶段外侧间室受力明显上升。
- 原文摘录："loading imbalance in knee compartments determines overstress in articular soft tissues (ligaments and cartilage)"
- 局限：没有报告半月板负荷，力是模型估算值。
- 核对：待队员核对

## 三、膝外翻能不能预测受伤（结论有争议，正反都要写）

### 7. 支持：落地时膝外翻更大的人后来更易伤 [仅摘要]
- Hewett TE 等，2005，American Journal of Sports Medicine 33(4):492–501。DOI 10.1177/0363546504269591
- 链接：[机构库书目与摘要](https://engagedscholarship.csuohio.edu/enme_facpub/212)
- 原文写明：205 名女运动员中 9 人后来 ACL 断裂；伤者落地时膝外展力矩是未伤者的 2.5 倍。
- 原文摘录："Knee abduction angle (P < .05) at landing was 8° greater"
- 局限：只有 9 例受伤；女性；动作是跳落，不是变向。
- 核对：待队员核对

### 8. 反对：垂直跳落测试不适合筛查 [全文页]
- Krosshaug T 等，2016，American Journal of Sports Medicine 44:874–883。DOI 10.1177/0363546515625048
- 链接：[书目页](https://nih.brage.unit.no/nih-xmlui/handle/11250/2394616) · [PDF](https://nih.brage.unit.no/nih-xmlui/bitstream/handle/11250/2394616/KrosshaugAmJSportMed2016.pdf?sequence=1)
- 原文写明：710 名女子精英足球和手球运动员；只有膝内移与受伤有关（OR 1.40），但区分能力差（AUC 0.6）。
- 原文摘录："the VDJ cannot be used as a screening test to predict ACL injuries"
- 核对：待队员核对

### 9. 反对：变向时的膝力学与二次 ACL 损伤无关 [全文页]
- Mausehund L、Krosshaug T，2024，American Journal of Sports Medicine 52(5):1209–1219。DOI 10.1177/03635465241234255
- 链接：[PMC10986153](https://pmc.ncbi.nlm.nih.gov/articles/PMC10986153/)
- 原文写明：756 名女子精英手球和足球运动员，随访 8 年。
- 原文摘录："None of the 7 knee-specific biomechanical variables was associated with future secondary ACL injury."
- 局限：这句只针对**二次**损伤，不能写成"与首次受伤无关"。
- 我们的推断：7、8、9 合起来看，我们不能说"越线就会受伤"。
- 核对：待队员核对

## 四、青少年与半月板

### 10. 美国高中运动员半月板损伤 [全文页]
- Mitchell J 等，2015 在线，Knee Surgery, Sports Traumatology, Arthroscopy 24(3):715–722。DOI 10.1007/s00167-015-3814-2
- 链接：[PMC5189670](https://pmc.ncbi.nlm.nih.gov/articles/PMC5189670)
- 原文写明：共 1,082 例半月板损伤；最常见的具体动作是绕着踩实的脚旋转（或内翻），在足球里占男生 41.2%、女生 34.8%。
- 原文摘录："Rotation around a planted foot/inversion was the most common specific action causing injury overall."
- 局限：美国高中数据；原文没有用"变向（cutting）"这个词。
- 我们的推断：这是目前与"足球 + 青少年 + 扭转 + 半月板"最贴近的一篇。
- 核对：待队员核对

### 11. 儿童青少年半月板损伤综述 [全文页]
- Asokan A 等，2023，Journal of Children's Orthopaedics 17(1):70–75。DOI 10.1177/18632521221149056
- 链接：[PMC9900019](https://pmc.ncbi.nlm.nih.gov/articles/PMC9900019)
- 原文写明：半月板在屈膝受力又突然扭转时容易受伤；长期看，撕裂与软骨退变和早期关节炎有关。
- 原文摘录："The menisci are particularly susceptible to injury during pivoting activities"
- 局限：说的是**撕裂之后**的退变，不是"日常变向会慢慢磨损"。
- 核对：待队员核对

### 12. 青少年球员膝伤有多常见 [全文页，两篇]
- Andersen TR 等，2023，Frontiers in Sports and Active Living 5:1250223。[PMC10757927](https://pmc.ncbi.nlm.nih.gov/articles/PMC10757927)
  - 原文写明：223 名丹麦精英 U17 男球员，一个赛季。摘录："knee injuries had the highest burden (20.86 days lost/1,000 h)"
- Ayoub A 等，2025，Int J Environ Res Public Health 22(9):1388，DOI 10.3390/ijerph22091388。[PMC12470140](https://pmc.ncbi.nlm.nih.gov/articles/PMC12470140)
  - 原文写明：10–18 岁球员过劳性损伤综述。摘录："with the knee and ankle being the most commonly affected sites"
- 局限：都不是中国数据，不能写成我校或国内情况。
- 核对：待队员核对

### 13. 青少年女运动员首次 ACL 损伤的风险因素 [全文页]
- Zebis MK 等，2022，Knee Surgery, Sports Traumatology, Arthroscopy 30:1341–1351。DOI 10.1007/s00167-021-06595-8
- 链接：[Springer](https://link.springer.com/article/10.1007/s00167-021-06595-8)
- 原文写明：90 名青少年女子精英足球和手球运动员，两年内 9 例首次 ACL 损伤；侧切触地时膝内旋更大是四个相关因素之一。
- 原文摘录："Four distinct ACL injury risk factors related to the side-cutting manoeuvre were identified."
- 局限：只有 9 例，全是女性。
- 核对：待队员核对

## 五、训练干预和反馈

### 14. "11+ Kids" 热身计划的随机对照试验 [全文页]
- Rössler R 等，2018，Sports Medicine 48(6):1493–1504。DOI 10.1007/s40279-017-0834-8
- 链接：[PMC5948238](https://pmc.ncbi.nlm.nih.gov/articles/PMC5948238)
- 原文写明：3,895 名 7–13 岁球员，总体受伤率降低 48%。单看膝伤 HR 0.47，但 95% CI 0.19–1.13 包含 1，**膝伤单项不显著**。
- 原文摘录："‘11+ Kids’ is efficacious in reducing injuries in children’s football."
- 我们的推断：有试验证据的是热身训练，不是护膝。护膝应写成配合训练，不替代热身。
- 核对：待队员核对

### 15. 变向时的个体化技术反馈 [全文页]
- Bill K 等，2024，International Journal of Sports Physical Therapy 19(5):535–547。DOI 10.26603/001c.116274
- 链接：[PMC11065769](https://pmc.ncbi.nlm.nih.gov/articles/PMC11065769)
- 原文写明：48 名女子手球运动员（平均 16.7 岁）；针对膝外翻给反馈后，膝外展力矩峰值平均降低 17.1%。
- 原文摘录："non-contact ACL tears occur rapidly, typically within 40 milliseconds after initial contact"
- 局限：反馈是动作后的图像加口头说明，**不是震动**；没测长期保持。
- 我们的推断：检测、马达启动和人的反应加起来很难赶在 40 毫秒内（没有查文献，是推断），所以反馈应当用来改下一次动作，见第 33 条。
- 核对：待队员核对

### 16. 传感器误差会影响震动提示的效果 [仅摘要]
- Rokhmanova N 等，2024，IEEE Trans. Neural Systems and Rehabilitation Engineering 32:1005–1012。DOI 10.1109/TNSRE.2024.3365204
- 链接：[作者机构页](https://is.mpg.de/publications/rokhmanova24-tnsre-accuracy)
- 原文写明：30 人用 IMU 加震动学习内八步态；IMU 误差大的人对提示的错误反应更多、学得更慢，只有误差小的人好于口头指导组。
- 原文摘录："The accuracy of IMU-based kinematics has a cascading effect on feedback."
- 局限：是走路，不是变向。
- 核对：待队员核对

## 六、IMU 和织物应变能测到什么程度

### 17. IMU 测落地和变向时的膝角度 [仅摘要]
- 作者名在抓取的页面上没有显示，**待队员补**；2021，Journal of Biomechanics 124:110549。DOI 10.1016/j.jbiomech.2021.110549
- 链接：[PubMed 34167019](https://pubmed.ncbi.nlm.nih.gov/34167019/)
- 原文写明（转述摘要）：14 名健康人，大腿和小腿都戴 IMU，全程误差为屈膝 1.07°、外展 2.87°、内旋 2.64°；初始姿态的准确性对外展和旋转影响很大。
- 我们的推断：每次佩戴后的静止标定不能省。这篇的外展误差比 29、37 小，算法和条件不同，不能直接当成我们能达到的精度。
- 核对：待队员核对

### 18. 固定方式对 IMU 误差的影响 [全文页]
- Weber JG 等，2024，Bioengineering 11(10):976（期刊名和卷期由 DOI 和文中图片编号推断）。DOI 10.3390/bioengineering11100976
- 链接：[PMC11505205](https://pmc.ncbi.nlm.nih.gov/articles/PMC11505205/)
- 原文写明：30 人 40 膝，跑步机走路；直接贴皮肤的原始误差外展 3.9°、旋转 6.5°，用绑带支架固定时更小。
- 原文摘录："skin-mounted IMU-based angles displayed mean root-mean-square errors (RMSEs) up to 6.5°"
- 局限：是走路，变向时的误差要另测。
- 我们的推断：护膝会滑动，固定方式要单独试并记录。
- 核对：待队员核对

### 19. 足球动作中的 IMU 误差 [全文页]
- Kamstra H 等，2022，Sensors 22(24):9765。DOI 10.3390/s22249765
- 链接：[PMC9782389](https://pmc.ncbi.nlm.nih.gov/articles/PMC9782389)
- 原文写明：10 名男性的有效数据；各部位平均误差 3.8–9.1 度，射门时右大腿瞬时误差最高 34.4 度。
- 局限：报告的是身体节段误差，不是膝角度。
- 我们的推断：越剧烈的动作误差越大，误报要如实统计。
- 核对：待队员核对

### 20. 织物电容应变护膝 [全文页]
- Totaro M 等，2017，Sensors 17(10):2314。DOI 10.3390/s17102314
- 链接：[PMC5677432](https://pmc.ncbi.nlm.nih.gov/articles/PMC5677432)
- 原文写明：市售护膝上装三个应变传感器（髌骨上一个，两侧各一个），测屈伸误差小于 4°；**膝旋转和内收外展列为以后的工作**。
- 原文摘录："The tests were performed using two healthy subjects; hence at this stage results do not offer statistical meaning."
- 我们的推断：两侧布置传感器可行，但屈膝本身也会改变两侧应变，标定时要分开"单纯屈膝"和"内扣/扭转"。
- 核对：待队员核对

### 21. 拉伸传感器加两个 IMU 的护具 [全文页]
- Bellitti P 等，2022，Sensors 22:5815。DOI 10.3390/s22155815
- 链接：[PDF](https://pdfs.semanticscholar.org/a7d0/ec21afb3aef022ffe8de4d1e0f17e3fcf617.pdf)
- 原文写明：三个拉伸传感器加大腿、小腿各一个 IMU，用于测膝松弛度；4 名受试者。被动屈伸测试中内外旋的归一化误差为 32%，作者说这影响数据有效性。
- 原文摘录："further clinical validation is necessary"
- 局限：用途是医学检查，与我们的训练用途不同。
- 我们的推断：这是与"应变 + IMU"最接近的先例，也说明旋转最难测。
- 核对：待队员核对

### 22. 三个 IMU 判断单腿蹲的膝内扣 [全文页]
- Kianifar R 等，2017，IEEE J. Translational Engineering in Health and Medicine 5:2100213。DOI 10.1109/JTEHM.2017.2736559
- 链接：[PMC5706595](https://pmc.ncbi.nlm.nih.gov/articles/PMC5706595)
- 原文写明：14 人，后腰、大腿、小腿各一个 IMU；"好/差"两类对新受试者准确率约 90%，分三类时降到约 60%。
- 我们的推断：说明多个 IMU 可以给动作分类，但结果不能搬到变向。**不要为此让参加者故意膝内扣**，validation.md 已删去这类动作。
- 核对：待队员核对

## 七、疲劳与普通护膝

### 23. 疲劳是否让动作变危险 [全文页，两篇]
- Benjaminse A 等，2019，Sports Medicine 49:565–586，DOI 10.1007/s40279-019-01052-6。[Springer](https://link.springer.com/article/10.1007/s40279-019-01052-6)
  - 原文写明：疲劳后侧切触地时屈膝角度变小；涉及侧切的研究只有 4 篇。
- Zago M 等，2021，Frontiers in Bioengineering and Biotechnology 9:666841，DOI 10.3389/fbioe.2021.666841。[PMC8287513](https://pmc.ncbi.nlm.nih.gov/articles/PMC8287513)
  - 原文写明：20 名意大利女子职业球员反复折返，反应因人而异，只有 5 人膝外翻力矩增大。摘录："ranging from protective to potentially dangerous behaviors"
- 我们的推断：不能写"疲劳后内扣一定变大"，也没有依据支持"后半程收紧阈值"。
- 核对：待队员核对

### 24. 普通护膝和压缩护具的作用 [一篇仅摘要，一篇全文页]
- Bodendorfer BM 等，2019，Physical Therapy in Sport 39:23–31，DOI 10.1016/j.ptsp.2019.05.007。[机构库摘要](https://iro.uiowa.edu/esploro/outputs/journalArticle/Do-neoprene-sleeves-and-prophylactic-knee/9984945078502771)（仅摘要）
  - 原文写明：10 名健康人；氯丁橡胶护膝改善神经肌肉控制，不影响变向敏捷。摘录："There was no difference in cutting agility for either group"
- Zamporri J、Aguinaldo A，2018，Orthopaedic Journal of Sports Medicine 6(8)，DOI 10.1177/2325967118789955。[PMC6096693](https://pmc.ncbi.nlm.nih.gov/articles/PMC6096693)（全文页）
  - 原文写明：23 名女大学生运动员，一款压缩服装没有显著改变膝外翻峰值。
- 我们的推断：不要写"普通护膝完全没用"，可以写"不能记录，也不会提醒"。
- 核对：待队员核对

---

## 八、青少年足球中的 IMU 研究（第二版新增）

### 25. 青少年球员变向时的小腿 IMU [全文页]
- Alanen AM 等，2023，Biomechanics 3(1):155–165。DOI 10.3390/biomechanics3010014
- 链接：[MDPI](https://www.mdpi.com/2673-7078/3/1/14)
- 原文写明：32 名 U15–U17 球员，比较受伤和未受伤球员小腿加速度峰值在赛季中的变化。校正多重比较后，差异**不再显著**（正文说的“显著”用的是校正前的 p 值，校正后为 0.14 和 0.5，见原文表 2）；同一人多次测试的波动很大。
- 局限：没有评估发育程度，没有控制助跑速度，受伤组小而杂。
- 我们的推断：与本项目最接近。它提示我们要记录速度，并报告同一人的重复波动，不能用一个峰值判断风险。
- 核对：待队员核对

### 26. 10–11 岁男球员的球场动作 [全文页]
- Di Paolo S 等，2021，Sensors 21(13):4371。DOI 10.3390/s21134371
- 链接：[PMC8271557](https://pmc.ncbi.nlm.nih.gov/articles/PMC8271557)
- 原文写明：7 个 IMU 测 18 名球员的下肢动作，比较协调性好与差的两组。文中引用的先前验证显示，屈伸方向的归一化误差为 8–14%，内扣和旋转方向为 20–43%。
- 局限：只有一支球队，只测一次，没有做足球动作的现场验证。
- 核对：待队员核对

### 27. 实验室里的"高风险"动作在比赛中不一定看得出 [全文页]
- Di Paolo S 等，2023，Sensors 23(4):2176。DOI 10.3390/s23042176
- 链接：[PMC9961558](https://pmc.ncbi.nlm.nih.gov/articles/PMC9961558)
- 原文摘录："in-lab injury risk screening may lack ecological validity"
- 局限：全为女性；高风险组只有 4 人。
- 我们的推断：直接支持评审意见中"风险因素不等于预测损伤"。
- 核对：待队员核对

### 28. 实验室与球场变向动作的差别 [仅摘要]
- Di Paolo S 等，2023，European Journal of Sport Science 23(5):859–868。DOI 10.1080/17461391.2022.2064771
- 链接：[PubMed 35400311](https://pubmed.ncbi.nlm.nih.gov/35400311/)
- 标题：Comparing lab and field agility kinematics in young talented female football players: Implications for ACL injury prevention（作者和标题来自[图书馆目录页](https://searchworks.jioinstitute.edu.in/articles/edsair__edsair.doi.dedup.....3f8f64ad2f9e7f26dbff55dfaa1333d2)）
- 原文写明（转述摘要）：28 名女球员在球场上的屈伸活动范围更小，落地和承重阶段差别最大。
- 核对：待队员核对

## 九、两个 IMU 能测到什么（第二版新增）

### 29. IMU 不建议用来估计膝内扣方向的角度 [仅摘要]
- Chia L 等，2021，Journal of Electromyography and Kinesiology 60:102589。DOI 在页面上没有显示，待队员补
- 链接：[作者机构页](https://researchers.mq.edu.au/en/publications/evaluating-the-validity-and-reliability-of-inertial-measurement-u-2/) · [ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S1050641121000766)
- 原文写明（转述摘要）：27 人、五种变向和落地动作；建议用于变向时膝屈伸范围，**不建议**用于膝额状面（内扣方向）估计。
- 原文摘录："task-, joint-, and plane-dependent"
- 我们的推断：这是"不报告内扣角度"最直接的依据，应优先读原文。
- 核对：待队员核对

### 30. 全身惯性动捕在跳落和变向中的一致性 [全文页]
- Di Paolo S 等，2021，Sensors 21(7):2331。DOI 10.3390/s21072331
- 链接：[PMC8037754](https://pmc.ncbi.nlm.nih.gov/articles/PMC8037754)
- 原文摘录："An excellent agreement (r > 0.94, CMC > 0.96) was found for knee and hip sagittal plane kinematics in all the movements."
- 局限：用了 15 个传感器和商业算法，都是健康成人；内扣和旋转方向的一致性只是"一般到很好"。
- 我们的推断：支持测屈膝，但我们只有两个传感器，精度要自己测。
- 核对：待队员核对

### 31. 大腿和小腿角速度能代表什么 [全文页]
- Jones HSR 等，2022，Sensors 22(23):9286（期刊名和卷期由 DOI 和文中图片编号推断）。DOI 10.3390/s22239286
- 链接：[PMC9740759](https://pmc.ncbi.nlm.nih.gov/articles/PMC9740759/)
- 原文写明：小腿角速度曲线下面积与膝活动范围相关性强（双脚跳落 0.774，90° 变向 0.704）；变向时与膝力矩变化的相关**不显著**。小腿比大腿的相关性更强。
- 局限：全为男性，在实验室做；制动阶段靠测力台划分，球场上没有。
- 我们的推断：可以把小腿角速度当主要特征，但不能说它代表关节负荷。
- 核对：待队员核对

### 32. 用一个 IMU 自动识别足球比赛中的变向 [全文页]
- Reilly B 等，2021，Sensors 21(14):4625。DOI 10.3390/s21144625
- 链接：[PMC8309627](https://pmc.ncbi.nlm.nih.gov/articles/PMC8309627)
- 原文写明：随机森林识别 45° 以上变向，灵敏度 0.941、特异度 0.772；阈值调高后两项都是 0.889。用录像人工标注作对照。作者估计默认阈值下每半场变向次数会多报约 89%。
- 局限：传感器在背部；每 2.5 秒只算一次变向；数据来自一家俱乐部。
- 我们的推断：录像人工标注是可行的对照方法，与 validation.md 一致。
- 核对：待队员核对

### 36. 青少年术后球员的大腿、小腿加速度 [仅摘要]
- Butler L 等，2025，Clinical Biomechanics 124:106485。DOI 10.1016/j.clinbiomech.2025.106485
- 链接：[ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0268003325000579)
- 原文写明（转述摘要）：34 名平均约 15 岁的 ACL 重建者，大腿和小腿加速度与膝外展力矩**中等**相关。
- 局限：术后人群，不代表健康球员；"相关"不等于能算出力矩。
- 核对：待队员核对

### 37. 每条腿两个 IMU 测双脚跳落 [全文页]
- Ajdaroski M 等，2020，Sensors 20(6):1747。DOI 10.3390/s20061747
- 链接：[PMC7147162](https://pmc.ncbi.nlm.nih.gov/articles/PMC7147162)
- 原文写明：屈伸误差 8.11°（相关 0.58），内扣方向 4.61°（相关仅 0.25），旋转 4.60°（相关 0.49）。
- 原文摘录："Wearable sensors cannot be rigidly fixed to the bone and motion artifact may have occurred."
- 局限：8 名成人。
- 我们的推断：传感器位置与我们首选的方案最像，说明屈膝角度也不能当精确值。
- 核对：待队员核对

## 十、反馈方式、落地动作和佩戴（第二版新增）

### 33. 跳跃落地训练中，哪种反馈更有用 [全文页]
- Armitano CN 等，2018，Journal of Athletic Training 53(9):844–859。DOI 10.4085/1062-6050-320-17
- 链接：[PMC6208302](https://pmc.ncbi.nlm.nih.gov/articles/PMC6208302)
- 原文写明：18 篇研究的综述；动作后反馈加上动作提示，保持效果最好，再加同步反馈没有明确好处。
- 原文摘录："difficult for athletes to use concurrent augmented feedback to learn changes in a rapid movement"
- 局限：只有 7 篇测了保持效果；没有研究检验比赛中的效果，也没有证明减少受伤。
- 引用注意：“快速动作中很难利用同步反馈”只是由其中**两项**研究得出；保持最好的是“动作提示加动作后反馈”的组合，不能写成“动作后反馈单独就最好”。
- 我们的推断：支持以训练后复盘为主。但这里的"动作后"多指**每次动作后马上**，不是整场训练后，两者不能画等号。
- 核对：待队员核对

### 39. 反例：实时反馈也可能改善落地 [仅摘要]
- Nyman E、Armstrong CW，2015，Clinical Biomechanics 30(9):988–994。DOI 10.1016/j.clinbiomech.2015.06.018
- 链接：[ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0268003315001825)
- 原文写明（转述摘要）：24 名青少年女子体操运动员，四周实时**视觉**反馈后，落地屈膝和两膝间距比对照组改善更多。
- 我们的推断：不能写"实时反馈没用"，只能写"我们没有验证过，所以先不用"。
- 核对：待队员核对

### 34. 青少年男球员的落地动作 [全文页]
- Robles-Palazón FJ 等，2021，Physical Therapy in Sport 50:206–216。DOI 10.1016/j.ptsp.2021.05.009
- 链接：[作者机构 PDF](https://digitum.um.es/digitum/bitstream/10201/139073/1/Robles-Palaz%c3%b3n%20et%20al.%20%282021%29.pdf) · [ScienceDirect](https://www.sciencedirect.com/science/article/pii/S1466853X21000900)
- 原文写明：223 人，普通摄像机测量；团身跳中发育较早阶段的球员膝外翻更大，双脚跳落没有明显的发育差异。两种动作的结果相关性低。
- 局限：2D 录像，没有与三维动作捕捉对照。
- 我们的推断：双脚跳落受发育差异影响可能较小，适合作第二动作。结果不能由落地推到变向。
- 核对：待队员核对

### 35. 用录像给变向动作打分（CMAS） [全文页]
- Dos'Santos T 等，2019，Sports 7(9):205。DOI 10.3390/sports7090205
- 链接：[PMC6783855](https://pmc.ncbi.nlm.nih.gov/articles/PMC6783855)
- 原文写明：U17 球员做六周变向技术训练；用录像评分，评分者之间一致性 ICC 0.917。文中引用先前研究，称评分与膝外展力矩峰值相关 0.633–0.796。
- 局限：三台 100 Hz 摄像机，70° 变向，分析人数 8 对 11。
- 我们的推断：录像评分既是可参考的教练评价方法，也是我们最便宜的"竞品"，见 competitors.md。评分要由受过训练的人做。
- 核对：待队员核对

### 38. 高中运动员愿不愿意一直戴设备 [全文页]
- Ransom D 等，2025，JMIR Formative Research 9:e54630。DOI 10.2196/54630
- 链接：[PMC12180680](https://pmc.ncbi.nlm.nih.gov/articles/PMC12180680/)
- 原文写明：34 名受伤的高中生戴手环，每日佩戴率中位数 93%–95%，随时间下降。
- 原文摘录："most contact and collision sports limit arm and wrist accessories during practice and competition due to safety precautions."
- 我们的推断：装置能不能在训练中戴，要先问教练。
- 核对：待队员核对

---

## 数据库检索情况（如实记录）

AI 是用通用网页搜索找到论文，再逐条打开，**没有在下列任何一个数据库里做过正式检索**。报告里不能写"我们系统检索了这些数据库"，除非队员自己检索过。

| 平台 | AI 这边的情况 | 留给队员的检索词 |
|---|---|---|
| PubMed / PMC | 能打开单篇文章，部分页面遇到验证 | `(soccer OR football) AND (youth OR adolescent) AND ("change of direction" OR cutting) AND (IMU OR "inertial sensor")` |
| ScienceDirect | 部分摘要页能打开，检索页要求登录 | `youth soccer inertial sensor cutting landing knee` |
| IEEE Xplore | 检索页和单篇页面都没有读到内容 | `("inertial measurement unit") AND (knee OR shank) AND ("change of direction" OR landing)` |
| Google Scholar | 不允许自动访问 | 搜第 25、29、32 条的标题，再点"被引用次数"找更新的研究 |
| 中国知网 | 不允许自动访问 | `青少年 足球 变向 膝关节`；`惯性传感器 动作识别 足球`；`膝外翻 落地 青少年` |
| Web of Science、SPORTDiscus | 没有尝试，通常要机构账号 | 用 PubMed 那一条，并按年龄和项目筛选 |

检索时每篇记五项：年龄、传感器位置和数量、动作和场地、对照方法、局限。

**建议队员在 IEEE Xplore 手动打开的两篇（AI 只看到标题）：**
[球员场上步态和跳跃的 IMU 验证](https://ieeexplore.ieee.org/document/11336169/) · [实时步态监测护膝](https://ieeexplore.ieee.org/document/11182180/)

## 没找到或没打开的

- 没找到直接验证"护膝内外侧应变差能反映变向扭转"的论文。检索不是穷尽的，不能写成"没有人做过"。
- 青少年**男子**球员：找到了落地（34）、录像评分（35）和小腿加速度（25，男女都有）的研究，没找到用三维动作捕捉测其变向膝力学的合适论文。
- 中文文献做了两轮网页检索，没有核实到可用条目，须由队员在知网补查。
- 两篇相关论文只看到标题，未采用：[压阻应变智能护膝估计步幅](https://emerald.com/insight/content/doi/10.1108/IJCST-10-2023-0157)（遇到验证码）、[石墨烯应变阵列测高强度运动膝角度](https://www.sciencedirect.com/science/article/abs/pii/S0263224126026692)（打不开）。后者与我们的做法很近，建议队员手动打开看。
