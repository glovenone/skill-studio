# Skill Studio — Zero-Cost Bilingual Storefront & Interactive Demo Site

A single-file, zero-dependency editorial storefront (`index.html`) with live embedded interactive demos for **Folio Pitch Deck** and **Chronicle Release Hub**, instant `EN / 中文` language switching, and $0 static hosting compatibility (Cloudflare Pages, GitHub Pages, or Vercel).

## 10-Second Checkout Link Setup

Open `index.html`, find `const CHECKOUT_LINKS = { ... }` near the top of `<script>`, and paste your live product checkout URLs:

```js
const CHECKOUT_LINKS = {
  folio: {
    mianbaoduo: 'https://mianbaoduo.com/o/bread/...',
    creem: 'https://www.creem.io/payment/...',
    gumroad: 'https://yourhandle.gumroad.com/l/folio-pitch-deck'
  },
  chronicle: {
    mianbaoduo: 'https://mianbaoduo.com/o/bread/...',
    creem: 'https://www.creem.io/payment/...',
    gumroad: 'https://yourhandle.gumroad.com/l/chronicle-release-hub'
  },
  bundle: {
    mianbaoduo: 'https://mianbaoduo.com/o/bread/...',
    creem: 'https://www.creem.io/payment/...',
    gumroad: 'https://yourhandle.gumroad.com/l/founder-visual-ops-bundle'
  },
  freeRepo: {
    github: 'https://github.com/YOUR_HANDLE/skill-studio-free'
  }
};
```

Save `index.html` — every CTA button across both English and Chinese modes updates globally.

## $0 Deployment Options

Run `./deploy-ready.sh` (or pick one command below manually):

1. **Cloudflare Pages (Recommended — Fastest global + China access)**
   - Drag & drop this folder in Cloudflare Dashboard → Workers & Pages → Create → Pages → Direct Upload, OR:
   ```bash
   npx wrangler pages deploy . --project-name skill-studio
   ```
2. **Vercel**
   ```bash
   npx vercel --prod
   ```
3. **GitHub Pages**
   - Push `index.html` to a public repo and enable `Settings → Pages → Deploy from branch (main / root)`.

## Local Preview

Open `index.html` directly in Chrome/Safari, or serve locally:

```bash
python3 -m http.server 8787
# Open http://localhost:8787 (EN) or http://localhost:8787/?lang=zh (中文)
```
