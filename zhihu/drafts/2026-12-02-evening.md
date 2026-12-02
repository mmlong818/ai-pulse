# 猫叔的AI资讯雷达｜12月2日晚报：DeepMind用AI绘制活跃基因图谱，预测药物如何改变细胞

这是「猫叔的AI资讯雷达」12月2日晚报。

本期由 AI 自动检索、筛选、撰写并附原始信源；时间口径按北京时间晚报窗口归档。

**今晚重点**：Google DeepMind推出生物AI系统，试图根据活跃基因状态预测药物和免疫信号对人体细胞的影响。

## 深度简报目录

- DeepMind用AI绘制活跃基因图谱，预测药物如何改变细胞
- 亚马逊一边扩大英伟达采购，一边研发更快自研AI芯片

## 快讯预览

- Anthropic称，Claude Code团队六月至九月合并的拉取请求翻倍，回滚变更比例下降逾40%。
- 腾讯混元称，HyFF在Matbench Discovery分子动力学测试中同时获得总榜第一和速度第一。
- JetBrains介绍Air，将IDE代码智能开放给终端代理和第三方编辑器，构建更广泛的代理开发环境。
- 网易互娱介绍代理基础设施平台，覆盖从AI研发管线到云端代理服务的完整生命周期。
- Ollama表示，正在为云端用户逐步部署专用GPU上的GLM-5.4。
- Dreamina发布SeedAudio 1.5，可随视频画面同步生成旁白、音效和音乐。
- Prior Labs发布TabPFN-4，称其单次前向计算可将最多一千万行数据作为上下文处理。
- Tripo更新Studio MCP，将代理驱动的三维创作扩展到更多创作环境。
- OmAI联汇据报道再次完成融资，用于加速物理AI基础模型研发。
- Artificial Analysis称，Seed TTS 3.0在受控音色和中文文本转语音榜单中均排名第一。

## 1. DeepMind用AI绘制活跃基因图谱，预测药物如何改变细胞

Google DeepMind推出生物AI系统，试图根据活跃基因状态预测药物和免疫信号对人体细胞的影响。

### 发生了什么

Google DeepMind推出一套新的生物学人工智能系统，用于绘制人体细胞中的活跃基因，并预测细胞面对药物、免疫信号及其他干预时会如何变化。它不再把基因视为彼此孤立的清单，而是试图将细胞状态表示为基因、组织和外部刺激之间的动态关系。

研究人员可先在计算机中完成大规模“虚拟实验”，再把最有希望的候选方案交给实验室验证。理论上，这能帮助药物研发团队同时筛选更多化合物和基因干预组合。

### 为什么重要

药物研发长期面临一个难题：分子层面的作用，往往无法直接解释整个细胞的反应。某种化合物可能命中目标，却同时触发其他通路。对活跃基因程序进行建模，有望在静态基因组数据与昂贵的生物实验之间建立更有用的中间层。

这次发布的关键不只是预测细胞状态，而是预测受到干预后的变化，因此与免疫学、癌症研究和治疗筛选关系更直接。

不过，计算上合理的结果并不等于临床有效，细胞系实验也未必能推广到人体组织。它真正的价值，取决于独立实验室能否复现预测，并将其用于缩短真实研发周期。

### 猫叔判断

DeepMind押注的是“细胞会怎样改变”这一难题，而非简单点名基因；真正瓶颈仍是实验验证。

**原始信源**

- [Google DeepMind’s new AI maps active human genes to predict how drugs and immune signals alter cell behavior](https://the-decoder.com/google-deepminds-new-ai-maps-active-human-genes-to-predict-how-drugs-and-immune-signals-alter-cell-behavior/)
- [CellGemma — Google DeepMind](https://deepmind.google/models/gemma/cellgemma/)

原文链接：[DeepMind用AI绘制活跃基因图谱，预测药物如何改变细胞｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/deepmind-cell-response-model.html)

---

## 2. 亚马逊一边扩大英伟达采购，一边研发更快自研AI芯片

亚马逊据报道将继续大规模采购英伟达处理器，同时加速研发自有芯片，以降低云端AI运行成本。

### 发生了什么

据本期报道，亚马逊正在研发速度更快的自研AI芯片，同时继续扩大对英伟达处理器的采购计划。公司据称计划在2028年底前再部署多达200万颗英伟达处理器，但也在推动自有芯片提升性能和竞争力。

这是一种“双轨”策略。英伟达仍能提供成熟的软件生态、高端加速器产能和快速部署能力；亚马逊则希望通过Trainium系列及相关推理硬件，获得对成本、供应和系统设计的更多控制，并针对AWS工作负载优化芯片。

### 为什么重要

真正值得关注的，不是亚马逊要抛弃英伟达，而是大型云厂商正把加速器视为战略基础设施，而不是完全依赖单一供应商采购的零部件。自研芯片可以围绕特定模型架构、数据中心配置和推理模式优化，从而降低长时间运行的智能体成本。

但亚马逊计划采购数百万颗英伟达芯片，也说明大规模替代行业龙头并不容易。软件生态、网络互联、供货能力和客户预期，都与芯片峰值性能同样重要。亚马逊的硬件必须在完整云平台中证明价值，而不只是赢下一项基准测试。

这可能加剧加速器价格竞争，并增强AWS的议价能力。不过，报道中的性能说法仍需独立验证。最终优势将属于能同时提供产能、软件和可预测经济性的云平台。

### 猫叔判断

计划采购200万颗英伟达芯片，说明自研芯片更像保险而非替代品；省下的钱能否传给客户仍未证实。

**原始信源**

- [Amazon is building its own faster AI chips while still planning to add two million Nvidia processors by late 2028](https://the-decoder.com/amazon-is-building-its-own-faster-ai-chips-while-still-planning-to-add-two-million-nvidia-processors-by-late-2028/)
- [Amazon announces new AI chips and infrastructure at AWS re:Invent 2026](https://aws.amazon.com/about-aws/whats-new/)

原文链接：[亚马逊一边扩大英伟达采购，一边研发更快自研AI芯片｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/amazon-custom-ai-chips.html)

## 一句话快讯
- Anthropic称，Claude Code团队六月至九月合并的拉取请求翻倍，回滚变更比例下降逾40%。（[InfoQ](https://www.infoq.cn/article/RyGJNOKyhxROuw17mjb8)）
- 腾讯混元称，HyFF在Matbench Discovery分子动力学测试中同时获得总榜第一和速度第一。（[X](https://x.com/TencentHunyuan/status/2128076858965229696)）
- JetBrains介绍Air，将IDE代码智能开放给终端代理和第三方编辑器，构建更广泛的代理开发环境。（[InfoQ](https://www.infoq.cn/article/AMagQR0OG5ktWENMNg1R)）
- 网易互娱介绍代理基础设施平台，覆盖从AI研发管线到云端代理服务的完整生命周期。（[InfoQ](https://www.infoq.cn/article/wjxmYkIueiDqTyphj0JE)）
- Ollama表示，正在为云端用户逐步部署专用GPU上的GLM-5.4。（[X](https://x.com/ollama/status/2128061735676649881)）
- Dreamina发布SeedAudio 1.5，可随视频画面同步生成旁白、音效和音乐。（[X](https://x.com/dreamina_ai/status/2128048921935233466)）
- Prior Labs发布TabPFN-4，称其单次前向计算可将最多一千万行数据作为上下文处理。（[MarkTechPost](https://www.marktechpost.com/2026/12/02/prior-labs-tabpfn-4-tabular-foundation-model-10-million-rows/)）
- Tripo更新Studio MCP，将代理驱动的三维创作扩展到更多创作环境。（[X](https://x.com/tripoai/status/2128022178453176743)）
- OmAI联汇据报道再次完成融资，用于加速物理AI基础模型研发。（[量子位](https://www.qbitai.com/2026/12/514400.html)）
- Artificial Analysis称，Seed TTS 3.0在受控音色和中文文本转语音榜单中均排名第一。（[X](https://x.com/ArtificialAnlys/status/2127986319473492129)）
- 智谱通过自有平台及合作生态开放GLM-5.4 API，并强调其循环Transformer架构。（[X](https://x.com/Zai_org/status/2127978422441767192)）
- AWS开发者团队发布开源Strands Stash，为代理提供共享记忆、缓存和存储能力。（[X](https://x.com/awsdevelopers/status/2127938372198863056)）
- Sakana AI发布首款免费手机应用，已在日本、美国等多个地区上线iOS与Android版本。（[X / Sakana AI](https://x.com/SakanaAILabs/status/2127928209354445249)）
- Meta的Muse Charm AI可穿戴设备正式开售，据报道售价为299美元。（[The Verge](https://www.theverge.com/tech/1037317/meta-muse-charm-ai-agent-gadget-price-release-date)）

---

完整日报：[12月2日晚报网页](https://mmlong818.github.io/ai-pulse/zh/day/2026-12-02.html)

历史存档：[猫叔的AI资讯雷达存档](https://mmlong818.github.io/ai-pulse/zh/archive.html)



说明：本文为 AI 自动采编稿，所有事实以文中原始信源为准；如发现时间或事实错误，会在网页版本中优先修正。