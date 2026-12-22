# Dom BezZabot

Landing page for a home services marketplace: finding vetted handymen by service, an order cost calculator, customer reviews, and a partner program for tradespeople.

## Live Demo

🔗 **[https://dunkal.github.io/dbz/](https://dunkal.github.io/dbz/)**

Additional page — order cost calculator: [calculator.html](https://dunkal.github.io/dbz/calculator.html)

## Screenshots

![Main page screenshot](https://raw.githubusercontent.com/DunkaL/dbz/master/screenshot.jpg)

## Architecture

The project is a static website with no backend: prebuilt HTML pages and compiled assets in the repository root.

```text
dbz/
├── index.html          # Main page (landing)
├── calculator.html     # Order cost calculator
├── css/                # Styles (style.css and minified style.min.css)
├── js/                 # Scripts (script.js and minified script.min.js)
├── fonts/              # Gotham Pro fonts and the icomoon icon font
├── img/                # Images, icons, and SVG sprite
├── screenshot.jpg      # Main page screenshot
├── .htaccess           # Web server configuration (caching, redirects)
└── source code/        # Build sources (Gulp project)
```

Main landing page sections:

- **Header** — region selector, phone number, navigation, handyman search form.
- **Service categories** — grid of service types (electrician, plumber, cleaning, moving, etc.).
- **How we work** — service benefits with a "For clients / For tradespeople" switcher.
- **Customer reviews** — reviews slider powered by Swiper.
- **Partner program** — section for tradespeople with mobile app links.
- **Footer** — service directions, sitemap, contacts, and legal documents.
- **Calculator** — a separate `calculator.html` page for estimating job costs.

## Technologies

- **HTML5** — semantic markup, SEO and Open Graph meta tags.
- **CSS3** — responsive layout, flex/grid layout, CSS variables, `@font-face` fonts.
- **JavaScript (ES5/ES6)** — interactivity without frameworks.
- **[Swiper 6](https://swiperjs.com/)** — sliders (reviews, etc.).
- **[smooth-scroll](https://github.com/cferdinandi/smooth-scroll)** — smooth anchor scrolling.
- **SVG sprite and icon font** — vector icons.
- **WebP** — optimized images with PNG fallbacks.
- **Gulp + Babel + Sass + Autoprefixer + CleanCSS + Uglify** — asset building, minification, and optimization (in the `source code/` folder).
