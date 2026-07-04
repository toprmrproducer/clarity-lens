# ClarityLens — AGENTS.md

Standalone, single-purpose AstroJS tool site. Split out from the multi-tool
"anyconvert" project so this tool lives on its own keyword-matched domain.

## What this is

ClarityLens does exactly ONE thing: enlarge a photo 2x, 3x, or 4x using real
AI super-resolution (ESRGAN), running 100% on-device in the browser via
TensorFlow.js + WebGL. No uploads, no server-side processing, no accounts.

This is deliberately single-purpose. The SEO strategy for this whole tool
family is **one keyword-matched domain per tool** rather than one big
do-everything utility dump. Do NOT add other tools, a multi-tool nav, or
"more tools" cross-links to sibling projects. If asked to expand scope,
that is a signal to spin up a new sibling project instead, not to bolt
another tool onto this one.

## Stack

- Astro 7 (`output: 'static'`), no server/SSR — 100% client-side.
- Tailwind v4 via `@tailwindcss/vite` (no `tailwind.config.js`, config lives
  in `src/styles/global.css` under `@theme`).
- `upscaler` + `@upscalerjs/esrgan-slim` for the actual AI upscaling
  (TensorFlow.js under the hood, models loaded per scale factor: 2x/3x/4x).
- `@astrojs/sitemap` for sitemap generation.
- TypeScript, strict, via `astro/tsconfigs/strict`.

## Design tokens (mandatory — do not deviate)

This is the shared design system across all sibling standalone tool sites
(stillmotion, reelshift, scriptflow, pixelforge, clarity-lens, etc.). Keep
it pixel-identical to those siblings.

| Token | Value | Usage |
|---|---|---|
| Background | `#FAF6EC` | warm cream, page background |
| Surface/card | `#FFFFFF` | cards, with `#E8DFC8` border |
| Border | `#E8DFC8` | warm border, never gray |
| Heading text | `#2B2013` | warm espresso brown |
| Body text | `#5C4F3D` | warm brown-gray |
| Muted text | `#8A7C64` | captions, meta, footnotes |
| Accent/CTA | `#C9982E` | warm gold — buttons, links, active states |
| Accent hover | `#B8860B` | darker gold |
| Error border | `#E8B4B4` | soft red, not harsh |
| Error bg | `#FBEDED` | soft red background |
| Error text | `#8C3B3B` | muted red-brown |

Fonts: **Fraunces** (display/serif) for all headings, weight 600-700,
slightly negative letter-spacing (`-0.02em`). **Inter** for body/UI. Both
loaded via Google Fonts `<link>` in `Layout.astro` head with
`display=swap`. Tokens are defined once in `src/styles/global.css` under
`@theme` (`--color-cream`, `--color-gold`, `--font-display`, etc.) — reuse
those Tailwind theme vars where practical rather than re-hardcoding hex.

No gradients. No dark mode. Rounded-xl corners, soft shadows only, generous
whitespace. This must read as a small, confident, premium product — never
a generic free-AI-tool dump.

## Pages

- `index.astro` — the tool itself (upload/drag-drop, scale select, upscale,
  before/after compare, download).
- `about.astro`, `privacy.astro`, `faq.astro`, `404.astro` — required for
  AdSense eligibility across this whole tool family. Linked from header
  (About/FAQ) and footer (About/Privacy/FAQ).

## Security

Any user-controlled string rendered into the DOM must go through the
`escapeHtml()` helper defined inline in `index.astro`'s `<script>` block
before being assigned via `innerHTML` (currently used for the selected
filename). This is a standing requirement across the whole tool family —
do not bypass it even for "obviously safe" strings.

## Known gotchas

- **iCloud sync + node_modules**: `node_modules` is renamed to
  `node_modules.nosync` with a symlink back to `node_modules`, so iCloud
  does not try to sync hundreds of thousands of tiny package files. Always
  run `npm install` fresh on a new machine rather than relying on iCloud to
  sync dependencies.
- **`astro check` crash**: `tsconfig.json`'s `exclude` must list BOTH
  `"node_modules"` and `"node_modules.nosync"` — otherwise `astro check` /
  the TS server walks into `node_modules.nosync` (which resolves through
  the symlink) and crashes or hangs.
- **Dev port**: this project's dev/preview server is pinned to port
  **4344** (see `package.json`), inside the shared 4340–4360 range
  reserved for this tool family, chosen to avoid colliding with sibling
  projects (reelshift/scriptflow/stillmotion are in the 4330s; 4340-4342
  were already claimed by other concurrently-built siblings at the time
  this project was created).
- **WebGL required**: the upscaler needs WebGL for GPU acceleration. The
  page checks `hasWebGL()` on load and shows a hard error state (hiding the
  tool body) if it's unavailable — don't remove that guard.

## Deploy process

1. `npm run build` — must complete with zero errors before deploying.
2. `source ~/.claude/credentials/netlify.env` and
   `export NETLIFY_AUTH_TOKEN=$NETLIFY_API_KEY` (or however the env file
   names it).
3. First deploy: `netlify sites:create --name clarity-lens
   --disable-linking`, then write `.netlify/state.json` with the returned
   site ID to link the local folder to that site.
4. `netlify deploy --prod --dir=dist` to ship.
5. Verify the live production URL for real (not just localhost) before
   calling it done.

## CLAUDE.md

`CLAUDE.md` in this directory is a symlink to this file (`AGENTS.md`) so
both Claude Code and any Codex/Agents-style tooling read the same source
of truth. Edit `AGENTS.md`, never edit through the symlink directly.
