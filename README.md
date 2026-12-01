# One-Page Static Resume Profile

A fast, zero-dependency, single-page resume website ready to host on **Vercel**.

## Files

- `index.html` — Semantic resume structure (Header, Experience, Projects, Skills, Education)
- `styles.css` — Responsive light/dark theme + print-ready A4 PDF stylesheet
- `script.js` — Theme toggle, copy-email button, and Save PDF (`window.print()`) trigger
- `vercel.json` — Clean URLs and security/caching headers for Vercel static hosting

## Customize Your Profile

Edit [index.html](index.html) to update:
- Your name, role, summary, and contact links (and the `data-email` attribute on `#copy-email-btn`)
- Experience timeline entries
- Selected projects
- Technical skills & education

## Preview Locally

Run any static server in this directory:

```bash
npx serve .
```

## Deploy to Vercel

### Option 1: Vercel CLI
```bash
npx vercel
```
Follow the prompts (Framework Preset: **Other**, Build Command: leave empty, Output Directory: `.`). For production:
```bash
npx vercel --prod
```

### Option 2: GitHub + Vercel Dashboard
1. Push this folder to a GitHub repository.
2. Go to [vercel.com/new](https://vercel.com/new) and import the repository.
3. Keep the Framework Preset as **Other** (no build command needed) and click **Deploy**.
