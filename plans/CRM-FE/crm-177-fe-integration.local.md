# CRM-177 BO RBAC — FE 對接文件

> 對接對象:`CRM-FE` (live-chat-staging) → `livechat-admin` (port 11001, context `/admin`)
>
> Base URL:`${VITE_BASE_JAVA_API}` = `http://<host>:11001/admin`

---

## 0. TL;DR — FE 你只需要做這 4 件事

1. **登入後第一支 call**:`GET /me/menu`,拿 `pageList` 與 `tree`,決定 sidebar / route guard 顯示哪些頁面。
2. **既有 endpoint 行為改變**:後端開始強制 RBAC,沒對應 perm 仍呼叫會收 `code = "200040"`。FE 先用 `pageList` 隱藏入口即可,正常流程不會撞到。
3. **BO 角色設定頁**(僅 Superadmin / Manager 看得到入口):需要新接 3 支 endpoint(本文 §5.2 ~ §5.4)。
4. **下線 endpoint**:`/user/*` 整鏈刪除(明細見 §7)。

---

## 1. Envelope 格式(所有 endpoint 共用,只講一次)

每個 endpoint 都回 HTTP 200 + 下列 JSON,FE 一律先看 `code`:

```json
{
  "code": "0",
  "msg":  "success",
  "data": <endpoint payload, 沒資料時為 null>
}
```

`code = "0"` 才算成功,其他都是錯誤(整理表見 §9)。後文每個 endpoint 只列 `data` 部分,envelope 外殼省略。

---

## 2. Auth — token 怎麼帶

* HTTP header 欄位名 = `token`(純小寫,不是 `Authorization` 也不是 `X-Token`)
* Value = CRM-BE 簽的 JWT(FE 沿用既有 token,本 ticket 沒改登入)
* FE 對接的所有 admin endpoint 都要帶 token

Token / Perm 相關錯誤碼見 §9。

---

## 3. 4 個固定 Role — Role ID 對照

後端 role 固定 4 個,**不可新增 / 刪除**。FE 任何 role 相關 UI 都對下表四個 id 寫死,不需要 call API 撈 role list。

| role_id | 名稱 | 用途 |
|---|---|---|
| `1` | Superadmin | 平台最高,不受限制 |
| `2` | CSR | Tele Call 線客服 |
| `3` | Manager | 管理職 |
| `4` | Agent | Live Chat 線客服 |

> ⚠️ `id=2` 是 CSR,`id=3` 是 Manager(不是字母順序)。

---

## 4. perm_code 列舉(32 個 — FE 的 SoT)

`/me/menu.pageList` 與 `/menu/tree.permCode` 回的字串就是這份清單。FE 寫條件渲染請對這張表 hardcode,不要做 prefix 或 fuzzy match。

| Module | perm_code | 對應 BO 頁面 |
|---|---|---|
| **DASHBOARD** | `DASHBOARD:overview` | 儀表板 |
| **USER** | `USER:user_management` | 帳號管理 |
| | `USER:merchant_management` | 商戶管理 |
| | `USER:team_management` | 團隊管理 |
| | `USER:agent_management` | Agent 管理 |
| **CUSTOMER** | `CUSTOMER:customer_management` | 客戶管理(走 CRM-BE) |
| **TELECALL** | `TELECALL:my_queue` | 我的 queue |
| | `TELECALL:my_performance` | 我的績效 |
| | `TELECALL:customer_management` | 通話客戶管理 |
| | `TELECALL:agents` | 通話 agents |
| | `TELECALL:call_history` | 通話歷史 |
| | `TELECALL:call_stats` | 通話統計 |
| **LIVECHAT** | `LIVECHAT:chat_listing` | 對話列表(含 lifecycle / tag / canned / remark / customer panel / binding / attachment / AI suggestion) |
| | `LIVECHAT:chat_archive` | 對話封存 |
| **WIDGET_SETTINGS** | `WIDGET_SETTINGS:management` | Widget 設定(BrandColors / Position / Language 共用此一 perm) |
| **REPORTS** | `REPORTS:chat_count_report` | Chat Count |
| | `REPORTS:first_response_time_report` | First Response Time |
| | `REPORTS:average_handle_time_report` | Average Handle Time |
| | `REPORTS:chat_engagement_report` | Chat Engagement |
| | `REPORTS:first_contact_resolution_report` | FCR |
| | `REPORTS:agent_kpi_report` | Agent KPI |
| | `REPORTS:topic_percentage_report` | Topic Percentage |
| | `REPORTS:hourly_chats_report` | Hourly Chats |
| | `REPORTS:online_hour` | Online Hour |
| | `REPORTS:queued_customers_report` | Queued Customers |
| | `REPORTS:chat_satisfaction_report` | CSAT |
| | `REPORTS:transfer_percentage_report` | Transfer Percentage |
| | `REPORTS:escalation_percentage_report` | Escalation Percentage |
| | `REPORTS:missed_chat_report` | Missed Chat |
| | `REPORTS:concurrent_customer_load_report` | Concurrent Customer Load |
| **SYSTEM**(不在 sidebar) | `SYSTEM:job_trigger` | 手動觸發 batch job |
| | `SYSTEM:rbac_setting` | BO 角色與權限設定頁 |

### 部署初始 grants(FE 測試用,上線後 Superadmin 可調)

| role | 預設持有 perm |
|---|---|
| Superadmin | 全 32 |
| Manager | 全 32 |
| CSR | `TELECALL:my_queue`、`TELECALL:my_performance`、`LIVECHAT:chat_listing`、`LIVECHAT:chat_archive`(共 4) |
| Agent | `LIVECHAT:chat_listing`、`LIVECHAT:chat_archive`(共 2) |

---

## 5. 新增 Endpoint

### 5.1 `GET /me/menu` — 取當前 user 的 BO 選單(登入後第一支)

* **權限**:無 perm 要求(post-auth 全 role 開放)
* **Request**:無 body / 無 query;header 帶 `token`
* **Success `data`**:
  ```json
  {
    "pageList": [
      "DASHBOARD:overview",
      "LIVECHAT:chat_listing",
      "LIVECHAT:chat_archive"
    ],
    "apiList": [],
    "tree": [
      {
        "menuId": 1,
        "menuName": "Dashboard",
        "permCode": "DASHBOARD",
        "parentMenuId": null,
        "layer": 1,
        "sequence": 1,
        "enabled": true,
        "children": [
          {
            "menuId": 9,
            "menuName": "Overview",
            "permCode": "DASHBOARD:overview",
            "parentMenuId": 1,
            "layer": 2,
            "sequence": 1,
            "enabled": true
          }
        ]
      },
      {
        "menuId": 5,
        "menuName": "LiveChat",
        "permCode": "LIVECHAT",
        "parentMenuId": null,
        "layer": 1,
        "sequence": 5,
        "enabled": true,
        "children": [
          { "menuId": 24, "menuName": "Chat Listing", "permCode": "LIVECHAT:chat_listing", "parentMenuId": 5, "layer": 2, "sequence": 1, "enabled": true },
          { "menuId": 25, "menuName": "Chat Archive", "permCode": "LIVECHAT:chat_archive", "parentMenuId": 5, "layer": 2, "sequence": 2, "enabled": true }
        ]
      }
    ]
  }
  ```
* **欄位**:
  * `pageList` — Layer 2 perm code 扁平陣列,FE 用 `pageList.includes(...)` 判斷頁面可否進
  * `apiList` — Layer 3 perm code 陣列,**目前固定為 `[]`**,保留欄位給未來按鈕級
  * `tree` — Layer 1 + Layer 2 巢狀結構,渲染 sidebar 用。Layer 1 不在 `pageList`,只在 `tree` 當 group header
  * `children` 在 leaf node 不會出現(不是 `[]` 也不是 `null`,直接缺欄位)
  * `enabled = false` 仍會出現在 tree 內,FE 自行決定灰掉或不顯示(目前只有 `REPORTS:queued_customers_report` 是 false)
* **Dashboard 渲染特例**:Dashboard 是單頁 module,FE 收到 `permCode === 'DASHBOARD'` 的 root 時當 leaf 渲染,點擊直接導到 `children[0]` 的 route:
  ```js
  if (root.permCode === 'DASHBOARD') {
    root.route = root.children[0].route;
    root.children = [];
  }
  ```
* **可能錯誤**:`200012` / `200013`(見 §9)

### 5.2 `GET /menu/tree` — 取全 menu tree(BO 角色設定頁)

* **權限**:`SYSTEM:rbac_setting`(僅 Superadmin / Manager 預設有)
* **Request**:無 body / 無 query;header 帶 `token`
* **Success `data`**:同 §5.1 的 `tree` 欄位結構,但內容是**全 8 + 32 個 menu**(不是該 user 持有的子集)。設定頁列出所有可勾選的 perm。
* **可能錯誤**:`200040`、`200012` / `200013`

### 5.3 `GET /role/permissions` — 一次撈全 role 的 grants(batch)

* **權限**:`SYSTEM:rbac_setting`
* **Request**:無
* **Success `data`**:
  ```json
  {
    "1": [1, 2, 3, /* ... 全 32 個 menu_id */],
    "2": [22, 24, 25, 31],
    "3": [1, 2, 3, /* ... 全 32 */],
    "4": [24, 25]
  }
  ```
  Key 為 `roleId`(JSON object key 是 string),Value 為 menu_id 陣列。
* **使用情境**:BO 角色設定頁初始 mount 一次拿完,FE 切 tab 時不需要重新 call,直接用本次結果。

### 5.4 `POST /role/{roleId}/permissions` — 重綁該 role 的 perm

* **權限**:`SYSTEM:rbac_setting`
* **Path param**:`roleId` ∈ {2, 3, 4}(Superadmin=1 不可改)
* **Request body**:
  ```json
  {
    "menuIds": [12, 18, 25]
  }
  ```
  * `menuIds` 為 **Layer 2 / Layer 3 的 menu_id 清單**(送 Layer 1 id 會收 `200024`)
  * 送 `[]` = 清空該 role 全部 grant(合法,代表「無任何權限」)
  * 不接受 `null`,要清空請用 `[]`
  * 重複 id 後端會自動去重,FE 不需自己處理
* **Success `data`**:`null`
* **行為**:儲存後**即時生效**,被影響的 user 下次 request 就走新權限,不需重登。
* **可能錯誤**:
  * `200040` Insufficient permission
  * `200024` Invalid Menu Id(送了 Layer 1 id 或不存在的 menu_id)
  * `200019` Invalid Role Id(送了非 2/3/4 的 roleId)
  * `200012` / `200013` token

---

## 6. 行為改變(既有 endpoint path 不變,但開始 enforce 權限)

### 6.1 所有 admin endpoint 開始 enforce perm

從本 PR 起,任何未授權的 endpoint 呼叫都收 `200040`。FE 一律依 **`/me/menu.pageList`** 決定 sidebar / 入口顯示,**不需要自己 hardcode 哪個 endpoint 對哪個 perm** — 後端是 ground truth,FE 隱藏入口後正常流程不會撞到 403。

### 6.2 `/concurrentCustomerLoad` 補齊(兩條獨立 endpoint)

| Endpoint | 用途 | perm |
|---|---|---|
| `GET /api/jobTrigger/concurrentCustomerLoad?date=dd/MM/yyyy` | 手動觸發 batch job | `SYSTEM:job_trigger` |
| `POST /api/report/concurrentCustomerLoad/search` | 查報表資料 | `REPORTS:concurrent_customer_load_report` |

FE 報表頁用 `search`,Superadmin 手動 trigger 用 `jobTrigger`。

---

## 7. 廢除 / 下線 endpoint

`/user/*` 整個 namespace 下線(含舊 `/user/login`,FE 改用 CRM-BE 登入)。FE 移除所有 `/user/*` 引用。

---

## 8. 業務流程

### 8.1 登入後 bootstrap

```
FE                                      livechat-admin
 |                                            |
 | (1) 已從 CRM-BE 拿到 token                   |
 |                                            |
 | GET /me/menu  (header: token)              |
 |------------------------------------------>|
 |<------------------------------------------|
 | { code:"0", data:{ pageList, apiList, tree } }
 |                                            |
 | (2) 用 pageList 決定 sidebar / route guard   |
 | (3) 進入 SPA 主流程                          |
```

### 8.2 BO 角色設定頁(僅 Superadmin / Manager)

```
FE 設定頁 mount                          livechat-admin
 |                                            |
 | (1) 撈全 menu tree(顯示可勾選的 32 個)        |
 | GET /menu/tree                             |
 |------------------------------------------>|
 |<------------------------------------------|
 | tree                                       |
 |                                            |
 | (2) 一次撈 4 role 當前 grants                |
 | GET /role/permissions                      |
 |------------------------------------------>|
 |<------------------------------------------|
 | { "1":[...], "2":[...], "3":[...], "4":[...] }
 |                                            |
 | (3) 渲染 4 tab,對照 tree 打勾                |
 |                                            |
 | (4) Superadmin 改完按 save                  |
 | POST /role/3/permissions                   |
 | body: { menuIds:[1,5,12,...] }             |
 |------------------------------------------>|
 |<------------------------------------------|
 | { code:"0", data:null }                    |
 |                                            |
 | 被改的 role 名下 user 下次 request 就生效     |
 | (不需要登出重登)                              |
```

### 8.3 缺權限的失敗路徑

```
FE call 某個沒 perm 的 endpoint            livechat-admin
 |------------------------------------------>|
 |<------------------------------------------|
 | HTTP 200                                   |
 | { code:"200040", msg:"Insufficient permission for this operation", data:null }
 |                                            |
 | FE 統一錯誤 handler 顯示 msg                  |
 | (正常流程不該發生,因 FE 已用 pageList 隱藏入口) |
```

---

## 9. 錯誤碼速查(本 ticket 相關)

| code | 含義 | FE 處置 |
|---|---|---|
| `"0"` | 成功 | 讀 `data` |
| `"100001"` | 必填 param 缺 | 檢查 request |
| `"100003"` | JSON 解析失敗 | 檢查 body 格式 |
| `"200012"` | Token 沒帶 | 導回登入 |
| `"200013"` | Token 過期 / 無效 | 導回登入 |
| `"200019"` | Invalid Role Id(POST role 改 perm 時送了非 2/3/4) | 修 FE 邏輯 |
| `"200024"` | Invalid Menu Id(`menuIds` 含 Layer 1 或不存在的 id) | 過濾後重送 |
| `"200040"` | Insufficient permission | 顯示無權訊息;若不該發生則重 call `/me/menu` 同步 |

---

## 10. FE 開發測試小抄

### 切角色測試

用 CRM-BE 給的 4 role 測試帳號,登入後 call `/me/menu` 應對應(預設 grants 未調):

| role | `pageList.length` | 含 `SYSTEM:rbac_setting`? |
|---|---|---|
| Superadmin | 32 | ✅ |
| Manager | 32 | ✅ |
| CSR | 4 | ❌ |
| Agent | 2 | ❌ |

試打一個 role 不該有的 endpoint,預期收 `"200040"`。

### Swagger UI

完整 endpoint + 描述:`http://localhost:11001/admin/swagger-ui/index.html`(免 token)
