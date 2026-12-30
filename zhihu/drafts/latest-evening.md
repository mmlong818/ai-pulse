# 猫叔的AI资讯雷达｜12月30日晚报：通义千问发布图像3.5，主攻连续编辑与商业生产

这是「猫叔的AI资讯雷达」12月30日晚报。

本期由 AI 自动检索、筛选、撰写并附原始信源；时间口径按北京时间晚报窗口归档。

**今晚重点**：阿里新图像模型支持最多10张参考图、透明背景和超百轮连续编辑，试图把生成式图片直接推进到商业设计流程。

## 深度简报目录

- 通义千问发布图像3.5，主攻连续编辑与商业生产
- 小米发布Robotics-2，押注通用机器人基座模型

## 快讯预览

- 谷歌从 Pixel 手机上移除了曾在发布时重点宣传的 AI 相机教练功能。
- 一篇解析文章梳理了智能体运行框架在架构、成本和长任务失败模式上的关键问题。
- Devframe 发布，定位为支持可插拔开发工具的框架无关基础架构。
- 高德发布具身智能仿真平台 ABot-Sim 0，打通训练链路，真机补拣货成功率超 90%。
- Sakana AI CEO David Ha 称，基础模型可能是人类史上贬值最快的资产，并谈及工业应用。
- 哔哩哔哩年度 AI 竞技场显示，00 后创作者占比过半，生活兴趣类测评最受欢迎。
- 阿里发布 Qwen-Audio-4，报道显示其语音合成能力位居全球第一。
- 月之暗面称研究者已基于 Kimi 开放权重构建专用模型，并推出面向科研的 Kimi 工作流。
- Meshy 发布 T3，改进拓扑连续性和角色面部几何，并支持多边形数量控制。
- Simon Willison 在 12 月 30 日的技术更新中介绍了 Jarvis 项目及其 AI 相关进展。

## 1. 通义千问发布图像3.5，主攻连续编辑与商业生产

阿里新图像模型支持最多10张参考图、透明背景和超百轮连续编辑，试图把生成式图片直接推进到商业设计流程。

阿里12月30日发布Qwen-Image-3.5，将其定位为兼顾图像生成与编辑的统一模型，而不是只能根据提示词一次性出图的工具。模型最多支持10张参考图，可使用区域选择、蒙版和笔刷标注，并宣称在超过100轮连续编辑中保持画面一致性。

### 编辑能力成为核心卖点

这次更新明显瞄准设计和电商团队的实际工作流。Qwen-Image-3.5可以分别组合人物、商品、背景和风格参考图，并原生输出四通道RGBA图像，直接生成透明底Logo、图标和商品抠图，减少后续去背景环节。阿里还表示，模型支持数十种语言的文字渲染，并通过智能体式架构增强提示词理解和现实世界知识。

该模型已通过阿里云百炼在新加坡、美国、德国、日本等国际区域以及中国地区提供服务。官方文档同时给出了API调用和编辑示例，因此这并不只是一次榜单成绩发布：开发者可以立即把它接入已有的生产流程。

### 为什么重要

图像模型如今已经很擅长生成漂亮的第一版，但真正昂贵的环节往往是反复修改和局部替换。多参考图、蒙版、透明输出和长编辑链，正面瞄准了这类瓶颈。连续编辑上百轮、复杂文字排版和不同语言效果仍需独立测试，但Qwen-Image-3.5的方向已经很清晰：把图片生成从一次性展示，推进为可持续修改的设计资产流程。

**猫叔判断：** 真正有价值的不是榜单名次，而是原生RGBA和百轮以上连续编辑，它们可能直接砍掉商业设计中的多个手工步骤。

**原始信源**

- [Qwen-Image-3.5 - Alibaba Cloud Model Studio Documentation](https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5)
- [Generate and edit images with Qwen - Alibaba Cloud](https://www.alibabacloud.com/help/en/model-studio/qwen-image-edit-guide)
- [Alibaba Qwen Releases Qwen-Image-3.5 for 100+ Round Image Editing](https://www.marktechpost.com/2026/12/30/alibaba-qwen-image-3-5-image-editing-model/)

原文链接：[通义千问发布图像3.5，主攻连续编辑与商业生产｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/qwen-image-35-reframes-editing.html)

---

## 2. 小米发布Robotics-2，押注通用机器人基座模型

小米推出面向真实世界的机器人基座模型，试图把感知、规划和执行能力沉淀为可跨任务复用的平台。

小米12月30日发布Xiaomi-Robotics-2，将其描述为面向真实世界通用机器人的基座模型。此次发布把小米放入中国机器人竞争的新一轮赛道：企业正在从单点操作演示，转向打造能够跨任务、跨机体复用的机器人智能底座。

### 从演示动作走向基础模型

这次发布的重要性，在于小米把机器人进展更多表述为模型问题，而不只是硬件问题。一个通用机器人基座模型，需要把视觉感知、语言或任务指令、动作规划和底层控制连接起来，并在真实环境的不确定性下持续工作。小米的定位是让Robotics-2成为多个机器人共用的基础，而不是绑定某条工厂流程的专用控制器。

这一发布也赶上中国机器人产业密集布局的阶段。国内实验室和厂商正把模型、仿真平台与硬件同时推进，希望打通从训练数据到实际部署的闭环。机器人智能能否落地，取决于模型、机体、训练环境和失败数据采集成本之间能否形成有效循环。

### 关键证据仍然缺位

目前公开信息还不足以证明模型具备多广泛的迁移能力。小米尚未披露足够详细的训练数据、跨任务评测、权重或评测代码，也没有展示它在受控演示之外的稳定表现。因此，把Robotics-2直接称为通用机器人突破仍然过早。

但它的战略信号不容忽视。小米拥有消费电子规模、制造体系和庞大的硬件生态，如果Robotics-2最终能服务于不同形态的机器人，其意义可能超过单一人形机器人产品。现阶段，它更像一个值得持续跟踪的产业押注，真正的说服力还要靠部署数据补上。

**猫叔判断：** 小米的硬件触达能力让Robotics-2值得关注，但没有迁移评测和公开成果前，“通用”仍是产品路线，而不是已被证明的能力。

**原始信源**

- [小米发布Xiaomi-Robotics-2，走向真实世界的通用机器人基座模型](https://www.qbitai.com/2026/12/520099.html)

原文链接：[小米发布Robotics-2，押注通用机器人基座模型｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/xiaomi-robotics-2-foundation-model.html)

## 一句话快讯
- 谷歌从 Pixel 手机上移除了曾在发布时重点宣传的 AI 相机教练功能。（[The Verge](https://www.theverge.com/tech/1063485/google-pixel-ai-removes-camera-coach-feature)）
- 一篇解析文章梳理了智能体运行框架在架构、成本和长任务失败模式上的关键问题。（[MarkTechPost](https://www.marktechpost.com/2026/12/30/what-is-an-agent-harness/)）
- Devframe 发布，定位为支持可插拔开发工具的框架无关基础架构。（[InfoQ 中文](https://www.infoq.cn/article/eUWaqIfApBLcBNB44exF?utm_source=rss&utm_medium=article)）
- 高德发布具身智能仿真平台 ABot-Sim 0，打通训练链路，真机补拣货成功率超 90%。（[量子位](https://www.qbitai.com/2026/12/520106.html)）
- Sakana AI CEO David Ha 称，基础模型可能是人类史上贬值最快的资产，并谈及工业应用。（[X @SakanaAILabs](https://x.com/SakanaAILabs/status/2138162090422780170)）
- 哔哩哔哩年度 AI 竞技场显示，00 后创作者占比过半，生活兴趣类测评最受欢迎。（[量子位](https://www.qbitai.com/2026/12/520088.html)）
- 阿里发布 Qwen-Audio-4，报道显示其语音合成能力位居全球第一。（[量子位](https://www.qbitai.com/2026/12/520085.html)）
- 月之暗面称研究者已基于 Kimi 开放权重构建专用模型，并推出面向科研的 Kimi 工作流。（[X @Kimi_Moonshot](https://x.com/Kimi_Moonshot/status/2138113841242529881)）
- Meshy 发布 T3，改进拓扑连续性和角色面部几何，并支持多边形数量控制。（[X @MeshyAI](https://x.com/MeshyAI/status/2138111309707432055)）
- Simon Willison 在 12 月 30 日的技术更新中介绍了 Jarvis 项目及其 AI 相关进展。（[Simon Willison](https://simonwillison.net/2026/Dec/30/jarvis/)）
- GitHub展示了把员工重复任务封装成可复用Copilot Agent技能的方法。（[X / GitHub](https://x.com/github/status/2138073840215371882)）
- Amazon Ergo发布一天后登上Hugging Face趋势榜首，三周内催生了150多个社区模型仓库。（[X / AWS Developers](https://x.com/awsdevelopers/status/2138054210344149401)）

---

完整日报：[12月30日晚报网页](https://mmlong818.github.io/ai-pulse/zh/day/2026-12-30.html)

历史存档：[猫叔的AI资讯雷达存档](https://mmlong818.github.io/ai-pulse/zh/archive.html)



说明：本文为 AI 自动采编稿，所有事实以文中原始信源为准；如发现时间或事实错误，会在网页版本中优先修正。