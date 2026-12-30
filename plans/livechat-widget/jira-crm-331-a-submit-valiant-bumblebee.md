# CRM-318 A. Submit Rating (capture) — Integration Plan

## Context

CRM-318 defines the backend contract for Chat Satisfaction. Section **A** covers how the livechat widget submits a CSAT rating from the customer. The existing `CSATSurvey.vue` component and `handleCSATSubmit` handler are already in place, but the actual submission call is commented out and incorrectly wired to an HTTP endpoint (`/conversations/csat`).

Per the API contract (Paniel's comment on CRM-318), the submission must go over **WebSocket/STOMP**, not HTTP.

---

## What Changes

### 1. `src/constants/websocket.js`

Add the new endpoint and topic:

```js
export const WS_ENDPOINTS = {
  // ... existing ...
  SUBMIT_RATING: "/app/submitRating",
};

export const WS_TOPICS = {
  // ... existing ...
  SUBMIT_RATING: "/user/topic/submitRating",
};
```

### 2. `src/stores/modules/websocket.js`

Add a `submitRating(payload)` action following the same subscribe-then-publish pattern as `startConversation` (line 258):

```js
submitRating(payload) {
  return new Promise((resolve) => {
    const subscription = wsService.subscribe(WS_TOPICS.SUBMIT_RATING, (message) => {
      const response = JSON.parse(message.body);
      subscription.unsubscribe();
      resolve(response);
    });
    wsService.publish(WS_ENDPOINTS.SUBMIT_RATING, payload);
  });
},
```

### 3. `src/components/ChatContent.vue`

- Remove the unused `submitCSAT` import from `@/api/chat` (line 100)
- Import `useWebSocketStore`
- Replace the commented-out body in `handleCSATSubmit` with the WS call
- Map CSATSurvey event fields → API fields: `rating → star`, `comment → feedback`; `reasons` is UI-only and has no backend field, so it is dropped

```js
import { useWebSocketStore } from "@/stores/modules/websocket";
const wsStore = useWebSocketStore();

async function handleCSATSubmit({ rating, comment }) {
  try {
    await wsStore.submitRating({
      conversationId: chatStore.conversationId,
      star: rating,
      feedback: comment || undefined,
    });
  } catch {
    // silent — CSAT failure should not affect the user
  }
}
```

- Remove the two dev-test lines (lines 55–56) and the `csatOpenHandler` function (lines 161–165) which were scaffolding only.

---

## Field Mapping

| CSATSurvey emit | API field | Notes |
|---|---|---|
| `rating` | `star` | integer 1–5 |
| `comment` | `feedback` | optional, trim empty string to `undefined` |
| `reasons` | _(dropped)_ | UI-only chips, no backend field |
| _(from store)_ | `conversationId` | `chatStore.conversationId` |

Error codes from BE: `300001` not found · `300014` not closed · `300017` invalid star · `300018` not your conversation — all swallowed silently (CSAT failure must not disrupt the user).

---

## Verification

1. Run `npm run dev` and open the widget
2. Start a conversation and have it resolved (or use `chatStore.setConversationStatus('RESOLVED')` in devtools)
3. The CSAT survey should appear — select a star rating and submit
4. In the browser Network/WS panel, confirm a STOMP frame is sent to `/app/submitRating` with `{ conversationId, star, feedback }`
5. Confirm the subscription on `/user/topic/submitRating` receives `{ "code": "0", "message": "success", "data": <conversationId> }`
6. No error should be visible to the user regardless of BE response
