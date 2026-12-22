# Phase 3 实施前审查报告（GoalDetail 目标详情页重构）

- 文档编号：UI-PHASE-03-AUDIT
- 版本：v1.0
- 所属阶段：Phase 3 — 目标详情与 Goal → Phase → Task 层级
- 审查类型：实施前只读审查（不修改代码）
- 审查日期：2026-12-22
- 代码基线：`153719f feat(web): 完成 Phase 2 Overview 总览页面`（2026-12-22 18:09:06 +0800）
- 审查结论：**READY WITH CONDITIONS**（详见第 15 章）

> 说明：本次审查仅阅读文档与源码、核对后端业务规则与前端 API 调用，并生成本报告。**未修改任何业务代码、CSS、API、数据库、测试、配置或产品规则，未执行 Git 提交。** 本报告中的实施建议不等于实施授权；开始 Phase 3 实施前，需由产品负责人确认第 14 章待决问题与第 15 章条件项。

---

## 1. 阶段目标

依据 `docs/Action OS — 前端信息架构与 UI 重构实施规范.md`（UI-001）§5.2–5.4、§19.2 及 `docs/frontend/FRONTEND_IMPLEMENTATION_PLAN.md` Phase 3 规划，本阶段目标为：

1. **优化目标详情信息层级**：将 GoalDetail 从「阶段卡片 + 独立任务表格」升级为清晰的 **Goal → Phase → Task** 三层结构。
2. **抽取可复用层级展示组件**：按 UI-001 §5.4 在 `shared/components/hierarchy/` 下建立 Goal → Phase → Task 展示组件，不把业务请求与业务规则写入组件内部。
3. **保留全部原有操作与验收流程**：阶段开始/暂停/恢复/阶段验收/重新打开、目标暂停/恢复/申请待验收/目标验收/终止/软删除、进入阶段详情/任务详情、编辑 Working Plan 等原有入口必须逐项可达；不改变目标验收、阶段验收、任务执行、计划提交等业务逻辑。
4. **不新增后端状态、API 或业务规则**：层级结构的数据完全来自现有 `GET /goals/:goalId/overview`；不把 Working Plan 草稿（`workspace.plan`）当作正式数据源；不把 `recentRecords` 当作全部执行记录；不把 `sequence` 当作依赖；不用任务数量或执行百分比推导阶段/目标完成。

**本次审查的边界**：

- 只读审查，不开始 Phase 3 正式实施。
- Phase 2 后续事项 F-01 至 F-10（`docs/frontend/PHASE_2_FOLLOW_UP_ITEMS.md`）**不自动纳入 Phase 3**；本报告仅评估是否存在直接依赖（见 §11.9 与 §14）。
- 不重建 `ContextBreadcrumb.vue`、`RelatedObjectLinks.vue`、`PageHeader.vue`、`AcceptanceModal.vue` 等既有共享组件。

---

## 2. 已阅读文件

### 2.1 文档

| 类别 | 实际路径 | 阅读范围 |
| --- | --- | --- |
| UI-001 实施规范 | `docs/Action OS — 前端信息架构与 UI 重构实施规范.md` | 按章节定位阅读：§5.2 目标详情、§5.3 目标详情 Tab、§5.4 目标层级树组件、§10.3 与普通目标详情的区别、Phase 3 章节、§19.2 目标详情验收 |
| 前端审计 | `docs/frontend/FRONTEND_AUDIT.md` | 结合差距分析与实施计划定位 GoalDetail / GoalOverview 相关条目 |
| 前端差距分析 | `docs/frontend/FRONTEND_GAP_ANALYSIS.md` | 目标详情逐项差距（第 153–173 行）、层级/面包屑/记录反向定位/异常状态/测试相关条目、CF-05/CF-12、优先级 P0 |
| 前端实施计划 | `docs/frontend/FRONTEND_IMPLEMENTATION_PLAN.md` | 文件布局、共享组件约定、Phase 3 完整方案（第 321–400 行）、Phase 4/5/6 边界、风险表（第 654 行） |
| Phase 1 实施报告 | `docs/frontend/PHASE_1_IMPLEMENTATION_REPORT.md` | 完整阅读（共享组件与路由 helper 交付、Phase 3/5 接入约定） |
| Phase 1 验收报告 | `docs/frontend/PHASE_1_ACCEPTANCE_REPORT.md` | 完整阅读（`ContextBreadcrumb` 非末项无 `to` 样式提示等条件项） |
| Phase 2 实施报告 | `docs/frontend/PHASE_2_IMPLEMENTATION_REPORT.md` | 完整阅读（Overview 模式、已知限制与 Phase 3 边界） |
| Phase 2 验收报告 | `docs/frontend/PHASE_2_ACCEPTANCE_REPORT.md` | 完整阅读 |
| Phase 2 收尾报告 | `docs/frontend/PHASE_2_CLOSEOUT_REPORT.md` | 完整阅读（路径修正、已知差异、提交前状态） |
| Phase 2 后续事项 | `docs/frontend/PHASE_2_FOLLOW_UP_ITEMS.md` | 完整阅读（F-01 至 F-10 与授权边界） |
| 设计系统 | `design-system/actionos/MASTER.md` | 完整阅读；按 Phase 2 的 B-04 约定，运行时以 `apps/web/src/assets/main.css` 为准，本阶段不修改设计系统文档与全局样式 |

### 2.2 前端源码

| 模块 | 实际路径 | 阅读范围 / 用途 |
| --- | --- | --- |
| 目标详情 | `apps/web/src/modules/goals/GoalDetailView.vue`（1309 行） | `<script setup>` 与 `<template>`（1–716 行）完整阅读；`<style scoped>` 通过检索核对 `.goal-header`、`.goal-more-actions`、`.phase-card`、`.data-table`、`@media` 断点（718–1309 行） |
| 目标列表 | `apps/web/src/modules/goals/GoalsView.vue`（438 行） | 脚本与模板主体（1–220 行）；核对列表分页 `page=1&pageSize=100`、筛选、新建、软删除、恢复 |
| 目标卡片 | `apps/web/src/modules/goals/components/GoalCard.vue` | 核对入口（打开目标、移入已删除、恢复目标）与文案 |
| 目标创建抽屉 | `apps/web/src/modules/goals/components/GoalCreateDrawer.vue` | 核对仅提供创建目标（`POST /goals`），不存在编辑目标表单 |
| 计划编辑器 | `apps/web/src/modules/goals/PlanEditorView.vue` | 检索核对全部 API 调用与操作入口（保存草稿、校验、正式提交、放弃草稿、历史版本恢复、重新打开已验收阶段） |
| 阶段详情 | `apps/web/src/modules/phases/PhaseDetailView.vue`（439 行） | 完整阅读；核对阶段操作、任务链接、验收历史、软删除、重新打开入口；确认无阶段恢复入口 |
| 阶段验收弹窗 | `apps/web/src/modules/phases/AcceptanceModal.vue`（302 行） | 核心 props 与提交逻辑（前 160 行）；核对 `targetType: 'phase' \| 'goal'` 复用 |
| 任务详情 | `apps/web/src/modules/tasks/TaskDetailView.vue`（769 行） | 模板与脚本核心（1–490 行）；核对全部生命周期、运行属性、日程、执行确认、手动补录、反馈、依赖展示 |
| 任务列表 | `apps/web/src/modules/tasks/TasksView.vue`（422 行） | 检索核对筛选、分页（`pageSize=20`）、查看任务、恢复已删除任务；确认无创建/编辑入口 |
| 行动记录列表 | `apps/web/src/modules/records/RecordsView.vue` | 检索核对 `goalId` 筛选与 `applyRouteQuery()`（333–340 行）：仅读取 `taskId`、`batch`，**不读取 `goalId` query** |
| 总览模块 | `apps/web/src/modules/overview/components/OverviewGoalList.vue`、`overviewModel.ts`、`useOverviewData.ts` | 已阅读；核对阶段顺序说明「按正式阶段顺序展示，不表示显式依赖关系。」、请求序号/队列/缓存模式，供 Phase 3 借鉴 |
| 共享组件 | `apps/web/src/shared/components/ContextBreadcrumb.vue`、`RelatedObjectLinks.vue`、`PageHeader.vue`、`StatusBadge.vue`、`AcceptanceModal.vue` 等 | 完整阅读（`PageHeader` 根节点为 `<header class="page-header">`，属性透传可合并 class；`ContextBreadcrumb` 非末项无 `to` 时也会渲染 `.breadcrumb-current` 样式） |
| 路由 | `apps/web/src/app/router.ts`、`apps/web/src/shared/utils/routes.ts` | 完整阅读；`routes.ts` 已提供 `goals/goalDetail/goalPlan/goalReview/goalAi/goalVersions/phaseDetail/taskDetail` 等 helper |
| 类型 | `apps/web/src/shared/api/types.ts`（480 行） | 完整阅读；核对 `GoalOverview`（254–272 行）、`Phase`（45 行起）、`PhaseDetail`（91 行起）、`Task`（97 行起）、`TaskDetail`（124 行起）、`ExecutionRecordItem`（164 行起） |
| 全局样式 | `apps/web/src/assets/main.css` | 检索核对 `.page-header`（170 行起）、`.tabs/.tab`（766 行起）、`.btn-sm` 与移动端媒体查询约定（引用 Phase 2 报告结论） |
| 工具函数 | `apps/web/src/shared/utils/format.ts` | 已阅读；核对状态/优先级/日期/结果/证据格式化函数 |

### 2.3 后端源码（只读，不修改）

| 文件 | 阅读范围 / 核对结论 |
| --- | --- |
| `apps/server/src/services/workflow.ts` | 完整阅读；`evaluateGoalPrerequisites`（32–65 行）是**目标验收前置条件**检查 |
| `apps/server/src/services/plan-service.ts` | 190–440 行；`summarizePlan`（214–248 行）、`getGoalOverview`（365–409 行）、`goalAction`（`REQUEST_ACCEPTANCE` 使用前置条件） |
| `apps/server/src/services/phase-service.ts` | 核对 START/PAUSE/RESUME/softDelete/restore、`getPhase` 返回 `PhaseDetail` 的规则 |
| `apps/server/src/services/task-service.ts` | 95–280 行；`assertDependenciesCompleted`（105–120 行）、`assertExecutionEligible`（122–141 行）、生命周期动作、`updateRuntime`、schedule、softDelete/restore |
| `apps/server/src/services/acceptance-service.ts` | 1–220 行；`acceptPhase`、`acceptGoal`（`acceptGoal` 调用 `evaluateGoalPrerequisites`） |
| `apps/server/src/domain/plan.ts` | 60–150 行；`validatePlanDocument` 对 `task.phaseId` 的 `UNKNOWN_PHASE` 校验、阶段 `sequence` 唯一连续校验 |
| `apps/server/src/repositories/phase-repository.ts` | `findEffectiveByGoal`（20–32 行）：排除 `removedFromPlanAt`、`deletedAt`、`status === 'CANCELLED'`，按 `sequence` 升序 |

### 2.4 测试与仓库状态

| 项 | 结论 |
| --- | --- |
| `tests/e2e/app.spec.ts` | 完整行动闭环依赖 `.goal-header`（29、118、130 行）、`getByRole('tab', { name: /阶段与任务/ })`（68、105 行）、`.phase-card`（69、106 行）、`开始阶段`（71 行）、`.data-table`（74 行）、`待验收`（107 行）、tab `目标验收` 与 `执行目标验收`（119–121 行） |
| `tests/e2e/advanced.spec.ts` | 137 行依赖 `.goal-header` 文本「进行中」 |
| 单元测试 | 共享组件已有 `ContextBreadcrumb.spec.ts`、`RelatedObjectLinks.spec.ts`、`PageHeader.spec.ts`、`StatusBadge.spec.ts`、`BaseModal.spec.ts`；Overview 有 `overviewModel.spec.ts`、`useOverviewData.spec.ts` |
| 仓库现状 | `apps/web/src/shared/components/hierarchy/` **不存在**；`PhaseRoute.vue` **不存在**；`apps/web/src/modules/overview/components/` 下为 `OverviewGoalList.vue` 等 5 个组件，无 PhaseRoute |
| 脚本 | 根 `package.json`：`pnpm typecheck`、`pnpm lint`、`pnpm test`、`pnpm build`、`pnpm check`、`pnpm test:e2e`（Playwright） |

> 重要核对：`FRONTEND_IMPLEMENTATION_PLAN.md` 中“`PhaseRoute.vue`（Phase 2 先建，Phase 3 复用）”的假设与仓库实际不符——Phase 2 并未创建 `shared/components/hierarchy/` 目录与 `PhaseRoute.vue`，Phase 2 使用的是 `OverviewGoalList.vue` 内联阶段列表。Phase 3 如需 `PhaseRoute`，需在本阶段新建，或继续保留 GoalDetail 现有 `.phase-roadmap`（见 §14 Q8）。

---

## 3. 当前页面现状

### 3.1 路由与数据加载

- 路由：`/goals/:goalId`（`apps/web/src/app/router.ts`，名称/路径保持不变）。
- 页面组件：`apps/web/src/modules/goals/GoalDetailView.vue`。
- 数据加载：`onMounted` 与 `watch(goalId)` 调用 `load()`，请求 `GET /goals/:goalId/overview`（131–143 行）；`watch` 时重置 `activeTab = 'overview'`（253–259 行）。
- 页面状态：`overview`、`loading`、`error`、`activeTab`（`'overview' | 'structure' | 'records' | 'acceptance'`，55 行）、`actionLoading`、`priorityDraft`、`confirm`、`acceptanceOpen/acceptanceTarget`。
- 无请求序号防竞态、无缓存、无局部刷新；每次操作成功后调用 `load()` 重新拉取整个 overview。
- `goalId` 变化时未清空 `overview`，若在同一组件实例内切换目标，存在旧 overview 短暂与新 `goalId` 混用的风险（见 §10 R-08）。

### 3.2 页面区域（模板 263–716 行）

| 区域 | 行号 | 现状 |
| --- | --- | --- |
| 返回链接 | 265 | `<RouterLink to="/goals" class="back-link">返回目标列表</RouterLink>`；**无面包屑** |
| 错误 / 首屏加载 | 267–270 | `ErrorBlock` 重试；`loading && !overview` 显示 `LoadingBlock` |
| 目标头 `.goal-header` | 272–344 | 自定义 header（未使用 `PageHeader`）：状态 badge、优先级 badge、已删除 badge、eyebrow「Goal workspace / 目标详情」、`h1.page-title` 标题、描述、起止日期、当前正式版本、更新时间；右侧操作：编辑 Working Plan、审查整个 WorkPlan、AI 辅助、版本历史、`<details>` 更多操作（暂停目标、恢复目标、终止目标、软删除目标） |
| 未提交草稿提示 | 346–349 | `overview.workspace.hasUncommittedChanges` 时显示提示与「审阅并提交」 |
| 下一步行动卡 | 351–362 | 由 `nextAction` computed（80–129 行）驱动，按 Goal 状态 / 当前阶段状态 / 无阶段目标分支输出文案与按钮；`prerequisites` 在 106、123–124 行使用 |
| 事实卡网格 `.goal-fact-grid` | 364–396 | 当前阶段、正式计划版本、当前计划任务完成数（`completedTaskCount / tasks.length`，仅事实展示）、目标优先级下拉（`PATCH /goals/:id/runtime`） |
| Tabs | 398–403 | 概览 / 阶段与任务（计数 `phases.length \|\| tasks.length`）/ 行动与反馈（计数 `recentRecords.length`）/ 目标验收（计数 `goalAcceptances.length`）；无 `?tab=` 深链 |
| 概览 Tab | 405–508 | 左：目标正式定义（预期结果、整体完成标准）+ 目标推进（有阶段：`acceptedPhases/totalPhases` 进度条 + `.phase-roadmap` 阶段路线；无阶段：任务完成清单 chips）；右：Working Plan 状态、阶段概览列表（`.side-phase-list`） |
| 阶段与任务 Tab | 510–583 | **核心现状**：有阶段时渲染阶段卡片列表 `.phase-card`（518–548 行，含阶段详情链接、开始/暂停/执行阶段验收/恢复/重新打开按钮），其下独立渲染「当前正式计划任务」表格 `.data-table`（555–582 行），列为任务、所属阶段、生命周期、优先级、最近安排、查看；无阶段时显示提示条（550–553 行）但仍渲染同一任务表格 |
| 行动与反馈 Tab | 585–627 | 最近执行记录 `overview.recentRecords`（最多 8 条）与最近反馈 `overview.recentFeedbacks`（最多 5 条）；记录行只有 `taskTitle` 链接到记录详情（`/records/:id`），阶段名为文本；底部「查看全部行动记录」→ `/records` |
| 目标验收 Tab | 629–691 | 左侧目标验收卡：申请进入待验收按钮、`prerequisites.met/reasons` 展示（640–657 行）、完成标准；右侧目标验收历史 `overview.goalAcceptances` |
| 弹窗 | 694–714 | `AcceptanceModal`（支持 phase/goal）+ `ConfirmDialog`（终止/软删除目标） |
| 样式 | 718–1309 | scoped CSS；响应式断点 `max-width: 1100px`（事实卡两列）、`720px`（头部操作换行、阶段操作去缩进）、`480px`（单列） |

### 3.3 确认的问题是否仍然存在

**确认仍然存在。** 依据：

1. 阶段以独立 `.phase-card` 卡片渲染（518–548 行），任务以独立 `.data-table` 表格渲染（555–582 行），任务行不嵌套在阶段卡内；任务仅通过「所属阶段」文本列（`task.phaseName ?? '无阶段'`，573 行）表达归属。
2. 无展开/折叠能力；阶段与任务列表均全量平铺。
3. 有阶段目标中的无阶段任务不会单独分组，只作为表格中的一行显示「无阶段」（573 行）；`FRONTEND_GAP_ANALYSIS.md` 第 161 行已记录该差距。
4. 空阶段没有显式空状态文案：阶段卡只显示 `0 / 0 项必要任务完成`（535 行），下方仍可点击开始/查看；阶段内是否为空需进入阶段详情才能明确看到「这个阶段还没有任务」。
5. 目标级操作位于目标头与更多菜单，阶段级操作位于阶段卡；目标验收位于独立 Tab。结构改造时这些入口必须保留。
6. 页面无面包屑，只有返回链接（265 行）；未使用 `PageHeader`（`FRONTEND_GAP_ANALYSIS.md` 第 61、153 行）。
7. Tab 计数口径不准确：「阶段与任务」在有阶段时显示阶段数而非任务数；「行动与反馈」显示的是最近记录条数（上限 8）而非总数。

---

## 4. Goal → Phase → Task 结构分析

### 4.1 真实数据关系

| 关系 | 真实语义（源码依据） |
| --- | --- |
| Goal → Phase | 一个目标可有 0..N 个**有效阶段**。`GoalOverview.phases` 来自 `summarizePlan` → `getEffectivePhases`（`phase-repository.ts:20-32`），只包含未移出、未软删除、非 `CANCELLED` 的阶段，按 `sequence` 升序。`hasPhases = phaseRows.length > 0`。 |
| Phase → Task | Task 的 `phaseId: string \| null`（`types.ts:97` 起）。阶段内可并行多个 Task，任务之间无顺序字段；`sequence` 仅用于阶段排序，**不是依赖**。 |
| 无阶段任务 | `validatePlanDocument`（`domain/plan.ts`）只校验「若 `phaseId` 存在则须属于当前 plan 的 phases」，不要求带阶段目标的所有任务必须归属阶段。因此**有阶段目标中也可能存在 `phaseId === null` 的当前计划任务**，必须独立分组。 |
| 孤儿阶段引用（重要） | `GoalOverview.tasks` 来自 `getCurrentPlanTasks`，只排除任务自身的 `removedFromPlanAt`、`deletedAt`、`CANCELLED`；而 `phases` 只含有效阶段。阶段被软删除或取消时不会级联删除/移出任务（`phase-service.ts` 的 `softDelete` 仅设置 `deletedAt`），因此当前计划任务可能保留 `phaseId` 指向一个**不在 `overview.phases` 中**的阶段。后端 `phaseName` 取自 `allPhaseMap`（全部阶段，`plan-service.ts:217, 244`），所以该任务会得到非空 `phaseName` 但 `phaseId` 匹配不到任何有效阶段。层级组件必须单独处理此分组，不能归入任何阶段或静默丢弃。 |
| 阶段顺序与依赖 | 无显式阶段依赖字段；`sequence` 只校验唯一、从 1 开始连续（`PHASE_SEQUENCE`）。真正的依赖字段是任务级 `TaskDetail.dependencies / dependents`（`types.ts:127-128`）与 Working Plan 的 `taskDependencies`，且后端在 `assertDependenciesCompleted` / `assertExecutionEligible`（`task-service.ts:105-141`）校验。`GoalOverview.tasks[].dependencyCount` 实际是**环境关联数量**（`plan-service.ts:224-229, 245`），不是任务依赖数，不得用于依赖展示。 |
| 阶段完成 | 阶段完成必须独立执行 `PhaseAcceptance`；`acceptPhase` 要求阶段 `PENDING_ACCEPTANCE`、阶段内有效任务非空且全部 `COMPLETED`，PASS 还需满足必需证据；FAIL 必须填写原因并回到 `ACTIVE`。`phase.progress.completedTasks/totalTasks` 只是任务计数，不是阶段验收结果。 |
| 目标完成 | 目标完成必须独立执行 `GoalAcceptance`；`acceptGoal` 要求 Goal `PENDING_ACCEPTANCE` 且 `evaluateGoalPrerequisites.met`；PASS 需完成证据；任务/阶段全部完成不会自动通过目标验收。`overview.progress` 只按已通过验收阶段数 `acceptedPhases / totalPhases` 计算。 |
| 当前阶段 | 后端推导顺序：首个 `ACTIVE` → 首个 `PENDING_ACCEPTANCE` → 首个非 `ACCEPTED` → `null`（`plan-service.ts` 的 `listGoals` 同口径；`getGoalOverview` 返回 `currentPhase`）。前端不重新推导，仅使用返回值。 |
| 任务执行模式 | `Task` / `TaskDetail` 类型与 `GoalOverview.tasks` 中均不含 once/daily/weekly 执行模式字段；任务日程通过独立 schedule API 管理（`PUT /tasks/:id/schedule`）。Phase 3 层级树不得臆造或展示执行模式。 |

### 4.2 层级展示需求与现状对照

| UI-001 §5.3 / §5.4 要求 | 当前现状 | 差距 |
| --- | --- | --- |
| Goal 为根、Phase 第二层、Task 第三层 | 阶段卡与任务表分离 | **核心差距** |
| 阶段支持展开/折叠 | 无 | 缺失 |
| 任务显示所属阶段 | 表格「所属阶段」文本列 | 改造后树内保留显式阶段归属（分组 + 文本） |
| 阶段状态明显 | 阶段卡有 `StatusBadge`、最近验收、暂停前状态 | 树阶段节点需保留等价信息 |
| 阶段依赖可理解 | 无阶段依赖数据 | 只能声明「按阶段顺序展示，不表示显式依赖」；不得画箭头（见 §14 Q1） |
| 直接进入阶段详情/任务详情 | 阶段名链接、查看按钮、任务链接 | 树节点链接保留 |
| 无阶段任务单独分组 | 仅表格列显示「无阶段」 | 需新增独立分组 |
| 空阶段明确展示 | 仅 `0 / 0` | 需新增「该阶段还没有任务」显式空状态 |
| 移动端纵向浏览 | 阶段卡 + 表格 `.data-table-wrap` 可横向滚动 | 树形纵向布局需避免横向溢出 |
| 抽取可复用组件 | 无 `hierarchy/` 组件 | 需新建 |

### 4.3 建议的层级数据模型（纯展示派生，不修改数据）

```
Goal（目标头，页面级根节点）
├── Phase 组（按 overview.phases 顺序 / sequence 升序）
│   ├── 阶段标题行：序号、阶段名（链接阶段详情）、StatusBadge、最近验收、暂停前状态、任务完成数（仅展示）、阶段操作 slot
│   ├── 展开/折叠按钮（aria-expanded）
│   ├── 任务行 × N（并行同级，不排序、不画依赖）：
│   │   标题链接任务详情、StatusBadge、优先级、计划日期/时间、显式阶段名、描述摘要
│   └── 空状态：「该阶段还没有任务」
├── 无阶段任务组（overview.tasks 中 phaseId === null，且存在时显示）
│   └── 任务行 × N
└── 未归入当前阶段的任务组（防御性：phaseId 非空但不在 overview.phases 的 id 集合中，且存在时显示）
     └── 任务行 × N（可展示 phaseName 作为「原所属阶段」提示，不伪造阶段对象）
```

- 分组规则与后端 `summarizePlan` 的 `phaseTasks = taskRows.filter(task => task.phaseId === phase.id)` 保持一致；无阶段组与孤儿组覆盖其余任务，保证 `phases` 下任务数 + 无阶段任务数 + 孤儿任务数 = `overview.tasks.length`。
- 无阶段目标（`hasPhases === false`）：不创建虚构阶段；显示「这是一个无阶段目标」说明 + 无阶段任务组（若存在孤儿任务则一并按组展示并提示）。
- 不展示 `dependencyCount`（环境关联数），不展示任务执行模式，不展示任务前置依赖（`GoalOverview` 无此字段）。
- 不在树内新增任务生命周期操作（开始/暂停/完成/取消等只存在于 TaskDetail）；树只负责展示、展开折叠、跳转与承载现有阶段操作 slot。

---

## 5. 原有操作映射表

> 说明：表中“改造后建议位置”仅描述 UI 位置与承载方式，所有操作调用的 API、状态前置条件、确认文案、业务校验均保持不变（“是否需要改变业务逻辑”均为“否”）。Phase 3 核心修改范围为 GoalDetailView；PhaseDetailView / TaskDetailView 本阶段**不修改**，列出用于完整梳理与后续 Phase 5 参考。

### 5.1 GoalDetail（Phase 3 改造对象）

| 原有功能 | 当前入口 | 改造后建议位置 | 是否需要改变业务逻辑 |
| --- | --- | --- | --- |
| 返回目标列表 | 顶部 `.back-link`（265 行） | 用 `ContextBreadcrumb`「目标 / 目标名称」替换或并列（建议替换；保留 `routes.goals()` 链接） | 否 |
| 编辑目标正式定义（标题/描述/预期结果/完成标准/日期） | 目标头「编辑 Working Plan」（289–291 行）、概览「在 Working Plan 中编辑」（414 行）、多处 Working Plan 链接；实际编辑在 `/goals/:goalId/plan` | 目标头主操作保留「编辑 Working Plan」；概览链接保留；不新增内联编辑表单 | 否 |
| 修改目标优先级 | 概览事实卡 `.select`（391–394 行）→ `PATCH /goals/:id/runtime` | 保留在概览事实卡（或目标头 meta 区，二选一，建议原位） | 否 |
| 暂停目标 | 目标头「更多操作」→「暂停目标」（305–315 行）→ `POST /goals/:id/actions {PAUSE}` | 保留目标头更多菜单；`nextAction` 中 ON_HOLD 恢复入口不变 | 否 |
| 恢复目标 | 更多菜单「恢复目标」（317–327 行）与 `nextAction`（99 行）→ `RESUME` | 保留原位 | 否 |
| 申请进入待验收 | `nextAction`（107、123 行）与目标验收 Tab（653–656 行）→ `REQUEST_ACCEPTANCE` | 保留两处入口与 `prerequisites.met` 条件 | 否 |
| 执行目标验收 | `nextAction`（102 行）与目标验收 Tab（637 行）→ `AcceptanceModal targetType="goal"` | 保留；弹窗复用 `AcceptanceModal` | 否 |
| 终止目标 | 更多菜单「终止目标」（329–336 行）→ `ConfirmDialog` → `TERMINATE` | 保留原位与确认文案 | 否 |
| 软删除目标 | 更多菜单「软删除目标」（338–340 行）→ `DELETE /goals/:id` | 保留原位；删除后跳转 `/goals` 不变 | 否 |
| 审阅未提交草稿 | 未提交提示条「审阅并提交」（346–349 行） | 保留 | 否 |
| 审查整个 WorkPlan | 目标头按钮（292–294 行）→ `/goals/:id/review` | 保留目标头操作 | 否 |
| AI 辅助 | 目标头按钮（295–297 行）→ `/goals/:id/ai` | 保留目标头操作 | 否 |
| 版本历史 | 目标头按钮（298–300 行）与 `nextAction`（93 行）→ `/goals/:id/versions` | 保留 | 否 |
| 打开 Working Plan | 目标头、提示条、概览卡、`nextAction` 多处 | 保留（至少目标头与概览卡） | 否 |
| 切换 Tab（概览/阶段与任务/行动与反馈/目标验收） | `.tabs`（398–403 行） | 保留四个 Tab 名称（至少保留「阶段与任务」「目标验收」以兼容 E2E）；可选支持 `?tab=` 深链（UI 行为，不改业务） | 否（UI 行为） |
| 查看阶段详情 | 阶段路线名（457 行）、阶段概览（499 行）、阶段卡名称与按钮（524、541 行）→ `/goals/:id/phases/:phaseId` | 树阶段节点标题链接 + 阶段操作区「查看阶段详情与验收历史」链接 | 否 |
| 开始阶段 | 阶段卡按钮（542 行，仅 `NOT_STARTED`）→ `POST /phases/:id/actions {START}` | 树阶段节点 `phase-actions` slot，保持相同 `v-if` 与禁用条件 | 否 |
| 暂停阶段 | 阶段卡按钮（543 行，仅 `ACTIVE`）→ `PAUSE` | 同上 | 否 |
| 执行阶段验收 | 阶段卡按钮（544 行，仅 `PENDING_ACCEPTANCE`）→ `AcceptanceModal targetType="phase"` | 同上 | 否 |
| 恢复阶段 / 明确恢复阶段 | 阶段卡按钮（545 行，仅 `ON_HOLD`；`statusBeforeHold === 'ACCEPTED'` 时文案「明确恢复阶段」）→ `RESUME` | 同上，保留文案分支 | 否 |
| 通过正式计划重新打开 | 阶段卡按钮（546 行，仅 `ACCEPTED`）→ `/goals/:id/plan?reopen=phaseId` | 同上 | 否 |
| 查看当前计划任务详情 | 任务表格标题链接/查看链接（572、577 行）、无阶段 chips（472 行）→ `/tasks/:taskId` | 树任务行标题链接（可保留「查看」文字链接） | 否 |
| 查看阶段任务完成计数 | 阶段卡 meta（535 行）、阶段概览（500 行）、`nextAction` 描述（113 行） | 树阶段节点展示 `phase.progress.completedTasks/totalTasks`（仅展示，不推导验收） | 否 |
| 查看最近验收结果 | 阶段卡 badge（529–531 行） | 树阶段节点保留「最近验收 PASS/FAIL」 | 否 |
| 查看暂停前状态 | 阶段卡 meta（536 行） | 树阶段节点保留 | 否 |
| 查看目标推进（阶段验收进度条） | 概览「目标推进」（439–464 行） | 保留；若新建 `PhaseRoute` 可替换 `.phase-roadmap`，否则维持现状（见 §14 Q8） | 否 |
| 查看无阶段任务清单 | 概览无阶段 `.task-check-grid`（465–479 行） | 保留（概览）；结构 Tab 中由「无阶段任务」组承载 | 否 |
| 查看 Working Plan 状态（基准版本/草稿状态/最近保存） | 概览右栏（485–493 行） | 保留 | 否 |
| 查看最近执行记录（最多 8 条）与最近反馈（最多 5 条） | 行动与反馈 Tab（585–627 行） | Phase 3 保持现状并明确「最近」口径；全量目标范围列表留待 Phase 5 | 否 |
| 查看全部行动记录 | 链接 `/records`（611 行） | 保留；若要带 `goalId` 参数，需 `RecordsView` 支持读取 query（当前不支持，见 §6.4） | 否（若仅加参数） |
| 查看目标验收前置条件与原因 | 目标验收 Tab（640–657 行） | 保留原位与文案；`prerequisites.reasons` 只用于目标验收前置条件说明 | 否 |
| 查看目标完成标准 | 概览定义卡（422–428 行）与验收 Tab（663–668 行） | 保留 | 否 |
| 查看目标验收历史 | 目标验收 Tab（672–689 行） | 保留 | 否 |
| 软删除/已删除目标提示 | 目标头「已删除 · 可恢复」badge（277 行）；恢复入口在 GoalsView | 保留 | 否 |

### 5.2 GoalsView / GoalCard（本阶段默认不修改，供核对）

| 原有功能 | 当前入口 | 改造后建议位置 | 是否需要改变业务逻辑 |
| --- | --- | --- | --- |
| 新建目标 | `PageHeader` 操作「新建目标」（163 行）→ `GoalCreateDrawer` → `POST /goals` | 保持现状；Phase 3 不修改 | 否 |
| 搜索/状态/优先级/显示已删除筛选 | 筛选栏（169–219 行），关键词 300ms 防抖，请求序号防竞态 | 保持现状 | 否 |
| 打开目标 | 卡片主链接（GoalCard 45 行） | 保持现状 | 否 |
| 移入已删除（软删除目标） | 卡片按钮（GoalCard 38–40 行）→ `ConfirmDialog` → `DELETE /goals/:id` | 保持现状 | 否 |
| 恢复目标 | 已删除卡片「恢复目标」（GoalCard 118–121 行）→ `POST /goals/:id/restore` | 保持现状 | 否 |
| 分页 | 固定 `page=1&pageSize=100`（51 行），无分页控件 | **不在 Phase 3 自动纳入**（B-07 属独立优化，见 §14 Q4） | 否 |

### 5.3 PhaseDetail（Phase 3 不修改；Phase 5 接入面包屑时保留）

| 原有功能 | 当前入口 | 改造后建议位置 | 是否需要改变业务逻辑 |
| --- | --- | --- | --- |
| 开始阶段 | 头部按钮（128 行，`NOT_STARTED`） | 保持原位 | 否 |
| 暂停阶段 | 头部按钮（129 行，`ACTIVE`） | 保持原位 | 否 |
| 执行阶段验收 | 头部按钮（130 行，`PENDING_ACCEPTANCE`）→ `AcceptanceModal` | 保持原位 | 否 |
| 恢复阶段 / 明确恢复阶段 | 头部按钮（131 行，`ON_HOLD`） | 保持原位 | 否 |
| 通过正式计划重新打开 | 头部按钮（132 行）与说明卡按钮（248 行）→ `/goals/:goalId/plan?reopen=` | 保持原位 | 否 |
| 软删除阶段 | 头部按钮（133 行）→ `ConfirmDialog` → `DELETE /phases/:id` | 保持原位 | 否 |
| 查看阶段内任务 | 任务列表「查看任务」（212 行）→ `/tasks/:id` | 保持原位 | 否 |
| 查看验收标准/必需证据/验收历史 | 页面卡片（167–242 行） | 保持原位 | 否 |
| 阶段恢复（restore） | 前端**无入口**（后端 `phase-service.ts` 有 `restore`，`PhaseDetailView` 未调用） | 本阶段不新增；登记为已知缺口，是否补入口需另行确认 | 否（不新增） |

### 5.4 TaskDetail（Phase 3 不修改；Phase 5 接入面包屑/RelatedObjectLinks 时保留）

| 原有功能 | 当前入口 | 改造后建议位置 | 是否需要改变业务逻辑 |
| --- | --- | --- | --- |
| 在 Working Plan 中修改任务定义 | 头部按钮（273 行）→ `/goals/:goalId/plan` | 保持原位 | 否 |
| 恢复任务 | 头部按钮（274 行，`deletedAt` 时）→ `POST /tasks/:id/restore` | 保持原位 | 否 |
| 软删除任务 | 头部按钮（275 行）→ `DELETE /tasks/:id` | 保持原位 | 否 |
| 开始执行 / 暂停任务 / 恢复执行 / 重置为待开始 | 生命周期区按钮（392–395 行）→ `POST /tasks/:id/actions` | 保持原位 | 否 |
| 确认整体完成 | 按钮（396 行）→ 确认弹窗 → `COMPLETE` | 保持原位 | 否 |
| 取消任务 | 按钮（397 行）→ 确认弹窗 → `CANCEL` | 保持原位 | 否 |
| 保存运行属性（优先级/预计时长） | 运行属性表单「保存运行属性」（416 行）→ `PATCH /tasks/:id/runtime` | 保持原位 | 否 |
| 创建新的日常安排 | 日程区按钮（445 行）→ `PUT /tasks/:id/schedule`（带幂等键） | 保持原位 | 否 |
| 填写执行结果（PENDING → CONFIRMED） | 执行历史「填写结果」（353 行）→ `ExecutionConfirmModal` | 保持原位 | 否 |
| 手动补录历史执行 | 执行历史按钮（330 行）→ `ManualRecordModal` | 保持原位 | 否 |
| 添加/编辑反馈 | 反馈区按钮（366、372 行）→ `FeedbackModal` | 保持原位 | 否 |
| 查看前置依赖/下游 | 「所属关系」依赖块展示 `task.dependencies` / `task.dependents` | 保持原位；Phase 3 不把依赖图加入 GoalDetail | 否 |
| 查看目标/阶段上下文 | 头部链接与「所属关系」 | 保持原位；Phase 5 可评估用 `ContextBreadcrumb`/`RelatedObjectLinks` 统一（不重建组件） | 否 |

### 5.5 TasksView / PlanEditor（Phase 3 不修改，供核对）

| 原有功能 | 当前入口 | 改造后建议位置 | 是否需要改变业务逻辑 |
| --- | --- | --- | --- |
| 任务列表查询/筛选/分页 | `TasksView.vue`（`pageSize=20`、筛选栏、分页控件） | 保持现状（Phase 4 再改造） | 否 |
| 恢复已删除任务 | 列表按钮（229 行）→ `POST /tasks/:id/restore` | 保持现状 | 否 |
| 创建/编辑任务定义、阶段定义、任务依赖、环境关联 | `PlanEditorView.vue`（Working Plan 草稿）→ 保存草稿/校验/正式提交 | 保持现状；不在 GoalDetail 新增这些编辑能力 | 否 |
| 放弃草稿、历史版本恢复、重新打开已验收阶段 | `PlanEditorView.vue` / `VersionsView.vue` | 保持现状 | 否 |

---

## 6. 数据 / API 现状

### 6.1 GoalDetail 使用的 API（均为既有接口，不新增）

| API | 用途 | 调用位置 |
| --- | --- | --- |
| `GET /goals/:goalId/overview` | 页面唯一首屏数据源（`GoalOverview`） | `GoalDetailView.vue:135` |
| `PATCH /goals/:goalId/runtime` | 修改目标优先级 | `GoalDetailView.vue:148` |
| `POST /goals/:goalId/actions` | `PAUSE` / `RESUME` / `REQUEST_ACCEPTANCE` / `TERMINATE` | `GoalDetailView.vue:161, 195` |
| `DELETE /goals/:goalId` | 软删除目标 | `GoalDetailView.vue:200` |
| `POST /phases/:phaseId/actions` | 阶段 `START` / `PAUSE` / `RESUME` | `GoalDetailView.vue:216` |
| `POST /phases/:phaseId/acceptance` | 阶段验收（`AcceptanceModal`） | `AcceptanceModal.vue` |
| `POST /goals/:goalId/acceptance` | 目标验收（`AcceptanceModal`） | `AcceptanceModal.vue` |

### 6.2 `GoalOverview` 字段与真实口径（`shared/api/types.ts:254-272`）

| 字段 | 真实来源 / 口径 | Phase 3 使用约束 |
| --- | --- | --- |
| `goal` | 目标实体（含 `status`、`priority`、`startDate/dueDate`、`completionCriteria`、`deletedAt` 等） | 仅展示；不本地推导状态 |
| `headVersion` | 当前正式 HEAD `PlanVersion` | 展示版本号；缺失时显示 `—` |
| `workspace` | `baseVersionId`、`revision`、`updatedAt`、`hasUncommittedChanges` | 仅用于草稿状态提示；**不得读取 `workspace.plan` 作为层级数据** |
| `hasPhases` | 有效阶段数 > 0 | 决定有阶段/无阶段展示 |
| `currentPhase` | 后端推导：首个 ACTIVE → 首个 PENDING_ACCEPTANCE → 首个非 ACCEPTED → null | 仅用于高亮与 `nextAction`；不在前端重算 |
| `progress` | `{ acceptedPhases, totalPhases } \| null`（仅已 PASS 阶段计数） | 仅用于阶段验收进度条；**不得用任务数/执行百分比换算** |
| `phases[]` | 有效阶段（排除 removed/deleted/CANCELLED，按 `sequence` 升序）+ `progress{completedTasks,totalTasks}` + `latestAcceptance` | 树阶段节点数据源；`progress` 仅展示任务计数，不代表阶段完成 |
| `tasks[]` | 当前正式计划任务（排除 removed/deleted/CANCELLED）+ `phaseName`（取自全部阶段）+ `dependencyCount` | 树任务节点数据源；`dependencyCount` 为环境关联数，**不是任务依赖数**，不展示 |
| `recentRecords` | 最近执行记录，**后端限制最多 8 条**（`plan-service.ts:371-376`） | 仅代表“最近”，**不得当作全部执行记录**；Tab 计数不得暗示总数 |
| `recentFeedbacks` | 最近反馈，**最多 5 条** | 仅代表“最近” |
| `goalAcceptances` | 目标验收历史（追加记录） | 完整展示于验收 Tab |
| `prerequisites` | `{ met, reasons }`，来自 `evaluateGoalPrerequisites` | **仅用于目标验收前置条件展示**（详见 §6.3） |
| `schemaVersion` / `generatedAt` | 响应元信息 | 本阶段不展示/不依赖 |

### 6.3 特别核查：`overview.prerequisites.reasons` 的真实语义

**核查结论：它是「目标验收前置条件」的检查结果，不是任务前置依赖，也不能用于 Goal → Phase → Task 层级依赖展示。**

依据：

1. **后端实现**：`apps/server/src/services/workflow.ts:32-65` 的 `evaluateGoalPrerequisites(repos, goalId)`：
   - 有有效阶段时检查：所有阶段是否 `ACCEPTED`（否则 reason：「当前正式计划仍有尚未验收通过的阶段。」）、所有当前计划任务是否 `COMPLETED`（「当前正式计划仍有尚未完成的必要任务。」）、是否存在未完成恢复流程的阶段重新打开操作（「存在尚未完成恢复流程的阶段重新打开操作。」）。
   - 无阶段时检查：是否存在当前计划任务（「无阶段目标至少需要一项当前计划任务。」）、是否全部完成（「无阶段目标仍有尚未完成的必要任务。」）。
2. **后端使用位置**：`plan-service.ts:402-405`（`getGoalOverview` 返回）、`plan-service.ts:435-440`（`goalAction` 的 `REQUEST_ACCEPTANCE` 前置校验）、`acceptance-service.ts:139`（`acceptGoal` 校验）、`workflow.ts:95`（`refreshGoalReadyForAcceptance` 刷新目标是否可进入待验收）。
3. **前端使用位置**：仅 `GoalDetailView.vue` 第 106、123–124 行（`nextAction` 分支）与第 642–653 行（目标验收 Tab 的「目标验收前置条件尚未满足」区域、列出 reasons、满足时显示「申请进入待验收」按钮）。`GoalsView`、`PhaseDetailView`、`TaskDetailView`、Overview 均未使用。
4. **与任务依赖的区别**：真正的任务前置依赖是任务级关系，存于 Working Plan 的 `taskDependencies`，在 `TaskDetail` 中返回为 `dependencies/dependents`（`types.ts:127-128`），并由 `task-service.ts:105-141` 校验。`evaluateGoalPrerequisites` 完全不读取 `taskDependencies`，也不返回具体哪个任务被阻塞。
5. **结论与约束**：
   - 可直接复用于「目标验收前置条件」展示（现状即如此），也可在概览「需要关注」中作为验收前置条件文案引用（需保持原义，不改成“阻塞任务”）。
   - **不得**据此生成 Goal→Phase→Task 依赖关系、阻塞标记、阶段依赖箭头或“哪些任务被前置条件阻塞”的结论。
   - **不得**将 reasons 文案改写成任务级依赖描述。

### 6.4 分页、N+1、重复/不一致、缓存

| 维度 | 现状与发现 |
| --- | --- |
| 分页 | `GoalOverview` 无分页，一次返回全部有效阶段与当前计划任务（规模受单个目标的正式计划约束）；`recentRecords` / `recentFeedbacks` 为固定上限的“最近”列表，不是分页接口。GoalDetail 不做记录/反馈分页。 |
| N+1 | GoalDetail 前端只有一次 overview 请求，无 N+1 请求。后端 `summarizePlan` 每个目标调用 `repos.tasks.listTaskEnvironments()` 全量读取后在内存过滤（`plan-service.ts:224-229`），属于实现层性能观察项，非前端 N+1，Phase 3 不改后端。 |
| 重复/不一致 | ① 概览 Tab 的 `.phase-roadmap`、右栏 `.side-phase-list`、结构 Tab 的 `.phase-card` 三处重复展示阶段，需保证状态/链接一致。② Tab 计数：结构 Tab 显示 `phases.length \|\| tasks.length`，有阶段时不反映任务数；行动与反馈显示 `recentRecords.length`（≤8），易被误认为总数；目标验收显示 `goalAcceptances.length`（完整）。③ `phase.progress.totalTasks` 只统计 `phaseId === phase.id` 的当前计划任务，**不含无阶段任务**；而事实卡「当前计划任务」与 `overview.tasks` 包含无阶段/孤儿任务，因此各阶段任务数之和可能小于 `tasks.length`，这是口径差异而非数据错误，不得据此推导进度。④ `GoalOverview.tasks` 不含已移出/软删除/已取消任务，结构 Tab 只展示“当前正式计划”，不能代表全部历史任务；历史通过任务详情/行动记录查看。 |
| 缓存 | GoalDetail 无缓存；每次目标操作/阶段操作/验收成功后 `load()` 全量重取。返回页面会重新挂载并请求。没有跨页面共享的 overview 缓存（Overview 的 `useOverviewData` 缓存仅作用于 Overview 模块）。 |
| 请求竞态 | `load()` 无请求序号；`watch(goalId)` 触发时未清空 `overview`，快速切换 `goalId` 或并发刷新时旧响应可能覆盖新状态、旧目标数据可能短暂显示并生成指向新 `goalId` 的链接。Phase 3 建议加入请求序号与目标切换时的状态清理（纯前端数据加载修正，不改业务规则）。 |
| 记录反向定位字段 | `ExecutionRecordItem` 含 `taskId`、`taskTitle`、`goalId`、`phaseId`、`phaseName`、`phaseStatus`、`phaseSequence`（`types.ts:145-180`），数据上支持记录行展示任务/阶段链接；当前 GoalDetail 记录行只把 `taskTitle` 链接到记录详情（`/records/:id`），阶段名为纯文本。是否在 Phase 3 顺手改为对象链接属于展示增强，需确认范围（见 §14 Q6）。 |
| RecordsView query | `RecordsView.vue` 的 `applyRouteQuery()`（333–340 行）只读取 `taskId`、`batch`，不读取 `goalId`；`filters.goalId` 存在但仅由页面内下拉设置（101、398 行）。因此 Phase 3 若把「查看全部行动记录」改为 `/records?goalId=...`，**当前不会生效**，除非同步小改 `RecordsView`（超出 GoalDetail 范围，需授权）。 |

---

## 7. 推荐 UI 方案比较

### 7.1 候选方案

**方案 A：嵌套卡片（Nested Cards）**

- 结构：阶段仍为卡片；阶段卡内部嵌套任务小卡片（每任务一张小卡或网格）。
- 优点：视觉分区强，与现有 `.phase-card` 风格连续；实现直接（在阶段卡内循环任务）。
- 缺点：三层卡片边框/阴影叠加，视觉噪音大；任务多时页面极长；展开折叠需额外实现；移动端内层卡片 padding 累积导致内容区变窄；可访问性层级不如列表清晰；容易让人误以为任务卡可点击整卡。
- 成本：低–中（模板改动集中在阶段卡内）。体验：中等，长计划下较差。

**方案 B：可折叠树形列表（Collapsible Vertical Tree）——推荐**

- 结构：Goal 为页面根（目标头）；阶段为可折叠分组节点（阶段标题行 + 展开/折叠按钮 + 状态/进度/操作 slot + 连接线/缩进）；任务为缩进同级行（并行、无顺序、无依赖箭头）；无阶段任务、孤儿任务各自独立分组；空阶段显示显式空状态。
- 优点：
  - 最直接表达 Goal → Phase → Task 三层包含关系，同时不夸大任务之间的顺序或依赖（并行同级）。
  - 原生支持展开/折叠（`aria-expanded` + 条件渲染），阶段多时可控长度。
  - 纵向布局天然适配 375px 移动端，无需横向滚动；可通过减小缩进与堆叠 meta 保证可读。
  - 与现有 `WorkPlanReviewView.vue` 的纵向层级模式（`phase-stack`、`phase-node`、`task-node`）及 `OverviewGoalList.vue` 的阶段列表风格一致，降低认知成本。
  - 组件边界清晰：分组为纯函数派生，可单元测试；操作通过 slot 留在 GoalDetail，不污染展示组件。
  - 保留现有阶段操作按钮与任务链接，迁移风险可控。
- 缺点：需要新建组件与样式；层级缩进在窄屏需精心处理；E2E 选择器需更新。
- 成本：中（新建 3 个组件 + 纯函数 + 单测 + E2E 选择器更新）。
- 体验：高，信息密度与可扫描性最佳。

**方案 C：时间线式阶段分组（Timeline Groups）**

- 结构：左侧纵向时间线/序号轴贯穿所有阶段，阶段为时间线节点，任务列表挂在节点右侧/下方。
- 优点：阶段顺序感强，视觉上有“推进”叙事；适合阶段数量少的目标；移动端也可纵向。
- 缺点：容易暗示阶段之间是时间先后或严格串行依赖（实际 `sequence` 不是依赖，阶段可因暂停/重开变化）；阶段多时左侧轴线占用窄屏宽度；任务仍需要独立列表，展开折叠与空状态处理与方案 B 类似但视觉更重；与现有 WorkPlanReview 模式差异较大，需更多新样式。
- 成本：中–高。体验：中–高（叙事感强但可能误导依赖）。

### 7.2 对比表

| 维度 | A 嵌套卡片 | B 可折叠树形列表（推荐） | C 时间线式阶段分组 |
| --- | --- | --- | --- |
| 三层层级清晰度 | 中（卡片嵌套易混淆边界） | **高** | 中–高（顺序感强） |
| 任务并行语义 | 中 | **高**（同级无顺序） | 中（时间线易暗示先后） |
| 展开/折叠 | 需额外实现 | **原生适配** | 需额外实现 |
| 空阶段/无阶段/孤儿分组 | 尚可 | **清晰独立分组** | 尚可 |
| 移动端纵向浏览 | 较差（内边距累积） | **好**（可降级缩进） | 中（轴线占宽） |
| 长计划可扫描性 | 差 | **好**（可折叠） | 中 |
| 与现有 Review/Overview 一致性 | 中 | **高** | 中–低 |
| 无障碍实现 | 中 | **高**（语义列表 + disclosure 按钮） | 中 |
| 实现成本 | 低–中 | 中 | 中–高 |
| 回归风险 | 中（阶段卡结构变动） | 中（可用 slot 保留操作） | 中–高（新视觉体系） |

### 7.3 推荐结论

**推荐方案 B：可折叠树形列表，阶段节点采用轻量分组标题行（不叠加多层卡片），任务节点为缩进行。**

理由：

1. 直接满足 UI-001 §5.3/§5.4：Goal 为根、Phase 为第二层、Task 为第三层、可展开折叠、空状态与无阶段分组、阶段/任务可跳转。
2. 不画阶段依赖箭头、不排序任务，避免在缺乏依赖数据模型时误导用户（`sequence` 不是依赖，任务级依赖不在 `GoalOverview` 中）。
3. 与仓库现有纵向层级经验（`WorkPlanReviewView.vue`、`OverviewGoalList.vue`）一致，可借鉴其阶段顺序说明文案与视觉 token，但**不共享草稿数据源、不引入画布缩放**。
4. 移动端只需纵向滚动；通过媒体查询减少缩进、阶段操作换行、任务 meta 堆叠即可满足 375px 无横向溢出。
5. 组件可完全受控（props 数据 + slot 操作 + 本地折叠状态），便于单测与后续在 Phase 4/5 复用。

**不推荐**在 Phase 3 引入方案 C 的时间线视觉，也不推荐画布/缩放（UI-001 明确普通目标详情不使用自由画布）。

### 7.4 组件拆分建议

建议新增目录 `apps/web/src/shared/components/hierarchy/`：

| 文件 | 职责 | 关键约定 |
| --- | --- | --- |
| `GoalHierarchyTree.vue` | 接收 `goalId`、`phases`、`tasks`，派生分组，维护 `collapsedPhaseIds`，渲染工具栏（展开全部/折叠全部）、阶段节点、无阶段组、孤儿组、空状态 | **不发任何 API 请求、不修改 props、不实现业务计算**；分组为纯函数（可导出或独立 `hierarchyModel.ts` 便于单测） |
| `PhaseTreeNode.vue` | 渲染单个阶段标题行：展开按钮、序号、阶段名链接、`StatusBadge`、最近验收、暂停前状态、任务完成数、`phase-actions` slot、空状态 | 展开按钮 `aria-expanded` + `aria-controls`；按钮文案包含阶段名；阶段名链接 `/goals/:goalId/phases/:phaseId` |
| `TaskTreeNode.vue` | 渲染任务行：任务名链接、`StatusBadge`、优先级、计划日期/时间、显式阶段名、描述摘要（截断）、`task-extra` slot | 任务链接 `/tasks/:taskId`；不显示 `dependencyCount`、执行模式、依赖箭头 |
| `hierarchyModel.ts`（建议，或内置于 Tree 并导出） | 纯函数：`groupHierarchy(phases, tasks)` → `{ phases: [{ phase, tasks }], unphased, orphans }`；排序/计数防御 | 单测覆盖有阶段/无阶段/空阶段/孤儿 phaseId/顺序 |
| `PhaseRoute.vue`（**可选**） | 若产品确认统一概览阶段路线，新建并按 `sequence` 展示步骤、当前阶段高亮、无依赖箭头与顺序说明 | 仓库当前不存在；若创建，需同时在概览替换 `.phase-roadmap` 并保留信息等价；否则本阶段不创建 |

**设计要点**：

- 展开/折叠默认策略：建议**默认全部展开**（保证首屏可见完整层级，符合“直观看到 Goal → Phase → Task”），工具栏提供「折叠全部 / 展开全部」；折叠状态仅保存在组件本地 `Set<string>`，不持久化。是否默认折叠非当前阶段列为待确认（§14 Q2）。
- 无障碍：使用语义化 `<section>/<ul>/<li>` + 按钮 `aria-expanded`/`aria-controls`，不强行使用 `role="tree"`（避免 roving tabindex 复杂度）；折叠内容用 `v-show` 或条件渲染，按钮可键盘聚焦，`:focus-visible` 可见；若加过渡动画需遵守 `prefers-reduced-motion`。
- 不把业务动作写入组件：阶段操作通过 `phase-actions` slot 由 `GoalDetailView` 渲染现有按钮与处理函数，保证 `v-if`/禁用条件与现页面逐项一致。
- 样式：优先组件内 scoped CSS + 现有 `main.css` 变量（不修改全局 token，不修改 `MASTER.md`）；移动端断点沿用 720/480 约定。

---

## 8. 面包屑接入方案

### 8.1 `ContextBreadcrumb` 现有能力与注意点

- 文件：`apps/web/src/shared/components/ContextBreadcrumb.vue`（Phase 1 已交付，已接入 Overview/Today/Goals/Tasks/Records/Settings 等页面）。
- Props：`items: Array<{ label: string; to?: string }>`、`ariaLabel?: string`（默认「面包屑导航」）。
- 行为：过滤空 label；`<nav class="context-breadcrumb"><ol>`；非末项且有 `to` → `RouterLink.breadcrumb-link`；否则 `span.breadcrumb-current`；仅末项带 `aria-current="page"`。
- **已知注意点（Phase 1 验收提示问题 3）**：非末项如果缺少 `to`，也会套用 `.breadcrumb-current` 样式，视觉上像当前页。接入时应保证**只有末项无 `to`**；所有父级项必须提供真实路由，不能拼接不存在的路由。
- 组件 `flex-wrap`、字号约 0.82rem，适合长标题换行；若目标标题过长，可在 GoalDetail 局部样式约束截断/换行（不改共享组件行为）。

### 8.2 GoalDetail 接入方案（Phase 3 建议）

- 位置：页面顶部、目标头 `.goal-header` 之前，替换现有 `.back-link`（或保留返回链接会造成重复，建议替换）。
- Items：
  - `{ label: '目标', to: routes.goals() }`
  - `{ label: goal.title }`（末项，无 `to`）
- 使用 `routes.goals()`、`routes.goalDetail(goalId)` 等 helper，逐步替换模板中硬编码路径（符合 `FRONTEND_GAP_ANALYSIS.md` 第 74 行建议；至少本页面修改范围内使用 helper）。
- 加载/错误状态：`overview` 未加载时无法得到标题，可在加载骨架阶段不渲染面包屑（或在 `goal` 存在后渲染）；错误态不渲染错误标题。目标已软删除时仍显示标题，不提供恢复链接（恢复在 GoalsView）。
- E2E 影响：现有测试不依赖 `.back-link`（已检索 `tests/` 无「返回目标列表」/`back-link` 引用）；需保留 `.goal-header` 选择器（见 §11.6）。

### 8.3 PhaseDetail / TaskDetail 适用性评估（本阶段不实施）

| 页面 | 是否适合接入 `ContextBreadcrumb` | 建议 items | 说明 |
| --- | --- | --- | --- |
| `PhaseDetailView.vue` | **适合**。`PhaseDetail` 已返回 `goal{id,title,status}` 与阶段自身字段，父级路由真实存在 | `目标(/goals) / {goal.title}(/goals/:goalId) / {phase.name}` | 末项无 `to`；父级均有 `to`。Phase 1 报告约定详情页面包屑在 Phase 3/5 逐步接入；本阶段核心为 GoalDetail，建议 PhaseDetail/TaskDetail 留到 Phase 5，除非产品明确扩大 Phase 3 范围（§14 Q7） |
| `TaskDetailView.vue` | **适合**。`TaskDetail` 含 `goal` 与 `phase: Phase \| null` | `目标(/goals) / {goal.title}(/goals/:goalId) / [若 task.phase：{phase.name}(/goals/:goalId/phases/:phaseId)] / {task.title}` | 无阶段任务**必须跳过阶段项**，不能拼接不存在的父路由；这是 `FRONTEND_GAP_ANALYSIS.md` 第 303 行的降级要求 |

### 8.4 `RelatedObjectLinks` 适用性评估

- 现有能力：props `items: Array<{ label, to?, icon?, status?, statusLabel? }>`、`label?`、`ariaLabel?`；有 `to` 渲染 `RouterLink.related-link`，否则 `span.related-text`；可带 `StatusBadge`；纯展示、不查询数据。
- **GoalDetail**：核心层级由 `GoalHierarchyTree` 表达，**不需要**用 `RelatedObjectLinks` 重复渲染阶段/任务链接。可选场景是行动与反馈 Tab 的记录行反向定位（任务/阶段链接），但记录字段虽含 `taskId/phaseId/phaseName`，当前行仅链接到记录详情；若 Phase 3 要增强记录反向定位，需先确认范围（§14 Q6），且优先评估是否应留到 Phase 5 的目标范围记录改造，避免同一区域两次改动。
- **PhaseDetail**：适合展示「所属目标」及关联对象链接（`goal`、阶段内任务），但当前页面已有目标/任务链接，属 Phase 5 统一上下文时评估，Phase 3 不接入。
- **TaskDetail**：适合在头部/所属关系区统一展示目标、阶段链接（含状态 badge），但 Phase 5 再接入；无阶段任务只展示目标项。
- 结论：**不重建重复组件**；Phase 3 仅在 GoalDetail 接入 `ContextBreadcrumb`；`RelatedObjectLinks` 本阶段不强制接入，评估结论为“适合但非 Phase 3 必要”。

---

## 9. 业务约束和不可变边界

1. **核心业务卡片**：Goal、Phase、Task 是核心业务卡片；Execution Record 是执行事实，不是独立执行卡片。层级树只展示 Goal/Phase/Task，不新增“执行卡片”或“记录卡片”。
2. **执行模式**：Task 的 once/daily/weekly 执行模式须依据真实数据与 API 能力展示；`GoalOverview` 无该字段，Phase 3 树内**不展示执行模式**，不臆造。
3. **阶段并行**：同一阶段内多个 Task 可并行；树中任务为同级并行项，不排序、不编号、不画任务间顺序箭头。
4. **`sequence` 不是依赖**：阶段 `sequence` 仅排序与显示序号；不得用 `sequence` 推导或绘制阶段依赖。
5. **Goal 与 Phase 完成必须独立验收**：不得用任务数量、执行次数、执行百分比或阶段任务完成数推导阶段/目标完成；`phase.progress` 仅作任务计数展示；`overview.progress` 仅作已验收阶段计数。
6. **历史保留**：执行记录、正式计划历史、验收记录均为追加保存；UI 改造不得覆盖、隐藏或删除历史入口（验收历史、版本历史、记录详情）。
7. **Task ID 稳定**：不得重建已有 Task ID；GoalDetail 不提供“重建任务”能力。
8. **不覆盖运行时状态**：不得覆盖任务/阶段/目标的运行时状态、优先级、计划时间、执行记录、验收记录；层级树不发起任何写操作，阶段操作仍走原 API。
9. **Working Plan 草稿与正式计划分离**：GoalDetail 层级数据只来自 `GET /goals/:id/overview`（当前正式计划 + 运行时状态），**严禁使用 `workspace.plan` 草稿**；草稿仅通过「编辑 Working Plan / 审阅并提交」入口处理。
10. **不新增后端状态或 API**：不新增数据库字段、状态枚举、接口；不改 `shared/api/types.ts` 契约；不改 `router.ts` 路由名称/路径。
11. **`prerequisites.reasons` 不可误用**：仅表示目标验收前置条件；不得用于层级依赖、阻塞任务、阶段依赖展示。
12. **`dependencyCount` 不可误用**：它是环境关联数量，不是任务依赖数，树中不展示。
13. **`recentRecords`/`recentFeedbacks` 不是全量**：只能以“最近”语义展示；不得在 Phase 3 声称展示目标全部记录/反馈。
14. **当前正式计划范围**：`overview.phases/tasks` 不含已移出、软删除、已取消项；树标题/文案应明确“当前正式计划”，不得暗示展示全部历史任务。
15. **原有操作全部保留**：改造期间阶段操作、目标操作、验收流程、进入详情链接、Working Plan/Review/AI/版本入口逐项可达；不因结构改造移除任何入口；不在 GoalDetail 新增任务生命周期操作。
16. **不改业务逻辑**：验收流程（`AcceptanceModal`、阶段/目标验收 API）、阶段动作规则、任务执行规则、计划提交/重新打开流程均不变。
17. **设计系统**：按 B-04 以运行时 `main.css` 为准；不修改 `design-system/actionos/MASTER.md`，不擅自修改全局 token/样式；新组件优先 scoped CSS + 现有变量；移动端无横向滚动、触控目标遵循现有约定、focus 可见、支持 `prefers-reduced-motion`。
18. **F-01 至 F-10 不自动纳入**：`PHASE_2_FOLLOW_UP_ITEMS.md` 明确不自动授权；本报告仅评估直接依赖（§11.9）。
19. **审查/测试文件**：本次只读审查未改任何代码/测试；实施阶段可在授权范围内更新受影响的 E2E 选择器与新增单测，但不得删除既有业务断言或降低验收标准。

---

## 10. 主要风险

| 编号 | 风险描述 | 触发条件 | 影响范围 | 建议防护措施 | 是否阻止开始实施 |
| --- | --- | --- | --- | --- | --- |
| R-01 | 结构改造丢失原有操作入口（阶段开始/暂停/验收/恢复/重新打开、目标暂停/恢复/申请验收/目标验收/终止/软删除、Working Plan/Review/AI/版本、阶段/任务详情链接） | 替换 `.phase-card` 与 `.data-table` 时未逐项迁移按钮或 slot 条件写错 | 核心业务流程回归，用户无法推进阶段/目标 | 按 §5.1 逐项对照；`phase-actions` slot 原样保留 `v-if`/文案/处理函数；改造前清单核对 + E2E 覆盖全部操作；必要时临时保留表格视图回退（是否保留见 §14 Q2） | 否（可控，需硬性检查清单） |
| R-02 | 现有 E2E 选择器/文案失效 | 移除 `.phase-card`、`.data-table`，或修改 tab 文案「阶段与任务」、按钮名「开始阶段」「待验收」「执行目标验收」、`.goal-header` | 既有 E2E 失败，回归验证中断 | 保留 tab 文案、按钮名、`.goal-header` 类名；在实施授权内同步更新 `.phase-card`/`.data-table` 相关断言为新树选择器（`app.spec.ts:68-74, 105-107`）；不删除业务流程断言 | 否（需在实施中更新测试） |
| R-03 | 任务分组错误：无阶段任务误归入某阶段、孤儿 `phaseId` 任务丢失或误归入阶段 | 仅按 `phaseId` 分组未处理 `null` 与不在有效阶段集合中的 `phaseId`；或直接信任 `phaseName` | 用户看到错误归属或任务数量对不上 | 使用纯函数分组：`phaseTasks` + `unphased` + `orphans`；单测覆盖有阶段目标含无阶段任务、阶段被软删除/取消后的孤儿任务、空阶段；组内任务数之和 = `tasks.length` | 否（已有明确方案） |
| R-04 | 误把 `prerequisites.reasons` 当成任务依赖/阻塞展示 | 看到 reasons 文案“尚未完成的必要任务”而将其映射为任务依赖或阻塞标记 | 误导用户，违反业务约束 | 在组件与页面注释/审查清单中明确其语义；层级树不接收 `prerequisites`；仅在验收 Tab 与 `nextAction` 原义使用 | 否（已在 §6.3 明确禁止） |
| R-05 | Tab 计数误导（记录数看似总数、结构计数非任务数） | 沿用现有计数实现或把 `recentRecords.length` 标为记录总数 | 用户误以为看到全部记录/任务 | 结构 Tab 改为「x 阶段 · y 任务」或移除计数；行动与反馈计数改为不带总数的「最近」标签或移除；不伪造总数（真实总数需 Phase 5 API/查询） | 否（需产品确认口径，§14 Q3） |
| R-06 | 阶段依赖无法按 UI-001「阶段依赖必须能够理解」展示 | 规范要求与数据模型缺失冲突，实施者自行画 `sequence` 箭头 | 误导依赖关系，违反不可变边界 | 不画箭头、不造依赖；在阶段区域加说明「按正式阶段顺序展示，不表示显式依赖关系。」（沿用 `OverviewGoalList.vue` 文案）；任务级依赖留待 TaskDetail 或后续 API 评审 | 否（需产品确认，§14 Q1） |
| R-07 | 移动端横向溢出/触控目标不足/长标题溢出 | 树缩进、阶段操作按钮多、任务 meta 多列；沿用 `.data-table` 横向滚动或 `.btn-sm` 36px | 375px 体验差、无法操作 | 树采用纵向布局；≤720px 减小缩进、操作换行、任务 meta 堆叠；展开按钮与主要操作移动端 ≥44px；长文本 `min-width: 0` + 截断/换行；E2E/人工检查无横向滚动 | 否（设计阶段解决） |
| R-08 | 请求竞态/旧数据闪烁/重复刷新 | 同一组件内快速切换 `goalId`、重复点击操作、旧响应晚到 | 显示错误目标数据、链接指向错误目标 | 为 `load()` 增加请求序号守卫；`goalId` 变化时清空 `overview`/`error` 并回到加载态；操作期间沿用 `actionLoading` 禁用；不引入额外请求/缓存 | 否（小改动） |
| R-09 | 性能：单目标大量任务时一次渲染全部树节点 | 单个目标当前计划任务数百项且全部展开 | 首屏渲染变慢 | 分组与渲染使用 computed 缓存；默认折叠全部或提供折叠全部（默认策略见 §14 Q2）；本地规模下无需虚拟化；不新增请求 | 否（可观察项） |
| R-10 | 范围蔓延（GoalsView 分页、A-02 `goalNextAction` 抽取、RecordsView `goalId` query、PhaseRoute、PhaseDetail/TaskDetail 面包屑、F 项） | 实施时顺手纳入未授权事项 | 变更面扩大、回归风险与验收口径不清 | 严格限定 Phase 3 核心为 GoalDetail + hierarchy 组件 + 必要测试；上述事项逐项列为待产品确认（§14）；F-01~F-10 不自动纳入 | 否（需冻结范围） |
| R-11 | 误读阶段任务计数为完成度/进度 | 复用 `phase.progress` 绘制百分比进度条或“阶段完成 x%” | 违反“独立验收”原则 | 只显示 `completedTasks / totalTasks 项任务` 文本；不计算百分比；保留现有“任务完成不等于验收通过”文案 | 否（约束明确） |
| R-12 | 历史任务/记录缺失被误认为数据丢失 | 用户发现已移出/已删除任务不在树中 | 信任问题/误报 | 树区域文案明确“当前正式计划任务”；保留任务详情/记录详情/版本历史入口；说明历史事实独立保存；不在树中伪造历史分组 | 否（文案与范围说明） |
| R-13 | 误显示 `dependencyCount` 为依赖数量 | 直接复用字段名 | 误导依赖数量 | 不展示该字段；代码审查禁止在模板引用 `dependencyCount` | 否 |
| R-14 | 单测/E2E 覆盖不足导致折叠、空状态、孤儿分组回归 | 只做视觉改造未补测试 | 缺陷流入验收 | 新增分组纯函数单测 + 组件交互测试（`aria-expanded`、slot 操作可见、链接正确）+ E2E 更新与新增场景（§13） | 否 |

---

## 11. Phase 3 具体实施建议

### 11.1 范围建议（核心 vs 可选）

**Phase 3 核心（建议授权范围）**：

1. 新建 `shared/components/hierarchy/` 展示组件（`GoalHierarchyTree.vue`、`PhaseTreeNode.vue`、`TaskTreeNode.vue` + 分组纯函数/单测）。
2. 重构 `GoalDetailView.vue`：
   - 顶部接入 `ContextBreadcrumb`（替换 `.back-link`）；
   - 「阶段与任务」Tab 用树形层级替换「阶段卡片列表 + 独立任务表格」；
   - 保留全部原有操作、Tab 名称、目标验收流程与数据源；
   - 保留 `.goal-header`、tab 文案、按钮名称以兼容 E2E；
   - 修复本页请求竞态/目标切换状态清理（小改动）；
   - 修正 Tab 计数口径（按 §14 Q3 结论）。
3. 更新受影响的 E2E 选择器并补充层级/展开折叠/无阶段/空阶段场景（在实施授权内）。
4. 输出 Phase 3 实施报告与验收材料（按既有流程）。

**可选 / 建议不在 Phase 3 自动纳入**：

- `GoalsView.vue` / `GoalCard.vue` 分页（B-07）与卡片「下一步」：属独立优化，Phase 3 核心不依赖；需产品确认（§14 Q4）。
- `goalNextAction.ts` 抽取（A-02 / F-01）：仅在 A-02 产品定义确认后执行；若确认，要求“原样抽取、分支/文案/规则完全一致”，否则本阶段保持内联（§14 Q5）。
- `RecordsView.vue` 读取 `goalId` query 与 GoalDetail 记录 Tab 全量列表：按实施计划属 Phase 5；Phase 3 不新增请求、不声称全量（§14 Q6）。
- `PhaseRoute.vue`：仓库不存在；Phase 3 可先保留 `.phase-roadmap`，或经确认后新建并替换（§14 Q8）。
- `PhaseDetailView` / `TaskDetailView` 面包屑与 `RelatedObjectLinks`：Phase 5（§14 Q7）。
- F-01 至 F-10：不自动纳入（§11.9）。

### 11.2 页面结构设计（改造后 GoalDetail）

```
[ContextBreadcrumb：目标 / {goal.title}]
[目标头 .goal-header（保留现有内容与操作，不改变入口）]
  - 状态/优先级/已删除 badge
  - eyebrow、标题、描述、日期/版本/更新时间
  - 操作：编辑 Working Plan、审查整个 WorkPlan、AI 辅助、版本历史、更多操作（暂停/恢复/终止/软删除）
[未提交草稿提示（不变）]
[下一步行动卡 nextAction（不变，prerequisites 仅原义使用）]
[事实卡网格（当前阶段、正式计划、当前计划任务、目标优先级；不变）]
[Tabs：概览 / 阶段与任务 / 行动与反馈 / 目标验收（名称不变）]
  - 概览：目标正式定义、目标推进（进度条 + 阶段路线）、无阶段任务清单、Working Plan 状态、阶段概览（保持信息等价；是否替换 PhaseRoute 待定）
  - 阶段与任务（核心改造）：
      [无阶段目标提示（hasPhases === false 时）]
      [GoalHierarchyTree]
        - 工具栏：展开全部 / 折叠全部 + 说明「按正式阶段顺序展示，不表示显式依赖关系。」「任务在当前阶段内并行，不表示先后顺序。」
        - Phase 节点 × N（按 overview.phases 顺序）：
            展开/折叠按钮、序号、阶段名链接、StatusBadge、最近验收、暂停前状态、任务完成计数（仅展示）
            操作区（phase-actions slot）：查看阶段详情与验收历史、开始阶段、暂停阶段、执行阶段验收、恢复阶段/明确恢复阶段、通过正式计划重新打开（条件与原页面逐项一致）
            任务行 × M（并行同级）：任务名链接、StatusBadge、优先级、计划日期/时间、显式阶段名、描述摘要
            空状态：「该阶段还没有任务」
        - 无阶段任务组（存在 phaseId === null 的任务时）：「无阶段任务」+ 任务行
        - 未归入当前阶段的任务组（存在孤儿 phaseId 时）：「未归入当前阶段的任务」+ 说明 + 任务行（可显示原所属阶段名）
        - 全空状态（无阶段且无任务）：EmptyState + 打开 Working Plan
  - 行动与反馈（不变；仅计数口径按决策调整）
  - 目标验收（不变：前置条件、申请进入待验收、执行目标验收、完成标准、验收历史）
[AcceptanceModal / ConfirmDialog（不变）]
```

### 11.3 组件拆分与接口建议

- `GoalHierarchyTree.vue`
  - Props：`goalId: string`、`phases: GoalOverview['phases']`、`tasks: GoalOverview['tasks']`、`loading?: boolean`、`defaultCollapsed?: boolean`（可选，默认 false）。
  - Slots：`phase-actions`（`{ phase }`）、`task-extra`（`{ task }`，可留空）；可选 `empty`。
  - 本地状态：`collapsedPhaseIds: Set<string>`（响应式 `ref(new Set())` 或 `reactive`）；提供 `togglePhase`、`expandAll`、`collapseAll`；不持久化。
  - 不发起请求、不修改 props、不调用 `router`（链接由子节点渲染 `RouterLink` 或由父传入，遵循现有组件风格）。
- `PhaseTreeNode.vue`
  - Props：`goalId`、`phase`（含 `progress`/`latestAcceptance`）、`tasks`、`collapsed`、`emptyText?`。
  - Emits：`toggle`。
  - Slots：`actions`（由 Tree 转发 `phase-actions`）、`task-extra`。
  - 链接：`routes.phaseDetail(goalId, phase.id)`（或模板路径，建议用 helper）。
  - 状态/验收/暂停前状态格式化复用 `phaseStatusLabel`、`acceptanceResultLabel`、`formatDateTime`。
- `TaskTreeNode.vue`
  - Props：`task`（`Task & { phaseName }`）、`showPhaseName?: boolean`（默认 true，满足“任务必须显示所属阶段”）。
  - Slots：`extra`。
  - 链接：`routes.taskDetail(task.id)`。
  - 展示字段与现有表格信息等价：标题（+ 描述截断）、所属阶段、状态、优先级、计划日期/时间、查看链接；不展示 `dependencyCount`/执行模式/依赖。
- 分组纯函数（建议导出便于单测）：
  - `groupHierarchy(phases, tasks)`：返回 `{ phaseGroups, unphasedTasks, orphanTasks }`；`phaseGroups` 顺序沿用 `phases`（API 已按 `sequence` 升序，不重新排序，避免与后端不一致）；`phaseId` 为 `null`/空归入 `unphased`；非空且不在 `phaseIds` 归入 `orphans`；防御性处理重复/空数据。
  - 断言/测试：`phaseGroups.reduce(tasks.length) + unphased.length + orphans.length === tasks.length`。

### 11.4 数据获取与加载策略

- 保持单一数据源：`GET /goals/:goalId/overview`；不新增请求、不使用 `workspace.plan`、不调用 Overview 的 `useOverviewData`（其数据与缓存口径面向总览，不应耦合）。
- `load()` 增加请求序号（如 `let latestRequestId = 0`）：仅最新请求可写入 `overview/error/loading`；`watch(goalId)` 时重置 `overview = null`、`error = ''`、`activeTab = 'overview'`，再加载。
- 操作后刷新：沿用 `await load()` 全量刷新，保证阶段状态、当前阶段、`nextAction`、`prerequisites` 与后端一致；不做乐观更新。
- 折叠状态在 `load()` 后保留（同一页面会话内用户折叠意图不因一次阶段操作刷新而重置；若阶段 ID 消失则自然忽略）。跨页面/刷新不持久化。
- 加载/错误/空状态：页面级保持 `ErrorBlock` + 重试、`LoadingBlock`；树组件可接受 `loading` 但页面级已处理时无需重复骨架；空数据使用 `EmptyState`。

### 11.5 层级展示、展开折叠与特殊分组

- **展开/折叠**：
  - 每个阶段标题行左侧（或右侧）提供 disclosure 按钮，`aria-expanded`、`aria-controls`，按钮 `aria-label` 含阶段名与动作（如「折叠阶段：阶段一」）。
  - 工具栏「展开全部 / 折叠全部」；默认全部展开（可配置）。
  - 折叠时隐藏该阶段任务行与空状态，阶段标题行保留状态/计数/操作；`phase-actions` 在折叠时仍可用（阶段操作不依赖任务列表可见）。
- **空阶段**：显示「该阶段还没有任务」提示行（可附「请到 Working Plan 添加任务并正式提交」），不隐藏阶段；保留阶段操作。
- **无阶段任务组**：存在 `phaseId === null` 的当前计划任务时显示，标题「无阶段任务」，附简短说明「这些任务不属于任何阶段，直接归属目标」；无阶段目标时与页面提示条同时存在，不创建虚构阶段。
- **孤儿任务组**：`phaseId` 非空但不在 `overview.phases` 时显示「未归入当前阶段的任务」，说明「所属阶段已不在当前有效阶段中（可能已移出、取消或软删除）」，可展示 `task.phaseName` 作为参考；不提供伪造的阶段链接。
- **任务并行语义**：任务行不编号、不排序（按 `overview.tasks` 返回顺序即可，或保持稳定顺序，不宣称先后）、不画连接箭头；区域说明写明并行。
- **阶段顺序**：按 `overview.phases` 顺序显示（后端 `sequence` 升序）；显示 `phase.sequence` 序号；加说明「按正式阶段顺序展示，不表示显式依赖关系。」（与 Overview 一致）。
- **任务信息等价**：保留原表格列信息（任务标题/描述摘要、所属阶段、生命周期状态、优先级、最近安排/计划日期时间、查看），不新增未经 API 支持的信息。

### 11.6 原有操作迁移位置与兼容性

- 目标级操作：**全部保留在目标头与更多菜单原位置**，不迁移、不改文案、不改 `v-if`（`GoalDetailView.vue:288-342`）。
- 阶段级操作：迁移到 `GoalHierarchyTree` 的 `phase-actions` slot，由 `GoalDetailView` 渲染，**逐项对照** `GoalDetailView.vue:540-547`：
  - 查看阶段详情与验收历史（始终）
  - 开始阶段（`NOT_STARTED`）
  - 暂停阶段（`ACTIVE`）
  - 执行阶段验收（`PENDING_ACCEPTANCE`）
  - 恢复阶段 / 明确恢复阶段（`ON_HOLD`，`statusBeforeHold === 'ACCEPTED'` 文案）
  - 通过正式计划重新打开（`ACCEPTED`）
  - 禁用条件沿用 `Boolean(actionLoading)`；`phaseAction`/`openPhaseAcceptance`/`openReopenPlan` 不变。
- 任务入口：树任务行标题链接与「查看」链接指向 `/tasks/:taskId`（使用 `routes.taskDetail`）；**不新增**任务生命周期按钮。
- Tab 名称保留「概览」「阶段与任务」「行动与反馈」「目标验收」；「阶段与任务」包含子串匹配 E2E；按钮名称「开始阶段」「执行阶段验收」「执行目标验收」「申请进入待验收」「恢复目标」等保持不变。
- `.goal-header`：建议保留现有 `<header class="goal-header">` 结构（不改用 `PageHeader`），避免 `.page-header` 全局样式与现有 `.goal-header` 布局冲突并保证 E2E 选择器稳定；是否统一 `PageHeader` 留待后续全局头部统一时评估。若产品要求本阶段统一 `PageHeader`，需验证 `class="goal-header"` 透传合并、`meta`/`actions` slot 与现有 CSS 的兼容性，并回归 E2E。
- 可选 `?tab=` 深链：属于 UI 行为增强（不改变业务），若实施需校验非法值回退 `overview`、切换用 `router.replace`；Overview 链接 `/goals/:id?tab=acceptance` 的启用需同步确认，本阶段非必需。

### 11.7 面包屑与路由 helper

- 在 `.goal-header` 上方加入 `<ContextBreadcrumb :items="breadcrumbItems" />`，替换 `.back-link`；`breadcrumbItems` 计算属性：`[{ label: '目标', to: routes.goals() }, { label: goal.title }]`，`goal` 为空时不渲染。
- 页面内修改到的链接（阶段详情、任务详情、Working Plan、Review、AI、版本）使用 `routes.ts` helper；`routes.ts` 已具备所需方法，无需修改。
- 不修改 `ContextBreadcrumb.vue` 本身（避免影响已接入页面）；长标题样式在 GoalDetail 局部处理（如需要）。

### 11.8 响应式设计

- 桌面（≥1024px）：树缩进清晰（如阶段标题行左对齐，任务行缩进 1.5–2rem + 纵向连接线）；阶段操作按钮在标题行下方/右侧换行排列；任务行信息横向分布。
- 平板（768px 左右）：任务 meta 可换行；阶段操作按钮允许 `flex-wrap`。
- 移动端（≤720px / 375px）：
  - 减小任务行缩进（如 0.75–1rem），连接线简化或隐藏；
  - 阶段标题行纵向堆叠（序号/名称/状态/计数），操作按钮全宽或两列换行，最小高度 ≥44px（注意 `.btn-sm` 在 ≤720px 由全局样式覆盖为 44px，但自定义 disclosure 按钮需单独保证）；
  - 任务行改为堆叠块：标题、状态/优先级、计划日期、阶段名分行；避免表格与横向滚动；
  - 长标题/描述 `overflow-wrap: anywhere` 或截断；无横向溢出；
  - 遵守 `prefers-reduced-motion`（若加折叠过渡）。
- 不修改 `main.css` 全局断点/变量；组件 scoped 样式负责局部布局。

### 11.9 与 Phase 2 后续事项（F-01 至 F-10）的直接依赖评估

| 编号 | 内容 | 与 Phase 3 是否存在直接依赖 | 结论 |
| --- | --- | --- | --- |
| F-01 | 手动指定下一步行动 | 否。属 A-02 完整交互闭环，Phase 3 层级树不依赖；`goalNextAction` 抽取仅在 A-02 确认后作为可选重构 | 不纳入 Phase 3，继续登记 |
| F-02 | 推荐任务的前置依赖就绪校验 | 否。Phase 3 不展示依赖图、不做推荐 | 不纳入 |
| F-03 | 阻塞统计数据口径 | 否。GoalDetail 无阻塞统计 | 不纳入 |
| F-04 | 忽略推荐恢复入口 | 否 | 不纳入 |
| F-05 | `.summary-retry` 触控高度 | 否。属 Overview 组件 | 不纳入（新树组件自行满足触控要求） |
| F-06 | 行内文字链接触控区域 | 弱相关（Phase 3 新树内链接也需注意触控，但 F-06 是统一规范评估） | 不纳入；Phase 3 新组件按现有移动端约定尽量保证 ≥44px 可点区域 |
| F-07 | 补充刷新/恢复推荐/异常重试 E2E | 否（Phase 3 需自行补层级相关 E2E） | 不纳入 |
| F-08 | Overview 目标列表超过 200 条分页 | 否（GoalDetail 单目标；GoalsView 分页是 B-07，不属 F-08） | 不纳入 |
| F-09 | 统一 MASTER.md 与 main.css | 间接约束：Phase 3 继续按 B-04 以 `main.css` 为准，不改 MASTER.md | 不纳入，按既有约定执行 |
| F-10 | Phase 1 导航激活与折叠按钮遗留 | 否（属 App 布局） | 不纳入 |

**结论**：F-01 至 F-10 均不构成 Phase 3 的直接前置依赖，不自动纳入 Phase 3。

### 11.10 异常状态与降级处理

| 场景 | 处理建议 |
| --- | --- |
| overview 请求失败 | 沿用 `ErrorBlock` + 重试；不渲染树 |
| 加载中 | 沿用页面级 `LoadingBlock`；目标切换时清空旧数据避免错配 |
| 目标无阶段无任务 | `EmptyState`「还没有当前计划任务」+ 打开 Working Plan；保留无阶段目标提示 |
| 目标有阶段但无任务 | 各阶段显示空状态；无阶段组不显示（无任务）；保留 `nextAction` 的检查计划提示 |
| 阶段为空 | 阶段节点保留并显示「该阶段还没有任务」 |
| 无阶段任务（有阶段目标） | 独立「无阶段任务」组 |
| 孤儿 `phaseId` | 独立「未归入当前阶段的任务」组 + 说明；不伪造阶段 |
| 目标已软删除/已终止/暂停 | 沿用现有 badge/提示与操作条件；树只展示数据 |
| 阶段处于 `ON_HOLD` / `statusBeforeHold` | 阶段节点展示状态与暂停前状态；操作按钮条件不变 |
| 最近验收为 FAIL | 展示「最近验收 未通过」badge；不改变阶段操作条件 |
| 长文本/大量任务 | 截断 + 折叠全部；computed 缓存 |
| 无障碍 | `aria-expanded`、`aria-controls`、语义列表、focus-visible、按钮可键盘操作；折叠不丢失焦点（按钮保持在标题行） |

---

## 12. 预计修改文件

### 12.1 预计新增

| 文件 | 说明 |
| --- | --- |
| `apps/web/src/shared/components/hierarchy/GoalHierarchyTree.vue` | 层级树容器：分组、折叠状态、工具栏、空状态、slot 转发 |
| `apps/web/src/shared/components/hierarchy/PhaseTreeNode.vue` | 阶段节点：标题、状态、最近验收、暂停前状态、任务计数、展开按钮、操作 slot、空状态 |
| `apps/web/src/shared/components/hierarchy/TaskTreeNode.vue` | 任务行：标题链接、状态、优先级、计划日期、显式阶段名、描述摘要 |
| `apps/web/src/shared/components/hierarchy/hierarchyModel.ts`（建议） | 纯函数分组/排序/计数（供单测与 Tree 使用；若并入 Tree 导出亦可） |
| `apps/web/src/shared/components/hierarchy/GoalHierarchyTree.spec.ts`（或同级测试） | 分组（有阶段/无阶段/空阶段/孤儿/无阶段目标）、展开折叠、slot 操作渲染、链接正确性 |
| `apps/web/src/shared/components/hierarchy/hierarchyModel.spec.ts`（若拆出） | 纯函数单测 |
| `apps/web/src/shared/components/hierarchy/PhaseRoute.vue`（**可选，仅 §14 Q8 确认后**） | 概览阶段路线（仓库当前不存在） |

### 12.2 预计修改

| 文件 | 修改内容 |
| --- | --- |
| `apps/web/src/modules/goals/GoalDetailView.vue` | 接入 `ContextBreadcrumb`；「阶段与任务」Tab 替换为 `GoalHierarchyTree` + `phase-actions` slot；保留全部目标/阶段操作与验收 Tab；请求序号/目标切换清理；Tab 计数按决策修正；使用 `routes.ts` helper；移除/保留 `.phase-card`/`.data-table` 旧结构；保留 `.goal-header` 与 tab/按钮文案 |
| `tests/e2e/app.spec.ts` | 更新依赖 `.phase-card`（69、106 行）与 `.data-table`（74 行）的选择器；保留并验证 tab/按钮/`.goal-header` 断言；新增层级/折叠/空阶段/无阶段分组/原有操作可达断言（实施授权内） |
| `tests/e2e/advanced.spec.ts` | 仅当 `.goal-header` 结构变化时调整（建议保持不变，无需修改） |
| `docs/frontend/PHASE_3_IMPLEMENTATION_REPORT.md` 等 | 实施阶段按流程产出（非本次审查） |

### 12.3 不允许修改的文件与边界

| 范围 | 不允许修改的原因 |
| --- | --- |
| `apps/server/**`（服务、仓储、路由、数据库、迁移） | 不引入新 API/状态/业务规则；本阶段纯前端 |
| `packages/schemas/**`、`packages/shared/**`（除既有类型只读引用） | 契约/校验规则不变 |
| `apps/web/src/shared/api/types.ts` | 不改 API 契约；`GoalOverview` 已满足展示需要 |
| `apps/web/src/app/router.ts`、`shared/utils/routes.ts` | 路由名称/路径不变；`routes.ts` 已满足需要 |
| `apps/web/src/modules/phases/PhaseDetailView.vue`、`AcceptanceModal.vue` | 阶段验收流程不变；PhaseDetail 面包屑留待 Phase 5 |
| `apps/web/src/modules/tasks/TaskDetailView.vue`、`TasksView.vue` | 任务执行/列表不在 Phase 3 范围 |
| `apps/web/src/modules/records/**`、`TodayView.vue`、`RecordDetailView.vue` | Phase 5 范围；不顺手改 `goalId` query |
| `apps/web/src/modules/goals/PlanEditorView.vue`、`VersionsView.vue`、`GoalsView.vue`、`GoalCard.vue` | Working Plan/版本/目标列表不在 Phase 3 核心；分页与 A-02 需单独确认 |
| `apps/web/src/modules/overview/**` | Phase 2 已验收；不修改（`OverviewGoalList` 仅作参考） |
| `design-system/actionos/MASTER.md`、`apps/web/src/assets/main.css` | 不修改设计系统文档与全局样式/token；新组件使用 scoped CSS + 现有变量 |
| `docs/frontend/FRONTEND_AUDIT.md`、`FRONTEND_GAP_ANALYSIS.md`、`FRONTEND_IMPLEMENTATION_PLAN.md`、Phase 1/2 报告与后续事项 | 历史审查/验收文档只读，不改写既有结论；本次仅新增本报告 |
| 既有共享组件（`ContextBreadcrumb.vue`、`RelatedObjectLinks.vue`、`PageHeader.vue`、`AcceptanceModal.vue` 等） | 直接复用，不重建、不重复实现 |

---

## 13. 测试与验收建议

### 13.1 单元测试（Vitest）

- **分组纯函数**（`hierarchyModel`）：
  - 有阶段目标：任务按 `phaseId` 正确归入阶段；阶段顺序与输入一致；
  - 有阶段目标含无阶段任务：进入 `unphased`，不进入任何阶段；
  - 空阶段：`tasks` 为空数组，阶段仍保留；
  - 孤儿 `phaseId`（阶段被软删除/取消/不存在）：进入 `orphans`，不丢失、不归入错误阶段；
  - 无阶段目标（`phases = []`，任务 `phaseId = null`）：全部进入 `unphased`；
  - 全空（无阶段无任务）：三组均为空；
  - 不变量：三组任务总数 === 输入 `tasks.length`；
  - 不修改输入数组/对象（无副作用）。
- **组件测试**（如现有组件测试使用 `@vue/test-utils`，按现有模式）：
  - 默认全部展开；点击折叠按钮后该阶段任务隐藏，`aria-expanded` 从 `true` 变 `false`；再次点击恢复；
  - 工具栏「折叠全部/展开全部」行为；
  - 阶段操作 slot 内容渲染、按钮可见性由父传入（组件不自行判断业务状态）；
  - 任务链接指向 `/tasks/:id`，阶段链接指向 `/goals/:goalId/phases/:phaseId`；
  - 空阶段显示「该阶段还没有任务」；无阶段组/孤儿组标题与说明；
  - 不渲染 `dependencyCount`、执行模式、依赖箭头。

### 13.2 E2E（Playwright，Chrome channel）

- **更新既有用例**（`tests/e2e/app.spec.ts`）：
  - 68–74 行：进入「阶段与任务」后，原 `.phase-card` 定位阶段与「开始阶段」按钮改为新树选择器（建议加稳定的 `data-testid` 或语义 `aria-label`/role 定位，不依赖纯样式类）；原 `.data-table` 定位任务链接改为树任务链接定位；
  - 105–107 行：阶段「待验收」断言改为树阶段节点内断言；
  - 保留 29、118、130 行 `.goal-header` 断言；119–121 行「目标验收」「执行目标验收」不变。
- **新增用例建议**：
  1. 目标详情首屏可见 Goal → Phase → Task 层级（阶段名、任务名、缩进/分组容器）；
  2. 阶段折叠/展开：点击折叠后任务链接不可见，再次展开可见；折叠全部/展开全部；
  3. 阶段详情链接、任务详情链接可跳转；
  4. 无阶段任务独立分组（可用现有测试数据或构造有阶段 + 无阶段任务的目标，需通过 Working Plan 正式提交，不伪造数据）；
  5. 空阶段显示显式空状态；
  6. 原有操作可达性回归：阶段开始/暂停/恢复/执行阶段验收/重新打开入口、目标暂停/恢复/申请进入待验收/执行目标验收/终止/软删除入口、编辑 Working Plan/审查/AI/版本入口均存在且可点击（至少断言可见与关键流程）；
  7. 面包屑可见「目标 / {title}」，点击「目标」返回 `/goals`；
  8. 移动端（375px）无横向滚动（可参考现有 E2E 是否已有 viewport 检查；若无则新增轻量断言 `document.documentElement.scrollWidth <= innerWidth`）；
  9. 验收流程回归：完整闭环用例通过（阶段验收、目标验收、失败原因必填、证据校验不变）。
- 不删除既有业务断言；选择器更新需在实施报告中逐条说明对应关系。

### 13.3 静态检查与构建

- `pnpm typecheck`、`pnpm lint`、`pnpm test`、`pnpm build`（或 `pnpm check`）全部通过；`pnpm test:e2e` 通过。
- 检查无 `workspace.plan` 被引入 GoalDetail；无 `dependencyCount` 展示；无 `prerequisites` 被传入层级组件；无新增 API 调用（diff 仅前端展示层）。

### 13.4 人工验收清单

- 375 / 768 / 1024 / 1440 宽度下：无横向滚动；阶段操作按钮不溢出；长标题/长任务名不撑破布局；触控目标可用；键盘可操作展开/折叠与链接；focus 可见。
- 对照 §5.1 操作映射表逐项点击验证（含按钮显示条件：不同阶段状态、不同目标状态）。
- 对照 UI-001 §19.2 验收项：Goal→Phase→Task 直观可见、阶段可展开折叠、可进阶段详情、可进任务详情、能识别阶段状态、不改变目标验收逻辑；阶段依赖按 §14 Q1 结论以说明文案处理，不画箭头。
- 无阶段目标、有阶段含无阶段任务、空阶段、孤儿阶段引用（可通过软删除阶段构造）场景展示正确。
- 目标验收、阶段验收、重新打开流程与改造前一致（PASS/FAIL、失败原因、证据校验、状态流转、历史记录追加）。
- Tab 计数口径符合决策；行动与反馈仍明确为“最近”，无“全部记录”误导。
- 设计系统：颜色/字体/按钮/间距使用现有变量与类；不出现 emoji 图标；不修改全局样式。

### 13.5 验收标准（建议）

1. GoalDetail「阶段与任务」不再以“阶段卡片 + 独立任务表格”分离展示，而是单一层级结构；阶段可展开/折叠；任务嵌套在所属阶段下并显式显示阶段名；无阶段任务、孤儿任务独立分组；空阶段显式展示。
2. 层级组件不发起 API 请求、不修改数据、不实现业务计算；分组纯函数有单测。
3. §5.1 所有原有操作在改造后可达且行为不变；目标/阶段验收流程、重新打开流程、任务执行流程无回归。
4. 未新增后端 API/状态/数据库变更；未使用 `workspace.plan`；未将 `prerequisites.reasons` 用作依赖；未展示 `dependencyCount`；未用任务数推导完成；未把 `recentRecords` 当全量。
5. 面包屑接入 GoalDetail，父级路由真实，末项无 `to`；未重建共享组件。
6. 响应式与无障碍检查通过；E2E 更新与新增场景通过；`pnpm check` 通过。

---

## 14. 待产品负责人决定的问题

> 以下问题需在 Phase 3 实施前或实施中确认；未确认前，建议按“推荐选项”执行或保持现状，不擅自扩大范围。

| 编号 | 问题 | 可选项 | 建议 |
| --- | --- | --- | --- |
| Q1 | UI-001 要求「阶段依赖必须能够理解 / 识别阶段依赖」，但当前数据模型**没有阶段依赖字段**（`sequence` 仅排序，任务级 `taskDependencies` 不在 `GoalOverview` 中）。Phase 3 如何满足？ | A. 不画依赖箭头，阶段区域展示说明「按正式阶段顺序展示，不表示显式依赖关系」，任务级依赖保留在 TaskDetail；B. 在树中展示任务级依赖（需扩展 API/数据，超出 Phase 3 禁止新增 API 边界）；C. 另立阶段依赖功能需求 | **推荐 A**：不新增 API、不误导；B/C 需单独评审与授权 |
| Q2 | 树默认展开/折叠策略；是否保留临时「表格视图」回退开关？ | A. 默认全部展开 + 工具栏折叠全部/展开全部，不保留表格视图；B. 默认仅展开当前阶段；C. 默认树形 + 临时表格视图切换（待验证后移除） | **推荐 A**（最直观看到层级；减少两套视图维护）；若担心回归可选 C 作为过渡，但需明确移除条件 |
| Q3 | Tab 计数口径：当前「阶段与任务」显示 `phases.length \|\| tasks.length`、「行动与反馈」显示 `recentRecords.length`（≤8）易误导。 | A. 结构 Tab 显示「x 阶段 · y 任务」；行动与反馈不显示总数（或显示「最近」标签），不伪造总数；B. 全部移除计数；C. 引入额外请求获取真实记录总数（需新请求/API，不建议） | **推荐 A**：只使用 `GoalOverview` 已有真实数据，不新增请求；全量记录总数留待 Phase 5 |
| Q4 | 是否把 `GoalsView` 分页（B-07）与 `GoalCard`「下一步」纳入 Phase 3？ | A. 不纳入，Phase 3 仅 GoalDetail；B. 纳入 GoalsView 分页；C. 同时纳入 A-02 卡片下一步（需 A-02 确认） | **推荐 A**：保持 Phase 3 聚焦 GoalDetail；分页/卡片优化单独排期 |
| Q5 | 是否在 Phase 3 抽取 `goalNextAction.ts`（A-02 / F-01）？ | A. 不抽取，保持 `GoalDetailView` 内联；B. 原样抽取为纯函数（输出/分支/文案完全一致，不改业务）；C. 按 A-02 新定义重写（需产品先定义） | **推荐 A**（避免范围扩大）；若团队需要复用，选 B，但不得改变行为；C 需 A-02 确认，不自动纳入 |
| Q6 | 行动与反馈 Tab：Phase 3 是否只保留“最近”展示？是否把「查看全部行动记录」改为带 `goalId` 的链接？是否增强记录行反向定位（任务/阶段链接）？ | A. Phase 3 保持现状，全量/筛选/确认与记录行增强留待 Phase 5；B. Phase 3 仅小改 `RecordsView` 读取 `goalId` query 并加链接（跨模块小改动）；C. 同时在 GoalDetail 记录行加任务/阶段链接（`RelatedObjectLinks` 或 `RouterLink`） | **推荐 A**（严格聚焦；当前 `RecordsView` 不读 `goalId` query，B 需额外授权；记录行增强与 Phase 5 全量记录改造同区，避免重复改动）。若产品希望 Phase 3 就有入口，选 B 并明确 `RecordsView` 改动范围 |
| Q7 | `ContextBreadcrumb` 是否仅接入 GoalDetail，还是同时接入 PhaseDetail / TaskDetail？`RelatedObjectLinks` 是否本阶段接入？ | A. 仅 GoalDetail 接入 `ContextBreadcrumb`；PhaseDetail/TaskDetail 与 `RelatedObjectLinks` 留 Phase 5（符合 Phase 1 报告约定）；B. Phase 3 同时接入三页面包屑；C. 同时接入 `RelatedObjectLinks` | **推荐 A**：控制回归面；PhaseDetail/TaskDetail 已评估适合接入，Phase 5 统一处理 |
| Q8 | 概览 Tab 的阶段路线是否新建 `PhaseRoute.vue` 替换 `.phase-roadmap`？ | A. Phase 3 暂不新建，保留现有 `.phase-roadmap`（信息等价）；B. 新建 `PhaseRoute.vue` 并替换（需新增组件、测试，且实施计划原假设“Phase 2 已建”不成立）；C. 新建但仅用于 GoalDetail，后续 Phase 6 再统一 Review/Overview | **推荐 A**：Phase 3 核心是层级树；若设计规范要求统一阶段路线组件，选 B 并纳入文件清单与测试范围 |
| Q9 | 现有 E2E 依赖 `.phase-card`、`.data-table`，Phase 3 改造会改变 DOM。是否授权在 Phase 3 更新这些 E2E 选择器并新增层级场景？ | A. 授权更新受影响选择器 + 新增场景（保留原业务断言与 `.goal-header`/tab/按钮名）；B. 要求保留 `.phase-card`/`.data-table` 类名作为兼容钩子，不改旧测试 | **推荐 A**（同时保留稳定语义定位，避免样式类耦合）；若测试冻结，需选 B 并接受旧类名残留 |
| Q10 | 树中是否展示任务执行模式（once/daily/weekly）或任务前置依赖？ | A. 均不展示（`GoalOverview` 无字段，不造数据）；B. 后续扩展 API 后展示；C. 由前端调用 TaskDetail 补数据（N+1/额外请求，不建议） | **推荐 A**：本阶段不展示、不新增请求；如需展示需另行设计 API |
| Q11 | 历史任务（已移出/软删除/已取消）是否需要在 GoalDetail 层级中展示？ | A. 不展示，树只展示“当前正式计划”，文案明确，历史通过任务详情/记录/版本查看；B. 增加“历史/已移出”折叠分组（需扩展 overview 或额外 API） | **推荐 A**：`GoalOverview` 只返回当前计划任务；B 需 API 变更，超出边界 |
| Q12 | 目标头是否保持自定义 `.goal-header`，还是本阶段统一为 `PageHeader`？ | A. 保持 `.goal-header`（降低 CSS/E2E 风险）；B. 改用 `PageHeader`（需验证样式冲突与 E2E，`class="goal-header"` 可合并保留选择器） | **推荐 A**：Phase 3 聚焦层级；头部统一可在后续全局页面头部治理时处理 |

---

## 15. 审查结论

**审查结论：READY WITH CONDITIONS（有条件就绪）**

### 15.1 结论依据

1. **数据与能力足够**：`GET /goals/:goalId/overview` 已返回 `phases`（有效阶段 + 任务计数 + 最近验收）、`tasks`（当前计划任务 + `phaseId`/`phaseName`）、`currentPhase`、`progress`、`prerequisites` 等层级展示所需全部字段；无需新增 API、数据库或后端状态即可实现 Goal → Phase → Task 层级、展开折叠、空状态、无阶段分组与孤儿分组。
2. **问题确认**：当前 GoalDetail 仍为「阶段卡片 `.phase-card` + 独立任务表格 `.data-table`」分离结构（`GoalDetailView.vue:510-583`），无展开折叠、无无阶段独立分组（有阶段目标）、无空阶段显式提示、无面包屑；核心差距真实存在。
3. **关键语义已查实**：`overview.prerequisites.reasons` 是**目标验收前置条件**（`workflow.ts:32-65`），不是任务依赖，不能用于层级依赖展示；`dependencyCount` 是环境关联数；`sequence` 不是依赖；阶段/目标完成必须独立验收；`GoalOverview` 不含已移出/已删除/已取消任务，且任务可能引用已不在有效阶段列表中的 `phaseId`（需孤儿分组）。
4. **方案可行**：推荐方案 B（可折叠树形列表）成本中等、体验与一致性最佳；可复用现有设计变量与纵向层级经验，组件边界清晰、可单测。
5. **无阻断性缺陷**：不存在必须修改后端/API 才能开始实施的前置问题；主要风险均可通过硬性检查清单、分组纯函数、E2E 更新与范围冻结控制。

### 15.2 条件项（实施前/实施中必须满足）

1. **冻结范围**：Phase 3 核心限定为 GoalDetail + `shared/components/hierarchy/` 新组件 + 必要测试；`GoalsView` 分页、`goalNextAction` 抽取、`RecordsView` `goalId` query、`PhaseRoute`、PhaseDetail/TaskDetail 面包屑、F-01 至 F-10 均需产品负责人另行确认，不自动纳入（对应 §14 Q4/Q5/Q6/Q7/Q8）。
2. **业务边界**：不得修改后端、数据库、schema、API 契约、路由名称/路径；不得新增状态或任务生命周期操作；不得使用 `workspace.plan` 草稿作为层级数据；不得用 `prerequisites.reasons` 做依赖展示；不得展示 `dependencyCount`；不得用任务数/执行百分比推导阶段或目标完成；不得把 `recentRecords` 当全量。
3. **依赖展示口径**：按 §14 Q1 确认结果执行；默认不画阶段/任务依赖箭头，阶段区域展示「按正式阶段顺序展示，不表示显式依赖关系」说明，任务级依赖保留在 TaskDetail。
4. **操作完整保留**：按 §5.1 逐项对照保留全部原有操作与 `v-if`/文案/处理函数；保留 `.goal-header`、Tab 名称「阶段与任务」「目标验收」、关键按钮名，保证既有 E2E 业务流程可迁移；在实施授权内更新 `.phase-card`/`.data-table` 选择器并新增层级场景测试。
5. **边界数据处理**：必须实现无阶段任务独立分组、空阶段显式空状态、孤儿 `phaseId` 独立分组（不丢失、不误归入阶段）；分组纯函数单测覆盖并验证任务总数不变量。
6. **Tab 计数口径**：按 §14 Q3 确认结果修正，避免误导；行动与反馈不得暗示展示全部记录（全量留待 Phase 5）。
7. **交互与响应式**：展开/折叠具备 `aria-expanded`/`aria-controls` 与键盘可达；375px 无横向滚动；触控目标与 focus 可见；遵守 `prefers-reduced-motion`。
8. **数据加载**：保持单一 overview 请求；增加请求序号与目标切换状态清理；不引入额外请求或缓存耦合。
9. **测试与验收**：`pnpm check`（typecheck/lint/test/build）与 `pnpm test:e2e` 通过；完成 §13.4 人工验收清单；输出 Phase 3 实施报告与验收材料。
10. **待决问题**：§14 中 Q1、Q2、Q3、Q6、Q7 建议在实施前确认（其余可在实施中确认），确认结论写入 Phase 3 实施报告。

### 15.3 结论

在满足上述条件项的前提下，Phase 3 可以开始实施；若产品负责人对 Q1（阶段依赖口径）、Q3（Tab 计数）、Q6（记录范围）、Q7（面包屑范围）、Q9（E2E 更新授权）未作确认，实施方应保持现状或采用本报告“推荐选项”，不得擅自扩展范围或修改业务规则。

**本次审查到此结束。未修改任何业务代码、样式、API、数据库、测试或配置；等待产品负责人审核。**
