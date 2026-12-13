# AI & Agent Lessons Learned (Key Promoter Web)

This page records what we learned about working with AI and autonomous coding agents while building **Key Promoter Web** (`sumoward/key-promoter-web`).

## How AI & Agents Interacted with Content Scripts & Rule Engines

- **Shared pure matchers (`matcher.ts`) and tapering (`taper.ts`) keep content scripts reliable:** Separating CSS/ARIA/URL matching and per-shortcut nudge tapering from DOM event listeners allowed comprehensive Vitest coverage before touching live web apps.
- **Shadow DOM is essential for injected UI:** Rendering OS-aware keycap toasts (`⌘`/`⌥`/`⇧` vs. `Ctrl`/`Alt`/`Shift`) inside an isolated Shadow DOM (`src/content/toast.ts`) prevented host-site CSS on Gmail, GitHub, Linear, and Notion from breaking toast styling.
- **Declarative JSON rules beat hardcoded site hacks:** Supporting both built-in sites and user-defined custom JSON rules through the same matcher schema made adding new shortcuts low-risk.

## Verification Boundaries

- **Unit-tested rule matching vs. shifting third-party DOMs:** Matcher and taper logic are deterministic in Vitest, whereas real Gmail/GitHub/Linear/Notion DOM updates can silently change ARIA labels or selectors and need periodic live-site checks.

## Practical Takeaways

- **Always isolate extension overlays in Shadow DOM:** Never let host-page stylesheets collide with your UI.
- **Prefer ARIA roles and semantic attributes over brittle class names:** Web apps minify and rotate CSS classes constantly; ARIA labels age much better.
- **Make reminders self-tapering:** Automatically backing off after *N* nudges turns a noisy popup into a genuinely helpful habit builder.
