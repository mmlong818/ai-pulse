# 猫叔的AI资讯雷达｜12月28日晚报：360追踪AI“打金”攻击：700余企业域名暴露自动化风险

这是「猫叔的AI资讯雷达」12月28日晚报。

本期由 AI 自动检索、筛选、撰写并附原始信源；时间口径按北京时间晚报窗口归档。

**今晚重点**：360称，黑产平台已能自动完成侦察、漏洞利用和出款通道验证，金融机构的应急窗口被压缩至数小时。

## 深度简报目录

- 360追踪AI“打金”攻击：700余企业域名暴露自动化风险
- openJiuwen路由器登上双榜首位，称可降本逾六成

## 快讯预览

- Sakana AI宣布在1月4日前将Sakana Chat及应用中的Fugu Max v2使用上限临时提高四倍。
- 浙大JEPA项目仅展示Demo视频，尚未发布代码，也未补齐五项关键证据。
- AI智能体和AI辅助同行评审正日益推动科学研究中的统计方法标准化。
- Qdrant改版官网，新增HNSW、过滤检索及真实向量搜索案例的交互式说明。
- MiniMax公开Bunny底层架构，展示单窗口统筹多达20项并行任务的AI管家。
- Artificial Analysis称Transcribe 2可实现294倍实时速度转写，每千分钟成本1.50美元。
- 量子位称20%的任务可能消耗80%的大模型Token预算，呼吁团队衡量任务经济性。
- 据称三星电子将软件能力认证考试改为评估员工的实际AI应用能力。
- 韩国正测试学校附近的AI右转提醒器，可监测斑马线行人并提醒驾驶员减速停车。
- 北京移动称其千卡级京芯智算中心首月即满载，算力底座采用摩尔线程MTT S5000。

## 1. 360追踪AI“打金”攻击：700余企业域名暴露自动化风险

360称，黑产平台已能自动完成侦察、漏洞利用和出款通道验证，金融机构的应急窗口被压缩至数小时。

### 发生了什么

中国网络安全公司360表示，已还原一起借助AI工具实施的“打金”攻击，目标包括企业ERP、OA系统、银企直连和支付前置机等关键设施。360称，其AI蜜罐和追踪系统定位到一个自动化渗透平台，平台内置22万余条漏洞记录和近1.2万条漏洞利用样本。

据360披露，该平台能够自动扫描目标、尝试利用漏洞、验证权限并生成报告，人工介入程度很低。平台任务列表显示，已有100多个攻击任务同时推进，目标涉及700多个企业域名。多起任务从开始侦察到完成出款通道验证，据称只用了约12小时。

### 为什么重要

这类攻击的目标并不只是窃取数据。所谓“打金”，往往是先入侵ERP或支付系统，再篡改付款指令，并借助企业已有的数字证书向银行发起交易。网络入侵因此直接连接到资金盗取，企业很难再把两者分开处理。

360称，面向金融机构的新方案覆盖暴露面发现、攻击阻断、AI蜜罐诱捕、攻击溯源和应急处置，并由智能体自动分析影响范围、验证风险和留存证据。这些能力目前主要来自厂商披露，尚未有独立事件报告或损失数据加以交叉验证。但“12小时完成出款通道验证”这一数字足够值得重视：传统安全团队依赖的调查和审批流程，可能已经赶不上攻击速度。

这条新闻成为本期头条，是因为它给出了一个发生在亚洲时区、具备现实金融后果的AI攻击案例，影响范围超出了普通企业IT安全。

### 猫叔判断

真正值得警惕的不是22万条漏洞记录，而是攻击者据称只用12小时就验证出款路径；这会直接改写企业资金控制的响应标准。

**原始信源**

- [360首次起底“打金”攻击，发布金融行业专项AI安全防护方案](https://finance.sina.com.cn/tech/roll/2026-12-28/doc-inkfrzym5229638.shtml)
- [三六零发布金融行业专项AI安全防护方案](https://www.stcn.com/article/detail/4397797.html)

原文链接：[360追踪AI“打金”攻击：700余企业域名暴露自动化风险｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/ai-enabled-gold-theft-attacks.html)

---

## 2. openJiuwen路由器登上双榜首位，称可降本逾六成

JiuwenRouter在两项公开评测中以不低于最强单模型的成绩降低成本，但真实业务中的节省幅度仍待验证。

### 发生了什么

openJiuwen团队的JiuwenRouter近日在两项公开模型路由评测中取得领先，相关结果于中国白天时段公布。该系统会根据任务特征、历史表现和价格，在不同模型之间进行任务级或步骤级分配，决定每次请求交给谁处理。

在LLMRouterBench上，JiuwenRouter报告的平均得分为66.25%，略高于最强单模型的65.96%。团队称，每轮任务成本由125.60美元降至42.03美元，降幅达到66.54%。在质量优先配置下，平均得分进一步达到69.77%。

在TwinRouterBench中，JiuwenRouter V3在固定100道SWE-bench Verified题目中解决了80道，榜单记录成本为17.80美元，两项数据均位列当时展示的六个条目之首。其开源仓库显示，路由内核采用可替换的算法和状态提供者，并非绑定某一个模型。

### 为什么重要

在模型价格持续下降的同时，路由可能是企业进一步改善AI经济性的现实路径。系统可以把高价推理模型留给真正困难的步骤，把普通工作交给便宜模型，但前提是能准确判断任务难度，也要掌握不同模型的专长边界。

目前证据仍有限。榜单数据只是某一时点的快照，成本取决于候选模型组合和计价方式，报道也承认实际业务节省需要按场景单独验证。多模型切换还可能引入额外延迟、能力估计过期以及失败归因困难等问题。

不过，这一结果的重要性在于，它把智能体竞争的核心问题从“哪个模型最强”推进到了“任务的每一步该交给哪个模型”。随着智能体工作链变长、任务类型变杂，这会直接影响推理预算和平台架构。

### 猫叔判断

JiuwenRouter降本66.54%之所以有分量，是因为报告称质量仍高于最强单模型；真正悬而未决的是换价换模后优势能否继续存在。

**原始信源**

- [openJiuwen JiuwenRouter拿下模型路由双榜第一：在质量不降的前提下实现显著降本](https://www.aitntnews.com/newDetail.html?newId=32610)
- [GitHub - openJiuwen-ai/model-router](https://github.com/openJiuwen-ai/model-router)
- [TwinRouterBench](https://commonstackai.github.io/TwinRouterBench/)

原文链接：[openJiuwen路由器登上双榜首位，称可降本逾六成｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/openjiuwen-router-cost-quality.html)

## 一句话快讯
- Sakana AI宣布在1月4日前将Sakana Chat及应用中的Fugu Max v2使用上限临时提高四倍。（[Sakana AI on X](https://x.com/SakanaAILabs/status/2137501507272818724)）
- 浙大JEPA项目仅展示Demo视频，尚未发布代码，也未补齐五项关键证据。（[InfoQ 中文](https://www.infoq.cn/article/wqtuJFsx5KqFuyzqmEvI)）
- AI智能体和AI辅助同行评审正日益推动科学研究中的统计方法标准化。（[The Decoder](https://the-decoder.com/ai-agents-and-ai-assisted-peer-reviews-are-standardizing-statistical-methods-across-science/)）
- Qdrant改版官网，新增HNSW、过滤检索及真实向量搜索案例的交互式说明。（[Qdrant on X](https://x.com/qdrant_engine/status/2137470143496442251)）
- MiniMax公开Bunny底层架构，展示单窗口统筹多达20项并行任务的AI管家。（[量子位](https://www.qbitai.com/2026/12/519897.html)）
- Artificial Analysis称Transcribe 2可实现294倍实时速度转写，每千分钟成本1.50美元。（[Artificial Analysis on X](https://x.com/ArtificialAnlys/status/2137424162398654555)）
- 量子位称20%的任务可能消耗80%的大模型Token预算，呼吁团队衡量任务经济性。（[量子位](https://www.qbitai.com/2026/12/519889.html)）
- 据称三星电子将软件能力认证考试改为评估员工的实际AI应用能力。（[IT之家](https://www.ithome.com/1/048/288.htm)）
- 韩国正测试学校附近的AI右转提醒器，可监测斑马线行人并提醒驾驶员减速停车。（[IT之家](https://www.ithome.com/1/048/287.htm)）
- 北京移动称其千卡级京芯智算中心首月即满载，算力底座采用摩尔线程MTT S5000。（[IT之家](https://www.ithome.com/1/048/285.htm)）
- Mesa 26.3将默认启用英特尔Jay编译器，目标是提升Linux游戏及Vulkan AI性能。（[IT之家](https://www.ithome.com/1/048/281.htm)）
- 英特尔的Linux图形驱动工作正让Jay编译器同时服务游戏与基于Vulkan的AI负载。（[IT之家](https://www.ithome.com/1/048/281.htm)）
- 谷歌将从2027年1月起要求AI智能体和自主浏览器获得明确许可，才能访问Google Ad Manager。（[The Decoder](https://the-decoder.com/google-will-ban-ai-agents-from-accessing-its-ad-platforms-starting-in-january-2027/)）
- 谷歌澄清，新限制针对Google Ad Manager等平台，并非全面禁止Google Ads智能体。（[The Decoder](https://the-decoder.com/google-will-ban-ai-agents-from-accessing-its-ad-platforms-starting-in-january-2027/)）

---

完整日报：[12月28日晚报网页](https://mmlong818.github.io/ai-pulse/zh/day/2026-12-28.html)

历史存档：[猫叔的AI资讯雷达存档](https://mmlong818.github.io/ai-pulse/zh/archive.html)



说明：本文为 AI 自动采编稿，所有事实以文中原始信源为准；如发现时间或事实错误，会在网页版本中优先修正。