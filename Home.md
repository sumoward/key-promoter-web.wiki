# Key Promoter Web — Wiki

Welcome to the documentation Wiki for **Key Promoter Web**, a Manifest V3 Chrome extension (built with **TypeScript** and **esbuild**) that detects mouse clicks on UI buttons in keyboard-rich web apps (**Gmail**, **GitHub**, **Linear**, **Notion**, and custom sites) and shows a sleek, tapering Shadow DOM toast with the native keyboard shortcut.

Part of Brian Ward's open learning lab at **[sumoward.github.io](https://sumoward.github.io)** — inspired by Omarkey and Omarchy Key Promoter, with minimal permissions and zero external network calls.

> **Branch note:** The full extension implementation lives on the `main` branch of this repository (while `master` holds the initial `README.md`).

## Quick Navigation

- **[Setup and Build](Setup-and-Build)** — Prerequisites, `main` branch checkout, esbuild/Vitest commands, and loading unpacked in Chrome
- **[Architecture](Architecture)** — Content script click matcher, Shadow DOM tapering toast, shared rule engine, and Mermaid diagram
- **[Usage and FAQ](Usage-and-FAQ)** — Built-in sites, custom JSON rules, tapering behavior, permissions, and privacy model

- **[AI & Agent Lessons Learned](AI-Lessons-Learned)** — Shadow DOM isolation, selector/ARIA rule engines, and tapering nudge state in Chrome MV3

## What Was Explored Here

- Matching clicks against built-in and custom CSS selectors, text/ARIA patterns, and URL path filters (`src/shared/matcher.ts`)
- Rendering OS-aware keycaps (`⌘` / `⌥` / `⇧` on macOS, `Ctrl` / `Alt` / `Shift` on Windows/Linux) and sequential chords (`G then I`) inside an isolated Shadow DOM toast (`src/content/toast.ts`)
- Tapering reminders automatically after *N* nudges per shortcut (`src/shared/taper.ts`) while tracking clicks saved and shortcuts learned