# 0x1.live

The marketing site and case-study collection for **0x1** — a senior product studio that ships MVPs, AI-powered products and full-stack apps for founders.

→ Live: [0x1.live](https://0x1.live)
→ Book a call: [calendar](https://calendar.app.google/iG5qYkZaPzdqXAxb6)

---

## Stack

Zero dependencies. Single-file pages, hand-written HTML + CSS + vanilla JS.

- **Fonts:** Space Grotesk (display) · Inter (body) · JetBrains Mono (code)
- **No framework, no build step.** Open the HTML in a browser, you're done.
- **Hosting target:** any static host. Vercel, Netlify, Cloudflare Pages, S3 — all fine.

## Structure

```
.
├── index.html                          # main marketing site
├── case-studies/
│   └── leadsynth-ai.html                # LeadSynth AI case study
├── package.json                         # for `npx serve` only — no real deps
├── .gitignore
├── LICENSE
└── README.md
```

## Run locally

```bash
# any static server works — pick one:

npx serve .            # node
python3 -m http.server # python
caddy file-server      # caddy
```

Then open `http://localhost:3000` (or whatever port).

## Deploy

### Vercel
```bash
npx vercel
```
No config needed. Vercel auto-detects static and serves `index.html` from root.

### Cloudflare Pages
1. Push to GitHub.
2. Connect repo in Cloudflare dashboard.
3. Build command: *(none)*
4. Output directory: `/`

### Netlify
Drag-and-drop the folder, or connect the repo. No build settings required.

## Editing

Each page is a single self-contained HTML file with embedded `<style>` and `<script>` blocks. CSS custom properties live at the top of each file (search `:root {`) — change the accent color, background, type scale, spacing tokens in one place.

```css
:root {
  --bg: #0A0A0F;
  --accent: #00FF88;
  --cyan: #00E5FF;
  --text: #EDEDF0;
  /* … */
}
```

### Adding a new case study

1. Copy `case-studies/leadsynth-ai.html` → `case-studies/<slug>.html`.
2. Edit hero, stats, sections to taste.
3. Add a portfolio card on `index.html` linking to the new file.

## License

MIT — see [LICENSE](./LICENSE).
