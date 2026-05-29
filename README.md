# Aditya Chauhan — Portfolio

A modern, editorial-style portfolio built with **Next.js 14** and deployable on **Vercel**.

## 🚀 Deploy on Vercel (Recommended)

### Option 1: One-click via GitHub

1. Push this folder to a GitHub repository
2. Go to [vercel.com](https://vercel.com) → **New Project**
3. Import your GitHub repo
4. Click **Deploy** — Vercel auto-detects Next.js, no config needed ✅

### Option 2: Vercel CLI

```bash
npm install -g vercel
cd portfolio
vercel
```

Follow the prompts — your site will be live in ~60 seconds.

---

## 🛠 Local Development

```bash
# Install dependencies
npm install

# Start dev server (http://localhost:3000)
npm run dev

# Build for production
npm run build
npm start
```

## 📁 Project Structure

```
portfolio/
├── components/
│   ├── Navbar.js / .module.css
│   ├── Hero.js / .module.css
│   ├── About.js / .module.css
│   ├── Skills.js / .module.css
│   ├── Experience.js / .module.css
│   ├── Certifications.js / .module.css
│   ├── Contact.js / .module.css
│   └── Footer.js / .module.css
├── pages/
│   ├── _app.js
│   ├── _document.js
│   └── index.js
├── styles/
│   └── globals.css
├── public/          ← add favicon.ico here
├── package.json
└── next.config.js
```

## ✏️ Customization

- **Colors**: Edit CSS variables in `styles/globals.css`
- **Content**: Update data directly in each component file
- **Skills bar values**: Edit `level` numbers in `Skills.js`
- **Add favicon**: Drop `favicon.ico` in the `/public` folder

## 📦 Tech Stack

- [Next.js 14](https://nextjs.org/)
- CSS Modules
- Google Fonts (Playfair Display + DM Sans + DM Mono)
- Deployed on [Vercel](https://vercel.com)
