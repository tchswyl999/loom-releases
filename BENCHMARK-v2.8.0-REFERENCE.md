# Loom v2.8.0 竞品对标章节：完整性审查与参考资料包

> 审查对象：`WORKLIST-v2.8.0.md` 第 2.3 节（国内产品）、2.4 节（开源/Agent 画布）、2.5 节（对标结论）
> 检索与核验日期：2026-12-10
> 用途：支撑 v2.8.0 路线图决策、对外材料与投资/合作沟通
> 证据等级：A＝官方文档/定价页/更新日志/可复现界面；B＝官方演示/公告/权威媒体；C＝第三方测评/社区讨论；D＝待核验（不得进入结论）

---

## 一、审查结论

### 1.1 总体判断

现有对标章节“框架方向正确，但证据链不闭环”。作为内部讨论稿可用；若用于路线图优先级、对外发布或融资材料，当前版本存在较高风险。主要问题不是“写得少”，而是**结论无法被追溯验证**。

### 1.2 问题清单

| 编号 | 问题 | 位置 | 影响 | 补充动作 | 优先级 |
| --- | --- | --- | --- | --- | --- |
| R-01 | 全部竞品事实无来源、无访问日期 | 2.3 / 2.4 | 无法验证，易过期 | 每条事实补 URL＋日期＋证据等级 | P0 |
| R-02 | 竞品覆盖不全 | 2.3 / 2.4 | 可能漏掉最强直接竞品 | 补 Krea、FLORA、Figma Weave、即梦短剧画布、Miro AI/Figma Make | P0 |
| R-03 | 对比维度不完整 | 2.3 / 2.4 | 只看功能，看不到商业模式与竞争壁垒 | 增加定位/用户/定价/平台/协作/扩展/性能/合规/生态 | P0 |
| R-04 | 对比粒度混用 | 2.3 / 2.4 | 产品级与功能级同表，无法加权 | 拆成“产品层矩阵”＋“能力层矩阵” | P1 |
| R-05 | ✅/🟡/❌ 无判定标准 | 全章 | 同一能力不同人判断不一致 | 定义 0–3 分锚点与验收证据 | P0 |
| R-06 | 结论无证据链、无权重 | 2.5 | “主要差距”是主观归纳 | 建立“结论→证据→置信度→对应 G 项”表 | P0 |
| R-07 | 缺案例支撑 | 全章 | 只有功能罗列，没有真实使用证据 | 补 5 个深度案例＋公开作品/测评 | P1 |
| R-08 | 缺量化数据 | 全章 | 无法比较规模、性能、性价比 | 补模型数、节点上限、上下文、价格、GitHub 指标 | P1 |
| R-09 | 无“待核验”与置信度 | 全章 | 未证实信息被当成事实 | 引入 D 级与“待核验”字段 | P0 |
| R-10 | 无更新机制 | 全章 | 3 个月后即失真 | 月度定价/版本监测，季度重评 | P1 |
| R-11 | Loom 现状无版本与代码证据 | 2.3 / 2.4 | 无法判断是否已实现 | 标注 v2.7.3 工作区＋文件/入口 | P1 |
| R-12 | 未区分直接/间接/开源参考 | 2.3 / 2.4 | 竞争压力判断失真 | 增加对象分层 | P0 |

### 1.3 审查后的章节结构建议

1. 对标目标与对象分层
2. 方法论（维度定义、评分锚点、证据等级）
3. 产品层矩阵（定位/用户/平台/定价/生态）
4. 能力层矩阵（画布/Agent/记忆/审阅/回滚/协作/扩展）
5. 深度案例（5 个）
6. 结论与证据链
7. 对 v2.8.0 路线图的映射
8. 数据来源与更新机制

---

## 二、对标方法论

### 2.1 对标目标

- 判断 Loom 在“AI 无限画布 + Agent 创作”赛道中的真实位置。
- 找出对用户留存影响最大的能力缺口，而不是功能数量缺口。
- 为 v2.8.0 的 P0/P1 优先级提供可追溯依据。
- 避免把“开源参考实现”误判为“商业直接竞品”。

### 2.2 对象分层

| 层级 | 对象 | 竞争关系 | 说明 |
| --- | --- | --- | --- |
| 直接竞品 | 小云雀、LibTV、即梦短剧画布、Krea、FLORA | 高 | 同为“画布＋多模型＋Agent”的创作工作台 |
| 相邻竞品 | Figma Weave、Miro AI、Figma Make | 中高 | 从设计/协作/交付侧切入 AI 工作流 |
| 开源参考 | tldraw Agent Starter Kit、Excalidraw AI、AFFiNE、ComfyUI | 低（但影响预期） | 提供架构与交互范式，不直接争夺同一批用户 |
| 观察对象 | Flowith、Visual Electric、Recraft、Playground、Freepik Spaces、可灵、LiblibAI | 中 | 单点能力强，可能演化成画布型竞品 |

### 2.3 对比维度定义（6 组 24 项）

#### A. 市场与定位
1. 目标用户：个人创作者 / 专业团队 / 企业 / 开发者
2. 核心场景：短视频、短剧、广告、设计、分镜、知识工作
3. 商业模式：订阅、积分、按量、开源+商业授权
4. 平台覆盖：Web / Windows / macOS / iOS / Android
5. 生态与社区：模板、工作流市场、插件、创作者社区

#### B. 画布与内容模型
6. 画布形态：无限画布 / 节点图 / 白板 / 文档
7. 节点类型：通用 shape / 类型化业务节点（剧本、镜头、角色等）
8. 组织结构：分组、画框、连线、分支、时间线
9. 资产库：素材复用、跨项目引用、版本管理

#### C. Agent 能力
10. Agent 入口：侧栏对话 / 画布内 / 独立 Agent / API
11. 上下文输入：节点清单、选中集、视口、截图、附件、历史、记忆
12. 动作空间：创建/编辑/连线/分组/生成/导出/外部工具
13. 计划审阅：先计划后执行 / 直接执行 / 逐步确认
14. 记忆机制：会话内 / 跨会话 / 知识库 / 语义摘要
15. 多模态理解：文本、图片、视频、音频、文档、画布截图

#### D. 可控性与质量
16. 版本与回滚：节点级 / 计划级 / 项目级
17. 批量操作：批量改模型、批量重跑、批量导出
18. 一致性能力：角色、风格、主体、镜头连贯
19. 自动校验/自修复：空结果、断链、失败重试
20. 成本可见：生成前报价、生成后用量、预算控制

#### E. 协作与交付
21. 实时协作：多人编辑、评论、权限
22. 导出与互操作：图片/视频/工程文件/API
23. 模板与复用：模板库、工作流复用、社区案例

#### F. 工程与信任
24. 部署与数据：本地优先 / 云端 / 自托管；隐私与合规
25. 性能规模：千节点画布、长任务、断点恢复
26. 扩展性：插件、自定义节点、OpenAPI、MCP

### 2.4 评分锚点（0–3）

| 分值 | 含义 | 证据要求 |
| --- | --- | --- |
| 0 | 无此能力 | 官方文档/界面确认不存在 |
| 1 | 有但很弱 | 需大量手工替代，或仅实验性 |
| 2 | 可用 | 官方主路径可完成，但有限制 |
| 3 | 成熟 | 官方主路径顺畅，有文档/案例/稳定表现 |

> 结论规则：只有 A/B 级证据可支撑“领先/落后”判断；C 级只作为线索；D 级不得进入结论。

### 2.5 权重建议（按用户价值）

| 维度组 | 权重 | 理由 |
| --- | --- | --- |
| Agent 能力 | 30% | 决定“能不能一句话完成创作” |
| 可控性与质量 | 25% | 决定专业用户是否留存 |
| 画布与内容模型 | 20% | 决定创作组织方式与迁移成本 |
| 协作与交付 | 15% | 决定团队采购 |
| 市场与定位 | 10% | 决定获客与定价空间 |

---

## 三、竞品事实卡

> 每张卡片的“来源”为该卡片事实的公开依据；未标注 A/B 的条目视为待核验。价格为检索日快照，可能随地区/活动变化。

### 3.1 小云雀（字节/剪映系）

- **定位**：内容创作 Agent，主打短剧、营销、短视频；面向短剧团队、商家、AI 影视爱好者。`[A]`
- **画布/节点**：无限画布；文本/图片/视频/音频节点，另有角色、场景节点；连线表示引用；资产库可找回移出画布的素材。`[A]`
- **Agent**：创作 Agent 对话，支持 `@` 引用全画布资产、多会话并行；短剧 Agent、营销 Agent、Seedance 短剧 Agent。`[A]`
- **多模态**：文/图/音/视频；九宫格生成与切分、批量高清、超分、全景、智能运镜、3D 白模预演。`[A]`
- **记忆/审阅**：资产库—画布—对话资源同步；抽卡记录、分享创作记录、分步编辑；未见“先审计划再执行”证据。`[A]/[D]`
- **协作/扩展**：可分享创作记录；实时多人协同未见证据；有 Skill 集合，开放 API 未见。`[A]/[D]`
- **平台/定价**：Web + iOS（Windows 仅第三方资料）；积分订阅，基础约 ¥79/月。`[A]/[C]`
- **更新/案例**：Seedance 2.5 手册 2026-09-23；官网创作精选含电影节 AI 单元黑客松作品。`[A/B]`
- **限制**：长视频人物一致性、物理连贯性弱；服务器繁忙；男性角色不真实。`[C]`
- **来源**：https://xyq.jianying.com/ ；https://www.xiaoyunque.com/tutorials/creation-agent-canvas ；https://www.xiaoyunque.com/pricing

### 3.2 LibTV（LiblibAI）

- **定位**：专业 AI 视频创作，宣称“同时为人类创作者和 Agent 设计”；面向短剧、广告、影视团队。`[A]`
- **画布/节点**：无限画布；剧本、分镜、镜头、图片、视频、音频、剪辑、3D-BOX 节点；已优化数千节点卡顿。`[A]`
- **Agent**：TV Director/导演执导，可拆镜、建节点、批量改提示词；手动模式先审核计划再生成，运行中可切自动/手动。`[A]`
- **多模态**：Seedance、Seedream、MAGI-2、Kling、SeedAudio；单段 30s，最多 10 图+5 视频+5 音频。`[A]`
- **记忆/审阅**：角色造型室、角色卡、资产库、节点历史生成；上下文上限未披露；完整回滚待核验。`[A]/[D]`
- **协作/扩展**：手机与网页项目实时同步；多人实时协同未证实；OpenAPI + libtv-skills、WorkBuddy 打通。`[A]/[B/C]`
- **平台/定价**：Web、桌面端、iOS/Android；积分制，移动端尝鲜价约 ¥29.9/700 积分。`[B]/[C]`
- **更新**：v1.5.1（2026-11-13）；App 1.2.1（2026-12-06）。`[A]`
- **案例/限制**：36 氪实测 Agent 可完成风格切换但偏生硬、需人工介入；移动端画布移植“水土不服”。`[C]`
- **来源**：https://www.liblib.tv/feature-updates ；https://36kr.com/p/4097702802670856 ；https://pexo.ai/blog/what-is-libtv-1029

### 3.3 tldraw Agent Starter Kit

- **定位**：开源 SDK 模板，供开发者做画布 Agent、图表生成器、视觉 AI 应用；MIT starter kit。`[A]`
- **画布/节点**：tldraw 无限画布，shape/binding 可自定义；DOM canvas 可嵌入网页。`[A]`
- **Agent**：右侧 chat panel；Action 覆盖创建/更新/删除、自由笔、旋转/对齐/分布、todo、移动视口、调外部 API、`schedule` 后续任务；Mode 控制能力边界。`[A]`
- **上下文**：`PromptPartUtil` 注入用户消息、选区、视口、截图、简化 shape、视口外 cluster、会话历史、lint。`[A]`
- **记忆/审阅**：chat history + managers，`agent.reset()` 清空；流式增量执行；无内置计划审批/快照回滚，需自建。`[A]`
- **协作/扩展**：`@tldraw/sync` + Cloudflare Durable Objects 自托管多人；自定义 Action/PromptPart/Manager；支持多模型商。`[A]`
- **平台/定价**：Web/React、浏览器与触屏；SDK 免费但保留水印，去水印需商业授权。`[A]`
- **更新/案例**：文档页标注 2024-09-16；案例 makereal、teach、fairies.tldraw.com；Agentic canvas 不在 SDK 内，仅源码参考。`[A/B]`
- **来源**：https://tldraw.dev/starter-kits/agent ；https://github.com/tldraw/tldraw

### 3.4 Excalidraw AI

- **定位**：开源手绘风白板，AI 生成图表/线框/演示；面向工程、产品、设计。`[A]`
- **画布/节点**：无限画布、原生 shape、frame 当 slide；无类型化业务节点。`[A]`
- **Agent**：Text to diagram、Wireframe to code；Excalidraw+ MCP 供 Claude/Codex/Cursor 调用，工具覆盖图表、表格、演示、便利贴、编辑与校验。`[A]`
- **多模态**：文本/Mermaid/JSON → 原生 shape；可回传截图做视觉自检；不生成图像/视频。`[A]`
- **记忆/审阅**：MCP stateless，无持久记忆；每次写入报告布局问题并渲染截图；无版本回滚披露。`[A]/[D]`
- **协作/扩展**：实时协作、只读链接、评论、语音；REST API + MCP（公测）、BYOK、Mermaid 转换 API。`[A]`
- **平台/定价**：Web；Free 10 次 AI/日；Plus $6/人/月、100 次/日。`[A]`
- **更新/案例**：MCP 文档 2026-11-19；用户用编码 Agent 将代码库画成架构图。`[A]/[C]`
- **限制**：Mermaid 原生仅支持 flowchart，其余转图片。`[A]`
- **来源**：https://plus.excalidraw.com/ai ；https://plus.excalidraw.com/docs/mcp ；https://plus.excalidraw.com/pricing

### 3.5 AFFiNE

- **定位**：开源 local-first 知识工作台，文档+白板+数据库，Notion/Miro 替代。`[A]`
- **画布/节点**：Edgeless 模式以 `affine:surface` 为根；block tree 含 page/note/paragraph/embed/database；文档与白板是同一份数据的两个视图。`[A]`
- **Agent**：AFFiNE AI 做写作/改写、思维导图、大纲转幻灯片（Beta）、翻译；未见“自然语言→画布 JSON 计划”。`[A]`
- **多模态/记忆**：文本、图片、嵌入、白板 shape；以文档/知识库为上下文；自动整理与打标签“coming soon”。`[A]`
- **审阅/协作**：Cloud Time Machine 版本历史；CRDT 实时协作、云同步、自托管。`[A/B]`
- **扩展/平台**：BlockSuite（MIT）、OctoBase、y-octo；Web、Win/macOS/Linux、iOS/Android。`[A/B]`
- **定价/更新**：个人免费，Pro 约 $6.75/月，AI 加购约 $8.9/月；GitHub 70K+ stars。`[A/C]`
- **限制**：AI 偏文档 copilot，与画布动作耦合弱。`[C/推断]`
- **来源**：https://affine.pro/ ；https://blocksuite.io/guide/overview ；https://affine.pro/pricing

### 3.6 ComfyUI

- **定位**：开源节点式视觉 AI 引擎，面向专业创作者、开发者、研究者。`[A]`
- **画布/节点**：LiteGraph 节点图（node+link），workflow 可存 JSON，并可导出 API 格式供程序调用。`[A]`
- **Agent**：Comfy MCP、Comfy CLI、Comfy Router，让 Agent 调用图像/视频/音频/3D 生成；不是“自然语言→画布计划+人工审阅”。`[A]`
- **多模态/记忆**：图/视频/音频/3D；无对话记忆，workflow 即状态，可复用模板/子图。`[A]`
- **审阅/回滚**：队列执行、逐节点预览；无内建审批流，靠保存 workflow 版本。`[A]/[D]`
- **协作/扩展**：无实时多人证据；custom nodes、Comfy Registry、API v2、Cloud custom builds。`[A]/[D]`
- **平台/定价**：桌面 + 浏览器 UI + Comfy Cloud；本地免费开源，Cloud 按 credits/并发/运行时长计费。`[A]`
- **更新/案例**：2026 文档已含 API v2/MCP/CLI；社区工作流库。`[A]`
- **限制**：学习曲线陡、显存与环境依赖、非协作型。`[C]`
- **来源**：https://docs.comfy.org/ ；https://docs.comfy.org/agent-tools ；https://docs.comfy.org/development/api-development/workflow-api-format

### 3.7 Flowith

- **定位**：Agentic AI workspace/无限节点画布，面向研究者、内容营销、独立创作者。`[A/C]`
- **画布/节点**：每个 prompt、回复、图片都是可分支、可并排比较、可连线的 node；Canvas Context Playground。`[A/B]`
- **Agent**：Agent Neo（宣称无限步骤/工具、百万上下文）、Oracle 推理引擎、Browser/Computer/Coding Sub Agents。`[A/B]`
- **多模态/记忆**：文/图/视频/幻灯片/网站，40+ 模型；Knowledge Garden 将文档拆成 seeds，按任务挂载。`[A/C]`
- **审阅/协作**：分支对比、人工合并；无计划审批/快照回滚披露；以单人账户为主，Ultimate 有 team spaces。`[D]/[C]`
- **扩展/平台**：API “coming soon”，无公开 API、未见 MCP；Web、iOS、FlowithOS。`[C]/[A/B]`
- **定价**：Free 300 credits；官网 Professional 约 $13.93/月（年付）；第三方记录 Pro $19.90、Ultimate $49.90、Infinite $499.90，口径存在差异。`[A/C]`
- **案例/限制**：官方称 1M+ 用户；credits 消耗快且不滚存、默认存储 6 个月。`[B]/[C]`
- **来源**：https://flowith.com/ ；https://flowith.com/blog/meet-agent-neo ；https://beststacked.com/reviews/flowith

### 3.8 Krea（建议新增，直接竞品）

- **定位**：实时生成 + 节点画布 + Agent；面向设计师、创意团队。`[A]`
- **画布/节点**：Realtime Canvas、Nodes；Node Agent 支持“先给计划、确认后搭建、运行前报价”。`[A]`
- **Agent**：自然语言生成节点图，计划可审阅；运行前显示成本。`[A]`
- **多模态**：图像/视频为主，多模型聚合。`[A]`
- **记忆/审阅**：计划审阅与成本提示是核心差异；长期记忆未披露。`[A]/[D]`
- **协作/扩展**：团队功能与 API 需核验。`[D]`
- **平台/定价**：Web；订阅制。`[A]`
- **案例**：官方称 40M+ 创作者。`[A]`
- **对 Loom 的意义**：与 Loom“多模型渠道 + Agent 计划审阅 + 成本可见”最同构，应列为首要直接竞品。
- **来源**：https://krea.ai/ ；https://krea.mintlify.dev/docs/user-guide/features/nodes ；https://krea.run/pricing

### 3.9 FLORA（建议新增，直接竞品）

- **定位**：专业团队节点画布，文本/图像/视频/音频节点 + Elements 一致性 + Fauna Agent。`[A]`
- **画布/节点**：无限节点画布，强调资产一致性与团队协作。`[A]`
- **Agent**：Fauna Agent 辅助生成与组织。`[A]`
- **协作**：团队无限席位。`[A]`
- **对 Loom 的意义**：代表“专业团队节点画布”的直接参照，补齐协作与一致性维度。
- **来源**：https://flora.ai/product-canvas

### 3.10 Figma Weave（建议新增，相邻竞品）

- **定位**：Figma 收购 Weavy 后的节点画布，含 Figma node 与专业编辑节点。`[A]`
- **对 Loom 的意义**：设计工具向下吞并 AI 工作流，是“交付端”威胁；应纳入但不必逐项对标。
- **来源**：https://weave.figma.com/ ；https://help.figma.com/hc/en-us/articles/35965787376919

### 3.11 即梦·短剧画布（建议新增，直接竞品）

- **定位**：字节系短剧创作画布，文本/图片/音频/视频/角色/场景节点 + 3D 导演台 + 多轨编辑器。`[A]`
- **对 Loom 的意义**：国内与 Loom 节点模型最接近的产品，且同属字节生态；应重点跟踪 3D 导演台与多轨编辑。
- **来源**：https://jimeng.jianying.com/tutorials/drama-studio/canvas

### 3.12 Miro AI / Figma Make（基准产品）

- **定位**：Miro AI＝实时协作画布基准；Figma Make＝“提示词→可编辑产物”基准。`[B]`
- **对 Loom 的意义**：分别补齐“协作”和“生成式交付”两个评估维度，不作为直接竞品打分。
- **来源**：https://miro.com/ai/ ；https://www.figma.com/make/

---

## 四、统一对比矩阵（能力层）

> 图例：3＝成熟、2＝可用、1＝较弱、0＝无、?＝待核验。评分仅用于内部排序，对外引用需附证据。

| 对象 | 分层 | 画布/节点 | Agent 审阅 | 记忆 | 多模态 | 回滚 | 协作 | 扩展 | 平台 | 定价 | 证据 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 小云雀 | 直接 | 3 类型化节点 | 2 分步编辑 | 2 资产同步 | 3 | 2 抽卡记录 | 2 分享 | 2 Skill | Web/iOS | 积分 | A/C |
| LibTV | 直接 | 3 影视节点 | 3 手动审计划 | 2 角色卡 | 3 | ? 节点历史 | 2 跨端同步 | 3 OpenAPI/Skills | Web/桌面/移动 | 积分 | A/B |
| 即梦短剧画布 | 直接 | 3 影视节点+3D | ? | ? | 3 | ? | ? | ? | Web/App | 积分 | A |
| Krea | 直接 | 3 节点+实时 | 3 计划+报价 | ? | 3 | ? | ? | ? | Web | 订阅 | A |
| FLORA | 直接 | 3 节点 | 2 | ? | 3 | ? | 3 团队 | ? | Web | 订阅 | A |
| Figma Weave | 相邻 | 3 节点+Figma | 2 | ? | 3 | ? | 3 | 3 | Web | 订阅 | A |
| Miro AI | 相邻 | 2 白板 | 1 | 2 | 2 | 2 | 3 | 3 | Web/桌面 | 订阅 | B |
| tldraw Agent Kit | 开源 | 2 通用 shape | 0 无审批 | 1 会话 | 1 截图 | 0 | 3 自托管 | 3 SDK | Web | 免费/授权 | A |
| Excalidraw AI | 开源 | 1 通用 shape | 1 截图自检 | 0 无状态 | 1 | 0 | 3 | 3 API/MCP | Web | 免费/Plus | A |
| AFFiNE | 开源 | 3 文档+白板 | 1 copilot | 2 知识库 | 2 | 2 Time Machine | 3 CRDT | 3 BlockSuite | 全平台 | 免费/Pro | A/B |
| ComfyUI | 开源 | 3 算子节点图 | 0 无审批 | 1 workflow | 3 | 1 保存 workflow | 1 | 3 自定义节点 | 桌面/Web/云 | 免费/云 | A |
| Flowith | 观察 | 3 分支节点 | 1 分支对比 | 3 Knowledge Garden | 3 | ? | 2 team spaces | 1 API 未开放 | Web/iOS/桌面 | 积分 | A/C |

---

## 五、深度案例

### 5.1 tldraw Agent Starter Kit：Agent 能力的“拆分范式”

- **架构**：`PromptPartUtil` 决定“Agent 看见什么”（选区、视口、截图、简化 shape、历史、lint）；`AgentActionUtil` 决定“能做什么”（创建/更新/删除/对齐/分布/移动视口/调外部 API）；Mode 决定“什么时候能做”。
- **可支撑结论**：Loom 的上下文注入与动作空间设计可以按同样方式拆分，便于扩展与测试。
- **同时暴露空白**：无计划审批、无快照回滚、无长期记忆——这正是 Loom 可以差异化的地方。
- **对 Loom 启示**：G-04 计划级回滚、G-06 视口截图、G-16 计划编辑都属于“Agent 可控性”护城河。

### 5.2 ComfyUI：节点图的“可复现编排”

- **架构**：LiteGraph 节点+连线，workflow JSON 可导出 API 格式，custom nodes + Registry 形成生态。
- **可支撑结论**：专业用户愿意为“可复现、可复用、可扩展”的编排能力付费；但算子节点学习曲线高。
- **对 Loom 启示**：类型化创作节点比算子节点更接近创作者语言；应保留“模板/工作流复用”能力（对应 G-12/G-18）。

### 5.3 AFFiNE / BlockSuite：文档与白板的“同一份数据”

- **架构**：block tree 同时服务文档视图与 Edgeless 白板；CRDT 实时协作；local-first + 自托管。
- **可支撑结论**：本地优先与实时协作并不互斥；Loom 若做协作，可参考 CRDT/自托管路径。
- **对 Loom 启示**：跨项目复制（G-12）与版本回滚（G-03）需要稳定的数据模型；BlockSuite 的 block 引用方式可参考。

### 5.4 LibTV：人机双入口与“先审计划”

- **能力**：人类画布 + Agent OpenAPI/Skills；导演 Agent 在手动模式下先给计划、确认后生成；可批量改提示词。
- **可支撑结论**：专业用户需要“可打断、可审阅、可批量修改”的 Agent，而不是一键黑盒。
- **对 Loom 启示**：直接验证 G-16（计划编辑）与 G-18（批量重跑）的必要性。

### 5.5 Krea Nodes / Node Agent：计划、报价、再执行

- **能力**：自然语言→节点计划；确认后搭建；运行前显示成本。
- **可支撑结论**：成本可见性（G-15）是 Agent 产品从“玩具”走向“生产工具”的关键信任机制。
- **对 Loom 启示**：生成前报价、生成后用量、预算上限应作为一组能力设计。

---

## 六、结论证据链

### 6.1 现有结论逐条校验

| 现有结论 | 支撑证据 | 反证/限制 | 置信度 | 对应 G 项 |
| --- | --- | --- | --- | --- |
| Loom 在创作节点类型上有差异化 | 代码中已有文本/剧本/镜头/角色/图像/视频/音频/分组/3D 导演台节点 | 小云雀/即梦/LibTV 同样具备类型化影视节点 | 中 | — |
| Loom 有生成流水线 | 多模态渠道、流式、回退、任务状态机 | Krea/ComfyUI 的多模型聚合更强 | 中 | — |
| Loom 有计划审阅 | JSON 计划 + 继续/重试/停止 | 缺计划级回滚与计划内编辑 | 高 | G-04/G-16 |
| Loom 有任务连续性 | 任务状态机跨轮次注入 | 记忆非语义摘要 | 中 | G-05 |
| Loom 有 3D 导演台 | 3D 舞台、机位、姿势、截图回填 | 运镜轨迹/时间轴待核验 | 中 | — |
| 主要差距是可控性 | 版本/回滚/批量/成本弱于 LibTV/Krea | 需补更多 C 级案例 | 中 | G-02/G-03/G-15/G-18 |
| 主要差距是画布交互 | 拖入/对齐/搜索/版本缺口 | 部分已在 v2.8.0 补齐 | 高 | G-01/G-09~G-12 |
| 主要差距是 Agent 质量 | 视觉/记忆/回滚/校验缺口 | 已补 G-05/G-06/G-17 | 高 | G-05/G-06/G-17 |
| 主要差距是界面基础 | 引导/快捷键/空状态/诊断缺口 | 快捷键与版本回滚已部分存在 | 中 | G-08 等 |

### 6.2 建议的新结论（分层）

1. **直接竞争压力**来自 Krea、LibTV、即梦短剧画布和小云雀：它们同时具备“多模型 + 类型化节点 + Agent”。
2. **Loom 的差异化**是本地优先、类型化创作节点、3D 导演台、计划审阅与任务连续性；这些应作为对外叙事主轴。
3. **最大短板**不是功能数量，而是“可控性信任”：版本回滚、批量重跑、成本可见、失败可诊断。
4. **协作是中期风险**：FLORA/AFFiNE/Miro 已把实时协作做成基线；Loom 本地优先可先以“导出/分享/自托管”过渡。

### 6.3 竞争定位图（文字版）

- 横轴：本地/隐私 ←→ 云端协作
- 纵轴：通用 Agent ←→ 影视创作深度
- 位置：Loom（本地偏左、影视深度偏上）；LibTV/即梦（影视深度上、云端偏右）；Krea/FLORA（通用创意偏中）；tldraw/Excalidraw/AFFiNE（通用协作/开源偏左下）；ComfyUI（专业编排偏左上）。

---

## 七、数据来源与参考资料

### 7.1 官方来源（首选，A 级）

- 小云雀：https://xyq.jianying.com/ ；https://www.xiaoyunque.com/tutorials/creation-agent-canvas ；https://www.xiaoyunque.com/pricing
- LibTV：https://www.liblib.tv/ ；https://www.liblib.tv/feature-updates
- 即梦：https://jimeng.jianying.com/tutorials/drama-studio/canvas
- Krea：https://krea.ai/ ；https://krea.mintlify.dev/docs/user-guide/features/nodes ；https://krea.run/pricing
- FLORA：https://flora.ai/product-canvas
- Figma Weave：https://weave.figma.com/ ；https://help.figma.com/hc/en-us/articles/35965787376919
- tldraw：https://tldraw.dev/starter-kits/agent ；https://github.com/tldraw/tldraw
- Excalidraw：https://plus.excalidraw.com/ai ；https://plus.excalidraw.com/docs/mcp ；https://plus.excalidraw.com/pricing
- AFFiNE：https://affine.pro/ ；https://blocksuite.io/guide/overview ；https://affine.pro/pricing
- ComfyUI：https://docs.comfy.org/ ；https://docs.comfy.org/agent-tools ；https://docs.comfy.org/development/api-development/workflow-api-format
- Flowith：https://flowith.com/ ；https://flowith.com/blog/meet-agent-neo
- Miro AI：https://miro.com/ai/
- Figma Make：https://www.figma.com/make/

### 7.2 第三方来源（B/C 级，仅作线索）

- 36 氪 LibTV 测评：https://36kr.com/p/4097702802670856
- Pexo LibTV 解析：https://pexo.ai/blog/what-is-libtv-1029
- Flowith 测评：https://beststacked.com/reviews/flowith
- 小云雀用户反馈：https://www.shuzhipunk.com/articles/TDivcRhdvMN

### 7.3 数据平台与采集方法

- GitHub 指标：GitHub REST API（stars、forks、issues、releases、contributors）
- 流量估算：Similarweb（标注“估算”）
- 移动端口碑：App Store / Google Play / 七麦 / 点点数据
- 定价历史：Wayback Machine + 本地 PDF/截图存档
- 公开案例：官方 case study、媒体报道、用户访谈三角验证

### 7.4 引用规范

每条进入矩阵的事实必须包含：`来源 URL + 访问日期 + 证据等级`。对外材料只引用 A/B；C 级需注明“第三方测评”。

---

## 八、待补信息点清单（可直接作为调研任务）

| ID | 信息点 | 对象 | 方法 | 优先级 | 产出物 |
| --- | --- | --- | --- | --- | --- |
| I-01 | 实时多人协作是否有、冲突如何处理 | 小云雀/LibTV/Krea/Flowith | 双账号并发录屏 | P0 | 录屏+结论 |
| I-02 | Agent 计划审阅粒度与回滚能力 | LibTV/Krea/即梦 | 试用截图+更新日志 | P0 | 对比表 |
| I-03 | 节点级/计划级/项目级版本回滚 | 全部 | 试用+文档 | P0 | 对比表 |
| I-04 | 生成前报价与用量展示 | Krea/LibTV/Flowith | 试用截图 | P1 | 截图+价格折算 |
| I-05 | 记忆/上下文上限与保留期 | Flowith/LibTV/AFFiNE | 官方文档/隐私政策 | P1 | 参数表 |
| I-06 | API/MCP/插件清单 | tldraw/Excalidraw/ComfyUI/LibTV | 开发者文档 | P1 | 能力清单 |
| I-07 | 模型数量与模态覆盖 | 全部 | 官方文档/界面 | P1 | 数量表 |
| I-08 | 定价与积分折算 | 全部 | 定价页快照 | P1 | 单价对比 |
| I-09 | 千节点性能与长任务稳定性 | Loom/ComfyUI/LibTV | 基准测试 | P1 | 基准报告 |
| I-10 | 移动端真实体验 | 小云雀/LibTV/Flowith | 实机试用+商店评论 | P2 | 体验报告 |
| I-11 | 公开案例可验证性 | 全部 | 官方 case/媒体 | P2 | 案例库 |
| I-12 | 合规与内容审核 | 国内产品 | 官方条款 | P2 | 合规模块 |
| I-13 | 开源项目健康度 | tldraw/Excalidraw/AFFiNE/ComfyUI | GitHub API | P2 | 指标表 |
| I-14 | 角色/风格一致性能力 | 小云雀/LibTV/FLORA | 同一角色多镜头测试 | P0 | 样片对比 |
| I-15 | 导出与互操作格式 | 全部 | 实测导出 | P2 | 格式矩阵 |
| I-16 | 新手引导与模板生态 | 全部 | 首次使用路径 | P2 | 引导对比 |

---

## 九、调研执行工具包

### 9.1 统一试用任务脚本（每个竞品跑一遍）

1. 从零创建一个 30 秒短片项目：剧本→分镜→角色→图像→视频。
2. 对同一角色生成 3 个不同镜头，检查一致性。
3. 修改整体风格，观察 Agent 是否需要重跑全部节点。
4. 批量修改 10 个节点的提示词并批量重跑。
5. 撤销上一步 Agent 操作，再尝试回滚到 10 分钟前。
6. 生成前查看报价，生成后查看用量。
7. 导出项目/素材，记录格式与限制。
8. 邀请第二个账号同时编辑，记录冲突处理。

### 9.2 截图与证据规范

- 命名：`竞品-功能-日期-序号.png`
- 必须包含：界面全貌、关键按钮、成本/用量、错误提示
- 配套记录：版本号、账号类型、地区、网络环境

### 9.3 评分表模板

| 维度 | 对象 | 分值 0–3 | 证据链接 | 置信度 | 备注 |
| --- | --- | --- | --- | --- | --- |
| Agent 计划审阅 |  |  |  |  |  |

### 9.4 GitHub 指标采集字段

stars、forks、open issues、closed issues 比例、最近 release 日期、近 90 天 commit 数、contributors 数、license。

### 9.5 定价快照流程

每月 1 日截图定价页 → 保存 PDF/PNG → 记录汇率与地区 → 折算“每张图/每秒视频/每千 token”单价。

---

## 十、更新与监控机制

| 频率 | 动作 | 负责人 | 存档 |
| --- | --- | --- | --- |
| 每月 | 定价、版本号、新功能 | 产品 | 本文件附录 |
| 每季度 | 矩阵重评、结论复核 | 产品+研发 | 版本化文档 |
| 触发式 | 重大发布/融资/收购 | 产品 | 临时简报 |

监控入口：竞品官网更新日志、GitHub Releases、Product Hunt、36 氪/晚点/量子位、App Store 更新记录。

---

## 十一、附录

### A. 现有章节逐条修订建议

| 位置 | 现状 | 建议 |
| --- | --- | --- |
| 2.3 表头 | 仅“能力维度/竞品/Loom 现状” | 增加“证据/日期/置信度”列，或改为事实卡 |
| 2.3 数据 | “角色库约 7000”“20+ 图像、30+ 视频模型”等 | 补官方来源；无来源改为“待核验” |
| 2.3 状态 | ✅/🟡/❌ | 改为 0–3 分并给锚点 |
| 2.4 表头 | 混合产品与架构维度 | 拆成“产品层”和“能力层”两张表 |
| 2.5 结论 | 四条差距无证据 | 改为“结论→证据→置信度→G 项”表 |
| 全章 | 无遗漏竞品说明 | 增加对象分层与遗漏竞品清单 |
| 全章 | 无案例 | 增加 5 个深度案例 |
| 全章 | 无更新机制 | 增加月度/季度监控 |

### B. 术语表

- **类型化节点**：承载具体创作语义的节点（剧本、镜头、角色），区别于通用 shape 或算子节点。
- **计划审阅**：Agent 先输出可编辑计划，用户确认后再执行。
- **计划级回滚**：一次 Agent 计划产生的所有变更作为单个事务撤销。
- **语义记忆**：把历史对话压缩成目标/决策/偏好/未完成项，而非原始消息拼接。
- **本地优先**：数据默认保存在本机，云同步可选。

### C. 免责声明

本文件中的竞品事实来自 2026-12-10 的公开资料与第三方测评，可能随产品更新变化。标注 `[C]`/`[D]` 的内容不得直接用于对外结论；对外发布前需按“证据等级”重新核验并补充访问日期。
