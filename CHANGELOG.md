# BotGhost Studio changelog

## 0.6.1
### Changed
- The full-screen body and response popups now use the same size as the compressed tree editor.

### Removed
- The Full screen / Restore resize button on dialogs, which 0.6.0 had added.

## 0.6.0
### Fixed
- Unfolding an object no longer unfolds the objects folded inside it. This applies to the gutter arrow, the `⋯ N lines` placeholder and the unfold-at-cursor shortcut. Expand all / Collapse all are unchanged.

### New
- **Full screen** button on the request body editor and the response viewer. It opens the editor in a popup, the same kind as the compressed tree editor.
  - The body popup has Format, Minify, Expand all, Collapse all, Copy, a path bar with Copy path, and a lint status.
  - **Done** (or Esc) applies your edits to the request body. **Discard changes** drops them.
  - The response popup is read-only.
- Full screen / Restore toggle in the header of every wide dialog (removed in 0.6.1).

## 0.5.0
### New
- Folding and syntax highlighting now work in very large JSON (tested at about 1 MB and about 100,000 folds).
  - Fold arrows appear on huge objects before their closing bracket is visible.
  - Highlighting no longer stops part-way down the file.

### Changed
- Own fold engine and highlighter replace CodeMirror's parser-based ones, which only covered a limited distance past the viewport.
- Collapse all now collapses every nested object, not just the outermost ones. It leaves the root bracket open.
- Collapse all is much faster on large files (about 100 ms for 100,000 folds).
- Searching into a folded section opens only the path that leads to the match.
- Folds follow the text when you edit above them.

### Added
- New shortcuts: Ctrl/Cmd+Shift+[ and Ctrl/Cmd+Shift+] to fold and unfold at the cursor. Ctrl/Cmd+Alt+[ and Ctrl/Cmd+Alt+] to collapse or expand everything.

## 0.4.0
### New
- Option **Largest body to keep (MB)**: 0.5–10 MB, default 2. Applies to new captures at once, with no reload.
- Total memory budget of about 256 MB for captured bodies. The oldest bodies are dropped first and show "Dropped to free memory".

### Changed
- The limit now covers captured request bodies as well as responses. Over-limit requests and responses stay in the Captured list without their body and show a note.
- The hint under "Also capture response bodies" matches the new setting.

## 0.3.1
### Changed
- Exports of saved requests are minified into one compact line, including JSON bodies. A header's `on` flag is only written when it is `false`.
- Import prettifies JSON bodies again, so requests look the same as before the export.
- Duplicate detection ignores body formatting. Re-importing a file, or importing a minified file into pretty-printed saves, skips every request as a duplicate.

### Fixed
- Invalid or half-typed JSON bodies are left exactly as typed during import and export.

## 0.3.0
### New
- **Import…** and **Export…** buttons on the Saved tab.
  - Export downloads `botghost-studio-saved-<date>.json`. It asks about Authorization/cookie headers and can replace them with `{{placeholders}}`.
  - Import adds requests to the top of the list, skips identical ones, renames same-name different-content ones (e.g. `name (2)`), and reports counts.
- Release zips are named with their version, e.g. `botghost-studio-v0.3.0.zip`.

### Fixed
- Cancel in "Import from cURL" no longer shows a "Not a curl command" message.

## 0.2.3
### Changed
- Captured, History and Saved lists show only the last path segment, e.g. `/save` or `/importCommand`.
  - The `[subdomain]` prefix is kept for BotGhost hosts.
  - If the last segment is only an ID (digits, UUID, long hex), the label keeps the segment before it.
  - Other hosts keep their hostname.
  - Query strings are dropped from labels, and the full URL appears on hover.
- Long labels are truncated with `…` and no longer cover the method or status code or cause sideways scrolling.

### Fixed
- `background.js` had stray `});` lines at the end, so Firefox could not load it. Capture, header override and the toolbar button depended on it.

## 0.2.2
### New
- Expand all / Collapse all buttons in the compressed tree popup. All JSON editors except the Variables dialog now have them.

## 0.2.1
### New
- Expand all / Collapse all buttons on the request body and response toolbars.
- Keyboard shortcuts Ctrl/Cmd+Alt+[ and Ctrl/Cmd+Alt+].

## 0.2.0
### New
- **Compressed tree editor.** Hover a string that decodes as LZString JSON, or press Ctrl/Cmd+Shift+E in it, to open a popup with the tree decompressed and prettified.
  - Save re-minifies, compresses and replaces the string in the request body. Invalid JSON is rejected with the error position.
  - In a response, the popup is read-only and offers Copy compressed.
  - Base64 and URI-safe LZString are both handled, and large IDs keep every digit.
  - The popup has Format, Copy compressed, folding and search.

## 0.1.0
### New
- First release: a Firefox extension with a GUI for working with BotGhost's REST API.
  - JSON editor (CodeMirror 6) with linting, folding, search, `{{variable}}` autocomplete and a path bar. Large IDs stay exact.
  - HTTP request editor: method, URL, params, headers, body, auth cookie and Origin/Referer options, timeout, and cURL import/export.
  - Saved requests, History, and a Captured tab for requests the BotGhost dashboard makes (request and response bodies).
  - Variable sets with dynamic values (`{{$timestamp}}`, `{{$uuid}}`, …).
