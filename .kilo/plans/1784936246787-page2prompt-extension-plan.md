# Page2Prompt Browser Extension Plan

## Goal
Build a Chrome + Firefox (Manifest V3) extension that converts any webpage into clean Markdown via context menu ("Page2Prompt") and keyboard shortcut (Alt+M), displaying results in a dedicated preview tab with toggle controls, clipboard copy, and download.

## Architecture

### Extension Identity
- Name: Page2Prompt
- Manifest Version: 3
- Servicer Worker: `background/service-worker.js`

### Trigger Flow
1. User triggers via right-click context menu OR keyboard shortcut (Alt+M)
2. Background service worker identifies the active tab
3. Service worker injects extraction scripts:
   - `lib/readability.js` (Mozilla Readability - main content extraction)
   - `lib/turndown.js` (Turndown - HTML to Markdown conversion)
   - `content/extractor.js` (DOM extraction logic)
4. `extractor.js` runs in the page's isolated world, has full DOM access
5. Extraction result is sent back via `chrome.runtime.sendMessage`
6. Background receives markdown, stores it temporarily in `chrome.storage.local`
7. Background opens the preview tab at `preview.html?id=<uuid>`
8. Preview tab reads storage, renders Markdown, displays controls

### Permissions Required
- `activeTab` - inject scripts into current page
- `scripting` - `chrome.scripting.executeScript`
- `storage` - temporary markdown pass-through
- `contextMenus` - right-click menu
- `host_permissions`: `["<all_urls>"]` - access page DOM on any URL

### File Structure
```
page2prompt/
  manifest.json
  background/
    service-worker.js
  content/
    extractor.js
  lib/
    readability.js
    turndown.js
    marked.js
  preview/
    preview.html
    preview.js
    preview.css
  icons/
    icon16.png
    icon48.png
    icon128.png
```

## File-by-File Responsibilities

### `manifest.json`
- Extension metadata (name, version, description)
- Permissions and host permissions
- Background service worker declaration
- Context menu registration at install (in service worker)
- Commands declaration: `convert-page` with `Alt+M` suggested key
- Extension action popup (optional but standard; triggers same extraction)
- Web accessible resources for preview page

### `background/service-worker.js`
- `chrome.runtime.onInstalled` - register context menu item: `Page2Prompt` (contexts: `["page"]`)
- `chrome.runtime.onMessage` - listener for extraction results from injected scripts
- `chrome.contextMenus.onClicked` - calls `injectExtractor(tab.id)`
- `chrome.commands.onCommand` - queries active tab and calls `injectExtractor()`
- `chrome.action.onClicked` - queries active tab and calls `injectExtractor()`
- `injectExtractor(tabId)`:
  - Calls `chrome.scripting.executeScript` with files array: `[lib/readability.js, lib/turndown.js, content/extractor.js]`
  - Files injected sequentially into same isolated world so libraries are available to extractor
- `handleExtraction(result, tabId)`:
  - Generates UUID key
  - Stores `{ "preview-<id>": { markdown, title, url } }` in `chrome.storage.local`
  - Creates tab: `chrome.runtime.getURL("preview.html") + "?id=" + id`
  - Optionally cleans up temp storage after 60 seconds

### `content/extractor.js`
- Bunlded with Readability and Turndown available globally
- Clones the document: `document.documentElement.cloneNode(true)`
- Passes clone to `new Readability(documentClone).parse()`
  - Handles `null` result (no readable content) by sending error message
- Extracts: `title`, `content` (HTML), and optionally `excerpt`
- Creates `new TurndownService()`
- Optionally configures Turndown: preserve headings, code blocks, tables
- Converts HTML to Markdown string
- Sends message to background:
  ```javascript
  chrome.runtime.sendMessage({
    type: "extraction-result",
    markdown: markdown,
    title: article.title,
    url: document.location.href,
    byline: article.byline || "",
    length: article.length
  });
  ```

### `preview/preview.html`
- Container layout: header (title), controls bar, content area, footer
- Controls: toggle switches for "Show Images", "Show Links", "Show Metadata"
- Buttons: "Copy to Clipboard", "Download .md"
- Content area: split view or tabbed view between Rendered HTML preview and Raw Markdown textarea
- Includes `marked.js` for Markdown rendering

### `preview/preview.js`
- On load: reads URL parameter `?id=`
- Reads `preview-<id>` from `chrome.storage.local`
- Populates raw textarea with markdown
- Applies Rendered preview via `marked.parse(markdown)`
- Toggle handlers:
  - Show Images: regex removes `![]()` and `<img...>` from markdown text, re-renders
  - Show Links: regex keeps text but strips URLs from `[]()`, re-renders
  - Show Metadata: filters header lines containing `# title` and `Source:` prefix, re-renders
  - All toggles modify the textarea content as source of truth, then re-render
- Copy button: `navigator.clipboard.writeText(textarea.value)`
- Download button: creates `Blob` with MIME type `text/markdown`, triggering `<a download="page.md">`
- On unload: removes temp key from `chrome.storage.local`

### `preview/preview.css`
- Clean, readable layout
- Toggle switches styled consistently
- Split-pane or swipeable raw/render views
- Monospace font for raw markdown
- Serif/sans-serif readable typography for rendered preview
- Responsive for different screen sizes

### `lib/readability.js`
- Mozilla Readability library (standalone build)
- Source: `https://github.com/mozilla/readability` (not fetched live; bundled)

### `lib/turndown.js`
- Turndown HTML-to-Markdown converter (standalone build)
- Source: `https://github.com/mixmark-io/turndown` (not fetched live; bundled)

### `lib/marked.js`
- Marked Markdown parser (standalone build)
- Source: `https://github.com/markedjs/marked` (not fetched live; bundled)

## Important Design Decisions

- **Manifest V3 chosen** over V2 for Chrome and modern Firefox compatibility
- **Dynamic injection** preferred over static `content_scripts` to avoid injecting into every page load
- **Temporary chrome.storage.local** used for passing large markdown payloads between background and preview tab (avoids URL length limits)
- **Post-filter markdown** in preview rather than during extraction. Extract full content once, preview toggles apply filters to markdown text with regex, then re-render. This keeps the preview tab stateless with respect to DOM.
- **Error handling**: if Readability returns null, preview tab shows gracefully degraded raw text fallback
- **Security**: `chrome.scripting.executeScript` injects into specific tab only; user gesture required by browser for activeTab injection

## Failure Modes & Mitigations

- **Page is not a readable article**: `extractor.js` detects `null` from Readability, sends raw text fallback via `document.body.innerText`
- **Injection blocked**: Same-origin restrictions or restrictions on chrome:// URLs. Service worker catches error and shows chrome.notification or silently fails
- **Very large pages**: markdown stored in chrome.storage.local (limit ~5MB total, ~10MB in practice). Adequate for most articles
- **Service worker terminated**: Service worker stays alive long enough for `chrome.scripting.executeScript` callback. If terminated before callback, extension silently fails (browser retries)
- **Preview tab opens before storage is ready**: `chrome.scripting.executeScript` completes before `chrome.tabs.create`, so storage is populated

## Validation Plan

1. Load unpacked extension in Chrome via `chrome://extensions`
2. Navigate to a news article (e.g., a blog post)
3. Trigger via `Alt+M` or right-click context menu
4. Verify preview tab opens with clean Markdown
5. Verify toggle controls work:
   - Images toggled off: removed from rendered preview
   - Links toggled off: link text remains, URLs removed
   - Metadata toggled off: header removed
6. Verify Copy to Clipboard pastes clean Markdown
7. Verify Download creates `.md` file
8. Test in Firefox via `about:debugging` -> Load Temporary Add-on

## Open Questions Resolved

- **Where do libraries come from?**: Download known-release UMD bundles from GitHub releases into `lib/`. No CDN or live download.
- **Does preview tab need a popup?**: No. Full dedicated tab per spec.
- **What format for download?**: UTF-8 encoded `.md` file with `.md` extension and original title as filename.
- **Should extraction happen page-by-page or whole site?**: Page-by-page (current active tab only).
