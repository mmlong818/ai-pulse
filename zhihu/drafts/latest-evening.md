# 猫叔的AI资讯雷达｜12月3日晚报：八大科技公司敦促加速迁移后量子加密

这是「猫叔的AI资讯雷达」12月3日晚报。

本期由 AI 自动检索、筛选、撰写并附原始信源；时间口径按北京时间晚报窗口归档。

**今晚重点**：亚马逊、Anthropic、苹果等八家公司支持政府指引，呼吁机构尽快迁移至 NIST 后量子密码标准。

## 深度简报目录

- 八大科技公司敦促加速迁移后量子加密
- VisionPsy2 将不到十亿参数的视觉模型推向端侧

## 快讯预览

- 亚马逊云科技发布完全由代理构建的免费 AWS 本地模拟器，可脱离真实云资源测试应用。
- Mistral 在产品中推出 AI 输出标记，结合不可感知文本水印与文件 C2PA 元数据。
- 英伟达开源 Kumo Engine，用于在关系数据库上训练图神经网络。
- 新论文提出雅可比引导：通过短暂写作干预，让语言模型持续进入特定推理模式。
- DualBO 提出多样性感知候选生成，以及结合语义与行为的贝叶斯提示词优化方法。
- 上海创智学院学生据报道从零训练出千亿级参数开源基础模型。
- 可灵展示 Image 4.0 在多场景中保持角色一致性、构建统一视觉世界的创作流程。
- Meshy 与 Polymaker 合作，让用户在 Meshy 生成玩具后使用 Polymaker G-Flex 材料打印。
- 太初元碁与北航杭研院共建异构智能计算联合实验室。
- 阶跃星辰宣布与 Together AI 合作，让全球更多开发者使用 Step 5 的智能与效率。

## 1. 八大科技公司敦促加速迁移后量子加密

亚马逊、Anthropic、苹果等八家公司支持政府指引，呼吁机构尽快迁移至 NIST 后量子密码标准。

### 发生了什么

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和甲骨文发布联合声明，支持美国政府推动机构迁移至美国国家标准与技术研究院（NIST）的后量子密码标准。声明发布于本期窗口内，此前美国网络安全机构已警告，近期涉及 AI 与密码分析的进展，足以让迁移计划提速。

这些公司并未声称当前广泛使用的加密体系已经被攻破。它们支持的是一项面向未来的迁移工程：在量子计算能力或其他新型攻击能力成熟前，保护今天产生的数据和通信，包括防范“先窃取、后解密”的长期风险。相关建议包括采用标准化后量子算法，并尽快升级面向互联网的系统。

### 为什么这次表态分量不同

签署方覆盖云服务商、操作系统和设备平台、互联网基础设施公司以及前沿 AI 实验室。联合声明把 AI 研究、云基础设施和周期漫长的安全工程放到了同一张路线图上，也赋予迁移行动更强的商业推动力。企业接下来需要盘点软件、硬件、证书、数据库和网络协议中的密码依赖，不能再把后量子准备当作安全团队的边缘项目。

目前的直接技术风险仍不确定。公开声明没有披露相关发现的具体细节，英国和美国安全机构也强调，现有研究并不意味着标准化后量子密码方案已经失效。现实含义却很明确：密码系统迁移需要多年，等到出现确定性突破再行动，通常已经太晚。

### 为什么重要

这是本期最重要的 AI 安全新闻，因为它把前沿模型研究转化成了基础设施时间表。真正值得关注的不是一项已经公开的攻击，而是 AI 可能正在压缩机构继续拖延密码升级的安全窗口。

**原始信源**

- [Joint statement on transition to post-quantum cryptography](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography)
- [Tech companies back US call to upgrade encryption systems](https://apnews.com/article/a3b2a091e71e6ab8c166fe07f1cbe0cf)
- [Joint statement from OpenAI on post-quantum cryptography](https://x.com/OpenAI/status/2128337212819357795)

原文链接：[八大科技公司敦促加速迁移后量子加密｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/tech-firms-urge-post-quantum-migration.html)

---

## 2. VisionPsy2 将不到十亿参数的视觉模型推向端侧

QVAC 发布 VisionPsy2 开源权重视觉语言模型，参数规模低于十亿，主攻手机和普通硬件上的本地推理。

### 发布内容

QVAC 发布 VisionPsy2 新一代开源权重视觉语言模型，目标是让多模态能力在端侧设备上运行。此次发布包括约 8.5 亿参数的主模型，以及进一步裁剪的小型版本，并提供可下载权重和面向部署的构建版本，因此它不是单纯的研究预告或产品展示。

模型可以接收图像输入并生成文字响应，同时试图适应消费级设备的内存和延迟限制。项目采用 Apache 2.0 许可证，并通过公开模型仓库提供下载，这为不希望把敏感画面上传云端的开发者降低了使用门槛。

### 为什么规模值得关注

不到十亿参数的多模态模型不可能在通用推理或复杂视觉分析上击败前沿系统，但它的价值并不在那里。它有机会运行在手机、笔记本、边缘计算机和嵌入式设备上，适用于网络不稳定、隐私要求高或云端推理成本过高的场景，包括摄像头、无障碍工具、工业检测、机器人交互和离线助手。

这次发布也说明开源模型的竞争指标正在变化。行业不再只比较最大参数量和最高榜单分数。一个可以下载、量化并在本地执行的模型，对产品团队而言可能比更强但必须依赖远程 GPU 的模型更有价值。当然，紧凑型视觉语言模型仍会受到图像质量、任务类型和硬件加速能力的明显影响。

### 仍待验证的地方

QVAC 的核心卖点是部署可行性，而不是前沿能力。接下来需要在不同手机和边缘设备上进行独立测试，确认它在真实环境中能否兼顾响应速度和准确率。开发者还应关注许可证细节、多语言覆盖、异常图像处理能力，以及模型在安全敏感场景中的失误方式。

### 为什么重要

VisionPsy2 是本期最清晰的开源模型发布之一，因为它瞄准了一个实际瓶颈：让无法承担云端大模型的设备也能获得视觉理解能力。它最终的影响取决于真实部署表现，但端侧多模态的发展方向值得重视。

**原始信源**

- [VisionPsy2: Pushing the Sub-1B Frontier for On-Device VLMs](https://huggingface.co/blog/qvac/visionpsy2)
- [VisionPsy2 model release](https://huggingface.co/qvac/VisionPsy2-850M)

原文链接：[VisionPsy2 将不到十亿参数的视觉模型推向端侧｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/visionpsy2-brings-small-vlms-on-device.html)

## 一句话快讯
- 亚马逊云科技发布完全由代理构建的免费 AWS 本地模拟器，可脱离真实云资源测试应用。（[InfoQ 中文](https://www.infoq.cn/article/ymQ2WvvpstFWS5h0aaWg)）
- Mistral 在产品中推出 AI 输出标记，结合不可感知文本水印与文件 C2PA 元数据。（[X @MistralAI](https://x.com/MistralAI/status/2128416997360775340)）
- 英伟达开源 Kumo Engine，用于在关系数据库上训练图神经网络。（[MarkTechPost](https://www.marktechpost.com/2026/12/03/nvidia-kumo-engine-open-source-relational-graph-learning/)）
- 新论文提出雅可比引导：通过短暂写作干预，让语言模型持续进入特定推理模式。（[arXiv](https://arxiv.org/abs/2612.02867)）
- DualBO 提出多样性感知候选生成，以及结合语义与行为的贝叶斯提示词优化方法。（[arXiv](https://arxiv.org/abs/2612.02673)）
- 上海创智学院学生据报道从零训练出千亿级参数开源基础模型。（[量子位](https://www.qbitai.com/2026/12/514531.html)）
- 可灵展示 Image 4.0 在多场景中保持角色一致性、构建统一视觉世界的创作流程。（[X @Kling_ai](https://x.com/Kling_ai/status/2128325305622499674)）
- Meshy 与 Polymaker 合作，让用户在 Meshy 生成玩具后使用 Polymaker G-Flex 材料打印。（[X @MeshyAI](https://x.com/MeshyAI/status/2128322858980147246)）
- 太初元碁与北航杭研院共建异构智能计算联合实验室。（[量子位](https://www.qbitai.com/2026/12/514527.html)）
- 阶跃星辰宣布与 Together AI 合作，让全球更多开发者使用 Step 5 的智能与效率。（[X @StepFun_ai](https://x.com/StepFun_ai/status/2128304461718417697)）
- OpenAI 与 SpaceX 达成协议，将包括 Astra 在内的 OpenAI 模型接入 SpaceX 的 Build 平台，前身为 Grok Build。（[X / OpenAI](https://x.com/OpenAI/status/2128275305320399293)）

---

完整日报：[12月3日晚报网页](https://mmlong818.github.io/ai-pulse/zh/day/2026-12-03.html)

历史存档：[猫叔的AI资讯雷达存档](https://mmlong818.github.io/ai-pulse/zh/archive.html)



说明：本文为 AI 自动采编稿，所有事实以文中原始信源为准；如发现时间或事实错误，会在网页版本中优先修正。