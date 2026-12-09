# 猫叔的AI资讯雷达｜12月9日晚报：MiniMax Code称智能体基准用量减少57%

这是「猫叔的AI资讯雷达」12月9日晚报。

本期由 AI 自动检索、筛选、撰写并附原始信源；时间口径按北京时间晚报窗口归档。

**今晚重点**：MiniMax发布MIT开源编程智能体框架，称其效果仅落后Claude Code不到0.6个百分点，但原始Token用量减少57%。

## 深度简报目录

- MiniMax Code称智能体基准用量减少57%
- 腾讯混元推出更快的智能低模生成模型
- 昆仑万维发布全音频一体化模型SkyAudio
- Sakana AI发布可由智能体自动编写的模拟器

## 快讯预览

- Meshy展示Z-Axis Awards作品，参赛者创作了多种鲜艳手绘风格的游戏世界。
- 量子位报道，AI for Science应用正越来越需要传统超算与智能算力协同运行。
- 微软CEO表示，仅把人才塞进数据中心并不能建立前沿经济体。
- Cloudflare开源Kitesurf浏览器引擎，专为AI智能体设计。
- SACR发现，责任不清和浅层安全检查让企业在应对AI驱动攻击时落后数周。
- Artificial Analysis评测显示，Nanbeige4.3-3B以279分位列小型模型Progress Index第一。
- Manus登上澳大利亚和新西兰App Store榜首后，为新用户提供72小时10万免费额度。
- 微软研究院称，其共有175篇论文入选NeurIPS 2026，覆盖能力、效率与可信AI。
- Berkeley Sky与Arena团队发布HarnessTax，评估编码智能体框架选择如何影响成本和任务成功率。

## 1. MiniMax Code称智能体基准用量减少57%

MiniMax发布MIT开源编程智能体框架，称其效果仅落后Claude Code不到0.6个百分点，但原始Token用量减少57%。

MiniMax发布了采用MIT许可证的MiniMax Code编程智能体框架。公司称，在测试任务中，该框架取得了接近Claude Code的成绩，同时原始Token用量减少57%。

### 它改变了什么

MiniMax Code的重点不只是换用更强模型，而是重做智能体的工具调用层。MiniMax表示，系统使用BM25搜索工具名称、描述和参数，仅在需要时加载工具架构；同时利用稳定提示前缀复用缓存，将多次浏览器操作合并到同一轮，并把网页快照压缩为可操作元素。

在公司公布的对比中，MiniMax Code比Claude Code少使用57.1%的原始Token，得分为57.59%，Claude Code为58.18%，两者差距不到0.6个百分点。测试覆盖编程和代码仓库任务，并比较了多个智能体框架。

该项目已按MIT许可证开源，开发团队可以检查实现方式，也可以据此搭建自己的编程工作流。项目README将其定位为质量与效率之间的帕累托前沿，并没有宣称在所有任务上全面领先。

### 为什么重要

随着编程智能体进入日常开发，成本越来越多地来自编排开销：重复发送工具说明、携带过长浏览器上下文，以及破坏缓存命中的提示词，都可能在真正完成工作前消耗大量Token。MiniMax的结果说明，改进控制流程有机会在不升级底层模型的情况下带来明显节省。

这项对比仍有边界。原始Token数量不等于最终账单，因为缓存输入的计价方式可能不同；而少量基准任务也无法证明其在大型真实代码库中普遍胜出。不过，一个把优化策略公开出来的开源实现，为开发者降低智能体浪费提供了可直接研究的样本。真正值得关注的，是编程智能体的竞争开始从模型参数延伸到框架设计、缓存利用和上下文管理。

**原始信源**

- [MiniMax Code README](https://github.com/MiniMax-AI/minimax-code/blob/main/README.md)
- [MiniMax announcement on X](https://x.com/MiniMax_AI/status/2130561610251149464)

原文链接：[MiniMax Code称智能体基准用量减少57%｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/minimax-code-cuts-agent-token-use.html)

---

## 2. 腾讯混元推出更快的智能低模生成模型

腾讯混元发布Hy3D PolyGen 3.0及Flash版，面向生产级低模拓扑生成，最快据称15秒完成结果。

腾讯混元发布Hy3D PolyGen 3.0智能拓扑模型，面向将图像或其他3D输入转换为可用于生产的低模网格，并同步推出旗舰版和更快的Flash版本。

### 拓扑成为核心卖点

生成式3D系统已经能够制作外观合理的高模对象，但将这些结果转换成可用资产，仍然需要大量人工。艺术家通常要重新整理拓扑、控制面数，并为动画、游戏或实时渲染准备几何结构。Hy3D PolyGen 3.0针对的正是这一步，可生成原生四边面的中低模，并允许用户设定面数。

腾讯表示，该模型支持最高4K空间精度和最多6万个面，Flash版最快可在15秒内生成结果。相关能力已接入混元3D Studio，可处理图像或高模输入。

这些参数描述的是产品目标范围，并不等于独立验证后的质量结论。真正关键的是，模型在关节、薄结构等复杂区域能否保持干净拓扑，UV和材质在转换后是否完整，以及艺术家需要手工修复的比例有多高。

### 为什么重要

低模生成不如文生3D演示夺目，却更接近游戏制作、电商展示和互动内容的实际成本。一套可靠的自动拓扑流程，可能减少从AI生成形体到制作团队真正可用资产之间最昂贵的瓶颈。

腾讯同时面对Tripo、Meshy等开源和商业3D系统的竞争。Hy3D PolyGen 3.0的价值不在于又生成了一个好看的网格，而在于能否减少清理时间。Flash版确实提高了迭代速度，但仍需观察这种速度是否以几何质量下降为代价，最终把工作重新推回艺术家手中。

**原始信源**

- [Tencent Hunyuan announcement on X](https://x.com/TencentHunyuan/status/2130603359417541069)
- [IT之家: Tencent Hunyuan releases Hy3D PolyGen 3.0](https://www.ithome.com/1/039/165.htm)

原文链接：[腾讯混元推出更快的智能低模生成模型｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/hunyuan-polygen-3-low-poly.html)

---

## 3. 昆仑万维发布全音频一体化模型SkyAudio

昆仑万维发布SkyAudio，称其在单一模型中整合语音、音乐、音效的理解、生成与编辑能力。

昆仑万维发布SkyAudio，称该模型整合了音频理解、生成和编辑能力，可覆盖语音、音乐、音效以及更广泛的音频制作流程。

### 覆盖完整音频链路

目前不少生成式音频产品仍将工作拆给多个系统：一个模型负责语音识别，另一个生成音乐，第三个处理编辑或音效。SkyAudio的设计目标，是让同一个模型理解已有音频，再根据文字和其他输入完成创作或修改，从而把这些步骤合并起来。

这一发布对亚洲AI市场具有代表性。它来自昆仑万维的Skywork团队，切入的是一个相较文本、图像和视频关注度更低的生成式AI方向。如果统一模型能够稳定工作，开发者就不必拼接多个API，便可构建配音、声音设计、音乐编辑和互动媒体应用。

目前公开报道主要介绍了产品方向和整体能力，尚未提供完整技术报告、统一基准成绩，以及许可和商业开放方式的详细信息。因此，“全球首个全音频一体化模型”等表述，更适合作为发布方定位，而不是已经得到独立验证的行业事实。

### 为什么重要

音频生成的产品难点不只是生成一段听起来不错的片段，还包括保持时间结构、说话人身份、音乐连续性和后续可编辑性。如果一个模型确实能在同一工作流中完成理解和编辑，创作与修改之间的摩擦会明显降低。

眼下需要观察的是，当用户在语音、音乐和音效之间切换时，SkyAudio能否维持一致质量，而不是只在某一类任务上表现突出。如果统一接口背后有足够强的控制能力，昆仑万维可能在创作者工具和本地化媒体制作中获得优势；如果没有，这次发布也可能只是把若干熟悉的专用能力包装到了一起。

**原始信源**

- [Qbit: Kunlun Wanwei launches SkyAudio](https://www.qbitai.com/2026/12/516116.html)
- [Newspim: Kunlun unveils SkyAudio](https://www.newspim.com/news/view/20261209001014)

原文链接：[昆仑万维发布全音频一体化模型SkyAudio｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/skyaudio-unifies-audio-generation.html)

---

## 4. Sakana AI发布可由智能体自动编写的模拟器

Sakana AI推出AutoSim，利用智能体从数据搜索模拟程序，并返回包含方程和参数的可执行代码。

Sakana AI推出AutoSim研究系统，利用智能体根据数据生成可执行模拟器。系统会搜索候选模拟程序，并返回描述观测过程所用的代码、方程和参数。

### 从拟合模型到编写程序

传统科学建模通常要求研究人员选择模型家族、定义方程、估计参数，再对结果进行验证。AutoSim则把其中一部分工作放进智能体搜索循环：它不只输出预测结果或黑箱拟合模型，而是尝试生成能够复现相关动态过程的可运行程序。

Sakana将AutoSim定位为研究项目，而非已经成熟的通用科学平台。公告强调了可执行输出和可解释组成部分，但目前的信息并不能证明它总能找到正确的因果机制，也无法证明它在不同学科中持续优于专家设计的模拟器。

### 为什么重要

当研究人员需要测试干预措施、探索反事实情境，或生成更多训练数据时，模拟器往往比一次性预测更有用。如果智能体能稳定地从观测数据中推断出紧凑程序，科学、工程和机器人领域构建专用模拟环境的人工成本可能下降。

真正难点仍是验证。一个程序即使能够匹配已有数据，也可能因为观测稀疏或存在多种解释而写入错误机制。AutoSim的价值取决于：它生成的方程在新条件下是否稳定，领域专家能否审计其中假设。眼下最值得关注的，不是它已经取代科学建模，而是智能体开始从分析数据进一步走向生成可复用的科学工具，而验证仍然承担最关键的工作。

**原始信源**

- [Sakana AI introduces AutoSim](https://x.com/SakanaAILabs/status/2130530540944289939)

原文链接：[Sakana AI发布可由智能体自动编写的模拟器｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/sakana-autosim-writes-simulators.html)

## 一句话快讯
- Meshy展示Z-Axis Awards作品，参赛者创作了多种鲜艳手绘风格的游戏世界。（[X @MeshyAI](https://x.com/MeshyAI/status/2130610915553030323)）
- 量子位报道，AI for Science应用正越来越需要传统超算与智能算力协同运行。（[量子位](https://www.qbitai.com/2026/12/516191.html)）
- 微软CEO表示，仅把人才塞进数据中心并不能建立前沿经济体。（[量子位](https://www.qbitai.com/2026/12/516185.html)）
- Cloudflare开源Kitesurf浏览器引擎，专为AI智能体设计。（[InfoQ中文](https://www.infoq.cn/article/X9zGk2th5TVrLs90qAMN)）
- SACR发现，责任不清和浅层安全检查让企业在应对AI驱动攻击时落后数周。（[The Decoder](https://the-decoder.com/unclear-ownership-and-superficial-security-checks-leave-companies-weeks-behind-ai-driven-attackers-sacr-finds/)）
- Artificial Analysis评测显示，Nanbeige4.3-3B以279分位列小型模型Progress Index第一。（[X @ArtificialAnlys](https://x.com/ArtificialAnlys/status/2130592733727424870)）
- Manus登上澳大利亚和新西兰App Store榜首后，为新用户提供72小时10万免费额度。（[X @ManusAI](https://x.com/ManusAI/status/2130556545406763101)）
- 微软研究院称，其共有175篇论文入选NeurIPS 2026，覆盖能力、效率与可信AI。（[X @MSFTResearch](https://x.com/MSFTResearch/status/2130476999412007181)）
- Berkeley Sky与Arena团队发布HarnessTax，评估编码智能体框架选择如何影响成本和任务成功率。（[X @arena](https://x.com/arena/status/2130472194019147776)）

---

完整日报：[12月9日晚报网页](https://mmlong818.github.io/ai-pulse/zh/day/2026-12-09.html)

历史存档：[猫叔的AI资讯雷达存档](https://mmlong818.github.io/ai-pulse/zh/archive.html)



说明：本文为 AI 自动采编稿，所有事实以文中原始信源为准；如发现时间或事实错误，会在网页版本中优先修正。