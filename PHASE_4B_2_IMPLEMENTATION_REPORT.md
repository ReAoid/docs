# Action OS — Phase 4B-2 PhaseDetail 阶段详情页实施报告

- 实施规范：UI-PHASE-4B-2 v1.0
- 基线 Commit：`0d1d6653c099a151b0dc846da4e935038bd4a426`（`feat(web): 完成 Phase 4B-1 任务详情页重构`）
- Phase 4B-2 实施 Commit：`60217cc5680c0a76c0ad90a4e0570e7895d2d065`（`feat(web): 完成 Phase 4B-2 阶段详情页重构`）
- Phase 4B-2 最终修正 Commit：`a1eb073f65340113cc7c9225b6ab0b4d3607544e`（`fix(web): 修复阶段执行情况错误状态与空状态同时显示`）
- 实施日期：2026-12-22
- 最终状态：Phase 4B-2 已完成实施、独立源码审查与审查问题修正；两个 Commit 均已提交并 Push 至 `main`，当前最新 HEAD 为 `a1eb073f65340113cc7c9225b6ab0b4d3607544e`；独立源码审查结论为 **PASS WITH CONDITIONS**，最新代码与指定测试验证均已通过。GitHub 当前未返回这两个提交对应的 CI 状态检查或 Push workflow 运行记录。

> 说明：本报告中的“原始 Phase 4B-2 实施阶段”证据指 `60217cc` 提交时的实施与测试结果；“最终修正后”证据指 `a1eb073` 提交后重新执行的检查结果。两者在文中明确区分，未将历史结果表述为本次重跑结果。

---

## 1. 实施范围

本阶段仅处理 PhaseDetail 阶段详情页及其最小只读 API 扩展：

1. 修复 PhaseDetail 请求竞态与旧数据残留；
2. URL 中 `goalId` 与阶段真实所属目标不一致时自动纠正；
3. 修正阶段任务完成统计口径（只统计当前有效任务，列表保留全部历史任务）；
4. 新增阶段执行情况区域（最近行动、最近受阻、待确认执行记录、当前任务最近记录摘要）；
5. 为历史执行记录增加基于 `taskSnapshot.phaseId` 的精确归属筛选参数 `snapshotPhaseId`；
6. 处理 P（阶段主数据）/ T（当前任务摘要）/ R（历史执行记录三区块）独立加载、错误隔离与独立重试；
7. 已移出正式计划的阶段隐藏后端会拒绝的生命周期与验收操作；
8. 修正软删除阶段成功提示文案；
9. 优化阶段验收历史 PASS / FAIL 说明文案；
10. 统一使用现有 `routes` helper；
11. 补充后端测试、前端单元测试、E2E 测试与五视口真实浏览器检查。

未修改 TaskDetail、TasksView、GoalDetail、Phase3 层级树、RecordsView、RecordDetail、全局设计系统、全局共享组件（`ErrorBlock` / `LoadingBlock` / `ConfirmDialog` / `BaseModal` / `StatusBadge` 等）、状态机、验收规则、Working Plan 规则、数据库字段或迁移。

---

## 2. 修改文件清单

已提交（Phase 4B-2 实施提交 `60217cc`；其中 `PhaseDetailView.spec.ts` 与 `PhaseExecutionOverview.vue` 也在最终修正提交 `a1eb073` 中更新）：

| 文件 | 说明 |
|---|---|
| `packages/schemas/src/index.ts` | `executionQuerySchema` 新增 `snapshotPhaseId: idSchema.optional()` |
| `apps/server/src/repositories/execution-repository.ts` | `listJoined()` 新增基于 `json_extract(task_snapshot_json, '$.phaseId')` 的精确过滤 |
| `apps/web/src/modules/phases/PhaseDetailView.vue` | PhaseDetail 重构：P/T/R 独立加载、竞态保护、goalId 纠正、统计口径、操作门禁、文案与 routes helper |
| `apps/server/test/09-phase-execution-snapshot.test.ts` | 后端 B1–B15 共 15 项测试（真实数据库 + 真实 Working Plan 迁移流程） |
| `apps/web/src/modules/phases/components/PhaseExecutionOverview.vue` | Phase 模块局部展示组件（四区块：最近行动 / 最近受阻 / 待确认 / 当前任务最近记录），非全局共享组件；最终修正提交中调整三区块错误/加载/成功互斥渲染 |
| `apps/web/src/modules/phases/PhaseDetailView.spec.ts` | 前端 F1–F30、F24 五状态、分页专项 P1–P10，以及最终修正新增的 F10b–F10e，共 48 项测试 |
| `tests/e2e/phase-detail.spec.ts` | 独立 PhaseDetail E2E：场景一至十二（场景七拆为 2 个测试）+ 五视口检查，共 14 项 |
| `docs/frontend/PHASE_4B_2_IMPLEMENTATION_REPORT.md` | 本报告（`docs/` 被 `.gitignore` 忽略，不进入 git 状态） |

---

## 3. 新增 `snapshotPhaseId` 的完整接口契约

接口：`GET /api/v1/execution-records`

新增可选查询参数：

| 参数 | 类型 | 校验 | 说明 |
|---|---|---|---|
| `snapshotPhaseId` | string | `idSchema`（trim 后 1–100 字符） | 按执行记录保存时的 `taskSnapshot.phaseId` 精确筛选历史阶段归属 |

契约要点：

- 不传 `snapshotPhaseId`：查询行为、排序、过滤与原接口完全一致；
- 传 `snapshotPhaseId`：与 `phaseId`、`status`、`result`、`sortBy`、`sortOrder`、分页参数等均为 AND 组合；
- 原 `phaseId` 语义保持不变：仍过滤 Task 当前 `phase_id`，不改为快照字段；
- 与 `taskId` / `goalId` / 日期区间 / `keyword` / `includeDeleted` 等既有参数兼容；
- 响应分页 `meta.pagination.total` 与实际快照过滤后的总数一致（count 与 rows 共用同一 `where`）；
- 非法值（空、空白、超长）返回项目既有 Schema 校验错误：HTTP 400、`code: 'VALIDATION_ERROR'`、`error.details` 为数组；
- 默认排序 `sortBy=recordDate&sortOrder=desc`，实际 SQL 为 `recordDate DESC, createdAt DESC`。

---

## 4. JSON 精确过滤实现

`apps/server/src/repositories/execution-repository.ts` 的 `listJoined()` 在既有 `phaseId` 条件后追加：

```ts
if (query.snapshotPhaseId) {
  // Historical phase ownership comes from the immutable snapshot saved on the
  // record, not from the task's current phase_id. Use exact JSON extraction.
  conditions.push(
    sql`json_extract(${executionRecords.taskSnapshotJson}, '$.phaseId') = ${query.snapshotPhaseId}`,
  )
}
```

- 使用 SQLite JSON1 的 `json_extract(..., '$.phaseId')` 精确等值比较，**未使用 `LIKE` 或字符串包含匹配**；
- 参数通过 Drizzle `sql` 模板绑定，不拼接原始字符串；
- `count` 查询与列表查询复用同一个 `where` 条件，保证 `total` 与过滤结果一致；
- 已通过 B15 测试捕获实际 prepared SQL，确认 count 与 list 查询均包含 `json_extract`、`task_snapshot_json`、`$.phaseId`，且不含 `like`。

---

## 5. 历史阶段迁移测试证据

`apps/server/test/09-phase-execution-snapshot.test.ts` 使用真实数据库（`createHarness()` + `createPlanFixture()`），通过真实 Working Plan 提交将任务从阶段 A 迁移到阶段 B，而非 mock：

- 迁移前在阶段 A 为任务 T 创建记录 R1（result=60）；通过 `PUT /working-plan` + `POST /working-plan/commit` 将 T 迁移到阶段 B；迁移后在阶段 B 创建记录 R2（result=100）；
- B1：不传 `snapshotPhaseId` 保持原行为与原 `phaseId` 语义（`phaseId=B` 返回 R1+R2，`phaseId=A` 返回空）；
- B2：按 `snapshotPhaseId` 只返回该历史阶段记录；
- B3：任务当前阶段与历史阶段相同也能返回；
- B4：迁移后查 A 仍返回迁移前 R1，且记录当前 `detail.phaseId === B`；
- B5：迁移后查 B 返回 R2；
- B6：A / B 各自正确，快照内容不被修改（`taskSnapshot.phaseId` 分别保持 A / B，result 分别 60 / 100）；
- B7 / B8：任务软删除 / 移出计划后，未删除的历史执行记录仍可按快照查询；
- B9：执行记录自身软删除默认排除，`includeDeleted=true` 可返回；
- B10：与 `phaseId` 为 AND 关系（`phaseId=A&snapshotPhaseId=A` 空；`phaseId=B&snapshotPhaseId=A` 返回 R1 且 `meta.pagination.total=1`）；
- B11：非法 `snapshotPhaseId` 返回 400 `VALIDATION_ERROR`；
- B12：分页 total 一致（7 条、pageSize=2 → total=7、totalPages=4）；
- B13：排序 `recordDate DESC, createdAt DESC`（同日期按 `createdAt` 倒序）且默认排序一致；
- B14：与 `result` / `status` 组合过滤兼容；
- B15：SQL 精确 JSON 过滤证据。

运行结果：`15 passed (15)`。

---

## 6. P/T/R 数据加载实现

`PhaseDetailView.vue` 采用三数据源独立架构：

- **P（阶段主数据）**：`GET /api/v1/phases/:phaseId`。整页加载与整页错误；失败时显示 `ErrorBlock`（404 标题“阶段不可用”、文案“阶段可能已被删除，或其所属目标不可用。”；其他错误标题“阶段详情加载失败”）、请求编号、重试按钮与“返回目标列表”链接；
- **T（当前任务最近记录摘要）**：`GET /api/v1/tasks?phaseId=:id&includeRemoved=true&includeDeleted=true&page=N&pageSize=200`。局部加载、局部错误、局部重试；失败不影响 P 与 R；任务列表（`phase.tasks`，来自 P）仍完整显示；
- **R（阶段历史执行情况，三个区块）**：`GET /api/v1/execution-records?snapshotPhaseId=:id&page=1&pageSize=5&sortBy=recordDate&sortOrder=desc`
  - `recent`：不附加状态过滤；
  - `blocked`：附加 `status=CONFIRMED&result=0`；
  - `pending`：附加 `status=PENDING`。
  三区块各自维护 `items / loading / error / total / requestId`，独立 Loading、独立 ErrorBlock、独立请求编号与独立重试按钮。

展示组件 `PhaseExecutionOverview.vue` 为 Phase 模块局部组件，不新增全局共享组件。文案明确区分“阶段历史执行事实”与“阶段完成度 / 阶段独立验收”，并说明按 `taskSnapshot.phaseId` 筛选。

---

## 7. T 多页加载过程与数量边界

- 常量：`TASK_SUMMARY_PAGE_SIZE = 200`、`TASK_SUMMARY_CONCURRENCY = 4`；
- 先请求第 1 页，必须从 `meta.pagination` 读取 `totalPages`；缺失分页信息时抛出错误并按 T 局部错误处理（不臆测页数）；
- 剩余页 `2..totalPages` 放入共享队列，启动 `Math.min(4, remainingPages.length)` 个 worker 并发拉取，任一 worker 失败即 `controller.abort()` 中止其他页请求，清空 T 摘要并进入 T 局部错误状态；
- 所有页成功后合并为 `taskItems`；按 Task ID 与 `phase.tasks` 匹配 `latestExecution`；
- 并发上限由单测 P10 与 E2E 场景验证（P10 模拟 7 页，最大并发 ≤ 4 且 > 1，全部页最终请求完成）。

---

## 8. 最近行动排序和分页证据

- 请求参数：`snapshotPhaseId=<phaseId>&page=1&pageSize=5&sortBy=recordDate&sortOrder=desc`；
- 后端 SQL 排序：`recordDate DESC, createdAt DESC`；
- 后端 B13 验证同日期按 `createdAt` 倒序；
- 前端单测 F12 / 分页专项 P5 验证 pageSize=5 与参数；
- E2E 场景四构造 8 条记录（12-01..12-06 各 1 条 + 12-07 同日两条，间隔 40ms 创建）：页面只显示最新 5 条，顺序为“同日较晚 → 同日较早 → 12-06 → 12-05 → 12-04”，12-03 / 12-01 不显示；修改任务标题后历史记录仍显示快照标题，当前任务列表显示新标题。

---

## 9. 受阻记录过滤证据

- 请求参数：`snapshotPhaseId=<phaseId>&status=CONFIRMED&result=0&page=1&pageSize=5&sortBy=recordDate&sortOrder=desc`；
- 前端单测 F13 / P5 验证筛选参数；
- E2E 场景五构造 CONFIRMED+0%、CONFIRMED+NOT_EXECUTED、PENDING、CONFIRMED+60% 四种记录：受阻区只显示 1 条 CONFIRMED+0%，显示 Blocker 文本与“0% 受阻”徽标，不包含 NOT_EXECUTED 与 60% 记录；API 交叉校验仅返回该 0% 记录。

---

## 10. 待确认 total 计算证据

- 请求参数：`snapshotPhaseId=<phaseId>&status=PENDING&page=1&pageSize=5&sortBy=recordDate&sortOrder=desc`；
- 数量使用响应 `meta.pagination.total`，不使用当前页长度；响应缺少分页信息时按错误处理；
- 失败时 `[data-testid="pending-total"]` 显示“待确认数量暂不可用”，不显示 0；
- E2E 场景六构造 7 条 PENDING：显示“当前阶段有 7 条待确认执行记录”，列表最多 5 条，首条为 2026-12-07，点击“查看执行记录”进入对应 `/records/:id` 且标题正确；
- 单测 F11 验证 `pagination.total` 来源；E2E 场景七验证失败时不误报 0。

---

## 11. 任务统计公式与测试结果

定义：

- 当前有效任务集合 `effectiveTasks = phase.tasks.filter(task => !task.removedFromPlanAt && !task.deletedAt && task.status !== 'CANCELLED')`；
- 分子 `completedCount = effectiveTasks.filter(task => task.status === 'COMPLETED').length`；
- 分母 `currentTaskCount = effectiveTasks.length`；
- 分子与分母使用完全相同的集合；
- 展示：分母为 0 时显示“当前没有有效任务”；否则“当前有效任务完成 X / Y”；
- 附带说明：“不包含已移出、已软删除、已取消的任务。任务完成数量不代表阶段验收进度。”；
- 阶段任务列表仍展示 `phase.tasks` 全部历史任务（含已移出 / 已删除 / 已取消），并带对应徽标。

测试证据：

- 单测 F17 / F18 / F19 覆盖排除移出、删除、取消、分子分母同集合、零有效任务；
- E2E 场景二构造 7 个任务（有效待办、有效完成、已取消、已软删除、已移出、完成但删除、完成但移出）：统计显示“当前有效任务完成 1 / 2”，列表仍显示 7 行并保留徽标。

---

## 12. 请求竞态保护实现

- 页面卸载标记 `disposed`；`onBeforeUnmount` 置位并递增所有请求序号、abort 全部 `AbortController`；
- P：`phaseSequence` + `phaseController`，响应/异常/finally 均校验 `disposed`、序号、请求时 `phaseId` 与当前 `phaseId` 一致；
- T：`taskSequence` + `taskController`，首屏与多页均校验序号与 `phaseId`；失败时 abort 其他页；
- R：每个区块独立 `regionSequences[kind]` + `regionControllers[kind]`；
- 路由切换 `resetForRouteChange()` 立即清空 P / T / R 旧数据、错误、loading、请求编号并中止在途请求；
- `skipPhaseLoadingClear` 用于 goalId 纠正跳转期间避免提前清除 loading；
- 单测 F21 / F22 / F23 与分页专项 P7 / P8 覆盖快速切换清理旧数据、旧响应晚到不覆盖、卸载后不更新；
- E2E 场景九通过 `page.route` 将阶段 A 的 P / T / R 请求延迟 1500ms，快速切到阶段 B 并等待旧响应窗口结束后，页面仍只显示阶段 B 内容且无错误覆盖、无阶段 A 记录混入。

---

## 13. 路由 Goal ID 校验实现

- P 成功后比较 `data.goalId` 与当前路由 `route.params.goalId`；
- 不一致时不在错误目标下渲染可操作页面，设置 `skipPhaseLoadingClear` 并执行 `router.replace(routes.phaseDetail(data.goalId, data.id))`；路由监听触发 `resetForRouteChange()` 后重新加载；
- 返回链接：有 `phase` 时为 `routes.goalDetail(phase.goalId)`（“返回目标”），否则为 `routes.goals()`（“返回目标列表”）；
- 单测 F20 验证纠正目标；
- E2E 场景八访问 `/goals/wrong-goal-.../phases/:phaseId`，URL 自动纠正为真实目标路径，页面正常加载、无错误、无错误目标链接。

---

## 14. 已移出阶段操作门禁

当 `phase.removedFromPlanAt != null` 时：

- 隐藏“开始阶段”“暂停阶段”“恢复阶段”“执行阶段验收”“通过正式计划重新打开”按钮；
- 显示 `[data-testid="phase-removed-notice"]` 提示：“这个阶段已经移出当前正式计划，不能继续执行生命周期或阶段验收操作。如需重新纳入，请通过所属目标的 Working Plan 正式调整。”；
- 头部显示“已移出当前计划”徽标；
- 验收弹窗以 `acceptanceOpen && !isRemoved` 双重保护；
- 任务列表与历史执行事实仍可查看；软删除按钮仍可用（软删除仅设置 `deletedAt`）；
- 单测 F24（五个生命周期状态）覆盖；E2E 场景十验证按钮均不显示、提示可见、任务列表与历史记录仍可查看。

---

## 15. 软删除提示修正

- 确认弹窗文案：`将软删除阶段「…」。\n这只设置 deletedAt：不会删除 Task、执行记录或验收历史，也不会自动把阶段从正式计划移出。当前界面尚未提供已删除阶段恢复入口。`
- 成功提示文案：`阶段已软删除。历史任务、执行事实和验收记录仍然保留。当前界面尚未提供已删除阶段恢复入口。`
- 成功后跳转 `routes.goalDetail(target.goalId)`；
- 不承诺不存在的“已删除视图”恢复入口；
- 单测 F28 与 E2E 场景十二验证；场景十二同时通过 API 证明执行记录仍可按快照查询、任务仍存在、阶段主数据按既有规则返回 404。

---

## 16. 验收历史文案

- PASS 且有 `reason`：`验收说明：<reason>`；
- FAIL 且有 `reason`：`未通过原因：<reason>`；
- 无 `reason` 不渲染空标签；
- 保留 `planVersionId` 短 ID（`slice(0, 12) + '…'`）与时间展示；
- 不新增版本查询或分页；
- 单测 F26 / F27 与 E2E 场景十一验证 FAIL 原因必填、PASS 记录新增且旧 FAIL 历史保留、ACCEPTED 无普通“开始阶段”按钮、重新打开跳转 `routes.goalPlan(goalId)` 并携带 `?reopen=phaseId`。

---

## 17. 响应式与视觉检查

E2E 五视口真实浏览器检查（`tests/e2e/phase-detail.spec.ts` 最后一项，Chromium / Chrome headless，Asia/Hong_Kong，zh-CN）：

```text
1440 × 1000
1024 × 900
768 × 900
390 × 844
375 × 812
```

每视口实际断言（真实浏览器渲染结果，非 CSS 静态分析）：

- `document.documentElement.scrollWidth <= window.innerWidth + 1`（无横向溢出）；
- 长阶段标题 `h1.page-title`、长任务标题 `.task-name`、长 Blocker `.item-text` 的 `scrollWidth <= clientWidth + 1`（正常换行）；
- 执行记录区块与最近行动内容可见、完整可读；
- “执行阶段验收”按钮滚动可达、可见且高度 ≥ 44px；
- 打开验收弹窗：`.modal-panel` 完整位于视口内、无横向溢出、`.modal-body` 计算样式 `overflow-y` 为 `auto`/`scroll`；390 / 375 窄屏下 `scrollHeight > clientHeight` 且实际设置 `scrollTop` 后可滚动（`scrollTop > 0`）；
- 弹窗可正常关闭。

结论：五视口检查全部通过（该 E2E 测试在最终修正后的 PhaseDetail 专项中重新执行通过；原始实施阶段的全量回归中亦通过）。未额外保存截图文件；真实浏览器 E2E 断言结果即为视觉/响应式证据。

---

## 18. 后端测试结果（原始 Phase 4B-2 实施阶段历史证据）

> 以下结果来自原始 Phase 4B-2 实施阶段（`60217cc`）。最终修正提交 `a1eb073` 仅修改 Web 前端组件与前端单测，未修改任何后端源码或后端测试，因此**本次最终修正后没有重新执行后端全量测试**；以下数字为实施阶段历史执行结果，不是本次重跑结果。

实际命令与结果（原始实施阶段）：

```bash
pnpm --filter @actionos/server exec vitest run test/09-phase-execution-snapshot.test.ts
# 15 passed (15)

pnpm --filter @actionos/server test
# Test Files  9 passed (9)
# Tests       104 passed (104)
```

包含既有 Phase 4B-1 的 `08-task-detail.test.ts` 等全部既有后端测试，无回归。

---

## 19. 前端测试结果（最终修正后最新结果）

最终修正提交 `a1eb073` 之后重新执行的实际命令与结果：

```bash
pnpm --filter @actionos/web exec vitest run src/modules/phases/PhaseDetailView.spec.ts
# 1 test file passed
# 48 tests passed
# Exit Code: 0

pnpm --filter @actionos/web test
# Test Files  19 passed (19)
# Tests       189 passed (189)
# Exit Code: 0
```

说明：原始 Phase 4B-2 实施阶段（`60217cc`）记录的 PhaseDetail 专项为 44 项、Web 全量为 185 项；最终修正新增了 F10b、F10c、F10d、F10e 共 4 项测试，因此更新为 PhaseDetail 专项 **48 passed**、Web 全量 **189 passed**。

`PhaseDetailView.spec.ts` 覆盖：F1–F23、F24 五状态、F25–F30、F10b–F10e（错误状态与空状态互斥）、分页专项 P1–P10（T 单页/多页/任意页失败/重试完整重载、R 各区块筛选参数、R total 来自过滤总数、多页与旧响应不覆盖新路由、快速切换不混合 A/B、执行记录单页不超过 200、T 并发不超过 4）。

---

## 20. E2E 测试结果与质量检查

### 20.1 PhaseDetail E2E（最终修正后重新执行）

```bash
pnpm exec playwright test tests/e2e/phase-detail.spec.ts --trace=off --reporter=line --output=test-results-phase-detail
# Running 14 tests using 1 worker
# 14 passed (18.4s)
# Exit Code: 0
```

`phase-detail.spec.ts` 覆盖：场景一基本信息、场景二任务统计、场景三历史阶段归属（真实 Working Plan 迁移）、场景四最近行动排序与快照标题、场景五 0% 受阻过滤、场景六待确认总数与详情跳转、场景七 P/T 失败隔离（1 项）与三 R 区块失败隔离（1 项）、场景八 goalId 纠正、场景九请求竞态、场景十移出阶段门禁、场景十一验收 FAIL/PASS/重开流程、场景十二软删除、五视口检查。

### 20.2 整个项目 E2E（原始实施阶段历史证据）

```bash
pnpm exec playwright test --trace=off --reporter=line --output=test-results-full
# 41 passed (1.2m)
```

说明：全量 41 项（含既有 E2E 27 项）全部通过、无回归的结果来自原始 Phase 4B-2 实施阶段。最终修正提交 `a1eb073` 未修改 E2E 源码，因此**本次最终修正后没有重新执行整个项目 E2E**，上述 41 项为历史执行结果，不是本次重跑结果。

### 20.3 最新质量检查结果（最终修正之后实际执行并通过）

```bash
pnpm typecheck
# packages/shared typecheck: Done
# packages/schemas typecheck: Done
# apps/server typecheck: Done
# apps/web typecheck: Done
# Exit Code: 0

pnpm lint
# eslint .
# 无错误输出
# Exit Code: 0

pnpm build
# server tsup 构建成功
# web vite 构建成功
# Exit Code: 0
```

汇总：PhaseDetail 前端专项单测 48 passed；Web 全量单测 189 passed；TypeScript 类型检查、ESLint、Build 全部通过（Exit Code 0）；PhaseDetail E2E 14 passed（18.4s，Exit Code 0）。

---

## Phase 4B-2 最终修正：错误状态与空状态互斥

对应 Commit：`a1eb073f65340113cc7c9225b6ab0b4d3607544e`（`fix(web): 修复阶段执行情况错误状态与空状态同时显示`）。

### 原问题

最近行动、最近受阻和待确认三个区域中，错误提示与成功空状态的显示条件不完全互斥。当请求失败且没有 `requestId` 时，可能同时显示错误提示和空状态提示，造成用户误以为当前阶段没有记录。

### 修正文件

- `apps/web/src/modules/phases/components/PhaseExecutionOverview.vue`
- `apps/web/src/modules/phases/PhaseDetailView.spec.ts`

### 修正内容

三个执行记录区域统一采用互斥状态：

1. **error**：显示错误提示和可用的请求编号；
2. **loading**：显示加载状态；
3. **success**：显示执行记录或成功空状态。

错误状态下不再显示成功空状态。待确认区域发生错误时，数量显示“待确认数量暂不可用”，不再错误显示 0。

### 新增测试

| 测试编号 | 测试内容 |
|---|---|
| F10b | 最近行动失败且没有 requestId |
| F10c | 最近受阻失败且没有 requestId |
| F10d | 待确认失败且没有 requestId |
| F10e | 三个区块失败且均提供 requestId |

前三项测试还验证了错误区块不影响其他正常区块，以及独立重试能够恢复正常。

---

## 21. Git 状态

最终状态：

```text
代码仓库：ReAoid/ActionOS
分支：main

Phase 4B-1：
0d1d6653c099a151b0dc846da4e935038bd4a426

Phase 4B-2 实施：
60217cc5680c0a76c0ad90a4e0570e7895d2d065

Phase 4B-2 最终修正：
a1eb073f65340113cc7c9225b6ab0b4d3607544e

当前 main HEAD：
a1eb073f65340113cc7c9225b6ab0b4d3607544e
```

两个阶段提交的文件变更范围：

Phase 4B-2 实施提交（`60217cc`）：

- `apps/server/src/repositories/execution-repository.ts`
- `apps/server/test/09-phase-execution-snapshot.test.ts`
- `apps/web/src/modules/phases/PhaseDetailView.spec.ts`
- `apps/web/src/modules/phases/PhaseDetailView.vue`
- `apps/web/src/modules/phases/components/PhaseExecutionOverview.vue`
- `packages/schemas/src/index.ts`
- `tests/e2e/phase-detail.spec.ts`

最终修正提交（`a1eb073`）：

- `apps/web/src/modules/phases/PhaseDetailView.spec.ts`
- `apps/web/src/modules/phases/components/PhaseExecutionOverview.vue`

说明：

- 两个 Commit 均已提交并 Push 至 GitHub `main`，最新提交 `a1eb073` 的父提交为 `60217cc`；
- GitHub 当前未返回这两个提交对应的 CI 状态检查或 Push workflow 运行记录；**不能据此认为 CI 已通过**，仅表示暂无 CI 记录可引用；
- `docs/` 被 `.gitignore:37` 忽略，本报告不会出现在 `git status` 中；本次报告更新未执行任何 Commit / Push / Reset / Clean / 分支切换。

---

## 22. 未完成事项

按规范范围，**无未实现项**。以下事项明确属于范围外、按规范未做：

- 已删除阶段恢复入口 / 已删除阶段管理页面（规范明确不属于本阶段，界面文案已如实说明）；
- 验收历史版本查询与分页（规范明确不新增）；
- 阶段执行情况转阶段验收进度（规范明确禁止）；
- `ContextBreadcrumb`、`RelatedObjectLinks`（留到 Phase 5）；
- 全局共享组件抽取、全局设计系统调整（规范禁止）。

说明：Phase 4B-2 本身已完成实施、独立源码审查、审查问题修正，并已提交与 Push；上述事项属于规范范围外、按规范未做的内容。另：Phase 4B-1 的窄屏视觉回归遗留问题属于 Phase 4B 整体验收的遗留事项，不属于 Phase 4B-2 的未完成工作。

---

## 23. 已知风险

1. **T 多页请求量**：当前任务摘要需要加载该阶段全部任务（`pageSize=200`，并发 ≤ 4），阶段任务超过 1000 条时会产生较多请求；已通过并发上限与失败中止控制，但未实现按需分页/虚拟滚动（规范要求按 Task ID 匹配全部当前任务最近记录）。
2. **`latestExecution` 语义**：后端 `findLatestByTask` 按 `createdAt DESC` 取最近创建记录，不保证 `recordDate` 最大；页面已用“最近记录”文案与说明明确该语义，避免误解为绝对最近发生行动。
3. **`json_extract` 无索引**：`snapshotPhaseId` 过滤使用 `json_extract(task_snapshot_json, '$.phaseId')`，本地 SQLite 数据量下可接受，大数据量下为全表扫描；规范禁止新增数据库字段/迁移，因此未增加生成列或索引。
4. **goalId 纠正的双次加载**：URL `goalId` 不匹配时先请求 P 校验，再 `router.replace` 触发路由监听重新加载 P/T/R；这是为保证不在错误目标下展示可操作页面的有意行为。
5. **验收 FAIL 后重新进入待验收**：按现有状态机，FAIL 后阶段回到 ACTIVE，需通过新的任务完成动作重新触发 `PENDING_ACCEPTANCE`（E2E 场景十一通过正式 Working Plan 补充任务并完成来验证，未修改状态机）。
6. **后端排序测试的时间控制**：`09-phase-execution-snapshot.test.ts` 为验证同日期 `createdAt DESC`，直接更新测试数据库中的 `created_at` 字段构造确定性顺序；不影响生产逻辑。
7. **测试临时目录**：E2E 使用 `--output=test-results-*` 避免沙箱删除保护；本次已清理 `test-results-phase-detail`、`test-results-full`、`playwright-report`；仓库原有被忽略的 `test-results/` 目录未改动。

---

## 24. 范围外修改说明

- 未修改 TaskDetailView、TaskDetailView.spec.ts、TasksView、GoalDetailView、Phase3 层级树、RecordsView、RecordDetailView、全局设计系统、全局 Hierarchy、ContextBreadcrumb、RelatedObjectLinks；
- 未新增全局共享组件：`PhaseExecutionOverview.vue` 仅位于 `apps/web/src/modules/phases/components/`；
- 未修改 Goal / Phase / Task 状态机、阶段验收前置条件、PASS/FAIL 规则、Working Plan 提交规则、Task ID、Task 正式定义、TaskSnapshot 已保存历史内容、ExecutionRecord 生成/确认/软删除规则；
- 未新增 Execution Card、once/daily/weekly 执行模式字段、阶段恢复管理页面、验收历史版本查询/分页、数据库字段或迁移；
- 除规范要求的 `snapshotPhaseId` 只读查询扩展与 PhaseDetail 相关文件外，无其他源码改动。

---

## 最终状态分类汇总

| 类别 | 最终状态 |
|---|---|
| PhaseDetail 主功能 | 已实现并通过源码审查 |
| snapshotPhaseId | 已实现并通过后端专项测试 |
| P/T/R 独立加载与错误隔离 | 已实现并通过测试 |
| T 多页与并发控制 | 已实现并通过测试 |
| 请求竞态保护 | 已实现并通过测试 |
| 阶段任务统计 | 已实现并通过测试 |
| 阶段操作门禁 | 已实现并通过测试 |
| 错误状态与空状态互斥 | 已修正并通过新增测试 |
| PhaseDetail 前端专项测试 | 48 passed |
| Web 全量单元测试 | 189 passed |
| PhaseDetail E2E | 14 passed |
| Typecheck / Lint / Build | 全部通过 |
| Git 提交与 Push | 已完成 |

最终审查结论：`PASS WITH CONDITIONS`

说明：Phase 4B-2 的代码实施、最终修正和指定测试均已完成。独立源码审查发现的问题已修正并通过针对性复查。GitHub 暂无 CI 状态记录。后端全量测试 104 项与整个项目 E2E 41 项为原始 Phase 4B-2 实施阶段的历史执行结果，本次最终修正未修改后端或 E2E 源码，未重新执行这两项；最新重新执行的证据为 PhaseDetail 专项 48 项、Web 全量 189 项、Typecheck、Lint、Build 与 PhaseDetail E2E 14 项。Phase 4B-1 的窄屏视觉回归遗留问题属于 Phase 4B 整体验收遗留事项，不计入 Phase 4B-2 未完成工作。
