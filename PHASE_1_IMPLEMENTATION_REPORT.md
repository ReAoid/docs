# Phase 1 实施报告：基础布局与导航重构

> 实施范围：UI-001 与 `docs/frontend/FRONTEND_IMPLEMENTATION_PLAN.md` 中 Phase 1 的 10 项任务。
> 实施日期：2026-12-22
> 结论：**PASS**（未进入 Phase 2）

---

## 1. 修改文件清单

### 新增（9 个）

| 类型 | 路径 | 说明 |
| --- | --- | --- |
| 组件 | `apps/web/src/shared/components/PageHeader.vue` | 统一页面头部组件 |
| 组件 | `apps/web/src/shared/components/ContextBreadcrumb.vue` | 上下文面包屑组件 |
| 组件 | `apps/web/src/shared/components/RelatedObjectLinks.vue` | 关联对象链接组件 |
| 工具 | `apps/web/src/shared/utils/routes.ts` | 路由 Helper（集中生成路径并编码 ID） |
| 页面 | `apps/web/src/modules/overview/OverviewView.vue` | `/overview` 基础占位页（无真实数据） |
| 测试 | `apps/web/src/shared/components/PageHeader.spec.ts` | 2 个用例 |
| 测试 | `apps/web/src/shared/components/ContextBreadcrumb.spec.ts` | 3 个用例 |
| 测试 | `apps/web/src/shared/components/RelatedObjectLinks.spec.ts` | 2 个用例 |
| 测试 | `apps/web/src/shared/utils/routes.spec.ts` | 3 个用例 |

### 修改（8 个）

| 路径 | 修改性质 |
| --- | --- |
| `apps/web/src/app/router.ts` | 根路径重定向改为 `/overview`；新增 `/overview` 路由；其余路由不变 |
| `apps/web/src/app/layouts/AppLayout.vue` | 一级导航调整为 5 项 + 设置置底；新增侧边栏折叠（本地持久化）；移动端 6 项紧凑底栏 |
| `apps/web/src/modules/today/TodayView.vue` | 页面头部改用 `PageHeader`，业务逻辑与文案不变 |
| `apps/web/src/modules/goals/GoalsView.vue` | 页面头部改用 `PageHeader`，业务逻辑与文案不变 |
| `apps/web/src/modules/tasks/TasksView.vue` | 页面头部改用 `PageHeader`，业务逻辑与文案不变 |
| `apps/web/src/modules/records/RecordsView.vue` | 页面头部改用 `PageHeader`，业务逻辑与文案不变 |
| `apps/web/src/modules/settings/SettingsView.vue` | 页面头部改用 `PageHeader`，业务逻辑与文案不变 |
| `tests/e2e/app.spec.ts` | 按 B-10 对齐既有用例基线；新增总览入口、旧路由兼容、侧边栏折叠、320/360/390 响应式用例 |

### 删除（0 个）

无。

### 明确未修改

- 后端：`apps/server/**`、`packages/shared/**`、`packages/schemas/**` 未改动。
- 数据与 API：无数据库迁移、无接口签名/响应结构变化。
- 全局样式：`apps/web/src/assets/main.css` 未改动（复用既有 `.page-header`、`.page-heading`、`.eyebrow`、`.page-title`、`.page-subtitle`、`.btn*`、`.card*` 与 CSS 变量）。
- 既有共享组件：`EmptyState`、`ErrorBlock`、`LoadingBlock`、`StatusBadge`、`BaseModal`、`ConfirmDialog`、`ToastHost` 未改动。
- 业务页面逻辑：Today / Goals / Tasks / Records / Settings 仅替换头部模板结构，脚本、请求、事件、文案均未改动。

---

## 2. 修改内容

### 2.1 主导航调整

- 一级导航（桌面侧边栏「一级导航」）固定为 5 项：**总览 / 今日 / 目标 / 任务 / 行动记录**，顺序与 `routes` 一致。
- **设置**移出主导航列表，放在侧边栏底部独立导航区「设置导航」，与用户信息块相邻，仍在所有桌面页面可达。
- 侧边栏 CTA「创建目标」链接保持进入目标页并带 `?new=1` 查询参数（行为与改动前一致）。
- 移动端顶部品牌与桌面品牌均指向 `/overview`。

### 2.2 全局布局调整（含侧边栏折叠）

- 桌面侧边栏新增折叠按钮（`收起侧边栏` / `展开侧边栏`，`aria-expanded` 同步），折叠后宽度由 `252px` 变为 `76px`，仅保留图标与底部设置图标，图标项通过 `title` 保留可读名称。
- 折叠状态写入 `localStorage`（key：`actionos.sidebar.collapsed`，读写均带 `try/catch` 容错），刷新后保持；主内容区 `margin-left` 随 `--current-sidebar-width` 过渡，不遮挡内容。
- 960px 以下隐藏桌面侧边栏，`--current-sidebar-width` 强制为 `0px`（含已折叠状态），恢复顶部栏 + 底部导航布局。

### 2.3 移动端导航适配

- 底部导航采用 B-05 首选的 **6 项紧凑布局**：总览 / 今日 / 目标 / 任务 / 记录 / 设置。
  - 「行动记录」在移动端显示短标签「记录」，但 `aria-label` 仍为「行动记录」，桌面/移动无障碍名称一致。
  - 网格 `repeat(6, minmax(0, 1fr))`，每项 `min-height: 54px`，标签单行省略且实测未截断。
- 主内容区底部预留 `calc(70px + env(safe-area-inset-bottom))`，大于底栏实际高度（实测 65.4px），不遮挡内容。
- 因 320px 实测无溢出、无截断，**未触发 B-05 回退方案**。

### 2.4 页面头部统一

- 新增 `PageHeader`，并接入 Today / Goals / Tasks / Records / Settings 五个一级页面。
- 保持各页原有标题、副标题、操作按钮与事件绑定不变；Goals 页面继续使用已批准规范 UI-GOALS-001 的标题「我的目标」与主操作「新建目标」。
- `PageHeader` 根元素仍为 `<header class="page-header">`，原有 `.page-header` 选择器与各页样式（如 `.goals-header`）继续生效。

### 2.5 `/overview` 占位页

- 新增 `/overview` 路由与 `OverviewView.vue`。
- 页面仅包含 `PageHeader` 与 `EmptyState` 说明 + 前往今日/查看目标入口；**不调用任何 API、不展示统计数字、不使用模拟数据**。
- 根路径 `''` 重定向由 `/today` 改为 `/overview`（B-11），旧路由全部保留可直接访问。

### 2.6 路由 Helper

- 新增 `shared/utils/routes.ts`，导出 `routes` 对象，集中生成全部页面路径，并对动态 ID 执行 `encodeURIComponent`。
- 当前 `AppLayout`、`OverviewView`、`TasksView` 已改用 `routes`；其余页面可在后续阶段逐步替换，不影响现有行为。

### 2.7 测试基线对齐（B-10）

- 修改前已记录 E2E 既有失败（2 项，见第 6 节），确认为测试断言与已批准 UI 规范漂移，而非产品缺陷。
- 本次仅更新过时断言与新增 Phase 1 验收用例，**未修改任何产品文案或行为以迎合旧测试**。

---

## 3. 组件实现

### 3.1 新建组件

| 组件 | 职责 | 关键接口 |
| --- | --- | --- |
| `PageHeader.vue` | 统一页面头部结构：eyebrow、H1 标题、副标题、扩展信息、右侧操作区 | props：`eyebrow?`、`title`（必填）、`description?`、`titleId?`；slots：默认插槽（meta 区）、`actions` |
| `ContextBreadcrumb.vue` | 展示当前对象的上下文路径，末项标记 `aria-current="page"`，父级可点击 | props：`items: ContextBreadcrumbItem[]`（`label`、可选 `to`）、`ariaLabel`（默认「面包屑导航」）；自动过滤空白段；无可见项时不渲染 `<nav>` |
| `RelatedObjectLinks.vue` | 以分组形式展示关联对象链接/文本，可带图标与状态徽标 | props：`items: RelatedObjectLinkItem[]`（`label`、可选 `to`/`icon`/`status`/`statusLabel`）、`label?`、`ariaLabel`；有 `to` 渲染 `RouterLink`，否则渲染纯文本 `span` |

### 3.2 新建工具

| 文件 | 职责 |
| --- | --- |
| `shared/utils/routes.ts` | 所有已知路由的路径生成函数，动态 ID 统一编码；避免页面内硬编码路径 |

### 3.3 复用组件与能力

- `EmptyState`：用于 `/overview` 占位说明与入口按钮。
- `StatusBadge`：`RelatedObjectLinks` 内可选状态展示，复用既有状态配色与文案机制。
- `RouterLink` / `lucide-vue-next` 图标（`LayoutDashboard`、`PanelLeftClose`、`PanelLeftOpen`、`ChevronRight` 等）。
- 全局样式类与 CSS 变量：不新增全局样式，组件均使用 scoped CSS 与既有 token。

### 3.4 尚未接入的说明

- `ContextBreadcrumb` 与 `RelatedObjectLinks` 已实现并通过单元测试，但按实施计划**不在 Phase 1 接入详情页**，将在 Phase 3（GoalDetail）/ Phase 5（PhaseDetail / TaskDetail / RecordDetail）中使用，避免提前改动详情页结构与业务操作。

---

## 4. 路由变化

| 路由 | 变化 | 名称 | 说明 |
| --- | --- | --- | --- |
| `/overview` | **新增** | `overview` | 懒加载 `OverviewView.vue`，`meta.title = '总览'`，占位页 |
| `/` | **调整** | — | 重定向由 `/today` 改为 `/overview`（B-11） |
| `/today` | 保留 | `today` | 行为与内容不变 |
| `/goals` | 保留 | `goals` | 行为与内容不变 |
| `/goals/:goalId` | 保留 | `goal-detail` | 未改动 |
| `/goals/:goalId/plan` | 保留 | `goal-plan` | 未改动 |
| `/goals/:goalId/review` | 保留 | `goal-review` | 未改动 |
| `/goals/:goalId/ai` | 保留 | `goal-ai` | 未改动 |
| `/goals/:goalId/versions` | 保留 | `goal-versions` | 未改动 |
| `/goals/:goalId/phases/:phaseId` | 保留 | `phase-detail` | 未改动 |
| `/tasks` | 保留 | `tasks` | 仅头部接入 `PageHeader` |
| `/tasks/:taskId` | 保留 | `task-detail` | 未改动 |
| `/records` | 保留 | `records` | 仅头部接入 `PageHeader` |
| `/records/:recordId` | 保留 | `record-detail` | 未改动 |
| `/settings` | 保留 | `settings` | 仅头部接入 `PageHeader` |
| 未匹配路径 | 保留 | `not-found` | 未改动 |

兼容性：除根路径默认落地页外，所有旧路径、路由名称与参数格式保持不变；外部书签或直接访问 `/today` 等旧路径均可正常打开。

---

## 5. 响应式验证

在 Playwright（Chromium）中按真实视口加载 `/today` 并测量 DOM 几何数据，同时断言无横向溢出、导航项在视口内、标签不截断、点击高度 ≥44px、主内容底部留白不小于底栏高度。

| 指标 | 320×568 | 360×740 | 390×844 |
| --- | --- | --- | --- |
| `document.documentElement.scrollWidth` / `innerWidth` | 320 / 320 | 360 / 360 | 390 / 390 |
| 横向溢出 | 无 | 无 | 无 |
| 底栏 `scrollWidth` / `clientWidth` | 320 / 320 | 360 / 360 | 390 / 390 |
| 底栏项数量 | 6 | 6 | 6 |
| 单项宽度 | 51.7px | 58.4px | 63.4px |
| 单项高度（点击区域） | 54px | 54px | 54px |
| 项边界（首项 left / 末项 right） | 4.8 / 315.2 | 4.8 / 355.2 | 4.8 / 385.2 |
| 标签截断 | 全部未截断 | 全部未截断 | 全部未截断 |
| 底栏总高度 | 65.4px | 65.4px | 65.4px |
| 主内容区底部留白 | 70px | 70px | 70px |
| 顶部栏高度预留（`padding-top`） | 58px | 58px | 58px |
| 标签顺序 | 总览/今日/目标/任务/记录/设置 | 同左 | 同左 |

桌面侧边栏（E2E 验证）：展开宽度 >150px（`--sidebar-width: 252px`），折叠后 76px（位于 44–100px 区间），折叠/展开带过渡动画并在刷新后保持状态。

结论：6 项紧凑底栏在 320/360/390 三个视口均可用，**无需回退到 5 项方案**。

---

## 6. 测试结果

### 6.1 改前基线

| 检查项 | 结果 | 说明 |
| --- | --- | --- |
| `pnpm typecheck` | PASS | 全部 workspace 通过 |
| `pnpm lint` | PASS | 无告警/错误 |
| 前端单元测试（`pnpm --filter @actionos/web test`） | PASS：4 文件 / 9 用例 | 既有用例全部通过 |
| 服务端测试（默认 Node 22） | FAIL：75/75 | **环境问题**：`better-sqlite3` 原生模块为 Node 24 ABI（NODE_MODULE_VERSION 137），默认 PATH 的 Node 为 v22.23.4 |
| 服务端测试（Node 24.11.0） | PASS：7 文件 / 75 用例 | 与 README 验证版本一致 |
| `pnpm build` | PASS | server + web 构建成功 |
| E2E（Node 24.11.0） | 4 通过 / 2 失败 | 失败 1：`app.spec.ts` 完整闭环查找按钮「创建目标」，实际已按 UI-GOALS-001 为「新建目标」；失败 2：移动端用例期望 H1「你想实现什么？」，实际已按 UI-GOALS-001 为「我的目标」。均为测试断言过时，属既有失败 |

### 6.2 改后结果

| 检查项 | 结果 | 与改前对比 |
| --- | --- | --- |
| `pnpm typecheck` | PASS | 无回归 |
| `pnpm lint` | PASS | 无回归 |
| 前端单元测试 | PASS：8 文件 / 19 用例 | 新增 4 个测试文件、10 个用例，全部通过 |
| 服务端测试（Node 24.11.0） | PASS：7 文件 / 75 用例 | 无回归（未改动服务端） |
| `pnpm build` | PASS | 无回归 |
| E2E（Node 24.11.0） | PASS：11/11 | 原 2 个过时断言修正，新增 5 个用例（总览与旧路由、侧边栏折叠、320/360/390 响应式）全部通过 |

### 6.3 失败区分

- **既有失败（环境）**：默认 Node 22 下 `better-sqlite3` ABI 不匹配，改前改后一致，非本次改动引入；使用仓库 README 验证版本 Node 24.11.0 后服务端测试 75/75 通过。
- **既有失败（测试漂移）**：E2E 中「创建目标」按钮名、「你想实现什么？」标题两处过时断言，已在 B-10 确认后按已批准规范更新；修正后进一步暴露出创建抽屉内两处同样过时的字段标签（「描述」→「背景描述」、「整体完成标准」→「目标验收标准」），一并按现有界面更新，完整闭环用例全流程通过。
- **开发过程临时失败（均已修复，无残留）**：
  - 新增 `ContextBreadcrumb.spec.ts` 中 2 个断言写法错误（单段时末项不渲染链接；示例标签文本本身含「阶段」），已修正测试预期，组件行为未改。
  - 侧边栏折叠 E2E 首次断言在宽度过渡动画中途取值，改为轮询等待过渡结束后通过。
- **新增失败**：0。

---

## 7. 业务边界检查

| 检查项 | 结果 |
| --- | --- |
| 是否修改后端代码 / 数据库结构 / API 契约 | 否，`apps/server`、`packages/shared`、`packages/schemas` 零改动 |
| 是否修改 Goal / Phase / Task 模型与状态机 | 否 |
| 是否修改执行、记录、验收规则 | 否，详情页与业务弹窗未改动 |
| 是否接入 Overview 真实数据或统计 | 否，占位页无 API 调用、无数字、无模拟数据 |
| 是否提前实现 GoalDetail 树 / Tasks 分组 / PhaseDetail / WorkPlan Review | 否，未触碰 |
| 是否把 WorkPlan 草稿当作正式计划 | 否，未改动相关逻辑与文案 |
| 是否把阶段 `sequence` 当作依赖 | 否，未新增依赖展示 |
| 是否虚构 `executionMode`、`phaseDependencies`、`BLOCKED` 等不存在字段/状态 | 否 |
| 是否误用 `GoalOverview.tasks[].dependencyCount` | 否，未使用该字段 |
| 是否修改产品文案或行为以通过旧测试 | 否，仅更新过时测试断言以匹配已批准规范与现状 |
| 是否保留旧路由兼容 | 是，除根路径默认落地 `/overview` 外全部保留 |

---

## 8. 遗留问题

1. **组件待接入**：`ContextBreadcrumb`、`RelatedObjectLinks` 已就绪但尚未在详情页使用，按计划在 Phase 3/5 接入；当前不影响 Phase 1 验收。
2. **路由 Helper 覆盖范围**：目前仅 `AppLayout`、`OverviewView`、`TasksView` 使用 `routes`，其余页面仍存在硬编码路径；可在后续阶段顺手替换，不属于 Phase 1 阻塞项。
3. **待产品确认决策**：A-01（阻塞定义）、A-02（下一步行动定义）、A-03（待处理摘要口径与范围）仍未确认，将影响 Phase 2 总览真实数据实现，需在进入 Phase 2 前确认。
4. **测试运行环境**：本机默认 PATH 的 Node 为 22，运行服务端测试与 E2E 需使用 Node 24.11.0（README 已验证版本）；这是环境差异，非代码缺陷，建议后续在脚本或文档中固化版本提示。
5. **响应式验证方式**：本次通过 DOM 几何测量与 E2E 断言验证 320/360/390 视口，未提交视觉截图基线；若后续需要视觉回归，可在后续阶段引入截图对比。
6. **未触发回退**：移动端 6 项方案在 320px 下可用，B-05 回退方案（5 项 + 设置入顶部栏/更多）保持备用，未实施。

---

## 9. Phase 1 验收结论

**PASS**

- Phase 1 要求的 10 项任务全部完成：主导航调整、全局布局与侧边栏折叠、`PageHeader`、`ContextBreadcrumb`、`RelatedObjectLinks`、路由 Helper、`/overview` 占位页与根路径调整、旧路由兼容、移动端 6 项导航及 320/360/390 实测、组件与回归测试。
- 改后所有质量门禁通过：typecheck、ESLint、前端单元测试 19/19、服务端测试 75/75（Node 24.11.0）、Build、E2E 11/11。
- 未触碰任何后端、数据模型、API、业务规则与 Phase 2+ 范围；未使用模拟数据或虚构字段。
- 遗留项均为计划内的后续阶段工作或待产品确认事项，不构成 Phase 1 阻塞。

**按指令在此停止，不进入 Phase 2。**
