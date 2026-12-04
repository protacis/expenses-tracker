# Expenses App — Changelog

All notable changes to this project are documented here.
Format: `[vX.Y.Z] YYYY-MM-DD — Description`

---

## [v3.7.1] 2026-12-04 — Tapping a row no longer opens Edit

### Changes
- A tap on a List row now shows **Edit · Repeat today · Delete** under it, so a stray touch changes nothing. A second tap closes them; only one row is open at a time. Swipes work as before.

---

## [v3.7.0] 2026-12-04 — New List, Stats and Settings; repeat expenses

### Features
- **Repeat an expense:** recent ones appear above the amount in Add; a List row can be swiped right; Edit has "Repeat today". All open Add filled in, dated today.
- **Category from store:** typing a store used before picks its category (or suggests it if you already chose one).
- **Compared with last month:** Stats shows what went up and down per category (same days for the running month).
- **Without fixed costs:** a Stats switch that leaves out entries matching Settings → Recurring.

### Changes
- **List:** the total counts only what is dated up to today; later entries are listed faded under "Upcoming". Tap a row to edit, swipe left to delete. Filters sit behind one button.
- **Stats:** tabs for Categories, People, Stores & tags; share bars replace the donut; upcoming entries are not counted.
- **Settings:** line icons, grouped into Money, Family and App.
- The "+" button is shown on every tab.

### Fixes
- Between midnight and 04:00 (UTC+4) "today" resolved to yesterday, because it was taken from UTC.
- Adding from Stats now refreshes the figures straight away.

---

## [v3.6.0] 2026-12-04 — New Home layout and app icon

### Changes
- **Home redesign:** the monthly total is a large accent card that now includes the budget bar (% used, amount left or over) and the comparison with last month. The separate Budget tile is gone.
- "Per day" and "Upcoming" are two small cards under it; top categories are rows with a tinted icon square and a thin bar.
- Flat cards, sentence-case labels, line icons for edit and notifications, accent-coloured charts.
- **Bottom menu:** the "+" button sits in the centre (still shown on Home and List only).
- **New app icon** (wallet), with PNG versions for phone home screens.

---

## [v3.5.4] 2026-12-04 — Home counts only what has been spent so far

### Fixes
- **"Total spent" included future-dated expenses.** Home now counts as spent only entries dated up to today (total, budget, count, top categories, biggest expense, spent together). Later-dated entries appear under the total as "+ X upcoming (n)" and join the totals when their date arrives.
- The vs-last-month badge now also shows the previous month's amount for the same days, so the comparison can be checked.

---

## [v3.5.3] 2026-10-22 — Fix: "Add this month" on pending recurring did nothing

### Fixes
- **Recurring pending → Review → "Add this month" / "Skip" silently did nothing.** Recurring expenses saved through the app don't store their own `id` in Firebase (it's the push key), so after a reload the pending list had no ids and the buttons called `addPendingRecurring('undefined')`, which returned without doing anything. Ids are now taken from the Firebase key when the recurring list is loaded. (The demo family hid this because its seeded recurring records carry an explicit `id`.)

---

## [v3.5.2] 2026-08-15 — Monthly pace chart: cumulative comparison + projection

### New features
- **"Monthly pace" chart on Home** — a new tile next to Daily spend, showing this month's *cumulative* spend against last month's full cumulative line, plus a dashed projection continuing from today's run-rate through the rest of the month. Follows the same show/hide and reorder rules as the other Home tiles
- The projection's run-rate excludes the single largest expense so far (e.g. rent) — otherwise a one-off bill inflates the projected trend for every remaining day of the month

---

## [v3.5.1] 2026-08-11 — Show converted amount on foreign-currency rows

### Fixes
- **Day totals looked wrong when a day mixed currencies.** The per-day total is converted into the family's basic currency, but each row was printed in its own currency — so a day with, say, AED 94 + €36 showed rows adding to "130" above a total of AED 246.68. Nothing was miscalculated; the numbers just couldn't be seen to add up. Rows in a currency other than the basic one now show the converted value underneath (`≈ AED 152.68`), so the day total visibly matches its rows.

---

## [v3.5.0] 2026-08-02 — Daily spend chart: last-month comparison + real axes

### Changes
- **The daily spend chart now overlays last month as a dashed line**, so you can see at a glance whether a day ran higher or lower than the same day a month ago. A small legend above the chart names both months
- **Both months are plotted across the full width of the current month** — the current month's line stops at today (with a dot marking it), last month runs the whole way as the reference
- **Readable axes** — the day axis is labelled at the 1st, mid-month and last day; the amount axis shows three rounded ticks (e.g. `2.0k`). Taller chart (132px) and a tooltip that lists both months for the day you touch
- **The chart no longer disappears at the start of a month.** It used to be hidden until day 2 (a single point draws no line); now it shows as soon as either month has any spending, so the dashed reference is there from day 1

---

## [v3.4.0] 2026-08-01 — Customisable Home (drag to reorder, hide tiles)

### New features
- **Edit mode on Home** — a ✏️ button next to the bell puts the Home screen into edit mode, exactly like rearranging app icons on a phone: the tiles wiggle, you **drag them to reorder**, and a red × on each one hides it
- **Hidden tiles tray** — hidden tiles collect in a tray under the grid during edit mode; tap one to bring it back
- **Saved per family member** — each person's layout is stored on their own user record in Firebase, so it follows them across devices and doesn't affect anyone else. Tap Done (or just leave the Home tab) to save
- Tiles added in future versions appear automatically rather than being hidden by an older saved layout

---

## [v3.3.1] 2026-08-01 — Home tile layout tweaks

### Changes
- **Avg / day and expense count are now their own tile**, sitting next to Budget (where Top category used to be), instead of being tucked into the corner of the total tile
- **Top category moved down** next to Biggest expense
- **The eye toggle now sits right next to the total amount** instead of beside the small label, so it's easier to hit — and with the corner stats gone, the total itself is rendered larger

---

## [v3.3.0] 2026-08-01 — Hide amounts (privacy eye toggle)

### New features
- **Privacy toggle on Home** — a small eye button next to "Total spent" blurs every amount on the Home screen (total, secondary currency, avg/day, top categories, biggest expense, spent together, recurring, and the daily-spend chart), the way banking apps hide your balance. Tap again to reveal
- The preference is **saved per family member, per device**, so if you turn it on it stays on the next time you open the app — the amounts are already blurred as the screen appears, rather than flashing first

---

## [v3.2.0] 2026-08-01 — Tips tracking, Home bento redesign, Report tab removed

### New features
- **Tip tracking** — an optional "Add tip" button sits right under the amount on both the Add screen and the Edit sheet; tapping it swaps the button for a tip field in the same spot. On Add it uses the same custom numpad (tap between the amount and tip fields to switch which one you're typing into — no device keyboard involved). Shows the running total at the same size as the main amount, plus what % of the bill the tip is, live as you type. The tip is folded into the expense's amount (so category/store/budget totals include it), while remaining visible on its own in Stats. Leaving the tip amount blank does not mark the expense as tipped
- **Stats: Tips card** — total tips for the period, and what % of the *tipped expenses' own total* was tip (not % of all spending)
- Editing an expense with a tip decomposes it back into base + tip so you can adjust either independently

### Redesign
- **Home rebuilt as a bento grid**, matching the old Report tab's tile design: total spent (with avg/day and expense count tucked into the same tile, secondary currency on its own line), budget ring, top-category ring, top 3 categories with bars sized by share of total spend, a daily-spend chart with a value axis, biggest expense and spent-together (as a two-tone gauge showing each person's share) as small side-by-side tiles, and recurring pending
- **Report tab removed** — everything useful from it now lives on Home, so the tab (and its dedicated bento/insights code) was deleted

### Fixes
- **Future-dated expenses no longer skew "vs last month" and "avg / day"** — an expense entered ahead of time (e.g. rent dated the 15th) was counted in this month's total from the moment it was saved, while the previous month was correctly compared only up to today's date. Early in a month that made the comparison wildly wrong (e.g. "↑ 7500% vs last month" on the 1st). Both figures now only count expenses dated up to today; the headline total, budget and category shares still include everything committed for the month

---

## [v3.1.0] 2026-07-19 — FAB-based Add flow, category management, split-edit fix

### Redesign
- **Add moved off the tab bar** — replaced with a floating "+" button above the tab bar; opens a full-screen, 2-step Add flow with no scrolling on either step
- **Step 1: Amount** — dedicated custom numpad (always visible, no device keyboard), Continue to proceed
- **Step 2: Category + details** — category chips sorted by usage frequency (swipe to see more), plus who paid / description / store / tags / date in compact single-line fields, ending in Save
- **Home: removed the Quick Add category shortcuts** — kept only the single "＋ Add Expense" button, later removed entirely once the FAB took over (see below)
- **FAB only on Home/List** — the floating "+" button is hidden on Stats, Report and Settings, where adding an expense isn't the primary action
- **Swipe between tabs** — swiping left/right anywhere on a screen (except charts, horizontal chip rows, inputs, or while a modal is open) moves to the next/previous tab in the bar, mirroring the tap animation
- **Home rebuilt as a bento grid**, matching the Report tab's tile design: total spent (with avg/day and expense count tucked into the same tile), budget ring, top-category ring, top categories with bars, and recurring pending — replacing the old stacked list-card layout

### New features
- **Settings: delete any category** — previously only custom categories could be deleted; now every category except "Other" can be removed. Existing expenses in a deleted category simply display as "Other" (nothing is lost)

### Fixes
- **Edit split validation** — editing a split expense no longer silently saves a mismatched split; now requires at least 2 selected people and the split total to match the expense amount, matching the Add flow

---

## [v3.0.0] 2026-07-19 — Store & tags, By store/tag reports, new icons, tab motion

### New features
- **Store field** — every expense can record where it was bought (Add/Edit), with a custom styled autocomplete dropdown of past stores (keyboard + tap, replacing the native browser datalist popup)
- **Tags field** — free-form hashtags per expense (e.g. `#brunch with friends`), chip-style entry with Enter/comma to add, autocomplete of past tags, duplicates ignored; shown as chips on List rows
- **List: tag filter** — a chip row of every tag used in the current period; tap to filter, search also matches store and tags
- **Stats: "By store" and "By tag" breakdowns** — split-aware, sorted by amount, in both Month and Year modes
- **Add screen: top 5 categories by usage** — the category grid shows your 5 most-used categories first, with a "More"/"Less" toggle for the rest (auto-includes the currently selected category even if not in the top 5)

### Redesign
- **New tab bar icons** — replaced emoji with line-style SVG icons that switch to a filled variant on the active tab, plus a spring bounce animation on every tap
- **Tab switch motion** — screens slide in horizontally (iOS-style) in the direction of travel through the tab order

---

## [v2.9.2] 2026-07-15 — Fix: Stats "by person" filter now split-aware

### Fixes
- **Stats person filter counted full split amounts** — filtering Stats by a person showed the full amount of every shared expense they participated in (including the other people's shares) in the total, pie chart, category breakdown, by-person list, and monthly trend. Now split expenses are reduced to just the selected person's share, so the numbers reflect what that person actually spent.

---

## [v2.9.1] 2026-07-12 — Report tab redesign (sparkline, rings, insights)

### Improvements
- **Modernised Report tab** — iPhone-style bento tiles with rounded corners, soft shadows, tabular-numeric values and uppercase labels.
- **Daily-spend sparkline** in the total-spent tile — pink gradient area chart of each day's spending, with a "Daily spend" caption, month/day axis labels at each end, and a working tooltip showing the date and that day's total on tap/hover.
- **Progress rings** — the budget % and top-category tiles now use conic-gradient rings (colour shifts green→amber→red as budget fills) instead of plain numbers.
- **Insights section** — up to 4 auto-generated cards below the grid: spend vs last month, top category share, budget pace projection (on track / over), amount spent together, and biggest expense. All computed from the current month's data.

---

## [v2.9.0] 2026-07-12 — New Report tab (bento-style dashboard)

### New features
- **Report tab** — new tab (🧩) alongside Stats, styled as an Apple-style "bento grid" of tiles instead of lists/charts. Shows current month's total spend + trend vs last month, budget %, top category, avg/day, expense count, "spent together" total (if any split expenses), biggest single expense, and a by-person mini breakdown with bars. Fixed layout for now — Stats tab is unchanged; per-user customization of which tiles appear is a possible follow-up.

---

## [v2.8.0] 2026-07-05 — List Month/Year/Custom periods, search across periods

### New features
- **List period toggle** — Month / Year / Custom, same pattern as Stats. Year merges the whole year; Custom shows From/To date pickers spanning any range across months or years
- **Search now works across the selected period** — e.g. search "Carrefour" while in Year mode finds every matching expense across the whole year, not just the current month. Category/person filters and the Together filter work the same way across all three periods

### Fixes
- `openEditModal` looked up the tapped expense in a cache that only ever held the current month — harmless while List was always month-scoped, but wrong once Year/Custom can show items from other months. Now resolves correctly regardless of period.

---

## [v2.7.0] 2026-07-05 — Compact List with per-day totals, Stats filters, keyboard fix

### New features
- **List per-day totals** — each day group shows its total next to the date
- **Stats filters** — category + person filter chips, same as List; persists across Month/Year toggle so you can e.g. see this year's total spend on a single category or person
- **List is more compact** — tighter spacing across the budget card, chips and expense rows; per-person/Together summary chips restacked (name over amount) so they no longer wrap or truncate

### Fixes
- Bottom tab bar no longer floats oddly above the on-screen keyboard — it now hides while any text field is focused and reappears on blur

---

## [v2.6.2] 2026-07-05 — Description/Date/Save full width

### Fixes
- Description, Date and Save on the Add Expense screen were capped at `max-width:360px` like other centered forms, leaving visible gutters on wider phones compared to the full-width category grid/chips above. Now they span the full width to match.

---

## [v2.6.1] 2026-07-05 — Fix Description/Date input alignment

### Fixes
- `.input-group` (Description, Date and other form fields) had a `max-width` but no horizontal centering, while the Save button did — on wider viewports the inputs sat pinned left while Save centered itself, visibly misaligned. Now they line up consistently.

---

## [v2.6.0] 2026-07-05 — Compact Add screen, per-user secondary currency

### New features
- **Compact Add Expense screen** — amount input, category grid, chips, inputs and button are all smaller and tighter so the whole form fits on one screen without scrolling
- **Tap-to-open currency picker** — Add screen shows a collapsed "AED ▾" pill instead of all 6 currencies; tapping it opens the picker, picking a currency closes it again
- **Per-user secondary currency** — the secondary (parenthetical, muted) currency shown on Home/List/Reports is now a personal preference per signed-in family member instead of one shared family setting; each person can pick their own or turn it off

---

## [v2.5.0] 2026-07-05 — Together filter/total, description autocomplete

### New features
- **List → "Together" filter chip** — shows only split (shared) expenses for the month
- **List → "Together" total** — a summary chip next to the per-person totals showing how much was spent jointly via splits
- **Description autocomplete** — Add/Edit/Recurring description fields suggest past descriptions; picking/typing an exact past description auto-fills amount, category and currency (seeded from the current + 2 prior months)

### Fixes
- Per-person totals in List silently dropped expenses not in the default currency — now converted consistently like the month total

---

## [v2.4.0] 2026-07-05 — Basic/secondary currency, currency display fixes

### New features
- **Settings → Currency** — pick a basic and a secondary currency for the family; applied consistently across Home, List and Reports (basic shown bold, secondary shown small and muted in parentheses)
- Replaces the old manual "Report currency" toggle in Stats

### Fixes
- Home's "Top categories" were shown in EUR while the total above them was in the account's default currency — now both match
- Category picker chips (Add/Edit/Recurring) resized when a category was renamed to a longer name — chips are now a fixed size with truncated labels
- `fmt()` was rendering GBP/CHF/SAR amounts with an "AED" prefix instead of their own symbol
- List's monthly total only summed expenses already tagged in the default currency — now correctly converts every expense into it

---

## [v2.3.0] 2026-06-27 — Filters, yearly stats, quick-add, category reorder, more currencies

### New features
- **List filters** — category chips + user chips below search bar; filter expenses by category and/or person
- **Yearly stats** — Month/Year toggle in Stats; Year mode aggregates all months Jan–today with pie chart, category breakdown, by-person, and monthly bar chart
- **Quick-add from Home** — first 6 categories shown as tappable emoji chips; tap to jump to Add tab with category pre-selected
- **Category reordering** — ↑↓ arrows in Settings → Categories; reorder persists to Firebase
- **More currencies** — GBP, CHF, SAR added to all currency pickers (Add, Edit, Stats, Setup, Budget, Recurring)

---

## [v2.2.0] 2026-06-27 — Custom categories

### New features
- **Custom categories** — create new categories with emoji icon, name, and color
- **Rename categories** — edit label and icon of any existing category
- All categories stored in Firebase (`config/categories`); synced across users
- Built-in categories (Food, Shopping, etc.) can be renamed but not deleted
- Custom categories can be fully deleted (existing expenses fall back to Other)

---

## [v2.0.0] 2026-06-21 — Full multi-user rewrite

### New features
- **Multi-user support** — up to 5 users, add/edit/soft-delete in Settings → Users
- **Split expenses** — 🔀 Split chip; equal split by default; per-person amount override; stored as `split:[{userId,amount,pct}]`
- **Recurring expenses** — define recurring (desc/amount/currency/cat/day/who); monthly pending confirmation; manageable list in Settings
- **Notification bell 🔔** — badge with count; bottom sheet with pending recurring (Add / Skip); pending card on Home
- **Settings accordion** — 6 collapsible sections: Appearance / Users / Security / Budget / Recurring / Data
- **Multi-currency budget per category** — each category has its own amount + currency; compared in report currency in Stats
- **Export CSV** — all expenses from last 2 years; columns: date/desc/cat/amount/currency/EUR/who/split detail
- **PIN system overhaul** — Shared PIN (who-screen after auth) OR Individual PINs per user; change shared PIN; set per-user PIN
- **Data model migration** — auto-migrates old `name1`/`name2` config → `users[]` with IDs; backward compat via `resolveUserId()`

### Firebase data model
```
config/users:        [{ id, name, pinHash, deleted }]
config/pinMode:      "shared" | "individual"
config/person1Id:    "u_xxx"   (backward compat)
config/person2Id:    "u_yyy"   (backward compat)
config/categoryBudgets: { food: { amount, currency }, ... }
expenses/year/month/id: { amount, currency, cat, desc, date, ts, who | split }
recurring/id:        { desc, amount, currency, cat, day, who|split, active, lastAdded }
```

---

## [v1.4.0] 2026-06-20 — Who-screen personalization

### New features
- **Personalized greeting** — "Good morning, Byron!" vs "Androniki!" depending on who logs in
- Time-based greeting (morning / afternoon / evening)

---

## [v1.3.0] 2026-06-20 — Charts & Trends

### New features
- **Trends bar chart** — 6 months of spending history in Stats tab
- **Pie chart slice labels** — emoji + percentage shown on slices >5% (chartjs-plugin-datalabels)
- Pie chart tooltip shows report currency amount + percentage

---

## [v1.2.0] 2026-06-20 — Homepage & Appearance

### New features
- **Homepage dashboard** — monthly total, budget progress, top 3 categories, Add Expense button
- **Light / Dark / System theme toggle** — saved to localStorage
- 5-tab layout (Home / Add / List / Stats / Settings)

---

## [v1.1.0] 2026-06-19 — Report currency & FX

### New features
- **Report currency selector** — AED / EUR / USD in Stats tab
- **FX rate source** — switched to `open.er-api.com` (supports AED; ECB via frankfurter.app does not)
- FX rate timestamp shown in Stats ("updated at HH:MM")
- FX refresh: once per day (86 400 000 ms)

### Fixes
- `frankfurter.app` doesn't support AED → switched to `open.er-api.com`
- fx-note moved above the fold so it's always visible in Stats

---

## [v1.0.0] 2026-06-19 — Initial release

### Features
- PIN lock screen (sha256 via crypto.subtle)
- 5 expense categories with colour-coded icons
- AED / EUR / USD currency per expense
- Monthly list view with day grouping
- Budget progress bar
- Stats: pie chart by category, by person (person1 / person2)
- Firebase Realtime Database (europe-west1)
- Firebase Hosting deploy via `node deploy.js`
- Google Fonts: DM Sans
- Dark theme by default; mobile-first layout with safe-area insets
