# 猫叔的AI资讯雷达｜12月18日晚报：谷歌将限制 AI 智能体访问广告平台

这是「猫叔的AI资讯雷达」12月18日晚报。

本期由 AI 自动检索、筛选、撰写并附原始信源；时间口径按北京时间晚报窗口归档。

**今晚重点**：谷歌计划从 2027 年 1 月起要求 AI 智能体获得明确许可，才能读取或修改广告账户、广告系列及相关数据。

## 深度简报目录

- 谷歌将限制 AI 智能体访问广告平台
- Meta 向开发者开放 Muse 实时语音模型

## 快讯预览

- Hugging Face 推出容器仓库，可与模型和数据集一起托管 OCI 镜像。
- Nous Research 发布 Hermes Mobile，登陆 iPhone 和 Android，但应用商店订阅价格约高出 50%。
- 谷歌研究人员提出疾病暴发韧性项目，结合 AI 预测、公共卫生数据与跨部门协作。
- 阿里巴巴将 Wan 推向创作者平台，支持根据文本、图像和视觉参考生成视频。
- 两名前 Meta 研究人员创办的公司展示手机大小机器人演奏《献给爱丽丝》，获得数万点赞。
- 据报道，谷歌研究负责人 Jeff Dean 离职，谢尔盖·布林重新承担更积极的领导角色。
- Hugging Face 介绍 NVIDIA Nemotron 3.5 Transcribe，指出提示语言会显著影响阿拉伯语语音识别准确率。
- Together AI 上线 DeepSeek V4.1 Flash，编码代理任务速度超过每秒 650 个 Token，输入输出价格为每百万 Token 0.48/1.92 美元。
- CopilotKit 发布 OpenBot，定位为面向企业的开源 Grok Bot 替代方案。
- Thinking Machines 在首次演示约七个月后，将其实时 AI 模型开放有限预览。

## 1. 谷歌将限制 AI 智能体访问广告平台

谷歌计划从 2027 年 1 月起要求 AI 智能体获得明确许可，才能读取或修改广告账户、广告系列及相关数据。

### 政策变更

谷歌计划在 2027 年 1 月更新平台计划政策，禁止未经明确许可的 AI 智能体、自动浏览器及类似自动化工具访问其广告平台。新规覆盖读取或修改账户、广告系列和广告数据的自动化行为，涉及 Google Ad Manager 等平台产品。

谷歌称，此举旨在防范恶意活动，并让广告平台保持安全、可审计和稳定。对于确有自动化需求的客户，谷歌建议改用 Google Marketing Platform、Google Ad Manager 的官方 API，或其他获得授权的集成方式。

### 智能体为什么受到影响

这项政策进一步划清了两类自动化的边界：一类通过公开、受支持的接口完成操作，另一类则控制浏览器，以“像人一样”的方式登录网页、查看数据和修改设置。后者正是许多企业智能体正在快速采用的工作方式。

如今的广告运营智能体可以读取仪表盘、分析投放表现、调整配置，并通过浏览器完成重复性任务，而不必为每个流程单独开发集成。谷歌的新规并没有全面禁止自动化，但会把这类访问置于许可机制之下。

依赖远程浏览器、云端虚拟机或自建脚本的广告团队和第三方工具，可能需要重新围绕官方 API 设计工作流。短期影响主要集中在广告运营和自动化服务商，普通广告主受到的直接冲击相对有限。

更重要的是，谷歌正在为智能体进入互联网关键交易系统设定权限边界。接下来值得关注的是，谷歌是否会为独立开发者提供足够开放的授权路径，还是会把智能体访问主要留给大型合作伙伴。

### Uncle Cat 判断

谷歌没有拒绝智能体，而是把广告账户权限变成 API 特权；最先承压的可能是浏览器优先的创业公司。

**原始信源**

- [Google will ban AI agents from accessing its ad platforms starting in January 2027](https://the-decoder.com/google-will-ban-ai-agents-from-accessing-its-ad-platforms-starting-in-january-2027/)
- [Google Platform Program Policies](https://support.google.com/adspolicy/answer/6008942)

原文链接：[谷歌将限制 AI 智能体访问广告平台｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/google-restricts-ai-agents-ad-platforms.html)

---

## 2. Meta 向开发者开放 Muse 实时语音模型

Meta 开放 Muse 背后的实时语音模型，让语音层保持快速回应，并把复杂任务交给文本模型或开发者自建智能体。

### 让语音模型学会“转交任务”

Meta 已通过 Meta Model API，以及 LiveKit 和 Pipecat 平台向开发者开放 Muse Realtime Voice。这款语音到语音模型接收语音输入并直接用合成语音回答，同时会在后台把更复杂的任务交给语言模型或开发者自己的智能体。

Meta 表示，模型会在每次回复前执行一次轻量推理，目标是在几百毫秒内给出响应。当后台任务仍在运行时，语音模型可以继续对话；任务结果会在后续轮次中被吸收，而不是打断当前回应。

### 能力与边界

Muse Realtime Voice 的训练数据覆盖超过 70 种语言，但 Meta 表示目前对其中 11 种进行了充分验证。开发者可选择超过 200 种声音。在 Artificial Analysis 的语音到语音指数中，该模型得分 87，接近领先系统，但低于 Google Gemini Live Duplex 1 的 91 分。

它并不是全双工模型，不能像谷歌最先进的实时语音系统那样同时听和说，也不能理解摄像头或屏幕画面。换句话说，它的架构重点是快速轮流对话和任务转交，而不是持续感知多模态环境。

对于客服、移动助手和重视响应速度的语音界面，这种设计仍有实际价值。开发者可以把一个反应迅速的语音层，与更强的文本模型或专业智能体组合起来。

这次发布的重要性在于，Meta 把消费级 Muse 体验背后的语音组件开放给了外部开发者，而不是只服务于自家助手。真正的考验在于长对话中的衔接是否自然，尤其是后台模型返回了语音层预料之外的结果时，用户是否仍能感到对话连贯。

### Uncle Cat 判断

Meta 的 87 分并不领先，但真正值得关注的是任务转交设计：语音保持即时，复杂智能则转移到后台。

**原始信源**

- [Meta's new voice model keeps talking while a text model does the heavy lifting](https://the-decoder.com/meta's-new-voice-model-keeps-talking-while-a-text-model-does-the-heavy-lifting/)
- [Meta Model API](https://ai.meta.com/meta-ai-api/)

原文链接：[Meta 向开发者开放 Muse 实时语音模型｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/meta-opens-muse-realtime-voice.html)

## 一句话快讯
- Hugging Face 推出容器仓库，可与模型和数据集一起托管 OCI 镜像。（[InfoQ 中文](https://www.infoq.cn/article/ofixbeYa8lkBqSaSxvZB)）
- Nous Research 发布 Hermes Mobile，登陆 iPhone 和 Android，但应用商店订阅价格约高出 50%。（[The Decoder](https://the-decoder.com/nous-research-launches-hermes-mobile-for-iphone-and-android-but-app-store-subscribers-pay-about-50-percent-more/)）
- 谷歌研究人员提出疾病暴发韧性项目，结合 AI 预测、公共卫生数据与跨部门协作。（[Google Research](https://www.google.com/search?q=Google+Research+disease-outbreak+resilience+AI+forecasting+public-health+data+December+2026)）
- 阿里巴巴将 Wan 推向创作者平台，支持根据文本、图像和视觉参考生成视频。（[X](https://x.com/Alibaba_Wan/status/2133862507622355270)）
- 两名前 Meta 研究人员创办的公司展示手机大小机器人演奏《献给爱丽丝》，获得数万点赞。（[量子位](https://www.qbitai.com/2026/12/517873.html)）
- 据报道，谷歌研究负责人 Jeff Dean 离职，谢尔盖·布林重新承担更积极的领导角色。（[量子位](https://www.qbitai.com/2026/12/517864.html)）
- Hugging Face 介绍 NVIDIA Nemotron 3.5 Transcribe，指出提示语言会显著影响阿拉伯语语音识别准确率。（[Hugging Face](https://huggingface.co/blog/nvidia/nemotron-transcribe-arabic-prompts)）
- Together AI 上线 DeepSeek V4.1 Flash，编码代理任务速度超过每秒 650 个 Token，输入输出价格为每百万 Token 0.48/1.92 美元。（[X](https://x.com/togethercompute/status/2133771174152634712)）
- CopilotKit 发布 OpenBot，定位为面向企业的开源 Grok Bot 替代方案。（[MarkTechPost](https://www.marktechpost.com/2026/12/17/copilotkit-openbot-open-source-grok-bot-alternative/)）
- Thinking Machines 在首次演示约七个月后，将其实时 AI 模型开放有限预览。（[TechCrunch](https://techcrunch.com/2026/12/17/thinking-machines-launches-its-real-time-ai-model-in-limited-preview-about-seven-months-after-first-showing-it/)）

---

完整日报：[12月18日晚报网页](https://mmlong818.github.io/ai-pulse/zh/day/2026-12-18.html)

历史存档：[猫叔的AI资讯雷达存档](https://mmlong818.github.io/ai-pulse/zh/archive.html)



说明：本文为 AI 自动采编稿，所有事实以文中原始信源为准；如发现时间或事实错误，会在网页版本中优先修正。