# Setup and Build

> **Branch note:** The full extension codebase lives on the `main` branch (`master` currently holds only the initial `README.md`).

## Prerequisites

- **Node.js** & **npm**
- **Google Chrome** (Manifest V3)

## Install, Check & Build

```bash
git checkout main
npm install
npm run typecheck # tsc --noEmit
npm test          # vitest run (formatter, matcher, taper, validation)
npm run build     # node scripts/build.mjs -> dist/
```

### Additional Scripts

- `npm run build:watch` — Rebuild on file changes (`node scripts/build.mjs --watch`)
- `npm run test:watch` — Run Vitest in watch mode
- `npm run icons` — Regenerate PNG icons via `scripts/generate-icons.mjs`

## Load Unpacked in Chrome

1. Run `npm run build` to generate `dist/`.
2. Open `chrome://extensions` in Chrome and enable **Developer mode** (top right).
3. Click **Load unpacked** and select the `dist/` directory.
4. Visit Gmail, GitHub, Linear, or Notion and click a UI button (e.g. Compose, New Issue, Search) to see the shortcut toast, or open the extension popup / **Options & Rules** page to inspect stats and add custom sites.