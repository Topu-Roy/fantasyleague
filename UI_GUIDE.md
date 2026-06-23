# Fantasy League Companion — UI Structure Guide

This document describes every page, tab, and component the app needs, and what each one does functionally. It does not specify colors, typography, spacing, layout grids, or any other visual design decisions — those belong in a separate design document. This guide is the map of *what exists and what it does*, not *what it looks like*.

---

## 1. Page inventory (overview)

| Page | Rendering mode | Purpose |
|---|---|---|
| Landing page | Static | Explain the product, drive league creation, SEO entry point |
| How It Works | Static | Explain the punishment/dues/history concept in more depth |
| Punishment Ideas (public library) | Static | Standalone evergreen content page, SEO entry point |
| Create League | Server-rendered (writes data) | Form to create a new league |
| League Dashboard | Server-rendered | Hub for a single league; contains the in-league tabs |
| My Leagues | Client-side (reads local list) | Shows leagues this device has visited/created |
| 404 / League Not Found | Static | Shown when a league link is invalid or removed |

The **League Dashboard** is the core of the app and contains multiple tabs (detailed in Section 3). Everything else is a single, simpler page.

---

## 2. Static / marketing pages

### 2.1 Landing Page
**Purpose:** First touchpoint for organic search traffic and the entry point for creating a league.

**Components:**
- **Headline + short explanation** of what the app does (punishment picker, dues ledger, league history — no live stats).
- **Primary action button: "Create a League"** — leads to the Create League page.
- **Secondary action: "I have a league link"** — a simple field or prompt for pasting in an existing league link/code, for someone who was sent a link but wants to enter it manually instead of clicking it directly.
- **Feature summary section** — three or four short blocks, one per core feature (Punishment Picker, Dues Ledger, Rules, History), each linking to more detail on How It Works.
- **"Why this exists" section** — short comparison framing against the status quo (spreadsheets, group chat threads, LeagueSafe for dues only) to help new visitors understand the gap this fills.
- **Footer links** — How It Works, Punishment Ideas (public library), Rules/Terms, any contact/feedback link.

### 2.2 How It Works
**Purpose:** Deeper explanation for visitors who want more detail before committing, and a strong SEO/content page.

**Components:**
- **Step-by-step walkthrough** (e.g., "1. Create your league. 2. Pick your punishment. 3. Track dues all season. 4. See who's stuck with it.").
- **FAQ section** — addresses likely questions: "Does this track my NFL team?" (no), "Do I need an account?" (no), "Is my data private?" (only people with the link can see it), "Can I use this for other fantasy sports?" (scoped per current feature support).
- **"Create a League" call-to-action**, repeated at the bottom.

### 2.3 Punishment Ideas (public library)
**Purpose:** Standalone content page targeting the same search intent as existing "best fantasy football punishment ideas" articles, but as a living, browsable list rather than static prose — also a soft funnel into creating a league.

**Components:**
- **Browsable/filterable list of punishment ideas** (filter by category: embarrassing, physical, financial, time-commitment) — this is content, not yet tied to any specific league.
- **"Use this in your league" action** on each idea — if the visitor already has an active league open (or after creating one), this adds the idea to that league's shortlist. If not, it prompts league creation first.
- This page reuses the same underlying punishment content/list used inside the in-league Punishment tab (Section 3.3), so the content only needs to be maintained in one place.

### 2.4 404 / League Not Found
**Purpose:** Shown when someone visits a league URL that doesn't exist (typo, expired, mistyped link).

**Components:**
- Short explanation that the league wasn't found.
- **"Create a new league" button.**
- **Link back to the landing page.**

---

## 3. Create League Page

**Purpose:** The form that creates a new league record and generates its shareable link.

**Components:**
- **League name field** (required) — display name for the league, shown throughout the dashboard.
- **Optional: number of members / member name list** — can be collected up front to pre-populate the standings/ledger people-list, or deferred and added later from within the dashboard. (Decide at build time which is simpler for v1; either is acceptable.)
- **"Create League" button** — submits the form, generates the league record and its unguessable ID, and redirects to the new League Dashboard.
- **Post-creation confirmation state** — after creation, before redirecting (or as the first thing shown on the dashboard), clearly surface the **shareable link** with a **"Copy Link" button**, since this is the only way the rest of the league will gain access. This moment is critical — if the commissioner navigates away without copying the link, there's no other way to find this specific league again except through their own device's local "My Leagues" list.

---

## 4. League Dashboard

**Purpose:** The hub for a single league. All in-league functionality lives here, organized into tabs.

### 4.1 Persistent dashboard elements (visible across all tabs)
- **League name** (displayed as a heading/identifier, not editable from every tab — see Settings).
- **Current season indicator** — shows which season is active (e.g., "2026 Season") so users always know whether they're looking at current or archived data.
- **"Copy League Link" button** — always accessible, not buried in a sub-page, since sharing is a core action that should be available from anywhere in the dashboard.
- **Tab navigation** — switches between the tabs described below.

### 4.2 Tabs overview
1. Standings
2. Punishment
3. Ledger
4. Rules
5. History
6. Settings

---

### 4.3 Tab: Standings

**Purpose:** Manually record where each member finished this season; this is the input that determines who's assigned the punishment.

**Components:**
- **Member list** — each entry has a name/team name and an editable rank/position field.
- **"Add Member" button** — adds a new row to the list (name field, rank field).
- **"Remove Member" action** per row — removes a member from the list.
- **Rank assignment** — could be manual numeric entry per member, or a reorderable list (drag to reorder) where position implies rank. Either approach is acceptable; the functional requirement is that the league ends up with an ordered list of members from first to last.
- **"Confirm Final Standings" button** — locks in the standings for the season. This is the action that determines who the "last place" member is, which the Punishment tab then references.
- **Note on editability:** standings should remain editable up until "Confirm Final Standings" is pressed, after which they should be treated as locked for that season (editing afterward should require explicitly reopening them, to avoid accidental changes after a punishment has already been assigned and shared).

---

### 4.4 Tab: Punishment

**Purpose:** Browse, shortlist, and lock in the season's punishment; after standings are confirmed, shows who's been assigned it.

**Components — selection phase (before standings are confirmed or before a punishment is locked in):**
- **Punishment browser** — same underlying list as the public Punishment Ideas page (Section 2.3), filterable by category (embarrassing, physical, financial, time-commitment).
- **"Add to Shortlist" button** per punishment idea — builds a shortlist the league is considering.
- **Shortlist view** — shows everything added, with a **"Remove from Shortlist" action** per item.
- **"Randomly Pick from Shortlist" button** — selects one punishment at random from the shortlist, for leagues that want the suspense/fairness of letting the app decide rather than arguing it out.
- **"Lock In Punishment" button** — finalizes the selected punishment for the season (whether chosen manually or via random pick). Once locked, the selection phase components are replaced by the locked-in view below.
- **Custom punishment option** — a free-text field to add a punishment idea not in the curated list, in case the league wants something custom; this still goes through the same shortlist/lock-in flow.

**Components — locked-in / assigned phase:**
- **Locked-in punishment display** — clearly shows the punishment text that was selected for the season.
- **Assigned member display** — once Standings has been confirmed, this shows which member (the one in last place) the punishment applies to. Before standings are confirmed, this section should indicate that the punishment is locked in but not yet assigned to anyone.
- **"Unlock / Change Punishment" action** — allows reopening the selection phase if the league wants to change their mind before the punishment is actually relevant (e.g., before the draft). Should probably be less prominent than other actions, since it's a correction path, not a primary flow.

---

### 4.5 Tab: Ledger

**Purpose:** Track dues, entry fees, and side bets among league members — who owes whom, for what.

**Components:**
- **Entry list** — each entry shows: who owes, who they owe, amount, and a short description/reason (e.g., "entry fee," "closest score pot," "loser's dinner bet").
- **"Add Entry" button** — opens a form with fields for: from (member), to (member), amount, description. Submits to add a new row to the entry list.
- **"Edit Entry" / "Delete Entry" actions** per row — for correcting mistakes.
- **Net balance summary** — a separate summary view (could be a simple list, not necessarily a chart) showing each member's net position (how much they owe overall or are owed overall), calculated from all entries, so people don't have to manually total up many individual line items.
- **"Mark as Settled" action** — an optional way to mark an individual entry (or a member's full balance) as paid/resolved without deleting the record, so there's still a history of what was owed and settled. (This keeps the ledger functioning as a record, not just a live balance.)
- **Note on scope:** this tab does not process payments. All amount fields are plain numbers the league enters and interprets themselves; there is no payment gateway integration anywhere in this tab.

---

### 4.6 Tab: Rules

**Purpose:** A shared, editable reference document for league rules — tie-breakers, payout structure, punishment terms, anything the league wants written down so it isn't re-litigated every season.

**Components:**
- **Editable text area** — freeform content the league fills in and edits collaboratively. Could be fully freeform, or lightly structured with a few suggested section headers (e.g., "Scoring & Tie-Breakers," "Payouts," "Punishment Terms," "Other Rules") that the league can fill in or ignore.
- **"Save" button** — commits edits to the league record. (Given there's no real-time multiplayer per the implementation plan, this should be an explicit save action, not auto-save on every keystroke, so two people editing around the same time don't conflict mid-sentence.)
- **Last updated indicator** — shows when the rules were last edited, so members can tell at a glance whether they've been kept current.

---

### 4.7 Tab: History

**Purpose:** A permanent, browsable archive of past seasons — final standings, the punishment that season and who it went to, and that season's ledger.

**Components:**
- **Season list** — one entry per archived season (most recent first), showing season identifier/year and a short summary (e.g., who won, who got punished).
- **Season detail view** — clicking into a past season shows its full archived snapshot: final standings, the punishment and who received it, and the full ledger as it stood at archive time. This view is read-only — past seasons should not be editable, since they represent a closed record.
- **"Start New Season" button** — the action that archives the current season's Standings, Punishment, and Ledger tabs into a new History entry, then resets those three tabs to a fresh empty state for the new season. This should include a confirmation step (e.g., "This will archive the current season and start a new one — continue?") since it's a significant, hard-to-undo action.
- **Empty state** — for a brand-new league with no past seasons yet, this tab should clearly explain that history will appear here once a season is archived, rather than showing a confusing blank list.

---

### 4.8 Tab: Settings

**Purpose:** League-level metadata and housekeeping actions that don't belong in any of the season-specific tabs.

**Components:**
- **League name field** — editable, with a "Save" action.
- **Copy League Link** — duplicate of the persistent header action (Section 4.1), included here as well since Settings is a natural place users look for "manage this league" actions.
- **Member list management** — if member names are meant to be consistent across Standings/Ledger/Punishment rather than re-entered per tab, this is where the canonical member list would be managed (add/remove/rename members). (Decide at build time whether member identity is shared across tabs via one canonical list — recommended — or re-entered independently per tab; the former is more consistent but is a data-model decision to confirm before building this section.)
- **Note on access model** — a short, clearly visible explanation that anyone with the league link can view and edit everything in this league (no accounts, no owner enforcement), so this expectation is set rather than discovered as a surprise (per the implementation plan's note in Section 8).
- **No destructive "delete league" action is required for v1** — if added later, it would need strong confirmation, but isn't part of the core feature set and shouldn't be built preemptively.

---

## 5. My Leagues Page

**Purpose:** Shows the leagues this specific device has created or visited, since there are no accounts and this is purely a local, per-device convenience list (per the implementation plan, Section 8).

**Components:**
- **List of leagues** — each entry shows the league name and links to its dashboard.
- **"Remove from this list" action** per entry — removes it from this device's local list only; does not delete or affect the actual league data, since this list is not the source of truth.
- **Empty state** — for a device that hasn't created or visited any leagues yet, with a prompt to create one or paste in a link.
- **Note on scope:** this page has no server-side concept of "this user's leagues" — it only reflects what this browser/device has locally recorded. If someone clears their browser data or switches devices, this list will be empty even though their leagues still exist (they'd need the link again).

---

## 6. Cross-cutting components and behaviors

These aren't separate pages but recur across multiple pages/tabs and are worth defining once.

### 6.1 Copy Link action
Appears in: post-creation confirmation, dashboard header, Settings tab.
**Behavior:** Copies the current league's shareable URL to the clipboard and gives some confirmation that the copy succeeded (e.g., a brief inline confirmation message). Should always copy the *current* league's link, never a stale or default one.

### 6.2 Confirmation prompts
Used for: Confirm Final Standings, Lock In Punishment, Start New Season.
**Behavior:** Any action that meaningfully locks in or archives data — especially anything described as hard to reverse — should require an explicit confirm step rather than firing immediately on a single click. This protects against accidental taps, especially on mobile.

### 6.3 Save vs. auto-save
Per the "no real-time multiplayer" decision in the implementation plan, most editable content (Rules tab, Ledger entries, Standings) should use **explicit save actions** rather than continuous auto-save, to minimize the chance of one person's in-progress edit being silently overwritten by another person's save. Exception: simple, atomic actions (like adding one ledger entry or removing one punishment from a shortlist) can save immediately since they're self-contained single operations, not partial edits to a larger document.

### 6.4 Loading / not-yet-loaded states
Since league data is fetched on demand (not statically baked), every in-dashboard tab needs a clear loading state while data is being fetched, and a clear error state if the fetch fails (distinct from the 404 "league not found" page — this is for transient failures, not invalid links).

---

## 7. Navigation summary (how pages connect)

- **Landing Page** → Create League → **League Dashboard** (new league, Standings tab or a welcome state shown first)
- **Landing Page** → "I have a link" → **League Dashboard** (existing league)
- **Landing Page** → How It Works / Punishment Ideas (informational detours, both link back to Create League)
- **League Dashboard** → tab navigation between Standings / Punishment / Ledger / Rules / History / Settings (no page reload conceptually — these are views within one dashboard)
- **History tab** → Season detail view (drill-in, read-only) → back to History list
- **My Leagues** (accessible from anywhere, e.g., a persistent nav element outside the dashboard) → any previously visited **League Dashboard**
- **Invalid league link** → 404 / League Not Found → Create League or Landing Page

---

## 8. Notes for whoever builds this

- **Tabs vs. separate routes:** whether the six dashboard tabs are implemented as actual separate URLs (e.g., `/league/[id]/ledger`) or as client-side tab state on one route is an implementation detail, not specified here — but using separate routes is worth considering since it makes individual tabs linkable/bookmarkable (e.g., sharing a direct link to the Ledger).
- **Mobile vs. desktop layout** is intentionally not addressed in this document, since that's a visual/layout concern, not a functional one — every component described here needs to work on both, but how they're arranged is a design decision.
- **Empty states matter more than usual here** because this app has no demo data, no live data feed, and nothing populates automatically — nearly every tab can be completely empty for a brand-new league, and each one needs a clear explanation of what to do next rather than looking broken.
- **This guide assumes the data model and feature boundaries from the implementation plan** (no accounts, no file uploads, no live sports data, no payment processing) — if any of those constraints change, several components in this guide (especially Settings and Ledger) would need to be revisited.
