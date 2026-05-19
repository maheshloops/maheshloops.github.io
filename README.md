# Personal Portfolio Website

A sleek, SEO-optimised personal portfolio website built with semantic HTML5, CSS3 (custom properties, grid, flexbox), and vanilla JavaScript.

## ✨ Features

- **Hero section** — animated intro with stats, status badge, and CTA buttons
- **About section** — bio, highlights grid, and experience badge
- **Skills section** — 6 tech-category cards with hover effects
- **Projects section** — featured + grid layout with mockup previews
- **Experience timeline** — work history & education in parallel timelines
- **Contact form** — validated form with async send simulation (ready for backend hook-up)
- **Responsive** — mobile-first, works on all screen sizes
- **SEO-ready** — semantic HTML, meta tags, OG tags, descriptive headings
- **Smooth animations** — Intersection Observer reveals, CSS keyframes

---

## 📁 Project Structure

```
portfolio/
├── index.html          # All-in-one HTML/CSS/JS (single file, zero dependencies)
├── README.md           # This file
└── assets/             # (optional) Add your own images, resume PDF, etc.
```

> **Why single-file?** Zero build step, instant deploy anywhere — GitHub Pages, Netlify, Vercel, or any static host.

---

## 🚀 Quick Start

```bash
# Clone or download the repo
git clone https://github.com/YOUR_USERNAME/portfolio.git
cd portfolio

# Open locally (no build needed)
open index.html
# Or use a dev server:
npx serve .
```

---

## 🔧 Customisation Checklist

Open `index.html` and find-replace the following:

| Placeholder | Replace with |
|---|---|
| `Alex Rivera` | Your full name |
| `hello@alexrivera.dev` | Your email address |
| `Hyderabad, Telangana · India` | Your location |
| `JNTU Hyderabad` | Your university |
| Project names & descriptions | Your own projects |
| Work experience entries | Your own history |
| Social link `href="#"` | Your real profile URLs |

### Change accent colour
At the top of the `<style>` block, edit these two CSS variables:

```css
--accent: #c84b2f;      /* main accent (buttons, highlights) */
--accent-2: #e8714f;    /* lighter accent (dark backgrounds) */
```

---

## 📬 Contact Form — Connect a Real Backend

The form currently simulates sending. To wire it to a real backend, replace the `setTimeout` block inside the submit handler with a `fetch` call:

### Option A: EmailJS (no backend needed)
```html
<script src="https://cdn.jsdelivr.net/npm/@emailjs/browser@3/dist/email.min.js"></script>
```
```javascript
emailjs.init('YOUR_PUBLIC_KEY');
emailjs.sendForm('service_id', 'template_id', this)
  .then(() => { /* success */ })
  .catch(() => { /* error */ });
```

### Option B: Node.js + Nodemailer (Express backend)
```javascript
const res = await fetch('/api/contact', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ fname, email, message })
});
```

### Option C: Formspree (1 line)
Add `action="https://formspree.io/f/YOUR_ID"` to the `<form>` tag and remove the JS handler.

---

## 🌐 Deploy to GitHub Pages

```bash
# 1. Create a new GitHub repo named: YOUR_USERNAME.github.io
# 2. Push your files
git init
git add .
git commit -m "Initial portfolio"
git remote add origin https://github.com/YOUR_USERNAME/YOUR_USERNAME.github.io.git
git push -u origin main

# 3. In GitHub repo settings → Pages → Source: Deploy from branch (main)
# Your site will be live at: https://YOUR_USERNAME.github.io
```

### Alternative: Netlify (drag & drop)
1. Go to https://netlify.com → New site → Drag & drop your folder
2. Done — live in 30 seconds with a free `.netlify.app` URL

---

## 📈 SEO Checklist

- [x] `<title>` tag with name and role
- [x] `<meta name="description">` filled in
- [x] `<meta name="keywords">` filled in
- [x] Open Graph tags (`og:title`, `og:description`, `og:type`)
- [x] Semantic HTML (`<nav>`, `<section>`, `<footer>`, heading hierarchy)
- [x] Alt text on images (add when you replace placeholder images)
- [ ] Add `<link rel="canonical" href="https://your-url.com" />`
- [ ] Add `sitemap.xml` (optional for single-page sites)
- [ ] Register with Google Search Console after deploying

---

## 🛠 Optional Enhancements

| Feature | How |
|---|---|
| Blog section | Add a `/blog` page; use a headless CMS (Contentful, Sanity) |
| Dark mode toggle | CSS variables already set up — add a class toggle |
| Analytics | Add Google Analytics or Plausible script |
| Resume download | Replace the "Download Resume" button href with your PDF path |
| Real photo | Replace the `AR` monogram div with an `<img>` tag |

---

## 📄 License

MIT — use freely for your own portfolio.
