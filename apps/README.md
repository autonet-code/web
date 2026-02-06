# App Models

This directory contains DOM models for web applications. Each model captures what an agent has learned about a site's structure — selectors, interaction patterns, data extraction recipes — so the next agent doesn't start from scratch.

## How it works

Models are JSON files named by domain: `mail.google.com.json`, `github.com.json`, etc.

When an agent needs to interact with a site:

1. **Check for an existing model**: look for `apps/{domain}.json`
2. **Model exists** → load it, use the selectors and actions. If selectors fail (site updated its frontend), re-inspect the DOM and update the model.
3. **No model exists** → navigate to the site, inspect the DOM, build a model, save it here.

Models are living documents. They grow as agents interact with more features of a site, and they get corrected when sites ship frontend updates.

## Model format

```json
{
  "domain": "mail.google.com",
  "name": "Gmail",
  "url_patterns": ["https://mail.google.com/*"],
  "updated": "2026-02-06",
  "status": "skeleton",

  "selectors": {
    "inbox_row": ".zA",
    "compose_button": ".T-I.T-I-KE",
    "message_subject": ".hP",
    "message_body": ".a3s.aiL"
  },

  "actions": {
    "compose": {
      "description": "Open compose window",
      "steps": [
        {"click": ".T-I.T-I-KE"},
        {"wait": ".AD"}
      ]
    }
  },

  "extractions": {
    "inbox_list": {
      "description": "List of inbox emails",
      "container": ".zA",
      "fields": {
        "sender": ".yW span[email]",
        "subject": ".y6 span:first-child",
        "snippet": ".y2",
        "date": ".xW span",
        "unread": { "test": ".zE", "meaning": "has class zE = unread" }
      }
    }
  },

  "observer": {
    "description": "Watch for new emails arriving",
    "target": ".AO",
    "events": ["new_email", "email_opened"]
  },

  "notes": [
    "Gmail heavily virtualizes the inbox — only ~50 rows exist in DOM at once",
    "Class names are obfuscated and change across builds",
    "Use aria-label attributes as fallback selectors — more stable than classes"
  ]
}
```

## Field reference

### `status`

How complete/reliable the model is:

| Status | Meaning |
|--------|---------|
| `skeleton` | Domain identified, selectors not yet verified against live DOM |
| `partial` | Some selectors verified, basic actions work |
| `working` | Core workflows tested and functional |
| `stale` | Was working, but site has updated and selectors may be broken |

### `selectors`

Named CSS selectors for key page elements. Use descriptive names. These are the building blocks that actions and extractions reference.

When building selectors, prefer this stability order:
1. `[data-testid="..."]`, `[aria-label="..."]` — most stable, explicitly for testing/accessibility
2. `[role="..."]` — semantic, rarely changes
3. Tag + structural position — `main > div:first-child`
4. Class names — least stable, especially obfuscated ones (`.zA`, `.T-I-KE`)

### `actions`

Named interaction sequences. Each action has a description and an array of steps:

- `{"click": "selector"}` — click an element
- `{"type": {"selector": "...", "text": "..."}}` — type into a field
- `{"wait": "selector"}` — wait for an element to appear
- `{"eval": "js expression"}` — run arbitrary JavaScript
- `{"wait_ms": 1000}` — fixed delay

### `extractions`

How to pull structured data from the page. Each extraction targets a repeating container and maps fields to selectors within that container.

### `observer`

Configuration for a custom MutationObserver specific to this site. The `target` selector determines what DOM subtree to watch. The `events` array lists what kind of changes matter.

### `notes`

Free-form observations about the site's behavior — virtualization quirks, authentication flows, rate limiting, etc. This is where agents record hard-won knowledge so the next agent benefits.

## Example: agent workflow

An agent asked to "check my latest emails" would:

```python
import json, requests

API = "http://127.0.0.1:9223"

# 1. Load the model
with open("C:/code/web/apps/mail.google.com.json") as f:
    model = json.load(f)

# 2. Navigate to Gmail (user's session is already there)
requests.post(f"{API}/navigate", json={"url": "https://mail.google.com"})

# 3. Wait for inbox to load
# ... poll until model["selectors"]["inbox_row"] exists ...

# 4. Extract inbox data using the model's extraction recipe
extraction = model["extractions"]["inbox_list"]
js = f"""(function() {{
    var rows = document.querySelectorAll('{extraction["container"]}');
    var items = [];
    rows.forEach(function(row) {{
        items.push({{
            sender: (row.querySelector('{extraction["fields"]["sender"]}') || {{}}).textContent || '',
            subject: (row.querySelector('{extraction["fields"]["subject"]}') || {{}}).textContent || '',
            snippet: (row.querySelector('{extraction["fields"]["snippet"]}') || {{}}).textContent || ''
        }});
    }});
    return JSON.stringify(items);
}})()"""
r = requests.post(f"{API}/eval", json={"js": js})
emails = json.loads(r.json()["value"])

# 5. If selectors failed (empty results on a page that clearly has content),
#    inspect the DOM, figure out the new selectors, and update the model file.
```
