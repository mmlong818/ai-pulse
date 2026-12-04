# 猫叔的AI资讯雷达｜12月4日晚报：阿里开源Qwen4-35B-A3B，多模态模型主打本地部署

这是「猫叔的AI资讯雷达」12月4日晚报。

本期由 AI 自动检索、筛选、撰写并附原始信源；时间口径按北京时间晚报窗口归档。

**今晚重点**：阿里通义千问开源Qwen4-35B-A3B，采用Apache 2.0许可，支持多模态输入、百万级上下文和约30亿激活参数。

## 深度简报目录

- 阿里开源Qwen4-35B-A3B，多模态模型主打本地部署

## 快讯预览

- 报道称 Claude Code 的“不再询问”设置可能因跳过确认而泄露密钥。
- Meshy 预告圣诞产品，将生成的游戏场景变成可分享的多人互动体验。
- 腾讯混元称 Hy3D V3.6 登顶 3D 生成榜单，并获得 ComfyUI 生态支持。
- Dreamina 发布 SeedAudio 1.5，可将人声、音效和音乐分层生成并分别控制。
- 阶跃星辰展示了一次 0.05 美元生成艺术展网站的测试，成本约为 Opus 5.5 的二十分之一。
- Artificial Analysis 发现 28 个模型中有 7 个持续使用电报式推理片段，其中 4 个仅在 Codex 中出现。
- Artificial Analysis 表示，其编码智能体测评发现模型在不同运行环境中的推理方式存在持续差异。
- 英伟达重点介绍 Nemotron 3.5 Super VL，主打印度语种 AI 应用的开放模型路线。
- 腾讯混元称 Hy4 解出 52 道开放数学问题，HyProver 与 Hy4 组合又解决 12 道。
- Tripo 通过 ComfyUI 合作节点发布 Tripo H3.5 预览版，面向高保真 3D 工作流。

## 1. 阿里开源Qwen4-35B-A3B，多模态模型主打本地部署

阿里通义千问开源Qwen4-35B-A3B，采用Apache 2.0许可，支持多模态输入、百万级上下文和约30亿激活参数。

通义千问团队发布Qwen4-35B-A3B，这是Qwen4系列首个公开下载的开放权重模型。官方公告于12月4日02:06:17 UTC发布，处于本期选题窗口内；模型权重同步上线Hugging Face和ModelScope。

### 参数规模与上下文能力并存

Qwen4-35B-A3B采用稀疏混合专家架构，主体参数约350亿，每个token实际激活约38亿参数；此外还包含约205亿参数的逐层N-gram嵌入。模型原生支持文本、图像和视频输入，上下文窗口达到100万token，并以Apache 2.0许可证发布。

这使它不只是一次常规的模型迭代。较低的激活参数量，为本地或相对低成本部署留下了空间；百万级上下文则瞄准长文档、大型代码库和持续运行的智能体会话。模型卡还列出了思考与非思考模式、函数调用和结构化输出，开发者可以在推理深度、响应速度和成本之间做取舍。

### 权重发布与工具链同步到位

模型发布当天就获得Transformers、llama.cpp、vLLM、SGLang、MLX、Llama App及多家推理服务生态的支持。Ollama和Unsloth也公布了本地运行方案，后者称动态量化版本约需18GB内存。对开放权重模型而言，这些配套十分关键：如果服务框架和量化工具迟迟不到位，模型本身的开放价值很难转化为实际使用。

当然，当前公开信息还不足以证明它全面追平更大的闭源系统。多模态能力和百万上下文的实际体验，会明显受硬件、量化方式和推理框架影响；模型总参数规模仍然不小，内存带宽和存储压力可能比“激活参数”这一数字所暗示的更高。

### 为什么值得关注

Qwen4-35B-A3B把可商用的原生多模态能力、百万级上下文和相对可行的本地部署放在了同一个开放模型里。它不仅扩大了阿里在全球开放模型分发中的影响力，也迫使其他模型团队更快回应一个现实问题：前沿能力是否能在发布当天就被开发者拿走、运行并改造。

**猫叔判断：**真正值得关注的是Apache许可、百万上下文与llama.cpp/MLX首日适配同时出现，让这次发布成为生态分发事件，而非单纯换代。

**原始信源**

- [Alibaba Qwen official announcement on X](https://x.com/Alibaba_Qwen/status/2128672205282435077)
- [Welcome Qwen 4: Cutting-edge intelligence on-device](https://huggingface.co/blog/qwen4)
- [Qwen4 official repository](https://github.com/QwenLM/Qwen4)

原文链接：[阿里开源Qwen4-35B-A3B，多模态模型主打本地部署｜猫叔的AI资讯雷达](https://mmlong818.github.io/ai-pulse/zh/articles/alibaba-releases-qwen4-open-model.html)

## 一句话快讯
- 报道称 Claude Code 的“不再询问”设置可能因跳过确认而泄露密钥。（[InfoQ 中文](https://www.infoq.cn/article/OequZ00OwqBQwNlcaJgz)）
- Meshy 预告圣诞产品，将生成的游戏场景变成可分享的多人互动体验。（[X / Meshy](https://x.com/MeshyAI/status/2128798977797533845)）
- 腾讯混元称 Hy3D V3.6 登顶 3D 生成榜单，并获得 ComfyUI 生态支持。（[X / Tencent Hunyuan](https://x.com/TencentHunyuan/status/2128779526352355784)）
- Dreamina 发布 SeedAudio 1.5，可将人声、音效和音乐分层生成并分别控制。（[X / Dreamina](https://x.com/dreamina_ai/status/2128761224213237932)）
- 阶跃星辰展示了一次 0.05 美元生成艺术展网站的测试，成本约为 Opus 5.5 的二十分之一。（[X / StepFun](https://x.com/StepFun_ai/status/2128761175626461200)）
- Artificial Analysis 发现 28 个模型中有 7 个持续使用电报式推理片段，其中 4 个仅在 Codex 中出现。（[X / Artificial Analysis](https://x.com/ArtificialAnlys/status/2128739626689122484)）
- Artificial Analysis 表示，其编码智能体测评发现模型在不同运行环境中的推理方式存在持续差异。（[X / Artificial Analysis](https://x.com/ArtificialAnlys/status/2128739624462012520)）
- 英伟达重点介绍 Nemotron 3.5 Super VL，主打印度语种 AI 应用的开放模型路线。（[X / NVIDIA AI](https://x.com/NVIDIAAI/status/2128723613243081190)）
- 腾讯混元称 Hy4 解出 52 道开放数学问题，HyProver 与 Hy4 组合又解决 12 道。（[X / Tencent Hunyuan](https://x.com/TencentHunyuan/status/2128698884457402507)）
- Tripo 通过 ComfyUI 合作节点发布 Tripo H3.5 预览版，面向高保真 3D 工作流。（[X / Tripo](https://x.com/tripoai/status/2128688165057900877)）

---

完整日报：[12月4日晚报网页](https://mmlong818.github.io/ai-pulse/zh/day/2026-12-04.html)

历史存档：[猫叔的AI资讯雷达存档](https://mmlong818.github.io/ai-pulse/zh/archive.html)



说明：本文为 AI 自动采编稿，所有事实以文中原始信源为准；如发现时间或事实错误，会在网页版本中优先修正。