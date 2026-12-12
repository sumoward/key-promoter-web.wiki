# Architecture

Key Promoter Web bundles with `esbuild` into `dist/`, sharing pure matching, formatting, tapering, and validation modules across the content script, background service worker, popup, and options page.

## Click-to-Toast Flow

```mermaid
flowchart TD
    CLICK["Mouse Click in Gmail / GitHub / Linear / Notion / Custom Site"] --> CS["src/content/index.ts"]
    CS --> MATCH["src/shared/matcher.ts + builtInRules.ts"]
    MATCH -->|Matched rule| TAPER["src/shared/taper.ts (Check Threshold & Muted State)"]
    TAPER -->|Within taper limit| FMT["src/shared/formatter.ts (OS-Aware Keycaps)"]
    FMT --> TOAST["src/content/toast.ts (Shadow DOM Toast + Got it)"]
    TAPER <--> STORE["src/shared/storage.ts (chrome.storage)"]
    UI["Popup & Options (src/popup/, src/options/)"] <--> STORE
    UI --> VAL["src/shared/validation.ts (Custom JSON Rules)"]
    UI -->|Optional host permission + chrome.scripting| BG["src/background/index.ts"]
```

## Directory Breakdown (`main` branch)

| Path | Responsibility |
| --- | --- |
| `src/manifest.json` | MV3 manifest (`v1.0.0`, `storage`, optional `scripting` + host permissions, built-in `content_scripts` for Gmail, GitHub, Linear, and Notion, strict CSP) |
| `src/content/index.ts`, `toast.ts` | Click listener, rule evaluation, and isolated Shadow DOM toast with hover-to-pause and one-click "Got it" muting |
| `src/shared/builtInRules.ts`, `matcher.ts` | Built-in shortcut maps (Gmail, GitHub, Linear, Notion) and selector / `textMatch` / `urlPattern` matching |
| `src/shared/taper.ts`, `formatter.ts` | Reminder tapering counter (default 3) and OS-aware keycap / sequence formatting |
| `src/shared/storage.ts`, `validation.ts`, `types.ts` | `chrome.storage` state helpers, custom rule schema validation, and TypeScript types |
| `src/background/index.ts` | MV3 service worker handling dynamic script injection for user-approved custom sites |
| `src/popup/`, `src/options/` | Popup stats & per-site toggles (`popup.html/ts/css`) and Options & Custom JSON Rules editor (`options.html/ts/css`) |
| `tests/` (`formatter`, `matcher`, `taper`, `validation`) | Vitest + `jsdom` unit test suites |
| `scripts/build.mjs`, `generate-icons.mjs` | `esbuild` bundle script and icon generator |