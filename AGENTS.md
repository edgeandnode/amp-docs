# AGENTS.md

This file provides guidance to coding agents when working with code in this repository.

## Project Overview

This is the landing page and installer distribution site for Amp, a tool for building and managing blockchain datasets. The site is built with Astro and serves the `ampup` installer script.

## Package Manager

Use `pnpm` for all package management operations (specified in package.json packageManager field).

## Common Commands

```sh
# Development server
pnpm dev

# Production build
pnpm build

# Preview production build
pnpm preview
```

## Architecture

- **Framework**: Astro static site deployed on Vercel
- **Landing Page**: `src/pages/index.astro` - main landing page at `/`
- **Redirects**: `vercel.json` - permanently redirects `/docs` and `/docs/*` to `https://docs.ampdb.io/`
- **Installer**: `public/install` - shell script that downloads and installs ampup binary
  - Detects platform (Linux/Darwin) and architecture (x86_64/aarch64)
  - Downloads from GitHub releases: `github.com/edgeandnode/ampup/releases/latest`
  - Served at `https://ampup.sh/install`

## Key Components

- `src/pages/index.astro` - Landing page with installation command and link to `https://docs.ampdb.io/`
- `vercel.json` - Permanent redirects from `/docs` and `/docs/*` to `https://docs.ampdb.io/`
- `public/install` - Platform-agnostic installer script that:
  - Performs platform/architecture detection
  - Downloads appropriate ampup binary from GitHub releases
  - Executes ampup initialization
  - Handles cleanup

## Documentation

Amp documentation is hosted separately at `https://docs.ampdb.io/`. The former Starlight docs at `/docs` were removed, and `vercel.json` permanently redirects `/docs` and `/docs/*` to `https://docs.ampdb.io/`.

The installer is the primary distribution mechanism referenced in README and served at the ampup.sh domain.
