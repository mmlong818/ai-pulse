# 猫叔的AI资讯雷达｜12月15日晚报：Sakana AI 开源编程智能体，发布 Fugu Max v2

这是「猫叔的AI资讯雷达」12月15日晚报。

本期由 AI 自动检索、筛选、撰写并附原始信源；时间口径按北京时间晚报窗口归档。

**今晚重点**：日本 Sakana AI 同时推出 Apache 2.0 开源编程智能体与低成本编排模型，试图把多模型协作带进开发者日常工具链。

## 深度简报目录

- Sakana AI 开源编程智能体，发布 Fugu Max v2
- 腾讯混元推出 Hy3D 3.6 Flash，加速三维生成
- PixVerse 发布 V7，主攻更快更便宜的视频生产

## 快讯预览

- 一篇新报道指出，机器人学会思考的速度已超过学会可靠运动的速度。
- Meshy的ThreeRT团队让three.js页面可作为原生桌面应用运行。
- Google Cloud解释了如何通过单个Python进程训练数千块TPU。
- Ollama宣布支持NVIDIA Nemotron 3.5 Bolt的更小E2B版本本地运行。
- Replicate展示了一支完全由文字提示生成的音乐视频。

## 1. Sakana AI 开源编程智能体，发布 Fugu Max v2

日本 Sakana AI 同时推出 Apache 2.0 开源编程智能体与低成本编排模型，试图把多模型协作带进开发者日常工具链。

### 发生了什么

Sakana AI 发布了开源编程智能体 Sakana Code，同时推出最新编排模型 Fugu Max v2。Sakana Code 采用 Apache 2.0 许可证，目前提供 macOS 桌面应用，以及 macOS 和 Linux 命令行版本。Fugu Max v2 是默认模型，但 Sakana 强调，整个智能体框架可以扩展，并不依赖单一模型供应商。

这次发布体现了 Sakana 的一个核心判断：智能体表现不只取决于模型本身，也取决于模型周围的软件系统。Fugu Max v2 可以拆分任务、分派子任务、检查中间结果，再整合成最终输出。Sakana 称，Fugu Max v2 在 Terminal-Bench 4.0 中取得 72.2% 的成绩，估算单项任务成本为 1.53 美元；API 价格则为每百万输入 token 1 美元、每百万输出 token 4.50 美元，缓存输入为 0.10 美元。

### 为什么重要

真正值得关注的并不是又一个模型分数，而是 Sakana 把智能体“外壳”公开出来。开发者可以检查、修改和复用这套框架；Sakana 也能持续升级编排模型，而不要求用户更换整套工具。对编程智能体市场而言，工作流控制、结果评估和模型切换，正逐渐与单纯的生成质量同等重要。

当然，关键基准主要来自 Sakana 自己，产品目前也集中在 macOS 和 Linux，Fugu Max v2 仍是托管模型而非开放权重模型。但对开源智能体生态来说，日本实验室发布一套 Apache 许可的编程智能体，已经是一个有分量的新增组件。

**原始信源**

- [Sakana Code and Fugu Max v2: Closing the Loop for Evolving Agents](https://sakana.ai/sakana-code-release/)
- [Sakana AI announces Sakana Code and Fugu Max v2](https://x.com/SakanaAILabs/status/2132652765755359386)

原文链接：[Sakana AI 开源编程智能体，发布 Fugu Max v2｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/sakana-code-fugu-max-v2.html)

---

## 2. 腾讯混元推出 Hy3D 3.6 Flash，加速三维生成

腾讯混元发布 Hy3D 3.6 Flash，宣称约 20 秒生成几何模型、60 秒完成纹理，瞄准更高频的三维创作迭代。

### 发生了什么

腾讯混元推出 Hy3D 3.6 Flash，这是 Hy3D 3.6 的高速版本。腾讯称，新模型约 20 秒即可生成几何模型，约 60 秒完成纹理，同时达到接近标准版 Hy3D 3.6 的质量。它的定位不是追求最长离线处理，而是让创作者更快完成多轮尝试。

这次发布延续了腾讯把生成式三维技术放进实际内容生产流程的方向。更快的几何和纹理生成，可以帮助游戏美术、设计师和内容创作者从一个粗略提示词快速得到可供评审的资产，而不必长时间等待。Hy3D 3.6 Flash 也被纳入腾讯混元更大的产品生态，为中国及其他地区的开发者提供接入路径。

### 为什么重要

三维生成的瓶颈不同于图像生成：资产不仅要看起来像，还要具备可用结构。几何、纹理和整体一致性都必须经得起游戏、动画或虚拟制作流程中的后续处理。因此，高速模型是否有价值，最终取决于生成结果能否顺利进入编辑、重拓扑、绑定和场景组装环节。

Hy3D 3.6 Flash 的意义，在于直接压缩三维创作中最影响迭代频率的等待时间。如果所谓“接近标准版质量”能覆盖不同类型的输入，创作者就能在确定方案前探索更多概念。真正尚未验证的是，这种质量相当是否意味着可直接投入生产，还是只适合视觉对比。速度数据很明确，但它能带来多少成本变化，仍取决于生成后需要多少人工清理。

**原始信源**

- [腾讯混元 Hy3D 3.6 flash 模型上线：20 秒即可生成几何模型](https://www.ithome.com/1/042/208.htm)
- [Tencent Hunyuan announces Hy3D 3.6 Flash](https://x.com/TencentHunyuan/status/2132780177939997001)

原文链接：[腾讯混元推出 Hy3D 3.6 Flash，加速三维生成｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/hunyuan-hy3d-36-flash.html)

---

## 3. PixVerse 发布 V7，主攻更快更便宜的视频生产

PixVerse 推出 V7，支持最长 60 秒连续镜头，并强化音画控制与生成速度，瞄准商业视频制作工作流。

### 发生了什么

PixVerse 发布新一代旗舰视频模型 V7，目标是商业化视频生产。公司称，V7 单次生成可输出最长 60 秒的连续镜头，速度达到上一代的 5 倍，并能在 100 秒内生成 30 秒视频。它还强调对音频和画面时间关系的精细控制，尤其面向需要同步对白、音乐和音效的制作流程。

PixVerse 的发布材料称，V7 在 Artificial Analysis 的人工偏好评测中，文本生视频排名第一，图生视频并列第一。公司没有把它包装成单纯的视觉演示工具，而是突出可重复输出、生成速度和每段可用素材的成本，试图把产品定位到广告、社交内容和商业预演等场景。

### 为什么重要

AI 视频竞争正在从几秒钟的惊艳片段，转向更长、更可编辑、同时具备音频能力的场景。最长 60 秒并不能解决角色一致性、叙事连贯性和跨镜头稳定性，但它确实能减少拼接与人工修补，让广告和短视频团队在进入后期制作前测试更多版本。

需要保留的疑问是，当前最亮眼的排名主要来自厂商披露，结果会受到评测方法和用户偏好的影响。V7 最终是否重要，要看它能否在多镜头项目中保持连续性，而不只是生成一条好看的样片。不过，PixVerse 正把竞争带向“单位时间能产出多少可用素材”，这比单个演示的视觉冲击更接近真实生产需求。

**原始信源**

- [PixVerse Unveils V7: Frontier AI Video Model With Greater Speed, Precision, and Lower Cost](https://pixverse.ai/en/blog/pixverse-unveils-v7)
- [PixVerse V7 launches on Dreamina](https://x.com/dreamina_ai/status/2132649342645535009)
- [PixVerse V7 reaches top positions on Artificial Analysis video leaderboards](https://x.com/ArtificialAnlys/status/2132718895534657562)

原文链接：[PixVerse 发布 V7，主攻更快更便宜的视频生产｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/pixverse-v7-video-model.html)

## 一句话快讯
- 一篇新报道指出，机器人学会思考的速度已超过学会可靠运动的速度。（[MIT Technology Review](https://www.technologyreview.com/2026/12/15/1152972/robots-learn-to-move/)）
- Meshy的ThreeRT团队让three.js页面可作为原生桌面应用运行。（[X / MeshyAI](https://x.com/MeshyAI/status/2132739119428321650)）
- Google Cloud解释了如何通过单个Python进程训练数千块TPU。（[X / Google Cloud](https://x.com/GoogleCloudTech/status/2132692217512829205)）
- Ollama宣布支持NVIDIA Nemotron 3.5 Bolt的更小E2B版本本地运行。（[X / Ollama](https://x.com/ollama/status/2132657230143180860)）
- Replicate展示了一支完全由文字提示生成的音乐视频。（[X / Replicate](https://x.com/replicate/status/2132656355525963938)）

---

完整日报：[12月15日晚报网页](https://mmlong818.github.io/ai-pulse/zh/day/2026-12-15.html)

历史存档：[猫叔的AI资讯雷达存档](https://mmlong818.github.io/ai-pulse/zh/archive.html)



说明：本文为 AI 自动采编稿，所有事实以文中原始信源为准；如发现时间或事实错误，会在网页版本中优先修正。