# Agent CDP Relay

Control your real Chrome browser from AI agents and scripts via the Chrome DevTools Protocol (CDP), without `--remote-debugging-port`.

## Why

Chrome blocks `--remote-debugging-port` on the default profile. This project works around that by using a Chrome extension that calls `chrome.debugger` internally, exposed through a local relay server that speaks standard CDP.

Your agent connects to the relay the same way it would connect to a normal CDP endpoint. The relay forwards commands to the extension, which executes them against your real browser with your real cookies, sessions, and profile.

## Architecture

```
Agent / Script
     |
     |  HTTP (localhost:9223)
     v
 browser.py          HTTP API gateway - simple REST endpoints
     |
     |  WebSocket (localhost:9222, CDP protocol)
     v
  relay.py           CDP relay server - routes commands/responses
     |
     |  WebSocket (localhost:9222/extension)
     v
  extension/         Chrome MV3 extension
  service-worker.js  Translates CDP commands to chrome.debugger calls
  keep-alive.js      Prevents MV3 service worker suspension
     |
     |  chrome.debugger API
     v
  Your Chrome        Real browser, real profile, real sessions
```

## Setup

### Requirements

- Python 3.10+
- `aiohttp` and `requests` (`pip install aiohttp requests`)
- Chrome

### 1. Load the extension

1. Open `chrome://extensions`
2. Enable "Developer mode"
3. Click "Load unpacked" and select the `extension/` folder
4. The extension icon should appear in the toolbar

### 2. Start the relay

```bash
python relay.py
```

This starts the CDP relay on port 9222. The extension auto-connects via WebSocket.

### 3. Start the HTTP API

```bash
python browser.py
```

This starts the HTTP API on port 9223, connected to the relay.

### Alternative: use chrome_cdp.py

```python
from chrome_cdp import launch
ws_url = launch()  # starts relay, waits for extension
```

## HTTP API (port 9223)

### Connection

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/status` | GET | Connection status, current session/target |
| `/tabs` | GET | List open browser tabs |
| `/attach` | POST | Attach to a tab: `{"target_id": "..."}` |

### Navigation

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/navigate` | POST | Open/navigate tab: `{"url": "...", "new_tab": true}` |
| `/close` | POST | Close a tab: `{"target_id": "..."}` |

### Page interaction

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/eval` | POST | Run JavaScript: `{"js": "document.title"}` |
| `/click` | POST | Click element: `{"selector": "#btn"}` |
| `/type` | POST | Type text: `{"selector": "#input", "text": "...", "submit": true}` |
| `/text` | GET | Get page text content |
| `/url` | GET | Get current URL |
| `/title` | GET | Get page title |
| `/screenshot` | GET | Screenshot (base64). `?format=file` saves to temp file |
| `/screenshot/file` | GET | Screenshot saved to temp file |

### DOM observation

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/observe` | POST | Inject MutationObserver (tracks dialogs, modals, forms, media, etc.) |
| `/events` | GET | Drain buffered DOM events |

### Raw CDP

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/cdp` | POST | Raw CDP command: `{"method": "Page.navigate", "params": {...}}` |

## File structure

```
browser.py       HTTP API gateway (port 9223)
relay.py         CDP relay server (port 9222)
chrome_cdp.py    Relay launcher/manager
extension/
  manifest.json      MV3 extension manifest
  service-worker.js  CDP command handler via chrome.debugger
  keep-alive.js      Service worker keep-alive (content script)
  popup.html         Extension popup UI
  popup.js           Popup status logic
```

## How it works

1. The Chrome extension connects to the relay via WebSocket (`ws://localhost:9222/extension`)
2. The relay exposes a standard CDP WebSocket at `ws://localhost:9222/devtools/browser`
3. `browser.py` connects to that WebSocket and exposes a simple HTTP API
4. When a command arrives (e.g., `Runtime.evaluate`), the relay forwards it to the extension
5. The extension calls `chrome.debugger.sendCommand()` on the target tab
6. The response flows back: extension -> relay -> browser.py -> your script

The extension uses `chrome.debugger.attach()` to connect to tabs. This gives it full CDP access without needing `--remote-debugging-port`. A content script (`keep-alive.js`) prevents the MV3 service worker from being suspended by Chrome's lifecycle management.

## Relay CDP endpoints (port 9222)

The relay also serves standard `/json/*` HTTP endpoints for compatibility:

- `GET /json/version` - Browser info and extension connection status
- `GET /json/list` - List targets (tabs)
- `PUT /json/new?url` - Open new tab
- `GET /json/close/{tab_id}` - Close tab
