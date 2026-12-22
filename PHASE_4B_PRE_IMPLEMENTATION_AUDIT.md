# Phase 4B 实施前源码审查报告（TaskDetail + PhaseDetail）

- **文档编号：** UI-PHASE-04B-AUDIT
- **文档版本：** v1.0
- **审查日期：** 2026-12-22
- **阶段名称：** Phase 4B — 任务详情与阶段详情
- **审查类型：** 实施前只读源码审查
- **目标项目：** Action OS
- **审查基线：** `026118b81fb81922b2e39551480c2d21e26836ec`（Phase 4A 已提交版本）
- **审查对象：** `apps/web/src/modules/tasks/TaskDetailView.vue`、`apps/web/src/modules/phases/PhaseDetailView.vue`
- **审查结论：** **READY WITH CONDITIONS**
- **授权状态：** 本报告不是实施授权。只有产品负责人审阅报告并明确确认实施范围后，才允许编写 Phase 4B 正式实施规范。

> **审查声明**
>
> 本次仅阅读本地文档与源码、执行只读 Git 检查、分析 API 与业务语义，并新建本报告。**未修改任何 Vue 页面、TypeScript 业务代码、CSS、API、Schema、数据库、路由、状态机、Working Plan 规则或测试；未新增或删除组件；未执行 Git add / commit / push / reset / clean / 切换分支。**
>
> 本次**未启动浏览器、未启动服务端、未执行运行时请求、未截图**，因此所有响应式、视觉与可访问性结论均为**源码静态分析 + 待人工验证项**，不构成视觉验收通过。

---

## 1. 审查摘要

### 1.1 结论

**READY WITH CONDITIONS（有条件可进入产品决策与 Phase 4B 实施规范编写）**。

两个详情页当前已经具备完整的基础业务能力（任务定义、执行标准、执行历史、确认/补录/反馈、生命周期、运行时属性、安排；阶段成果、验收标准、任务列表、验收历史、暂停/恢复、重新打开、软删除），业务规则总体遵守“执行事实独立、任务完成需人工确认、阶段验收独立、重新打开走正式计划”的约束。但存在必须先处理或明确决策的条件：

1. **请求竞态与旧数据残留（已确认缺陷，B4B-01）**：`TaskDetailView.vue` 与 `PhaseDetailView.vue` 均无请求序号或取消保护，且路由切换期间继续渲染上一个对象的内容，快速切换 A→B 时旧响应可能覆盖新路由；Phase 3 的 `GoalDetailView` 与 Phase 4A 的 `TasksView` 已有竞态保护，两个详情页未对齐。
2. **阶段任务统计口径与后端不一致（已确认缺陷，B4B-04/05/06）**：`PhaseDetailView` 的 `completedCount` 包含已移出/已软删除任务，`currentTaskCount` 包含已软删除任务；与后端阶段列表 `taskSummary`、阶段验收前置条件 `acceptPhase` 的口径均不一致，且可能出现“分子大于分母”。
3. **PhaseDetail 缺少执行情况展示（已确认缺口，B4B-09）**：页面当前没有任何执行记录区、最近行动、0% 受阻记录或每任务最近执行；现有 `GET /execution-records?phaseId=` 与 `GET /tasks?phaseId=` 已能支撑大部分展示，**默认无需新增 API**，但需遵守原计划中的多接口失败隔离与 200 条上限边界。
4. **TaskDetail 执行历史全量加载且排序口径与列表接口不同（已确认，B4B-07/08）**：`GET /tasks/:taskId` 通过 `listByTask()` 一次性返回全部未删除记录（含每条 `taskSnapshot`）与全部反馈，按 `createdAt DESC` 排序；而页面展示的是 `recordDate`。历史增长后负载与 DOM 线性增长。现有分页接口存在，但仅改前端分页不能减少详情接口载荷，真正裁剪需要后端只读参数（需单独授权）。
5. **父级软删除导致坏链（已确认，B4B-03）**：`TaskDetail` 对已软删除目标/阶段仍渲染可点击链接；目标/阶段详情接口对软删除对象默认 404。`TaskDetail` 响应内已包含 `goal.deletedAt` / `phase.deletedAt`，前端可先行降级，无需 API 变更；`PhaseDetail` 在目标软删除时整页 404。
6. **PhaseDetail 路由 `goalId` 不参与校验（已确认，B4B-02）**：接口只按 `phaseId` 查询，页面所有返回/编辑/重新打开/删除后跳转均使用 `route.params.goalId`；URL 中 `goalId` 错误时数据仍加载，但导航指向错误目标。
7. **按钮可用状态与后端状态机存在偏差（已确认，B4B-15）**：`TaskDetail` 的“创建新的日常安排”对 `COMPLETED`/`CANCELLED` 仍可点击但后端拒绝；`PhaseDetail` 对 `removedFromPlanAt` 阶段仍显示开始/暂停/恢复/验收/重新打开按钮但后端拒绝。
8. **历史文档范围冲突未决（B4B-17）**：`ContextBreadcrumb` / `RelatedObjectLinks` 的接入时点在 Phase 1/3 决策（留 Phase 5）与原始 Phase 4 计划（本阶段接入）之间存在冲突；`ContextBreadcrumb` 目前仅 GoalDetail 使用，`RelatedObjectLinks` 除单测外无任何调用。
9. **TaskDetail 类型契约与运行时返回不一致（附加发现 A-01）**：前端类型 `TaskDetail.executionRecords: ExecutionRecordItem[]`，但服务端 `getTask()` 返回的是 `executionRecordDto` 基础字段，不含 `taskTitle/goalId/phaseId` 等联表字段；当前靠 `ExecutionConfirmModal` 的 `taskSnapshot` 兜底未出错，但类型声明不准确。
10. **两页均无组件级单测**：`apps/web/src/modules/tasks/` 与 `modules/phases/` 下没有任何 `TaskDetailView` / `PhaseDetailView` 测试；E2E 只覆盖了部分路径（见 §12）。

### 1.2 主要风险

| 等级 | 编号 | 摘要 |
|---|---|---|
| P1 | B4B-01 | 快速切换任务/阶段时旧请求覆盖新路由，且加载期间展示旧对象 |
| P1 | B4B-03 | 目标/阶段软删除后 TaskDetail 关联链接 404；PhaseDetail 整页 404 |
| P1 | B4B-04/05/06 | PhaseDetail 任务完成统计包含已删除/已移出任务，可能分子大于分母，且与验收口径冲突 |
| P1 | B4B-09 | PhaseDetail 缺少阶段执行情况（Phase 4B 核心目标之一） |
| P2 | B4B-02 | PhaseDetail 路由 goalId 与 phase.goalId 不一致时不报错，导航落到错误目标 |
| P2 | B4B-07/08/14 | TaskDetail 全量执行记录/反馈加载、按创建时间排序、长历史渲染压力 |
| P2 | B4B-12/13 | 多接口错误隔离尚未实现；操作后全量刷新 |
| P2 | B4B-15 | 前端按钮显示条件与后端状态机不一致，点击后才发现被拒绝 |
| P2 | B4B-17/18 | 面包屑/关联组件范围未决；共享组件可复用边界需明确 |
| P3 | B4B-10/11/16 | 阶段完成统计与验收关系易误读；验收历史版本号仅显示截断 ID；历史事实保护现状合规 |

### 1.3 是否具备进入实施规范编写条件

**具备“有条件”条件**：可进入产品决策与实施规范编写，但实施规范必须等待以下事项确认后才能定稿：

- 面包屑 / `RelatedObjectLinks` 是否纳入 Phase 4B（§10 Q-01/Q-02）。
- TaskDetail 执行历史分页方案：仅前端分页，还是授权后端只读参数裁剪详情载荷（§10 Q-03）。
- PhaseDetail 执行情况数据来源与边界：沿用现有 `T/R` 补充接口，还是需要后端新增字段/接口（§10 Q-04/Q-05）。
- PhaseDetail 任务统计口径：仅展示当前有效任务，还是同时展示历史任务计数（§10 Q-06）。
- 是否将 Phase 4B 拆为 4B-1（TaskDetail）与 4B-2（PhaseDetail）（§10 Q-07）。
- 已软删除阶段是否需要在 UI 提供恢复入口（当前无任何前端入口，仅 API 存在）（§10 Q-08）。

---

## 2. Git 状态与基线

### 2.1 只读检查结果

审查开始时执行（只读）：

```text
$ git rev-parse HEAD
026118b81fb81922b2e39551480c2d21e26836ec

$ git branch --show-current
main

$ git status --short
（无输出）

$ git diff --stat
（无输出）

$ git log -5 --oneline
026118b feat(web): 完成 Phase 4A 任务中心重构
38cb3dc feat(web): 完成 Phase 3 目标详情层级结构重构
153719f feat(web): 完成 Phase 2 Overview 总览页面
9579bea feat(web): 完成 Phase 1 基础布局与导航重构
63c5ae6 feat(settings): 支持在设置页修改并迁移本地数据目录
```

结论：

- 当前 HEAD 即 Phase 4A 提交 `026118b81fb81922b2e39551480c2d21e26836ec`，包含 Phase 4A。
- 当前分支 `main`，工作区干净，无未提交修改，无 Phase 4A 之后的新提交。
- 未执行任何改变 Git 状态的命令。

### 2.2 Phase 4A 边界核对

执行 `git diff --name-status 38cb3dc 026118b` 结果：

```text
M	apps/server/src/services/task-service.ts
M	apps/server/test/01-goals-plans.test.ts
A	apps/web/src/modules/tasks/TasksView.spec.ts
M	apps/web/src/modules/tasks/TasksView.vue
A	apps/web/src/modules/tasks/components/TaskFilterBar.spec.ts
A	apps/web/src/modules/tasks/components/TaskFilterBar.vue
A	apps/web/src/modules/tasks/components/TaskGroupList.vue
A	apps/web/src/modules/tasks/components/TaskListItem.spec.ts
A	apps/web/src/modules/tasks/components/TaskListItem.vue
A	apps/web/src/modules/tasks/tasksModel.spec.ts
A	apps/web/src/modules/tasks/tasksModel.ts
M	apps/web/src/shared/api/types.ts
M	tests/e2e/app.spec.ts
M	tests/e2e/overview.spec.ts
A	tests/e2e/tasks.spec.ts
```

- Phase 4A 已完成并提交，改动集中于任务列表页、任务列表组件、`TaskListItem` 派生字段、`TaskService.listTasks()` 与对应测试。
- **未修改** `TaskDetailView.vue`、`PhaseDetailView.vue`、`AcceptanceModal.vue`、`TaskService.getTask()`、`PhaseService.getPhase()`、`executionQuerySchema`。
- Phase 4B 不应回退或重写 Phase 4A 成果；Phase 4A 新增的 `goalAvailable` / `phaseAvailable` 仅存在于 `TaskListItem`，**未** 同步到 `TaskDetail`（见 §6.2）。

### 2.3 本次是否发生文件改动

本次审查**只新建本报告文件**：`docs/frontend/PHASE_4B_PRE_IMPLEMENTATION_AUDIT.md`。`docs/` 被 `.gitignore:37` 忽略（`git check-ignore -v` 命中），因此 `git status --short` 仍为空；未修改任何既有文件。详见 §15。

---

## 3. 阅读文件清单

> 说明：下表严格区分“完整阅读”与“定位阅读/检索”，未阅读的文件不列入。

### 3.1 前端页面与组件

| 文件 | 阅读方式 | 用途 |
|---|---|---|
| `apps/web/src/modules/tasks/TaskDetailView.vue` | 完整阅读（769 行） | 主审查对象 |
| `apps/web/src/modules/phases/PhaseDetailView.vue` | 完整阅读（439 行） | 主审查对象 |
| `apps/web/src/modules/phases/AcceptanceModal.vue` | 完整阅读（302 行） | 阶段验收弹窗行为与校验 |
| `apps/web/src/shared/api/types.ts` | 完整阅读 | DTO 契约与类型缺口 |
| `apps/web/src/shared/api/client.ts` | 完整阅读 | 请求封装、错误映射、`signal` 支持 |
| `apps/web/src/shared/utils/format.ts` | 完整阅读 | 状态/结果标签与格式化口径 |
| `apps/web/src/shared/utils/routes.ts` | 完整阅读 | 路由 helper 与硬编码路径对照 |
| `apps/web/src/app/router.ts` | 完整阅读 | 路由定义与参数 |
| `apps/web/src/shared/components/StatusBadge.vue` | 完整阅读 | 状态徽标 |
| `apps/web/src/shared/components/ConfirmDialog.vue` | 完整阅读 | 危险操作确认 |
| `apps/web/src/shared/components/ErrorBlock.vue` | 完整阅读 | 主数据错误与重试 |
| `apps/web/src/shared/components/LoadingBlock.vue` | 完整阅读 | 加载骨架 |
| `apps/web/src/shared/components/EmptyState.vue` | 完整阅读 | 空状态 |
| `apps/web/src/shared/components/BaseModal.vue` | 完整阅读 | 弹窗基础与移动端高度 |
| `apps/web/src/shared/components/ContextBreadcrumb.vue` | 完整阅读 | 面包屑实现与调用情况 |
| `apps/web/src/shared/components/RelatedObjectLinks.vue` | 完整阅读 | 关联链接实现与调用情况 |
| `apps/web/src/shared/components/hierarchy/GoalHierarchyTree.vue` | 定位阅读（1–60 行 + 检索） | 是否可复用于 PhaseDetail |
| `apps/web/src/shared/components/hierarchy/TaskTreeNode.vue` | 定位阅读（1–80 行） | 是否可复用于 PhaseDetail |
| `apps/web/src/modules/records/ExecutionConfirmModal.vue` | 定位阅读（1–230 行，含提交/冲突/字段回退逻辑） | 记录确认行为与 `taskSnapshot` 兜底 |
| `apps/web/src/modules/records/ManualRecordModal.vue` | 定位阅读（1–140 行） | 手动补录条件与接口 |
| `apps/web/src/modules/records/FeedbackModal.vue` | 完整阅读（短文件） | 反馈创建/编辑与关联字段 |
| `apps/web/src/modules/records/RecordsView.vue` | 检索（batch/taskId/路由查询） | 批量确认入口可达性 |
| `apps/web/src/modules/records/RecordDetailView.vue` | 检索（导航、反馈、恢复） | 关联跳转与历史事实操作 |
| `apps/web/src/modules/goals/GoalDetailView.vue` | 定位阅读（1–180 行 + 检索） | 面包屑现有用法、竞态保护范式、阶段/任务入口 |
| `apps/web/src/modules/goals/PlanEditorView.vue` | 检索（`reopen` 查询参数） | 重新打开流程衔接 |
| `apps/web/src/modules/tasks/TasksView.vue` | 检索（路由 helper / 跳转） | Phase 4A 入口与不回退边界 |
| `apps/web/src/modules/overview/OverviewView.vue`、`components/OverviewAttentionList.vue`、`OverviewGoalList.vue`、`OverviewNextAction.vue` | 检索（路由调用） | 详情页入口来源 |
| `apps/web/src/stores/app.ts` | 完整阅读 | `app.today` / `notify` 行为 |
| `apps/web/src/assets/main.css` | 定位阅读（145–340、990–1057 行 + 工具类检索） | 全局布局、断点、`.split-2`、`.meta-line`、`.btn` 移动端高度 |
| `design-system/actionos/MASTER.md` | 完整阅读 | 设计系统约定 |
| `design-system/pages/` | 目录检查 | **不存在**，无页面专属规范 |

### 3.2 后端服务、DTO、Schema 与仓储

| 文件 | 阅读方式 | 用途 |
|---|---|---|
| `apps/server/src/routes.ts` | 完整阅读 | 全部相关路由与参数解析 |
| `apps/server/src/services/task-service.ts` | 完整阅读 | `getTask`、生命周期、运行时、软删除/恢复、执行门禁 |
| `apps/server/src/services/phase-service.ts` | 完整阅读 | `getPhase`、列表统计、生命周期、软删除/恢复 |
| `apps/server/src/services/execution-service.ts` | 完整阅读 | 安排、确认、批量确认、手动补录、查询、日程 |
| `apps/server/src/services/acceptance-service.ts` | 完整阅读 | 阶段/目标验收、证据校验、重新打开范围恢复 |
| `apps/server/src/services/workflow.ts` | 完整阅读 | 阶段待验收刷新、目标前置条件 |
| `apps/server/src/services/feedback-service.ts` | 完整阅读 | 反馈关联推导、更新/删除/恢复 |
| `apps/server/src/services/plan-service.ts` | 定位阅读（1–80、121–128、214–248、320–420、469–480 行 + `removedFromPlanAt` 检索） | 目标详情 404 行为、计划摘要、移除任务语义、Working Plan 访问 |
| `apps/server/src/dto.ts` | 完整阅读 | 各 DTO 字段（`goalDto`/`phaseDto`/`taskDto`/`executionRecordDto` 等） |
| `apps/server/src/repositories/execution-repository.ts` | 完整阅读 | `listByTask` 排序与过滤、`listJoined` 查询/分页、`findLatestByTask` |
| `apps/server/src/repositories/task-repository.ts` | 完整阅读 | `findByPhaseId`、`list`、依赖查询 |
| `apps/server/src/repositories/phase-repository.ts` | 完整阅读 | `findByGoal`、`findEffectiveByGoal` |
| `apps/server/src/repositories/acceptance-repository.ts` | 完整阅读 | 验收历史排序 |
| `apps/server/src/repositories/feedback-repository.ts` | 完整阅读 | `listByTask` / `listByRecord` 过滤与排序 |
| `apps/server/src/db/schema.ts` | 检索（`tasks` 表、`recurrenceInstanceKey`） | 是否存在执行模式/循环字段 |
| `packages/schemas/src/index.ts` | 完整阅读 | 查询/输入 Schema、分页上限、`executionQuerySchema` |
| `packages/shared/src/index.ts` | 完整阅读 | 状态/结果枚举与标签 |

### 3.3 测试

| 文件 | 阅读方式 | 用途 |
|---|---|---|
| `apps/server/test/01-goals-plans.test.ts` | 检索全部用例名称 + 相关片段 | 目标/计划/任务列表/父级可用性 |
| `apps/server/test/02-executions.test.ts` | 检索全部用例名称 | 安排、确认、批量确认、手动补录、快照保护 |
| `apps/server/test/03-workflow.test.ts` | 检索全部用例名称 | 任务状态机、阶段验收、重新打开 |
| `apps/server/test/04-feedback-backup-security.test.ts` | 检索全部用例名称 | 反馈关联与独立性 |
| `apps/server/test/05-ai-exchange.test.ts`、`06-workplan-review.test.ts`、`07-settings-data-directory.test.ts` | 仅列目录/未逐项阅读 | 与本阶段无直接关系 |
| `tests/e2e/app.spec.ts` | 阅读 1–335 行 + 用例名 | 完整闭环、层级与面包屑、阶段软删除 |
| `tests/e2e/tasks.spec.ts` | 检索 + 阅读 536–585、640–663 行 | 任务/阶段详情跳转与恢复 |
| `tests/e2e/overview.spec.ts` | 检索 + 阅读 225–245 行 | 阶段详情入口 |
| `tests/e2e/advanced.spec.ts`、`review.spec.ts` | 仅用例名 + 相关 API 调用检索 | 批量确认/补录、审阅 |
| `apps/web/src/**/*.spec.ts` | 文件名清点 | 确认两个详情页无组件测试 |

### 3.4 文档

| 文件 | 阅读方式 | 用途 |
|---|---|---|
| `docs/frontend/FRONTEND_IMPLEMENTATION_PLAN.md` | 定位阅读（Phase 4 全部 395–470 行 + 面包屑相关检索） | 原始 Phase 4 规划与多接口规则 |
| `docs/frontend/PHASE_4_PRE_IMPLEMENTATION_AUDIT.md` | 定位阅读（1–120、部分风险/决策段） | Phase 4A 拆分背景与历史冲突 |
| `docs/frontend/PHASE_3_IMPLEMENTATION_REPORT.md` | 定位阅读（70–120、Q1–Q12 对照） | Q7 面包屑决策 |
| `docs/frontend/PHASE_4A_IMPLEMENTATION_REPORT.md` | 未逐行阅读（仅由 Git 记录与源码核对） | 边界确认以 Git diff 为准 |
| `.workbuddy-ai/memory/2026-12-22.md` | 完整阅读 | 阶段历史上下文 |

---

## 4. TaskDetail 当前实现分析

### 4.1 页面结构与数据来源

单接口：`GET /tasks/:taskId`（`TaskDetailView.vue:83`），返回 `TaskDetail`（`types.ts:126–133`）：

```text
TaskDetail
├── Task 基础字段（id/goalId/phaseId/title/description/completionCriteria/
│   execution30/60/100/plannedDate/plannedTime/estimatedDuration/priority/
│   status/createdAt/updatedAt/removedFromPlanAt/deletedAt）
├── goal: Goal（完整 Goal，含 deletedAt）
├── phase: Phase | null（完整 Phase，含 deletedAt/removedFromPlanAt/statusBeforeHold）
├── dependencies: [{ id, title, status|null, removedFromPlanAt|null }]
├── dependents: [{ id, title, status|null }]
├── executionRecords: ExecutionRecordItem[]（实际返回为 ExecutionRecord 基础字段，见 §6.2）
└── feedbacks: Feedback[]
```

页面模块（模板 248–490 行）：

| # | 模块 | 位置 | 数据/行为 |
|---|---|---|---|
| 1 | 返回任务列表 | 250 | 硬编码 `/tasks` |
| 2 | 状态/优先级/移出/软删除徽标 | 257–262 | `StatusBadge` + 手写 badge |
| 3 | 标题、目标/阶段链接、ID | 263–270 | 无条件链接（见 B4B-03） |
| 4 | 头部操作：Working Plan / 软删除或恢复 | 272–276 | 硬编码 `/goals/:goalId/plan`、`DELETE /tasks/:id`、`POST /restore` |
| 5 | 软删除/移出提示 | 279–280 | 静态说明 |
| 6 | 任务定义 | 284–301 | 描述、整体完成标准、30/60/100 执行标准 |
| 7 | 所属关系 | 303–325 | 目标、阶段、当前计划归属、软删除、ID、前置/下游依赖 |
| 8 | 执行历史 | 327–361 | 全量 `executionRecords` 列表、PENDING 提示、批量确认链接、手动补录、单条确认、详情链接 |
| 9 | 相关反馈 | 363–380 | 全量 `feedbacks` 列表、编辑入口 |
| 10 | 生命周期状态与操作 | 384–401 | 开始/暂停/恢复/重置/完成/取消 |
| 11 | 日常运行属性 | 403–424 | 优先级、预计耗时、当前计划日期/时间、更新时间 |
| 12 | 日常安排 | 426–450 | 日期/时间/预计耗时、幂等创建 |
| 13 | 执行确认弹窗 | 455–461 | `ExecutionConfirmModal` |
| 14 | 手动补录弹窗 | 462–469 | `ManualRecordModal` |
| 15 | 反馈弹窗 | 470–478 | `FeedbackModal` |
| 16 | 确认对话框 | 479–488 | `ConfirmDialog`（仅整体完成/取消/软删除） |

### 4.2 信息层级分析

**已有优点：**

- 任务标题、状态、优先级、移出/软删除在头部徽标行清晰可见（257–262）。
- “任务定义”明确区分正式定义、整体完成标准与 30/60/100 执行标准（284–301），并明确“100% 不自动改变生命周期、不自动通过阶段”（300）。
- “所属关系”卡完整列出目标、阶段、计划归属、软删除时间与任务 ID（307–313），并展示前置/下游依赖（314–324）。
- 执行历史每条记录区分原计划日期、实际日期、创建时间、实际内容、0% Blocker、手动补录来源（336–356）。
- 生命周期区只展示当前状态允许的普通操作（391–398），并在已删除/已移出时给出解释（399）。
- 运行时属性与日常安排分开，且明确“不产生新版本”“不修改旧 PENDING 日期”（417、428、447）。

**不足：**

1. **目标/阶段上下文重复三处**：头部链接（266–267）、“所属关系”卡（308–309）以及 Working Plan 链接（273）。信息冗余，且三处均为无条件链接。
2. **缺少“最近一次执行”摘要**：执行历史是完整列表，用户需要扫视才能知道最近一次结果；PENDING 记录只在有记录时通过通知条提示数量（332–335），没有在头部/标题旁持续显示“待确认 N 条”。
3. **“执行标准”与“执行事实”距离较远**：30/60/100 标准在定义卡（295–299），执行历史在下方另一张卡（327+），中间夹着“所属关系/依赖”卡；确认弹窗会显示快照标准，但页面本身没有把标准与历史建立视觉联系。
4. **整体完成标准在长页面中不够突出**：仅作为定义卡内的一个子块（290–294），当描述较长时需滚动；生命周期区的“确认整体完成”确认框会再次列出标准（162），但页面缺少“当前完成标准”在操作区的就近提示。
5. **反馈与执行记录无关联展示**：`Feedback` 含 `executionRecordId`（`types.ts:199`），但反馈卡（369–377）不显示它关联的是哪条记录；从记录详情创建的反馈会出现在任务反馈列表，但用户无法在任务页看出关联。
6. **反馈缺少删除/恢复入口**：页面只有“编辑反馈”（372）；`RecordDetailView` 有删除/恢复反馈能力（`RecordDetailView.vue:119–137`）。两处能力不一致（是否需要补齐由产品决定）。
7. **“日常运行属性”与“日常安排”都修改 `estimatedDuration`**：运行属性表单（412–415）和安排表单（439–442）都能改预计耗时，二者保存语义不同（运行时属性不改计划；安排会更新 Task 的 `plannedDate/plannedTime/estimatedDuration` 并生成记录），但界面未明确二者覆盖关系，存在用户误以为只改“偏好”却同时改了当前安排的可能。
8. **`TaskDetail` 对“已取消”与“已移出/已软删除”的区分仅靠徽标与提示条**：取消任务后徽标显示“已取消”，但页面没有像软删除/移出那样的整块说明条解释“已取消≠软删除≠移出”；仅确认对话框文案提到（177）。
9. **操作区位置在窄视口下沉**：见 §4.6 响应式。
10. **返回链接硬编码 `/tasks`**：不会保留任务中心筛选/视图状态（Phase 4A 已把筛选同步到 URL，但详情返回链接未携带来源信息）；是否保留由产品决定（可接受）。

### 4.3 执行历史专项分析

- **数据源**：`TaskService.getTask()` → `repos.executions.listByTask(taskId)`（`task-service.ts:73,92`）→ `execution-repository.ts:134–141`：`deletedAt IS NULL`，`ORDER BY createdAt DESC`，**无 LIMIT/分页**。
- **字段**：`executionRecordDto`（`dto.ts:143–162`）：`id/taskId/planVersionId/plannedDate/actualDate/recordDate/result/actualContent/blocker/note/status/taskSnapshot/source/createdAt/updatedAt/deletedAt`。其中 `recordDate = actualDate ?? plannedDate`，`source = plannedDate===null && planVersionId===null ? 'MANUAL' : 'PLANNED'`。
- **展示**：每条记录显示 `recordDate` + `shortResultLabel(result)`（PENDING→“待确认”，`NOT_EXECUTED`→“未执行”，数字→“N%”）、状态徽标、手动补录徽标、原计划日期（无则“不适用（手动补录）”）、实际日期（无则“—”）、创建时间、实际内容、0% 且存在 blocker 时的 Blocker（337–351）。
- **未展示**：`note`、`planVersionId`、`taskSnapshot`、已软删除记录（`listByTask` 过滤 `deletedAt`，页面无恢复入口；恢复需到 `RecordsView`/`RecordDetailView`）。
- **状态与口径**：
  - PENDING/CONFIRMED 通过 `recordStatusLabel`（`format.ts:22`、`shared:118–121`）。
  - 0% 与 `NOT_EXECUTED` 区分正确：`shortResultLabel`（`format.ts:32–36`），0% 且有 blocker 时单独显示 Blocker（350）；确认弹窗强制 0% 必填 blocker、`NOT_EXECUTED` 不允许 actualDate（`execution-service.ts:37–66`）。
  - 100% 不改变 Task 状态：确认接口只更新记录（`execution-service.ts:238–260`），页面确认弹窗也有说明（`ExecutionConfirmModal.vue:186–189`）。
- **单条确认**：仅 PENDING 记录显示“填写结果”（353），打开 `ExecutionConfirmModal`，确认成功/冲突后 `load()`（455–461）。
- **跨日期批量确认**：PENDING 存在时显示通知条与链接 `/records?taskId=${task.id}&batch=1`（332–335）；`RecordsView` 支持 `batch=1` 与 `taskId` 查询（`RecordsView.vue:75–85, 205–240`）。
- **手动补录**：按钮在标题右侧（330），仅 `isDeleted` 时禁用；后端允许未删除任务（含已完成/已取消/已移出）补录为 CONFIRMED，且不改变生命周期（`execution-service.ts:313–346`；`02-executions.test.ts:262`）。
- **排序口径问题**：列表按 `createdAt DESC`，但视觉主键是 `recordDate`。补录历史日期越早、创建越晚的记录会排在最前；与 `GET /tasks/:taskId/execution-records` 默认 `sortBy=recordDate&sortOrder=desc`（`schemas:349–350`、`execution-repository.ts:99–117`）不一致（B4B-08）。
- **增长影响**：每条记录都携带完整 `taskSnapshot`（描述、完成标准、三段执行标准），页面一次性渲染全部 `<li>`；数百条时接口载荷、JSON 解析、DOM 节点线性增长，无分页/筛选/折叠（B4B-07/14）。

### 4.4 任务操作边界逐项核查

| 操作 | 前端触发条件 | 实际接口 | 影响范围 | 确认 | 成功反馈 | 失败处理 | 刷新 |
|---|---|---|---|---|---|---|---|
| 开始执行 START | `canAct && status==='TODO'`（66–70,392） | `POST /tasks/:id/actions {action:'START'}`（147） | 仅 Task.status→IN_PROGRESS；后端校验 Goal ACTIVE、Phase ACTIVE（若有）、未移出、依赖已完成（`task-service.ts:126–145,164–167`） | 无 | “任务已开始执行。”（148） | toast 错误，保留当前数据（151–153） | `load()` 全量刷新 |
| 暂停 PAUSE | `canAct && status==='IN_PROGRESS'`（71,393） | 同上（`PAUSE`） | 仅 Task.status→PAUSED（169–170） | 无 | “任务已暂停。” | 同上 | `load()` |
| 恢复 RESUME | `canAct && status==='PAUSED'`（72,394） | 同上（`RESUME`） | Task.status→IN_PROGRESS；再次校验执行资格（171–174） | 无 | “任务已恢复为进行中。” | 同上 | `load()` |
| 重置为待开始 RESET | `canAct && status==='PAUSED'`（73,395） | 同上（`RESET`） | Task.status→TODO（175–177） | 无 | “任务已明确重置为待开始。” | 同上 | `load()` |
| 整体完成 COMPLETE | `canAct && status==='IN_PROGRESS'`（74,396） | 同上（`COMPLETE`，166） | Task.status→COMPLETED；若所属 Phase 全部必要任务完成则刷新阶段为 PENDING_ACCEPTANCE；无阶段目标满足条件时刷新 Goal（181–186） | `ConfirmDialog` 列出完成标准（158–171） | “任务已完成。阶段需要独立验收；单次执行 100% 不会自动完成 Task。”（167） | 确认框内错误 toast，对话框保持打开（217–228） | `load()` |
| 取消 CANCEL | `canAct && status ∈ TODO/IN_PROGRESS/PAUSED`（75,397） | 同上（`CANCEL`，181） | Task.status→CANCELLED；刷新阶段/目标待验收条件（187–196） | `ConfirmDialog` 危险样式（173–186） | “任务已取消。历史执行记录与反馈保持不变。”（182） | 同上 | `load()` |
| 软删除 | 非 deleted 时显示（275） | `DELETE /tasks/:id`（196） | 仅设置 `deletedAt`；不改生命周期、不移出计划、不删记录/反馈/快照（`task-service.ts:204–212`） | `ConfirmDialog` 危险样式（188–201） | “任务已软删除，可恢复；历史执行事实、反馈与任务快照保持不变。”（197） | 同上 | `load()` |
| 恢复 | `deletedAt` 时显示（274） | `POST /tasks/:id/restore`（207） | 仅清空 `deletedAt`；不自动改计划归属或生命周期（214–221） | 无 | “任务已恢复；不会自动修改它的计划归属或生命周期状态。”（208） | toast 错误（210–212） | `load()` |
| 修改运行时属性 | 表单提交；按钮 `disabled = runtimeSaving || !canAct`（416） | `PATCH /tasks/:id/runtime`（102） | 仅 `priority`、`estimatedDuration`、`updatedAt`；不产生新版本（97–107） | 无 | “任务日常运行时属性已更新；没有产生新的正式计划版本。”（106） | toast 错误（109） | `load()` |
| 新建日常安排 | 按钮 `disabled = busy==='schedule' || !canAct`（444） | `PUT /tasks/:id/schedule` + `Idempotency-Key`（124–132） | 更新 Task 的 `plannedDate/plannedTime/estimatedDuration`；新增 PENDING ExecutionRecord（保存当前快照与 head 版本）；不修改旧记录、不改变生命周期（`execution-service.ts:139–208`） | 无 | 区分 replayed / 新建（133） | toast 错误；幂等冲突重置 key（135–138） | `load()` |
| 执行记录确认 | 记录 `status==='PENDING'`（353） | `POST /execution-records/:id/confirm`（`ExecutionConfirmModal.vue:117`） | 仅该记录 PENDING→CONFIRMED 及结果字段；可同时创建关联 Feedback（独立对象） | 弹窗内选择结果/日期/内容/blocker/note，二次提交 | 记录已确认提示；反馈失败单独提示（138–145） | 弹窗内错误；409/已确认触发 `conflict` → `load()`（148–154） | `load()` |
| 手动补录 | 按钮仅 `isDeleted` 禁用（330） | `POST /tasks/:id/execution-records/manual`（`ManualRecordModal.vue:111`） | 新增 CONFIRMED、`plannedDate=null`、`planVersionId=null` 的记录；不改旧记录、不改生命周期（`execution-service.ts:313–346`） | 弹窗表单校验 | “历史执行已补录为 CONFIRMED 记录；不会改变 Task 的生命周期状态。”（116） | 弹窗内错误（120–123） | `load()` |
| 创建/编辑反馈 | 始终可点（366、372） | `POST /feedback` / `PATCH /feedback/:id`（`FeedbackModal.vue:46–54`） | 独立 Feedback 对象；创建时携带 `goalId/taskId`；不修改执行记录/正式计划 | 弹窗表单 | 创建/更新提示（48、51） | 弹窗内错误（59–61） | `load()` |
| 批量确认入口 | 存在 PENDING（332） | 跳转 `/records?taskId=...&batch=1` | 由 RecordsView 调用 `POST /execution-records/batch-confirm` | 在 RecordsView 中 | — | — | 返回后需重新进入/刷新 |
| 修改任务定义 | 始终显示（273） | 跳转 `/goals/:goalId/plan` | 只能经 Working Plan 正式提交（符合规则） | — | — | 目标软删除时会进入错误页 | — |

**边界结论**：TaskDetail 未提供任何绕过 Working Plan 修改正式定义的入口；未发现修改已确认执行事实或删除验收历史的入口；未发现把单次 100% 变成 COMPLETED 的逻辑。

**发现的不一致**：
- 新建安排按钮未对 `COMPLETED`/`CANCELLED` 禁用（前端 `canAct` 仅排除 deleted/removed），后端 `assertSchedulable` 会拒绝（`execution-service.ts:116–121`）→ B4B-15。
- 生命周期按钮仅按 status 显示，未体现 Goal/Phase/依赖门禁；`task.phase` 为空时页面也不展示门禁说明（400 行仅 `v-if="task.phase"`）→ 体验问题（B4B-15）。

### 4.5 加载、错误与竞态

- `load()`（79–96）设置 `loading=true`、清空 `error`，请求 `GET /tasks/:id`，成功后覆盖 `task` 并重置安排/运行时表单；失败设置 `error`；`finally` 置 `loading=false`。
- 模板：`ErrorBlock v-if="error"`（252）→ `loading && !task` 时骨架（253）→ `task` 时渲染（254）。
- `watch(taskId, () => void load())`（244）与 `onMounted`（245）：初次挂载只触发一次（watch 非 immediate），无重复首屏请求。
- **无请求序号、无 AbortController、无卸载清理**：`client.ts:59` 支持 `signal`，但详情页未传。旧请求晚到会直接写 `task`（84）和表单（85–89）→ B4B-01。
- **旧数据残留**：从 Task A 切到 Task B 时，`task` 仍为 A，`loading && !task` 为假，页面继续显示 A 的完整内容且无任何加载提示，直到 B 返回；若 B 失败，`error` 显示但 `task` 仍是 A，之后切到 C 时错误清空又会短暂显示 A。`watch` 也未在切换时清空 `task`、弹窗状态（`confirmRecordOpen`、`manualOpen`、`feedbackOpen`、`activeRecord`、`feedbackEditing`）。若用户在 A 上打开了确认弹窗再通过地址/导航切换，弹窗状态可能跨任务残留。
- 操作类请求（`busy`/`runtimeSaving`/`confirmBusy`）有防重复提交，但均无取消；切换路由后旧操作成功回调仍会调用 `load()`（使用新的 `taskId`，实际会加载新任务，通常无害，但会与切换触发的 `load()` 并发，加剧竞态）。

### 4.6 响应式静态分析（未启动浏览器）

- 网格：`.task-detail-grid` 为 `minmax(0,1.55fr) minmax(19rem,0.78fr)`，`≤1080px` 折叠为单列（540–545、749–753）。
  - **1440×1000**：双列，主内容在左、操作/运行属性/安排在右，操作可达。
  - **1024×900**：已进入单列；生命周期、运行属性、日常安排排在“执行历史”“相关反馈”之后，**主要操作被推到页面很下方**，与审查要求关注的“主要操作是否被挤到页面底部”直接相关。
  - **768×900 / 390×844 / 375×812**：单列；`.standard-grid` 在 ≤640 变单列（755–758）；`.relationship-list` 在 ≤640 变单列（760–763）；头部操作左对齐（765–767）。
- 横向溢出风险（静态推断，需浏览器验证）：
  - `.task-description`、`.criteria-list`、`.standard-card p`、`.execution-title`、`.feedback-card`、`.task-header-links` 等没有 `overflow-wrap: anywhere` / `word-break`；长 URL、长英文单词或长 ID 在 375/390 可能撑破卡片。`.relationship-list dd` 已有 `overflow-wrap: anywhere`（630）。
  - `.page-title` 有 `text-wrap: balance`，无 `overflow-wrap`，超长无空格标题存在溢出风险。
  - `.execution-row` 使用 `flex-wrap: wrap`（658–665），操作按钮会换行；`.task-header-actions` 也 `flex-wrap`（533–538）。
- 触控目标：`.back-link` 为普通行内链接，未设置最小高度；反馈“编辑反馈”为 `.text-link tiny`（372），移动端触控区域偏小（与 Phase 2 报告中记录的同类问题一致）。
- 弹窗：`BaseModal` 移动端 `max-height: 94dvh`、body 可滚动（`BaseModal.vue:214–219`），长表单可滚动；`ExecutionConfirmModal` 的 5 个结果选项较长，在 375/390 为单列（`ExecutionConfirmModal` 样式未完整阅读，需人工验证）。
- 未实际启动浏览器或截图，**不声称视觉验收通过**。

---

## 5. PhaseDetail 当前实现分析

### 5.1 页面结构与数据来源

单接口：`GET /phases/:phaseId`（`PhaseDetailView.vue:56`），返回 `PhaseDetail`（`types.ts:91–95`）：

```text
PhaseDetail
├── Phase 基础字段（含 statusBeforeHold/removedFromPlanAt/deletedAt）
├── goal: { id, title, status }（摘要，无 deletedAt）
├── tasks: Task[]（findByPhaseId，含已移出与已软删除任务）
└── acceptances: PhaseAcceptance[]（按 acceptedAt DESC, createdAt DESC）
```

页面模块（模板 109–276 行）：

| # | 模块 | 位置 | 说明 |
|---|---|---|---|
| 1 | 返回目标 | 111 | 使用 `route.params.goalId` |
| 2 | 阶段顺序/生命周期/暂停前状态 | 118–122 | `第 N 阶段`、状态徽标、`statusBeforeHold` 徽标 |
| 3 | 标题与目标摘要 | 123–125 | 目标名 + 目标状态（纯文本，非链接） |
| 4 | 阶段操作 | 127–134 | 开始/暂停/验收/恢复（含“明确恢复阶段”）/重新打开/软删除 |
| 5 | 重新打开/暂停提示条 | 137–143 | `isReopened` 与 `ON_HOLD` 说明 |
| 6 | 阶段预期成果 | 146–150 | `expectedResult` + `description` |
| 7 | 阶段状态 | 151–159 | 生命周期、任务完成 `completedCount / currentTaskCount`、计划日期、计划归属 |
| 8 | 验收标准与必需证据 | 164–186 | 两列标准/证据，说明“任务全部完成只让你可以进入验收” |
| 9 | 阶段内任务 | 188–218 | 全量任务列表、状态/移出/删除徽标、优先级、当前安排、完成标准、任务详情链接、Working Plan 链接 |
| 10 | 阶段验收历史 | 222–243 | 全量验收记录：PASS/FAIL、时间、原因、证据、版本 ID 截断 |
| 11 | 重新打开卡片 | 245–249 | 仅 `ACCEPTED` 显示，跳转 Working Plan |
| 12 | 验收弹窗 | 254–264 | `AcceptanceModal`（targetType=phase） |
| 13 | 软删除确认 | 266–275 | `ConfirmDialog` |

### 5.2 阶段内任务展示

- 列表来自 `phase.tasks`（`PhaseService.getPhase()` → `repos.tasks.findByPhaseId(phaseId)`，`phase-service.ts:66,72`；`task-repository.ts:29–31` 按 `createdAt ASC`，**包含已移出与已软删除任务**，不过滤 `CANCELLED`）。
- 每项展示：标题链接（`/tasks/:id`）、`StatusBadge`（待执行/进行中/已暂停/已完成/已取消）、`已移出当前计划`、`已删除`、描述或完成标准截断 100 字、优先级、当前安排日期时间、**完整整体完成标准**（200–210），以及“查看任务”按钮。
- 未展示：最近执行结果、PENDING 记录、0% blocker、依赖关系、阶段验收标准摘要（验收标准在上方独立卡）、任务更新时间。
- 排序固定为创建时间升序，不按状态/优先级/计划日期。
- 任务详情跳转对已软删除任务仍可用（`TaskService.getTask()` 允许读取已删除任务，`task-service.ts:66`），因此“已删除”徽标下的链接不会 404（与阶段链接不同）。

### 5.3 任务统计口径核查（B4B-04/05/06）

前端（`PhaseDetailView.vue:48–49`）：

```ts
completedCount = phase.tasks.filter(t => t.status === 'COMPLETED').length
currentTaskCount = phase.tasks.filter(t => !t.removedFromPlanAt && t.status !== 'CANCELLED').length
```

后端相关口径：

- 阶段列表 `taskSummary`（`phase-service.ts:49–58`）：先过滤 `!task.deletedAt`；`total` 再过滤 `!removedFromPlanAt && status !== 'CANCELLED'`；`completed` 过滤 `!removedFromPlanAt && status === 'COMPLETED'`。
- 阶段验收前置（`acceptance-service.ts:62–70`）与 `refreshPhaseReadyForAcceptance`（`workflow.ts:78–81`）：过滤 `!removedFromPlanAt && !deletedAt && status !== 'CANCELLED'`，要求非空且全部 `COMPLETED`。
- 目标验收中的阶段任务（`workflow.ts:11–15`）同样过滤 `!removedFromPlanAt && !deletedAt && status !== 'CANCELLED'`。

逐项推导：

| 任务情况 | 前端 completedCount（分子） | 前端 currentTaskCount（分母） | 后端验收/列表口径 |
|---|---|---|---|
| 正常待执行（TODO） | 否 | 是 | 计入（未完成，阻止验收） |
| 正常已完成（COMPLETED） | 是 | 是 | 计入（满足） |
| 已取消（CANCELLED） | 否 | 否 | 排除 |
| 已移出计划（TODO/IN_PROGRESS/PAUSED） | 否 | 否 | 排除 |
| 已移出计划（COMPLETED） | **是** | **否** | 排除 → **分子可能大于分母** |
| 已软删除（TODO 等非完成） | 否 | **是** | 排除 → 分母虚增 |
| 已软删除（COMPLETED） | **是** | **是** | 排除 → 分子/分母都虚增 |
| 同时已移出且已软删除（COMPLETED） | **是** | **否** | 排除 → 分子大于分母 |

结论：

- **已确认存在口径不一致**：前端分子包含已移出/已删除的已完成任务，分母包含已删除任务；与阶段验收前置条件不一致。
- **可能出现“2 / 1 项已完成”**（例如 1 个已完成任务被移出，另 1 个当前任务已完成，或仅剩被移出任务）。
- **可能出现“阶段已具备验收条件但页面显示 1 / 2”**（1 个已删除的已完成任务 + 1 个当前已完成任务：页面显示 2/2 或 1/2 取决于状态；若删除任务为 TODO 则显示 1/2，而后端验收只看当前有效任务已全部完成）。
- 该统计只是展示信息，未参与后端验收判断；页面文案“任务完成”未标注统计范围，存在被误读为“阶段验收进度”的风险（B4B-10）。
- 无任何前端单测覆盖该计算；服务端测试未覆盖 `getPhase` 的 `tasks` 包含已删除任务时的页面统计（`03-workflow.test.ts` 覆盖验收条件，不覆盖前端展示）。

### 5.4 阶段执行情况（B4B-09）

- 当前页面**完全没有**执行情况区块：没有最近行动记录、没有 0% 受阻记录、没有每任务最近执行、没有 PENDING 记录提示。阶段内任务只显示生命周期状态与当前安排日期。
- 用户无法从阶段详情直接知道：哪些任务最近执行过、哪些 PENDING 待确认、哪些记录 0% 受阻、某任务是否只是“计划过但从未执行”。
- 现有 API 能力（详见 §6）：
  - `GET /execution-records?phaseId=:phaseId&pageSize=200&sortBy=recordDate&sortOrder=desc`：可按阶段（按任务当前 `phaseId`）取记录，支持 `status=PENDING`、`result=0`、分页。
  - `GET /tasks?phaseId=:phaseId&pageSize=200&includeRemoved=true&includeDeleted=true`：返回 `TaskListItem`，含 `latestExecution`。
  - `GET /phases/:phaseId` 本身不含执行记录。
- 结论：**实现阶段执行情况默认不需要新增 API**；但存在边界（见 §6.4、§10 Q-04/Q-05）：
  1. 记录归属阶段是按 `tasks.phaseId` 当前值，不是记录 `taskSnapshot.phaseId`；任务被 Working Plan 移到其他阶段后，历史记录会跟随新阶段。
  2. `GET /execution-records?phaseId=` 不排除已软删除/已移出计划任务的历史记录（只过滤记录自身 `deletedAt`）。
  3. `pageSize` 上限 200（`schemas:306–309`），超出需分页或明确标注“仅显示最近 200 条”。
  4. `GET /tasks?phaseId=` 默认排除已移出/已删除任务，需显式 `includeRemoved=true&includeDeleted=true` 才能覆盖阶段内全部任务；且单页上限 200，极端情况（单计划最多 1000 任务，`schemas:239`）需分页。

### 5.5 阶段验收历史

- 数据：`GET /phases/:phaseId` 内 `acceptances`（`phase-service.ts:67,73`）→ `listPhaseAcceptancesByPhase`（`acceptance-repository.ts:12–19`），按 `acceptedAt DESC, createdAt DESC`，**无分页、无删除接口**（仅 `insertPhaseAcceptance`）。
- 展示（229–241）：`PASS`/`FAIL` 徽标 + 中文标签、`acceptedAt`、`reason`（若有）、`evidence`（逐条 `formatEvidence`，非字符串 JSON.stringify）、`planVersionId.slice(0,12) + '…'`。
- 评估：
  - 历史完整性：API 与数据库无更新/删除验收记录的路径，重新打开只新增记录并保留旧记录（`acceptance-service.ts:92–114`），符合规则。
  - 排序：最新在前，合理；无“当前有效验收”标记，但当前阶段状态在头部独立展示，历史列表不会把旧 PASS 误认为当前状态。
  - 不足：只显示截断的 `planVersionId`，不显示版本号或跳转到版本详情（`planVersionId` 与 `PlanVersion` 可经 `GET /plan-versions/:id` 获取）；`reason` 对 PASS 无标签（FAIL 时也仅直接显示文本）；大量验收历史时无分页/折叠（重新打开循环多时增长）。
  - 未发现“任务全部完成展示成阶段已通过”的实现：阶段状态只来自 `phase.status`，验收结论只来自 `acceptances`。

### 5.6 阶段生命周期与重新打开

| 行为 | 前端条件/入口 | 后端规则 | 评估 |
|---|---|---|---|
| 开始阶段 | `status==='NOT_STARTED'`（128） | 目标 ACTIVE、前置阶段全部 ACCEPTED、无其他 ACTIVE 阶段、无 `statusBeforeHold==='ACCEPTED'`（`phase-service.ts:100–118`） | 前端未显示门禁原因，失败仅 toast |
| 暂停阶段 | `status==='ACTIVE'`（129） | 仅改 Phase 状态与 `statusBeforeHold`，不批量改 Task（120–128） | 符合规则；文案已说明（70） |
| 恢复阶段 | `status==='ON_HOLD'`（131） | 目标 ACTIVE、前置阶段 ACCEPTED、无更早重新打开未完成、无其他 ACTIVE；恢复为 `statusBeforeHold` 或重新打开目标保持 `ACCEPTED` 标记并进入 ACTIVE（130–161） | 符合规则；`isReopened` 时按钮为“明确恢复阶段” |
| 进入待验收 | 无手动按钮；由 Task COMPLETE/CANCEL 触发 | `refreshPhaseReadyForAcceptance` 在任务完成/取消后自动把 ACTIVE 阶段置为 PENDING_ACCEPTANCE（`task-service.ts:182–196`、`workflow.ts:71–84`） | 符合“任务完成只代表可以进入验收” |
| 独立验收 PASS/FAIL | `status==='PENDING_ACCEPTANCE'`（130）打开 `AcceptanceModal` | 目标 ACTIVE、阶段待验收、必要任务（排除移出/删除/取消）非空且全部 COMPLETED；PASS 需满足必需证据数量；FAIL 必填原因；写入 PhaseAcceptance；PASS→ACCEPTED 并按 reopen scope 恢复后续阶段，FAIL→ACTIVE（`acceptance-service.ts:50–121`） | 符合规则；页面文案与弹窗说明一致 |
| 重新打开已验收阶段 | `status==='ACCEPTED'` 显示头部按钮 + 侧栏卡片（132、245–249） | 无普通状态接口；必须经 Working Plan 提交 `reopenPhaseIds`（`plan-service.ts:598–606` 等） | 符合规则；跳转 `/goals/${route.goalId}/plan?reopen=${phaseId}`，`PlanEditorView.vue:39` 读取 |
| 重新打开后明确恢复 | `ON_HOLD && statusBeforeHold==='ACCEPTED'` 显示“明确恢复阶段”（50、131） | RESUME 特殊分支：进入 ACTIVE 并保留 `statusBeforeHold='ACCEPTED'`（148–152） | 符合规则；提示条说明历史保留、后续阶段保持暂停（137–140） |
| 重新验收与后续阶段恢复 | PASS 后 `load()` | PASS 时按 `listReopenScopesByTarget` 恢复该次重新打开范围内的后续阶段原状态（`acceptance-service.ts:98–114`） | 符合规则 |
| 阶段软删除 | 头部始终显示“软删除阶段”（133） | 仅设置 `deletedAt`；不删任务/验收/执行事实、不移出计划（`phase-service.ts:167–175`） | 符合规则；但成功后跳 `/goals/${route.goalId}`，且**前端无阶段恢复入口**（仅 API `POST /phases/:id/restore`）→ A-02 |
| 阶段暂停不批量改 Task | — | 后端仅更新 Phase（`phase-service.ts:120–128`） | 符合规则 |
| 阶段 PASS 不代替任务完成 | — | PASS 只改 Phase 状态与 reopen scope，不改 Task（`acceptance-service.ts:92–115`） | 符合规则 |

**按钮可用性偏差**：`removedFromPlanAt` 阶段仍会渲染开始/暂停/恢复/验收/重新打开按钮；后端 `action()` 首行即拒绝（`phase-service.ts:96`），`acceptPhase` 也拒绝移出阶段（55）。前端仅展示“当前计划归属：已移出当前计划”（157），未禁用/隐藏操作 → B4B-15。

### 5.7 加载、错误与竞态

- `load()`（52–63）：设置 `loading`、清空 `error`，请求 `GET /phases/:phaseId`，成功后覆盖 `phase`，失败设置 `error`。
- `watch(() => [route.params.goalId, route.params.phaseId], () => void load())`（102–105）与 `onMounted`（106）；初次只触发一次。
- **无请求序号/取消**；快速切换 Phase A→B 时旧响应可覆盖新阶段 → B4B-01；切换期间 `loading && !phase` 为假，旧阶段的任务列表/验收历史/操作状态继续显示在新路由下。
- 未在切换时关闭 `acceptanceOpen` / `deleteOpen`；若在 A 上打开验收弹窗后切换路由，弹窗可能继续显示 A 的 `phase.name/criteria`（因为 `v-if="phase"` 仍为旧对象直到新数据返回）或在新数据返回后 props 变化但 `open` 仍为 true（`AcceptanceModal` 仅在 `open/targetId` 变化时 reset，`targetId` 变化会 reset 表单但弹窗不关闭）。
- 错误态：`ErrorBlock` + 重试；当阶段属于已软删除目标或阶段自身已软删除时，`getPhase()` 抛 404（`phase-service.ts:21–31,68`），页面只显示“目标不存在/阶段不存在”的通用错误块，不区分“已软删除/已移出/不存在”，也无返回目标入口（只有页面顶部的返回链接仍在 ErrorBlock 上方，111 行始终渲染）。实际顶部返回链接在 `error` 分支之外，仍可用，但若 `route.goalId` 错误会返回错误目标。

### 5.8 响应式静态分析（未启动浏览器）

- 使用全局 `.split-2`（`main.css:320–326`）：`minmax(0,1.6fr) minmax(17rem,0.9fr)`，`≤1050px` 单列（`main.css:1004–1006`）。**1024×900 时验收历史与重新打开卡落到任务列表下方**；不过“执行阶段验收”主按钮在头部，仍可达。
- `.phase-summary-grid` 在 `≤900px` 单列（423–427）；`.criteria-columns` 在 `≤620px` 单列（429–432）；头部操作在 `≤620px` 宽度 100%、左对齐（434–437）。
- 长文本风险：`.task-row` 的 `.meta-line` 直接输出完整 `completionCriteria.join('；')`（209），多标准或长标准会使行高显著增加；`.acceptance-history` 的 evidence、`.criteria-columns` 标准列表、`.page-subtitle` 无 `overflow-wrap: anywhere`，长无空格文本存在溢出风险（静态推断，待验证）。
- `.task-row` 使用 `flex-wrap: wrap`（373–380），“查看任务”按钮在窄屏会换行；`.btn` 在 ≤720px 最小高度 44px（`main.css:1039–1041`）。
- 验收弹窗：`BaseModal` 移动端底部抽屉、body 滚动；`AcceptanceModal` 的 `.acceptance-options` 在 ≤520px 单列（297–301）。
- 未实际启动浏览器或截图，**不声称视觉验收通过**。

---

## 6. API 数据能力分析

### 6.1 当前使用接口

| 接口 | 页面/位置 | 返回 | 使用字段 | 分页 | 失败处理 |
|---|---|---|---|---|---|
| `GET /tasks/:taskId` | TaskDetail `load()` | `TaskDetail`（`task-service.ts:64–95`） | 全部基础字段、`goal`、`phase`、`dependencies`、`dependents`、`executionRecords`、`feedbacks` | **无**（记录/反馈全量） | 页面级 `ErrorBlock` + 重试 |
| `GET /phases/:phaseId` | PhaseDetail `load()` | `PhaseDetail`（`phase-service.ts:64–75`） | 基础字段、`goal{id,title,status}`、`tasks[]`、`acceptances[]` | **无** | 页面级 `ErrorBlock` + 重试 |
| `POST /tasks/:id/actions` | TaskDetail 生命周期 | `Task` | — | — | toast，不刷新 |
| `PATCH /tasks/:id/runtime` | TaskDetail 运行属性 | `Task` | — | — | toast，不刷新 |
| `PUT /tasks/:id/schedule` | TaskDetail 安排 | `ExecutionRecordItem`（含 `replayed`） | — | — | toast；幂等冲突重置 key |
| `DELETE /tasks/:id` / `POST /tasks/:id/restore` | TaskDetail | `Task` | — | — | toast |
| `POST /execution-records/:id/confirm` | `ExecutionConfirmModal` | `ExecutionRecordItem` | — | — | 弹窗错误；409 触发 `conflict` → 重新加载 |
| `POST /tasks/:id/execution-records/manual` | `ManualRecordModal` | `ExecutionRecordItem` | — | — | 弹窗错误 |
| `POST /feedback` / `PATCH /feedback/:id` | `FeedbackModal` | `Feedback` | — | — | 弹窗错误 |
| `POST /phases/:id/actions` | PhaseDetail 生命周期 | `PhaseDetail` | — | — | toast，不刷新 |
| `POST /phases/:id/acceptance` | `AcceptanceModal` | `{acceptance, phase}` | — | — | 弹窗错误 + 字段错误 |
| `DELETE /phases/:id` | PhaseDetail | `Phase` | — | — | toast，不跳转 |
| `GET /execution-records` | **当前未使用** | `ExecutionRecordItem[]` + `meta.pagination` | 计划用于 PhaseDetail 执行情况 | 有（`page/pageSize`，≤200） | 需新增局部错误/重试 |
| `GET /tasks` | **当前未使用**（PhaseDetail 补充） | `TaskListItem[]` + `meta.pagination` | `latestExecution` 等 | 有（≤200） | 需新增局部错误/重试 |
| `GET /tasks/:taskId/execution-records` | **当前未使用**（TaskDetail 分页备选） | `ExecutionRecordItem[]` + `meta.pagination` | 计划用于分页 | 有（≤200） | 需新增 |
| `GET /phases/:phaseId/acceptances` | **当前未使用**（已被 `getPhase` 包含） | `PhaseAcceptance[]` | 备选独立加载 | 无 | — |
| `GET /schedule` | **当前未使用** | `ScheduleResponse`（仅单日） | 不适合阶段执行情况（无法按阶段/跨日期） | 无 | — |

### 6.2 TaskDetail API 字段与数据量

`GET /tasks/:taskId` 实现要点：

- `getTaskRow(repos, taskId, true)`：允许读取已软删除任务；任务不存在→404（`task-service.ts:22–26,66`）。
- `goal = repos.goals.findById(task.goalId)`：**不过滤 `deletedAt`**；目标完全不存在→404；目标已软删除→正常返回 `goalDto`（含 `deletedAt`）（67–68,77）。
- `phase = task.phaseId ? repos.phases.findById(task.phaseId) ?? null : null`：**不过滤 `deletedAt`/`removedFromPlanAt`**；返回完整 `phaseDto`（69,78）。
- `allTasks = repos.tasks.findAll()`：为映射依赖标题/状态**加载全表任务**（72）；依赖/下游任务若已删除仍返回标题与状态；`dependents` 不返回 `removedFromPlanAt`（88–91）。
- `executionRecords = repos.executions.listByTask(taskId)`：未删除记录，`createdAt DESC`，**无 LIMIT**（73,92；`execution-repository.ts:134–141`）。
- `feedbacks = repos.feedbacks.listByTask(taskId)`：未删除反馈，`createdAt DESC`，**无 LIMIT**（74,93；`feedback-repository.ts:53–59`）。
- **类型不一致（A-01）**：`types.ts:131` 声明 `executionRecords: ExecutionRecordItem[]`，但 `getTask` 返回 `executionRecordDto`（`dto.ts:143–162`），不含 `taskTitle/goalTitle/goalId/phaseId/phaseName/phaseStatus/...`。`TaskDetailView` 未读取这些缺失字段；`ExecutionConfirmModal` 通过 `record.taskTitle ?? record?.task?.title ?? record?.taskSnapshot?.title` 与 `taskSnapshot.execution30/60/100` 兜底（`ExecutionConfirmModal.vue:39–48`），因此当前运行正常，但类型不安全。
- **数据缺口**：
  - 无 `goalAvailable/phaseAvailable`（但 `goal.deletedAt`、`phase.deletedAt` 已在响应中，可前端判断）。
  - 无“最近一次执行”单独字段（可由 `executionRecords` 推导，但排序口径需先明确）。
  - 无执行记录分页/筛选；无反馈分页。
  - 已软删除执行记录不在响应中（TaskDetail 无恢复入口）。

**性能影响**：每条记录包含完整 `taskSnapshot`（标题、描述、完成标准、30/60/100 标准）。记录数 N 时载荷随 N 线性增长；页面同时渲染全部记录与全部反馈。无缓存、无分页。对本地单用户应用当前可接受，但数百条历史会明显增加首屏时间与 DOM 规模（B4B-07/14）。

### 6.3 PhaseDetail API 字段与数据量

`GET /phases/:phaseId` 实现要点（`phase-service.ts:64–75`）：

- `getPhaseRow(repos, phaseId)`（默认 `includeDeleted=false`）：阶段不存在或已软删除→404（21–25）。
- `getGoalRow(repos, phase.goalId)`：目标不存在或已软删除→404（27–31）。**目标软删除后阶段详情整页不可访问**（B4B-03）。
- **不接收/不校验路由 `goalId`**：路由与 service 均只使用 `phaseId`（`routes.ts:241–243`）。
- `tasks = repos.tasks.findByPhaseId(phaseId)`：按 `createdAt ASC`，含已移出、已软删除、已取消任务；返回 `taskDto`（不含 `latestExecution`、`goalAvailable`、`phaseAvailable`）。
- `acceptances = listPhaseAcceptancesByPhase(phaseId)`：全部历史，`acceptedAt DESC, createdAt DESC`。
- `goal` 仅摘要 `{id,title,status}`，无 `deletedAt`。

**数据缺口**：无执行记录；无每任务最近执行；无验收记录分页；无验收 `planVersion` 版本号（只有 ID，可另查 `/plan-versions/:id`）。

### 6.4 多接口补充能力评估（不新增 API 的可行性）

原计划（`FRONTEND_IMPLEMENTATION_PLAN.md:426–456`）定义：

- `P`：`GET /phases/:phaseId`（主数据）
- `T`：`GET /tasks?phaseId=:phaseId&pageSize=200`（任务执行补充，含 `latestExecution`）
- `R`：`GET /execution-records?phaseId=:phaseId&pageSize=200&sortBy=recordDate&sortOrder=desc`（阶段记录补充）

逐项验证现有能力：

1. **如何获取当前 Phase 下执行记录？** `GET /execution-records?phaseId=:phaseId`；仓储 `listJoined` 过滤 `eq(tasks.phaseId, query.phaseId)`（`execution-repository.ts:61`），并默认排除记录自身 `deletedAt`（58）。**已支持**。
2. **如何判断记录确实属于当前 Phase？** 以返回记录的 `phaseId`（`mapJoined` 来自 `tasks.phaseId`，`execution-service.ts:103`）与当前 `phase.id` 匹配；注意是**任务当前所属阶段**，不是 `taskSnapshot.phaseId`。若任务被移出/改阶段，历史记录随当前任务归属变化。需要产品确认口径（§10 Q-05）。
3. **最近执行记录？** `sortBy=recordDate&sortOrder=desc&pageSize=N`（默认即 `recordDate desc`，`schemas:349–350`；SQL `coalesce(actualDate, plannedDate)` + `createdAt desc` 次序，`execution-repository.ts:99–117`）。**已支持**。
4. **筛选已确认 0% 受阻记录？** `result=0&status=CONFIRMED`（`executionQuerySchema` 支持 `result` 枚举 `'0'|'30'|'60'|'100'|'NOT_EXECUTED'` 与 `status` 枚举 `PENDING|CONFIRMED`，`schemas:340–341`；`packages/shared:20–23`）。**已支持**；注意 `result=0` 且 `status=PENDING` 不会同时出现（PENDING 的 result 为 null）。
5. **PENDING 记录是否需要单独展示？** API 支持 `status=PENDING` 查询与 `pagination.total`；页面可展示数量/最近若干条。需产品决定展示位置（建议在阶段执行情况区显示“待确认 N 条”并链接到 `/records?taskId=...` 或记录详情）。
6. **按日期排序？** 支持 `sortBy=recordDate|plannedDate|actualDate|createdAt|updatedAt` + `sortOrder`（`schemas:349–350`）。**已支持**。
7. **分页与数量统计？** `meta.pagination.total` 可取全量；`pageSize` 最大 200（`schemas:306–309`）。阶段记录超过 200 条时需分页或明确标注范围；建议首屏取最近 N 条（如 5/10）+ 0% 最近若干条，另用 `pageSize=1` 取 `total` 或直接用首屏 `pagination.total`（若只请求一页则 `total` 仍是全量计数，`execution-service.ts:210–222` 返回的 `pagination.total` 来自 `count()`，不受 pageSize 影响）。**已支持**。
8. **不同 Task 的执行记录如何展示所属关系？** `GET /execution-records` 返回 `ExecutionRecordItem`（`execution-service.ts:85–108`）：`taskTitle/taskStatus/taskPriority/goalId/goalTitle/phaseId/phaseName/phaseSequence`，可直接显示任务名并跳转任务详情。**已支持**。
9. **跳转 TaskDetail / RecordDetail？** 记录含 `id`、`taskId`，页面可直接构造 `/records/:id`、`/tasks/:taskId`。**已支持**。
10. **当前 API 是否足够？** 对“最近行动记录 + 0% 受阻记录 + PENDING 提示 + 每任务最近执行（通过 `T`）”**足够**，无需新增接口；边界为：`phaseId` 归属按当前任务、含已删除/已移出任务记录、200 条上限、`T` 需 `includeRemoved=true&includeDeleted=true` 才能覆盖阶段全部任务且仍有 200 上限。

**TaskDetail 执行历史分页评估**：

- 现有 `GET /tasks/:taskId/execution-records?page=&pageSize=&sortBy=recordDate&sortOrder=desc` 可用，返回 `ExecutionRecordItem` + `pagination`。
- 但 `GET /tasks/:taskId` 仍全量返回 `executionRecords`；若页面改用分页接口而详情接口不变，**网络载荷并未减少**，只减少 DOM 渲染量。若希望真正裁剪载荷，需要后端为 `getTask()` 增加只读选项（如 `includeRecords=false` 或 `recordsLimit`）或从详情响应中移除 `executionRecords`（破坏性变更，需单独授权）。
- 待确认记录数量：可用 `GET /tasks/:taskId/execution-records?status=PENDING&pageSize=1` 的 `pagination.total` 获取；批量确认入口仍跳 `/records?taskId=&batch=1`（RecordsView 自行加载）。若仅做前端分页/“加载更多”，则直接使用 `task.executionRecords` 内存分页即可，但载荷问题仍在。
- 排序：现有详情接口 `createdAt DESC`；分页接口默认 `recordDate DESC, createdAt DESC`。两者不一致，迁移时需统一口径（建议统一 `recordDate DESC`，与 RecordsView 默认一致）。

### 6.5 失败处理与请求并发

- `client.ts` 统一把网络异常映射为 `ApiError('NETWORK_ERROR', …)`，非 2xx/`success:false` 抛 `ApiError`（`client.ts:57–85`）；`errorMessage` 取 message。
- 两个详情页当前只有单请求，失败即整页 `ErrorBlock` + 重试；不存在多接口隔离问题。若 Phase 4B 增加 `T/R`，需按原计划实现：`P` 失败整页错误；`T`/`R` 失败各自局部提示与独立重试；主数据不因辅助失败消失；每次重试只刷新对应接口；用请求序号忽略过期响应。
- `client.ts` 的 `RequestOptions.signal` 已存在但详情页未使用；建议统一采用请求序号（与 `GoalDetailView`/`TasksView` 一致），必要时配合 `AbortController`。
- 刷新策略：当前每个操作成功后调用整页 `load()`。TaskDetail 的一次确认/反馈/运行时保存会重新拉取全部记录与反馈；PhaseDetail 的一次阶段操作/验收会重新拉取任务与全部验收历史。当前规模可接受，但历史增长后需评估局部刷新（B4B-13）。

### 6.6 数据缺口结论

| 缺口 | 是否阻塞 Phase 4B | 是否需要后端/API 修改 | 说明 |
|---|---|---|---|
| TaskDetail 执行历史分页（真正裁剪载荷） | 否（可用前端分页/加载更多缓解） | 若要裁剪载荷：**是**（只读参数或响应调整，需单独授权） | 现有分页接口只解决展示分页，不减少详情响应 |
| TaskDetail 父级可用性 | 否 | **否**（`goal.deletedAt`/`phase.deletedAt` 已在响应中） | 前端可直接判断降级 |
| PhaseDetail 执行情况 | 否（Phase 4B 目标要求） | **否**（`GET /execution-records?phaseId=` + `GET /tasks?phaseId=`） | 需处理归属口径、200 上限与失败隔离 |
| PhaseDetail 任务统计口径 | 否 | **否** | 前端按验收口径重算即可；是否同时展示历史任务由产品定 |
| 验收历史版本号 | 否 | **否**（可前端用 `planVersionId` 调 `/plan-versions/:id`，但会多请求） | 或接受截断 ID；若要批量显示版本号，可考虑 DTO 补充（需授权，不推荐本期） |
| 阶段软删除后的恢复入口 | 否 | **否**（API `POST /phases/:id/restore` 已存在） | 需产品决定放在哪里 |
| 执行模式/循环任务 | 否 | **是（业务模型缺失）** | 当前 `tasks` 表与 Working Plan Schema 均无执行模式字段，仅 `execution_records.recurrence_instance_key` 预留且恒为 null（`schema.ts:211,259`；`execution-service.ts:194,339`）。本阶段不得虚构展示 |

---

## 7. 两个页面之间的关系

### 7.1 页面入口

| 目标页 | 入口 | 证据 |
|---|---|---|
| TaskDetail `/tasks/:taskId` | TasksView 任务标题/“查看任务”；GoalDetail 层级树任务节点/概览任务链接；Overview 推荐/注意力任务链接；RecordDetail “打开所属任务”；TaskDetail 依赖/下游链接；PhaseDetail 任务标题/“查看任务”；E2E 多处 | `TasksView.vue`、`GoalDetailView.vue:487,546`、`OverviewAttentionList.vue:75`、`RecordDetailView.vue:164,249,258`、`TaskDetailView.vue:317,322`、`PhaseDetailView.vue:98–100,200,212` |
| PhaseDetail `/goals/:goalId/phases/:phaseId` | GoalDetail 层级树阶段名/概览阶段链接；Overview 待验收阶段“进入阶段”/目标阶段链接；TasksView 任务行阶段链接；RecordDetail 阶段链接；TaskDetail 头部/所属关系阶段链接 | `GoalDetailView.vue:472,514,528`、`OverviewAttentionList.vue:139`、`OverviewGoalList.vue:192`、`TasksView.vue` 行组件、`RecordDetailView.vue:182`、`TaskDetailView.vue:267,309` |
| GoalDetail `/goals/:goalId` | TaskDetail 目标链接/返回；PhaseDetail 返回目标/删除后跳转；RecordDetail 目标链接；TaskDetail Working Plan 链接同目标 | 多处 |
| Working Plan `/goals/:goalId/plan` | TaskDetail “在 Working Plan 中修改定义”；PhaseDetail “在 Working Plan 中编辑/打开”；PhaseDetail 重新打开带 `?reopen=` | `TaskDetailView.vue:273`、`PhaseDetailView.vue:95,194,216,248` |
| RecordDetail `/records/:recordId` | TaskDetail 执行历史标题/“查看详情”；PhaseDetail 若新增执行情况应跳转 | `TaskDetailView.vue:340,354` |
| Records 批量确认 `/records?taskId=&batch=1` | TaskDetail PENDING 通知条 | `TaskDetailView.vue:334` |

### 7.2 关联关系与跳转矩阵

```text
Goal ──(GET /tasks/:id → goal 完整对象；GET /phases/:id → goal 摘要)── Phase
 │                                                                     │
 │ (goalId)                                                            │ (goalId)
 ▼                                                                     ▼
TaskDetail ──(task.phaseId → phase 完整对象)──────────────────────── PhaseDetail
 │  │                                                                  │
 │  └─ executionRecords (taskId) ──► RecordDetail (/records/:id)        ├─ tasks (phaseId)
 ├─ feedbacks (taskId，可含 executionRecordId)                          └─ acceptances (phaseId)
 ├─ dependencies / dependents (taskId)
 └─ goal / phase links
```

| 关联 | 数据来源 | 跳转 | 风险 |
|---|---|---|---|
| Task → Goal | `task.goal`（完整 `Goal`，含 `deletedAt`） | `/goals/${task.goalId}` | 目标软删除→目标详情 404（B4B-03） |
| Task → Phase | `task.phase`（完整 `Phase`，含 `deletedAt`/`removedFromPlanAt`） | `/goals/${task.goalId}/phases/${task.phase.id}` | 阶段软删除→阶段详情 404；目标软删除→阶段详情 404（B4B-03） |
| Task → Working Plan | `task.goalId` | `/goals/${task.goalId}/plan` | 目标软删除→Working Plan 404（`plan-service.ts:469–472`） |
| Task → Record | `executionRecords[].id` | `/records/${record.id}` | 记录本身非删除；安全 |
| Task → Batch | `task.id` | `/records?taskId=…&batch=1` | `RecordsView` 支持；安全 |
| Task → Dependency/Dependent | `dependencies[]/dependents[]` | `/tasks/${id}` | 目标/阶段软删除不影响任务详情加载；安全；依赖任务可能已软删除但 TaskDetail 允许读取 |
| Phase → Goal | `phase.goal`（摘要，无 deletedAt） | 返回链接/删除跳转使用 **route.goalId** | 路由 goalId 错误时跳错目标（B4B-02）；目标软删除时阶段页 404 |
| Phase → Task | `phase.tasks[]` | `/tasks/${task.id}` | 已删除/已移出任务仍可打开；安全 |
| Phase → Working Plan | route goalId | `/goals/${routeGoalId}/plan` | 路由 goalId 错误时跳错目标（B4B-02） |
| Phase → Reopen | route goalId + `phaseId` | `/goals/${routeGoalId}/plan?reopen=${phaseId}` | 路由 goalId 错误时可能进入错误目标的计划页；`PlanEditorView` 只读取 `reopen` 值，若该目标下无此阶段则不会出现可勾选项 |
| Phase → Acceptance | `phase.id` | `POST /phases/:id/acceptance` | 后端按 phaseId；安全 |
| Feedback → Record | `Feedback.executionRecordId` | 当前 TaskDetail 未展示该关联 | 信息缺失（非坏链） |
| Record → Task/Phase/Goal | `ExecutionRecordItem` 联表字段 | RecordDetail 已有链接 | 任务/阶段/目标软删除时同样存在 404 风险（Phase 5 范围，不在本阶段修改） |

### 7.3 无阶段任务与软删除场景

- **无阶段任务**：TaskDetail 头部显示“无阶段任务”（268），所属关系显示“无阶段”（309），不渲染阶段链接；生命周期提示条因 `v-if="task.phase"` 不显示目标门禁说明（400）。无阶段目标下的任务完成会触发 `refreshGoalReadyForAcceptance`（`task-service.ts:184–185`）。
- **目标软删除**：TaskDetail 仍可加载（`getTask` 不检查 `goal.deletedAt`），但头部目标链接、阶段链接（若阶段属于该目标）、Working Plan 链接均指向会 404 的页面；页面自身没有“目标已软删除”的提示或降级文案（仅 `goalDto.deletedAt` 在数据里）。PhaseDetail 整页 404。
- **阶段软删除**：TaskDetail 仍显示阶段链接与阶段状态徽标，点击后 PhaseDetail 404；TaskDetail 没有“阶段已删除”标记（`phase.deletedAt` 未使用）。PhaseDetail 自身无法打开已删除阶段；无恢复入口。
- **阶段已移出计划**：TaskDetail 阶段链接可打开 PhaseDetail（`getPhase` 不拒绝移出阶段），PhaseDetail 显示“已移出当前计划”但仍显示生命周期/验收/重新打开操作，点击会被后端拒绝（B4B-15）。Task 若因阶段移出而无法执行，`assertExecutionEligible` 会拒绝（`task-service.ts:137–139`），TaskDetail 仅显示通用门禁说明。
- **任务已取消/已完成**：TaskDetail 可打开；生命周期按钮按状态隐藏；安排按钮仍可点击但后端拒绝（B4B-15）；运行时属性、手动补录、反馈仍可用（符合后端）。

---

## 8. 业务规则核对

| 规则 | 现状 | 证据 | 结论 |
|---|---|---|---|
| Task 正式定义只能通过 Working Plan 修改 | TaskDetail 只提供跳转链接，无编辑表单 | `TaskDetailView.vue:273,286` | 符合 |
| 当前优先级/预计耗时属于日常运行属性 | `PATCH /tasks/:id/runtime` 只改两字段，不改版本 | `task-service.ts:97–107`；页面 403–424 | 符合 |
| Task 生命周期与 Execution Record 状态相互独立 | 确认记录不改 Task；COMPLETE 只由用户动作触发 | `execution-service.ts:238–260`；`task-service.ts:178–186` | 符合 |
| Task COMPLETED 必须基于整体完成标准 | 确认框列出 `completionCriteria` 并说明 | `TaskDetailView.vue:158–171` | 符合 |
| 单次执行 100% 不代表 Task 完成 | 页面定义卡说明（300）；确认弹窗提示；确认接口不改 Task | `TaskDetailView.vue:300`；`ExecutionConfirmModal.vue:186–189` | 符合 |
| 已取消 / 已移出 / 已软删除是不同概念 | 分别由 `status`、`removedFromPlanAt`、`deletedAt` 表达；页面分别有徽标/提示 | `types.ts:97–116`；`TaskDetailView.vue:260–261,279–280` | 符合（取消缺少独立说明条，见 §4.2） |
| 软删除仅设置 `deletedAt` | 后端 `softDelete` 只更新 `deletedAt/updatedAt` | `task-service.ts:204–212`；`phase-service.ts:167–175` | 符合 |
| 从计划移出仅表示不再属于当前正式计划 | Working Plan 提交只设置 `removedFromPlanAt`，保留状态与事实 | `plan-service.ts:753–754,792–793`；`01-goals-plans.test.ts:339` | 符合 |
| 恢复软删除不自动重新加入正式计划 | 后端 restore 只清 `deletedAt`；页面文案说明 | `task-service.ts:214–221`；`TaskDetailView.vue:208` | 符合 |
| Task ID 不因页面操作改变 | 所有页面操作按原 ID 调用；无重建 ID 入口 | 全文件 | 符合 |
| Execution Record 状态 PENDING / CONFIRMED / DELETED | **实际模型：`status ∈ {PENDING, CONFIRMED}`，DELETED 由 `deletedAt` 表达，不是状态枚举值**；`listByTask` 默认排除已删除记录 | `packages/shared:20–21`；`schema.ts` 约束；`execution-repository.ts:138` | 与指令表述有模型差异，需在实施规范中统一用词（软删除记录） |
| PENDING 表示等待用户确认 | 只有 PENDING 显示“填写结果”；后端只允许 PENDING→CONFIRMED | `TaskDetailView.vue:353`；`execution-service.ts:244–247` | 符合 |
| CONFIRMED + 30/60/100/0/NOT_EXECUTED 语义 | 标签与校验正确；0% 必填 blocker；NOT_EXECUTED 不允许 actualDate | `execution-service.ts:37–66`；`format.ts:26–36` | 符合 |
| 0% 不等于未执行 | 结果标签区分“0% · 尝试但无有效成果”与“未执行”；0% 显示 Blocker | `packages/shared:129–135`；`TaskDetailView.vue:350` | 符合 |
| 100% 不等于 Task 完成 | 同上 | 同上 | 符合 |
| 执行事实必须保留、历史快照保留 | 无修改已确认记录接口；软删除仅 `deletedAt`；快照创建时写入且不可更新 | `execution-service.ts:238–260,348–367`；`02-executions.test.ts:331` | 符合 |
| Phase 是独立实体，有独立预期成果与验收标准 | 页面独立展示 `expectedResult`、`acceptanceCriteria`、`requiredEvidence` | `PhaseDetailView.vue:146–186` | 符合 |
| Task 全部完成只代表可能达到验收条件，不代表阶段通过 | 文案明确说明（168）；阶段状态只由独立验收 PASS 变 ACCEPTED | `PhaseDetailView.vue:168`；`acceptance-service.ts:93–97` | 符合 |
| PASS/FAIL 必须通过独立验收产生 | 仅 `POST /phases/:id/acceptance` 写验收；无普通状态按钮可置 ACCEPTED | `routes.ts:252–255`；`PhaseDetailView.vue:130` | 符合 |
| FAIL 必须保留失败原因 | 后端强制 FAIL 非空 reason；验收历史展示 reason | `acceptance-service.ts:37–41,86–89`；`PhaseDetailView.vue:235` | 符合 |
| 已验收阶段重新打开必须经正式计划变更 | 无普通接口；页面只跳转 Working Plan 并带 `reopen` | `PhaseDetailView.vue:94–96,245–249`；`plan-service.ts:598–606` | 符合 |
| 历史验收记录不能删除 | 仓储只有插入与查询，无更新/删除 | `acceptance-repository.ts` | 符合 |
| 暂停/恢复 Phase 不批量修改 Task | 后端只更新 Phase | `phase-service.ts:120–161` | 符合 |
| 阶段统计不得当作验收进度 | 页面未把统计命名为验收进度，但未标注“非验收进度”；统计口径本身有误（见 B4B-04） | `PhaseDetailView.vue:155` | 口径需修正并加说明 |
| 不自动推导 Goal/Phase 完成度 | 两页均无自动完成度/验收推导；PhaseDetail 的 `completedCount/currentTaskCount` 是任务完成统计，不是阶段完成度，但展示为“任务完成” | `PhaseDetailView.vue:48–49,155` | 基本符合（需修正口径与文案） |
| 不把执行次数/100% 转成阶段验收进度 | 页面无此类展示 | 全文件 | 符合 |
| 不引入新 Execution Card 实体 | 无 | 全文件 | 符合 |
| 不展示执行模式（无真实字段） | 两页均未展示执行模式；Schema/DB 无字段 | §6.6；`schema.ts`；`packages/schemas:210–222` | 符合 |

**结论**：页面现有行为总体遵守业务规则，未发现绕过 Working Plan、覆盖历史事实、自动完成/自动验收、批量修改任务状态等违规实现。需要修正的是：PhaseDetail 展示统计口径、按钮可用性偏差、父级软删除降级，以及“DELETED 记录”用词与模型差异。

---

## 9. 风险清单

> 等级定义：P0 严重业务错误或数据风险；P1 阻断核心使用的问题；P2 重要体验或稳定性问题；P3 一般优化建议。
> 说明：本清单区分“已确认问题”“潜在风险（静态分析）”“需产品决策”。

### B4B-01 请求竞态

- **发现**：已确认问题。两个详情页均无请求序号/AbortController；路由切换期间继续展示旧对象；旧响应晚到会覆盖新路由数据。
- **证据文件/位置**：`TaskDetailView.vue:79–96`（`load` 无序号）、`244`（`watch(taskId)`）；`PhaseDetailView.vue:52–63`、`102–105`；模板 `TaskDetailView.vue:252–254`、`PhaseDetailView.vue:113–115`；`client.ts:59` 支持 `signal` 但未使用。
- **已有测试**：无。`tests/e2e/tasks.spec.ts:664` 仅覆盖 TasksView 竞态；`GoalDetailView.vue:87,140–153` 已用 `latestRequestId`，详情页未对齐。
- **影响范围**：快速切换任务/阶段时页面显示错误对象内容；弹窗状态可能跨对象残留；操作成功回调触发额外 `load()` 加剧并发。
- **严重等级**：P1。
- **推荐处理**：引入 `latestRequestId`（或 AbortController）+ 路由切换时清空/标记旧对象与关闭弹窗；`finally` 仅由最新请求置 `loading=false`；补充 E2E 延迟响应用例。
- **是否需要产品决策**：否（纯稳定性修复）；但“切换时是否清空旧内容显示骨架”属交互细节，可在实施规范中默认采用清空+加载态。

### B4B-02 路由参数不一致

- **发现**：已确认问题。PhaseDetail 不校验 `route.params.goalId` 与 `phase.goalId`；API 仅按 `phaseId` 查询；返回、Working Plan、重新打开、软删除后跳转均使用 `route.goalId`。
- **证据文件/位置**：`PhaseDetailView.vue:38–39,86,95,111,194,216`；`routes.ts:241–243`；`phase-service.ts:64–75`。
- **已有测试**：无。
- **影响范围**：错误 URL 下页面展示真实阶段但所有导航指向错误目标；软删除后跳转到错误目标；重新打开带错误 goalId。
- **严重等级**：P2。
- **推荐处理**：加载成功后校验 `phase.goalId !== routeGoalId` 时 `router.replace(routes.phaseDetail(phase.goalId, phase.id))`，或统一使用 `phase.goalId` 构造链接并保留 URL 校验；测试覆盖错误 goalId。
- **是否需要产品决策**：否（推荐重定向到正确 URL）；若产品希望直接显示错误则需说明。

### B4B-03 父级软删除

- **发现**：已确认问题（API 行为 + 页面无条件链接）。目标软删除后 TaskDetail 仍可打开但目标/阶段/Working Plan 链接 404；阶段软删除后 TaskDetail 阶段链接 404；目标软删除后 PhaseDetail 整页 404。
- **证据文件/位置**：`task-service.ts:66–69,77–78`（不检查 `goal.deletedAt`/`phase.deletedAt`）；`TaskDetailView.vue:266–267,273,308–309`；`plan-service.ts:121–124`、`plan-service.ts:469–472`；`phase-service.ts:21–31,64–75`。
- **已有测试**：`01-goals-plans.test.ts:493` 覆盖任务列表父级可用性；`tasks.spec.ts:486` 覆盖列表降级；详情页无。
- **影响范围**：死链与错误页；用户无法从 TaskDetail 得知父级已删除；PhaseDetail 无法访问已删除目标下的阶段。
- **严重等级**：P1（TaskDetail 死链）；PhaseDetail 整页 404 属预期限制但缺提示（P2）。
- **推荐处理**：TaskDetail 用响应中已有的 `task.goal.deletedAt`、`task.phase?.deletedAt` 判断，已删除时渲染不可点击文本 + “已软删除”徽标，并隐藏/降级 Working Plan 链接（目标已删除时）；PhaseDetail 对 404 文案区分“阶段或所属目标已不存在/已软删除”，保留返回目标列表入口。若产品要求可访问已删除阶段详情，需后端支持（单独授权）。
- **是否需要产品决策**：部分需要（已删除阶段是否需要可访问/恢复入口，见 §10 Q-08）。

### B4B-04 任务统计不一致

- **发现**：已确认问题。前端分子/分母口径不同，且与后端列表 `taskSummary`、验收前置条件不一致；可能分子大于分母。
- **证据文件/位置**：`PhaseDetailView.vue:48–49,155`；`phase-service.ts:49–58`；`acceptance-service.ts:62–70`；`workflow.ts:11–15,78–81`。
- **已有测试**：无前端测试；`03-workflow.test.ts:95` 覆盖验收条件（不含已删除/移出混合场景）。
- **影响范围**：阶段详情统计误导；“任务全部完成”与页面数字矛盾；用户可能误以为阶段已具备验收条件或相反。
- **严重等级**：P1。
- **推荐处理**：前端按验收口径统一计算（`!removedFromPlanAt && !deletedAt && status !== 'CANCELLED'` 同时作为分母与分子范围）；文案改为“当前有效任务完成 X / Y（不包含已移出、已删除、已取消）”，并明确“不代表阶段验收进度”；如需展示历史任务总数，单独列出不参与分子分母。
- **是否需要产品决策**：是（展示口径：仅当前有效任务 vs 同时展示历史任务统计，见 §10 Q-06）。

### B4B-05 删除任务统计

- **发现**：已确认问题。`findByPhaseId` 不过滤 `deletedAt`，页面分母包含已软删除任务；已完成已删除任务还计入分子。
- **证据文件/位置**：`task-repository.ts:29–31`；`phase-service.ts:66,72`；`PhaseDetailView.vue:48–49`。
- **已有测试**：无。
- **影响范围**：软删除任务持续影响阶段展示统计，即使已从当前计划逻辑中排除。
- **严重等级**：P1（与 B4B-04 同源）。
- **推荐处理**：同 B4B-04；页面统计排除 `deletedAt`；任务列表可保留已删除任务条目（用于历史追溯）但标注不计入当前统计。
- **是否需要产品决策**：是（是否在任务列表中保留已删除任务，见 §10 Q-06）。

### B4B-06 移出任务统计

- **发现**：已确认问题。已移出计划的已完成任务仍计入前端分子，但不计入分母。
- **证据文件/位置**：`PhaseDetailView.vue:48`（未过滤 `removedFromPlanAt`）对比 `49`；`plan-service.ts:753–754,792–793`（移出不改状态）。
- **已有测试**：`01-goals-plans.test.ts:339` 覆盖移出保留状态；无页面统计测试。
- **影响范围**：分子可大于分母；阶段统计与验收范围不一致。
- **严重等级**：P1（与 B4B-04 同源）。
- **推荐处理**：同 B4B-04。
- **是否需要产品决策**：是（同 Q-06）。

### B4B-07 执行记录全量加载

- **发现**：已确认问题（性能/扩展性）。`getTask()` 一次性返回全部未删除执行记录（含快照），无分页；页面全部渲染。
- **证据文件/位置**：`task-service.ts:73,92`；`execution-repository.ts:134–141`；`TaskDetailView.vue:336–357`；分页接口 `routes.ts:318–322`、`schemas:335–351`。
- **已有测试**：`02-executions.test.ts:377` 覆盖查询分页语义；无详情长历史测试。
- **影响范围**：数百条记录时接口载荷、解析、渲染线性增长；TaskDetail 操作后整页刷新重复传输。
- **严重等级**：P2（当前本地单用户可接受，但属明确扩展性风险）。
- **推荐处理**：短期：TaskDetail 使用前端分页/“加载更多”或折叠（不新增 API，但载荷仍在）；中期：申请后端只读参数裁剪 `getTask` 的记录（需单独授权）。实施规范中应明确“是否允许新增只读参数”。
- **是否需要产品决策**：是（是否授权后端只读参数，见 §10 Q-03）。

### B4B-08 执行记录日期口径

- **发现**：已确认问题。详情接口按 `createdAt DESC`，页面主展示为 `recordDate`；列表接口默认按 `recordDate DESC`。
- **证据文件/位置**：`execution-repository.ts:134–141` vs `99–117`；`schemas:349–350`；`TaskDetailView.vue:340–347`；`dto.ts:150`（`recordDate = actualDate ?? plannedDate`）。
- **已有测试**：`02-executions.test.ts:377` 覆盖查询接口排序；详情接口无。
- **影响范围**：补录的历史记录按录入时间排在前面，与用户按日期阅读的预期不一致；“最近一次执行”若直接取 `executionRecords[0]` 会取到最近录入而非最近发生。
- **严重等级**：P2。
- **推荐处理**：明确统一口径：建议按 `recordDate DESC, createdAt DESC` 展示（与 RecordsView 默认一致）；若产品希望“最近录入优先”，需在文案标注。TaskDetail 若增加最近执行摘要，需用统一口径并区分 PENDING（plannedDate）与已确认（actualDate）。
- **是否需要产品决策**：是（日期口径选择，见 §10 Q-03/Q-04 关联项）。

### B4B-09 阶段执行信息缺失

- **发现**：已确认缺口。PhaseDetail 无任何执行情况区域，无最近行动、0% 受阻、PENDING 提示、每任务最近执行。
- **证据文件/位置**：`PhaseDetailView.vue:188–218`（仅任务生命周期）；`types.ts:91–95`；API 能力见 §6.4。
- **已有测试**：无。
- **影响范围**：无法从阶段页判断执行进展与受阻情况；Phase 4B 核心目标之一未实现。
- **严重等级**：P1（需求缺口）。
- **推荐处理**：按原计划 `P/T/R` 方案实现，复用现有 API；独立失败隔离与重试；明确 200 条上限与归属口径；不得把执行次数/0% 数量换算成验收进度。
- **是否需要产品决策**：是（展示范围、排序口径、PENDING 是否单独展示、200 条上限处理，见 §10 Q-04/Q-05）。

### B4B-10 任务与阶段状态混淆

- **发现**：未发现将任务完成直接展示为阶段通过的实现；但“任务完成 X / Y”与阶段状态并列展示时缺少“非验收进度”说明，且统计口径有误（B4B-04），可能被误读。
- **证据文件/位置**：`PhaseDetailView.vue:155`（“任务完成”）对比 `154`（生命周期）与 `168`（验收说明）；`acceptance-service.ts` 独立验收。
- **已有测试**：`03-workflow.test.ts:95` 覆盖“任务完成→待验收→独立验收”。
- **影响范围**：认知误导，非数据错误。
- **严重等级**：P2（体验/信息架构）。
- **推荐处理**：统计卡片标题改为“阶段内任务完成情况（非验收进度）”；将阶段生命周期、任务完成统计、验收结论三者视觉上明确分区；保留“任务全部完成不会自动通过”说明。
- **是否需要产品决策**：是（文案与信息层级，属产品决策范围）。

### B4B-11 验收历史

- **发现**：历史完整性合规（只增不删、按时间倒序）。潜在问题：版本仅显示截断 ID；无分页/折叠；`reason` 标签不区分 PASS/FAIL；大量重新打开循环时列表增长。
- **证据文件/位置**：`PhaseDetailView.vue:229–241`；`acceptance-repository.ts:12–19`；`dto.ts:164–175`。
- **已有测试**：`03-workflow.test.ts:158,241` 覆盖历史保留与重新打开。
- **影响范围**：追溯体验；版本定位困难。
- **严重等级**：P3。
- **推荐处理**：可显示“验收说明/未通过原因”标签；版本可显示 `planVersionId` 短 ID 并可选跳转版本详情（会新增请求，需评估）；历史很多时可折叠。不得删除/覆盖历史。
- **是否需要产品决策**：是（是否增加版本跳转/分页，见 §10 Q-09）。

### B4B-12 多接口错误隔离

- **发现**：当前两页均为单接口，无隔离问题；若 Phase 4B 按原计划增加 `T/R`，必须实现主数据与辅助数据失败隔离。当前主数据失败仅显示通用 `ErrorBlock`（无区分 404 类型）。
- **证据文件/位置**：`TaskDetailView.vue:252`；`PhaseDetailView.vue:113`；`FRONTEND_IMPLEMENTATION_PLAN.md:434–444`。
- **已有测试**：`overview.spec.ts:265` 有 Overview 部分失败重试范式，可参考；详情页无。
- **影响范围**：若实现不当，辅助接口失败会拖垮整个阶段页或显示假数据。
- **严重等级**：P2（实施时风险）。
- **推荐处理**：按原计划硬性规则实现：`P` 失败整页错误；`T/R` 各自局部错误+独立重试；不互相回退编造；请求序号隔离；E2E 覆盖 `T` 失败、`R` 失败、双失败与独立重试。
- **是否需要产品决策**：否（原计划已定义规则，按规范执行）。

### B4B-13 频繁刷新

- **发现**：已确认（当前实现）。每次操作成功后整页 `load()`；TaskDetail 会重复拉取全部记录/反馈；PhaseDetail 重复拉取任务/验收。
- **证据文件/位置**：`TaskDetailView.vue:107,134,150,168,183,198,209,459–477`；`PhaseDetailView.vue:71,263`。
- **已有测试**：无。
- **影响范围**：当前规模可接受；长历史/多接口后会产生冗余请求与闪烁（当前 `loading && !task` 避免闪烁但旧数据保留）。
- **严重等级**：P2（扩展性）。
- **推荐处理**：保留主数据刷新；若引入 `T/R`，仅在相关数据受影响时刷新对应接口（如确认记录后刷新 `R` 与 `T`，阶段操作刷新 `P` 与 `T/R`）；避免重复触发（如 `@confirmed` 与 `@conflict` 同时触发不可能同时发生，当前逻辑安全）。
- **是否需要产品决策**：否（技术实现）。

### B4B-14 长历史性能

- **发现**：已确认结构风险 + 静态样式风险。TaskDetail 无分页/虚拟滚动；PhaseDetail 无分页；多个长文本容器无 `overflow-wrap`。
- **证据文件/位置**：`TaskDetailView.vue:336–380,547–606,656–677`；`PhaseDetailView.vue:196–214,392–402`；`main.css` 工具类。
- **已有测试**：`tasks.spec.ts:743` 覆盖任务中心长文本与五视口；详情页无。
- **影响范围**：长描述、长标准、长 URL、大量记录/反馈/任务/验收时页面高度与横向溢出风险。
- **严重等级**：P2（性能/布局）。
- **推荐处理**：分页或“加载更多”；关键文本容器补 `overflow-wrap: anywhere`/`min-width: 0`；阶段任务完成标准改用截断/折叠；补充五视口 E2E 溢出检查。
- **是否需要产品决策**：分页形态属产品决策（Q-03）；溢出修复属技术。

### B4B-15 操作权限与状态

- **发现**：已确认偏差：
  1. TaskDetail 安排按钮对 `COMPLETED`/`CANCELLED` 仍启用（`canAct` 只看 deleted/removed），后端拒绝；
  2. TaskDetail 生命周期按钮未反映 Goal/Phase/依赖门禁，且无阶段任务缺少门禁说明；
  3. PhaseDetail 对 `removedFromPlanAt` 阶段仍显示生命周期/验收/重新打开按钮，后端拒绝；
  4. PhaseDetail 软删除按钮在移出阶段仍可用（后端允许，行为一致，但确认文案未提移出）。
- **证据文件/位置**：`TaskDetailView.vue:66–77,400,444`；`execution-service.ts:116–121`；`task-service.ts:126–145,163`；`PhaseDetailView.vue:128–133`；`phase-service.ts:96,55`。
- **已有测试**：服务端状态机测试（`02-executions.test.ts:99`、`03-workflow.test.ts:269`）；前端无。
- **影响范围**：用户可点击但被拒绝，产生无意义错误提示；极端情况误以为可操作。
- **严重等级**：P2。
- **推荐处理**：前端条件对齐后端：安排按钮额外排除 `COMPLETED`/`CANCELLED`；PhaseDetail 对 `removedFromPlanAt` 禁用/隐藏生命周期与验收/重新打开操作并说明原因；TaskDetail 门禁说明对所有任务展示（无阶段时说明目标门禁与依赖）。不改变后端规则。
- **是否需要产品决策**：否（保持现有业务规则）。

### B4B-16 历史事实保护

- **发现**：已确认合规。无编辑/删除已确认记录、无删除验收历史、无覆盖快照路径；页面只提供查看、确认 PENDING、补录新记录、编辑独立反馈。
- **证据文件/位置**：`execution-service.ts:238–260,348–367`；`acceptance-service.ts:82–115`；`acceptance-repository.ts`；`TaskDetailView.vue:327–380`；`PhaseDetailView.vue:222–243`。
- **已有测试**：`02-executions.test.ts:331`（事实与快照不可覆盖）、`03-workflow.test.ts:158`（重新打开保留历史）。
- **影响范围**：无当前缺陷；重构时需防止误加编辑/删除入口。
- **严重等级**：P3（信息性）。
- **推荐处理**：Phase 4B 不新增任何已确认记录编辑/删除、验收记录删除/覆盖入口；反馈编辑保持独立。
- **是否需要产品决策**：否。

### B4B-17 上下文导航冲突

- **发现**：已确认文档冲突。Phase 1/3 决策：仅 GoalDetail 接入 `ContextBreadcrumb`，TaskDetail/PhaseDetail 留 Phase 5；原始 Phase 4 计划：两页顶部增加 `ContextBreadcrumb`。当前 `ContextBreadcrumb` 仅 `GoalDetailView.vue:29,285` 使用；`RelatedObjectLinks` 无生产调用。
- **证据文件/位置**：`GoalDetailView.vue:29,285`；`RelatedObjectLinks.vue`（全文件）；`grep` 仅命中 spec；`PHASE_3_IMPLEMENTATION_REPORT.md:91`；`PHASE_4_PRE_IMPLEMENTATION_AUDIT.md:120`；`FRONTEND_IMPLEMENTATION_PLAN.md:420,427`。
- **已有测试**：`ContextBreadcrumb.spec.ts`、`RelatedObjectLinks.spec.ts` 均存在；E2E 仅验证 GoalDetail 面包屑（`app.spec.ts:153`）。
- **影响范围**：范围与验收口径；若直接接入会与“Phase 5 再统一”的决策冲突；TaskDetail 已有多处目标/阶段链接，再加面包屑会造成重复。
- **严重等级**：P2（范围/一致性）。
- **推荐处理**：见 §10 Q-01/Q-02。推荐：TaskDetail 本阶段不新增面包屑（已有头部上下文链接 + 所属关系卡，先做降级与去重）；PhaseDetail 是否增加由产品在方案 A/B/C 中选择；`RelatedObjectLinks` 本阶段不强制使用，留 Phase 5 统一记录详情时评估。
- **是否需要产品决策**：**是**。

### B4B-18 共享组件复用

- **发现**：已确认可复用与不可复用边界：
  - 可直接复用：`StatusBadge`、`ConfirmDialog`、`ErrorBlock`、`LoadingBlock`、`EmptyState`、`BaseModal`、`AcceptanceModal`、`ExecutionConfirmModal`、`ManualRecordModal`、`FeedbackModal`、`ContextBreadcrumb`（若批准）、`RelatedObjectLinks`（若批准）。
  - 不适合直接复用：`GoalHierarchyTree` / `TaskTreeNode` / `PhaseTreeNode` 绑定 `GoalOverview` 语义（当前正式计划、无最近执行、无执行情况、无恢复操作），PhaseDetail 任务列表需求不同；强行复用会扩大改动面并影响 Phase 3 已验收成果。
  - 现有 `routes.ts` helper 未被两个详情页使用（硬编码路径），可低风险迁移。
  - 执行记录条目在 TaskDetail 与未来 PhaseDetail 执行情况中结构相似，可考虑抽取**局部子组件**（如 `modules/tasks/components/ExecutionRecordRow.vue` 或共享组件）；是否放到 `shared/` 需在实施规范中明确，避免与 Phase 5 记录条目抽取冲突。
- **证据文件/位置**：`GoalHierarchyTree.vue:9–14`；`TaskTreeNode.vue:8–24`；`TaskDetailView.vue:24–28,266–273,340`；`PhaseDetailView.vue:111,194,200`；`routes.ts`。
- **已有测试**：共享组件均有单测；`GoalHierarchyTree.spec.ts` 覆盖 Phase 3 行为，修改需回归。
- **影响范围**：组件职责与回归风险。
- **严重等级**：P2（范围/复用）。
- **推荐处理**：Phase 4B 优先复用现有共享组件，不修改 Phase 3 层级组件；新增子组件限定在 `modules/tasks` / `modules/phases` 下，除非产品明确批准共享层变更；详情页路径统一改用 `routes` helper。
- **是否需要产品决策**：部分需要（是否允许新增共享组件/是否允许触碰 `shared/`，见 §10 Q-10）。

### 附加发现（非 B4B 编号）

- **A-01 类型契约不一致**：`TaskDetail.executionRecords` 声明为 `ExecutionRecordItem[]`（`types.ts:131`），服务端 `getTask()` 返回 `executionRecordDto` 基础字段（`task-service.ts:92`、`dto.ts:143–162`）；当前靠 `ExecutionConfirmModal` 的 `taskSnapshot` 兜底。建议在实施时同步修正类型（改为 `ExecutionRecord[]` 或让服务端返回联表字段；前者不改后端，推荐）并在测试中验证确认弹窗标题/标准取值。严重等级 P2（类型安全，潜在运行风险）。
- **A-02 已软删除阶段无恢复入口**：API `POST /phases/:phaseId/restore` 存在（`routes.ts:262–264`、`phase-service.ts:177–184`），但前端没有任何调用；`PhaseDetailView` 软删除成功文案称“可在正式计划或已删除视图中处理后续”（84），实际无该入口。严重等级 P2（功能缺口/文案不实）。需产品决策（§10 Q-08）。
- **A-03 反馈与执行记录关联不可见**：`Feedback.executionRecordId` 存在且在 TaskDetail 数据中返回，但页面不展示；从记录详情创建的反馈在任务页无法看出对应记录。严重等级 P3（信息架构）。
- **A-04 `TaskDetail` 反馈无删除/恢复入口**：与 `RecordDetailView` 能力不一致；是否补齐由产品决定（P3）。
- **A-05 阶段任务列表重复展示完成标准**：描述为空时摘要与 `meta-line` 都展示 `completionCriteria`（`PhaseDetailView.vue:205,209`），存在重复与高度膨胀（P3）。
- **A-06 软删除执行记录在 TaskDetail 不可见**：`listByTask` 过滤 `deletedAt`，页面无“已删除记录”入口，用户只能去 RecordsView/RecordDetail 查看与恢复；是否在 TaskDetail 提供入口需产品决定（P3）。
- **A-07 详情页未使用 `routes` helper**：`TaskDetailView`/`PhaseDetailView` 硬编码路径且未对 ID 做 `encodeURIComponent`（`routes.ts:5–7` 提供）；当前 ID 为内部生成值风险低，但一致性不足（P3）。

---

## 10. 文档冲突和待决策事项

### Q-01：TaskDetail / PhaseDetail 是否接入 `ContextBreadcrumb`？

- **冲突**：Phase 1/3 决策（`PHASE_3_IMPLEMENTATION_REPORT.md:91`、`PHASE_4_PRE_IMPLEMENTATION_AUDIT.md:120`）记录 `ContextBreadcrumb` 仅 GoalDetail，TaskDetail/PhaseDetail/RecordDetail 留 Phase 5；`FRONTEND_IMPLEMENTATION_PLAN.md:420,427` 的原始 Phase 4 要求两页顶部增加面包屑。
- **方案**：
  - **A（推荐用于 TaskDetail）**：本阶段不增加面包屑，只优化现有上下文链接（目标/阶段链接降级、去重、阶段缺失时不渲染阶段链接），面包屑留 Phase 5 统一处理。
    - 优点：遵守 Phase 3 决策；TaskDetail 已有头部链接与所属关系卡，避免三重重复；改动小。
    - 缺点：与原始 Phase 4 文档不一致，需要产品确认以最新决策为准。
  - **B**：两页都接入 `ContextBreadcrumb`，`RelatedObjectLinks` 仍留 Phase 5。
    - 优点：符合原始 Phase 4 计划；跨详情页面包屑一致。
    - 缺点：与 Phase 3 决策冲突；TaskDetail 需同步移除/弱化现有重复链接；需新增 E2E 断言；PhaseDetail 需处理 goal 名称链接与返回链接共存。
  - **C**：两页都接入 `ContextBreadcrumb` 且同时使用 `RelatedObjectLinks`。
    - 优点：最完整。
    - 缺点：改动最大，与 Phase 5 记录详情统一方案可能重复；`RelatedObjectLinks` 当前无生产使用，提前引入增加验收面。
  - **D**：其他（例如仅 PhaseDetail 接入面包屑、TaskDetail 保留现状）。
- **推荐**：**A 或 D**（TaskDetail 不加；PhaseDetail 可按 B 的局部方案只加面包屑，因为 PhaseDetail 目前只有返回链接 + 纯文本目标名，面包屑能明确“目标 → 阶段”且不重复）。最终由产品决定。
- **影响文件（若选 B/D 中加面包屑）**：`PhaseDetailView.vue`、`TaskDetailView.vue`、`tests/e2e/app.spec.ts`（或新增详情 E2E）；`ContextBreadcrumb.vue` 无需修改。

### Q-02：`RelatedObjectLinks` 是否纳入本阶段？

- **现状**：组件与单测存在，但生产代码零调用；`GoalDetail` 也未使用（使用 `ContextBreadcrumb` + 自有链接）。
- **选项**：本阶段不引入（推荐，留 Phase 5 与 RecordDetail 统一评估）；或在 TaskDetail 头部/所属关系卡替换现有链接。
- **推荐**：**本阶段不引入**。原因：TaskDetail 已有目标/阶段链接，替换为 `RelatedObjectLinks` 收益有限；组件未经过生产页面验证，提前引入增加回归面。
- **影响文件**：无（若引入则 `TaskDetailView.vue`、可能 `PhaseDetailView.vue`、E2E）。
- **需产品决策**：是。

### Q-03：TaskDetail 执行历史分页方案

- **现状**：`GET /tasks/:taskId` 全量返回 `executionRecords`（含快照）与 `feedbacks`；`GET /tasks/:taskId/execution-records` 已支持分页、筛选、排序；`GET /feedback?taskId=` 支持分页。
- **方案**：
  - **A（不改后端）**：保留详情接口，前端对 `task.executionRecords` 做分页/“加载更多”/折叠；待确认数量从已加载数据计算；排序改为 `recordDate DESC, createdAt DESC`。
    - 优点：零后端改动，风险最低；满足“不要一次渲染数百条”的 DOM 压力。
    - 缺点：网络载荷仍全量；历史继续增长时首屏 JSON 仍大。
  - **B（最小只读 API 补充，需单独授权）**：为 `GET /tasks/:taskId` 增加只读查询参数（如 `includeRecords=false` 或 `recordsLimit` / `includeFeedbacks=false`），前端再用分页接口加载记录/反馈。
    - 优点：真正裁剪载荷；分页与待确认数量由服务端分页元数据提供；与列表接口排序统一。
    - 缺点：涉及 `routes.ts`、`task-service.ts`、Schema、类型、服务端测试与兼容性；需要产品授权 API 变更。
  - **C**：详情接口移除 `executionRecords`/`feedbacks`，完全改用分页接口（破坏性变更，不推荐）。
- **推荐**：**A 作为 Phase 4B 默认**；如产品确认历史规模可能达到数百条并重视首屏性能，再单独授权 B。若选 B，必须明确参数契约、默认行为向后兼容、排序口径（`recordDate DESC`）与测试。
- **影响文件**：A：`TaskDetailView.vue`、可能的局部子组件、E2E；B：额外 `apps/server/src/routes.ts`、`task-service.ts`、`packages/schemas/src/index.ts`、`apps/web/src/shared/api/types.ts`、服务端测试。
- **需产品决策**：是。

### Q-04：PhaseDetail 执行情况展示的数据来源与展示范围

- **现状**：页面无执行情况；现有 `GET /execution-records?phaseId=` 与 `GET /tasks?phaseId=` 可支撑。
- **建议展示**（均来自现有 API，不改后端）：
  1. **最近行动记录**：`R` 取最近 5 条（`sortBy=recordDate&sortOrder=desc&pageSize=5`），显示任务名、记录日期、结果、状态、链接记录详情/任务。
  2. **0% 受阻记录**：`R` 取 `status=CONFIRMED&result=0&pageSize=5`（或从最近 200 条中筛选），显示任务、blocker、日期、链接。
  3. **待确认记录**：`R` 取 `status=PENDING&pageSize=1` 获取 `pagination.total`（或展示最近几条），提供入口到记录/批量确认。
  4. **每任务最近执行**：`T` 取 `GET /tasks?phaseId=...&includeRemoved=true&includeDeleted=true&pageSize=200`，按 `id` 匹配 `P.tasks` 补充 `latestExecution`；`T` 失败时显示“最近执行信息暂不可用”+ 局部重试。
- **边界需产品确认**：
  - 归属口径：按任务**当前** `phaseId`（API 行为）还是按记录快照中的 `phaseId`（当前 API 不支持按快照过滤，需后端改动）。建议接受当前口径并在文案说明“按任务当前所属阶段统计”。
  - 是否包含已软删除/已移出计划任务的历史记录：`R` 默认包含（只过滤记录删除），`T` 需显式 include 才包含。建议执行情况展示所有非删除记录（历史事实），但在任务归属上标注已移出/已删除；或产品要求只统计当前有效任务。
  - 200 条上限：单次 `pageSize=200`；若 `pagination.total > 200`，在区块标注“仅显示最近 200 条中的…”，不假装全量。
  - 失败隔离：`P` 失败整页错误；`T`/`R` 各自局部错误与独立重试；不互相编造数据（按原计划）。
- **推荐**：按上述方案使用现有 API；若产品要求按快照归属阶段或全量精确统计，再评估后端只读字段（需单独授权）。
- **影响文件**：`PhaseDetailView.vue`、可能的局部子组件、`types.ts`（无需改，已有类型）、E2E。
- **需产品决策**：是（展示项、归属口径、是否含删除/移出任务记录）。

### Q-05：是否需要最小 API 补充？

- **结论**：Phase 4B 的展示目标**默认不需要新增 API**。潜在需要后端授权的只有：
  1. Q-03 方案 B（TaskDetail 详情裁剪记录/反馈载荷）。
  2. 若产品要求 PhaseDetail 按执行记录快照归属阶段，或精确排除已删除/移出任务记录，需要后端查询能力（`executionQuerySchema` 增加快照阶段过滤或任务有效性过滤）。
  3. 若产品要求 TaskDetail 直接获得 `goalAvailable/phaseAvailable`（当前可用 `deletedAt` 前端判断，不必）。
  4. 若产品要求验收历史显示版本号（当前可前端额外查 `/plan-versions/:id`，不推荐批量请求）。
- **推荐**：本阶段不修改后端；如产品选择 Q-03 B 或 Q-04 快照归属，再单独出具 API 变更授权与契约。
- **需产品决策**：是。

### Q-06：PhaseDetail 任务统计口径

- **选项**：
  - **A（推荐）**：统计范围 = 当前有效任务（`!removedFromPlanAt && !deletedAt && status !== 'CANCELLED'`），与验收前置条件一致；文案注明“当前有效任务完成 X / Y（不含已移出、已删除、已取消），不代表阶段验收进度”。任务列表仍可保留已移出/已删除/已取消任务并标注，但不计入统计。
  - **B**：同时展示“当前有效任务完成 X / Y”与“历史任务总数/已删除/已移出数量”，信息更全但界面更复杂。
  - **C**：保持现有宽口径（不推荐，存在分子大于分母）。
- **推荐**：**A**（若产品需要历史追溯，可叠加 B 的次级说明）。
- **影响文件**：`PhaseDetailView.vue`、E2E。
- **需产品决策**：是。

### Q-07：是否拆分为 Phase 4B-1（TaskDetail）与 Phase 4B-2（PhaseDetail）？

- **评估**：
  - 两页**没有强代码依赖**：共享的仅是 `StatusBadge/ConfirmDialog/ErrorBlock/EmptyState/BaseModal`、`AcceptanceModal`（PhaseDetail 使用）、记录弹窗（TaskDetail 使用）与 `routes` helper；`TaskDetail` 改动不依赖 PhaseDetail 的执行情况接口。
  - 风险差异：TaskDetail 改动以修复/信息层级/分页为主，风险集中在长历史与确认弹窗联动；PhaseDetail 需要新增 `T/R` 多接口加载、失败隔离、统计口径修正与执行情况区，范围与测试量更大。
  - 若拆分：可先交付 TaskDetail（B4B-01/03/07/08/15 + 信息层级），再交付 PhaseDetail（B4B-02/04/05/06/09/12/13 + 执行情况）；避免一次性大改动难以验收。
  - 若拆分会重复修改的共享点：`routes` helper 迁移（两页各自改）、E2E 新增文件、可能抽取的“执行记录条目”子组件（建议 PhaseDetail 实施时再决定是否抽取，避免两次调整）。共享组件本身预计不修改（除非 Q-01 选 B）。
  - 不拆分的优点：一次统一两页详情体验；E2E 可一次覆盖往返导航；但验收面更大。
- **推荐**：**建议拆分**（4B-1 TaskDetail、4B-2 PhaseDetail），除非产品希望一次验收。两页均需独立验收与回归。
- **需产品决策**：是。

### Q-08：已软删除阶段的访问与恢复入口

- **现状**：`POST /phases/:phaseId/restore` 存在但前端无入口；已软删除阶段详情 404；PhaseDetail 软删除成功文案提到“正式计划或已删除视图中处理后续”，实际无该视图；GoalDetail 的层级树不展示已删除阶段（`getEffectivePhases` 过滤 `deletedAt`）。
- **选项**：
  - **A**：本阶段不新增恢复入口，仅修正 PhaseDetail 软删除成功文案，避免承诺不存在的入口；恢复能力留后续阶段（或通过 Working Plan？需核实 Working Plan 是否处理已删除阶段——当前 `getGoalOverview` 只返回有效阶段，层级树也不显示已删除阶段，因此实际上 UI 无法恢复已删除阶段）。
  - **B**：在 PhaseDetail 或 GoalDetail 增加已删除阶段列表/恢复按钮（需要产品定义位置与交互，可能涉及 `GET /goals/:id/phases?includeDeleted=true` 现有接口与层级树改动，会触碰 Phase 3 成果，需单独授权）。
  - **C**：在 TaskDetail 的“阶段已删除”降级提示中不提供恢复，仅说明。
- **推荐**：**A（本阶段）**，并记录为后续事项；若产品认为恢复能力必须可用，选择 B 并单独授权改动范围（可能超出 Phase 4B 默认边界）。
- **需产品决策**：是。

### Q-09：验收历史展示增强

- **选项**：保持现状（截断版本 ID）；或增加“验收说明/未通过原因”标签、版本号查询/跳转、长历史折叠。版本号需要额外请求或 DTO 补充。
- **推荐**：本阶段只做低风险文案标签优化（不新增请求）；版本号/分页留后续。
- **需产品决策**：是（是否值得增加版本跳转）。

### Q-10：共享组件与子组件新增边界

- **建议**：允许在 `apps/web/src/modules/tasks/components/` 与 `apps/web/src/modules/phases/components/` 新增局部子组件（如执行记录条目、阶段执行情况区块）；**不修改** `shared/components/hierarchy/*`；`shared/components/` 既有组件仅在不改变既有行为的前提下复用；如需新增 `shared/` 组件（如通用记录条目），需产品明确批准，以免与 Phase 5 记录条目抽取冲突。
- **需产品决策**：是（范围授权）。

---

## 11. Phase 4B 实施范围建议

> **以下仅为候选范围，不等于修改授权。** 最终以产品确认的方案与正式实施规范为准。

### 11.1 允许修改文件候选清单（按类型）

| 类型 | 文件 | 候选改动 | 备注 |
|---|---|---|---|
| 前端页面 | `apps/web/src/modules/tasks/TaskDetailView.vue` | 竞态保护、父级降级、执行历史排序/分页、信息层级、按钮条件、路径 helper | 核心 |
| 前端页面 | `apps/web/src/modules/phases/PhaseDetailView.vue` | 竞态保护、路由 goalId 校验、统计口径、执行情况区、多接口失败隔离、按钮条件、路径 helper | 核心 |
| 前端子组件（新增候选） | `apps/web/src/modules/tasks/components/*`、`apps/web/src/modules/phases/components/*` | 执行记录条目、执行情况区块、摘要卡等局部组件 | 需 Q-10 批准 |
| 前端共享组件 | `apps/web/src/shared/components/ContextBreadcrumb.vue`（仅复用，预计不改）、`RelatedObjectLinks.vue`（仅复用，预计不改） | 若 Q-01/Q-02 选择接入 | 修改需单独说明 |
| 前端类型 | `apps/web/src/shared/api/types.ts` | 修正 `TaskDetail.executionRecords` 类型（A-01）；如 Q-03 B 增加参数/字段类型 | 类型文件 |
| 前端工具 | `apps/web/src/shared/utils/routes.ts` | 预计不改（仅被调用） | — |
| 前端记录弹窗 | `apps/web/src/modules/records/ExecutionConfirmModal.vue` 等 | 预计不改；若 A-01 选择调整 props 类型则需同步 | 谨慎，属 Phase 5 范围 |
| 后端 | `apps/server/src/services/task-service.ts`、`routes.ts`、`packages/schemas/src/index.ts`、`dto.ts` | **仅当 Q-03 B / Q-05 获授权时** | 默认不改 |
| 测试（前端单测） | `apps/web/src/modules/tasks/TaskDetailView.spec.ts`、`apps/web/src/modules/phases/PhaseDetailView.spec.ts`、局部组件 `.spec.ts` | 新增 | 建议 |
| 测试（服务端） | `apps/server/test/*` | 仅当 API 变更时新增 | 默认不改 |
| 测试（E2E） | `tests/e2e/app.spec.ts`（保持既有断言）、新增 `tests/e2e/task-detail.spec.ts`、`tests/e2e/phase-detail.spec.ts`（或合并） | 新增详情场景；不得删除既有业务断言 | 必要 |
| 设计系统 | `design-system/actionos/MASTER.md` | 预计不改（Phase 6 统一） | 不改 |
| 文档 | `docs/frontend/PHASE_4B_IMPLEMENTATION_REPORT.md`（实施后） | 实施阶段产出 | 非本次 |

### 11.2 明确禁止修改清单（本阶段默认）

- `apps/web/src/modules/tasks/TasksView.vue` 及 `components/*`、`tasksModel.ts`（Phase 4A 已验收，除非发现阻断性缺陷并获授权）。
- `apps/web/src/modules/goals/GoalDetailView.vue`、`PlanEditorView.vue`、`VersionsView.vue`。
- `apps/web/src/modules/overview/**`、`today/**`、`records/**`（Phase 5 范围；本阶段仅调用/跳转，不修改）。
- `apps/web/src/shared/components/hierarchy/**`（Phase 3 已验收）。
- `apps/server/src/services/phase-service.ts`、`acceptance-service.ts`、`workflow.ts`、`execution-service.ts`、`task-service.ts`、`dto.ts`、`routes.ts`、`packages/schemas/**`、数据库迁移（除非单独授权）。
- 状态机规则、Working Plan 规则、验收规则、软删除/移出/恢复语义、Task ID 规则。
- `design-system/**`（Phase 6）。
- `tests/e2e/app.spec.ts` 既有业务断言不得删除；只能在其基础上兼容调整选择器并保留断言。

### 11.3 方案对比（供产品选择）

| 方案 | 内容 | 优点 | 缺点 |
|---|---|---|---|
| A：只优化两页 UI | 仅改两页（+局部子组件），用现有 API，不改业务/状态机/后端 | 范围小、风险低 | TaskDetail 载荷无法裁剪；PhaseDetail 执行情况受 200 条与归属口径限制；若不做 T/R 则无法完成阶段执行情况 |
| B：页面优化 + 最小必要只读 API 补充 | 在 A 基础上允许 Q-03 B（TaskDetail 详情裁剪）或 Q-04 快照归属过滤 | 能真正解决载荷/归属精度 | 需 API 契约、服务端测试与授权；扩大范围 |
| C：拆分为 4B-1 TaskDetail / 4B-2 PhaseDetail | 两个子阶段分别实施、验收 | 降低单次风险；TaskDetail 先修复竞态/死链/排序/按钮；PhaseDetail 再处理执行情况 | 两次验收；可能两次触及 E2E 与路由 helper；需保持共享组件不反复修改 |
| D：其他 | 例如先做“稳定性修复包”（竞态/统计/死链/按钮条件）再单独做“信息架构增强包” | 风险最低、可快速止血 | 与 Phase 4B 目标拆分不同，需要产品重新定义验收 |

**推荐**：**C（拆分） + 每阶段采用 A（不新增 API）**；若产品对长历史性能有明确要求，在 4B-1 中追加 Q-03 B 的只读 API 授权。PhaseDetail 执行情况使用现有 `T/R` 接口，并在界面明确口径与 200 条上限。

---

## 12. 测试方案

> 本节只制定方案，不修改测试。现有测试清点见 §12.4。

### 12.1 TaskDetail 测试矩阵

| 场景 | 核查内容 | 现状覆盖 | 建议层级 |
|---|---|---|---|
| 正常打开任务 | 标题、状态、优先级、定义、完成标准、30/60/100、所属关系、依赖、反馈 | E2E 完整闭环（`app.spec.ts:7`）、`tasks.spec.ts` 恢复后打开 | E2E + 组件单测 |
| 无阶段任务 | 显示“无阶段任务/无阶段”，不渲染阶段链接；目标门禁提示 | 无（Phase 3 层级有，详情无） | 单测 + E2E |
| 目标不可用（软删除） | 目标链接降级为文本+“已软删除”，Working Plan 链接降级，不产生 404 | 无 | 单测 + E2E（route/API seed） |
| 阶段不可用（软删除） | 阶段链接降级，不产生 404 | 无 | 单测 |
| 任务已删除 | 显示“已软删除”徽标/提示条/恢复按钮；恢复后保持计划归属与状态 | 服务端测试 + `tasks.spec.ts:640` 列表恢复；详情恢复按钮无 E2E | 单测 + E2E |
| 任务已移出 | 显示移出提示；生命周期/安排/运行属性禁用；手动补录仍可用 | 服务端测试；详情无 | 单测 |
| 已取消任务 | 不显示生命周期操作；安排按钮禁用；手动补录可用 | 无 | 单测 |
| 多条 PENDING | 显示数量提示与批量确认链接；每条可单独“填写结果” | E2E 单条确认（`app.spec.ts:7`）；多条无 | 单测 + E2E |
| 0% 记录 | 显示 Blocker；0% 不等于未执行 | 服务端测试；页面无断言 | 单测 |
| NOT_EXECUTED | 显示“未执行”，不显示 Blocker/实际日期 | 服务端测试；页面无 | 单测 |
| 100% | 显示 100%，Task 状态不变（不自动 COMPLETED） | E2E 闭环有断言 | E2E 保留 |
| 大量执行历史 | 分页/加载更多/排序稳定；不一次渲染全部 | 无 | 单测 + 性能人工检查 |
| 执行确认 | 成功刷新；409 冲突刷新；反馈失败提示 | E2E 成功；冲突无 | 单测 + E2E |
| 手动补录 | 新增 CONFIRMED，不覆盖旧记录；不改 Task 状态 | `advanced.spec.ts:150` 有 UI 补录；TaskDetail 入口无专项 | 单测 + E2E |
| Feedback | 创建、编辑、关联展示；不影响执行记录 | E2E 在 RecordDetail 创建；TaskDetail 无 | 单测 + E2E |
| 新建安排 | 生成新 PENDING，不改旧记录；幂等重放提示；COMPLETED/CANCELLED 不可用 | E2E 成功安排；禁用状态无 | 单测 + E2E |
| 生命周期 | START/PAUSE/RESUME/RESET/COMPLETE/CANCEL 条件与后端一致；COMPLETE 列出标准；取消/软删除确认 | E2E 覆盖 START/COMPLETE；其余无 | 单测 + E2E |
| 页面快速切换 | A→B 延迟响应不覆盖 B；加载期间不显示 A；弹窗不残留 | 无 | 单测 + E2E（`page.route` 延迟） |
| 响应式五视口 | 无横向溢出；1024 下操作区可达性；长文本换行；触控 | 无 | E2E |

### 12.2 PhaseDetail 测试矩阵

| 场景 | 核查内容 | 现状覆盖 | 建议层级 |
|---|---|---|---|
| 正常阶段 | 预期成果、验收标准/证据、任务列表、验收历史、生命周期 | E2E 仅 H1（`app.spec.ts:153` 跳转）与软删除；`overview.spec.ts` 仅跳转 | 单测 + E2E |
| 空阶段 | 保留空阶段，显示 EmptyState 与 Working Plan 入口 | 无（GoalDetail 空阶段有） | 单测 |
| 多个并行任务 | 任务列表完整、顺序稳定、状态徽标 | 无 | 单测 |
| 已完成任务 | 统计口径正确 | 无 | 单测 |
| 已取消任务 | 不计入分母，列表显示“已取消” | 无 | 单测 |
| 已移出任务 | 不计入统计，列表标注“已移出当前计划”，操作禁用 | 无 | 单测 |
| 已软删除任务 | 不计入统计，列表标注“已删除”，链接可打开 | 无 | 单测 |
| 0% 记录 | 执行情况区显示受阻记录与 blocker | 无（功能待实现） | 单测 + E2E |
| PENDING 记录 | 显示待确认数量/入口 | 无 | 单测 + E2E |
| 大量执行记录 | 200 条上限标注/分页；不铺满首屏 | 无 | 单测 + 人工 |
| PASS 验收 | 新增记录、历史保留、状态 ACCEPTED、后续阶段恢复 | 服务端测试 + E2E 在 GoalDetail 验收；PhaseDetail 弹窗无 | 单测 + E2E |
| FAIL 验收 | 必填原因、历史保留、状态回 ACTIVE | 服务端测试；PhaseDetail 无 | 单测 + E2E |
| 已验收阶段 | 显示重新打开按钮/卡片，不提供普通恢复 | 无 | 单测 |
| 正式计划重新打开 | 跳转 `/goals/:goalId/plan?reopen=:phaseId` | 无 | E2E |
| 阶段恢复 | 不批量修改 Task；恢复前状态正确 | 服务端测试 | 单测 + E2E |
| 后续阶段 | 重新打开未重新验收前保持暂停 | 服务端测试 | E2E（可基于 seed） |
| Goal 被删除 | 页面错误提示清晰、可返回目标列表 | 无 | 单测 |
| Phase 被删除 | 错误处理（404） | 无 | 单测 |
| 路由 Goal 不匹配 | 重定向到正确 goalId 或明确错误；导航不指向错误目标 | 无 | 单测 + E2E |
| 页面快速切换 | 旧阶段响应不覆盖新阶段；弹窗不残留 | 无 | 单测 + E2E |
| 多接口失败隔离（若实现） | `P` 失败整页；`T`/`R` 局部错误+独立重试；不编造数据 | 无 | 单测 + E2E |
| 响应式五视口 | 无横向溢出；1024 布局；长文本；触控 | 无 | E2E |

### 12.3 E2E 回归要求

必须保留的既有业务断言（不得为适配新结构删除）：

- `tests/e2e/app.spec.ts:7` 完整行动闭环：创建目标 → Working Plan 提交 → 开始阶段 → 进入 TaskDetail → 开始执行 → 安排 → 确认 100% → 确认整体完成 → 返回 GoalDetail 阶段验收 → 目标验收 → 记录详情反馈。
- `tests/e2e/app.spec.ts:153` 目标详情层级：Goal → Phase → Task、空阶段、无阶段任务、孤儿任务、折叠、面包屑、PhaseDetail 跳转与软删除阶段。
- `tests/e2e/app.spec.ts:336/417` 移动端导航与响应式；`:355` 总览入口与旧路由；`:381` 侧边栏折叠；`:471` 设置页。
- `tests/e2e/advanced.spec.ts:150` 批量确认与手动补录 UI（不覆盖旧记录、不回写计划）。
- `tests/e2e/tasks.spec.ts` 全部 6 个用例（含任务中心父级降级、恢复、竞态、分页、五视口），以及其中 TaskDetail/PhaseDetail 跳转断言。
- `tests/e2e/overview.spec.ts` 3 个用例（含阶段详情入口 `:238`）。
- `tests/e2e/review.spec.ts`。

新增 E2E 建议独立文件（`task-detail.spec.ts` / `phase-detail.spec.ts`），避免与 Phase 4A 的 `tasks.spec.ts` 混杂；使用真实 API seed（参考 `tasks.spec.ts` helper）构造软删除父级、移出任务、长历史、PENDING、0% 记录、重新打开等场景。

### 12.4 现有测试清点（真实存在）

- **服务端**（`apps/server/test/`）：`01-goals-plans.test.ts`（Goal/Working Plan/任务列表与父级可用性/移出保留）、`02-executions.test.ts`（安排/幂等/确认/批量/补录/快照保护/查询排序）、`03-workflow.test.ts`（无阶段目标验收、阶段推进与重新打开、任务状态机与依赖、Goal 暂停/重新打开）、`04-feedback-backup-security.test.ts`（反馈独立与关联校验、设置与备份、安全边界）、`05`/`06`/`07`。
- **前端单测**：`overviewModel.spec.ts`、`useOverviewData.spec.ts`、`SettingsView.spec.ts`、`TasksView.spec.ts`、`TaskFilterBar.spec.ts`、`TaskListItem.spec.ts`、`tasksModel.spec.ts`、`BaseModal.spec.ts`、`ContextBreadcrumb.spec.ts`、`PageHeader.spec.ts`、`RelatedObjectLinks.spec.ts`、`StatusBadge.spec.ts`、`GoalHierarchyTree.spec.ts`、`hierarchyModel.spec.ts`、`format.spec.ts`、`routes.spec.ts`。
- **E2E**：`app.spec.ts`、`advanced.spec.ts`、`overview.spec.ts`、`review.spec.ts`、`tasks.spec.ts`。
- **确认不存在**：`TaskDetailView` 与 `PhaseDetailView` 的组件测试文件；针对详情页请求竞态、PhaseDetail 统计口径、TaskDetail 长历史、PhaseDetail 执行情况、PhaseDetail 路由 goalId 不匹配的测试。
- 本报告未运行测试，以上为文件与用例名称清点，不代表测试已通过。

---

## 13. 人工验收方案

> 以下为 Phase 4B 实施完成后必须由人工实际打开浏览器检查的项目；本次审查**未执行**，不构成视觉验收。

### 13.1 页面与功能

1. **TaskDetail**：
   - 正常任务、无阶段任务、已完成/已取消/已暂停/进行中/待执行任务。
   - 已软删除任务（提示条、恢复按钮、恢复后状态与计划归属不变）。
   - 已移出计划任务（提示条、生命周期/安排/运行属性禁用、手动补录可用）。
   - 目标软删除、阶段软删除、阶段已移出时的链接降级/提示（不出现 404 页面）。
   - 多条 PENDING 记录（数量提示、单条确认、批量确认入口、确认后刷新）。
   - 0% + Blocker、NOT_EXECUTED、100%（状态仍为进行中/未自动完成）、手动补录。
   - 反馈创建/编辑、与执行记录关联展示（若实现）。
   - 生命周期全部操作（开始/暂停/恢复/重置/完成/取消）与确认对话框。
   - 运行时属性保存、日常安排创建（含幂等重试）。
   - 大量执行记录（分页/加载更多/排序）、长描述/长标准/长 URL。
   - 快速切换 Task A→B（可用浏览器网络节流或路由延迟）确认不显示 A、旧响应不覆盖 B。

2. **PhaseDetail**：
   - 正常阶段、空阶段、多任务、含已取消/已移出/已删除任务的统计口径。
   - 任务列表跳转 TaskDetail、返回目标、Working Plan 编辑。
   - 阶段开始/暂停/恢复（含重新打开后的“明确恢复阶段”）、暂停不批量改任务。
   - 待验收阶段打开验收弹窗：PASS（必需证据校验）、FAIL（原因必填）、历史新增且旧记录保留。
   - 已验收阶段：重新打开入口跳转 Working Plan 带 `reopen`；重新打开后提示条与后续阶段状态。
   - 阶段软删除确认与跳转；已软删除阶段/目标软删除的访问行为。
   - 执行情况区（若实现）：最近行动、0% 受阻、PENDING 提示、每任务最近执行、`T/R` 局部失败与独立重试、200 条上限标注。
   - 路由 `goalId` 错误时的重定向/错误提示与导航目标。
   - 大量任务、大量验收历史、长文本。

### 13.2 五个视口

```text
1440 × 1000
1024 × 900
768 × 900
390 × 844
375 × 812
```

每个视口检查：

- 无横向滚动（`document.documentElement.scrollWidth <= window.innerWidth + 1`）。
- 长标题/长描述/长完成标准/长 Blocker/长证据/长 URL 不溢出卡片。
- 1024×900 下 TaskDetail 主要操作（开始/安排/确认完成）是否仍可达（当前会被推到历史/反馈之后，验收时确认改进方案）。
- 移动端按钮不截断、触控高度 ≥44px（`.btn` 在 ≤720px 已设 44px；检查文字链接/“编辑反馈”/返回链接）。
- 弹窗（执行确认、手动补录、反馈、阶段验收、确认对话框）在 375/390 可滚动、底部按钮可达、不被底栏遮挡。
- 大量记录/反馈/任务/验收时首屏不被铺满，分页/折叠可用。
- 键盘可聚焦、焦点可见（BaseModal 已有焦点陷阱，需验证详情页按钮/链接顺序）。

---

## 14. 最终结论

### 14.1 结论

**READY WITH CONDITIONS**。

两个详情页具备进入 Phase 4B 实施规范编写的代码基础；Phase 4B 的默认范围可以**不修改后端/API/Schema/状态机**完成主要目标，但必须先由产品负责人确认第 10 节决策，尤其是：

1. **Q-01/Q-02**：`ContextBreadcrumb` 与 `RelatedObjectLinks` 是否纳入本阶段（历史决策冲突，严禁默认纳入）。
2. **Q-03**：TaskDetail 执行历史分页采用“仅前端分页（不改后端）”还是授权只读 API 裁剪载荷。
3. **Q-04/Q-05**：PhaseDetail 执行情况的展示项、阶段归属口径、是否包含已删除/移出任务记录、是否允许新增只读 API。
4. **Q-06**：PhaseDetail 任务统计口径（推荐与验收前置条件一致：排除已移出、已软删除、已取消）。
5. **Q-07**：是否拆分为 4B-1（TaskDetail）与 4B-2（PhaseDetail）。
6. **Q-08**：已软删除阶段的恢复入口与文案（当前前端无入口）。
7. **Q-10**：是否允许新增局部子组件/共享组件。

### 14.2 必须在实施规范中固化的修复项

- B4B-01 竞态与旧数据残留（两页）。
- B4B-02 PhaseDetail 路由 goalId 校验/重定向。
- B4B-03 TaskDetail 父级软删除降级（利用现有 `deletedAt` 字段，不改 API）；PhaseDetail 404 提示优化。
- B4B-04/05/06 PhaseDetail 统计口径与文案。
- B4B-07/08 TaskDetail 执行历史分页/排序口径（按 Q-03 决策）。
- B4B-09 PhaseDetail 执行情况（按 Q-04 决策）。
- B4B-12/13 多接口失败隔离与刷新策略（若实现 T/R）。
- B4B-15 按钮可用条件对齐后端。
- A-01 类型契约修正；A-02 阶段恢复文案/入口按 Q-08 决策。

### 14.3 下一步

1. 产品负责人审阅本报告，逐项确认 §10 的 Q-01 至 Q-10，并记录决策。
2. 根据决策编写 Phase 4B 正式实施规范（含文件清单、接口契约（如需）、测试与验收口径）。
3. 明确确认实施范围后，方可修改代码；**本报告不构成实施授权**。
4. 不进入 Phase 5；不提前统一 Phase 6 设计系统。

---

## 15. Git 状态与文件改动声明

- **实际修改的项目源码/配置/测试文件：无。**
- **实际新建的文件：仅 `docs/frontend/PHASE_4B_PRE_IMPLEMENTATION_AUDIT.md`（本报告）。**
- `docs/` 目录被 `.gitignore:37` 忽略（`git check-ignore -v` 命中），因此 `git status --short` 在创建报告后仍为空。
- 审查期间执行过的 Git 命令均为只读：`git rev-parse HEAD`、`git branch --show-current`、`git status --short`、`git diff --stat`、`git log -5 --oneline`、`git diff --name-status 38cb3dc 026118b`、`git check-ignore -v`。
- 未执行 `git add`、`git commit`、`git push`、`git reset`、`git clean`、`git checkout`、`git stash` 或任何分支/工作区变更。
- 未启动服务端/浏览器，未运行测试，未修改任何既有文档。
- 当前 HEAD 仍为 `026118b81fb81922b2e39551480c2d21e26836ec`，分支 `main`，工作区干净。

---

*报告结束。本报告仅用于产品决策与实施规范编写，不构成 Phase 4B 实施授权。*
