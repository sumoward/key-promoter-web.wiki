# Usage and FAQ

## Built-In Sites & Progress Tracking

- Out of the box, Key Promoter Web activates on **Gmail**, **GitHub**, **Linear**, and **Notion**.
- Open the toolbar popup to toggle individual sites, view **Shortcuts learned**, **Clicks saved**, and **Reminders shown**, or jump to **Options & Rules**.
- Reminders automatically taper off after *N* views per shortcut (default **3**), or immediately when you click **Got it** on the toast. You can reset single rules or all stats in Options.

## Custom Site Rules (JSON)

In **Options & Rules**, define custom rule packs using CSS `selectors`, `keys` (e.g. `["Mod+K"]` or sequential `["G", "I"]`), optional `textMatch` (substring or `/regex/i`), and optional `urlPattern`:

```json
[
  {
    "id": "slack",
    "name": "Slack",
    "hosts": ["app.slack.com"],
    "rules": [
      {
        "id": "slack:quick-switcher",
        "label": "Quick switcher",
        "keys": ["Mod+K"],
        "selectors": ["button[data-qa=\"top_nav_search\"]"]
      }
    ]
  }
]
```

## Permissions & Privacy

- **Install-time permission:** Only `storage` is requested at install.
- **Optional permissions:** `scripting` and per-site host permissions are requested only if you add custom sites in Options.
- **Zero network calls:** Strict CSP (`script-src 'self'; object-src 'self'`); all matching and stats stay local in Chrome.