# Store Listing Optimization Plan

Analysis of the live listing
(https://chromewebstore.google.com/detail/shortcuts-for-gmail-snooz/flmgepcbdagmdfpejccjdbjlabmimhcb)
vs. competing Gmail keyboard-shortcut extensions, search-position audit, and
ready-to-paste copy.

Research date: 2026-12. Positions/rating counts re-checked via the public
store pages.

---

## 1. Current state of the listing

| Field | Current value | Assessment |
| :--- | :--- | :--- |
| Name | Gmail Keyboard Shortcuts: Snooze, Search & Navigate | ✅ Renamed in v1.1.0 (was "Shortcuts for Gmail: …", missing "Keyboard") |
| Short description | "Keyboard shortcuts for Gmail: one-key snooze & unsnooze, search by sender or subject, jump to unread or spam. No data collected." | ✅ Updated in v1.1.0 (128 chars, keyword-rich) |
| Detailed description | Full keyword-rich copy | ✅ Written — paste from CHROME_WEB_STORE.md |
| Users / ratings | 5 users, 0 ratings | ❌ No engagement signals — see §5.4 |
| Screenshots / video | 5 screenshots + 1 YouTube video | ✅ Quantity good; quality not yet audited (see §6) |
| Privacy disclosure | "Will not collect or use your data" | ✅ Best-in-class |
| Size | 20.46 KiB | ✅ Differentiator — lead with it |
| Developer fields | Email only, no website | ⚠️ Add GitHub link |
| Privacy policy URL | `raw.githubusercontent.com/.../PRIVACY.md` | ⚠️ Use a rendered GitHub Pages page |
| Language | English only | ⚠️ CWS ranks per-locale; low priority for now |

## 2. Comparable extensions

### Direct feature competitors (keyboard shortcuts for Gmail)

| Extension | Rating | Users / ratings | Model | Overlap with yours | Their weakness vs. you |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Gmail Shortcuts** | 5.0 | n/a | Free | Command bar + shortcut suite | Requires Gmail native shortcuts ON; command-bar overhead for simple actions |
| **CMDK for Gmail** | 4.9 (69 ratings) | 1,000 users | $5/mo after 15-day trial | Hotkeys, snooze (natural language) | Paid, 1.67 MiB, declares "User activity" collection, read receipts |
| **Keyline** | 5.0 | **8 users** | Free, MIT, OSS | Palette, snooze presets, split inbox | Requires Gmail native shortcuts ON; bigger scope than promised minimalism |
| **Inbox Keys** | 5.0 (6 ratings) | n/a | Free, OSS | Palette, hotkeys, split inbox, calendar | Same |
| **Gmail Shortcuts Plus** | 5.0 (3 ratings) | n/a | Free | Prev/next email navigation only | Single feature |
| **My Shortcut Keys for Gmail** | 0.0 | n/a | Free | Delete/archive/undo, remappable keys | No ratings, no snooze/search |
| **Gmail Quick Search Buttons** | 5.0 | n/a | Free | Custom search shortcuts (≈ your `;` and `'`) | Buttons, not keys; no snooze |
| **Quick Sender Search for Gmail** | 0.0 | n/a | Free | Sender search (≈ your `;`) | 0.0 rating, single feature — yet ranks #1 for "search by sender gmail" on name match |

### Snooze-focused competitors (you rank #4 among them for "gmail snooze")

| Extension | Rating | Notes |
| :--- | :--- | :--- |
| Send and Snooze for Gmail | 5.0 | #1 for "gmail snooze" |
| Snooze & Follow-up Reminders (cmdk.email) | 5.0 | Same dev as CMDK |
| Inbox Radar | 4.6 | Snooze, follow-up, AI reminders |

**Key insight:** the entire "Gmail shortcuts" niche on the store is tiny —
Keyline has 8 users, Gmail Shortcuts Plus has 3 ratings. CMDK (1,000 users) is
the only real incumbent, and it's paid. **The bar for page 1 is a handful of
reviews and installs**, not thousands.

### Where you win (say it explicitly — nobody else can claim all of these)

1. **Smallest possible footprint**: 20 KiB, only `storage` permission, matches
   only `mail.google.com`, zero network requests (verifiable — open source).
   CMDK declares "User activity" collection; you declare nothing.
2. **No dependency on Gmail's native keyboard shortcuts setting** — Gmail
   Shortcuts and Keyline both require the user to enable it in Gmail settings
   first; your extension drives Gmail's own UI directly.
3. **Works in restricted/corporate environments** where heavyweight extensions
   are blocked by IT policy.
4. **Fully configurable** — every key remappable.
5. **Free forever, no account, no trial** — vs. CMDK's $5/mo.

## 3. Search position audit (checked 2026-12)

| Query | Your position | Who's ahead |
| :--- | :--- | :--- |
| `gmail snooze` | **#4** ✅ | Send and Snooze, Snooze & Follow-up (cmdk), Inbox Radar |
| `shortcuts for gmail` (your own name) | **#9** ⚠️ | Gmail Shortcuts, CMDK, Todoist, Nudges, Inbox Keys, My Shortcut Keys, Gmail Shortcuts Plus, Keyline |
| `gmail shortcuts` | not in top 10 ❌ | Gmail Shortcuts, CMDK, Nudges, Todoist, Inbox Keys, … |
| `gmail keyboard shortcuts` | not in top 10 ❌ | CMDK, Gmail Shortcuts, Delete Key, Nudges, Keyline, Todoist, … |
| `gmail hotkeys` | not in top 10 ❌ | CMDK, Gmail Shortcuts, Inbox Keys, Todoist, Nudges, Keyline, Plus |
| `search by sender gmail` | not in top 10 ❌ | **Quick Sender Search (0.0 rating!)**, Gmail Sender Icons, Gmail Sender Info, … |

Two conclusions:

1. **You already rank for snooze queries** — "Snooze" in the name works. The
   mechanism is understood: name + short description carry you.
2. **You are invisible for "keyboard"/"hotkeys"/"sender" queries.** The word
   "keyboard" appears nowhere in your name; "hotkeys" and "sender-search"
   phrasing appear nowhere at all (your 2-sentence detailed description has no
   keyword surface). Extensions with 0.0 ratings outrank you on pure
   name/keyword relevance — which proves text relevance dominates at the
   bottom of this niche, and you can climb without waiting for reviews.

## 4. How CWS search ranking works (practical model)

Weighted roughly in this order:

1. **Text relevance** — item **name** (heaviest), short description, detailed
   description, review text. Exact name match > partial.
2. **Engagement** — install count, install velocity, uninstall rate, active
   users.
3. **Rating count and average** (quality-weighted; recent reviews matter).
4. **Badges** — "Featured" (editorial), "Follows recommended practices".
5. **Freshness** — recently updated items get a nudge.
6. **Locale** — results are ranked per language; English-only listings don't
   compete in other locales.

Policy guardrail: keyword use must stay readable and relevant. "Excessive or
irrelevant keywords" is a listed spam reason — write prose, not keyword dumps
(CMDK gets away with a lot, but don't copy the worst of it).

## 5. Search improvement plan (prioritized)

### 5.1 Rename to include "Keyboard" (heaviest-weighted field) — ✅ DONE in v1.1.0

The highest-volume relevant queries are `gmail keyboard shortcuts` /
`gmail shortcuts`, not "shortcuts for gmail". Applied:

> **Gmail Keyboard Shortcuts: Snooze, Search & Navigate** (51 chars, limit 75)

This keeps "Snooze" and "Search" (your two ranking wins) and adds "Keyboard".

### 5.2 Expand the detailed description — ✅ DONE

Applied copy lives in [CHROME_WEB_STORE.md](CHROME_WEB_STORE.md); paste it
into the dashboard field when publishing v1.1.0. It adds the missing keyword
surface: keyboard shortcuts, hotkeys, key bindings / keybindings, custom
keys, search by sender, find emails from a sender, search by subject, snooze,
unsnooze, jump to unread, spam, triage, navigation, productivity, open
source, privacy.

### 5.3 Win the long tail first (realistic near-term wins)

Queries with weak competition where a description keyword pass + a few
installs should put you top-3:

- `gmail snooze shortcut` (you're already #4 for the head term)
- `gmail search by sender` / `gmail find emails from sender` — currently owned
  by a 0.0-rated extension
- `gmail unsnooze` — you may be the only extension advertising it
- `gmail jump to unread` / `gmail unread shortcut`
- `gmail spam shortcut`
- `snooze menu keyboard`

### 5.4 Get the first 5–10 ratings

The niche is tiny (Keyline: 8 users; Plus: 3 ratings). Sources: r/gmail,
Hacker News (Show HN), Gmail/vim power-user communities, the GitHub README,
colleagues in corporate environments (your target niche). Ask in the
description too (see copy). Note review **text** is also indexed for search.

### 5.5 External install velocity

CWS rewards installs (and punishes uninstalls). A Show HN / Reddit post that
drives a burst of installs is the fastest ranking mover for a 5-user
extension. Track weekly position for the queries in §3 to measure what works.

### 5.6 Hygiene factors

- Add the GitHub repo URL to the developer "website" field.
- Move the privacy policy to a rendered GitHub Pages page.
- Verify the "Follows recommended practices" badge is granted in the dashboard.
- Ship small regular updates (freshness signal + "actively maintained" story).
- Later: additional languages (per-locale ranking; CMDK ships 15).

## 6. Screenshot audit — TODO (could not view images in this session)

General best practices to verify against:

1. Screenshot 1 is the hero — snooze HUD visible with a baked-in caption like
   "Snooze any email with one key".
2. Each screenshot sells one feature with a short caption (the store shows no
   alt text to users).
3. Show the `;` sender-search result (search box with `from:…` filled in) —
   it's your most visually self-explanatory feature.
4. Show the options page once (proves remappability).
5. 1280×800 is correct; keep text large enough to read at thumbnail size.

## 7. Detailed description — ✅ moved to CHROME_WEB_STORE.md

The ready-to-paste copy now lives in
[CHROME_WEB_STORE.md](CHROME_WEB_STORE.md) ("Detailed description" section),
single source of truth for the dashboard submission.

## 8. Short description — ✅ applied variant 3 (adapted, 128 chars)

> Keyboard shortcuts for Gmail: one-key snooze & unsnooze, search by sender or
> subject, jump to unread or spam. No data collected.

Kept for future A/B tests:

1. One-key Gmail snooze, search by sender or subject, jump to unread — extra
   shortcuts that stay out of your way. *(v1.0.0 original)*
2. Snooze email with one key. Search by sender, subject, or unread. Tiny,
   private, free Gmail keyboard shortcuts.
3. Keyboard shortcuts for Gmail: one-key snooze & unsnooze, search by sender or
   subject, jump to unread or spam. No data collected. *(v1.1.0 — current)*

## 9. Position-tracking checklist (re-run weekly)

```text
lightpanda fetch --dump markdown \
  'https://chromewebstore.google.com/search/<QUERY>?hl=en'
```

Queries: gmail snooze · gmail shortcuts · gmail keyboard shortcuts ·
gmail hotkeys · shortcuts for gmail · search by sender gmail ·
gmail unread shortcut · gmail unsnooze
Record rank + who's ahead; correlate with review/install changes.
