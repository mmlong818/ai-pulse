# 猫叔的AI资讯雷达｜12月24日晚报：腾讯开源混元 Hy4.1 Flash，强化低成本智能体

这是「猫叔的AI资讯雷达」12月24日晚报。

本期由 AI 自动检索、筛选、撰写并附原始信源；时间口径按北京时间晚报窗口归档。

**今晚重点**：腾讯发布并开源混元 Hy4.1 Flash，OSWorld 2.1 成功率升至 74.9%，价格不变，并获得 vLLM、SGLang 首日支持。

## 深度简报目录

- 腾讯开源混元 Hy4.1 Flash，强化低成本智能体
- OpenAI为 ChatGPT 和 Codex 加入立体声生成功能

## 快讯预览

- 亚马逊云科技为 AI 智能体引入硬预算控制，避免账单告警出现时成本已经大幅累积。
- 一套国产 AI 系统据报道在新药结构预测中取得 82% 的首选成功率。
- 北大系团队推出科研个人智能体 Fili，可从论文追踪一路延伸到实验工作。
- 腾讯混元宣布，Hy4.1 Flash 获得 vLLM 与 SGLang 两大推理框架的首日支持。
- Claude Code 之父透露自己已告别命令行，显示编程工作流正转向更可视化或更隐形的交互方式。
- 谷歌发布 Gemini Helium，提供百万 token 上下文，标价为每百万输入 token 1.5 美元、输出 token 7.5 美元。
- OpenAI 发布 GPT-6.2 Cyber，据报道在 ExploitBench Plus 网络安全测试中取得 82.7% 分数。
- Artificial Analysis 测试显示，Gemini Helium 在编程智能体指数得分 50，且比 Gemini 4 Hydrogen 使用更少轮次、成本更低。
- WPS 展示了一款面向职场人的 AI 助手，主打接管年终汇报等繁琐任务。
- 可灵 AI 转发用户分析称，Kling 4.5 Preview 在文生视频和图生视频中均排名第一。

## 1. 腾讯开源混元 Hy4.1 Flash，强化低成本智能体

腾讯发布并开源混元 Hy4.1 Flash，OSWorld 2.1 成功率升至 74.9%，价格不变，并获得 vLLM、SGLang 首日支持。

腾讯正式发布并开源 Hy4.1 Flash。这款轻量级混合专家模型面向日常办公、前端开发和电脑操作智能体，权重已同步上线 Hugging Face、ModelScope 与 AtomGit，vLLM 和 SGLang 也在首日提供支持。

### 性能提升，价格不变

Hy4.1 Flash 延续 Hy4 Flash 的 2200 亿总参数规模、约 120 亿激活参数和 100 万 token 上下文窗口。腾讯称，新模型重点提升了 PPT、Word 文档和表格处理能力，也改善了前端代码生成，以及网页操作、表单填写和文件整理等任务。

在 OSWorld 2.1 电脑操作基准中，Hy4.1 Flash 的任务成功率为 74.9%，比 Hy4 Flash 提高 6.8 个百分点。腾讯还称，根据志愿者反馈，新模型速度提升 25%，总 token 消耗下降超过 30%。价格则维持不变：输入每百万 token 0.5 元，输出 2 元，缓存命中 0.02 元。

### 为什么值得关注

这次发布的看点在于，腾讯同时给出了开放权重、推理框架首日适配，以及 WorkBuddy、元宝、企业微信、QQ、腾讯新闻和 OpenRouter 等多渠道落地。Hy4.1 Flash 因此不只是一次产品更新，也是在争夺高频智能体任务的实际部署入口。

需要注意的是，授权条款对超过特定营收或用户规模的模型服务商提出了额外要求，OSWorld 成绩目前也主要来自厂商披露，尚未经过独立审计。即便如此，100 万 token 上下文、电脑操作能力和不变的低价组合，仍让它成为今天亚洲 AI 市场最清晰的信号之一：开放模型正在从“可下载”走向“可执行”。

### 猫叔判断

腾讯真正押注的不是 220B 参数，而是权重与 vLLM、SGLang 同日到位；部署门槛降了，商业授权仍可能卡住大规模托管。

**原始信源**

- [Tencent Hunyuan Hy4.1 Flash on Hugging Face](https://huggingface.co/tencent/Hy4.1-flash)
- [Tencent-Hunyuan/Hy4.1-flash GitHub repository](https://github.com/Tencent-Hunyuan/Hy4.1-flash)
- [腾讯混元发布 Hy4.1 flash 模型](https://www.ithome.com/1/046/799.htm)

原文链接：[腾讯开源混元 Hy4.1 Flash，强化低成本智能体｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/tencent-hy41-flash-open-weights.html)

---

## 2. OpenAI为 ChatGPT 和 Codex 加入立体声生成功能

OpenAI 在 ChatGPT 和 Codex 中上线文本生成分层立体声音频，可制作音效、环境声、配乐和合成语音。

OpenAI 为 ChatGPT 和 Codex 加入专用声音生成模型，付费用户可以通过文字提示生成分层立体声音频。这项能力面向游戏、视频、动画及其他创意项目，试图把原本需要独立音频工具完成的工作直接放进 AI 工作流。

### 从文字生成声音场景

用户可以描述音效、环境声、器乐和语音，并指定它们在场景中的出现时间。OpenAI 称，系统能够组合完整的分层声音景观；在 GPT-6.3 Astra 的配合下，还可以利用项目中的视觉和音频上下文，让声音与画面事件保持同步。

目前，这项功能已在桌面端和网页端向 Go 及以上付费 ChatGPT 套餐开放，也接入 Codex，但尚未提供 API。OpenAI 文档显示，系统只能根据文字生成新的音频，不能编辑用户上传的录音；对话和旁白可以使用合成声音，但不支持声音克隆。

### 为什么值得关注

这次更新的战略意义在于，生成式 AI 正从文字、图片和视频继续延伸到完整的声音制作。OpenAI 把声音生成放进 ChatGPT 和 Codex，实际上是在把产品从聊天入口推向创作工作台。Codex 的接入尤其值得注意：开发者可以在写代码的同时，为游戏或互动媒体快速制作声音原型。

不过，限制也很明确：不能编辑上传音频，没有 API，且付费用户仍受使用额度约束。因此，它目前更像 ChatGPT 内部的创作能力，而不是面向专业音频公司的基础设施。它能否成为真正的生产工具，取决于时序、连续性和可控性是否足够稳定，而不只是偶尔生成一段听起来不错的声音。

### 猫叔判断

OpenAI 现在能生成声音，却不能编辑上传音频，也没有 API；这是 ChatGPT 的工作流入口，不是专业音频平台的底座。

**原始信源**

- [Sound generation in ChatGPT and Codex](https://community.openai.com/t/sound-generation-in-chatgpt-and-codex/1447015)
- [OpenAI Sound System Card](https://deploymentsafety.openai.com/sound)
- [Generating sound in ChatGPT and Codex](https://help.openai.com/en/articles/20001764-generating-sound-in-chatgpt-and-codex)

原文链接：[OpenAI为 ChatGPT 和 Codex 加入立体声生成功能｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/openai-chatgpt-codex-sound-generation.html)

## 一句话快讯
- 亚马逊云科技为 AI 智能体引入硬预算控制，避免账单告警出现时成本已经大幅累积。（[InfoQ 中文](https://www.infoq.cn/article/gVI3R84XyoOflhtsJRkb?utm_source=rss&utm_medium=article)）
- 一套国产 AI 系统据报道在新药结构预测中取得 82% 的首选成功率。（[量子位](https://www.qbitai.com/2026/12/519324.html)）
- 北大系团队推出科研个人智能体 Fili，可从论文追踪一路延伸到实验工作。（[量子位](https://www.qbitai.com/2026/12/519301.html)）
- 腾讯混元宣布，Hy4.1 Flash 获得 vLLM 与 SGLang 两大推理框架的首日支持。（[X @TencentHunyuan](https://x.com/TencentHunyuan/status/2136013556261015944)）
- Claude Code 之父透露自己已告别命令行，显示编程工作流正转向更可视化或更隐形的交互方式。（[量子位](https://www.qbitai.com/2026/12/519147.html)）
- 谷歌发布 Gemini Helium，提供百万 token 上下文，标价为每百万输入 token 1.5 美元、输出 token 7.5 美元。（[MarkTechPost](https://www.marktechpost.com/2026/12/23/google-gemini-helium-release/)）
- OpenAI 发布 GPT-6.2 Cyber，据报道在 ExploitBench Plus 网络安全测试中取得 82.7% 分数。（[MarkTechPost](https://www.marktechpost.com/2026/12/23/openai-gpt-6-2-cyber-release/)）
- Artificial Analysis 测试显示，Gemini Helium 在编程智能体指数得分 50，且比 Gemini 4 Hydrogen 使用更少轮次、成本更低。（[X @ArtificialAnlys](https://x.com/ArtificialAnlys/status/2135980867759857671)）
- WPS 展示了一款面向职场人的 AI 助手，主打接管年终汇报等繁琐任务。（[量子位](https://www.qbitai.com/2026/12/519165.html)）
- 可灵 AI 转发用户分析称，Kling 4.5 Preview 在文生视频和图生视频中均排名第一。（[X @Kling_ai](https://x.com/Kling_ai/status/2135928273834295543)）
- 亚马逊云科技为 Bedrock AgentCore 引入第三方护栏，让智能体开发者可在生产流程中接入外部安全控制。（[AWS Machine Learning](https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/)）
- Physical Intelligence 创始人 Pieter Abbeel 称，机器人或能在一年内学会组装家具。（[IT之家](https://www.ithome.com/1/046/636.htm)）
- 微软新版 Windows 11 照片应用据称大量核心代码由 AI 生成。（[IT之家](https://www.ithome.com/1/046/635.htm)）
- Google AI Studio 负责人 Logan Kilpatrick 称，个人 AI 智能体会让日常生活像第二份工作。（[Interface Wire](https://interfacewire.com/articles/1-google-ai-studio-chief-personal-ai-agents-make-life-feel-like-work)）

---

完整日报：[12月24日晚报网页](https://mmlong818.github.io/ai-pulse/zh/day/2026-12-24.html)

历史存档：[猫叔的AI资讯雷达存档](https://mmlong818.github.io/ai-pulse/zh/archive.html)



说明：本文为 AI 自动采编稿，所有事实以文中原始信源为准；如发现时间或事实错误，会在网页版本中优先修正。