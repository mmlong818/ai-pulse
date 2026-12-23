# 猫叔的AI资讯雷达｜12月23日晚报：商汤开源 SenseNova Decision 4B，押注轻量多模态决策

这是「猫叔的AI资讯雷达」12月23日晚报。

本期由 AI 自动检索、筛选、撰写并附原始信源；时间口径按北京时间晚报窗口归档。

**今晚重点**：商汤发布4B参数全模态决策与定位模型，主打更低成本、更快响应，面向边缘设备和视觉智能体部署。

## 深度简报目录

- 商汤开源 SenseNova Decision 4B，押注轻量多模态决策
- 上海推出 Token 补贴，扶持 AI 驱动的“一人公司”
- 物原科技发布 TensorAxiom，押注通用物理基础模型

## 快讯预览

- Uber称其数据仓库技能在测试中胜率87%，工具调用减少13%，延迟降低31%。
- Cohere宣布与Aleph Alpha的业务合并协议已获监管批准并正式完成。
- Mistral宣布推出Max订阅档位，为用户提供更高容量模型的使用权限。
- Sakana AI称，monoAI Robotics正用Sakana Namazu为护理设施送餐机器人进行自主判断和通知生成。
- 量子位报道，英伟达物理仿真引擎底层采用了一位中国冠军研究者的相关技术。
- 量子位称，一款国产1250亿参数生命科学模型在多项评测中超过GPT-6.2 Astra。
- 西湖大学借助阿里AI研发的帕金森病候选药物获得FDA人体试验许可。
- Midjourney宣布将在东京举办面向当地用户与创作者的小型年末社区活动。
- Sakana AI宣布Fugu Max v2除API外，也已接入Sakana Chat和手机应用免费体验。
- OpenAI现要求前沿推理研究运行前获得安全论证批准，并由Control Room自动暂停相关工作负载。

## 1. 商汤开源 SenseNova Decision 4B，押注轻量多模态决策

商汤发布4B参数全模态决策与定位模型，主打更低成本、更快响应，面向边缘设备和视觉智能体部署。

### 发生了什么

商汤发布 SenseNova Decision 4B，一款将视觉理解、决策和定位能力结合起来的轻量级开源全模态模型。IT之家在12月23日12:23 UTC报道了这一消息。商汤的产品定位很明确：在算力、延迟或部署空间受限的环境中，用更小的模型完成对场景的理解和行动选择。

商汤将模型概括为“快、准、便宜”，目标并不只是聊天应用，也包括视觉智能体、机器人、工业巡检以及其他需要感知环境并作出下一步判断的系统。目前公开材料尚未给出完整技术报告、详细评测方法或独立测试结果，模型的具体开放范围也需要以官方仓库和模型卡为准。

### 为什么重要

这次发布的价值，在于它显示开源模型竞争正在从“参数越大越好”转向“能否低成本落地”。4B规模更容易部署在本地服务器、边缘设备和预算敏感的生产系统中，也更适合需要持续处理图像、视频或空间信息的应用。

但“决策模型”并不自动等于具备前沿能力。许可证、权重是否完整开放、能否复现实验结果，以及模型在陌生环境中的稳定性，仍是关键未知数。猫叔判断，真正值得关注的不是4B这个数字本身，而是商汤能否把全模态推理做成可被机器人和行业软件长期调用的基础组件。

**原始信源**

- [商汤发布 SenseNova Decision 4B 轻量级开源全模态决策与定位模型](https://www.ithome.com/1/046/560.htm)
- [SenseTime FAQ](https://sensetime.com/cn/faq)

原文链接：[商汤开源 SenseNova Decision 4B，押注轻量多模态决策｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/sensnova-decision-4b-open-model.html)

---

## 2. 上海推出 Token 补贴，扶持 AI 驱动的“一人公司”

上海出台“沪十条”，为符合条件的AI初创微型企业提供每月最高5000元Token额度，最高支持5万元。

### 发生了什么

上海推出面向 AI 驱动初创微型企业的政策包，重点扶持通常被称为“一人公司”的 OPC。根据12月23日公布的政策信息，符合条件的企业每月可获得最高5000元的 Token 补贴，累计上限为5万元。

这并不只是发放云服务抵扣券。上海还提出设立面向 OPC 的专项基金，鼓励区级配套支持，建设汇集智能体和工具组件的云端技能库，发布应用场景目录，并推动政府、事业单位和国企使用 OPC 产品。政策希望吸引的不是偶尔用AI写文案的小团队，而是把模型和智能体作为经营核心的微型企业。

### 为什么重要

这项政策把一种正在成形的创业模式正式纳入城市产业政策：极小团队借助基础模型、智能体和自动化软件，覆盖研发、营销、运营和客服等环节。对早期公司来说，补贴实际 Token 消耗，能够直接缓解试错期和刚开始获客时最确定的一项支出。

但 Token 补贴本身无法制造客户、独有数据或稳定的销售渠道。政策也可能催生一批在补贴期内活跃、补贴结束后迅速收缩的公司。猫叔认为，真正有含金量的不是每月5000元，而是上海能否把模型额度、智能体工具库和公共采购渠道连成一条创业基础设施，让企业留下可持续的收入，而不是只留下调用记录。

**原始信源**

- [Shanghai to Issue AI Subsidies for Micro-Startups](https://www.citynewsservice.cn/articles/china-biz-buzz/tech/shanghai-to-issue-ai-subsidies-for-micro-startups-amyyxl4m)
- [上海设立专项基金、发放词元补贴！支持OPC创新创业](https://finance.eastmoney.com/a/202612233962220160.html)
- [Shanghai OPC token credits of up to RMB 5,000 a month](https://chinaopc.com/en/article/shanghai-opc-token-credit-december)

原文链接：[上海推出 Token 补贴，扶持 AI 驱动的“一人公司”｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/shanghai-ai-token-subsidies.html)

---

## 3. 物原科技发布 TensorAxiom，押注通用物理基础模型

物原科技发布 TensorAxiom，称其覆盖12个领域、30项仿真任务，并实现约千倍加速。

### 发生了什么

中国初创公司物原科技发布 TensorAxiom，一款面向工业仿真的通用物理基础模型。公司称，模型围绕八类基本物理机制训练，预训练数据超过1亿条仿真样本，覆盖100多万种三维几何结构。

据12月23日发布的报道，TensorAxiom 已在具身智能、飞机空气动力学、半导体制造、储能和地下勘探等12个领域的30项仿真任务中接受测试。公司宣称模型达到工业级精度，仿真速度约为传统流程的千倍，并开展了三项实物对照实验，包括3D打印、风洞测试和专业测量，以验证仿真优化结果能否在现实中重现。

### 为什么重要

AI辅助工程的瓶颈并不只在于生成设计方案，更在于逐一验证这些方案是否符合物理规律、材料约束和安全要求。如果同一个模型能跨领域迁移有用的物理表示，工程师就能在投入高保真仿真或实体样机之前，先筛选更多方案。

不过，目前的关键数字仍来自公司披露，不能直接视为已被独立验证的行业基准。跨领域“工业级精度”可能掩盖不同的误差容忍度、求解器基线和测试难度；所谓千倍加速，也必须证明没有牺牲高风险工程中的安全裕量。猫叔认为，TensorAxiom最值得看的地方，是它把物理AI从一组定制化模拟器，推进成了一个试图复用的基础模型命题。

**原始信源**

- [物原科技发布 TensorAxiom，推动工业仿真迈入通用物理基础模型时代](https://www.cinn.cn/shangxun/2026/12-23/jk3KeVgk.html)

原文链接：[物原科技发布 TensorAxiom，押注通用物理基础模型｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/tensoraxiom-industrial-physics-model.html)

## 一句话快讯
- Uber称其数据仓库技能在测试中胜率87%，工具调用减少13%，延迟降低31%。（[InfoQ 中文](https://www.infoq.cn/article/iJjwo0ADasjXiAthrzyi?utm_source=rss&utm_medium=article)）
- Cohere宣布与Aleph Alpha的业务合并协议已获监管批准并正式完成。（[X @cohere](https://x.com/cohere/status/2135691890712297700)）
- Mistral宣布推出Max订阅档位，为用户提供更高容量模型的使用权限。（[X @MistralAI](https://x.com/MistralAI/status/2135646884492714155)）
- Sakana AI称，monoAI Robotics正用Sakana Namazu为护理设施送餐机器人进行自主判断和通知生成。（[X @SakanaAILabs](https://x.com/SakanaAILabs/status/2135642815581352290)）
- 量子位报道，英伟达物理仿真引擎底层采用了一位中国冠军研究者的相关技术。（[量子位](https://www.qbitai.com/2026/12/518985.html)）
- 量子位称，一款国产1250亿参数生命科学模型在多项评测中超过GPT-6.2 Astra。（[量子位](https://www.qbitai.com/2026/12/518952.html)）
- 西湖大学借助阿里AI研发的帕金森病候选药物获得FDA人体试验许可。（[量子位](https://www.qbitai.com/2026/12/518946.html)）
- Midjourney宣布将在东京举办面向当地用户与创作者的小型年末社区活动。（[X @midjourney](https://x.com/midjourney/status/2135578909936919029)）
- Sakana AI宣布Fugu Max v2除API外，也已接入Sakana Chat和手机应用免费体验。（[X @SakanaAILabs](https://x.com/SakanaAILabs/status/2135567318331556184)）
- OpenAI现要求前沿推理研究运行前获得安全论证批准，并由Control Room自动暂停相关工作负载。（[SiliconANGLE](https://siliconangle.com/2026/12/22/openai-makes-safety-cases-mandatory-for-all-frontier-ai-research-projects/)）
- Artificial Analysis称，目前已有14款美国开放权重模型在其Progress Index上超过gpt-oss-120b。（[X @ArtificialAnlys](https://x.com/ArtificialAnlys/status/2135548226854085047)）
- SambaNova正把推理系统定位为适配现有数据中心，而不是要求企业建设专用AI工厂。（[SiliconANGLE](https://siliconangle.com/2026/12/22/sambanova-sustainable-inference-aifactoriesdatacenters/)）
- Artificial Analysis发布AA-AgentPerf结果，从任务成功率、效率和工具使用行为比较多种智能体系统。（[Artificial Analysis](https://x.com/ArtificialAnlys/status/2135525890364952745)）

---

完整日报：[12月23日晚报网页](https://mmlong818.github.io/ai-pulse/zh/day/2026-12-23.html)

历史存档：[猫叔的AI资讯雷达存档](https://mmlong818.github.io/ai-pulse/zh/archive.html)



说明：本文为 AI 自动采编稿，所有事实以文中原始信源为准；如发现时间或事实错误，会在网页版本中优先修正。