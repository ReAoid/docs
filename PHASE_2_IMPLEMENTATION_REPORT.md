# Phase 2 实施报告：Overview 总览页面

- 实施规范：UI-PHASE-02 v1.0（Phase 2：Overview 总览页面）
- 实施范围：仅 Overview 总览页面及其专属模块、测试、相关 E2E 断言调整
- 实施基线：`9579bea feat(web): 完成 Phase 1 基础布局与导航重构`
- 实施日期：2026-12-22
- 文档修订：2026-12-22（依据正式验收核查报告修正日期与样式说明，并补充 A-01/A-02 已知限制；未修改任何代码、测试或配置）
- 结论摘要：**PASS WITH CONDITIONS**（无阻塞缺陷；条件项均为非阻塞的后续建议或已获规范允许的取舍，详见 §13.6、§13.7）

---

## 0. 实施前审查结论（Step 1）

实施前对仓库进行了只读审查，确认以下事实，未发现与规范的阻塞性冲突：

| 审查项 | 结论 |
| --- | --- |
| Git 基线 | 工作区干净，HEAD 为 Phase 1 提交 `9579bea`，无未提交改动。 |
| Phase 1 材料 | `PHASE_1_IMPLEMENTATION_REPORT.md` / `PHASE_1_ACCEPTANCE_REPORT.md` 均记录 Phase 1 为 PASS，遗留两项非阻塞条件（`/overview` 导航激活未精确匹配、侧边栏折叠按钮 34×34）。本阶段未改动导航与布局，留待后续授权处理。 |
| 现有 Overview | `apps/web/src/modules/overview/OverviewView.vue` 为 Phase 1 占位页（仅展示「总览数据尚未接入」占位文案），路由 `/overview` 已存在，根路径重定向至 `/overview`。 |
| 目标列表 API | `GET /api/v1/goals?status=ACTIVE\|PENDING_ACCEPTANCE\|ON_HOLD&page=1&pageSize=200` 存在；服务端按 status 过滤、按 updatedAt 倒序，返回 `data: GoalListItem[]` 与 `meta.pagination.total`；`GoalListItem.currentPhase` 由服务端按真实阶段状态计算（ACTIVE 优先 → PENDING_ACCEPTANCE → 首个非 ACCEPTED → null）。 |
| 待确认记录 API | `GET /api/v1/execution-records?status=PENDING&recordDate=YYYY-MM-DD&page=1&pageSize=5&sortBy=recordDate&sortOrder=desc` 存在；`recordDate` 由服务端按 `coalesce(actualDate, plannedDate)` 过滤；返回 `ExecutionRecordItem[]` 与 `meta.pagination.total`。 |
| 今日执行 API | `GET /api/v1/schedule?date=YYYY-MM-DD` 返回 `ScheduleResponse`（`items`、`counts`、`pendingRecordIds`、`focusRecordId` 等）。核实源码发现服务端 `counts.blockedZero` 仅按 `result === 0` 计数，**未约束 status 与日期**，不能直接作为「今日阻塞事项」口径；前端必须自行按 `status === 'CONFIRMED' && result === 0 && recordDate === today` 过滤。 |
| 目标阶段详情 API | `GET /api/v1/goals/:goalId/overview` 返回 `GoalOverview`（含 `phases[]` 及 `progress`、`latestAcceptance`），仅用于展开目标时的按需阶段详情，符合规范「禁止作为首屏来源」的要求。 |
| 类型与枚举 | 状态枚举位于 `@actionos/shared`：`GOAL_STATUSES`、`PHASE_STATUSES`、`TASK_STATUSES`、`PRIORITIES`、`RECORD_STATUSES`、`EXECUTION_RESULT`；前端未新增或硬编码未定义状态。 |
| 可执行性依据 | 服务端 `task-service.ts assertExecutionEligible` / `execution-service.ts assertSchedulable` 的真实约束：任务未删除、未移出计划、状态非 CANCELLED；目标必须 ACTIVE；有阶段时阶段必须 ACTIVE；任务动作 START 要求 TODO、COMPLETE 要求 IN_PROGRESS。前端推荐候选严格对齐这些真实约束，未虚构 `executionMode` / `phaseDependencies` 等不存在的字段。 |
| 测试基线 | 既有单元测试与 E2E 基线通过；`tests/e2e/app.spec.ts` 中有一条断言旧的 Overview 占位文案「总览数据尚未接入」，实施后需同步更新。 |
| 设计系统 | `apps/web/src/assets/main.css` 为运行时权威；`design-system/actionos/MASTER.md` 在 `.btn-primary`、`.card` 背景等处与 main.css 存在差异，按规范 B-04 以 main.css 为准，未修改全局样式。 |

**审查结论**：规范要求的全部能力均可由现有后端 API 与字段实现，无需修改数据库、后端 API 或业务模型，无阻塞性冲突。

---

## 1. 实施方案（Step 2）

### 1.1 组件结构

```
apps/web/src/modules/overview/
├─ OverviewView.vue                 # 页面编排：头部、刷新、汇总卡片、下一步行动、今日执行、待处理、目标概览
├─ overviewModel.ts                 # 纯函数：统计口径、阻塞过滤、推荐候选与评分/理由、摘要卡模型
├─ useOverviewData.ts               # 数据编排：首屏加载、按需阶段详情队列（并发 4/去重/缓存/重试）、会话内忽略
└─ components/
   ├─ OverviewSummaryCards.vue      # 4 张核心统计卡片（名称/数值/解释/跳转/不可用态/重试）
   ├─ OverviewNextAction.vue        # 下一步行动（推荐/理由/接受/忽略/手动选择/不可用/空状态）
   ├─ OverviewTodayDigest.vue       # 今日执行摘要（复用 /schedule 数据 + 今日阻塞列表）
   ├─ OverviewAttentionList.vue     # 待处理事项：待确认执行记录 + 待验收阶段两个独立卡片
   └─ OverviewGoalList.vue          # 目标概览：进行中/待验收/已暂停三组 + 按需展开阶段详情
```

### 1.2 数据加载流程

- **首屏固定 5 个请求**（无 N+1）：`goals?status=ACTIVE`、`goals?status=PENDING_ACCEPTANCE`、`goals?status=ON_HOLD`（各 `page=1&pageSize=200`）、`execution-records?status=PENDING&recordDate=today&page=1&pageSize=5&sortBy=recordDate&sortOrder=desc`、`schedule?date=today`。
- **首屏不请求** `GET /goals/:id/overview`；仅在用户展开某个目标卡片时入队加载该目标的阶段详情。
- **阶段详情队列**：并发上限 4、同一目标去重（共享同一 Promise）、成功结果缓存、单目标失败只写入该目标状态、支持单目标独立重试、刷新总览时作废缓存与在途请求。
- **日期变化**：监听 app store 的 `today`，变化时仅重新加载待确认记录与今日 schedule。

### 1.3 统计与推荐规则

- 活跃目标：服务端 `pagination.total`（`status=ACTIVE`），不用当前页数量。
- 进行中阶段 / 待验收阶段：在已加载目标中按 `currentPhase.status === 'ACTIVE'` / `'PENDING_ACCEPTANCE'` 计数；界面明确标注「仅统计当前已加载目标范围内」；任一目标分组加载中或失败时返回 `null` 并显示 `—`，不显示 0。
- 待确认执行记录：`execution-records?status=PENDING&recordDate=today` 的服务端 `pagination.total`；列表仅展示首屏前 5 条，提供完整记录入口。
- 今日阻塞：仅 `schedule.items` 中 `status === 'CONFIRMED' && result === 0 && recordDate === today` 的记录。
- 下一步行动：候选仅来自今日 schedule 的条目与今日待确认记录，且任务必须处于可执行上下文（未删除、未移出计划、任务状态 TODO/IN_PROGRESS、目标 ACTIVE、有阶段时阶段 ACTIVE）；按可解释评分排序，理由全部来自真实字段；不写回任何业务数据；忽略仅在页面会话内生效。
- 异常与重试：各区域独立状态；失败显示 `—` / 明确不可用文案 + 顶部「部分数据不可用」提示；区域重试只重发失败请求。

### 1.4 测试计划

- 单元测试：统计映射（活跃目标用 total、阶段口径、待确认记录、今日阻塞、PENDING/NOT_EXECUTED/历史不计入、失败返回 null）、阶段加载（首屏不加载、并发 ≤4、去重、缓存、单目标失败隔离、重试只请求失败目标、刷新清缓存）、推荐（真实字段、忽略、不修改业务数据）。
- E2E：真实数据主流程、部分 API 失败与区域重试、320/360/390 移动端响应式与关键入口可点击。
- 门禁：typecheck、lint、前端单元测试、server 测试、build、E2E（使用 README 验证的 Node 24.11.0）。

---

## 13.1 实施总结

### 完成内容

1. 重写 `OverviewView.vue`，将 Phase 1 占位页替换为真实数据的 Overview 总览页。
2. 新增 Overview 专属纯函数模型 `overviewModel.ts`，集中实现统计口径、今日阻塞过滤、待验收阶段提取、下一步行动候选与可解释排序、忽略过滤。
3. 新增 `useOverviewData.ts` composable，实现首屏 5 请求并行加载、阶段详情按需队列（并发 4/去重/缓存/重试/刷新作废）、请求序号防竞态、页面会话内忽略推荐。
4. 新增 5 个 Overview 专属组件，按规范 §6 组织页面区域。
5. 新增 `overviewModel.spec.ts`（7 用例）、`useOverviewData.spec.ts`（7 用例）、`tests/e2e/overview.spec.ts`（3 用例）；更新 `tests/e2e/app.spec.ts` 中旧占位文案断言为真实总览页断言。
6. 未修改任何后端、数据库、共享包、全局样式、路由或其他页面（Goals/Tasks/Records/Today 等均未改动）。

### 页面结构

| 区域 | 组件 | 说明 |
| --- | --- | --- |
| 页面头部 | `PageHeader`（位于 `OverviewView.vue`） | 标题「总览」，副标题「了解当前进展，明确下一步行动。」，右侧「刷新总览」按钮。 |
| 全局部分失败提示 | `OverviewView.vue` | 任一区域失败时显示 `alert-warning`：「部分数据不可用。已成功加载的区域仍可正常查看；请在对应区域重试失败的数据，缺失数据不会显示为 0。」 |
| 核心统计区域 | `OverviewSummaryCards.vue` | 4 张卡片：活跃目标、进行中阶段、待确认执行记录、待验收阶段；每张含名称、数值、解释、跳转链接；加载中显示 `…`，不可用显示 `—` 及「数据不可用，未以 0 代替。」并带重试。 |
| 下一步行动区域 | `OverviewNextAction.vue` | 位于统计区之后、两列面板之前，深色高对比卡片突出优先级；展示推荐任务、所属目标/阶段、状态与优先级、计划时间、推荐理由；提供「接受推荐并进入任务」（进入任务详情，不修改业务数据）、「忽略推荐」、「手动选择任务」（仅进入 `/tasks`，未包含 Overview 内手动选择/回显，详见 §13.6）；不可用时说明缺失信息并提供「重新读取」；空状态区分「暂时没有可靠的可执行任务」与「已忽略当前推荐」（可恢复）。 |
| 今日执行区域 | `OverviewTodayDigest.vue` | 复用 `/schedule` 数据：日期与时区、今日安排/待确认/已确认/已确认阻塞 4 个指标、未执行/取得成果计数、最多 5 条安排摘要（任务/目标/阶段/时间/状态/查看记录入口）、今日阻塞明细（仅今日 + 0% + CONFIRMED）及口径说明。 |
| 待处理事项区域 | `OverviewAttentionList.vue` | 两个独立卡片分开展示：待确认执行记录（首屏最多 5 条 + 「全部记录」入口，计数用服务端 total，范围今日）与待验收阶段（依据真实 Phase `PENDING_ACCEPTANCE`，含目标/阶段入口）；各自独立错误态与重试。 |
| 目标概览区域 | `OverviewGoalList.vue` | 三组：进行中目标、待验收目标、已暂停目标；组头显示「已加载 N / 共 T 个」或「数据不可用」；目标卡片展示状态、优先级、阶段验收进度、当前阶段、截止日期、打开目标；有阶段的目标可展开阶段详情，展开时按需请求 `/goals/:id/overview`，按 `sequence` 展示正式阶段顺序（不表示显式依赖关系），支持单目标重试与收起。 |

### 核心交互

- **刷新总览**：清空阶段详情缓存与在途请求，重新加载 5 个首屏接口，并重新加载当前仍处于展开状态的目标阶段详情。
- **接受推荐**：跳转 `/tasks/:taskId`（现有任务详情/执行入口），不自动修改正式计划、任务状态或目标优先级。
- **忽略推荐**：仅在页面会话内将任务加入忽略集合，界面切换到下一候选或「已忽略当前推荐」空状态，可恢复；刷新页面后重置（规范允许无持久化机制时的会话内忽略）。
- **手动选择**：当前仅提供进入 `/tasks` 的入口，不自动改优先级；尚未实现 Overview 内的手动任务选择、用户选择结果回显、用户指定任务覆盖系统推荐及独立的“当前手动指定下一步行动”状态，详见 §13.6。
- **待确认记录入口**：行内「查看记录」→ `/records/:id`；卡片「全部记录」→ `/records`。
- **待验收阶段入口**：行内「进入阶段」→ `/goals/:goalId/phases/:phaseId`；卡片跳转目标列表。
- **今日阻塞**：展示阻塞记录任务、blocker 或缺省说明、0% 徽标，可点击进入记录详情。
- **目标阶段详情**：点击「展开阶段详情」触发按需加载，`aria-expanded` / `aria-controls` 关联面板；失败可「重试该目标」；收起后再次展开命中缓存。

### 数据来源

- 首屏：`GET /api/v1/goals`（三状态）、`GET /api/v1/execution-records`、`GET /api/v1/schedule`。
- 按需：`GET /api/v1/goals/:goalId/overview`（仅展开目标阶段详情时）。
- 业务日期与时区来自 app store（`app.today`、`app.timeZone`），与既有页面一致。

---

## 13.2 修改文件清单

### 新增（11 个）

| 文件 | 说明 |
| --- | --- |
| `apps/web/src/modules/overview/overviewModel.ts` | Overview 纯函数模型：统计口径、阻塞过滤、待验收阶段提取、推荐候选/评分/理由/忽略过滤、摘要卡类型。 |
| `apps/web/src/modules/overview/useOverviewData.ts` | Overview 数据 composable：首屏加载、请求序号防竞态、阶段详情队列（并发 4/去重/缓存/重试/刷新作废）、会话内忽略推荐。 |
| `apps/web/src/modules/overview/components/OverviewSummaryCards.vue` | 核心统计 4 卡片组件（含不可用态、重试、跳转）。 |
| `apps/web/src/modules/overview/components/OverviewNextAction.vue` | 下一步行动推荐组件（推荐、理由、接受/忽略/手动选择、不可用、空状态）。 |
| `apps/web/src/modules/overview/components/OverviewTodayDigest.vue` | 今日执行摘要与今日阻塞组件。 |
| `apps/web/src/modules/overview/components/OverviewAttentionList.vue` | 待确认执行记录与待验收阶段两个独立卡片组件。 |
| `apps/web/src/modules/overview/components/OverviewGoalList.vue` | 目标概览三组列表与按需展开阶段详情组件。 |
| `apps/web/src/modules/overview/overviewModel.spec.ts` | 模型单元测试（7 用例）。 |
| `apps/web/src/modules/overview/useOverviewData.spec.ts` | 数据 composable 单元测试（7 用例）。 |
| `tests/e2e/overview.spec.ts` | Overview E2E（3 用例：真实数据主流程、部分数据不可用与重试、移动端响应式）。 |
| `docs/frontend/PHASE_2_IMPLEMENTATION_REPORT.md` | 本实施报告（`docs/` 按 `.gitignore:37` 被忽略，与 Phase 1 报告存放方式一致）。 |

### 修改（2 个）

| 文件 | 说明 |
| --- | --- |
| `apps/web/src/modules/overview/OverviewView.vue` | 将 Phase 1 占位页重写为真实 Overview 页面编排（头部、刷新、部分失败提示、各区域组合、展开状态管理、日期变化重载）。 |
| `tests/e2e/app.spec.ts` | 将「总览入口与旧路由兼容」中旧占位文案断言「总览数据尚未接入」更新为真实总览页断言（副标题、下一步行动标题、今日执行区域可见），其余断言保持不变。 |

### 删除（0 个）

无删除文件。

### 明确未修改

- 后端：`apps/server/**`、`packages/**` 均未改动（无数据库、API、业务模型、状态机、验收规则、Working Plan 流程改动）。
- 前端其他页面与共享能力：`TodayView`、`GoalsView`、`TasksView`、`RecordsView`、路由、`AppLayout`、`stores/app.ts`、`shared/**`、`assets/main.css` 均未改动。
- 未新增模拟数据、未新增未定义状态、未提前实现 Phase 3+。

---

## 13.3 数据与 API

### 13.3.1 实际调用的 API 与请求参数

| 用途 | 方法与路径 | 请求参数 | 使用字段 | 失败处理 |
| --- | --- | --- | --- | --- |
| 活跃目标列表 | `GET /api/v1/goals` | `status=ACTIVE&page=1&pageSize=200` | `data[]`（GoalListItem：`id/title/status/priority/dueDate/currentPhase/phaseProgress/taskProgress/...`）、`meta.pagination.total` | 该组 `error` 记录错误消息、`total=null`、`items` 保留空；摘要卡与相关统计显示 `—`，组内显示错误块与重试；不影响其他区域。 |
| 待验收目标列表 | `GET /api/v1/goals` | `status=PENDING_ACCEPTANCE&page=1&pageSize=200` | 同上 | 同上（独立错误状态与重试）。 |
| 已暂停目标列表 | `GET /api/v1/goals` | `status=ON_HOLD&page=1&pageSize=200` | 同上 | 同上。 |
| 今日待确认执行记录 | `GET /api/v1/execution-records` | `status=PENDING&recordDate=${today}&page=1&pageSize=5&sortBy=recordDate&sortOrder=desc` | `data[]`（ExecutionRecordItem：`id/taskId/taskTitle/goalId/goalTitle/phaseId/phaseName/recordDate/status/result/blocker/...`）、`meta.pagination.total` | 清空列表、`pendingRecordsTotal=null`、记录错误；卡片计数显示 `—` 与错误块；区域重试只重发该请求。 |
| 今日执行安排 | `GET /api/v1/schedule` | `date=${today}`（`encodeURIComponent`） | `ScheduleResponse.date/timeZone/items[]/counts{total,pending,confirmed,blockedZero,notExecuted,achieved}`；`items[]` 的 `recordId/taskId/taskTitle/goalId/goalTitle/phaseId/phaseName/phaseStatus/taskStatus/taskPriority/plannedDate/plannedTime/taskPlannedDate/taskPlannedTime/taskRemovedFromPlanAt/taskDeletedAt/goalStatus/status/result/blocker/recordDate` | `schedule=null`、记录错误；今日执行区域错误块与重试；今日阻塞与阻塞统计显示 `—`；推荐不可用。 |
| 目标阶段详情（按需） | `GET /api/v1/goals/${encodeURIComponent(goalId)}/overview` | 无额外参数（路径参数 `goalId`） | `GoalOverview.phases[]`（`id/name/sequence/status/...`）用于阶段列表展示；`generatedAt/schemaVersion` 等不使用 | 仅写入该目标 `phaseStates[goalId].error`，面板内显示错误与「重试该目标」；其他目标、其他区域不受影响；不写入缓存。 |

- 首屏**不调用** `GET /api/v1/goals/:id/overview`；单测与 E2E 均断言展开前该接口请求数为 0。
- 复用 `apps/web/src/shared/api/client.ts` 的 `api.get` / `errorMessage` / `ApiResult`，未重复实现 API 客户端。
- 所有跳转复用 `apps/web/src/shared/utils/routes.ts`（`routes.goalDetail/phaseDetail/taskDetail/tasks/records/recordDetail/goals`），未硬编码路由字符串（测试断言除外）。

### 13.3.2 字段映射与统计口径

| 统计项 | 口径 | 实现位置 | 失败/加载中行为 |
| --- | --- | --- | --- |
| 活跃目标 | `goalGroups.ACTIVE.total`（服务端 `pagination.total`，非当前页条数）；加载中或失败或 `total===null` 时为 `null` | `deriveOverviewSummary` | `null` → 卡片显示 `…`（加载中）或 `—`（失败/不可用），附「数据不可用，未以 0 代替。」 |
| 进行中阶段 | 三组目标均加载成功且无错误时，已加载目标中 `currentPhase?.status === 'ACTIVE'` 的条数；否则 `null` | `deriveOverviewSummary` | `null`；界面固定说明「仅统计当前已加载目标范围内的进行中阶段（已加载 x / 共 y 个关注目标）」，未完整时显示「仅统计当前已加载目标范围内；数据未完整时不显示数字。」 |
| 待确认执行记录 | 服务端 `pagination.total`（`status=PENDING&recordDate=today`）；加载中或失败为 `null` | `deriveOverviewSummary` / `loadPendingRecords` | `null` → `—`；列表仅展示前 5 条（`slice(0, 5)`）。 |
| 待验收阶段 | 三组目标均加载成功且无错误时，已加载目标中 `currentPhase?.status === 'PENDING_ACCEPTANCE'` 的条数；否则 `null` | `deriveOverviewSummary` / `getPendingAcceptancePhaseEntries` | `null` → `—`；卡片副标题说明依据真实 Phase 状态且仅统计已加载目标范围。 |
| 今日阻塞 | `schedule.items` 中 `status === 'CONFIRMED' && result === 0 && recordDate === today` 的记录集合；schedule 加载中/失败/缺失时为 `null` | `getTodayBlockedRecords` | `null` → `—`；不采用服务端 `counts.blockedZero`（其未约束状态与日期）。 |
| 今日已确认阻塞明细 | 上述过滤结果列表 | `OverviewTodayDigest.vue` | 空时显示「今天没有已确认的 0% 阻塞记录。」并标注口径「今日 + 0% + CONFIRMED」。 |
| 今日安排/待确认/已确认/未执行/取得成果 | 直接使用 `schedule.counts` 对应字段（`total/pending/confirmed/notExecuted/achieved`），为服务端同一日期口径 | `OverviewTodayDigest.vue` | schedule 不可用时整个区域错误，不显示 0。 |
| 目标组范围 | 每组展示「已加载 N / 共 T 个」（T 为 `pagination.total`）；`goalScopePartial` 用于提示范围不完整 | `deriveOverviewSummary` / `OverviewGoalList.vue` | 失败显示「数据不可用」；加载中且空显示「正在加载」。 |

### 13.3.3 下一步行动推荐规则

- **候选来源**（仅首屏已加载数据，不额外发请求）：
  1. `schedule.items`（今日安排条目）；
  2. `pendingRecords`（仅 `status === 'PENDING'` 的今日待确认记录，首屏前 5 条）。
- **可执行性过滤**（与后端执行资格对齐）：目标必须存在于已加载目标中且 `goal.status === 'ACTIVE'`；任务 `taskDeletedAt` 与 `taskRemovedFromPlanAt` 均为空；任务状态为 `TODO` 或 `IN_PROGRESS`；若 `phaseId` 存在，则 `phaseStatus === 'ACTIVE'`。无阶段目标（`phaseId` 为 null）可参与推荐。
- **去重**：同一任务同时出现在 schedule 与待确认记录中时合并为一个候选，`source` 标记为 `BOTH`。
- **评分（`scoreDraft`，纯排序用）**：目标优先级 HIGH 30 / MEDIUM 20 / LOW 10；任务优先级同规则；任务 IN_PROGRESS +12，否则 +4；阶段 ACTIVE +8；今日待确认安排 +25（否则今日已安排 +12）；存在待确认记录 +6；任务计划日期已过 +14 / 今天 +8；目标截止已过 +15 / 7 天内 +8。
- **排序**：`score` 降序 → `taskPlannedTime` 升序（空值视为 `'99:99'`）→ `taskTitle` 按 `zh-CN` 排序。
- **推荐理由（`buildReasons`，全部来自真实字段）**：「今天有等待确认的执行安排」/「今天已有执行安排」、「所属目标优先级较高」、「任务优先级较高」、「任务正在进行中」、「所属阶段正在进行中」、「存在待确认的执行记录」、「任务计划日期已过（M月D日）」/「任务计划日期是今天」、「所属目标已超过截止日期」/「所属目标今天截止」/「所属目标截止日期较近（M月D日）」；界面最多展示 4 条。
- **忽略**：`pickNextAction(candidates, ignoredTaskIds)` 返回首个未被忽略的候选；`ignoredTaskIds` 为页面内 `ref<Set<string>>`，不写入任何存储或后端。
- **不可用判定**：目标数据加载中或今日安排加载中 → `loading`；任一目标组失败 → `unavailable`（「目标数据加载失败，无法确认可执行任务的目标与阶段状态。」）；今日安排失败/缺失 → `unavailable`（「今日安排加载失败，无法确认今天的可执行任务。」）；无候选且无忽略 → 空状态「暂时没有可靠的可执行任务」；全部候选被忽略 → 「已忽略当前推荐」并可恢复。不使用随机任务替代。

### 13.3.4 缓存、并发与失败重试

- **阶段详情缓存**：`phaseCache: Map<goalId, GoalOverview>` 仅缓存成功结果；命中时直接返回并同步 `phaseStates[goalId]`，不重复请求。
- **去重**：`phaseInFlight: Map<goalId, Promise>`，同一目标在途时复用同一 Promise。
- **并发控制**：`phaseQueue` 队列 + `activePhaseLoads` 计数，`MAX_CONCURRENT_PHASE_LOADS = 4`；完成或失败后 `finally` 递减并继续 `pumpPhaseQueue()`。
- **失败隔离**：`loadGoalPhases` 的 `.catch` 只写入对应目标 `phaseStates[goalId].error`，`resolve(null)`；不影响其他目标与其他区域。
- **独立重试**：`retryGoalPhases(goalId)` = `loadGoalPhases(goalId, { force: true })`，只重发该目标请求；`retryFailedGoalGroups()` 只重试存在 `error` 的目标分组；`loadPendingRecords()` / `loadSchedule()` 各自独立重试。
- **刷新作废**：`clearPhaseCache()` 递增 `phaseGeneration`、清空缓存/在途表/`phaseStates`/队列（队列中未执行任务 `resolve(null)`），旧请求返回后因 generation 不匹配被丢弃；`refreshAll()` 先清缓存再 `loadInitial()`，`OverviewView.refresh()` 随后重新加载仍展开的目标。
- **竞态保护**：目标分组、待确认记录、schedule 各自维护请求序号（`goalRequestSequences`、`pendingRecordsSequence`、`scheduleSequence`），仅最新序号的结果写入状态。
- **日期变化**：`watch(today)` 调用 `reloadForDateChange()`，只重载待确认记录与 schedule。

### 13.3.5 界面状态区分

- 每个区域独立维护：初始加载（`…` / LoadingBlock）、成功、空数据（明确空文案，如「当前没有进行中的目标。」）、失败（`—` / ErrorBlock + 重试）、局部不可用（顶部「部分数据不可用」提示 + 对应卡片说明）。
- 空状态文案区分「确实没有数据」（如「当前没有待确认的执行记录。」）与「尚未加载 / 加载失败」（错误块与「数据不可用」），不把失败展示为空数组成功态或 0。
- 所有主要操作按钮在 E2E 中断言位于视口内且高度 ≥44px（接受推荐、忽略推荐、手动选择）。

---

## 13.4 产品规则落实

### A-01 阻塞事项

- 实现：`getTodayBlockedRecords(schedule, today)` 仅保留 `schedule.items` 中同时满足 `status === 'CONFIRMED' && result === 0 && recordDate === today` 的记录。
- 未根据 Task 生命周期、目标/阶段状态、依赖缺失或阶段未完成推导阻塞；未虚构 `BLOCKED` 状态；`PENDING`、`NOT_EXECUTED`、历史日期、`100%/60%/30%` 结果均不计入。
- 未使用服务端 `counts.blockedZero`（该字段仅按 `result === 0` 计数，缺少状态与日期约束），避免近似统计冒充准确口径。
- **数据源边界（已知限制，不改变 A-01 业务定义）**：当前阻塞统计依赖 `/schedule` 的 `items`。现有 Schedule 查询会排除已软删除任务、已移出计划任务及已删除执行记录（`apps/server/src/repositories/execution-repository.ts:154-171`），因此部分仍符合「今日 + result === 0 + status === CONFIRMED」的执行事实可能不会进入 Overview 统计。A-01 的原始业务定义保持不变，**不得将「任务是否仍在当前计划中」增加为新的业务筛选条件**。后续应调查现有执行记录 API 是否能提供准确的数据范围，并在必要时另行设计接口调整（本阶段未修改后端）。
- 界面标注口径「今日 + 0% + CONFIRMED」，无数据时显示「今天没有已确认的 0% 阻塞记录。」；schedule 加载失败时计数为 `—` 而非 0。
- 测试覆盖：`overviewModel.spec.ts`「今日阻塞只统计今日 + 0% + CONFIRMED，排除 PENDING、未执行与历史日期」；E2E 主流程断言今日阻塞计数与 blocker 文本并跳转记录详情。

### A-02 下一步行动

- 系统推荐 + 用户自主决定：推荐区域展示唯一推荐任务、所属目标/阶段、真实状态/优先级/计划时间与推荐理由；数据不足时显示「推荐暂不可用」并说明缺失信息，无可靠可执行任务时显示空状态，不用随机任务替代。
- 只使用真实字段：`goalPriority/goalDueDate/taskPriority/taskStatus/taskPlannedDate/taskPlannedTime/phaseStatus/currentPhase` 等均来自既有 API 类型；未假设 `executionMode` / `phaseDependencies` 等不存在的字段。
- 推荐不是正式计划：推荐仅在界面展示与排序，不写回、不自动改任务状态/时间安排/目标优先级；`useOverviewData.spec.ts` 断言忽略推荐前后 `loadedGoals/pendingRecords/schedule` 序列化结果不变。
- 操作：
  - 接受推荐 → `RouterLink` 到 `routes.taskDetail(taskId)`（进入对应任务现有详情/执行入口），不修改正式计划；
  - 忽略推荐 → 加入会话内 `ignoredTaskIds`，推荐切换到下一候选或「已忽略当前推荐」，可恢复；无持久化；
  - 手动选择 → 仅通过 `routes.tasks()` 进入现有任务列表，不自动改优先级；未实现 Overview 内手动任务选择、选择结果回显、用户指定任务覆盖系统推荐或独立的“当前手动指定下一步行动”状态（详见 §13.6）。
- **任务依赖校验限制**：当前推荐模型仅使用首屏真实字段，未获得完整的任务依赖就绪信息；后端实际执行/安排时仍会校验任务依赖（`apps/server/src/services/task-service.ts:105-140`、`apps/server/src/services/execution-service.ts:116-137`）。极端情况下（如计划提交后新增依赖）可能出现系统推荐了任务但后端拒绝执行的情况。本阶段未修改后端，未伪造依赖状态，也不声称前端已完整实现依赖校验；后续需评估由后端提供依赖就绪字段或专用查询能力。
- 边界说明文案：「接受推荐只会进入任务详情，不会自动修改正式计划、任务状态或目标优先级。」

### A-03 待处理事项

- 分为「待确认执行记录」与「待验收阶段」两个独立卡片，分开展示，各自有独立计数、独立错误态、独立重试与跳转入口；未合并为单个数字。
- 待确认记录：`status=PENDING&recordDate=today`，计数使用服务端 `pagination.total`，首屏最多 5 条 + 「全部记录」入口；关注范围为当前业务日期（app store `today`）。
- 待验收阶段：完全依据已加载目标中真实 `currentPhase.status === 'PENDING_ACCEPTANCE'` 统计，未用任务完成数/比例/执行次数/百分比推导；界面标注范围「仅统计当前已加载目标范围」；提供目标与阶段入口（`/goals/:goalId/phases/:phaseId`）。
- 统计失败显示数据不可用（`—` + 错误块 + 重试），不显示 0。

---

## 13.5 测试结果

### 执行环境

- OS：Windows（Git Bash）
- pnpm：`11.21.0`
- Node：默认 PATH 为 `v22.23.4`；按 README「本仓库在 Node.js 24.11 上验证」，server 测试 / build / E2E 使用 `v24.11.0`（`/e/DevelopmentEnvironment/nodeJs/Ins/node.exe`，`export PATH="/e/DevelopmentEnvironment/nodeJs/Ins:$PATH"`）。`typecheck` 与 `lint` 在 Node 22 与 Node 24 下均通过。

### 实际执行命令与结果

| 项目 | 命令 | Node | 结果 |
| --- | --- | --- | --- |
| 类型检查 | `pnpm typecheck` | v24.11.0（另在 v22.23.4 下复跑通过） | **通过**：4 个 workspace 包均通过 |
| Lint | `pnpm lint` | v24.11.0（另在 v22.23.4 下复跑通过） | **通过**：无错误无警告输出 |
| 前端单元测试 | `pnpm --filter @actionos/web test` | v24.11.0 | **通过**：10 个测试文件，33/33 用例通过（其中新增 `overviewModel.spec.ts` 7 例、`useOverviewData.spec.ts` 7 例） |
| 全量单元测试（含 server） | `pnpm test` | v24.11.0 | **通过**：web 10 文件 33/33；server 7 文件 75/75 |
| 构建 | `pnpm build` | v24.11.0 | **通过**：server（tsup + copy-migrations）与 web（vue-tsc + vite）均成功，产出含 `OverviewView-*.js/css` |
| Overview E2E | `pnpm test:e2e tests/e2e/overview.spec.ts` | v24.11.0 | **通过**：3/3（约 8.4s） |
| 全量 E2E | `pnpm test:e2e` | v24.11.0 | **通过**：14/14（约 41.9s）：`advanced.spec.ts` 2、`app.spec.ts` 8、`overview.spec.ts` 3、`review.spec.ts` 1 |

### 测试覆盖对照（规范 §11）

单元测试（`overviewModel.spec.ts` + `useOverviewData.spec.ts`，共 14 例）覆盖：

- 统计映射：活跃目标用 `pagination.total`、进行中阶段口径、待确认记录统计、待验收阶段统计、今日阻塞统计；
- 阻塞排除：PENDING 阻塞不计入、NOT_EXECUTED 不计入、历史日期阻塞不计入今日；
- 失败不显示 0：分组失败/加载中时阶段与记录与阻塞返回 `null`；待确认记录请求失败时 `pendingRecordCount === null` 且其他区域保留；
- 单目标失败不影响其他目标；并发 ≤4（g1–g4 并发、同目标去重同一 Promise、g1 完成后才发起 g5、g6 其后）；成功缓存命中不重复请求；重试只触发对应失败请求；
- 首屏只请求 3 组 goals + 待确认记录 + schedule（精确断言调用列表与 query 字符串），无 `/overview` 请求；
- 刷新时清空阶段缓存并可重新按需加载；
- 推荐不修改业务数据（忽略前后已加载数据序列化不变）；忽略推荐符合预期（选择下一候选、全部忽略返回 null、可恢复）。

E2E（`tests/e2e/overview.spec.ts`，3 例）覆盖规范 §11 的 12 项要求：

1. 进入 `/overview`；2. 首屏加载（断言展开前 `/goals/:id/overview` 请求数为 0）；3. 统计展示（4 张卡片数值与跨状态 API 计算期望一致，含「仅统计当前已加载目标范围」提示）；4. 推荐展示（标题、目标、理由、接受链接 href）；5. 接受推荐进入任务（`/tasks/:id` 且 H1 为任务标题）；6. 忽略推荐隐藏（推荐标题消失）；7. 进入任务列表手动选择（`/tasks`）；8. 待确认记录入口（计数、行内「查看记录」→ `/records/:id`）；9. 待验收阶段入口（阶段名、进入阶段 → `/goals/:goalId/phases/:phaseId`）；10. 今日阻塞展示（计数、blocker 文本、跳转记录详情）；11. 部分 API 失败页面可用（拦截 `/api/v1/execution-records?` 返回 500：摘要值为 `—`、卡片含「数据不可用」、其他区域与活跃目标数字仍可用、错误块显示、`unroute` 后区域重试恢复）；12. 移动端布局（320/360/390 三视口：无横向滚动、摘要卡在视口内、接受/忽略/手动选择入口在视口内且高度 ≥44px）。

### 未执行项目

- 无未执行的规范要求测试项；项目 `package.json` 中所有验证脚本（`typecheck`、`lint`、`test`、`build`、`test:e2e`）均已实际运行。
- 未运行 `pnpm check` 串联命令（其子命令均已分别执行并通过，结果等价）。
- 未做真实设备/真机浏览器验证；响应式验证基于 Playwright Chromium 视口模拟（320/360/390）。

---

## 13.6 未完成事项与已知问题

### 未实现功能（非本阶段强制要求或规范允许的取舍）

1. **目标分组翻页/加载更多**：三组目标各只加载第一页 `pageSize=200`。若某状态目标总数超过 200，已加载条数小于服务端总数时，界面通过「已加载 N / 共 T 个」与「仅统计当前已加载目标范围」提示范围不完整，不伪造完整统计；未实现逐页加载更多。
2. **忽略推荐持久化**：无持久化机制，按规范仅在页面会话内忽略，刷新后恢复推荐；未写入 localStorage 或后端。
3. **推荐仅基于首屏数据**：候选来自今日 schedule 与今日待确认记录（前 5 条），不额外拉取任务列表做全量推荐；当这些来源没有可执行任务时显示空状态并提供手动选择入口。
4. **阶段详情展开时未使用 `GoalOverview` 的进度/验收字段**：仅用 `phases[]` 展示阶段顺序与状态；`progress/latestAcceptance/recentRecords` 等未在 Overview 展示（避免超出规范页面范围）。
5. **手动指定下一步行动未完整实现（A-02）**：当前实现只提供进入 `/tasks` 的入口。尚未实现：Overview 内的手动任务选择；用户选择结果的回显；用户指定任务覆盖系统推荐；当前手动指定下一步行动的独立状态。本阶段符合实施规范中要求的最低跳转入口，但没有完整实现用户指定下一步行动的交互闭环；未添加数据库字段或 API。

### API / 字段缺口（现有后端限制，未修改后端）

1. `GET /api/v1/schedule` 的 `counts.blockedZero` 未约束记录状态与日期，不能直接作为 A-01 阻塞口径；前端已按严格条件过滤，建议后续由服务端补充或明确该字段语义。
2. 没有按状态批量统计阶段数量的聚合接口；进行中/待验收阶段只能基于已加载目标 `currentPhase` 计数，口径受首屏目标分页范围限制（已在界面明确说明）。
3. 没有获取「全部可执行任务」的专用接口；下一步行动候选仅能来自今日 schedule 与待确认记录。
4. **任务依赖就绪信息缺失**：当前推荐模型未获得完整的任务依赖就绪信息；后端实际执行时仍会校验任务依赖（`apps/server/src/services/task-service.ts:105-140`）。极端情况下可能出现系统推荐了任务但后端拒绝执行的情况。当前阶段未修改后端，未伪造依赖状态；后续需要评估由后端提供依赖就绪字段或专用查询能力。
5. **A-01 数据源范围边界**：当前阻塞统计依赖 `/schedule`；现有 Schedule 查询会排除已软删除任务、已移出计划任务及已删除执行记录（`apps/server/src/repositories/execution-repository.ts:154-171`）。因此，部分仍符合原始阻塞筛选条件的执行事实可能不会进入 Overview 统计。A-01 原始业务定义仍为「今日 + result === 0 + status === CONFIRMED」，不得将「任务是否仍在当前计划中」增加为新的业务筛选条件；后续应调查现有执行记录 API 是否能提供准确的数据范围，并在必要时另行设计接口调整。

### 已知问题 / 差异

1. **设计系统差异（B-04）**：`design-system/actionos/MASTER.md` 与运行时 `apps/web/src/assets/main.css` 在部分 token/按钮/卡片样式上存在差异，本阶段按规范优先现有 `main.css`，未修改全局样式；建议后续统一文档与实现。
2. **按钮与链接触摸区（按实际 CSS 核查修正）**：主要行动入口（接受推荐、忽略推荐、手动选择）已验证高度 ≥44px。`.btn` 基础规则为 `min-height: 44px`（`apps/web/src/assets/main.css:392-397`），`.btn-sm` 定义 `min-height: 36px`（`main.css:471-472`）；在 `@media (max-width: 720px)` 中后置的 `.btn { min-height: 44px }`（`main.css:1009, 1043-1044`）与 `.btn-sm` 同特异性且更靠后，因此移动端（≤720px）`.btn-sm` 实际最小高度为 44px，桌面宽度下仍为 36px。`OverviewSummaryCards.vue` 中 scoped 的 `.summary-retry { min-height: 32px }`（`OverviewSummaryCards.vue:167-171`）特异性更高，在所有宽度（含移动端）仍为 32px。行内文字链接（查看记录、全部记录、进入阶段、查看详情等）为小尺寸内联链接（约 0.78–0.82rem），点击区域小于 44px。本阶段未修改全局设计系统或组件样式。
3. **Phase 1 遗留条件未处理**：`/overview` 导航激活未按精确匹配、侧边栏折叠按钮 34×34，均属 Phase 1 验收条件项，不在本阶段授权范围，未改动导航/布局。
4. **E2E 造数时区依赖**：E2E 通过 API 造数时使用 `Asia/Hong_Kong` 的当日日期（与既有 `advanced.spec.ts` 一致），服务器默认业务时区取系统时区；在非该时区且接近跨日边界的环境运行 E2E 可能出现日期偏差，属既有测试基础设施问题，未修改。
5. **`docs/` 目录被 `.gitignore` 忽略**：本报告与 Phase 1 报告一样保存在本地 `docs/frontend/`，不会进入 Git 版本记录；如需入库需另行处理忽略规则。

### 后续建议

- 为 Overview 增加「目标分页加载更多」或服务端聚合统计接口，以在目标数量较大时保持统计完整。
- 若产品需要，补充忽略推荐的持久化方案（需明确存储位置与过期策略）。
- 评估 A-02 手动选择完整闭环（Overview 内选择、结果回显、覆盖系统推荐、独立状态）及是否需要持久化，先由产品确认范围。
- 评估由后端提供任务依赖就绪字段/专用查询能力，以及现有执行记录 API 是否能提供 A-01 所需的准确数据范围。
- 统一 `MASTER.md` 与 `main.css` 的设计 token 与按钮尺寸规范（含移动端 44px 点击区域）。
- 在后续阶段处理 Phase 1 遗留的两项导航/布局条件。

---

## 13.7 验收结论

**PASS WITH CONDITIONS**

- **通过依据**：规范 §6 页面结构、§7 数据加载规则（首屏 5 请求、不使用单目标 overview 作为首屏、按需阶段详情、并发 ≤4、去重、缓存、单目标失败隔离与独立重试、活跃目标用服务端 total、阶段统计标注已加载范围）、§8 异常处理（独立区域状态、失败 `—`/不可用、部分数据不可用提示、区域重试只重失败请求、空状态区分）、§9 视觉与响应式（320/360/390 无横向溢出、主要行动入口 ≥44px）、§10 代码组织、§11 测试覆盖（单元 14 例 + E2E 3 例覆盖 12 项）均已落实并通过实跑验证；A-01 / A-03 规则落实，A-02 推荐与接受/忽略操作落实且无业务数据写入（手动选择与任务依赖校验限制见 §13.6）；未修改数据库、后端 API、业务模型、全局样式或其他页面。
- **条件项（非阻塞，详见 §13.6）**：
  1. 目标分组仅加载单页 `pageSize=200`，超过时以「已加载 N / 共 T 个」提示范围并在统计中明确标注，未实现加载更多；
  2. 忽略推荐为页面会话内状态，刷新后重置（规范允许）；
  3. 移动端次要操作中，`.summary-retry` 因 scoped 样式仍为 32px，行内文字链接（查看记录/全部记录/进入阶段/查看详情等）点击区域偏小；一般 `.btn-sm` 在移动端（≤720px）受后置 `.btn` 规则覆盖为 44px、桌面宽度为 36px；主要行动入口已满足 ≥44px；
  4. `MASTER.md` 与 `main.css` 存在已知差异，按 B-04 以 `main.css` 为准；
  5. Phase 1 遗留两项导航/布局条件不在本阶段授权范围，未改动；
  6. 手动选择仅实现进入 `/tasks`，未实现 Overview 内手动任务选择、选择结果回显、用户指定任务覆盖系统推荐及独立的当前手动指定下一步行动状态；需产品确认后续方案；
  7. 推荐模型未获得完整的任务依赖就绪信息，极端情况下可能推荐后端会拒绝执行的任务；后续需评估由后端提供依赖就绪字段或专用查询能力；
  8. 阻塞统计依赖 `/schedule`，现有 Schedule 查询会排除已软删除任务、已移出计划任务及已删除执行记录，部分符合原始阻塞定义的执行事实可能未计入；A-01 原始业务定义不变，后续应调查执行记录 API 的准确数据范围。
- 无失败项、无阻塞缺陷、无未执行的验证脚本。

> 文档收尾说明：本报告于 2026-12-22 按正式验收核查报告完成实施日期勘误、样式路径与按钮高度说明修正，并补充 A-01/A-02 已知限制；未修改任何源代码、测试或配置。后续事项登记见 `docs/frontend/PHASE_2_FOLLOW_UP_ITEMS.md`。

---

**Phase 2 实施结束。** 已按规范停止，不进入 Phase 3 及后续阶段，等待产品负责人和审查方验收。
