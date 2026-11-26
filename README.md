# kluris-site

The marketing and tutorial site for [Kluris](https://github.com/ngvoicu/kluris) — *the SME your team never had.*

Lives at **[https://kluris.ngvoicu.dev/](https://kluris.ngvoicu.dev/)**.

## Stack

- Three static pages — `index.html`, `presentation.html`, `walkthrough.html` (no build step, no framework, no bundler)
- Inline CSS + `tailwind.css`, the Tailwind classes the pages use, compiled once and kept as a plain file (see [The Tailwind file](#the-tailwind-file))
- Vanilla JS for the hero brain canvas and the tour's slide navigation
- Hosted on **GitHub Pages** with custom domain

## Files

| File | Purpose |
|---|---|
| `index.html` | The landing page (15 sections, ~2,330 lines) |
| `presentation.html` | The guided tour: ten slides, keyboard navigation |
| `walkthrough.html` | The screenshot-by-screenshot walkthrough |
| `walkthrough/01.png`–`22.png` | The 22 screenshots `walkthrough.html` shows (`01` is the current `kluris create` wizard for `acme`; `07` is the C4-style MRI drilled into Projects › Kluris) |
| `logo.png` | Brand logo (used in nav, hero, footer) |
| `logo.webp` | Source brand image (kept as reference; no page loads it) |
| `specmint-logo.webp` | Specmint logo in the Kluris × Specmint sections (`specmint-logo-with-text.png` is on disk, unreferenced) |
| `mri-overview.png`, `mri-inspector.png` | `kluris mri` renders of the ngvoicu-sme brain, embedded in `index.html` and `presentation.html`, from the current C4-style viewer: the root view (lobes as boxes with synapse counts, file tree, Find/Recent) and a neuron modal (ngvoicu-site's Design neuron, chosen because its text carries no version history). The product README embeds `mri-overview.png` by its kluris.ngvoicu.dev URL |
| `favicon-16x16.png`, `favicon-32x32.png`, `favicon.ico` | Browser tab favicons (`favicon.ico` answers the implicit `/favicon.ico` request) |
| `apple-touch-icon.png` | iOS home screen icon (180×180) |
| `icon-192.png`, `icon-512.png` | PWA / Android icons |
| `team-sync.png` / `team-sync.webp` | The `#together` diagram (1600×1000; the WebP is served, the PNG is the `<picture>` fallback): Alice and Bob at their laptops, each with a copy of the brain, the shared brain above them, purple arrows bringing changes in and pink arrows sending them out, and five numbered badges the section's captions explain. It has no words in it, and its edges are exactly the page's `#0a0e1a`, so it sits on the section without a frame |
| `og-image.png` | Open Graph / Twitter Card image (1200×630): the logo, "kluris", the tagline and `kluris.ngvoicu.dev`; keep it under 200 KB |
| `install.sh`, `install.ps1` | The one-line installers the pages show: `curl -fsSL https://kluris.ngvoicu.dev/install.sh \| sh` and `irm https://kluris.ngvoicu.dev/install.ps1 \| iex` |
| `site.webmanifest` | PWA manifest |
| `tailwind.css` | The Tailwind CSS every page links, after its own `<style>` block (see [The Tailwind file](#the-tailwind-file)) |
| `fonts/` | The fonts every page uses, served from the site, with their OFL licences (see [The fonts](#the-fonts)) |
| `robots.txt` | Search engine directives, with content signals (search, ai-input and ai-train all yes) |
| `llms.txt` | For AI agents: what Kluris is (the home page's lede), the install commands as the pages give them, the three pages, and the repository's README and releases. Each page's head links it (`rel="describedby"`) |
| `sitemap.xml` | URL list for crawlers (the three pages, addresses only) |
| `CNAME` | GitHub Pages custom domain (`kluris.ngvoicu.dev`) |

## Local preview

```bash
open index.html
```

That is it. No dev server, no build, no install. Open the file directly.

## SEO

The site has a complete SEO setup:

- Title, description, keywords, canonical URL
- Open Graph tags for Facebook / LinkedIn / Discord
- Twitter Card tags for X
- Theme color for mobile browsers
- Apple touch icon + web manifest for PWA install
- Four JSON-LD structured data blocks on `index.html`: `SoftwareApplication`, `Organization`, `WebSite`, `VideoObject`
- `robots.txt` + `sitemap.xml`, and `llms.txt` for AI agents
- Semantic HTML with proper heading hierarchy
- Image alt attributes everywhere
- All internal links use anchor IDs

## GitHub Pages deployment

This folder is designed to deploy to GitHub Pages with a custom domain (`kluris.ngvoicu.dev`).

### One-time setup

1. **Push the folder to a GitHub repo** (for example `ngvoicu/kluris-site` — separate repo, or as a subfolder of `kluris` with Pages source set to that subfolder).

2. **Enable GitHub Pages:**
   - Repo → **Settings** → **Pages**
   - **Source:** Deploy from a branch
   - **Branch:** `main` / `/ (root)`
   - Save.

3. **Custom domain:**
   - Same Settings → Pages page
   - **Custom domain:** `kluris.ngvoicu.dev`
   - Save. GitHub will detect the `CNAME` file in this folder automatically.
   - Tick **Enforce HTTPS** once the cert is issued (a few minutes).

4. **DNS record** in the Cloudflare-managed `ngvoicu.dev` zone. `kluris.ngvoicu.dev` is a subdomain, not an apex domain, so one `CNAME` record points it at GitHub Pages:

   ```zone
   CNAME    kluris    ngvoicu.github.io
   ```

   No `A` records and no `www` record are needed.

5. **Wait for propagation** (DNS: minutes to hours · GitHub cert issuance: minutes).

### Subsequent deploys

Push `main` to both remotes. `origin` is the NAS; the push to `upstream` (GitHub) is what GitHub Pages builds and serves. No CI workflow needed — Pages handles a static site directly.

```bash
git add -A
git commit -m "site: copy tweak"
git push origin main
git push upstream main
```

For a build stuck in "building", see the Deploying section below.

## Editing

The landing page is one file, and so are the tour and the walkthrough. To change a section of the landing page, search for its section comment marker (e.g. `BEAT 1 — SET UP`) in `index.html` and edit inline.

What lives where: install, update and uninstall (`curl -fsSL https://kluris.ngvoicu.dev/install.sh | sh`, `irm https://kluris.ngvoicu.dev/install.ps1 | iex` plus the cmd.exe form, then open a new terminal; `kluris self-update`, `kluris self-uninstall`, `KLURIS_VERSION=3.2.3` to pin a release) are in `BEAT 1 — SET UP`, on tour slide 2 and in walkthrough phase 1. Ranked search (a question in the user's words, the `kluris search` it becomes, the scored results) is in `BEAT 4 — USE` and on tour slide 5. `REFERENCE` holds the CLI table (the order and wording of `kluris help`: `help`, then `commit`, `sync` and `resolve`, then `self-update` and `self-uninstall`), the agent-pattern table, the agent-bootstrap (`kluris wake-up`) card and the "Where the skill goes" card (skill folders per agent); `APPENDIX` holds the multi-brain rules (`--brain NAME`, the picker, `--brain all` for `dream`, `status`, `mri`, `sync` and the `companion` commands, non-interactive runs). Working together on one brain is `TOGETHER — ONE BRAIN, MANY PEOPLE` (`#together`, between Beat 7 and `REFERENCE`), built around `team-sync.png`: the picture beside five numbered captions that match its badges (1 reads pull teammates' commits, at most once a minute, within 3 seconds; 2 `kluris commit` of the approved files, which pulls, commits and pushes; 3 different parts merge on their own; 4 the same line goes to a person, who picks a version the agent writes before `kluris commit --merge <id> --paths <file>`; 5 `dream`/`mri` housekeeping, sent with commits left waiting in one background push), then three terminals (joining with `git clone` and `kluris register`, the agent's everyday write, a same-line conflict settled with `kluris commit --merge`), the "Merged on their own" / "Left for a person" pair (`kluris resolve` only for a file-versus-folder, binary or path-under-a-file conflict) and one closing line. Every command that opens a brain syncs it: there is nothing to turn on. Its terminal output comes from the binary, a two-person sandbox (a bare remote, two HOMEs). Tour slide 7 carries a short version with the same conflict flow, and the walkthrough's "the loop closes" card ends with it.

The kluris repository checks every page (`*.html`, `README.md`) with `scripts/release/check_site.sh <site dir>`, and its CI runs that against the published site: no retired words (the watch mode, the sync service, a major version after the product's name or as a `v` word, Python packaging), `AGENTS.md` identical to `CLAUDE.md`, and every `kluris <command> --flag` in a page's code known to the binary (`kluris help --json` and each command's `--help`). A push of the kluris repository's `main` checks the published site, so a release pushes the site first.

Agent claims stay exact; check them against the product README's Agents table and the binary (`kluris doctor` lists every folder it writes). Kluris writes one `kluris-<name>` `SKILL.md` per brain into the shared `~/.agents/skills/`, which Cursor, Codex, Devin, OpenCode, Kilo Code, Junie and others read. Four agents get their own copy: Claude Code (`~/.claude/skills/`), Hermes Agent (`~/.hermes/skills/` and every `~/.hermes/profiles/*/skills/`), Antigravity CLI (`~/.gemini/config/skills/`) and GitHub Copilot (`$COPILOT_HOME/skills/`, only when `COPILOT_HOME` is set). Any other agent that loads `SKILL.md` skills from one of those folders and can run a shell can use it. Do not write that it works with "every" agent.

Custom CSS variables and components live in each page's `<style>` block; the Tailwind utilities come from `tailwind.css`, linked right after it.

## The Tailwind file

`tailwind.css` holds the Tailwind utilities the three pages use. It replaced the Tailwind CDN script, which compiled them in every visitor's browser. It is Tailwind 3.4.17 with the forms 0.5.10 and container-queries 0.1.1 plugins (what the CDN served), the theme below, and the classes found in the three pages. Nothing that makes it lives in this repository, so **a class that is not already in `tailwind.css` does nothing until the file is made again**: after adding one, make it again, outside the repository:

```bash
mkdir -p /tmp/kluris-tw && cd /tmp/kluris-tw
npm i tailwindcss@3.4.17 @tailwindcss/forms@0.5.10 @tailwindcss/container-queries@0.1.1
echo '@tailwind base;@tailwind components;@tailwind utilities;' > in.css
# tailwind.config.js: the block below
SITE=<path to this repository> npx tailwindcss -c tailwind.config.js -i in.css -o "$SITE/tailwind.css"
```

```js
module.exports = {
  content: [process.env.SITE + '/*.html'],
  darkMode: 'class',
  theme: {
    extend: {
      colors: {
        bg: '#0a0e1a',
        surface: '#10141f',
        'surface-hover': '#141a28',
        border: 'rgba(255,255,255,0.06)',
        'border-hover': 'rgba(255,255,255,0.12)',
        text: '#e4e7ef',
        'text-dim': '#8a92a6',
        'text-muted': '#5b6275',
        purple: { DEFAULT: '#a78bfa', deep: '#8b5cf6', light: '#c4b5fd' },
        pink: '#ec4899',
        cyan: '#22d3ee',
        mint: { DEFAULT: '#34d399', dim: '#10b981', light: '#6ee7b7' },
        lobe: {
          pink: '#ec4899', orange: '#f59e0b', yellow: '#facc15',
          purple: '#a78bfa', green: '#34d399', magenta: '#f0abfc',
        },
      },
      fontFamily: {
        serif: ['DM Serif Display', 'Georgia', 'serif'],
        sans: ['Inter', 'system-ui', 'sans-serif'],
        mono: ['JetBrains Mono', 'Fira Code', 'monospace'],
      },
      borderRadius: {
        DEFAULT: '0.5rem',
        lg: '0.75rem',
        xl: '1rem',
        '2xl': '1.25rem',
        '3xl': '1.5rem',
      },
    },
  },
  plugins: [require('@tailwindcss/forms'), require('@tailwindcss/container-queries')],
};
```

One theme serves all three pages, so its corner radii hold everywhere: `rounded` is 0.5rem, `rounded-lg` 0.75rem, `rounded-xl` 1rem (Tailwind's defaults are 0.25, 0.5 and 0.75rem; `rounded-[0.25rem]` gives the smallest).

## The fonts

DM Serif Display (regular and italic), Inter (300–700) and JetBrains Mono (400–600), all SIL OFL, are served from `fonts/` as WOFF2, with each licence beside them (`*-OFL.txt`). They are the files Google Fonts serves for the stylesheet the pages used to load, `https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=Inter:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap` (DM Serif Display v17, Inter v20, JetBrains Mono v24): only its `latin` and `latin-ext` files, since the pages show no other script. Inter and JetBrains Mono are variable fonts, one file for every weight. Each page's `<style>` block starts with the same eight `@font-face` rules (Google's `unicode-range` and `font-display: swap`), and its head preloads `fonts/inter-latin.woff2` and `fonts/dm-serif-display-latin.woff2`, the two the first screen needs. No page makes a request to Google.

To refresh them, ask Google for that stylesheet as a current browser does, then download the `latin` and `latin-ext` files it lists over the ones in `fonts/`, under the same names, and copy any changed `unicode-range` into the `@font-face` rules of all three pages:

```bash
curl -s -A 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36' \
  'https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=Inter:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap'
# each /* latin */ and /* latin-ext */ block names a https://fonts.gstatic.com/…woff2 file: curl -o fonts/<name>.woff2 <url>
```

The licences come from `github.com/google/fonts` (`ofl/<family>/OFL.txt`). A character outside Latin (Greek, Cyrillic, Vietnamese) would need that subset's file and rule added the same way.

## License

The site itself follows the same MIT license as Kluris. The brand assets (`logo.png`, `logo.webp`) are © Gabriel Voicu — please do not reuse for derivative or competing products.

## Deploying (read this — Pages builds get stuck)

Push `main` to both remotes (`origin`, the NAS, and `upstream`, GitHub). The push to `upstream` is what makes Pages build automatically and goes live, so it is the owner's call — but builds **regularly hang in `"building"`**. After every push to `upstream`:

```bash
gh api repos/ngvoicu/kluris-site/pages/builds/latest --jq .status   # expect "built" within ~1 min
gh api -X POST repos/ngvoicu/kluris-site/pages/builds               # re-queue if it sits in "building"
```

Then confirm the change is actually live: `curl -s https://kluris.ngvoicu.dev/ | grep '<something-from-your-change>'`.
