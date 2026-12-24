# dev@dev-box — Endalkachew Yaregal Portfolio

A minimalist, responsive, retro-futuristic terminal portfolio for Endalkachew Yaregal.
**Zero frameworks. Zero dependencies. Zero build steps.** Pure HTML, CSS, and modern JavaScript.

---

## ⚡ Features

- **Interactive Terminal UI**: Fully functional command-line interface with history (`↑` / `↓`), cycling tab autocompletion (including aliases), and deep-link routing (`#about`, `#projects`, `#stack`, `#contact`, `#cv`, `#open-<slug>`).
- **Zero Build Step**: Pure static files. No Webpack, Vite, or bundle pipeline required — ready to host anywhere instantly.
- **Config-Driven Architecture**: All personal profile data, skills, and projects live in `config.js`.
- **Responsive & Mobile Optimized**:
  - `100dvh` viewport handling with notch and safe-area support (`viewport-fit=cover`).
  - Touch targets sized to 34–40px on mobile.
  - On-screen keyboard scroll protection (no unwanted focus zoom on touch devices).
  - Breakpoints tested from Galaxy Fold (280px) to 4K desktop screens.
- **Full SEO & Social Sharing (OG)**:
  - High-resolution Open Graph image (`og.png`, 1200×630).
  - Apple touch icon (`apple-touch-icon.png`) & PWA web app manifest (`site.webmanifest`).
  - Search engine crawlers ready (`robots.txt` and `sitemap.xml`).
  - Google Schema.org JSON-LD Person metadata.
  - Dedicated custom terminal-themed `404.html` error page with auto-redirect.
- **Pixel-Art Portrait**: Your full, uncropped pixel-art photo shown in `about`, rendered with crisp `image-rendering: pixelated`.
- **Crawler & No-JS Friendly**: Static hero and full project list are pre-rendered in the HTML; JavaScript replaces them with the interactive terminal on load.
- **Accessibility & Performance**:
  - Full keyboard navigation with clear `:focus-visible` rings.
  - Screen-reader announcements via a polite live region for every command result.
  - Respects `prefers-reduced-motion` globally.
  - Performance-minded: no runtime dependencies, tiny SVG/PNG assets, portrait loaded only when `about` runs.

---

## 💻 Terminal Commands

| Command | Aliases | Description |
|---|---|---|
| `help` | — | Show the list of all available commands |
| `about` | `whoami` | Personal background, education, and internship availability |
| `projects` | `ls` | Browse all featured engineering projects |
| `open <slug>` | `project <slug>`, `cat <slug>` | View in-depth architecture, description & highlights for a project |
| `stack` | `skills` | Core technical stack grouped by domain |
| `contact` | `email` | Reach out via email, GitHub, LinkedIn, or copy email to clipboard |
| `cv` | — | Open resume (`Endalkachew_Yaregal_CV.pdf`) in a new tab |
| `clear` | — | Clear terminal screen history |

> **Pro Tip**: Use `Tab` to autocomplete (aliases included) and press it again to cycle through ambiguous matches. Use `↑` / `↓` to recall command history. Project details are shareable at `#open-<slug>`, e.g. `#open-feedwise`.

---

## 🛠️ Local Development

To run and preview locally, you only need any local HTTP server:

```sh
# Using Python:
python3 -m http.server 8000

# Or using Node:
npx serve .
```

Open [http://localhost:8000](http://localhost:8000) in your browser.

Direct section deep links work out of the box:
- `http://localhost:8000/#about`
- `http://localhost:8000/#projects`
- `http://localhost:8000/#stack`
- `http://localhost:8000/#contact`
- `http://localhost:8000/#cv`
- `http://localhost:8000/#open-feedwise`

---

## ⚙️ Content Configuration

All site content is maintained in `config.js`. Note: for crawler/no-JS support,
the hero and project list are also pre-rendered in `index.html` — when you change
profile or project copy, update the matching static seed there too.

### 1. Personal Profile & Links
```javascript
window.SITE = {
  profile: {
    name: 'Endalkachew Yaregal',
    role: 'Systems Architect & Software Engineering Student',
    email: 'endalkachewyaregal747@gmail.com',
    github: 'https://github.com/Endalk-sudo',
    linkedin: 'https://www.linkedin.com/in/endalkachew-yaregal-swe',
    cv: './Endalkachew_Yaregal_CV.pdf',
    portrait: './assets/me-pixel.webp',      // shown in the `about` command
    portraitAlt: 'Pixel-art portrait of Endalkachew Yaregal',
    location: 'Addis Ababa, Ethiopia',
    tagline: 'I build offline-first software for clinics and small teams — tools that keep working when the power flickers and the internet drops.',
    availability: 'Open to a 4-month software engineering internship starting February 2027 (onsite or hybrid) · also open to building software for clinics and small teams',
    availabilityShort: 'Open to a 4-month internship · Feb 2027',
    experience: {
      role: 'Systems Architect & Project Lead',
      company: 'Vertex Tech',
      period: 'current',
    },
    education: {
      school: 'Woldia University',
      degree: 'BSc Software Engineering',
      period: 'fourth year · in progress',
    },
    award: {
      title: 'Certificate of Appreciation — Digital Clinic Management System',
      issuer: 'Dr. Nebiat Arage Specialty Clinic, Woldia · via Vertex Tech',
      year: '2026',
    },
    about: [
      'Most clinics do not need more software. They need tools that work when the power flickers, the internet drops, and the waiting room is full. That is what I build.',
      // ... more paragraphs shown in the `about` command
    ],
    skills: {
      languages: 'TypeScript, JavaScript, Python, SQL, Dart',
      backend: 'Node.js, Express, REST APIs, WebSockets/SSE, BullMQ, Redis, background workers, Telegram Bots (aiogram), Better Auth, JWT, Zod',
      database: 'PostgreSQL (+ PostGIS, pg_trgm), Prisma ORM, Drizzle ORM, Supabase, Firestore, SQLite, Redis',
      frontend: 'React 19, Next.js 16, Vite, TanStack Start/Router/Query, Zustand, Tailwind CSS, shadcn/ui, React Native (Expo), Flutter, Capacitor, MapLibre GL',
      cloud_ops: 'Docker, Docker Compose, Nginx, Caddy, Vercel, Render, Railway, Cloudflare Workers, GitHub Actions/CI',
      integrations: 'Gemini AI, Addis Scribe STT, Ollama (local AI), Stripe, TeleBirr, CBE / verify.leul.et, S3 / Backblaze B2 / MinIO, Firebase Auth, Resend/SMTP',
      specialties: "Offline-first & on-prem systems, Ethiopian localization (Amharic/Ge'ez, Ethiopian calendar, ETB, TeleBirr/CBE), multi-tenant SaaS, background jobs, AI pipelines",
    },
  },
  ...
};
```

### 2. Adding / Editing Projects
Add or edit project entries in `projects: [...]`:
```javascript
{
  slug: 'clinic-emr',
  name: 'Ethiopian Clinic Management System',
  year: '2026',
  status: 'production', // 'production' | 'live' | 'stable' | 'beta' | 'archived'
  blurb: 'Offline-first clinic management platform running 100% on a local clinic LAN.',
  outcome: 'Replaces paper files and spreadsheets for a real specialty clinic...',
  desc: 'Full description shown by `open <slug>`...',
  stack: ['TypeScript', 'React 19', 'PostgreSQL 17', 'Drizzle ORM', 'Docker'],
  url: '', // Live demo URL (leave '' if none)
  repo: '', // GitHub URL (leave '' if private)
  note: 'Deployed at Dr. Nebiat Arage Specialty Clinic, Weldiya · Private production system',
  highlights: [
    'Earned a Certificate of Appreciation for leading the clinic deployment',
    '100% on-premise LAN architecture with zero cloud dependencies',
  ],
}
```

`note` is optional metadata shown on cards and detail views — use it to mark private repos, contributor roles, awards, or deployment context. The current featured list includes 12 projects: ECMS, FeedWise, Woldia Smart Waste Management, KeyForge, ArifCap, Moneyline, A-kiyon FCMS, LexiLearn AI, Fly Star FCMS, Full Stack Time Capsule, Amharic Auto-Caption Generator, and UniExam Hub.

---

## 🚀 Deployment & Hosting Guide

Because there are no build steps, deployment is instantaneous. Simply upload or link the repository to your host of choice.

### Deployment Files Checklist
Ensure all these files are pushed to your repository:
```
├── index.html                 # Main single-page application & terminal engine
├── config.js                  # Profile, skills, and projects data source
├── assets/
│   └── me-pixel.webp           # Full pixel-art portrait used by `about`
├── tools/source/my_image.png  # Original portrait source (for regeneration only)
├── tools/generate_assets.py   # Dev-only asset generator (requires Pillow)
├── Endalkachew_Yaregal_CV.pdf # Resume PDF
├── 404.html                   # Custom terminal 404 page with auto-redirect
├── og.png                     # Open Graph 1200x630 social card
├── apple-touch-icon.png       # 180x180 iOS home screen icon
├── icon-192.png               # 192x192 PWA icon
├── icon-512.png               # 512x512 PWA icon
├── favicon.svg                # Vector SVG favicon
├── favicon.ico                # Multi-size ICO favicon (16/32/48)
├── site.webmanifest           # Progressive Web App manifest
├── robots.txt                 # Search engine directives & sitemap location
├── sitemap.xml                # SEO sitemap with lastmod date
└── .nojekyll                  # Prevents GitHub Pages from ignoring special files
```

> Static hosts upload every file in the repository. `tools/source/my_image.png` is
> only needed to regenerate the portrait; add an ignore rule in your host settings
> if you want it excluded from the deployment.

### Hosting Options

#### 1. Cloudflare Pages / Workers (Current Target)
- **Domain**: `https://portfolio.endalkachewyaregal747.workers.dev/`
- Connect your GitHub repo to Cloudflare Pages:
  - Framework preset: `None`
  - Build command: `(leave empty)`
  - Output directory: `/`
- Custom domain: Add your domain in the Cloudflare dashboard under *Custom domains*.

#### 2. Vercel
- Import repository into Vercel.
- Framework preset: `Other`.
- Output directory: `.` (root).
- Deploy.

#### 3. Netlify
- Import repository from Git.
- Build command: `(none)`.
- Publish directory: `.` (root).

#### 4. GitHub Pages
- Go to repository **Settings** → **Pages**.
- Source: Deploy from a branch (`main`, `/ (root)`).
- The included `.nojekyll` file ensures all static assets load properly.

> **Note on Custom Domains**:
> If you deploy on a domain other than `portfolio.endalkachewyaregal747.workers.dev`, update:
> 1. `canonical`, `og:image`, `og:url`, `twitter:image`, and JSON-LD `url` in `index.html`.
> 2. `Sitemap:` URL in `robots.txt`.
> 3. `<loc>` entries in `sitemap.xml`.

---

## 🖼️ Regenerating Pixel Assets

The site has no build step, but the pixel-art portrait can be regenerated locally with Pillow:

```sh
pip install pillow
python3 tools/generate_assets.py
```

This resizes the full `tools/source/my_image.png` into `assets/me-pixel.webp`
without cropping. To use a different portrait, replace that source file.

---

## 📝 Changelog

### v1.6 — Real Profile Data, Clinic Flagship & Expanded Projects
- Updated profile to match LinkedIn/GitHub/CV: Systems Architect & Project Lead at Vertex Tech, fourth-year SWE student at Woldia University, and the Certificate of Appreciation for the Digital Clinic Management System.
- Rewrote tagline/about around offline-first clinic software for small teams; made the `about` command data-driven with experience, education, award and availability.
- Updated the project list to 12 real projects from GitHub/LinkedIn with verified links, accurate stacks, private/contributor notes and live-demo statuses.
- Fixed existing project inaccuracies: LexiLearn AI (Drizzle ORM, local Ollama, 2,569 CEFR words), A-kiyon (Firebase Storage + sharp), plus expanded FeedWise and Full Stack Time Capsule details.
- Fixed hardcoded hero location to read from `config.js`; synced static crawler seed, SEO/OG/Twitter metadata, JSON-LD, web manifest and sitemap.
- Added `production`/`archived` status support, project notes, and `open <slug>` help row; updated README configuration docs.
- Refreshed the Open Graph social card (`og.png`) and one-page CV PDF with the updated role, Vertex Tech experience, clinic award and project list.

### v1.5 — Visuals, Crawlability & Terminal Polish
- Added your full pixel-art portrait to `about`.
- Pre-rendered the hero and full project list in HTML for crawlers and JS-disabled visitors; JS swaps in the interactive terminal on load.
- Added screen-reader announcements for command results and converted all inline handlers to delegated `data-cmd` actions with safe URL validation.
- Added `#open-<slug>` deep links for project details, alias-aware/cycling Tab completion, and tighter qualitative copy.
- Added `tools/generate_assets.py` for regenerating the pixel-art portrait.
- Follow-up polish: removed mobile autofocus, improved low-contrast colors and AA compliance, hid JS-only controls when JS is off, added `beta` status styling, fixed `open ` completion, shortened metadata, and optimized the portrait to 120 KB.

### v1.4 — Production Polish & Full Responsiveness Pass
- Comprehensive breakpoint optimization (Galaxy Fold 280px to 4K desktop).
- Mobile keyboard auto-zoom fix (`16px` font on touch devices) and `100dvh` viewport handling.
- Enhanced touch targets (34–40px) and disabled disruptive auto-focus on touch screens.
- Open Graph social share banner (`og.png`), apple touch icon, SVG/ICO favicons, and web manifest.
- Custom terminal `404.html` with graceful redirect and GitHub Pages `.nojekyll` support.
- Fully synchronized metadata and schema across `index.html`, `config.js`, `sitemap.xml`, and `robots.txt`.

### v1.3 — Contact Redesign & Spec Consistency
- Unified contact spec sheet layout matching the technical stack.
- Fixed-width copy button to eliminate layout shifts on copy.
- Accessible `<button>` elements for all command chips.

### v1.2 — Technical Stack Spec Redesign
- Clean, prioritized spec-sheet layout replacing rainbow card grid.
- Keyboard navigation hints (`↑↓` history, `Tab` complete).
- Focus rings for improved accessibility (`:focus-visible`).

### v1.1 — Hybrid Monospace Typography
- Integrated **JetBrains Mono** for clean code/body reading and **Space Mono** for retro terminal headers.

### v1.0 — Initial Terminal Architecture
- Streamlined retro terminal dashboard with persistent prompt and curated engineering showcase.
