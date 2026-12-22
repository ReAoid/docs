# Phase 1 代码级验收材料（人工代码审查用）

- 项目：ActionOS（`apps/web` 前端重构 Phase 1：基础布局与导航重构）
- 生成日期：2026-12-22
- 采集方式：只读采集当前工作区，未修改任何代码，未执行格式化，未创建 Git Commit，未进入 Phase 2。
- 工作区状态：所有改动均未暂存、未提交；本材料文件位于 `docs/frontend/`（`docs/` 已被 `.gitignore` 忽略），不会改变 `git status` 输出。

## 1. `git status --short`

````text
 M apps/web/src/app/layouts/AppLayout.vue
 M apps/web/src/app/router.ts
 M apps/web/src/modules/goals/GoalsView.vue
 M apps/web/src/modules/records/RecordsView.vue
 M apps/web/src/modules/settings/SettingsView.vue
 M apps/web/src/modules/tasks/TasksView.vue
 M apps/web/src/modules/today/TodayView.vue
 M tests/e2e/app.spec.ts
?? apps/web/src/modules/overview/
?? apps/web/src/shared/components/ContextBreadcrumb.spec.ts
?? apps/web/src/shared/components/ContextBreadcrumb.vue
?? apps/web/src/shared/components/PageHeader.spec.ts
?? apps/web/src/shared/components/PageHeader.vue
?? apps/web/src/shared/components/RelatedObjectLinks.spec.ts
?? apps/web/src/shared/components/RelatedObjectLinks.vue
?? apps/web/src/shared/utils/routes.spec.ts
?? apps/web/src/shared/utils/routes.ts
````

说明：`?? apps/web/src/modules/overview/` 为未跟踪目录，其中仅包含新增文件 `OverviewView.vue`。

## 2. `git diff --stat`

````text
 apps/web/src/app/layouts/AppLayout.vue         | 216 +++++++++++++++++++++----
 apps/web/src/app/router.ts                     |   3 +-
 apps/web/src/modules/goals/GoalsView.vue       |  23 +--
 apps/web/src/modules/records/RecordsView.vue   |  18 ++-
 apps/web/src/modules/settings/SettingsView.vue |  18 ++-
 apps/web/src/modules/tasks/TasksView.vue       |  19 ++-
 apps/web/src/modules/today/TodayView.vue       |  49 +++---
 tests/e2e/app.spec.ts                          | 127 ++++++++++++++-
 8 files changed, 375 insertions(+), 98 deletions(-)
````

## 3. 已修改文件的完整 Git diff

以下为 8 个已跟踪修改文件的完整 diff（`git diff --no-color -- <path>`，标准 3 行上下文）。

### `apps/web/src/app/layouts/AppLayout.vue`

````diff
diff --git a/apps/web/src/app/layouts/AppLayout.vue b/apps/web/src/app/layouts/AppLayout.vue
index f049b75..7cf6ed5 100644
--- a/apps/web/src/app/layouts/AppLayout.vue
+++ b/apps/web/src/app/layouts/AppLayout.vue
@@ -1,11 +1,14 @@
 <script setup lang="ts">
-import { computed, onBeforeUnmount, onMounted } from 'vue'
+import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
 import { RouterLink, RouterView, useRoute } from 'vue-router'
 import {
   CalendarCheck2,
   CircleUserRound,
   History,
+  LayoutDashboard,
   ListChecks,
+  PanelLeftClose,
+  PanelLeftOpen,
   Plus,
   RefreshCw,
   Settings2,
@@ -14,16 +17,39 @@ import {
 } from 'lucide-vue-next'
 import { useAppStore } from '../../stores/app'
 import { weekdayLabel } from '../../shared/utils/date'
+import { routes } from '../../shared/utils/routes'
 
 const app = useAppStore()
 const route = useRoute()
-const navItems = [
-  { to: '/today', label: '今日', icon: CalendarCheck2 },
-  { to: '/goals', label: '目标', icon: Target },
-  { to: '/tasks', label: '任务', icon: ListChecks },
-  { to: '/records', label: '行动记录', icon: History },
-  { to: '/settings', label: '设置', icon: Settings2 },
+const mainNavItems = [
+  { to: routes.overview(), label: '总览', mobileLabel: '总览', icon: LayoutDashboard },
+  { to: routes.today(), label: '今日', mobileLabel: '今日', icon: CalendarCheck2 },
+  { to: routes.goals(), label: '目标', mobileLabel: '目标', icon: Target },
+  { to: routes.tasks(), label: '任务', mobileLabel: '任务', icon: ListChecks },
+  { to: routes.records(), label: '行动记录', mobileLabel: '记录', icon: History },
 ]
+const settingsItem = { to: routes.settings(), label: '设置', mobileLabel: '设置', icon: Settings2 }
+const mobileNavItems = [...mainNavItems, settingsItem]
+
+const SIDEBAR_STORAGE_KEY = 'actionos.sidebar.collapsed'
+function readCollapsed(): boolean {
+  try {
+    return window.localStorage.getItem(SIDEBAR_STORAGE_KEY) === '1'
+  } catch {
+    return false
+  }
+}
+const sidebarCollapsed = ref(readCollapsed())
+
+function toggleSidebar() {
+  sidebarCollapsed.value = !sidebarCollapsed.value
+  try {
+    window.localStorage.setItem(SIDEBAR_STORAGE_KEY, sidebarCollapsed.value ? '1' : '0')
+  } catch {
+    // Local storage may be unavailable; the in-memory state still works.
+  }
+}
+
 let healthTimer: number | undefined
 
 const todayDisplay = computed(() => {
@@ -57,42 +83,57 @@ onBeforeUnmount(() => {
 </script>
 
 <template>
-  <div class="app-shell">
+  <div class="app-shell" :class="{ 'sidebar-collapsed': sidebarCollapsed }">
     <a class="skip-link" href="#main-content">跳到主要内容</a>
-    <aside class="sidebar" aria-label="主导航">
-      <RouterLink to="/today" class="brand" aria-label="Action OS 首页">
-        <span class="brand-mark" aria-hidden="true"><CalendarCheck2 :size="22" /></span>
-        <span>
-          <span class="brand-name">Action<span>OS</span></span>
-          <span class="brand-tag">目标 · 行动 · 事实</span>
-        </span>
-      </RouterLink>
+    <aside class="sidebar" :class="{ collapsed: sidebarCollapsed }" aria-label="主导航">
+      <div class="sidebar-head">
+        <RouterLink :to="routes.overview()" class="brand" aria-label="Action OS 总览">
+          <span class="brand-mark" aria-hidden="true"><CalendarCheck2 :size="22" /></span>
+          <span class="brand-copy">
+            <span class="brand-name">Action<span>OS</span></span>
+            <span class="brand-tag">目标 · 行动 · 事实</span>
+          </span>
+        </RouterLink>
+        <button
+          type="button"
+          class="sidebar-toggle"
+          :aria-label="sidebarCollapsed ? '展开侧边栏' : '收起侧边栏'"
+          :aria-expanded="!sidebarCollapsed"
+          :title="sidebarCollapsed ? '展开侧边栏' : '收起侧边栏'"
+          @click="toggleSidebar"
+        >
+          <PanelLeftOpen v-if="sidebarCollapsed" :size="18" aria-hidden="true" />
+          <PanelLeftClose v-else :size="18" aria-hidden="true" />
+        </button>
+      </div>
 
       <nav class="nav" aria-label="一级导航">
         <RouterLink
-          v-for="item in navItems"
+          v-for="item in mainNavItems"
           :key="item.to"
           :to="item.to"
           class="nav-item"
           :class="{ active: isActive(item.to) }"
+          :aria-label="item.label"
           :aria-current="isActive(item.to) ? 'page' : undefined"
+          :title="sidebarCollapsed ? item.label : undefined"
         >
           <component :is="item.icon" :size="20" aria-hidden="true" />
-          <span>{{ item.label }}</span>
+          <span class="nav-label">{{ item.label }}</span>
         </RouterLink>
       </nav>
 
       <div class="sidebar-spacer" />
 
-      <div class="sidebar-prompt">
+      <div v-if="!sidebarCollapsed" class="sidebar-prompt">
         <span class="dark-label"><Target :size="12" aria-hidden="true" />从方向开始</span>
         <p>把想达成的结果写下来，Action OS 会和你一起拆成今天能做的事。</p>
-        <RouterLink to="/goals?new=1" class="btn btn-accent btn-sm sidebar-cta">
+        <RouterLink :to="{ path: routes.goals(), query: { new: '1' } }" class="btn btn-accent btn-sm sidebar-cta">
           <Plus :size="16" aria-hidden="true" />创建目标
         </RouterLink>
       </div>
 
-      <div class="sidebar-status">
+      <div v-if="!sidebarCollapsed" class="sidebar-status">
         <div class="status-heading">
           <ShieldCheck :size="17" aria-hidden="true" />
           <span>本地优先</span>
@@ -104,17 +145,31 @@ onBeforeUnmount(() => {
         <div class="tz-line">业务时区 · {{ app.timeZone }}</div>
       </div>
 
-      <div class="sidebar-user">
+      <div v-if="!sidebarCollapsed" class="sidebar-user">
         <span class="avatar" aria-hidden="true"><CircleUserRound :size="19" /></span>
         <div>
           <div class="user-name">我的行动空间</div>
           <div class="user-meta">数据只保存在这台设备</div>
         </div>
       </div>
+
+      <nav class="nav sidebar-settings" aria-label="设置导航">
+        <RouterLink
+          :to="settingsItem.to"
+          class="nav-item"
+          :class="{ active: isActive(settingsItem.to) }"
+          :aria-label="settingsItem.label"
+          :aria-current="isActive(settingsItem.to) ? 'page' : undefined"
+          :title="sidebarCollapsed ? settingsItem.label : undefined"
+        >
+          <component :is="settingsItem.icon" :size="20" aria-hidden="true" />
+          <span class="nav-label">{{ settingsItem.label }}</span>
+        </RouterLink>
+      </nav>
     </aside>
 
     <div class="mobile-top">
-      <RouterLink to="/today" class="brand brand-mobile" aria-label="Action OS 首页">
+      <RouterLink :to="routes.overview()" class="brand brand-mobile" aria-label="Action OS 总览">
         <span class="brand-mark" aria-hidden="true"><CalendarCheck2 :size="19" /></span>
         <span class="brand-name">Action<span>OS</span></span>
       </RouterLink>
@@ -140,15 +195,16 @@ onBeforeUnmount(() => {
 
     <nav class="mobile-nav" aria-label="移动端主导航">
       <RouterLink
-        v-for="item in navItems"
+        v-for="item in mobileNavItems"
         :key="item.to"
         :to="item.to"
         class="mobile-nav-item"
         :class="{ active: isActive(item.to) }"
+        :aria-label="item.label"
         :aria-current="isActive(item.to) ? 'page' : undefined"
       >
         <component :is="item.icon" :size="21" aria-hidden="true" />
-        <span>{{ item.label === '行动记录' ? '记录' : item.label }}</span>
+        <span class="mobile-nav-label">{{ item.mobileLabel }}</span>
       </RouterLink>
     </nav>
   </div>
@@ -156,27 +212,42 @@ onBeforeUnmount(() => {
 
 <style scoped>
 .app-shell {
+  --current-sidebar-width: var(--sidebar-width);
   min-height: 100vh;
 }
 
+.app-shell.sidebar-collapsed {
+  --current-sidebar-width: 76px;
+}
+
 .sidebar {
   position: fixed;
   inset: 0 auto 0 0;
   z-index: 50;
   display: flex;
   flex-direction: column;
-  width: var(--sidebar-width);
+  width: var(--current-sidebar-width);
   padding: 1.6rem 1rem 1.15rem;
   color: #e7f5f1;
   background: var(--color-primary-dark);
   overflow-y: auto;
+  transition: width var(--transition), padding var(--transition);
+}
+
+.sidebar-head {
+  display: flex;
+  align-items: flex-start;
+  justify-content: space-between;
+  gap: 0.35rem;
+  margin-bottom: 1.2rem;
 }
 
 .brand {
   display: flex;
   align-items: center;
   gap: 0.75rem;
-  padding: 0.2rem 0.55rem 1.6rem;
+  min-width: 0;
+  padding: 0.2rem 0.55rem;
   color: #fff;
   text-decoration: none;
 }
@@ -185,6 +256,10 @@ onBeforeUnmount(() => {
   text-decoration: none;
 }
 
+.brand-copy {
+  min-width: 0;
+}
+
 .brand-mark {
   display: grid;
   place-items: center;
@@ -217,6 +292,25 @@ onBeforeUnmount(() => {
   letter-spacing: 0.08em;
 }
 
+.sidebar-toggle {
+  display: inline-grid;
+  place-items: center;
+  width: 34px;
+  height: 34px;
+  flex: 0 0 auto;
+  margin-top: 0.25rem;
+  border: 1px solid rgba(255, 255, 255, 0.14);
+  border-radius: 9px;
+  background: transparent;
+  color: #c3dfd8;
+  transition: background var(--transition), color var(--transition);
+}
+
+.sidebar-toggle:hover {
+  background: rgba(255, 255, 255, 0.08);
+  color: #fff;
+}
+
 .nav {
   display: flex;
   flex-direction: column;
@@ -261,9 +355,22 @@ onBeforeUnmount(() => {
   background: var(--color-accent);
 }
 
+.nav-label {
+  min-width: 0;
+  overflow: hidden;
+  text-overflow: ellipsis;
+  white-space: nowrap;
+}
+
+.sidebar-settings {
+  margin-top: 0.75rem;
+  padding-top: 0.75rem;
+  border-top: 1px solid rgba(255, 255, 255, 0.1);
+}
+
 .sidebar-spacer {
   flex: 1 1 2rem;
-  min-height: 2rem;
+  min-height: 1rem;
 }
 
 .sidebar-prompt {
@@ -356,11 +463,43 @@ onBeforeUnmount(() => {
   color: #9ec9c0;
 }
 
+/* Collapsed sidebar: icons only, settings remains at the bottom. */
+.sidebar.collapsed {
+  padding-left: 0.65rem;
+  padding-right: 0.65rem;
+}
+
+.sidebar.collapsed .sidebar-head {
+  flex-direction: column;
+  align-items: center;
+  gap: 0.6rem;
+}
+
+.sidebar.collapsed .brand {
+  padding: 0;
+}
+
+.sidebar.collapsed .brand-copy,
+.sidebar.collapsed .nav-label {
+  display: none;
+}
+
+.sidebar.collapsed .nav-item {
+  justify-content: center;
+  padding: 0.65rem 0;
+}
+
+.sidebar.collapsed .sidebar-settings {
+  margin-top: 0;
+  padding-top: 0.6rem;
+}
+
 .workspace {
   min-height: 100vh;
-  margin-left: var(--sidebar-width);
+  margin-left: var(--current-sidebar-width);
   display: flex;
   flex-direction: column;
+  transition: margin-left var(--transition);
 }
 
 .workspace-main {
@@ -396,6 +535,11 @@ onBeforeUnmount(() => {
     display: none;
   }
 
+  .app-shell,
+  .app-shell.sidebar-collapsed {
+    --current-sidebar-width: 0px;
+  }
+
   .workspace {
     margin-left: 0;
     padding-top: 58px;
@@ -442,8 +586,8 @@ onBeforeUnmount(() => {
     inset: auto 0 0;
     z-index: 60;
     display: grid;
-    grid-template-columns: repeat(5, minmax(0, 1fr));
-    padding: 0.35rem 0.35rem max(0.3rem, env(safe-area-inset-bottom));
+    grid-template-columns: repeat(6, minmax(0, 1fr));
+    padding: 0.35rem 0.3rem max(0.3rem, env(safe-area-inset-bottom));
     background: var(--color-surface);
     border-top: 1px solid var(--color-border);
   }
@@ -454,8 +598,9 @@ onBeforeUnmount(() => {
     align-items: center;
     justify-content: center;
     gap: 0.2rem;
+    min-width: 0;
     min-height: 54px;
-    padding: 0.25rem;
+    padding: 0.25rem 0.1rem;
     color: var(--color-muted-foreground);
     font-size: 0.69rem;
     font-weight: 600;
@@ -463,6 +608,13 @@ onBeforeUnmount(() => {
     border-radius: 10px;
   }
 
+  .mobile-nav-label {
+    max-width: 100%;
+    overflow: hidden;
+    text-overflow: ellipsis;
+    white-space: nowrap;
+  }
+
   .mobile-nav-item.active {
     color: var(--color-primary-strong);
     background: var(--color-primary-soft);
````

### `apps/web/src/app/router.ts`

````diff
diff --git a/apps/web/src/app/router.ts b/apps/web/src/app/router.ts
index b23353f..11e6985 100644
--- a/apps/web/src/app/router.ts
+++ b/apps/web/src/app/router.ts
@@ -9,7 +9,8 @@ export const router = createRouter({
       path: '/',
       component: AppLayout,
       children: [
-        { path: '', redirect: '/today' },
+        { path: '', redirect: '/overview' },
+        { path: 'overview', name: 'overview', component: () => import('../modules/overview/OverviewView.vue'), meta: { title: '总览' } },
         { path: 'today', name: 'today', component: () => import('../modules/today/TodayView.vue'), meta: { title: '今日' } },
         { path: 'goals', name: 'goals', component: () => import('../modules/goals/GoalsView.vue'), meta: { title: '目标' } },
         { path: 'goals/:goalId', name: 'goal-detail', component: () => import('../modules/goals/GoalDetailView.vue'), meta: { title: '目标详情' } },
````

### `apps/web/src/modules/goals/GoalsView.vue`

````diff
diff --git a/apps/web/src/modules/goals/GoalsView.vue b/apps/web/src/modules/goals/GoalsView.vue
index 658df71..50b6eb0 100644
--- a/apps/web/src/modules/goals/GoalsView.vue
+++ b/apps/web/src/modules/goals/GoalsView.vue
@@ -9,6 +9,7 @@ import ConfirmDialog from '../../shared/components/ConfirmDialog.vue'
 import EmptyState from '../../shared/components/EmptyState.vue'
 import ErrorBlock from '../../shared/components/ErrorBlock.vue'
 import LoadingBlock from '../../shared/components/LoadingBlock.vue'
+import PageHeader from '../../shared/components/PageHeader.vue'
 import GoalCard from './components/GoalCard.vue'
 import GoalCreateDrawer from './components/GoalCreateDrawer.vue'
 import { goalStatusLabel, priorityLabel } from '../../shared/utils/format'
@@ -152,16 +153,18 @@ watch(
 
 <template>
   <div class="page goals-page">
-    <header class="page-header goals-header">
-      <div class="page-heading">
-        <p class="eyebrow">GOALS / 目标管理</p>
-        <h1 class="page-title">我的目标</h1>
-        <p class="page-subtitle">管理你想实现的结果，查看目标状态与推进情况。</p>
-      </div>
-      <button type="button" class="btn btn-accent btn-lg" @click="openCreate">
-        <Plus :size="18" aria-hidden="true" />新建目标
-      </button>
-    </header>
+    <PageHeader
+      class="goals-header"
+      eyebrow="GOALS / 目标管理"
+      title="我的目标"
+      description="管理你想实现的结果，查看目标状态与推进情况。"
+    >
+      <template #actions>
+        <button type="button" class="btn btn-accent btn-lg" @click="openCreate">
+          <Plus :size="18" aria-hidden="true" />新建目标
+        </button>
+      </template>
+    </PageHeader>
 
     <section class="goal-tools" aria-label="目标查找与筛选">
       <div class="tools-heading">
````

### `apps/web/src/modules/records/RecordsView.vue`

````diff
diff --git a/apps/web/src/modules/records/RecordsView.vue b/apps/web/src/modules/records/RecordsView.vue
index 8cabb66..6d14785 100644
--- a/apps/web/src/modules/records/RecordsView.vue
+++ b/apps/web/src/modules/records/RecordsView.vue
@@ -21,6 +21,7 @@ import ConfirmDialog from '../../shared/components/ConfirmDialog.vue'
 import EmptyState from '../../shared/components/EmptyState.vue'
 import ErrorBlock from '../../shared/components/ErrorBlock.vue'
 import LoadingBlock from '../../shared/components/LoadingBlock.vue'
+import PageHeader from '../../shared/components/PageHeader.vue'
 import { useAppStore } from '../../stores/app'
 import {
   formatDate,
@@ -359,14 +360,15 @@ onMounted(() => {
 
 <template>
   <div class="page records-page">
-    <header class="page-header">
-      <div class="page-heading">
-        <p class="eyebrow">Action Records / 行动记录</p>
-        <h1 class="page-title">已经发生的行动，是事实。</h1>
-        <p class="page-subtitle">这里保存每次安排的执行结果与独立反馈。记录日期统一按 actualDate ?? plannedDate 展示；PENDING 不随时间变成未执行，已确认事实不能普通覆盖。</p>
-      </div>
-      <button type="button" class="btn btn-accent" @click="manualOpen = true"><Plus :size="18" aria-hidden="true" />手动补录历史执行</button>
-    </header>
+    <PageHeader
+      eyebrow="Action Records / 行动记录"
+      title="已经发生的行动，是事实。"
+      description="这里保存每次安排的执行结果与独立反馈。记录日期统一按 actualDate ?? plannedDate 展示；PENDING 不随时间变成未执行，已确认事实不能普通覆盖。"
+    >
+      <template #actions>
+        <button type="button" class="btn btn-accent" @click="manualOpen = true"><Plus :size="18" aria-hidden="true" />手动补录历史执行</button>
+      </template>
+    </PageHeader>
 
     <div v-if="batchFromRoute" class="notice-bar" role="status">
       <span><strong>同任务跨日期批量确认：</strong>只选择「{{ tasks.find((task) => task.id === filters.taskId)?.title ?? '当前任务' }}」的 PENDING 记录，每条可独立设置结果。</span>
````

### `apps/web/src/modules/settings/SettingsView.vue`

````diff
diff --git a/apps/web/src/modules/settings/SettingsView.vue b/apps/web/src/modules/settings/SettingsView.vue
index a2bc7fd..6b8925c 100644
--- a/apps/web/src/modules/settings/SettingsView.vue
+++ b/apps/web/src/modules/settings/SettingsView.vue
@@ -20,6 +20,7 @@ import ConfirmDialog from '../../shared/components/ConfirmDialog.vue'
 import EmptyState from '../../shared/components/EmptyState.vue'
 import ErrorBlock from '../../shared/components/ErrorBlock.vue'
 import LoadingBlock from '../../shared/components/LoadingBlock.vue'
+import PageHeader from '../../shared/components/PageHeader.vue'
 import { useAppStore } from '../../stores/app'
 import { formatBytes, formatDateTime } from '../../shared/utils/format'
 
@@ -278,14 +279,15 @@ onMounted(() => void load())
 
 <template>
   <div class="page settings-page">
-    <header class="page-header">
-      <div class="page-heading">
-        <p class="eyebrow">Settings / 本地设置</p>
-        <h1 class="page-title">你的数据，只保存在这台设备。</h1>
-        <p class="page-subtitle">Action OS 采用本地优先架构：业务数据保存在本机 SQLite 中，核心功能不依赖账号、云端同步或 AI 服务。业务时区、备份与恢复都在这里管理。</p>
-      </div>
-      <span class="local-pill"><ShieldCheck :size="17" aria-hidden="true" />仅本机回环访问</span>
-    </header>
+    <PageHeader
+      eyebrow="Settings / 本地设置"
+      title="你的数据，只保存在这台设备。"
+      description="Action OS 采用本地优先架构：业务数据保存在本机 SQLite 中，核心功能不依赖账号、云端同步或 AI 服务。业务时区、备份与恢复都在这里管理。"
+    >
+      <template #actions>
+        <span class="local-pill"><ShieldCheck :size="17" aria-hidden="true" />仅本机回环访问</span>
+      </template>
+    </PageHeader>
 
     <ErrorBlock v-if="error" :message="error" @retry="load" />
     <section v-if="loading && !settings" class="card card-pad"><LoadingBlock :rows="5" label="正在读取本地设置" /></section>
````

### `apps/web/src/modules/tasks/TasksView.vue`

````diff
diff --git a/apps/web/src/modules/tasks/TasksView.vue b/apps/web/src/modules/tasks/TasksView.vue
index f99f308..72916da 100644
--- a/apps/web/src/modules/tasks/TasksView.vue
+++ b/apps/web/src/modules/tasks/TasksView.vue
@@ -15,8 +15,10 @@ import type { GoalListItem, TaskListItem } from '../../shared/api/types'
 import EmptyState from '../../shared/components/EmptyState.vue'
 import ErrorBlock from '../../shared/components/ErrorBlock.vue'
 import LoadingBlock from '../../shared/components/LoadingBlock.vue'
+import PageHeader from '../../shared/components/PageHeader.vue'
 import StatusBadge from '../../shared/components/StatusBadge.vue'
 import { useAppStore } from '../../stores/app'
+import { routes } from '../../shared/utils/routes'
 import {
   formatShortDate,
   priorityLabel,
@@ -128,14 +130,15 @@ onMounted(() => {
 
 <template>
   <div class="page tasks-page">
-    <header class="page-header">
-      <div class="page-heading">
-        <p class="eyebrow">Tasks / 任务</p>
-        <h1 class="page-title">下一步具体要做什么？</h1>
-        <p class="page-subtitle">任务负责执行。这里查询任务定义与当前计划安排；要修改名称、完成标准或所属关系，请进入所属目标的 Working Plan 正式提交。</p>
-      </div>
-      <RouterLink to="/goals" class="btn btn-secondary"><Target :size="17" aria-hidden="true" />前往目标与 Working Plan</RouterLink>
-    </header>
+    <PageHeader
+      eyebrow="Tasks / 任务"
+      title="下一步具体要做什么？"
+      description="任务负责执行。这里查询任务定义与当前计划安排；要修改名称、完成标准或所属关系，请进入所属目标的 Working Plan 正式提交。"
+    >
+      <template #actions>
+        <RouterLink :to="routes.goals()" class="btn btn-secondary"><Target :size="17" aria-hidden="true" />前往目标与 Working Plan</RouterLink>
+      </template>
+    </PageHeader>
 
     <form class="filter-bar" role="search" aria-label="筛选任务" @submit.prevent="search">
       <div class="field" style="flex: 1.5 1 14rem">
````

### `apps/web/src/modules/today/TodayView.vue`

````diff
diff --git a/apps/web/src/modules/today/TodayView.vue b/apps/web/src/modules/today/TodayView.vue
index 33fa7a9..7a87b3a 100644
--- a/apps/web/src/modules/today/TodayView.vue
+++ b/apps/web/src/modules/today/TodayView.vue
@@ -19,6 +19,7 @@ import type { ExecutionRecordItem, ScheduleResponse } from '../../shared/api/typ
 import EmptyState from '../../shared/components/EmptyState.vue'
 import ErrorBlock from '../../shared/components/ErrorBlock.vue'
 import LoadingBlock from '../../shared/components/LoadingBlock.vue'
+import PageHeader from '../../shared/components/PageHeader.vue'
 import StatusBadge from '../../shared/components/StatusBadge.vue'
 import { useAppStore } from '../../stores/app'
 import { addDays, relativeDateLabel, weekdayLabel } from '../../shared/utils/date'
@@ -112,31 +113,29 @@ onMounted(() => void load())
 
 <template>
   <div class="page today-page">
-    <header class="page-header">
-      <div class="page-heading">
-        <p class="eyebrow">Today / 今日行动</p>
-        <h1 class="page-title">{{ title }}</h1>
-        <p class="page-subtitle">
-          {{ formatDate(date) }} · {{ weekdayLabel(date) }}
-          <span v-if="relative" class="relative-tag">{{ relative }}</span>
-          <span> · 业务时区 {{ app.timeZone }}</span>
-        </p>
-      </div>
-      <div class="date-nav" role="group" aria-label="切换查看日期">
-        <button type="button" class="icon-button" aria-label="前一天" @click="shiftDate(-1)">
-          <ArrowLeft :size="18" aria-hidden="true" />
-        </button>
-        <label class="date-input-wrap">
-          <span class="sr-only">选择业务日期</span>
-          <CalendarDays :size="17" aria-hidden="true" />
-          <input v-model="date" class="date-input" type="date" aria-label="选择要查看的日期" />
-        </label>
-        <button type="button" class="icon-button" aria-label="后一天" @click="shiftDate(1)">
-          <ArrowRight :size="18" aria-hidden="true" />
-        </button>
-        <button type="button" class="btn btn-secondary btn-sm" :disabled="date === app.today" @click="goToday">回到今天</button>
-      </div>
-    </header>
+    <PageHeader eyebrow="Today / 今日行动" :title="title">
+      <p class="page-subtitle">
+        {{ formatDate(date) }} · {{ weekdayLabel(date) }}
+        <span v-if="relative" class="relative-tag">{{ relative }}</span>
+        <span> · 业务时区 {{ app.timeZone }}</span>
+      </p>
+      <template #actions>
+        <div class="date-nav" role="group" aria-label="切换查看日期">
+          <button type="button" class="icon-button" aria-label="前一天" @click="shiftDate(-1)">
+            <ArrowLeft :size="18" aria-hidden="true" />
+          </button>
+          <label class="date-input-wrap">
+            <span class="sr-only">选择业务日期</span>
+            <CalendarDays :size="17" aria-hidden="true" />
+            <input v-model="date" class="date-input" type="date" aria-label="选择要查看的日期" />
+          </label>
+          <button type="button" class="icon-button" aria-label="后一天" @click="shiftDate(1)">
+            <ArrowRight :size="18" aria-hidden="true" />
+          </button>
+          <button type="button" class="btn btn-secondary btn-sm" :disabled="date === app.today" @click="goToday">回到今天</button>
+        </div>
+      </template>
+    </PageHeader>
 
     <ErrorBlock v-if="error" :message="error" @retry="load" />
 
````

### `tests/e2e/app.spec.ts`

````diff
diff --git a/tests/e2e/app.spec.ts b/tests/e2e/app.spec.ts
index a95406f..3fc493e 100644
--- a/tests/e2e/app.spec.ts
+++ b/tests/e2e/app.spec.ts
@@ -15,13 +15,13 @@ test('完整行动闭环：创建目标 → 正式计划 → 安排 → 确认 
 
   await page.getByRole('navigation', { name: '一级导航' }).getByRole('link', { name: '目标', exact: true }).click()
   await expect(page).toHaveURL(/\/goals$/)
-  await page.locator('.page-header').getByRole('button', { name: '创建目标' }).click()
+  await page.locator('.page-header').getByRole('button', { name: '新建目标' }).click()
 
   const createDialog = page.getByRole('dialog', { name: '创建一个新目标' })
   await createDialog.getByLabel(/目标名称/).fill(title)
-  await createDialog.getByLabel(/^描述/).fill('通过浏览器端到端流程验证目标到验收的完整闭环。')
+  await createDialog.getByLabel(/背景描述/).fill('通过浏览器端到端流程验证目标到验收的完整闭环。')
   await createDialog.getByLabel(/预期结果/).fill('完成全部练习并通过最终自测')
-  await createDialog.getByLabel(/整体完成标准/).fill('完成全部章节练习\n最终自测正确率达到 80%')
+  await createDialog.getByLabel(/目标验收标准/).fill('完成全部章节练习\n最终自测正确率达到 80%')
   await createDialog.getByRole('button', { name: /创建目标与 V1/ }).click()
 
   await expect(page).toHaveURL(/\/goals\/[^/]+$/)
@@ -150,16 +150,17 @@ test('完整行动闭环：创建目标 → 正式计划 → 安排 → 确认 
   await expect(page.getByText('按计划完成了全部练习，错误集中在应用题。').first()).toBeVisible()
 })
 
-test('移动端信息架构：五项一级导航可用、页面不产生横向滚动', async ({ page }) => {
+test('移动端信息架构：六项一级导航可用、页面不产生横向滚动', async ({ page }) => {
   await page.setViewportSize({ width: 390, height: 844 })
   await page.goto('/today')
   await expect(page.getByRole('heading', { level: 1 })).toBeVisible()
   const mobileNav = page.getByRole('navigation', { name: '移动端主导航' })
   await expect(mobileNav).toBeVisible()
-  await expect(mobileNav.getByRole('link')).toHaveCount(5)
+  await expect(mobileNav.getByRole('link')).toHaveCount(6)
+  await expect(mobileNav.locator('.mobile-nav-label')).toHaveText(['总览', '今日', '目标', '任务', '记录', '设置'])
   await mobileNav.getByRole('link', { name: '目标' }).click()
   await expect(page).toHaveURL(/\/goals$/)
-  await expect(page.getByRole('heading', { level: 1 })).toHaveText('你想实现什么？')
+  await expect(page.getByRole('heading', { level: 1 })).toHaveText('我的目标')
   const hasOverflow = await page.evaluate(() => document.documentElement.scrollWidth > window.innerWidth + 1)
   expect(hasOverflow).toBe(false)
   await mobileNav.getByRole('link', { name: '设置' }).click()
@@ -168,6 +169,120 @@ test('移动端信息架构：五项一级导航可用、页面不产生横向
   expect(await page.evaluate(() => document.documentElement.scrollWidth > window.innerWidth + 1)).toBe(false)
 })
 
+test('总览入口与旧路由兼容：根路径进入总览占位页，一级导航与设置入口保持可用', async ({ page }) => {
+  await page.goto('/')
+  await expect(page).toHaveURL(/\/overview$/)
+  await expect(page.getByRole('heading', { level: 1 })).toHaveText('总览')
+  await expect(page.getByText('总览数据尚未接入')).toBeVisible()
+
+  const desktopNav = page.getByRole('navigation', { name: '一级导航' })
+  await expect(desktopNav.getByRole('link')).toHaveCount(5)
+  await expect(desktopNav.locator('.nav-label')).toHaveText(['总览', '今日', '目标', '任务', '行动记录'])
+  const settingsNav = page.getByRole('navigation', { name: '设置导航' })
+  await expect(settingsNav.getByRole('link', { name: '设置' })).toBeVisible()
+
+  await page.goto('/today')
+  await expect(page.getByRole('heading', { level: 1 })).toContainText('今天')
+  await page.goto('/goals')
+  await expect(page.getByRole('heading', { level: 1 })).toHaveText('我的目标')
+  await page.goto('/tasks')
+  await expect(page.getByRole('heading', { level: 1 })).toHaveText('下一步具体要做什么？')
+  await page.goto('/records')
+  await expect(page.getByRole('heading', { level: 1 })).toHaveText('已经发生的行动，是事实。')
+  await page.goto('/settings')
+  await expect(page.getByRole('heading', { level: 1 })).toContainText('只保存在这台设备')
+})
+
+test('侧边栏折叠：收起后保留图标与设置入口，刷新后保持状态', async ({ page }) => {
+  await page.goto('/overview')
+  const shell = page.locator('.app-shell')
+  const sidebar = page.locator('.sidebar')
+  const toggle = page.getByRole('button', { name: '收起侧边栏' })
+  await expect(toggle).toHaveAttribute('aria-expanded', 'true')
+
+  const expandedWidth = await sidebar.evaluate((el) => el.getBoundingClientRect().width)
+  expect(expandedWidth).toBeGreaterThan(150)
+
+  await toggle.click()
+  await expect(page.getByRole('button', { name: '展开侧边栏' })).toHaveAttribute('aria-expanded', 'false')
+  await expect(shell).toHaveClass(/sidebar-collapsed/)
+  await expect(sidebar).toHaveClass(/collapsed/)
+  await expect.poll(async () => sidebar.evaluate((el) => el.getBoundingClientRect().width)).toBeLessThan(100)
+  const collapsedWidth = await sidebar.evaluate((el) => el.getBoundingClientRect().width)
+  expect(collapsedWidth).toBeGreaterThanOrEqual(44)
+  await expect(page.getByRole('navigation', { name: '一级导航' }).getByRole('link')).toHaveCount(5)
+  await expect(page.getByRole('navigation', { name: '设置导航' }).getByRole('link', { name: '设置' })).toBeVisible()
+
+  await page.reload()
+  await expect(page.getByRole('button', { name: '展开侧边栏' })).toBeVisible()
+  await expect.poll(async () => sidebar.evaluate((el) => el.getBoundingClientRect().width)).toBeLessThan(100)
+
+  await page.getByRole('button', { name: '展开侧边栏' }).click()
+  await expect(page.getByRole('button', { name: '收起侧边栏' })).toBeVisible()
+  await expect.poll(async () => sidebar.evaluate((el) => el.getBoundingClientRect().width)).toBeGreaterThan(150)
+})
+
+const responsiveViewports = [
+  { width: 320, height: 568 },
+  { width: 360, height: 740 },
+  { width: 390, height: 844 },
+]
+
+for (const viewport of responsiveViewports) {
+  test(`移动端响应式 ${viewport.width}×${viewport.height}：六项导航不溢出、标签不截断、点击区域达标`, async ({ page }) => {
+    await page.setViewportSize(viewport)
+    await page.goto('/today')
+    await expect(page.getByRole('heading', { level: 1 })).toBeVisible()
+
+    const mobileNav = page.getByRole('navigation', { name: '移动端主导航' })
+    await expect(mobileNav).toBeVisible()
+    await expect(mobileNav.getByRole('link')).toHaveCount(6)
+
+    const metrics = await page.evaluate(() => {
+      const nav = document.querySelector('.mobile-nav') as HTMLElement
+      const workspace = document.querySelector('.workspace') as HTMLElement
+      const items = Array.from(nav.querySelectorAll('.mobile-nav-item')) as HTMLElement[]
+      return {
+        docScrollWidth: document.documentElement.scrollWidth,
+        innerWidth: window.innerWidth,
+        navScrollWidth: nav.scrollWidth,
+        navClientWidth: nav.clientWidth,
+        navHeight: nav.getBoundingClientRect().height,
+        workspacePaddingBottom: Number.parseFloat(getComputedStyle(workspace).paddingBottom),
+        items: items.map((item) => {
+          const rect = item.getBoundingClientRect()
+          const label = item.querySelector('.mobile-nav-label') as HTMLElement
+          return {
+            label: label.textContent?.trim() ?? '',
+            width: rect.width,
+            height: rect.height,
+            left: rect.left,
+            right: rect.right,
+            labelTruncated: label.scrollWidth > label.clientWidth + 1,
+          }
+        }),
+      }
+    })
+
+    expect(metrics.docScrollWidth).toBeLessThanOrEqual(metrics.innerWidth + 1)
+    expect(metrics.navScrollWidth).toBeLessThanOrEqual(metrics.navClientWidth + 1)
+    expect(metrics.workspacePaddingBottom).toBeGreaterThanOrEqual(metrics.navHeight)
+    expect(metrics.items).toHaveLength(6)
+    expect(metrics.items.map((item) => item.label)).toEqual(['总览', '今日', '目标', '任务', '记录', '设置'])
+    for (const item of metrics.items) {
+      expect(item.labelTruncated, `label ${item.label} should not be truncated`).toBe(false)
+      expect(item.left).toBeGreaterThanOrEqual(-1)
+      expect(item.right).toBeLessThanOrEqual(viewport.width + 1)
+      expect(item.width).toBeGreaterThan(0)
+      expect(item.height).toBeGreaterThanOrEqual(44)
+    }
+
+    await mobileNav.getByRole('link', { name: '目标' }).click()
+    await expect(page).toHaveURL(/\/goals$/)
+    expect(await page.evaluate(() => document.documentElement.scrollWidth <= window.innerWidth + 1)).toBe(true)
+  })
+}
+
 test('设置页：业务时区校验、创建备份并校验备份文件', async ({ page }) => {
   await page.goto('/settings')
   await expect(page.getByRole('heading', { level: 1 })).toContainText('只保存在这台设备')
````

## 4. 新增且未被 Git 跟踪的文件（完整源码）

### `apps/web/src/shared/utils/routes.ts`

````ts
/**
 * Centralised front-end route paths.
 * Keep path shapes aligned with apps/web/src/app/router.ts.
 */
function encodeId(value: string): string {
  return encodeURIComponent(value)
}

export const routes = {
  overview: (): string => '/overview',
  today: (): string => '/today',
  goals: (): string => '/goals',
  goalDetail: (goalId: string): string => `/goals/${encodeId(goalId)}`,
  goalPlan: (goalId: string): string => `/goals/${encodeId(goalId)}/plan`,
  goalReview: (goalId: string): string => `/goals/${encodeId(goalId)}/review`,
  goalAi: (goalId: string): string => `/goals/${encodeId(goalId)}/ai`,
  goalVersions: (goalId: string): string => `/goals/${encodeId(goalId)}/versions`,
  phaseDetail: (goalId: string, phaseId: string): string =>
    `/goals/${encodeId(goalId)}/phases/${encodeId(phaseId)}`,
  tasks: (): string => '/tasks',
  taskDetail: (taskId: string): string => `/tasks/${encodeId(taskId)}`,
  records: (): string => '/records',
  recordDetail: (recordId: string): string => `/records/${encodeId(recordId)}`,
  settings: (): string => '/settings',
} as const

````

### `apps/web/src/shared/components/PageHeader.vue`

````vue
<script setup lang="ts">
withDefaults(
  defineProps<{
    eyebrow?: string
    title: string
    description?: string
    titleId?: string
  }>(),
  { eyebrow: '', description: '', titleId: undefined },
)
</script>

<template>
  <header class="page-header">
    <div class="page-heading">
      <p v-if="eyebrow" class="eyebrow">{{ eyebrow }}</p>
      <h1 :id="titleId" class="page-title">{{ title }}</h1>
      <p v-if="description" class="page-subtitle">{{ description }}</p>
      <slot name="meta" />
      <slot />
    </div>
    <slot name="actions" />
  </header>
</template>

````

### `apps/web/src/shared/components/ContextBreadcrumb.vue`

````vue
<script setup lang="ts">
import { computed } from 'vue'
import { RouterLink, type RouteLocationRaw } from 'vue-router'
import { ChevronRight } from 'lucide-vue-next'

export interface ContextBreadcrumbItem {
  label: string
  to?: string | RouteLocationRaw
}

const props = withDefaults(
  defineProps<{
    items: ContextBreadcrumbItem[]
    ariaLabel?: string
  }>(),
  { ariaLabel: '面包屑导航' },
)

const visibleItems = computed(() => props.items.filter((item) => item.label.trim().length > 0))
</script>

<template>
  <nav v-if="visibleItems.length" class="context-breadcrumb" :aria-label="ariaLabel">
    <ol class="breadcrumb-list">
      <li v-for="(item, index) in visibleItems" :key="`${index}-${item.label}`" class="breadcrumb-item">
        <RouterLink v-if="item.to && index < visibleItems.length - 1" :to="item.to" class="breadcrumb-link">
          {{ item.label }}
        </RouterLink>
        <span v-else class="breadcrumb-current" :aria-current="index === visibleItems.length - 1 ? 'page' : undefined">
          {{ item.label }}
        </span>
        <ChevronRight
          v-if="index < visibleItems.length - 1"
          :size="14"
          class="breadcrumb-separator"
          aria-hidden="true"
        />
      </li>
    </ol>
  </nav>
</template>

<style scoped>
.context-breadcrumb {
  min-width: 0;
}

.breadcrumb-list {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.2rem 0.35rem;
  margin: 0;
  padding: 0;
  list-style: none;
  font-size: 0.82rem;
  line-height: 1.5;
  color: var(--color-muted-foreground);
}

.breadcrumb-item {
  display: inline-flex;
  align-items: center;
  gap: 0.2rem;
  min-width: 0;
}

.breadcrumb-link {
  color: var(--color-primary-strong);
  font-weight: 600;
  overflow-wrap: anywhere;
}

.breadcrumb-current {
  color: var(--color-primary-dark);
  font-weight: 650;
  overflow-wrap: anywhere;
}

.breadcrumb-separator {
  flex: 0 0 auto;
  color: var(--color-muted-foreground);
  opacity: 0.7;
}
</style>

````

### `apps/web/src/shared/components/RelatedObjectLinks.vue`

````vue
<script setup lang="ts">
import type { Component } from 'vue'
import { RouterLink, type RouteLocationRaw } from 'vue-router'
import StatusBadge from './StatusBadge.vue'

export interface RelatedObjectLinkItem {
  label: string
  to?: string | RouteLocationRaw
  icon?: Component
  status?: string
  statusLabel?: string
}

withDefaults(
  defineProps<{
    items: RelatedObjectLinkItem[]
    label?: string
    ariaLabel?: string
  }>(),
  { label: '', ariaLabel: '关联对象导航' },
)
</script>

<template>
  <div class="related-object-links" role="group" :aria-label="ariaLabel">
    <span v-if="label" class="related-label">{{ label }}</span>
    <div class="related-items">
      <template v-for="(item, index) in items" :key="`${index}-${item.label}`">
        <RouterLink v-if="item.to" :to="item.to" class="related-item related-link">
          <component :is="item.icon" v-if="item.icon" :size="15" aria-hidden="true" />
          <span>{{ item.label }}</span>
          <StatusBadge v-if="item.status" :status="item.status" :label="item.statusLabel" />
        </RouterLink>
        <span v-else class="related-item related-text">
          <component :is="item.icon" v-if="item.icon" :size="15" aria-hidden="true" />
          <span>{{ item.label }}</span>
          <StatusBadge v-if="item.status" :status="item.status" :label="item.statusLabel" />
        </span>
      </template>
    </div>
  </div>
</template>

<style scoped>
.related-object-links {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.35rem 0.75rem;
  min-width: 0;
  font-size: 0.82rem;
  color: var(--color-muted-foreground);
}

.related-label {
  font-size: 0.76rem;
  font-weight: 650;
  color: var(--color-muted-foreground);
}

.related-items {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.35rem 0.9rem;
  min-width: 0;
}

.related-item {
  display: inline-flex;
  align-items: center;
  gap: 0.3rem;
  min-width: 0;
  overflow-wrap: anywhere;
}

.related-link {
  color: var(--color-primary-strong);
  font-weight: 600;
}

.related-text {
  color: var(--color-foreground);
}

.related-item svg {
  flex: 0 0 auto;
}
</style>

````

### `apps/web/src/modules/overview/OverviewView.vue`

````vue
<script setup lang="ts">
import { RouterLink } from 'vue-router'
import EmptyState from '../../shared/components/EmptyState.vue'
import PageHeader from '../../shared/components/PageHeader.vue'
import { routes } from '../../shared/utils/routes'
</script>

<template>
  <div class="page overview-page">
    <PageHeader
      eyebrow="Overview / 总览"
      title="总览"
      description="查看整个行动系统的当前状态。当前版本先提供总览入口与页面框架，真实目标、阶段与行动摘要将在后续版本接入。"
    />

    <section class="card card-pad" aria-label="总览页面骨架">
      <EmptyState
        title="总览数据尚未接入"
        description="本阶段仅完成基础布局与导航重构，不加载或展示统计数字，也不使用模拟数据填充。请先通过今日、目标或任务页面继续工作。"
      >
        <RouterLink :to="routes.today()" class="btn btn-secondary">前往今日</RouterLink>
        <RouterLink :to="routes.goals()" class="btn btn-primary">查看目标</RouterLink>
      </EmptyState>
    </section>
  </div>
</template>

<style scoped>
.overview-page {
  min-width: 0;
}

:deep(.empty-state-icon) {
  color: var(--color-primary-strong);
}
</style>

````

### `apps/web/src/shared/utils/routes.spec.ts`

````ts
import { describe, expect, it } from 'vitest'
import { routes } from './routes'

describe('routes helper', () => {
  it('returns the stable top-level paths', () => {
    expect(routes.overview()).toBe('/overview')
    expect(routes.today()).toBe('/today')
    expect(routes.goals()).toBe('/goals')
    expect(routes.tasks()).toBe('/tasks')
    expect(routes.records()).toBe('/records')
    expect(routes.settings()).toBe('/settings')
  })

  it('builds nested goal paths from the real identifiers', () => {
    expect(routes.goalDetail('goal-1')).toBe('/goals/goal-1')
    expect(routes.goalPlan('goal-1')).toBe('/goals/goal-1/plan')
    expect(routes.goalReview('goal-1')).toBe('/goals/goal-1/review')
    expect(routes.goalAi('goal-1')).toBe('/goals/goal-1/ai')
    expect(routes.goalVersions('goal-1')).toBe('/goals/goal-1/versions')
    expect(routes.phaseDetail('goal-1', 'phase-2')).toBe('/goals/goal-1/phases/phase-2')
  })

  it('builds task and record detail paths and encodes path segments', () => {
    expect(routes.taskDetail('task-1')).toBe('/tasks/task-1')
    expect(routes.recordDetail('record-1')).toBe('/records/record-1')
    expect(routes.goalDetail('goal/a')).toBe('/goals/goal%2Fa')
    expect(routes.recordDetail('record a')).toBe('/records/record%20a')
  })
})

````

### `apps/web/src/shared/components/PageHeader.spec.ts`

````ts
import { mount } from '@vue/test-utils'
import { describe, expect, it } from 'vitest'
import PageHeader from './PageHeader.vue'

describe('PageHeader', () => {
  it('renders the shared page header structure with title, eyebrow, description, meta and actions', () => {
    const wrapper = mount(PageHeader, {
      props: {
        eyebrow: 'GOALS / 目标管理',
        title: '我的目标',
        description: '管理你想实现的结果。',
        titleId: 'page-title-id',
      },
      slots: {
        meta: '<span data-test="meta">元信息</span>',
        default: '<p data-test="default">附加内容</p>',
        actions: '<button data-test="action">新建目标</button>',
      },
    })

    expect(wrapper.classes()).toContain('page-header')
    expect(wrapper.get('.eyebrow').text()).toBe('GOALS / 目标管理')
    const title = wrapper.get('h1.page-title')
    expect(title.text()).toBe('我的目标')
    expect(title.attributes('id')).toBe('page-title-id')
    expect(wrapper.get('.page-subtitle').text()).toBe('管理你想实现的结果。')
    expect(wrapper.find('[data-test="meta"]').exists()).toBe(true)
    expect(wrapper.find('[data-test="default"]').exists()).toBe(true)
    expect(wrapper.get('[data-test="action"]').text()).toBe('新建目标')
    expect(wrapper.get('header').element.lastElementChild?.getAttribute('data-test')).toBe('action')
  })

  it('omits optional blocks when not provided', () => {
    const wrapper = mount(PageHeader, { props: { title: '总览' } })
    expect(wrapper.find('.eyebrow').exists()).toBe(false)
    expect(wrapper.find('.page-subtitle').exists()).toBe(false)
    expect(wrapper.findAll('button')).toHaveLength(0)
  })
})

````

### `apps/web/src/shared/components/ContextBreadcrumb.spec.ts`

````ts
import { mount } from '@vue/test-utils'
import { describe, expect, it } from 'vitest'
import ContextBreadcrumb from './ContextBreadcrumb.vue'

const RouterLinkStub = {
  props: ['to'],
  template: '<a :data-to="typeof to === \'string\' ? to : JSON.stringify(to)"><slot /></a>',
}

function mountBreadcrumb(items: Array<{ label: string; to?: string }>) {
  return mount(ContextBreadcrumb, {
    props: { items },
    global: { stubs: { RouterLink: RouterLinkStub } },
  })
}

describe('ContextBreadcrumb', () => {
  it('renders links for parent items and marks the last item as current', () => {
    const wrapper = mountBreadcrumb([
      { label: '目标', to: '/goals' },
      { label: '目标 A', to: '/goals/goal-a' },
      { label: '阶段二' },
    ])

    const nav = wrapper.get('nav')
    expect(nav.attributes('aria-label')).toBe('面包屑导航')
    const links = wrapper.findAll('a')
    expect(links).toHaveLength(2)
    expect(links[0]!.attributes('data-to')).toBe('/goals')
    expect(links[1]!.text()).toBe('目标 A')
    const current = wrapper.get('[aria-current="page"]')
    expect(current.text()).toBe('阶段二')
    expect(current.element.tagName).toBe('SPAN')
  })

  it('omits empty segments and renders no nav when nothing is visible', () => {
    const wrapper = mountBreadcrumb([
      { label: '目标', to: '/goals' },
      { label: '   ' },
      { label: '任务' },
    ])
    expect(wrapper.findAll('li')).toHaveLength(2)
    expect(wrapper.findAll('a')).toHaveLength(1)
    expect(wrapper.get('a').attributes('data-to')).toBe('/goals')
    expect(wrapper.get('[aria-current="page"]').text()).toBe('任务')

    const empty = mountBreadcrumb([{ label: ' ' }])
    expect(empty.find('nav').exists()).toBe(false)
  })

  it('does not fabricate a phase segment when the caller omits it', () => {
    const wrapper = mountBreadcrumb([
      { label: '目标', to: '/goals' },
      { label: '任务 A' },
    ])
    expect(wrapper.findAll('li')).toHaveLength(2)
    expect(wrapper.findAll('a')).toHaveLength(1)
    expect(wrapper.find('[data-to*="/phases/"]').exists()).toBe(false)
    expect(wrapper.text()).not.toContain('阶段')
  })
})

````

### `apps/web/src/shared/components/RelatedObjectLinks.spec.ts`

````ts
import { mount } from '@vue/test-utils'
import { describe, expect, it } from 'vitest'
import RelatedObjectLinks from './RelatedObjectLinks.vue'

const RouterLinkStub = {
  props: ['to'],
  template: '<a :data-to="typeof to === \'string\' ? to : JSON.stringify(to)"><slot /></a>',
}

describe('RelatedObjectLinks', () => {
  it('renders clickable links, degraded text items and status badges', () => {
    const wrapper = mount(RelatedObjectLinks, {
      props: {
        label: '所属关系',
        items: [
          { label: '目标 A', to: '/goals/goal-a', status: 'ACTIVE', statusLabel: '进行中' },
          { label: '无阶段任务' },
        ],
      },
      global: { stubs: { RouterLink: RouterLinkStub } },
    })

    expect(wrapper.attributes('role')).toBe('group')
    expect(wrapper.attributes('aria-label')).toBe('关联对象导航')
    expect(wrapper.get('.related-label').text()).toBe('所属关系')
    const link = wrapper.get('a.related-link')
    expect(link.attributes('data-to')).toBe('/goals/goal-a')
    expect(link.text()).toContain('目标 A')
    expect(link.text()).toContain('进行中')
    expect(link.find('.badge').classes()).toContain('badge-info')
    const text = wrapper.get('span.related-text')
    expect(text.text()).toBe('无阶段任务')
    expect(text.find('a').exists()).toBe(false)
  })

  it('supports a custom aria label', () => {
    const wrapper = mount(RelatedObjectLinks, {
      props: { ariaLabel: '任务上下文', items: [{ label: '无阶段' }] },
    })
    expect(wrapper.attributes('aria-label')).toBe('任务上下文')
  })
})

````

## 5. 重点文件完整当前内容

说明：本节的 8 个重点文件中，`AppLayout.vue`、`router.ts`、`tests/e2e/app.spec.ts` 为已修改文件（diff 见第 3 节），其余 5 个为新增未跟踪文件（源码同时见第 4 节）。以下均给出完整当前文件内容。

### `apps/web/src/app/layouts/AppLayout.vue`

````vue
<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import { RouterLink, RouterView, useRoute } from 'vue-router'
import {
  CalendarCheck2,
  CircleUserRound,
  History,
  LayoutDashboard,
  ListChecks,
  PanelLeftClose,
  PanelLeftOpen,
  Plus,
  RefreshCw,
  Settings2,
  ShieldCheck,
  Target,
} from 'lucide-vue-next'
import { useAppStore } from '../../stores/app'
import { weekdayLabel } from '../../shared/utils/date'
import { routes } from '../../shared/utils/routes'

const app = useAppStore()
const route = useRoute()
const mainNavItems = [
  { to: routes.overview(), label: '总览', mobileLabel: '总览', icon: LayoutDashboard },
  { to: routes.today(), label: '今日', mobileLabel: '今日', icon: CalendarCheck2 },
  { to: routes.goals(), label: '目标', mobileLabel: '目标', icon: Target },
  { to: routes.tasks(), label: '任务', mobileLabel: '任务', icon: ListChecks },
  { to: routes.records(), label: '行动记录', mobileLabel: '记录', icon: History },
]
const settingsItem = { to: routes.settings(), label: '设置', mobileLabel: '设置', icon: Settings2 }
const mobileNavItems = [...mainNavItems, settingsItem]

const SIDEBAR_STORAGE_KEY = 'actionos.sidebar.collapsed'
function readCollapsed(): boolean {
  try {
    return window.localStorage.getItem(SIDEBAR_STORAGE_KEY) === '1'
  } catch {
    return false
  }
}
const sidebarCollapsed = ref(readCollapsed())

function toggleSidebar() {
  sidebarCollapsed.value = !sidebarCollapsed.value
  try {
    window.localStorage.setItem(SIDEBAR_STORAGE_KEY, sidebarCollapsed.value ? '1' : '0')
  } catch {
    // Local storage may be unavailable; the in-memory state still works.
  }
}

let healthTimer: number | undefined

const todayDisplay = computed(() => {
  const today = app.today
  const year = today.slice(0, 4)
  const month = Number(today.slice(5, 7))
  const day = Number(today.slice(8, 10))
  return `${year}年${month}月${day}日 · ${weekdayLabel(today)}`
})

const healthLabel = computed(() => {
  if (app.health === 'ok') return '本地服务正常'
  if (app.health === 'checking') return '正在检查本地服务'
  return '本地服务不可用'
})

function isActive(path: string): boolean {
  return route.path === path || route.path.startsWith(`${path}/`)
}

onMounted(async () => {
  await Promise.all([app.loadSettings(), app.checkHealth()])
  healthTimer = window.setInterval(() => {
    void app.checkHealth()
  }, 45000)
})

onBeforeUnmount(() => {
  if (healthTimer) window.clearInterval(healthTimer)
})
</script>

<template>
  <div class="app-shell" :class="{ 'sidebar-collapsed': sidebarCollapsed }">
    <a class="skip-link" href="#main-content">跳到主要内容</a>
    <aside class="sidebar" :class="{ collapsed: sidebarCollapsed }" aria-label="主导航">
      <div class="sidebar-head">
        <RouterLink :to="routes.overview()" class="brand" aria-label="Action OS 总览">
          <span class="brand-mark" aria-hidden="true"><CalendarCheck2 :size="22" /></span>
          <span class="brand-copy">
            <span class="brand-name">Action<span>OS</span></span>
            <span class="brand-tag">目标 · 行动 · 事实</span>
          </span>
        </RouterLink>
        <button
          type="button"
          class="sidebar-toggle"
          :aria-label="sidebarCollapsed ? '展开侧边栏' : '收起侧边栏'"
          :aria-expanded="!sidebarCollapsed"
          :title="sidebarCollapsed ? '展开侧边栏' : '收起侧边栏'"
          @click="toggleSidebar"
        >
          <PanelLeftOpen v-if="sidebarCollapsed" :size="18" aria-hidden="true" />
          <PanelLeftClose v-else :size="18" aria-hidden="true" />
        </button>
      </div>

      <nav class="nav" aria-label="一级导航">
        <RouterLink
          v-for="item in mainNavItems"
          :key="item.to"
          :to="item.to"
          class="nav-item"
          :class="{ active: isActive(item.to) }"
          :aria-label="item.label"
          :aria-current="isActive(item.to) ? 'page' : undefined"
          :title="sidebarCollapsed ? item.label : undefined"
        >
          <component :is="item.icon" :size="20" aria-hidden="true" />
          <span class="nav-label">{{ item.label }}</span>
        </RouterLink>
      </nav>

      <div class="sidebar-spacer" />

      <div v-if="!sidebarCollapsed" class="sidebar-prompt">
        <span class="dark-label"><Target :size="12" aria-hidden="true" />从方向开始</span>
        <p>把想达成的结果写下来，Action OS 会和你一起拆成今天能做的事。</p>
        <RouterLink :to="{ path: routes.goals(), query: { new: '1' } }" class="btn btn-accent btn-sm sidebar-cta">
          <Plus :size="16" aria-hidden="true" />创建目标
        </RouterLink>
      </div>

      <div v-if="!sidebarCollapsed" class="sidebar-status">
        <div class="status-heading">
          <ShieldCheck :size="17" aria-hidden="true" />
          <span>本地优先</span>
        </div>
        <div class="health-line" role="status">
          <span class="health-dot" :class="app.health" aria-hidden="true" />
          <span>{{ healthLabel }}</span>
        </div>
        <div class="tz-line">业务时区 · {{ app.timeZone }}</div>
      </div>

      <div v-if="!sidebarCollapsed" class="sidebar-user">
        <span class="avatar" aria-hidden="true"><CircleUserRound :size="19" /></span>
        <div>
          <div class="user-name">我的行动空间</div>
          <div class="user-meta">数据只保存在这台设备</div>
        </div>
      </div>

      <nav class="nav sidebar-settings" aria-label="设置导航">
        <RouterLink
          :to="settingsItem.to"
          class="nav-item"
          :class="{ active: isActive(settingsItem.to) }"
          :aria-label="settingsItem.label"
          :aria-current="isActive(settingsItem.to) ? 'page' : undefined"
          :title="sidebarCollapsed ? settingsItem.label : undefined"
        >
          <component :is="settingsItem.icon" :size="20" aria-hidden="true" />
          <span class="nav-label">{{ settingsItem.label }}</span>
        </RouterLink>
      </nav>
    </aside>

    <div class="mobile-top">
      <RouterLink :to="routes.overview()" class="brand brand-mobile" aria-label="Action OS 总览">
        <span class="brand-mark" aria-hidden="true"><CalendarCheck2 :size="19" /></span>
        <span class="brand-name">Action<span>OS</span></span>
      </RouterLink>
      <span class="mobile-date">{{ todayDisplay }}</span>
    </div>

    <div class="workspace">
      <div v-if="app.health === 'unavailable'" class="offline-banner" role="alert">
        <div class="row grow">
          <span class="health-dot unavailable" aria-hidden="true" />
          <span>无法连接本地 Action OS 服务。你的输入会保留，服务恢复后可继续。</span>
        </div>
        <button type="button" class="btn btn-sm btn-secondary" @click="app.checkHealth()">
          <RefreshCw :size="15" aria-hidden="true" />重新检查
        </button>
      </div>
      <main id="main-content" class="workspace-main" tabindex="-1">
        <RouterView v-slot="{ Component }">
          <component :is="Component" />
        </RouterView>
      </main>
    </div>

    <nav class="mobile-nav" aria-label="移动端主导航">
      <RouterLink
        v-for="item in mobileNavItems"
        :key="item.to"
        :to="item.to"
        class="mobile-nav-item"
        :class="{ active: isActive(item.to) }"
        :aria-label="item.label"
        :aria-current="isActive(item.to) ? 'page' : undefined"
      >
        <component :is="item.icon" :size="21" aria-hidden="true" />
        <span class="mobile-nav-label">{{ item.mobileLabel }}</span>
      </RouterLink>
    </nav>
  </div>
</template>

<style scoped>
.app-shell {
  --current-sidebar-width: var(--sidebar-width);
  min-height: 100vh;
}

.app-shell.sidebar-collapsed {
  --current-sidebar-width: 76px;
}

.sidebar {
  position: fixed;
  inset: 0 auto 0 0;
  z-index: 50;
  display: flex;
  flex-direction: column;
  width: var(--current-sidebar-width);
  padding: 1.6rem 1rem 1.15rem;
  color: #e7f5f1;
  background: var(--color-primary-dark);
  overflow-y: auto;
  transition: width var(--transition), padding var(--transition);
}

.sidebar-head {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 0.35rem;
  margin-bottom: 1.2rem;
}

.brand {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  min-width: 0;
  padding: 0.2rem 0.55rem;
  color: #fff;
  text-decoration: none;
}

.brand:hover {
  text-decoration: none;
}

.brand-copy {
  min-width: 0;
}

.brand-mark {
  display: grid;
  place-items: center;
  width: 42px;
  height: 42px;
  flex: 0 0 auto;
  border-radius: 13px;
  color: #1e1308;
  background: var(--color-accent);
}

.brand-name {
  display: block;
  font-size: 1.25rem;
  font-weight: 760;
  letter-spacing: -0.04em;
  line-height: 1.1;
}

.brand-name span {
  color: #79d8c9;
  margin-left: 0.15rem;
}

.brand-tag {
  display: block;
  margin-top: 0.25rem;
  color: #9acbc1;
  font-size: 0.68rem;
  letter-spacing: 0.08em;
}

.sidebar-toggle {
  display: inline-grid;
  place-items: center;
  width: 34px;
  height: 34px;
  flex: 0 0 auto;
  margin-top: 0.25rem;
  border: 1px solid rgba(255, 255, 255, 0.14);
  border-radius: 9px;
  background: transparent;
  color: #c3dfd8;
  transition: background var(--transition), color var(--transition);
}

.sidebar-toggle:hover {
  background: rgba(255, 255, 255, 0.08);
  color: #fff;
}

.nav {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.nav-item {
  position: relative;
  display: flex;
  align-items: center;
  gap: 0.75rem;
  min-height: 46px;
  padding: 0.65rem 0.85rem;
  border-radius: 11px;
  color: #c3dfd8;
  font-size: 0.94rem;
  font-weight: 560;
  text-decoration: none;
  transition: background var(--transition), color var(--transition);
}

.nav-item:hover {
  text-decoration: none;
  background: rgba(255, 255, 255, 0.07);
  color: #fff;
}

.nav-item.active {
  background: rgba(255, 255, 255, 0.12);
  color: #fff;
  font-weight: 700;
}

.nav-item.active::before {
  content: '';
  position: absolute;
  left: 0;
  top: 11px;
  bottom: 11px;
  width: 3px;
  border-radius: 999px;
  background: var(--color-accent);
}

.nav-label {
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.sidebar-settings {
  margin-top: 0.75rem;
  padding-top: 0.75rem;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
}

.sidebar-spacer {
  flex: 1 1 2rem;
  min-height: 1rem;
}

.sidebar-prompt {
  margin: 0 0.35rem 1rem;
  padding: 1rem;
  border: 1px solid rgba(255, 255, 255, 0.11);
  border-radius: 15px;
  background: rgba(255, 255, 255, 0.045);
}

.sidebar-prompt p {
  margin: 0.6rem 0 0.8rem;
  font-size: 0.81rem;
  line-height: 1.6;
  color: #b7d8d1;
}

.sidebar-cta {
  width: 100%;
}

.sidebar-status {
  margin: 0 0.55rem 0.85rem;
  font-size: 0.76rem;
  color: #a9cfc7;
}

.status-heading {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  color: #cfe9e3;
  font-weight: 650;
  margin-bottom: 0.35rem;
}

.health-line {
  display: flex;
  align-items: center;
  gap: 0.45rem;
}

.health-dot {
  width: 7px;
  height: 7px;
  flex: 0 0 auto;
  border-radius: 50%;
  background: #f4c15d;
}

.health-dot.ok {
  background: #67e8b5;
}

.health-dot.unavailable {
  background: #f87171;
}

.tz-line {
  margin-top: 0.3rem;
  opacity: 0.8;
}

.sidebar-user {
  display: flex;
  gap: 0.65rem;
  align-items: center;
  padding: 0.8rem 0.55rem 0;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
}

.avatar {
  display: grid;
  place-items: center;
  width: 34px;
  height: 34px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.1);
  color: #d9efea;
}

.user-name {
  font-size: 0.8rem;
  color: #e4f3ef;
  font-weight: 650;
}

.user-meta {
  font-size: 0.67rem;
  color: #9ec9c0;
}

/* Collapsed sidebar: icons only, settings remains at the bottom. */
.sidebar.collapsed {
  padding-left: 0.65rem;
  padding-right: 0.65rem;
}

.sidebar.collapsed .sidebar-head {
  flex-direction: column;
  align-items: center;
  gap: 0.6rem;
}

.sidebar.collapsed .brand {
  padding: 0;
}

.sidebar.collapsed .brand-copy,
.sidebar.collapsed .nav-label {
  display: none;
}

.sidebar.collapsed .nav-item {
  justify-content: center;
  padding: 0.65rem 0;
}

.sidebar.collapsed .sidebar-settings {
  margin-top: 0;
  padding-top: 0.6rem;
}

.workspace {
  min-height: 100vh;
  margin-left: var(--current-sidebar-width);
  display: flex;
  flex-direction: column;
  transition: margin-left var(--transition);
}

.workspace-main {
  width: 100%;
  max-width: 1480px;
  margin: 0 auto;
  padding: clamp(1.25rem, 3vw, 2.5rem) clamp(1rem, 3vw, 2.75rem) 2.5rem;
  flex: 1 1 auto;
  min-width: 0;
  outline: none;
}

.offline-banner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 0.7rem;
  padding: 0.6rem clamp(1rem, 3vw, 2.75rem);
  background: #fff1e7;
  border-bottom: 1px solid #f3cbaa;
  color: #66320c;
  font-size: 0.85rem;
}

.mobile-top,
.mobile-nav {
  display: none;
}

@media (max-width: 960px) {
  .sidebar {
    display: none;
  }

  .app-shell,
  .app-shell.sidebar-collapsed {
    --current-sidebar-width: 0px;
  }

  .workspace {
    margin-left: 0;
    padding-top: 58px;
    padding-bottom: calc(70px + env(safe-area-inset-bottom));
  }

  .mobile-top {
    position: fixed;
    inset: 0 0 auto;
    z-index: 60;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    height: 58px;
    padding: 0 1rem;
    background: rgba(15, 61, 58, 0.98);
    color: #fff;
  }

  .brand-mobile {
    padding: 0;
    gap: 0.55rem;
  }

  .brand-mobile .brand-mark {
    width: 32px;
    height: 32px;
    border-radius: 10px;
  }

  .brand-mobile .brand-name {
    font-size: 1.08rem;
  }

  .mobile-date {
    font-size: 0.72rem;
    color: #b6d8d1;
    text-align: right;
  }

  .mobile-nav {
    position: fixed;
    inset: auto 0 0;
    z-index: 60;
    display: grid;
    grid-template-columns: repeat(6, minmax(0, 1fr));
    padding: 0.35rem 0.3rem max(0.3rem, env(safe-area-inset-bottom));
    background: var(--color-surface);
    border-top: 1px solid var(--color-border);
  }

  .mobile-nav-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 0.2rem;
    min-width: 0;
    min-height: 54px;
    padding: 0.25rem 0.1rem;
    color: var(--color-muted-foreground);
    font-size: 0.69rem;
    font-weight: 600;
    text-decoration: none;
    border-radius: 10px;
  }

  .mobile-nav-label {
    max-width: 100%;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .mobile-nav-item.active {
    color: var(--color-primary-strong);
    background: var(--color-primary-soft);
  }

  .mobile-nav-item:hover {
    text-decoration: none;
  }

  .workspace-main {
    padding-top: 1.15rem;
    padding-bottom: 1.5rem;
  }
}

@media (max-width: 480px) {
  .mobile-date {
    max-width: 11rem;
  }
}
</style>

````

### `apps/web/src/app/router.ts`

````ts
import { createRouter, createWebHistory } from 'vue-router'
import AppLayout from './layouts/AppLayout.vue'

export const router = createRouter({
  history: createWebHistory(),
  scrollBehavior: () => ({ top: 0 }),
  routes: [
    {
      path: '/',
      component: AppLayout,
      children: [
        { path: '', redirect: '/overview' },
        { path: 'overview', name: 'overview', component: () => import('../modules/overview/OverviewView.vue'), meta: { title: '总览' } },
        { path: 'today', name: 'today', component: () => import('../modules/today/TodayView.vue'), meta: { title: '今日' } },
        { path: 'goals', name: 'goals', component: () => import('../modules/goals/GoalsView.vue'), meta: { title: '目标' } },
        { path: 'goals/:goalId', name: 'goal-detail', component: () => import('../modules/goals/GoalDetailView.vue'), meta: { title: '目标详情' } },
        { path: 'goals/:goalId/plan', name: 'goal-plan', component: () => import('../modules/goals/PlanEditorView.vue'), meta: { title: 'Working Plan' } },
        { path: 'goals/:goalId/review', name: 'goal-review', component: () => import('../modules/review/WorkPlanReviewView.vue'), meta: { title: 'WorkPlan 全量审阅' } },
        { path: 'goals/:goalId/ai', name: 'goal-ai', component: () => import('../modules/ai/AiAssistView.vue'), meta: { title: 'AI 计划辅助' } },
        { path: 'goals/:goalId/versions', name: 'goal-versions', component: () => import('../modules/goals/VersionsView.vue'), meta: { title: '版本历史' } },
        { path: 'goals/:goalId/phases/:phaseId', name: 'phase-detail', component: () => import('../modules/phases/PhaseDetailView.vue'), meta: { title: '阶段详情' } },
        { path: 'tasks', name: 'tasks', component: () => import('../modules/tasks/TasksView.vue'), meta: { title: '任务' } },
        { path: 'tasks/:taskId', name: 'task-detail', component: () => import('../modules/tasks/TaskDetailView.vue'), meta: { title: '任务详情' } },
        { path: 'records', name: 'records', component: () => import('../modules/records/RecordsView.vue'), meta: { title: '行动记录' } },
        { path: 'records/:recordId', name: 'record-detail', component: () => import('../modules/records/RecordDetailView.vue'), meta: { title: '记录详情' } },
        { path: 'settings', name: 'settings', component: () => import('../modules/settings/SettingsView.vue'), meta: { title: '设置' } },
        { path: ':pathMatch(.*)*', name: 'not-found', component: () => import('../modules/shared/NotFoundView.vue'), meta: { title: '页面不存在' } },
      ],
    },
  ],
})

router.afterEach((to) => {
  const title = typeof to.meta.title === 'string' ? to.meta.title : ''
  document.title = title ? `${title} · Action OS` : 'Action OS'
})

````

### `apps/web/src/shared/utils/routes.ts`

````ts
/**
 * Centralised front-end route paths.
 * Keep path shapes aligned with apps/web/src/app/router.ts.
 */
function encodeId(value: string): string {
  return encodeURIComponent(value)
}

export const routes = {
  overview: (): string => '/overview',
  today: (): string => '/today',
  goals: (): string => '/goals',
  goalDetail: (goalId: string): string => `/goals/${encodeId(goalId)}`,
  goalPlan: (goalId: string): string => `/goals/${encodeId(goalId)}/plan`,
  goalReview: (goalId: string): string => `/goals/${encodeId(goalId)}/review`,
  goalAi: (goalId: string): string => `/goals/${encodeId(goalId)}/ai`,
  goalVersions: (goalId: string): string => `/goals/${encodeId(goalId)}/versions`,
  phaseDetail: (goalId: string, phaseId: string): string =>
    `/goals/${encodeId(goalId)}/phases/${encodeId(phaseId)}`,
  tasks: (): string => '/tasks',
  taskDetail: (taskId: string): string => `/tasks/${encodeId(taskId)}`,
  records: (): string => '/records',
  recordDetail: (recordId: string): string => `/records/${encodeId(recordId)}`,
  settings: (): string => '/settings',
} as const

````

### `apps/web/src/shared/components/PageHeader.vue`

````vue
<script setup lang="ts">
withDefaults(
  defineProps<{
    eyebrow?: string
    title: string
    description?: string
    titleId?: string
  }>(),
  { eyebrow: '', description: '', titleId: undefined },
)
</script>

<template>
  <header class="page-header">
    <div class="page-heading">
      <p v-if="eyebrow" class="eyebrow">{{ eyebrow }}</p>
      <h1 :id="titleId" class="page-title">{{ title }}</h1>
      <p v-if="description" class="page-subtitle">{{ description }}</p>
      <slot name="meta" />
      <slot />
    </div>
    <slot name="actions" />
  </header>
</template>

````

### `apps/web/src/shared/components/ContextBreadcrumb.vue`

````vue
<script setup lang="ts">
import { computed } from 'vue'
import { RouterLink, type RouteLocationRaw } from 'vue-router'
import { ChevronRight } from 'lucide-vue-next'

export interface ContextBreadcrumbItem {
  label: string
  to?: string | RouteLocationRaw
}

const props = withDefaults(
  defineProps<{
    items: ContextBreadcrumbItem[]
    ariaLabel?: string
  }>(),
  { ariaLabel: '面包屑导航' },
)

const visibleItems = computed(() => props.items.filter((item) => item.label.trim().length > 0))
</script>

<template>
  <nav v-if="visibleItems.length" class="context-breadcrumb" :aria-label="ariaLabel">
    <ol class="breadcrumb-list">
      <li v-for="(item, index) in visibleItems" :key="`${index}-${item.label}`" class="breadcrumb-item">
        <RouterLink v-if="item.to && index < visibleItems.length - 1" :to="item.to" class="breadcrumb-link">
          {{ item.label }}
        </RouterLink>
        <span v-else class="breadcrumb-current" :aria-current="index === visibleItems.length - 1 ? 'page' : undefined">
          {{ item.label }}
        </span>
        <ChevronRight
          v-if="index < visibleItems.length - 1"
          :size="14"
          class="breadcrumb-separator"
          aria-hidden="true"
        />
      </li>
    </ol>
  </nav>
</template>

<style scoped>
.context-breadcrumb {
  min-width: 0;
}

.breadcrumb-list {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.2rem 0.35rem;
  margin: 0;
  padding: 0;
  list-style: none;
  font-size: 0.82rem;
  line-height: 1.5;
  color: var(--color-muted-foreground);
}

.breadcrumb-item {
  display: inline-flex;
  align-items: center;
  gap: 0.2rem;
  min-width: 0;
}

.breadcrumb-link {
  color: var(--color-primary-strong);
  font-weight: 600;
  overflow-wrap: anywhere;
}

.breadcrumb-current {
  color: var(--color-primary-dark);
  font-weight: 650;
  overflow-wrap: anywhere;
}

.breadcrumb-separator {
  flex: 0 0 auto;
  color: var(--color-muted-foreground);
  opacity: 0.7;
}
</style>

````

### `apps/web/src/shared/components/RelatedObjectLinks.vue`

````vue
<script setup lang="ts">
import type { Component } from 'vue'
import { RouterLink, type RouteLocationRaw } from 'vue-router'
import StatusBadge from './StatusBadge.vue'

export interface RelatedObjectLinkItem {
  label: string
  to?: string | RouteLocationRaw
  icon?: Component
  status?: string
  statusLabel?: string
}

withDefaults(
  defineProps<{
    items: RelatedObjectLinkItem[]
    label?: string
    ariaLabel?: string
  }>(),
  { label: '', ariaLabel: '关联对象导航' },
)
</script>

<template>
  <div class="related-object-links" role="group" :aria-label="ariaLabel">
    <span v-if="label" class="related-label">{{ label }}</span>
    <div class="related-items">
      <template v-for="(item, index) in items" :key="`${index}-${item.label}`">
        <RouterLink v-if="item.to" :to="item.to" class="related-item related-link">
          <component :is="item.icon" v-if="item.icon" :size="15" aria-hidden="true" />
          <span>{{ item.label }}</span>
          <StatusBadge v-if="item.status" :status="item.status" :label="item.statusLabel" />
        </RouterLink>
        <span v-else class="related-item related-text">
          <component :is="item.icon" v-if="item.icon" :size="15" aria-hidden="true" />
          <span>{{ item.label }}</span>
          <StatusBadge v-if="item.status" :status="item.status" :label="item.statusLabel" />
        </span>
      </template>
    </div>
  </div>
</template>

<style scoped>
.related-object-links {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.35rem 0.75rem;
  min-width: 0;
  font-size: 0.82rem;
  color: var(--color-muted-foreground);
}

.related-label {
  font-size: 0.76rem;
  font-weight: 650;
  color: var(--color-muted-foreground);
}

.related-items {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.35rem 0.9rem;
  min-width: 0;
}

.related-item {
  display: inline-flex;
  align-items: center;
  gap: 0.3rem;
  min-width: 0;
  overflow-wrap: anywhere;
}

.related-link {
  color: var(--color-primary-strong);
  font-weight: 600;
}

.related-text {
  color: var(--color-foreground);
}

.related-item svg {
  flex: 0 0 auto;
}
</style>

````

### `apps/web/src/modules/overview/OverviewView.vue`

````vue
<script setup lang="ts">
import { RouterLink } from 'vue-router'
import EmptyState from '../../shared/components/EmptyState.vue'
import PageHeader from '../../shared/components/PageHeader.vue'
import { routes } from '../../shared/utils/routes'
</script>

<template>
  <div class="page overview-page">
    <PageHeader
      eyebrow="Overview / 总览"
      title="总览"
      description="查看整个行动系统的当前状态。当前版本先提供总览入口与页面框架，真实目标、阶段与行动摘要将在后续版本接入。"
    />

    <section class="card card-pad" aria-label="总览页面骨架">
      <EmptyState
        title="总览数据尚未接入"
        description="本阶段仅完成基础布局与导航重构，不加载或展示统计数字，也不使用模拟数据填充。请先通过今日、目标或任务页面继续工作。"
      >
        <RouterLink :to="routes.today()" class="btn btn-secondary">前往今日</RouterLink>
        <RouterLink :to="routes.goals()" class="btn btn-primary">查看目标</RouterLink>
      </EmptyState>
    </section>
  </div>
</template>

<style scoped>
.overview-page {
  min-width: 0;
}

:deep(.empty-state-icon) {
  color: var(--color-primary-strong);
}
</style>

````

### `tests/e2e/app.spec.ts`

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
  const goalPhaseCard = page.locator('.phase-card').first()
  await expect(goalPhaseCard.getByText('基础阶段', { exact: true })).toBeVisible()
  await goalPhaseCard.getByRole('button', { name: '开始阶段' }).click()
  await expect(goalPhaseCard.getByText('进行中').first()).toBeVisible()

  await page.locator('.data-table').getByRole('link', { name: taskTitle, exact: true }).click()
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
  const readyPhaseCard = page.locator('.phase-card').first()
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

test('总览入口与旧路由兼容：根路径进入总览占位页，一级导航与设置入口保持可用', async ({ page }) => {
  await page.goto('/')
  await expect(page).toHaveURL(/\/overview$/)
  await expect(page.getByRole('heading', { level: 1 })).toHaveText('总览')
  await expect(page.getByText('总览数据尚未接入')).toBeVisible()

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

## 6. 相关测试文件完整内容

Phase 1 相关测试包括 4 个前端单元测试文件（Vitest）与 1 个 Playwright E2E 测试文件（`tests/e2e/app.spec.ts`，其中包含既有完整闭环用例、移动端信息架构用例，以及 Phase 1 新增的总览入口、旧路由兼容、侧边栏折叠、320/360/390 响应式用例）。

### `apps/web/src/shared/utils/routes.spec.ts`

````ts
import { describe, expect, it } from 'vitest'
import { routes } from './routes'

describe('routes helper', () => {
  it('returns the stable top-level paths', () => {
    expect(routes.overview()).toBe('/overview')
    expect(routes.today()).toBe('/today')
    expect(routes.goals()).toBe('/goals')
    expect(routes.tasks()).toBe('/tasks')
    expect(routes.records()).toBe('/records')
    expect(routes.settings()).toBe('/settings')
  })

  it('builds nested goal paths from the real identifiers', () => {
    expect(routes.goalDetail('goal-1')).toBe('/goals/goal-1')
    expect(routes.goalPlan('goal-1')).toBe('/goals/goal-1/plan')
    expect(routes.goalReview('goal-1')).toBe('/goals/goal-1/review')
    expect(routes.goalAi('goal-1')).toBe('/goals/goal-1/ai')
    expect(routes.goalVersions('goal-1')).toBe('/goals/goal-1/versions')
    expect(routes.phaseDetail('goal-1', 'phase-2')).toBe('/goals/goal-1/phases/phase-2')
  })

  it('builds task and record detail paths and encodes path segments', () => {
    expect(routes.taskDetail('task-1')).toBe('/tasks/task-1')
    expect(routes.recordDetail('record-1')).toBe('/records/record-1')
    expect(routes.goalDetail('goal/a')).toBe('/goals/goal%2Fa')
    expect(routes.recordDetail('record a')).toBe('/records/record%20a')
  })
})

````

### `apps/web/src/shared/components/PageHeader.spec.ts`

````ts
import { mount } from '@vue/test-utils'
import { describe, expect, it } from 'vitest'
import PageHeader from './PageHeader.vue'

describe('PageHeader', () => {
  it('renders the shared page header structure with title, eyebrow, description, meta and actions', () => {
    const wrapper = mount(PageHeader, {
      props: {
        eyebrow: 'GOALS / 目标管理',
        title: '我的目标',
        description: '管理你想实现的结果。',
        titleId: 'page-title-id',
      },
      slots: {
        meta: '<span data-test="meta">元信息</span>',
        default: '<p data-test="default">附加内容</p>',
        actions: '<button data-test="action">新建目标</button>',
      },
    })

    expect(wrapper.classes()).toContain('page-header')
    expect(wrapper.get('.eyebrow').text()).toBe('GOALS / 目标管理')
    const title = wrapper.get('h1.page-title')
    expect(title.text()).toBe('我的目标')
    expect(title.attributes('id')).toBe('page-title-id')
    expect(wrapper.get('.page-subtitle').text()).toBe('管理你想实现的结果。')
    expect(wrapper.find('[data-test="meta"]').exists()).toBe(true)
    expect(wrapper.find('[data-test="default"]').exists()).toBe(true)
    expect(wrapper.get('[data-test="action"]').text()).toBe('新建目标')
    expect(wrapper.get('header').element.lastElementChild?.getAttribute('data-test')).toBe('action')
  })

  it('omits optional blocks when not provided', () => {
    const wrapper = mount(PageHeader, { props: { title: '总览' } })
    expect(wrapper.find('.eyebrow').exists()).toBe(false)
    expect(wrapper.find('.page-subtitle').exists()).toBe(false)
    expect(wrapper.findAll('button')).toHaveLength(0)
  })
})

````

### `apps/web/src/shared/components/ContextBreadcrumb.spec.ts`

````ts
import { mount } from '@vue/test-utils'
import { describe, expect, it } from 'vitest'
import ContextBreadcrumb from './ContextBreadcrumb.vue'

const RouterLinkStub = {
  props: ['to'],
  template: '<a :data-to="typeof to === \'string\' ? to : JSON.stringify(to)"><slot /></a>',
}

function mountBreadcrumb(items: Array<{ label: string; to?: string }>) {
  return mount(ContextBreadcrumb, {
    props: { items },
    global: { stubs: { RouterLink: RouterLinkStub } },
  })
}

describe('ContextBreadcrumb', () => {
  it('renders links for parent items and marks the last item as current', () => {
    const wrapper = mountBreadcrumb([
      { label: '目标', to: '/goals' },
      { label: '目标 A', to: '/goals/goal-a' },
      { label: '阶段二' },
    ])

    const nav = wrapper.get('nav')
    expect(nav.attributes('aria-label')).toBe('面包屑导航')
    const links = wrapper.findAll('a')
    expect(links).toHaveLength(2)
    expect(links[0]!.attributes('data-to')).toBe('/goals')
    expect(links[1]!.text()).toBe('目标 A')
    const current = wrapper.get('[aria-current="page"]')
    expect(current.text()).toBe('阶段二')
    expect(current.element.tagName).toBe('SPAN')
  })

  it('omits empty segments and renders no nav when nothing is visible', () => {
    const wrapper = mountBreadcrumb([
      { label: '目标', to: '/goals' },
      { label: '   ' },
      { label: '任务' },
    ])
    expect(wrapper.findAll('li')).toHaveLength(2)
    expect(wrapper.findAll('a')).toHaveLength(1)
    expect(wrapper.get('a').attributes('data-to')).toBe('/goals')
    expect(wrapper.get('[aria-current="page"]').text()).toBe('任务')

    const empty = mountBreadcrumb([{ label: ' ' }])
    expect(empty.find('nav').exists()).toBe(false)
  })

  it('does not fabricate a phase segment when the caller omits it', () => {
    const wrapper = mountBreadcrumb([
      { label: '目标', to: '/goals' },
      { label: '任务 A' },
    ])
    expect(wrapper.findAll('li')).toHaveLength(2)
    expect(wrapper.findAll('a')).toHaveLength(1)
    expect(wrapper.find('[data-to*="/phases/"]').exists()).toBe(false)
    expect(wrapper.text()).not.toContain('阶段')
  })
})

````

### `apps/web/src/shared/components/RelatedObjectLinks.spec.ts`

````ts
import { mount } from '@vue/test-utils'
import { describe, expect, it } from 'vitest'
import RelatedObjectLinks from './RelatedObjectLinks.vue'

const RouterLinkStub = {
  props: ['to'],
  template: '<a :data-to="typeof to === \'string\' ? to : JSON.stringify(to)"><slot /></a>',
}

describe('RelatedObjectLinks', () => {
  it('renders clickable links, degraded text items and status badges', () => {
    const wrapper = mount(RelatedObjectLinks, {
      props: {
        label: '所属关系',
        items: [
          { label: '目标 A', to: '/goals/goal-a', status: 'ACTIVE', statusLabel: '进行中' },
          { label: '无阶段任务' },
        ],
      },
      global: { stubs: { RouterLink: RouterLinkStub } },
    })

    expect(wrapper.attributes('role')).toBe('group')
    expect(wrapper.attributes('aria-label')).toBe('关联对象导航')
    expect(wrapper.get('.related-label').text()).toBe('所属关系')
    const link = wrapper.get('a.related-link')
    expect(link.attributes('data-to')).toBe('/goals/goal-a')
    expect(link.text()).toContain('目标 A')
    expect(link.text()).toContain('进行中')
    expect(link.find('.badge').classes()).toContain('badge-info')
    const text = wrapper.get('span.related-text')
    expect(text.text()).toBe('无阶段任务')
    expect(text.find('a').exists()).toBe(false)
  })

  it('supports a custom aria label', () => {
    const wrapper = mount(RelatedObjectLinks, {
      props: { ariaLabel: '任务上下文', items: [{ label: '无阶段' }] },
    })
    expect(wrapper.attributes('aria-label')).toBe('任务上下文')
  })
})

````

### `tests/e2e/app.spec.ts`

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
  const goalPhaseCard = page.locator('.phase-card').first()
  await expect(goalPhaseCard.getByText('基础阶段', { exact: true })).toBeVisible()
  await goalPhaseCard.getByRole('button', { name: '开始阶段' }).click()
  await expect(goalPhaseCard.getByText('进行中').first()).toBeVisible()

  await page.locator('.data-table').getByRole('link', { name: taskTitle, exact: true }).click()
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
  const readyPhaseCard = page.locator('.phase-card').first()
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

test('总览入口与旧路由兼容：根路径进入总览占位页，一级导航与设置入口保持可用', async ({ page }) => {
  await page.goto('/')
  await expect(page).toHaveURL(/\/overview$/)
  await expect(page.getByRole('heading', { level: 1 })).toHaveText('总览')
  await expect(page.getByText('总览数据尚未接入')).toBeVisible()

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

