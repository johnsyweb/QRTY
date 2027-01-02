# QRTY

QR and barcode decoder using screen capture or image upload. Capture a section of your screen to automatically scan codes, or upload an image file.

## Why QRTY?

Have you ever received a QR code in an email and wanted to use it, but it's just an image, not a clickable link? QRTY solves this problem by letting you quickly convert QR codes from images into usable URLs that you can click, copy, or share.

Whether you receive QR codes via email, screenshots, or any other image format, QRTY processes them entirely in your browser (no data leaves your device) and gives you immediate access to the URLs or data they contain.

## Features

- Capture your screen to automatically detect QR codes and barcodes
- Upload image files containing QR or barcode data
- Automatically decode multiple codes in a single capture or image
- Open or share decoded URLs (with clipboard fallback) or copy any decoded text
- Fully keyboard accessible
- Minimal interface that doesn't block QR codes
- Styled to match www.johnsy.com design, including header with breadcrumbs and footer
- Privacy-focused: all processing happens locally in your browser

## Setup

This project uses [mise](https://mise.jdx.dev) for tool versions and [aube](https://aube.jdx.dev/) for package management (see [ADR 0001](docs/adr/0001-aube-paranoid-package-manager.md)).

### Prerequisites

1. Install mise if you haven't already:

```bash
curl https://mise.run | sh
```

Or follow the [official installation instructions](https://mise.jdx.dev/getting-started.html).

2. Ensure mise is initialised in your shell (add to your shell config if needed):

```bash
eval "$(mise activate zsh)"  # for zsh
# or
eval "$(mise activate bash)" # for bash
```

### Installation

```bash
mise run setup
```

That installs the pinned Node.js and aube versions, then runs `aube install`.

## Usage

The application is a web app hosted at `www.johnsy.com/QRTY/`. To use it:

1. Click "Upload Image" to upload an image file containing a QR code or barcode
2. Any decoded values will be displayed automatically
3. Use the action buttons to open, share, or copy decoded values
4. Press `Escape` to reset the results view
5. You can also click "Capture Screen" in desktop browsers that support screen sharing; unsupported browsers will show an error and you can fall back to the upload option

## Screenshots

![Screenshot of QRTY displaying decoded QR code results](./assets/og-image.png)

## Iconography

- Primary app icon:

  ![QRTY app icon showing stylised QR code](./assets/icon-512.png)

- Meta QR code (links to the hosted app):

  ![QR code for https://www.johnsy.com/QRTY/](./assets/qr-code.png)

## Keyboard Shortcuts

- `Space` (when screen capture is available) - Start/stop screen capture
- `Escape` - Stop capture or reset the results view

## Development

- `mise run dev` / `aube run dev` - Run local development server
  - Served from `http://localhost:5173/QRTY/`
  - Use `aube run dev -- --host` to bind to your local network (e.g. `http://<your-ip>:5173/QRTY/`) for testing on phones/tablets
- `aube run preview` - Preview the production build locally
  - Served from `http://localhost:4173/QRTY/` by default
- `aube run lint` - Run ESLint
- `aube run format` - Format code with Prettier
- `aube run format:check` - Check code formatting with Prettier
- `aube run typecheck` - Run TypeScript checks (includes renderer helpers and build scripts)
- `aube run generate:icons` - Generate icon files from SVG
- `aube run generate:og-image` - Generate OpenGraph image
- `aube run generate:qr-code` - Generate QR code image for the site URL
- `aube run generate:all` - Generate all assets
- `mise run build` / `aube run build` - Build the site and assets into `dist/` (runs Vite build, copies sitemap and `.nojekyll`, and generates icons, OG image, and QR code)
- `mise run lighthouse` / `aube run lighthouse` - Run Lighthouse (performance, accessibility, best-practices, SEO) against the preview server; fails if accessibility, best-practices, or SEO score below 100 (used in CI)
- `mise run cibuild` - Frozen install plus format, lint, typecheck, test, build, and Lighthouse (same merge gates as CI)
- `mise run update-deps` - Show outdated packages, then bump within `package.json` ranges
- `mise run update` - Refresh tools and dependencies after `git pull`
- `mise run audit` - Audit dependencies for fixable advisories
- `mise run todos` - Fail when a TODO is more than 7 days old (needs Docker and full git history)

## Requirements

- Modern web browser with screen capture API support (Chrome, Firefox, Edge, Safari)
- HTTPS connection (required for screen capture API)

## Deployment

### GitHub Pages

The app uses a unified CI/CD workflow (see `.github/workflows/ci.yml`):

1. On pull request or push to `main`, the workflow runs: build (with dist cache), lint-test, Lighthouse (accessibility and related audits), and HTML validation
2. On push to `main`, if all jobs pass, the site is built and deployed to GitHub Pages via the deploy job
3. Configure the repository’s GitHub Pages source to use the “GitHub Actions” deployment method

**Dependencies**: [Mend Renovate](https://github.com/apps/renovate) via [johnsyweb/renovate-config](https://github.com/johnsyweb/renovate-config) owns npm and GitHub Actions updates (see [ADR 0002](docs/adr/0002-renovate-for-dependency-updates.md)). Fleet membership and required checks (including `renovate-verify` from aube-lock) live in [johnsyweb/github-infra](https://github.com/johnsyweb/github-infra).

### Manual Deployment

To manually deploy to `www.johnsy.com/QRTY/`:

1. Generate assets: `mise run build`
2. Upload the contents of the `dist/` directory to the web server at `/QRTY/`
3. Ensure the `.nojekyll` file is included (prevents Jekyll processing on GitHub Pages) - this is generated into `dist/` during the build

The app uses only static files (HTML, CSS, JavaScript) and CDN-hosted libraries (jsQR and ZXing), so no server-side processing is required.

## License

[MIT](LICENSE)

## Dependency audit

Dependencies are audited on every pull request and push to `main`, and weekly by the [`aube-audit`](.github/workflows/aube-audit.yml) workflow.

When a security fix is too new for `minimumReleaseAge`, add that release to `minimumReleaseAgeExclude` in [`aube-workspace.yaml`](aube-workspace.yaml) and mark temporary overrides with a `TODO`. [glyptodont](https://github.com/johnsyweb/glyptodont) fails CI and `mise run cibuild` once a TODO is more than seven days old, so those pins are removed after the release has aged out. Run the check with `mise run todos`, which needs Docker and the full git history.
