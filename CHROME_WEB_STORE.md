# Chrome Web Store Submission Data

Reference data for the Chrome Web Store developer dashboard listing and review
forms for this extension. The listing strategy and competitive analysis live in
[STORE_OPTIMIZATION.md](STORE_OPTIMIZATION.md).

## Listing information

| Field | Value |
| :--- | :--- |
| **Name** | Gmail Keyboard Shortcuts: Snooze, Search & Navigate |
| **Short description** (manifest, ≤132 chars) | Keyboard shortcuts for Gmail: one-key snooze & unsnooze, search by sender or subject, jump to unread or spam. No data collected. |
| **Category** | Productivity |
| **Language** | English |
| **Version** | 1.1.0 |

Rename rationale: "gmail keyboard shortcuts" is the highest-volume relevant
search query; the item name is the heaviest-weighted field in Chrome Web Store
search ranking. "Snooze" and "Search" are kept because the extension already
ranks #4 for "gmail snooze" on the strength of those words.

"Gmail Keyboard Shortcuts" is nominative use of the Gmail trademark to
indicate compatibility, per Google's branded-content guidelines; the extension
is not affiliated with or endorsed by Google.

## Detailed description (paste into the dashboard field)

```text
One-key Gmail snooze, instant search by sender or subject, and jump-to-unread
navigation — a tiny, private layer of extra keyboard shortcuts and hotkeys for
Gmail. No account, no servers, no subscription. Works inside the Gmail you
already use.

⚡ KEYBOARD SHORTCUTS THAT STAY OUT OF YOUR WAY
• ; — find every email from the sender of the message you're reading
• ' — find every email with the same subject (Re:/Fwd: stripped automatically)
• gu — jump to all unread email (is:unread)
• gj — jump straight to Spam / Junk
• gg / G — jump to the first / last email in any list
• ]] / [[ — next / previous page of any list (Inbox, Sent, Search…)

⏰ SNOOZE AND UNSNOOZE AT THE SPEED OF THOUGHT
When Gmail's Snooze menu is open, one key does it all:
• t — snooze until Tomorrow • w — Next week • m — Later this week
• d — open the date & time picker
• 1 / 2 / 3 — pick Gmail's suggested times (Later today, This weekend…)
• u — unsnooze an already-snoozed email
A floating HUD shows the available keys whenever the menu opens, so there's
nothing to memorize.

🔑 FULLY CUSTOM KEY BINDINGS
Every shortcut is remappable from the options page: swap any key, disable the
ones you don't use, toggle the HUD, set its timeout. Settings sync across
your own browsers via Chrome sync.

🔒 PRIVATE BY DESIGN
• The only permission is "storage" — used solely to remember your keybinds
• Runs only on mail.google.com — never reads, modifies, or touches any other site
• Zero network requests — no analytics, no trackers, no ads, no servers
• 20 KiB package — auditable in seconds
• Collects nothing. Works offline. Forever free and open source (GPL-3.0).

🏢 BUILT FOR CORPORATE & RESTRICTED ENVIRONMENTS
Heavyweight Gmail extensions request broad permissions that IT policies block.
This one needs only storage access on Gmail pages, so it installs where other
productivity extensions can't — and it never intercepts keystrokes while you
type in a draft, search box, or any input field.

🚀 GET STARTED
1. Click "Add to Chrome"
2. Open Gmail
3. Hover the snooze (clock) icon, or press ; on any email — that's it
No setup, no Gmail settings to change (works even with Gmail's own keyboard
shortcuts disabled).

💬 FEEDBACK & SOURCE
Open source: github.com/kksat/gmail-shortcuts-extension
Found a bug or want a shortcut? Open a GitHub issue.
If it saves you time, a quick review here helps other people find it.

Gmail is a trademark of Google LLC. This extension is not affiliated with or
endorsed by Google.
```

## Dashboard checklist (per store-optimization plan)

Apply these in the developer dashboard when publishing v1.1.0:

- [ ] Paste the detailed description above into the "Detailed description" field
- [ ] Set the developer **website** field to
      `https://github.com/kksat/gmail-shortcuts-extension`
- [ ] Replace the privacy-policy URL (currently
      `https://raw.githubusercontent.com/kksat/gmail-shortcuts-extension/refs/heads/main/PRIVACY.md`)
      with a rendered GitHub Pages page, e.g.
      `https://kksat.github.io/gmail-shortcuts-extension/privacy.html`
- [ ] Verify the "Follows recommended practices for Chrome extensions" badge is
      granted (requirements already met: MV3, no remote code, limited
      permissions, published privacy policy)
- [ ] Reorder screenshots: #1 = snooze HUD in action with a baked-in caption;
      include one shot of the `;` sender search and one of the options page
- [ ] Publish, then re-check search positions (see STORE_OPTIMIZATION.md §9)
- [ ] Announcement posts for install velocity + first reviews: r/gmail,
      Hacker News (Show HN), GitHub README badge

## Single purpose

> Adds keyboard shortcuts to Gmail so users can snooze emails with single keys,
> search by sender or subject, and navigate their inbox (unread, spam, list
> jumping, pagination) without touching the mouse.

Narrow scope notes (useful if the reviewer asks for clarification):

- The extension does one thing: keyboard-driven control of Gmail's existing
  snooze, search, and navigation features. It adds no unrelated functionality.
- It works only on `https://mail.google.com/*` pages.
- It makes no network requests of its own and collects no data.

## Permission justification

### `storage`

> The `storage` permission is used solely to persist the user's own settings
> from the extension's Options page: custom shortcut keys (unsnooze, snooze
> presets), toggles for individual shortcuts, HUD visibility, and HUD timeout.
> Settings are saved locally (via `chrome.storage`, with `sync` for convenience
> across the user's own browsers). No other data is read, written, or
> transmitted. Without this permission the extension could not remember the
> user's keybind preferences between sessions.

### Host access: `https://mail.google.com/*` (content script match pattern)

> A content script must run on Gmail pages to deliver the extension's single
> purpose: it listens for keyboard input (never while the user is typing in a
> draft, search box, or other input field), detects when Gmail's Snooze menu is
> open, and triggers Gmail's own search, navigation, and snooze actions by
> simulating clicks on Gmail's existing UI. The match pattern is limited to
> `https://mail.google.com/*`; the extension does not run on, read, or modify
> any other website.

## Privacy practices (dashboard declaration)

- **Data collected**: None. Declare "I do not sell or transfer to third
  parties" and no data use disclosures, since the only stored data is the
  user's own shortcut settings, kept on their own browser.
- **Remote code**: None. All code is bundled in the extension package; there
  are no network requests (`scripts/check-no-network.sh` verifies this).
- **Broad host permissions**: Not used. Access is limited to Gmail pages.
