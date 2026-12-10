# Loom 无限画布 Agent 工作清单（v2.8.0）

| 项 | 内容 |
| --- | --- |
| 文档类型 | 版本规划 + 功能盘点 + 架构说明 + 工作清单 |
| 编制日期 | 2026-12-10 |
| 当前已发布版本 | v2.7.3（`workspace.go` L20 `AppVersion = "2.7.3"`） |
| 建议目标版本 | v2.8.0 |
| 代码仓库 | `d:\loom-work\loom-wails` |
| 调研范围 | 画布交互、节点操作、模型关联与反馈交互、程序 UI、工程与发布 |
| 核验方式 | 基于代码静态核验；无法从代码确认的条目统一标注「待核验」 |

> 说明：本文件仅做规划与盘点，不修改任何业务代码。状态图例：✅ 已实现　🟡 部分实现　❌ 缺失　❓ 待核验。

---

## 一、版本策略与结论

### 1.1 类 Semver 规则

| 版本位 | 触发条件 | 示例 |
| --- | --- | --- |
| Patch | 仅缺陷修复、文案、小范围体验优化，无行为变更 | 2.7.2 → 2.7.3 |
| Minor | 新功能、能力补齐、交互或架构增强，向下兼容 | 2.7.3 → 2.8.0 |
| Major | 数据模型不兼容、插件/协作/跨端等平台级调整 | 2.x → 3.0.0 |

### 1.2 本次结论

盘点共识别 **34 项**待办（P0 8、P1 18、P2 8），其中 **4 项架构级调整**：

1. Agent 运行时从「单轮规划」升级为「可恢复任务状态机 + 语义长期记忆」；
2. 多模态素材链路补齐视频多帧、文档/表格解析与画布视觉观察；
3. 画布交互层补齐外部拖入、对齐吸附、分布、搜索定位、版本回滚；
4. 程序 UI 基础能力系统化（引导、快捷键、空状态、可访问性、诊断）。

待办数量 ≥ 10 且涉及架构调整，**不采用 2.7.4 连续小补丁，直接升级为 v2.8.0**。

### 1.3 v2.7.3 发布与验证状态

| 项 | 状态 | 说明 |
| --- | --- | --- |
| 版本号单一来源 | ✅ | `workspace.go` L20；更新清单与安装脚本由发版脚本同步 |
| 安装包 | ✅ | 命名规范 `Loom-Setup-v2.7.3-windows-x64.zip`（实际发布物待核验） |
| 发布渠道 | ✅ | `tchswyl999/loom-releases`（Release 标签与 SHA256 待核验） |
| 本轮能力 | ✅ | 图片视觉输入、视频首帧、跨会话记忆、任务状态机、连线注入、@ 缩略图（见 3.4） |
| 已知测试债 | 🟡 | `app_test.go` 版本夹具、`update_test.go` 外网依赖，见 8.2 |

### 1.4 迭代节奏

| 版本 | 范围 |
| --- | --- |
| 2.7.4（可选） | 仅线上阻断缺陷热修 |
| 2.8.0 | 本清单 P0 + P1 |
| 2.8.x | P2 体验、性能、文案 |
| 2.9.0 | 协作、时间线、导出与模板增强 |
| 3.0.0 | 插件体系、多 Agent、跨端与云端同步 |

---

## 二、现状调研

### 2.1 产品定位与主路径

Loom 是本地优先的 AI 创作工作台：以无限画布承载文本、剧本、镜头、角色、图像、视频、音频与 3D 导演台，通过多模型渠道生成内容，由右栏 Agent 把自然语言需求转成画布动作。

```
新建项目 → 画布添加节点 / 拖入素材 → 配置模型渠道 → 生成内容
        → 连线组织流程 → Agent 规划与批量生成 → 审阅/重试 → 导出素材
```

### 2.2 四大维度功能盘点

#### A. 画布交互

| 能力 | 状态 | 现状说明 |
| --- | --- | --- |
| 无限平移/缩放 | ✅ | 自研 viewport，滚轮缩放、空格/中键拖拽 |
| 小地图 | ✅ | `LoomFlowCanvas.tsx` 的 `.canvas-minimap`（L417 附近） |
| 多选/框选 | ✅ | `canvas/selection.ts`，Shift 追加 |
| 复制/剪切/粘贴 | ✅ | 项目内与跨项目粘贴，含连线关系与素材引用重映射 |
| 撤销/重做 | ✅ | `App.tsx` `undoCanvas` L2942 / `redoCanvas` L2953 |
| 键盘微调 | ✅ | 方向键 nudge，支持多选 |
| 画布搜索 | ✅ | 标题/内容/别名/模型匹配；结果列表点击定位，Enter 依次切换，选中高亮 |
| 外部文件拖入 | ✅ | Wails `OnFileDrop` + `ImportFilesFromPaths`；落点预览、按真实比例建节点 |
| 对齐/吸附/分布 | ✅ | 六向对齐、水平/垂直等距分布、8px 网格吸附；拖动时显示边缘/中心参考线并磁吸，Alt 临时关闭，缩放栏可开关 |
| 网格/标尺/参考线 | 🟡 | 网格吸附开关已有；标尺与可拖参考线缺失 |
| 分组/合并/画框 | ✅ | `frame/group` 节点，Agent 可调用 |
| 连线与重连 | ✅ | `LoomEdge.tsx`，创建、删除、改接 |
| 专注模式 | ✅ | `focus-mode` 隐藏周边 UI |
| 大画布性能 | ✅ | 已有基于 Leafer/@xyflow 的渲染与指针模块；上千节点基准待核验 |

#### B. 节点操作

| 能力 | 状态 | 现状说明 |
| --- | --- | --- |
| 节点类型 | ✅ | 文本、剧本、镜头、图像、角色、视频、分集、音频、分组、3D 导演台 |
| 双击新建菜单 | ✅ | 创作节点 / 工作流 / 导入资源 |
| 拖拽/缩放/持久化 | ✅ | 位置与宽高落库，媒体按真实比例 |
| 锁定/解锁 | ✅ | `geometry.ts` `isLocked` |
| 重命名/别名 | ✅ | `node-meta.ts` `computeAliases` L111（TEXT1/IMAGE1/…） |
| 生成状态/进度/错误 | ✅ | 排队、生成中、完成、失败徽章 |
| 节点参数浮层 | ✅ | 内联编辑器，随缩放 clamp |
| 单节点指定模型 | ✅ | 文本/图像/视频/音频分模态选择 |
| 提示词选择器 | ✅ | `components/PromptPicker.tsx` |
| 图片二次编辑 | ✅ | `canvas/ImageEditDialog.tsx` |
| 失败重试 | ✅ | 失败节点一键重试，复用原提示词与模型参数，原地重跑 |
| 节点版本历史 | ✅ | 每次生成写入 `versionsJson`（上限 10 条）；节点面板可查看/恢复；项目级 `ListProjectVersions` 已存在 |
| 跨项目复制 | ✅ | 保留节点、连线与相对位置；跨项目素材自动登记到目标项目并复用原文件路径（未物理复制） |
| 批量操作 | 🟡 | 多选移动/删除/复制/对齐分布；支持同类型失败节点批量重跑（逐个沿用原参数，可停止后续队列）；缺批量改模型 |
| 3D 导演台 | ✅ | `DirectorWorkbench.tsx`（526 行）+ `DirectorStage3D.tsx` + 姿势库 |
| 音频节点 | 🟡 | 类型与渠道存在；波形、裁剪、试听待增强 |

#### C. 模型关联与反馈交互

| 能力 | 状态 | 现状说明 |
| --- | --- | --- |
| 多模型渠道 | ✅ | OpenAI 兼容、ComfyUI 工作流、账号内置模型 |
| 流式输出 | ✅ | `StreamModel` L772、`agent:stream` 事件 |
| 真正终止 | ✅ | `CancelModelStream` L933 + `agentStopRef` L2107 |
| 模型自动回退 | ✅ | 分组无渠道/503 时切换候选 |
| JSON 计划契约 | ✅ | `reply / clarify / askModels / actions / ops`（`AgentPlan` L796） |
| 动作空间 | ✅ | actions：text/image/video/audio；ops：delete/group/merge/duplicate/move/connect/update/director |
| 计划审阅 | ✅ | 继续 / 重试 / 停止，可附修改意见 |
| 追问澄清 | ✅ | `clarify` 回到对话，不误执行 |
| 多步串行生成 | ✅ | 剧本 → 资产 → 分镜 → 视频（`stage`） |
| 附件文本理解 | ✅ | 文件名、类型、大小、文本节选；PDF/DOCX/XLSX/CSV 抽取正文或表格摘要（8MB 上限、4000 字截断提示） |
| 图片视觉理解 | ✅ | 压缩 data URL，`image_url` 多模态消息 |
| 视频内容理解 | 🟡 | 按时长均匀抽取 3–6 帧作为多图输入（12s 超时，失败降级首帧）；无音轨转写 |
| @ 节点引用 | ✅ | 搜索、别名、内容摘要、缩略图 |
| 画布结构化观察 | ✅ | 节点清单/别名/坐标/连线 + 视口截图（`html-to-image`，可在 Agent 面板开关） |
| 跨会话记忆 | ✅ | 每 6 轮压缩为语义摘要，存 `agent.memory.<projectId>`，新会话注入，可清空 |
| 任务状态机 | ✅ | `persistAgentTask` L4117，跨轮次注入 |
| 计划级回滚 | ✅ | 计划执行前快照、结束后提交为单条撤销记录，可回滚到执行前 |
| 成本/Token 统计 | ✅ | 流式结束上报输入/输出/总 tokens；渠道未返回时本地估算并标注 |
| 自动校验/自修复 | ❌ | 依赖人眼审阅 |

#### D. 程序界面

| 能力 | 状态 | 现状说明 |
| --- | --- | --- |
| 深/浅色主题 | ✅ | `data-theme` + 设置持久化 |
| 小屏适配 | ✅ | 窗口按屏幕可用区自适应 |
| 侧栏独立滚动 | ✅ | 项目列表、导航可滚动 |
| Agent 面板宽度记忆 | ✅ | clamp 后 localStorage 持久化 |
| 上传进度 | ✅ | 字节级进度事件 |
| 更新检查/安装 | ✅ | 公告、清单、下载、安装脚本 |
| 账号与额度 | ✅ | 登录、内置模型、额度/支付入口 |
| 新手引导 | ✅ | 首次启动 3 步引导（账号/新建画布/Agent 输入框），可跳过、按版本记录完成状态 |
| 空状态设计 | ✅ | 空画布给出「新建文本节点 / 新建图像节点 / 让 Agent 规划」三个可点击动作与操作提示 |
| 快捷键帮助 | ✅ | 左侧快捷键坞 + `?`（Shift+/）打开操作指南，Esc 关闭；含搜索、撤销、Agent 等快捷键 |
| 多语言 | ❌ | 仅中文，文案硬编码 |
| 可访问性 | 🟡 | 部分 title，缺焦点陷阱与 ARIA |
| 通知中心 | 🟡 | 有 toast，缺历史与失败重试入口 |

#### E. 工程与发布

| 能力 | 状态 | 现状说明 |
| --- | --- | --- |
| 一键发版 | ✅ | `scripts/publish-release.ps1` |
| 版本号单一来源 | ✅ | `workspace.go` `AppVersion` |
| 数据迁移 | ✅ | `internal/store/migrations.go` 版本化 SQL |
| Go 单元测试 | 🟡 | store/update/mediaexport/app/secret；2 个既有失败 |
| 前端测试 | 🟡 | 已有 `frontend/test/canvas-core.test.ts`、`canvas-pointer.test.ts`（node:test）；缺组件/E2E |
| CI 流水线 | ❌ | 本地脚本发版，无 GitHub Actions |
| 崩溃诊断 | ❌ | 无结构化日志、无诊断包 |
| 代码规范门禁 | 🟡 | 有 tsc/build，无 ESLint/golangci-lint 固定门禁 |

> 对标章节的完整性审查、证据分级、补充竞品、深度案例与数据来源，见 `BENCHMARK-v2.8.0-REFERENCE.md`。下表为结论摘要，引用前请按参考资料核对来源与日期。

### 2.3 竞品对标：直接竞品

> 事实与来源见 `BENCHMARK-v2.8.0-REFERENCE.md` 第三章；`?` 表示截至 2026-12-10 未取得 A/B 级证据，不得据此下结论。

| 能力维度 | 小云雀 | LibTV | 即梦短剧画布 | Krea | FLORA | Loom 现状 |
| --- | --- | --- | --- | --- | --- | --- |
| 定位 | 内容创作 Agent：短剧/营销/短视频 | 专业 AI 视频创作，人 + Agent 双入口 | 字节系短剧创作画布 | 实时生成 + 节点画布 + Agent | 专业团队节点画布 | 本地优先 AI 创作工作台 |
| 画布/节点 | 无限画布；文本/图片/视频/音频 + 角色/场景 | 无限画布；剧本/分镜/镜头/图片/视频/音频/剪辑/3D-BOX | 文本/图片/音频/视频/角色/场景 + 3D 导演台 + 多轨编辑 | Realtime Canvas + Nodes | 文本/图像/视频/音频节点 + Elements | 无限画布 + 类型化创作节点（含 3D 导演台） |
| Agent 入口 | 创作 Agent、短剧 Agent、`@` 全画布资产 | TV Director；OpenAPI / libtv-skills | 短剧 Agent（?） | Node Agent：计划 → 确认 → 搭建 | Fauna Agent | 右栏 Agent：JSON 计划 + 审阅 |
| 计划审阅 | 分步编辑；先审计划（?） | ✅ 手动模式先审计划 | ? | ✅ 运行前计划 + 报价 | ? | ✅ 继续/重试/停止 + 意见；计划级回滚已补 |
| 多模态 | 文/图/音/视频；九宫格、超分、运镜、3D 白模 | Seedance/Seedream/Kling 等；单段 30s | 文/图/音/视频 + 3D | 图像/视频为主 | 文/图/视频/音频 | 文/图/视频首帧/音频；多渠道 + ComfyUI |
| 记忆/连续性 | 资产库—画布—对话同步 | 角色卡/资产库；上下文上限（?） | ? | ? | ? | 最近会话 + 语义摘要 + 任务状态机 |
| 版本/回滚 | 抽卡记录；整画布回滚（?） | 节点历史；完整回滚（?） | ? | ? | ? | 节点版本 + 计划级回滚 + 项目版本 |
| 协作/同步 | 分享创作记录；实时协同（?） | 手机/网页实时同步；多人（?） | 云端（?） | ? | ✅ 团队席位 | 本地优先单机；跨端不在 2.8 |
| 扩展/API | Skill 集合；开放 API（?） | OpenAPI + libtv-skills | ? | ? | ? | 固定动作集；无公开 API |
| 平台 | Web + iOS（Windows?） | Web/桌面/iOS/Android | Web/App | Web | Web | Windows 桌面（Wails） |
| 定价 | 积分订阅 | 积分制 | 积分（?） | 订阅 | 订阅 | 本地买断（?） |
| 证据等级 | A/C | A/B/C | A | A | A | 代码 + 工作区 |

### 2.4 竞品对标：开源/Agent 画布方案

| 能力维度 | tldraw Agent Starter Kit | Excalidraw AI | AFFiNE | ComfyUI | Flowith | Loom 现状 |
| --- | --- | --- | --- | --- | --- | --- |
| 底座 | tldraw 形状/帧/绑定 | 无限白板元素 | BlockSuite 文档+白板 | 节点图 | 节点式 AI 画布 | 自研类型化画布 |
| Agent 输入 | 截图+形状摘要+选中集+历史+Todo | 选中内容+对话 | 文档/白板上下文+多模态 | 图结构+参数 | 画布/知识上下文 | 清单+别名+连线+附件+历史+记忆+状态 |
| 动作空间 | 创建/移动/缩放/对齐/改文本/画框/视口 | 生成图形/文本/代码 | 生成文档/思维导图/幻灯片 | 执行工作流节点 | 分支/多线程/知识节点 | 生成/分组/合并/复制/移动/连线/更新/删除/3D |
| 审阅 | 每步 review lifecycle | 直接落画布 | 直接插入 | 队列执行 | 多线程执行 | 继续/重试/停止+意见 |
| 记忆 | 历史+Todo | 会话内 | 工作区上下文 | 无 | 知识库/上下文 | 最近 12 条+语义摘要+状态机 |
| 多模态 | 画布截图为主 | 图片参考 | 图片/文档/网页 | 图像输入输出 | 图片/文档 | 图片、视频 3–6 帧、PDF/DOCX/XLSX 解析、文本节选、视口截图 |
| 回滚 | 编辑器历史 | 元素历史 | 块级历史 | 队列取消 | 分支回溯 | 撤销/重做+节点版本+计划级回滚 |
| 协作 | Multiplayer kit | 实时协作 | 实时协作 | 单机/服务 | 多线程 | 单机本地优先 |
| 扩展性 | Action/PromptPart 插件化 | API/MCP | 插件 | 自定义节点 | 技能/工作流 | 固定动作集 |

### 2.5 对标结论与证据链

> 结论只采用 A/B 级证据；C 级仅作线索，D 级不进入结论。完整证据、案例与来源见 `BENCHMARK-v2.8.0-REFERENCE.md` 第六、七章。

| 结论 | 支撑证据 | 反证/限制 | 置信度 | 对应 G 项 |
| --- | --- | --- | --- | --- |
| 直接竞争压力集中在 Krea、LibTV、即梦、小云雀 | 四者均具备「多模型 + 节点/类型化画布 + Agent」；LibTV 手动审计划、Krea 运行前报价已进入主路径（A） | 小云雀/即梦的计划审阅粒度与回滚能力仍待核验 | 高 | G-04 / G-16 |
| Loom 的差异化是本地优先 + 类型化创作节点 + 3D 导演台 + 计划审阅 | 代码已有 10 类创作节点、3D 舞台、JSON 计划审阅；主要竞品均为云端产品 | 3D 运镜轨迹/时间轴待核验；本地优先也意味着协作弱 | 中高 | — |
| 最大短板是「可控性信任」 | LibTV 节点历史/手动审阅、Krea 运行前报价、小云雀抽卡记录，均指向版本、成本与批量能力（A） | 缺少第三方对留存影响的量化数据 | 中高 | G-02 / G-03 / G-15 / G-18 |
| 画布专业交互差距正在收敛 | 已补外部拖入、对齐参考线磁吸、六向对齐/等距分布、搜索定位（含结果列表与 Enter 循环）、跨项目复制（含连线与素材重映射） | 标尺与可拖参考线未做 | 高 | G-09 / G-12 |
| Agent 质量差距部分收敛 | G-05 语义记忆、G-06 视口截图、G-13 视频多帧、G-15 成本可见、G-16 计划执行前编辑、G-17 自动校验、G-19 角色三视图与参考复用、G-20 多宫格分镜与切分已落地 | 分镜单格重绘仍走通用图像编辑，模板与视频精修待补 | 高 | G-05 / G-06 / G-13 / G-15 / G-16 / G-17 / G-19 / G-20 |
| 协作是中期风险 | FLORA 团队席位、AFFiNE/Miro 实时协作、LibTV 跨端同步（A） | Loom 2.8 不做协作，属主动取舍 | 中 | 2.9 规划 |
| 界面基础正在补齐 | 竞品普遍有引导/模板/快捷键；Loom 已补 3 步引导、空状态动作、`?` 快捷键面板与工作流模板复用 | 可访问性（G-32）仍待做 | 中 | G-25 / G-24 / G-32 |
| 视频时间线进入可用区间 | 已补入点/时长裁剪、排序、淡入淡出、字幕轨与 SRT/烧录、片段重拍与失败回退 | 多轨合成、关键帧与高级转场未做 | 高 | G-23 |
| 模板与工作流复用补齐 | 内置 5 个行业模板，当前画布可存为本地模板并套用/删除，资产库支持多选批量替换 | 模板仅存本地，无跨项目共享与版本管理 | 中高 | G-24 |
| 图像编辑从参数面板变为可执行链路 | 10 种编辑模式均可生成结果，并新建版本节点保留原图 | 蒙版以提示词语义传递，非像素级局部重绘 | 中 | G-21 |
| 大画布性能进入可控区间 | 只渲染视口内节点，远缩放下媒体节点降级，200/500/1000 节点热路径均低于 1ms | 连线极多或全部可见时仍需进一步虚拟化 | 中高 | G-26 |

**结论摘要**：Loom 的竞争位置是「本地优先的专业创作工作台」。短期资源应集中在可控性（版本、批量、成本、诊断）与 Agent 计划编辑，而不是追赶协作与模板数量；角色一致性、多宫格分镜、图像精修、视频编辑属于中期能力，按 P1 节奏推进。

---

## 三、功能缺口明细

优先级定义：**P0** 阻断核心闭环或数据/信任损失；**P1** 主流标配、明显影响效率；**P2** 体验增强。

### 3.1 P0（8 项，2.8.0 必须完成）

| 编号 | 工作项 | 影响范围 | 验收标准 | 涉及文件 |
| --- | --- | --- | --- | --- |
| G-01 | 外部文件拖入画布 | 画布/素材/导入 | 拖入图片/视频/音频/文本显示落点预览；按真实比例建节点；失败有原因；进度可见 | `App.tsx`、`app.go` `ImportAgentFiles` |
| G-02 | 失败节点一键重试 | 节点/模型 | 错误态提供重试；沿用原模型与参数；不新建重复节点；成功后清空错误 | `LoomNode.tsx`、`App.tsx` |
| G-03 | 节点版本历史与回滚 | 节点/存储 | 每次成功生成写版本；可看缩略图/时间/模型；回滚保留当前版本 | `App.tsx`、`app.go`、`internal/store` |
| G-04 | Agent 计划级回滚 | Agent/画布 | 一次计划生成一个可撤销组；回滚到执行前；不误删用户原有节点 | `App.tsx` `applyAgentPlan` L4444 |
| G-05 | 语义化长期记忆 | Agent | 每 N 轮生成摘要（目标/决策/偏好/未完成项）；新会话注入摘要；可清空 | `App.tsx`、`app.go`、`AgentSession` |
| G-06 | 画布视觉观察 | Agent/画布 | 规划可选附带视口截图；告知截图范围与坐标映射；无能力时自动降级 | `App.tsx`、`LoomFlowCanvas.tsx` |
| G-07 | 组件/E2E 测试基线 | 工程 | 在现有 node:test 基础上补 Vitest/Playwright 最小集：新建节点、连线、撤销、@ 引用、上传、计划解析 | `frontend/package.json`、`frontend/test` |
| G-08 | 崩溃与错误可诊断 | 工程/稳定性 | 本地结构化日志（滚动、脱敏）；设置页可导出诊断包；默认不上传 | `app.go`、`main.go`、设置页 |

**P0 实施状态（2026-12-10，v2.8.0 开发中）**

| 编号 | 状态 | 落地说明 |
| --- | --- | --- |
| G-01 | ✅ 已完成 | Wails `OnFileDrop` + `ImportFilesFromPaths`；画布内拖入按真实比例建节点、落点遮罩、按类型布局；失败保留原节点 |
| G-02 | ✅ 已完成 | 失败节点显示重试按钮；复用原提示词与模型参数，原地重跑，成功清空错误 |
| G-03 | ✅ 已完成 | 每次生成写入 `versionsJson`（上限 10 条）；节点面板可查看/二次确认恢复；回滚前把当前版本写入历史，可逆 |
| G-04 | ✅ 已完成 | 计划执行前 `beginPlanHistory`、结束后 `commitPlanHistory`；一次计划只产生一条撤销记录 |
| G-05 | ✅ 已完成 | 每 6 轮用文本模型压缩「目标/决策/偏好/未完成」；项目维度保存到 `agent.memory.<projectId>`；新会话注入；Agent 页可清空 |
| G-06 | ✅ 已完成 | 规划时附带视口截图（`html-to-image`），提示词告知截图范围与坐标映射；可在 Agent 面板切换「附带截图/只看坐标」；截图失败自动降级为坐标描述 |
| G-07 | 🟡 部分完成 | `node:test` 纯逻辑用例 52 条（指针/画布/拖入/校验/版本/记忆/视口/对齐参考线/大画布基准）；Go 单测覆盖 Token 估算与附件抽取（CSV/DOCX/XLSX/PDF/截断）；Vitest 组件与 Playwright E2E 尚未接入 |
| G-08 | ✅ 已完成 | `logs/app-YYYYMMDD.log` 结构化 JSONL，按天滚动、4MB 轮转、保留 7 天；凭证/Bearer/URL 参数脱敏；设置页导出 zip 诊断包（默认不上传）；前端 `error`/`unhandledrejection` 与生成失败写入日志 |

**P1 已提前落地（本次一并完成）**

| 编号 | 状态 | 落地说明 |
| --- | --- | --- |
| G-17 | ✅ 已完成 | 生成后校验空文本、占位文本、缺失媒体、截断 data URL；异常写入节点错误态并支持一键重试 |
| G-12 | ✅ 已完成 | 剪贴板保存所选节点与内部连线；跨项目粘贴重建节点、连线与相对位置；跨项目素材自动登记为当前项目 Asset（复用原文件路径，未物理复制） |
| G-15 | ✅ 已完成 | 流式结束事件附带 usage；渠道返回实际用量时直接展示，否则按字符本地估算并标注；Agent 面板显示本轮输入/输出/总 tokens；不记录密钥 |
| G-11 | ✅ 已完成 | 搜索标题/内容/别名/模型；结果列表点击定位并选中高亮；Enter 依次切换匹配项；无结果给出提示 |
| G-09 | ✅ 已完成 | 拖动单节点时与其它节点边缘/中心比对，阈值内吸附并显示参考线；缩放栏可开关；拖动时按住 Alt 临时关闭；多选拖动暂不吸附 |
| G-13 | ✅ 已完成 | 按视频时长抽 3–6 帧（≤8s 3 帧、≤20s 4、≤45s 5、更长 6），作为多图输入；12s 超时或解码失败降级首帧；视觉输入总上限 6 张 |
| G-18 | ✅ 已完成 | 多选失败节点（同类型、有提示词）批量重跑：逐个复用单节点重试链路与原参数；显示进度可停止后续队列；失败项保留错误态可单独重试 |
| G-16 | ✅ 已完成 | 执行前确认面板列出全部动作与画布操作：可改标题/提示词、按步骤选模型、删除步骤、上移/下移；删除或重排后自动重算 `from` 连线，避免指向已删除或后移节点 |
| G-14 | ✅ 已完成 | PDF/DOCX/XLSX/CSV 抽取正文或表格摘要：PDF 解压内容流取 Tj/TJ 文本、DOCX 段落、XLSX 共享字符串与首张工作表、CSV 前 40 行；单文件 8MB 上限、正文 4000 字截断并标注；扫描版 PDF 无文本时降级为文件路径 |
| G-25 | ✅ 已完成 | 首次启动 3 步引导可跳过；空画布提供新建文本/图像节点与 Agent 规划三个动作；`?` 打开操作指南（含快捷键表），Esc 关闭；左侧快捷键坞补齐搜索与帮助入口 |
| G-19 | ✅ 已完成 | 角色节点可绑定正/侧/背三视图与多张表情/多角度参考资产；接线或 `@角色名` 后，生成图像/视频时自动把这些参考带入（上游连线优先），实现后续镜头复用同一角色资产；资产库作为角色主体库，资产阶段提示词明确要求三视图一致 |
| G-20 | ✅ 已完成 | 图像节点可选 4/9/25 宫格，生成时自动追加网格排版与一致性提示；右键菜单或节点参数可把多宫格故事板按 2×2/3×3/5×5 裁成独立单格图片节点（`SaveImageAsset` 落盘为真实素材），单格可单独重绘/替换并连到镜头节点 |
| G-22 | ✅ 已完成 | 镜头控制面板补齐机型、镜头、机位、焦距、光圈；参数写入 `editParams` 并拼进生成提示词；机位景别与 3D 导演台共用全景/中景/近景/特写等同一套词汇 |
| G-23 | ✅ 已完成 | 时间线支持拖动排序、自动铺排、入点/时长裁剪与淡入淡出转场；字幕轨可增删改，导出时 `drawtext` 烧录并同时落 SRT（烧录失败自动回退为无字幕成片）；选中片段可「重拍此片段」，沿用节点提示词与参数并可附修改要求，生成失败保留原输出与素材 |
| G-24 | ✅ 已完成 | 内置 5 个行业工作流模板（电商/游戏/影视/广告/建筑）一键套用；当前画布可存为本地模板（`localStorage`，上限 20 条，按名称去重，超 3.5MB 拒绝）并可套用/删除；资产库多选媒体节点后点素材即按类型批量替换（类型不匹配给出提示） |
| G-21 | ✅ 已完成 | 图像编辑覆盖重绘/擦除/扩图/超分/抠图/多角度/打光/镜头/全景/裁剪 10 种模式；提交后按模式生成编辑指令并真正调用本地 ComfyUI（`img2img`）或云端图像模型，结果落到原图右侧的新版本节点，原图不被覆盖；失败只记录失败任务并提示原图未改动 |
| G-26 | ✅ 已完成 | React Flow 开启 `onlyRenderVisibleElements`，视口外节点不挂载；缩放低于 0.32 时媒体节点降级为类型图标，避免上千图片/视频同时解码；新增 `canvas-scale` 基准：200/500/1000 节点下视口过滤 0.01–0.11ms、整选区拖动 0.01–0.05ms，均远低于 50ms 预算 |

### 3.2 P1（18 项，2.8.0 应完成）

| 编号 | 工作项 | 影响范围 | 验收标准 | 涉及文件 |
| --- | --- | --- | --- | --- |
| G-09 | 对齐参考线与磁吸 | 画布 | 拖动/缩放显示边缘与中心对齐线；可开关；Alt 临时禁用 | `LoomFlowCanvas.tsx`、`geometry.ts` |
| G-10 | 等距分布与批量排列 | 画布 | 多选横向/纵向等距、四边对齐、整理为网格；可撤销 | `App.tsx`、`selection.ts` |
| G-11 | 搜索结果与定位 | 画布 | 搜索标题/内容/别名；结果列表点击定位并高亮；Enter 循环 | `App.tsx`、`LoomFlowCanvas.tsx` |
| G-12 | 跨项目复制节点 | 画布/存储 | 复制后切项目可粘贴；保留类型/参数/相对位置；素材按需复制 | `App.tsx`、`app.go` |
| G-13 | 视频多帧理解 | Agent/多模态 | 按时长抽 3–6 帧作多图输入；失败降级首帧；有上限与超时 | `App.tsx` `videoFirstFrameDataURL` L1730、`app.go` |
| G-14 | 文档/表格附件解析 | Agent/多模态 | PDF/DOCX/XLSX/CSV 提取正文或表格摘要；大小限制与截断提示 | `app.go` `ImportAgentFiles` |
| G-15 | 每轮成本可见 | Agent/计费 | 展示本轮输入/输出 Token 或计费单位；超阈值提示；不泄露密钥 | `app.go`、Agent 面板 |
| G-16 | 计划执行前可编辑 | Agent | 执行前列步骤；可删除/排序/改模型/改提示词后再运行 | `App.tsx`、Agent 面板 |
| G-17 | 生成结果自动校验 | 质量 | 校验空输出、尺寸为 0、视频时长异常、文本截断；异常标记并建议重试 | `App.tsx`、`app.go` |
| G-18 | 节点批量重跑 | 节点/队列 | 多选同类型批量重跑；队列可视可取消；失败项单独重试 | `App.tsx`、`app.go` |
| G-19 | 角色一致性方案 | 创作/资产 | 角色三视图、表情/多角度参考、主体库；后续镜头可引用同一角色资产 | `App.tsx`、`Character` 表、`poselibrary.go` |
| G-20 | 多宫格分镜 | 创作/分镜 | 支持 4/9/25 宫格生成与切分；单格可重绘/替换；与镜头节点联动 | `App.tsx`、`normalizeStoryboardPlan` L964 |
| G-21 | 专业图像编辑 | 图像节点 | 高清、扩图、重绘、擦除、抠图、多角度、打光；结果生成新版本不覆盖原图 | `ImageEditDialog.tsx`、`app.go` |
| G-22 | 相机/镜头参数 | 图像/视频 | 机型、镜头、焦距、光圈可调并写入提示词/参数；与导演台机位一致 | `DirectorWorkbench.tsx`、`App.tsx` |
| G-23 | 时间线编辑与片段重拍 | 视频/时间线 | 画布内裁剪、排序、转场、字幕；按片段重拍；失败可回退 | `app.go` L370-386、`model.Timeline`、`mediaexport.go` |
| G-24 | 模板与工作流复用 | 创作/效率 | 内置 3–5 个模板；工作流可保存/复用；批量替换素材 | `presetlibrary.go`、`presetpack.go` |
| G-25 | 新手引导/快捷键/空状态 | UI | 3 步引导可跳过；`?` 打开快捷键面板；空状态给 2–3 个可点击动作 | `App.tsx`、`App.css` |
| G-26 | 大画布性能基准 | 性能 | 200/500/1000 节点基准；视口外降级；拖动可交互；内存不持续增长 | `LoomFlowCanvas.tsx`、`LoomNode.tsx` |

### 3.3 P2（8 项，2.8.x）

| 编号 | 工作项 | 影响范围 | 验收标准 | 涉及文件 |
| --- | --- | --- | --- | --- |
| G-27 | 多语言框架 | UI | 抽取文案 key，先中/英；设置切换；不破坏排版 | `App.tsx`、新增 i18n 模块 |
| G-28 | 通知中心 | UI/任务 | 记录生成完成/失败/更新；可回看并跳转节点 | `App.tsx`、`app.go` |
| G-29 | 音频节点增强 | 音频 | 波形、试听、裁剪起止、替换音频 | 节点组件、`mediaexport.go` |
| G-30 | 3D 导演台增强 | 3D | 多机位书签、镜头运动曲线、时间轴关键帧、批量截图回填 | `DirectorWorkbench.tsx`、`DirectorStage3D.tsx` |
| G-31 | 合规校验 | 内容安全 | 生成前后可检测敏感/合规风险；结果可解释；不阻断正常创作 | `app.go`、生成层 |
| G-32 | 可访问性 | UI | 弹层焦点陷阱、Esc 关闭、Tab 顺序、图标 aria-label | `App.tsx`、组件 |
| G-33 | CI 与发布门禁 | 工程 | GitHub Actions：tsc/build、go test、安装包构建；Tag 触发预发布 | `.github/workflows`、`scripts` |
| G-34 | 诊断与性能面板 | 工程 | 显示帧率、节点数、渲染耗时、最近请求耗时 | `App.tsx`、`main.go` |

### 3.4 v2.7.3 已完成、需回归确认

| 项 | 内容 | 回归要点 |
| --- | --- | --- |
| R-01 | 图片视觉输入 | 上传图片后 Agent 能描述画面；无视觉模型时回退纯文本且不中断 |
| R-02 | 视频首帧 | mp4/webm 可取首帧；不支持编码时降级文本 |
| R-03 | 跨会话记忆 | 新会话能引用上一会话目标；「新对话」清空任务状态 |
| R-04 | 任务状态机 | 中途停止后下一轮能读到已完成/待执行步骤 |
| R-05 | 画布连线注入 | Agent 能理解「接在上一张分镜后面」的依赖 |
| R-06 | @ 面板缩略图 | 图片/视频节点显示缩略图，滚动与点击正常 |

---

## 四、现有功能架构说明

### 4.1 Wails 运行时架构

```
┌──────────────────────────────────────────────────────────────┐
│ Loom.exe（Wails v2，Go 主进程）                              │
│  main.go ── 窗口/单实例/资源服务(/media)/启动前端            │
│     ├── app.go ── Wails 绑定层（项目/画布/素材/模型/Agent）  │
│     ├── workspace.go ── AppVersion、工作区、更新公告         │
│     ├── account.go ── 账号、内置模型、额度/支付             │
│     ├── update*.go ── 更新检查、下载、安装                   │
│     ├── mediaexport.go / presetlibrary.go / poselibrary.go   │
│     ├── internal/store ── SQLite + 版本化迁移                │
│     ├── internal/model ── 领域结构体                         │
│     ├── internal/loomauth ── 云端账号客户端                  │
│     └── internal/credential ── Windows DPAPI 密钥存储        │
│                                                              │
│  WebView2 ── React 19 + TypeScript + Vite 前端               │
│     ├── App.tsx ── 应用壳、状态、业务编排、Agent 全流程      │
│     ├── canvas/flow ── 画布、节点、连线、节点元数据          │
│     ├── canvas/ ── 相机、几何、选择、导演台、图片编辑        │
│     ├── library/ ── 内置提示词与技能库                       │
│     └── components/ ── 模型选择、提示词选择                  │
└──────────────────────────────────────────────────────────────┘
        │ HTTPS                         │ 本地文件
        ▼                               ▼
  模型渠道 / ComfyUI / 账号服务      assets 目录（/media 映射）
```

### 4.2 数据模型

核心表在 `internal/store/store.go` L58–L218：

- `projects`：项目、画幅、默认渠道、全局负向提示词；
- `canvas_items`：`item_type`、标题、内容、坐标、宽高、隐藏、渠道、模型/工作流、`spec_json`、`refs_json`、`versions_json`；
- `canvas_edges`：`from_id → to_id`、标签；
- `assets`：素材文件，`meta_json` 存来源、扩展名、大小、文本节选；
- `model_channels`：渠道类型、能力、BaseURL、模型、工作流路径、密钥引用；
- `gen_tasks`：生成任务、状态、进度、输出、错误；
- `agent_sessions`：会话标题与 `messages_json`；
- `app_settings`：键值设置（主题、Agent 宽度、`agent.task.<projectId>` 等）。

内部 Beta 扩展表在 `internal/store/migrations.go` L23–L276：`users`、`project_members`、`characters`、`scenes`、`props`、`style_references`、`storyboards`、`shots`、`shot_assets`、`generation_jobs`、`job_attempts`、`task_events`、`model_endpoints`、`agent_actions`、`timelines/tracks/clips`、`subtitle_cues`、`export_jobs`、`usage_ledgers`、`quota_reservations`、`project_versions`。主流程仍以 `canvas_items + canvas_edges + assets` 为核心；时间线与项目版本已有 API，UI 完整度待核验。

### 4.3 Agent 执行流水线

```
用户输入（文本 + @ 节点 + 附件）
  ├─ 上下文：planInstruction / canvasContext / canvasInventory / canvasRelations
  │           / attachmentContext / historyContext / memoryContext / taskContext
  ├─ 视觉输入：附件图片→data URL；附件视频→首帧；@ 图像/视频节点（数量上限待核验）
  ├─ StreamModelVision / StreamModel（SSE）→ 失败回退纯文本
  ├─ parseAgentPlan（L833）→ normalizePipelinePlan（L1093）→ normalizeStoryboardPlan（L964）
  │    ├─ clarify → 追问，不执行
  │    ├─ askModels → 让用户选模型，挂起
  │    ├─ actions → text/image/video/audio，stage=script/asset/storyboard/video
  │    └─ ops → delete/group/merge/duplicate/move/connect/update/director
  ├─ executePlanWithModelCheck（L5168）→ applyAgentPlan（L4444）
  │    ├─ 逐步创建节点 → 调用模型 → 写回状态/进度/错误
  │    └─ 继续/重试/停止（CancelModelStream）
  └─ 收尾：会话标题、消息持久化、任务状态 done/paused/failed、刷新画布
```

关键约束（已核验）：

- 模型只输出 JSON 计划，**真实画布操作由前端执行**；
- actions 最多 6 步，`count` 1–4，`duration` 4–15，`from` 最多 5；`stage` 强制生产顺序；
- ops 白名单固定，`director` 通过 `sceneOps` 确定性执行；
- 阶段状态机：`understanding → reading → thinking → asking → creating → linking → generating → waiting → saving → done/error`（L819）；
- 停止按钮设置 `agentStopRef` 并取消当前流。

### 4.4 画布渲染与交互

- `LoomFlowCanvas.tsx`（800 行）：视口、缩放、平移、框选、双击菜单、右键菜单、小地图、坐标换算；
- `LoomNode.tsx`：节点外壳、外部标题、状态徽章、进度/错误、选中工具条、缩放反向补偿；
- `LoomEdge.tsx`：连线路径、箭头、选中/删除；
- `node-meta.ts`：`nodeKind` L43、`mediaSrc` L61、`mediaLocalPath` L77、`nodeOutput` L88、`computeAliases` L111、`statusLabel` L127；
- `selection.ts / geometry.ts / camera.ts / canvas-pointer.ts`：选择集、几何命中、视口变换、指针手势；
- 撤销/重做为应用层快照式实现，覆盖节点与连线。

### 4.5 模型生成层

- 渠道解析：项目默认渠道 + 节点指定渠道 + 账号内置模型；
- 文本/图像/视频/音频按模态路由；
- ComfyUI 通过工作流文件与参数注入执行；
- `GenerateLocal` L1468 / `GenerateCloud` L2057 负责本地与云端生成；
- 生成任务写入 `gen_tasks`，前端轮询或事件更新进度；
- 素材统一落盘到数据目录 `assets/`，通过 `/media/` 只读服务；
- 云端模型需要参考图时，前端把 `/media` 转 data URL（`mediaLocalPath` + 读取）。

### 4.6 安全与凭据

- API Key 使用 Windows DPAPI 加密（`internal/credential`），数据库只存引用；
- `internal/security/secret_scan_test.go` 防止密钥误入仓库；
- 发版 Token 存于用户目录，不进入代码库；
- 上传到模型的只有用户主动附加的素材与必要上下文。

---

## 五、项目文件目录结构

```
d:\loom-work\loom-wails\
├─ main.go                          # Wails 启动、窗口、资源服务（141 行）
├─ app.go                           # 核心绑定层（项目/画布/素材/模型/Agent，2505 行）
├─ workspace.go                     # AppVersion、工作区、更新公告（661 行）
├─ account.go                       # 账号、内置模型、额度/支付
├─ update.go / update_windows.go    # 更新检查、下载、安装
├─ update_other.go
├─ mediaexport.go                   # 媒体导出
├─ presetlibrary.go                 # 预设库
├─ presetpack.go                    # 预设包
├─ poselibrary.go                   # 3D 姿势库
├─ proc_windows.go / proc_other.go
├─ window_icon_windows.go / window_icon_other.go
├─ app_test.go / update_test.go / mediaexport_test.go
├─ go.mod / go.sum / wails.json
├─ README.md
├─ checklist.md                     # 历史验收清单
├─ spec.md / tasks.md               # 历史规格与任务
├─ WORKLIST-v2.8.0.md               # 本文件
├─ cmd\                             # 诊断/导出 CLI 目录（当前未发现 .go 文件，待核验）
│  ├─ chandump\                     # 渠道导出（占位）
│  ├─ diag\                         # 诊断（占位）
│  ├─ modelsdump\                   # 模型导出（占位）
│  ├─ sessiondump\                  # 会话导出（占位）
│  └─ taskdump\                     # 任务导出（占位）
├─ docs\
│  ├─ RELEASE.md                    # 发布说明
│  ├─ 3D导演台-v2.7-技术说明.md     # 导演台设计与接入
│  ├─ INTERNAL_BETA_BASELINE.md     # 内测基线
│  ├─ INTERNAL_BETA_PLAN.md         # 内测计划
│  └─ specs\infinite-canvas-v2\     # 无限画布 v2 规格/任务/验收
│     ├─ spec.md / tasks.md / checklist.md
├─ internal\
│  ├─ model\model.go                # 领域结构体（项目/节点/边/素材/任务/时间线…，348 行）
│  ├─ store\
│  │  ├─ store.go                   # SQLite 打开、CRUD、事务（915 行）
│  │  ├─ migrations.go              # 版本化建表/迁移
│  │  └─ store_test.go
│  ├─ loomauth\
│  │  ├─ client.go                  # 账号服务 HTTP 客户端
│  │  └─ pancake.go                 # 支付/额度
│  ├─ credential\
│  │  ├─ credential_windows.go      # DPAPI 加密
│  │  └─ credential_other.go        # 非 Windows 占位
│  └─ security\
│     └─ secret_scan_test.go        # 密钥泄露扫描
├─ frontend\
│  ├─ package.json                  # build = tsc + vite；test:canvas = node:test
│  ├─ vite.config.ts / index.html
│  ├─ public\release-manifest.json  # 更新清单
│  ├─ wailsjs\                      # Wails 生成绑定（App.js/App.d.ts/models.ts）
│  ├─ test\
│  │  ├─ canvas-core.test.ts        # 画布几何/核心单测
│  │  └─ canvas-pointer.test.ts     # 指针手势单测
│  └─ src\
│     ├─ main.tsx                   # React 入口
│     ├─ App.tsx                    # 应用壳、状态、业务编排、Agent（12729 行）
│     ├─ App.css / style.css / canvas-shell-v3.css
│     ├─ asset-map.ts / loom-data.ts / loom-alignment-data.ts
│     ├─ canvas-pointer.ts
│     ├─ canvas\
│     │  ├─ camera.ts / geometry.ts / selection.ts
│     │  ├─ director-model.ts
│     │  ├─ DirectorWorkbench.tsx    # 导演台主界面（526 行）
│     │  ├─ DirectorStage3D.tsx      # 3D 舞台
│     │  ├─ PoseLibraryPanel.tsx     # 姿势库
│     │  ├─ ImageEditDialog.tsx      # 图片二次编辑
│     │  ├─ PanoramaViewer.tsx       # 全景查看
│     │  ├─ image-edit.css
│     │  └─ flow\
│     │     ├─ LoomFlowCanvas.tsx    # 画布容器与交互（800 行）
│     │     ├─ LoomNode.tsx          # 节点卡片
│     │     ├─ LoomEdge.tsx          # 连线
│     │     ├─ node-meta.ts          # 类型/输出/别名/媒体路径
│     │     └─ flow-canvas.css
│     ├─ components\
│     │  ├─ ModelSelect.tsx          # 模型选择
│     │  └─ PromptPicker.tsx         # 提示词选择
│     ├─ library\
│     │  ├─ index.ts                 # 提示词/技能库入口
│     │  ├─ prompts-a.ts / prompts-b.ts
│     │  └─ skills-a.ts / skills-b.ts
│     └─ assets\                     # 字体与图片
├─ scripts\
│  ├─ publish-release.ps1            # 一键发版
│  ├─ package-release.ps1            # 打包安装器
│  ├─ package-internal-beta.ps1
│  ├─ build-windows.sh / build-macos.sh
│  └─ download-aix-assets.py
├─ packaging\
│  ├─ release\                       # install.ps1、InstallerUI.cs、Setup.cmd、README、许可
│  ├─ internal-beta\
│  ├─ installer\main.go
│  ├─ iconpatch\main.go
│  └─ redist\                        # WebView2 运行时安装包
├─ build\bin\Loom.exe                # 构建产物
├─ dist\release\                     # 安装包、清单、SHA256
└─ .github\                          # 当前无工作流（G-33 待补）
```

---

## 六、核心代码模块映射表

| 功能域 | 入口/关键符号 | 文件 | 说明 |
| --- | --- | --- | --- |
| 启动与窗口 | `main()` | `main.go`（141 行） | Wails 初始化、窗口自适应、资源服务 |
| 项目 CRUD | `ListProjects` L118 / `CreateProject` L126 / `SaveProject` L134 / `DeleteProject` L142 | `app.go` | 项目读写 |
| 画布节点 | `ListItems` L158 / `SaveItem` L166 / `DeleteItem` L174 | `app.go` | 节点持久化 |
| 画布连线 | `ListEdges` L182 / `SaveEdge` L190 / `DeleteEdge` L198 | `app.go` | 边持久化 |
| 素材导入 | `ImportAgentFiles` L1019 | `app.go` | 复制文件、写 `meta_json`、发进度 |
| 素材服务 | `/media/` 路由 | `main.go` | 只读映射到 `assets/` |
| 模型渠道 | `ListModelChannels` L233 / `SaveModelChannel` L248 | `app.go` | OpenAI 兼容 + ComfyUI |
| 文本流式 | `StreamModel` L772 → `streamModelRequest` L783 | `app.go` | SSE、消息拼装、取消 |
| 视觉流式 | `StreamModelVision` L779 | `app.go` | `image_url` 多模态消息 |
| 取消生成 | `CancelModelStream` L933 | `app.go` | 取消 context |
| 本地生成 | `GenerateLocal` L1468 | `app.go` | 本地/ComfyUI 生成 |
| 云端生成 | `GenerateCloud` L2057 | `app.go` | 图像/音频/视频云端生成 |
| 生成任务 | `ListGenTasks` L282 / `SaveGenTask` L290 / `SaveGenTaskBatch` L298 | `app.go` | 状态/进度/错误 |
| 项目版本 | `ListProjectVersions` L346 / `SaveProjectVersion` L354 / `DeleteProjectVersion` L362 | `app.go` | 项目级版本历史 |
| 时间线 | `LoadTimeline` L370 / `SaveTimelineClip` L378 / `DeleteTimelineClip` L386 | `app.go` | 时间线数据与片段 |
| 媒体导出 | `ExportProjectMedia` L396 | `app.go`、`mediaexport.go` | 成片导出 |
| Agent 会话 | `ListAgentSessions` L330 / `SaveAgentSession` L338 | `app.go` | 消息持久化、标题 |
| Agent 提示词 | `submitCanvasComposer` L5221 | `App.tsx` | 上下文拼装与调用 |
| Agent 计划解析 | `parseAgentPlan` L833 / `normalizePipelinePlan` L1093 / `normalizeStoryboardPlan` L964 | `App.tsx` | JSON 容错、动作归一 |
| Agent 执行 | `executePlanWithModelCheck` L5168 / `applyAgentPlan` L4444 | `App.tsx` | actions/ops、审阅、状态机 |
| Agent 视觉采集 | `imageAssetToDataURL` L1708 / `videoFirstFrameDataURL` L1730 | `App.tsx` | 图片压缩、视频首帧 |
| 任务状态 | `persistAgentTask` L4117 / `agentStopRef` L2107 | `App.tsx` | 状态持久化与中断 |
| 撤销/重做 | `undoCanvas` L2942 / `redoCanvas` L2953 | `App.tsx` | 快照式历史 |
| @ 引用 | `mentionItems` L5245 起 | `App.tsx` | 搜索、别名、摘要、缩略图 |
| 画布容器 | `LoomFlowCanvas` | `canvas/flow/LoomFlowCanvas.tsx` | 视口、手势、菜单、小地图 |
| 节点卡片 | `LoomNode` | `canvas/flow/LoomNode.tsx` | 标题、状态、工具条 |
| 节点元数据 | `nodeKind` L43 / `nodeOutput` L88 / `computeAliases` L111 / `mediaSrc` L61 | `canvas/flow/node-meta.ts` | 类型归一、输出、别名、媒体路径 |
| 连线 | `LoomEdge` | `canvas/flow/LoomEdge.tsx` | 路径与交互 |
| 选择/几何 | `selection.ts`、`geometry.ts` | `canvas/` | 多选、命中、锁定 |
| 相机 | `camera.ts` | `canvas/` | 缩放/平移/坐标 |
| 3D 导演台 | `DirectorWorkbench` / `DirectorStage3D` | `canvas/` | 舞台、机位、姿势、截图 |
| 图片编辑 | `ImageEditDialog` | `canvas/` | 二次编辑 |
| 提示词库 | `library/index.ts` | `library/` | 内置提示词与技能 |
| 主题 | `theme`、`data-theme` | `App.tsx`、`App.css` | 深/浅色持久化 |
| 设置 | `GetSetting` L217 / `SetSetting` L225 | `app.go` | 键值配置 |
| 账号 | `account.go`、`internal/loomauth` | — | 登录、内置模型、额度 |
| 更新 | `update.go`、`release-manifest.json` | — | 检查、下载、安装 |
| 发版 | `publish-release.ps1` | `scripts/` | 同步版本、构建、签名、发布 |
| 数据迁移 | `migrations` | `internal/store/migrations.go` | 版本化 SQL |

---

## 七、分阶段实施计划

### 阶段 1：正确性回归与测试基线

- R-01 ~ R-06 全量回归；
- 修复回归问题；
- G-07：在现有 node:test 基础上补组件/E2E 最小集，禁止测试依赖公网。

**验收**：6 条链路手工 + 自动化通过；CI 可本地复现。

### 阶段 2：画布专业交互

- G-01、G-09、G-10、G-11、G-12、G-26。

**验收**：拖入 10 个混合文件不阻塞；对齐/分布可撤销；1000 节点可平移缩放；搜索命中可定位。

### 阶段 3：Agent 与模型链路

- G-03、G-04、G-05、G-06、G-13、G-14、G-15、G-16、G-17、G-18。

**验收**：每个能力有明确入口、失败降级与回归用例；Agent 连续 5 轮不丢上下文。

### 阶段 4：创作可控性与界面

- G-02、G-08、G-19、G-20、G-21、G-22、G-23、G-24、G-25。

**验收**：角色一致性可用；4/9/25 宫格可切分；图生视频可重拍；14 寸屏无裁切；键盘可完成主流程。

### 阶段 5：发布

- 版本号：2.8.0；
- 全量构建：`npm run build` + `go build -tags "desktop,production"`；
- 手工验收 + 自动化；
- `publish-release.ps1 -Version 2.8.0`；
- 输出 Release 链接、安装包 SHA256、变更说明。

---

## 八、验收与质量门禁

### 8.1 必过门禁

1. `frontend`：`npm run build`（tsc + vite）零错误；
2. 根目录：`go build -tags "desktop,production"` 退出码 0；
3. `go test ./...`：新增代码相关测试全绿；存量失败需登记并说明；
4. `npm run test:canvas`：画布核心/指针单测通过；
5. 手工冒烟：新建项目 → 拖入素材 → 生成图片/视频 → Agent 多步生成 → 停止 → 重试 → 撤销 → 关闭重开数据仍在；
6. 安装包在干净 Windows 用户目录可安装、启动、卸载。

### 8.2 已知测试债

- `app_test.go` 版本夹具可能仍为旧版本，对 2.7.3 断言失败；
- `update_test.go` 依赖外网，超时会失败；
- 处理方式：G-07/G-33 中改为可注入夹具与本地 HTTP server，禁止测试依赖公网。

### 8.3 发布记录

- v2.7.3 已发布（发布标签与安装包以 `tchswyl999/loom-releases` 为准，SHA256 待核验）；
- 安装包命名：`Loom-Setup-v2.7.3-windows-x64.zip`；
- 本地 `dist\release\` 与 `d:\loom\` 下存在 2.7.0 安装包，2.7.3 产物需在发布页核对。

---

## 九、风险与依赖

| 风险 | 影响 | 应对 |
| --- | --- | --- |
| 多模态端点差异大 | 视觉输入被拒或格式不支持 | 能力探测 + 自动回退纯文本；明确错误提示 |
| 大文件与视频抽帧 | 内存/耗时/卡顿 | 限制大小与数量；后台解码；超时降级 |
| 画布性能优化侵入大 | 回归风险 | 先基准后优化；保留关闭开关 |
| 计划级回滚依赖快照 | 可能误删用户节点 | 快照只记录本次计划新增/修改；回滚前 diff 确认 |
| 角色一致性依赖资产库 | 一致性与成本失衡 | 先做三视图 + 主体引用；逐步引入角色资产包 |
| 提示词上下文过长 | 成本上升、模型忽略重点 | 分层截断；摘要优先；展示本轮消耗 |
| 本地数据迁移 | 升级失败 | 迁移前自动备份；失败回滚；版本化 SQL |
| 发版磁盘空间 | 打包失败 | 发版前清理旧安装包与回收站；保留最近 2 个版本 |

---

## 十、待核验清单（调研任务项）

| 编号 | 待核验项 | 核验方式 |
| --- | --- | --- |
| V-01 | `cmd\chandump/diag/modelsdump/sessiondump/taskdump` 是否为空目录、是否应删除或补齐 | 目录与 Git 历史 |
| V-02 | v2.7.3 安装包文件名、SHA256、Release 标签 | 发布页与 `dist\release` |
| V-03 | 视觉输入图片数量上限与 data URL 大小限制 | `App.tsx` 视觉采集段 |
| V-04 | 节点级版本历史 UI 是否已有部分实现 | `App.tsx` 节点菜单与 `versionsJson` |
| V-05 | 时间线编辑 UI 的完整度（裁剪/排序/字幕/转场） | `App.tsx` 时间线相关 JSX |
| V-06 | 3D 导演台是否支持运镜轨迹与时间轴关键帧 | `DirectorWorkbench.tsx` / `DirectorStage3D.tsx` |
| V-07 | 角色/场景/道具 Beta 表是否已接入主流程 UI | `App.tsx` 与 `internal/model` |
| V-08 | 1000 节点画布的实际帧率与内存 | 基准测试 |
| V-09 | 项目版本 API 是否已接入前端入口 | `App.tsx` 搜索 `ProjectVersion` |
| V-10 | Flowith 当前能力边界（多线程/知识节点/分支） | 官方文档核对 |

---

## 附录 A：v2.7.3 变更索引

| 变更 | 文件 | 关键点 |
| --- | --- | --- |
| 多模态流式接口 | `app.go` | `StreamModelVision` / `streamModelRequest`，content 支持 text + image_url |
| 绑定同步 | `frontend/wailsjs/go/main/App.js`、`App.d.ts` | 新增 `StreamModelVision` |
| 图片/视频视觉采集 | `App.tsx` | `imageAssetToDataURL`、`videoFirstFrameDataURL` |
| 视觉调用与回退 | `App.tsx` | 视觉模型优先，400/不支持时回退纯文本 |
| 跨会话记忆 | `App.tsx` | `memoryContext`，最近 3 个会话要点 |
| 任务状态机 | `App.tsx` | `AgentTaskState`、`persistAgentTask`、阶段流转 |
| 连线关系注入 | `App.tsx` | `canvasRelations`，最多 40 条 |
| @ 面板缩略图 | `App.tsx`、`App.css` | `.canvas-agent-pop-thumb` |
| 附件说明增强 | `App.tsx` | 标注图片/视频会作为视觉输入 |

## 附录 B：建议 Issue 拆分顺序

1. G-07 测试基线 → G-01 拖入 → G-02 重试 → G-03 版本历史；
2. G-04 计划回滚 → G-05 语义记忆 → G-06 视觉观察；
3. G-09/G-10/G-11/G-12 画布效率四件套；
4. G-13/G-14 多模态解析 → G-15/G-16/G-17/G-18 Agent 可控性；
5. G-19/G-20 角色一致性与多宫格 → G-21/G-22/G-23 图像/相机/剪辑；
6. G-24/G-25 模板与界面基础 → G-26 性能 → G-08 诊断；
7. G-33 CI 门禁 → 2.8.0 发布；剩余 P2 进入 2.8.x。
