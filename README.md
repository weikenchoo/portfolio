# Choo Wei Ken — Portfolio

A modern, responsive single-page portfolio website showcasing backend development and blockchain expertise.

## 🚀 Live Site

**[https://weikenchoo.github.io/portfolio](https://weikenchoo.github.io/portfolio)**

## Tech Stack

- **HTML5** — Semantic markup
- **Tailwind CSS** (CDN) — Utility-first styling
- **Vanilla JavaScript** — Animations & interactivity
- **Google Fonts** — Inter + JetBrains Mono

## Features

- ✅ Fully responsive (mobile-first)
- ✅ Smooth scroll navigation
- ✅ Intersection Observer reveal animations
- ✅ Glassmorphism card design
- ✅ Dark theme with blue accent palette
- ✅ Timeline-based experience section
- ✅ Animated stat cards
- ✅ Mobile hamburger menu
- ✅ Zero build step — just static HTML

## Local Development

Simply open `index.html` in your browser:

```bash
# Option 1: Direct open
open index.html

# Option 2: Local server (recommended)
npx serve .

# Option 3: Python
python3 -m http.server 8000
```

## Deployment (GitHub Pages)

1. Create a repository named `portfolio` on GitHub
2. Push the code:
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio site"
   git remote add origin https://github.com/weikenchoo/portfolio.git
   git push -u origin main
   ```
3. Go to **Settings → Pages → Source → Deploy from branch → main / root**
4. Your site will be live at `https://weikenchoo.github.io/portfolio`

## Project Structure

```
portfolio/
├── index.html    # Complete single-page portfolio
└── README.md     # This file
```

## Customization

- **Colors:** Edit the `tailwind.config` in `<script>` tag — modify `brand` and `surface` palettes
- **Content:** All text is inline HTML — edit directly
- **Animations:** CSS keyframes and Intersection Observer thresholds in `<style>` and `<script>` tags

## License

MIT
