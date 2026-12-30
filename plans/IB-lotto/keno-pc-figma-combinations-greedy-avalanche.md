# KENO Game — Style-First Implementation (as a PH extra game, like FanTan/FishPrawnCrab)

## Context

JIRA IB-308 asks for a new KENO game with two bet-type variants — **Combinations** (sum/BSOE-style category betting: Big/Small/Exact, Top/Tie/Bottom, Odd/Even, Five Element ranges) and **Pick** (choose N numbers from an 80-number pool, split Top 1-40 / Bottom 41-80, payout tiers Pick 1 through Pick 7). Figma provides PC and H5 layouts for both.

**Corrected architecture** (per user): KENO is not a standalone game/route. It belongs inside the existing PH (Philippines) game module, as a new "extra game" tab — the same mechanism that already adds **FanTan** and **FishPrawnCrab** as selectable game tabs onto real PH lottery periods (`src/constants/ph/gameModel.js`'s `EXTRA_GAMES` list). KENO must follow that exact integration pattern, not live in its own view/route.

This pass is still **style/UI only**: build the visual Combinations/Pick panels matching Figma, with mock odds/config data authored directly (no real `KENO_*` backend `playStyleCode`s exist yet). Real bet-cart/submission wiring is deferred — same maturity level FanTan/FishPrawnCrab had at their "init" commits.

Decisions confirmed with the user:
- Hardcode English text for this pass, **except** the two play-style-group tab labels ("Combinations"/"Pick"), which unavoidably route through the existing `t(group)` i18n lookup shared by every game's group tabs (`ph/index.vue`'s `getPlayStyleGroupLabel`) — add two trivial `en.js` keys for these, nothing else.
- Remove the old, unrelated half-wired "keno" stub (`src/constants/lotteryCategory.js:85`'s `"KENO"` category entry, the `lotteryCode === 'keno'` short-circuit in `src/stores/modules/lottery.js:671-676`, and the KENO-specific mock in `src/stores/modules/mockDats.js`) — it was leftover scaffolding from an abandoned standalone-KENO approach and conflicts with this one.
- Preview path: same as FanTan/FishPrawnCrab today — log in, open a real PH-mode lottery period that falls into the "extra games" fallback branch of `getLottoModel`, no special dev bypass.

## How FanTan/FishPrawnCrab are wired (the pattern KENO follows exactly)

`src/constants/ph/gameModel.js`:
- `fishPrawnCrabGame` (line 318) and `fanTanGame` (line 364) are plain config objects: `{ name, id, resultNumberCount, positionLabels, betOptions: [...], playStyle: { <groupKey>: [...] } }`.
- `EXTRA_GAMES = [fanTanGame, fishPrawnCrabGame]` (line 375); `withExtraGames(model) = [...model, ...EXTRA_GAMES]`.
- `getLottoModel(detail)` (line 513) returns `LOTTO_MODEL_BY_CODE[detail.lotteryCode]` as-is (no extras) for the 4 canonical `PH_2D/3D/4D/6D_LOTTO` codes; every other PH-mode lottery code falls through to one of several heuristic branches (6D regex, 4D playstyle check, explicit `HANOI_*`/`LAOS_LOTTO`/`MAGNUM` list, 2D heuristic, default 3D) — **all of which call `withExtraGames(...)`**, so FanTan + FishPrawnCrab tabs ride along on any non-canonical PH lottery period.
- `attachPlayStyleRates` (line 478) attaches real `betOdd/minBet/maxBet` from `detail.playStyleResList` onto both `game.betOptions` and every `game.playStyle[group]` entry, matched by `id` (via `reParseRateKey`, which strips FanTan's `$`-suffix). If no matching `playStyleCode` exists yet (true for KENO today), options simply keep whatever static fields they were authored with.

`src/views/game/ph/index.vue`:
- `tabs` (line 137) = one tab per `getLottoModel(...)` entry, rendered via `BaseTabs` → sets `selectedTab` → `selectedGame`.
- `playStyleGroups` (line 171) = the keys of `selectedGame.playStyle` (`exact`/`any` for digit games; a single custom key like `fantan`/`fishPrawnCrab`/`bsoe` for the extra games) — rendered via `TabWrapper` bound to `selectedPlayStyleGroup`. **This machinery needs zero changes for KENO** — giving `kenoGame.playStyle = { combinations: [...], pick: [...] }` automatically produces a working "Combinations"/"Pick" tab strip.
- `getPlayStyleGroupLabel(group)` (line 216) calls `t(group)` for any non-exact/position/random group — so `combinations`/`pick` must exist as i18n keys (the one unavoidable i18n touchpoint noted above).
- `isFanTanTab = computed(() => selectedGame.value?.id === "FAN_TAN")` (line 206) suppresses the generic `PlayStyleOptions` pill list + `OddsComponent` (line 27, 32: `v-if="!isFanTanTab"`) because FanTan's custom board fully replaces them. FishPrawnCrab/BSOE do NOT suppress these (they have exactly one auto-selected play-style entry, so the generic pill row just shows/auto-picks that one entry harmlessly).
- `:is-fan-tan="isFanTanTab"` (line 39) is threaded into `BetPlaceComponent` as a plain boolean prop — this is how `isFanTan` becomes available in `useBetPlace.js` (`props.isFanTan`), since FanTan can't be identified by a single `playStyle.id` the way FPC/BSOE can.

`src/views/game/ph/components/bet-place.vue`:
- Template is a `v-if/else-if` chain: `BetPlaceFishPrawnCrab v-if="isFPC"` → `BetPlaceFanTan v-else-if="isFanTan"` → `BetPlaceBSOE v-else-if="isBSOE"` → ...generic digit-lotto branches. Each special component gets `:options="props.betOptions"` (or `positionLabels`/`style` for BSOE) + a selection ref + a toggle/add/set emit — all four values destructured from `useBetPlace(props, emits)` (line 370-433).

`src/views/game/ph/composables/useBetPlace.js`:
- `isFPC = computed(() => Boolean(props.betOptions?.length) && props.playStyle.id === 'FISH_PRAWN_CRAB')` (line 121), `fpcSelections = ref([])` (line 122, plain array of selected option ids), `toggleFPCOption` mutator, `fpcSelectionData` (groups/combinations shape for the cart — not needed for this style pass).
- `isBSOE = computed(() => props.playStyle?.id === "BSOE")` (line 186), `bsoeSelections = ref(createSelections(...))`.
- `isFanTan = computed(() => Boolean(props.isFanTan))` (line 135, driven by the prop, not `playStyle.id`), `fanTanSelections = ref({})` (id → accumulated chip amount, different shape since FanTan is amount-based not toggle-based).
- All of the above (flags, selection refs, mutators) are exposed in the composable's `return { ... }` (line 1381+) for `bet-place.vue` to consume.

## KENO integration plan

### 1. `src/constants/ph/gameModel.js` — register the game

- Add `KENO_COMBINATIONS_OPTIONS` (flat array, sibling to `FANTAN_OPTIONS`): one entry per Combinations button — `Big`, `Exact`, `Small`, `Top`, `Tie`, `Bottom`, `Odds`, `Evens` (wide), `Big & Odd`, `Small & Odd`, `Big & Even`, `Small & Even`, and 5 Five-Element entries (`Gold`/`Wood`/`Water`/`Fire`/`Earth`). Each entry: `{ id: 'KENO_BIG' | 'KENO_FIVE_ELEMENT$GOLD' | ..., name, type: 'regular', betOdd, minBet, maxBet, rangeLabel?, variant?: 'five-element' }` — `id` naming follows FanTan's `BASE$SUFFIX` convention so a future real `playStyleCode` can slot in via `attachPlayStyleRates`/`reParseRateKey` without a rename. Mock `betOdd`/`minBet`/`maxBet` values authored directly (no backend data exists yet); these stay in place until real `playStyleResList` entries for `KENO_*` exist.
- Add `kenoGame`:
  ```js
  const kenoGame = {
      name: "keno",
      id: "KENO",
      resultNumberCount: 0,
      positionLabels: [],
      betOptions: KENO_COMBINATIONS_OPTIONS,
      playStyle: {
          combinations: createPlayStyles({ name: "keno-combinations", id: "KENO_COMBINATIONS", types: ["regular"] }),
          pick: createPlayStyles({ name: "keno-pick", id: "KENO_PICK", types: ["regular"] }),
      },
  };
  ```
- `EXTRA_GAMES = [fanTanGame, fishPrawnCrabGame, kenoGame]` (line 375).
- Pick's number pools, quick-filters, and payout-tier cards (Pick 1-7, variable card count per tier) are **not** naturally "betOptions" (they're number-selection state + a separate payout table, not discrete labeled bet buttons) — keep that display config in the new colocated mock file (§4), imported directly by `BetPlaceKenoPick`, independent of `attachPlayStyleRates` for now. Flag as a follow-up once backend defines real Pick payout-tier codes.

### 2. `src/views/game/ph/index.vue` — wire the new game into existing tab/group machinery

- No changes to `tabs`/`playStyleGroups`/`TabWrapper` — adding `kenoGame` to `EXTRA_GAMES` is sufficient for the "KENO" top tab and its "Combinations"/"Pick" group strip to appear automatically.
- Add `const isKenoTab = computed(() => selectedGame.value?.id === "KENO");` next to `isFanTanTab` (line 206).
- Extend the two `v-if="!isFanTanTab"` guards (lines 27, 32) to `v-if="!isFanTanTab && !isKenoTab"` — KENO's custom panels fully replace the generic play-style pill list + odds display, same reasoning as FanTan.
- Add `:is-keno="isKenoTab"` to `<BetPlaceComponent>` (line 39), alongside `:is-fan-tan="isFanTanTab"`.
- Add `isKenoTab` to the `shouldShowInlineBetSummary`/`shouldShowHiddenBetSummary` exclusions (lines 207-212), same treatment as `isFanTanTab` — KENO's own bottom confirm bar (chips + Bet/s + Total Bet + Cancel/Confirm) is self-contained within its panels, not the generic bet-summary component.
- Add two i18n keys to `src/i18n/locales/en.js` (and stub `th.js`): `combinations: 'Combinations'`, `pick: 'Pick'` — required because `getPlayStyleGroupLabel` always calls `t(group)` for non-exact/position/random groups; this is the one necessary exception to "hardcode English" for this pass.

### 3. `src/views/game/ph/components/bet-place.vue` — dispatch

Add two branches to the existing `v-if/else-if` chain, after `BetPlaceBSOE`:
```html
<BetPlaceKenoCombinations
    v-else-if="isKenoCombinations"
    :options="props.betOptions"
    :selected="kenoCombinationsSelections"
    @toggle="toggleKenoCombinationOption"
/>
<BetPlaceKenoPick
    v-else-if="isKenoPick"
    :selected="kenoPickSelections"
    @toggle="toggleKenoPickNumber"
/>
```
New files (sibling to `bet-place-fantan.vue`/`bet-place-fish-prawn-crab.vue`/`bet-place-bsoe.vue`):
- `src/views/game/ph/components/bet-place-keno-combinations.vue` — renders the bet_area grid (5 rows via `KenoOptionButton`) + five-element row (`KenoFiveElementButton`) + `KenoPayoutRateSection` (6-category tab strip), reading structure/labels from the new `keno/mock.js` and odds from `props.options` (i.e. `kenoGame.betOptions`, matched by id).
- `src/views/game/ph/components/bet-place-keno-pick.vue` — renders `KenoQuickFilterRow` + two `KenoNumberGrid` (Top 1-40 / Bottom 41-80) + `KenoPayoutRateSection` (Pick1-7 tab strip), reading pools/filters/payout tiers entirely from `keno/mock.js` (no real betOptions yet).

Both new dispatch components additionally render `KenoResultBanner` (+ `KenoRoadMap` on desktop) at the top — these are shared between Combinations and Pick per Figma, so either duplicate the two includes in both files (simplest, matches how each `bet-place-*` file today is self-contained) or hoist them one level up into `bet-place.vue` itself, rendered whenever `isKenoCombinations || isKenoPick`. **Recommend hoisting into `bet-place.vue`** to avoid duplicating the same header markup in two files.

### 4. `src/views/game/ph/composables/useBetPlace.js` — state

Add, mirroring `isFPC`/`fpcSelections`/`toggleFPCOption` exactly:
```js
const isKenoCombinations = computed(() => props.playStyle?.id === "KENO_COMBINATIONS");
const isKenoPick = computed(() => props.playStyle?.id === "KENO_PICK");
const kenoCombinationsSelections = ref([]); // array of selected option ids (toggle)
const kenoPickSelections = ref([]);         // array of selected numbers 1-80 (toggle)
const toggleKenoCombinationOption = (id) => { /* push/splice, same shape as toggleFPCOption */ };
const toggleKenoPickNumber = (number) => { /* push/splice */ };
```
Expose all six in the `return { ... }` (alongside `isFPC, fpcSelections, toggleFPCOption`, line ~1392). Selection-data shaping for the cart (`kenoCombinationsSelectionData`, matching `fpcSelectionData`'s `{groups, combinations}` shape) and the `resetSelections`/command-handling forks (lines ~1236-1330 today branch `isFPC`/`isFanTan`/`isBSOE`) are **deferred** — this pass only needs the toggle refs to drive selected/active button styling, not a working bet cart.

### 5. New presentational components — `src/views/game/ph/components/keno/`

Colocated subfolder (KENO-specific building blocks, used only by the two dispatch components above):

| File | Responsibility / key props |
|---|---|
| `option-button.vue` | Combinations grid button: `label`, `rangeLabel?`, `odds`, `totalBet?`, `span(1\|2)`, `selected` — emits `toggle` |
| `five-element-button.vue` | Colored element button: `label`, `icon`, `odds`, `rangeLabel`, `element`, `selected` — emits `toggle` |
| `number-grid.vue` | Generic 8-col pool grid: `title`, `rangeStart`, `rangeEnd`, `selectedNumbers[]` — emits `toggle(number)` |
| `quick-filter-row.vue` | Pick's ~9 filter buttons: `filters[{id,label}]`, `activeFilterId` — emits `select(id)` |
| `payout-rate-card.vue` | `title?` (blank for Pick cards), `rate`, `minBet`, `maxBet` |
| `payout-rate-section.vue` | Wraps its own `TabWrapper` instance (category strip) + list of `payout-rate-card`; `tabs[{id,label}]`, `activeTabId`, `cards[]` |
| `result-banner.vue` | Drawn-number balls (reuses `BaseLotteryNumber`, `src/components/base/lottery-number/index.vue`) + category tag pills |
| `road-map.vue` | Desktop-only, 5 history boards; new component (data-shape-agnostic `{title, rows}[]`), not a reuse of `src/components/chart/trend.vue` (that one is hardwired to PH 2D lotto's hi/lo+even/odd shape) |
| `chip-selector.vue` | Lightweight new chip row (`chips[]`, `modelValue`) — not a reuse of `src/views/game/ph/components/chips-bet.vue`, which is tightly coupled to FanTan's Teleport/portal + per-cell amount-accumulation semantics |
| `bet-confirm-bar.vue` | `totalBet`, `betCount`, `chips`, `activeChipAmount`, emits `cancel`/`confirm` — fixed-bottom on H5 / inline on PC via the shared `isDesktop` convention, same file |
| `mock.js` | Display-only config not part of the bet-options model (see below) |

### 6. `keno/mock.js` shape

```js
export const kenoDisplayMock = {
  period: { drawDate: 'Fri 07/08/26', countdownEndTime: 1754563200000 }, // supplementary; real period/countdown already comes from lotteryStore.lotteryDetail via the existing Header — only used if KENO's banner needs fields the store doesn't already expose
  drawResult: {
    numbers: [3, 17, 22, 29, 41, 55, 60, 68, 72, 80],
    highlightedNumbers: [17, 41, 60],
    categoryTags: ['Bottom', 'Big', 'Odd', 'Evens', 'Earth'],
  },
  roadMap: [
    { id: 'big-small', title: 'Big / Small', rows: [[/* ... */]] },
    { id: 'top-tie-bottom', title: 'Top / Tie / Bottom', rows: [[/* ... */]] },
    { id: 'odds-tie-evens', title: 'Odds / Tie / Evens', rows: [[/* ... */]] },
    { id: 'odd-even', title: 'Odd / Even', rows: [[/* ... */]] },
    { id: 'five-element', title: 'Five Element', rows: [[/* ... */]] },
  ],
  combinationsPayoutRate: {
    categories: [
      { id: 'big-exact-small', label: 'Big, Exact, Small' },
      { id: 'top-tie-bottom', label: 'Top, Tie, Bottom' },
      { id: 'odds-tie-evens', label: 'Odds, Tie, Evens' },
      { id: 'odd-even', label: 'Odd, Even' },
      { id: 'parlay-bsoe', label: 'Parlay BSOE' },
      { id: 'five-element', label: 'Five Element' },
    ],
    cardsByCategory: {
      'big-exact-small': [
        { title: 'Big', rate: 1.98, minBet: 1, maxBet: 5000 },
        { title: 'Exact', rate: 9.5, minBet: 1, maxBet: 5000 },
        { title: 'Small', rate: 1.98, minBet: 1, maxBet: 5000 },
      ],
      // ... one entry per category id above
    },
  },
  pick: {
    quickFilters: [
      { id: 'top', label: 'Top' },
      { id: 'bottom', label: 'Bottom' },
      { id: 'top-even', label: 'Top & Even' },
      // TODO(verify remaining ~6 against Figma node 7637:158353 and siblings before shipping):
      { id: 'top-odd', label: 'Top & Odd' },
      { id: 'bottom-even', label: 'Bottom & Even' },
      { id: 'bottom-odd', label: 'Bottom & Odd' },
      { id: 'big', label: 'Big' },
      { id: 'small', label: 'Small' },
      { id: 'random', label: 'Random' },
    ],
    pools: {
      top: { rangeStart: 1, rangeEnd: 40 },
      bottom: { rangeStart: 41, rangeEnd: 80 },
    },
    payoutRate: {
      tabs: [
        { id: 'pick1', label: 'Pick 1' }, { id: 'pick2', label: 'Pick 2' },
        { id: 'pick3', label: 'Pick 3' }, { id: 'pick4', label: 'Pick 4' },
        { id: 'pick5', label: 'Pick 5' }, { id: 'pick6', label: 'Pick 6' },
        { id: 'pick7', label: 'Pick 7' },
      ],
      // card count per Figma: 1,1,2,3,3,4,5. No per-card title (Figma leaves it blank).
      cardsByTab: {
        pick1: [ { rate: 3.0, minBet: 1, maxBet: 5000 } ],
        pick2: [ { rate: 10.0, minBet: 1, maxBet: 5000 } ],
        pick3: [ { rate: 25.0, minBet: 1, maxBet: 5000 }, { rate: 5.0, minBet: 1, maxBet: 5000 } ],
        // pick4: 3 cards, pick5: 3, pick6: 4, pick7: 5 — same {rate,minBet,maxBet} shape
      },
    },
  },
  chips: [1, 5, 10, 20, 50],
};
```

Note the split: **Combinations button odds/min/max live on `KENO_COMBINATIONS_OPTIONS` in `gameModel.js`** (real bet-options model, future `attachPlayStyleRates` target); **everything else display-only (road map, draw-result banner, five-element/category tab labels, Pick's pools/filters/payout tiers) lives in `keno/mock.js`**.

### 7. Cleanup of the old, conflicting stub

- Remove `"KENO"` from `isPHMode.home` in `src/constants/lotteryCategory.js:85`.
- Remove the `if (query.lotteryCode === 'keno') { ... }` short-circuit in `src/stores/modules/lottery.js:671-676` and the `results.push(mockData)` injection in `loadLotteryCategories()` (line 537).
- Remove the now-unused `mockData` import (line 27) and delete `src/stores/modules/mockDats.js` if nothing else references it.

## Verification

1. `pnpm dev` (PH mode build, e.g. `dev:ph:tc` per CLAUDE.md), log in, open a PH-mode lottery period that falls into `getLottoModel`'s fallback branches (e.g. a Hanoi/Laos/Magnum-coded period, or whatever period FanTan/FishPrawnCrab currently appear on) — confirm a new "keno" tab now appears alongside the digit-lotto/FanTan/FishPrawnCrab tabs.
2. Select the KENO tab; confirm the "Combinations"/"Pick" group strip renders (via the existing `TabWrapper`) with no `PlayStyleOptions`/`OddsComponent` row showing underneath (suppressed like FanTan).
3. Combinations: compare bet_area grid, five-element row, and payout-rate 6-category tab + cards against Figma nodes `7579:150855` (PC) / `8293:144726` (H5) at both breakpoints (resize below 768px).
4. Pick: compare quick-filter row, Top/Bottom number grids, and Pick1-7 payout-rate tab + cards against Figma nodes `7636:155294`/`7642:162474`/`8293:145811` (PC) / `7637:158079` (H5).
5. Click option buttons/numbers and confirm selected/active styling toggles via the new `useBetPlace.js` refs (no cart/backend call expected yet).
6. Confirm the old `"KENO"` home-category tile no longer appears, and `/game?lotteryCode=keno` no longer short-circuits to mock data (falls through to a normal not-found/empty state instead, which is expected since that code path is being removed).
