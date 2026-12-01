# 猫叔的AI资讯雷达｜12月1日晚报：DeepSeek开源昇腾生产级推理代码

这是「猫叔的AI资讯雷达」12月1日晚报。

本期由 AI 自动检索、筛选、撰写并附原始信源；时间口径按北京时间晚报窗口归档。

**今晚重点**：DeepSeek公布面向华为昇腾的生产级推理代码，为国产加速器摆脱CUDA中心化部署提供了可复用路径。

## 深度简报目录

- DeepSeek开源昇腾生产级推理代码
- Artificial Analysis推出跨模型安全指数
- AWS在开发者工具链中加码智能体编程

## 快讯预览

- 小米DriveFoundry技术报告总结自动驾驶大模型面临的六个设计问题。
- 腾讯混元发布HyBioBench，包含研究人员设计的19项真实生命科学智能体任务。
- 百度开源一款仅5亿参数的视觉模型，宣称达到GPT-6.2级视觉能力。
- Interhuman发布Inter-2 Deep，主打解释模型如何读取社交信号。
- Hetzner推出推理API，为模型部署增加了一个更低成本的欧洲选项。
- 印度AI初创公司Soket融资2700万美元，此前投资者曾质疑其打造基础模型的雄心。
- AI整合型初创公司Aries Global获得General Catalyst提供的5亿美元非稀释性资金。
- 经过八年自筹发展后，Visium融资900万美元，扩大面向生物医药的主权AI智能体。
- Claude-BugHunter以开源技能包形式出现，帮助Claude Code参与漏洞赏金工作流。
- 亿脑万象在联合国发布工业大模型，主打将物理AI带入工厂场景。

## 1. DeepSeek开源昇腾生产级推理代码

DeepSeek公布面向华为昇腾的生产级推理代码，为国产加速器摆脱CUDA中心化部署提供了可复用路径。

DeepSeek开源了面向华为昇腾加速器的生产级推理代码。这一动作的战略意义在于：它不只是把模型适配到国产硬件，而是把决定大模型能否低成本运行的服务栈一并公开。

### 开源了什么

项目名为DeepInfer。DeepSeek称，它是支撑自身大规模生产服务的推理框架，支持分布式推理、投机解码、结构化输出等能力，同时提供英伟达GPU和华为昇腾的部署路径。DeepSeek表示，昇腾版本重点优化了生产环境中的低延迟和成本效率。

这与发布一个模型权重或开放API并不相同。真正被公开的是通常留在实验室内部的工程经验，包括调度、内存管理、通信以及解码优化。这些细节往往决定一个模型能否在真实业务中稳定、经济地运行。

### 为什么是昇腾

中国AI产业过去多年主要依靠兼容层和适配工具，把模型迁移到本土芯片上。来自头部开源模型实验室的生产框架，可以为昇腾提供更具说服力的参考负载，也让其他开发者能够检查、修改和测试这套实现。

当然，这并不意味着英伟达的优势已经消失。DeepInfer目前支持的DeepSeek工作负载仍然有限，最终效果还取决于文档质量、算子成熟度、硬件供给，以及第三方能否复现其性能。代码也明显带有DeepSeek自身服务架构的痕迹。

### 为什么重要

真正值得关注的不是又一个模型分数，而是生产推理经验被公开。如果外部团队能够复用这条昇腾路径，部署国产模型时对CUDA生态的依赖就可能下降，国内推理成本和硬件选择也会出现新的平衡点。

**原始信源**

- [DeepInfer deployment documentation](https://github.com/deepseek-ai/DeepInfer/blob/main/doc/inference_deployment_qa.md)
- [DeepSeek DeepInfer repository](https://github.com/deepseek-ai/DeepInfer)
- [国产算力换挡提速：DeepSeek开源昇腾推理代码](https://www.ithome.com/1/035/314.htm)

原文链接：[DeepSeek开源昇腾生产级推理代码｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/deepseek-ascend-inference-code.html)

---

## 2. Artificial Analysis推出跨模型安全指数

Artificial Analysis发布安全指数，把拒答表现与对抗攻击抵抗力纳入模型比较，补足行业长期偏重能力榜单的缺口。

Artificial Analysis推出安全指数，用于比较主流AI模型处理有害请求、正常请求以及常见对抗攻击时的表现。这个榜单为长期由智能和编程分数主导的模型评测市场，增加了风险维度。

### 指数测什么

根据发布信息，指数综合多个评估维度，并对拒答能力给予较高权重。同时发布的企业模型风险分类法，覆盖内容安全、网络安全、数据保护、偏见以及人机交互五类风险。

初步结果呈现出一个值得注意的关系：Artificial Analysis智能指数排名最高的八个模型，在安全指数中得分约为78至81分；其余模型平均约为65分。这一结果反驳了“能力越强就越难治理”的简单判断，也可能说明头部模型供应商在后训练、监控和红队测试上投入更多资源。

### 仍有哪些不确定性

安全榜单的价值取决于测试设计。过度拒答可能带来更高分，而“正常请求是否应该完成”在不同语言、文化和行业中的判断并不总是一致。对抗测试还可能在供应商针对公开题型优化后迅速失去区分度。

相比单一排名，风险分类法可能更适合企业采购，因为它帮助用户区分内容、网络、隐私和交互风险。但现有发布材料并没有证明该指数能够预测生产环境中的真实失效；在生产中，提示更长、工具已接入，用户也会主动寻找防护边界。

### 为什么重要

真正重要的是评测方式开始变化。如果采购方不再接受一个笼统的安全分数，而是要求供应商按风险类别披露结果，模型厂商就必须面对更具体的安全证据。这个指数是新的测量层，不是部署控制的替代品。

**原始信源**

- [Artificial Analysis Safety Index announcement](https://x.com/ArtificialAnlys/status/2127706704251171029)
- [Artificial Analysis Safety Index risk taxonomy](https://x.com/ArtificialAnlys/status/2127706706595692828)
- [Artificial Analysis Safety Index model comparison](https://x.com/ArtificialAnlys/status/2127706710601306598)

原文链接：[Artificial Analysis推出跨模型安全指数｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/artificial-analysis-safety-index.html)

---

## 3. AWS在开发者工具链中加码智能体编程

AWS在re:Invent推出智能体运行框架、协同编程团队和数学化漏洞发现工具，试图把AI开发从演示推进到生产环境。

AWS在re:Invent开发者主题演讲中扩大了软件智能体布局，推出一组用于构建、协作和检查AI生成应用的工具。这些产品把编程智能体接入更完整的云端开发流程，而不是停留在独立聊天界面。

### 新增了哪些能力

AWS展示了Strands Harness。这是一套基于开源Strands Agents SDK的现成智能体运行框架，打包了上下文管理、记忆、工具、技能和工作流状态等能力，支持Python、TypeScript和Rust。AWS还展示了Kiro Crew和Shared Kiro Crew，让多个编程智能体协同工作并共享进展。

AWS同时更新了Amplify，目标是帮助开发者更快地把应用从想法推进到线上环境；还预览了Project C2，一个采用神经符号方法进行漏洞发现的封闭预览项目，以及能够自动发现、排序、验证并修复软件漏洞的AWS Continuum。

### 不只是又一个编程代理

这组发布的战略重点在于整合。AWS试图掌控智能体获取上下文、编写软件、运行测试、发现缺陷和部署上线的完整环境。对客户而言，这提供了从试验走向生产的路径；对AWS而言，则意味着可以进一步控制身份、可观测性和算力使用。

限制也很明显。多智能体协作可能放大错误，而不只是放大产出。AWS在主题演讲中反复强调边界和安全执行，Project C2目前仍然受限开放。Shared Crew最终是否有价值，也要看冲突处理、代码审查质量以及多代理运行成本。

### 为什么重要

云厂商的竞争正在向软件生命周期上游延伸。决定性问题已经不是模型能否在演示中写代码，而是云平台能否让智能体生成的软件在大规模生产中可检查、可测试、可追责。

**原始信源**

- [AWS re:Invent 2026 Developer Keynote](https://www.youtube.com/watch?v=4AiKCcx825g)
- [AWS re:Invent 2026 Developer Keynote transcript](https://singjupost.com/aws-reinvent-2026-developer-keynote-transcript/)
- [At re:Invent, AWS accelerates agentic coding](https://siliconangle.com/2026/11/30/at-reinvent-aws-accelerates-agentic-coding-with-mathematical-bug-hunting-tools-and-self-learning-agents/)

原文链接：[AWS在开发者工具链中加码智能体编程｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/aws-agentic-coding-stack.html)

## 一句话快讯
- 小米DriveFoundry技术报告总结自动驾驶大模型面临的六个设计问题。（[量子位](https://www.qbitai.com/2026/12/514239.html)）
- 腾讯混元发布HyBioBench，包含研究人员设计的19项真实生命科学智能体任务。（[X @TencentHunyuan](https://x.com/TencentHunyuan/status/2127698207656583670)）
- 百度开源一款仅5亿参数的视觉模型，宣称达到GPT-6.2级视觉能力。（[量子位](https://www.qbitai.com/2026/12/514133.html)）
- Interhuman发布Inter-2 Deep，主打解释模型如何读取社交信号。（[SiliconANGLE](https://siliconangle.com/2026/12/01/interhuman-launches-inter-2-deep-an-ai-model-that-explains-how-it-reads-social-signals/)）
- Hetzner推出推理API，为模型部署增加了一个更低成本的欧洲选项。（[Hetzner](https://www.hetzner.com/ai/inference-api/)）
- 印度AI初创公司Soket融资2700万美元，此前投资者曾质疑其打造基础模型的雄心。（[TechCrunch](https://techcrunch.com/2026/12/01/india-leads-sokets-27m-round-after-vcs-doubted-its-ai-model-ambitions/)）
- AI整合型初创公司Aries Global获得General Catalyst提供的5亿美元非稀释性资金。（[TechCrunch](https://techcrunch.com/2026/12/01/ai-rollup-startup-aries-global-lands-500m-in-non-dilutive-funding-from-general-catalyst/)）
- 经过八年自筹发展后，Visium融资900万美元，扩大面向生物医药的主权AI智能体。（[SiliconANGLE](https://siliconangle.com/2026/12/01/after-8-years-bootstrapped-visium-bags-9m-in-funding-to-scale-its-sovereign-biopharma-ai-agents/)）
- Claude-BugHunter以开源技能包形式出现，帮助Claude Code参与漏洞赏金工作流。（[MarkTechPost](https://www.marktechpost.com/2026/11/30/elementalsoul-claude-bughunter-claude-code/)）
- 亿脑万象在联合国发布工业大模型，主打将物理AI带入工厂场景。（[量子位](https://www.qbitai.com/2026/12/514071.html)）
- Cloudflare将Clairic与Clairic-Flash信息抽取模型开放权重，用于结构化数据提取。（[Cloudflare Blog](https://blog.cloudflare.com/open-clairic/)）
- Sakana AI正式推出面向企业的API平台，提供Fugu与Namazu模型及团队、工作区和用量管理。（[X @SakanaAILabs](https://x.com/SakanaAILabs/status/2127584963998711869)）
- 免费开源图像编辑器 Patchy 宣称 PSD 渲染匹配度达 98.7%，正面挑战 Photoshop。（[IT之家](https://www.ithome.com/1/034/792.htm)）
- Fireworks 称，Nexus 编程代理相比全程使用 Opus 可降低 57% 内部 AI 开支，同时保留 98% 准确率。（[X / Fireworks AI](https://x.com/FireworksAI_HQ/status/2127564581837176890)）

---

完整日报：[12月1日晚报网页](https://mmlong818.github.io/ai-pulse/zh/day/2026-12-01.html)

历史存档：[猫叔的AI资讯雷达存档](https://mmlong818.github.io/ai-pulse/zh/archive.html)



说明：本文为 AI 自动采编稿，所有事实以文中原始信源为准；如发现时间或事实错误，会在网页版本中优先修正。