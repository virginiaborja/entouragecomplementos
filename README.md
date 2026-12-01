# Entourage Complementos

Jewelry catalog website for **Entourage Complementos**, a fine and fashion jewelry store in Belo Horizonte (MG, Brazil) creating pieces since 1992. The site was designed and developed by [Virginia Borja](https://virginiaborja.github.io/webdeveloper/) as a client project.

> 🌐 The site was originally hosted at **entouragecomplementos.com**. That domain is no longer active, so the site now lives here on GitHub Pages.
>
> 🇧🇷 The site content is written in Brazilian Portuguese, matching the store's local audience.

## 🌐 Live Site

**[virginiaborja.github.io/entouragecomplementos](https://virginiaborja.github.io/entouragecomplementos/)**

## ✨ What's on the Site

A clean, multi-page catalog in a soft blush-and-bronze palette:

- **Home (`index.html`)**: hero with the brand name, a "Mais Vendidos" (best sellers) grid linking to each product category, an "About Us" section with opening hours and address, and contact details (phone, e-mail, Instagram)
- **Brincos (`brincos.html`)**: earrings catalog
- **Colares (`colares.html`)**: necklaces catalog
- **Pulseiras (`pulseiras.html`)**: bracelets catalog
- **Anéis (`aneis.html`)**: rings catalog

Each catalog page shows product cards with a photo, a short description (materials and stones), and the price (or "Preço sob consulta"), followed by a call to get in touch to buy.

## 🛠️ Built With

- **HTML5**: semantic multi-page structure
- **CSS3**: a single shared stylesheet (`css/styles.css`) with CSS Grid product cards, a sticky header, hover effects, and a responsive layout with a mobile hamburger menu
- **Vanilla JavaScript**: toggles the mobile navigation menu
- **Google Fonts**: [Poppins](https://fonts.google.com/specimen/Poppins)
- **Font Awesome 6**: menu and contact icons
- **WebP images**: optimized product photos, lazy-loaded on the catalog pages

No frameworks, no build step. It's a fully static site.

## 🚀 Running Locally

No installation needed:

```bash
git clone https://github.com/virginiaborja/entouragecomplementos.git
cd entouragecomplementos
```

Then open `index.html` in your browser and navigate from there.

## 📁 Project Structure

```
entouragecomplementos/
├── index.html          # Home: best sellers, about, hours & address, contact
├── brincos.html        # Earrings catalog
├── colares.html        # Necklaces catalog
├── pulseiras.html      # Bracelets catalog
├── aneis.html          # Rings catalog
├── css/
│   └── styles.css      # Shared stylesheet for all pages
└── images/
    ├── logo.webp       # Entourage Complementos logo
    ├── brinco*.webp    # Earring photos
    ├── colar*.webp     # Necklace photos
    ├── pulseira*.webp  # Bracelet photos
    └── anel*.webp      # Ring photos
```

## 📬 Contact

- Instagram: [@entouragecomplementos](https://www.instagram.com/entouragecomplementos/)
- Developed by **Virginia Borja**: [Web Developer site](https://virginiaborja.github.io/webdeveloper/)

---

© 2025 Entourage Complementos. Todos os direitos reservados.
