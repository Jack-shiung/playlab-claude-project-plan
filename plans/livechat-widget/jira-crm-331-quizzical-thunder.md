# CRM-331: CSAT Survey — Chat Widget

## Context

When a live chat session is closed by an agent, the customer should be presented with a Customer Satisfaction (CSAT) survey inside the widget. This replaces the dead state of an ended conversation with an opportunity to capture feedback. The design is provided via the `Chat Widget - CSAT.html` prototype and shows an emoji-face rating system (1–5), contextual reason chips, an optional comment textarea, a submit button, and a thank-you / skip state.

---

## Design Spec (from HTML prototype)

**Survey card appears after:** a system message "Chat is closed by [agent]" is received (i.e. `conversationStatus === 'RESOLVED'`)

**Rating:** 5 emoji faces — Awful / Poor / Okay / Good / Great (1–5)

**Reason chips (contextual):**
- Rating ≤ 3 (low): "Took too long", "Issue not resolved", "Hard to understand", "Agent unhelpful"
- Rating ≥ 4 (high): "Fast response", "Friendly agent", "Problem solved", "Clear answers"

**After selecting a rating:** reason chips slide in + comment textarea + Submit button appear

**Submit → Thank-you state:** checkmark, "Thanks for your feedback!", emoji dot score row

**Skip → minimal end state:** "Chat ended" text

**Input disabled** while survey is shown (`composer.disabled`)

---

## Implementation Plan

### 1. New Component: `src/components/CSATSurvey.vue`

Single-file component that owns the entire survey + thank-you/skip states internally.

**Props:**
- `agentName: String` — shown in the subtitle ("Your chat with **[name]** just ended")

**Emits:**
- `submit` — `{ rating, reasons, comment }`
- `skip`

**Internal state:**
- `rating` (0 = none selected)
- `selectedReasons` (Set)
- `comment`
- `submitted` / `skipped` booleans

**Template structure** (mirroring the HTML prototype):
```
.cw-csat
  .cw-csat-card  (or .cw-csat-thanks when submitted/skipped)
    header text
    .cw-csat-faces  — 5 face buttons with SVG emoji
    .cw-csat-reasons  (animated show/hide)
    textarea.cw-csat-comment  (animated show/hide)
    button.cw-csat-submit  (animated show/hide)
    button.cw-csat-skip
```

**Styling:** scoped CSS using the project's existing CSS variable conventions (`--cw-*`). Adapt the prototype's dark-indigo color palette to use `--cw-primary-color`, `--cw-text-secondary`, `--cw-border-color`, etc. for light/dark theme compatibility. The face emoji colors can remain as inline values since they are semantic (red→green→purple gradient).

**Animations:** CSS `max-height` / `opacity` transitions matching the prototype (same technique used by `.reasons` and `.csat-comment` in the HTML).

---

### 2. Integrate into `src/components/ChatContent.vue`

The CSAT card should appear **below all messages**, rendered when `isConversationResolved` is true and the survey has not yet been submitted/skipped.

**Changes:**
- Import `CSATSurvey`
- Add a local `csatDismissed` ref (reset on each new conversation)
- Render `<CSATSurvey>` after the messages container when `isConversationResolved && !csatDismissed`
- On `@submit` / `@skip`: set `csatDismissed = true`, call the API (submit only)
- Pass `agentName` from the chat store (see step 3)

The `MessageInput` already receives `:conversation-resolved="isConversationResolved"` — no change needed there since the input is already disabled on resolve.

---

### 3. Expose Agent Name from `src/stores/modules/chat.js`

The store already has `agentIds`. We need the **display name** of the agent who closed the chat.

Add to chat store state:
```js
agentName: null,    // e.g. "Low xx"
```

Add setter action:
```js
setAgentName(name) { this.agentName = name; }
```

Subscribe to the relevant WebSocket event (check `websocket.js` for agent-name payloads on `CONVERSATION_STATUS_UPDATED` or a dedicated agent-info event) and call `setAgentName`.

If agent name is not available from the WS payload, fall back to a generic string or leave blank — the subtitle can omit the name.

---

### 4. New API call: `src/api/chat.js`

Add a CSAT submission endpoint:
```js
export function submitCSAT(payload) {
  // payload: { conversationId, rating, reasons, comment }
  return api.post("/conversations/csat", payload);
}
```

Confirm the actual endpoint path with backend; adjust if needed.

---

### 5. Composable logic: inline in `ChatContent.vue` (no new composable needed)

The logic is simple enough to live inline:
```js
const csatDismissed = ref(false);

// reset when conversation restarts
watch(() => chatStore.conversationStarted, (v) => { if (v) csatDismissed.value = false; });

const handleCSATSubmit = async ({ rating, reasons, comment }) => {
  csatDismissed.value = true;
  try {
    await submitCSAT({ conversationId: chatStore.conversationId, rating, reasons, comment });
  } catch (e) {
    // silent failure — CSAT submission should never block the user
  }
};
const handleCSATSkip = () => { csatDismissed.value = true; };
```

---

### 6. i18n: `src/i18n/[locale]/index.js` (all 17 locales)

Add a `csat` key block to **every locale file** (en first, then translate for others):

```js
csat: {
  title: "How was your support experience?",
  subtitle: "Your chat with {agent} just ended. Rate your satisfaction.",
  subtitleNoAgent: "Your chat just ended. Rate your satisfaction.",
  faces: {
    awful: "Awful",
    poor: "Poor",
    okay: "Okay",
    good: "Good",
    great: "Great",
  },
  reasons: {
    tooLong: "Took too long",
    notResolved: "Issue not resolved",
    hardToUnderstand: "Hard to understand",
    agentUnhelpful: "Agent unhelpful",
    fastResponse: "Fast response",
    friendlyAgent: "Friendly agent",
    problemSolved: "Problem solved",
    clearAnswers: "Clear answers",
  },
  commentPlaceholder: "Tell us more (optional)",
  submit: "Submit feedback",
  skip: "No thanks",
  thanks: {
    title: "Thanks for your feedback!",
    body: "You rated this chat {rating}. It helps us improve our support.",
    chatEnded: "Chat ended",
    chatEndedBody: "Thanks for contacting us. You can start a new chat any time.",
  },
},
```

For non-English locales: provide best-effort translations (use existing locale patterns). The Chinese, Thai, and other locales already have patterns to follow.

---

## Files to Create / Modify

| Action | File |
|--------|------|
| **Create** | `src/components/CSATSurvey.vue` |
| **Modify** | `src/components/ChatContent.vue` — import + render CSATSurvey, add dismiss logic |
| **Modify** | `src/stores/modules/chat.js` — add `agentName` state + setter |
| **Modify** | `src/api/chat.js` — add `submitCSAT()` |
| **Modify** | `src/i18n/en/index.js` (+ all 16 other locales) — add `csat` keys |

---

## Verification

1. **Dev server:** `pnpm dev` → open demo page
2. **Replay flow:** Click "Replay conversation" button — conversation plays through, ends with "Chat is closed by Low xx", then the CSAT card animates in
3. **Jump to survey:** Click "Jump to survey" button — CSAT card appears immediately with disabled composer
4. **Select rating:** Tap each face — correct one highlights, dimming others; reasons chips slide in; comment + submit button appear
5. **Submit:** Click "Submit feedback" — thank-you state renders with score dots; browser console shows `{ rating, reasons, comment }`; API call fires to `/conversations/csat`
6. **Skip:** Click "No thanks" — card collapses to "Chat ended" text
7. **Dark mode:** Verify CSS variables render correctly in dark theme
8. **i18n:** Switch locale in demo — survey text updates accordingly
