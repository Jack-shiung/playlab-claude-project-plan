# FanTan Chip & Bet Amount Rules Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Enforce a 999,999 cap on the FanTan board-cell bet amount input and on chip-amount accumulation, cap custom chips at 5, and display custom chip amounts abbreviated with "K" for thousands (e.g. `123456` → `123K`).

**Architecture:** Add two small pure functions (`clampBetAmount`, `formatChipAmount`) to the existing shared `src/utils/format.js`. Apply them at the UI/state-mutation boundary in three existing FanTan files — no new components, no changes to shared state functions used by the cart (`setFanTanAmount` stays uncapped, per spec).

**Tech Stack:** Vue 3 (`<script setup>`), no test runner or linter configured in this repo (per `CLAUDE.md`) — verification is manual, via the dev server in a browser.

## Global Constraints

- Board-cell bet amount input max: 6 digits, values above `999999` clamp to `999999`.
- This 6-digit cap applies ONLY to the board-cell amount input (`bet-place-fantan-amount.vue`) and to chip-click accumulation (`addFanTanAmount`). It does NOT apply to `bet-cart.vue`'s per-row input, bulk input, or to `setFanTanAmount` — those stay uncapped.
- Custom chips: max 5 addable (on top of the existing 6 fixed presets, which are unaffected). Once 5 custom chips exist, the "+" add button is hidden (not disabled).
- Custom chip amount: integer only (no decimals), max 6 digits, min 1.
- Chip display: amounts `>= 1000` show as `Math.floor(amount / 1000)` + `"K"` (e.g. `1500` → `1K`, `123456` → `123K`); amounts `< 1000` show the raw number unchanged (e.g. `500` → `500`). The chip's underlying value used for betting is always the full number — only the label text is abbreviated.
- Preset chip amounts (`1, 5, 10, 20, 50, 100`) are unaffected by any of the above (all under 1000, no cap risk).

Spec: `docs/superpowers/specs/2026-08-03-fantan-chip-amount-rules-design.md`

---

### Task 1: Add `clampBetAmount` and `formatChipAmount` to `src/utils/format.js`

**Files:**
- Modify: `src/utils/format.js` (append after `formatAmount`, around line 66)

**Interfaces:**
- Produces: `clampBetAmount(value, max = 999999) => number` — floors `value` to an integer and clamps it to `[0, max]`. Non-numeric input treated as `0`.
- Produces: `formatChipAmount(value) => string` — `"XK"` for `value >= 1000` (integer-divided, floored), otherwise `String(value)`.

- [ ] **Step 1: Add the two functions to `src/utils/format.js`**

Insert immediately after the existing `formatAmount` function (after line 66, `}`):

```js
export const clampBetAmount = (value, max = 999999) => {
    const parsed = Math.floor(Number(value) || 0);
    return Math.min(Math.max(parsed, 0), max);
};
export const formatChipAmount = (value) => {
    const amount = Number(value) || 0;
    return amount >= 1000 ? `${Math.floor(amount / 1000)}K` : String(amount);
};
```

- [ ] **Step 2: Manually verify in a scratch REPL-style check**

Run: `node -e "const f=(v,m=999999)=>Math.min(Math.max(Math.floor(Number(v)||0),0),m); console.log(f(1234567), f(500), f(-5), f('abc'))"`
Expected output: `999999 500 0 0`

Run: `node -e "const g=(v)=>{const a=Number(v)||0; return a>=1000?\`\${Math.floor(a/1000)}K\`:String(a)}; console.log(g(123456), g(1500), g(500), g(999999))"`
Expected output: `123K 1K 500 999K`

- [ ] **Step 3: Commit**

```bash
git add src/utils/format.js
git commit -m "feat: add clampBetAmount and formatChipAmount helpers"
```

---

### Task 2: Cap the board-cell bet amount input at 999,999

**Files:**
- Modify: `src/views/game/ph/components/bet-place-fantan-amount.vue`

**Interfaces:**
- Consumes: `clampBetAmount` from `src/utils/format.js` (Task 1).

- [ ] **Step 1: Import `clampBetAmount`**

In the `<script setup>` block, after the existing `import { computed, ref } from "vue";` (line 24), add:

```js
import { clampBetAmount } from "@/utils/format";
```

- [ ] **Step 2: Clamp the value in `handleBlur`**

Replace (lines 55-58):

```js
const handleBlur = () => {
    isFocused.value = false;
    emit("change", Math.max(0, Number(rawDigits.value) || 0));
};
```

with:

```js
const handleBlur = () => {
    isFocused.value = false;
    emit("change", clampBetAmount(rawDigits.value));
};
```

- [ ] **Step 3: Add a `maxlength` guard to the input**

In the `<template>`, on the `<input>` element (around line 7-18), add `maxlength="6"`:

```html
<input
    type="text"
    inputmode="numeric"
    maxlength="6"
    class="fantan-amount__input"
    :size="Math.max(1, displayValue.length)"
    :value="displayValue"
    @click.stop
    @focus="handleFocus"
    @input="handleInput"
    @blur="handleBlur"
    @keydown.enter.stop="handleEnter"
>
```

- [ ] **Step 4: Manually verify with the dev server**

Run: `pnpm dev:ph:tc` (or whichever PH-mode dev script matches your local setup — check `package.json` for the exact PH script name if this one doesn't exist)

In the browser:
1. Navigate to a FanTan game board.
2. Click a board cell amount to place an initial small bet (e.g. tap a preset chip on a cell) so the inline amount editor appears.
3. Click the amount to focus it, type `1234567`, then click elsewhere to blur.
4. Expected: the cell shows `999,999` (comma-formatted via the existing `toLocaleString` display).
5. Confirm you cannot type more than 6 digits into the field at all (the 7th keystroke should not appear).

- [ ] **Step 5: Commit**

```bash
git add src/views/game/ph/components/bet-place-fantan-amount.vue
git commit -m "feat: clamp fantan board-cell bet amount to 999999"
```

---

### Task 3: Cap custom chips at 5 and abbreviate chip amount display with "K"

**Files:**
- Modify: `src/views/game/ph/components/bet-place-fantan.vue`

**Interfaces:**
- Consumes: `clampBetAmount`, `formatChipAmount` from `src/utils/format.js` (Task 1).

- [ ] **Step 1: Import the helpers**

In the `<script setup>` block, after the existing import block (after line 213, `import { portalInject } from '@/views/game/ph/composables/usePortal.js'`), add:

```js
import { clampBetAmount, formatChipAmount } from "@/utils/format";
```

- [ ] **Step 2: Add the custom-chip cap constant**

Immediately after the existing line (around line 268):

```js
const customChips = ref([]);
```

add:

```js
const MAX_CUSTOM_CHIPS = 5;
```

- [ ] **Step 3: Hide the "+" add button once the cap is reached**

In the `<template>`, find the edit-mode button block (around lines 175-182):

```html
<template v-else>
    <button type="button" class="bet-place__fantan-chip-add" @click="addRandomChip">
        +
    </button>
    <button type="button" class="bet-place__fantan-chip-confirm" @click="finishEditingChips">
        {{ t('confirm') }}
    </button>
</template>
```

Replace with:

```html
<template v-else>
    <button
        v-if="customChips.length < MAX_CUSTOM_CHIPS"
        type="button"
        class="bet-place__fantan-chip-add"
        @click="addRandomChip"
    >
        +
    </button>
    <button type="button" class="bet-place__fantan-chip-confirm" @click="finishEditingChips">
        {{ t('confirm') }}
    </button>
</template>
```

- [ ] **Step 4: Guard `addRandomChip` itself (defense in depth against the button being clicked programmatically or via a stale render)**

Replace (around lines 281-285):

```js
const addRandomChip = () => {
    const id = `custom-${nextCustomChipIndex++}`;
    const color = CHIP_COLOR_PALETTE[Math.floor(Math.random() * CHIP_COLOR_PALETTE.length)];
    customChips.value = [...customChips.value, { id, amount: 10, color, removable: true }];
};
```

with:

```js
const addRandomChip = () => {
    if (customChips.value.length >= MAX_CUSTOM_CHIPS) return;

    const id = `custom-${nextCustomChipIndex++}`;
    const color = CHIP_COLOR_PALETTE[Math.floor(Math.random() * CHIP_COLOR_PALETTE.length)];
    customChips.value = [...customChips.value, { id, amount: 10, color, removable: true }];
};
```

- [ ] **Step 5: Restrict chip amount input to 6 digits while typing**

Replace (lines 310-312):

```js
const handleAmountInput = (event) => {
    editingAmountRaw.value = event.target.value.replace(/\D/g, "");
};
```

with:

```js
const handleAmountInput = (event) => {
    editingAmountRaw.value = event.target.value.replace(/\D/g, "").slice(0, 6);
};
```

- [ ] **Step 6: Clamp the committed chip amount to `[1, 999999]`**

Replace (lines 314-322):

```js
const commitChipAmount = () => {
    if (!editingChipId.value) return;

    const amount = Math.max(1, Math.floor(Number(editingAmountRaw.value)) || 0);
    customChips.value = customChips.value.map((chip) => (
        chip.id === editingChipId.value ? { ...chip, amount } : chip
    ));
    editingAmountRaw.value = String(amount);
};
```

with:

```js
const commitChipAmount = () => {
    if (!editingChipId.value) return;

    const amount = clampBetAmount(editingAmountRaw.value, 999999) || 1;
    customChips.value = customChips.value.map((chip) => (
        chip.id === editingChipId.value ? { ...chip, amount } : chip
    ));
    editingAmountRaw.value = String(amount);
};
```

- [ ] **Step 7: Display the abbreviated amount on the chip label**

In the `<template>`, replace (line 151):

```html
<span v-else class="bet-place__fantan-chip-amount">{{ chip.amount }}</span>
```

with:

```html
<span v-else class="bet-place__fantan-chip-amount">{{ formatChipAmount(chip.amount) }}</span>
```

(The `<input>` a few lines above it, shown only in edit mode, keeps binding to `editingAmountRaw` unchanged — it still shows/edits the full raw number, not the abbreviation.)

- [ ] **Step 8: Manually verify with the dev server**

Run: `pnpm dev:ph:tc` (reuse the running dev server from Task 2 if still up)

In the browser, on a FanTan board:
1. Click the pencil icon to enter chip-edit mode.
2. Click "+" 5 times to add 5 custom chips; confirm the "+" button disappears after the 5th, while the 6 original presets (1, 5, 10, 20, 50, 100) are still all present and unchanged.
3. Click one custom chip to edit it, type `1500`, blur (click elsewhere or click the chip again to close the field). Confirm the chip label now reads `1K`.
4. Edit the same chip to `500`. Confirm the label reads `500` (not `0K`).
5. Edit the same chip to `1234567` (should be truncated to 6 digits, i.e. `123456`, while typing — confirm you can't type a 7th digit). Blur. Confirm the label reads `123K`.
6. Try to trigger a 6-digit-plus value directly if possible (e.g. paste `9999999` into the field) and confirm on blur it clamps to `999999` and displays `999K`.
7. Select this chip and tap a board cell — confirm the bet amount placed on the cell is the full number (e.g. `999,999`), not `999`.

- [ ] **Step 9: Commit**

```bash
git add src/views/game/ph/components/bet-place-fantan.vue
git commit -m "feat: cap custom fantan chips at 5 and abbreviate chip amounts with K"
```

---

### Task 4: Clamp chip-click accumulation on board cells to 999,999

**Files:**
- Modify: `src/views/game/ph/composables/useBetPlace.js`

**Interfaces:**
- Consumes: `clampBetAmount` from `src/utils/format.js` (Task 1).
- Note: `setFanTanAmount` (also in this file, used by the cart and the board's direct amount edit) is NOT touched by this task — the cap applies only to the chip-click accumulation path (`addFanTanAmount`).

- [ ] **Step 1: Import `clampBetAmount`**

At the top of the file, after the existing `import { useI18n } from "vue-i18n";` (line 24), add:

```js
import { clampBetAmount } from "@/utils/format";
```

- [ ] **Step 2: Clamp the accumulated amount in `addFanTanAmount`**

Replace (lines 614-623):

```js
const addFanTanAmount = (id, amount) => {
    const increment = Number(amount) || 0;
    if (increment <= 0) return;

    fanTanSelections.value = {
        ...fanTanSelections.value,
        [id]: (fanTanSelections.value[id] || 0) + increment,
    };
    emitSelectionChange();
};
```

with:

```js
const addFanTanAmount = (id, amount) => {
    const increment = Number(amount) || 0;
    if (increment <= 0) return;

    fanTanSelections.value = {
        ...fanTanSelections.value,
        [id]: clampBetAmount((fanTanSelections.value[id] || 0) + increment, 999999),
    };
    emitSelectionChange();
};
```

- [ ] **Step 3: Manually verify with the dev server**

Run: `pnpm dev:ph:tc` (reuse the running dev server if still up)

In the browser, on a FanTan board:
1. Select the `100`-amount preset chip.
2. Click the same board cell repeatedly (more than 10,000 times isn't feasible by hand — instead select a custom chip you edited to `999000` in Task 3's verification, or edit one now) so a single click plus a second click would exceed `999999` (e.g. set a custom chip to `999000`, click a cell once to set it to `999,000`, then click again — `999000 + 999000 = 1,998,000`, which should clamp down to `999,999`).
3. Confirm the cell's displayed amount after the second click reads `999,999`, not a larger number.
4. Confirm the cart (open the bet cart drawer) shows the same `999,999` for that row, and that editing it there via the cart's own input still works without a cap (per Global Constraints, cart inputs stay uncapped) — e.g. type `2000000` in the cart row input for that item and confirm it's accepted as-is (not clamped), proving Task 4's clamp is isolated to the board accumulation path only.

- [ ] **Step 4: Commit**

```bash
git add src/views/game/ph/composables/useBetPlace.js
git commit -m "feat: clamp fantan board cell amount accumulation to 999999"
```

---

## Final Verification

- [ ] Re-run all manual verification steps from Tasks 2-4 in one continuous session to confirm no regressions between tasks (e.g. confirm the cart still shows/edits fantan row amounts uncapped after all four commits are applied, per the earlier bet-cart bulk-amount fix already in this codebase).
- [ ] Confirm `git log --oneline -5` shows the four feature commits plus the earlier docs commit for the spec.
