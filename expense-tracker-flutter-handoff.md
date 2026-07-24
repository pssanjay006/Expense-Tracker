# Daily Expense Tracker — Flutter Build Spec
_Handoff document for porting the HTML/JS prototype (`expense-tracker-prototype.html`) to a native Flutter app. Written so a coding agent (Qwen Code, Claude Code, etc.) can scaffold from it directly, screen by screen._

---

## 1. Product summary

A single-user, offline, no-login expense tracker. No budgets, no income tracking, no savings goals, no cloud sync — expense logging + browsing + analytics only. Material Design 3 aesthetic, light + dark themes, 8pt spacing grid, 16–20px corner radii.

Recommended Flutter setup:
- `ThemeData(useMaterial3: true)`, light & dark `ColorScheme`s built from the tokens below
- State management: `provider` or `riverpod` (the prototype's single in-memory `state` object + `TRANSACTIONS`/`CATEGORIES` lists map cleanly onto one or two `ChangeNotifier`/`StateNotifier` classes)
- Local persistence: `sqflite` or `Hive`/`Isar` for transactions & categories (the HTML version is in-memory only; this is where real persistence should be added)
- Navigation: `go_router` with named routes matching the screen list below, or a bottom-nav `IndexedStack` + `Navigator` for modals/sheets

---

## 2. Design tokens

### Color — Light
| Token | Hex | Usage |
|---|---|---|
| `primary` | `#3B82F6` | FAB, primary buttons, links, active nav icon |
| `primary600` | `#2563EB` | pressed/hover state |
| `primaryContainer` | `#DBEAFE` | selected chips, category highlight bg |
| `secondary` | `#22C55E` | success accents, "This month" gradient |
| `secondaryContainer` | `#DCFCE7` | success badges |
| `accent (tertiary)` | `#8B5CF6` | insight cards, "This week" gradient, charts |
| `accentContainer` | `#EDE9FE` | insight banner bg |
| `success` | `#22C55E` | |
| `warning` | `#F59E0B` | streak banner, duplicate-warning modal |
| `warningContainer` | `#FEF3C7` | |
| `error` | `#EF4444` | delete actions, error states |
| `errorContainer` | `#FEE2E2` | |
| `background` | `#F8FAFC` | scaffold background |
| `surface` | `#FFFFFF` | cards, sheets, inputs |
| `surfaceVariant` | `#F1F5F9` | soft cards, chips |
| `outline` (border) | `#E2E8F0` | |
| `onSurface` (text primary) | `#0F172A` | |
| `onSurfaceVariant` (text secondary) | `#64748B` | |
| text tertiary | `#94A3B8` | captions, placeholders |
| `onPrimary` | `#FFFFFF` | |

### Color — Dark
| Token | Hex |
|---|---|
| `background` | `#0F172A` |
| `surface` | `#1E293B` |
| `surfaceVariant` | `#243044` |
| `outline` | `#334155` |
| `onSurface` | `#F1F5F9` |
| `onSurfaceVariant` | `#94A3B8` |
| Brand colors (`primary`/`secondary`/`accent`/`error`/`warning`) stay the same hex as light mode; only surfaces/text invert. |

### Category colors (fixed, same in both themes)
```
food: #F97316        grocery: #22C55E      transport: #3B82F6
fuel: #F59E0B         shopping: #EC4899     entertainment: #8B5CF6
health: #F43F5E       education: #6366F1    bills: #EF4444
travel: #06B6D4       subscription: #14B8A6 others: #64748B
```

### Typography — Inter
| Style | Size / Weight | Usage |
|---|---|---|
| Display | 40–44 / 800 | Add Expense amount input |
| Title Large | 22–24 / 800 | Page titles, splash title |
| Title Medium | 16.5–19 / 800 | Section/sheet headers |
| Body | 14–14.5 / 500–700 | Row titles, buttons |
| Caption | 11.5–12.5 / 600–700 | Meta text, labels, eyebrows |
| Micro | 10–10.5 / 700 | Stat card labels (uppercase, letter-spacing) |

### Spacing (8pt system)
`4, 8, 12, 16, 24, 32, 40` — used for padding, gaps, and margins throughout. Screen horizontal padding is 20px (not on the 8pt grid, treat as a fixed screen gutter).

### Radius
`sm: 8, md: 12, lg: 16, xl: 20, full: 999` (pills/FAB/switches).

### Elevation
Soft shadow only, no hard elevation lines: `0 1px 3px rgba(15,23,42,.08)` (resting), `0 6px 20px rgba(15,23,42,.10)` (cards), `0 16px 40px rgba(15,23,42,.18)` (sheets/modals). In Flutter, approximate with low `Card` elevation + custom `BoxShadow`, not Material's default elevation tints.

---

## 3. Data models

```
Category {
  id: String
  name: String
  icon: String        // emoji in prototype — swap for an icon asset/IconData in production
  color: Color
  hidden: bool
  order: int           // for reordering
}

Transaction {
  id: int
  categoryId: String
  amount: double
  date: DateTime
  time: String          // or fold into a single DateTime
  paymentMethod: enum { cash, debitCard, creditCard, upi, wallet }
  merchant: String?
  notes: String?
  location: String?
  receiptImagePath: String?   // local file path once persisted
  isFavorite: bool
}
```

Sample seed data (12 categories, ~28 hand-authored July transactions + ~28 synthetic May/June transactions) exists in the prototype's `CATEGORIES` / `TRANSACTIONS` JS arrays — port directly as seed/fixture data for development and demos.

---

## 4. Screen inventory

For each screen: purpose, key components, and behavior notes carried over from the prototype.

### 1. Splash
Animated logo (scale+rotate pop-in), app name fade-up, thin looping progress bar. Auto-advances after ~2s.

### 2. Onboarding (3 slides)
Welcome → "Track easily" → "Understand your spending". Dot indicator, Skip (top) and Next/Get Started (bottom) buttons. Swipeable in production (`PageView`); prototype uses tap-only.

### 3. Lock screen (optional, settings-gated)
4-digit PIN keypad with dot progress indicator, plus fingerprint/Face ID buttons. Only shown if PIN lock is enabled in Settings; use `local_auth` for real biometric hookup.

### 4. Home Dashboard
- Greeting (time-of-day aware) + avatar
- Horizontally scrollable summary cards: Today / This week / This month (gradient backgrounds, per-card trend text)
- 3-up stat row: daily average, transaction count, top category
- Smart insight banner (auto-generated sentence from spending data — see §6)
- Streak banner + a recurring-expense reminder banner (static/demo content, wire to real recurring-detection logic later)
- Mini weekly bar chart (no axes)
- Horizontal category shortcuts (tap → Transactions filtered by category)
- Horizontal quick-action cards: Scan receipt, Voice entry, Calendar, Analytics, Filters
- Recent transactions list (last 5) + "See all"
- FAB opens Add Expense

### 5. Add Expense
- Large centered amount field with currency selector and a mic (voice-input) button
- Favorites quick-chip row (tap to prefill the form from a past favorite)
- Merchant text field → keyword-based category auto-suggestion chip (see §6)
- Category picker (opens bottom sheet, see Screen 12)
- Date + time pickers
- Payment method 2-column chip grid
- Location field with "use current location" button
- Receipt photo attach (image picker → thumbnail preview → removable)
- Notes textarea
- "Save as favorite" toggle
- Save / Save & Add Another buttons
- Validation: amount must be > 0 (inline error, red border)
- Duplicate-expense check: same category + amount already logged today → confirmation dialog before saving
- Error-state entry point: simulate a failed save → retry dialog

### 6. Transactions (history)
- Search + multi-select mode toggle in the top bar
- Category filter chip row + Filters sheet + Sort cycle button (Newest/Oldest/Highest/Lowest)
- List grouped by date with sticky date headers (skip grouping when sorted by amount)
- Swipe left → delete action revealed; swipe right → edit action revealed (implement with `Dismissible` or a custom draggable widget, not full dismiss-on-swipe — actions should stay revealed until tapped, matching the prototype's "peek" behavior)
- Multi-select mode: checkboxes per row, bottom action bar with bulk favorite / bulk delete
- Undo-delete: snackbar with an "Undo" action, ~4s window
- Pull-to-refresh (cosmetic in prototype — wire to a real data refresh in production)
- Infinite scroll / pagination once transaction count is large
- Empty state when filtered results are empty

### 7. Transaction Details
Large category icon, amount, merchant, date, time, payment method, location, notes, receipt image (if present). Actions: Edit, Duplicate, Share (`share_plus`), Delete (confirmation dialog), Favorite toggle (star icon in the app bar).

### 8. Calendar
Month grid with a dot indicator on days that have expenses, "jump to today" button, month nav arrows, a 3-up month summary (total / daily avg / active days), and a daily detail panel below the grid showing that day's transactions.

### 9. Analytics
- 2 rows of stat cards: total/month, daily avg, 6-month avg, highest expense, lowest expense, most expensive day
- Category breakdown donut chart + legend (`fl_chart` `PieChart`)
- Weekly bar chart, 6-month trend line chart (`fl_chart` `BarChart` / `LineChart`)
- 5×7 spending heatmap (35-day intensity grid)
- Payment-method breakdown (horizontal bar list)
- Top-categories breakdown list with percentage bars
- Auto-generated smart insights (see §6)

### 10. Reports
Tabbed report (Weekly / Monthly / Yearly / By Category / By Merchant / By Payment), each showing a stat summary + breakdown list, with an "Export this report" button → Export screen.

### 11. Categories management
Grid of category cards showing per-category spend total + transaction count. Actions per card: reorder (up/down — or drag-and-drop in production), rename, hide/unhide, delete. "+ Add Category" opens a simple name/icon/color entry flow.

### 12. Category picker (sheet)
Bottom sheet opened from Add Expense: searchable category grid + "+ Add Category" shortcut.

### 13. Search
Full-screen search field with a voice-search mic button. Default state shows recent searches (removable chips) + suggested searches. Matches against merchant, category, notes, payment method, amount, and date. Empty state on no results.

### 14. Filters (sheet)
Date range, category multi-select chips, payment-method multi-select chips, merchant text field, amount min/max. Apply / Reset actions.

### 15. Settings
Sections: **Appearance** (dark mode switch, theme-color swatch picker), **Preferences** (currency cycle, language cycle, notifications switch), **Security** (PIN lock switch, fingerprint/Face ID switches — gated on PIN being enabled, "preview lock screen" link), **Accessibility** (large text switch, high-contrast switch), **Data** (Backup & Restore, Export data, Delete all data — destructive, confirmation required), **About** (version, privacy policy, feedback).

### 16. Backup & Restore
"Back up now" → serializes transactions + categories to a local JSON file the user can save. "Restore from backup" → file picker reads a JSON backup and replaces/merges data. Real, functional logic in the prototype (not just UI).

### 17. Export
Four options: Export CSV (functional), Export Excel (CSV under an .xls extension as a placeholder — swap for a real `excel` package export in production), Export PDF (stub — wire to a real PDF generator, e.g. `pdf` package), Share report (copies a text summary via `share_plus`/clipboard).

### 18. Empty / Error / Loading states
Not separate destinations — contextual states rendered inside the screens above:
- **Empty**: no transactions, no search results, no analytics data, no categories — icon + heading + short message, each tailored to context.
- **Error**: inline amount-validation error on Add Expense; a save-failure dialog with Retry; a "possible duplicate" confirmation dialog.
- **Loading**: brief skeleton placeholders (shimmer blocks) on Home/Transactions while data "loads" — in production these should represent real async DB/query latency, not a fixed timer.

---

## 5. Navigation map

```
Splash --(auto)--> Onboarding --(skip/get started)--> Home
Home --(FAB)--> Add Expense --(save)--> Success dialog --> Home
Home --(category shortcut)--> Transactions (filtered)
Home --(quick actions)--> Scan Receipt / Voice Entry (both open Add Expense pre-triggered),
                           Calendar, Analytics, Filters (opens sheet from Home)
Home --(see all)--> Transactions
Bottom nav: Home | Transactions | [FAB: Add Expense] | Analytics | Settings

Transactions --(row tap)--> Transaction Details --(edit)--> Add Expense (prefilled)
Transactions --(row tap, in select mode)--> toggles selection
Transactions --(search icon)--> Search --(result tap)--> Transaction Details
Transactions --(filters button)--> Filters sheet --(apply)--> Transactions (filtered)

Analytics --(report icon)--> Reports --(export button)--> Export

Settings --(backup row)--> Backup & Restore
Settings --(export row)--> Export
Settings --(preview lock)--> Lock screen
Settings --(delete all data)--> confirmation dialog --> Home (empty state)

Categories screen reachable from: Home ("Manage" link), Add Expense category sheet ("+ Add Category" / manage)
```

---

## 6. Behavior rules worth preserving exactly

1. **Smart category suggestion**: keyword-match the merchant field against a category map (e.g. "uber"/"ola" → Transport, "swiggy"/"zomato"/"cafe" → Food, "amazon"/"flipkart" → Shopping, "electricity"/"airtel"/"jio" → Bills) and surface a dismissible suggestion chip rather than auto-applying.
2. **Duplicate detection**: same category + same amount already logged **today** → confirm-before-save dialog, not a silent block.
3. **Undo delete**: deletions are immediate but reversible for a few seconds via a snackbar action, not a soft-delete flag.
4. **Insights are computed, not hardcoded**: top category %, month-over-month delta, daily average, most-used payment method — all derived from the current transaction set so they stay correct as data changes.
5. **No budget/goal features anywhere** — this was an explicit exclusion from the original brief; don't reintroduce a "remaining budget" card even though some later checklists mentioned it as optional.
6. **Currency/theme-color/dark-mode changes apply globally and instantly** — no app restart, no per-screen reversion.
7. **PIN/fingerprint/Face ID are UI-complete but not security-real** in the prototype — treat as the flow/UI spec only; production should back it with `local_auth` and secure storage, not a 4-digit demo check.

---

## 7. Suggested Flutter package list

| Need | Package |
|---|---|
| Charts (donut, bar, line) | `fl_chart` |
| Local persistence | `sqflite` or `Hive`/`Isar` |
| State management | `provider` or `flutter_riverpod` |
| Routing | `go_router` |
| Image picking (receipts) | `image_picker` |
| Sharing | `share_plus` |
| Biometrics | `local_auth` |
| Number/currency formatting | `intl` |
| CSV export | `csv` + `path_provider` + `share_plus` |
| PDF export | `pdf` + `printing` |
| Excel export | `excel` |
| JSON backup file I/O | `file_picker` + `path_provider` |

---

## 8. Suggested build order for a coding agent

1. Scaffold project, theme (light/dark ColorScheme from §2), fonts, folder structure.
2. Data models + seed fixtures (§3) + a `ChangeNotifier`/`Riverpod` provider exposing transactions/categories and derived stats (today/week/month totals, category breakdowns).
3. Bottom-nav shell + Home screen (static, then wired to provider).
4. Add Expense screen + save flow (including duplicate-check dialog and validation).
5. Transactions list (grouping, filters, search) — swipe actions and multi-select last, since they're the highest-effort interaction to get right.
6. Transaction Details, Categories management, Calendar.
7. Analytics + Reports (charts last, since they depend on all the above data plumbing being correct).
8. Settings, Backup/Restore, Export.
9. Splash/Onboarding/Lock screen polish pass.
10. Empty/error/loading states threaded through every screen from step 3 onward, not bolted on at the end.

---

_Reference implementation: `expense-tracker-prototype.html` (single-file HTML/CSS/JS, Chart.js for charts) — treat as the interaction/visual source of truth for anything not fully specified above._
