# Cadence — Chrome Extension (`v1.0.0`)

Manifest V3 Chrome extension for **Cadence — YouTube Transcript & Bilingual Subtitles**, built with React 19, TypeScript 5.9, Vite 8, and `@crxjs/vite-plugin`.

For the full project overview, demo screenshots, and usage guide, see the [root README](../README.md).

## Features

- **In-Page YouTube UI**: Injects a **Transcript** action button, transcript panel, and on-video subtitle overlay on YouTube watch pages (`https://*.youtube.com/watch*`).
- **Multi-Format Transcript Import**: Upload or paste `.srt`, `.vtt`, `.json`, or timestamped plain-text transcripts.
- **Batch Bilingual Translation**: Translates transcript segments via the background service worker (`https://translate.googleapis.com/*`) with optional Chrome on-device AI support.
- **Playback Sync & Search**: Highlights the active segment during playback, supports timestamp seeking, auto-scroll, and real-time search across original and translated lines.
- **YouTube Theme Matching**: Adapts automatically to YouTube Light and Dark themes.
- **Chrome Side Panel & Toolbar Action**: Includes a companion Chrome Side Panel (`src/sidepanel/`) and a toolbar action that toggles the in-page transcript panel on active YouTube tabs.

## Prerequisites

- **Node.js**: `^20.19.0` or `>=22.12.0` (required by Vite 8)
- **pnpm**: `v9.0.0` or higher
- **Chromium Browser**: Google Chrome, Brave, or Edge with Developer Mode enabled

## Development & Build

Run all commands from the `chrome-extension/` directory:

```bash
# Install dependencies
pnpm install

# Start development server with HMR
pnpm dev

# Type-check and build for production
pnpm build

# Preview production build
pnpm preview
```

Running `pnpm build` executes `tsc -b && vite build` and generates:
- Unpacked extension bundle in `dist/` (with `dist/manifest.json` at version `1.0.0`)
- Packaged ZIP archive in `release/cadence-1.0.0.zip` via `vite-plugin-zip-pack`

## Load Unpacked in Chrome

1. Run `pnpm build` (or `pnpm dev` for HMR).
2. Open `chrome://extensions/` in Chrome.
3. Enable **Developer mode** in the top-right corner.
4. Click **Load unpacked** and select `chrome-extension/dist/`.
5. Open any `https://www.youtube.com/watch?v=...` page and click **Transcript**.

## Project Structure

```text
chrome-extension/
├── public/
│   ├── icons/                 # Extension icons (16, 32, 48, 128 px)
│   └── logo.svg               # Cadence vector logo
├── src/
│   ├── background/            # MV3 service worker & message handlers
│   │   ├── handlers/          # translateHandler.ts (Google Translate & Chrome AI)
│   │   └── index.ts           # Runtime message router & toolbar action toggle
│   ├── content/               # YouTube watch page content script & React UI
│   │   ├── hooks/             # useActiveSegmentIndex, useTranslation, useVideoId, useYouTubeTheme
│   │   ├── services/          # timeUtils, transcriptParser, transcriptStorage, translationService
│   │   ├── store/             # transcriptStore.ts
│   │   ├── views/             # App, Transcript, TranscriptActionButton, VideoOverlay, transcript/*
│   │   ├── main.tsx           # Content script entry point & DOM observer
│   │   ├── panelState.ts      # Panel open/close state coordination
│   │   ├── transcriptService.ts # Service facade
│   │   └── types.ts           # Transcript interfaces
│   ├── shared/                # Cross-context constants, storage, types, and utils
│   └── sidepanel/             # Chrome Side Panel companion UI
├── manifest.config.ts         # Manifest V3 definition (reads name/description/version from package.json)
├── package.json               # Extension metadata (v1.0.0), dependencies, and scripts
└── vite.config.ts             # Vite + CRXJS + ZIP packager configuration
```

## Manifest & Permissions

Configured in [`manifest.config.ts`](./manifest.config.ts) (version synced from [`package.json`](./package.json)):

- **Permissions**: `sidePanel`, `storage`, `scripting`
- **Host Permissions**: `https://translate.googleapis.com/*`, `https://*.youtube.com/*`, `https://youtube.com/*`
- **Content Scripts**: Matches `https://*.youtube.com/watch*` and `https://youtube.com/watch*`

## Related Documentation

- [Root Project README](../README.md)
- [Contributing Guide](../CONTRIBUTING.md)
- [Code of Conduct](../CODE_OF_CONDUCT.md)
- [MIT License](../LICENSE)
