# 国内使用渠道详解

> 本文是 [README 第一章](../README.md#一国内可用渠道与访问方式汇总) 的展开说明。所有链接均来自公开资料，使用前请自行验证可用性与合规性。

## 渠道总览

| 渠道类型 | 访问网址 | 适用场景 |
| :--- | :--- | :--- |
| GPT 国内高速镜像站 | [https://trygpt.asia/list/#/home](https://trygpt.asia/list/#/home) | 网页端免梯对话、轻量工作流 |
| MomoAI 包月套餐 | [https://momoai.asia/home](https://momoai.asia/home) | 持续使用、按月订阅 |
| 全模型 API 聚合站 | [https://tryallapi.com/](https://tryallapi.com/) | 开发者调用、多模型接入 |
| 官方代充通道 | [https://chongzhi.trygpt.asia/](https://chongzhi.trygpt.asia/) | 解决海外支付门槛 |
| Trymodel 多模型聊天 | [https://trymodel.chat/](https://trymodel.chat/) | 同一网页横向对比多模型 |

## 1. 国内镜像网页端

- 入口：[https://trygpt.asia/list/#/home](https://trygpt.asia/list/#/home)
- 特点：免翻墙、开箱即用，适合轻量体验与工作流测试。
- **6.3 使用提示**：在模型列表中确认是否标注 `gpt-6.3-astra`。6.3 与 6.2 能力差异较大（音视频理解、持续模式），务必选对模型。

## 2. MomoAI 包月套餐

- 入口：[https://momoai.asia/home](https://momoai.asia/home)
- 特点：面向持续使用需求，按月订阅。
- **6.3 使用提示**：持续模式 Token 消耗可能大幅增加，重度用户建议选择更高额度的套餐。购买前核验套餐内容、服务条款与数据处理规则。

## 3. API 聚合平台直连

- 入口：[https://tryallapi.com/](https://tryallapi.com/)
- 特点：低延迟直连，多模型一站式接入，适合开发者。
- **6.3 调用要点**：
  - 模型 ID：`gpt-6.3-astra`
  - 官方 API 速度较 6.2 提升 25%
  - 价格：输入 $8 / 百万 Token，缓存输入 $0.40，输出 $40
  - 音视频理解通过 Responses API / Agents API 使用
  - 持续推理为 Beta 功能，最长 24 小时

## 4. 账号代充通道

- 入口：[https://chongzhi.trygpt.asia/](https://chongzhi.trygpt.asia/)
- 特点：支持国内常用支付方式，为海外账户充值。
- **6.3 使用提示**：如需在官方 ChatGPT / Codex 中开启持续模式，需 Plus / Pro / Business / Enterprise / Edu 账户。

## 5. Trymodel 多模型聊天

- 入口：[https://trymodel.chat/](https://trymodel.chat/)
- 特点：同一网页体验不同 AI 模型，适合日常问答、内容创作与横向对比。
- **6.3 使用提示**：适合用同一 Prompt 对比 6.3 与 6.2 / 其他模型的输出差异，尤其适合测试前端设计与文案风格。

## 官方渠道（需海外网络与支付条件）

| 方式 | 操作路径 |
| :--- | :--- |
| ChatGPT 桌面端 | 消息输入框下方选择 **GPT-6.3 Astra**；如看到 Power 滑块，开启 **Advanced** |
| Codex 应用 | 使用应用内模型选择器，或 CLI 中使用 `/model` |
| Codex 持续模式 | 选择 GPT-6.3 Astra 后，点击推理滑块旁的 **∞** 按钮 |
| Responses API | 设置模型为 `gpt-6.3-astra` |

> 官方渠道面向 Plus、Pro、Business、Edu、Enterprise 用户逐步推出。音视频理解能力也在逐步开放中。

## 选择建议

- **只想快速体验** → 镜像网页端 或 Trymodel
- **长期重度使用** → MomoAI 包月（注意额度）或官方账户 + 代充
- **开发者集成** → API 聚合站（国内直连）或官方 Responses API
- **需要持续模式 / 音视频理解完整能力** → 优先官方 ChatGPT 桌面端 + Codex，第三方渠道可能未同步全部新特性

## 安全提示

- 不要在不可信站点输入账号密码、API Key 或敏感个人信息。
- 涉及充值前先小额测试，确认到账与退款规则。
- 本仓库不对任何第三方渠道的服务质量、资金安全或合规性负责。
