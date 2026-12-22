# Phase 4 实施前审查报告（任务列表页重构）

- **文档编号：** UI-PHASE-04-AUDIT
- **文档版本：** v1.0
- **审查日期：** 2026-12-22
- **阶段名称：** Phase 4 — 任务列表页重构（本报告审查对象为 `TasksView.vue`）
- **审查类型：** 实施前只读审查
- **目标页面：** `apps/web/src/modules/tasks/TasksView.vue`
- **审查结论：** **READY WITH CONDITIONS**
- **授权状态：** 本报告不是实施授权。只有产品负责人审阅报告并明确确认实施方案后，才允许编写 Phase 4 正式实施指令。

> **审查声明**
>
> 本次仅阅读本地文档与源码、执行只读 Git 检查、分析 API 与业务语义，并新建本报告。**未修改任何业务代码、CSS、API、Schema、数据库、配置、测试或既有规范文档，未执行 Git 提交、推送、重置、切换、清理或暂存操作。** 本报告中的实施建议不等于实施授权。
>
> 本次未启动浏览器、未执行运行时请求、未截图，因此所有响应式、视觉与可访问性结论均为**源码静态分析 + 待验证项**，不构成视觉验收通过。

---

## 1. 审查摘要

### 1.1 结论

**READY WITH CONDITIONS（有条件可进入产品决策与实施规范编写）**。

`TasksView.vue` 当前已具备任务查询、筛选、服务端分页、最近执行摘要、任务恢复、详情跳转等基础能力，且没有虚构执行模式或任务完成度。但存在以下必须先处理的条件：

1. **阶段范围存在文档冲突**：UI-001 与 `FRONTEND_IMPLEMENTATION_PLAN.md` 的 Phase 4 均包含 TaskDetail / PhaseDetail，而本次审查指令将 Phase 4 暂定为 `TasksView.vue` 任务列表页，并默认排除 TaskDetail / PhaseDetail 整体重构。必须在实施前由产品负责人确认采用哪种范围（见 §2.4、§15 Q0）。
2. **筛选触发方式混杂，存在真实代码缺陷**：目标 / 生命周期 / 优先级 / 移出 / 删除筛选即时请求，关键词 / 安排日期提交后请求；未提交的关键词或日期会被其他自动筛选“顺带应用”；清空筛选可能触发两次请求；快速切换筛选无请求序号 / 取消保护（见 §5、§14 R01/R02）。
3. **默认列表范围需明确**：当前 API 默认返回“未软删除且未移出当前计划”的全部任务，**包含已完成、已取消任务**；不包含已移出、已软删除任务。当前页面没有明确文案说明这一范围（见 §6、§7、§15 Q2）。
4. **存在 API 能力边界**：`TaskListItem` 不返回所属目标 / 阶段的可用性（是否已软删除），但任务列表可能返回“所属目标已软删除”或“所属阶段已软删除”的任务；若直接把目标 / 阶段改成链接，会产生 404（见 §6.5、§14 R13）。
5. **排序稳定性不足**：后端仅按 `updatedAt DESC` 排序，没有稳定的次级排序键；同一计划版本提交产生的多条任务可能共享同一 `updatedAt`，分页边界顺序不确定（见 §6、§14 R06）。
6. **卡片信息密度偏高**：任务 ID 对普通用户价值低；最近执行结果与生命周期状态并列且视觉权重较高，存在误读为“任务完成度”的风险；阶段名不可点击；长文本缺少 `overflow-wrap` 保护（见 §8、§10、§13）。
7. **Phase 3 层级组件不适合直接套用**：`GoalHierarchyTree` / `TaskTreeNode` 绑定 `GoalOverview` 数据类型与“当前正式计划”语义，缺少跨目标分组、最近执行、恢复操作与目标名称，直接复用会扩大改造面（见 §11）。

### 1.2 工作区与 Git 状态

审查开始时执行只读检查，结果如下：

```text
分支：main
HEAD：38cb3dc (HEAD -> main, origin/main, origin/HEAD) feat(web): 完成 Phase 3 目标详情层级结构重构
最近提交：
  38cb3dc feat(web): 完成 Phase 3 目标详情层级结构重构
  153719f feat(web): 完成 Phase 2 Overview 总览页面
  9579bea feat(web): 完成 Phase 1 基础布局与导航重构
  63c5ae6 feat(settings): 支持在设置页修改并迁移本地数据目录
  a121569 feat(goals): 优化 Working Plan 编辑体验并增加提交 revision 并发保护
git status --short：无输出（工作区干净）
git diff --stat：无输出
git diff --check：无输出
```

结论：

- 当前工作区包含已提交的 Phase 3 实现，HEAD 即 Phase 3 提交 `38cb3dc`。
- 工作区没有未提交修改，未发现需要保护的用户改动。
- 本次审查未执行任何改变 Git 状态的命令。

### 1.3 审查限制

- 仅做只读静态审查，未运行应用、未执行 E2E、未做浏览器截图或人工视觉验收。
- 文档按章节定位阅读，未逐行通读所有历史报告；阅读范围见 §3。
- 源码行号以审查时本地文件为准；后续代码变化可能导致行号偏移。
- 所有“可能存在”“需验证”的事项均未写成已确认缺陷。

---

## 2. 阶段定位与原始规划对照

### 2.1 UI-001 对 Phase 4 的原始定义

`docs/Action OS — 前端信息架构与 UI 重构实施规范.md` 的 Phase 4 名称为 **“Phase 4：任务和阶段”**，目标为（第 1461–1468 行）：

- 任务列表增加按目标分组。
- 任务列表增加按阶段分组。
- 任务详情展示完整上下文。
- 阶段详情突出任务和验收关系。

UI-001 对任务中心的原始要求见 §7（第 713–778 行）：

- 任务中心是**跨目标任务查询和执行信息入口**，不是脱离目标体系的独立任务管理系统（第 717–719 行）。
- 提供三种视图：全部任务、按目标分组、按阶段分组；三种视图只是同一批任务的不同呈现方式，**不得创建不同的任务数据副本**（第 721–760 行）。
- 任务列表必须突出所属关系，建议显示任务名称、所属目标、所属阶段、状态、执行模式、优先级、最近执行；字段不存在不得虚构（第 762–778 行）。
- 任务列表优先使用清晰的列表（第 1124 行）。
- 任务中心验收标准：可查看全部任务、可按目标分组、可按阶段分组、显示所属目标与阶段、可进入对应目标和阶段、不修改任务生命周期规则（第 1586–1614 行）。

### 2.2 `FRONTEND_IMPLEMENTATION_PLAN.md` 对 Phase 4 的原始定义

`docs/frontend/FRONTEND_IMPLEMENTATION_PLAN.md` 的 Phase 4 名称为 **“Phase 4：任务中心与阶段详情”**（第 400–462 行），明确包含三个页面：

1. **TasksView**（第 404–417 行）：
   - 三种视图 `all / goal / phase`，同一 `items` 数组派生，不额外请求、不复制数据。
   - 按 B-08 安全默认：分组只基于**当前页 API 返回的 `items`**，明确标注“当前页按…分组 · 第 x/y 页 · 共 N 项”，组头计数标“本页 x 项”；不跨页全量分组。
   - 阶段名在 `phaseId` 存在时改为阶段详情链接。
   - 保留目标链接、最近执行、计划日期、预计耗时、恢复 / 查看。
   - 不展示执行模式（C-01 暂缓 UI）。
   - 可选增加阶段筛选下拉（API 已支持 `phaseId`），列为可选，避免范围膨胀。
2. **TaskDetailView**（第 419–424 行）：
   - 顶部 `ContextBreadcrumb`：目标 / 目标名 / 阶段名（若有）/ 任务名。
   - 增加“最近一次执行”摘要卡；保留执行历史、批量确认、手动补录、反馈、生命周期操作、运行时属性、日程表单。
   - 不展示执行模式。
3. **PhaseDetailView**（第 426–456 行）：
   - 顶部 `ContextBreadcrumb`。
   - 多接口加载与失败隔离规则（`P` 阶段详情、`T` 任务执行补充、`R` 阶段记录补充）。
   - 阶段内任务显示最近执行结果；新增“执行情况”区块（最近行动记录、0% 受阻记录）；保留验收区域与重新打开流程。

### 2.3 Phase 3 / Phase 4 / Phase 5 的边界

- **Phase 3**：GoalDetail 与 Goal → Phase → Task 层级组件。`PHASE_3_IMPLEMENTATION_REPORT.md` 明确记录：
  - 已新建 `shared/components/hierarchy/` 组件并接入 GoalDetail（`GoalDetailView.vue:526` 使用 `<GoalHierarchyTree>`；报告 §12 记录接入）。
  - `PhaseDetail`、`TaskDetail` 未接入面包屑（第 340 行）。
  - `PhaseDetailView.vue`、`TaskDetailView.vue`、`TasksView.vue` 均未修改（第 70–71 行）。
- **Phase 4（原始计划）**：TasksView 三视图 + TaskDetail 上下文/最近执行 + PhaseDetail 上下文/执行情况。
- **Phase 5**：Today 与行动记录（目标/阶段上下文、记录反向定位、记录详情上下文），`FRONTEND_IMPLEMENTATION_PLAN.md` 第 466 行起。
- **Phase 6**：WorkPlan Review 与设计系统统一（状态色、节点视觉、间距等）。

> **历史文档冲突**
>
> `PHASE_1_IMPLEMENTATION_REPORT.md` 第 124 行与 `PHASE_1_ACCEPTANCE_REPORT.md` 第 175–176 行记录：`ContextBreadcrumb` / `RelatedObjectLinks` 计划在 Phase 3（GoalDetail）/ Phase 5（PhaseDetail / TaskDetail / RecordDetail）接入，避免提前改动详情页。该约定与 `FRONTEND_IMPLEMENTATION_PLAN.md` Phase 4 要求 TaskDetail / PhaseDetail 接入面包屑存在时间点冲突。产品负责人需确认以哪份文档为准。

### 2.4 本次审查指令与原始规范的差异

| 项目 | 原始 UI-001 | 原始实施计划 Phase 4 | 本次审查指令 | 差异结论 |
| --- | --- | --- | --- | --- |
| 阶段名称 | 任务和阶段 | 任务中心与阶段详情 | 任务列表页重构 | 范围表述不一致 |
| TasksView | 三视图、目标/阶段上下文、列表 | 三视图、阶段链接、保留最近执行/恢复/查看 | 信息架构、搜索筛选分页、卡片、边界、恢复、响应式 | 基本一致，但本次更强调任务列表体验，未明确要求三视图落地 |
| TaskDetailView | 任务详情完整上下文 | 面包屑 + 最近执行摘要 + 保留原能力 | 默认不纳入整体重构 | **冲突**：原始规范包含，本次指令排除 |
| PhaseDetailView | 阶段详情突出任务与验收关系 | 面包屑 + 多接口 + 执行情况 + 保留验收 | 默认不纳入整体重构 | **冲突**：原始规范包含，本次指令排除 |
| 后端/API | 不要求修改 | 明确不改后端，使用现有接口 | 默认不纳入 | 一致 |
| 执行模式 | 要求展示/筛选 | C-01 暂缓 UI，不虚构 | 不新增虚构字段 | 一致：按 C-01 暂缓 |

**审查判断：**

- 不能擅自把 Phase 4 缩小为只做 TasksView，也不能擅自把 TaskDetail / PhaseDetail 纳入本次实施。
- 本报告因此**只对 TasksView 做完整实施前审查**；TaskDetail / PhaseDetail 仅作为边界与依赖核对，未做完整审计。
- 建议产品负责人选择：
  - **方案 A（推荐）**：Phase 4 拆为 **4A（TasksView）** 与 **4B（TaskDetail + PhaseDetail）**；4A 按本报告决策后实施，4B 另行做实施前审查与授权。
  - **方案 B**：确认按原始规范完整实施 Phase 4，则需先补充对 TaskDetail / PhaseDetail 的实施前审查，再统一编写实施指令。
  - **方案 C**：确认 Phase 4 仅做 TasksView，并同步修订 UI-001 / 实施计划中 Phase 4 的范围表述，避免后续验收口径冲突。

---

## 3. 已阅读文档和源码清单

### 3.1 文档

| 文档 | 阅读范围 | 用途 |
| --- | --- | --- |
| `docs/Action OS — 前端信息架构与 UI 重构实施规范.md` | 定位阅读：§6.3、§7.1–7.4、§12.5、§15–19、Phase 3–5 规划（约 630–806、1080–1140、1260–1505、1575–1630 行） | UI-001 任务中心、列表、响应式、无障碍、验收要求 |
| `docs/frontend/FRONTEND_IMPLEMENTATION_PLAN.md` | 定位阅读：§0 决策清单、§1.1 边界、Phase 3–5（315–495 行）、风险表（648–666 行）、验收（670–719 行） | Phase 4 原始方案、B-08、C-01、阶段边界 |
| `docs/frontend/FRONTEND_AUDIT.md` | 定位阅读：TasksView 现状（242–262 行）、竞态/静默失败（445–446 行）、差距（731、767 行） | 既有审查事实交叉核对 |
| `docs/frontend/FRONTEND_GAP_ANALYSIS.md` | 定位阅读：任务中心与任务详情（201–223 行）、卡片规范/辅助加载（317、343 行）、优先级（392–393 行） | 已知差距与阶段建议 |
| `docs/frontend/PHASE_1_IMPLEMENTATION_REPORT.md`、`PHASE_1_ACCEPTANCE_REPORT.md` | 定位阅读：共享组件、详情页接入约定 | Phase 1 交付边界、面包屑时间点冲突 |
| `docs/frontend/PHASE_2_IMPLEMENTATION_REPORT.md`、`PHASE_2_ACCEPTANCE_REPORT.md` | 定位阅读：Overview 范围、手动选择任务、后续事项 | 前序能力与边界 |
| `docs/frontend/PHASE_2_FOLLOW_UP_ITEMS.md` | 完整阅读（77 行） | F-01 至 F-10 是否构成 Phase 4 依赖 |
| `docs/frontend/PHASE_3_PRE_IMPLEMENTATION_AUDIT.md` | 定位阅读：§5.5 TasksView、阶段规划、风险/待决项 | 前序审查结论 |
| `docs/frontend/PHASE_3_IMPLEMENTATION_REPORT.md` | 定位阅读：实施范围、面包屑、未纳入事项、已知问题 | Phase 3 已完成能力与遗留 |
| `docs/frontend/PHASE_3_SOURCE_REVIEW_MATERIALS.md` | 仅检索任务列表相关片段，未逐行通读（3773 行） | 交叉确认既有实现记录 |
| `docs/06-状态机与业务规则.md` | 定位阅读：§4.6 取消与移出计划、§11 移出与软删除（455–475、1192–1306 行） | 业务语义 |
| `docs/07-API 接口设计.md` | 定位阅读：§11 任务接口（1180–1340 行） | API 契约与规则 |
| `docs/03-领域模型与业务对象.md` | 定位检索：任务/软删除/移出计划 | 领域语义交叉核对 |

### 3.2 源码

| 文件 | 阅读范围 | 关键用途 |
| --- | --- | --- |
| `apps/web/src/modules/tasks/TasksView.vue` | **完整阅读（422 行）** | 审查对象 |
| `apps/web/src/modules/tasks/TaskDetailView.vue` | 阅读 1–430 行，其余定位核对 | 详情职责、恢复/生命周期边界 |
| `apps/web/src/modules/phases/PhaseDetailView.vue` | 阅读 1–300 行，其余定位核对 | 阶段详情职责、原始 Phase 4 范围对照 |
| `apps/web/src/modules/goals/GoalDetailView.vue` | 阅读 1–180 行，定位 285、526 行 | Phase 3 层级接入方式 |
| `apps/web/src/modules/overview/` | 目录与关键引用核对 | 前序数据加载模式、入口跳转 |
| `apps/web/src/shared/api/types.ts` | **完整阅读（480 行）** | `Task` / `TaskListItem` / `Pagination` 等类型 |
| `apps/web/src/shared/api/client.ts` | **完整阅读（114 行）** | `api.get/post`、错误处理、无内置取消封装 |
| `apps/web/src/shared/utils/format.ts` | **完整阅读** | 状态/优先级/结果标签、截断、日期格式 |
| `apps/web/src/shared/utils/routes.ts` | **完整阅读** | 路由 helper |
| `apps/web/src/shared/components/PageHeader.vue`、`StatusBadge.vue`、`EmptyState.vue`、`ErrorBlock.vue`、`LoadingBlock.vue`、`ContextBreadcrumb.vue`、`RelatedObjectLinks.vue` | 完整阅读 | 共享组件能力与约定 |
| `apps/web/src/shared/components/hierarchy/GoalHierarchyTree.vue`、`TaskTreeNode.vue`、`hierarchyModel.ts` | 完整阅读核心部分 | 判断 Phase 3 组件能否复用 |
| `apps/web/src/assets/main.css` | 定位阅读关键样式段（100–229、228–487、540–663、780–889、970–1057 行） | 布局、筛选栏、按钮、焦点、响应式、动效 |
| `apps/web/src/app/layouts/AppLayout.vue` | 阅读布局与 495–638 行 | 侧边栏/移动导航断点、内容宽度 |
| `apps/web/src/app/router.ts` | 完整阅读 | 路由定义 |
| `apps/web/src/stores/app.ts` | 定位核对 | `notify` / `today` |
| `apps/server/src/routes.ts` | **完整阅读（432 行）** | `/tasks`、`/goals`、`/phases` 路由 |
| `apps/server/src/services/task-service.ts` | **完整阅读（218 行）** | 列表、详情、运行时、生命周期、软删除/恢复 |
| `apps/server/src/repositories/task-repository.ts` | **完整阅读（109 行）** | 任务查询过滤、关键词、排序、分页 |
| `apps/server/src/repositories/execution-repository.ts` | 阅读 1–180 行 | `findLatestByTask` 口径 |
| `apps/server/src/repositories/goal-repository.ts` | **完整阅读** | 目标列表过滤 |
| `apps/server/src/repositories/phase-repository.ts` | **完整阅读** | 阶段读取/有效阶段过滤 |
| `apps/server/src/services/plan-service.ts` | 定位阅读：`getGoalRow`、`listGoals`、`softDeleteGoal`、`restoreGoal`、`syncFormalTables` | 目标软删除、任务移出/重新加入 |
| `apps/server/src/services/phase-service.ts` | 定位阅读：`getPhaseRow`、`getPhase`、`softDelete`、`restore` | 阶段软删除与详情可访问性 |
| `apps/server/src/dto.ts` | 定位阅读：`taskDto`、`executionRecordDto` | 返回字段 |
| `apps/server/src/db/schema.ts` | 定位阅读：`tasks` 表（76–110 行） | 数据模型 |
| `packages/shared/src/index.ts` | 定位阅读：状态枚举、结果枚举、标签、结果转换 | 业务枚举 |
| `packages/schemas/src/index.ts` | 定位阅读：分页与 `tasksQuerySchema`（300–333 行） | 查询参数与默认值 |
| `tests/e2e/app.spec.ts`、`overview.spec.ts`、`advanced.spec.ts`、`review.spec.ts` | 定位检索 `/tasks` 与任务相关断言 | 现有 E2E 覆盖与回归点 |
| `apps/web/src/modules/overview/overviewModel.spec.ts`、`useOverviewData.spec.ts`、`shared/components/hierarchy/*.spec.ts` 等 | 定位核对 | 现有单测模式与测试工具 |

**未发现缺失的必需文件。** 所有本报告引用的路径均存在于本地工作区。

---

## 4. 当前 `TasksView.vue` 页面结构

### 4.1 文件与状态

`apps/web/src/modules/tasks/TasksView.vue` 共 422 行，单文件组件，包含脚本、模板和 scoped 样式。

| 状态 / 计算 | 位置 | 说明 |
| --- | --- | --- |
| `items` | 第 31 行 | 当前页 `TaskListItem[]` |
| `goals` | 第 32 行 | 目标筛选选项 |
| `loading` / `error` | 第 33–34 行 | 列表加载与错误 |
| `restoringId` | 第 35 行 | 当前正在恢复的任务 ID（单值） |
| `pagination` | 第 36 行 | `page=1, pageSize=20, total=0, totalPages=1` |
| `filters` | 第 37–45 行 | keyword、goalId、status、priority、plannedDate、includeRemoved、includeDeleted |
| `hasFilters` | 第 46–48 行 | 判断是否展示“清除”与筛选空状态 |
| `paramsForLoad()` | 第 50–60 行 | 将 filters + 分页转成 URLSearchParams |
| `load()` | 第 62–75 行 | `GET /tasks?...`，写入 items 与分页 meta |
| `loadGoals()` | 第 77–84 行 | `GET /goals?pageSize=200&includeDeleted=true` |
| `search()` | 第 86–89 行 | `page=1` 后 `load()` |
| `clearFilters()` | 第 91–101 行 | 重置全部筛选、`page=1`、`load()` |
| `restore(task)` | 第 103–114 行 | `POST /tasks/:id/restore`，提示后 `load()` |
| `goPage(page)` | 第 116–120 行 | 边界检查后 `load()` |
| `watch` | 第 122–125 行 | 监听 goalId / status / priority / includeRemoved / includeDeleted，触发 `search()` |
| `onMounted` | 第 126–128 行 | 并行 `load()` 与 `loadGoals()` |

### 4.2 模板结构

| 区域 | 位置 | 当前内容 |
| --- | --- | --- |
| 页面头 | 第 133–141 行 | `PageHeader`：eyebrow “Tasks / 任务”，标题“下一步具体要做什么？”，描述说明任务负责执行、正式定义在 Working Plan 修改；操作为“前往目标与 Working Plan”链接 |
| 筛选表单 | 第 143–184 行 | `form role="search" aria-label="筛选任务"`；关键词、所属目标、生命周期、优先级、安排日期、两个复选框、筛选/清除按钮 |
| 错误状态 | 第 186 行 | `ErrorBlock` + 重试 `load` |
| 加载状态 | 第 187 行 | 卡片内 `LoadingBlock rows=6` |
| 空状态 | 第 188–196 行 | 有筛选时“没有符合筛选条件的任务”，无筛选时“还没有任务”；提供清除筛选或前往目标创建任务入口 |
| 任务列表 | 第 198–236 行 | `section aria-label="任务列表"`，`article.task-card` 列表 |
| 任务卡头部 | 第 201–209 行 | 状态 badge、优先级 badge、已移出/已软删除 badge、截断任务 ID（`task.id.slice(0, 12)`） |
| 任务主体 | 第 210–217 行 | 标题链接、描述/完成标准截断 130 字、目标链接、阶段名纯文本、安排日期/时间或“尚未安排”、预计时长 |
| 任务侧栏 | 第 219–234 行 | “最近执行记录”结果/状态/日期、恢复任务（仅已删除）、查看任务 |
| 分页 | 第 238–242 行 | 上一页 / “第 x / y 页 · 共 N 项” / 下一页 |

### 4.3 当前视觉层级

从模板与样式可静态判断的层级：

1. 页面标题（`clamp(1.7rem, 2.5vw, 2.35rem)`，`main.css:192–199`）最高。
2. 任务标题 `1.05rem`、加粗、主色（`TasksView.vue:314–321`）。
3. 状态 / 优先级 / 移出 / 删除 badge 与任务 ID 位于标题上方（`TasksView.vue:201–209`）。
4. 描述为 0.85rem 弱化文本（第 327–332 行）。
5. 目标 / 阶段 / 日期 / 时长统一为 0.78rem 弱化上下文行（第 334–342 行），目标可点击，阶段不可点击。
6. 最近执行位于右侧 12rem 固定侧栏，`strong` 为 0.95rem 主色（第 355–377 行），视觉权重高于普通辅助信息，与任务生命周期 badge 分处卡片两侧。
7. 操作按钮位于侧栏底部（第 228–233 行）。

### 4.4 当前数据加载时序

1. 组件挂载：`Promise.all([load(), loadGoals()])`（第 126–128 行）。
2. `load()`：`loading=true`、清空 `error`，请求 `/tasks?page=1&pageSize=20...`；成功后 `items=result.data`，并将 `result.meta.pagination` 整体 `Object.assign` 到 `pagination`；失败写入 `error`；`finally` 置 `loading=false`（第 62–75 行）。
3. `loadGoals()`：请求 `/goals?pageSize=200&includeDeleted=true`；失败时静默 `goals=[]`（第 77–84 行）。
4. 筛选变化：部分条件走 `watch -> search()`，关键词/日期走表单提交 `search()`。
5. 恢复任务：POST 成功后 `app.notify`，再 `load()` 当前页（第 103–114 行）。
6. 翻页：`goPage` 设置页码后 `load()`（第 116–120 行）。

### 4.5 当前状态处理评价

**已有且应保留：**

- 加载状态有 `LoadingBlock` + `role="status"`（`LoadingBlock.vue:6–9`）。
- 错误状态有 `ErrorBlock` + 重试（`ErrorBlock.vue:9–18`）。
- 空状态区分“无筛选无任务”和“有筛选无结果”，并提供不同入口（第 188–195 行）。
- 状态/优先级/移出/删除均有文字标签，不只靠颜色（第 202–207 行）。
- 恢复操作有按钮级 loading 与成功/失败提示（第 103–114、229–231 行）。
- 未展示执行模式、未虚构完成度。

**不足：**

- 没有“当前页无数据但总数非零”的专门处理（见 §5.4）。
- `loadGoals` 失败静默，用户不知道目标筛选项不完整（第 81–83 行）。
- 错误/加载状态会整体替换列表，但筛选栏仍可操作；加载期间再次修改筛选可能产生并发请求（见 §5.3）。

---

## 5. 当前筛选、搜索、分页流程

### 5.1 各筛选条件与触发方式

| 控件 | 模型 | 触发方式 | 请求参数 | 位置 |
| --- | --- | --- | --- | --- |
| 关键词 | `filters.keyword` | **仅表单提交 / 回车 / 点击“筛选”** | `keyword`（trim 后） | 第 144–150、181 行 |
| 所属目标 | `filters.goalId` | `watch` 即时触发 `search()` | `goalId` | 第 151–157、122–125 行 |
| 生命周期 | `filters.status` | `watch` 即时触发 `search()` | `status` | 第 158–164、122–125 行 |
| 优先级 | `filters.priority` | `watch` 即时触发 `search()` | `priority` | 第 165–171、122–125 行 |
| 安排日期 | `filters.plannedDate` | **仅表单提交 / 点击“筛选”** | `plannedDate` | 第 172–175、181 行 |
| 包含已移出计划 | `filters.includeRemoved` | `watch` 即时触发 `search()` | `includeRemoved=true` | 第 176–178、122–125 行 |
| 包含已软删除 | `filters.includeDeleted` | `watch` 即时触发 `search()` | `includeDeleted=true` | 第 176–178、122–125 行 |
| 清除 | `clearFilters()` | 点击“清除”/空状态“清除全部筛选” | 重置全部后 `load()` | 第 91–101、182、193 行 |

### 5.2 请求构造

`paramsForLoad()`（第 50–60 行）总是携带 `page` 与 `pageSize=20`，仅在有值时附加筛选参数。布尔筛选仅在勾选时发送 `true`，不发送 `false`，符合后端 `booleanString` 可选语义（`packages/schemas/src/index.ts:300–304、324–333`）。

### 5.3 当前流程的真实问题

#### 5.3.1 触发方式混杂，未提交条件会被“顺带应用”

- 关键词与安排日期只在提交时生效，但其他筛选变化会调用 `search()`，而 `search()` 读取的是同一个 `filters` 对象（第 86–89 行）。
- 场景：用户输入关键词但未点“筛选”，随后修改“生命周期”。`watch` 触发 `search()`，`paramsForLoad()` 会把尚未提交的关键词一起发给后端（第 50–58、122–125 行）。安排日期同理。
- 这不是后端问题，是前端“草稿值”和“已应用值”未分离导致的真实行为缺陷。

#### 5.3.2 清空筛选可能触发重复请求

- `clearFilters()` 同步修改多个被 `watch` 监听的字段，并立即调用 `void load()`（第 91–101 行）。
- 同一轮事件循环结束后，`watch` 仍会因这些字段变化触发一次 `search()`（第 122–125 行），从而再调用一次 `load()`。
- 结果：当用户清除了至少一个自动筛选条件时，可能产生两次并发请求；两次响应都无请求序号保护，存在旧响应覆盖新响应的风险（虽然两次参数通常相同，但加载状态与竞态窗口仍存在）。

#### 5.3.3 无防抖、无请求序号、无取消

- `load()` 直接 `await api.get(...)`（第 62–75 行）；`client.ts` 的 `api.get` 支持 `signal`（第 34–39、87–88 行），但 `TasksView` 没有使用。
- 快速连续切换生命周期/优先级/复选框时，每次变化都会立即发起请求，先发后到的旧响应会直接写入 `items`、`pagination`、`loading`。
- 组件没有 `latestRequestId` 或 `AbortController`；`GoalDetailView` 已在 Phase 3 使用请求序号保护（`GoalDetailView.vue:87、140–155`），TasksView 尚未具备。

#### 5.3.4 `hasFilters` 对空白关键词判断不准确

- `hasFilters` 使用 `Boolean(filters.keyword || ...)`（第 46–48 行），没有 trim。
- 用户只输入空格时，`hasFilters` 为 `true`，但 `paramsForLoad()` 因 `filters.keyword.trim()` 为空而不发送关键词（第 52 行）。若此时列表为空，会显示“没有符合筛选条件的任务”与“清除全部筛选”，但实际并未按关键词过滤。

#### 5.3.5 目标筛选项固定 200 条且失败静默

- `loadGoals()` 固定 `pageSize=200`（第 79 行），后端 `pageSize` 上限为 200（`packages/schemas/src/index.ts:308`）。
- 目标总数超过 200 时，目标下拉只包含前 200 条，且没有分页/加载更多/搜索，用户无法选择其余目标。
- 请求失败时 `goals=[]`（第 81–83 行），界面只剩“全部目标”，没有错误提示或重试，用户可能误以为没有可选目标。

#### 5.3.6 无 URL 同步

- `TasksView` 不读取 `route.query`，也不写入 URL。
- 刷新页面后筛选、视图（若新增）、页码全部丢失；无法通过链接分享当前筛选结果。
- 当前没有“视图”状态，因此仅筛选和分页状态受影响。

#### 5.3.7 分页边界

- 后端 `totalPages = Math.max(1, Math.ceil(total / pageSize))`（`task-service.ts:51–56`）。
- 当前页大于 `totalPages` 时，后端仍返回空 `items`，`pagination.page` 保持请求页，`total` 仍为总数。
- 前端没有检测并回退页码；模板会进入 `items.length === 0` 空状态，显示“没有符合筛选条件的任务”，而分页仍显示“第 3 / 2 页 · 共 N 项”（若总数非零）。这是真实的页码一致性缺陷（见 §14 R05）。

### 5.4 分页语义

| 项目 | 当前实现 | 评价 |
| --- | --- | --- |
| 页码初始值 | `page=1`（第 36 行） | 正确 |
| 每页数量 | 固定 20（第 36、51 行） | 与后端默认一致；未提供切换 |
| 总数 | 来自 `meta.pagination.total`（第 68–69 行） | 真实总数，不是当前页条数 |
| 总页数 | 来自 `meta.pagination.totalPages` | 后端保证至少 1 |
| 翻页保留筛选 | `paramsForLoad()` 始终读取当前 filters | 保留 |
| 筛选变化重置页码 | `search()` 设 `page=1` | 正确（但清空可能重复请求） |
| 恢复后页码 | `restore()` 后 `load()` 当前页，不回退 | 可能空页 |
| 边界按钮 | 上一页/下一页按 `page` 与 `totalPages` 禁用（第 239、241 行） | 正确 |
| 当前页空但总数非零 | 无专门处理 | 需补充 |

---

## 6. API、数据类型及后端查询语义

### 6.1 接口与调用链

- 路由：`GET /api/v1/tasks`（`apps/server/src/routes.ts:276–280`）。
- 校验：`tasksQuerySchema`（`packages/schemas/src/index.ts:324–333`）。
- 服务：`TaskService.listTasks()`（`apps/server/src/services/task-service.ts:28–58`）。
- 仓储：`TaskRepository.list()`（`apps/server/src/repositories/task-repository.ts:47–70`）。
- 前端：`TasksView.vue:50–75` 调用 `api.get<TaskListItem[]>('/tasks?...')`。
- 响应类型：`TaskListItem`（`apps/web/src/shared/api/types.ts:118–122`），继承 `Task`（第 97–116 行）。

### 6.2 必答问题

#### 问题 1：`GET /tasks` 当前支持哪些查询参数？

`page`、`pageSize`、`goalId`、`phaseId`、`status`、`keyword`、`plannedDate`、`priority`、`includeRemoved`、`includeDeleted`（`packages/schemas/src/index.ts:306–309、324–333`）。

前端当前使用除 `phaseId` 外的全部参数（`TasksView.vue:50–59`）。

#### 问题 2：每个筛选参数的后端语义是什么？

| 参数 | 类型 / 校验 | 后端条件 | 语义 |
| --- | --- | --- | --- |
| `page` | 整数 ≥1，默认 1 | `offset((page-1)*pageSize)` | 页码 |
| `pageSize` | 整数 1–200，默认 20 | `limit(pageSize)` | 每页数量 |
| `goalId` | ID 字符串 | `tasks.goalId = goalId` | 精确匹配所属目标 |
| `phaseId` | ID 字符串 | `tasks.phaseId = phaseId` | 精确匹配所属阶段（前端未使用） |
| `status` | `TASK_STATUSES` 枚举 | `tasks.status = status` | 精确匹配生命周期 |
| `keyword` | trim 后最长 200 | `title LIKE %kw% OR description LIKE %kw%` | 标题或描述子串 |
| `plannedDate` | 日期字符串 | `tasks.plannedDate = plannedDate` | 精确匹配计划日期 |
| `priority` | `PRIORITIES` 枚举 | `tasks.priority = priority` | 精确匹配优先级 |
| `includeRemoved` | boolean 字符串 | 为真时**不追加** `removedFromPlanAt IS NULL` | 是否把已移出任务纳入结果 |
| `includeDeleted` | boolean 字符串 | 为真时**不追加** `deletedAt IS NULL` | 是否把已软删除任务纳入结果 |

证据：`task-repository.ts:47–70`；布尔解析见 `packages/schemas/src/index.ts:300–304`。

#### 问题 3：`includeRemoved` 是否只包含已移出计划任务？

**不是。** 它的语义是“是否**包含**已移出计划任务”，不是“只显示已移出任务”。

- 默认（未传）：追加 `isNull(tasks.removedFromPlanAt)`，只返回当前计划任务。
- `includeRemoved=true`：不追加该条件，结果同时包含当前计划任务和已移出任务。
- 当前 UI 文案“包含已移出计划”与后端语义一致（`TasksView.vue:177`）。

#### 问题 4：`includeDeleted` 是否只包含已软删除任务？

**不是。** 同理，它是“是否**包含**已软删除任务”。

- 默认：追加 `isNull(tasks.deletedAt)`，只返回未软删除任务。
- `includeDeleted=true`：不追加该条件，结果同时包含未删除和已软删除任务。
- 当前 UI 文案“包含已软删除”与后端语义一致（`TasksView.vue:178`）。

#### 问题 5：两个条件同时启用时如何处理？

- 两者都为 `true` 时，`deletedAt` 与 `removedFromPlanAt` 两个过滤条件都不追加。
- 结果包含四种组合：
  1. 正常当前计划任务（两者皆空）；
  2. 仅已移出计划（`removedFromPlanAt` 非空、`deletedAt` 空）；
  3. 仅已软删除（`deletedAt` 非空、`removedFromPlanAt` 空）；
  4. 已移出且已软删除（两者皆非空）。
- 其他筛选（goalId / status / priority / plannedDate / keyword）仍继续叠加。

#### 问题 6：是否允许同时出现已移出和已软删除状态？

**允许。** 业务规则明确两者是独立维度，存在“从当前计划移除且软删除”的组合（`docs/06-状态机与业务规则.md:1212–1221`）。任务恢复只清空 `deletedAt`，不会清空 `removedFromPlanAt`（`task-service.ts:210–217`）；重新加入当前计划必须通过 Working Plan 正式提交（`docs/06:1255–1267`）。

#### 问题 7：关键词搜索覆盖哪些字段？

仅覆盖 `tasks.title` 与 `tasks.description`（`task-repository.ts:56–58`）。不覆盖完成标准、目标名称、阶段名称、任务 ID、执行记录内容。关键词由前端 trim（`TasksView.vue:52`）并在 schema 中 trim/限长 200（`packages/schemas/src/index.ts:328`）。

补充：SQL 使用 `LIKE '%' || keyword || '%'`，未转义 `%` 与 `_` 通配符；用户输入 `%` 时会匹配所有标题/描述非空记录，`_` 会匹配任意单字符。这是后端现状，Phase 4 不应擅自改语义；如需修复应作为独立后端事项（见 §19）。

#### 问题 8：排序规则是什么？

`ORDER BY tasks.updatedAt DESC`，没有次级排序键，也没有 `sortBy/sortOrder` 参数（`task-repository.ts:61–68`）。`updatedAt` 在任务正式计划提交、运行时属性更新、生命周期操作、软删除、恢复时都会更新。

风险：同一事务中批量插入的任务可能拥有完全相同的 `updatedAt`；SQL 仅指定 `updatedAt DESC` 时，相同键值的相对顺序不稳定，跨页可能出现重复或遗漏（见 §14 R06）。

#### 问题 9：分页参数、默认值及分页元数据是什么？

- `page` 默认 1，最小 1。
- `pageSize` 默认 20，最小 1，最大 200（`packages/schemas/src/index.ts:306–309`）。
- 响应 `meta.pagination` 包含 `page`、`pageSize`、`total`、`totalPages`（`task-service.ts:51–56`）。
- `total` 是在分页前、按同一 `where` 条件统计的匹配总数（`task-repository.ts:60`）。
- `totalPages = Math.max(1, Math.ceil(total / pageSize))`，因此 `total=0` 时仍为 1。

#### 问题 10：最近执行记录的实际返回口径是什么？

`TaskService.listTasks()` 对每个任务调用 `repos.executions.findLatestByTask(task.id)`（`task-service.ts:33–47`）：

- 仅取未软删除的执行记录（`isNull(executionRecords.deletedAt)`）；
- 按 `createdAt DESC` 取 1 条（`execution-repository.ts:124–132`）；
- 不区分 `PENDING` / `CONFIRMED`，也不按 `recordDate` 排序；
- 返回 `id`、`status`、`result`（经 `storedResultToApi` 转换）、`recordDate`（`actualDate ?? plannedDate`）；
- 没有记录时 `latestExecution = null`。

因此：

- “最近”是**最近创建**的一条未删除记录，不一定是记录日期最近的一条；
- 它只是**单条最近执行记录**，不是全部执行历史；
- `PENDING` 记录也可能成为“最近执行记录”，此时 `result` 通常为 `null`，前端显示“待确认 / 尚未留下结果”；
- 单次执行结果 100% 不代表任务生命周期完成。

#### 问题 11：已删除任务恢复后，哪些字段会发生变化？

`TaskService.restore()`（`task-service.ts:210–217`）：

- 若 `deletedAt` 非空：仅将 `deletedAt` 置为 `null`，并将 `updatedAt` 置为当前时间；
- 不修改 `status`、`removedFromPlanAt`、`priority`、`estimatedDuration`、`plannedDate`、`plannedTime`、`goalId`、`phaseId`；
- 不删除或修改 `ExecutionRecord`、`Feedback`、`taskSnapshot`；
- 不重建任务 ID；
- 若任务同时是“已移出计划”，恢复后仍为已移出状态，默认列表仍不会显示它，除非勾选“包含已移出计划”；
- 因为 `updatedAt` 变化，恢复后的任务会按默认 `updatedAt DESC` 排到更靠前的位置。

#### 问题 12：当前任务列表是否存在数据遗漏、重复或查询语义不一致？

**未发现单次响应内同一任务重复返回的代码路径**：`TaskRepository.list()` 只查 `tasks` 单表，没有 join 放大；`total` 与 `rows` 使用同一 `where`（`task-repository.ts:59–69`）。

但存在以下范围/语义缺口：

1. **父级可用性缺口**：任务查询不 join `goals` / `phases`，也不按父级 `deletedAt` 过滤。已软删除目标下的任务、已软删除阶段下的任务，只要任务自身未删除且未移出计划，仍会出现在默认列表。`TaskService.listTasks()` 用 `goals.listAll()` / `phases.listAll()` 取名称（第 31–38 行），因此仍能显示目标名/阶段名，但目标详情/阶段详情接口默认会 404（见 §6.5）。
2. **`phaseId` 能力未使用**：API 支持按阶段筛选，前端没有阶段筛选控件，也没有发送 `phaseId`。
3. **关键词范围有限**：不搜索完成标准、目标名、阶段名；不转义 LIKE 通配符。
4. **排序不稳定**：只有 `updatedAt DESC`，无 tie-breaker。
5. **无“未安排”筛选**：`plannedDate` 只能精确匹配某一天，无法筛选“尚未安排”的任务；API 也不支持。
6. **无多状态筛选**：`status` 只能选单一状态，无法一次筛选“未结束任务”（TODO + IN_PROGRESS + PAUSED）。
7. **N+1 查询观察（后端性能）**：`listTasks()` 对每条任务调用一次 `findLatestByTask`（第 33–47 行）；`/goals?pageSize=200` 的 `listGoals()` 也会对每个目标读取阶段和任务（`plan-service.ts:311–330`）。当前页 20 条时可接受，但 pageSize 增大或数据量增大时是性能观察项，不属于 Phase 4 前端改造范围。

### 6.3 默认列表范围矩阵

默认请求：`page=1&pageSize=20`，不带 `status`、`includeRemoved`、`includeDeleted`、`goalId`、`phaseId`、`priority`、`plannedDate`、`keyword`。

| 任务状态 | 默认是否返回 | 说明 |
| --- | --- | --- |
| 当前计划 + 未软删除 + TODO | 是 | 正常待执行 |
| 当前计划 + 未软删除 + IN_PROGRESS | 是 | 进行中 |
| 当前计划 + 未软删除 + PAUSED | 是 | 已暂停 |
| 当前计划 + 未软删除 + COMPLETED | **是** | 默认未排除已完成 |
| 当前计划 + 未软删除 + CANCELLED | **是** | 默认未排除已取消；取消是生命周期状态，不是移出/删除 |
| 已移出当前计划（`removedFromPlanAt` 非空） | 否 | 需 `includeRemoved=true` |
| 已软删除（`deletedAt` 非空） | 否 | 需 `includeDeleted=true` |
| 已移出且已软删除 | 否 | 需同时开启两个参数 |
| 所属目标已软删除，但任务自身未删除/未移出 | **是** | 任务查询不检查目标 `deletedAt`；目标链接可能 404 |
| 所属阶段已软删除，但任务自身未删除/未移出 | **是** | 任务查询不检查阶段 `deletedAt`；阶段链接可能 404 |

**结论：** 当前默认列表不是“所有历史任务”，也不是“仅未完成任务”，而是“当前计划内、未软删除的全部任务（含已完成/已取消）”。页面必须在文案或筛选区明确这一点，不能把默认列表描述成“当前待办”。

### 6.4 响应字段与前端展示映射

`TaskListItem` 字段（`types.ts:97–122`）：

- `Task` 基础字段：`id`、`goalId`、`phaseId`、`title`、`description`、`completionCriteria`、`execution30/60/100`、`plannedDate`、`plannedTime`、`estimatedDuration`、`priority`、`status`、`createdAt`、`updatedAt`、`removedFromPlanAt`、`deletedAt`。
- 列表补充：`goalTitle: string | null`、`phaseName: string | null`、`latestExecution: { id, status, result, recordDate } | null`。

当前卡片未使用：`completionCriteria`（仅在 description 为空时作为回退文本，且未标明是完成标准）、`execution30/60/100`、`createdAt`、`updatedAt`、`goalId`（仅用于拼接链接）、`phaseId`（仅用于判断，未用于链接）。

### 6.5 关键 API 能力缺口：父级可用性

**事实链：**

1. 目标软删除只设置 `goals.deletedAt`，不级联任务（`plan-service.ts:449–457`）。
2. 阶段软删除只设置 `phases.deletedAt`，不级联任务（`phase-service.ts:167–175`）。
3. 任务列表只按任务自身 `deletedAt` / `removedFromPlanAt` 过滤，不检查目标/阶段（`task-repository.ts:49–50`）。
4. 任务列表响应只给 `goalTitle` / `phaseName`，不返回目标/阶段是否已删除（`task-service.ts:31–38`；`types.ts:118–122`）。
5. 目标详情默认对已删除目标返回 404（`plan-service.ts:121–124`）。
6. 阶段详情默认对已删除阶段返回 404（`phase-service.ts:17–20、22–27`）。

**影响：**

- 默认列表可能显示一个任务，其目标已软删除；点击目标链接进入 `/goals/:goalId` 会得到 404。
- 默认列表可能显示一个任务，其阶段已软删除；若按原计划把阶段名改成链接，进入阶段详情会 404。
- 当前阶段名是纯文本（`TasksView.vue:214`），所以阶段 404 尚未暴露；一旦按 UI-001 改为链接，就会产生真实坏链。
- 任务详情 `getTask()` 读取目标/阶段时未过滤 `deletedAt`（`task-service.ts:60–90`），因此任务详情仍可显示已删除父级名称，但父级链接同样可能 404。

**结论：** 在现有 API 下，前端**无法可靠判断**目标/阶段链接是否可访问。要实现 UI-001 “可进入对应目标和阶段”，需要对正常父级提供链接，对不可用父级降级为文本/“关联信息不可用”；这需要后端补充可用性字段，或产品接受“链接可能 404”的现状（不推荐）。该项属于 Phase 4 的 API 前置条件，不能由前端猜测。

---

## 7. 任务列表业务边界

### 7.1 五个必须区分的概念

| 概念 | 字段 / 枚举 | 产生方式 | 对任务列表的影响 | 是否改变历史事实 |
| --- | --- | --- | --- | --- |
| 从当前正式计划移出 | `removedFromPlanAt` | Working Plan 正式提交时任务不在计划中（`plan-service.ts:792–793`）；重新加入时置空（第 770 行） | 默认列表排除；`includeRemoved=true` 时纳入 | 否，保留 ID、状态、执行记录、反馈、快照 |
| 软删除 | `deletedAt` | `DELETE /tasks/:id`（`task-service.ts:200–208`） | 默认列表排除；`includeDeleted=true` 时纳入 | 否，保留历史 |
| 生命周期取消 | `status = CANCELLED` | `POST /tasks/:id/actions {action:'CANCEL'}`（`task-service.ts:183–192`） | **默认列表仍返回**；可用状态筛选 | 否，状态变更本身是正式生命周期事实 |
| 生命周期完成 | `status = COMPLETED` | `POST /tasks/:id/actions {action:'COMPLETE'}`（第 174–182 行） | 默认列表仍返回 | 否 |
| 单次执行结果 | `ExecutionRecord.result`：0/30/60/100/NOT_EXECUTED | 执行记录确认或补录 | 只作为“最近执行记录”展示，不是任务状态 | 否；不能反向改任务生命周期 |

业务规则依据：`docs/06-状态机与业务规则.md:464–473、1192–1306`；UI-001 §6.3、§7.3。

### 7.2 本阶段不可突破的约束

1. **Task 是执行对象，不是执行记录**：一个 Task 可有多条 ExecutionRecord；列表不得把执行记录做成独立任务卡片，不得把最近一次执行结果当成任务生命周期（`types.ts:97–131`；`task-service.ts:69、88`）。
2. **生命周期与执行结果分离**：不得把 30%/60%/100%/0% 映射为 Task 状态；不得因某次执行 100% 显示任务已完成。当前 `StatusBadge` 使用 `task.status`，`latestExecution` 单独展示，方向正确，改造必须保持。
3. **正式定义与运行时属性分离**：标题、描述、所属阶段、完成标准只能通过 Working Plan 修改；优先级、预计耗时属于运行时属性（`PATCH /tasks/:id/runtime`，`task-service.ts:93–103`）；日程通过 `PUT /tasks/:id/schedule`。任务列表不得新增直接编辑正式定义的功能。
4. **稳定 ID 与历史事实**：不得重建 Task ID；移出、软删除、恢复不得修改历史执行事实；前端筛选、排序、分页不得改变业务状态。
5. **数据真实**：不得用当前页条数推导总数；不得把最近执行当成全部历史；不得虚构完成度、依赖、执行模式或安排信息；缺失时显示空值或“尚未安排/暂无”。
6. **不新增生命周期操作**：任务列表当前只有“恢复”和“查看任务”，没有开始/暂停/完成/取消；本阶段不得新增这些操作，除非原始规范明确授权且产品负责人确认（UI-001 任务中心验收只要求不修改生命周期规则，未要求在列表执行生命周期操作）。
7. **不新增批量操作**：当前没有任务批量接口；UI-001 未要求；不得默认增加批量恢复/批量生命周期操作。
8. **执行模式按 C-01 暂缓**：当前 `Task` 无 `executionMode`；不得展示或筛选 once/daily/weekly（`FRONTEND_IMPLEMENTATION_PLAN.md:46`）。

### 7.3 与 TaskDetail / PhaseDetail 的职责边界

- **TaskDetail** 已承担：完整定义、30/60/100 执行要求、整体完成标准、所属关系、依赖、执行历史、反馈、生命周期操作、运行时属性、日程安排（`TaskDetailView.vue:284–430`）。任务列表不应重复这些内容，只保留识别、上下文、安排、最近执行摘要、恢复/查看。
- **PhaseDetail** 已承担：阶段验收标准/证据/历史、阶段任务列表、阶段生命周期操作（`PhaseDetailView.vue:145–250`）。任务列表不承担阶段验收或阶段级执行情况。
- **GoalDetail** 已承担 Goal → Phase → Task 层级树（`GoalDetailView.vue:526`）。任务中心是跨目标查询入口，不复制 GoalDetail 的树形展开/阶段操作。

---

## 8. 当前 UI 问题及源码证据

### 8.1 问题清单

| 编号 | 问题 | 源码证据 | 影响 | 严重程度 |
| --- | --- | --- | --- | --- |
| U01 | 缺少按目标/按阶段分组视图，只有单一列表 | `TasksView.vue:198–236`；UI-001 §7.2（721–760 行） | 不满足原始任务中心三视图要求，跨目标/阶段浏览弱 | 高（相对原始规范） |
| U02 | 阶段名是纯文本，不可进入阶段；目标链接在父级软删除时可能 404 | `TasksView.vue:213–214`；`types.ts:118–122`；`task-service.ts:31–38`；`plan-service.ts:121–124`；`phase-service.ts:17–20` | 不满足“可进入对应目标和阶段”；坏链风险 | 高 |
| U03 | 任务 ID 展示在卡片头部，对普通用户价值低 | `TasksView.vue:208`（`task.id.slice(0, 12)`） | 占用视觉空间，增加噪声；技术标识对识别任务帮助有限 | 中 |
| U04 | 卡片信息密度偏高，最近执行与生命周期 badge 分居两侧且权重较高 | `TasksView.vue:201–234、355–377` | 扫描成本高；100% 结果易被误读为任务完成 | 中 |
| U05 | 描述为空时直接拼接完成标准，但未标明来源 | `TasksView.vue:211`（`task.description || task.completionCriteria.join('；')`） | 用户可能把完成标准当成“任务内容”；信息语义不准确 | 中 |
| U06 | 筛选触发方式混杂，未提交关键词/日期会被自动筛选顺带应用 | `TasksView.vue:86–89、122–125、50–58` | 用户看到的结果与预期筛选条件不一致 | 高 |
| U07 | 清空筛选可能触发重复请求 | `TasksView.vue:91–101、122–125` | 重复请求、加载闪烁、竞态窗口 | 中 |
| U08 | 无请求序号/取消/防抖，旧响应可覆盖新结果 | `TasksView.vue:62–75`；`client.ts:34–39、87–88` 支持 signal 但未用 | 快速切换筛选时列表与分页可能回退到旧条件 | 高 |
| U09 | 目标筛选固定 200 条且失败静默 | `TasksView.vue:77–84`；`packages/schemas/src/index.ts:308` | 目标多时选项缺失；失败时用户无感知 | 中 |
| U10 | 无 URL 同步，刷新丢失筛选/页码 | `TasksView.vue` 无 `useRoute`/`router.replace`；全文 1–422 行 | 无法分享、刷新回到默认 | 中 |
| U11 | 当前页超出总页数时显示空状态而非回退 | `TasksView.vue:68–69、188–196、238–242`；`task-service.ts:51–56` | “第 3/2 页 · 共 N 项”与空列表并存，误导 | 中 |
| U12 | 空白关键词导致 `hasFilters` 为真但请求未带关键词 | `TasksView.vue:46–48、52` | 空状态/清除按钮与实际查询不一致 | 低 |
| U13 | 长标题/长描述/长目标名缺少 `overflow-wrap` 保护 | `TasksView.vue:314–342`（无 overflow-wrap）；`main.css:192–206` 页面标题有 balance 但无 anywhere | 超长无空格字符串可能横向溢出；需浏览器验证 | 中（待验证） |
| U14 | 分页容器是 `div aria-label` 而非 `nav`；任务卡标题不是标题元素 | `TasksView.vue:198、210、238` | 屏幕阅读器地标/标题导航弱于最佳实践 | 低 |
| U15 | 恢复成功提示未说明“不会改变计划归属/生命周期” | `TasksView.vue:107`；对比 `TaskDetailView.vue:208` | 已移出且已删除的任务恢复后仍不在默认列表，用户困惑 | 中 |
| U16 | 页面标题“下一步具体要做什么？”偏行动推荐，与历史/已删除查询范围不完全一致 | `TasksView.vue:135`；E2E 断言 `app.spec.ts:374`、`overview.spec.ts:216` | 语义偏差；但标题被测试锁定，改动需同步 | 低（需产品确认） |

### 8.2 应保留的优点

- 使用 `PageHeader`、`StatusBadge`、`EmptyState`、`ErrorBlock`、`LoadingBlock` 等共享组件，风格与 Phase 1/2/3 一致。
- 状态、优先级、移出、删除均用文字 badge，不只靠颜色。
- 目标可点击；阶段无阶段时显示“无阶段”。
- 计划日期为空显示“尚未安排”，未虚构安排。
- 最近执行只显示单条摘要，没有伪装成执行历史。
- 恢复仅对已删除任务显示，不提供额外生命周期操作。
- 空状态区分“无任务”和“无筛选结果”，并提供入口。
- 未展示执行模式，符合 C-01。

---

## 9. 至少两种 UI 改造方案比较

### 方案 A：保留卡片列表，做局部精修

**做法：**

- 保留当前 `article.task-card` 双栏卡片。
- 调整 badge/标题/上下文的视觉顺序；任务 ID 弱化或移除；阶段名改为链接（需解决父级可用性问题）。
- 修复筛选触发、竞态、分页、空状态；保留单一列表，不新增三视图。
- 移动端继续 760px 以下堆叠。

**优点：**

- 改动面最小，回归风险低；现有用户视觉习惯延续。
- 不需要新增分组组件，测试成本低。
- 卡片适合承载描述、目标、阶段、日期、时长、最近执行等较多信息。

**缺点：**

- 不满足 UI-001 §7.2 的三视图要求；若产品坚持原始规范，仍需二次改造。
- 卡片信息密度高，长列表扫描效率不如紧凑行。
- 双栏固定 12rem 侧栏在 768–1024px 内容区仍偏挤；移动端仍偏长。
- 无法解决“按目标/阶段集中查看”的核心任务中心诉求。

**适用：** 产品明确将 Phase 4 缩小为“只优化现有全部任务列表”，且接受三视图延后。

### 方案 B：紧凑列表 + 三视图（全部 / 按目标 / 按阶段）（推荐）

**做法：**

- 页面顶部保留 `PageHeader`；下方为工具栏（视图切换、结果计数）。
- 列表使用紧凑行（桌面横向多列/分区，移动端堆叠），标题为第一视觉层级，状态/优先级/上下文/日期为次级，最近执行独立弱化区。
- 三视图共用同一 `items` 数组派生：
  - 全部：平铺列表；
  - 按目标：按 `goalId` 分组，组头目标名链接 + 本页计数，组内可按阶段再分小节；
  - 按阶段：按 `goalId + phaseId` 分组，组头“目标名 / 阶段名（或无阶段）”+ 本页计数。
- 所有分组明确标注“当前页按…分组 · 第 x/y 页 · 共 N 项”，组头计数标“本页 x 项”，不冒充全量。
- 保留服务端分页、全部筛选、恢复、查看任务；不新增生命周期操作。
- 修复筛选触发、竞态、页码回退、目标选项失败提示。
- 移动端将高级筛选折叠（关键词与已选条件摘要保留）。

**优点：**

- 满足 UI-001 任务中心核心验收：全部/按目标/按阶段、显示目标/阶段、可进入、不修改生命周期。
- 紧凑行更适合快速扫描；三视图共享数据，无额外请求、无数据副本。
- 与 B-08 安全默认完全一致，不需要后端分组接口。
- 可保留当前卡片的信息完整性，只是重排层级。

**缺点：**

- 新增视图状态、分组派生与组件，改动面大于方案 A。
- 需要新增单测与 E2E；现有 `/tasks` H1 断言需保持或同步更新。
- 阶段/目标链接受父级可用性 API 缺口影响，需产品确认降级策略。
- 分组视图的“当前页”范围必须清晰标注，否则用户可能误读为全量分组。

**适用：** 按 UI-001 与实施计划推进 Phase 4 任务中心。

### 方案 C：数据表格布局

**做法：**

- 使用 `<table>` 展示任务名称、目标、阶段、状态、优先级、计划日期、最近执行、操作。
- 桌面端按列扫描；移动端横向滚动或卡片化降级。

**优点：**

- 桌面端信息密度最高，字段对齐，适合大量任务对比。
- 列语义清晰，便于未来增加排序表头。

**缺点：**

- 移动端不友好，横向滚动违反 UI-001 “无横向滚动”要求，需额外卡片降级。
- 长标题/长目标名在单元格内易挤压；操作列按钮空间紧张。
- 当前后端不支持多列排序，表头排序会误导。
- 视觉上偏管理系统，与 Action OS 现有卡片/列表语言差异较大。
- 仍需额外实现分组视图，表格本身不能替代三视图。

**适用：** 不作为 Phase 4 主方案；可作为未来桌面端“紧凑表格视图”选项，但需单独设计移动端降级与排序能力。

### 9.1 方案对比

| 维度 | 方案 A 卡片精修 | 方案 B 紧凑列表 + 三视图 | 方案 C 表格 |
| --- | --- | --- | --- |
| 满足 UI-001 三视图 | 否 | 是 | 需另加分组，不直接满足 |
| 快速扫描 | 中 | 高 | 高（桌面） |
| 移动端 | 中 | 高（堆叠） | 低（需降级） |
| 改动/回归风险 | 低 | 中 | 高 |
| 是否需要后端改动 | 基本不需要 | 基本不需要（父级可用性除外） | 排序/分组可能需后端 |
| 与 Phase 3 组件关系 | 不直接复用 | 复用共享小组件，不复用树组件 | 不直接复用 |
| 推荐度 | 备选（范围缩小） | **推荐** | 不推荐 |

---

## 10. 推荐 UI 方案

推荐 **方案 B：紧凑列表 + 三视图**。以下为 TasksView 的目标信息架构；具体视觉细节需在实施后通过浏览器截图/多视口验收确认。

### 10.1 页面骨架

```text
PageHeader
  eyebrow: Tasks / 任务
  title: 保留现有标题（或经产品确认后调整）
  description: 说明任务中心范围 + 正式定义修改入口
  actions: 前往目标与 Working Plan

工具栏
  [全部任务] [按目标] [按阶段]   （segmented，aria-pressed）
  共 N 项 · 当前页 x 项 · 按最近更新排序（口径说明）

筛选区
  [关键词............] [生命周期] [优先级] [安排日期]
  [所属目标] [ ] 包含已移出计划  [ ] 包含已软删除
  [筛选] [清除]
  已选条件摘要（可选，移动端尤其需要）

内容区
  Loading / Error / Empty / 列表
  分组视图顶部提示：当前页按…分组 · 第 x/y 页 · 共 N 项

分页
  [上一页] 第 x / y 页 · 共 N 项 [下一页]
```

### 10.2 信息优先级

| 信息 | 建议位置/权重 | 理由 |
| --- | --- | --- |
| 任务标题 | 第一视觉层级，链接到详情 | 主要识别信息（UI-001 §7.3） |
| 生命周期状态 | 标题旁 badge，始终可见 | 任务状态必须清晰，且与执行结果分离 |
| 所属目标 / 阶段 | 标题下方上下文行，目标/阶段可点击（可用时） | UI-001 要求突出所属关系，可进入对应页面 |
| 计划日期/时间 | 上下文行或独立日期区，未安排显示“尚未安排” | 执行安排是任务列表的核心运行时信息 |
| 优先级 | 次级 badge；高优先级可轻微强调但不抢标题 | UI-001 建议字段；不应压过状态/日期 |
| 预计时长 | 辅助信息，有值才显示 | 运行时属性，非识别主信息 |
| 最近执行 | 独立弱化区，标题明确“最近一次执行（单次）”，显示结果/状态/日期 | 满足 UI-001“最近执行”，同时避免误读为任务完成度 |
| 描述 / 完成标准 | 1–2 行摘要；若回退到完成标准，必须标明“完成标准：” | 帮助识别，不承载全部定义 |
| 移出/删除标记 | 标题上方或状态旁 badge；行样式弱化/警示 | 区分计划归属与软删除 |
| 任务 ID | **从列表卡片移除**，保留在任务详情 | 普通用户识别价值低；详情已有完整 ID（`TaskDetailView.vue:269、312`） |
| 操作 | 主操作“查看任务”；已删除时显示“恢复任务” | 不新增生命周期操作 |

### 10.3 行/卡片布局

**桌面端（≥761px）：**

```text
[状态 badge] [优先级] [已移出/已删除 badge]         [计划日期/时间] [预计时长]
任务标题（链接）
所属目标（链接） / 所属阶段（链接或降级文本）
描述或“完成标准：…” 摘要（1 行截断）
[最近一次执行（单次）：结果 · 状态 · 日期]                 [恢复任务] [查看任务]
```

说明：

- 使用单列主区 + 右侧元信息区，但不要固定 12rem 侧栏压窄主区；可用 CSS Grid `minmax(0,1fr) auto`，窄桌面自动换行。
- 最近执行放在底部独立行，使用分隔线/弱化背景与生命周期 badge 明确区分；不要用大号主色 `strong` 与状态 badge 争夺注意力。
- 长标题 `overflow-wrap:anywhere`；描述 `line-clamp` 1–2 行；目标/阶段文本 `min-width:0`。

**移动端（≤760px）：**

```text
[状态] [优先级] [移出/删除]
任务标题
目标 / 阶段
计划日期 · 时长
描述摘要（最多 2 行）
最近一次执行：结果 · 日期
[恢复任务] [查看任务]（≥44px 高）
```

- 单列堆叠；操作按钮可换行但不得溢出。
- 筛选区：关键词、状态、已选条件摘要常显；其余筛选项折叠到“更多筛选”（需产品确认，见 §15 Q3 说明）。若不折叠，至少保证首屏能看到列表开头。

### 10.4 三视图

- `viewMode: 'all' | 'goal' | 'phase'`，默认 `all`。
- 三视图共用同一 `items` 与 `pagination`，不额外请求、不复制数据。
- **按目标分组：**
  - 按 `goalId` 分组，组顺序按当前页首次出现顺序（或按目标名排序，需产品确认；不重新请求）。
  - 组头：目标名称链接（若可用）+ “本页 x 项”。
  - 组内可按 `phaseId` 再分小节：阶段名 + 本页 x 项；无阶段任务放“无阶段”小节。
- **按阶段分组：**
  - 按 `goalId + phaseId` 分组，避免不同目标同名阶段合并。
  - 组头：“目标名 / 阶段名”或“目标名 / 无阶段”+ “本页 x 项”。
  - 不推导阶段状态 badge（`TaskListItem` 没有阶段状态），不虚构。
- 分组视图顶部提示：`当前页按目标分组 · 第 x/y 页 · 共 N 项`。
- 空分组不渲染；当前页无数据时显示统一空状态。
- 切换视图不重置筛选、不重新请求；翻页后基于新页重新派生。
- 若产品不接受三视图，则至少保留“全部”视图并把分组组件作为可选能力，避免一次性引入过多状态。

### 10.5 状态样式

| 状态 | 视觉 | 说明 |
| --- | --- | --- |
| 正常当前计划 | 正常卡片/行 | 无额外标记 |
| 已移出计划 | 左侧警示边/“已移出当前计划” badge | 不用删除样式；可配合 `includeRemoved` 筛选 |
| 已软删除 | 虚线边框/浅背景/“已软删除 · 可恢复” badge | 恢复按钮可见 |
| 已移出且已软删除 | 同时显示两个 badge；删除样式优先 | 恢复后仍为已移出；提示文案需说明 |
| 已完成 / 已取消 | 生命周期 badge 文案 | 默认列表仍包含；不要误标为已删除/已移出 |

### 10.6 空、错误、加载与分页

- **加载：** 保留 `LoadingBlock`；列表区域可加 `aria-busy="true"`。
- **错误：** 保留 `ErrorBlock` + 重试；重试保留筛选条件。
- **空（无筛选）：** “还没有任务”，说明正式定义在 Working Plan 创建并提交；提供“前往目标创建任务定义”。
- **空（有筛选）：** “没有符合筛选条件的任务”；提供“清除全部筛选”；若 `total > 0 && page > totalPages`，显示“当前页已超出范围，数据可能已变化”并提供“回到第 1 页/最后一页”，不要伪装成筛选无结果。
- **分页：** 保留上一页/下一页与“第 x / y 页 · 共 N 项”；使用 `<nav aria-label="任务分页">`；筛选变化重置 `page=1`；恢复后若当前页失效，自动回退到有效页并重载一次。
- **排序：** 不新增前端排序选择器（只能排当前页，会误导）；在工具栏标注“按最近更新排序”，排序能力调整留待后端授权（见 §15 Q5）。

### 10.7 明确不做

- 不在任务列表增加开始/暂停/恢复执行/完成/取消等生命周期操作（“恢复任务”仅指软删除恢复，文案必须与“恢复执行”区分）。
- 不增加直接编辑标题/描述/完成标准/所属关系的入口。
- 不增加批量操作。
- 不展示执行模式、完成度百分比、依赖图、执行历史全量列表。
- 不修改任务 ID、不改历史记录、不因展示改变任务状态。

---

## 11. 推荐组件结构和职责划分

### 11.1 推荐结构

| 文件 | 类型 | 职责 | 是否请求 API |
| --- | --- | --- | --- |
| `apps/web/src/modules/tasks/TasksView.vue` | 修改 | 页面编排：状态、筛选、视图切换、分页、恢复、URL 同步；组合子组件 | 是（唯一数据入口） |
| `apps/web/src/modules/tasks/tasksModel.ts` | 新增 | 纯函数：查询参数构造、筛选默认值/校验、当前页分组（按目标/按阶段）、显示摘要（描述回退、日期文本）、分页回退判断 | 否 |
| `apps/web/src/modules/tasks/components/TaskFilterBar.vue` | 新增（推荐） | 受控筛选表单：接收 filters/goals/loading，emit `update:*`、`submit`、`clear`；不请求数据 | 否 |
| `apps/web/src/modules/tasks/components/TaskListItem.vue` | 新增（推荐） | 单条任务展示：标题、状态、上下文、日期、最近执行、恢复/查看；emit `restore`；不请求数据 | 否 |
| `apps/web/src/modules/tasks/components/TaskGroupList.vue` | 新增（可选） | 按目标/按阶段分组渲染，接收 groups 与 slot；仅当分组逻辑在两个视图复用且模板明显膨胀时抽取 | 否 |
| `apps/web/src/modules/tasks/tasksModel.spec.ts` | 新增 | 纯函数单测 | 否 |
| `apps/web/src/modules/tasks/components/TaskListItem.spec.ts` | 新增 | 展示/事件/边界单测 | 否 |
| `apps/web/src/modules/tasks/components/TaskFilterBar.spec.ts` | 新增（若拆组件） | 表单事件/无障碍单测 | 否 |
| `apps/web/src/modules/tasks/TasksView.spec.ts` | 新增（可选） | 页面级状态/竞态/空状态单测（mock api） | mock |
| `tests/e2e/tasks.spec.ts` | 新增 | 任务中心 E2E | 真实服务 |

**不强制拆分：** 若实施时 `TasksView.vue` 仍保持可读（例如 <600 行），`TaskFilterBar` / `TaskGroupList` 可先内联，仅抽出 `TaskListItem` 与 `tasksModel.ts`，避免为了组件化而过度设计。组件拆分以“单一职责、可单测、不请求数据”为准，不以文件数量为目标。

### 11.2 组件职责边界

- `TasksView.vue` 负责：
  - 拥有 `filters`、`appliedFilters`、`pagination`、`viewMode`、`items`、`goals`、`loading`、`error`、`restoringId`。
  - 发起 `/tasks`、`/goals` 请求；维护请求序号/取消；处理恢复。
  - 决定空/错/加载状态与分页回退。
- `tasksModel.ts` 负责：
  - `buildTaskQuery(filters, pagination)`：只做参数序列化，不改变语义。
  - `groupByGoal(items)` / `groupByPhase(items)`：只基于当前页数组，保留原始顺序；组内不重排任务（除非产品确认）。
  - `normalizeFilters` / `filtersToQuery` / `queryToFilters`：URL 同步（若批准）。
  - `isPageOutOfRange(items, pagination)`：`total > 0 && items.length === 0 && page > totalPages`。
- `TaskListItem.vue` 负责：
  - 纯展示 + `restore` 事件；不调用 API；链接使用 `routes` helper（`routes.taskDetail`、`routes.goalDetail`、`routes.phaseDetail`）。
  - 对 `goalTitle === null` / `phaseName === null` 做降级文本；对父级可用性缺口不自行猜测。
- `TaskFilterBar.vue` 负责：
  - 表单控件与 `label for` 关联；提交/清除事件；不直接改页码或发请求。

### 11.3 与 Phase 3 组件的复用判断

| 组件 | 是否直接复用 | 理由 |
| --- | --- | --- |
| `PageHeader` | 是 | 已有页面头；当前已使用（`TasksView.vue:133`） |
| `StatusBadge` | 是 | 生命周期 badge；当前已使用 |
| `EmptyState` / `ErrorBlock` / `LoadingBlock` | 是 | 当前已使用，保持 |
| `ContextBreadcrumb` / `RelatedObjectLinks` | 否（任务列表） | 任务列表不是详情页；卡片内目标/阶段链接已足够；不为了复用增加面包屑 |
| `GoalHierarchyTree` | 否 | 绑定 `goalId` 与“当前正式计划层级”语义（`GoalHierarchyTree.vue:62、67`），不支持跨目标、已移出/已删除筛选、最近执行、恢复 |
| `TaskTreeNode` | 否（直接复用） | 类型要求 `HierarchyTask = GoalOverview['tasks'][number]`（`hierarchyModel.ts:3–4`），`TaskListItem` 缺少 `dependencyCount`；模板只展示标题/状态/描述/优先级/计划/阶段（`TaskTreeNode.vue:32–48`），无目标名、最近执行、恢复 |
| `groupHierarchy` | 否（直接复用） | 依赖 `GoalOverview` 的 phases + tasks，按阶段分组；任务中心需要跨目标按 goalId/phaseId 分组，语义不同 |
| `routes` helper | 是 | 当前 TasksView 仍在模板中手写 `/tasks/${id}`、`/goals/${goalId}`（第 210、213 行）；改造时应统一使用 `routes.taskDetail` / `routes.goalDetail` / `routes.phaseDetail` |

**结论：** 不强行复用 Phase 3 树组件；只复用通用展示组件与路由 helper。若未来 Phase 4 需要“目标/阶段上下文行”的统一视觉，可评估抽取小型 `TaskContextLinks`，但本阶段不必。

---

## 12. 推荐交互流程

### 12.1 初始化

1. 若批准 URL 同步：从 `route.query` 读取 `view`、筛选、`page`，校验非法值（非法枚举回退默认，页码非法回退 1）。
2. 并行请求 `/tasks` 与 `/goals?pageSize=200&includeDeleted=true`。
3. `/tasks` 成功：写入 `items` 与 `pagination`；若 `page > totalPages && total > 0`，回退到 `totalPages` 并重载一次（避免死循环，最多一次）。
4. `/goals` 失败：不阻塞列表；在目标筛选旁显示轻量提示“目标选项加载失败”+ 重试按钮，而不是静默空选项。
5. 加载期间列表区域显示 `LoadingBlock`；筛选栏可保留但控件可禁用或允许输入，避免重复提交（推荐允许输入但不自动请求，提交时合并）。

### 12.2 筛选交互（推荐保留现有习惯，但隔离草稿/已应用）

推荐采用 **“自动筛选即时 + 关键词/日期提交”** 的兼容方案（对应 §15 Q3 推荐 C）：

- 维护两份状态：
  - `draftFilters`：表单绑定值（keyword、plannedDate 等）。
  - `appliedFilters`：实际请求值。
- 目标 / 生命周期 / 优先级 / 移出 / 删除变化：
  - 立即更新 `appliedFilters` 对应字段（以及 `draftFilters` 以保持表单同步）；
  - 关键词/日期使用**最近一次提交的 `appliedFilters` 值**，不读取尚未提交的草稿；
  - 重置 `page=1`，触发查询（可加 150–200ms 合并，避免连续切换产生多次请求）。
- 关键词 / 日期：
  - 仅在点击“筛选”或回车提交时，将草稿写入 `appliedFilters`，重置 `page=1`，触发查询。
  - 若产品选择“全部即时”，则关键词需 300ms 防抖，日期变更即时。
- 清除：
  - 同时清空 `draftFilters` 与 `appliedFilters`，重置 `page=1`，只触发**一次**查询。
  - 不再依赖 `watch` 额外触发；可用显式调用 + 标志位/统一 `applyFilters` 管道避免重复。
- 请求竞态：
  - 每次查询递增 `latestRequestId`；响应返回时若 `requestId !== latestRequestId` 则丢弃。
  - 同时用 `AbortController` 取消上一个 `/tasks` 请求；`api.get` 已支持 `signal`（`client.ts:34–39、87–88`）。
  - `loading` 只由最新请求的 `finally` 关闭。
- 空白关键词：
  - `hasFilters` 使用 trim 后的值判断；`appliedFilters.keyword` 统一 trim。

### 12.3 分页

1. 点击上一页/下一页：边界检查（`page < 1 || page > totalPages` 直接返回）。
2. 设置 `page`，保留 `appliedFilters`，发起查询。
3. 响应后若 `items.length === 0 && total > 0 && page > totalPages`：
   - 自动将 `page` 设为 `totalPages`，重载一次；
   - 若仍为空，显示“当前页暂无数据”+ 回到第 1 页。
4. 筛选变化始终重置 `page=1`。
5. 切换视图不改变 `page`、不重新请求。

### 12.4 恢复任务

1. 仅对 `task.deletedAt` 非空的任务显示“恢复任务”。
2. 点击后设置 `restoringId = task.id`，按钮禁用并显示 spinner；其他任务恢复按钮可保持可用，但建议同一时间只允许一个恢复（`if (restoringId) return`）以避免并行状态复杂化（需产品确认，非必须）。
3. `POST /tasks/:id/restore` 成功：
   - 提示文案建议与 TaskDetail 对齐：`已恢复任务「…」。不会自动修改它的计划归属或生命周期状态；历史执行记录与快照保持不变。`
   - 重新加载当前页，保留筛选。
   - 若恢复后任务不再满足当前筛选（例如“已移出且已删除”任务在未勾选 `includeRemoved` 时恢复），当前页可能变空；按 §12.3 处理页码回退。
4. 失败：保留当前列表，`app.notify(errorMessage(e), 'error')`，不改变任何任务状态。
5. 不新增确认弹窗（恢复是低风险可逆操作）；若产品要求确认，需单独确认文案与交互。

### 12.5 任务详情与上下文导航

- 任务标题与“查看任务”按钮 → `routes.taskDetail(task.id)`。
- 目标名 → `routes.goalDetail(task.goalId)`（仅当目标可用；若 API 提供 `goalDeletedAt`/`goalAvailable` 则据此降级）。
- 阶段名：
  - `phaseId` 为空 → 文本“无阶段”；
  - `phaseId` 存在且阶段可用 → `routes.phaseDetail(task.goalId, task.phaseId)`；
  - 阶段已软删除/不可用 → 文本 + “阶段不可用”说明，不渲染坏链。
- 不新增任务生命周期按钮；不在列表打开编辑表单。

### 12.6 URL 同步（若产品批准）

- 使用 `router.replace`（避免每次筛选产生历史堆积），仅在状态变化后写入。
- 只写入非默认值：`view`（非 all）、`keyword`、`goalId`、`status`、`priority`、`plannedDate`、`includeRemoved=1`、`includeDeleted=1`、`page`（>1）。
- 初始化时从 `route.query` 读取并校验；监听 `route.query` 时避免与本地状态互相触发死循环（比较规范化后的值）。
- 刷新页面后保留筛选/视图/页码；若页码失效，按 §12.3 回退。
- 若产品不批准 URL 同步，则保持纯组件状态，但需在报告中记录“刷新丢失筛选”为已知限制。

### 12.7 错误与重试

- 列表请求失败：`ErrorBlock` + 重试；重试使用当前 `appliedFilters` 与 `page`。
- 目标选项失败：局部提示 + 重试 `loadGoals`，不影响任务列表。
- 恢复失败：toast + 保持列表；不将按钮永久禁用。
- 快速切换导致旧请求失败：若请求已被取消/过期，不显示错误（避免旧请求的失败覆盖新结果）。

---

## 13. 响应式与可访问性分析

> 以下为源码静态分析与待验证清单；**未进行浏览器截图或人工视觉验收**，不能据此声称视觉验收通过。

### 13.1 视口分析

| 视口 | 布局现状（源码推断） | 主要风险 | 验证要求 |
| --- | --- | --- | --- |
| 1440px | 侧边栏 252px（`AppLayout.vue:40`），内容区最大 1480px，左右 padding 约 2.75rem；卡片双栏，侧栏 12rem | 信息密度高；筛选栏多字段换行 | 截图检查层级、首屏可见任务数、无溢出 |
| 1024px | 侧边栏仍显示（断点 960，`AppLayout.vue:533`），内容区约 700px 宽；卡片仍双栏 | 主区被 12rem 侧栏压窄；长标题/长目标名拥挤 | 检查卡片主区宽度、按钮是否换行、无溢出 |
| 768px | 侧边栏隐藏，移动顶栏 + 底部导航；内容区约 720px；卡片仍双栏（断点 760，`TasksView.vue:401`） | 768 刚好在 760 之上，仍是双栏；`btn-sm` 仍为 36px（`main.css:471–476`，720 以下才 44px） | 检查双栏是否拥挤、按钮触控高度 |
| 390px | 侧边栏隐藏；内容宽约 358px；卡片在 ≤760 堆叠为单列（`TasksView.vue:401–420`） | 筛选栏纵向很长；任务侧栏横向排列可能拥挤；按钮换行 | 截图检查首屏、筛选高度、按钮不溢出 |
| 375px | 内容宽约 343px；卡片单列 | 同上；长目标名/长标题可能挤压 | 同上 |
| 长文本 | 标题/描述/上下文无 `overflow-wrap:anywhere`（`TasksView.vue:314–342`） | 超长无空格英文/URL 可能横向溢出 | 构造 200+ 字符无空格标题/目标名/阶段名测试 |

### 13.2 当前样式的具体风险点

1. **卡片双栏固定侧栏**：`.task-side { flex: 0 0 12rem; border-left: ... }`（`TasksView.vue:355–364`）。在 768–1024px 内容区，主区可用宽度有限；长标题可能频繁折行。
2. **移动端侧栏横向排列**：`@media (max-width:760px) .task-side { flex-direction: row; align-items:center; ... }`（第 407–415 行）。`last-result` 与 `task-actions` 并排；375/390 下两个按钮 + 最近执行可能接近或超过可用宽度，需实测。`.task-actions` 允许换行（第 384–389 行），但 `task-side` 本身不换行。
3. **筛选栏高度**：`.filter-bar` 允许换行（`main.css:800–813`），移动端 5 个字段 + 2 个复选 + 按钮会纵向堆叠，可能占用大量首屏高度；当前没有折叠机制。
4. **长文本**：`.task-title` 使用 `inline-block` + `text-wrap:balance`，但没有 `overflow-wrap`；`.task-desc`、`.task-context` 同样没有。`min-width:0` 只保证 flex 子项可收缩，不自动断开长词。
5. **触控尺寸**：
   - 全局 `.btn` 最小高度 44px（`main.css:392–407`）。
   - `.btn-sm` 最小高度 36px（`main.css:471–476`）；在 ≤720px 的媒体查询中 `.btn` 覆盖为 44px（`main.css:1043–1045`），但 768px/1024px 仍为 36px。
   - `.checkbox` 最小高度 36px（`main.css:651–657`）；`task-filter-checks` 容器 44px（`TasksView.vue:265–272`），但单个 label 的点击高度仍可能只有 36px。
   - 建议任务列表操作按钮在平板/桌面也至少 40–44px，移动端 44px；复选项加大点击区域。
6. **焦点样式**：全局 `:focus-visible` 3px outline（`main.css:118–122`），输入/选择框有 focus 边框与阴影（`main.css:608–614`）；未发现 `outline:none` 移除焦点的情况。新组件不得覆盖掉焦点样式。
7. **减少动效**：全局 `prefers-reduced-motion` 将动画/过渡降至 0.01ms（`main.css:1048–1056`）；现有 spinner 受此约束。新组件不需要额外动画。

### 13.3 可访问性清单

| 项目 | 当前状态 | 建议 |
| --- | --- | --- |
| 表单标签 | 每个输入/选择都有 `label for`（`TasksView.vue:145、152、159、166、173`）；复选项用 label 包裹（第 177–178 行） | 保持；折叠筛选时确保 `aria-expanded`/`aria-controls` |
| 搜索地标 | `form role="search" aria-label="筛选任务"`（第 143 行） | 保持 |
| 列表地标 | `section aria-label="任务列表"`（第 198 行） | 保持；分组视图组头用标题元素 |
| 任务卡语义 | `article` 内标题是链接，不是 heading（第 199–210 行） | 建议标题使用 `h2/h3`（视觉样式不变），便于屏幕阅读器按标题导航 |
| 分页地标 | `<div class="pagination" aria-label="任务分页">`（第 238 行） | 改为 `<nav aria-label="任务分页">`；页码信息可加 `aria-live="polite"` |
| 状态表达 | badge 有文字，不只靠颜色 | 保持；移出/删除/生命周期文字清晰 |
| 按钮名称 | 文字按钮；恢复/查看均有文字；spinner 图标 `aria-hidden` | 保持；恢复按钮 loading 时可加 `aria-busy` |
| 键盘可达 | 原生表单控件、链接、按钮；无自定义拖拽 | 保持；折叠/视图切换使用原生 button |
| 焦点顺序 | 页头 → 筛选 → 列表 → 分页，符合视觉顺序 | 保持；不要用 CSS order 改变视觉与 DOM 顺序 |
| 错误/加载 | `ErrorBlock role="alert"`、`LoadingBlock role="status" aria-live` | 保持 |
| 视图切换 | 当前无 | 使用 `aria-pressed` 或 tablist；若用 tablist，需完整键盘方向键支持；推荐简单 `aria-pressed` 按钮组 |
| 移动端触控 | 见 §13.2 | 操作按钮 ≥44px；复选项 ≥44px 点击高度 |

### 13.4 验收方式

- 必须在 1440×1000、1024×900、768×900、390×844、375×812 下用浏览器检查：
  - `document.documentElement.scrollWidth <= window.innerWidth + 1`；
  - 任务标题/目标名/阶段名/按钮不溢出；
  - 筛选栏不遮挡列表到不可用；
  - 所有操作按钮可点击且高度达标；
  - 键盘 Tab 顺序与焦点可见；
  - 分组视图提示“当前页”清晰可见。
- 不能仅凭 CSS 阅读声称视觉验收通过。

---

## 14. 风险登记表

> “是否真实存在”以当前源码为准；条件性/待验证项已明确标注，不写成已确认缺陷。

| 编号 | 风险主题 | 严重程度 | 是否真实存在 | 代码证据 | 可能影响 | 建议处理 | 属于 Phase 4 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R01 | 筛选请求竞态 | 高 | **真实存在** | `TasksView.vue:62–75` 无请求序号/取消；`client.ts:34–39、87–88` 支持 signal 但未用；快速切换 goal/status/priority/复选框会并发 | 旧响应覆盖新结果，列表与筛选条件不一致 | 增加 `latestRequestId` + `AbortController`；仅最新请求写状态 | 是 |
| R02 | 自动筛选重复请求 | 中 | **真实存在** | `clearFilters()` 修改被 watch 字段并立即 `load()`（91–101），watch 再 `search()`（122–125）；连续切换每个变化都请求 | 重复请求、加载闪烁、额外竞态 | 统一请求管道；清除只触发一次；自动筛选可 150–200ms 合并 | 是 |
| R03 | 目标筛选选项不完整 | 中 | **条件性存在**（目标 >200 时） | `TasksView.vue:79` 固定 `pageSize=200`；schema 上限 200（`packages/schemas/src/index.ts:308`）；失败静默（81–83） | 目标下拉缺项；失败时误以为无目标 | 分页/搜索加载目标或至少显示“仅加载前 200 个目标”；失败提示+重试；不在 Phase 4 擅自改后端 | 是（前端缓解） |
| R04 | 删除与移出状态混淆 | 中 | **真实存在（语义风险）** | `TasksView.vue:177–178、205–206` 文案正确，但两个状态可同时存在；恢复只清 deletedAt（`task-service.ts:210–217`）；恢复提示未说明计划归属（`TasksView.vue:107`） | 用户以为恢复后一定回到默认列表；误把删除当移出/取消 | 保留独立 badge/筛选；恢复提示说明“不改变计划归属/生命周期”；文档/帮助说明三概念 | 是 |
| R05 | 分页一致性 | 中 | **真实存在** | 后端 `totalPages=max(1,...)`（`task-service.ts:55`）；前端 `load` 直接 `Object.assign`（68–69），无 page 回退；空状态（188–196）与分页（238–242）同时显示 | 显示“第 3/2 页 · 共 N 项”但列表为空；恢复后当前页失效 | 检测 `total>0 && items.length===0 && page>totalPages`，回退并重载；区分“页码失效”空状态 | 是 |
| R06 | 默认排序不稳定 | 中 | **真实存在（潜在数据依赖）** | `task-repository.ts:65` 仅 `desc(tasks.updatedAt)`，无 tie-breaker；同事务任务可同 `updatedAt` | 相同时间任务跨页顺序不确定，可能重复/遗漏；恢复会改 `updatedAt` 使任务跳到前面 | Phase 4 前端不伪造排序；界面标注“按最近更新排序”；后端增加稳定次级排序（如 `id`）需单独授权 | 前端说明；后端另授权 |
| R07 | 最近执行结果误读 | 中 | **真实存在（UX 风险）** | `TasksView.vue:220–227` 最近执行以 `strong` 主色显示；任务状态 badge 在另一侧（202–206）；`task-service.ts:34–45` 取最近创建单条记录 | 用户把单次 100% 当成任务完成/任务进度 | 改标题“最近一次执行（单次）”；结果弱化；明确“不代表任务完成”；不使用进度条；保留任务状态独立 badge | 是 |
| R08 | 历史事实安全 | 高 | **当前实现未发现破坏**（需回归保护） | `task-service.ts:210–217` 恢复只改 `deletedAt/updatedAt`；`restore` 不碰记录/快照；前端 `restore()` 只 POST + reload（`TasksView.vue:103–114`） | 若误加级联删除/重建 ID/改状态会破坏历史 | 明确禁止改恢复语义；E2E 验证恢复前后执行记录/快照不变；代码审查禁止新增删除/重建逻辑 | 是（保护性） |
| R09 | 移动端布局 | 中 | **待浏览器验证** | `TasksView.vue:401–420` 760px 以下堆叠；`.task-side` 横向排列；长文本无 `overflow-wrap`（314–342）；筛选栏字段多 | 390/375 下按钮/最近执行拥挤，筛选栏占满首屏，长文本溢出 | 按 §13 多视口实测；移动端筛选折叠；长文本断词；按钮换行/44px | 是 |
| R10 | 信息密度 | 中 | **真实存在** | `TasksView.vue:201–234` 同时展示 ID、状态、优先级、移出、删除、标题、描述、目标、阶段、日期、时长、最近执行、两个按钮 | 扫描慢；重点不突出；卡片高度大 | 按 §10 重排：移除 ID、描述限 1–2 行、最近执行独立弱化、操作精简 | 是 |
| R11 | 组件范围扩大 | 高 | **真实存在（文档冲突）** | UI-001 1461–1468、Plan 400–462 含 TaskDetail/PhaseDetail；本次指令排除；Phase 1 报告与 Plan 面包屑时间点冲突 | 实施时顺手改 TaskDetail/PhaseDetail/树组件，回归与验收失控 | 产品先确认 Q0；本阶段严格限定 TasksView；4B 另审；禁止修改 Phase 3 组件除非单独授权 | 是（范围控制） |
| R12 | E2E 回归 | 中 | **真实存在（低覆盖）** | 现有 `/tasks` 断言仅 H1：`app.spec.ts:373–374`、`overview.spec.ts:214–216`；无任务筛选/恢复 E2E | 改结构/标题可能破坏旧测试；新功能无回归保护 | 保留 H1 或同步更新断言且保留业务断言；新增 tasks.spec.ts；回归 app/overview/advanced | 是 |
| R13 | 父级软删除导致坏链 | 高 | **真实存在（API 缺口）** | `task-repository.ts:49–50` 不查父级；`task-service.ts:31–38` 仅名称；`plan-service.ts:121–124` 目标详情 404；`phase-service.ts:17–20` 阶段详情 404 | 目标/阶段链接 404；UI-001 “可进入”无法可靠满足 | 不直接盲链；需产品决定：后端补 `goalDeletedAt/phaseDeletedAt` 或 `goalAvailable/phaseAvailable`；未授权前阶段可保持文本/降级 | 是（需 API 授权） |
| R14 | 页码越界空状态误导 | 中 | **真实存在** | 同 R05；`TasksView.vue:188–196` 只按 `hasFilters` 区分文案 | 用户以为筛选无结果，实际是页码失效 | 区分“页码失效”与“筛选无结果”；自动回退/提供回到第 1 页 | 是 |
| R15 | 空白关键词/筛选判断 | 低 | **真实存在** | `hasFilters` 不 trim（46–48），`paramsForLoad` trim（52） | 空状态/清除按钮与实际请求不一致 | `hasFilters` 基于 applied/trim 值判断 | 是 |

---

## 15. 产品待决问题与推荐选项

> 以下仅列真正影响实施方案的问题；已由业务规则明确的事项（任务生命周期与执行结果分离、不得直接编辑正式定义、不得重建 ID、不得改历史事实、执行模式 C-01 暂缓等）不作为待决问题重新讨论。

### Q0：Phase 4 的范围是否只做 `TasksView`？

- **现状：** UI-001（1461–1468 行）与实施计划（400–462 行）的 Phase 4 包含 TasksView + TaskDetail + PhaseDetail；本次审查指令将 Phase 4 暂定为任务列表页，并默认排除 TaskDetail / PhaseDetail 整体重构。Phase 1 报告又约定 TaskDetail/PhaseDetail 面包屑在 Phase 5 接入，文档间存在冲突。
- **方案：**
  - A. 拆分为 4A（TasksView）与 4B（TaskDetail + PhaseDetail），4B 另行审查与授权。
  - B. 按原始规范完整实施 Phase 4，先补充 TaskDetail/PhaseDetail 实施前审查。
  - C. 确认 Phase 4 只做 TasksView，并修订 UI-001/实施计划的范围表述。
- **利弊：**
  - A：范围清晰、可快速交付任务中心；但原始规范中的任务详情/阶段详情目标延后，需要产品接受分阶段。
  - B：一次完成原始规范；但审查与实施面大、回归风险高，且本次报告未审计 TaskDetail/PhaseDetail。
  - C：最聚焦；但与原始文档不一致，需正式修订文档，否则验收口径冲突。
- **推荐：** **A**。先完成 TasksView 的任务中心价值，4B 单独审查；同时把拆分决定写入 Phase 4 实施指令，避免验收争议。
- **是否扩大文件范围：** A 不扩大（仅 TasksView 相关）；B 扩大到 TaskDetail/PhaseDetail 及可能的新组件/测试；C 不扩大但需改文档。
- **是否涉及 API/业务规则：** 均不直接涉及；B 的 PhaseDetail 可能需要多接口组合（现有 API），但不改后端。

### Q1：任务列表采用卡片、表格还是混合列表？

- **现状：** 当前是双栏卡片（`TasksView.vue:199–235、284–421`）；UI-001 建议清晰列表（1124 行），并要求三视图。
- **方案：**
  - A. 卡片精修（保留双栏）。
  - B. 紧凑列表 + 移动端堆叠（推荐）。
  - C. 表格布局。
- **利弊：** 见 §9。A 低风险但不满足三视图/扫描效率；B 平衡扫描、移动端与 UI-001；C 桌面密度高但移动端差、排序能力不足。
- **推荐：** **B**。桌面紧凑行、移动端堆叠；分组视图复用同一行组件。
- **是否扩大文件范围：** B 新增 `TaskListItem`/分组逻辑/样式；A 仅改 TasksView；C 需额外响应式表格/移动降级。
- **是否涉及 API/业务规则：** 均不涉及；C 若加排序表头会涉及 API，不推荐。

### Q2：任务列表默认展示范围及历史任务如何处理？

- **现状：** 默认 API 返回“当前计划 + 未软删除”的全部任务，**含 COMPLETED / CANCELLED**；排除已移出/已软删除（`task-repository.ts:49–50`；`task-service.ts:28–58`）。当前页面未明确说明。
- **方案：**
  - A. 保持 API 默认范围，页面明确说明“当前计划任务（含已完成/已取消）”，用状态筛选查看历史状态；不新增默认排除。
  - B. 默认只显示未结束任务（TODO/IN_PROGRESS/PAUSED），已完成/已取消通过切换或筛选查看。
  - C. 默认拆分“当前任务 / 历史任务”两个 Tab（历史含已完成/已取消/已移出/已删除）。
- **利弊：**
  - A：零后端改动、真实总数/分页一致；但默认列表会混入已完成/已取消，用户可能觉得“历史任务”太多。
  - B：更贴近“当前要做的事”；但 API 只支持单一 `status`，前端无法在不破坏分页/总数的情况下同时排除 COMPLETED+CANCELLED，需后端支持多状态或新增参数。
  - C：语义最清晰；但需要产品定义“历史”的精确边界（是否含已移出/已删除），且可能需要额外查询/分页，超出当前 API 能力。
- **推荐：** **A**（Phase 4 内）；在工具栏/筛选区明确“当前计划任务，含已完成/已取消；已移出/已删除需勾选包含”。若产品坚持 B/C，需先确认是否授权后端查询能力变更，不纳入本次默认范围。
- **是否扩大文件范围：** A 仅 TasksView 文案/筛选；B/C 可能需要后端与 Schema，范围扩大。
- **是否涉及 API/业务规则：** A 不涉及；B/C 涉及查询语义/API，需单独授权。

### Q3：筛选采用即时生效还是统一提交？是否防抖？

- **现状：** 目标/状态/优先级/移出/删除即时（`watch`），关键词/日期提交后生效（`TasksView.vue:86–89、122–125`）；存在草稿值被自动筛选顺带应用、清空重复请求、无竞态保护。
- **方案：**
  - A. 全部即时生效（关键词 300ms 防抖，日期即时）。
  - B. 全部统一提交（选择/输入后点“筛选”或回车）。
  - C. 保留现有习惯：自动筛选即时 + 关键词/日期提交；但拆分 `draftFilters` / `appliedFilters`，修复草稿泄漏与重复请求，并加请求序号/取消；自动筛选可 150–200ms 合并。
- **利弊：**
  - A：交互最流畅、请求一致；但改变现有“选择即生效”的部分习惯，关键词输入会频繁请求（需防抖），用户可能不习惯。
  - B：请求最少、行为最可预测；但每次改下拉都要点按钮，操作成本高，且改变现有习惯。
  - C：最大程度保留现有习惯；实现稍复杂（两份状态），但风险可控。
- **推荐：** **C**。同时明确：关键词/日期未提交时绝不进入请求；清空只触发一次；快速切换用序号/取消保证最新结果；自动筛选合并 150–200ms（可选，若产品希望即时反馈可只做序号/取消）。
- **是否扩大文件范围：** C 主要在 TasksView + 纯函数单测；A/B 同样在 TasksView，但测试重点不同。
- **是否涉及 API/业务规则：** 不涉及。

### Q4：是否保留筛选条件和分页状态到 URL？

- **现状：** 无 URL 同步；刷新丢失筛选与页码。
- **方案：**
  - A. 同步筛选 + 视图 + 页码到 URL（`router.replace`，默认值不写入），刷新/分享保留。
  - B. 只同步视图（`?view=`），筛选/页码不写入。
  - C. 不同步，保持组件内状态。
- **利弊：**
  - A：可分享、刷新保留、浏览器返回不堆积；但需要处理 query 校验、初始化与状态同步，略增复杂度。
  - B：简单，满足视图深链；但刷新仍丢筛选。
  - C：最简单；但用户体验较弱，无法分享筛选结果。
- **推荐：** **A**。使用 `router.replace`，非法值回退默认；页码失效按 §12.3 回退。若产品希望最小改动，可选 B，并把“刷新丢失筛选”登记为已知限制。
- **是否扩大文件范围：** A 增加 `tasksModel.ts` 的 query 序列化/解析与测试；B 仅 `view` 解析；均不涉及其他页面。
- **是否涉及 API/业务规则：** 不涉及；仅前端路由 query。

### Q5：默认排序策略是否需要调整？

- **现状：** 后端固定 `updatedAt DESC`，无次级排序、无排序参数（`task-repository.ts:65`）；同时间任务顺序不稳定；恢复会更新 `updatedAt` 使任务前移。
- **方案：**
  - A. 保持后端排序，前端只标注“按最近更新排序”；后端另立任务增加稳定次级排序（如 `id`）与可选排序参数。
  - B. 前端增加排序选择器，只排当前页。
  - C. 改为按计划日期/优先级排序（需后端支持）。
- **利弊：**
  - A：不误导、不改后端；但排序不稳定的根因仍在，需后续修复。
  - B：看似灵活；但只排当前页会误导用户以为全局排序，且与分页冲突。
  - C：可能更符合执行视角；但改变默认语义，需产品定义空日期/优先级排序规则，且需后端排序参数。
- **推荐：** **A**。Phase 4 不新增前端排序选择器；界面标注排序口径；将“稳定排序 + 可选排序参数”列为后端后续事项（§19）。若产品要求排序选择器，则必须先授权后端 `sortBy/sortOrder`，不在 Phase 4 前端偷偷实现。
- **是否扩大文件范围：** A 仅 TasksView 文案；B 仅前端但体验有误导；C 涉及后端 Repository/Schema/API。
- **是否涉及 API/业务规则：** A 不涉及（仅说明）；C 涉及 API 与排序语义。

### Q6：任务优先级、生命周期和计划日期的视觉优先级？

- **现状：** 状态 badge、优先级 badge、移出/删除 badge 在标题上方；计划日期在上下文行；最近执行在右侧主色 `strong`。
- **方案：**
  - A. 生命周期 > 计划日期 > 优先级 > 最近执行（推荐）。
  - B. 优先级 > 生命周期 > 计划日期（强调重要任务）。
  - C. 最近执行 > 生命周期 > 计划日期（强调执行反馈）。
- **利弊：**
  - A：符合“任务状态与执行结果分离”，计划日期直接服务执行安排；优先级仍可见但不抢标题。
  - B：高优先级任务更醒目；但可能弱化生命周期/安排，且颜色强调过多。
  - C：强化执行反馈；但容易把单次结果误读为任务进度，与 UI-001 约束冲突。
- **推荐：** **A**。生命周期 badge 与标题同行；计划日期/时间在上下文行中较醒目；优先级为次级 badge（HIGH 可轻微强调，不只靠颜色）；最近执行独立弱化区。
- **是否扩大文件范围：** 仅 TasksView/行组件样式。
- **是否涉及 API/业务规则：** 不涉及。

### Q7：最近执行结果是否保留在列表卡片中？如何避免误读？

- **现状：** 已展示（`TasksView.vue:220–227`），取 `findLatestByTask` 的单条最近创建记录；`strong` 主色显示结果，任务状态 badge 在另一侧。
- **方案：**
  - A. 保留，但改标题为“最近一次执行（单次）”，弱化结果，明确“不代表任务完成”，独立于生命周期。
  - B. 从列表移除，只在 TaskDetail 展示。
  - C. 保留但只在无 PENDING 记录/特定筛选下显示。
- **利弊：**
  - A：满足 UI-001 §7.3 “最近执行”字段，同时降低误读；需要文案/视觉调整。
  - B：最干净，但丢失任务中心执行信息入口，不满足 UI-001 建议字段。
  - C：规则复杂，用户难以理解为何时有时无，且可能隐藏重要 PENDING 信息。
- **推荐：** **A**。保留；标题明确“最近一次执行（单次）”；显示结果/记录状态/日期；不使用进度条/完成度；在页面说明或 tooltip 中注明“单次执行结果不会自动完成任务”。若产品认为信息过载，可在“全部”视图弱化、在详情查看完整历史。
- **是否扩大文件范围：** 仅 TasksView/行组件。
- **是否涉及 API/业务规则：** 不涉及；保持 `latestExecution` 现有口径，不把单条记录当历史。

### Q8：任务恢复操作继续直接显示，还是放入更多操作？

- **现状：** 已删除任务卡片直接显示“恢复任务”按钮（`TasksView.vue:229–231`）；无确认弹窗；提示未说明计划归属不变（第 107 行）。
- **方案：**
  - A. 继续直接显示在已删除任务卡片上（推荐），文案/提示补充“不改变计划归属/生命周期”。
  - B. 放入“更多”菜单，减少卡片按钮。
  - C. 仅在“包含已软删除”筛选下显示恢复，其他情况隐藏（当前已如此：只有 deletedAt 才显示）。
- **利弊：**
  - A：可发现、可键盘直达、符合现有习惯；卡片按钮数量仍为 1–2 个，不拥挤。
  - B：卡片更简洁；但恢复操作被隐藏，移动端多一步，且需要菜单组件/焦点管理。
  - C：当前已按 `v-if="task.deletedAt"` 实现；若再加筛选条件会隐藏已删除任务的恢复入口，不推荐。
- **推荐：** **A**。保持直接显示；仅在已删除任务上出现；恢复成功提示与 TaskDetail 对齐（不改变计划归属/生命周期）；不新增生命周期按钮。
- **是否扩大文件范围：** 仅 TasksView 文案/样式。
- **是否涉及 API/业务规则：** 不涉及。

### Q9：是否需要增加批量操作？

- **现状：** 无任务批量接口；现有批量确认仅针对 ExecutionRecord（`routes.ts:323–326`）；UI-001 未要求任务批量操作。
- **方案：**
  - A. 不增加（推荐）。
  - B. 增加批量恢复（仅软删除任务）。
  - C. 增加批量生命周期操作（开始/完成/取消等）。
- **利弊：**
  - A：范围可控，避免误操作与业务规则风险；用户可逐条恢复（任务列表通常分页 20 条）。
  - B：对大量误删场景有用；但需要新后端批量接口/事务语义/失败部分成功处理，超出 Phase 4。
  - C：高风险，批量完成/取消涉及确认标准、依赖门禁、阶段/目标状态刷新，绝不能在列表轻率加入。
- **推荐：** **A**。Phase 4 不增加批量操作；如未来有需求，单独定义批量恢复的后端契约与审计。
- **是否扩大文件范围：** B/C 涉及后端、API、Schema、测试，范围显著扩大。
- **是否涉及 API/业务规则：** B/C 涉及；A 不涉及。

### Q10：是否在任务列表展示目标/阶段层级上下文？如何复用 Phase 3 组件？

- **现状：** 目标名可点击、阶段名纯文本（`TasksView.vue:212–215`）；无三视图；Phase 3 有 `GoalHierarchyTree`/`TaskTreeNode`，但绑定 `GoalOverview` 且语义为“当前正式计划层级”。
- **方案：**
  - A. 按 UI-001 实现三视图 + 行内目标/阶段链接；不复用树组件，新增任务中心自己的行/分组纯函数（推荐）。
  - B. 直接复用 `GoalHierarchyTree`/`TaskTreeNode`，把任务列表塞进树组件。
  - C. 只在“全部”视图显示目标/阶段文本，不做分组视图。
- **利弊：**
  - A：满足 UI-001；数据同源、当前页分组；组件职责清晰；但新增组件/测试。
  - B：看似复用；但类型不匹配（`TaskListItem` 无 `dependencyCount`）、缺少目标名/最近执行/恢复，且树组件语义是 Goal 内当前计划，不适合跨目标/历史筛选；会污染 Phase 3 组件。
  - C：改动小；但不满足三视图/可进入阶段，原始规范验收不通过。
- **推荐：** **A**。三视图基于当前页 `items` 派生；组头/行内使用 `routes` helper；阶段链接仅在父级可用时渲染（见 Q11）；不复用 Phase 3 树组件，仅复用通用小组件。
- **是否扩大文件范围：** A 新增 tasks 模块组件/纯函数/测试；B 修改 shared hierarchy（范围扩大且风险高）；C 仅 TasksView。
- **是否涉及 API/业务规则：** A 不涉及（分组为前端派生）；阶段链接可用性涉及 Q11。

### Q11：父级目标/阶段已软删除时，列表如何展示与跳转？

- **现状：** 任务列表可能返回所属目标/阶段已软删除的任务，但响应不含父级 `deletedAt`/可用性字段（§6.5）；目标/阶段详情默认 404。当前阶段名是纯文本，暂未暴露；改为链接会产生坏链。
- **方案：**
  - A. 后端在 `TaskListItem` 增加 `goalDeletedAt` / `phaseDeletedAt`（或 `goalAvailable` / `phaseAvailable`），前端据此决定链接或降级文本（推荐，但需 API 授权）。
  - B. 前端始终渲染链接，接受极端情况下 404（不推荐）。
  - C. Phase 4 暂不把阶段名改为链接，仅保留目标链接；目标链接也仅在 API 补充可用性后完善（保守）。
- **利弊：**
  - A：语义准确、满足 UI-001 可进入且不产生坏链；但涉及后端 DTO/类型/Schema 与测试，超出默认 Phase 4 范围。
  - B：前端零改动；但坏链是真实缺陷，用户遇到会困惑。
  - C：不引入坏链；但不满足“可进入阶段”，验收有缺口。
- **推荐：** **A**，作为 Phase 4 的 API 前置条件单独授权；若产品希望 Phase 4 完全不改后端，则选 **C** 并把“阶段可进入”标为条件未满足，待后续 API 补充后启用链接。**不得**在无可用性字段时盲目把阶段名改成链接。
- **是否扩大文件范围：** A 涉及 `apps/server/src/services/task-service.ts`、`repositories`、`routes`（如需）、`packages/schemas`（如新增响应 schema）、`apps/web/src/shared/api/types.ts`、TasksView/行组件与测试；C 仅前端。
- **是否涉及 API/业务规则：** A 涉及 API 响应契约（不改变业务规则，只补充可用性字段）；C 不涉及。

---

## 16. Phase 4 修改文件建议清单

> 以下以 **Q0 推荐方案 A（Phase 4A 仅 TasksView）** 为前提；若产品选择完整 Phase 4 或不同方案，清单需重新评估。

### A. 本阶段建议修改（需产品确认后授权）

| 文件 | 动作 | 必要性 | 说明 |
| --- | --- | --- | --- |
| `apps/web/src/modules/tasks/TasksView.vue` | 修改 | **必需** | 页面编排：三视图状态、筛选草稿/已应用分离、请求竞态保护、分页回退、恢复提示、URL 同步（若批准）、移动端筛选折叠（若批准） |
| `apps/web/src/modules/tasks/tasksModel.ts` | 新增 | **推荐** | 纯函数：查询参数、筛选默认值/校验、当前页按目标/阶段分组、描述/完成标准摘要、页码越界判断；便于单测，不请求 API |
| `apps/web/src/modules/tasks/components/TaskListItem.vue` | 新增 | **推荐** | 单条任务行：标题、状态、上下文、日期、最近执行、恢复/查看；emit `restore`；使用 `routes` helper；不请求 API |
| `apps/web/src/modules/tasks/components/TaskFilterBar.vue` | 新增 | 可选（推荐） | 受控筛选表单；若 TasksView 模板仍可读，可先内联；拆出后便于表单单测与移动端折叠 |
| `apps/web/src/modules/tasks/components/TaskGroupList.vue` | 新增 | 可选 | 按目标/按阶段分组渲染；仅当分组模板在两视图重复且膨胀时抽取 |
| `apps/web/src/modules/tasks/tasksModel.spec.ts` | 新增 | **推荐** | 覆盖参数构造、分组、无阶段/未知阶段、页码越界、URL 序列化 |
| `apps/web/src/modules/tasks/components/TaskListItem.spec.ts` | 新增 | **推荐** | 覆盖状态/移出/删除/双状态、最近执行文案、恢复事件、长文本/无目标降级 |
| `apps/web/src/modules/tasks/components/TaskFilterBar.spec.ts` | 新增 | 可选（若拆组件） | 覆盖 label 关联、提交/清除事件、复选/选择绑定 |
| `apps/web/src/modules/tasks/TasksView.spec.ts` | 新增 | 可选 | 页面级竞态/空状态/恢复后回退；mock `api` 与 router |
| `tests/e2e/tasks.spec.ts` | 新增 | **推荐** | 任务中心默认加载、筛选、组合、分页、恢复、详情/目标/阶段导航、移动端、长文本、竞态 |
| `tests/e2e/app.spec.ts`、`overview.spec.ts` | 仅在必要时修改 | 条件性 | 仅当 H1/入口文案变化时同步更新；必须保留原业务断言（`app.spec.ts:373–374`、`overview.spec.ts:214–216`） |

**说明：**

- 所有样式优先放在 `TasksView.vue` / 新组件的 `scoped` 样式中，复用现有 CSS 变量与工具类；**不建议修改 `main.css`**。
- 若仅做方案 A（卡片精修）而不做三视图，可只修改 `TasksView.vue` + 新增 `TaskListItem.vue`/`tasksModel.ts`（或更少），但仍建议至少抽出纯函数以便测试。
- 若 Q4 不批准 URL 同步，则不需要 `queryToFilters` 相关代码与测试。

### B. 可能需要修改，但尚未授权

| 文件/模块 | 可能改动 | 原因 | 授权要求 |
| --- | --- | --- | --- |
| `apps/server/src/services/task-service.ts` | `listTasks()` 返回父级可用性字段（`goalDeletedAt`/`phaseDeletedAt`）或 `goalAvailable`/`phaseAvailable` | 解决 Q11 父级软删除坏链；满足 UI-001 “可进入” | 单独 API 变更授权；需评估 DTO/类型/测试 |
| `apps/server/src/repositories/task-repository.ts` | 稳定次级排序（如 `desc(updatedAt), desc(id)`）；可选 `sortBy/sortOrder` | R06 排序稳定；Q5 若需排序选择器 | 单独后端授权；不得在 Phase 4 擅自改排序语义 |
| `apps/server/src/routes.ts`、`packages/schemas/src/index.ts` | 新查询参数/响应 schema（多状态、未安排、排序、父级可用性） | 若产品选择 Q2 B/C、Q5 C、Q11 A | 单独 API 契约授权 |
| `apps/web/src/shared/api/types.ts` | `TaskListItem` 增加父级可用性字段 | 配合 Q11 A | 与 API 变更同步授权；Phase 4 默认不改 |
| `apps/web/src/modules/tasks/TaskDetailView.vue` | 面包屑、最近执行摘要、父级可用性降级 | 原始 Phase 4 包含，但本次指令排除 | 需 Q0 决策与单独实施前审查 |
| `apps/web/src/modules/phases/PhaseDetailView.vue` | 面包屑、多接口加载、执行情况区块、任务最近执行 | 原始 Phase 4 包含，但本次指令排除 | 需 Q0 决策与单独实施前审查 |
| `apps/web/src/shared/components/hierarchy/*` | 放宽 `HierarchyTask` 类型或增加 props 以复用 | 若产品坚持复用 Phase 3 树组件（不推荐） | 单独授权；不得破坏 GoalDetail 现有行为 |
| `apps/web/src/assets/main.css`、`design-system/actionos/MASTER.md` | 全局状态色、间距、触控规范统一 | UI-001 长期目标，属 Phase 6 设计系统统一 | 不在 Phase 4 自动纳入 |
| `apps/web/src/app/router.ts` | 若新增任务中心子路由/query 约定 | 当前 `/tasks` 已存在；URL query 不需要改路由 | 仅在确需新路由时授权 |

### C. 明确不修改

| 文件/模块 | 不修改理由 |
| --- | --- |
| `apps/web/src/modules/tasks/TaskDetailView.vue` | 本次 Phase 4 聚焦任务列表；任务详情已有完整定义/执行历史/生命周期操作；不在本阶段整体重构。若 Q0 选择完整 Phase 4，需另行审查后授权 |
| `apps/web/src/modules/goals/PlanEditorView.vue` | 正式定义修改必须走 Working Plan；本阶段不得在任务列表增加编辑定义或绕过提交 |
| `apps/web/src/modules/goals/GoalDetailView.vue` | Phase 3 已完成 Goal → Phase → Task 层级；任务列表不复制树形/阶段操作；不修改 |
| `apps/web/src/modules/phases/PhaseDetailView.vue` | 原始 Phase 4 范围但本次指令排除；阶段验收/任务列表逻辑不在任务列表改造内；若纳入需另审 |
| `apps/server/src/services/**`、`repositories/**`、`routes.ts` | 默认不改后端；API 能力缺口（父级可用性/排序）需单独授权；不得在本阶段擅自改查询语义 |
| 数据库 Schema、迁移、`apps/server/src/db/**` | 不新增字段/表/迁移；不改变数据模型 |
| `packages/shared/**`、`packages/schemas/**` | 不修改业务枚举、状态机、共享契约；`Task` 状态/结果枚举保持不变 |
| `apps/web/src/shared/api/types.ts`、`client.ts` | 不修改 API 契约与请求封装；若需父级字段另行授权 |
| `apps/web/src/assets/main.css`、`design-system/**` | 不修改全局设计系统/状态色/间距；Phase 6 统一处理；本阶段仅用 scoped 样式与现有变量 |
| `apps/web/src/modules/overview/**`、`today/**`、`records/**`、`review/**`、`goals/**`、`settings/**` | 与任务列表无直接依赖；不顺手修改；不处理 Phase 2 F-01–F-10 |
| `apps/web/src/shared/components/hierarchy/**` | Phase 3 组件已验收；不为了任务中心复用而改造；避免回归 GoalDetail |
| `docs/**`（除本报告） | 不修改既有规范/报告；如需修订 Phase 4 范围表述，由产品另行发起文档变更 |

---

## 17. 明确禁止修改的文件及模块

以下为本阶段硬性禁止范围（除非产品负责人另行书面授权并完成相应审查）：

1. `TaskDetailView.vue`：任务详情整体重构、生命周期操作、执行历史、反馈、日程表单均不在本阶段。
2. `PlanEditorView.vue`：Working Plan 编辑器、草稿/校验/Diff/提交/并发控制均不得改动。
3. `GoalDetailView.vue`：Phase 3 已完成的层级树、阶段操作、目标验收等不得回退或重复实现。
4. `PhaseDetailView.vue`：阶段验收、阶段任务列表、重新打开流程不在本阶段；若 Q0 选择完整 Phase 4，需先补充审查。
5. 后端 `apps/server/src/services/**`、`repositories/**`、`routes.ts`：不得改变任务查询语义、排序、恢复语义、生命周期规则。
6. 数据库与迁移 `apps/server/src/db/**`：不得新增/修改表、字段、索引、迁移。
7. `packages/shared/**`、`packages/schemas/**`：不得修改任务状态枚举、执行结果枚举、查询 Schema、API 契约。
8. `apps/web/src/shared/api/types.ts`、`client.ts`：不得擅自新增字段或改变请求行为。
9. 全局设计系统 `apps/web/src/assets/main.css`、`design-system/**`：不得在 Phase 4 统一改状态色/间距/字体；Phase 6 处理。
10. 与任务列表无关的模块：`overview/`、`today/`、`records/`、`review/`、`goals/`、`settings/`、`ai/`、`phases/AcceptanceModal.vue` 等。
11. Phase 2 F-01 至 F-10：不自动纳入；其中 F-06（触控）、F-08（目标分页）、F-10（导航遗留）与任务列表有相似问题，但不是本阶段前置依赖，需另行排期。
12. Phase 5 / Phase 6：不提前进入 Today/Records 改造、不提前做全局设计系统统一。
13. 既有规范/报告文档：不修改；本报告是唯一新增交付物。

---

## 18. 单元测试和 E2E 测试建议

> 本阶段只提出测试方案，不执行代码修改。测试应使用真实 UI/API 操作构造数据，不伪造违反业务约束的状态。

### 18.1 单元测试矩阵（Vitest）

| 测试对象 | 用例 | 断言要点 |
| --- | --- | --- |
| `tasksModel.buildTaskQuery` | 默认分页；各筛选单独；多条件组合；空关键词；trim；includeRemoved/includeDeleted；page 重置 | URLSearchParams 精确匹配；不发送空值；不发送 `false`；页码正确 |
| `tasksModel.normalizeFilters` / query 解析 | 合法 query；非法 view/status/priority/date/page；默认值不写入 | 非法值回退；不产生死循环；只写非默认值 |
| `tasksModel.groupByGoal` | 当前页多目标；无阶段任务；目标名缺失；空数组；重复 ID（防御） | 分组顺序稳定；不丢任务；不重复；组内保持原顺序；计数为本页数 |
| `tasksModel.groupByPhase` | 同目标多阶段；不同目标同名阶段；无阶段；未知阶段；空数组 | 以 `goalId+phaseId` 分组；不合并不同目标同名阶段；无阶段单独组；不虚构阶段状态 |
| `tasksModel.isPageOutOfRange` | total=0；total>0 且 items 空且 page>totalPages；正常页 | 返回正确；total=0 不误判 |
| `TaskListItem` | 正常任务；已移出；已软删除；两者同时；最近执行 null / PENDING / CONFIRMED / 100%；goalTitle null / phaseName null；长文本 | 文案正确；状态与执行结果分离；恢复按钮仅 deletedAt 显示；emit `restore`；链接使用 routes；不把 100% 显示成任务完成 |
| `TaskFilterBar` | label 关联；选择/复选更新；提交；清除；空白关键词；禁用/加载 | emit 事件正确；不直接发请求；`hasFilters` 基于 trim/applied |
| `TasksView`（可选） | 初始化请求；筛选触发；竞态（旧响应晚到）；清空只请求一次；分页越界回退；恢复成功/失败；目标选项失败提示 | mock `api.get/post`；请求次数与参数；旧响应不覆盖；恢复后页码正确；错误提示可见 |

**测试工具注意：**

- 现有项目使用 `@vue/test-utils` + jsdom（`apps/web/vitest.config.ts`）；`RouterLink` 可用 stub（参考 `GoalHierarchyTree.spec.ts:7–10`）。
- jsdom 对 `v-show` 可见性断言有限制（Phase 3 报告已知问题）；本阶段如用 `v-show` 需用内联 style 或 E2E 验证真实可见性。
- 不要只测静态 HTML；竞态/请求次数需 mock 延迟 Promise。

### 18.2 E2E 测试矩阵（Playwright）

建议新增 `tests/e2e/tasks.spec.ts`，使用真实服务与真实 UI/API 操作准备数据。

| 场景 | 步骤 | 断言 |
| --- | --- | --- |
| 默认任务列表加载 | 创建目标/阶段/任务并正式提交，进入 `/tasks` | 列表显示当前计划任务；已完成/已取消也在默认范围（按 Q2 决策）；已移出/已软删除不在默认；分页总数正确 |
| 关键词查询 | 输入关键词，点击“筛选”/回车 | 只匹配标题/描述；未提交时改其他筛选不应用草稿关键词（修复后） |
| 所属目标筛选 | 选择目标 | 立即请求（或按 Q3 决策）；只显示该目标；页码重置 1 |
| 生命周期筛选 | 选择 TODO/IN_PROGRESS/COMPLETED/CANCELLED 等 | 精确匹配；取消任务默认可见、筛选可查 |
| 优先级筛选 | 选择 HIGH/MEDIUM/LOW | 精确匹配；运行时改优先级后列表更新 |
| 安排日期筛选 | 选择日期提交 | 精确匹配 plannedDate；未安排任务不出现；空日期清空 |
| 已移出计划筛选 | 通过 Working Plan 正式提交移除任务；勾选“包含已移出计划” | 默认不显示；勾选后显示“已移出当前计划”；任务状态不变 |
| 已软删除筛选 | 在 TaskDetail 软删除任务；勾选“包含已软删除” | 默认不显示；勾选后显示“已软删除 · 可恢复”；可恢复 |
| 双状态组合 | 任务先移出计划，再软删除；分别/同时勾选两个筛选 | 四种组合均正确；双 badge 同时显示；恢复后仍为已移出（默认仍不显示） |
| 多条件组合 | 目标 + 状态 + 优先级 + 日期 + 关键词 | 结果满足全部条件；总数/分页正确 |
| 清除筛选 | 设置多个自动筛选 + 关键词/日期，点击清除 | 所有条件清空；只发一次 `/tasks` 请求（或按实现断言请求次数）；页码回 1 |
| 分页与边界页 | 创建 >20 条任务；翻页；筛选变化 | 筛选保留；筛选变化回第 1 页；上一页/下一页边界禁用；总数/页数正确 |
| 页码越界 | 在第 2 页时通过筛选/恢复使总数减少 | 自动回退到有效页或显示“页码失效”并回到第 1 页，不显示“筛选无结果” |
| 无结果状态 | 设置不匹配筛选 | 显示“没有符合筛选条件的任务”+ 清除入口；不显示分页错误信息 |
| API 失败与重试 | 拦截 `/api/v1/tasks?` 返回 500 | 显示 ErrorBlock；重试后恢复；筛选保留 |
| 目标选项失败 | 拦截 `/api/v1/goals?` 返回 500 | 任务列表仍可用；目标筛选处有轻量错误/重试；不静默误导 |
| 连续筛选竞态 | 用 `page.route` 延迟第一次请求，快速切换筛选触发第二次 | 最终显示第二次条件的结果；旧响应不覆盖；无错误闪烁 |
| 任务恢复成功/失败 | 恢复已删除任务；拦截 restore 返回 500 | 成功 toast + 列表刷新 + 历史记录不变；失败 toast + 列表不变；按钮恢复可用 |
| 任务详情导航 | 点击标题/“查看任务” | 进入 `/tasks/:id`；H1 为任务标题；返回列表保留筛选（若 URL 同步则验证） |
| 目标与阶段上下文导航 | 点击目标链接；点击阶段链接（父级可用时） | 进入对应详情；父级软删除时按 Q11 降级，不产生 404（若 Q11 A 已实现） |
| 三视图切换 | 切换全部/按目标/按阶段 | 不触发额外 `/tasks` 请求；同一批 items；组头显示目标/阶段；提示“当前页分组 · 第 x/y 页”；组头计数为本页数 |
| 移动端布局 | 390×844、375×812、768×900、1024×900、1440×1000 | 无横向滚动；任务标题/目标/阶段/按钮不溢出；操作按钮 ≥44px（移动端）；筛选栏可用；分组视图可读 |
| 长文本 | 创建 200+ 字符无空格标题/目标名/阶段名/描述 | 不横向溢出；截断/换行符合预期；标题链接仍可点 |
| 键盘/焦点 | Tab 遍历筛选、任务链接、恢复、分页；Enter 提交 | 焦点可见；顺序合理；无键盘陷阱；分页为 nav 地标 |
| 空白关键词 | 只输入空格并提交 | 不发送 keyword；不误显示“有筛选”；不清空列表 |

### 18.3 原有 E2E 回归要求

- `tests/e2e/app.spec.ts:373–374`：`/tasks` 的 H1 断言必须保留；若产品决定改标题，需同步更新并保留“任务中心可达”的业务断言。
- `tests/e2e/overview.spec.ts:214–216`：Overview “选择其他任务”进入 `/tasks` 并断言 H1；任务列表结构变化不得破坏该流程。
- `tests/e2e/app.spec.ts` 完整行动闭环：任务详情、生命周期操作、阶段验收等流程不得受影响（TasksView 不修改这些页面/接口）。
- 现有 E2E 必须全部回归；若更新选择器，不得删除业务断言来“适配新 UI”。

### 18.4 验证命令与人工验收

- 实施后运行：`pnpm check`（typecheck + lint + test + build）与 `pnpm test:e2e`。
- 人工浏览器验收：1440/1024/768/390/375 五视口；键盘遍历；长文本；三视图；空/错/加载；恢复；父级软删除降级。
- 视觉验收必须基于实际截图/浏览器，不以 CSS 静态阅读代替。

---

## 19. 已知问题与后续事项

### 19.1 本阶段直接相关

1. **Phase 4 范围冲突（Q0）**：原始规范包含 TaskDetail/PhaseDetail，本次指令排除；必须先确认，否则实施与验收口径不一致。
2. **父级可用性 API 缺口（Q11/R13）**：任务列表无法判断目标/阶段是否已软删除；阶段改链接会产生坏链。需产品决定是否授权后端补充可用性字段，或本阶段保留阶段文本。
3. **排序稳定性（Q5/R06）**：`updatedAt DESC` 无 tie-breaker；恢复会改 `updatedAt` 使任务前移。建议后端另立任务修复；Phase 4 不新增前端排序选择器。
4. **目标筛选项 200 上限（R03）**：与 Phase 2 F-08（目标列表超过 200 条）同类；Phase 4 可先显示范围提示/失败重试，跨页加载目标需单独设计。
5. **N+1 查询观察**：`listTasks` 每任务查一次最近执行；`/goals?pageSize=200` 每目标查阶段/任务。当前 pageSize=20 可接受；数据量大时需后端优化，不属 Phase 4。
6. **关键词 LIKE 通配符**：`%`/`_` 未转义，属后端现状；Phase 4 不擅自改语义，登记为后续技术事项。
7. **请求竞态自动化测试**：Phase 3 已实现请求序号但未补专项自动化测试；Phase 4 应在本页面补单测/E2E，避免重复遗留。
8. **视觉/响应式未验证**：本报告未做浏览器验收；移动端侧栏并排、筛选栏高度、长文本溢出均需实测。

### 19.2 前序阶段与后续阶段

- **Phase 2 F-01 至 F-10**：均不构成 Phase 4 的直接前置依赖，不自动纳入。
  - F-01（手动指定下一步行动）：Overview 仅跳转 `/tasks`，不依赖任务列表改造；不纳入。
  - F-03（阻塞统计数据源）：属 Overview/Schedule 口径，不依赖任务列表；不纳入。
  - F-06（行内文字链接触控）：与任务列表触控相关，但属统一规范评估；Phase 4 新组件按移动端 44px 约定执行，不自动修改全站。
  - F-08（目标列表 >200 分页）：与目标筛选项 200 上限同类，但属 Overview 目标列表；Phase 4 可做前端提示/重试，不自动实现跨页目标选择。
  - F-10（导航激活/折叠按钮）：属 Phase 1 历史遗留，不纳入。
- **Phase 5**：Today/Records 的上下文与反向定位不在本阶段；TasksView 不修改它们。
- **Phase 6**：状态色统一（`statusTone` 中 `IN_PROGRESS` 为 `info`、`CANCELLED` 为 `danger` 等）与设计系统整理不在本阶段；任务列表沿用现有 `StatusBadge`，不单独改色。
- **TaskDetail / PhaseDetail 原始 Phase 4 内容**：若 Q0 选择完整 Phase 4，需另行审查并补充测试；本报告未对其做完整审计。

### 19.3 文档一致性事项

- `PHASE_1_IMPLEMENTATION_REPORT.md` / `PHASE_1_ACCEPTANCE_REPORT.md` 记录 TaskDetail/PhaseDetail 面包屑在 Phase 5，与 `FRONTEND_IMPLEMENTATION_PLAN.md` Phase 4 冲突；建议产品统一后更新文档（本次审查不改文档）。
- `PHASE_3_PRE_IMPLEMENTATION_AUDIT.md` §5.5 将 TasksView 留待 Phase 4，但未覆盖 TaskDetail/PhaseDetail 的 Phase 4 归属；本报告以 UI-001 与实施计划为准列出差异。

---

## 20. 最终审查结论

### 结论：READY WITH CONDITIONS

**依据：**

- **可以进入下一步的原因：**
  - `TasksView.vue` 的现状、数据流、API 语义、业务边界已可完整核对；现有页面具备筛选、分页、恢复、详情跳转基础，没有虚构执行模式/完成度。
  - 任务列表改造可以完全在前端 `TasksView` 范围内完成大部分目标，不需要改后端即可修复竞态、重复请求、分页回退、信息层级与三视图（当前页分组）。
  - 原始规范、前序阶段成果与测试基线清晰；Phase 3 组件与共享组件边界明确。
- **必须附带条件的原因：**
  1. **Q0 范围冲突未决**：原始 UI-001/实施计划包含 TaskDetail/PhaseDetail，本次指令排除；不确认就不能编写正式实施指令。
  2. **Q1–Q11 产品决策未确认**：布局、默认范围、筛选触发、URL、排序、视觉优先级、最近执行、恢复位置、批量操作、三视图/组件复用、父级软删除处理均影响实施方案与文件范围。
  3. **API 能力缺口**：父级可用性字段缺失导致“可进入对应目标/阶段”在软删除父级场景下无法可靠实现；稳定排序需后端另授权。
  4. **验证尚未执行**：本报告为静态审查，移动端/长文本/键盘/竞态需实施后通过单测、E2E 与浏览器验收。
- **不构成 NOT READY 的原因：**
  - 核心任务列表目标不依赖新的业务模型或数据库变更；在明确范围与降级策略后，可先用现有 API 完成 TasksView 改造。
  - 没有发现必须推翻现有任务/执行/计划语义的冲突；业务规则本身清晰。

### 进入实施前必须确认的条件

| 条件 | 对应问题 | 确认内容 |
| --- | --- | --- |
| C1 | Q0 | Phase 4 是否拆为 4A（TasksView）/4B（TaskDetail+PhaseDetail），或按原始规范完整实施并补充审查 |
| C2 | Q1 | 采用紧凑列表 + 三视图，还是仅卡片精修 |
| C3 | Q2 | 默认列表是否保持“当前计划 + 未软删除（含已完成/已取消）”；历史任务如何查看 |
| C4 | Q3 | 筛选触发采用兼容方案 C / 全部即时 / 全部提交；是否合并自动筛选请求 |
| C5 | Q4 | 是否同步筛选/视图/页码到 URL |
| C6 | Q5 | 是否接受 Phase 4 不加排序选择器、仅标注排序口径；稳定排序另立后端任务 |
| C7 | Q6/Q7 | 信息优先级与最近执行展示方式；确认不把单次结果当任务完成 |
| C8 | Q8/Q9 | 恢复按钮保持直接显示；不增加批量操作 |
| C9 | Q10/Q11 | 三视图当前页分组；父级软删除时采用 API 补充字段还是暂不链接阶段 |
| C10 | 测试/验收 | 接受本报告 §18 的测试矩阵与五视口人工验收；不以静态审查代替视觉验收 |

### 后续流程

1. 产品负责人审阅本报告，逐项确认 Q0–Q11，并记录决策。
2. 若选择 4A：基于确认结果编写 Phase 4 正式实施指令，明确允许修改文件、禁止修改范围、测试与验收标准。
3. 若选择完整 Phase 4：先补充 TaskDetail / PhaseDetail 实施前审查，再统一编写实施指令。
4. 实施完成后按既有流程输出实施报告、验收材料与测试结果。

**本报告到此结束。当前未获得实施授权，不进入 Phase 4 实施，不进入 Phase 5/6，等待产品负责人审核。**
