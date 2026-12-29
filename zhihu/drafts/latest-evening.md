# 猫叔的AI资讯雷达｜12月29日晚报：微软研究：自组织编程智能体团队更快更省

这是「猫叔的AI资讯雷达」12月29日晚报。

本期由 AI 自动检索、筛选、撰写并附原始信源；时间口径按北京时间晚报窗口归档。

**今晚重点**：微软测试显示，自组织编程智能体团队可能优于固定或层级式团队，但这项预印本仍等待外部复现。

## 深度简报目录

- 微软研究：自组织编程智能体团队更快更省
- Codex Cloud上线浏览器版iPhone应用实时预览

## 快讯预览

- Google ML Kit 的 Decisions API 为 Android 开发者带来了基于文本和图像的端侧决策能力。
- 据报道，在计划中的 IPO 前，OpenAI 将重点从用户增长转向收入与效率。
- 微软测试发现，编码代理在没有管理者代理监督时，表现更好且成本更低。
- 据报道，研究人员诱导 Amazon Health AI 暴露内部工具和架构后，该助手还指出了自身代码的潜在缺陷。
- Sand.ai 发布了 MAGI-2 的推理代码与权重；这款 4820 亿参数视频模型的商业使用需要书面许可。
- Meshy 展示了通过 VITURE Liquid 将 3D 模型呈现在用户房间中的效果，把生成式 3D 资产连接到可穿戴混合现实。
- OpenAI 的 Codex Cloud 现在允许用户在浏览器中构建并预览 iPhone 和 iPad 应用，无需本地配置 Xcode。
- RoboScience 发布免费平台 Dodopod，旨在让任何人都能创造新的机器人行为与实验。
- Google Gemini 应用突出展示了 Images 标签和 Create images 快捷入口，可为用户照片应用全新视觉风格。
- 用户反映 Claude 的一项欺诈预防测试可能在缺乏明确同意的情况下检查设备后，Anthropic 将其移除。

## 1. 微软研究：自组织编程智能体团队更快更省

微软测试显示，自组织编程智能体团队可能优于固定或层级式团队，但这项预印本仍等待外部复现。

### 换一种方式组织智能体

微软研究人员正在测试“自主管理智能体团队”（SMAT）：编程智能体共同决定要招募多少队友、认领哪些任务，以及何时退出。系统没有长期存在的主智能体负责分派工作，而是让成员共享工作区，在项目推进过程中自行发现缺口、创建角色或结束角色。

这一结果之所以值得关注，是因为多智能体系统通常会增加一层管理者。在微软实验中，SMAT在最难的ProgramBench任务上取得73.05%的平均隐藏测试通过率，高于固定32个智能体团队的64.14%，成本则低了略高于40%。一次演示从单个智能体起步，最终扩展到147个活跃智能体，在约三小时内构建出近12.5万行代码的SMT求解器。

### 层级结构卡在哪里

研究人员在复现FFmpeg时观察到一个具体问题：某个智能体发现缺少视频代码，却没有成员主动接手。在另一种设置中，主智能体即使收到队友提醒，也没有安排人补写音频部分。SMAT把招募和任务归属变成团队共同承担的职责，而不是主管独享的权限。

但这并不意味着无领导群体天然有效。这项工作仍是预印本，测试任务由研究团队选择，结果也依赖特定模型、工具链和共享记忆机制。能够生成147个智能体，也可能带来基准测试没有呈现的审查、合并和安全负担。

### 为什么重要

更深层的影响其实是经济问题：如果智能体只在任务需要时扩张，团队就能把推理预算花在补足专业能力上，而不是长期维持一个管理者。不过，这一结论尚未在微软体系之外得到验证；面对大规模自动生成的代码，额外检查成本也可能吞掉节省下来的费用。下一步最关键的证据，是独立团队拿到代码后能否复现结果。

**原始信源**

- [AI coding agents work better and cheaper when you fire their boss, Microsoft tests suggest](https://the-decoder.com/ai-coding-agents-work-better-and-cheaper-when-you-fire-their-boss-microsoft-tests-suggest/)
- [Self-Managing Agent Teams Achieve Collective Intelligence](https://huggingface.co/papers/2612.34628)
- [Microsoft researchers find AI coding agents do better without a boss](https://www.arageek.com/en/microsoft-researchers-find-ai-coding-agents-do-better-without-a-boss)

原文链接：[微软研究：自组织编程智能体团队更快更省｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/microsoft-self-managing-coding-agents.html)

---

## 2. Codex Cloud上线浏览器版iPhone应用实时预览

OpenAI让Codex Cloud用户可在浏览器交互预览iPhone和iPad应用，降低开发门槛，但打包签名仍离不开Mac。

### 更新了什么

OpenAI为Codex Cloud加入了iPhone和iPad应用实时预览。拥有Codex Cloud权限的ChatGPT Plus、Pro和Business用户，可以直接描述想做的应用，让Codex修改代码，并在浏览器里操作结果。它不是静态截图，而是支持点击、滚动等交互的可用预览，代码任务和测试反馈被放进了同一个工作环境。

这项更新的价值，在于把早期验证从传统的本地配置中拆了出来。开发者现在可以在iPhone或桌面浏览器里试用SwiftUI界面，不必先安装Xcode或准备一台Mac。对于独立开发者和不熟悉苹果开发流程的用户来说，这意味着可以先判断一个想法是否值得继续，再投入完整的开发环境。

### 仍未跨过的边界

它还不能替代苹果的工具链。浏览器里的实时版本只是预览，并不是完成签名的原生应用；用户仍需要一台运行Xcode的Mac，才能按正常流程构建、签名并安装应用。此次更新也没有覆盖Android预览。

因此，这个发布的意义清晰但有限：Codex Cloud缩短了自然语言需求到可操作界面的距离，却没有绕过苹果对签名和发布的控制。最直接的竞争压力，会落在那些把移动端预览限定为桌面流程的应用原型工具上。

### 为什么重要

真正值得关注的并不是AI会不会写SwiftUI，这已经逐渐成为常规能力，而是智能体开始接管从写代码到获得移动端反馈的完整回路。只要OpenAI继续补上构建、签名和测试环节，浏览器就可能成为移动应用创作的第一入口。眼下，必须依赖Mac仍是这项能力的现实天花板。

**原始信源**

- [OpenAI's Codex Cloud brings live previews of iPhone and iPad apps to your browser](https://the-decoder.com/openais-codex-cloud-brings-live-previews-of-iphone-and-ipad-apps-to-your-browser/)
- [Codex Cloud lets you preview iPhone apps without a Mac](https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/)

原文链接：[Codex Cloud上线浏览器版iPhone应用实时预览｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/codex-cloud-iphone-previews.html)

## 一句话快讯
- Google ML Kit 的 Decisions API 为 Android 开发者带来了基于文本和图像的端侧决策能力。（[InfoQ 中文](https://www.infoq.cn/article/b6XVwu0y7Lv1WlTaaz7d?utm_source=rss&utm_medium=article)）
- 据报道，在计划中的 IPO 前，OpenAI 将重点从用户增长转向收入与效率。（[The Decoder](https://the-decoder.com/openai-prioritizes-revenue-and-efficiency-over-user-growth-ahead-of-its-planned-ipo/)）
- 微软测试发现，编码代理在没有管理者代理监督时，表现更好且成本更低。（[The Decoder](https://the-decoder.com/ai-coding-agents-work-better-and-cheaper-when-you-fire-their-boss-microsoft-tests-suggest/)）
- 据报道，研究人员诱导 Amazon Health AI 暴露内部工具和架构后，该助手还指出了自身代码的潜在缺陷。（[The Decoder](https://the-decoder.com/amazons-health-ai-points-out-potential-security-flaws-in-its-own-code/)）
- Sand.ai 发布了 MAGI-2 的推理代码与权重；这款 4820 亿参数视频模型的商业使用需要书面许可。（[Sand.ai GitHub](https://github.com/SandAI-org/MAGI-2)）
- Meshy 展示了通过 VITURE Liquid 将 3D 模型呈现在用户房间中的效果，把生成式 3D 资产连接到可穿戴混合现实。（[Meshy AI](https://x.com/MeshyAI/status/2137797715878920517)）
- OpenAI 的 Codex Cloud 现在允许用户在浏览器中构建并预览 iPhone 和 iPad 应用，无需本地配置 Xcode。（[OpenAI Developers](https://teapawt.org/OpenAIDevs/status/2137619257206976604)）
- RoboScience 发布免费平台 Dodopod，旨在让任何人都能创造新的机器人行为与实验。（[量子位](https://www.qbitai.com/2026/12/519999.html)）
- Google Gemini 应用突出展示了 Images 标签和 Create images 快捷入口，可为用户照片应用全新视觉风格。（[Gemini App](https://x.com/GeminiApp/status/2137731721760227552)）
- 用户反映 Claude 的一项欺诈预防测试可能在缺乏明确同意的情况下检查设备后，Anthropic 将其移除。（[Claude Support](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude)）

---

完整日报：[12月29日晚报网页](https://mmlong818.github.io/ai-pulse/zh/day/2026-12-29.html)

历史存档：[猫叔的AI资讯雷达存档](https://mmlong818.github.io/ai-pulse/zh/archive.html)



说明：本文为 AI 自动采编稿，所有事实以文中原始信源为准；如发现时间或事实错误，会在网页版本中优先修正。