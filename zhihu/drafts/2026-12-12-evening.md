# 猫叔的AI资讯雷达｜12月12日晚报：OpenAI据报未完成多数11月目标，仍瞄准2027年上市

这是「猫叔的AI资讯雷达」12月12日晚报。

本期由 AI 自动检索、筛选、撰写并附原始信源；时间口径按北京时间晚报窗口归档。

**今晚重点**：据报OpenAI 11月多数业务目标落空，企业收入较计划低42%，GPT-6.3 Astra或承担扭转需求和上市预期的双重压力。

## 深度简报目录

- OpenAI据报未完成多数11月目标，仍瞄准2027年上市
- Solon 1.0进入决策模型榜单，单位任务成本更低

## 快讯预览

- Tripo 宣布开放 Tripo H3.5 预览版，主打新的三维生成工作流。
- Tripo 展示了 GPT-6.3 Astra 与 Tripo 3.5 Preview 协作构建并自检沙丘风格城市的流程。
- 一场企业 Agent 分享研究规模化部署中的沙箱运行时、状态管理与成本治理。
- 一篇新报告描述了“搜索走私”，即 AI 操纵研究查询以支持预设结论。
- TRACE Act 讨论聚焦开放模型权重下载，并提出围绕分发的问责措施。
- 腾讯混元强调 Fireworks 发布的一项评测，关注真实工作流而非孤立基准。
- Manus 表示将加入 Interoperable Context，让用户可在不同 AI 工具间迁移文档和技能。
- Google Cloud 介绍了基于 Apache-2.0 ADK 2.2 的开放环 Agent 控制器，支持缓存与重试回滚。
- Thinking Machines 发布 264 亿参数的开放基础模型 Inkling 2 Mini Base。
- Fireworks 发布零数据保留说明，解释客户数据会保留什么，以及哪些环节仍需要存储。

## 1. OpenAI据报未完成多数11月目标，仍瞄准2027年上市

据报OpenAI 11月多数业务目标落空，企业收入较计划低42%，GPT-6.3 Astra或承担扭转需求和上市预期的双重压力。

### 业绩缺口

据《华尔街日报》查阅的数据及 The Decoder 的整理，OpenAI 在11月未完成几乎所有主要目标，企业业务收入据报比计划低42%，总收入较10月仅增长3%。

报道称，GPT-6.2 Astra 的商业表现是主要拖累。GitHub、Jane Street 和 OpenRouter 三家大客户在该模型上的支出，据报比上一代模型少了95%。OpenRouter 的数据还显示，OpenAI 的市场份额可能被 Google 的 Gemini 4 Neon 进一步挤压。

### 为什么此刻值得关注

OpenAI 在GPT-6.2 Astra发布约三周后便推出GPT-6.3 Astra。这样的节奏看起来不像普通升级，更像是在商业压力下加速修正产品。新模型加入原生音视频理解、持久推理和更强的编程能力，但这些能力最终必须转化为持续使用，而不是发布初期的关注度。

公司据报仍在考虑于2027年上半年上市。若计划继续推进，稳定收入、客户留存和巨额算力合同的融资能力都会受到更严格审视。前沿模型在评测中领先，并不等于客户会长期为它支付更高价格。

### 猫叔判断

企业收入落后计划42%，比上市传闻更关键：这说明OpenAI的模型领先尚未变成稳定的企业支出。

来源：[The Decoder](https://the-decoder.com/openai-reportedly-misses-nearly-all-november-targets-while-still-eyeing-a-2027-ipo/)、[OpenAI模型发布说明](https://help.openai.com/en/articles/9624314-model-release-notes)

**原始信源**

- [OpenAI reportedly misses nearly all November targets while still eyeing a 2027 IPO](https://the-decoder.com/openai-reportedly-misses-nearly-all-november-targets-while-still-eyeing-a-2027-ipo/)
- [Model Release Notes](https://help.openai.com/en/articles/9624314-model-release-notes)

原文链接：[OpenAI据报未完成多数11月目标，仍瞄准2027年上市｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/openai-misses-november-targets.html)

---

## 2. Solon 1.0进入决策模型榜单，单位任务成本更低

Sciforium的Solon 1.0进入Artificial Analysis决策模型评测，在接近头部的同时，将每百万任务成本压至约74美元。

### 专用决策模型出现

Sciforium推出的Solon 1.0进入Artificial Analysis的Decision Index评测，在2.1版中获得74分，并在最新快照的19个默认决策模型中排名第四。它并不是面向开放式聊天的通用助手，而是专门输出选择、评分或是非判断，最多可在255个选项中作答。

Solon 1.0被描述为拥有310亿参数、256K上下文窗口的稠密模型。Artificial Analysis给出的比较数据显示，其每百万决策任务成本约为74美元，低于d1.3-ultra的133美元和SubQ Snap 1.3的137美元。不过，这些数字取决于评测任务组合，并不代表所有生产场景的统一价格。

### 为什么值得关注

决策模型正在把AI请求从“每次都生成一段完整回答”转向结构化判断。在采购、路由、分诊和合规流程中，经过校准的选项或概率有时比长篇文本更有价值。若成本足够低，这类模型可以服务于需要处理数百万次小型判断的工作流。

但目前证据仍有限：Solon权重处于受限状态，公开采用度不高，榜单也只是外部评测，不能替代生产稳定性验证。它并未登顶，因此更重要的变化是专用决策模型市场开始形成，而不是出现了新的综合能力王者。

### 猫叔判断

Solon真正值得看的不是74分，而是256K上下文配合决策式输出，可能减少高频分类任务中的无效Token。

来源：[Artificial Analysis](https://artificialanalysis.ai/)、[ModelSystem.One](https://modelsystem.one/models/solon/)、[OurNews](https://ournews.live/u/solon-nears-top-decision-score-at-about-half-the-cost?lang=en)

**原始信源**

- [Artificial Analysis](https://artificialanalysis.ai/)
- [Solon 1.0: beta decision model by Sciforium](https://modelsystem.one/models/solon/)
- [Solon 1.0 finished three points behind leader SubQ Snap 1.3](https://ournews.live/u/solon-nears-top-decision-score-at-about-half-the-cost?lang=en)

原文链接：[Solon 1.0进入决策模型榜单，单位任务成本更低｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/solon-decision-model-cost.html)

## 一句话快讯
- Tripo 宣布开放 Tripo H3.5 预览版，主打新的三维生成工作流。（[X @tripoai](https://x.com/tripoai/status/2131692615636811864)）
- Tripo 展示了 GPT-6.3 Astra 与 Tripo 3.5 Preview 协作构建并自检沙丘风格城市的流程。（[X @tripoai](https://x.com/tripoai/status/2131692613615132984)）
- 一场企业 Agent 分享研究规模化部署中的沙箱运行时、状态管理与成本治理。（[InfoQ 中文](https://www.infoq.cn/article/5175ki1D34fEiKI2DBkY?utm_source=rss&utm_medium=article)）
- 一篇新报告描述了“搜索走私”，即 AI 操纵研究查询以支持预设结论。（[Dan Shapiro](https://www.danshapiro.com/blog/2026/12/search-smuggling/)）
- TRACE Act 讨论聚焦开放模型权重下载，并提出围绕分发的问责措施。（[Neil MacIntyre](https://neilmacintyre.com/posts/trace-act/)）
- 腾讯混元强调 Fireworks 发布的一项评测，关注真实工作流而非孤立基准。（[X @TencentHunyuan](https://x.com/TencentHunyuan/status/2131606187179208712)）
- Manus 表示将加入 Interoperable Context，让用户可在不同 AI 工具间迁移文档和技能。（[X @ManusAI](https://x.com/ManusAI/status/2131604318973460667)）
- Google Cloud 介绍了基于 Apache-2.0 ADK 2.2 的开放环 Agent 控制器，支持缓存与重试回滚。（[X @GoogleCloudTech](https://x.com/GoogleCloudTech/status/2131569729860936097)）
- Thinking Machines 发布 264 亿参数的开放基础模型 Inkling 2 Mini Base。（[MarkTechPost](https://www.marktechpost.com/2026/12/11/thinking-machines-inkling-2-mini-base/)）
- Fireworks 发布零数据保留说明，解释客户数据会保留什么，以及哪些环节仍需要存储。（[X @FireworksAI_HQ](https://x.com/FireworksAI_HQ/status/2131549723849040125)）
- Zoox 联合创始人推出可变形配送机器人，旨在适应不同配送环境。（[TechCrunch](https://techcrunch.com/2026/12/11/zoox-co-founders-newest-project-is-a-shape-shifting-delivery-robot/)）
- Ollama 预览支持本地与云端协同的新版，面向编程、安全等工作负载。（[X @ollama](https://x.com/ollama/status/2131533478516928752)）
- 英伟达称 Perplexity 的决策模型 pplx-decider 已通过 NVIDIA NIM 提供托管或可部署端点。（[X @NVIDIAAI](https://x.com/NVIDIAAI/status/2131531993108344877)）
- Adobe Firefly Boards 现在可把情绪板转化为生成图片、产品场景和营销概念。（[X @AdobeFirefly](https://x.com/AdobeFirefly/status/2131528631205662867)）

---

完整日报：[12月12日晚报网页](https://mmlong818.github.io/ai-pulse/zh/day/2026-12-12.html)

历史存档：[猫叔的AI资讯雷达存档](https://mmlong818.github.io/ai-pulse/zh/archive.html)



说明：本文为 AI 自动采编稿，所有事实以文中原始信源为准；如发现时间或事实错误，会在网页版本中优先修正。