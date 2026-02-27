# Passphrase Generator

A passphrase generator web app.

**Live demo:** https://jadujoel.github.io/passphrase-generator/

## Tech Stack

- **Runtime / Bundler:** [Bun](https://bun.sh)
- **Framework:** React 19
- **Styling:** Tailwind CSS 4 with [shadcn/ui](https://ui.shadcn.com) components (New York style)
- **Linting / Formatting:** [Biome](https://biomejs.dev)
- **Deployment:** GitHub Pages via GitHub Actions

## Prerequisites

- [Bun](https://bun.sh) (latest)

## Getting Started

```bash
# Install dependencies
bun install

# Start the dev server (with HMR)
bun dev
```

The dev server starts at **http://localhost:3000** with hot module reloading and browser console forwarding.

## Scripts

| Command | Description |
| --- | --- |
| `bun dev` | Start the development server with HMR |
| `bun start` | Start the production server |
| `bun run build` | Build the static site to `dist/` |
| `bunx tsc --noEmit` | Type-check the project |
| `bunx biome check` | Lint and format check |

### Build Options

The build script accepts additional flags:

```bash
bun run build --outdir=dist --sourcemap=linked --minify
```

Run `bun run build --help` for a full list of options.

## Project Structure

```
src/
  index.html          # HTML entry point
  frontend.tsx        # React DOM bootstrap (with HMR support)
  App.tsx             # Root React component
  index.ts            # Bun server entry point
  index.css           # App-level styles
  components/ui/      # shadcn/ui components (Button, Card, Input, etc.)
  lib/utils.ts        # Utility helpers (cn)
styles/
  globals.css         # Tailwind + theme configuration
build.ts              # Custom Bun build script
biome.json            # Biome linter/formatter config
```

## Deployment

The app is automatically deployed to GitHub Pages on every push to `main` via the workflow in `.github/workflows/deploy.yml`.

To enable deployment on a new fork/clone:

1. Go to **Settings → Pages** in your GitHub repo.
2. Under **Source**, select **GitHub Actions**.
3. Push to `main` (or trigger the workflow manually via **Actions → Deploy to GitHub Pages → Run workflow**).

## License

MIT
