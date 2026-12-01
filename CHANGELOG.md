## 1.1.0 — 2026-12-01 (Cris-Oblea fork)

### Added

- Channel-name translation per server (server right-click → "Translate channel names"), shown next to the original name.
- Per-channel outgoing translation: right-click a channel → "Send messages in…" to send everything you write there in that language. If translation fails the message is not sent and the text stays in the chat box.
- Interface language setting: English (default), Español, Русский. All menus and labels were previously hard-coded in Russian.

### Changed

- Default target language is now English (was Russian).
- "Only New Messages" is now off by default, so channel history is translated while scrolling.

### Fixed

- Translations below messages lost their line breaks (lists became a single line).
- Build failure on current Vencord: `Button` and `Text` moved from `@webpack/common` to `@components`.
- Translated text was invisible on current Discord (used the removed `--text-normal` color variable; now `--text-default`).
- "Replace Original" patch depended on minified variable names and broke on Discord rebuilds; it now matches any identifier.
- Bulk message deletion never cleared cached translations (`handleMessageDeleteBulk` passed message IDs where objects were expected).
- `useEffect` cleanups returned a boolean instead of nothing.
- Invalid plugin tag `"Translation"` (not a Vencord plugin tag).

## 1.0.0 — 2026-08-16

Initial public release.

### Included

- Automatic translation for selected Discord channels
- Original-message replacement with on-demand original viewing
- 16 target languages
- Target-language-aware foreign-text filtering
- Translation queue and concurrent-request limit
- Persistent translation cache
- Minimum-length and content filters
- Bot/self-message controls
- Only-new-messages mode
- Channel context-menu controls

### Known limitations

- Reply-preview translation is not included.
- Embed translation is currently disabled.
- Language detection is heuristic for short or ambiguous messages.
- The plugin relies on Vencord and Discord internals and may require updates after client changes.
