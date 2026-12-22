# Phase 3 源码审查材料（人工代码审查用）

- 项目：ActionOS（`apps/web` 前端重构 Phase 3：GoalDetail 目标详情与层级结构重构）
- 实施规范：UI-PHASE-03 v1.1
- 生成日期：2026-12-22
- 采集方式：只读采集当前工作区，未修改任何业务代码，未执行格式化，未执行 commit / push / reset / checkout / stash。
- 材料形式：Markdown 文档（按本次要求不使用压缩包）。
- 说明：本文件位于 `docs/frontend/`（`docs/` 已被 `.gitignore` 忽略），不会改变 `git status` 输出，也不会进入版本库。

- 生成时间：2026-12-22 19:18:28    
- 当前分支：`main`
- 当前 HEAD：`153719f036936ce8631318a7a85a72597a88db18`（`153719f feat(web): 完成 Phase 2 Overview 总览页面`）
- Phase 3 基线：`153719f`（Phase 2 Commit）

---

## 1. Git 状态确认

### 1.1 当前分支与 HEAD

```text
git branch --show-current
main

git rev-parse HEAD
153719f036936ce8631318a7a85a72597a88db18

git log -1 --oneline
153719f feat(web): 完成 Phase 2 Overview 总览页面
```

### 1.2 是否仍基于 `153719f`

```text
Phase 3 baseline: 153719f
git merge-base HEAD 153719f: 153719f036936ce8631318a7a85a72597a88db18
git rev-list --count 153719f..HEAD: 0
git rev-list --count HEAD..153719f: 0
staged changes (git diff --cached --name-only): 0 file(s)
结论：PASS —— 当前 HEAD 即 153719f（Phase 2 基线），Phase 3 的修改全部是工作区中未提交的改动，仍基于 153719f。
```

### 1.3 `git status --short`

```text
 M apps/web/src/modules/goals/GoalDetailView.vue
 M tests/e2e/app.spec.ts
?? apps/web/src/shared/components/hierarchy/
```

### 1.4 `git status --short --untracked-files=all`（展开未跟踪目录）

```text
 M apps/web/src/modules/goals/GoalDetailView.vue
 M tests/e2e/app.spec.ts
?? apps/web/src/shared/components/hierarchy/GoalHierarchyTree.spec.ts
?? apps/web/src/shared/components/hierarchy/GoalHierarchyTree.vue
?? apps/web/src/shared/components/hierarchy/PhaseTreeNode.vue
?? apps/web/src/shared/components/hierarchy/TaskTreeNode.vue
?? apps/web/src/shared/components/hierarchy/hierarchyModel.spec.ts
?? apps/web/src/shared/components/hierarchy/hierarchyModel.ts
```

说明：

- `apps/web/src/modules/goals/GoalDetailView.vue` 与 `tests/e2e/app.spec.ts` 为已跟踪修改文件（未暂存）。
- `apps/web/src/shared/components/hierarchy/` 为未跟踪的新增目录，包含 6 个文件：`hierarchyModel.ts`、`GoalHierarchyTree.vue`、`PhaseTreeNode.vue`、`TaskTreeNode.vue`、`hierarchyModel.spec.ts`、`GoalHierarchyTree.spec.ts`。
- 无已暂存改动（`git diff --cached` 为空）。
- 未执行任何 Git 写操作（commit / push / reset / checkout / stash）。

---

## 2. `git diff HEAD`（已跟踪修改文件）

### 2.1 `git diff HEAD --stat`

```text
 apps/web/src/modules/goals/GoalDetailView.vue | 214 +++++++-------------------
 tests/e2e/app.spec.ts                         | 184 +++++++++++++++++++++-
 2 files changed, 236 insertions(+), 162 deletions(-)
```

### 2.2 `apps/web/src/modules/goals/GoalDetailView.vue` 完整 diff

```diff
diff --git a/apps/web/src/modules/goals/GoalDetailView.vue b/apps/web/src/modules/goals/GoalDetailView.vue
index 8042d19..e36e8cc 100644
--- a/apps/web/src/modules/goals/GoalDetailView.vue
+++ b/apps/web/src/modules/goals/GoalDetailView.vue
@@ -2,7 +2,6 @@
 import { computed, onMounted, ref, watch } from 'vue'
 import { RouterLink, useRoute, useRouter } from 'vue-router'
 import {
-  ArrowLeft,
   ArrowRight,
   CalendarRange,
   CircleAlert,
@@ -13,7 +12,6 @@ import {
   Network,
   Pause,
   Play,
-  Plus,
   RefreshCw,
   RotateCcw,
   ShieldCheck,
@@ -28,7 +26,10 @@ import EmptyState from '../../shared/components/EmptyState.vue'
 import ErrorBlock from '../../shared/components/ErrorBlock.vue'
 import LoadingBlock from '../../shared/components/LoadingBlock.vue'
 import StatusBadge from '../../shared/components/StatusBadge.vue'
+import ContextBreadcrumb from '../../shared/components/ContextBreadcrumb.vue'
+import GoalHierarchyTree from '../../shared/components/hierarchy/GoalHierarchyTree.vue'
 import { useAppStore } from '../../stores/app'
+import { routes } from '../../shared/utils/routes'
 import {
   acceptanceResultLabel,
   formatDate,
@@ -76,6 +77,14 @@ const progressWidth = computed(() => {
   if (!overview.value?.progress || overview.value.progress.totalPhases === 0) return '0%'
   return `${Math.round((overview.value.progress.acceptedPhases / overview.value.progress.totalPhases) * 100)}%`
 })
+const breadcrumbItems = computed(() => {
+  if (!goal.value) return []
+  return [
+    { label: '目标', to: routes.goals() },
+    { label: goal.value.title },
+  ]
+})
+let latestRequestId = 0
 
 const nextAction = computed<{
   eyebrow: string
@@ -90,7 +99,7 @@ const nextAction = computed<{
   const currentGoal = value?.goal
   if (!value || !currentGoal) return null
   if (currentGoal.status === 'TERMINATED') {
-    return { eyebrow: '已结束', title: '这个目标已经终止。', description: '已终止的目标不能恢复。已有计划版本、执行事实、反馈和验收记录继续保留。', label: '查看版本历史', to: `/goals/${goalId.value}/versions` }
+    return { eyebrow: '已结束', title: '这个目标已经终止。', description: '已终止的目标不能恢复。已有计划版本、执行事实、反馈和验收记录继续保留。', label: '查看版本历史', to: routes.goalVersions(goalId.value) }
   }
   if (currentGoal.status === 'COMPLETED') {
     return { eyebrow: '目标已完成', title: '目标已经通过独立验收。', description: '如果还需要继续推进，请到 Working Plan 做正式变更并提交新版本；完成后会进入重新打开流程，历史验收仍保留。', label: '查看目标验收历史', run: () => (activeTab.value = 'acceptance') }
@@ -106,10 +115,10 @@ const nextAction = computed<{
       if (value.prerequisites.met) {
         return { eyebrow: '进入验收', title: '目标已具备验收前置条件。', description: '确认进入待验收状态，然后独立执行目标验收。', label: '申请进入待验收', run: () => void goalAction('REQUEST_ACCEPTANCE'), tone: 'accent' }
       }
-      return { eyebrow: '检查计划', title: '当前正式计划还没有可执行阶段。', description: '请到 Working Plan 添加阶段或调整计划。', label: '打开 Working Plan', to: `/goals/${goalId.value}/plan` }
+      return { eyebrow: '检查计划', title: '当前正式计划还没有可执行阶段。', description: '请到 Working Plan 添加阶段或调整计划。', label: '打开 Working Plan', to: routes.goalPlan(goalId.value) }
     }
     const phase = currentPhase.value
-    if (phase.status === 'NOT_STARTED') return { eyebrow: '当前阶段 · 未开始', title: `准备开始「${phase.name}」。`, description: '前置阶段已经验收通过。由你明确开始后，阶段才会进入 ACTIVE。', label: '开始阶段', run: () => void phaseAction(phase, 'START'), to: `/goals/${goalId.value}/phases/${phase.id}` }
+    if (phase.status === 'NOT_STARTED') return { eyebrow: '当前阶段 · 未开始', title: `准备开始「${phase.name}」。`, description: '前置阶段已经验收通过。由你明确开始后，阶段才会进入 ACTIVE。', label: '开始阶段', run: () => void phaseAction(phase, 'START'), to: routes.phaseDetail(goalId.value, phase.id) }
     if (phase.status === 'ACTIVE') return { eyebrow: '当前阶段 · 进行中', title: `推进「${phase.name}」中的任务。`, description: `阶段内有 ${phase.progress.completedTasks} / ${phase.progress.totalTasks} 项必要任务已经完成。单次执行 100% 不会自动完成任务，也不会自动通过阶段验收。`, label: '查看阶段与任务', run: () => (activeTab.value = 'structure') }
     if (phase.status === 'PENDING_ACCEPTANCE') return { eyebrow: '当前阶段 · 待阶段验收', title: `「${phase.name}」已经具备验收条件。`, description: '任务完成只代表可以进入待验收，不等于阶段通过。请独立查看验收标准与证据。', label: '执行阶段验收', run: () => openPhaseAcceptance(phase), tone: 'accent' }
     if (phase.status === 'ON_HOLD') {
@@ -118,7 +127,7 @@ const nextAction = computed<{
     }
   }
   if (!value.hasPhases) {
-    if (tasks.value.length === 0) return { eyebrow: '无阶段目标', title: '还没有当前计划任务。', description: '无阶段目标不需要虚构阶段。请在 Working Plan 中直接添加具体、可执行的任务。', label: '打开 Working Plan', to: `/goals/${goalId.value}/plan` }
+    if (tasks.value.length === 0) return { eyebrow: '无阶段目标', title: '还没有当前计划任务。', description: '无阶段目标不需要虚构阶段。请在 Working Plan 中直接添加具体、可执行的任务。', label: '打开 Working Plan', to: routes.goalPlan(goalId.value) }
     if (unfinishedTasks.value.length === 0) {
       if (value.prerequisites.met) return { eyebrow: '等待目标验收', title: '所有必要任务已经完成。', description: '任务完成不等于目标完成。请明确申请进入待验收，再独立确认目标验收。', label: '申请进入待验收', run: () => void goalAction('REQUEST_ACCEPTANCE'), tone: 'accent' }
       return { eyebrow: '处理前置条件', title: '目标验收前置条件尚未满足。', description: value.prerequisites.reasons.join(' ') || '请检查计划与依赖关系。', label: '查看目标验收', run: () => (activeTab.value = 'acceptance') }
@@ -129,16 +138,19 @@ const nextAction = computed<{
 })
 
 async function load() {
+  const requestId = ++latestRequestId
   loading.value = true
   error.value = ''
   try {
     const result = await api.get<GoalOverview>(`/goals/${goalId.value}/overview`)
+    if (requestId !== latestRequestId) return
     overview.value = result.data
     priorityDraft.value = result.data.goal.priority
   } catch (e) {
+    if (requestId !== latestRequestId) return
     error.value = errorMessage(e)
   } finally {
-    loading.value = false
+    if (requestId === latestRequestId) loading.value = false
   }
 }
 
@@ -200,7 +212,7 @@ async function runConfirm() {
       await api.delete(`/goals/${goalId.value}`)
       app.notify('目标已软删除，可在目标列表开启「包含已删除」后恢复。', 'success')
       confirm.value = null
-      await router.push('/goals')
+      await router.push(routes.goals())
     }
   } catch (e) {
     app.notify(errorMessage(e), 'error')
@@ -247,13 +259,16 @@ function openGoalAcceptance() {
 }
 
 function openReopenPlan(phase: Phase) {
-  void router.push({ path: `/goals/${goalId.value}/plan`, query: { reopen: phase.id } })
+  void router.push({ path: routes.goalPlan(goalId.value), query: { reopen: phase.id } })
 }
 
 watch(
   goalId,
   () => {
     activeTab.value = 'overview'
+    overview.value = null
+    error.value = ''
+    loading.value = true
     void load()
   },
 )
@@ -262,13 +277,13 @@ onMounted(() => void load())
 
 <template>
   <div class="page goal-detail-page">
-    <RouterLink to="/goals" class="back-link"><ArrowLeft :size="16" aria-hidden="true" />返回目标列表</RouterLink>
-
     <ErrorBlock v-if="error" :message="error" @retry="load" />
     <template v-else-if="loading && !overview">
       <section class="card card-pad"><LoadingBlock :rows="5" label="正在读取目标概览" /></section>
     </template>
     <template v-else-if="overview && goal">
+      <ContextBreadcrumb :items="breadcrumbItems" class="goal-breadcrumb" />
+
       <header class="goal-header">
         <div class="goal-header-main">
           <div class="badge-row">
@@ -286,16 +301,16 @@ onMounted(() => void load())
           </div>
         </div>
         <div class="goal-header-actions">
-          <RouterLink :to="`/goals/${goalId}/plan`" class="btn btn-primary">
+          <RouterLink :to="routes.goalPlan(goalId)" class="btn btn-primary">
             <FilePenLine :size="17" aria-hidden="true" />编辑 Working Plan
           </RouterLink>
-          <RouterLink :to="`/goals/${goalId}/review`" class="btn btn-secondary">
+          <RouterLink :to="routes.goalReview(goalId)" class="btn btn-secondary">
             <Network :size="16" aria-hidden="true" />审查整个 WorkPlan
           </RouterLink>
-          <RouterLink :to="`/goals/${goalId}/ai`" class="btn btn-secondary">
+          <RouterLink :to="routes.goalAi(goalId)" class="btn btn-secondary">
             <Sparkles :size="16" aria-hidden="true" />AI 辅助
           </RouterLink>
-          <RouterLink :to="`/goals/${goalId}/versions`" class="btn btn-secondary">
+          <RouterLink :to="routes.goalVersions(goalId)" class="btn btn-secondary">
             <History :size="17" aria-hidden="true" />版本历史
           </RouterLink>
 
@@ -345,7 +360,7 @@ onMounted(() => void load())
 
       <div v-if="overview.workspace.hasUncommittedChanges" class="notice-bar" role="status">
         <span><strong>Working Plan 有未提交修改。</strong> 草稿不会影响当前的今日行动或正式版本；提交后才会生成新的正式计划版本。</span>
-        <RouterLink :to="`/goals/${goalId}/plan`" class="btn btn-sm btn-accent">审阅并提交</RouterLink>
+        <RouterLink :to="routes.goalPlan(goalId)" class="btn btn-sm btn-accent">审阅并提交</RouterLink>
       </div>
 
       <section v-if="nextAction" class="next-card card">
@@ -357,7 +372,7 @@ onMounted(() => void load())
         <div class="next-actions">
           <RouterLink v-if="nextAction.to" :to="nextAction.to" class="btn btn-primary btn-lg">{{ nextAction.label }}<ArrowRight :size="17" aria-hidden="true" /></RouterLink>
           <button v-else type="button" class="btn btn-lg" :class="nextAction.tone === 'accent' ? 'btn-accent' : 'btn-primary'" :disabled="Boolean(actionLoading)" @click="nextAction.run">{{ nextAction.label }}</button>
-          <RouterLink v-if="nextAction.to" :to="`/goals/${goalId}/plan`" class="text-link small">打开 Working Plan<ArrowRight :size="14" aria-hidden="true" /></RouterLink>
+          <RouterLink v-if="nextAction.to" :to="routes.goalPlan(goalId)" class="text-link small">打开 Working Plan<ArrowRight :size="14" aria-hidden="true" /></RouterLink>
         </div>
       </section>
 
@@ -397,8 +412,8 @@ onMounted(() => void load())
 
       <nav class="tabs" aria-label="目标详情分区">
         <button type="button" class="tab" :aria-selected="activeTab === 'overview'" role="tab" @click="activeTab = 'overview'">概览</button>
-        <button type="button" class="tab" :aria-selected="activeTab === 'structure'" role="tab" @click="activeTab = 'structure'">阶段与任务<span class="tab-count">{{ phases.length || tasks.length }}</span></button>
-        <button type="button" class="tab" :aria-selected="activeTab === 'records'" role="tab" @click="activeTab = 'records'">行动与反馈<span class="tab-count">{{ overview.recentRecords.length }}</span></button>
+        <button type="button" class="tab" :aria-selected="activeTab === 'structure'" role="tab" @click="activeTab = 'structure'">阶段与任务<span class="tab-count">{{ phases.length }} 阶段 · {{ tasks.length }} 任务</span></button>
+        <button type="button" class="tab" :aria-selected="activeTab === 'records'" role="tab" @click="activeTab = 'records'">行动与反馈<span class="tab-count">最近</span></button>
         <button type="button" class="tab" :aria-selected="activeTab === 'acceptance'" role="tab" @click="activeTab = 'acceptance'">目标验收<span class="tab-count">{{ overview.goalAcceptances.length }}</span></button>
       </nav>
 
@@ -411,7 +426,7 @@ onMounted(() => void load())
                   <h2 class="section-title">目标正式定义</h2>
                   <p class="section-kicker">这些字段只能通过 Working Plan 正式提交来修改。</p>
                 </div>
-                <RouterLink :to="`/goals/${goalId}/plan`" class="text-link">在 Working Plan 中编辑<ArrowRight :size="15" aria-hidden="true" /></RouterLink>
+                <RouterLink :to="routes.goalPlan(goalId)" class="text-link">在 Working Plan 中编辑<ArrowRight :size="15" aria-hidden="true" /></RouterLink>
               </div>
               <dl class="definition-list">
                 <div>
@@ -454,7 +469,7 @@ onMounted(() => void load())
                     </span>
                     <div class="grow">
                       <div class="row between align-start">
-                        <RouterLink :to="`/goals/${goalId}/phases/${phase.id}`" class="roadmap-name">{{ phase.name }}</RouterLink>
+                        <RouterLink :to="routes.phaseDetail(goalId, phase.id)" class="roadmap-name">{{ phase.name }}</RouterLink>
                         <StatusBadge :status="phase.status" :label="phaseStatusLabel(phase.status)" />
                       </div>
                       <p class="tiny muted" style="margin: 0.25rem 0 0">{{ phase.expectedResult }}</p>
@@ -469,7 +484,7 @@ onMounted(() => void load())
                     <span class="muted small">这不是目标进度百分比。目标完成仍需要独立 GoalAcceptance。</span>
                   </div>
                   <div class="task-check-grid">
-                    <RouterLink v-for="task in tasks" :key="task.id" :to="`/tasks/${task.id}`" class="task-check-chip" :class="{ done: task.status === 'COMPLETED' }">
+                    <RouterLink v-for="task in tasks" :key="task.id" :to="routes.taskDetail(task.id)" class="task-check-chip" :class="{ done: task.status === 'COMPLETED' }">
                       <CircleCheck v-if="task.status === 'COMPLETED'" :size="16" aria-hidden="true" />
                       <span v-else class="unchecked-dot" aria-hidden="true" />
                       <span class="grow">{{ task.title }}</span>
@@ -489,14 +504,14 @@ onMounted(() => void load())
                 <div><dt>草稿状态</dt><dd><span class="badge" :class="overview.workspace.hasUncommittedChanges ? 'badge-warning' : 'badge-success'">{{ overview.workspace.hasUncommittedChanges ? '存在未提交修改' : '与正式版本一致' }}</span></dd></div>
                 <div><dt>最近保存</dt><dd>{{ formatDateTime(overview.workspace.updatedAt) }}</dd></div>
               </dl>
-              <RouterLink :to="`/goals/${goalId}/plan`" class="btn btn-secondary" style="width: 100%; margin-top: 0.9rem"><FilePenLine :size="16" aria-hidden="true" />打开 Working Plan</RouterLink>
+              <RouterLink :to="routes.goalPlan(goalId)" class="btn btn-secondary" style="width: 100%; margin-top: 0.9rem"><FilePenLine :size="16" aria-hidden="true" />打开 Working Plan</RouterLink>
             </section>
 
             <section v-if="overview.hasPhases" class="card card-pad">
               <h2 class="section-title" style="margin-bottom: 0.85rem">阶段概览</h2>
               <ul class="list-reset side-phase-list">
                 <li v-for="phase in phases" :key="phase.id">
-                  <RouterLink :to="`/goals/${goalId}/phases/${phase.id}`" class="side-phase card-interactive">
+                  <RouterLink :to="routes.phaseDetail(goalId, phase.id)" class="side-phase card-interactive">
                     <span class="grow"><strong>{{ phase.sequence }} · {{ phase.name }}</strong><small>{{ phase.progress.completedTasks }} / {{ phase.progress.totalTasks }} 项任务完成</small></span>
                     <StatusBadge :status="phase.status" :label="phaseStatusLabel(phase.status)" />
                   </RouterLink>
@@ -507,79 +522,17 @@ onMounted(() => void load())
         </div>
       </div>
 
-      <div v-else-if="activeTab === 'structure'" class="tab-panel stack-lg">
-        <section v-if="overview.hasPhases" class="stack">
-          <div class="section-heading" style="margin-bottom: 0">
-            <div>
-              <h2 class="section-title">阶段</h2>
-              <p class="section-kicker">每个阶段必须独立验收；阶段完成不自动等于目标完成。</p>
-            </div>
-          </div>
-          <article v-for="phase in phases" :key="phase.id" class="card card-pad phase-card">
-            <div class="phase-card-head">
-              <div class="phase-number" aria-hidden="true">{{ phase.sequence }}</div>
-              <div class="grow">
-                <div class="row between align-start" style="flex-wrap: wrap">
-                  <div>
-                    <RouterLink :to="`/goals/${goalId}/phases/${phase.id}`" class="phase-name">{{ phase.name }}</RouterLink>
-                    <p class="small muted" style="margin: 0.2rem 0 0">{{ phase.expectedResult }}</p>
-                  </div>
-                  <div class="badge-row">
-                    <StatusBadge :status="phase.status" :label="phaseStatusLabel(phase.status)" />
-                    <span v-if="phase.latestAcceptance" class="badge" :class="phase.latestAcceptance.result === 'PASS' ? 'badge-success' : 'badge-danger'">
-                      最近验收 {{ acceptanceResultLabel(phase.latestAcceptance.result) }}
-                    </span>
-                  </div>
-                </div>
-                <div class="meta-line">
-                  <span>{{ phase.progress.completedTasks }} / {{ phase.progress.totalTasks }} 项必要任务完成</span>
-                  <span v-if="phase.statusBeforeHold">暂停前状态：{{ phaseStatusLabel(phase.statusBeforeHold) }}</span>
-                </div>
-              </div>
-            </div>
-            <div class="phase-actions">
-              <RouterLink :to="`/goals/${goalId}/phases/${phase.id}`" class="btn btn-secondary btn-sm">查看阶段详情与验收历史</RouterLink>
-              <button v-if="phase.status === 'NOT_STARTED'" type="button" class="btn btn-primary btn-sm" :disabled="Boolean(actionLoading)" @click="phaseAction(phase, 'START')"><Play :size="15" aria-hidden="true" />开始阶段</button>
-              <button v-if="phase.status === 'ACTIVE'" type="button" class="btn btn-secondary btn-sm" :disabled="Boolean(actionLoading)" @click="phaseAction(phase, 'PAUSE')"><Pause :size="15" aria-hidden="true" />暂停阶段</button>
-              <button v-if="phase.status === 'PENDING_ACCEPTANCE'" type="button" class="btn btn-accent btn-sm" @click="openPhaseAcceptance(phase)"><ShieldCheck :size="15" aria-hidden="true" />执行阶段验收</button>
-              <button v-if="phase.status === 'ON_HOLD'" type="button" class="btn btn-primary btn-sm" :disabled="Boolean(actionLoading)" @click="phaseAction(phase, 'RESUME')"><Play :size="15" aria-hidden="true" />{{ phase.statusBeforeHold === 'ACCEPTED' ? '明确恢复阶段' : '恢复阶段' }}</button>
-              <button v-if="phase.status === 'ACCEPTED'" type="button" class="btn btn-secondary btn-sm" @click="openReopenPlan(phase)"><RotateCcw :size="15" aria-hidden="true" />通过正式计划重新打开</button>
-            </div>
-          </article>
-        </section>
-        <div v-else class="notice-bar">
-          <span><strong>这是一个无阶段目标。</strong> 系统不会为了显示进度而创建虚构阶段。</span>
-          <RouterLink :to="`/goals/${goalId}/plan`" class="btn btn-sm btn-secondary">在 Working Plan 中管理任务</RouterLink>
-        </div>
-
-        <section class="card card-pad">
-          <div class="section-heading">
-            <div>
-              <h2 class="section-title">当前正式计划任务</h2>
-              <p class="section-kicker">当前计划中的任务定义只能通过 Working Plan 修改；移出计划不等于软删除。</p>
-            </div>
-          </div>
-          <div v-if="tasks.length === 0">
-            <EmptyState title="还没有当前计划任务" description="任务定义在 Working Plan 中编辑并正式提交后，才会出现在当前正式计划中。">
-              <RouterLink :to="`/goals/${goalId}/plan`" class="btn btn-primary"><Plus :size="16" aria-hidden="true" />打开 Working Plan</RouterLink>
-            </EmptyState>
-          </div>
-          <div v-else class="data-table-wrap">
-            <table class="data-table">
-              <thead><tr><th>任务</th><th>所属阶段</th><th>生命周期</th><th>优先级</th><th>最近安排</th><th></th></tr></thead>
-              <tbody>
-                <tr v-for="task in tasks" :key="task.id">
-                  <td><RouterLink :to="`/tasks/${task.id}`" class="table-main-link">{{ task.title }}</RouterLink><div class="tiny muted">{{ truncate(task.description, 50) }}</div></td>
-                  <td>{{ task.phaseName ?? '无阶段' }}</td>
-                  <td><StatusBadge :status="task.status" :label="taskStatusLabel(task.status)" /></td>
-                  <td>{{ priorityLabel(task.priority) }}</td>
-                  <td class="small">{{ task.plannedDate ? `${formatShortDate(task.plannedDate)} ${task.plannedTime ?? ''}` : '尚未安排' }}</td>
-                  <td><RouterLink :to="`/tasks/${task.id}`" class="text-link">查看<ArrowRight :size="14" aria-hidden="true" /></RouterLink></td>
-                </tr>
-              </tbody>
-            </table>
-          </div>
-        </section>
+      <div v-else-if="activeTab === 'structure'" class="tab-panel">
+        <GoalHierarchyTree :goal-id="goalId" :phases="phases" :tasks="tasks">
+          <template #phase-actions="{ phase }">
+            <RouterLink :to="routes.phaseDetail(goalId, phase.id)" class="btn btn-secondary btn-sm">查看阶段详情与验收历史</RouterLink>
+            <button v-if="phase.status === 'NOT_STARTED'" type="button" class="btn btn-primary btn-sm" :disabled="Boolean(actionLoading)" @click="phaseAction(phase, 'START')"><Play :size="15" aria-hidden="true" />开始阶段</button>
+            <button v-if="phase.status === 'ACTIVE'" type="button" class="btn btn-secondary btn-sm" :disabled="Boolean(actionLoading)" @click="phaseAction(phase, 'PAUSE')"><Pause :size="15" aria-hidden="true" />暂停阶段</button>
+            <button v-if="phase.status === 'PENDING_ACCEPTANCE'" type="button" class="btn btn-accent btn-sm" @click="openPhaseAcceptance(phase)"><ShieldCheck :size="15" aria-hidden="true" />执行阶段验收</button>
+            <button v-if="phase.status === 'ON_HOLD'" type="button" class="btn btn-primary btn-sm" :disabled="Boolean(actionLoading)" @click="phaseAction(phase, 'RESUME')"><Play :size="15" aria-hidden="true" />{{ phase.statusBeforeHold === 'ACCEPTED' ? '明确恢复阶段' : '恢复阶段' }}</button>
+            <button v-if="phase.status === 'ACCEPTED'" type="button" class="btn btn-secondary btn-sm" @click="openReopenPlan(phase)"><RotateCcw :size="15" aria-hidden="true" />通过正式计划重新打开</button>
+          </template>
+        </GoalHierarchyTree>
       </div>
 
       <div v-else-if="activeTab === 'records'" class="tab-panel split-2">
@@ -590,7 +543,7 @@ onMounted(() => void load())
           <ul v-if="overview.recentRecords.length" class="list-reset record-row-list">
             <li v-for="record in overview.recentRecords" :key="record.id" class="record-row">
               <div class="grow">
-                <p class="record-title"><RouterLink :to="`/records/${record.id}`">{{ record.taskTitle }}</RouterLink></p>
+                <p class="record-title"><RouterLink :to="routes.recordDetail(record.id)">{{ record.taskTitle }}</RouterLink></p>
                 <div class="meta-line">
                   <span>{{ formatShortDate(record.recordDate) }}</span>
                   <span v-if="record.phaseName">{{ record.phaseName }}</span>
@@ -606,9 +559,9 @@ onMounted(() => void load())
             </li>
           </ul>
           <EmptyState v-else title="还没有执行记录" description="在日常安排中把任务放到某一天，系统才会生成 PENDING 记录。">
-            <RouterLink to="/tasks" class="btn btn-secondary">去任务页安排</RouterLink>
+            <RouterLink :to="routes.tasks()" class="btn btn-secondary">去任务页安排</RouterLink>
           </EmptyState>
-          <div style="margin-top: 1rem"><RouterLink to="/records" class="text-link">查看全部行动记录<ArrowRight :size="15" aria-hidden="true" /></RouterLink></div>
+          <div style="margin-top: 1rem"><RouterLink :to="routes.records()" class="text-link">查看全部行动记录<ArrowRight :size="15" aria-hidden="true" /></RouterLink></div>
         </section>
         <section class="card card-pad">
           <div class="section-heading">
@@ -716,19 +669,8 @@ onMounted(() => void load())
 </template>
 
 <style scoped>
-.back-link {
-  display: inline-flex;
-  align-items: center;
-  gap: 0.35rem;
+.goal-breadcrumb {
   align-self: flex-start;
-  font-size: 0.85rem;
-  font-weight: 650;
-  color: var(--color-muted-foreground);
-}
-
-.back-link:hover {
-  color: var(--color-primary-strong);
-  text-decoration: none;
 }
 
 .goal-header {
@@ -913,6 +855,7 @@ onMounted(() => void load())
   border-radius: 999px;
   background: rgba(148, 163, 184, 0.18);
   font-size: 0.7rem;
+  white-space: nowrap;
 }
 
 .tab[aria-selected='true'] .tab-count {
@@ -1133,49 +1076,6 @@ onMounted(() => void load())
   color: var(--color-muted-foreground);
 }
 
-.phase-card {
-  padding: 1rem 1.15rem;
-}
-
-.phase-card-head {
-  display: flex;
-  align-items: flex-start;
-  gap: 0.8rem;
-}
-
-.phase-number {
-  display: grid;
-  place-items: center;
-  width: 36px;
-  height: 36px;
-  flex: 0 0 auto;
-  border-radius: 11px;
-  background: var(--color-primary-dark);
-  color: #fff;
-  font-weight: 700;
-}
-
-.phase-name {
-  font-size: 1rem;
-  font-weight: 700;
-  color: var(--color-primary-dark);
-}
-
-.phase-actions {
-  display: flex;
-  flex-wrap: wrap;
-  gap: 0.45rem;
-  margin-top: 0.85rem;
-  padding-top: 0.8rem;
-  padding-left: 3.05rem;
-  border-top: 1px solid var(--color-border);
-}
-
-.table-main-link {
-  font-weight: 650;
-  color: var(--color-primary-dark);
-}
-
 .feedback-mini {
   padding: 0.8rem;
   border: 1px solid var(--color-border);
@@ -1290,10 +1190,6 @@ onMounted(() => void load())
     right: 0;
     left: auto;
   }
-
-  .phase-actions {
-    padding-left: 0;
-  }
 }
 
 @media (max-width: 480px) {
```

### 2.3 `tests/e2e/app.spec.ts` 完整 diff

```diff
diff --git a/tests/e2e/app.spec.ts b/tests/e2e/app.spec.ts
index 11ba38e..6a29cad 100644
--- a/tests/e2e/app.spec.ts
+++ b/tests/e2e/app.spec.ts
@@ -66,12 +66,12 @@ test('完整行动闭环：创建目标 → 正式计划 → 安排 → 确认 
   await expect(page.getByText(/正式计划已提交/).first()).toBeVisible()
 
   await page.getByRole('tab', { name: /阶段与任务/ }).click()
-  const goalPhaseCard = page.locator('.phase-card').first()
+  const goalPhaseCard = page.locator('[data-testid="phase-node"]').first()
   await expect(goalPhaseCard.getByText('基础阶段', { exact: true })).toBeVisible()
   await goalPhaseCard.getByRole('button', { name: '开始阶段' }).click()
   await expect(goalPhaseCard.getByText('进行中').first()).toBeVisible()
 
-  await page.locator('.data-table').getByRole('link', { name: taskTitle, exact: true }).click()
+  await page.locator('[data-testid="goal-hierarchy"]').getByRole('link', { name: taskTitle, exact: true }).click()
   await expect(page).toHaveURL(/\/tasks\/[^/]+$/)
   await expect(page.getByRole('heading', { level: 1 })).toHaveText(taskTitle)
   await page.getByRole('button', { name: '开始执行', exact: true }).click()
@@ -103,7 +103,7 @@ test('完整行动闭环：创建目标 → 正式计划 → 安排 → 确认 
   await page.locator('.task-header-links').getByRole('link', { name: title, exact: true }).click()
   await expect(page.getByRole('heading', { level: 1 })).toHaveText(title)
   await page.getByRole('tab', { name: /阶段与任务/ }).click()
-  const readyPhaseCard = page.locator('.phase-card').first()
+  const readyPhaseCard = page.locator('[data-testid="phase-node"]').first()
   await expect(readyPhaseCard.getByText('待验收').first()).toBeVisible()
   await readyPhaseCard.getByRole('button', { name: /执行阶段验收/ }).click()
 
@@ -150,6 +150,184 @@ test('完整行动闭环：创建目标 → 正式计划 → 安排 → 确认 
   await expect(page.getByText('按计划完成了全部练习，错误集中在应用题。').first()).toBeVisible()
 })
 
+test('目标详情层级：Goal → Phase → Task、空阶段、无阶段任务、孤儿任务、折叠与面包屑', async ({ page }) => {
+  const stamp = Date.now()
+  const goalTitle = `E2E 层级目标 ${stamp}`
+  const phaseAName = `阶段 A ${stamp}`
+  const phaseBName = `阶段 B ${stamp}`
+  const taskAName = `阶段任务 ${stamp}`
+  const taskUnphased = `无阶段任务 ${stamp}`
+
+  await page.goto('/goals')
+  await page.locator('.page-header').getByRole('button', { name: '新建目标' }).click()
+
+  const createDialog = page.getByRole('dialog', { name: '创建一个新目标' })
+  await createDialog.getByLabel(/目标名称/).fill(goalTitle)
+  await createDialog.getByLabel(/背景描述/).fill('验证目标详情的层级结构、无阶段任务与孤儿任务分组。')
+  await createDialog.getByLabel(/预期结果/).fill('清晰展示 Goal → Phase → Task')
+  await createDialog.getByLabel(/目标验收标准/).fill('层级展示正确\n原有操作可用')
+  await createDialog.getByRole('button', { name: /创建目标与 V1/ }).click()
+  await expect(page).toHaveURL(/\/goals\/[^/]+$/)
+
+  const breadcrumb = page.getByRole('navigation', { name: '面包屑导航' })
+  await expect(breadcrumb).toContainText(goalTitle)
+  await expect(breadcrumb.getByRole('link', { name: '目标', exact: true })).toHaveAttribute('href', '/goals')
+
+  await page.getByRole('link', { name: /编辑 Working Plan/ }).click()
+  await expect(page).toHaveURL(/\/goals\/[^/]+\/plan$/)
+
+  await page.getByRole('button', { name: /添加阶段/ }).click()
+  const phaseACard = page.locator('.phase-edit-card').nth(0)
+  await phaseACard.getByLabel(/阶段名称/).fill(phaseAName)
+  await phaseACard.getByLabel(/阶段描述/).fill('阶段 A 描述')
+  await phaseACard.getByLabel(/预期成果/).fill('阶段 A 成果')
+  await phaseACard.getByLabel(/验收标准/).fill('阶段 A 验收标准')
+
+  await page.getByRole('button', { name: /添加阶段/ }).click()
+  const phaseBCard = page.locator('.phase-edit-card').nth(1)
+  await phaseBCard.getByLabel(/阶段名称/).fill(phaseBName)
+  await phaseBCard.getByLabel(/阶段描述/).fill('阶段 B 描述')
+  await phaseBCard.getByLabel(/预期成果/).fill('阶段 B 成果')
+  await phaseBCard.getByLabel(/验收标准/).fill('阶段 B 验收标准')
+
+  await page.getByRole('button', { name: /添加任务/ }).click()
+  const taskACard = page.locator('.task-edit-card').nth(0)
+  await taskACard.getByLabel(/任务名称/).fill(taskAName)
+  await taskACard.getByLabel(/任务内容/).fill('归属阶段 A 的任务。')
+  await taskACard.getByLabel(/整体完成标准/).fill('完成阶段 A 任务')
+  await taskACard.getByLabel(/30% · 最小有效执行/).fill('完成 30%')
+  await taskACard.getByLabel(/60% · 正常执行/).fill('完成 60%')
+  await taskACard.getByLabel(/100% · 超额执行/).fill('完成 100%')
+  const taskAPhaseSelect = taskACard.getByLabel(/所属阶段/)
+  const phaseAOptionValue = await taskAPhaseSelect.locator('option', { hasText: phaseAName }).getAttribute('value')
+  await taskAPhaseSelect.selectOption(phaseAOptionValue!)
+
+  await page.getByRole('button', { name: /添加任务/ }).click()
+  const taskUnphasedCard = page.locator('.task-edit-card').nth(1)
+  await taskUnphasedCard.getByLabel(/任务名称/).fill(taskUnphased)
+  await taskUnphasedCard.getByLabel(/任务内容/).fill('不归属任何阶段的任务。')
+  await taskUnphasedCard.getByLabel(/整体完成标准/).fill('完成无阶段任务')
+  await taskUnphasedCard.getByLabel(/30% · 最小有效执行/).fill('完成 30%')
+  await taskUnphasedCard.getByLabel(/60% · 正常执行/).fill('完成 60%')
+  await taskUnphasedCard.getByLabel(/100% · 超额执行/).fill('完成 100%')
+  await taskUnphasedCard.getByLabel(/所属阶段/).selectOption({ label: '无阶段（直接属于 Goal）' })
+
+  await page.getByRole('button', { name: /^保存草稿$/ }).click()
+  await expect(page.getByText(/草稿已保存/).first()).toBeVisible()
+  await page.getByRole('button', { name: /校验计划/ }).click()
+  await expect(page.getByText('校验通过').first()).toBeVisible()
+  await page.getByRole('button', { name: /审阅并正式提交/ }).click()
+
+  const commitDialog = page.getByRole('dialog', { name: /正式提交新的计划版本/ })
+  await expect(commitDialog).toBeVisible()
+  await commitDialog.getByLabel(/变更理由/).fill('建立两个阶段、一个阶段任务和一个无阶段任务')
+  await commitDialog.getByRole('button', { name: /正式提交 V2/ }).click()
+  await expect(page).toHaveURL(/\/goals\/[^/]+$/)
+
+  const structureTab = page.getByRole('tab', { name: /阶段与任务/ })
+  await structureTab.click()
+  await expect(structureTab).toContainText('2 阶段 · 2 任务')
+  await expect(page.getByRole('tab', { name: /行动与反馈/ })).toContainText('最近')
+
+  const phaseNodes = page.locator('[data-testid="phase-node"]')
+  await expect(phaseNodes).toHaveCount(2)
+  const phaseANode = phaseNodes.filter({ hasText: phaseAName })
+  const phaseBNode = phaseNodes.filter({ hasText: phaseBName })
+  await expect(phaseANode.locator('[data-testid="task-node"]')).toHaveCount(1)
+  await expect(phaseANode.getByRole('link', { name: taskAName, exact: true })).toBeVisible()
+  await expect(phaseANode.getByText('所属阶段：' + phaseAName)).toBeVisible()
+  await expect(phaseBNode.getByText('该阶段还没有任务。').first()).toBeVisible()
+  await expect(phaseBNode.getByRole('button', { name: '开始阶段' })).toBeVisible()
+
+  const unphasedGroup = page.locator('[data-testid="unphased-group"]')
+  await expect(unphasedGroup).toContainText('无阶段任务')
+  await expect(unphasedGroup).toContainText('这些任务直接归属于目标，不属于任何阶段。')
+  await expect(unphasedGroup.getByRole('link', { name: taskUnphased, exact: true })).toBeVisible()
+  await expect(page.locator('[data-testid="orphan-group"]')).toHaveCount(0)
+
+  await expect(page.getByText('按正式阶段顺序展示，不表示显式依赖关系。')).toBeVisible()
+  await expect(page.getByText('同一阶段内的任务并行推进，不表示先后顺序。')).toBeVisible()
+
+  const togglePhaseA = phaseANode.getByRole('button', { name: `折叠阶段：${phaseAName}` })
+  await expect(togglePhaseA).toHaveAttribute('aria-expanded', 'true')
+  const panelId = await togglePhaseA.getAttribute('aria-controls')
+  expect(panelId).toBeTruthy()
+  await togglePhaseA.click()
+  await expect(phaseANode.getByRole('button', { name: `展开阶段：${phaseAName}` })).toHaveAttribute('aria-expanded', 'false')
+  await expect(page.locator(`#${panelId}`)).toBeHidden()
+  await expect(phaseANode.getByRole('button', { name: '开始阶段' })).toBeVisible()
+  await phaseANode.getByRole('button', { name: `展开阶段：${phaseAName}` }).click()
+  await expect(phaseANode.getByRole('link', { name: taskAName, exact: true })).toBeVisible()
+
+  await page.getByRole('button', { name: '折叠全部', exact: true }).click()
+  await expect(page.getByRole('button', { name: `展开阶段：${phaseAName}` })).toHaveAttribute('aria-expanded', 'false')
+  await expect(page.getByRole('button', { name: `展开阶段：${phaseBName}` })).toHaveAttribute('aria-expanded', 'false')
+  await page.getByRole('button', { name: '展开全部', exact: true }).click()
+  await expect(page.getByRole('button', { name: `折叠阶段：${phaseAName}` })).toHaveAttribute('aria-expanded', 'true')
+  await expect(page.getByRole('button', { name: `折叠阶段：${phaseBName}` })).toHaveAttribute('aria-expanded', 'true')
+
+  const phaseLink = phaseANode.getByRole('link', { name: phaseAName, exact: true })
+  expect(await phaseLink.getAttribute('href')).toMatch(/^\/goals\/[^/]+\/phases\/[^/]+$/)
+  await phaseLink.click()
+  await expect(page).toHaveURL(/\/goals\/[^/]+\/phases\/[^/]+$/)
+  await expect(page.getByRole('heading', { level: 1 })).toContainText(phaseAName)
+
+  await page.goBack()
+  await page.getByRole('tab', { name: /阶段与任务/ }).click()
+  const taskLink = page.getByRole('link', { name: taskAName, exact: true })
+  expect(await taskLink.getAttribute('href')).toMatch(/^\/tasks\/[^/]+$/)
+  await taskLink.click()
+  await expect(page).toHaveURL(/\/tasks\/[^/]+$/)
+  await expect(page.getByRole('heading', { level: 1 })).toHaveText(taskAName)
+
+  await page.goBack()
+  await page.getByRole('tab', { name: /阶段与任务/ }).click()
+  await page.locator('[data-testid="phase-node"]').filter({ hasText: phaseAName }).getByRole('link', { name: phaseAName, exact: true }).click()
+  await expect(page).toHaveURL(/\/goals\/[^/]+\/phases\/[^/]+$/)
+  await page.getByRole('button', { name: '软删除阶段' }).click()
+  await page.getByRole('dialog', { name: '软删除这个阶段？' }).getByRole('button', { name: '软删除阶段' }).click()
+  await expect(page).toHaveURL(/\/goals\/[^/]+$/)
+
+  await page.getByRole('tab', { name: /阶段与任务/ }).click()
+  await expect(page.locator('[data-testid="phase-node"]')).toHaveCount(1)
+  await expect(page.locator('[data-testid="phase-node"]')).toContainText(phaseBName)
+  const orphanGroup = page.locator('[data-testid="orphan-group"]')
+  await expect(orphanGroup).toContainText('未归入当前阶段的任务')
+  await expect(orphanGroup).toContainText('这些任务引用的所属阶段已不在当前有效阶段列表中，可能已被移出、取消或软删除。')
+  await expect(orphanGroup.getByRole('link', { name: taskAName, exact: true })).toBeVisible()
+  await expect(orphanGroup).toContainText(`原所属阶段：${phaseAName}`)
+  await expect(page.locator('[data-testid="unphased-group"]').getByRole('link', { name: taskUnphased, exact: true })).toBeVisible()
+
+  const goalHeader = page.locator('.goal-header')
+  await expect(goalHeader.getByRole('link', { name: /编辑 Working Plan/ })).toBeVisible()
+  await expect(goalHeader.getByRole('link', { name: /审查整个 WorkPlan/ })).toBeVisible()
+  await expect(goalHeader.getByRole('link', { name: /AI 辅助/ })).toBeVisible()
+  await expect(goalHeader.getByRole('link', { name: /版本历史/ })).toBeVisible()
+  await page.locator('.goal-more-actions summary').click()
+  await expect(page.getByRole('button', { name: '暂停目标' })).toBeVisible()
+  await expect(page.getByRole('button', { name: '终止目标' })).toBeVisible()
+  await expect(page.getByRole('button', { name: /软删除目标/ })).toBeVisible()
+  await page.locator('.goal-more-actions summary').click()
+
+  for (const width of [375, 768, 1024, 1440]) {
+    await page.setViewportSize({ width, height: 900 })
+    await expect
+      .poll(async () => page.evaluate(() => document.documentElement.scrollWidth <= window.innerWidth + 1))
+      .toBe(true)
+  }
+
+  await page.setViewportSize({ width: 390, height: 844 })
+  await expect
+    .poll(async () => page.evaluate(() => document.documentElement.scrollWidth <= window.innerWidth + 1))
+    .toBe(true)
+  const mobileToggle = page.getByRole('button', { name: `折叠阶段：${phaseBName}` })
+  const mobileToggleBox = await mobileToggle.boundingBox()
+  expect(mobileToggleBox?.height ?? 0).toBeGreaterThanOrEqual(44)
+
+  await breadcrumb.getByRole('link', { name: '目标', exact: true }).click()
+  await expect(page).toHaveURL(/\/goals$/)
+})
+
 test('移动端信息架构：六项一级导航可用、页面不产生横向滚动', async ({ page }) => {
   await page.setViewportSize({ width: 390, height: 844 })
   await page.goto('/today')
```

说明：`apps/web/src/shared/components/hierarchy/` 下的 6 个文件尚未被 Git 跟踪，因此不出现在 `git diff HEAD` 中；其完整当前内容见 §4。

---

## 3. `git diff --check` 执行结果

```text
$ git diff --check
exit code: 0
stdout: (empty)
stderr:
warning: in the working copy of 'apps/web/src/modules/goals/GoalDetailView.vue', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'tests/e2e/app.spec.ts', LF will be replaced by CRLF the next time Git touches it
```

结论：`git diff --check` 退出码为 0，无空白错误或冲突标记输出。stderr 中仅有 Git 关于工作区文件 LF 将被转换为 CRLF 的提示（`LF will be replaced by CRLF the next time Git touches it`），不属于 diff 错误。

---

## 4. 八个文件的当前完整内容

以下内容为采集时工作区文件的逐字节拷贝（未做格式化或修改），并附行数与 SHA-256 校验值，可用于核对审查材料与工作区一致性。

| 文件 | 行数 | SHA-256 |
| --- | ---: | --- |
| `apps/web/src/modules/goals/GoalDetailView.vue` | 1205 | `79601d876e77db546ad9d180b67f29024abca6c93946c2a16f8b54ec1dfacbf2` |
| `apps/web/src/shared/components/hierarchy/hierarchyModel.ts` | 70 | `df4102a31505acfa544cd81237ba369080098c584ec69d2cfdc968adf441de26` |
| `apps/web/src/shared/components/hierarchy/GoalHierarchyTree.vue` | 306 | `8a1032a24a7e56c1f1e9f2d92a93b6d93bbdef200c488cca9e133f97ed39bf59` |
| `apps/web/src/shared/components/hierarchy/PhaseTreeNode.vue` | 234 | `0fbaec1573ccc1b15d350f605faafdd58774cb01c5c724026bb6e39e248a5e9e` |
| `apps/web/src/shared/components/hierarchy/TaskTreeNode.vue` | 130 | `cf5de4c7aafaabd14426fe6e1fe270a1eec8f3805fa855d1f0890fbdb5feb541` |
| `apps/web/src/shared/components/hierarchy/hierarchyModel.spec.ts` | 200 | `15fb01ad3677d6fac8a86d2ae361fe1c965b98d8b5ee3b86a3738300fd2338b3` |
| `apps/web/src/shared/components/hierarchy/GoalHierarchyTree.spec.ts` | 282 | `4f60e51d2f95e41fa6ab0cc373d2003454aa99ff064b95f938f45f79371baf3c` |
| `tests/e2e/app.spec.ts` | 494 | `922cb91eacaf6a3655067b937390a3877d59c9432f8f1aa5e89f4e81fdfba829` |

### `apps/web/src/modules/goals/GoalDetailView.vue`

- 行数：1205
- SHA-256：`79601d876e77db546ad9d180b67f29024abca6c93946c2a16f8b54ec1dfacbf2`

````vue
<script setup lang="ts">
import { computed, onMounted, ref, watch } from 'vue'
import { RouterLink, useRoute, useRouter } from 'vue-router'
import {
  ArrowRight,
  CalendarRange,
  CircleAlert,
  CircleCheck,
  FilePenLine,
  History,
  LoaderCircle,
  Network,
  Pause,
  Play,
  RefreshCw,
  RotateCcw,
  ShieldCheck,
  Sparkles,
  Trash2,
} from 'lucide-vue-next'
import { PRIORITIES } from '@actionos/shared'
import { api, errorMessage } from '../../shared/api/client'
import type { GoalOverview, Phase } from '../../shared/api/types'
import ConfirmDialog from '../../shared/components/ConfirmDialog.vue'
import EmptyState from '../../shared/components/EmptyState.vue'
import ErrorBlock from '../../shared/components/ErrorBlock.vue'
import LoadingBlock from '../../shared/components/LoadingBlock.vue'
import StatusBadge from '../../shared/components/StatusBadge.vue'
import ContextBreadcrumb from '../../shared/components/ContextBreadcrumb.vue'
import GoalHierarchyTree from '../../shared/components/hierarchy/GoalHierarchyTree.vue'
import { useAppStore } from '../../stores/app'
import { routes } from '../../shared/utils/routes'
import {
  acceptanceResultLabel,
  formatDate,
  formatDateTime,
  formatEvidence,
  formatShortDate,
  goalStatusLabel,
  phaseStatusLabel,
  priorityLabel,
  recordStatusLabel,
  shortResultLabel,
  taskStatusLabel,
  truncate,
} from '../../shared/utils/format'
import AcceptanceModal from '../phases/AcceptanceModal.vue'

const route = useRoute()
const router = useRouter()
const app = useAppStore()
const goalId = computed(() => String(route.params.goalId))
const overview = ref<GoalOverview | null>(null)
const loading = ref(true)
const error = ref('')
const activeTab = ref<'overview' | 'structure' | 'records' | 'acceptance'>('overview')
const actionLoading = ref('')
const priorityDraft = ref('MEDIUM')
const confirm = ref<null | { kind: 'terminate' | 'delete'; title: string; message: string; label: string }>(null)
const confirmLoading = ref(false)
const acceptanceOpen = ref(false)
const acceptanceTarget = ref<{ type: 'phase' | 'goal'; id: string; name: string; criteria: string[]; requiredEvidence: string[] }>({
  type: 'goal',
  id: '',
  name: '',
  criteria: [],
  requiredEvidence: [],
})

const goal = computed(() => overview.value?.goal ?? null)
const phases = computed(() => overview.value?.phases ?? [])
const tasks = computed(() => overview.value?.tasks ?? [])
const unfinishedTasks = computed(() => tasks.value.filter((task) => task.status !== 'COMPLETED'))
const currentPhase = computed(() => phases.value.find((phase) => phase.id === overview.value?.currentPhase?.id) ?? null)
const completedTaskCount = computed(() => tasks.value.filter((task) => task.status === 'COMPLETED').length)
const progressWidth = computed(() => {
  if (!overview.value?.progress || overview.value.progress.totalPhases === 0) return '0%'
  return `${Math.round((overview.value.progress.acceptedPhases / overview.value.progress.totalPhases) * 100)}%`
})
const breadcrumbItems = computed(() => {
  if (!goal.value) return []
  return [
    { label: '目标', to: routes.goals() },
    { label: goal.value.title },
  ]
})
let latestRequestId = 0

const nextAction = computed<{
  eyebrow: string
  title: string
  description: string
  label: string
  to?: string
  run?: () => void
  tone?: 'primary' | 'accent'
} | null>(() => {
  const value = overview.value
  const currentGoal = value?.goal
  if (!value || !currentGoal) return null
  if (currentGoal.status === 'TERMINATED') {
    return { eyebrow: '已结束', title: '这个目标已经终止。', description: '已终止的目标不能恢复。已有计划版本、执行事实、反馈和验收记录继续保留。', label: '查看版本历史', to: routes.goalVersions(goalId.value) }
  }
  if (currentGoal.status === 'COMPLETED') {
    return { eyebrow: '目标已完成', title: '目标已经通过独立验收。', description: '如果还需要继续推进，请到 Working Plan 做正式变更并提交新版本；完成后会进入重新打开流程，历史验收仍保留。', label: '查看目标验收历史', run: () => (activeTab.value = 'acceptance') }
  }
  if (currentGoal.status === 'ON_HOLD') {
    return { eyebrow: '目标已暂停', title: '目标目前处于暂停状态。', description: '暂停只是上层执行门禁，不会改写阶段和任务自身的状态。', label: '恢复目标', run: () => void goalAction('RESUME'), tone: 'primary' }
  }
  if (currentGoal.status === 'PENDING_ACCEPTANCE') {
    return { eyebrow: '等待独立验收', title: '所有前置条件已满足，但目标还没有完成。', description: '必须由你查看完成标准与证据并独立确认。阶段全部通过或任务全部完成都不会自动让目标验收通过。', label: '执行目标验收', run: openGoalAcceptance, tone: 'accent' }
  }
  if (value.hasPhases) {
    if (!currentPhase.value) {
      if (value.prerequisites.met) {
        return { eyebrow: '进入验收', title: '目标已具备验收前置条件。', description: '确认进入待验收状态，然后独立执行目标验收。', label: '申请进入待验收', run: () => void goalAction('REQUEST_ACCEPTANCE'), tone: 'accent' }
      }
      return { eyebrow: '检查计划', title: '当前正式计划还没有可执行阶段。', description: '请到 Working Plan 添加阶段或调整计划。', label: '打开 Working Plan', to: routes.goalPlan(goalId.value) }
    }
    const phase = currentPhase.value
    if (phase.status === 'NOT_STARTED') return { eyebrow: '当前阶段 · 未开始', title: `准备开始「${phase.name}」。`, description: '前置阶段已经验收通过。由你明确开始后，阶段才会进入 ACTIVE。', label: '开始阶段', run: () => void phaseAction(phase, 'START'), to: routes.phaseDetail(goalId.value, phase.id) }
    if (phase.status === 'ACTIVE') return { eyebrow: '当前阶段 · 进行中', title: `推进「${phase.name}」中的任务。`, description: `阶段内有 ${phase.progress.completedTasks} / ${phase.progress.totalTasks} 项必要任务已经完成。单次执行 100% 不会自动完成任务，也不会自动通过阶段验收。`, label: '查看阶段与任务', run: () => (activeTab.value = 'structure') }
    if (phase.status === 'PENDING_ACCEPTANCE') return { eyebrow: '当前阶段 · 待阶段验收', title: `「${phase.name}」已经具备验收条件。`, description: '任务完成只代表可以进入待验收，不等于阶段通过。请独立查看验收标准与证据。', label: '执行阶段验收', run: () => openPhaseAcceptance(phase), tone: 'accent' }
    if (phase.status === 'ON_HOLD') {
      const reopened = phase.statusBeforeHold === 'ACCEPTED'
      return { eyebrow: reopened ? '重新打开 · 等待恢复' : '阶段已暂停', title: reopened ? `「${phase.name}」正在等待你明确恢复。` : `「${phase.name}」目前暂停。`, description: reopened ? '重新打开的阶段不会自动开始。后续阶段会继续保持暂停，直到本阶段重新验收通过后才恢复原适用状态。' : '恢复后会回到暂停前的阶段状态。', label: reopened ? '明确恢复阶段' : '恢复阶段', run: () => void phaseAction(phase, 'RESUME') }
    }
  }
  if (!value.hasPhases) {
    if (tasks.value.length === 0) return { eyebrow: '无阶段目标', title: '还没有当前计划任务。', description: '无阶段目标不需要虚构阶段。请在 Working Plan 中直接添加具体、可执行的任务。', label: '打开 Working Plan', to: routes.goalPlan(goalId.value) }
    if (unfinishedTasks.value.length === 0) {
      if (value.prerequisites.met) return { eyebrow: '等待目标验收', title: '所有必要任务已经完成。', description: '任务完成不等于目标完成。请明确申请进入待验收，再独立确认目标验收。', label: '申请进入待验收', run: () => void goalAction('REQUEST_ACCEPTANCE'), tone: 'accent' }
      return { eyebrow: '处理前置条件', title: '目标验收前置条件尚未满足。', description: value.prerequisites.reasons.join(' ') || '请检查计划与依赖关系。', label: '查看目标验收', run: () => (activeTab.value = 'acceptance') }
    }
    return { eyebrow: '无阶段目标 · 执行中', title: `还有 ${unfinishedTasks.value.length} 项必要任务未完成。`, description: '开始任务、安排日期，并在每次执行后留下真实结果。必要任务全部完成且证据可检查后，才能进入待目标验收。', label: '查看目标任务', run: () => (activeTab.value = 'structure') }
  }
  return { eyebrow: '推进目标', title: '继续推进当前正式计划。', description: '检查阶段状态、任务完成情况和目标验收前置条件。', label: '查看阶段与任务', run: () => (activeTab.value = 'structure') }
})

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

async function updatePriority() {
  if (!goal.value || priorityDraft.value === goal.value.priority) return
  try {
    await api.patch(`/goals/${goalId.value}/runtime`, { priority: priorityDraft.value })
    app.notify('目标优先级已更新；这不产生新的正式计划版本。', 'success')
    await load()
  } catch (e) {
    priorityDraft.value = goal.value.priority
    app.notify(errorMessage(e), 'error')
  }
}

async function goalAction(action: 'PAUSE' | 'RESUME' | 'REQUEST_ACCEPTANCE') {
  if (actionLoading.value) return
  actionLoading.value = action
  try {
    await api.post(`/goals/${goalId.value}/actions`, { action })
    const copy = action === 'PAUSE' ? '目标已暂停。' : action === 'RESUME' ? '目标已恢复为进行中。' : '目标已进入待验收状态，请独立执行目标验收。'
    app.notify(copy, 'success')
    await load()
  } catch (e) {
    app.notify(errorMessage(e), 'error')
  } finally {
    actionLoading.value = ''
  }
}

function askTerminate() {
  confirm.value = {
    kind: 'terminate',
    title: '终止这个目标？',
    message: 'TERMINATED 是不可恢复的终态：终止后不能继续执行、安排或验收。\n目标本身不会被软删除，正式版本、历史执行记录、反馈和验收事实都会继续保留。',
    label: '终止目标',
  }
}

function askDelete() {
  confirm.value = {
    kind: 'delete',
    title: '软删除这个目标？',
    message: '软删除只设置 deletedAt，使目标从默认列表隐藏；不会物理删除目标、Working Plan、正式版本或任何执行/验收事实，之后可以恢复。\n它不是终止目标。',
    label: '软删除目标',
  }
}

async function runConfirm() {
  if (!confirm.value || confirmLoading.value) return
  confirmLoading.value = true
  try {
    if (confirm.value.kind === 'terminate') {
      await api.post(`/goals/${goalId.value}/actions`, { action: 'TERMINATE' })
      app.notify('目标已终止。历史事实继续保留。', 'success')
      confirm.value = null
      await load()
    } else {
      await api.delete(`/goals/${goalId.value}`)
      app.notify('目标已软删除，可在目标列表开启「包含已删除」后恢复。', 'success')
      confirm.value = null
      await router.push(routes.goals())
    }
  } catch (e) {
    app.notify(errorMessage(e), 'error')
  } finally {
    confirmLoading.value = false
  }
}

async function phaseAction(phase: Phase, action: 'START' | 'PAUSE' | 'RESUME') {
  if (actionLoading.value) return
  actionLoading.value = `${phase.id}:${action}`
  try {
    await api.post(`/phases/${phase.id}/actions`, { action })
    app.notify(action === 'START' ? `阶段「${phase.name}」已开始。` : action === 'PAUSE' ? `阶段「${phase.name}」已暂停。` : `阶段「${phase.name}」已恢复。`, 'success')
    await load()
  } catch (e) {
    app.notify(errorMessage(e), 'error')
  } finally {
    actionLoading.value = ''
  }
}

function openPhaseAcceptance(phase: Phase) {
  acceptanceTarget.value = {
    type: 'phase',
    id: phase.id,
    name: phase.name,
    criteria: phase.acceptanceCriteria,
    requiredEvidence: phase.requiredEvidence,
  }
  acceptanceOpen.value = true
}

function openGoalAcceptance() {
  if (!goal.value) return
  acceptanceTarget.value = {
    type: 'goal',
    id: goal.value.id,
    name: goal.value.title,
    criteria: goal.value.completionCriteria,
    requiredEvidence: [],
  }
  acceptanceOpen.value = true
}

function openReopenPlan(phase: Phase) {
  void router.push({ path: routes.goalPlan(goalId.value), query: { reopen: phase.id } })
}

watch(
  goalId,
  () => {
    activeTab.value = 'overview'
    overview.value = null
    error.value = ''
    loading.value = true
    void load()
  },
)
onMounted(() => void load())
</script>

<template>
  <div class="page goal-detail-page">
    <ErrorBlock v-if="error" :message="error" @retry="load" />
    <template v-else-if="loading && !overview">
      <section class="card card-pad"><LoadingBlock :rows="5" label="正在读取目标概览" /></section>
    </template>
    <template v-else-if="overview && goal">
      <ContextBreadcrumb :items="breadcrumbItems" class="goal-breadcrumb" />

      <header class="goal-header">
        <div class="goal-header-main">
          <div class="badge-row">
            <StatusBadge :status="goal.status" :label="goalStatusLabel(goal.status)" />
            <span class="badge badge-neutral">{{ priorityLabel(goal.priority) }}优先级</span>
            <span v-if="goal.deletedAt" class="badge badge-danger">已删除 · 可恢复</span>
          </div>
          <p class="eyebrow" style="margin-top: 0.8rem">Goal workspace / 目标详情</p>
          <h1 class="page-title">{{ goal.title }}</h1>
          <p v-if="goal.description" class="goal-description">{{ goal.description }}</p>
          <div class="goal-header-meta">
            <span v-if="goal.startDate || goal.dueDate"><CalendarRange :size="15" aria-hidden="true" />{{ goal.startDate ? formatDate(goal.startDate) : '未设置开始' }} → {{ goal.dueDate ? formatDate(goal.dueDate) : '未设置截止' }}</span>
            <span><History :size="15" aria-hidden="true" />当前正式版本 V{{ overview.headVersion?.versionNumber ?? '—' }}</span>
            <span><RefreshCw :size="15" aria-hidden="true" />更新于 {{ formatDateTime(goal.updatedAt) }}</span>
          </div>
        </div>
        <div class="goal-header-actions">
          <RouterLink :to="routes.goalPlan(goalId)" class="btn btn-primary">
            <FilePenLine :size="17" aria-hidden="true" />编辑 Working Plan
          </RouterLink>
          <RouterLink :to="routes.goalReview(goalId)" class="btn btn-secondary">
            <Network :size="16" aria-hidden="true" />审查整个 WorkPlan
          </RouterLink>
          <RouterLink :to="routes.goalAi(goalId)" class="btn btn-secondary">
            <Sparkles :size="16" aria-hidden="true" />AI 辅助
          </RouterLink>
          <RouterLink :to="routes.goalVersions(goalId)" class="btn btn-secondary">
            <History :size="17" aria-hidden="true" />版本历史
          </RouterLink>

          <details class="goal-more-actions">
            <summary class="btn btn-ghost">更多操作</summary>
            <div class="goal-more-actions-menu">
              <button
                v-if="goal.status === 'ACTIVE'"
                type="button"
                class="btn btn-secondary"
                :disabled="Boolean(actionLoading)"
                @click="goalAction('PAUSE')"
              >
                <LoaderCircle v-if="actionLoading === 'PAUSE'" :size="16" class="spin" aria-hidden="true" />
                <Pause v-else :size="16" aria-hidden="true" />
                暂停目标
              </button>

              <button
                v-if="goal.status === 'ON_HOLD'"
                type="button"
                class="btn btn-primary"
                :disabled="Boolean(actionLoading)"
                @click="goalAction('RESUME')"
              >
                <LoaderCircle v-if="actionLoading === 'RESUME'" :size="16" class="spin" aria-hidden="true" />
                <Play v-else :size="16" aria-hidden="true" />
                恢复目标
              </button>

              <button
                v-if="['ACTIVE', 'ON_HOLD', 'PENDING_ACCEPTANCE'].includes(goal.status)"
                type="button"
                class="btn btn-danger"
                @click="askTerminate"
              >
                终止目标
              </button>

              <button type="button" class="btn btn-ghost danger-text" @click="askDelete">
                <Trash2 :size="16" aria-hidden="true" />软删除目标
              </button>
            </div>
          </details>
        </div>
      </header>

      <div v-if="overview.workspace.hasUncommittedChanges" class="notice-bar" role="status">
        <span><strong>Working Plan 有未提交修改。</strong> 草稿不会影响当前的今日行动或正式版本；提交后才会生成新的正式计划版本。</span>
        <RouterLink :to="routes.goalPlan(goalId)" class="btn btn-sm btn-accent">审阅并提交</RouterLink>
      </div>

      <section v-if="nextAction" class="next-card card">
        <div class="next-copy">
          <span class="next-eyebrow"><Sparkles :size="15" aria-hidden="true" />{{ nextAction.eyebrow }}</span>
          <h2>{{ nextAction.title }}</h2>
          <p>{{ nextAction.description }}</p>
        </div>
        <div class="next-actions">
          <RouterLink v-if="nextAction.to" :to="nextAction.to" class="btn btn-primary btn-lg">{{ nextAction.label }}<ArrowRight :size="17" aria-hidden="true" /></RouterLink>
          <button v-else type="button" class="btn btn-lg" :class="nextAction.tone === 'accent' ? 'btn-accent' : 'btn-primary'" :disabled="Boolean(actionLoading)" @click="nextAction.run">{{ nextAction.label }}</button>
          <RouterLink v-if="nextAction.to" :to="routes.goalPlan(goalId)" class="text-link small">打开 Working Plan<ArrowRight :size="14" aria-hidden="true" /></RouterLink>
        </div>
      </section>

      <div class="goal-fact-grid">
        <div class="fact-tile">
          <span class="fact-label">当前阶段</span>
          <strong>{{ overview.hasPhases ? overview.currentPhase?.name ?? '无待推进阶段' : '无阶段目标' }}</strong>
          <small v-if="overview.hasPhases && overview.currentPhase">{{ phaseStatusLabel(overview.currentPhase.status) }} · 第 {{ overview.currentPhase.sequence }} 阶段</small>
          <small v-else-if="!overview.hasPhases">直接由当前计划中的必要任务组成</small>
        </div>
        <div class="fact-tile">
          <span class="fact-label">正式计划</span>
          <strong>V{{ overview.headVersion?.versionNumber ?? '—' }}</strong>
          <small>{{ overview.headVersion ? formatDateTime(overview.headVersion.createdAt) : '缺少版本' }} · 只保存正式定义</small>
        </div>
        <div class="fact-tile">
          <span class="fact-label">当前计划任务</span>
          <strong v-if="tasks.length > 0">
            {{ completedTaskCount }} / {{ tasks.length }} 项已完成
          </strong>
          <strong v-else>尚未添加任务</strong>
          <small v-if="tasks.length > 0">
            任务完成不等于阶段或目标验收通过
          </small>
          <small v-else>
            当前正式计划中还没有必要任务
          </small>
        </div>
        <div class="fact-tile">
          <span class="fact-label">目标优先级</span>
          <select v-model="priorityDraft" class="select compact-select" aria-label="目标优先级" @change="updatePriority">
            <option v-for="priority in PRIORITIES" :key="priority" :value="priority">{{ priorityLabel(priority) }}</option>
          </select>
          <small>由用户设定，用于辅助每日计划安排；不进入正式计划快照</small>
        </div>
      </div>

      <nav class="tabs" aria-label="目标详情分区">
        <button type="button" class="tab" :aria-selected="activeTab === 'overview'" role="tab" @click="activeTab = 'overview'">概览</button>
        <button type="button" class="tab" :aria-selected="activeTab === 'structure'" role="tab" @click="activeTab = 'structure'">阶段与任务<span class="tab-count">{{ phases.length }} 阶段 · {{ tasks.length }} 任务</span></button>
        <button type="button" class="tab" :aria-selected="activeTab === 'records'" role="tab" @click="activeTab = 'records'">行动与反馈<span class="tab-count">最近</span></button>
        <button type="button" class="tab" :aria-selected="activeTab === 'acceptance'" role="tab" @click="activeTab = 'acceptance'">目标验收<span class="tab-count">{{ overview.goalAcceptances.length }}</span></button>
      </nav>

      <div v-if="activeTab === 'overview'" class="tab-panel">
        <div class="split-2">
          <div class="stack-lg">
            <section class="card card-pad">
              <div class="section-heading">
                <div>
                  <h2 class="section-title">目标正式定义</h2>
                  <p class="section-kicker">这些字段只能通过 Working Plan 正式提交来修改。</p>
                </div>
                <RouterLink :to="routes.goalPlan(goalId)" class="text-link">在 Working Plan 中编辑<ArrowRight :size="15" aria-hidden="true" /></RouterLink>
              </div>
              <dl class="definition-list">
                <div>
                  <dt>预期结果</dt>
                  <dd>{{ goal.expectedResult }}</dd>
                </div>
                <div>
                  <dt>整体完成标准</dt>
                  <dd>
                    <ul class="criteria-list">
                      <li v-for="(item, index) in goal.completionCriteria" :key="index">{{ item }}</li>
                    </ul>
                  </dd>
                </div>
              </dl>
            </section>

            <section class="card card-pad">
              <div class="section-heading">
                <div>
                  <h2 class="section-title">目标推进</h2>
                  <p class="section-kicker">{{ overview.hasPhases ? '进度只按阶段验收计算，不使用任务数量或执行次数。' : '无阶段目标不显示虚构百分比，只展示必要任务与验收状态。' }}</p>
                </div>
              </div>
              <template v-if="overview.hasPhases && overview.progress">
                <div class="progress-main">
                  <div class="progress-copy">
                    <strong>{{ overview.progress.acceptedPhases }} / {{ overview.progress.totalPhases }} 个阶段已通过验收</strong>
                    <span class="muted small">只有 PhaseAcceptance PASS 的阶段才计入这里。</span>
                  </div>
                  <div class="progress-track" role="progressbar" :aria-valuenow="overview.progress.acceptedPhases" aria-valuemin="0" :aria-valuemax="overview.progress.totalPhases" aria-label="已通过验收阶段数">
                    <div class="progress-value" :style="{ width: progressWidth }" />
                  </div>
                </div>
                <ol class="phase-roadmap list-reset">
                  <li v-for="phase in phases" :key="phase.id" class="roadmap-step">
                    <span class="roadmap-index" :class="{ done: phase.status === 'ACCEPTED', current: phase.id === overview.currentPhase?.id }">
                      <CircleCheck v-if="phase.status === 'ACCEPTED'" :size="17" aria-hidden="true" />
                      <span v-else>{{ phase.sequence }}</span>
                    </span>
                    <div class="grow">
                      <div class="row between align-start">
                        <RouterLink :to="routes.phaseDetail(goalId, phase.id)" class="roadmap-name">{{ phase.name }}</RouterLink>
                        <StatusBadge :status="phase.status" :label="phaseStatusLabel(phase.status)" />
                      </div>
                      <p class="tiny muted" style="margin: 0.25rem 0 0">{{ phase.expectedResult }}</p>
                    </div>
                  </li>
                </ol>
              </template>
              <template v-else>
                <div class="no-phase-summary">
                  <div class="progress-copy">
                    <strong>{{ completedTaskCount }} / {{ tasks.length }} 项当前计划任务已完成</strong>
                    <span class="muted small">这不是目标进度百分比。目标完成仍需要独立 GoalAcceptance。</span>
                  </div>
                  <div class="task-check-grid">
                    <RouterLink v-for="task in tasks" :key="task.id" :to="routes.taskDetail(task.id)" class="task-check-chip" :class="{ done: task.status === 'COMPLETED' }">
                      <CircleCheck v-if="task.status === 'COMPLETED'" :size="16" aria-hidden="true" />
                      <span v-else class="unchecked-dot" aria-hidden="true" />
                      <span class="grow">{{ task.title }}</span>
                      <small>{{ taskStatusLabel(task.status) }}</small>
                    </RouterLink>
                  </div>
                </div>
              </template>
            </section>
          </div>

          <aside class="stack-lg">
            <section class="card card-pad">
              <h2 class="section-title" style="margin-bottom: 0.85rem">Working Plan 状态</h2>
              <dl class="mini-facts">
                <div><dt>工作区基准</dt><dd>V{{ overview.headVersion?.versionNumber ?? '—' }} <span class="tiny muted">({{ overview.workspace.baseVersionId.slice(0, 8) }}…)</span></dd></div>
                <div><dt>草稿状态</dt><dd><span class="badge" :class="overview.workspace.hasUncommittedChanges ? 'badge-warning' : 'badge-success'">{{ overview.workspace.hasUncommittedChanges ? '存在未提交修改' : '与正式版本一致' }}</span></dd></div>
                <div><dt>最近保存</dt><dd>{{ formatDateTime(overview.workspace.updatedAt) }}</dd></div>
              </dl>
              <RouterLink :to="routes.goalPlan(goalId)" class="btn btn-secondary" style="width: 100%; margin-top: 0.9rem"><FilePenLine :size="16" aria-hidden="true" />打开 Working Plan</RouterLink>
            </section>

            <section v-if="overview.hasPhases" class="card card-pad">
              <h2 class="section-title" style="margin-bottom: 0.85rem">阶段概览</h2>
              <ul class="list-reset side-phase-list">
                <li v-for="phase in phases" :key="phase.id">
                  <RouterLink :to="routes.phaseDetail(goalId, phase.id)" class="side-phase card-interactive">
                    <span class="grow"><strong>{{ phase.sequence }} · {{ phase.name }}</strong><small>{{ phase.progress.completedTasks }} / {{ phase.progress.totalTasks }} 项任务完成</small></span>
                    <StatusBadge :status="phase.status" :label="phaseStatusLabel(phase.status)" />
                  </RouterLink>
                </li>
              </ul>
            </section>
          </aside>
        </div>
      </div>

      <div v-else-if="activeTab === 'structure'" class="tab-panel">
        <GoalHierarchyTree :goal-id="goalId" :phases="phases" :tasks="tasks">
          <template #phase-actions="{ phase }">
            <RouterLink :to="routes.phaseDetail(goalId, phase.id)" class="btn btn-secondary btn-sm">查看阶段详情与验收历史</RouterLink>
            <button v-if="phase.status === 'NOT_STARTED'" type="button" class="btn btn-primary btn-sm" :disabled="Boolean(actionLoading)" @click="phaseAction(phase, 'START')"><Play :size="15" aria-hidden="true" />开始阶段</button>
            <button v-if="phase.status === 'ACTIVE'" type="button" class="btn btn-secondary btn-sm" :disabled="Boolean(actionLoading)" @click="phaseAction(phase, 'PAUSE')"><Pause :size="15" aria-hidden="true" />暂停阶段</button>
            <button v-if="phase.status === 'PENDING_ACCEPTANCE'" type="button" class="btn btn-accent btn-sm" @click="openPhaseAcceptance(phase)"><ShieldCheck :size="15" aria-hidden="true" />执行阶段验收</button>
            <button v-if="phase.status === 'ON_HOLD'" type="button" class="btn btn-primary btn-sm" :disabled="Boolean(actionLoading)" @click="phaseAction(phase, 'RESUME')"><Play :size="15" aria-hidden="true" />{{ phase.statusBeforeHold === 'ACCEPTED' ? '明确恢复阶段' : '恢复阶段' }}</button>
            <button v-if="phase.status === 'ACCEPTED'" type="button" class="btn btn-secondary btn-sm" @click="openReopenPlan(phase)"><RotateCcw :size="15" aria-hidden="true" />通过正式计划重新打开</button>
          </template>
        </GoalHierarchyTree>
      </div>

      <div v-else-if="activeTab === 'records'" class="tab-panel split-2">
        <section class="card card-pad">
          <div class="section-heading">
            <div><h2 class="section-title">最近执行记录</h2><p class="section-kicker">执行事实独立保存；正式计划提交或历史版本恢复不会覆盖它们。</p></div>
          </div>
          <ul v-if="overview.recentRecords.length" class="list-reset record-row-list">
            <li v-for="record in overview.recentRecords" :key="record.id" class="record-row">
              <div class="grow">
                <p class="record-title"><RouterLink :to="routes.recordDetail(record.id)">{{ record.taskTitle }}</RouterLink></p>
                <div class="meta-line">
                  <span>{{ formatShortDate(record.recordDate) }}</span>
                  <span v-if="record.phaseName">{{ record.phaseName }}</span>
                  <span v-if="record.source === 'MANUAL'">手动补录</span>
                  <span>记录日 {{ formatShortDate(record.recordDate) }}</span>
                </div>
                <p v-if="record.actualContent" class="small muted" style="margin: 0.45rem 0 0">{{ truncate(record.actualContent, 100) }}</p>
              </div>
              <div class="row">
                <span class="badge" :class="record.status === 'PENDING' ? 'badge-pending' : 'badge-neutral'">{{ recordStatusLabel(record.status) }}</span>
                <span class="badge" :class="record.result === null ? 'badge-neutral' : record.result === 0 ? 'badge-warning' : record.result === 'NOT_EXECUTED' ? 'badge-neutral' : 'badge-success'">{{ shortResultLabel(record.result) }}</span>
              </div>
            </li>
          </ul>
          <EmptyState v-else title="还没有执行记录" description="在日常安排中把任务放到某一天，系统才会生成 PENDING 记录。">
            <RouterLink :to="routes.tasks()" class="btn btn-secondary">去任务页安排</RouterLink>
          </EmptyState>
          <div style="margin-top: 1rem"><RouterLink :to="routes.records()" class="text-link">查看全部行动记录<ArrowRight :size="15" aria-hidden="true" /></RouterLink></div>
        </section>
        <section class="card card-pad">
          <div class="section-heading">
            <div><h2 class="section-title">最近反馈</h2><p class="section-kicker">反馈是独立业务对象，不是执行记录的普通字段。</p></div>
          </div>
          <ul v-if="overview.recentFeedbacks.length" class="list-reset stack">
            <li v-for="item in overview.recentFeedbacks" :key="item.id" class="feedback-mini">
              <p class="small" style="margin: 0"><strong>实际结果：</strong>{{ item.actualResult || '未填写' }}</p>
              <p v-if="item.problem" class="small" style="margin: 0.3rem 0 0"><strong>问题：</strong>{{ item.problem }}</p>
              <p v-if="item.nextAction" class="small muted" style="margin: 0.3rem 0 0"><strong>下一步：</strong>{{ item.nextAction }}</p>
              <span class="tiny muted">{{ formatDateTime(item.createdAt) }}</span>
            </li>
          </ul>
          <EmptyState v-else title="还没有反馈" description="在行动记录详情中，可以为一次执行单独添加复盘反馈。" />
        </section>
      </div>

      <div v-else-if="activeTab === 'acceptance'" class="tab-panel">
        <div class="split-2">
          <section class="card card-pad">
            <div class="section-heading">
              <div>
                <h2 class="section-title">目标验收</h2>
                <p class="section-kicker">目标验收独立于阶段验收；所有阶段通过后仍需由你确认目标完成。</p>
              </div>
              <button v-if="goal.status === 'PENDING_ACCEPTANCE'" type="button" class="btn btn-accent" @click="openGoalAcceptance"><ShieldCheck :size="17" aria-hidden="true" />执行目标验收</button>
            </div>

            <div v-if="goal.status === 'ACTIVE'" class="acceptance-entry">
              <div class="row align-start">
                <span class="entry-icon" :class="{ ok: overview.prerequisites.met }" aria-hidden="true">
                  <CircleCheck v-if="overview.prerequisites.met" :size="20" /><CircleAlert v-else :size="20" />
                </span>
                <div class="grow">
                  <h3>{{ overview.prerequisites.met ? '目标已经具备验收前置条件。' : '目标验收前置条件尚未满足。' }}</h3>
                  <ul v-if="!overview.prerequisites.met" class="criteria-list small">
                    <li v-for="(reason, index) in overview.prerequisites.reasons" :key="index">{{ reason }}</li>
                  </ul>
                  <p v-else class="small muted">确认进入待验收状态后，再独立执行目标验收。</p>
                </div>
              </div>
              <button v-if="overview.prerequisites.met" type="button" class="btn btn-primary" :disabled="Boolean(actionLoading)" @click="goalAction('REQUEST_ACCEPTANCE')">
                <LoaderCircle v-if="actionLoading === 'REQUEST_ACCEPTANCE'" :size="16" class="spin" aria-hidden="true" />
                申请进入待验收
              </button>
            </div>
            <p v-else-if="goal.status === 'PENDING_ACCEPTANCE'" class="alert alert-info">目标当前处于 <strong>PENDING_ACCEPTANCE</strong>。请查看下面的完成标准，确认实际证据，再点击「执行目标验收」。</p>
            <p v-else-if="goal.status === 'COMPLETED'" class="alert alert-success">目标已于最近一次 GoalAcceptance 通过后进入 COMPLETED。历史目标验收记录保留在右侧，重新打开目标必须通过正式计划变更。</p>
            <p v-else-if="goal.status === 'ON_HOLD'" class="alert alert-warning">目标当前已暂停。请先在目标页恢复目标，再进行验收流程。</p>
            <p v-else class="alert alert-danger">目标已终止，不能验收或恢复。</p>

            <div class="criteria-review">
              <h3>目标整体完成标准</h3>
              <ul class="criteria-list">
                <li v-for="(item, index) in goal.completionCriteria" :key="index">{{ item }}</li>
              </ul>
              <p class="help">证据必须可检查。验收是用户的独立判断，系统不会按任务完成数或执行次数自动验收。</p>
            </div>
          </section>

          <section class="card card-pad">
            <h2 class="section-title" style="margin-bottom: 0.85rem">目标验收历史</h2>
            <ul v-if="overview.goalAcceptances.length" class="list-reset history-list">
              <li v-for="item in overview.goalAcceptances" :key="item.id" class="history-item">
                <div class="row between align-start">
                  <span class="badge" :class="item.result === 'PASS' ? 'badge-success' : 'badge-danger'">{{ item.result }} · {{ acceptanceResultLabel(item.result) }}</span>
                  <time class="tiny muted">{{ formatDateTime(item.acceptedAt) }}</time>
                </div>
                <p v-if="item.reason" class="small" style="margin: 0.55rem 0 0">{{ item.reason }}</p>
                <div v-if="item.evidence.length" class="evidence-box">
                  <strong class="tiny">验收证据</strong>
                  <ul class="criteria-list small" style="margin-top: 0.25rem"><li v-for="(evidence, index) in item.evidence" :key="index">{{ formatEvidence(evidence) }}</li></ul>
                </div>
                <p class="tiny muted" style="margin: 0.5rem 0 0">验收时正式版本 ID · <span class="mono">{{ item.planVersionId.slice(0, 12) }}…</span></p>
              </li>
            </ul>
            <EmptyState v-else title="还没有目标验收记录" description="只有你独立执行目标验收后，这里才会出现不可覆盖的 PASS / FAIL 记录。" />
          </section>
        </div>
      </div>
    </template>

    <AcceptanceModal
      :open="acceptanceOpen"
      :target-type="acceptanceTarget.type"
      :target-id="acceptanceTarget.id"
      :target-name="acceptanceTarget.name"
      :criteria="acceptanceTarget.criteria"
      :required-evidence="acceptanceTarget.requiredEvidence"
      @close="acceptanceOpen = false"
      @accepted="load"
    />

    <ConfirmDialog
      :open="Boolean(confirm)"
      :title="confirm?.title ?? ''"
      :message="confirm?.message ?? ''"
      :confirm-label="confirm?.label ?? '确认'"
      tone="danger"
      :loading="confirmLoading"
      @cancel="confirm = null"
      @confirm="runConfirm"
    />
  </div>
</template>

<style scoped>
.goal-breadcrumb {
  align-self: flex-start;
}

.goal-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  flex-wrap: wrap;
  gap: 1.25rem;
  padding-bottom: 1.25rem;
  border-bottom: 1px solid var(--color-border);
}

.goal-header-main {
  flex: 1 1 28rem;
  min-width: 0;
}

.goal-description {
  margin: 0.65rem 0 0;
  max-width: 72ch;
  color: var(--color-muted-foreground);
  white-space: pre-line;
}

.goal-header-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 0.45rem 1rem;
  margin-top: 0.9rem;
  font-size: 0.8rem;
  color: var(--color-muted-foreground);
}

.goal-header-meta span {
  display: inline-flex;
  align-items: center;
  gap: 0.3rem;
}

.goal-header-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  justify-content: flex-end;
  align-items: flex-start;
}

.goal-more-actions {
  position: relative;
}

.goal-more-actions > summary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  list-style: none;
}

.goal-more-actions > summary::-webkit-details-marker {
  display: none;
}

.goal-more-actions-menu {
  position: absolute;
  z-index: 20;
  top: calc(100% + 0.4rem);
  right: 0;
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
  min-width: 10rem;
  padding: 0.55rem;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  background: var(--color-surface);
  box-shadow: var(--shadow-md, 0 8px 24px rgba(15, 23, 42, 0.12));
}

.goal-more-actions-menu .btn {
  justify-content: flex-start;
  width: 100%;
}

.next-card {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1.25rem;
  flex-wrap: wrap;
  padding: 1.35rem;
  border-left: 4px solid var(--color-accent);
  background: #fffdf8;
}

.next-copy {
  flex: 1 1 28rem;
  min-width: 0;
}

.next-eyebrow {
  display: inline-flex;
  align-items: center;
  gap: 0.3rem;
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 0.04em;
  color: var(--color-accent-strong);
  text-transform: uppercase;
}

.next-copy h2 {
  margin: 0.35rem 0 0.25rem;
  font-size: 1.25rem;
  color: var(--color-primary-dark);
  text-wrap: balance;
}

.next-copy p {
  margin: 0;
  max-width: 75ch;
  color: var(--color-muted-foreground);
  font-size: 0.9rem;
}

.next-actions {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.45rem;
}

.goal-fact-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 0.8rem;
}

.fact-tile {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
  padding: 1rem;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  background: var(--color-surface);
  min-width: 0;
}

.fact-label {
  font-size: 0.72rem;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: var(--color-muted-foreground);
  font-weight: 650;
}

.fact-tile strong {
  font-size: 1.02rem;
  color: var(--color-primary-dark);
  overflow-wrap: anywhere;
}

.fact-tile small {
  font-size: 0.75rem;
  color: var(--color-muted-foreground);
  line-height: 1.45;
}

.compact-select {
  min-height: 38px;
  padding: 0.35rem 0.5rem;
  font-weight: 650;
}

.tab-count {
  display: inline-grid;
  place-items: center;
  min-width: 22px;
  height: 20px;
  padding: 0 0.35rem;
  border-radius: 999px;
  background: rgba(148, 163, 184, 0.18);
  font-size: 0.7rem;
  white-space: nowrap;
}

.tab[aria-selected='true'] .tab-count {
  background: rgba(255, 255, 255, 0.15);
}

.tab-panel {
  min-width: 0;
}

.definition-list {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  margin: 0;
}

.definition-list dt {
  margin-bottom: 0.3rem;
  font-size: 0.77rem;
  font-weight: 650;
  color: var(--color-muted-foreground);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.definition-list dd {
  margin: 0;
  line-height: 1.7;
  white-space: pre-line;
}

.criteria-list {
  margin: 0;
  padding-left: 1.25rem;
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
}

.progress-main {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.progress-copy {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.progress-copy strong {
  color: var(--color-primary-dark);
  font-size: 0.95rem;
}

.phase-roadmap {
  display: flex;
  flex-direction: column;
  gap: 0;
  margin-top: 1rem;
}

.roadmap-step {
  position: relative;
  display: flex;
  gap: 0.75rem;
  padding-bottom: 1rem;
}

.roadmap-step:last-child {
  padding-bottom: 0;
}

.roadmap-step:not(:last-child)::before {
  content: '';
  position: absolute;
  left: 15px;
  top: 30px;
  bottom: 0;
  width: 1px;
  background: var(--color-border);
}

.roadmap-index {
  position: relative;
  z-index: 1;
  display: grid;
  place-items: center;
  width: 32px;
  height: 32px;
  flex: 0 0 auto;
  border: 1px solid var(--color-border);
  border-radius: 50%;
  background: var(--color-surface);
  font-size: 0.78rem;
  font-weight: 700;
  color: var(--color-muted-foreground);
}

.roadmap-index.done {
  border-color: var(--color-primary);
  background: var(--color-primary-soft);
  color: var(--color-primary-strong);
}

.roadmap-index.current {
  border-color: var(--color-accent);
  box-shadow: 0 0 0 3px var(--color-accent-soft);
}

.roadmap-name {
  font-size: 0.92rem;
  font-weight: 700;
  color: var(--color-primary-dark);
}

.task-check-grid {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
  margin-top: 0.8rem;
}

.task-check-chip {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.55rem 0.65rem;
  border: 1px solid var(--color-border);
  border-radius: 10px;
  color: var(--color-foreground);
  font-size: 0.86rem;
}

.task-check-chip:hover {
  text-decoration: none;
  border-color: var(--color-primary);
}

.task-check-chip.done {
  background: var(--color-surface-soft);
  color: var(--color-muted-foreground);
}

.task-check-chip svg {
  color: var(--color-primary-strong);
  flex: 0 0 auto;
}

.task-check-chip small {
  color: var(--color-muted-foreground);
}

.unchecked-dot {
  width: 16px;
  height: 16px;
  border: 1.5px solid var(--color-border-strong);
  border-radius: 50%;
  flex: 0 0 auto;
}

.mini-facts {
  display: flex;
  flex-direction: column;
  gap: 0.65rem;
  margin: 0;
}

.mini-facts > div {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 0.75rem;
  flex-wrap: wrap;
}

.mini-facts dt {
  font-size: 0.78rem;
  color: var(--color-muted-foreground);
}

.mini-facts dd {
  margin: 0;
  font-size: 0.82rem;
  text-align: right;
}

.side-phase-list {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
}

.side-phase {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem;
  margin: -0.5rem;
  border-radius: 10px;
}

.side-phase strong,
.side-phase small {
  display: block;
}

.side-phase strong {
  font-size: 0.83rem;
  color: var(--color-primary-dark);
}

.side-phase small {
  margin-top: 0.1rem;
  font-size: 0.72rem;
  color: var(--color-muted-foreground);
}

.feedback-mini {
  padding: 0.8rem;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  background: var(--color-surface-soft);
}

.acceptance-entry {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  flex-wrap: wrap;
  padding: 1rem;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  background: var(--color-surface-soft);
  margin-bottom: 1rem;
}

.entry-icon {
  display: grid;
  place-items: center;
  width: 38px;
  height: 38px;
  flex: 0 0 auto;
  border-radius: 11px;
  color: var(--color-warning);
  background: var(--color-warning-soft);
}

.entry-icon.ok {
  color: var(--color-success);
  background: var(--color-success-soft);
}

.acceptance-entry h3 {
  margin: 0 0 0.35rem;
  font-size: 0.95rem;
  color: var(--color-primary-dark);
}

.criteria-review {
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px solid var(--color-border);
}

.criteria-review h3 {
  margin: 0 0 0.5rem;
  font-size: 0.9rem;
  color: var(--color-primary-dark);
}

.criteria-review .help {
  margin-top: 0.65rem;
}

.history-list {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.history-item {
  padding: 0.85rem;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
}

.evidence-box {
  margin-top: 0.6rem;
  padding: 0.65rem;
  border-radius: 9px;
  background: var(--color-surface-soft);
}

.spin {
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

@media (max-width: 1100px) {
  .goal-fact-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 720px) {
  .goal-header-actions {
    justify-content: flex-start;
  }

  .goal-header-actions .btn {
    flex: 1 1 auto;
  }

  .goal-more-actions {
    flex: 1 1 auto;
  }

  .goal-more-actions > summary {
    width: 100%;
  }

  .goal-more-actions-menu {
    right: 0;
    left: auto;
  }
}

@media (max-width: 480px) {
  .goal-fact-grid {
    grid-template-columns: minmax(0, 1fr);
  }

  .next-actions,
  .next-actions .btn {
    width: 100%;
  }
}
</style>
````

### `apps/web/src/shared/components/hierarchy/hierarchyModel.ts`

- 行数：70
- SHA-256：`df4102a31505acfa544cd81237ba369080098c584ec69d2cfdc968adf441de26`

````ts
import type { GoalOverview } from '../../api/types'

export type HierarchyPhase = GoalOverview['phases'][number]
export type HierarchyTask = GoalOverview['tasks'][number]

export interface PhaseTaskGroup {
  phase: HierarchyPhase
  tasks: HierarchyTask[]
}

export interface HierarchyGroups {
  phaseGroups: PhaseTaskGroup[]
  unphasedTasks: HierarchyTask[]
  orphanTasks: HierarchyTask[]
}

function normalizePhaseId(phaseId: HierarchyTask['phaseId']): string | null {
  if (typeof phaseId !== 'string') return null
  const trimmed = phaseId.trim()
  return trimmed === '' ? null : trimmed
}

/**
 * Pure display grouping for Goal -> Phase -> Task.
 * - Keeps the server-provided phase order and task order.
 * - Groups tasks only by `phaseId` (never by `phaseName` or title).
 * - Tasks with a null/empty phaseId go to `unphasedTasks`.
 * - Tasks whose phaseId is not in the effective phase list go to `orphanTasks`.
 * - Duplicate phase/task IDs are de-duplicated defensively so nothing is counted twice.
 * - Never mutates the input arrays or objects.
 */
export function groupHierarchy(
  phases: readonly HierarchyPhase[],
  tasks: readonly HierarchyTask[],
): HierarchyGroups {
  const phaseGroups: PhaseTaskGroup[] = []
  const groupByPhaseId = new Map<string, PhaseTaskGroup>()

  for (const phase of phases) {
    if (!phase || typeof phase.id !== 'string' || phase.id.trim() === '') continue
    if (groupByPhaseId.has(phase.id)) continue
    const group: PhaseTaskGroup = { phase, tasks: [] }
    phaseGroups.push(group)
    groupByPhaseId.set(phase.id, group)
  }

  const unphasedTasks: HierarchyTask[] = []
  const orphanTasks: HierarchyTask[] = []
  const seenTaskIds = new Set<string>()

  for (const task of tasks) {
    if (!task) continue
    if (typeof task.id === 'string' && task.id !== '') {
      if (seenTaskIds.has(task.id)) continue
      seenTaskIds.add(task.id)
    }

    const phaseId = normalizePhaseId(task.phaseId)
    if (phaseId === null) {
      unphasedTasks.push(task)
      continue
    }

    const group = groupByPhaseId.get(phaseId)
    if (group) group.tasks.push(task)
    else orphanTasks.push(task)
  }

  return { phaseGroups, unphasedTasks, orphanTasks }
}
````

### `apps/web/src/shared/components/hierarchy/GoalHierarchyTree.vue`

- 行数：306
- SHA-256：`8a1032a24a7e56c1f1e9f2d92a93b6d93bbdef200c488cca9e133f97ed39bf59`

````vue
<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import { RouterLink } from 'vue-router'
import EmptyState from '../EmptyState.vue'
import PhaseTreeNode from './PhaseTreeNode.vue'
import TaskTreeNode from './TaskTreeNode.vue'
import { groupHierarchy, type HierarchyPhase, type HierarchyTask } from './hierarchyModel'
import { routes } from '../../utils/routes'

const props = defineProps<{
  goalId: string
  phases: HierarchyPhase[]
  tasks: HierarchyTask[]
}>()

defineSlots<{
  'phase-actions'?: (props: { phase: HierarchyPhase }) => unknown
  'task-extra'?: (props: { task: HierarchyTask }) => unknown
}>()

const collapsedPhaseIds = ref<Set<string>>(new Set())

const groups = computed(() => groupHierarchy(props.phases, props.tasks))
const hasPhases = computed(() => props.phases.length > 0)
const hasAnyContent = computed(() => hasPhases.value || props.tasks.length > 0)

function togglePhase(phaseId: string) {
  const next = new Set(collapsedPhaseIds.value)
  if (next.has(phaseId)) next.delete(phaseId)
  else next.add(phaseId)
  collapsedPhaseIds.value = next
}

function expandAll() {
  collapsedPhaseIds.value = new Set()
}

function collapseAll() {
  collapsedPhaseIds.value = new Set(props.phases.map((phase) => phase.id))
}

watch(
  () => props.goalId,
  () => {
    collapsedPhaseIds.value = new Set()
  },
)

watch(
  () => props.phases.map((phase) => phase.id),
  (ids) => {
    const valid = new Set(ids)
    const current = collapsedPhaseIds.value
    if ([...current].some((id) => !valid.has(id))) {
      collapsedPhaseIds.value = new Set([...current].filter((id) => valid.has(id)))
    }
  },
)
</script>

<template>
  <section class="hierarchy card card-pad" aria-label="当前正式计划层级" data-testid="goal-hierarchy">
    <header class="hierarchy-head">
      <div>
        <h2 class="section-title">当前正式计划</h2>
        <p class="section-kicker">
          仅展示当前正式计划中的有效阶段与当前计划任务；历史任务仍通过任务详情、行动记录和计划版本查看。
        </p>
      </div>
      <div v-if="hasPhases" class="hierarchy-toolbar" role="group" aria-label="阶段展开与折叠">
        <button type="button" class="btn btn-secondary btn-sm" @click="expandAll">展开全部</button>
        <button type="button" class="btn btn-secondary btn-sm" @click="collapseAll">折叠全部</button>
      </div>
    </header>

    <p class="hierarchy-note">
      <strong>阶段：</strong>按正式阶段顺序展示，不表示显式依赖关系。<br />
      <strong>任务：</strong>同一阶段内的任务并行推进，不表示先后顺序。
    </p>

    <div v-if="!hasPhases" class="hierarchy-notice" role="note">
      <span><strong>这是一个无阶段目标。</strong> 系统不会为了显示进度而创建虚构阶段。</span>
      <RouterLink :to="routes.goalPlan(goalId)" class="btn btn-sm btn-secondary">在 Working Plan 中管理任务</RouterLink>
    </div>

    <div v-if="hasAnyContent" class="hierarchy-body">
      <ol v-if="groups.phaseGroups.length" class="phase-list list-reset">
        <li v-for="group in groups.phaseGroups" :key="group.phase.id">
          <PhaseTreeNode
            :goal-id="goalId"
            :phase="group.phase"
            :task-count="group.tasks.length"
            :collapsed="collapsedPhaseIds.has(group.phase.id)"
            @toggle="togglePhase(group.phase.id)"
          >
            <template #actions>
              <slot name="phase-actions" :phase="group.phase" />
            </template>
            <ul v-if="group.tasks.length" class="task-list list-reset">
              <TaskTreeNode
                v-for="task in group.tasks"
                :key="task.id"
                :task="task"
                :phase-label="task.phaseName ?? group.phase.name"
              >
                <template #extra="slotProps">
                  <slot name="task-extra" :task="slotProps.task" />
                </template>
              </TaskTreeNode>
            </ul>
          </PhaseTreeNode>
        </li>
      </ol>

      <section
        v-if="groups.unphasedTasks.length"
        class="hierarchy-group"
        data-testid="unphased-group"
        aria-label="无阶段任务"
      >
        <header class="group-head">
          <h3 class="group-title">无阶段任务</h3>
          <p class="group-desc">这些任务直接归属于目标，不属于任何阶段。</p>
        </header>
        <ul class="task-list list-reset">
          <TaskTreeNode
            v-for="task in groups.unphasedTasks"
            :key="task.id"
            :task="task"
            :phase-label="task.phaseName ?? '无阶段'"
          >
            <template #extra="slotProps">
              <slot name="task-extra" :task="slotProps.task" />
            </template>
          </TaskTreeNode>
        </ul>
      </section>

      <section
        v-if="groups.orphanTasks.length"
        class="hierarchy-group"
        data-testid="orphan-group"
        aria-label="未归入当前阶段的任务"
      >
        <header class="group-head">
          <h3 class="group-title">未归入当前阶段的任务</h3>
          <p class="group-desc">
            这些任务引用的所属阶段已不在当前有效阶段列表中，可能已被移出、取消或软删除。
          </p>
        </header>
        <ul class="task-list list-reset">
          <TaskTreeNode
            v-for="task in groups.orphanTasks"
            :key="task.id"
            :task="task"
            :phase-label="task.phaseName ? `原所属阶段：${task.phaseName}` : '原所属阶段未知'"
          >
            <template #extra="slotProps">
              <slot name="task-extra" :task="slotProps.task" />
            </template>
          </TaskTreeNode>
        </ul>
      </section>
    </div>

    <EmptyState
      v-else
      title="还没有当前计划任务"
      description="任务定义在 Working Plan 中编辑并正式提交后，才会出现在当前正式计划中。"
    >
      <RouterLink :to="routes.goalPlan(goalId)" class="btn btn-primary">打开 Working Plan</RouterLink>
    </EmptyState>
  </section>
</template>

<style scoped>
.hierarchy {
  display: flex;
  flex-direction: column;
  gap: 0.9rem;
}

.hierarchy-head {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 1rem;
  flex-wrap: wrap;
}

.hierarchy-head > div:first-child {
  min-width: 0;
}

.hierarchy-toolbar {
  display: flex;
  flex-wrap: wrap;
  gap: 0.45rem;
}

.hierarchy-note {
  margin: 0;
  padding: 0.6rem 0.8rem;
  border-left: 3px solid var(--color-border-strong);
  border-radius: 0 8px 8px 0;
  background: var(--color-surface-soft);
  font-size: 0.8rem;
  line-height: 1.6;
  color: var(--color-muted-foreground);
}

.hierarchy-notice {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 0.75rem;
  flex-wrap: wrap;
  padding: 0.8rem 0.95rem;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  background: var(--color-surface-soft);
  font-size: 0.85rem;
  line-height: 1.55;
}

.hierarchy-body {
  display: flex;
  flex-direction: column;
  gap: 0.85rem;
  min-width: 0;
}

.phase-list {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.task-list {
  display: flex;
  flex-direction: column;
}

.hierarchy-group {
  display: flex;
  flex-direction: column;
  gap: 0.55rem;
  padding: 0.85rem 0.95rem;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  background: var(--color-surface);
  min-width: 0;
}

.group-head {
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
  min-width: 0;
}

.group-title {
  margin: 0;
  font-size: 0.92rem;
  color: var(--color-primary-dark);
}

.group-desc {
  margin: 0;
  font-size: 0.78rem;
  line-height: 1.5;
  color: var(--color-muted-foreground);
}

.hierarchy-group .task-list {
  border-top: 1px solid var(--color-border);
}

.hierarchy-group :deep(.task-row) {
  padding-left: 0;
  padding-right: 0;
}

@media (max-width: 720px) {
  .hierarchy {
    padding: 0.85rem;
  }

  .hierarchy-toolbar {
    width: 100%;
  }

  .hierarchy-toolbar .btn {
    flex: 1 1 auto;
  }

  .hierarchy-notice {
    align-items: flex-start;
    flex-direction: column;
  }

  .hierarchy-group {
    padding: 0.75rem;
  }
}
</style>
````

### `apps/web/src/shared/components/hierarchy/PhaseTreeNode.vue`

- 行数：234
- SHA-256：`0fbaec1573ccc1b15d350f605faafdd58774cb01c5c724026bb6e39e248a5e9e`

````vue
<script setup lang="ts">
import { computed } from 'vue'
import { RouterLink } from 'vue-router'
import { ChevronDown, ChevronRight } from 'lucide-vue-next'
import StatusBadge from '../StatusBadge.vue'
import { acceptanceResultLabel, formatDateTime, phaseStatusLabel } from '../../utils/format'
import { routes } from '../../utils/routes'
import type { HierarchyPhase } from './hierarchyModel'

const props = defineProps<{
  goalId: string
  phase: HierarchyPhase
  taskCount: number
  collapsed: boolean
}>()

const emit = defineEmits<{ toggle: [] }>()

defineSlots<{
  actions?: (props: { phase: HierarchyPhase }) => unknown
  default?: () => unknown
}>()

const panelId = computed(() => `phase-panel-${props.phase.id}`)
const toggleLabel = computed(() => `${props.collapsed ? '展开' : '折叠'}阶段：${props.phase.name}`)
</script>

<template>
  <section
    class="phase-node"
    data-testid="phase-node"
    :data-phase-id="phase.id"
    :aria-label="`阶段：${phase.name}`"
  >
    <div class="phase-head">
      <button
        type="button"
        class="phase-toggle"
        :aria-expanded="!collapsed"
        :aria-controls="panelId"
        :aria-label="toggleLabel"
        @click="emit('toggle')"
      >
        <ChevronRight v-if="collapsed" :size="18" aria-hidden="true" />
        <ChevronDown v-else :size="18" aria-hidden="true" />
      </button>
      <div class="phase-number" aria-hidden="true">{{ phase.sequence }}</div>
      <div class="phase-main">
        <div class="phase-title-row">
          <div class="phase-title-wrap">
            <RouterLink :to="routes.phaseDetail(goalId, phase.id)" class="phase-name">{{ phase.name }}</RouterLink>
            <p v-if="phase.expectedResult" class="phase-result">{{ phase.expectedResult }}</p>
          </div>
          <div class="badge-row">
            <StatusBadge :status="phase.status" :label="phaseStatusLabel(phase.status)" />
            <span
              v-if="phase.latestAcceptance"
              class="badge"
              :class="phase.latestAcceptance.result === 'PASS' ? 'badge-success' : 'badge-danger'"
            >
              最近验收 {{ acceptanceResultLabel(phase.latestAcceptance.result) }}
            </span>
          </div>
        </div>
        <div class="phase-meta">
          <span>已完成 {{ phase.progress.completedTasks }} / {{ phase.progress.totalTasks }} 项任务</span>
          <span v-if="phase.statusBeforeHold">暂停前状态：{{ phaseStatusLabel(phase.statusBeforeHold) }}</span>
          <span v-if="phase.latestAcceptance">最近验收时间：{{ formatDateTime(phase.latestAcceptance.acceptedAt) }}</span>
        </div>
      </div>
    </div>

    <div v-if="$slots.actions" class="phase-actions">
      <slot name="actions" :phase="phase" />
    </div>

    <div v-show="!collapsed" :id="panelId" class="phase-panel">
      <p v-if="taskCount === 0" class="phase-empty">
        该阶段还没有任务。<span>请在 Working Plan 中添加任务并正式提交。</span>
      </p>
      <slot />
    </div>
  </section>
</template>

<style scoped>
.phase-node {
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  background: var(--color-surface);
  overflow: hidden;
}

.phase-head {
  display: flex;
  align-items: flex-start;
  gap: 0.65rem;
  padding: 0.85rem 0.95rem;
  background: var(--color-surface-soft);
  flex-wrap: wrap;
}

.phase-toggle {
  display: inline-grid;
  place-items: center;
  width: 40px;
  height: 40px;
  flex: 0 0 auto;
  border: 1px solid var(--color-border);
  border-radius: 9px;
  background: var(--color-surface);
  color: var(--color-primary-dark);
  cursor: pointer;
}

.phase-toggle:hover {
  border-color: var(--color-primary);
  background: var(--color-primary-soft);
}

.phase-toggle:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}

.phase-number {
  display: grid;
  place-items: center;
  width: 36px;
  height: 36px;
  flex: 0 0 auto;
  border-radius: 11px;
  background: var(--color-primary-dark);
  color: #fff;
  font-weight: 700;
}

.phase-main {
  flex: 1 1 18rem;
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
}

.phase-title-row {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 0.5rem;
  flex-wrap: wrap;
  min-width: 0;
}

.phase-title-wrap {
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 0.15rem;
}

.phase-name {
  font-size: 1rem;
  font-weight: 700;
  color: var(--color-primary-dark);
  overflow-wrap: anywhere;
}

.phase-result {
  margin: 0;
  font-size: 0.78rem;
  color: var(--color-muted-foreground);
  line-height: 1.5;
  overflow-wrap: anywhere;
}

.phase-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 0.25rem 0.8rem;
  font-size: 0.76rem;
  color: var(--color-muted-foreground);
  line-height: 1.5;
}

.phase-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.45rem;
  padding: 0.7rem 0.95rem;
  border-top: 1px solid var(--color-border);
}

.phase-panel {
  border-top: 1px solid var(--color-border);
}

.phase-empty {
  margin: 0;
  padding: 0.85rem 0.95rem;
  font-size: 0.82rem;
  color: var(--color-muted-foreground);
  line-height: 1.55;
}

.phase-empty span {
  color: var(--color-muted-foreground);
}

@media (max-width: 720px) {
  .phase-head {
    padding: 0.75rem;
    gap: 0.55rem;
  }

  .phase-toggle {
    width: 44px;
    height: 44px;
  }

  .phase-actions {
    padding: 0.65rem 0.75rem;
  }

  .phase-actions :deep(.btn) {
    flex: 1 1 auto;
    justify-content: center;
  }

  .phase-empty {
    padding: 0.75rem;
  }
}
</style>
````

### `apps/web/src/shared/components/hierarchy/TaskTreeNode.vue`

- 行数：130
- SHA-256：`cf5de4c7aafaabd14426fe6e1fe270a1eec8f3805fa855d1f0890fbdb5feb541`

````vue
<script setup lang="ts">
import { computed } from 'vue'
import { RouterLink } from 'vue-router'
import { ArrowRight } from 'lucide-vue-next'
import StatusBadge from '../StatusBadge.vue'
import { formatShortDate, priorityLabel, taskStatusLabel, truncate } from '../../utils/format'
import { routes } from '../../utils/routes'
import type { HierarchyTask } from './hierarchyModel'

const props = withDefaults(
  defineProps<{
    task: HierarchyTask
    phaseLabel?: string
    showPhaseName?: boolean
  }>(),
  { phaseLabel: undefined, showPhaseName: true },
)

defineSlots<{
  extra?: (props: { task: HierarchyTask }) => unknown
}>()

const displayedPhaseLabel = computed(() => props.phaseLabel ?? props.task.phaseName ?? '无阶段')
const plannedLabel = computed(() => {
  if (!props.task.plannedDate) return '尚未安排'
  return `${formatShortDate(props.task.plannedDate)}${props.task.plannedTime ? ` ${props.task.plannedTime}` : ''}`
})
</script>

<template>
  <li class="task-row" data-testid="task-node" :data-task-id="task.id">
    <div class="task-main">
      <div class="task-title-line">
        <RouterLink :to="routes.taskDetail(task.id)" class="task-title-link">{{ task.title }}</RouterLink>
        <StatusBadge :status="task.status" :label="taskStatusLabel(task.status)" />
      </div>
      <p v-if="task.description" class="task-desc">{{ truncate(task.description, 80) }}</p>
      <div class="task-meta">
        <span class="task-meta-item">优先级：{{ priorityLabel(task.priority) }}</span>
        <span class="task-meta-item">计划：{{ plannedLabel }}</span>
        <span v-if="showPhaseName" class="task-meta-item">所属阶段：{{ displayedPhaseLabel }}</span>
      </div>
    </div>
    <RouterLink :to="routes.taskDetail(task.id)" class="task-view-link">
      查看<ArrowRight :size="14" aria-hidden="true" />
    </RouterLink>
    <slot name="extra" :task="task" />
  </li>
</template>

<style scoped>
.task-row {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 0.75rem;
  padding: 0.7rem 0.95rem 0.7rem 1.4rem;
  background: var(--color-surface);
}

.task-row + .task-row {
  border-top: 1px solid var(--color-border);
}

.task-main {
  flex: 1 1 auto;
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.task-title-line {
  display: flex;
  align-items: center;
  gap: 0.45rem;
  flex-wrap: wrap;
  min-width: 0;
}

.task-title-link {
  font-weight: 650;
  color: var(--color-primary-dark);
  overflow-wrap: anywhere;
}

.task-desc {
  margin: 0;
  font-size: 0.78rem;
  color: var(--color-muted-foreground);
  line-height: 1.5;
  overflow-wrap: anywhere;
}

.task-meta {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.3rem 0.75rem;
  font-size: 0.75rem;
  color: var(--color-muted-foreground);
  line-height: 1.5;
}

.task-meta-item {
  overflow-wrap: anywhere;
}

.task-view-link {
  display: inline-flex;
  align-items: center;
  gap: 0.25rem;
  flex: 0 0 auto;
  font-size: 0.8rem;
  font-weight: 650;
  min-height: 32px;
}

@media (max-width: 720px) {
  .task-row {
    flex-direction: column;
    gap: 0.45rem;
    padding: 0.75rem;
  }

  .task-view-link {
    min-height: 44px;
  }
}
</style>
````

### `apps/web/src/shared/components/hierarchy/hierarchyModel.spec.ts`

- 行数：200
- SHA-256：`15fb01ad3677d6fac8a86d2ae361fe1c965b98d8b5ee3b86a3738300fd2338b3`

````ts
import { describe, expect, it } from 'vitest'
import { groupHierarchy, type HierarchyPhase, type HierarchyTask } from './hierarchyModel'

function makePhase(overrides: Partial<HierarchyPhase> & Pick<HierarchyPhase, 'id' | 'sequence'>): HierarchyPhase {
  const base: HierarchyPhase = {
    id: overrides.id,
    goalId: 'goal-1',
    name: `阶段 ${overrides.sequence}`,
    description: '',
    expectedResult: '',
    acceptanceCriteria: [],
    requiredEvidence: [],
    sequence: overrides.sequence,
    startDate: null,
    dueDate: null,
    status: 'NOT_STARTED',
    statusBeforeHold: null,
    createdAt: '2026-12-22T00:00:00.000Z',
    updatedAt: '2026-12-22T00:00:00.000Z',
    removedFromPlanAt: null,
    deletedAt: null,
    progress: { completedTasks: 0, totalTasks: 0 },
    latestAcceptance: null,
  }
  return { ...base, ...overrides }
}

function makeTask(overrides: Partial<HierarchyTask> & Pick<HierarchyTask, 'id' | 'phaseId'>): HierarchyTask {
  const base: HierarchyTask = {
    id: overrides.id,
    goalId: 'goal-1',
    phaseId: overrides.phaseId,
    title: `任务 ${overrides.id}`,
    description: '',
    completionCriteria: [],
    execution30: '',
    execution60: '',
    execution100: '',
    plannedDate: null,
    plannedTime: null,
    estimatedDuration: null,
    priority: 'MEDIUM',
    status: 'TODO',
    createdAt: '2026-12-22T00:00:00.000Z',
    updatedAt: '2026-12-22T00:00:00.000Z',
    removedFromPlanAt: null,
    deletedAt: null,
    phaseName: null,
    dependencyCount: 0,
  }
  return { ...base, ...overrides }
}

describe('groupHierarchy', () => {
  it('groups tasks into their matching phases and keeps server order', () => {
    const phases = [
      makePhase({ id: 'phase-2', name: '第二阶段', sequence: 2 }),
      makePhase({ id: 'phase-1', name: '第一阶段', sequence: 1 }),
    ]
    const tasks = [
      makeTask({ id: 'task-b', phaseId: 'phase-2', phaseName: '第二阶段' }),
      makeTask({ id: 'task-a', phaseId: 'phase-1', phaseName: '第一阶段' }),
      makeTask({ id: 'task-c', phaseId: 'phase-2', phaseName: '第二阶段' }),
    ]

    const result = groupHierarchy(phases, tasks)

    expect(result.phaseGroups.map((group) => group.phase.id)).toEqual(['phase-2', 'phase-1'])
    expect(result.phaseGroups[0]!.tasks.map((task) => task.id)).toEqual(['task-b', 'task-c'])
    expect(result.phaseGroups[1]!.tasks.map((task) => task.id)).toEqual(['task-a'])
    expect(result.unphasedTasks).toEqual([])
    expect(result.orphanTasks).toEqual([])
  })

  it('keeps unphased tasks separate even when the goal has phases', () => {
    const phases = [makePhase({ id: 'phase-1', sequence: 1 })]
    const tasks = [
      makeTask({ id: 'task-phased', phaseId: 'phase-1', phaseName: '阶段 1' }),
      makeTask({ id: 'task-unphased', phaseId: null }),
      makeTask({ id: 'task-empty-id', phaseId: '   ' }),
    ]

    const result = groupHierarchy(phases, tasks)

    expect(result.phaseGroups[0]!.tasks.map((task) => task.id)).toEqual(['task-phased'])
    expect(result.unphasedTasks.map((task) => task.id)).toEqual(['task-unphased', 'task-empty-id'])
    expect(result.orphanTasks).toEqual([])
  })

  it('keeps empty phases as groups', () => {
    const phases = [
      makePhase({ id: 'phase-1', sequence: 1 }),
      makePhase({ id: 'phase-empty', sequence: 2 }),
    ]
    const tasks = [makeTask({ id: 'task-a', phaseId: 'phase-1' })]

    const result = groupHierarchy(phases, tasks)

    expect(result.phaseGroups).toHaveLength(2)
    expect(result.phaseGroups[1]!.phase.id).toBe('phase-empty')
    expect(result.phaseGroups[1]!.tasks).toEqual([])
  })

  it('places tasks with unknown phaseId into orphanTasks without using phaseName', () => {
    const phases = [makePhase({ id: 'phase-1', name: '第一阶段', sequence: 1 })]
    const tasks = [
      makeTask({ id: 'task-orphan', phaseId: 'phase-deleted', phaseName: '第一阶段' }),
      makeTask({ id: 'task-unknown', phaseId: 'phase-missing', phaseName: null }),
    ]

    const result = groupHierarchy(phases, tasks)

    expect(result.phaseGroups[0]!.tasks).toEqual([])
    expect(result.unphasedTasks).toEqual([])
    expect(result.orphanTasks.map((task) => task.id)).toEqual(['task-orphan', 'task-unknown'])
  })

  it('handles goals without phases', () => {
    const tasks = [
      makeTask({ id: 'task-a', phaseId: null }),
      makeTask({ id: 'task-b', phaseId: null }),
    ]

    const result = groupHierarchy([], tasks)

    expect(result.phaseGroups).toEqual([])
    expect(result.unphasedTasks.map((task) => task.id)).toEqual(['task-a', 'task-b'])
    expect(result.orphanTasks).toEqual([])
  })

  it('assigns every task to exactly one group and preserves the total count', () => {
    const phases = [
      makePhase({ id: 'phase-1', sequence: 1 }),
      makePhase({ id: 'phase-2', sequence: 2 }),
    ]
    const tasks = [
      makeTask({ id: 'task-1', phaseId: 'phase-1' }),
      makeTask({ id: 'task-2', phaseId: 'phase-2' }),
      makeTask({ id: 'task-3', phaseId: null }),
      makeTask({ id: 'task-4', phaseId: 'phase-orphan' }),
      makeTask({ id: 'task-5', phaseId: 'phase-1' }),
    ]

    const result = groupHierarchy(phases, tasks)
    const groupedIds = [
      ...result.phaseGroups.flatMap((group) => group.tasks.map((task) => task.id)),
      ...result.unphasedTasks.map((task) => task.id),
      ...result.orphanTasks.map((task) => task.id),
    ]

    expect(groupedIds).toHaveLength(tasks.length)
    expect(new Set(groupedIds).size).toBe(tasks.length)
    expect(
      result.phaseGroups.reduce((total, group) => total + group.tasks.length, 0)
        + result.unphasedTasks.length
        + result.orphanTasks.length,
    ).toBe(tasks.length)
  })

  it('does not mutate the input arrays or task objects', () => {
    const phases = [makePhase({ id: 'phase-1', sequence: 1 })]
    const tasks = [makeTask({ id: 'task-1', phaseId: 'phase-1' })]
    const phasesSnapshot = JSON.parse(JSON.stringify(phases))
    const tasksSnapshot = JSON.parse(JSON.stringify(tasks))

    const result = groupHierarchy(phases, tasks)

    expect(phases).toEqual(phasesSnapshot)
    expect(tasks).toEqual(tasksSnapshot)
    expect(result.phaseGroups[0]!.tasks[0]).toBe(tasks[0])
    expect(phases).toHaveLength(1)
    expect(tasks).toHaveLength(1)
  })

  it('handles empty data and defensive duplicate ids', () => {
    expect(groupHierarchy([], [])).toEqual({ phaseGroups: [], unphasedTasks: [], orphanTasks: [] })

    const phases = [
      makePhase({ id: 'phase-1', sequence: 1 }),
      makePhase({ id: 'phase-1', sequence: 1, name: '重复阶段' }),
    ]
    const tasks = [
      makeTask({ id: 'task-1', phaseId: 'phase-1' }),
      makeTask({ id: 'task-1', phaseId: 'phase-1' }),
      makeTask({ id: 'task-2', phaseId: null }),
    ]

    const result = groupHierarchy(phases, tasks)
    const groupedIds = [
      ...result.phaseGroups.flatMap((group) => group.tasks.map((task) => task.id)),
      ...result.unphasedTasks.map((task) => task.id),
      ...result.orphanTasks.map((task) => task.id),
    ]

    expect(result.phaseGroups).toHaveLength(1)
    expect(result.phaseGroups[0]!.tasks.map((task) => task.id)).toEqual(['task-1'])
    expect(groupedIds).toEqual(['task-1', 'task-2'])
    expect(new Set(groupedIds).size).toBe(groupedIds.length)
  })
})
````

### `apps/web/src/shared/components/hierarchy/GoalHierarchyTree.spec.ts`

- 行数：282
- SHA-256：`4f60e51d2f95e41fa6ab0cc373d2003454aa99ff064b95f938f45f79371baf3c`

````ts
import { h } from 'vue'
import { mount } from '@vue/test-utils'
import { describe, expect, it } from 'vitest'
import GoalHierarchyTree from './GoalHierarchyTree.vue'
import type { HierarchyPhase, HierarchyTask } from './hierarchyModel'

const RouterLinkStub = {
  props: ['to'],
  template: '<a :data-to="typeof to === \'string\' ? to : JSON.stringify(to)"><slot /></a>',
}

function makePhase(overrides: Partial<HierarchyPhase> & Pick<HierarchyPhase, 'id' | 'sequence'>): HierarchyPhase {
  const base: HierarchyPhase = {
    id: overrides.id,
    goalId: 'goal-1',
    name: `阶段 ${overrides.sequence}`,
    description: '',
    expectedResult: '',
    acceptanceCriteria: [],
    requiredEvidence: [],
    sequence: overrides.sequence,
    startDate: null,
    dueDate: null,
    status: 'NOT_STARTED',
    statusBeforeHold: null,
    createdAt: '2026-12-22T00:00:00.000Z',
    updatedAt: '2026-12-22T00:00:00.000Z',
    removedFromPlanAt: null,
    deletedAt: null,
    progress: { completedTasks: 0, totalTasks: 0 },
    latestAcceptance: null,
  }
  return { ...base, ...overrides }
}

function makeTask(overrides: Partial<HierarchyTask> & Pick<HierarchyTask, 'id' | 'phaseId'>): HierarchyTask {
  const base: HierarchyTask = {
    id: overrides.id,
    goalId: 'goal-1',
    phaseId: overrides.phaseId,
    title: `任务 ${overrides.id}`,
    description: '',
    completionCriteria: [],
    execution30: '',
    execution60: '',
    execution100: '',
    plannedDate: null,
    plannedTime: null,
    estimatedDuration: null,
    priority: 'MEDIUM',
    status: 'TODO',
    createdAt: '2026-12-22T00:00:00.000Z',
    updatedAt: '2026-12-22T00:00:00.000Z',
    removedFromPlanAt: null,
    deletedAt: null,
    phaseName: null,
    dependencyCount: 0,
  }
  return { ...base, ...overrides }
}

function makeFixtures() {
  const phases = [
    makePhase({
      id: 'phase-1',
      sequence: 1,
      name: 'Java 基础',
      expectedResult: '掌握基础语法',
      status: 'ACTIVE',
      progress: { completedTasks: 1, totalTasks: 2 },
    }),
    makePhase({ id: 'phase-2', sequence: 2, name: '项目实战', status: 'NOT_STARTED' }),
  ]
  const tasks = [
    makeTask({
      id: 'task-1',
      phaseId: 'phase-1',
      phaseName: 'Java 基础',
      title: '完成语法练习',
      description: '完成第一章的核心练习并整理错题。',
      status: 'COMPLETED',
      priority: 'HIGH',
      plannedDate: '2026-12-22',
      plannedTime: '09:30',
      dependencyCount: 99,
    }),
    makeTask({
      id: 'task-2',
      phaseId: 'phase-1',
      phaseName: 'Java 基础',
      title: '整理笔记',
      status: 'IN_PROGRESS',
    }),
    makeTask({ id: 'task-3', phaseId: null, title: '独立任务' }),
    makeTask({
      id: 'task-4',
      phaseId: 'phase-deleted',
      phaseName: '已删除阶段',
      title: '孤儿任务',
    }),
  ]
  return { phases, tasks }
}

function mountTree(options: {
  phases?: HierarchyPhase[]
  tasks?: HierarchyTask[]
  goalId?: string
  slots?: Record<string, unknown>
} = {}) {
  const { phases = [], tasks = [] } = options
  return mount(GoalHierarchyTree, {
    props: {
      goalId: options.goalId ?? 'goal-1',
      phases,
      tasks,
    },
    slots: options.slots as never,
    global: { stubs: { RouterLink: RouterLinkStub } },
  })
}

describe('GoalHierarchyTree', () => {
  it('renders phase groups, task rows and explicit phase names in server order', () => {
    const { phases, tasks } = makeFixtures()
    const wrapper = mountTree({ phases, tasks })

    const phaseNodes = wrapper.findAll('[data-testid="phase-node"]')
    expect(phaseNodes).toHaveLength(2)
    expect(phaseNodes[0]!.text()).toContain('Java 基础')
    expect(phaseNodes[1]!.text()).toContain('项目实战')

    const phaseLinks = wrapper.findAll('a.phase-name')
    expect(phaseLinks.map((link) => link.attributes('data-to'))).toEqual([
      '/goals/goal-1/phases/phase-1',
      '/goals/goal-1/phases/phase-2',
    ])

    const phaseOneTasks = phaseNodes[0]!.findAll('[data-testid="task-node"]')
    expect(phaseOneTasks.map((node) => node.attributes('data-task-id'))).toEqual(['task-1', 'task-2'])
    expect(phaseOneTasks[0]!.text()).toContain('完成语法练习')
    expect(phaseOneTasks[0]!.text()).toContain('所属阶段：Java 基础')
    expect(phaseOneTasks[0]!.text()).toContain('优先级：高')
    expect(phaseOneTasks[0]!.text()).toContain('计划：12月22日 09:30')
    expect(phaseOneTasks[0]!.find('a.task-title-link').attributes('data-to')).toBe('/tasks/task-1')
    expect(phaseOneTasks[0]!.find('a.task-view-link').attributes('data-to')).toBe('/tasks/task-1')
    expect(phaseNodes[1]!.findAll('[data-testid="task-node"]')).toHaveLength(0)
  })

  it('expands all phases by default and toggles a single phase with aria attributes', async () => {
    const { phases, tasks } = makeFixtures()
    const wrapper = mountTree({ phases, tasks })

    const toggle = wrapper.get('button[aria-label="折叠阶段：Java 基础"]')
    expect(toggle.attributes('aria-expanded')).toBe('true')
    const panelId = toggle.attributes('aria-controls')
    expect(panelId).toBe('phase-panel-phase-1')
    expect(wrapper.get(`#${panelId}`).isVisible()).toBe(true)

    await toggle.trigger('click')

    const collapsedToggle = wrapper.get('button[aria-label="展开阶段：Java 基础"]')
    expect(collapsedToggle.attributes('aria-expanded')).toBe('false')
    expect(collapsedToggle.attributes('aria-controls')).toBe(panelId)
    expect(wrapper.get(`#${panelId}`).attributes('style')).toContain('display: none')
    expect(wrapper.get(`#${panelId}`).text()).toContain('完成语法练习')

    await collapsedToggle.trigger('click')
    expect(wrapper.get('button[aria-label="折叠阶段：Java 基础"]').attributes('aria-expanded')).toBe('true')
    expect(wrapper.get(`#${panelId}`).attributes('style') ?? '').not.toContain('display: none')
  })

  it('supports collapse all and expand all', async () => {
    const { phases, tasks } = makeFixtures()
    const wrapper = mountTree({ phases, tasks })

    const toolbar = wrapper.get('[role="group"][aria-label="阶段展开与折叠"]')
    const collapseAllButton = toolbar.findAll('button').find((button) => button.text() === '折叠全部')!
    await collapseAllButton.trigger('click')

    expect(wrapper.findAll('.phase-toggle').every((button) => button.attributes('aria-expanded') === 'false')).toBe(true)
    expect(wrapper.find('#phase-panel-phase-1').attributes('style')).toContain('display: none')
    expect(wrapper.find('#phase-panel-phase-2').attributes('style')).toContain('display: none')

    const expandAllButton = toolbar.findAll('button').find((button) => button.text() === '展开全部')!
    await expandAllButton.trigger('click')
    expect(wrapper.findAll('.phase-toggle').every((button) => button.attributes('aria-expanded') === 'true')).toBe(true)
  })

  it('keeps phase actions visible and usable when a phase is collapsed', async () => {
    const { phases, tasks } = makeFixtures()
    const wrapper = mountTree({
      phases,
      tasks,
      slots: {
        'phase-actions': (slotProps: { phase: HierarchyPhase }) =>
          h('button', { class: 'slot-action' }, `${slotProps.phase.name} 操作`),
      },
    })

    const actionButtons = wrapper.findAll('.slot-action')
    expect(actionButtons).toHaveLength(2)
    expect(actionButtons[0]!.text()).toBe('Java 基础 操作')

    await wrapper.get('button[aria-label="折叠阶段：Java 基础"]').trigger('click')
    expect(wrapper.findAll('.slot-action')[0]!.isVisible()).toBe(true)
  })

  it('shows an explicit empty state for phases without tasks', () => {
    const { phases, tasks } = makeFixtures()
    const wrapper = mountTree({ phases, tasks })

    const secondPhase = wrapper.findAll('[data-testid="phase-node"]')[1]!
    expect(secondPhase.text()).toContain('该阶段还没有任务。请在 Working Plan 中添加任务并正式提交。')
  })

  it('renders unphased and orphan task groups separately', () => {
    const { phases, tasks } = makeFixtures()
    const wrapper = mountTree({ phases, tasks })

    const unphased = wrapper.get('[data-testid="unphased-group"]')
    expect(unphased.text()).toContain('无阶段任务')
    expect(unphased.text()).toContain('这些任务直接归属于目标，不属于任何阶段。')
    expect(unphased.find('[data-task-id="task-3"]').exists()).toBe(true)

    const orphan = wrapper.get('[data-testid="orphan-group"]')
    expect(orphan.text()).toContain('未归入当前阶段的任务')
    expect(orphan.text()).toContain('这些任务引用的所属阶段已不在当前有效阶段列表中，可能已被移出、取消或软删除。')
    expect(orphan.find('[data-task-id="task-4"]').exists()).toBe(true)
    expect(orphan.text()).toContain('原所属阶段：已删除阶段')
    expect(orphan.find('[data-to*="/phases/phase-deleted"]').exists()).toBe(false)
  })

  it('handles a goal without phases and an entirely empty goal', () => {
    const unphasedGoal = mountTree({
      phases: [],
      tasks: [makeTask({ id: 'task-a', phaseId: null })],
    })
    expect(unphasedGoal.find('[data-testid="phase-node"]').exists()).toBe(false)
    expect(unphasedGoal.text()).toContain('这是一个无阶段目标。')
    expect(unphasedGoal.get('[data-testid="unphased-group"]').text()).toContain('task-a')
    expect(unphasedGoal.text()).toContain('按正式阶段顺序展示，不表示显式依赖关系。')
    expect(unphasedGoal.text()).toContain('同一阶段内的任务并行推进，不表示先后顺序。')

    const emptyGoal = mountTree({ phases: [], tasks: [] })
    expect(emptyGoal.text()).toContain('还没有当前计划任务')
    expect(emptyGoal.find('a.btn-primary').attributes('data-to')).toBe('/goals/goal-1/plan')
  })

  it('does not render dependencyCount, execution modes or dependency arrows', () => {
    const { phases, tasks } = makeFixtures()
    const wrapper = mountTree({ phases, tasks })

    const text = wrapper.text()
    expect(text).not.toContain('99')
    expect(text).not.toContain('依赖数量')
    expect(text).not.toContain('daily')
    expect(text).not.toContain('weekly')
    expect(text).not.toContain('每日')
    expect(text).not.toContain('每周')
    expect(wrapper.find('.dependency-arrow').exists()).toBe(false)
    expect(wrapper.find('[data-testid="task-node"]').attributes('dependencycount')).toBeUndefined()
  })

  it('prunes collapsed state when a phase disappears and resets when goal changes', async () => {
    const { phases, tasks } = makeFixtures()
    const wrapper = mountTree({ phases, tasks })

    await wrapper.get('button[aria-label="折叠阶段：Java 基础"]').trigger('click')
    await wrapper.get('button[aria-label="折叠阶段：项目实战"]').trigger('click')
    expect(wrapper.find('button[aria-label="展开阶段：Java 基础"]').exists()).toBe(true)

    await wrapper.setProps({ phases: [phases[0]!] })
    expect(wrapper.find('button[aria-label="展开阶段：Java 基础"]').exists()).toBe(true)

    await wrapper.setProps({ phases: [phases[0]!, phases[1]!] })
    expect(wrapper.find('button[aria-label="折叠阶段：项目实战"]').exists()).toBe(true)

    await wrapper.setProps({ goalId: 'goal-2' })
    expect(wrapper.find('button[aria-label="折叠阶段：Java 基础"]').exists()).toBe(true)
  })
})
````

### `tests/e2e/app.spec.ts`

- 行数：494
- SHA-256：`922cb91eacaf6a3655067b937390a3877d59c9432f8f1aa5e89f4e81fdfba829`

````ts
import { expect, test } from '@playwright/test'

function todayInHongKong(): string {
  return new Intl.DateTimeFormat('en-CA', { timeZone: 'Asia/Hong_Kong' }).format(new Date())
}

test('完整行动闭环：创建目标 → 正式计划 → 安排 → 确认 → 阶段验收 → 目标验收 → 反馈', async ({ page }) => {
  const stamp = Date.now()
  const title = `E2E 学习冲刺 ${stamp}`
  const taskTitle = `完成第一章练习 ${stamp}`
  const today = todayInHongKong()

  await page.goto('/today')
  await expect(page.getByRole('heading', { level: 1 })).toContainText('今天')

  await page.getByRole('navigation', { name: '一级导航' }).getByRole('link', { name: '目标', exact: true }).click()
  await expect(page).toHaveURL(/\/goals$/)
  await page.locator('.page-header').getByRole('button', { name: '新建目标' }).click()

  const createDialog = page.getByRole('dialog', { name: '创建一个新目标' })
  await createDialog.getByLabel(/目标名称/).fill(title)
  await createDialog.getByLabel(/背景描述/).fill('通过浏览器端到端流程验证目标到验收的完整闭环。')
  await createDialog.getByLabel(/预期结果/).fill('完成全部练习并通过最终自测')
  await createDialog.getByLabel(/目标验收标准/).fill('完成全部章节练习\n最终自测正确率达到 80%')
  await createDialog.getByRole('button', { name: /创建目标与 V1/ }).click()

  await expect(page).toHaveURL(/\/goals\/[^/]+$/)
  await expect(page.getByRole('heading', { level: 1 })).toHaveText(title)
  await expect(page.locator('.goal-header').getByText('进行中').first()).toBeVisible()
  await expect(page.getByText('V1', { exact: true }).first()).toBeVisible()

  await page.getByRole('link', { name: /编辑 Working Plan/ }).click()
  await expect(page).toHaveURL(/\/goals\/[^/]+\/plan$/)
  await expect(page.getByRole('heading', { level: 1 })).toContainText('的正式计划')
  await page.getByLabel(/目标描述/).fill('这份说明通过 Working Plan 正式提交后进入 V2 快照。')

  await page.getByRole('button', { name: /添加阶段/ }).click()
  const phaseCard = page.locator('.phase-edit-card').first()
  await expect(phaseCard).toBeVisible()
  await phaseCard.getByLabel(/阶段名称/).fill('基础阶段')
  await phaseCard.getByLabel(/阶段描述/).fill('打牢基础，形成可检查的阶段成果。')
  await phaseCard.getByLabel(/预期成果/).fill('掌握基础概念并完成章节练习')
  await phaseCard.getByLabel(/验收标准/).fill('完成阶段练习并通过自测')

  await page.getByRole('button', { name: /添加任务/ }).click()
  const taskCard = page.locator('.task-edit-card').first()
  await expect(taskCard).toBeVisible()
  await taskCard.getByLabel(/任务名称/).fill(taskTitle)
  await taskCard.getByLabel(/任务内容/).fill('完成第一章的核心练习并整理错题。')
  await taskCard.getByLabel(/整体完成标准/).fill('完成全部章节练习且正确率达到 80%')
  await taskCard.getByLabel(/30% · 最小有效执行/).fill('完成 5 道代表性练习')
  await taskCard.getByLabel(/60% · 正常执行/).fill('完成 15 道练习且正确率达到 70%')
  await taskCard.getByLabel(/100% · 超额执行/).fill('完成 20 道练习并整理错题')

  await page.getByRole('button', { name: /^保存草稿$/ }).click()
  await expect(page.getByText(/草稿已保存/).first()).toBeVisible()
  await page.getByRole('button', { name: /校验计划/ }).click()
  await expect(page.getByText('校验通过').first()).toBeVisible()
  await page.getByRole('button', { name: /审阅并正式提交/ }).click()

  const commitDialog = page.getByRole('dialog', { name: /正式提交新的计划版本/ })
  await expect(commitDialog).toBeVisible()
  await commitDialog.getByLabel(/变更理由/).fill('建立基础阶段和第一章练习任务')
  await commitDialog.getByRole('button', { name: /正式提交 V2/ }).click()
  await expect(page).toHaveURL(/\/goals\/[^/]+$/)
  await expect(page.getByText(/正式计划已提交/).first()).toBeVisible()

  await page.getByRole('tab', { name: /阶段与任务/ }).click()
  const goalPhaseCard = page.locator('[data-testid="phase-node"]').first()
  await expect(goalPhaseCard.getByText('基础阶段', { exact: true })).toBeVisible()
  await goalPhaseCard.getByRole('button', { name: '开始阶段' }).click()
  await expect(goalPhaseCard.getByText('进行中').first()).toBeVisible()

  await page.locator('[data-testid="goal-hierarchy"]').getByRole('link', { name: taskTitle, exact: true }).click()
  await expect(page).toHaveURL(/\/tasks\/[^/]+$/)
  await expect(page.getByRole('heading', { level: 1 })).toHaveText(taskTitle)
  await page.getByRole('button', { name: '开始执行', exact: true }).click()
  await expect(page.locator('.lifecycle-current').getByText('进行中').first()).toBeVisible()

  await page.getByLabel(/计划日期/).fill(today)
  await page.getByLabel(/计划时间/).fill('09:30')
  await page.getByLabel('预计耗时（分钟）', { exact: true }).fill('45')
  await page.getByRole('button', { name: /创建新的日常安排/ }).click()
  await expect(page.getByText(/已创建一条新的 PENDING 执行记录/).first()).toBeVisible()
  await expect(page.locator('.execution-row').first().getByText('待确认').first()).toBeVisible()

  await page.locator('.execution-row').first().getByRole('button', { name: /填写结果/ }).click()
  const confirmDialog = page.getByRole('dialog', { name: new RegExp(`确认「${taskTitle}」的执行结果`) })
  await expect(confirmDialog).toBeVisible()
  await confirmDialog.getByText('100% · 达到本次执行标准', { exact: true }).click()
  await confirmDialog.locator('#confirm-actual-date').fill(today)
  await confirmDialog.getByLabel(/实际成果描述/).fill('完成全部 20 道练习，正确率达到 90%。')
  await confirmDialog.getByRole('button', { name: '确认执行结果', exact: true }).click()
  await expect(page.getByText(/执行结果已确认并作为事实保存/).first()).toBeVisible()
  await expect(page.locator('.lifecycle-current').getByText('进行中').first()).toBeVisible()
  await expect(page.locator('.execution-row').first().getByText('100%').first()).toBeVisible()

  await page.getByRole('button', { name: /确认整体完成/ }).click()
  await page.getByRole('dialog', { name: '确认任务整体完成标准已满足？' }).getByRole('button', { name: '确认任务完成' }).click()
  await expect(page.getByText(/任务已完成。阶段需要独立验收/).first()).toBeVisible()
  await expect(page.locator('.lifecycle-current').getByText('已完成').first()).toBeVisible()

  await page.locator('.task-header-links').getByRole('link', { name: title, exact: true }).click()
  await expect(page.getByRole('heading', { level: 1 })).toHaveText(title)
  await page.getByRole('tab', { name: /阶段与任务/ }).click()
  const readyPhaseCard = page.locator('[data-testid="phase-node"]').first()
  await expect(readyPhaseCard.getByText('待验收').first()).toBeVisible()
  await readyPhaseCard.getByRole('button', { name: /执行阶段验收/ }).click()

  const phaseAcceptDialog = page.getByRole('dialog', { name: /阶段验收 · 基础阶段/ })
  await expect(phaseAcceptDialog).toBeVisible()
  await phaseAcceptDialog.getByText('PASS · 通过', { exact: true }).click()
  await phaseAcceptDialog.getByLabel(/验收说明/).fill('基础阶段的练习成果符合验收标准。')
  await phaseAcceptDialog.getByLabel(/验收证据/).fill('阶段自测正确率达到 90%')
  await phaseAcceptDialog.getByRole('button', { name: '记录验收结论' }).click()
  await expect(page.getByText(/阶段验收已记录：通过/).first()).toBeVisible()

  await expect(page.locator('.goal-header').getByText('待验收').first()).toBeVisible()
  await page.getByRole('tab', { name: /目标验收/ }).click()
  await expect(page.getByText('目标当前处于').first()).toBeVisible()
  await page.getByRole('button', { name: '执行目标验收', exact: true }).first().click()

  const goalAcceptDialog = page.getByRole('dialog', { name: new RegExp(`目标验收 · ${title}`) })
  await expect(goalAcceptDialog).toBeVisible()
  await goalAcceptDialog.getByText('PASS · 通过', { exact: true }).click()
  await goalAcceptDialog.getByLabel(/验收说明/).fill('目标整体完成标准已经满足，自测结果达到要求。')
  await goalAcceptDialog.getByLabel(/验收证据/).fill('最终自测 90 分，错题已全部整理')
  await goalAcceptDialog.getByRole('button', { name: '记录验收结论' }).click()
  await expect(page.getByText(/目标验收已记录：通过/).first()).toBeVisible()
  await expect(page.locator('.goal-header').getByText('已完成').first()).toBeVisible()

  await page.getByRole('navigation', { name: '一级导航' }).getByRole('link', { name: '行动记录', exact: true }).click()
  await expect(page).toHaveURL(/\/records$/)
  const recordCard = page.locator('.record-card').filter({ hasText: taskTitle }).first()
  await expect(recordCard).toBeVisible()
  await expect(recordCard.getByText('已确认').first()).toBeVisible()
  await expect(recordCard.getByText('100%', { exact: true }).first()).toBeVisible()
  await recordCard.getByRole('link', { name: /查看记录与反馈/ }).click()
  await expect(page).toHaveURL(/\/records\/[^/]+$/)
  await expect(page.getByRole('heading', { level: 1 })).toHaveText(taskTitle)
  await page.getByRole('button', { name: /添加反馈/ }).first().click()

  const feedbackDialog = page.getByRole('dialog', { name: '添加执行反馈' })
  await feedbackDialog.getByLabel(/实际结果/).fill('按计划完成了全部练习，错误集中在应用题。')
  await feedbackDialog.getByLabel(/问题/).fill('应用题审题时间偏长。')
  await feedbackDialog.getByLabel(/原因分析/).fill('假设：对题型分类还不够熟悉。')
  await feedbackDialog.getByLabel(/下一步建议/).fill('下一次专门练习应用题并复盘审题步骤。')
  await feedbackDialog.getByRole('button', { name: '保存反馈', exact: true }).click()
  await expect(page.getByText(/反馈已独立保存/).first()).toBeVisible()
  await expect(page.getByText('按计划完成了全部练习，错误集中在应用题。').first()).toBeVisible()
})

test('目标详情层级：Goal → Phase → Task、空阶段、无阶段任务、孤儿任务、折叠与面包屑', async ({ page }) => {
  const stamp = Date.now()
  const goalTitle = `E2E 层级目标 ${stamp}`
  const phaseAName = `阶段 A ${stamp}`
  const phaseBName = `阶段 B ${stamp}`
  const taskAName = `阶段任务 ${stamp}`
  const taskUnphased = `无阶段任务 ${stamp}`

  await page.goto('/goals')
  await page.locator('.page-header').getByRole('button', { name: '新建目标' }).click()

  const createDialog = page.getByRole('dialog', { name: '创建一个新目标' })
  await createDialog.getByLabel(/目标名称/).fill(goalTitle)
  await createDialog.getByLabel(/背景描述/).fill('验证目标详情的层级结构、无阶段任务与孤儿任务分组。')
  await createDialog.getByLabel(/预期结果/).fill('清晰展示 Goal → Phase → Task')
  await createDialog.getByLabel(/目标验收标准/).fill('层级展示正确\n原有操作可用')
  await createDialog.getByRole('button', { name: /创建目标与 V1/ }).click()
  await expect(page).toHaveURL(/\/goals\/[^/]+$/)

  const breadcrumb = page.getByRole('navigation', { name: '面包屑导航' })
  await expect(breadcrumb).toContainText(goalTitle)
  await expect(breadcrumb.getByRole('link', { name: '目标', exact: true })).toHaveAttribute('href', '/goals')

  await page.getByRole('link', { name: /编辑 Working Plan/ }).click()
  await expect(page).toHaveURL(/\/goals\/[^/]+\/plan$/)

  await page.getByRole('button', { name: /添加阶段/ }).click()
  const phaseACard = page.locator('.phase-edit-card').nth(0)
  await phaseACard.getByLabel(/阶段名称/).fill(phaseAName)
  await phaseACard.getByLabel(/阶段描述/).fill('阶段 A 描述')
  await phaseACard.getByLabel(/预期成果/).fill('阶段 A 成果')
  await phaseACard.getByLabel(/验收标准/).fill('阶段 A 验收标准')

  await page.getByRole('button', { name: /添加阶段/ }).click()
  const phaseBCard = page.locator('.phase-edit-card').nth(1)
  await phaseBCard.getByLabel(/阶段名称/).fill(phaseBName)
  await phaseBCard.getByLabel(/阶段描述/).fill('阶段 B 描述')
  await phaseBCard.getByLabel(/预期成果/).fill('阶段 B 成果')
  await phaseBCard.getByLabel(/验收标准/).fill('阶段 B 验收标准')

  await page.getByRole('button', { name: /添加任务/ }).click()
  const taskACard = page.locator('.task-edit-card').nth(0)
  await taskACard.getByLabel(/任务名称/).fill(taskAName)
  await taskACard.getByLabel(/任务内容/).fill('归属阶段 A 的任务。')
  await taskACard.getByLabel(/整体完成标准/).fill('完成阶段 A 任务')
  await taskACard.getByLabel(/30% · 最小有效执行/).fill('完成 30%')
  await taskACard.getByLabel(/60% · 正常执行/).fill('完成 60%')
  await taskACard.getByLabel(/100% · 超额执行/).fill('完成 100%')
  const taskAPhaseSelect = taskACard.getByLabel(/所属阶段/)
  const phaseAOptionValue = await taskAPhaseSelect.locator('option', { hasText: phaseAName }).getAttribute('value')
  await taskAPhaseSelect.selectOption(phaseAOptionValue!)

  await page.getByRole('button', { name: /添加任务/ }).click()
  const taskUnphasedCard = page.locator('.task-edit-card').nth(1)
  await taskUnphasedCard.getByLabel(/任务名称/).fill(taskUnphased)
  await taskUnphasedCard.getByLabel(/任务内容/).fill('不归属任何阶段的任务。')
  await taskUnphasedCard.getByLabel(/整体完成标准/).fill('完成无阶段任务')
  await taskUnphasedCard.getByLabel(/30% · 最小有效执行/).fill('完成 30%')
  await taskUnphasedCard.getByLabel(/60% · 正常执行/).fill('完成 60%')
  await taskUnphasedCard.getByLabel(/100% · 超额执行/).fill('完成 100%')
  await taskUnphasedCard.getByLabel(/所属阶段/).selectOption({ label: '无阶段（直接属于 Goal）' })

  await page.getByRole('button', { name: /^保存草稿$/ }).click()
  await expect(page.getByText(/草稿已保存/).first()).toBeVisible()
  await page.getByRole('button', { name: /校验计划/ }).click()
  await expect(page.getByText('校验通过').first()).toBeVisible()
  await page.getByRole('button', { name: /审阅并正式提交/ }).click()

  const commitDialog = page.getByRole('dialog', { name: /正式提交新的计划版本/ })
  await expect(commitDialog).toBeVisible()
  await commitDialog.getByLabel(/变更理由/).fill('建立两个阶段、一个阶段任务和一个无阶段任务')
  await commitDialog.getByRole('button', { name: /正式提交 V2/ }).click()
  await expect(page).toHaveURL(/\/goals\/[^/]+$/)

  const structureTab = page.getByRole('tab', { name: /阶段与任务/ })
  await structureTab.click()
  await expect(structureTab).toContainText('2 阶段 · 2 任务')
  await expect(page.getByRole('tab', { name: /行动与反馈/ })).toContainText('最近')

  const phaseNodes = page.locator('[data-testid="phase-node"]')
  await expect(phaseNodes).toHaveCount(2)
  const phaseANode = phaseNodes.filter({ hasText: phaseAName })
  const phaseBNode = phaseNodes.filter({ hasText: phaseBName })
  await expect(phaseANode.locator('[data-testid="task-node"]')).toHaveCount(1)
  await expect(phaseANode.getByRole('link', { name: taskAName, exact: true })).toBeVisible()
  await expect(phaseANode.getByText('所属阶段：' + phaseAName)).toBeVisible()
  await expect(phaseBNode.getByText('该阶段还没有任务。').first()).toBeVisible()
  await expect(phaseBNode.getByRole('button', { name: '开始阶段' })).toBeVisible()

  const unphasedGroup = page.locator('[data-testid="unphased-group"]')
  await expect(unphasedGroup).toContainText('无阶段任务')
  await expect(unphasedGroup).toContainText('这些任务直接归属于目标，不属于任何阶段。')
  await expect(unphasedGroup.getByRole('link', { name: taskUnphased, exact: true })).toBeVisible()
  await expect(page.locator('[data-testid="orphan-group"]')).toHaveCount(0)

  await expect(page.getByText('按正式阶段顺序展示，不表示显式依赖关系。')).toBeVisible()
  await expect(page.getByText('同一阶段内的任务并行推进，不表示先后顺序。')).toBeVisible()

  const togglePhaseA = phaseANode.getByRole('button', { name: `折叠阶段：${phaseAName}` })
  await expect(togglePhaseA).toHaveAttribute('aria-expanded', 'true')
  const panelId = await togglePhaseA.getAttribute('aria-controls')
  expect(panelId).toBeTruthy()
  await togglePhaseA.click()
  await expect(phaseANode.getByRole('button', { name: `展开阶段：${phaseAName}` })).toHaveAttribute('aria-expanded', 'false')
  await expect(page.locator(`#${panelId}`)).toBeHidden()
  await expect(phaseANode.getByRole('button', { name: '开始阶段' })).toBeVisible()
  await phaseANode.getByRole('button', { name: `展开阶段：${phaseAName}` }).click()
  await expect(phaseANode.getByRole('link', { name: taskAName, exact: true })).toBeVisible()

  await page.getByRole('button', { name: '折叠全部', exact: true }).click()
  await expect(page.getByRole('button', { name: `展开阶段：${phaseAName}` })).toHaveAttribute('aria-expanded', 'false')
  await expect(page.getByRole('button', { name: `展开阶段：${phaseBName}` })).toHaveAttribute('aria-expanded', 'false')
  await page.getByRole('button', { name: '展开全部', exact: true }).click()
  await expect(page.getByRole('button', { name: `折叠阶段：${phaseAName}` })).toHaveAttribute('aria-expanded', 'true')
  await expect(page.getByRole('button', { name: `折叠阶段：${phaseBName}` })).toHaveAttribute('aria-expanded', 'true')

  const phaseLink = phaseANode.getByRole('link', { name: phaseAName, exact: true })
  expect(await phaseLink.getAttribute('href')).toMatch(/^\/goals\/[^/]+\/phases\/[^/]+$/)
  await phaseLink.click()
  await expect(page).toHaveURL(/\/goals\/[^/]+\/phases\/[^/]+$/)
  await expect(page.getByRole('heading', { level: 1 })).toContainText(phaseAName)

  await page.goBack()
  await page.getByRole('tab', { name: /阶段与任务/ }).click()
  const taskLink = page.getByRole('link', { name: taskAName, exact: true })
  expect(await taskLink.getAttribute('href')).toMatch(/^\/tasks\/[^/]+$/)
  await taskLink.click()
  await expect(page).toHaveURL(/\/tasks\/[^/]+$/)
  await expect(page.getByRole('heading', { level: 1 })).toHaveText(taskAName)

  await page.goBack()
  await page.getByRole('tab', { name: /阶段与任务/ }).click()
  await page.locator('[data-testid="phase-node"]').filter({ hasText: phaseAName }).getByRole('link', { name: phaseAName, exact: true }).click()
  await expect(page).toHaveURL(/\/goals\/[^/]+\/phases\/[^/]+$/)
  await page.getByRole('button', { name: '软删除阶段' }).click()
  await page.getByRole('dialog', { name: '软删除这个阶段？' }).getByRole('button', { name: '软删除阶段' }).click()
  await expect(page).toHaveURL(/\/goals\/[^/]+$/)

  await page.getByRole('tab', { name: /阶段与任务/ }).click()
  await expect(page.locator('[data-testid="phase-node"]')).toHaveCount(1)
  await expect(page.locator('[data-testid="phase-node"]')).toContainText(phaseBName)
  const orphanGroup = page.locator('[data-testid="orphan-group"]')
  await expect(orphanGroup).toContainText('未归入当前阶段的任务')
  await expect(orphanGroup).toContainText('这些任务引用的所属阶段已不在当前有效阶段列表中，可能已被移出、取消或软删除。')
  await expect(orphanGroup.getByRole('link', { name: taskAName, exact: true })).toBeVisible()
  await expect(orphanGroup).toContainText(`原所属阶段：${phaseAName}`)
  await expect(page.locator('[data-testid="unphased-group"]').getByRole('link', { name: taskUnphased, exact: true })).toBeVisible()

  const goalHeader = page.locator('.goal-header')
  await expect(goalHeader.getByRole('link', { name: /编辑 Working Plan/ })).toBeVisible()
  await expect(goalHeader.getByRole('link', { name: /审查整个 WorkPlan/ })).toBeVisible()
  await expect(goalHeader.getByRole('link', { name: /AI 辅助/ })).toBeVisible()
  await expect(goalHeader.getByRole('link', { name: /版本历史/ })).toBeVisible()
  await page.locator('.goal-more-actions summary').click()
  await expect(page.getByRole('button', { name: '暂停目标' })).toBeVisible()
  await expect(page.getByRole('button', { name: '终止目标' })).toBeVisible()
  await expect(page.getByRole('button', { name: /软删除目标/ })).toBeVisible()
  await page.locator('.goal-more-actions summary').click()

  for (const width of [375, 768, 1024, 1440]) {
    await page.setViewportSize({ width, height: 900 })
    await expect
      .poll(async () => page.evaluate(() => document.documentElement.scrollWidth <= window.innerWidth + 1))
      .toBe(true)
  }

  await page.setViewportSize({ width: 390, height: 844 })
  await expect
    .poll(async () => page.evaluate(() => document.documentElement.scrollWidth <= window.innerWidth + 1))
    .toBe(true)
  const mobileToggle = page.getByRole('button', { name: `折叠阶段：${phaseBName}` })
  const mobileToggleBox = await mobileToggle.boundingBox()
  expect(mobileToggleBox?.height ?? 0).toBeGreaterThanOrEqual(44)

  await breadcrumb.getByRole('link', { name: '目标', exact: true }).click()
  await expect(page).toHaveURL(/\/goals$/)
})

test('移动端信息架构：六项一级导航可用、页面不产生横向滚动', async ({ page }) => {
  await page.setViewportSize({ width: 390, height: 844 })
  await page.goto('/today')
  await expect(page.getByRole('heading', { level: 1 })).toBeVisible()
  const mobileNav = page.getByRole('navigation', { name: '移动端主导航' })
  await expect(mobileNav).toBeVisible()
  await expect(mobileNav.getByRole('link')).toHaveCount(6)
  await expect(mobileNav.locator('.mobile-nav-label')).toHaveText(['总览', '今日', '目标', '任务', '记录', '设置'])
  await mobileNav.getByRole('link', { name: '目标' }).click()
  await expect(page).toHaveURL(/\/goals$/)
  await expect(page.getByRole('heading', { level: 1 })).toHaveText('我的目标')
  const hasOverflow = await page.evaluate(() => document.documentElement.scrollWidth > window.innerWidth + 1)
  expect(hasOverflow).toBe(false)
  await mobileNav.getByRole('link', { name: '设置' }).click()
  await expect(page).toHaveURL(/\/settings$/)
  await expect(page.getByRole('heading', { level: 1 })).toContainText('只保存在这台设备')
  expect(await page.evaluate(() => document.documentElement.scrollWidth > window.innerWidth + 1)).toBe(false)
})

test('总览入口与旧路由兼容：根路径进入真实总览页，一级导航与设置入口保持可用', async ({ page }) => {
  await page.goto('/')
  await expect(page).toHaveURL(/\/overview$/)
  await expect(page.getByRole('heading', { level: 1 })).toHaveText('总览')
  await expect(page.getByText('了解当前进展，明确下一步行动。')).toBeVisible()
  await expect(page.getByRole('heading', { name: '下一步行动' })).toBeVisible()
  await expect(page.getByTestId('today-digest-section')).toBeVisible()

  const desktopNav = page.getByRole('navigation', { name: '一级导航' })
  await expect(desktopNav.getByRole('link')).toHaveCount(5)
  await expect(desktopNav.locator('.nav-label')).toHaveText(['总览', '今日', '目标', '任务', '行动记录'])
  const settingsNav = page.getByRole('navigation', { name: '设置导航' })
  await expect(settingsNav.getByRole('link', { name: '设置' })).toBeVisible()

  await page.goto('/today')
  await expect(page.getByRole('heading', { level: 1 })).toContainText('今天')
  await page.goto('/goals')
  await expect(page.getByRole('heading', { level: 1 })).toHaveText('我的目标')
  await page.goto('/tasks')
  await expect(page.getByRole('heading', { level: 1 })).toHaveText('下一步具体要做什么？')
  await page.goto('/records')
  await expect(page.getByRole('heading', { level: 1 })).toHaveText('已经发生的行动，是事实。')
  await page.goto('/settings')
  await expect(page.getByRole('heading', { level: 1 })).toContainText('只保存在这台设备')
})

test('侧边栏折叠：收起后保留图标与设置入口，刷新后保持状态', async ({ page }) => {
  await page.goto('/overview')
  const shell = page.locator('.app-shell')
  const sidebar = page.locator('.sidebar')
  const toggle = page.getByRole('button', { name: '收起侧边栏' })
  await expect(toggle).toHaveAttribute('aria-expanded', 'true')

  const expandedWidth = await sidebar.evaluate((el) => el.getBoundingClientRect().width)
  expect(expandedWidth).toBeGreaterThan(150)

  await toggle.click()
  await expect(page.getByRole('button', { name: '展开侧边栏' })).toHaveAttribute('aria-expanded', 'false')
  await expect(shell).toHaveClass(/sidebar-collapsed/)
  await expect(sidebar).toHaveClass(/collapsed/)
  await expect.poll(async () => sidebar.evaluate((el) => el.getBoundingClientRect().width)).toBeLessThan(100)
  const collapsedWidth = await sidebar.evaluate((el) => el.getBoundingClientRect().width)
  expect(collapsedWidth).toBeGreaterThanOrEqual(44)
  await expect(page.getByRole('navigation', { name: '一级导航' }).getByRole('link')).toHaveCount(5)
  await expect(page.getByRole('navigation', { name: '设置导航' }).getByRole('link', { name: '设置' })).toBeVisible()

  await page.reload()
  await expect(page.getByRole('button', { name: '展开侧边栏' })).toBeVisible()
  await expect.poll(async () => sidebar.evaluate((el) => el.getBoundingClientRect().width)).toBeLessThan(100)

  await page.getByRole('button', { name: '展开侧边栏' }).click()
  await expect(page.getByRole('button', { name: '收起侧边栏' })).toBeVisible()
  await expect.poll(async () => sidebar.evaluate((el) => el.getBoundingClientRect().width)).toBeGreaterThan(150)
})

const responsiveViewports = [
  { width: 320, height: 568 },
  { width: 360, height: 740 },
  { width: 390, height: 844 },
]

for (const viewport of responsiveViewports) {
  test(`移动端响应式 ${viewport.width}×${viewport.height}：六项导航不溢出、标签不截断、点击区域达标`, async ({ page }) => {
    await page.setViewportSize(viewport)
    await page.goto('/today')
    await expect(page.getByRole('heading', { level: 1 })).toBeVisible()

    const mobileNav = page.getByRole('navigation', { name: '移动端主导航' })
    await expect(mobileNav).toBeVisible()
    await expect(mobileNav.getByRole('link')).toHaveCount(6)

    const metrics = await page.evaluate(() => {
      const nav = document.querySelector('.mobile-nav') as HTMLElement
      const workspace = document.querySelector('.workspace') as HTMLElement
      const items = Array.from(nav.querySelectorAll('.mobile-nav-item')) as HTMLElement[]
      return {
        docScrollWidth: document.documentElement.scrollWidth,
        innerWidth: window.innerWidth,
        navScrollWidth: nav.scrollWidth,
        navClientWidth: nav.clientWidth,
        navHeight: nav.getBoundingClientRect().height,
        workspacePaddingBottom: Number.parseFloat(getComputedStyle(workspace).paddingBottom),
        items: items.map((item) => {
          const rect = item.getBoundingClientRect()
          const label = item.querySelector('.mobile-nav-label') as HTMLElement
          return {
            label: label.textContent?.trim() ?? '',
            width: rect.width,
            height: rect.height,
            left: rect.left,
            right: rect.right,
            labelTruncated: label.scrollWidth > label.clientWidth + 1,
          }
        }),
      }
    })

    expect(metrics.docScrollWidth).toBeLessThanOrEqual(metrics.innerWidth + 1)
    expect(metrics.navScrollWidth).toBeLessThanOrEqual(metrics.navClientWidth + 1)
    expect(metrics.workspacePaddingBottom).toBeGreaterThanOrEqual(metrics.navHeight)
    expect(metrics.items).toHaveLength(6)
    expect(metrics.items.map((item) => item.label)).toEqual(['总览', '今日', '目标', '任务', '记录', '设置'])
    for (const item of metrics.items) {
      expect(item.labelTruncated, `label ${item.label} should not be truncated`).toBe(false)
      expect(item.left).toBeGreaterThanOrEqual(-1)
      expect(item.right).toBeLessThanOrEqual(viewport.width + 1)
      expect(item.width).toBeGreaterThan(0)
      expect(item.height).toBeGreaterThanOrEqual(44)
    }

    await mobileNav.getByRole('link', { name: '目标' }).click()
    await expect(page).toHaveURL(/\/goals$/)
    expect(await page.evaluate(() => document.documentElement.scrollWidth <= window.innerWidth + 1)).toBe(true)
  })
}

test('设置页：业务时区校验、创建备份并校验备份文件', async ({ page }) => {
  await page.goto('/settings')
  await expect(page.getByRole('heading', { level: 1 })).toContainText('只保存在这台设备')
  const tzInput = page.getByLabel(/IANA 业务时区/)

  await tzInput.fill('Mars/Phobos')
  await page.getByRole('button', { name: '保存业务时区' }).click()
  await expect(page.locator('.timezone-card .error-text')).toContainText('有效的 IANA 时区')

  await tzInput.fill('Asia/Tokyo')
  await page.getByRole('button', { name: '保存业务时区' }).click()
  await expect(page.locator('.timezone-card .alert-success')).toContainText('只影响之后的日期解释与排程')
  await expect(page.locator('.timezone-card .help').first()).toContainText('当前生效：Asia/Tokyo')
  // Return the fixture to the test browser's business timezone.
  await tzInput.fill('Asia/Hong_Kong')
  await page.getByRole('button', { name: '保存业务时区' }).click()
  await expect(page.locator('.timezone-card .help').first()).toContainText('当前生效：Asia/Hong_Kong')

  await page.getByRole('button', { name: '创建新备份' }).click()
  await expect(page.getByText(/备份已创建并通过完整性校验/).first()).toBeVisible()
  const firstBackupRow = page.locator('.backups-table tbody tr').first()
  await expect(firstBackupRow).toBeVisible()
  await expect(firstBackupRow.getByText('有效 · 完整')).toBeVisible()
  await firstBackupRow.getByRole('button', { name: '校验' }).click()
  await expect(page.locator('.validation-result')).toContainText('最近校验通过')
  await expect(page.locator('.validation-result')).toContainText('SHA-256 匹配')
  await expect(page.locator('.validation-result')).toContainText('外键完整性 ok')
  await expect(firstBackupRow.getByRole('link', { name: '下载' })).toHaveAttribute('href', /\/api\/v1\/backups\/.+\/download/)
})
````

---

## 5. 材料清单与核对方式

- §1：当前分支、HEAD、`git status --short`、未跟踪文件展开、是否基于 `153719f` 的确认。
- §2：`git diff HEAD` 对两个已跟踪修改文件的完整 diff 与 stat。
- §3：`git diff --check` 的执行结果（退出码、stdout、stderr）。
- §4：8 个文件的完整当前内容及行数、SHA-256。

核对方式：在仓库根目录执行 `sha256sum <文件路径>`，与 §4 表格中的 SHA-256 对比即可确认内容一致。

本次仅生成此 Markdown 材料文件；未修改任何业务代码、测试或配置，未执行 commit、push、reset、checkout、stash。
