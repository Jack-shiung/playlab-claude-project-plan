# CRM-370 [FE] 依 apiList/pageList render + superadmin 權限編輯 UI

## Context

系統需要從「靜態 meta.roles 硬編碼」轉向「動態 API 驅動」的細粒度權限控制。  
目前 router guard 只做 role 層級的 page 存取控制，沒有 button 層級的 API 權限，也缺少 superadmin 的可視化權限管理介面。

本 ticket 分兩大塊：
- **A. 動態權限渲染**：登入後取得的 `getAgentDetail` 回應中新增 `apiList`（控制 button 顯示）與 `pageList`（控制 page 進入），前端依此動態渲染。
- **B. Superadmin 權限編輯 UI**：新增一頁讓 SUPER_ADMIN 以 role × menu × CRUD 矩陣調整各角色的權限。

> **依賴**：BE subtask `[BE] /getAgentDetail ... superadmin role-menu permission API` 尚未完成，API 契約需對齊後再正式接入。

---

## 需求分析

### A. 前端權限渲染

| 層級 | 資料來源 | 行為 |
|------|---------|------|
| Button | `apiList[]` | 不在列表中 → `v-if=false`（隱藏） |
| Page | `pageList[]` | 不在列表中 → router guard 導向 NotFound |

- SUPER_ADMIN 恆繞過所有 `apiList`/`pageList` 檢查。
- `pageList` 為空陣列時（API 尚未就緒）採 **fail-open** 策略，不擋路由。
- Button 以 `hasApiPermission('/some/api/path')` 決定 `v-if`。

### B. Superadmin 權限編輯 UI

- 3 個 role tabs：Manager / Live Chat Agent / Customer Service
- 每個 tab：menu 列表 × CRUD 欄位的 checkbox 矩陣
- **無** 新增/刪除角色入口
- 儲存後該角色重新登入即生效
- 視覺依 NeraConnect.html design system

---

## 頁面規劃

### 路由（Part B）

```js
{
  path: 'permission-settings',
  name: 'PermissionSettings',
  component: () => import('@/views/permissionSettings/index.vue'),
  meta: {
    requiresAuth: true,
    roles: [ROLE_ID.SUPER_ADMIN],
    rootKey: 'Settings',
    subKey: 'PermissionSettings',
  }
}
```

### 組件盤點

| 區塊 | 使用組件 | 來源 |
|------|---------|------|
| Role 切換 | `n-tabs` | Naive UI |
| 矩陣表格 | `n-data-table` + `n-checkbox` render | Naive UI |
| 儲存按鈕 | `n-button` | Naive UI |
| 載入狀態 | `loading.vue` | base |
| 確認儲存 | `ConfirmModal.vue` | base |
| 頁框 | `n-card` | Naive UI |

### 新增組件（無）

Naive UI 與現有 base 組件已可滿足，不需新建 component。

---

## 實作步驟

### Step 1 — 更新 agentMapper.js

**`src/mappers/agentMapper.js`** — 新增兩個 extract function：

```js
export function extractApiListFromApi(apiAgent) {
    return apiAgent?.apiList || [];
}

export function extractPageListFromApi(apiAgent) {
    return apiAgent?.pageList || [];
}
```

### Step 2 — 更新 agentStore.js

**`src/stores/modules/agent.js`**：

1. 在 `state()` 新增：
   ```js
   apiList: [],
   pageList: [],
   ```

2. 在 `fetchAgentDetails` action 中，於現有 extract 後追加：
   ```js
   this.apiList = extractApiListFromApi(apiDetails);
   this.pageList = extractPageListFromApi(apiDetails);
   ```

3. 在 `$reset()` 補上 `apiList: [], pageList: []`

4. 在 `persist.paths` 加上 `'apiList', 'pageList'`

### Step 3 — Button-level v-if 補全（與 BE 契約對齊前先用路徑假設值）

以下頁面的 action button 需加上 `v-if="hasApiPermission('...')"`，key 暫用 API 路徑字串（待 BE 確認後統一調整）：

| 頁面 | Button | 暫定 apiList key | 檔案位置 |
|------|--------|-----------------|---------|
| agentList | Add New Agent | `/agent/add` | `modals/createAgentModal.vue` |
| agentList | Edit Teams | `/agent/{agentId}/teams` | `modals/updateTeamsModal.vue` |
| agentList | Update Chat Display Name | `/agent/updateAgent` | `modals/updateChatDisplayNameModal.vue` |
| userList | Add New User | `/user/createUser` | `modals/createUserModal.vue` |
| userList | Toggle Status (Enable/Disable) | `/user/updateUserStatus` | `index.vue` |
| userList | Update Phone | `/user/updateUserPhone` | `modals/updateUserPhoneModal.vue` |
| userList | Reset Password | `/user/resetUserPassword` | `modals/ResetPasswordModal.vue` |
| teamList | Add New Team | `/team/addTeam` | `index.vue` |
| teamList | Edit Team | `/team/updateTeam` | `modals/updateTeamModal.vue` |
| teamList | Edit Merchants | `/team/{teamId}/merchants` | `modals/editTeamMerchantModal.vue` |
| merchantList | Add New Merchant | `/merchant/addMerchant` | `index.vue` |
| merchantList | Update Merchant | `/merchant/updateMerchant` | `modals/updateMerchantModal.vue` |
| widgetSettings | Upload Logo | `/widgetConfig/uploadLogo` | `brandColors/index.vue` |
| widgetSettings | Save Settings | `/widgetConfig/saveConfig` | 各 widgetSettings 子頁 |
| telecallAgents | Listen (intercept) | `/frs/agents/intercept` | `index.vue` |

> **注意**：button 上的 v-if 只隱藏 trigger entry point，實際 API call 的後端鑑權仍由 BE 負責。

### Step 4 — 新建 usePermission composable

**`src/composables/usePermission.js`**（新檔）：

```js
import { useAgentStore } from '@/stores/modules/agent';
import { useAuthStore } from '@/stores/modules/auth';
import { ROLE_ID } from '@/utils/constants';

export function usePermission() {
    const agentStore = useAgentStore();
    const authStore = useAuthStore();

    const hasApiPermission = (apiPath) => {
        if (authStore.getRole === ROLE_ID.SUPER_ADMIN) return true;
        return agentStore.apiList.includes(apiPath);
    };

    const hasPagePermission = (pageKey) => {
        if (authStore.getRole === ROLE_ID.SUPER_ADMIN) return true;
        if (!agentStore.pageList.length) return true; // fail-open
        return agentStore.pageList.includes(pageKey);
    };

    return { hasApiPermission, hasPagePermission };
}
```

### Step 5 — 更新 router guard

**`src/router/index.js`** — 在 `beforeEach` 中 SUPER_ADMIN bypass 之後、static role check 之後，加入 pageList 動態檢查：

```js
// Dynamic pageList check (after role check)
if (to.meta.pageKey) {
    const agentStore = useAgentStore();
    if (agentStore.pageList.length > 0 && !agentStore.pageList.includes(to.meta.pageKey)) {
        next({ name: 'NotFound' });
        return;
    }
}
```

同時，為需要控制的 route 加上 `meta.pageKey`（與 BE 商定的識別字串）。

### Step 6 — 新增 permission API

**`src/api/permission.js`**（新檔）：

```js
import api from '@/utils/api';

export function getRolePermissions(roleId) {
    return api.get('/admin/role/permissions', {
        params: { roleId },
        baseURL: import.meta.env.VITE_BASE_JAVA_API
    });
}

export function updateRolePermissions(roleId, permissions) {
    return api.post('/admin/role/permissions', { roleId, permissions }, {
        baseURL: import.meta.env.VITE_BASE_JAVA_API
    });
}
```

> ⚠️ Endpoint 路徑需等 BE 確認後更新。

### Step 7 — 新增 permissionMapper.js

**`src/mappers/permissionMapper.js`**（新檔）：

```js
export function mapPermissionMatrixFromApi(apiData) {
    // apiData: { menus: [{ menuKey, menuName, crud: { create, read, update, delete } }] }
    return (apiData?.menus || []).map(menu => ({
        key: menu.menuKey,
        name: menu.menuName,
        create: menu.crud?.create ?? false,
        read: menu.crud?.read ?? false,
        update: menu.crud?.update ?? false,
        delete: menu.crud?.delete ?? false,
    }));
}
```

### Step 8 — 新建 permissionSettings 頁面

**`src/views/permissionSettings/index.vue`**（新檔）：

結構：
```
n-card
  n-tabs (Manager | Live Chat Agent | Customer Service)
    n-tab-pane (每個 role)
      n-spin (載入)
      n-data-table (矩陣)
        columns: [menuName, Create, Read, Update, Delete]
        各 CRUD 欄用 render: (row) => h(NCheckbox, {...})
      n-button "Save" → ConfirmModal → updateRolePermissions()
```

角色 Tab 對應的 roleId：
- Manager → `ROLE_ID.MANAGER` (3)
- Live Chat Agent → `ROLE_ID.LIVE_CHAT_AGENT` (4)
- Customer Service → `ROLE_ID.CSR` (2)

### Step 9 — 加入 sidebar 導覽

在 `src/router/index.js` settings 區塊加入新路由，確保 SUPER_ADMIN 的 sidebar 能看到 "Permission Settings"。

---

## API 串接

| 操作 | Endpoint | Backend | 說明 |
|------|---------|---------|------|
| 取得 agent apiList/pageList | `GET /agent/getAgentDetail` | Java | 現有 API，BE 需新增 apiList/pageList 欄位 |
| 取得角色權限矩陣 | `GET /admin/role/permissions` | Java | 新增，需對齊 BE |
| 儲存角色權限矩陣 | `POST /admin/role/permissions` | Java | 新增，需對齊 BE |

---

## 檔案結構

```
src/
  api/
    permission.js                     # 新增
  composables/
    usePermission.js                  # 新增
  mappers/
    agentMapper.js                    # 修改：新增 extractApiList/PageListFromApi
    permissionMapper.js               # 新增
  stores/modules/
    agent.js                          # 修改：新增 apiList, pageList
  router/
    index.js                          # 修改：beforeEach 加動態 pageList 檢查
  views/
    permissionSettings/
      index.vue                       # 新增
```

---

## 注意事項

1. **BE API 契約未定**：`apiList`/`pageList` 的格式、`pageKey` 命名慣例需與 BE 對齊。本計劃假設為字串陣列。
2. **Fail-open 策略**：`pageList` 為空時不擋路由，避免 API 未就緒時把所有非 SUPER_ADMIN 鎖死。
3. **Button-level 權限**：需逐一在現有操作 button 頁面（agentList、userList、teamList 等）加上 `v-if="hasApiPermission('...')"` — 建議先與 BE 確認 apiList key 格式再統一處理。
4. **矩陣 UI 設計**：需對照 NeraConnect.html design system，確認 checkbox 樣式、間距、色系。
5. **儲存生效時機**：AC 說明「重新登入後生效」，不需要 real-time WebSocket 更新。

---

## 驗收確認方式

1. Manager 帳號登入 → `agentStore.apiList` / `pageList` 從 API 回填
2. `pageList` 移除某 route key → 直接打 URL 被導向 NotFound
3. `apiList` 移除某 key → 對應 button 消失
4. SUPER_ADMIN 登入 → 所有 button 和 page 均可存取
5. Permission Settings 頁面 → 可看到 3 個 role tab、矩陣、能勾選並儲存
6. 儲存後以對應 role 重新登入 → 確認權限生效
