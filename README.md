# 🍔 Foodie — Food Delivery Landing Page

A responsive, single-page food delivery website built with **HTML, CSS, and vanilla JavaScript**. It features a dynamic menu loaded from a JSON file, a working shopping cart, and a testimonial carousel powered by Swiper.js.

## 🔗 Live Demo

[View Live Site](https://food-delivery-page-1le6.vercel.app)

## ✨ Features

- **Responsive design** — adapts across desktop, tablet, and mobile screens
- **Dynamic menu rendering** — food items are loaded from `products.json` and rendered on the page via JavaScript
- **Shopping cart**
  - Add items to cart
  - Increase / decrease item quantity
  - Auto-updating cart total and item count
  - Slide-in cart panel with smooth open/close animation
- **Testimonial carousel** — customer reviews displayed using [Swiper.js](https://swiperjs.com/)
- **Mobile navigation** — hamburger menu with toggle animation
- **Newsletter subscription section**
- **Clean, modern UI** with a warm yellow color theme

## 🛠️ Built With

- HTML5
- CSS3 (Flexbox, CSS variables, media queries)
- JavaScript (ES6, Fetch API, DOM manipulation)
- [Swiper.js](https://swiperjs.com/) — carousel/slider library
- [Font Awesome](https://fontawesome.com/) — icons
- [Google Fonts](https://fonts.google.com/) — Roboto Condensed, Poppins, Miniver

## 📁 Project Structure

```
foodie/
├── index.html          # Main HTML file
├── style.css            # All styling and responsive media queries
├── script.js             # Cart logic, menu rendering, carousel, mobile nav
├── products.json          # Menu item data (name, price, image)
└── image/                # Product and UI images
```

## 🚀 Getting Started

### Prerequisites

Since the menu is loaded via `fetch('products.json')`, opening `index.html` directly in the browser (`file://`) will not work due to CORS restrictions. Serve the project through a local server instead.

### Run Locally

1. Clone the repository
   ```bash
   git clone https://github.com/chinmay725/Food-Delivery-Page-.git
   cd Food-Delivery-Page-
   ```

2. Start a local server. Any of the following work:

   **Using VS Code Live Server extension**
   - Right-click `index.html` → "Open with Live Server"

   **Using Python**
   ```bash
   python -m http.server 5500
   ```

   **Using Node.js (npx serve)**
   ```bash
   npx serve .
   ```

3. Open `http://localhost:5500` (or the port shown) in your browser.

## 🖼️ Screenshots

| Desktop | Mobile |
|---------|--------|
| ![Desktop view](./screenshots/desktop-view.png) | ![Mobile view](./screenshots/mobile-view.jpeg) |

## 🗺️ Roadmap / Possible Improvements

- [ ] Persist cart data with `localStorage`
- [ ] Add search / filter for menu items
- [ ] Connect newsletter form to a real email service
- [ ] Add checkout flow / payment integration
- [ ] Improve accessibility (ARIA labels, keyboard navigation)

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Chinmay**
- GitHub: [@chinmay725](https://github.com/chinmay725)

---

⭐ If you found this project useful, consider giving it a star on GitHub!
