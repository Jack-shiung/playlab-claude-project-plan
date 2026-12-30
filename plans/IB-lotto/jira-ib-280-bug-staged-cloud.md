# IB-280 — Validate Exact 3D/4D "Single" bet numbers before ticket creation

## Context

Jira **IB-280** ([QA] Bug_PH_玩法相關EXACT（Exact 3D 4D）上傳txt.檔案沒有依照投注號碼去判斷建立ticket, assigned to Jack, status In Progress):

- QA typed/uploaded `01 02` while betting **3D** (digitCount = 3) and got a fabricated bet `010` instead of a rejection.
- Worse (comment 7/4): pasting **Advance**-mode-formatted text (`num@amount` syntax) while the UI was on **Normal** mode produced garbage bets (`0102 3031 1010 2302`) instead of being rejected.
- QA's expectation: every play style must validate that typed/uploaded numbers match the play style's digit format **before** a ticket is created — malformed content must never be silently reshaped into a fabricated bet number.

This is a real-money betting flow, so silently betting a different/smaller set of numbers than what the user actually typed is a trust and support-ticket risk, not just a cosmetic bug.

I read the live source directly (branch `feature/exact_single`, most recent relevant commit `99b6cc4 feat: add single play style`) and traced both repro cases against the current code:

- The **whitespace-crossing** part of the original repro is already fixed on this branch — `parseStandardSingleBets` already splits on `\s,;` into tokens before extracting digits, so `"01 02"` in 3D already becomes two rejected tokens today, not `"010"`.
- The **real remaining defect** is in `src/views/game/ph/composables/useBetPlace.js`'s `parseStandardSingleBets` (lines 274-293):

```js
const numbers = tokens.flatMap((token) => {
    const digits = token.match(/\d/g) || [];
    if (!digits.length || digits.length % digitCount !== 0) return [];   // <-- allows MULTIPLES of digitCount
    const items = [];
    for (let index = 0; index < digits.length; index += digitCount) {    // <-- silently chunks one token into N bets
        items.push(createSingleItem(digits.slice(index, index + digitCount).join("")));
    }
    return items;
});
```

  The documented input format (`src/i18n/locales/en.js` lines 207-217, e.g. `single-bet-placeholder-4d`) only ever shows ONE number per whitespace/comma/semicolon-separated token, optionally with `+`/`.` as **within-number** digit separators (`1+2+3+4` = one 4-digit number). There is no documented way to type multiple concatenated numbers in a single token with no inter-number separator. So `digits.length % digitCount !== 0` (allow multiples, chunk them) is an undocumented, ambiguous behavior — it's the same class of "guess number boundaries from an undifferentiated digit run" behavior the ticket is about, just narrower in scope than the original whitespace-crossing bug.
- The second (and bigger) gap: **invalid tokens are silently dropped everywhere**, with zero user-facing feedback and no submit-time guard. Example: pasting `"0102 3031@1\n0102 3031@2"` into **Normal** mode today tokenizes to `["0102", "3031@1", "0102", "3031@2"]`; `"0102"` passes (valid 4-digit token) and gets added twice (deduped to one), while `"3031@1"` / `"3031@2"` (5 digits each, since `@1`/`@2`'s digit is captured too) get silently rejected. No garbage number is created anymore, but the user has no idea 2 of their 4 intended entries were dropped, and nothing stops them from confirming a ticket that only reflects half of what they pasted.
- Confirmed via `grep -rln "parseStandardSingleBets\|parseAdvanceSingleBets\|isSinglePlayStyle" src` that this logic lives in exactly one place, shared by PH and non-PH lotteries alike (non-PH normalizes play styles from the same PH `gameModel.js`/component tree) — so one fix location covers all lotteries.
- `parseResultNumberPairSingleBets` (lines 243-273, the narrow 2-digit "result-number pair" case, e.g. lucky-number pairs 01-31) uses a different, already-safe implementation (`value.match(/\d+/g)` — any non-digit char naturally breaks a digit run) and has legitimate single-digit zero-padding semantics via `isValidResultNumber`. It is **not** part of QA's repro and is explicitly out of scope for this fix.

## Approach

1. Make `parseStandardSingleBets` strict: each token must have **exactly** `digitCount` digits, not a multiple of it. No more silent per-token chunking.
2. Track how many tokens/entries were rejected, and surface that to the user inline near the textarea (reusing the existing i18n/message conventions already in this codebase — no new UI pattern invented).
3. Block order submission when any invalid entries are present (matching QA's "must validate before creating a ticket" wording, and consistent with the existing `pls-add-1-number` / `bet-amount-greater-0` guards in `submitPhBet`).
4. Thread the invalid-count through the **existing** data flow (`singleSelectionData` → `change` event → `betSelection` → `currentBetCartSelection` → `submitPhBet`) rather than introducing new ref/expose plumbing — `bet-place.vue` currently has no `defineExpose`, and `index.vue` already receives everything it needs via the `@change="handleBetPlaceChange"` event payload, so extending that payload is the path of least resistance.

## File-by-file changes

### 1. `src/views/game/ph/composables/useBetPlace.js`

- **`parseStandardSingleBets` (lines 274-293)**: change the guard to `digits.length !== digitCount` (reject any token that isn't exactly `digitCount` digits) and drop the chunking `for` loop — a valid token now yields exactly one item.
- **Add `findInvalidStandardTokens(value)`**: mirrors the same `.split(/[\s,;]+/)` tokenization, returns the tokens whose digit count `!== digitCount` (this is the "what got rejected" counterpart to `parseStandardSingleBets`).
- **Add `singleInvalidCount` computed**:
  - Skip entirely (return `0`) when `isResultNumberSinglePlayStyle.value` is true (out of scope, see Context).
  - Normal mode: `findInvalidStandardTokens(singleBetText.value).length`.
  - Advance mode: needs to catch two categories of malformed content:
    a. Segments that DID match `/([^@\n]+)@(\d+)/g` but whose `betText` contains invalid tokens (reuse `findInvalidStandardTokens(betText)`).
    b. Raw content that never matched the `token@amount` pattern at all — this is exactly the "Normal-format or garbled text pasted while in Advance mode" case. Simplest robust way: after collecting all matched `[fullMatch]` strings from the same `pattern.exec` loop already in `parseAdvanceSingleBets`, strip them out of the raw value and check if any non-whitespace characters remain; if so count as at least 1 invalid entry.
- **`singleSelectionData` (lines 339-360)**: add `invalidCount: singleInvalidCount.value` to the returned object, alongside `groups`/`combinations`.
- **Export `singleInvalidCount`** from the composable's return statement, next to the other single-bet-related exports (`singleBetText`, `singleInputMode`, `singleBetPlaceholderKey`, etc.).

### 2. `src/views/game/ph/components/bet-place.vue` (~lines 201-213, ~line 392 destructure)

- Destructure `singleInvalidCount` from the `useBetPlace(props, emits)` call.
- Pass `:invalid-count="singleInvalidCount"` into `<SingleBetInput>`.

### 3. `src/views/game/ph/components/single-bet-input.vue`

- Add `invalidCount` prop (`Number`, default `0`).
- Render a small inline warning when `invalidCount > 0`, e.g. under the mode-tabs or note box:
  ```html
  <p v-if="invalidCount > 0" class="bet-place__single-warning">
      {{ $t('single-bet-invalid-count-warning', [invalidCount]) }}
  </p>
  ```
- Add matching `.bet-place__single-warning` style in the existing `<style scoped>` block, following the existing `.bet-place__single-*` naming/spacing conventions (e.g. small red/orange text, no existing alert-color token was found in this component so pick a sensible accent like `#e5484d`).

### 4. `src/views/game/ph/index.vue`

- **`createCartSelectionFromBetSelection` (lines 320-340)**: this function currently rebuilds the cart object field-by-field and does NOT pass through arbitrary extra fields from `selectionData` — so `invalidCount` must be explicitly propagated:
  ```js
  return {
    groups: selectionData.groups || [],
    combinations: (...),
    invalidCount: selectionData.invalidCount || 0,
  };
  ```
- **`submitPhBet` (line 673+)**: add a guard **before** the existing `if (!betList.length)` check (so an all-invalid paste gets the specific message, not the generic "add at least 1 number" one):
  ```js
  const invalidCount = payload?.invalidCount ?? currentBetCartSelection.value.invalidCount ?? 0;
  if (invalidCount > 0) {
    message.error(t("single-bet-invalid-entries", [invalidCount]));
    return;
  }
  ```
  This reuses the exact same `message.error(t(key, [args]))` pattern already used at line 659 (`isCloseNumber`) and elsewhere in this function.

### 5. `src/i18n/locales/en.js` and `src/i18n/locales/th.js`

Add two new keys near the existing `pls-add-1-number` key (en.js:270, th.js:264), using the `{0}` positional-interpolation convention already used by `isCloseNumber` (en.js:491, th.js:541):

- `'single-bet-invalid-count-warning'`: e.g. `"{0} number(s) are in an invalid format and were not added."`
- `'single-bet-invalid-entries'`: e.g. `"Please fix {0} invalid number(s) before confirming."`

(Provide accurate Thai translations for both, matching the tone of the existing `th.js` entries.)

## Explicitly out of scope

- `parseResultNumberPairSingleBets` (2-digit result-number-pair case) — different, already-safe parsing and legitimate padding semantics; not part of QA's reported repro.
- Any change to `betPlace/state.js` snapshot/restore — `singleInvalidCount` is a pure computed derived from already-persisted `singleBetText`/`singleInputMode`, nothing new to persist.
- The shape of the `change` event's `combinations`/`groups` arrays — unchanged; only a new `invalidCount` field is added alongside them.

## Verification (manual, in the running dev server)

1. Select Exact 3D → Single → Normal, type `01 02`. Expect: 0 valid numbers shown, invalid-count warning appears, Confirm blocked with the new error message.
2. Paste `"0102 3031@1\n0102 3031@2"` into Normal mode for 4D. Expect: no garbled numbers (no `1010`/`2303`-style output), invalid-count warning reflects the malformed entries, Confirm blocked.
3. Type `"1234 5678"` in 4D Normal mode. Expect: exactly 2 valid numbers, no warning, Confirm proceeds normally (regression check).
4. Advance mode `"12 34@1"` (2D) and `"1234 5678@1"` (4D) — shared-amount-across-multiple-numbers behavior unchanged, no warning (regression check for the documented Advance format).
5. Upload a `.txt` file containing an 8-digit run with no separator for a 4D game (e.g. `12345678`) — expect it is no longer silently auto-chunked into two numbers; it's flagged invalid and blocks submission.
6. Confirm the 2-digit result-number-pair game flow (`isResultNumberSinglePlayStyle`) is completely unaffected (same behavior before/after).
