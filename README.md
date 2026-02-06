# Agent CDP Relay

HTTP API for controlling the user's real Chrome browser. Navigate pages, read content, click elements, fill forms, take screenshots, run JavaScript — all via `requests.get/post` to `localhost:9223`.

Works with the user's actual Chrome profile (cookies, sessions, logins already present). No `--remote-debugging-port` needed.

## Quick start

### 1. Start the stack

```bash
python C:/code/web/browser.py
```

That's it. `browser.py` auto-starts the relay server and launches Chrome with the extension if they aren't already running. You'll see logs as each component comes up:

```
Starting relay server...
Relay server ready on port 9222
Launching Chrome: C:\Program Files\Google\Chrome\Application\chrome.exe
Waiting for extension to connect...
Extension connected
Browser API ready on http://127.0.0.1:9223
```

If the relay or Chrome are already running, it skips those steps and connects directly.

### 2. Verify everything is up

```python
import requests

r = requests.get("http://127.0.0.1:9223/status")
assert r.json()["connected"] == True
```

### 3. Browse

```python
import requests, json

API = "http://127.0.0.1:9223"

# Open a page (auto-attaches to the new tab)
requests.post(f"{API}/navigate", json={"url": "https://example.com"})

# Read the title
r = requests.get(f"{API}/title")
print(r.json()["value"])  # "Example Domain"

# Run JavaScript
r = requests.post(f"{API}/eval", json={"js": "document.querySelectorAll('a').length"})
print(r.json()["value"])  # 1

# Click a link
requests.post(f"{API}/click", json={"selector": "a"})

# Take a screenshot (saves to temp file, returns path)
r = requests.get(f"{API}/screenshot/file")
print(r.json()["path"])  # /tmp/screenshot.png
```

## Required workflow

**You must attach to a tab before interacting with it.** Without a session, all endpoints return `{"error": "No session attached"}`.

```
1. Find or create a tab     GET /tabs  or  POST /navigate
2. Attach (if existing tab)  POST /attach {"target_id": "..."}
3. Interact                  POST /eval, /click, /type, GET /text, etc.
```

`POST /navigate` auto-attaches. Existing tabs need explicit `POST /attach`.

## Full API reference

### Connection & tabs

| Endpoint | Method | Body | Returns |
|---|---|---|---|
| `/status` | GET | — | `{connected, session_id, target_id}` |
| `/tabs` | GET | — | `[{id, title, url}, ...]` |
| `/navigate` | POST | `{url, new_tab?}` | `{target_id, session_id, url}` |
| `/attach` | POST | `{target_id}` | `{session_id, target_id}` |
| `/detach` | POST | — | `{detached, session_id}` |
| `/close` | POST | `{target_id?}` | `{success}` |

### Page interaction

| Endpoint | Method | Body / Query | Returns |
|---|---|---|---|
| `/eval` | POST | `{js: "..."}` or `{expression: "..."}` | `{value, type}` |
| `/click` | POST | `{selector: "..."}` | `{value: "clicked"}` or `{value: "NOT_FOUND: ..."}` |
| `/type` | POST | `{selector, text, clear?, submit?}` | `{value: "typed", method, submit?}` |
| `/wait` | POST | `{selector, timeout?, visible?}` | `{found, elapsed_ms, tag?, text?}` |
| `/text` | GET | — | `{value: "page text..."}` |
| `/url` | GET | — | `{value: "https://..."}` |
| `/title` | GET | — | `{value: "Page Title"}` |
| `/screenshot` | GET | `?format=file` optional | `{path}` or `{data_length, data}` |
| `/screenshot/file` | GET | — | `{path: "/tmp/screenshot.png"}` |

### DOM observation

| Endpoint | Method | Returns |
|---|---|---|
| `/observe` | POST | `{value: "observer_started"}` |
| `/events` | GET | `{active, count, events: [{type, action, ...}]}` |

Tracks: dialogs, modals, toasts, overlays, forms, iframes, images, canvas, video/audio, SVG.

### Raw CDP passthrough

| Endpoint | Method | Body |
|---|---|---|
| `/cdp` | POST | `{method: "Runtime.evaluate", params: {...}, session?: true}` |

Full Chrome DevTools Protocol access. Use when convenience endpoints aren't enough.

## Patterns

### Wait for page load after navigation

```python
import time
requests.post(f"{API}/navigate", json={"url": "https://example.com"})
for _ in range(15):
    time.sleep(1)
    r = requests.post(f"{API}/eval", json={"js": "document.readyState"})
    if r.json().get("value") == "complete":
        break
```

### Read text from a page that might be in a background tab

```python
# innerText returns empty on background tabs (Chrome skips layout).
# Always use textContent instead:
r = requests.post(f"{API}/eval", json={
    "js": "document.body.textContent.substring(0, 5000)"
})
```

**This is the most common mistake.** `innerText` requires Chrome to compute layout, which it skips for non-visible tabs. `textContent` reads the DOM tree directly and always works.

Note: `GET /text` uses `innerText` internally, so prefer `/eval` with `textContent` when the tab might be in the background.

### Extract structured data

```python
r = requests.post(f"{API}/eval", json={
    "js": """(function() {
        var items = [];
        document.querySelectorAll('.result').forEach(function(el) {
            items.push({
                title: el.querySelector('h3').textContent.trim(),
                url: el.querySelector('a').href
            });
        });
        return JSON.stringify(items);
    })()"""
})
data = json.loads(r.json()["value"])
```

### Wait for dynamic content (streaming responses, AJAX)

```python
for i in range(60):
    time.sleep(2)
    r = requests.post(f"{API}/eval", json={
        "js": """(function() {
            var count = document.querySelectorAll('.message').length;
            var loading = !!document.querySelector('.spinner');
            return JSON.stringify({count: count, loading: loading});
        })()"""
    })
    state = json.loads(r.json().get("value", "{}"))
    if not state.get("loading") and state.get("count", 0) >= expected:
        break
```

### Type into a contenteditable field and submit

```python
# Works for standard inputs, textareas, and contenteditable divs
r = requests.post(f"{API}/type", json={
    "selector": "#prompt-textarea",
    "text": "Hello, world!",
    "submit": True
})
# submit: true clicks the first submit-like button it finds
# If that doesn't work for your site, click explicitly:
requests.post(f"{API}/click", json={"selector": "#send-button"})
```

### Use the user's existing login sessions

The browser runs the user's real Chrome profile. If they're logged into Gmail, GitHub, etc., those sessions are available. Just navigate to the page — no login needed.

```python
# This works if the user is already logged into GitHub:
requests.post(f"{API}/navigate", json={"url": "https://github.com/notifications"})
```

## Pitfalls

### DOM virtualization in SPAs

Modern apps (ChatGPT, Gmail, Slack, etc.) use React/Vue-level virtualization: off-screen elements have their content removed from the DOM entirely. Scrolling to an element and reading `textContent` may still return empty because the framework hasn't re-rendered the component.

**Workarounds:**
- Use the site's own API via `fetch()` in a `/eval` call
- Scroll the element into view and wait before reading
- Look for `data-message-id` or similar attributes to identify elements, then use the site's backend API

### The submit button heuristic

`/type` with `submit: true` tries these selectors in order:
1. `button[data-testid="send-button"]`
2. `button[type="submit"]`
3. `form button:last-of-type`

For sites where these don't match, use `/click` with the correct selector after `/type`.

### Screenshots

`GET /screenshot` returns truncated base64 by default (for JSON readability). Use `GET /screenshot/file` or `GET /screenshot?format=file` to save to a temp file and get the path back.

### Windows encoding

Python scripts that print output from this connector on Windows should add:
```python
import sys
if sys.platform == "win32":
    sys.stdout.reconfigure(encoding="utf-8", errors="replace")
```

## App models

The `apps/` directory contains DOM models for web applications — selectors, interaction patterns, and data extraction recipes that agents have learned about specific sites. This is a progressive knowledge base: models start as skeletons and get refined as agents interact with sites against the live DOM.

```
apps/
  chatgpt.com.json      status: partial   (selectors verified against live DOM)
  mail.google.com.json   status: skeleton  (best-guess selectors, not yet verified)
```

### Using app models

Before interacting with a site, check for an existing model:

```python
import json, os

domain = "chatgpt.com"
model_path = f"C:/code/web/apps/{domain}.json"

if os.path.exists(model_path):
    with open(model_path) as f:
        model = json.load(f)
    # Use model["selectors"], model["actions"], model["extractions"]
else:
    # No model — inspect the DOM, build one, save it
    pass
```

### Building and maintaining models

Agents should create and update models organically as they work. If a selector fails (site updated its frontend), re-inspect the DOM and update the model file. See `apps/README.md` for the full schema, status levels, and conventions.

## Architecture

```
Your agent (any model, any framework, any working directory)
  |
  |  HTTP requests to localhost:9223
  v
browser.py (:9223)      Single entry point — auto-starts relay + Chrome
  |                      Stateful HTTP API gateway
  |  WebSocket           Manages current session/target
  v
relay.py (:9222)         Stateless CDP message router
  |                      Routes commands/responses between clients and extension
  |  WebSocket
  v
extension/               Chrome MV3 extension
  service-worker.js      Translates CDP -> chrome.debugger API calls
  keep-alive.js          Prevents MV3 service worker suspension
  |
  |  chrome.debugger
  v
Chrome                   User's real browser, real profile, real cookies
```

### Why the relay?

Chrome blocks `--remote-debugging-port` on the default profile. The extension uses `chrome.debugger` instead (an internal Chrome API), but it can only communicate via WebSocket. The relay bridges that WebSocket to a standard CDP endpoint that any tool can connect to.

### Why the HTTP gateway?

WebSocket CDP clients need to manage connection state, message IDs, and session routing. `browser.py` handles all of that and exposes simple REST endpoints. Any agent that can make HTTP calls can control the browser — no WebSocket library needed.

## File inventory

```
browser.py           Single entry point — auto-starts relay + Chrome, serves HTTP API (:9223)
relay.py             CDP relay server (port 9222) — started automatically by browser.py
chrome_cdp.py        Standalone programmatic launcher (optional, for custom integrations)
extension/
  manifest.json      MV3 manifest (permissions: debugger, tabs)
  service-worker.js  CDP command handler via chrome.debugger
  keep-alive.js      Content script preventing MV3 service worker suspension
  popup.html         Extension popup UI
  popup.js           Popup status display
apps/
  README.md          App model schema and conventions
  chatgpt.com.json   ChatGPT DOM model (partial — selectors verified)
  mail.google.com.json  Gmail DOM model (partial — selectors verified)
```
