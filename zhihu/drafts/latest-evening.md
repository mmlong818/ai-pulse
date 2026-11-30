# 猫叔的AI资讯雷达｜11月30日晚报：通义千问发布全双工语音模型，瞄准实时智能体

这是「猫叔的AI资讯雷达」11月30日晚报。

本期由 AI 自动检索、筛选、撰写并附原始信源；时间口径按北京时间晚报窗口归档。

**今晚重点**：阿里巴巴推出可同时听说的 Qwen-Audio-3.1-Live，并允许语音前端与后端模型协同完成工具调用和复杂任务。

## 深度简报目录

- 通义千问发布全双工语音模型，瞄准实时智能体
- Sakana AI 推出连续记忆架构，探索模型持久学习
- 腾讯混元 Hy3D 3.6 升级，瞄准专业级 3D 资产生产
- Reflection 开源 Iris 安全评测集，呼吁 NIST 制定开放模型规范

## 快讯预览

- Shopify 推出 Remote Dev，用于协调 AI 驱动的移动应用开发。
- InfoQ 文章认为，分布式系统正向智能体架构演进，并带来新的协同与可靠性要求。
- InfoQ 文章总结 AI 智能体访问企业资源时的身份、权限与审计实践。
- 70 多家机器人公司支持一种优化 Ego 视频位姿恢复的方法，可减少 43% GPU 用时。
- Dreamina 宣布 Seed Audio 1.5 上线，可依据视频参考生成角色对白、背景音与音乐。
- 物原科技发布物理世界模拟器 TensorOrbit，号称约十秒生成自主进化训练场。
- 范式智能开源 Phai-A1 与 Phai-M1，并将权重发布至 Hugging Face 和 ModelScope。
- AWS 宣布 Team Yellow 凭 AI 家庭应用 Funmily 赢得 Road to re:Invent 2026 黑客松及 10 万美元奖金。
- Sakana AI 成立 Sakana Defense，专注防务与情报领域的 AI 应用。

## 1. 通义千问发布全双工语音模型，瞄准实时智能体

阿里巴巴推出可同时听说的 Qwen-Audio-3.1-Live，并允许语音前端与后端模型协同完成工具调用和复杂任务。

### 发布了什么
阿里巴巴通义千问团队发布 Qwen-Audio-3.1-Live，一款面向实时交互的全双工语音模型。它支持文本与音频输入输出、函数调用，并提供两种工作方式：客户端模式由应用负责具体任务；Responses 模式则由 QwenCloud 将语音前端连接到指定的后端模型。

真正值得关注的是这种分工。语音模型负责低延迟交流，另一个模型负责较长链路的推理和工具操作。当智能体正在搜索、调用接口或执行任务时，前端可以继续向用户播报进度，而不必让对话陷入长时间沉默。官方文档还显示，系统指令与函数配置合计最多支持 65,536 个 token，服务按连接时长计费，而不是只按文本 token 计费。

### 为什么重要
过去的语音智能体大多仍像电话语音菜单：用户说完、系统等待、模型处理、再给出回答。全双工能力改变的是交互方式本身，让打断、附和式回应和任务进度播报成为原生能力。客服、翻译、辅导和免手操作等场景，可能因此获得比单纯提高识别准确率更明显的体验改善。

但它仍是一个语音组件，并非完整的自治智能体。最终效果取决于后端模型、工具权限、打断处理和应用层可靠性。即便如此，阿里巴巴已经把语音定位为智能体的操作界面，而不只是转写功能；这为亚洲开发者构建连续语音工作流提供了新的基础模块。

**Uncle Cat take：** 65,536 token 的指令空间加上独立后端设计，说明它升级的是智能体入口，而非单纯做语音炫技。

**原始信源**

- [Alibaba Qwen announcement on X](https://x.com/Alibaba_Qwen/status/2127335657353969688)
- [Qwen-Audio-3.1-Live documentation](https://docs.qwencloud.com/models/qwen-audio-3-1-live)
- [Qwen-Audio-3.1-Realtime technical report](https://arxiv.org/abs/2609.25176)

原文链接：[通义千问发布全双工语音模型，瞄准实时智能体｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/qwen-audio-live-agent-voice.html)

---

## 2. Sakana AI 推出连续记忆架构，探索模型持久学习

Sakana AI 为 Continuous Thought Machine 增加长短期记忆与推理时可塑性，试图解决模型长期保留和持续适应难题。

### 研究新增了什么
Sakana AI 发布 Continuous Memory Machine 和 Plastic Continuous Thought Machine，分别从记忆结构和推理时权重变化两个方向扩展其仿生 Continuous Thought Machine。早期 CTM 通过神经元级时间处理和同步信号形成内部表示，但信息主要被压缩进近期活动窗口和不断衰减的同步状态，长期保留能力受到限制。

Continuous Memory Machine 将短期记忆与长期记忆拆成不同的矩阵式循环状态，再由 Transformer 同时更新，并允许信息在两类记忆之间双向读写。Sakana 称，该架构在算法和推理任务上超过多种循环网络及记忆增强基线，并展现出较为可解释的记忆访问模式。

Plastic CTM 则选择另一条路径：模型在推理过程中改变部分权重，用持续产生的神经同步信号驱动快速更新。在持续学习实验中，关闭可塑性后，Plastic CTM 的性能明显下降。这表明自适应权重确实承载了任务相关信息，而不是只在架构图中增加一个概念模块。

### 为什么重要
当前大多数生产级 AI 把记忆处理成外部检索系统，或者简单扩大上下文窗口。Sakana 探索的是更激进的方向：让记忆成为循环计算本身的一部分，使模型根据此前经历改变处理新输入的方式。如果这种方法能够扩展，它可能为长期运行的智能体提供另一条路线，减少每次都从头拼接历史上下文的需要。

但证据仍处于早期阶段。现有结果来自研究任务，还没有经过真实部署中噪声用户、冲突记忆、隐私要求和工具变化的考验。这些模型也远未证明具备前沿语言模型的通用能力。它仍然值得关注，是因为它针对一个单独扩大上下文窗口尚未漂亮解决的问题给出了明确架构答案：让模型随着时间持续适应。

**Uncle Cat take：** 关闭可塑性后性能下滑是最有说服力的证据，但还不能证明这套机制能撑过真实规模部署。

**原始信源**

- [From Continuous Thought to Continuous Memory](https://pub.sakana.ai/cmm/)
- [Sakana AI announcement on X](https://x.com/SakanaAILabs/status/2127383746383130663)
- [Continuous Thought Machines code repository](https://github.com/SakanaAI/continuous-thought-machines/)

原文链接：[Sakana AI 推出连续记忆架构，探索模型持久学习｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/sakana-continuous-memory-machines.html)

---

## 3. 腾讯混元 Hy3D 3.6 升级，瞄准专业级 3D 资产生产

腾讯发布 Hy3D 3.6，强化高面数几何和 PBR 材质，并接入云 API、游戏资产和影视制作等专业流程。

### 发布了什么
腾讯发布混元 3D 模型 Hy3D 3.6，目标从快速生成消费级概念图，进一步转向专业资产制作。腾讯称，新版本重点改善高面数几何、表面干净度、结构细节和基于物理渲染的材质表现，可处理皮肤、布料、金属、木材和皮革等材质。

Hy3D 3.6 已通过腾讯云 TokenHub 提供 API，并接入腾讯设计智能体 Miora、腾讯游戏专业资产生成平台 LAP，以及面向影视制作的 WorkRally。腾讯介绍称，模型使用变分自编码器以统一方式压缩表示几何和纹理，再由扩散 Transformer 根据参考图同步生成两者。

腾讯还表示，数百名专业 3D 艺术家和建模师参与了盲测，Hy3D 3.6 在几何质量、纹理质量和可用性方面优于可比模型。不过，这些结果来自厂商组织的评测，更适合看作方向性信号，而不是独立排名。

### 为什么重要
3D 生成正在从概念草图走向可以交给游戏引擎、动画软件和制作团队继续使用的生产资产。高面数模型和 PBR 贴图，正好对应两个现实瓶颈：几何结构需要大量清理，以及材质在不同光照下缺乏可信表现。

腾讯的分发方式与模型升级同样重要。把 Hy3D 3.6 放进游戏、设计和影视工作流后，价值可以由最终完成的资产衡量，而不只是生成次数。真正尚未证明的是，模型输出更干净后，能否在拓扑修复、绑定、UV 展开和引擎导入等环节持续减少艺术家的总工时。

**Uncle Cat take：** 200 万面数和 8K 贴图不是终点，只有能减少后期修模时间，才算真正进入生产环节。

**原始信源**

- [Tencent announcement on Hy3D 3.6](https://x.com/TencentHunyuan/status/2127381848011731395)
- [Tencent launches Hy3D 3.6](https://www.prnewswire.com/news-releases/tencent-launches-hy3d-3-6-to-advance-professional-3d-asset-generation-302952420.html)
- [腾讯混元 3D 升级 3.6](https://developer.cloud.tencent.com/article/2795594)

原文链接：[腾讯混元 Hy3D 3.6 升级，瞄准专业级 3D 资产生产｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/tencent-hy3d-36-professional-assets.html)

---

## 4. Reflection 开源 Iris 安全评测集，呼吁 NIST 制定开放模型规范

Reflection 发布覆盖 15 类风险的 1500 条人工对话评测集，并建议 NIST 为开放权重模型建立自愿性安全标准。

### 发生了什么
Reflection AI 发布 Iris Safety Evaluations v1，一套包含 1500 条人工编写英文对话的开放评测集，覆盖 15 类有害内容。配套代码已在 GitHub 发布，数据集则上传至 Hugging Face。Reflection 称，该评测不仅检查模型能否拒绝真正危险的请求，也检查模型面对无害或模糊请求时是否仍能提供有用回答。

这次发布还伴随着一项政策建议：希望美国国家标准与技术研究院 NIST 为开放权重模型制定自愿性安全指导。Reflection 倡议的重点包括可重复评测、透明度和问责，而不是用单一的“通过/不通过”分数判断安全性。公司认为，随着开放模型被企业、政府和私人用户广泛部署，统一标准有助于比较不同模型的安全声明。

该评测的核心观察是，模型面对明显安全或明显危险的问题时表现往往相近，但在灰色地带和对抗性请求上会出现明显分化。这提醒开发者，简单统计拒答率或只使用合成测试集，可能无法反映真实风险。

### 为什么重要
开放权重模型把控制权和部署责任分散到更多主体手中。权重一旦公开，模型开发者无法集中更新所有防护措施，也无法检查每个下游系统。因此，一套可复现的公共评测即使不能覆盖所有滥用方式，仍具有基础设施价值。

局限也必须说清楚：Iris 目前只覆盖英文，由模型开发商发布，且发布方本身希望影响行业标准讨论。它更像有用的工具，而不是中立认证体系。真正值得关注的是，公开可运行的基准与具体标准建议同时出现，说明开放模型的安全问题正在从厂商承诺，转向必须随权重一起部署的评测和治理层。

**Uncle Cat take：** Iris 的价值不在 1500 这个数字，而在人工灰区问题揭开了拒答率掩盖的安全漏洞。

**原始信源**

- [Iris Safety Evaluations v1](https://reflection.ai/blog/iris-safety-evaluations)
- [Why NIST should develop guidance for open-weight model safety](https://reflection.ai/blog/why-nist-should-develop-guidance-for-open-weight-model-safety)
- [Iris Safety Evaluations code and dataset announcement](https://reflection.ai/project-iris/blog/open-model-safety-lessons)

原文链接：[Reflection 开源 Iris 安全评测集，呼吁 NIST 制定开放模型规范｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/reflection-iris-safety-evaluations.html)

## 一句话快讯
- Shopify 推出 Remote Dev，用于协调 AI 驱动的移动应用开发。（[InfoQ 中文](https://www.infoq.cn/article/p1T4GMO9EiC6Lz1AKswu)）
- InfoQ 文章认为，分布式系统正向智能体架构演进，并带来新的协同与可靠性要求。（[InfoQ 中文](https://www.infoq.cn/article/et5NTZgD7ZSiBz6p3I59)）
- InfoQ 文章总结 AI 智能体访问企业资源时的身份、权限与审计实践。（[InfoQ 中文](https://www.infoq.cn/article/YUzfNZZD8CZQqfJAGBl6)）
- 70 多家机器人公司支持一种优化 Ego 视频位姿恢复的方法，可减少 43% GPU 用时。（[量子位](https://www.qbitai.com/2026/11/513919.html)）
- Dreamina 宣布 Seed Audio 1.5 上线，可依据视频参考生成角色对白、背景音与音乐。（[X / Dreamina AI](https://x.com/dreamina_ai/status/2127302510985744881)）
- 物原科技发布物理世界模拟器 TensorOrbit，号称约十秒生成自主进化训练场。（[量子位](https://www.qbitai.com/2026/11/513865.html)）
- 范式智能开源 Phai-A1 与 Phai-M1，并将权重发布至 Hugging Face 和 ModelScope。（[量子位](https://www.qbitai.com/2026/11/513820.html)）
- AWS 宣布 Team Yellow 凭 AI 家庭应用 Funmily 赢得 Road to re:Invent 2026 黑客松及 10 万美元奖金。（[X / AWS Developers](https://x.com/awsdevelopers/status/2127243787587965061)）
- Sakana AI 成立 Sakana Defense，专注防务与情报领域的 AI 应用。（[X / Sakana AI](https://x.com/SakanaAILabs/status/2127222321589153851)）

---

完整日报：[11月30日晚报网页](https://mmlong818.github.io/ai-pulse/zh/day/2026-11-30.html)

历史存档：[猫叔的AI资讯雷达存档](https://mmlong818.github.io/ai-pulse/zh/archive.html)



说明：本文为 AI 自动采编稿，所有事实以文中原始信源为准；如发现时间或事实错误，会在网页版本中优先修正。