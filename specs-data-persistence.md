# Nutrients Data Persistence Specification

## Storage Overview

**Storage Mechanism:** Browser LocalStorage  
**Format:** JSON strings  
**Scope:** Multi-user, device/browser-specific (no cloud sync)  
**Repository modules:** [`persist.js`](./persist.js) — `NutrientsAuth` + `NutrientsPersist`  
**Test harness:** [`test/index.html`](./test/index.html) (open `/test/` on the same origin)

LocalStorage is organized like a small client-side database:

- One **users** table for accounts/credentials
- One **session** key for who is logged in
- Separate **entity tables** (foods, day meals, saved meals, favorites, settings), where **each record includes `userId`**

UI code never calls `localStorage` for app data; it uses the repositories only.

### Storage Keys (Database-like Organization)

| Key | Purpose | Structure |
|-----|---------|-----------|
| `nutrients_users` | Users table (accounts) | `User[]` |
| `nutrients_session` | Current logged-in session | `Session \| null` |
| `nutrients_food_definitions` | Food definitions table | rows with `userId` |
| `nutrients_day_meals` | Day meals / diary table | one row per user (`userId` + days map) |
| `nutrients_meals` | Saved meal templates | rows with `userId` (named food combinations) |
| `nutrients_favorites` | Diary favorites table | rows with `userId` |
| `nutrients_settings` | Settings table | one row per user (`userId` + prefs) |
| `nutrients_guest_starter_guide_seen` | Meal-entry walkthrough viewed while logged out | `"true"` once shown in this browser |
| `nutrients_orphan_legacy` | Temporary pre–multi-user payload | claimed by first signup, then removed |

---

## Why multi-user

In-person testing needs separate accounts on the same browser. Each person’s foods, diary, favorites, and settings must not leak into another account. Shared tables + `userId` keep key count small (easy to debug in DevTools) while isolating data.

---

## Persisted Data Structures

### Users Table (`nutrients_users`)

```javascript
[
  {
    id: string,        // "user-{timestamp}-{random}"
    email: string,     // normalized lowercase
    password: string,  // plaintext (local testing only)
    createdAt: string  // ISO 8601
  }
]
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | `string` | Yes | Stable user id |
| `email` | `string` | Yes | Unique, trimmed + lowercased |
| `password` | `string` | Yes | Plaintext for local testing |
| `createdAt` | `string` | Yes | ISO 8601 |

**Example:**

```javascript
{
  id: "user-1737234567890-abc123def",
  email: "tester@example.com",
  password: "mypassword123",
  createdAt: "2026-07-13T10:00:00.000Z"
}
```

### Session (`nutrients_session`)

```javascript
{
  userId: string,  // references User.id
  email: string
}
// absent / null when logged out
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `userId` | `string` | Yes | Logged-in `User.id` |
| `email` | `string` | Yes | Display / convenience copy |

### Food Definitions Table (`nutrients_food_definitions`)

All users’ foods live in one array. Each row is owned by a `userId`.

```javascript
[
  {
    userId: string,
    id: string,
    name: string,
    protein: number | "",
    carbs: number | "",
    fats: number | "",
    micros: object,
    longevity: object
  }
]
```

`NutrientsPersist.loadFoodDefinitions()` / `saveFoodDefinitions()` filter and rewrite **only the current session’s rows**. The UI never sees other users’ foods; `userId` is stripped on load and re-attached on save.

### Day Meals Table (`nutrients_day_meals`)

```javascript
[
  {
    userId: string,
    version: 2,
    days: {
      "YYYY-MM-DD": string  // meal lines for that calendar day
    },
    ignoredDays: {
      "YYYY-MM-DD": true  // excluded from week total / weekly nutrients / weekly longevity
    }
  }
]
```

**One row per user.** Saves replace that user’s row; other users’ rows stay in the table.

Empty day strings are omitted when saving. `ignoredDays` is optional on load (missing → `{}`); keys mark calendar days that still show on the food entry and daily cards but are left out of week aggregates. Legacy single-week `{ mon…sun }` payloads may appear via orphan claim as `_legacyWeek` and are migrated in `app.js` on load.

### Favorites Table (`nutrients_favorites`)

```javascript
[
  {
    userId: string,
    id: string,
    type: "day" | "week",
    dateKey: string,      // day: YYYY-MM-DD; week: Monday YYYY-MM-DD
    name: string,
    description: string
  }
]
```

Array order within a user’s subset is browse/manage order.

### Saved Meals Table (`nutrients_meals`)

Reusable named food combinations (distinct from day-meal diary text).

```javascript
[
  {
    userId: string,
    id: string,           // "meal-{timestamp}-{random}"
    name: string,
    foods: [
      {
        keywordId: string,  // food definition id when known
        name: string,       // display / match fallback
        servings: number    // > 0
      }
    ]
  }
]
```

Array order within a user’s subset is browse/manage order. Selecting a saved meal in **Add food** or Advanced autocomplete expands its foods (with stored servings) onto the day.

### Settings Table (`nutrients_settings`)

One settings document per user:

```javascript
{
  userId: string,
  version: 2,
  demographic: "male" | "female",
  tdee: number | null,
  tdeeCalc: null | {
    sex: "male" | "female",
    age: number | null,
    weightUnit: "kg" | "lb",
    weight: number | null,          // value in weightUnit
    heightUnit: "cm" | "ft",
    heightCm: number | null,
    heightFt: number | null,
    heightIn: number | null,
    resistanceMode: "days" | "sets",
    resistanceDays: number,         // 0–7
    heavySets: number | null,
    lightSets: number | null,
    cardioEnabled: boolean,
    cardioSessions: Array<{       // at least one; first cannot be deleted in UI
      days: number,              // 1–7
      minutes: number | null,
      intensity: "light" | "brisk" | "moderate" | "hard" | "vigorous"
    }>,
    // Legacy single-session mirrors of cardioSessions[0] (still written for older readers):
    cardioDays: number,             // 1–7
    cardioMinutes: number | null,
    cardioIntensity: "light" | "brisk" | "moderate" | "hard" | "vigorous"
  },
  macroSplit: null | { bodyType: "ectomorph" | "ecto-mesomorph" | "mesomorph" | "meso-endomorph" | "endomorph" | "ecto-endomorph", goal: "weight-loss" | "bodybuilding" | "maintenance" },
  bodyWeightKg: number | null,
  weightTrend: {                    // weight-loss trend; does not change bodyWeightKg
    abandonedWeeks: string[],       // Monday cutoffs, last abandon at the end. A week is out when its Monday is on or before the newest cutoff
    entries: Array<{                // one weigh-in per week; date may be any day in that week
      id: string,
      date: string,                 // YYYY-MM-DD
      weightKg: number | null,
      note: string,
      createdAt: number
    }>
  },
  viewedWeekStart: string | null,   // Monday YYYY-MM-DD
  dayEditorHeight: number | null,
  dayHighlights: boolean,           // default true
  diaryCoverageMute: { days: boolean, week: boolean }, // default both false. Day bars share `days`; the week bar uses `week`. Guest (logged out) copy lives in nutrients_guest_diary_coverage.
  dayWordWrap: boolean,             // default true
  dayEntryAdvanced: boolean,        // default false — free-text day editors; guided Add food when false
  starterGuideSeen: boolean,        // default false — set when the meal-entry walkthrough opens
  quizFavoriteFoods: Array<{        // Quiz mode: persistent food + serving portions, auto-selected
    id: string,
    keywordId: string,
    name: string,
    servings: number,
    protein: number,                // base listed-serving snapshot (g)
    carbs: number,                  // base listed-serving snapshot (g)
    fats: number                    // base listed-serving snapshot (g)
  }>,
  microViewDaily: boolean,
  microShowDv: boolean,
  showAcuteSideEffects: boolean,
  showAcuteAdverseEffects: boolean,
  showDailyIntakeIcons: boolean,    // default true
  filterDailyIntake: boolean,
  filterSideEffects: boolean,
  filterAdverseEffects: boolean,
  filterNutrients: string[],
  highlightDailyIntake: boolean,
  highlightSideEffects: boolean,
  highlightAdverseEffects: boolean,
  keywordsReorderOpen: boolean,
  keywordsCaloriesOpen: boolean,
  keywordsPageSize: 0 | 10 | 25 | 50 | 100,  // 0 = All; default 25
  experimentalWeek: null | {        // temporary Mon–Sun sandbox; not part of the diary until a day is copied
    days: { mon: string, tue: string, wed: string, thu: string, fri: string, sat: string, sun: string },
    view: "day" | "week",
    nonStored: boolean               // include nutrients the body does not store (cleared after the day)
  },
  breakfastFoods: string[]          // Breakfast analysis: food definition names checked as the usual breakfast; servings come from the day picked each run
  breakfastMissingBelowPct: null | 10 | 20 | 33  // Breakfast analysis: a nutrient under this percent of its daily target counts as missing. null counts only a complete miss (no amount)
  recurringDeficiencyWarning: {     // Startup 2-week recurring deficiency warning prefs (guest fallback: nutrients_guest_recurring_deficiency_warning)
    bands: Array<"0-20" | "20-50" | "50-75" | "75-85">, // enabled % DV bands; default ["0-20", "20-50", "50-75"]
    mutedWeekKey: string | null,    // Monday YYYY-MM-DD when "Never show this again" was ticked (resets next calendar week)
    ignoredKeys: string[]           // nutrient keys ignored from recurring deficiency warnings (shown muted in modal & manageable in Settings)
  },
  appSimplerOptions: {              // Settings "Make the app simpler with these options:" toggles (guest fallback: nutrients_guest_app_simpler_options)
    hideLongevity: boolean,         // hide Longevity and wellness tab
    hideExercise: boolean,          // hide Exercise Definitions tab
    hideNutrients: boolean          // hide stacked bars at food entry, misc/amino/excess toggles, Run Analysis tab, and recurring deficiency warnings
  }
}
```

Missing fields merge from `defaultSettings()` so new prefs stay backward-compatible.

---

## Authentication Operations

### Signup

| Step | Action | Storage change |
|------|--------|----------------|
| 1 | Normalize email; reject invalid / duplicate | Read `nutrients_users` |
| 2 | Create `User` with unique id | — |
| 3 | Append to users table | Write `nutrients_users` |
| 4 | Create session | Write `nutrients_session` |
| 5 | If first user ever | Claim `nutrients_orphan_legacy` into that `userId` (if present) |

### Login

| Step | Action | Storage change |
|------|--------|----------------|
| 1 | Find user by email (case-insensitive) | Read `nutrients_users` |
| 2 | Match password | — |
| 3 | Set session | Write `nutrients_session` |

Failure message: invalid email or password (same for unknown email / wrong password).

### Logout

| Step | Action | Storage change |
|------|--------|----------------|
| 1 | Clear session | Remove `nutrients_session` |
| 2 | Clear settings cache | In-memory only |

User rows and entity rows are **kept**; only the session is cleared.

---

## Multi-User Data Isolation

### Access pattern

1. Read `nutrients_session` → current `userId`
2. If no session → empty/default in-memory state; **saves no-op** (no guest persistence)
3. If session exists → load/save only rows where `row.userId === session.userId`

### Example table layout

```javascript
// nutrients_food_definitions
[
  { userId: "user-aaa", id: "1", name: "Egg A", /* … */ },
  { userId: "user-bbb", id: "1", name: "Rice B", /* … */ }
]

// nutrients_settings
[
  { userId: "user-aaa", demographic: "female", tdee: 2100, /* … */ },
  { userId: "user-bbb", demographic: "male", tdee: 2500, /* … */ }
]
```

### Isolation guarantees

- User A cannot load User B’s foods, meals, favorites, or settings through the repository
- Logout → login restores that user’s own rows
- Entity tables may contain many users’ rows at once; DevTools shows one key per table
- Logged out = no durable writes for entity data

---

## Data NOT Persisted

| State | Reason |
|-------|--------|
| `activeFavoriteDayKey` | Session-only teal day highlight |
| Modal open / carousel indices | UI-only |
| In-memory match caches | Derived from definitions + day text |
| Category / micro / longevity definition JSON | Fetched from repo files, not localStorage |

---

## Migration Handling

1. **Hyphenated prefs** (`nutrients-demographic`, …) → collapsed into settings / table keys, then removed  
2. **Single-user table payloads** (arrays/objects without `userId`) → copied to `nutrients_orphan_legacy`; live tables reset to multi-user `[]` shapes  
3. **First Sign up** claims the orphan into that user’s rows and deletes `nutrients_orphan_legacy`  
4. Later signups get empty defaults (no orphan claim)
5. **Food text renames** in [`migrations/food-text.json`](./migrations/food-text.json). On load, before diary data is copied into memory, each `from` string is replaced with `to` in every `nutrients_*` / `nutrients-*` localStorage value except `nutrients_users` and `nutrients_session`. That covers every user’s past days, saved meals, food names, quiz favorites, and orphan legacy. A trailing serving operator (`*2`, `* 2/3`) stays on the line. The same file updates sample JSON via `node scripts/apply-food-text-migrations.js` (text replace only, no reformat). Rules stay in the file; once `from` is gone, later loads do not write.

`Settings.version` / day-meals `version` support future schema bumps.

---

## Save / Load Flow

### Auth (`NutrientsAuth`)

- Signup / login / logout as above  
- Header UI: Sign up / Log in when logged out; email + Log out when logged in  

### Data (`NutrientsPersist`)

| Trigger (when logged in) | Table(s) |
|--------------------------|----------|
| Food row edit / import / micros / longevity | `nutrients_food_definitions` |
| Day textarea / week nav / meal import | `nutrients_day_meals` (+ `viewedWeekStart` in settings) |
| Favorite add / edit / delete / reorder | `nutrients_favorites` |
| Saved meal create / rename / delete / foods | `nutrients_meals` |
| Demographic, TDEE, weight, UI toggles, filters, highlights, page size, editor height | `nutrients_settings` |
| `beforeunload` | definitions, demographic, TDEE, day meals, saved meals, day highlights |

After signup, login, or logout, `app.js` calls `afterAuthSessionChange()` to reload repository data into memory and refresh the UI.

### Implementation rule

UI / domain code in `app.js` must not call `localStorage` for app data. All reads/writes go through `NutrientsAuth` / `NutrientsPersist`.

---

## Validation (local testing)

Use [`test/index.html`](./test/index.html) (`/test/`) to exercise:

- Signup / login / logout and session key contents  
- Per-user foods, day meals, saved meals, favorites, settings  
- Isolation between User A and User B  
- Persistence across logout → re-login  
- Email case normalization  
- Logged-out load defaults / save no-ops  

---

## Storage Limits

LocalStorage is typically 5–10 MB per origin. Food definitions and multi-week meal text dominate. Multiple testers on one browser share the quota across entity tables. Export/import JSON remains the backup path for large diaries.

---

## Future Persistence Considerations

| Feature | Notes |
|---------|--------|
| Backend / cloud sync | Swap storage adapters; keep repository APIs |
| Password hashing | Required before any non-local deployment |
| Account deletion | Remove user from `nutrients_users` and all rows with that `userId` |
| Guest mode | Not supported today (logged-out edits are discarded) |
