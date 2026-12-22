# Action OS — Phase 4B-1 TaskDetail 任务详情页实施报告

- **实施阶段**：Phase 4B-1
- **实施对象**：TaskDetail 任务详情页
- **前置基线**：Phase 4A（`026118b81fb81922b2e39551480c2d21e26836ec`）
- **实施日期**：2026-12-22
- **状态说明**：本报告严格区分「已实现」「已测试通过」「已实现但未测试」「未实现」「因环境原因无法验证」。

---

## 1. 实施范围

本阶段仅完成 TaskDetail 任务详情页及其必要的最小后端查询扩展：

- 任务详情与历史记录分离加载：`GET /tasks/:taskId?includeHistory=false`。
- 执行记录独立分页加载（默认每页 20 条，`recordDate DESC, createdAt DESC`）。
- 反馈独立分页加载（默认每页 20 条，`createdAt DESC`）。
- 待确认数量使用分页接口 `pagination.total`，不使用当前页 `items.length`。
- 任务详情、执行记录（含待确认数量）、反馈三个区域独立加载、独立错误与独立重试。
- Task ID 切换、分页切换、页面卸载的请求竞态保护与旧状态清理。
- 执行记录与反馈相关 TypeScript 类型修正。
- 目标/阶段软删除后的关联导航降级与 Working Plan 链接隐藏。
- 已完成、已取消、已移出计划、已软删除任务禁止创建新日常安排。
- 反馈展示中显示 `executionRecordId` 关联，并复用 `routes.recordDetail` 生成链接。
- 复用现有 routes helper、复用现有分页接口与组件，不新增路由、不新增全局组件、不修改数据库结构。
- 补充后端 B1–B8、前端 F1–F21、分页排序专项与 E2E 场景一至六测试。

**未处理 PhaseDetail**，未进入 Phase 4B-2。

---

## 2. 修改文件清单

### 修改（6 个）

| 文件 | 类型 |
|---|---|
| `packages/schemas/src/index.ts` | 新增 `taskDetailQuerySchema` |
| `apps/server/src/routes.ts` | 任务详情路由解析 `includeHistory` 并传给 Service |
| `apps/server/src/services/task-service.ts` | `getTask` 支持 `includeHistory`，false 时跳过历史查询 |
| `apps/web/src/shared/api/types.ts` | 修正 `TaskDetail.executionRecords` 类型并补充字段语义注释 |
| `apps/web/src/modules/records/ExecutionConfirmModal.vue` | 收敛 props/emit 类型，去除 `any` 与快照回退的宽松断言 |
| `apps/web/src/modules/tasks/TaskDetailView.vue` | 独立加载、分页、竞态保护、错误隔离、导航降级、按钮条件、反馈关联、routes helper |

### 新增（4 个）

| 文件 | 类型 |
|---|---|
| `apps/server/test/08-task-detail.test.ts` | 后端 B1–B8 与分页排序测试（10 项） |
| `apps/web/src/modules/tasks/TaskDetailView.spec.ts` | 前端 F1–F20 与竞态/分页测试（21 项） |
| `apps/web/src/modules/records/ExecutionConfirmModal.spec.ts` | 前端 F21 确认弹窗 DTO/快照测试（2 项） |
| `tests/e2e/task-detail.spec.ts` | E2E 场景一至六（6 项） |

> `docs/` 被 `.gitignore` 忽略，本报告不会出现在 `git status` 中。

---

## 3. 各文件修改内容

### 3.1 `packages/schemas/src/index.ts`

新增严格查询参数 Schema：

```ts
export const taskDetailQuerySchema = z
  .object({
    includeHistory: booleanString.optional().default(true),
  })
  .strict()
```

- 复用现有 `booleanString`：仅接受 `'true' | '1' | 'false' | '0'`（以及真实布尔值），不会把字符串 `"false"` 当作 `true`。
- 默认值为 `true`，保持旧调用方兼容。
- `.strict()` 拒绝未知查询参数，非法参数走现有 `validationError` → `400 VALIDATION_ERROR`。

### 3.2 `apps/server/src/routes.ts`

`GET /tasks/:taskId` 使用 `taskDetailQuerySchema` 解析 query，并调用：

```ts
services.tasks.getTask(param(request, 'taskId'), { includeHistory: query.includeHistory })
```

### 3.3 `apps/server/src/services/task-service.ts`

`getTask(taskId, options: { includeHistory?: boolean } = {})`：

```ts
const includeHistory = options.includeHistory !== false
const records = includeHistory ? repos.executions.listByTask(taskId) : []
const feedbackRows = includeHistory ? repos.feedbacks.listByTask(taskId) : []
```

- `includeHistory=false` 时**不调用** `repos.executions.listByTask` 与 `repos.feedbacks.listByTask`，不是先查后清空。
- 响应仍保留 `executionRecords: []` 与 `feedbacks: []`，保持 DTO 结构兼容。
- 未修改其他任务详情字段、依赖/下游查询、排序规则与业务规则。

### 3.4 `apps/web/src/shared/api/types.ts`

- `TaskDetail.executionRecords` 由 `ExecutionRecordItem[]` 修正为 `ExecutionRecord[]`，与任务详情接口实际返回的基础 DTO 一致。
- 补充注释：`includeHistory=false` 时 `executionRecords` / `feedbacks` 固定为空数组，仅用于结构兼容，不代表不存在历史记录。
- 执行记录分页列表继续使用 `ExecutionRecordItem[]`（联表 DTO，包含 `taskTitle`、`taskExecution*`、`taskSnapshot` 等）。

### 3.5 `apps/web/src/modules/records/ExecutionConfirmModal.vue`

- `record` prop 收敛为 `ExecutionRecordItem | null`（`ExecutionRecordDetail` 继承自它，现有调用方均兼容）。
- `confirmed` emit 类型由 `any` 收敛为 `ExecutionRecordItem`。
- 任务标题与 30/60/100 标准优先取真实 DTO 字段（`taskTitle` / `taskExecution30|60|100`），缺失时回退 `taskSnapshot` 字段；去除 `as any`。
- 未改变确认流程、表单校验、409 冲突处理与反馈保存行为。

### 3.6 `apps/web/src/modules/tasks/TaskDetailView.vue`

- 数据源拆分为：任务详情、执行记录分页、待确认数量、反馈分页，四者独立状态与重试。
- 移除对 `task.executionRecords` / `task.feedbacks` 的页面历史列表依赖。
- 请求竞态保护：`AbortController` + 独立请求序号 + 当前 `taskId` 校验 + 页面卸载 `disposed` 标记。
- Task ID 切换时同步清空旧任务、旧列表、旧分页、旧待确认数量、弹窗与编辑状态。
- 分页控件在加载期间保留（乐观更新页码），支持连续快速翻页且旧响应不覆盖新页。
- 导航降级：`task.goal.deletedAt` / `task.phase?.deletedAt` 时显示文本与「目标已删除 / 阶段已删除」徽标；目标已删除时隐藏 Working Plan 链接。
- 创建新日常安排按钮对 `deletedAt`、`removedFromPlanAt`、`COMPLETED`、`CANCELLED` 禁用并显示原因说明。
- 反馈卡显示 `executionRecordId` 关联，并使用 `routes.recordDetail` 生成链接。
- 所有页面导航链接改用 `routes` helper。
- 局部刷新：确认/冲突刷新执行记录 + 待确认数量；手动补录刷新执行记录 + 待确认数量；反馈保存只刷新反馈并回到第 1 页；日程安排刷新任务详情 + 执行记录 + 待确认数量；生命周期/运行属性/删除/恢复只刷新任务详情。

---

## 4. 新增或修改的 API 行为

| 接口 | 变化 | 兼容性 |
|---|---|---|
| `GET /api/v1/tasks/:taskId` | 新增可选查询参数 `includeHistory`，默认 `true` | 不传参数时响应与 Phase 4A 一致 |
| `GET /api/v1/tasks/:taskId?includeHistory=false` | 跳过执行记录与反馈查询，两个数组返回 `[]` | 字段集合不变 |
| `GET /api/v1/tasks/:taskId/execution-records` | 未修改接口实现；TaskDetail 调用时传 `page`、`pageSize=20`、`sortBy=recordDate`、`sortOrder=desc`；待确认数量传 `status=PENDING&page=1&pageSize=1` | 复用现有分页与排序能力 |
| `GET /api/v1/feedback?taskId=` | 未修改接口实现；TaskDetail 调用时传 `page`、`pageSize=20`，沿用现有 `createdAt DESC` 排序 | 复用现有分页能力 |

未修改数据库结构、执行记录生成规则、确认规则、软删除/恢复规则、Working Plan 规则与阶段验收规则。

---

## 5. `includeHistory=false` 的验证证据

后端测试 `apps/server/test/08-task-detail.test.ts`：

- **B1**：不传参数返回 3 条执行记录、2 条反馈，且详情中的执行记录为基础 DTO（无 `taskTitle`，包含 `taskSnapshot`）。
- **B2**：`includeHistory=true` 返回完整历史数组。
- **B3**：通过包装 `better-sqlite3` 的 `raw.prepare` 捕获实际执行的 SQL：
  - `includeHistory=false` 时，捕获到的 SQL 中不存在 `execution_records` 或 `feedbacks`；
  - 同一用例对照组请求默认详情，捕获到的 SQL 明确包含 `execution_records` 与 `feedbacks`，证明捕获方式有效，且 false 分支确实跳过了完整历史查询。
- **B4**：`includeHistory=false` 与完整响应的顶层字段集合一致，历史字段为空数组，其余详情字段保持一致。
- **B5**：`includeHistory=false` / `0` 返回空数组；`true` / `1` 返回完整历史。
- **B6**：`includeHistory=maybe`、`includeHistory=`、`includeHistory=TRUE`、未知参数 `unknown=1` 均返回 `400 VALIDATION_ERROR`。
- **B7**：除历史字段外，`includeHistory=false` 的详情主体与完整响应深度相等；已软删除任务仍可读取详情且历史为空数组。
- **B8**：通过直接更新数据库 `created_at` 验证详情接口原有 `createdAt DESC` 排序未改变；同时验证分页接口默认 `recordDate DESC, createdAt DESC` 排序与完整分页信息。

---

## 6. 执行记录分页实现

- 请求：`GET /tasks/:taskId/execution-records?page={page}&pageSize=20&sortBy=recordDate&sortOrder=desc`。
- 列表数据来源为分页接口返回的 `ExecutionRecordItem[]`，展示字段全部来自真实 DTO：`recordDate`、`result`、`status`、`source`、`plannedDate`、`actualDate`、`createdAt`、`actualContent`、`blocker`。
- 分页信息使用响应 `meta.pagination`（`page` / `pageSize` / `total` / `totalPages`），显示「上一页 / 第 x / y 页 · 共 N 项 / 下一页」；缺少分页元数据时明确报错，不猜测数量。
- 待确认数量独立请求：`GET /tasks/:taskId/execution-records?status=PENDING&page=1&pageSize=1&sortBy=recordDate&sortOrder=desc`，使用 `pagination.total`。
- 确认记录成功或 409 冲突后，只刷新当前页执行记录与待确认数量；失败时保留原列表，由弹窗显示错误，不做乐观更新。
- 切换任务时页码重置为 1，清空旧任务列表、待确认数量与分页信息。

---

## 7. 反馈分页实现

- 请求：`GET /feedback?taskId=:taskId&page={page}&pageSize=20`，沿用服务端 `createdAt DESC` 排序。
- 列表数据来源为分页接口返回的 `Feedback[]`，不使用任务详情响应中的 `feedbacks` 数组。
- 分页信息与执行记录一致，使用 `meta.pagination` 展示当前页与总数。
- 反馈保存成功后只刷新反馈列表并将反馈页码重置为第 1 页，不重新加载任务详情或执行记录。
- 未新增反馈删除/恢复/批量操作能力。

---

## 8. 请求竞态保护实现

- 任务详情、执行记录、待确认数量、反馈分别维护独立的 `AbortController` 与请求序号；彼此不会错误取消对方的有效请求。
- 每次发起请求前先递增对应序号并取消上一请求；响应返回后同时校验：
  1. 页面未卸载（`disposed`）；
  2. 序号仍为最新；
  3. 请求发起时的 `taskId` 等于当前 `taskId`。
- `taskId` 变化时立即清空旧任务、执行记录、反馈、分页信息、待确认数量以及确认/反馈/手动补录/生命周期弹窗状态，再并发加载新任务四个数据源。
- 分页切换时保留分页控件并即时反映目标页码，允许连续快速翻页；旧页响应晚到不会覆盖新页数据。
- 页面卸载时标记 `disposed`、递增所有序号并取消全部控制器；晚到响应不再更新页面状态，也不会触发通知或弹窗。

---

## 9. 类型修复说明

- 区分了三类类型：
  - **Task 详情响应类型**：`TaskDetail.executionRecords: ExecutionRecord[]`、`feedbacks: Feedback[]`；
  - **执行记录分页列表项类型**：`ExecutionRecordItem`（含联表任务/目标/阶段字段与 `taskSnapshot`）；
  - **确认弹窗输入类型**：`ExecutionRecordItem`。
- 移除了 TaskDetail 与 ExecutionConfirmModal 中的 `any` 与不必要断言；未使用 `as unknown as`。
- 确认弹窗标题/执行标准按「真实 DTO 字段优先、`taskSnapshot` 回退」取值，F21 测试覆盖两种路径。
- 全仓 `pnpm typecheck` 通过。

---

## 10. 导航和按钮条件修复说明

- **目标软删除**：`task.goal.deletedAt != null` 时，目标名称降级为文本并显示「目标已删除」，不再生成目标详情链接；同时隐藏 Working Plan 入口并显示说明。
- **阶段软删除**：`task.phase?.deletedAt != null` 时，阶段名称降级为文本并显示「阶段已删除」，不再生成阶段详情链接。
- **移出计划与软删除区分**：`removedFromPlanAt` 仅用于「已移出当前计划」语义，不当作 `deletedAt` 处理。
- **日常安排限制**：`deletedAt`、`removedFromPlanAt`、`COMPLETED`、`CANCELLED` 四种情况下禁用「创建新的日常安排」按钮并显示对应原因；`submitSchedule` 内也做同样守卫。后端原有校验未改动。
- **反馈关联**：存在 `executionRecordId` 时显示「关联执行记录：<id>」并链接到 `routes.recordDetail(id)`；不存在时不显示虚假链接。
- **routes helper**：返回任务列表、目标详情、阶段详情、Working Plan、任务依赖/下游、执行记录详情、批量确认入口均使用现有 `routes` helper 构建；未新增路由或重复 helper。

---

## 11. 测试命令及真实结果

执行环境：Windows Git Bash，Node `v24.11.0`（`PATH` 前置 `/e/DevelopmentEnvironment/nodeJs/Ins`）。

| 命令 | 结果 |
|---|---|
| `pnpm typecheck` | 通过（4 个 workspace 包全部 Done） |
| `pnpm lint` | 通过（无告警/错误输出） |
| `pnpm build` | 通过（server tsup + web vue-tsc/vite build 成功） |
| `pnpm --filter @actionos/server test` | 通过：8 个测试文件，89 项测试全部通过（含 `08-task-detail.test.ts` 10 项） |
| `pnpm --filter @actionos/web test` | 通过：18 个测试文件，141 项测试全部通过（含 `TaskDetailView.spec.ts` 21 项、`ExecutionConfirmModal.spec.ts` 2 项） |
| `pnpm exec playwright test tests/e2e/task-detail.spec.ts --trace=off --reporter=line --output=test-results-task-detail` | 通过：6 项场景全部通过（11.0s） |
| `pnpm exec playwright test --trace=off --reporter=line --output=test-results-all` | 通过：27 项 E2E 全部通过（58.4s，含既有任务中心/总览/审阅等回归） |

测试覆盖映射：

- 后端：B1–B8 全部覆盖，另含执行记录 `recordDate DESC, createdAt DESC`、同日期次级排序、反馈 `createdAt DESC`、分页 `total/totalPages`、PENDING 过滤总数验证。
- 前端：F1–F21 全部覆盖（F1–F20 在 `TaskDetailView.spec.ts`，F21 在 `ExecutionConfirmModal.spec.ts`），另含连续快速翻页竞态、旧请求晚到、卸载取消、分页总数与待确认总数。
- E2E：场景一（基本信息 + 执行记录/反馈分页 + 独立 API 参数断言）、场景二（确认记录后列表与待确认数量刷新）、场景三（反馈编辑只刷新反馈区域）、场景四（快速切换任务 + 延迟旧请求不覆盖新任务）、场景五（目标/阶段软删除导航降级）、场景六（四类任务日常安排限制）。

---

## 12. 未完成事项

- 无本阶段范围内的未完成功能。
- PhaseDetail 相关改造（执行情况展示、任务统计口径、阶段恢复入口、阶段路由校验等）按规范保留至 Phase 4B-2，未在本阶段实施。

---

## 13. 已知风险

1. **详情接口历史排序与分页接口排序口径不同**：`GET /tasks/:taskId` 的历史仍按原有 `createdAt DESC` 返回（本阶段按规范未改变默认行为）；TaskDetail 页面已改用分页接口的 `recordDate DESC, createdAt DESC`。其他仍依赖详情接口全量历史的调用方会继续看到原有顺序。
2. **分页元数据缺失的处理**：若未来某接口未返回 `meta.pagination`，TaskDetail 会显示明确错误而不是用当前页长度猜测；这是有意行为。
3. **`includeHistory=false` 的空数组语义**：类型与注释已明确空数组不代表无历史；后续新增调用方需注意使用独立分页接口获取历史。
4. **确认弹窗对 `ExecutionRecordItem` 的依赖**：已通过全仓 typecheck 与全部调用方测试验证，后续若新增只含基础 DTO 的调用方，需要先补齐任务上下文或快照字段。
5. **未做真实浏览器视觉截图审查**：E2E 覆盖了桌面视口（1440×1000）功能流程；窄屏布局沿用了现有响应式规则，未在本阶段新增独立视觉回归测试。

---

## 14. 是否存在范围外修改

- **否**。未修改 PhaseDetail、GoalDetail、TasksView、RecordsView、Phase 3 层级树、全局设计系统、全局 Hierarchy 组件、数据库结构、状态机、Working Plan 规则、执行记录生成规则、删除/恢复业务规则、完成标准与验收规则、批量操作。
- 未新增全局共享组件、未新增路由、未新增数据库字段、未引入新状态管理机制。
- `ExecutionConfirmModal.vue` 仅做了本阶段要求的类型收敛与快照回退明确化，未改变既有确认/反馈/冲突处理行为。

---

## 15. Git 工作区状态

- 当前分支：`main`
- 基线提交：`026118b feat(web): 完成 Phase 4A 任务中心重构`
- **未执行 Commit、Push、Reset、Clean 或任何分支/远程修改。**

最终 `git status --short`：

```text
 M apps/server/src/routes.ts
 M apps/server/src/services/task-service.ts
 M apps/web/src/modules/records/ExecutionConfirmModal.vue
 M apps/web/src/modules/tasks/TaskDetailView.vue
 M apps/web/src/shared/api/types.ts
 M packages/schemas/src/index.ts
?? apps/server/test/08-task-detail.test.ts
?? apps/web/src/modules/records/ExecutionConfirmModal.spec.ts
?? apps/web/src/modules/tasks/TaskDetailView.spec.ts
?? tests/e2e/task-detail.spec.ts
```

---

## 附录：最终验收清单（A1–A22）核对

| 编号 | 验收项目 | 状态 | 依据 |
|---|---|---|---|
| A1 | 详情接口兼容性 | 已实现并测试通过 | B1、B4、B7 |
| A2 | 历史查询优化 | 已实现并测试通过 | B3 SQL 捕获证据 |
| A3 | 执行记录分页 | 已实现并测试通过 | F6、E2E 场景一、后端分页测试 |
| A4 | 反馈分页 | 已实现并测试通过 | F7、E2E 场景一、后端分页测试 |
| A5 | 执行记录排序 | 已实现并测试通过 | 后端排序测试、请求参数断言 |
| A6 | 反馈排序 | 已实现并测试通过 | 后端反馈排序测试 |
| A7 | 待确认数量 | 已实现并测试通过 | F8、E2E 场景二 |
| A8 | 请求竞态 | 已实现并测试通过 | F11、F12、E2E 场景四 |
| A9 | 分页竞态 | 已实现并测试通过 | 前端连续翻页测试 |
| A10 | 错误隔离 | 已实现并测试通过 | F2、F3 |
| A11 | 独立重试 | 已实现并测试通过 | F4、F5 |
| A12 | 局部刷新 | 已实现并测试通过 | F9、F10、E2E 场景二/三 |
| A13 | 类型安全 | 已实现并测试通过 | typecheck 通过、类型收敛说明 |
| A14 | 历史快照 | 已实现并测试通过 | F21 两项测试 |
| A15 | 软删除导航 | 已实现并测试通过 | F14、F15、E2E 场景五 |
| A16 | 日常安排限制 | 已实现并测试通过 | F16–F19、E2E 场景六 |
| A17 | 反馈关联 | 已实现并测试通过 | F20 |
| A18 | 路由规范 | 已实现并测试通过 | 源码核对 + 链接断言 |
| A19 | 业务规则 | 未改变 | 未修改状态机/生成/确认/验收规则，全量回归通过 |
| A20 | 测试 | 已执行并通过 | 后端 89、前端 141、E2E 27 |
| A21 | 视觉体验 | 已实现并基本验证 | 现有响应式样式保留 + E2E 桌面视口；未做独立窄屏视觉回归 |
| A22 | 实施范围 | 符合 | Git 改动清单均在授权范围 |
