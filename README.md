# 孙晗晔 · Hanye Sun

**12 年国企大项目 PM 实战转 AI｜在造生产级 Agent 与政企 AI 真实买单数据库**

12y Enterprise PM -> AI Builder | Production Agent Systems, Calibrated Evals & China Enterprise AI Data

我有 12 年大型项目治理与合规交付经验，现在把这套治理方法带进 **生产级 Agent 工程** 和 **政企 AI 数据与合规产品**：明确权限边界，用确定性规则约束关键操作，让每一步结果可追溯、可评测。

*I bring 12 years of large-scale program governance and compliance delivery to production AI agents, government and enterprise AI data, and compliance workflows.*

[个人主页](https://sunhanyeai.github.io) · [X](https://x.com/SunHanyeAI) · [sunhanye888@gmail.com](mailto:sunhanye888@gmail.com)

## 核心开源项目 · Open Source

| 项目 | 解决的问题 | 核心能力 |
| --- | --- | --- |
| **[XL-Agent](https://github.com/SunHanyeAI/XL-Agent)**（晓灵）<br>TypeScript · Docker | 个人 Agent 接入邮件、网页和外部工具后，容易受到提示词注入或伪造指令影响，存在越权操作和信息泄露风险。 | 在浏览器、手机和微信之间保持同一会话，支持长期记忆与长期任务。通过双污点隔离、敏感写入审批和 AES-256-GCM 凭证加密限制执行边界。公开 [82 项真实模型评测集](https://github.com/SunHanyeAI/XL-Agent#82-case-real-model-memory--prompt-injection-eval-benchmark)，覆盖记忆、提示词注入及对抗性工具交互。 |
| **[bid-precheck](https://github.com/SunHanyeAI/bid-precheck)**（招标合规预审工作台）<br>Python · FastAPI · PostgreSQL | 上百页的招标文件拆解费时，交标前容易遗漏资质、报价或证照有效期等问题。 | 拆解招标文件并保留原文出处；结合 BM25、向量检索与大模型扫描进行三路召回和双审复核；由确定性代码核对报价与最高限价。公开记录包含 1065 项后端单元与集成测试、62 项前端回归测试。当前为早期预览版。 |
| **[agent-newuser](https://github.com/SunHanyeAI/agent-newuser)**<br>Markdown · Agent Skills | 不写代码的中文职场用户难以把重复性办公工作整理成稳定、可复用的 AI 流程。 | 纯文本技能包（v0.5.4），引导用户用 10～15 分钟创建专属办公助手。先确认流程图和人工决策点，再交付、试跑和验收；内置 5 类常用办公场景框架，原文件只读，缺失信息标注为待补充。 |

## 正在推进 · Now Building

- **生产级 Agent 安全与评测**：完善权限隔离、审批边界与长期记忆治理，结合确定性检查和独立复核，检验 Agent 在真实任务中的安全性与稳定性。
- **政企 AI 真实买单数据与合规工作流**：构建政企 AI 采购数据库与看板，分析政企客户实际采购了哪些 AI 产品和服务；同时推进招标等业务场景中的合规审查流程。
- **合奏（Ensemble）· 人机协同与多 Agent 编排引擎**：解决长链路任务中多 Agent 分工失控与缺少人工把关的问题，聚焦任务编排、权限分级、关键节点人工确认与全过程可追溯（构建中，即将公开）。

## 联系与主页 · Connect

欢迎交流 Agent 架构、AI 评测、ToB AI 产品与政企 AI 落地。

- 个人主页：[sunhanyeai.github.io](https://sunhanyeai.github.io)
- GitHub：[github.com/SunHanyeAI](https://github.com/SunHanyeAI)
- X：[@SunHanyeAI](https://x.com/SunHanyeAI)
- Email：[sunhanye888@gmail.com](mailto:sunhanye888@gmail.com)
