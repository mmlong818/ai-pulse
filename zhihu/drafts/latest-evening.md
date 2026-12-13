# 猫叔的AI资讯雷达｜12月13日晚报：华为开源 FAST-Evolve，拆分算法进化中的三类决策

这是「猫叔的AI资讯雷达」12月13日晚报。

本期由 AI 自动检索、筛选、撰写并附原始信源；时间口径按北京时间晚报窗口归档。

**今晚重点**：openJiuwen CoRSI 发布 FAST-Evolve，通过隔离搜索控制、代码生成与评测，让编程智能体持续优化算法。

## 深度简报目录

- 华为开源 FAST-Evolve，拆分算法进化中的三类决策

## 快讯预览

- CircleCI 扩展 AI 测试能力，目标是降低 CI/CD 成本并加速软件开发。
- The Decoder 分析认为，数十年的管理学研究可为 AI 智能体团队设计提供依据。
- 微软介绍 Azure HorizonDB，这是一款内置向量检索和 AI 能力的 PostgreSQL 数据库。
- InfoQ 北京会议探讨以机密计算为智能体建立可信运行基础。
- Meshy 的 Creative Partners 活动展示创作者如何使用其 3D 生成工具制作项目。
- Cloudflare 发布 Clef 2 开放权重决策模型，并可通过 Workers AI 调用。
- DONK 发布生成式世界模型，可根据玩家动作和共享状态同步生成多人游戏视角视频。
- Interact Studio 开源无奖励 JEPA Atari 系统，仅凭游戏画面学习潜在动态并规划操作。
- 延世大学团队开源 Worlds at Anchor，以 3D 锚点实现多智能体世界视频生成。
- 商汤开源 MT Forcing 多轮图像编辑方法，并发布权重和 ComfyUI 工作流。

## 1. 华为开源 FAST-Evolve，拆分算法进化中的三类决策

openJiuwen CoRSI 发布 FAST-Evolve，通过隔离搜索控制、代码生成与评测，让编程智能体持续优化算法。

### 为长程算法搜索重新分工

openJiuwen CoRSI 团队发布 FAST-Evolve，这是一套面向算法优化的开源智能体工具链。首个组件 EvoTrias 可通过技能、MCP 服务器和运行时钩子接入 Claude Code、OpenCode 等现有编程智能体，不需要改动原有智能体本身。

它的核心思路，是把算法进化循环拆成三类彼此独立的职责。治理层负责决定下一轮从哪个候选方案继续、保留哪些经验，以及何时切换探索方向；编程智能体专注于构造和实现新的候选程序；受保护的评测器则在独立环境中运行，只返回分数和获准指标，避免智能体读取测试数据或针对评测规则投机取巧。

团队表示，这一设计主要针对智能体参与程序进化时的三个问题：搜索很快收窄到少数方向，历史上下文不断变长导致 Token 成本上升，以及评测细节暴露后出现基准过拟合。根据项目方公布的结果，FAST-Evolve 在 Math、ADRS 和 Frontier-CS 三个基准上取得新的最佳成绩。在 Frontier-CS 上，其报告的中位数得分为 80.67，高于 CORAL-4 的 67.14；一次 50 轮运行平均成本为 41.37 美元，比同等时间预算下的 115.10 美元低 64%。

项目还报告了超出基准测试的应用结果，包括优化约 68 万行代码的 OR-Tools 求解器，以及在鸿蒙图像转换和昇腾算子调度任务中的性能提升。不过，这些数据目前仍主要来自团队自测，尚待独立复现。

### 为什么重要

FAST-Evolve 的价值，在于它把长程智能体自主性视为系统工程问题，而不只是模型能力问题。如果其隔离机制和成本数据经得起复验，控制层与评测层的模块化设计，可能成为编程智能体处理复杂优化任务的新基础设施。

**原始信源**

- [openJiuwen CoRSI 首发 FAST-Evolve：提出「三权分立」理念，刷新算法进化多项 SOTA](https://www.infoq.cn/article/My3VNkA7CfubpAhXgbKX)
- [FAST-Evolve GitHub repository](https://github.com/openJiuwen-ai/FAST-Evolve)
- [Where Autonomy Belongs: A Separation of Powers for Agentic Program Evolution](https://arxiv.org/abs/2611.15309)

原文链接：[华为开源 FAST-Evolve，拆分算法进化中的三类决策｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/fast-evolve-separates-agent-decisions.html)

## 一句话快讯
- CircleCI 扩展 AI 测试能力，目标是降低 CI/CD 成本并加速软件开发。（[InfoQ 中文](https://www.infoq.cn/article/q3t1Hl9l6I6bdFSPvClt)）
- The Decoder 分析认为，数十年的管理学研究可为 AI 智能体团队设计提供依据。（[The Decoder](https://the-decoder.com/how-decades-of-human-management-research-could-guide-the-design-of-ai-agent-teams/)）
- 微软介绍 Azure HorizonDB，这是一款内置向量检索和 AI 能力的 PostgreSQL 数据库。（[InfoQ 中文](https://www.infoq.cn/article/E9ODYueYlXEEwaXj3Yuj)）
- InfoQ 北京会议探讨以机密计算为智能体建立可信运行基础。（[InfoQ 中文](https://www.infoq.cn/article/ZES8LizghMsKKrd3fF0)）
- Meshy 的 Creative Partners 活动展示创作者如何使用其 3D 生成工具制作项目。（[X / MeshyAI](https://x.com/MeshyAI/status/2132052910766960983)）
- Cloudflare 发布 Clef 2 开放权重决策模型，并可通过 Workers AI 调用。（[MarkTechPost](https://www.marktechpost.com/2026/12/12/cloudflare-releases-clef-2-an-open-weight-decision-model-on-workers-ai/)）
- DONK 发布生成式世界模型，可根据玩家动作和共享状态同步生成多人游戏视角视频。（[OpenZhenZhen](https://www.airadar.tv/ai-radar/oss)）
- Interact Studio 开源无奖励 JEPA Atari 系统，仅凭游戏画面学习潜在动态并规划操作。（[OpenZhenZhen](https://www.airadar.tv/ai-radar/oss)）
- 延世大学团队开源 Worlds at Anchor，以 3D 锚点实现多智能体世界视频生成。（[OpenZhenZhen](https://www.airadar.tv/ai-radar/oss)）
- 商汤开源 MT Forcing 多轮图像编辑方法，并发布权重和 ComfyUI 工作流。（[OpenZhenZhen](https://www.airadar.tv/ai-radar/oss)）
- SnapRef v3 为开源 Anima 图像模型增加双角色及角色、风格分离参考模式。（[OpenZhenZhen](https://www.airadar.tv/ai-radar/oss)）
- Promptfoo 发布 0.128.0，强化构建安全，并新增 FLUX 与 Qwen Audio 评测示例。（[Stackscape](https://stackscape.org/en/news/)）
- LiteLLM 发布 1.113.4 和 1.112.6，修复推理基础设施、成本追踪及部署运维问题。（[Stackscape](https://stackscape.org/en/news/)）

---

完整日报：[12月13日晚报网页](https://mmlong818.github.io/ai-pulse/zh/day/2026-12-13.html)

历史存档：[猫叔的AI资讯雷达存档](https://mmlong818.github.io/ai-pulse/zh/archive.html)



说明：本文为 AI 自动采编稿，所有事实以文中原始信源为准；如发现时间或事实错误，会在网页版本中优先修正。