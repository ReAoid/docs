# Phase 2 正式验收核查报告：Overview 总览页面

- 核查对象：`UI-PHASE-02 v1.0` Phase 2（Overview 总览页面）
- 核查依据：UI-PHASE-02 v1.0、`docs/frontend/PHASE_2_IMPLEMENTATION_REPORT.md`、UI-001 前端信息架构与 UI 重构规范、Phase 0.1 前端审查报告与实施计划、当前实际源码
- 核查方式：**只读代码审查 + 独立运行现有测试**（未修改任何代码、样式、配置、测试或业务逻辑，仅生成本报告）
- 核查日期：2026-12-22
- 最终结论：**PASS WITH CONDITIONS**（无阻断性缺陷；存在需要产品确认的 A-02 完整意图差距、边界限制与报告勘误，详见 §7–§9）

---

## 1. 核查范围

### 1.1 源码与文件

| 类别 | 文件 |
| --- | --- |
| Overview 页面与组件 | `apps/web/src/modules/overview/OverviewView.vue`、`overviewModel.ts`、`useOverviewData.ts`、`components/OverviewSummaryCards.vue`、`OverviewNextAction.vue`、`OverviewTodayDigest.vue`、`OverviewAttentionList.vue`、`OverviewGoalList.vue` |
| Overview 单元测试 | `apps/web/src/modules/overview/overviewModel.spec.ts`、`useOverviewData.spec.ts` |
| E2E 测试 | `tests/e2e/overview.spec.ts`、`tests/e2e/app.spec.ts`（差异部分）、`playwright.config.ts`、`tests/e2e/start-server.mjs` |
| 共享类型/路由/样式 | `apps/web/src/shared/api/types.ts`、`shared/utils/routes.ts`、`shared/utils/format.ts`、`app/router.ts`、`assets/main.css`、`stores/app.ts` |
| 后端只读核对 | `apps/server/src/services/execution-service.ts`、`task-service.ts`、`plan-service.ts`、`phase-service.ts`、`workflow.ts`、`repositories/execution-repository.ts`、`packages/schemas/src/index.ts` |
| 报告与仓库状态 | `docs/frontend/PHASE_2_IMPLEMENTATION_REPORT.md`、`git status` / `git diff` / `git log`、`.gitignore` |

### 1.2 独立执行的命令（Node 24.11.0，pnpm 11.21.0）

| 命令 | 结果 |
| --- | --- |
| `pnpm typecheck` | 通过（4 个 workspace） |
| `pnpm lint` | 通过 |
| `pnpm --filter @actionos/web test` | 通过：10 文件 / 33 用例（含新增 14 例） |
| `pnpm --filter @actionos/server test` | 通过：7 文件 / 75 用例 |
| `pnpm test:e2e` | 通过：14/14（44.3s），其中 `overview.spec.ts` 3/3 |
| `pnpm build` | 通过（server 与 web 均成功，产出 `OverviewView-*.js`） |

> 默认 PATH 的 Node 为 v22.23.4；按 README「本仓库在 Node.js 24.11 上验证」，本次核查使用 `/e/DevelopmentEnvironment/nodeJs/Ins` 下的 v24.11.0。

### 1.3 核查边界

- 仅核查 Phase 2 授权范围；未进入 Phase 3，未评价 Goals/Tasks/Records 等页面重构。
- 未修改任何源码、样式、配置、测试、业务逻辑；仅写入本报告。
- 本次运行测试产生的 `playwright-report/`、`test-results/` 与 `dist/` 均被 `.gitignore` 忽略，不改变源码差异。

---

## 2. 源码证据

### 2.1 统计与阻塞口径

- `apps/web/src/modules/overview/overviewModel.ts:69-74`：
  ```ts
  return schedule.items.filter(
    (item) => item.status === 'CONFIRMED' && item.result === 0 && item.recordDate === today,
  )
  ```
- `overviewModel.ts:86-119`：`deriveOverviewSummary` 中活跃目标取 `ACTIVE.total`；阶段统计基于已加载目标的 `currentPhase?.status`；`phaseScopeReady` 要求三组均非 loading 且无 error；待确认记录取 `pendingRecordsTotal`；今日阻塞取 `getTodayBlockedRecords(...).length`，schedule 加载中/失败/缺失时为 `null`。
- 服务端对照证据：
  - `apps/server/src/services/execution-service.ts:395-401`：`counts.blockedZero` 仅按 `item.result === 0` 计算，未限制 `status` 与 `recordDate`。前端没有直接使用该字段，口径正确。
  - `apps/server/src/repositories/execution-repository.ts:154-171`：`listSchedule` 的查询条件包含 `executionRecords.deletedAt IS NULL`、`tasks.deletedAt IS NULL`、`tasks.removedFromPlanAt IS NULL` 与 `coalesce(actualDate, plannedDate) = date`。这是 A-01 的边界限制来源（见 §7）。
  - `apps/web/src/shared/api/types.ts:279`：`ScheduleItem = ExecutionRecordItem`，包含 `recordDate/status/result/blocker/taskStatus/taskPriority/taskPlannedDate/taskPlannedTime/taskRemovedFromPlanAt/taskDeletedAt/goalStatus/phaseStatus` 等真实字段。

### 2.2 推荐候选、排序与理由

- `overviewModel.ts:185-198` `isExecutableTaskContext`：排除 `taskDeletedAt` / `taskRemovedFromPlanAt`；任务状态仅允许 `TODO` / `IN_PROGRESS`；目标必须 `ACTIVE`；有 `phaseId` 时阶段必须 `ACTIVE`。
- `overviewModel.ts:310-353`：候选来源仅为 `schedule.items` 与 `pendingRecords`（且只取 `status === 'PENDING'`）；`goal` 必须存在于已加载 `goals` 中；同一任务去重并合并 `todaySchedule / pendingRecord / todayPending`。
- `overviewModel.ts:170, 224-243`：评分规则与实施报告一致（目标/任务优先级 30/20/10；任务 IN_PROGRESS +12 否则 +4；阶段 ACTIVE +8；今日待确认 +25 否则今日安排 +12；待确认记录 +6；任务计划日期已过 +14 / 今天 +8；目标截止已过 +15 / 7 天内 +8）。
- `overviewModel.ts:200-222`：理由全部来自真实字段（今日安排状态、目标/任务优先级、任务/阶段状态、待确认记录、任务计划日期、目标截止日期），未出现虚构字段。
- `overviewModel.ts:380-385`：排序为 score 降序 → `taskPlannedTime` 升序（空值 `'99:99'`）→ `taskTitle`（`zh-CN`）。
- `overviewModel.ts:388-393`：`pickNextAction` 返回首个未被忽略候选，全部忽略返回 `null`。
- `useOverviewData.ts:131-142`：推荐可用性：目标或 schedule 加载中 → `loading`；目标组失败 → `unavailable`（「目标数据加载失败…」）；schedule 失败/缺失 → `unavailable`（「今日安排加载失败…」）。
- 服务端对照证据：
  - `apps/server/src/services/task-service.ts:105-141`：`assertDependenciesCompleted` 与 `assertExecutionEligible` 额外校验前置任务已完成；`task-service.ts:160-163` START 时调用。
  - `apps/server/src/services/execution-service.ts:116-137`：创建安排时也校验前置任务完成。
  - `apps/server/src/services/plan-service.ts:311-321`：`currentPhase` 顺序为 ACTIVE → PENDING_ACCEPTANCE → 首个非 ACCEPTED → null。
  - `apps/server/src/services/phase-service.ts:100-117`：阶段 START 要求前序阶段全部 ACCEPTED 且不存在其他 ACTIVE 阶段。

### 2.3 数据加载、阶段队列与失败隔离

- `useOverviewData.ts:167-233`：
  - 目标组：`GET /goals?status=...&page=1&pageSize=200`，写入 `state.items` 与 `result.meta.pagination?.total ?? null`；失败写入 error 且 `total = null`。
  - 待确认记录：`GET /execution-records?status=PENDING&recordDate=${today}&page=1&pageSize=5&sortBy=recordDate&sortOrder=desc`，`data.slice(0, 5)`，总数取 `pagination.total`；失败清空列表、total 置 null、写入 error。
  - 今日安排：`GET /schedule?date=${encodeURIComponent(today)}`；失败 `schedule = null` 并写入 error。
  - 三处均使用递增请求序号（`goalRequestSequences` / `pendingRecordsSequence` / `scheduleSequence`），旧响应不会覆盖新请求结果。
- `useOverviewData.ts:242-321`：阶段详情队列 `pumpPhaseQueue` 以 `activePhaseLoads < MAX_CONCURRENT_PHASE_LOADS`（4）出队；`phaseInFlight` 同目标复用同一 Promise；`phaseCache` 仅缓存成功结果；`.catch` 只写该目标 `phaseStates[goalId].error`；`clearPhaseCache` 递增 `phaseGeneration`、清空缓存/在途/状态/队列，旧响应因 generation 不匹配被丢弃。
- `useOverviewData.ts:323-333`：忽略推荐仅修改 `ignoredTaskIds`（`ref<Set<string>>`），无任何 API 写操作；`resetIgnoredRecommendations` 可恢复。
- `useOverviewData.ts:335-362`：`loadInitial` 固定并行 5 个请求；`refreshAll` 先 `clearPhaseCache()` 再 `loadInitial()`；`reloadForDateChange` 仅重载待确认记录与 schedule；`retryFailedGoalGroups` 只重试有 error 的组。
- 全模块只读检查：`apps/web/src/modules/overview/` 中不存在 `api.post/put/patch/delete` 或 `fetch(` 调用（grep 结果为空）。

### 2.4 页面组件与状态呈现

- `OverviewView.vue:54-70`：阶段统计提示在 `phaseScopeReady` 为 false 时显示「仅统计当前已加载目标范围内；数据未完整时不显示数字。」；`goalScopePartial` 时显示「已加载 x / 共 y 个关注目标」。
- `OverviewView.vue:72-121`：4 张摘要卡的 loading / unavailable 逻辑；`unavailable` 时值为 `null` 并显示 `—` 与「数据不可用，未以 0 代替。」。
- `OverviewView.vue:123-168`：`retrySummary` 按卡片类型只重试对应数据；`refresh` 清缓存后重载 5 请求并重新加载仍展开目标；`toggleGoal` 首次展开才调用 `loadGoalPhases`。
- `OverviewSummaryCards.vue:45-52`：数值渲染（有值 / loading `…` / 不可用 `—`）；`59-66` 不可用时显示重试按钮。
- `OverviewNextAction.vue:91, 117-135`：接受推荐为 `RouterLink` 到 `routes.taskDetail(taskId)`；忽略触发 `emit('ignore', taskId)`；手动选择为 `RouterLink` 到 `routes.tasks()`；边界说明文案存在。
- `OverviewNextAction.vue:139-168`：空状态区分「已忽略当前推荐」（含恢复按钮）与「暂时没有可靠的可执行任务」。
- `OverviewTodayDigest.vue:43-47, 48-136`：schedule 失败显示 ErrorBlock；loading 且无数据显示 LoadingBlock；阻塞指标与明细使用 `blockedRecords.length`，标注「今日 + 0% + CONFIRMED」，空时显示「今天没有已确认的 0% 阻塞记录。」。
- `OverviewAttentionList.vue:49-90, 105-145`：待确认执行记录与待验收阶段为两个独立 `<section>`，各自错误块、加载态、空状态、重试事件（`retryRecords` / `retryGoals`）与跳转入口；副标题分别说明「仅统计记录日期为今天的 PENDING 记录」与「依据真实 Phase 状态 PENDING_ACCEPTANCE 统计；仅统计当前已加载目标范围」。
- `OverviewGoalList.vue:47-54, 92-103`：组头范围标签与错误/加载/空状态；错误时 ErrorBlock 替换卡片列表；`162-204` 展开面板的 loading / error / data / 空态与 `aria-expanded` / `aria-controls`。

---

## 3. A-01 / A-02 / A-03 核查结果

### 3.1 A-01 阻塞事项

| 核查点 | 结论 | 证据 |
| --- | --- | --- |
| 当前业务日期 | 通过 | `getTodayBlockedRecords(schedule, today)` 要求 `item.recordDate === today`；`today` 来自 `app.today`（业务时区）。 |
| `result === 0` | 通过 | 同上；`100/60/30/NOT_EXECUTED/null` 均不匹配。 |
| `status === 'CONFIRMED'` | 通过 | 同上；PENDING 0% 被排除。 |
| 是否错误计入 PENDING / NOT_EXECUTED / 历史 / 其他结果 | 未发现 | `overviewModel.spec.ts:209-237` 构造 5 类记录并断言仅 `blocked` 入选；E2E 造数 0%+CONFIRMED 后断言计数与 blocker 文本（`tests/e2e/overview.spec.ts:133-139, 242-249`）。 |
| 统计失败是否显示不可用而非 0 | 通过 | `deriveOverviewSummary` 在 `scheduleLoading || scheduleError || !schedule` 时返回 `null`；`OverviewTodayDigest.vue:43` 错误时整块 ErrorBlock，不渲染 0。 |
| 未使用服务端 `counts.blockedZero` | 通过 | 代码未引用该字段；服务端该字段仅按 `result === 0` 统计（`execution-service.ts:399`），前端口径更严格。 |

**边界发现（非阻断）**：阻塞统计以 `/schedule` 的 `items` 为源，而服务端 `listSchedule` 排除已软删除任务、已移出计划任务及已删除记录（`execution-repository.ts:161-168`）。因此若某条「今日 + 0% + CONFIRMED」记录所属任务随后被移出计划/删除，该记录不会出现在 schedule，也不会计入 Overview 阻塞数。这是复用 Schedule 数据源的既有边界，已在 §7 记录，需产品确认是否接受。

### 3.2 A-02 下一步行动

#### 系统推荐

| 核查点 | 结论 | 证据 |
| --- | --- | --- |
| 候选来源真实 | 通过 | 仅 `schedule.items` 与 `pendingRecords`（`status === 'PENDING'`），且目标必须在已加载目标中；未虚构字段或来源。 |
| 排序符合实现规则 | 通过 | `scoreDraft` 与报告规则逐项一致；排序 score 降序 → `taskPlannedTime` → 标题；单测覆盖 `task-high` 先于 `task-low`（`overviewModel.spec.ts:322-359`）。 |
| 理由来自真实字段 | 通过 | `buildReasons` 仅读取 draft 的真实字段；单测断言理由集合及输入对象未被修改（`overviewModel.spec.ts:299-320`）。 |
| 是否可能推荐不可执行任务 | **存在边界缺口（非阻断）** | 前端已校验未删除/未移出、任务 TODO/IN_PROGRESS、目标 ACTIVE、阶段 ACTIVE；但未校验任务前置依赖，服务端 START/COMPLETE 还要求 `assertDependenciesCompleted`（`task-service.ts:105-140`）。首屏接口未暴露依赖完成状态，计划提交后可新增依赖（`plan-service.ts:799-800` 插入依赖，无任务状态约束），极端场景下可能推荐出后端会拒绝执行的任务；点击后仅进入任务详情，由后端兜底拒绝，不会自动写入。 |
| 数据不足时显示不可用 | 通过 | 目标组失败/加载中或 schedule 失败/加载中时 `recommendationAvailability` 为 `unavailable`/`loading`，不生成随机替代；单测 `useOverviewData.spec.ts:326-342` 覆盖目标失败。 |

#### 接受推荐

- 实现为 `<RouterLink :to="routes.taskDetail(recommendation.taskId)">`（`OverviewNextAction.vue:117-123`），路由 `/tasks/:taskId` 对应既有 `TaskDetailView.vue`（`router.ts:23`）。
- 未调用任何写入 API；`overview` 模块 grep 无 `api.post/put/patch/delete`。
- E2E 实际点击后断言 URL 与 H1 为任务标题（`tests/e2e/overview.spec.ts:204-209`）。
- **结论：通过**。不修改正式计划、任务状态或目标优先级。

#### 忽略推荐

- 仅调用 `ignoreRecommendation(taskId)` 更新 `ignoredTaskIds`（内存 `Set`），无持久化、无 API 写入；推荐展示切换到下一候选或空状态（`OverviewNextAction.vue:139-168`）。
- 可恢复：`resetIgnoredRecommendations()` 清空集合；全部候选被忽略时界面提供「恢复已忽略」按钮（`OverviewNextAction.vue:141-151`）。
- 单测断言忽略前后 `loadedGoals/pendingRecords/schedule` 序列化结果完全一致（`useOverviewData.spec.ts:500-523`）。
- **次要 UX 发现（非阻断）**：若只忽略部分候选且仍有下一候选展示，界面不显示恢复入口（`ignoredCount` 仅在 `allIgnored` 分支使用）；需全部忽略后才可恢复。E2E 仅验证忽略后推荐标题消失（`overview.spec.ts:211-212`），未点击恢复按钮。

#### 手动选择（重点核查）

| 层级 | 当前实现 | 说明 |
| --- | --- | --- |
| 1. 进入任务列表 | **已实现** | `OverviewNextAction.vue:132-134` 为 `RouterLink` 到 `routes.tasks()`；E2E 点击后断言 URL `/tasks` 与 H1（`overview.spec.ts:214-218`）。 |
| 2. 选择一个任务 | **未在 Overview 内实现** | 仅在跳转后的 `/tasks` 页面由既有任务列表提供查看/进入任务详情等能力，Overview 没有任务选择控件或选择状态。 |
| 3. 将选择结果作为下一步行动 | **未实现** | 无「当前下一步行动」状态、无选中任务回显、无会话或后端持久化；Overview 的推荐区域仍只展示系统推荐。 |

**与 A-02 完整产品意图的差距**：当前仅实现第 1 项「进入任务列表」，未实现「选择某个任务并将其作为当前下一步行动」。Phase 2 规范对「手动选择」的最低要求是进入现有任务列表且不自动改优先级，因此实现符合本阶段最低约束；但若产品要求 Overview 真正承接用户的自主选择结果，则存在功能差距，需要产品负责人确认是否纳入后续阶段及持久化方案。本阶段未擅自增加数据库字段或后端 API。

### 3.3 A-03 待处理事项

| 核查点 | 结论 | 证据 |
| --- | --- | --- |
| 待确认记录日期与状态 | 通过 | 请求固定 `status=PENDING&recordDate=${today}&page=1&pageSize=5&sortBy=recordDate&sortOrder=desc`（`useOverviewData.ts:191-216`）；服务端按 `coalesce(actualDate, plannedDate) = recordDate` 过滤（`execution-repository.ts:66-68`）。 |
| 使用服务端 `pagination.total` | 通过 | `pendingRecordsTotal = result.meta.pagination?.total ?? null`；卡片与区域计数均使用该值；失败/缺失显示 `—`（`OverviewSummaryCards.vue:45-52`、`OverviewAttentionList.vue:45-47`）。 |
| 待验收阶段依据真实 Phase 状态 | 通过 | `getPendingAcceptancePhaseEntries` 仅筛选 `goal.currentPhase?.status === 'PENDING_ACCEPTANCE'`（`overviewModel.ts:76-84`）；无任务完成率/比例推导。 |
| 是否存在任务完成率推导 | 未发现 | Overview 模块未使用 `taskCount/completedTaskCount` 计算阶段待验收；仅 `OverviewGoalList` 展示真实 `acceptedPhaseCount / phaseCount`（阶段验收计数）。 |
| 两种事项独立显示、独立重试 | 通过 | `OverviewAttentionList.vue` 两个独立 section；`retryRecords` 只调用 `loadPendingRecords`，`retryGoals` 只调用 `retryFailedGoalGroups`；各自 ErrorBlock 独立。 |
| 局部统计是否被描述为全局 | 未发现 | 待确认记录明确「仅统计记录日期为今天的 PENDING 记录」；待验收阶段与进行中阶段均标注「仅统计当前已加载目标范围」；E2E 断言提示可见（`overview.spec.ts:190`）。 |
| 失败显示不可用而非 0 | 通过 | `pendingRecordsError` 时区域计数 `—` 并显示错误块；`goalsError` 时待验收阶段计数 `—` 并显示错误块；摘要卡 `unavailable` 同样显示 `—`。 |

**边界说明**：待验收阶段基于服务端 `currentPhase` 计算；正常流程下阶段 START 要求前序全部 ACCEPTED 且不存在其他 ACTIVE 阶段（`phase-service.ts:100-117`），每个目标不会同时存在多个待验收阶段。若未来出现异常数据（同时存在 ACTIVE 与 PENDING_ACCEPTANCE 阶段），`currentPhase` 优先取 ACTIVE，可能漏计非 current 的待验收阶段；属低概率数据一致性边界，非本阶段缺陷。

---

## 4. 数据加载与统计核查

### 4.1 首屏请求与 N+1

- `useOverviewData.ts:335-343` `loadInitial` 并行发起 5 个请求，与规范一致：
  1. `/goals?status=ACTIVE&page=1&pageSize=200`
  2. `/goals?status=PENDING_ACCEPTANCE&page=1&pageSize=200`
  3. `/goals?status=ON_HOLD&page=1&pageSize=200`
  4. `/execution-records?status=PENDING&recordDate=${today}&page=1&pageSize=5&sortBy=recordDate&sortOrder=desc`
  5. `/schedule?date=${today}`
- 单测精确断言调用数组（`useOverviewData.spec.ts:256-263`），并断言无 `/overview` 请求。
- 首屏不请求 `GET /goals/:id/overview`；E2E 在展开前断言 `overviewRequests.length === 0`（`overview.spec.ts:193, 257`），展开后断言出现对应目标请求（`overview.spec.ts:259-261`）。
- 未发现隐藏 N+1：无逐任务/逐记录请求；阶段详情仅在用户展开单个目标时请求一次，同目标去重。全局壳层（AppLayout/设置等）的既有请求不属于 Overview 数据请求，本模块未额外触发。

### 4.2 并发、缓存、刷新与重试

- 并发上限：`MAX_CONCURRENT_PHASE_LOADS = 4`（`overviewModel.ts:11`）；`pumpPhaseQueue` 在 `activePhaseLoads < 4` 时出队（`useOverviewData.ts:242-282`）；单测验证 g1–g4 先发、g5 在 g1 完成后才发、g6 随后（`useOverviewData.spec.ts:346-396`）。
- 去重：`phaseInFlight` 返回同一 Promise；单测 `loadGoalPhases('g1') === promises[0]` 且无新增请求。
- 缓存：`phaseCache` 仅缓存成功结果；命中后不请求；单测 `calls.length === 0`。
- 刷新清理：`clearPhaseCache` 递增 generation、清空 cache/inFlight/phaseStates/queue；单测验证 `refreshAll` 后 `phaseStates.g1` 为 undefined 且 5 个首屏请求重新发出（`useOverviewData.spec.ts:432-453`）。
- 独立重试：`retryGoalPhases` 仅请求失败目标；单测 `bad` 失败后重试仅产生 `['/goals/bad/overview']`，`good` 保持数据（`useOverviewData.spec.ts:398-430`）；待确认记录重试仅重发 `/execution-records?...`（`useOverviewData.spec.ts:313-323`）。
- 竞态/过期数据：目标组、待确认记录、schedule 均有递增序号校验；阶段请求以 generation 校验丢弃刷新前旧响应；旧请求的 `finally` 不写入新状态。
- 失败隔离：单目标阶段失败只写该目标 `phaseStates[goalId].error`，不影响其他目标；目标组失败不影响其他已成功区域；待确认记录失败不影响 schedule/目标。UI 层错误块隐藏旧列表，摘要返回 null，推荐在目标/schedule 失败时不可用，未发现失败数据污染成功展示。

### 4.3 推荐数据范围

- 候选严格来自今日 `schedule.items` 与前 5 条今日待确认记录（`useOverviewData.ts:191-216` + `overviewModel.ts:310-353`）。
- 与 Phase 2 规范关系：符合「首屏只加载这些数据、不得为推荐额外扩展数据源」的约束；不会产生虚构候选。
- 限制：若今日待确认记录超过 5 条且某任务不在今日 schedule 中，第 6 条及以后的记录不会进入候选；这是覆盖面限制而非错误推荐。已作为已知 MVP 限制记录；本阶段不扩大数据来源。

### 4.4 目标分页与统计

- 三组均 `pageSize=200`（`overviewModel.ts:9`、`useOverviewData.ts:172-176`）。
- 活跃目标用服务端 `pagination.total`，单测 `total: 12, items: 1` 断言 `activeGoalCount === 12` 且 `goalScopePartial === true`（`overviewModel.spec.ts:121-142`）。
- 超过 200 条时：组头 `groupRangeLabel` 显示 `已加载 N / 共 T 个`（`OverviewGoalList.vue:47-54`）；摘要提示显示 `已加载 x / 共 y 个关注目标`（`OverviewView.vue:54-70`）；未把局部统计描述为全局。
- 加载失败时：任一组 error → `phaseScopeReady = false` → 进行中/待验收阶段返回 `null`（显示 `—`），提示「数据未完整时不显示数字」；`goalTotalCount = null`；不把部分统计当作完整统计。单测覆盖（`overviewModel.spec.ts:185-207`）。
- 边界：若某组 `pagination.total` 缺失（`null`）但请求成功，`goalScopePartial` 为 false、摘要提示不会显示「共 T 个」；现有 API 始终返回分页信息，风险低。

---

## 5. 交互核查

| 交互 | 源码实现 | E2E/单测验证 | 结论 |
| --- | --- | --- | --- |
| 接受推荐 | `RouterLink` → `/tasks/:taskId` | E2E 点击并断言 URL 与 H1 任务标题（`overview.spec.ts:204-209`） | 通过，仅跳转不写业务数据 |
| 忽略推荐 | 会话内 `ignoredTaskIds`；隐藏当前推荐 | E2E 点击后推荐标题消失（`overview.spec.ts:211-212`）；单测覆盖下一候选与全部忽略（`overviewModel.spec.ts:322-359`、`useOverviewData.spec.ts:457-524`） | 通过；部分忽略时无恢复入口（非阻断） |
| 恢复已忽略 | 全部忽略时按钮调用 `resetIgnoredRecommendations` | 单测覆盖 reset；E2E 未点击恢复按钮 | 逻辑通过；E2E 覆盖不足（建议补充） |
| 手动选择 | `RouterLink` → `/tasks` | E2E 点击并断言 `/tasks` 与 H1（`overview.spec.ts:214-218`） | 仅实现「进入任务列表」，未实现选择并设为下一步行动（见 §3.2） |
| 待确认记录入口 | 行内「查看记录」→ `/records/:id`；卡片「全部记录」→ `/records` | E2E 点击行内链接并断言 `/records/:id` 与 H1（`overview.spec.ts:221-229`） | 通过 |
| 待验收阶段入口 | 行内「进入阶段」→ `/goals/:goalId/phases/:phaseId` | E2E 点击并断言 URL（`overview.spec.ts:232-240`） | 通过 |
| 今日阻塞入口 | 阻塞记录链接 → `/records/:id` | E2E 点击并断言 `/records/:id`（`overview.spec.ts:242-249`） | 通过 |
| 展开/收起阶段详情 | 展开时 `loadGoalPhases`，收起保留缓存 | E2E 断言展开前无请求、展开后出现 `/goals/:id/overview` 且面板含阶段名、可收起（`overview.spec.ts:251-262`） | 通过 |
| 刷新总览 | `refreshAll` 清缓存 + 重载首屏 + 重载展开目标 | 单测覆盖 `refreshAll`（`useOverviewData.spec.ts:432-453`）；E2E 未点击刷新按钮 | 逻辑通过；E2E 可补充 |
| 区域重试 | 摘要卡/待确认记录/今日安排/目标组/阶段面板各自重试 | E2E 模拟 `/execution-records?` 500，验证 `—`、错误块、其他区域可用，`unroute` 后点击区域「重试」恢复（`overview.spec.ts:265-310`）；单测覆盖重试请求范围 | 通过 |

---

## 6. 测试证据

### 6.1 单元测试真实性核查

- `overviewModel.spec.ts`（7 例）真实调用纯函数并断言：
  - 活跃目标使用 `pagination.total`、partial 标记；
  - 进行中/待验收阶段只统计已加载目标真实 `currentPhase`；
  - 任一组失败/加载中时阶段、记录、阻塞返回 `null` 而非 0；
  - 今日阻塞排除 PENDING 0%、NOT_EXECUTED、历史日期、100%；
  - 推荐只从可执行任务中选，理由真实，输入不可变；
  - 忽略后选下一候选、全部忽略返回 null；
  - 非进行中目标/未知目标/暂停任务/已完成任务/未开始阶段任务/移出计划任务被排除，无阶段目标可执行且不产生「所属阶段正在进行中」理由。
- `useOverviewData.spec.ts`（7 例）通过 `vi.spyOn(api, 'get')` 拦截真实 composable 逻辑，断言精确请求路径与顺序、首屏 5 请求且无 `/overview`、失败返回 null 且保留成功区域、重试只请求失败接口、推荐不可用不伪造、阶段详情按需加载/并发 4/去重/缓存/单目标失败隔离/刷新清缓存、忽略不修改业务数据且可恢复。
- 测试不是仅断言函数存在或快照，覆盖了关键业务规则与异步竞态。

### 6.2 E2E 真实性核查

- `tests/e2e/overview.spec.ts` 通过 API 真实造数（目标 → 正式计划 → 阶段/任务动作 → 排程 → 确认记录），再操作页面：
  - 主流程用例真实点击接受推荐、忽略推荐、手动选择、查看记录、进入阶段、阻塞记录链接、展开/收起阶段详情，并断言 URL 与目标页 H1/内容；不是仅检查元素存在。
  - 部分失败用例通过 `page.route` 注入 500，验证摘要 `—`、错误块文案、其他区域仍可见、`page.unroute` 后点击区域重试恢复真实记录行。
  - 移动端用例在 320×568、360×740、390×844 三视口断言 `documentElement.scrollWidth <= innerWidth + 1`、4 张摘要卡在视口内、三个主要行动入口在视口内且 `height >= 44`。
- 独立复跑 `pnpm test:e2e` 14/14 通过（含 `app.spec.ts` 对旧占位断言的更新与既有 8 个用例回归通过）。
- 覆盖缺口（非阻断）：
  - 未单独断言桌面宽度横向溢出（默认 1440×1000 视口下主流程与 `app.spec.ts` 总览入口用例通过，未发现异常）；
  - 未点击验证「恢复已忽略」、刷新按钮、目标分组失败/阶段详情失败（单测已覆盖逻辑）；
  - 移动端只断言 3 个主要行动入口高度，未断言次要按钮/文字链接触摸区（见 §7）。

### 6.3 Node 版本与测试环境

- 核查使用 Node v24.11.0，符合 README「本仓库在 Node.js 24.11 上验证」；默认 Node v22.23.4 未用于本次 server/E2E 运行。
- E2E 造数使用 `todayInHongKong()`，Playwright 浏览器时区为 `Asia/Hong_Kong`；服务器业务时区默认取系统时区。当前环境两者同日（UTC+8），测试通过；在非该时区且临近跨日边界的机器上存在日期偏差风险（既有测试基础设施问题，非 Phase 2 引入）。

### 6.4 报告与仓库一致性核查

| 核查点 | 结果 |
| --- | --- |
| 修改文件与实施报告 §13.2 是否一致 | 基本一致：2 个修改（`OverviewView.vue`、`tests/e2e/app.spec.ts`）+ 10 个新增代码/测试文件（5 组件 + 2 模块 + 2 单测 + 1 E2E），报告另列本报告外的实施报告本身（docs 被忽略）。无遗漏或多余源码文件。 |
| 未提交/未跟踪文件 | `git status` 显示 2 个 `M` 与 10 个未跟踪源码/测试文件；Phase 2 变更全部尚未提交到 Git。`docs/` 按 `.gitignore:37` 被忽略，实施报告与验收报告不会入库。 |
| 实施日期填写 | **错误**：实施报告第 9 行写「实施日期：2026-06（以仓库当前工作区为准）」。实际基线提交时间为 `2026-12-22 15:16:36 +0800`，本次核查日期为 2026-12-22，应为 2026-12-22。属文档勘误，非代码缺陷。 |
| 次要按钮高度描述 | **不准确**：实施报告称次要操作 `.btn-sm` 约 36px 低于移动端 44px；实际 `main.css` 在 `@media (max-width: 720px)` 中 `.btn { min-height: 44px }`（`main.css:1043-1045`）位于 `.btn-sm { min-height: 36px }`（`main.css:471-476`）之后且同特异性，移动端 `.btn-sm` 实际为 44px；但 `OverviewSummaryCards.vue:167-171` 的 scoped `.summary-retry { min-height: 32px }` 特异性更高，移动端仍为 32px。文字链接（查看记录/全部记录/进入阶段等）为小尺寸内联链接。 |
| 报告 PASS WITH CONDITIONS 结论 | 本次核查未直接采信；独立验证后认为代码主体符合规范，但需附带本报告 §7 的条件项。 |

---

## 7. 发现的问题

### 7.1 阻断性问题

**无。** 未发现会导致 A-01/A-03 口径错误、业务数据被修改、首屏额外请求/错误请求 overview API、并发超限、竞态覆盖、失败显示为 0、白屏或既有功能回归的阻断性缺陷。

### 7.2 非阻断性问题

| 编号 | 类别 | 问题 | 影响/建议 |
| --- | --- | --- | --- |
| N-01 | 文档错误 | 实施报告「实施日期：2026-06」错误，实际为 2026-12-22 | 需修订实施报告日期；不影响代码与测试。 |
| N-02 | 文档不准确 | 实施报告对移动端次要按钮高度的描述与 `main.css` 实际层叠结果不符（`.btn-sm` 在 ≤720px 被 `.btn` 覆盖为 44px；`.summary-retry` 为 32px） | 修订报告描述；可考虑将 `.summary-retry` 移动端最小高度提升到 44px（当前未修改）。 |
| N-03 | 功能差距（A-02） | 手动选择仅实现「进入 `/tasks`」，未实现「选择任务并作为当前下一步行动」；Overview 无选择态/当前下一步行动回显/持久化 | 与 A-02 完整产品意图存在差距；本阶段符合规范最低要求（进入现有任务列表、不改优先级），需产品负责人确认后续阶段方案，禁止擅自加字段/API。 |
| N-04 | 可执行性边界 | 推荐候选未校验任务前置依赖（首屏数据无依赖完成信息）；极端场景（计划提交后新增依赖）可能推荐后端会拒绝执行的任务 | 点击仅进入任务详情，由后端校验拒绝，不自动写入；建议后续由后端在 schedule/record 条目暴露依赖就绪信息或提供可执行候选聚合接口。 |
| N-05 | A-01 边界 | 阻塞统计来自 `/schedule` items，服务端 `listSchedule` 排除已软删除/移出计划任务及已删除记录；这类历史记录若仍属「今日 0% CONFIRMED」不会被计入 | 需产品确认是否接受此边界；若必须全量统计，需后续调整数据源/接口（本阶段不得改后端）。 |
| N-06 | UX 小缺口 | 部分忽略推荐（仍有下一候选）时不显示恢复入口，只有全部候选被忽略时才可恢复 | 建议在存在 `ignoredCount > 0` 时也提供恢复入口；非阻断。 |
| N-07 | 响应式细节 | `OverviewSummaryCards.vue` 的 `.summary-retry` 移动端 32px；行内文字链接（查看记录/进入阶段等）点击区较小 | 主要行动入口已满足 ≥44px；建议后续统一处理次要按钮与文字链接触摸区，不修改全局设计系统。 |
| N-08 | 测试覆盖 | E2E 未单独断言桌面横向溢出、未点击恢复已忽略、未覆盖刷新按钮与目标组/阶段详情失败重试；`useOverviewData.spec.ts` 的“首屏不加载阶段详情”仅通过“无 overview 请求”间接覆盖 | 建议后续补充 E2E 用例；现有单测与 E2E 已覆盖规范要求的 12 项核心场景。 |
| N-09 | 仓库状态 | 所有 Phase 2 代码/测试变更仍在工作区未提交；`docs/` 被 `.gitignore` 忽略 | 建议验收通过后由实施方提交源码变更；如需将实施/验收报告入库，需单独处理忽略规则。 |
| N-10 | 推荐质量建议 | 今日 schedule 中已 `CONFIRMED` 的记录也会进入候选（包括已确认 100% 但任务仍为 IN_PROGRESS 的情况），可能被推荐为下一步 | 任务仍可执行（下一步是完成任务），不构成错误；建议后续排除或降权已取得 100% 成果的条目。 |

### 7.3 已知且允许的 MVP 限制

1. 目标分组仅加载第一页 `pageSize=200`；超过时以「已加载 N / 共 T 个」和范围提示明确标注，不做自动翻页加载更多。
2. 推荐候选仅来自今日 Schedule 与前 5 条待确认记录，不额外扩展数据源。
3. 忽略推荐仅在页面会话内生效，刷新后重置（规范允许无持久化机制时如此）。
4. 进行中阶段/待验收阶段统计仅限当前已加载目标范围，界面已明确标注，不冒充全局统计。
5. 阶段详情展开仅展示 `phases[]` 的阶段顺序与真实状态，不展示 `GoalOverview` 的进度/验收/反馈等额外字段。

### 7.4 后续优化建议

- 为「手动选择」设计明确的产品方案（仅跳任务列表 vs 选定并回显为当前下一步行动；若需持久化，需评估会话级或后端方案）。
- 后端补充阶段/目标聚合统计接口与任务依赖就绪信息，减少前端局部统计与依赖边界。
- 补充 E2E：桌面 1440 宽度横向溢出断言、恢复已忽略点击、刷新按钮、目标分组失败与阶段详情失败重试。
- 统一设计系统文档与 `main.css` 的按钮尺寸/token 规范，处理 `summary-retry` 与文字链接触摸区。
- 清理/提交工作区变更，明确 `docs/` 忽略策略与验收报告归档方式。

---

## 8. 是否需要修复

- **阻断性修复：不需要。** 本阶段可进入有条件通过状态，无需回退或重写。
- **验收前建议修正（文档，非代码，不影响运行）：**
  1. 将实施报告中的实施日期更正为 2026-12-22；
  2. 更正实施报告中关于移动端次要按钮高度的描述（`.btn-sm` 在 ≤720px 实际为 44px；`.summary-retry` 为 32px）；
  3. 在实施报告「未完成事项」中补充手动选择仅到任务列表、推荐依赖校验缺口、阻塞统计的 schedule 数据源边界三项说明。
- **需产品负责人确认/后续阶段处理（不阻断本阶段验收）：**
  1. 手动选择是否需要实现「选定任务并作为当前下一步行动」（对应 N-03）；
  2. 推荐依赖校验是否通过后续后端字段/接口补齐（N-04）；
  3. 阻塞统计是否接受排除已删除/移出计划任务的边界（N-05）；
  4. 忽略推荐部分场景恢复入口与移动端次要按钮/文字链接触摸区是否纳入后续优化（N-06、N-07）。
- **本次核查未修改任何代码、样式、配置、测试或业务逻辑。**

---

## 9. 最终验收结论

**PASS WITH CONDITIONS**

- **通过依据**：A-01 阻塞筛选严格满足「今日 + result===0 + CONFIRMED」，排除 PENDING/NOT_EXECUTED/历史/其他结果，失败显示不可用；A-02 推荐候选、排序、理由均基于真实字段，接受推荐仅跳转任务详情且无业务写入，忽略仅会话内且可恢复，数据不足显示不可用；A-03 待确认记录按今日 PENDING 且使用服务端 `pagination.total`，待验收阶段依据真实 `currentPhase` 状态，两类事项独立展示与独立重试，未将局部统计描述为全局；首屏固定 5 请求、无隐藏 N+1、首屏不请求单目标 overview、阶段详情并发 ≤4、去重/缓存/刷新清理/独立重试/竞态保护均通过源码与测试验证；320/360/390 移动端无横向溢出且主要行动入口 ≥44px；独立复跑 typecheck、lint、web 单测 33/33、server 测试 75/75、build、E2E 14/14 全部通过。
- **条件项（非阻断，详见 §7–§8）**：
  1. 手动选择仅实现进入 `/tasks`，未实现选择任务并作为当前下一步行动，需产品确认完整 A-02 意图的后续方案；
  2. 推荐候选缺少任务依赖校验（首屏数据未暴露依赖），极端场景可能推荐后端拒绝执行的任务；
  3. A-01 阻塞统计基于 `/schedule` items，排除已删除/移出计划任务，属需产品确认的数据源边界；
  4. 实施报告日期错误（2026-06 → 2026-12-22）及移动端次要按钮高度描述不准确，需修订报告；
  5. 忽略推荐部分场景恢复入口缺失、`.summary-retry` 移动端 32px、文字链接触摸区偏小，列为后续优化；
  6. E2E 缺少桌面溢出、恢复已忽略、刷新与分组/阶段失败重试等补充用例；
  7. Phase 2 代码变更尚未提交 Git，`docs/` 报告被忽略，验收后需处理提交与归档。
- **未发现阻断性问题**；以上条件项不改变本阶段核心功能与口径的通过结论。

---

**核查结束。** 本次仅进行只读审查并生成本报告，未修改任何代码，未进入 Phase 3。等待产品负责人确认。
