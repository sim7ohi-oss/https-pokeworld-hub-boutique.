# PokeWorld Hub ⚡

A premium Pokémon-themed e-commerce demo built with **pure HTML, CSS and JavaScript** — no frameworks, no build step. Perfect for a college project and ready to deploy on **GitHub Pages**.

## ✨ Features

- 🎨 Premium modern UI with custom design tokens (Pokémon yellow / red / blue)
- 🏠 Hero, categories, trending & best-sellers, promo banner
- 🛍️ Shop with **search, category filters, price range, sorting**
- 📦 Product detail pages with quantity selector & related products
- 🛒 Persistent **cart** with quantity controls and order summary
- ❤️ Persistent **wishlist** (localStorage)
- 📝 Blog page with story cards
- 📱 Fully responsive with sticky glass navbar & mobile menu
- 🔔 Custom toast notifications
- 🦶 Footer with newsletter signup and social links

## 📁 Folder Structure

```
pokeworld-static/
├── index.html          # Home page
├── shop.html           # Product listing with filters
├── product.html        # Product detail
├── cart.html           # Shopping cart
├── wishlist.html       # Saved items
├── blog.html           # Blog/news
├── css/style.css       # All styles
├── js/
│   ├── data.js         # Product catalog + blogs
│   └── app.js          # Cart/wishlist logic + shared layout
└── assets/             # Images
```

## 🚀 Run Locally

Just open `index.html` in your browser. Or for best results (so paths work), run a tiny server:

```bash
# Python
python3 -m http.server 8000
# Then open http://localhost:8000
```

## 🌐 Deploy to GitHub Pages

1. Create a new GitHub repository (e.g. `pokeworld-hub`).
2. Upload the contents of this `pokeworld-static/` folder to the repo root.
3. In the repo, go to **Settings → Pages**.
4. Under **Source**, choose **Deploy from a branch**, select `main` branch and `/ (root)` folder. Click **Save**.
5. Wait ~1 minute. Your site will be live at:
   `https://<your-username>.github.io/<repo-name>/`

That's it! 🎉

## 📝 Tech

HTML5 · CSS3 (custom properties, grid, flexbox, animations) · Vanilla JavaScript (ES6) · localStorage · Google Fonts (Bangers + Poppins)

## ⚠️ Disclaimer

College/educational project. Pokémon names, characters and imagery are property of Nintendo / Game Freak / The Pokémon Company.
