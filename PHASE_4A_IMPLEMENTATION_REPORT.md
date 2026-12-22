# Action OS — Phase 4A 任务中心实施报告

- 文档编号：UI-PHASE-04A-REPORT
- 版本：v1.0
- 实施日期：2026-12-22
- 实施范围：`TasksView.vue` 任务中心重构 + 有限只读 API 补充（`goalAvailable` / `phaseAvailable`）
- 当前结论：**PASS WITH CONDITIONS**（全部自动化验证通过；尚未执行独立人工目视验收，未执行 Commit/Push）

> 状态分类说明：本报告严格区分「已实现」「已测试」「已通过浏览器自动化验收」「已人工验收」「尚未验证」「明确未纳入」。未执行的事项不会描述为已完成。

---

## 1. 实施目标与范围确认（Q0–Q11 落实）

本次实施严格按照已确认的产品决策执行，未扩大范围：

| 决策 | 内容 | 落实情况 |
| --- | --- | --- |
| Q0 | 拆分 4A（TasksView）与 4B（TaskDetail + PhaseDetail）；只做 4A | 已落实：未修改 `TaskDetailView.vue`、`PhaseDetailView.vue` 及 4B 相关文件 |
| Q1 | 紧凑列表 + 全部/按目标/按阶段三视图 | 已实现 |
| Q2 | 保持 API 当前默认语义：当前计划内、未软删除、含已完成/已取消 | 已落实：未修改 `TaskRepository` 查询语义与排序 |
| Q3 | 所有筛选即时生效，关键词 300ms 防抖；取消独立「筛选」按钮，保留「清除」 | 已实现 |
| Q4 | 筛选、视图、页码同步到 URL | 已实现（`router.replace`，默认值不写入 URL） |
| Q5 | 保持最近更新排序，不加前端排序选择器，不改 `TaskRepository` 排序 | 已落实：页面仅显示「按最近更新排序」说明，无排序控件 |
| Q6 | 信息层级：生命周期、计划日期优先；优先级次级；最近执行弱化 | 已实现 |
| Q7 | 保留单条最近执行摘要，明确不代表任务完成 | 已实现，固定提示「仅代表最近一次执行事实，不代表任务完成。」 |
| Q8 | 已软删除任务直接显示恢复按钮 | 已实现 |
| Q9 | 不增加任何任务批量操作 | 已落实：无复选框、无批量按钮、无生命周期快捷操作 |
| Q10 | 独立任务中心分组模型，不复用 Phase 3 层级树 | 已实现：新增 `tasksModel.ts` 纯函数分组，未引用 `shared/components/hierarchy/**` |
| Q11 | 增加有限只读 API 字段 `goalAvailable: boolean`、`phaseAvailable: boolean \| null` | 已实现：后端仅在 `TaskService.listTasks()` 派生字段，前端按可用性控制链接 |

### 已实现能力清单

- 任务中心三视图：全部任务（紧凑列表）、按目标分组、按阶段分组；三视图共享同一份当前页数据，切换视图不额外请求。
- 统一即时筛选：关键词（300ms 防抖）、所属目标、生命周期、优先级、安排日期、包含已移出计划、包含已软删除；筛选变化页码回到第 1 页。
- 清除筛选：取消待执行关键词定时器，重置筛选与页码，仅触发一次请求。
- URL 状态同步：视图、筛选、页码与 URL query 双向同步；默认值省略；非法值回退并清理 URL；刷新/复制链接可恢复。
- 请求竞态保护：`latestRequestId` + `AbortController`；旧请求晚到不覆盖新结果；卸载时中止未完成请求并取消定时器。
- 分页：服务端分页 `pageSize=20`；筛选变化重置页码；页码越界自动回退到可用页；回退后仍无数据时停止并显示「当前页码已失效」与恢复入口；`totalPages` 至少为 1，避免循环。
- 分组：按 `goalId` 分组；按 `goalId + phaseId` 组合键分组（同名阶段不跨目标合并）；当前页分组并显示「当前页按目标/阶段分组 · 第 X / Y 页 · 共 N 项」；组内计数为本页项数。
- 任务行信息层级：生命周期状态徽标 + 优先级 + 「已移出当前计划」/「已软删除 · 可恢复」；计划日期/时间与预计时长；标题链接；目标/阶段上下文（可用时链接，不可用时降级文本）；描述或完成标准摘要（2 行截断）；单条最近执行摘要；恢复按钮（仅软删除任务）与「查看任务」链接。
- 父级降级：目标不可用时目标不生成链接并提示「目标不可用」；阶段已删除/不可访问时不生成链接并提示「所属阶段不可访问」；任务自身仍可进入详情。
- 恢复操作：调用现有 `POST /tasks/:id/restore`；成功后重新加载列表并显示准确文案；失败保留当前列表与状态并显示错误通知；不改变任务计划归属、生命周期状态、历史执行记录与快照。
- 响应式：1440×1000、1024×900、768×900、390×844、375×812 五视口；无横向滚动；≤900px 任务行上下布局；≤760px 筛选折叠为可展开区域（含 `aria-expanded`/`aria-controls`）；按钮触控高度 ≥44px；长文本换行且不溢出。
- 可访问性：视图切换按钮 `aria-pressed`；筛选折叠 `aria-expanded`/`aria-controls`；表单 `label for`；分页 `<nav aria-label="任务分页">`；分页信息 `aria-live="polite"`；分组区域与列表有可读标签；保留 `prefers-reduced-motion` 与焦点样式。

---

## 2. 实施前 Git 状态与基线

实施前执行只读 Git 检查：

- 分支：`main`
- HEAD：`38cb3dcadd3916404fdf3e11c9dc3228b69d0a90`
- `git status --short`：无输出（工作区干净）
- `git diff --stat`：无输出
- `git diff --check`：无输出

工作区满足实施前置条件，随后开始修改。

---

## 3. 最终文件清单

### 3.1 修改的文件（6 个）

| 文件 | 修改性质 |
| --- | --- |
| `apps/server/src/services/task-service.ts` | 仅 `listTasks()` 派生 `goalAvailable` / `phaseAvailable`（+6 / -2 行，净增 4 行） |
| `apps/server/test/01-goals-plans.test.ts` | 新增 4 个任务列表查询与父级可用性测试（+220 行） |
| `apps/web/src/modules/tasks/TasksView.vue` | 任务中心重构（610 行） |
| `apps/web/src/shared/api/types.ts` | `TaskListItem` 增加 `goalAvailable`、`phaseAvailable`（+2 行） |
| `tests/e2e/app.spec.ts` | `/tasks` 一级标题断言更新为「任务中心」（1 行） |
| `tests/e2e/overview.spec.ts` | 跳转任务中心后的标题断言更新为「任务中心」（1 行） |

### 3.2 新增的文件（未跟踪，待提交）

| 文件 | 行数 | 说明 |
| --- | --- | --- |
| `apps/web/src/modules/tasks/tasksModel.ts` | 338 | 筛选/URL/查询/分组/分页/摘要纯函数模块 |
| `apps/web/src/modules/tasks/components/TaskListItem.vue` | 474 | 任务列表行组件 |
| `apps/web/src/modules/tasks/components/TaskFilterBar.vue` | 384 | 受控筛选栏组件（含移动端折叠） |
| `apps/web/src/modules/tasks/components/TaskGroupList.vue` | 184 | 按目标/按阶段分组列表组件 |
| `apps/web/src/modules/tasks/tasksModel.spec.ts` | 344 | 纯函数单测（20 个用例） |
| `apps/web/src/modules/tasks/components/TaskListItem.spec.ts` | 263 | 任务行组件单测（22 个用例） |
| `apps/web/src/modules/tasks/components/TaskFilterBar.spec.ts` | 170 | 筛选栏组件单测（9 个用例） |
| `apps/web/src/modules/tasks/TasksView.spec.ts` | 675 | 页面行为、竞态、URL、分页、恢复单测（16 个用例） |
| `tests/e2e/tasks.spec.ts` | 832 | 任务中心 E2E（6 个用例，含五视口检查） |

### 3.3 明确未修改的文件

- 页面：`TaskDetailView.vue`、`PlanEditorView.vue`、`GoalDetailView.vue`、`PhaseDetailView.vue`
- 共享组件：`shared/components/hierarchy/**`、`overview/**`、`today/**`、`records/**`、`review/**`
- 全局样式与设计系统：`assets/main.css`、`design-system/**`
- 后端规则：数据库 Schema / Migration、状态枚举、状态机、计划提交规则、依赖校验、软删除/移出/恢复业务规则、`TaskRepository`、全局 API Client
- 产品规范文档与 Phase 2 F-01–F-10、Phase 4B/5/6

---

## 4. 三视图实现说明

- 视图模式类型：`TaskViewMode = 'all' | 'goal' | 'phase'`；标签为「全部任务」「按目标」「按阶段」。
- 视图切换仅更新 `viewMode` 并同步 URL，**不发起网络请求**；三个视图渲染同一份 `items`。
- 全部视图：`section.task-list[aria-label="任务列表"]` 内紧凑 `ul/li` 列表。
- 按目标视图：`groupTasksByGoal(items)` 按 `goalId` 聚合，Map 保持首次出现顺序，组内保持原顺序；标题为可用目标链接或「目标不可用」降级文本；组计数「本页 X 项」。
- 按阶段视图：`groupTasksByPhase(items)` 以 `phase:${JSON.stringify([goalId, phaseId])}` 为组合键，保证不同目标下的同名阶段不会合并；无阶段任务归入「无阶段」组；阶段不可用/目标不可用时显示降级文本与提示。
- 分组视图顶部显示 `data-testid="page-scope-notice"`：「当前页按目标/阶段分组 · 第 X / Y 页 · 共 N 项」，明确分组仅针对当前页，不代表全局分组。
- 复用限制：未复用 Phase 3 `GoalHierarchyTree` 及其模型，避免把任务中心绑定到层级树交互。

---

## 5. 筛选交互与 URL 状态同步

### 5.1 筛选模型

`TaskFilters` 字段：`keyword`、`goalId`、`status`、`priority`、`plannedDate`、`includeRemoved`、`includeDeleted`。

- `normalizeTaskFilters()`：关键词 trim 并截断至 200 字符；`goalId` trim 截断至 100；`status`/`priority` 仅接受合法枚举；`plannedDate` 使用 `isValidDateString` 校验真实 `YYYY-MM-DD` 日期；布尔值规范化。
- 空关键词不发送 `keyword` 参数；`includeRemoved`/`includeDeleted` 开启时发送 `'true'`。
- 请求参数由 `buildTaskQuery({ filters, page, pageSize: 20 })` 生成，始终携带 `page`、`pageSize`，不发送无关筛选参数。

### 5.2 交互行为

- 筛选控件为受控组件，不在子组件内维护业务筛选副本；`TaskFilterBar` 仅维护「筛选详情是否展开」的 UI 状态。
- 选择器/日期/复选框变化立即生效：取消待执行关键词定时器 → 更新筛选 → 页码重置为 1 → 同步 URL → 发起一次请求。
- 关键词输入：立即更新输入状态、重置页码并同步 URL，300ms 防抖后发起请求；连续输入只保留最后一次请求；卸载/清除时取消定时器。
- 清除筛选：取消定时器 → 重置默认筛选与页码 → 同步 URL → 只发起一次请求。
- 清除按钮仅在存在激活筛选时显示；页面无独立「筛选」提交按钮。

### 5.3 URL 同步

- `parseTaskQuery()`：`view` 非法回退 `all`；`page` 非正整数回退 1；布尔接受 `'1'` / `'true'`；关键词 trim。
- `serializeTaskQuery()`：默认值不写入 URL；`includeRemoved`/`includeDeleted` 写 `'1'`；`page > 1` 才写。
- `syncUrl()`：与当前 `route.query` 深度比较，不同才 `router.replace({ name: 'tasks', query })`，避免重复导航。
- 监听 `route.query`：外部导航/浏览器前进后退/刷新时解析并恢复状态；仅视图变化不重新请求；状态已一致时仅修正 URL。
- 非法 query 初始加载时回退默认状态并清理 URL。
- 已由 E2E 验证：组合筛选 URL 刷新恢复、复制 URL 恢复、非法 query 回退。

---

## 6. 请求状态与竞态处理

- 每次 `loadTasks()` 递增 `latestRequestId`，中止前一个 `AbortController`，创建新的控制器并传入 `api.get(..., { signal })`。
- 响应处理仅在 `requestId === latestRequestId` 时更新 `pagination`、`items`、`error`；旧请求成功或失败均不覆盖新结果。
- `catch` 中忽略非最新请求与已中止请求；`finally` 仅最新请求关闭 loading。
- 目标选项加载使用独立 `goalsRequestId`，失败时记录 `goalsError` 并允许重试，不影响任务列表。
- 卸载时：取消关键词定时器、`latestRequestId += 1`、中止活动控制器、`goalsRequestId += 1`。
- 已验证场景：延迟筛选 A 后快速筛选 B，URL 最终为 B，列表只显示 B，等待 1200ms 后旧响应仍未覆盖；旧请求失败不覆盖新结果；卸载中止请求。

---

## 7. 排序与分页边界

- 排序：保持后端最近更新排序，前端无排序选择器，未修改 `TaskRepository`。
- 分页：`pageSize = 20`，显示「第 X / Y 页 · 共 N 项」；上一页/下一页按钮按边界禁用。
- 页码越界：`getTaskFallbackPage()` 仅在 `isTaskPageOutOfRange()` 且目标页小于当前页时返回目标页；`lastFallbackKey` 防止重复回退循环。
- 回退后仍无数据：停止请求，显示「当前页码已失效」空状态，提供「返回第一页」与「清除全部筛选」入口。
- 筛选变化保留其他筛选并重置 `page = 1`；翻页保留当前筛选。
- `totalPages = Math.max(1, Math.ceil(total / pageSize))`，空数据时总页数为 1。
- 已验证：21 个任务分页、下一页保留关键词、`page=99` 自动回退到第 2 页；单测覆盖 total=0、正常页、越界回退、未越界不回退、防循环。

---

## 8. 任务列表行 / 卡片设计

`TaskListItem.vue` 结构：

- 容器：`article.task-row.card`，`data-task-id`、`data-testid="task-row"`，软删除/已移出附加状态类。
- 主区 `.task-main`：
  1. 顶部徽标行：生命周期 `StatusBadge`、优先级徽标（高/中/低）、条件性「已移出当前计划」「已软删除 · 可恢复」。
  2. 计划信息：计划日期/时间或「尚未安排」、预计时长。
  3. 标题：`h3.task-title > RouterLink` 进入任务详情。
  4. 上下文：目标链接/降级文本、分隔符 `/`、阶段链接/降级文本/「无阶段」。
  5. 摘要：`description` 优先，否则 `completionCriteria` 前缀「完成标准：」；无内容不显示；超 130 字符截断加 `…`；CSS 两行截断。
- 侧区 `.task-side`：
  1. 最近执行摘要：标题「最近执行记录（单条）」；有记录时显示结果（百分比/未执行）、状态标签与日期，提示「仅代表最近一次执行事实，不代表任务完成。」；无记录显示「暂无最近执行记录」。
  2. 操作区：仅软删除任务显示「恢复任务」（恢复中显示「正在恢复…」与 `aria-busy`）；始终提供「查看任务」链接。
- 明确不显示：任务 ID、生命周期快捷操作按钮、批量选择框、批量操作按钮。
- 长文本：`min-width: 0`、`overflow-wrap: anywhere`，标题/上下文/摘要不撑破布局；已由五视口 E2E 测量验证。

---

## 9. 最近执行语义

- 数据来源：后端 `TaskService.listTasks()` 对每条任务调用 `repos.executions.findLatestByTask(task.id)`，仅返回单条 `{ id, status, result, recordDate }`，不返回完整历史。
- 展示映射：`PENDING` 显示待确认状态；`CONFIRMED` 按 `result` 显示 0% / 30% / 60% / 100% 或未执行；不把执行结果映射为任务生命周期状态。
- 语义隔离：最近执行 100% 已确认的任务仍可处于「待执行」；恢复已软删除任务后历史执行事实保留，任务状态与计划归属不变。
- 文案约束：固定展示「仅代表最近一次执行事实，不代表任务完成。」，与 `TaskDetailView` 的语义一致。
- 已测试：单测覆盖 null/PENDING/CONFIRMED 各结果；E2E 验证恢复行显示 100% 已确认但生命周期为待执行，恢复后进入详情仍有 1 条 100% 执行记录。

---

## 10. 父级可用性 API 补充与来源

### 10.1 后端改动（唯一后端业务改动）

`apps/server/src/services/task-service.ts` 的 `listTasks()` 中：

```ts
const goal = goalRows.get(task.goalId)
const phase = task.phaseId ? phaseRows.get(task.phaseId) : undefined
return {
  ...taskDto(task),
  goalTitle: goal?.title ?? null,
  phaseName: task.phaseId ? phase?.name ?? null : null,
  goalAvailable: Boolean(goal && !goal.deletedAt),
  phaseAvailable: task.phaseId ? Boolean(phase && !phase.deletedAt) : null,
  latestExecution: latest ? { ... } : null,
}
```

- 复用方法内已加载的 `goalRows` / `phaseRows` Map，**无新增查询、无 N+1**。
- `goalAvailable`：目标存在且 `deletedAt` 为空时为 `true`。
- `phaseAvailable`：无阶段任务为 `null`；有阶段时为「阶段存在且未软删除」。
- 未改查询过滤、排序、分页、返回旧字段（`goalTitle`、`phaseName`、`latestExecution` 保持存在）。
- 未改 Schema、Migration、Repository、状态机或业务规则。

### 10.2 前端类型与链接规则

- `apps/web/src/shared/api/types.ts`：`TaskListItem` 增加 `goalAvailable: boolean`、`phaseAvailable: boolean | null`。
- 目标链接：`goalAvailable === true` 时链接 `routes.goalDetail(task.goalId)`；否则文本 +「目标不可用」。
- 阶段链接：`phaseId !== null && goalAvailable && phaseAvailable === true` 时链接 `routes.phaseDetail(task.goalId, task.phaseId)`；否则文本降级（「无阶段」/「阶段不可用」/「所属阶段不可访问」）。
- 分组标题遵循同一规则，避免已删除父级产生坏链。
- 已验证：后端测试覆盖正常、Goal 软删除/恢复、Phase 软删除/恢复；E2E 验证实际点击可用链接进入任务详情、目标详情、阶段详情并返回，降级项不生成坏链。

---

## 11. 后端边界与业务规则未变证据

- `git diff --stat` 显示后端仅 `apps/server/src/services/task-service.ts`（+6/-2）与测试文件 `01-goals-plans.test.ts` 变更。
- 未修改：数据库 Schema/Migration、状态枚举、状态机、计划提交规则、依赖校验、软删除/移出/恢复业务规则、`TaskRepository` 排序与过滤、全局 API Client。
- 默认查询语义验证（后端测试 + E2E）：
  - 默认返回当前计划内、未软删除任务，含 `TODO`/`IN_PROGRESS`/`PAUSED`/`COMPLETED`/`CANCELLED`。
  - `includeRemoved=true` 纳入已移出任务但仍排除已软删除；`includeDeleted=true` 纳入已软删除但仍排除已移出；两者同时开启返回全部。
  - `removedFromPlanAt` 与 `deletedAt` 相互独立。
  - 软删除后恢复不改变生命周期状态、计划归属与历史执行事实。
- 排序验证：更新任务 `runtime` 后 `updatedAt` 变化并排到第一，保持最近更新排序。
- 分页验证：`pageSize=2` 时 `meta.pagination` 的 `page`/`pageSize`/`total`/`totalPages` 正确。
- 新增字段仅只读派生，不引入写路径。

---

## 12. 响应式与可访问性实现

### 12.1 响应式

- 全局布局断点未改动（`main.css` 禁止修改）：AppLayout 在 ≤960px 隐藏侧边栏。
- 任务中心：
  - `.task-row` 桌面 `grid-template-columns: minmax(0, 1fr) clamp(11rem, 24%, 15rem)`；≤900px 单列、侧区横向排列；≤480px 操作按钮占满宽度。
  - 筛选栏 ≤760px 默认折叠详情，显示「更多筛选/收起筛选」按钮与已选筛选摘要；>760px 详情始终展示。
  - 视图按钮 ≤760px 占满可用宽度；触控目标 `.view-button`、`.task-action-btn` 最小高度 44px。
- 五视口检查项（均由 Playwright 在真实 Chromium 中执行）：
  - `document.documentElement.scrollWidth <= window.innerWidth + 1`，无横向滚动。
  - 视图按钮、分页、筛选控件可见可操作。
  - ≤760px 折叠按钮存在且 `aria-expanded` / `aria-controls` 正确，点击展开/收起；>760px 折叠按钮隐藏、筛选详情可见。
  - ≤900px `.task-main` 与 `.task-side` 上下布局；>900px 左右布局。
  - 长标题 `scrollWidth <= clientWidth + 1`，长文本不溢出。
  - 恢复按钮、查看任务、视图按钮高度 ≥44px。

### 12.2 可访问性

- 视图切换容器 `role="group" aria-label="任务视图"`，按钮带 `aria-pressed`。
- 筛选栏 `<form role="search" aria-label="筛选任务">`；所有输入与 `<label for>` 关联。
- 移动端折叠按钮带 `aria-expanded`、`aria-controls="task-filter-details"`。
- 分组区域 `aria-label`，列表 `ul/li` 语义，分页 `<nav aria-label="任务分页">`。
- 分页信息 `aria-live="polite"`；加载/错误/空状态复用既有可访问组件。
- 保留全局 `prefers-reduced-motion` 与焦点样式。

---

## 13. 前端单元测试结果

命令：`pnpm --filter @actionos/web test`（在 Node 24.11.0 下执行）

结果：**16 个测试文件、118 个测试全部通过**。

新增/相关测试分布：

| 测试文件 | 用例数 | 覆盖重点 |
| --- | --- | --- |
| `tasksModel.spec.ts` | 20 | 默认参数、关键词 trim/空白、单条件与组合筛选、非法 URL 回退、URL 往返、状态比较、按目标/按阶段分组（同名阶段不跨目标合并、无阶段、父级不可用）、分页边界与防循环、描述摘要截断与完成标准 |
| `TaskListItem.spec.ts` | 22 | 正常/各生命周期状态、移出/软删除/双标记、父级可用与降级、描述与完成标准区分、最近执行 null/PENDING/CONFIRMED 各结果、恢复事件与 loading、长文本、不显示任务 ID、无快捷操作/批量操作 |
| `TaskFilterBar.spec.ts` | 9 | 关键词与各筛选事件、清除按钮显隐与事件、label 关联、折叠 ARIA 与展开、目标加载失败/重试、loading 与 200 条上限提示、缺失选项占位 |
| `TasksView.spec.ts` | 16 | 初始化加载、快速连续筛选竞态（旧请求 abort、旧响应不覆盖、URL 正确）、旧请求失败隔离、清除只请求一次、关键词 300ms 防抖与 trim、视图切换不请求、URL 初始化与外部变化恢复、非法 query 清理、筛选重置页码且翻页保留筛选、越界回退与防循环、恢复成功/失败、目标选项失败重试、卸载 abort |

既有测试：12 个测试文件、其余 51 个用例全部保持通过（无回归）。

---

## 14. 后端测试结果

命令：`pnpm --filter @actionos/server test`（在 Node 24.11.0 下执行）

结果：**7 个测试文件、79 个测试全部通过**（原 75 个 + 新增 4 个）。

新增测试位于 `apps/server/test/01-goals-plans.test.ts` 的 `describe('任务列表查询与父级可用性')`：

1. 正常目标+阶段、无阶段任务：校验 `goalAvailable: true`、`phaseAvailable: true/null`、`goalTitle`、`phaseName`、`latestExecution: null` 与旧字段存在。
2. 父级软删除与恢复：Goal 软删除后任务仍返回且 `goalAvailable: false`、`phaseAvailable: true`；恢复 Goal 后恢复 `true`；Phase 软删除后 `goalAvailable: true`、`phaseAvailable: false`；恢复 Phase 后恢复 `true`。
3. 默认范围与 include 语义：TODO/COMPLETED/CANCELLED/已移出/已软删除 5 个任务；默认 3 项含已完成/已取消；`includeRemoved=true` 4 项；`includeDeleted=true` 4 项；同时开启 5 项；`removedFromPlanAt` 与 `deletedAt` 独立。
4. 分页、排序、最近执行与恢复保持：`pageSize=2` 分页元信息；PATCH runtime 后按 `updatedAt` 排第一；`latestExecution` 从 PENDING 更新为 CONFIRMED 100 及字段结构；软删除恢复保持状态/归属/历史执行事实。

---

## 15. E2E 测试结果（含五视口浏览器验收）

### 15.1 命令与环境说明

- 环境：Node.js `v24.11.0`（`E:\DevelopmentEnvironment\nodeJs\Ins\node.exe`）。
- 原始命令 `pnpm test:e2e`：**未进入测试执行即失败**，原始错误为：
  ```
  Error: [safe-delete] 操作失败: spawnSync E:\WorkBuddyEn\WorkBuddyAI\versions\5.12.5\resources\vendor\genie-trash\win32-x64.exe ETIMEDOUT
  ```
  原因：当前运行环境的回收站安全删除组件在清理 Playwright trace 输出时超时，与测试用例本身无关。
- 按规范允许的降级方式记录原始错误后执行：
  `pnpm test:e2e --trace=off --reporter=line --output=test-results-p4a`
- 结果：**21 个测试全部通过**（49.9s）。测试结束后临时输出目录 `test-results-p4a/` 已清理，不进入 Git。

### 15.2 新增 `tests/e2e/tasks.spec.ts`（6 个用例）

| 用例 | 覆盖内容 | 结果 |
| --- | --- | --- |
| 任务中心默认范围、三视图分组与当前页计数 | 两目标（含同名阶段）；默认 5 项、移出/软删除不显示、已完成/已取消显示、范围说明文案；按目标 2 组与「本页 4/1 项」；按阶段 3 组（同名阶段不合并、无阶段 1 组）；切换视图不产生 `/api/v1/tasks` 请求 | 通过 |
| 任务中心筛选即时生效、关键词防抖、清除与 URL 恢复 | 目标筛选、生命周期组合、清除仅一次请求并清空 URL、优先级、安排日期、已移出/已软删除独立语义、关键词 300ms 防抖（150ms 内无请求）、trim 与空白不发送、组合 URL 恢复/刷新/复制、非法 query 回退并清理 URL | 通过 |
| 任务中心父级降级、恢复操作与导航边界 | 可用目标/阶段链接实际点击进入任务详情、目标详情、阶段详情并返回；无阶段任务；已删除阶段降级；已删除目标降级；任务标题仍可进详情；恢复行双标记 + 待执行 + 最近执行 100% 已确认；无复选框/生命周期快捷操作/批量按钮；恢复失败 500 保留列表并显示错误 toast；恢复成功准确文案、计划归属与状态不变、执行事实保留并可在详情验证 | 通过 |
| 任务中心请求竞态 | 延迟 `goalId=goalA` 请求 1000ms，选择 A 后立即选择 B；URL 为 B、仅 B 任务显示；等待 1200ms 后仍仅 B | 通过 |
| 任务中心分页 | 21 个无阶段任务；第 1 页 20 项与「第 1 / 2 页 · 共 21 项」；下一页保留关键词；`page=99` 自动回退到第 2 页 | 通过 |
| 任务中心响应式五视口与长文本 | 五视口（1440×1000、1024×900、768×900、390×844、375×812）逐项检查：无横向滚动、视图与分页可见、筛选折叠与 ARIA、任务行上下/左右布局、长目标名/长阶段名/200 字无空格标题/400+ 字描述不溢出、恢复/查看/视图按钮高度 ≥44px | 通过 |

### 15.3 既有 E2E 回归（15 个用例）

`advanced.spec.ts`（2）、`app.spec.ts`（9，含 3 个移动端视口参数化用例）、`overview.spec.ts`（3）、`review.spec.ts`（1）全部通过；其中 `app.spec.ts` 与 `overview.spec.ts` 的 `/tasks` 一级标题断言已同步为「任务中心」，无其他回归。

### 15.4 五视口浏览器验收状态

- **已通过自动化浏览器验收**：由 Playwright Chromium 在五个指定视口下真实渲染并测量 DOM 布局，覆盖无横向滚动、可读性、视图切换、筛选操作、触控尺寸、长文本不溢出、分页与恢复操作可用性。
- **尚未执行独立人工目视验收**：未额外进行人工截图逐页目检；如需产品负责人人工目视确认，可在源码审查阶段补充。本报告不将自动化检查表述为人工验收。

---

## 16. 验证命令汇总

所有命令均在 Node.js `v24.11.0` 下执行：

| 命令 | 结果 | 备注 |
| --- | --- | --- |
| `pnpm typecheck` | 通过 | packages/shared、packages/schemas、apps/server、apps/web 全部通过 |
| `pnpm lint` | 通过 | 首次因 `tests/e2e/tasks.spec.ts` 未使用变量 `goalB` 报错，已修复；修正测试后重跑通过 |
| `pnpm test` | 通过 | server 7 文件 79 测试；web 16 文件 118 测试 |
| `pnpm build` | 通过 | server tsup + copy-migrations；web vue-tsc + vite build |
| `pnpm test:e2e` | 环境阻断 | safe-delete 清理 trace 超时（原始错误见 15.1），未执行测试 |
| `pnpm test:e2e --trace=off --reporter=line --output=test-results-p4a` | 通过 | 21/21 通过；首次 2 个新用例失败为测试代码类型/定位问题，已修正并全量重跑通过 |
| `git diff --check` | 通过 | 无空白/冲突标记错误（仅有 Git 的 LF/CRLF 提示） |

E2E 迭代中修正的测试代码问题（均为测试本身，不涉及业务实现）：

- `tests/e2e/tasks.spec.ts`：未使用变量 `goalB`（lint）；`page.fill` 传入 number（改为 `String(stamp)`）；URL/输入值断言 number 与 string 比较（改为 `String(stamp)`）；`getByText('批量')` 误匹配历史测试数据中的目标名「批量和补录目标」，改为断言不存在名含「批量」的按钮。

---

## 17. 遗留问题与尚未验证事项

1. **人工目视验收未单独执行**：五视口由 Playwright 自动化真实浏览器验收通过，但未进行人工逐视口目检。
2. **E2E trace 关闭**：因当前环境回收站安全删除组件超时，E2E 以 `--trace=off` 运行；不影响断言与浏览器验收，但失败时无 trace 文件。
3. **目标筛选选项上限**：筛选栏沿用既有 `/goals?pageSize=200&includeDeleted=true` 加载目标选项，超过 200 个目标时界面显示「当前仅加载前 200 个目标，部分目标可能未显示。」；本次未扩展目标分页/搜索（属超出 4A 范围的改动）。
4. **分组为当前页分组**：按目标/按阶段仅对当前页 20 项分组并显式提示，不是全局分组；符合已确认方案，避免额外请求与数据复制。
5. **`docs/` 被 `.gitignore` 忽略**：本报告与既有前端文档位于本地 `docs/frontend/`，不会出现在 Git 变更中；如需入库需另行确认。
6. **未验证真实弱网/超长会话**：竞态通过延迟 route 模拟；未进行真实弱网或长时间运行压测。
7. **已知既有约束**：默认查询包含已完成/已取消任务，用户可能通过生命周期筛选缩小范围；页面已提供明确范围说明。

---

## 18. 明确未纳入本次实施

- Phase 4B：`TaskDetailView` 与 `PhaseDetailView` 重构。
- Phase 5 / Phase 6 任何内容。
- 任务批量操作（批量开始/完成/取消/删除/恢复）。
- 任务生命周期快捷操作、任务排序选择器、前端排序。
- 全局搜索、跨页全局分组、目标筛选远程搜索/分页。
- 数据库 Schema/Migration、状态枚举、状态机、计划提交规则、依赖校验、软删除/移出/恢复业务规则、全局 API Client。
- Phase 2 F-01–F-10 与既有产品规范文档。

---

## 19. Git 状态与最终自评结论

### 19.1 最终 Git 状态（未 Commit / 未 Push）

`git status --short`：

```
 M apps/server/src/services/task-service.ts
 M apps/server/test/01-goals-plans.test.ts
 M apps/web/src/modules/tasks/TasksView.vue
 M apps/web/src/shared/api/types.ts
 M tests/e2e/app.spec.ts
 M tests/e2e/overview.spec.ts
?? apps/web/src/modules/tasks/TasksView.spec.ts
?? apps/web/src/modules/tasks/components/
?? apps/web/src/modules/tasks/tasksModel.spec.ts
?? apps/web/src/modules/tasks/tasksModel.ts
?? tests/e2e/tasks.spec.ts
```

`git diff --stat`：

```
 apps/server/src/services/task-service.ts |   8 +-
 apps/server/test/01-goals-plans.test.ts  | 220 +++++++++
 apps/web/src/modules/tasks/TasksView.vue | 760 +++++++++++++++++++------------
 apps/web/src/shared/api/types.ts         |   2 +
 tests/e2e/app.spec.ts                    |   2 +-
 tests/e2e/overview.spec.ts               |   2 +-
 6 files changed, 704 insertions(+), 290 deletions(-)
```

`git diff --check`：无输出（无空白错误）。临时测试产物 `test-results-p4a/` 已清理；无构建产物、数据库或本地数据目录进入未跟踪列表；`docs/` 被 `.gitignore` 忽略，报告不入 Git 状态。

### 19.2 最终自评

**PASS WITH CONDITIONS**

- 通过项：范围与 Q0–Q11 全部落实；禁止修改文件均未触碰；后端仅最小只读派生字段；类型检查、Lint、79 个后端测试、118 个前端测试、构建、21 个 E2E（含五视口真实浏览器检查）全部通过；`git diff --check` 通过；未 Commit/Push。
- 条件/保留项：
  1. 未执行独立人工目视验收（仅自动化浏览器验收）；
  2. E2E 因环境 safe-delete 超时以 `--trace=off` 运行并已记录原始错误；
  3. 目标筛选仅加载前 200 个目标、分组仅针对当前页，均为已确认设计/既有约束；
  4. 本报告位于被忽略的 `docs/` 目录，待源码审查后按流程决定是否入库与提交。

等待源码审查，不执行 Commit/Push。
