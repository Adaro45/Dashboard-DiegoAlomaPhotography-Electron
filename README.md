# Dashboard-DiegoAlomaPhotography-Electron
Releases of the Admin Dashboard
# Photo Gallery Manager (Dashboard DA)

**Photo Gallery Manager** is a photo galleries administration app — UI built with **React + Vite** (JavaScript) and plain **CSS**. It can run as a web app or be packaged as a desktop application with **Electron**. Authentication and storage use **Supabase**.

---

## Table of contents

* [Overview](#overview)
* [Features](#features)
* [Requirements](#requirements)
* [Project structure](#project-structure)
* [Environment variables (`.env.example`)](#environment-variables-envexample)
* [Installation & development](#installation--development)
* [Build / Production (web)](#build--production-web)
* [Packaging with Electron (optional)](#packaging-with-electron-optional)
* [Publishing a GitHub release](#publishing-a-github-release)
* [Make only README + releases public](#make-only-readme--releases-public)
* [Security best practices](#security-best-practices)
* [License & contributions](#license--contributions)
* [Helpful commands (summary)](#helpful-commands-summary)

---

## Overview

Photo Gallery Manager (Dashboard DA) is an admin panel for photographers and teams to upload, organize and publish photos, create galleries and slideshows, and manage content through a clean UI. Desktop builds are packaged with Electron and optionally support automatic updates.

---

## Features

* Photo management: upload, list, delete, reorder.
* Galleries & slideshows: create, edit, reorder, and preview.
* Authentication with Supabase (email/password).
* Global state & caching via React Context API.
* Prepared for Electron packaging (`main.cjs`, `preload.cjs`) and `file://` compatibility via `vite.config` (`base: './'`).

---

## Requirements

* Node.js ≥ 18 (development)
* npm or yarn
* Supabase project (URL + anon key)
* (Optional) For packaging: `electron`, `electron-builder`, platform-specific build tools

---

## Project structure (summary)

```
src/
├── components/
├── pages/
├── context/
│   ├── AuthContext.jsx
│   └── DataContext.jsx
├── styles/
├── App.jsx
└── main.jsx          # Vite entry
main.cjs              # Electron main process
preload.cjs           # Electron preload script
dist/                 # Vite output
vite.config.js
package.json
```

---

## Environment variables (`.env.example`)

Copy this to `.env` or `.env.local` and fill the values:

```env
# Vite (client)
VITE_SUPABASE_URL=https://<your-project>.supabase.co
VITE_SUPABASE_ANON_KEY=<anon-public-key>

# Optional for dev with Electron
ELECTRON_START_URL=http://localhost:5173
```

> **Do not** store service_role or private keys in the client or in public repositories.

---

## Installation & development

1. Install dependencies:

```bash
npm ci
# or
yarn
```

2. Run the app in development (Vite):

```bash
npm run dev
# open http://localhost:5173
```

3. Run Electron in development (in another terminal):

```powershell
# PowerShell
$env:ELECTRON_START_URL="http://localhost:5173"; npm run start:electron
```

or, if your `start:electron` script handles it:

```bash
npm run start:electron
```

---

## Build / Production (web)

Generate a static production bundle:

```bash
npm run build
# or
npm run build:web
```

Output folder: `dist/`. Ensure `vite.config.js` has `base: './'` so assets work with `file://` when packaged with Electron.

---

## Packaging with Electron (optional)

### Recommended scripts (package.json)

```json
"scripts": {
  "dev": "vite",
  "build:web": "vite build",
  "start:electron": "electron .",
  "build:electron": "npm run build:web && electron-builder --win --x64"
}
```

### Minimal `package.json` → `build` configuration

```json
"build": {
  "appId": "com.yourcompany.photogallery",
  "productName": "Photo Gallery Manager",
  "files": [
    "dist/**",
    "main.cjs",
    "preload.cjs",
    "package.json"
  ],
  "directories": { "output": "release" },
  "win": { "target": ["nsis", "portable"] },
  "publish": [
    {
      "provider": "github",
      "owner": "YOUR_GITHUB_USERNAME",
      "repo": "YOUR_RELEASES_REPO"
    }
  ]
}
```

### Generate installers locally

```bash
npm run build:electron
# artifacts appear in release/ or dist/win-unpacked depending on config
```

---

## Publishing a GitHub release

### Manual

1. Build installers: `npm run build:electron`.
2. On GitHub → **Releases** → **Draft a new release**.
3. Create a tag (e.g. `v1.0.0`), add release notes, upload assets (`.exe`, `.zip`, etc.) and publish.

### Automated via GitHub Actions (example)

Create `.github/workflows/release.yml`:

```yaml
name: Build & Publish Release

on:
  push:
    tags:
      - 'v*.*.*'

jobs:
  build:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: '20'
      - name: Install
        run: npm ci
      - name: Build web
        run: npm run build:web
      - name: Build electron and publish
        env:
          GH_TOKEN: ${{ secrets.GH_TOKEN }} # token with repo permissions
        run: npx electron-builder --win --x64 --publish always
```

* Store `GH_TOKEN` (or a PAT) in repository Secrets.
* `electron-builder` will publish assets to the configured GitHub repo.

---

## Make only README + releases public

GitHub does not allow exposing a subfolder of a private repo as public. Recommended options:

### Option A — Public repo for README + releases (recommended)

* Create a public repository (e.g. `photo-gallery-manager-public`).
* Copy a sanitized `README.md` and upload release assets to that repo’s Releases.
* From the private repo’s CI, publish the installer assets to the public repo using `gh` CLI or GitHub API with a token that has access to the public repo.

**Pros:** keeps source private while exposing documentation and installers.

### Option B — Host assets on a public storage

* Keep the code private and upload installers to a public S3 bucket or cloud storage.
* Publish download links on a public repo or website.

---

## Security best practices

* Never commit `service_role` or private keys to version control.
* Use `VITE_` env variables for the client and store secrets in CI.
* Configure Row-Level Security (RLS) and fine-grained policies in Supabase.
* For wide distribution, code-sign installers (Windows/macOS) to avoid user trust issues.

---

## License & contributions

* Recommended default: **MIT**. Add a `LICENSE` file at repo root.
* If accepting contributions, add `CONTRIBUTING.md` with guidelines (branch strategy, tests, linting).
* Report issues and request features via GitHub Issues in the repo.

---

## Helpful commands (summary)

```bash
# install deps
npm ci

# dev (web)
npm run dev

# electron dev (another terminal)
$env:ELECTRON_START_URL="http://localhost:5173"; npm run start:electron

# build web
npm run build

# build + package electron (Windows x64)
npm run build:electron

# create a release locally using gh CLI
gh release create v1.0.0 release/installer.exe --title "v1.0.0" --notes "Release notes..."
```

