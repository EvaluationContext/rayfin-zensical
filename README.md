# Zensical Docs on Microsoft Fabric

A documentation site built with **Zensical**, deployed to **Microsoft Fabric** using **Rayfin**.

---

## What is Zensical?

[Zensical](https://zensical.org) is a static site generator purpose-built for documentation. You write content in Markdown, configure the site via `zensical.toml`, and Zensical produces a fully self-contained static site in the `site/` folder — complete with navigation, search, theming, and syntax highlighting.

Key concepts:
- **`docs/`** — your Markdown source files
- **`zensical.toml`** — project configuration (site name, URL, theme, navigation, etc.)
- **`site/`** — the generated static output (HTML, CSS, JS); do not edit directly

---

## What is Rayfin?

[Rayfin](https://github.com/microsoft/rayfin) is a deployment tool for **Microsoft Fabric Apps**. It reads a `rayfin/rayfin.yml` configuration file and manages deploying your project's services — including static file hosting — to Fabric.

Key concepts:
- **`rayfin/rayfin.yml`** — declares the app ID, name, and which Fabric services to enable (data, auth, storage, static hosting, etc.)
- **`buildCommand`** — an optional command Rayfin runs before deploying (e.g. `npm run build`)
- **`folder`** — the local output folder Rayfin uploads to static hosting (e.g. `site/`)

---

## What are Microsoft Fabric Apps?

[Microsoft Fabric Apps](https://learn.microsoft.com/en-us/fabric/apps/project-structure) are a hosting and distribution model within Microsoft Fabric. They allow you to package and publish web experiences — including static sites — directly into Fabric workspaces. Users in your organisation can then access the app through the Fabric portal without needing a separate hosting infrastructure.

---

## How They Work Together

```
docs/ (Markdown)
      │
      ▼
  zensical build          ← triggered by Rayfin's buildCommand
      │
      ▼
  site/ (static HTML/CSS/JS)
      │
      ▼
  npx rayfin up           ← reads rayfin/rayfin.yml, builds & deploys
      │
      ▼
  Microsoft Fabric App    ← accessible in the Fabric portal
```

1. You write documentation as Markdown files in `docs/`.
2. `zensical build` (via `npm run build`) compiles them into the `site/` folder.
3. `npx rayfin up` reads `rayfin/rayfin.yml`, runs the build command, then uploads `site/` to your Fabric App's static hosting.
4. The published site is available at the URL set in `zensical.toml` under `site_url`.

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (for `npm` and `npx`)
- Zensical installed (see [zensical.org](https://zensical.org))
- Access to a Microsoft Fabric workspace

### Local Development

```bash
npm run dev
```

This starts a local dev server (default: `http://0.0.0.0:8000`) with live reload.

### Build

```bash
npm run build
```

Generates the static site into `site/`.

### Deploy to Fabric

1. Update `site_url` in `zensical.toml` to your Fabric App URL.
2. Sign in to Rayfin:

```bash
npx rayfin login
```

3. Run:

```bash
npx rayfin up --workspace-id <your-workspace-id>
```

Rayfin will build the site and deploy it to your Fabric App automatically.

> **Dev container users:** The `RAYFIN_ENCRYPTION_FALLBACK_ENABLED=true` environment variable is pre-set in `.devcontainer/devcontainer.json`, so no extra flags are needed.

---

## Project Structure

```
├── docs/               # Markdown source files
├── rayfin/
│   └── rayfin.yml      # Rayfin deployment configuration
├── site/               # Generated static site (build output)
├── zensical.toml       # Zensical project configuration
└── package.json        # npm scripts (build, dev)
```
