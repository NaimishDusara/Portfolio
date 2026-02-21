# Naimish Dusara — AI Portfolio

## 🚀 How to Deploy

### Option 1: GitHub Pages (Free, Recommended)
1. Create a new GitHub repo (e.g. `naimish-portfolio`)
2. Upload `index.html` to the repo
3. Go to **Settings → Pages**
4. Set Source to **main branch / root**
5. Your site is live at `https://yourusername.github.io/naimish-portfolio`

### Option 2: Netlify Drop (Fastest — 30 seconds)
1. Go to https://app.netlify.com/drop
2. Drag and drop the entire `naimish-portfolio` folder
3. Site is instantly live with a netlify URL
4. Optionally connect a custom domain

### Option 3: Vercel
1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` inside this folder
3. Follow prompts — live in seconds

### Option 4: Any Static Host
Just upload `index.html` to:
- AWS S3 + CloudFront (static website hosting)
- Firebase Hosting
- Surge.sh (`npm i -g surge && surge`)
- Render (static site)

## 📁 Structure
```
naimish-portfolio/
└── index.html   ← Everything is self-contained (no dependencies needed)
```

## ✅ Features
- Pure HTML/CSS/JS — zero build step, zero npm install
- All assets (fonts via Google Fonts CDN, photo embedded as base64)
- Fully responsive — mobile, tablet, desktop
- RAG chatbot demo with quick-topic buttons
- Outer space theme with animated stars & shooting stars
- Cinematic black & white monochrome design

## 🌐 Custom Domain
After deploying to Netlify/Vercel/GitHub Pages,
you can connect a custom domain like `naimishdusara.dev`
from the platform's domain settings.
