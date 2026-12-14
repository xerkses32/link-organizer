# Privacy Policy – History Trail

_Last updated: December 14, 2026_

History Trail is a Chrome extension that shows and manages your browsing history. It has no server, no account and no analytics. The developer never receives any of your data.

## What the extension processes, and where

| Data | Why | Where it stays |
| --- | --- | --- |
| Browsing history (addresses, titles, visit times, how you got to a page) | Timeline, search, “Your searches”, “How did I get here?” | Chrome’s own history and a local archive (IndexedDB) in your browser profile |
| Time a page was in front | “Read” filter and project times | Local archive. Can be turned off in the settings |
| Settings, blocked and kept websites, projects | Your preferences | `chrome.storage.local` on this device |
| Downloads list (only if you allow it) | Show where a file came from | Read from Chrome when you open the view; not stored |

Nothing is sent anywhere. The extension makes no network requests except loading page icons from Chrome itself.

## Deleting

- Delete single visits, days, sessions, pages or whole websites at any time. They are removed from Chrome’s history and the archive.
- “Delete archive” in the settings (Data tab) removes the archive and all reading times.
- Uninstalling the extension removes the archive and all settings.

## Permissions explained

- **history** – read, show and delete your browsing history.
- **tabs** – open pages, and know which page is in front to measure reading time.
- **sessions** – show recently closed tabs and tabs from your other devices.
- **storage, unlimitedStorage** – keep settings and the archive on your device, also beyond Chrome’s 90 days.
- **alarms** – keep the archive up to date and run the automatic clean-up you set up.
- **idle** – stop measuring reading time while you are away.
- **contextMenus** – right-click actions such as “Delete this page from history”.
- **sidePanel** – show History Trail in Chrome’s side panel, if you like.
- **favicon** – show the icons of websites from Chrome’s cache.
- **downloads** (optional, only when you ask for it) – show your downloads and the page they came from.

The extension replaces Chrome’s history page (chrome://history) so Cmd/Ctrl+Y opens History Trail.

## Contact

Questions: open an issue in the project’s repository.
