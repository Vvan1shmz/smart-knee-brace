# 竞品对比表（第二版 · 全部待队员核对）

> 2026-12-27，按评审意见修改。由 AI 核实，队员尚未核对。价格和在售状态会变，引用前重新打开页面。
> "页面写明"来自链接页面，"推断"是 AI 的判断。页面没提到，不等于产品一定没有。
> 本项目是训练辅助，不是医疗器械，也不是比赛装备。装置还没做出来，"本项目"一栏都是目标，不是已有性能。

## 结论：能站得住的改进价值

> **面向青少年足球训练，用少量传感器记录急停变向和双脚落地，训练后给队员和教练一页看得懂的复盘，并公开误报、漏报和佩戴问题。**

| 改进点 | 为什么站得住 | 做到什么才能写进报告 |
|---|---|---|
| **训练后复盘看得懂** | 已查到的动作捕捉产品面向动画或专业分析；综述认为快速动作中很难利用同步反馈（literature.md 第 33 条） | 队员和教练看完能说对内容，按 validation.md 的理解测试记录 |
| **戴得少、戴得快** | 全身惯性动捕要戴 17 个传感器，本项目计划一条腿 2 个 | 实测佩戴用时、滑动毫米数、舒适度 |
| **适应青少年尺寸** | 在 AI 读到的产品页内容里，没看到专门针对青少年腿围和发育差异的说明 | 至少在不同腿围的队员身上试过，写明哪些尺寸不合适 |
| **原型材料成本低** | 计划预算 800 元 | 用真实购买记录计算 |
| **如实公开误差** | 在 AI 读到的产品页内容里，没看到变向识别的误报、漏报数据 | 给出误报率、漏报率、响应时间和人数 |

**前提：** 这些是根据竞品和文献推出来的，**还没有用户访谈支持**。如果队员和教练说不需要复盘，就要改。

**不能当卖点的：**

- "首个"或"只有我们能震动提醒"。KAT 已经有，USF 护膝也在开发。
- "大腿和小腿各一个 IMU"这个配置。研究里早就在用（literature.md 第 17、18、37 条）。
- "比动作捕捉准"。传感器更少，能测的也更少，准确度只会更需要验证。
- "能测膝内扣角度、关节负荷、损伤风险"。见 literature.md 第 29 条。
- "左右应变差"。目前是待验证的探索项。
- 800 元与产品售价直接比大小。800 元只是一套原型的材料预算，不含人工、软件、检测和售后。

## 一、按四个方面比较

| 类别 | 青少年适配 | 反馈方式 | 佩戴便利 | 成本（页面价格） | 能否看到单次变向或落地时的腿部动作 |
|---|---|---|---|---|---|
| 普通弹性护膝 | 所读页面没有专门说明 | 无 | 最方便，套上即可 | 44.99 美元（Bauerfeind） | 不能 |
| GPS 背心 | 所读页面没有专门说明 | 训练后看 App 数据 | 穿一件背心 | 年费 179.99 欧元（Catapult One） | 推断：背部传感器能识别变向（literature.md 第 32 条），但看不到腿 |
| 运动手表 | 训练或比赛可能限制手腕饰物（第 38 条，美国资料） | 手表屏幕和 App | 方便 | 没查 | 页面指标都是跑步整体数据 |
| 压力鞋垫 | 所读页面没有专门说明 | 数据可实时传输 | 放进鞋里 | 页面没写 | 能看足底受力，页面没提膝部 |
| **惯性动作捕捉** | 研究中已用于 10–11 岁和约 15 岁球员（第 26–28 条） | 屏幕上的三维动作和数据，需要人解读 | 6–17 个传感器，见下表 | 449 美元起，专业系统要询价 | **能**，屈伸较可靠，内扣和旋转较弱 |
| **手机录像加评分** | 已用于 U17 球员（第 35 条） | 训练后看录像和分数 | 身上不用戴东西 | 已有手机，成本最低 | **能**，但要人工逐个看，研究用的是三台高速相机 |
| KAT | 没查到 | 实时震动和蜂鸣 | 夹式，约 2×2 英寸 | 没查到 | 能提示膝内扣，准确度没查到 |
| USF 智能护膝 | 没查到 | 计划用震动、声音或 App | 护膝形态 | 未上市 | 开发中 |
| **本项目（目标）** | 按队员腿围调整，记录不合适的情况 | 训练后一页复盘；震动只作可选演示 | 一条腿 2 个 IMU 加护膝 | 材料预算 800 元 | 识别两种动作并估算屈膝变化；不测内扣角度 |

**最难回答的对手是"手机录像加评分"：** 它更便宜，也不用穿戴。本项目要证明的是自动计数更省时间，建议试戴时顺便记下人工看完一段录像用了多久。

## 二、惯性动作捕捉系统（评审意见要求补充）

| 名称 | 页面写明 | 局限（对青少年足球训练） | 与本项目的关系 | 链接 | 核对 |
|---|---|---|---|---|---|
| **Xsens MVN Awinda**（Movella） | 17 个无线传感器，绑带佩戴；60 Hz，延迟 30 毫秒；有运动科学用途；价格要询价 | 推断：全身佩戴和专业软件，不适合日常全队训练 | 准确度参照。约等于专业做法的上限，我们没有条件使用 | [官网](https://www.xsens.com/motion-capture/xsens-mvn-awinda) | 待队员核对 |
| **Xsens DOT / Movella DOT** | 5 个一套，单个 11.2 克；实时最高 60 Hz，记录最高 120 Hz；提供开发工具 | 输出的是传感器数据，页面没提给佩戴者的反馈；一家英国经销商标价 759.09 英镑 | **硬件思路与我们最像**，研究也用它绑在大腿、小腿测膝角度（第 18 条）。差异只在动作识别、复盘和成本 | [官网](https://www.xsens.com/wearables/xsens-dot) · [经销商价格](https://unboundxr.co.uk/b2b/movella-dot-sensor-kit) | 待队员核对 |
| **Perception Neuron 3**（诺亦腾） | 全身套装 17 个传感器加 1 个备用，单个 4.1 克；60 Hz | 页面定位是动画、游戏和直播；价格要询价 | 说明传感器可以做得很小；用途不同 | [官网](https://noitom.com/node/307) · [经销商](https://est-kl.com/perception-neuron-3) | 待队员核对 |
| **索尼 mocopi** | 6 个传感器，单个 8 克，戴在头、腰、手腕和脚踝；用于虚拟形象和视频 | 大腿和小腿上部没有传感器。推断：膝部动作靠算法补出，不适合分析膝 | 价格参照：449 美元（2023 年媒体报道） | [发布报道](https://www.sportsvideo.org/2023/07/06/sony-electronics-announces-mobile-motion-capture-system-mocopi-in-the-u-s-market/) · [价格报道](https://nofilmschool.com/Sony-mocopi-motion-capture-system) | 待队员核对 |

**共同局限：** 惯性系统测内扣和旋转方向都比屈伸方向差（第 26、29 条）。这也是我们的局限，不能写成只有竞品才有。

## 三、计划稿已有的 4 类

| 类别与代表 | 能记什么（页面写明） | 记不到什么 | 链接 | 核对 |
|---|---|---|---|---|
| **1. 普通弹性护膝**：Bauerfeind Sports Compression Knee Support | 不记录数据。写明 15–30 mmHg 压缩、中等支撑，并称改善本体感觉 | 没有提到传感器或电子部件。不要写它"没用"，见第 24 条 | [官网](https://www.bauerfeind.us/knee-sleeve-sports-compression-knee-support/) | 待队员核对 |
| **2. GPS 背心**：Catapult One | 冲刺距离、总距离、最高速度、负荷与强度、热图 | 页面没有列出膝关节指标 | [商店页](https://eu-store.catapultsports.com/products/catapult-one) · [功能说明](https://onesupport.catapultsports.com/hc/en-us/articles/7443837028879-Catapult-One-Overview) | 待队员核对 |
| **3. 运动手表**：Garmin Forerunner 965 | 步频、垂直振幅、触地时间、步长、垂直步幅比；左右触地平衡需要配件 | 没有膝关节指标。**它配合配件能看左右触地平衡**，不能写"手表看不到左右差异" | [官方手册](https://www8.garmin.com/manuals-apac/webhelp/forerunner965/EN-SG/GUID-F57E831F-62E9-465A-B4B5-1FA46EC99F96-1306.html) | 待队员核对 |
| **4a. 压力鞋垫**：Moticon OpenGo | 每只 16 个压力传感器加 6 轴 IMU；总力、压力分布、步长、跳跃时长等 | 页面没有提到膝部指标 | [官网](https://www.moticon.de/opengo/sensor-insoles) · [规格](https://www.moticon.de/insole3-specs/) | 待队员核对 |
| **4b. 智能护膝**：DonJoy X4 | 活动范围、每日步数，供膝关节置换术后患者使用 | 报道没有提到运动动作识别。用户不是运动员 | [2018 年报道](https://www.beckersspine.com/spinal-tech/djo-launches-the-x4-smart-brace-with-motion-intelligence-4-things-to-know/)（官网页打开是空白） | 待队员核对 |

## 四、形态或反馈与我们最接近的

| 名称 | 页面写明 | 与我们的差别 | 状态 | 链接 | 核对 |
|---|---|---|---|---|---|
| **KAT**（PantherTec，美国） | 夹在大腿和/或小腿，检测膝角度，内扣时立刻"beeps and buzzes"，教练可调阈值；建议每次只练几分钟 | 它做实时提示，我们以训练后复盘为主。它的 App 也能记录动作数据，所以"能记录"不是差异 | 2021 年称仍在为正式上市融资；现在是否在售没查到 | [内扣说明](https://panthertec.helpshift.com/hc/en/3-panthertec-help-center/faq/120-how-can-the-kat-fix-valgus-collapse-1754509911) · [常见问题](https://panthertec.helpshift.com/hc/en/3-panthertec-help-center/section/1-about-the-kat-system) · [2021 年新闻稿](https://www.prnewswire.com/news-releases/start-ups-vibrating-sensors-transform-sports--health-training--seeking-investors-301441194.html) | 待队员核对 |
| **USF 智能护膝**（美国南佛罗里达大学） | 用 AI 识别有 ACL 风险的动作，计划用震动等方式提醒 | 它的目标是风险预测，我们只做动作监测和训练提示 | 2026 年 8 月仍在开发，技术已授权给一家公司 | [USF 官网](https://www.usf.edu/news/2026/usf-researchers-develop-ai-system-that-predicts-acl-injuries-before-they-happen.aspx) · [FOX 13](https://www.fox13news.com/news/usf-researchers-developing-ai-powered-knee-sleeve-help-prevent-acl-injuries) | 待队员核对 |
| **斯坦福 ME327 课程作品** | 护具加电机和震动，提示深蹲深度 | 用于深蹲康复，不测变向 | 2026 年课程作品 | [项目页](https://charm.stanford.edu/ME327/2026-Group12) | 待队员核对 |
| **智能概念护膝**（戴森设计奖参赛） | 测膝部角度、速度、加速度和受力并反馈 | 没看到变向识别或误差数据 | 概念作品 | [项目页](https://www.jamesdysonaward.org/en-CA/2025/project/smart-concept-knee-pads%E6%99%BA%E8%83%BD%E6%A6%82%E5%BF%B5%E6%8A%A4%E8%86%9D) | 待队员核对 |

另有一个自制项目 [Haptic Knee Valgus Correction System](https://www.instructables.com/Haptic-Knee-Valgus-Correction-System)，AI 只读到简介，建议队员手动打开。

## 五、答辩时可能被问到

1. **"为什么不用手机拍？"** 可以答：录像要人工逐个看，我们想自动数出两种动作，再由录像检验准不准。是否真的省时间，要用实测回答。
2. **"和专业动作捕捉比有什么用？"** 可以答：不比准确度。我们只看两种动作、少戴传感器、给训练后的简单复盘。
3. **"能不能预防受伤？"** 答：没有验证过，也不预测受伤，只做动作监测和训练提示。
4. **"为什么不实时提醒？"** 可以答：没验证过的提醒可能干扰运动；综述也认为快速动作中很难利用同步反馈。但有研究得到相反结果，所以留作以后验证。

## 六、没查到的

- Xsens MVN Awinda、Perception Neuron 3 的公开价格；KAT 和 DonJoy X4 目前的在售状态。
- 各产品的最小适用腿围或年龄。上表"没有专门说明"只指 AI 读过的那一页，队员可以看尺码表或问客服。
- 国内同类产品。网页检索没有核实到合适的，**不能写成"国内没有"**，建议队员在电商平台再搜。
