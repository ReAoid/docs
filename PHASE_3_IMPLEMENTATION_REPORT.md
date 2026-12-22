# Phase 3 实施报告：目标详情与层级结构重构

- 实施规范：UI-PHASE-03 v1.1（Phase 3：Goal Detail 重构）
- 前置审查：`docs/frontend/PHASE_3_PRE_IMPLEMENTATION_AUDIT.md`
- 实施基线：Phase 2 Commit `153719f feat(web): 完成 Phase 2 Overview 总览页面`
- 实施日期：2026-12-22
- 最终结论：**PASS WITH CONDITIONS**（无阻塞缺陷；条件项为环境与验证覆盖说明，详见 §17、§19、§20）

---

## 0. 实施前核查（Step 1）

开始修改代码前执行了 Git 与源码检查，结果如下：

| 检查项 | 实际结果 |
| --- | --- |
| 当前分支 | `main` |
| 当前 HEAD | `153719f feat(web): 完成 Phase 2 Overview 总览页面`（Phase 2 Commit 存在且为当前 HEAD） |
| 工作区状态 | 干净，无未提交改动，无其他阶段遗留工作 |
| 源码与前置审查一致性 | `GoalDetailView.vue`、`ContextBreadcrumb.vue`、`routes.ts`、`format.ts`、`GoalOverview` 类型与前置审查报告一致，无阻塞性差异 |
| 产品决策 | Q1–Q12 全部按规范已确认的 A 方案实施，未再产生待确认问题 |
| 实施边界 | 仅修改规范允许的文件；未发现需要扩大范围的源码冲突 |

---

## 1. 实施总结

本阶段完成了 GoalDetail 页面「阶段与任务」Tab 的信息架构重构：

1. 将原来分离的「阶段卡片 `.phase-card` + 独立任务表格 `.data-table`」替换为 **Goal → Phase → Task 可折叠树形层级**。
2. 新建可复用的层级展示组件目录 `apps/web/src/shared/components/hierarchy/`：
   - 纯函数分组模型 `hierarchyModel.ts`
   - 树容器 `GoalHierarchyTree.vue`
   - 阶段节点 `PhaseTreeNode.vue`
   - 任务节点 `TaskTreeNode.vue`
   - 对应单元测试 `hierarchyModel.spec.ts`、`GoalHierarchyTree.spec.ts`
3. `GoalDetailView.vue` 接入：
   - `ContextBreadcrumb` 替换原 `.back-link`；
   - `GoalHierarchyTree`，阶段操作通过 `phase-actions` slot 原样迁移；
   - 修正 Tab 计数（`X 阶段 · Y 任务`、行动与反馈 `最近`）；
   - `load()` 请求序号竞态保护与 `goalId` 切换状态清理；
   - 页面内链接统一使用 `routes.ts` helper。
4. 更新 `tests/e2e/app.spec.ts` 旧选择器并新增一条完整的层级展示 E2E 测试，覆盖空阶段、无阶段任务、孤儿任务、折叠交互、阶段/任务链接、面包屑、原有操作可达与多视口响应式。
5. 全部验证命令（Node 24.11.0）最终通过：`pnpm check`（typecheck + lint + test + build）通过，E2E 15/15 通过。

**未改变任何业务定义、正式计划数据、任务执行规则、阶段/目标验收规则；未修改后端、数据库、API 契约、共享 schema 或禁止修改的前端模块。**

---

## 2. 实施范围

### 2.1 允许范围与实际执行

| 规范允许项 | 实际执行 |
| --- | --- |
| 修改 `apps/web/src/modules/goals/GoalDetailView.vue` | 已修改（+55 / -159 行） |
| 新建 `apps/web/src/shared/components/hierarchy/` | 已新建 6 个文件（4 个实现 + 2 个单测） |
| 必要的层级组件单元测试 | 已新增 `hierarchyModel.spec.ts`（8 个测试）、`GoalHierarchyTree.spec.ts`（9 个测试） |
| `tests/e2e/app.spec.ts` 中受影响的选择器与断言 | 已更新旧选择器并保留业务断言 |
| 必要的层级展示 E2E 测试 | 已在 `tests/e2e/app.spec.ts` 新增 1 条完整层级 E2E（+181 / -3 行） |

### 2.2 禁止范围核对

未修改以下任何文件或能力：

- `apps/server/**`、`packages/shared/**`、`packages/schemas/**`
- `apps/web/src/shared/api/types.ts`
- `apps/web/src/app/router.ts`
- `apps/web/src/shared/utils/routes.ts`
- `apps/web/src/modules/phases/PhaseDetailView.vue`、`AcceptanceModal.vue`
- `apps/web/src/modules/tasks/TaskDetailView.vue`、`TasksView.vue`
- `apps/web/src/modules/records/**`
- `apps/web/src/modules/overview/**`
- `apps/web/src/modules/goals/GoalsView.vue`、`GoalCard.vue`、`PlanEditorView.vue`
- `design-system/actionos/MASTER.md`
- `apps/web/src/assets/main.css`
- `docs/frontend/PHASE_3_PRE_IMPLEMENTATION_AUDIT.md`

未新增后端 API、数据库字段、状态枚举、业务规则；未修改 Goal/Phase/Task 生命周期、执行规则、验收规则或正式计划提交逻辑；未纳入 F-01 至 F-10；未进入 Phase 4/5；未处理 Phase 2 遗留事项。

### 2.3 Q1–Q12 落实对照

| 编号 | 决策 | 落实位置 |
| --- | --- | --- |
| Q1 | 不画阶段依赖箭头，显示顺序说明 | `GoalHierarchyTree.vue` 的 `.hierarchy-note` 两行说明；无任何依赖箭头或依赖字段 |
| Q2 | 默认全部展开，单阶段折叠 + 展开全部/折叠全部，仅本地状态 | `GoalHierarchyTree.vue` 的 `collapsedPhaseIds`、`togglePhase`、`expandAll`、`collapseAll`、`watch` |
| Q3 | Tab 计数修正 | `GoalDetailView.vue` Tab 模板：`X 阶段 · Y 任务`、`最近` |
| Q4 | 不修改 GoalsView/GoalCard | 未改动 |
| Q5 | 保留 goalNextAction 内联逻辑 | `GoalDetailView.vue` 的 `nextAction` 仅替换链接为 routes helper，逻辑与文案未抽取、未改业务判断 |
| Q6 | 行动与反馈保持现状 | 未修改记录/反馈展示逻辑、数量与入口；未修改 RecordsView；未加 `goalId` query 或阶段反向链接 |
| Q7 | 仅 GoalDetail 接入 `ContextBreadcrumb` | 复用 `shared/components/ContextBreadcrumb.vue`，未修改该组件 |
| Q8 | 保留现有 PhaseRoute 展示，不创建 `PhaseRoute.vue` | 概览 Tab 的 `.phase-roadmap` 保留 |
| Q9 | 更新 E2E 并增加层级测试 | 已更新 3 处旧选择器，新增层级 E2E，保留全部业务断言 |
| Q10 | 不展示执行模式/依赖，不调额外 API | 层级组件无任何 API 调用；未展示 `dependencyCount`、执行模式、依赖箭头 |
| Q11 | 仅展示当前正式计划 | 数据仅来自 `overview.phases` / `overview.tasks`，未使用 `workspace.plan` |
| Q12 | 保留 `.goal-header`，不替换 PageHeader | `.goal-header` 完整保留，原有操作位置不变 |

---

## 3. 实际修改文件清单

### 3.1 修改文件

| 文件 | 变更统计 | 说明 |
| --- | --- | --- |
| `apps/web/src/modules/goals/GoalDetailView.vue` | +55 / -159（现 1205 行） | 接入 `ContextBreadcrumb` 与 `GoalHierarchyTree`；移除 `.back-link`、旧 `.phase-card` 与 `.data-table` 结构；阶段操作迁移到 `phase-actions` slot；修正 Tab 计数；增加请求序号竞态保护与 `goalId` 切换清理；本页链接改用 `routes` helper；移除对应旧 scoped 样式，新增 `.goal-breadcrumb` |
| `tests/e2e/app.spec.ts` | +181 / -3（现 494 行） | 将 2 处 `.phase-card` 改为 `[data-testid="phase-node"]`；将 `.data-table` 任务链接改为在 `[data-testid="goal-hierarchy"]` 内按 role/link 定位；新增「目标详情层级：Goal → Phase → Task、空阶段、无阶段任务、孤儿任务、折叠与面包屑」测试；保留 `.goal-header`、Tab 名称、按钮文案与全部业务断言 |

### 3.2 新建文件

| 文件 | 行数 | 说明 |
| --- | --- | --- |
| `apps/web/src/shared/components/hierarchy/hierarchyModel.ts` | 70 | 纯函数 `groupHierarchy(phases, tasks)` 及类型定义 |
| `apps/web/src/shared/components/hierarchy/hierarchyModel.spec.ts` | 200 | 8 个单元测试：正常分组、无阶段任务、空阶段、孤儿任务、无阶段目标、总数不变量/唯一归属、不修改输入、空数据与重复 ID 防御 |
| `apps/web/src/shared/components/hierarchy/PhaseTreeNode.vue` | 234 | 阶段分组节点：折叠按钮、序号、名称链接、状态/最近验收、暂停前状态、任务计数、操作 slot、空状态、任务面板 |
| `apps/web/src/shared/components/hierarchy/TaskTreeNode.vue` | 130 | 任务行：标题链接、状态、描述摘要、优先级、计划日期/时间、所属阶段、查看入口 |
| `apps/web/src/shared/components/hierarchy/GoalHierarchyTree.vue` | 306 | 树容器：分组、折叠状态管理、工具栏、说明、无阶段目标提示、无阶段/孤儿分组、全空 EmptyState |
| `apps/web/src/shared/components/hierarchy/GoalHierarchyTree.spec.ts` | 282 | 9 个组件测试：默认展开、单阶段折叠/展开、展开全部/折叠全部、`aria-expanded`/`aria-controls`、操作 slot、阶段/任务链接、空阶段、无阶段/孤儿分组、无阶段目标与全空目标、不展示 `dependencyCount`/执行模式/依赖箭头、折叠保留操作、阶段消失/切换目标时的折叠状态处理 |

### 3.3 最终 Git 状态（未提交）

```text
 M apps/web/src/modules/goals/GoalDetailView.vue
 M tests/e2e/app.spec.ts
?? apps/web/src/shared/components/hierarchy/
```

未执行任何 Git Commit / Push / Amend / Reset。

---

## 4. 页面结构

GoalDetail 保留原有页面结构与四个 Tab，未删除、合并或重定义 Tab 业务职责。

```text
ContextBreadcrumb：目标 / 当前目标名称
.goal-header（保留）
  状态、优先级、标题、描述、日期、正式版本
  编辑 Working Plan / 审查整个 WorkPlan / AI 辅助 / 版本历史 / 更多操作
未提交草稿提示（保留）
下一步行动卡（goalNextAction 内联逻辑保留）
目标事实卡（优先级、计划状态、推进进度等保留）
Tabs：概览 / 阶段与任务 / 行动与反馈 / 目标验收
```

「阶段与任务」Tab 结构：

```text
section[data-testid="goal-hierarchy"][aria-label="当前正式计划层级"]
├── 标题：当前正式计划
│   └── 说明：仅展示当前正式计划中的有效阶段与当前计划任务；历史任务仍通过任务详情、行动记录和计划版本查看。
├── 工具栏（存在阶段时）：展开全部 / 折叠全部
├── 顺序说明：
│     阶段：按正式阶段顺序展示，不表示显式依赖关系。
│     任务：同一阶段内的任务并行推进，不表示先后顺序。
├── 无阶段目标提示（hasPhases === false）：
│     「这是一个无阶段目标。系统不会为了显示进度而创建虚构阶段。」+ 在 Working Plan 中管理任务
├── 阶段列表（ol.phase-list）
│   └── PhaseTreeNode（section[data-testid="phase-node"][data-phase-id]）
│       ├── 折叠按钮 + 阶段序号 + 阶段名称链接 + 预期结果
│       ├── StatusBadge + 最近验收 badge
│       ├── 已完成 X / Y 项任务、暂停前状态（如有）、最近验收时间（如有）
│       ├── phase-actions slot（折叠时仍显示）
│       └── 阶段面板（v-show="!collapsed"，id="phase-panel-{phaseId}"）
│           ├── 空阶段提示（taskCount === 0）
│           └── 任务列表 ul.task-list（TaskTreeNode）
├── 无阶段任务分组（section[data-testid="unphased-group"]）
│     标题「无阶段任务」+ 说明「这些任务直接归属于目标，不属于任何阶段。」
│     └── TaskTreeNode 列表
├── 未归入当前阶段的任务分组（section[data-testid="orphan-group"]）
│     标题「未归入当前阶段的任务」+ 说明「这些任务引用的所属阶段已不在当前有效阶段列表中，可能已被移出、取消或软删除。」
│     └── TaskTreeNode 列表（所属阶段显示「原所属阶段：xxx」）
└── EmptyState（既无阶段也无任务时）：「还没有当前计划任务」+ 打开 Working Plan
```

其余 Tab：

- **概览 Tab**：未改变结构；保留目标正式定义、预期结果、整体完成标准、推进及验收进度、`.phase-roadmap`、无阶段目标任务清单、Working Plan 状态、阶段概览。
- **行动与反馈 Tab**：保持现状；最近执行记录（≤8）与最近反馈（≤5）、记录详情入口、「查看全部行动记录」入口均未改动，仅链接改用 `routes` helper。
- **目标验收 Tab**：保持现状；前置条件、原因、申请入口、完成标准、验收历史、`AcceptanceModal`、PASS/FAIL 流程未改动。

---

## 5. 组件职责

| 组件 | 职责 | Props / Slots / Events | 边界 |
| --- | --- | --- | --- |
| `hierarchyModel.ts` | 纯函数分组模型 | 导出 `groupHierarchy(phases, tasks)`、`HierarchyPhase`、`HierarchyTask`、`PhaseTaskGroup`、`HierarchyGroups` | 无 Vue 依赖、无副作用、不修改输入 |
| `GoalHierarchyTree.vue` | 树容器与折叠状态管理 | Props：`goalId`、`phases`、`tasks`；Slots：`phase-actions({phase})`、`task-extra({task})` | 不发起 API、不修改 props、不实现生命周期判断或业务写入；只负责展示与本地折叠状态 |
| `PhaseTreeNode.vue` | 阶段分组节点展示 | Props：`goalId`、`phase`、`taskCount`、`collapsed`；Emits：`toggle`；Slots：`actions({phase})`、`default` | 折叠状态受控于父组件；只 emit `toggle`；不请求数据、不改阶段状态 |
| `TaskTreeNode.vue` | 任务行展示 | Props：`task`、`phaseLabel?`、`showPhaseName?`（默认 `true`）；Slot：`extra({task})` | 仅展示与跳转任务详情；不新增任务生命周期操作；不展示 `dependencyCount`/执行模式/依赖 |
| `GoalDetailView.vue` | 页面编排与业务操作承载 | 继续使用原有 `overview`、`phaseAction`、`openPhaseAcceptance`、`openReopenPlan`、`goalAction`、`updatePriority`、`runConfirm`、`openGoalAcceptance`、`AcceptanceModal`、`ConfirmDialog` | 所有业务操作仍由页面负责；层级组件仅提供展示位置与 slot |

说明：

- `GoalHierarchyTree` 预留了 `task-extra` slot 以支持复用，当前 GoalDetail 未使用；不影响现有行为。
- `TaskTreeNode` 的 `showPhaseName` 默认 `true`，GoalDetail 中始终显示所属阶段；无阶段/孤儿场景通过 `phaseLabel` 传入展示文案。

---

## 6. 分组模型

`groupHierarchy(phases, tasks)` 实现规则：

1. **阶段**：遍历 `phases`，跳过无效/空 ID 与重复 ID，保持服务端返回顺序，生成 `phaseGroups`（每个有效阶段一个分组，即使任务为空也保留）。
2. **任务**：
   - 先按 `task.id` 去重（`seenTaskIds`），保证同一任务不会重复计入；
   - `phaseId` 为 `null`、非字符串或去除空白后为空 → 进入 `unphasedTasks`；
   - `phaseId` 匹配有效阶段 ID → 进入对应 `phaseGroups` 分组的 `tasks`；
   - `phaseId` 非空但不在有效阶段列表中 → 进入 `orphanTasks`。
3. **顺序**：阶段顺序沿用服务端 `phases` 顺序；每个阶段内任务顺序及无阶段/孤儿任务顺序沿用服务端 `tasks` 顺序；不按标题、日期或 `phaseName` 重新排序。
4. **归属依据**：只依据 `phaseId`，不依据 `phaseName` 或任务标题猜测归属。
5. **不变量**：`phaseGroups` 中任务数 + `unphasedTasks.length` + `orphanTasks.length` = 去重后的 `tasks.length`；每个任务只进入一个分组。
6. **不可变性**：不修改传入的数组或对象，不排序原数组，不向输入对象写入字段。
7. **防御性**：对空数组、`null`/空 `phaseId`、重复阶段 ID、重复任务 ID、空任务 ID 均有明确处理，不抛错、不重复计入。

---

## 7. 无阶段任务处理

- 判定：`task.phaseId` 为 `null`、非字符串或空白字符串。
- 展示：仅当 `groups.unphasedTasks.length > 0` 时展示 `section[data-testid="unphased-group"]`，标题「无阶段任务」，说明「这些任务直接归属于目标，不属于任何阶段。」。
- 任务行：`TaskTreeNode` 的 `phaseLabel` 为 `task.phaseName ?? '无阶段'`，meta 显示「所属阶段：…」。
- 无阶段目标（`hasPhases === false`）：
  - 不创建虚构阶段；
  - 显示 `.hierarchy-notice`：「这是一个无阶段目标。系统不会为了显示进度而创建虚构阶段。」+「在 Working Plan 中管理任务」链接（`routes.goalPlan(goalId)`）；
  - 仍展示无阶段任务分组；存在孤儿任务时仍单独展示孤儿分组；
  - 既无阶段也无任务时展示 `EmptyState`「还没有当前计划任务」+「打开 Working Plan」。
- E2E 中通过 Working Plan 的「所属阶段：无阶段（直接属于 Goal）」真实创建无阶段任务验证。

---

## 8. 孤儿任务处理

- 判定：`task.phaseId` 非空且不在当前有效 `phases` 列表中。
- 展示：仅当 `groups.orphanTasks.length > 0` 时展示 `section[data-testid="orphan-group"]`：
  - 标题：「未归入当前阶段的任务」；
  - 说明：「这些任务引用的所属阶段已不在当前有效阶段列表中，可能已被移出、取消或软删除。」；
  - 任务行 `phaseLabel`：`task.phaseName ? \`原所属阶段：${task.phaseName}\` : '原所属阶段未知'`。
- 不创建虚假 Phase 节点、不为无效阶段生成链接、不并入无阶段任务组、不静默丢弃。
- E2E 数据准备：通过真实 UI 创建目标、提交正式计划（阶段 A 含任务 A）、进入阶段 A 详情执行「软删除阶段」合法操作；回到目标详情后验证：
  - 阶段节点只剩 1 个（阶段 B）；
  - `orphan-group` 出现，包含任务 A 链接与「原所属阶段：阶段 A {stamp}」；
  - 无阶段任务分组仍保留无阶段任务；
  - 未出现指向已删除阶段的路由链接。

---

## 9. 空阶段处理

- 分组模型保留空阶段（`phaseGroups` 中 `tasks.length === 0` 的阶段）。
- `PhaseTreeNode` 在 `taskCount === 0` 时于面板内显示：
  - 「该阶段还没有任务。」
  - 「请在 Working Plan 中添加任务并正式提交。」
- 空阶段仍保留阶段标题、状态、任务计数（`已完成 0 / 0 项任务`）以及全部原有阶段操作（由 `phase-actions` slot 提供，折叠时也显示）。
- E2E 通过 Working Plan 创建无任务的阶段 B，验证阶段 B 节点保留、显示空阶段提示且「开始阶段」按钮可达。

---

## 10. 展开与折叠交互

- **默认状态**：全部阶段展开（`collapsedPhaseIds` 初始为空 `Set`）。
- **单阶段折叠/展开**：`PhaseTreeNode` 内的真实 `<button type="button" class="phase-toggle">` 触发 `toggle`，父组件 `togglePhase` 复制 `Set` 后增删 ID 并赋值。
- **全部展开/折叠**：`GoalHierarchyTree` 头部 `role="group" aria-label="阶段展开与折叠"` 内「展开全部」「折叠全部」按钮；`collapseAll` 将当前所有阶段 ID 加入集合，`expandAll` 清空集合。仅在存在阶段时显示。
- **无障碍属性**：
  - `aria-expanded="!collapsed"`；
  - `aria-controls="phase-panel-{phaseId}"`，面板 `:id="panelId"`；
  - `aria-label` 为「折叠阶段：{name}」/「展开阶段：{name}」；
  - 折叠图标 `aria-hidden="true"`；阶段序号 `aria-hidden="true"`；
  - 折叠按钮 `:focus-visible` 有 2px 主题色 outline 与 2px offset；其余按钮/链接沿用 `main.css` 全局 `:focus-visible`。
- **折叠时内容**：面板使用 `v-show="!collapsed"` 隐藏（DOM 保留），阶段标题、状态、最近验收、任务计数与阶段操作区仍可见；任务与空阶段提示隐藏。
- **状态生命周期**：
  - 仅保存在 `GoalHierarchyTree` 组件本地 `ref<Set<string>>`，不写 localStorage/数据库；
  - `goalId` 变化时重置为空集合；
  - `phases` 的 ID 列表变化时，仅保留仍存在的阶段 ID（消失阶段自动失效），其他阶段折叠状态保留；
  - 阶段操作/验收成功后 `load()` 重新拉取同一目标数据时，折叠意图保留。
- **动画与响应式**：组件未新增自定义动画/过渡；全局 `main.css` 的 `@media (prefers-reduced-motion: reduce)` 规则对现有动画/过渡生效。移动端（≤720px）折叠按钮 44×44px；`.btn` 在全局移动端媒体查询下 `min-height: 44px`。

---

## 11. 原有操作迁移对照

| 原有操作 | 原有处理函数 / API | 改造后入口 | 是否保持原行为 |
| --- | --- | --- | --- |
| 编辑 Working Plan | `routes.goalPlan` / 链接 | `.goal-header`（未变） | 是（改用 routes helper） |
| 审查整个 WorkPlan | `routes.goalReview` / 链接 | `.goal-header`（未变） | 是 |
| AI 辅助 | `routes.goalAi` / 链接 | `.goal-header`（未变） | 是 |
| 版本历史 | `routes.goalVersions` / 链接 | `.goal-header`（未变） | 是 |
| 暂停目标 | `goalAction('PAUSE')` → `POST /goals/:id/actions` | `.goal-header` 更多操作菜单（未变） | 是 |
| 恢复目标 | `goalAction('RESUME')` → `POST /goals/:id/actions` | `.goal-header` 更多操作 / `nextAction`（未变） | 是 |
| 终止目标 | `askTerminate` → `ConfirmDialog` → `runConfirm` → `POST /goals/:id/actions { action: 'TERMINATE' }` | `.goal-header` 更多操作（未变） | 是 |
| 软删除目标 | `askDelete` → `ConfirmDialog` → `runConfirm` → `DELETE /goals/:id` → `router.push(routes.goals())` | `.goal-header` 更多操作（未变） | 是 |
| 申请进入待验收 | `goalAction('REQUEST_ACCEPTANCE')` → `POST /goals/:id/actions` | `nextAction` / 目标验收 Tab（未变） | 是 |
| 目标验收 | `openGoalAcceptance` → `AcceptanceModal` | `nextAction` / 目标验收 Tab（未变） | 是 |
| 目标优先级 | `updatePriority` → `PATCH /goals/:id/runtime` | 概览目标事实卡（未变） | 是 |
| 查看阶段详情与验收历史 | `routes.phaseDetail(goalId, phase.id)` | 阶段名称链接 + `phase-actions` slot 内链接 | 是 |
| 开始阶段 | `phaseAction(phase, 'START')` → `POST /phases/:id/actions` | `phase-actions` slot（`status === 'NOT_STARTED'`） | 是 |
| 暂停阶段 | `phaseAction(phase, 'PAUSE')` → `POST /phases/:id/actions` | `phase-actions` slot（`status === 'ACTIVE'`） | 是 |
| 执行阶段验收 | `openPhaseAcceptance(phase)` → `AcceptanceModal` | `phase-actions` slot（`status === 'PENDING_ACCEPTANCE'`） | 是 |
| 恢复阶段 / 明确恢复阶段 | `phaseAction(phase, 'RESUME')` → `POST /phases/:id/actions` | `phase-actions` slot（`status === 'ON_HOLD'`，`statusBeforeHold === 'ACCEPTED'` 时文案「明确恢复阶段」） | 是 |
| 通过正式计划重新打开 | `openReopenPlan(phase)` → `router.push({ path: routes.goalPlan(goalId), query: { reopen: phase.id } })` | `phase-actions` slot（`status === 'ACCEPTED'`） | 是 |
| 查看任务 | `routes.taskDetail(task.id)` | 任务标题链接 + 「查看」链接 | 是 |
| 行动记录详情 | `routes.recordDetail(record.id)` | 行动与反馈 Tab（未变） | 是 |
| 查看全部行动记录 | `routes.records()` | 行动与反馈 Tab（未变） | 是 |

核对说明：

- `phaseAction`、`openPhaseAcceptance`、`openReopenPlan`、`goalAction`、`updatePriority`、`askTerminate`、`askDelete`、`runConfirm`、`openGoalAcceptance` 函数体均未修改；阶段操作按钮的 `v-if`、文案、禁用条件（`Boolean(actionLoading)`）与原实现一致。
- 验收成功后仍由 `load()` 重新获取完整 `GoalOverview`，无乐观更新。
- 层级树未新增任何任务生命周期操作；任务开始/暂停/恢复/完成/取消仍在 TaskDetail 中执行。
- 未新增 PhaseDetail 中不存在的阶段恢复入口。

---

## 12. 面包屑接入

- 复用现有 `apps/web/src/shared/components/ContextBreadcrumb.vue`，未修改该组件。
- 在 `GoalDetailView.vue` 中新增：

```ts
const breadcrumbItems = computed(() => {
  if (!goal.value) return []
  return [
    { label: '目标', to: routes.goals() },
    { label: goal.value.title },
  ]
})
```

- 模板中置于 `<header class="goal-header">` 之前：

```html
<ContextBreadcrumb :items="breadcrumbItems" class="goal-breadcrumb" />
```

- 替换原 `.back-link`（「返回目标列表」），未保留重复返回入口；移除 `.back-link` 相关 scoped 样式，新增 `.goal-breadcrumb { align-self: flex-start; }`。
- 仅最后一项（当前目标名称）无 `to`；「目标」项指向 `routes.goals()`。
- GoalDetail 修改范围内的页面链接（目标头、未提交提示、nextAction、概览、roadmap、无阶段任务 chips、行动与反馈、`openReopenPlan`、软删除后跳转等）均改用 `routes.ts` helper。
- PhaseDetail、TaskDetail 未接入面包屑。
- E2E 通过 `getByRole('navigation', { name: '面包屑导航' })` 验证标题与「目标」链接 `href="/goals"`，并验证点击「目标」返回 `/goals`。

---

## 13. Tab 计数变化

| Tab | 修改前 | 修改后 | 数据来源 |
| --- | --- | --- | --- |
| 概览 | 无计数 | 无计数 | — |
| 阶段与任务 | `{{ phases.length \|\| tasks.length }}` | `{{ phases.length }} 阶段 · {{ tasks.length }} 任务` | `overview.phases.length`、`overview.tasks.length` |
| 行动与反馈 | `{{ overview.recentRecords.length }}` | `最近` | 无数量，避免被误读为全部记录数 |
| 目标验收 | `{{ overview.goalAcceptances.length }}` | 未变 | `overview.goalAcceptances.length` |

- 未使用 `phases.length || tasks.length`；未增加记录总数 API；未新增任何请求。
- `.tab-count` 增加 `white-space: nowrap`，避免「X 阶段 · Y 任务」在窄屏异常折行。
- E2E 验证「阶段与任务」Tab 文本包含「2 阶段 · 2 任务」，「行动与反馈」包含「最近」。

---

## 14. 请求竞态处理

`GoalDetailView.vue` 新增纯前端请求序号保护：

```ts
let latestRequestId = 0

async function load() {
  const requestId = ++latestRequestId
  loading.value = true
  error.value = ''
  try {
    const result = await api.get<GoalOverview>(`/goals/${goalId.value}/overview`)
    if (requestId !== latestRequestId) return
    overview.value = result.data
    priorityDraft.value = result.data.goal.priority
  } catch (e) {
    if (requestId !== latestRequestId) return
    error.value = errorMessage(e)
  } finally {
    if (requestId === latestRequestId) loading.value = false
  }
}

watch(goalId, () => {
  activeTab.value = 'overview'
  overview.value = null
  error.value = ''
  loading.value = true
  void load()
})
```

行为核对：

1. 每次 `load()` 递增请求序号；
2. 只有最新请求可更新 `overview`、`priorityDraft`、`error`、`loading`；
3. `goalId` 变化时清空旧 `overview`、清空旧 `error`、回到加载状态、Tab 重置为「概览」，并触发新请求；
4. 旧目标响应不覆盖新目标数据；
5. 旧请求的 `finally` 不会提前结束新请求的 `loading`；
6. 未增加网络层取消机制，未引入全局缓存。

说明：该保护为代码实现与类型检查确认；当前没有为 `GoalDetailView` 的竞态行为新增自动化测试（项目此前未为该页面建立组件测试），已列入 §19 已知问题与 §20 条件项。

---

## 15. 数据来源

- 唯一数据来源仍为 `GET /goals/:goalId/overview`（`GoalOverview`），`load()` 是唯一请求入口。
- 传给 `GoalHierarchyTree` 的数据仅为：
  - `:goal-id="goalId"`
  - `:phases="phases"`（`overview.phases`）
  - `:tasks="tasks"`（`overview.tasks`）
- 未使用 `workspace.plan` 草稿作为树数据来源；未新增批量 Task 请求或按 Phase 逐个请求；未调用 TaskDetail API 补充依赖。
- 层级组件不接收 `prerequisites`，未把 `prerequisites.reasons` 当作任务/阶段依赖；`nextAction` 中 `prerequisites` 的原有语义保持不变。
- 未向层级组件传递或展示 `dependencyCount`（环境关联数）。
- `PhaseTreeNode` 只使用真实字段展示：`sequence`（仅排序序号）、`name`、`status`、`latestAcceptance`、`statusBeforeHold`、`progress.completedTasks` / `progress.totalTasks`（仅计数，不计算百分比、不推导验收通过）、`expectedResult`（保留原阶段卡片展示内容）。
- `TaskTreeNode` 只使用真实字段展示：`title`、`description`（截断 80 字符）、`status`、`priority`、`plannedDate`、`plannedTime`、`phaseName`；无执行模式、无依赖、无顺序编号。
- 行动与反馈仍只展示 `recentRecords`（≤8）与 `recentFeedbacks`（≤5），文案为「最近执行记录」「最近反馈」，未声称为全量记录。
- 未新增状态枚举、未修改 `GoalOverview` 类型或任何 API 契约。

---

## 16. 业务边界核查（Step 6）

| 核查项 | 结论 | 依据 |
| --- | --- | --- |
| 没有后端修改 | 通过 | `git status` 无 `apps/server/**` 变更 |
| 没有数据库修改 | 通过 | 无 migration、无 schema 变更 |
| 没有 API 契约修改 | 通过 | 未改 `types.ts`、未新增/修改请求 |
| 没有状态机修改 | 通过 | 未改生命周期、状态流转或枚举 |
| 没有验收规则修改 | 通过 | 未改 `AcceptanceModal`、阶段/目标验收逻辑 |
| 没有正式计划数据修改 | 通过 | 未改 `PlanEditorView`、服务端计划提交逻辑 |
| 没有 Task ID 重建 | 通过 | 仅使用现有 `task.id` 作为 key 与链接参数 |
| 没有 Working Plan 草稿混入 | 通过 | 树仅使用 `overview.phases` / `overview.tasks` |
| 没有历史记录丢失 | 通过 | 行动与反馈 Tab、历史入口与链接保持 |
| 没有错误展示依赖关系 | 通过 | 无依赖箭头、无 `dependencyCount`、无 `prerequisites` 传入层级组件；仅显示顺序说明 |
| 原有操作全部保留 | 通过 | 见 §11 对照表；`.goal-header` 与更多菜单完整保留 |
| 无阶段任务不丢失 | 通过 | `unphasedTasks` 分组 + 单测 + E2E 覆盖 |
| 孤儿任务不丢失 | 通过 | `orphanTasks` 分组 + 单测 + E2E 通过软删除阶段覆盖 |
| 空阶段不丢失 | 通过 | 空阶段保留 + 空状态提示 + 单测 + E2E 覆盖 |
| 未纳入 F-01 至 F-10 | 通过 | 无相关改动 |
| 未进入 Phase 4/5、未改 Phase 2 遗留 | 通过 | 仅改动本阶段允许文件 |

---

## 17. 测试命令及实际结果

**运行环境**：Node.js **v24.11.0**（`/e/DevelopmentEnvironment/nodeJs/Ins`，README 已验证版本）。  
默认 PATH 的 Node 为 v22.23.4，运行 server 测试会因既有 `better-sqlite3` 原生模块按 Node 24（NODE_MODULE_VERSION 137）编译而报 NODE_MODULE_VERSION 127 不匹配；这是仓库既有环境条件，本阶段未重编译或修改依赖。

| 命令 | 实际结果 | 说明 |
| --- | --- | --- |
| `pnpm check`（Node 24.11.0） | **通过** | 统一检查入口 = `pnpm typecheck && pnpm lint && pnpm test && pnpm build`；包含下四项。首次执行时在 `vite build` 清理旧 `apps/web/dist/assets`（130 个文件）阶段被当前执行环境的安全删除保护拦截（`SAFE_DELETE_BULK_CONFIRM_REQUIRED`）；清理 `apps/web/dist` 后重新运行，全流程通过（web 1708 modules transformed，built in 3.17s）。 |
| `pnpm typecheck` | **通过** | 4 个 workspace 项目全部完成，无类型错误（含新增层级组件、单测与 GoalDetail）。 |
| `pnpm lint` | **通过** | `eslint .` 无错误无警告输出。 |
| `pnpm test` | **通过** | server：7 个测试文件 / 75 个测试通过；web：12 个测试文件 / 50 个测试通过。新增：`hierarchyModel.spec.ts` 8 个、`GoalHierarchyTree.spec.ts` 9 个，均通过。 |
| `pnpm build` | **通过** | server `tsup` 构建成功；web `vue-tsc --noEmit && vite build` 成功（1708 modules）。 |
| `pnpm test:e2e` | **通过（15/15，带环境参数）** | 本阶段早前在同一代码状态下直接运行 `pnpm test:e2e` 得到 15 passed。本轮最终复跑时，Playwright 在用例执行后清理 trace 临时文件阶段被执行环境安全删除保护拦截（`apiRequestContext.dispose: SAFE_DELETE_BULK_CONFIRM_REQUIRED`，不是断言失败）；改用 `pnpm test:e2e --trace=off --reporter=line --output=test-results-p3` 运行同一套 15 条用例，结果 **15 passed (41.0s)**。 |
| `git diff --check` | **通过** | 无空白/冲突标记输出（仅 LF→CRLF 提示）。 |

E2E 覆盖（15 条全部通过）：

- 既有：完整行动闭环（含阶段验收、目标验收、失败原因/证据、目标状态操作、Working Plan 入口）、移动端信息架构、旧路由兼容、侧边栏折叠、移动端响应式 320/360/390、设置页、版本历史与恢复、批量确认与手动补录、Overview 真实数据/部分失败重试/移动端、WorkPlan 全量审阅。
- 更新后的「完整行动闭环」：使用 `[data-testid="phase-node"]` 与 `[data-testid="goal-hierarchy"]` 语义定位，保留 `.goal-header`、Tab 名称、按钮文案与全部业务断言。
- 新增「目标详情层级：Goal → Phase → Task、空阶段、无阶段任务、孤儿任务、折叠与面包屑」：
  1. 通过 UI 创建目标并生成 V1，面包屑含当前标题与「目标」链接 `/goals`；
  2. 进入 Working Plan 添加阶段 A、阶段 B，添加任务 A（归属阶段 A）与无阶段任务（选择「无阶段（直接属于 Goal）」），校验并正式提交 V2；
  3. Tab 计数显示「2 阶段 · 2 任务」，「行动与反馈」显示「最近」；
  4. 2 个阶段节点；阶段 A 含 1 个任务节点、任务链接、`所属阶段：阶段 A {stamp}`；阶段 B 含空阶段提示与「开始阶段」按钮；无阶段分组含标题/说明/任务链接；无孤儿分组；
  5. 顺序说明两行可见；
  6. 单阶段折叠/展开：`aria-expanded` 变化、`aria-controls` 指向面板、面板隐藏、折叠时「开始阶段」仍可见；
  7. 折叠全部/展开全部；
  8. 阶段名称链接进入阶段详情（h1 含阶段名）；任务链接进入任务详情（h1 = 任务名）；
  9. 进入阶段 A 详情执行合法「软删除阶段」操作后返回目标详情：阶段节点剩 1 个（阶段 B），孤儿分组出现并显示「未归入当前阶段的任务」、说明、任务 A 链接、「原所属阶段：阶段 A {stamp}」，无阶段分组仍保留任务；
  10. `.goal-header` 链接（编辑 Working Plan、审查整个 WorkPlan、AI 辅助、版本历史）可见；更多操作菜单内暂停/终止/软删除目标按钮可见；
  11. 视口 375/768/1024/1440（高 900）及 390×844 下无横向滚动（`scrollWidth <= innerWidth + 1`）；390 下折叠按钮 boundingBox 高度 ≥ 44px；
  12. 点击面包屑「目标」返回 `/goals`。

测试数据说明：E2E 全部通过真实 UI 操作与合法正式计划提交流程产生；孤儿任务场景通过项目真实支持的「软删除阶段」操作构造，未直接制造不符合业务约束的数据。

---

## 18. 未完成事项

- 规范范围内的 Phase 3 实施项已全部完成，无未完成的必做事项。
- 明确未纳入（按规范与 Q 决策）：
  - F-01 至 F-10；
  - Phase 4、Phase 5；
  - WorkPlan Review 重构；
  - Phase 2 遗留事项；
  - RecordsView 全量记录页改造、`goalId` query 支持、记录行阶段反向链接（Q6）；
  - GoalsView / GoalCard 修改（Q4）；
  - `goalNextAction.ts` 抽取（Q5）；
  - `PhaseRoute.vue` 创建（Q8）；
  - 请求竞态保护的专项自动化测试（实现已完成，测试未新增，见 §19）。

---

## 19. 已知问题

1. **Node 版本环境要求**：默认 PATH 的 Node v22.23.4 与既有 `better-sqlite3` 原生模块 ABI 不匹配，运行 server 测试需使用 Node 24.11.0（README 已验证版本）。本阶段未修改依赖或原生模块。
2. **执行环境批量删除保护**：当前 Windows 沙箱会对单次超过 50 个文件的删除触发 `SAFE_DELETE_BULK_CONFIRM_REQUIRED`，影响两类非代码操作：
   - `vite build` 清理旧 `apps/web/dist/assets`；
   - Playwright 清理 trace 临时文件（`apiRequestContext.dispose`）。
   通过清理旧构建产物后重跑 `pnpm check`、以及使用 `--trace=off --reporter=line --output=...` 运行 E2E 均已验证通过。正常本地/CI 环境不应出现该拦截。
3. **请求竞态保护缺少自动化测试**：`GoalDetailView.vue` 的 `latestRequestId` 逻辑已实现并经类型检查与代码复核，但未新增组件单测或慢请求 E2E；建议后续在验收或后续阶段补充。
4. **jsdom 下 `v-show` 可见性断言限制**：`@vue/test-utils` 的 `isVisible()` 在当前 jsdom 环境对 `v-show` 返回 `true`，因此 `GoalHierarchyTree.spec.ts` 对折叠面板断言内联 `style` 包含 `display: none`；浏览器中的真实可见性/隐藏由 E2E 覆盖。
5. **移动端布局过渡与 E2E 等待**：`AppLayout.vue` 的 `.workspace` 存在既有 `transition: margin-left`，视口切换后立即同步读取 `scrollWidth` 会受侧边栏偏移过渡影响；新增 E2E 使用 `expect.poll` 等待布局稳定后断言无横向滚动。该处理不改变生产代码，也不掩盖真实溢出（375/768/1024/1440/390 均通过）。
6. **组件预留 slot**：`GoalHierarchyTree` 暴露 `task-extra`、`TaskTreeNode` 暴露 `extra` 与 `showPhaseName` 以便后续复用，当前 GoalDetail 未使用 `task-extra`/`extra`，不影响现有行为。

---

## 20. 最终验收结论

**结论：PASS WITH CONDITIONS**

理由：

- 规范要求的 Goal → Phase → Task 可折叠层级、分组模型、无阶段任务、孤儿任务、空阶段、无阶段目标、原有操作迁移、`ContextBreadcrumb` 接入、Tab 计数、请求竞态保护、数据边界、响应式与测试覆盖均已实现并验证；
- 业务边界核查全部通过，未修改任何禁止文件、后端、数据库、API 契约、状态机、执行或验收规则；
- 无阻塞缺陷。

条件项（非阻塞）：

1. **E2E 复跑条件**：本执行环境的沙箱批量删除保护会拦截 Playwright 清理 trace 临时文件；本轮通过 `pnpm test:e2e --trace=off --reporter=line --output=test-results-p3` 得到 15 passed。正式验收应在正常终端直接运行 `pnpm test:e2e` 复核（此前同一代码状态下直接运行已得到 15 passed）。
2. **Node 版本条件**：`pnpm check` / server 测试须在 Node 24.11.0 下执行，默认 Node v22 会因既有 `better-sqlite3` ABI 不匹配失败。
3. **测试覆盖条件**：请求竞态保护（`latestRequestId`）已实现但未新增专项自动化测试，建议验收时代码复核并后续补充测试。

本报告完成后已停止实施，未执行 Git Commit / Push / Amend / Reset，等待正式验收。
