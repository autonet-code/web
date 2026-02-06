# Web Connector — Operating Protocol

This project gives you (Claude) control over the user's real Chrome browser. You can navigate pages, read content, click buttons, fill forms, take screenshots, and run arbitrary JavaScript — all through simple HTTP calls to `localhost:9223`.

## Quick reference

```
API base:  http://127.0.0.1:9223
Relay:     http://127.0.0.1:9222
```

All interaction goes through `requests.get()` / `requests.post()` to the API. You do not need WebSockets.

## Startup sequence

Three processes must be running, started in this order:

```bash
# 1. Relay server (port 9222)
python relay.py

# 2. Chrome with extension loaded (extension auto-connects to relay)
#    On Windows:
"C:\Program Files\Google\Chrome\Application\chrome.exe" \
  --load-extension="C:\code\web\extension" \
  --disable-session-crashed-bubble \
  --hide-crash-restore-bubble \
  --profile-directory=Default

# 3. HTTP API gateway (port 9223, connects to relay)
python browser.py
```

Run each in a separate background shell. Wait 2-3 seconds between steps.

### Verifying the stack is up

```python
import requests

# Check relay
r = requests.get("http://127.0.0.1:9222/json/version")
info = r.json()
assert info["extensionConnected"] == True  # extension must be connected

# Check API gateway
r = requests.get("http://127.0.0.1:9223/status")
status = r.json()
assert status["connected"] == True  # gateway connected to relay
```

If `extensionConnected` is False, Chrome isn't running with the extension or hasn't connected yet. Wait a few seconds and retry.

## Core workflow

Every interaction follows this pattern:

### 1. Find or create a tab

```python
# List existing tabs
r = requests.get("http://127.0.0.1:9223/tabs")
tabs = r.json()  # [{"id": "12345", "title": "...", "url": "..."}, ...]

# Or open a new tab (auto-attaches)
r = requests.post("http://127.0.0.1:9223/navigate", json={"url": "https://example.com"})
result = r.json()  # {"target_id": "...", "session_id": "...", "url": "..."}
```

### 2. Attach to the tab (if using an existing tab)

**You must attach before you can interact.** `/navigate` auto-attaches; existing tabs require explicit attach:

```python
r = requests.post("http://127.0.0.1:9223/attach", json={"target_id": tabs[0]["id"]})
```

If you skip this step, every subsequent call returns `{"error": "No session attached"}`.

### 3. Interact

```python
# Run JavaScript
r = requests.post("http://127.0.0.1:9223/eval", json={"js": "document.title"})
# {"value": "Example Domain", "type": "string"}

# Click
r = requests.post("http://127.0.0.1:9223/click", json={"selector": "#submit-btn"})

# Type into a field, optionally submit
r = requests.post("http://127.0.0.1:9223/type", json={
    "selector": "#search-input",
    "text": "hello world",
    "submit": True
})

# Get page text
r = requests.get("http://127.0.0.1:9223/text")

# Get current URL
r = requests.get("http://127.0.0.1:9223/url")

# Take a screenshot (saved to temp file, returns path)
r = requests.get("http://127.0.0.1:9223/screenshot/file")
path = r.json()["path"]  # e.g. /tmp/screenshot.png — you can then Read this file
```

### 4. Observe DOM changes (optional)

```python
# Inject MutationObserver
requests.post("http://127.0.0.1:9223/observe")

# Later, drain events
r = requests.get("http://127.0.0.1:9223/events")
events = r.json()
# {"active": true, "count": 3, "events": [{"type": "dialog", ...}, ...]}
```

The observer tracks: dialogs, modals, toasts, overlays, forms, iframes, images, canvas, video/audio, SVG.

### 5. Raw CDP (advanced)

```python
r = requests.post("http://127.0.0.1:9223/cdp", json={
    "method": "Runtime.evaluate",
    "params": {
        "expression": "document.querySelectorAll('a').length",
        "returnByValue": True
    }
})
```

The `/cdp` endpoint passes commands directly to Chrome's DevTools Protocol. Use this when the convenience endpoints don't cover your needs.

## API reference

| Endpoint | Method | Body | Returns |
|---|---|---|---|
| `/status` | GET | - | `{connected, session_id, target_id}` |
| `/tabs` | GET | - | `[{id, title, url}, ...]` |
| `/navigate` | POST | `{url, new_tab?}` | `{target_id, session_id, url}` |
| `/attach` | POST | `{target_id}` | `{session_id, target_id}` |
| `/eval` | POST | `{js}` or `{expression}` | `{value, type}` |
| `/click` | POST | `{selector}` | `{value: "clicked"}` |
| `/type` | POST | `{selector, text, submit?}` | `{value: "typed", submit?}` |
| `/text` | GET | - | `{value: "page text..."}` |
| `/url` | GET | - | `{value: "https://..."}` |
| `/title` | GET | - | `{value: "Page Title"}` |
| `/screenshot` | GET | `?format=file` | `{path}` or `{data_length, data}` |
| `/screenshot/file` | GET | - | `{path}` |
| `/observe` | POST | - | `{value: "observer_started"}` |
| `/events` | GET | - | `{active, count, events}` |
| `/cdp` | POST | `{method, params, session?}` | raw CDP response |
| `/close` | POST | `{target_id?}` | `{success}` |

## Critical pitfalls

### innerText vs textContent

**Never use `innerText` to read content from pages that may be in a background tab.** Chrome skips layout computation for non-visible tabs, so `innerText` returns empty strings.

```javascript
// BAD — returns "" on background tabs
element.innerText

// GOOD — always works
element.textContent
```

This applies to `/eval` calls. If you're extracting text, use `textContent`. The `/text` endpoint uses `innerText` internally, so it may return empty on background tabs — use `/eval` with `textContent` instead when this matters.

### DOM virtualization (React SPAs)

Modern SPAs like ChatGPT, Gmail, etc. use React-level virtualization: off-screen elements have their content removed from the DOM entirely. Scrolling to an element and reading its `textContent` may still return empty because React hasn't re-rendered the component.

**Workaround:** For sites with heavy virtualization, use the site's own API endpoints via JavaScript fetch, or scroll elements into view and wait before reading.

### Attach before interact

Every interaction endpoint (`/eval`, `/click`, `/type`, `/text`, etc.) requires an active session. If you get `"No session attached"`, you need to call `/attach` or `/navigate` first.

### The submit button selector

The `/type` endpoint's `submit: true` option looks for submit buttons in this order:
1. `button[data-testid="send-button"]` (ChatGPT-specific)
2. `button[type="submit"]`
3. `form button:last-of-type`

For other sites, you may need to click the submit button explicitly via `/click`.

### Screenshot returns base64, not a file

`GET /screenshot` returns truncated base64 by default. Use `/screenshot/file` or `?format=file` to get a temp file path you can then view with the Read tool.

### Windows encoding

All Python processes in this project already handle Windows UTF-8 encoding (`sys.stdout.reconfigure`). If you write new Python scripts that interact with this system, add this at the top:

```python
import sys
if sys.platform == "win32":
    sys.stdout.reconfigure(encoding="utf-8", errors="replace")
    sys.stderr.reconfigure(encoding="utf-8", errors="replace")
```

## Architecture

```
You (Claude Code)
  |
  |  requests.get/post (HTTP)
  v
browser.py (:9223)      Stateful HTTP API gateway
  |                      Holds one WebSocket to relay
  |  WebSocket (CDP)     Manages current session/target
  v
relay.py (:9222)         Stateless CDP message router
  |                      Routes commands to extension, responses back
  |  WebSocket
  v
extension/               Chrome MV3 extension
  service-worker.js      Translates CDP -> chrome.debugger calls
  keep-alive.js          Prevents MV3 service worker suspension
  |
  |  chrome.debugger API
  v
Chrome                   Real browser, real profile, real cookies
```

## File inventory

| File | Purpose |
|---|---|
| `browser.py` | HTTP API gateway. The only file you talk to. |
| `relay.py` | CDP relay. Start it, then forget about it. |
| `chrome_cdp.py` | Programmatic launcher (starts relay, waits for extension). |
| `extension/manifest.json` | MV3 manifest. Permissions: `debugger`, `tabs`. |
| `extension/service-worker.js` | CDP protocol handler via `chrome.debugger`. |
| `extension/keep-alive.js` | Content script that holds a port open to prevent service worker suspension. |
| `extension/popup.html` + `popup.js` | Extension popup showing connection status. |

## Patterns for common tasks

### Reading page content reliably

```python
# Use textContent, not innerText
r = requests.post("http://127.0.0.1:9223/eval", json={
    "js": "document.body.textContent.substring(0, 5000)"
})
```

### Waiting for a page to load after navigation

```python
import time

requests.post("http://127.0.0.1:9223/navigate", json={"url": "https://example.com"})
time.sleep(3)  # simple wait

# Or poll for readiness:
for _ in range(15):
    time.sleep(1)
    r = requests.post("http://127.0.0.1:9223/eval", json={
        "js": "document.readyState"
    })
    if r.json().get("value") == "complete":
        break
```

### Waiting for dynamic content (e.g., chat responses)

```python
import time, json

for i in range(60):
    time.sleep(2)
    r = requests.post("http://127.0.0.1:9223/eval", json={
        "js": """(function() {
            var msgs = document.querySelectorAll('[data-message-author-role="assistant"]');
            var streaming = !!document.querySelector('button[data-testid="stop-button"]');
            return JSON.stringify({count: msgs.length, streaming: streaming});
        })()"""
    })
    data = json.loads(r.json().get("value", "{}"))
    if not data.get("streaming") and data.get("count", 0) >= expected_count:
        break
```

### Extracting structured data from a page

```python
r = requests.post("http://127.0.0.1:9223/eval", json={
    "js": """(function() {
        var results = [];
        document.querySelectorAll('.result-item').forEach(function(el) {
            results.push({
                title: el.querySelector('h3').textContent.trim(),
                url: el.querySelector('a').href
            });
        });
        return JSON.stringify(results);
    })()"""
})
items = json.loads(r.json()["value"])
```

### Handling login-gated pages

The browser runs with the user's real Chrome profile. If the user is already logged into a site, you have access to that session. Just navigate to the page — cookies and auth are already there.

If you need the user to log in first, navigate to the login page, tell the user to log in manually, then continue.
