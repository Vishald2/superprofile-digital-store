# Vistar Digital Store

Static storefront made with HTML, CSS and vanilla JavaScript. No build step or backend is needed; it can be hosted directly on GitHub Pages.

## Structure
- `index.html` — homepage and product catalogue
- `product.html` — reusable product details template
- `assets/css/styles.css` — responsive styling
- `assets/js/products.js` — product data and SuperProfile checkout links
- `assets/js/app.js` — search, category filters and product cards
- `assets/js/product-detail.js` — product details rendering
- `assets/images/` — book cover image
- `data/` — reserved for future JSON data

## Open in VS Code
Extract the ZIP, open the folder in VS Code and use the Live Server extension to preview `index.html`.

## Add products
Edit `assets/js/products.js`. Add an object with a unique `id`, `title`, `category`, `price`, `format`, `badge`, `image`, `shortDescription`, `description`, `features`, `audience` and `buyUrl`. The detail page is generated automatically from the ID in the URL.

Before publishing, replace the sample SuperProfile URLs, sample prices/descriptions and placeholder covers with your real product information and images. Remove sample listings you do not plan to sell.

## Publish on GitHub Pages
1. Create a GitHub repository.
2. Upload the contents of this folder to the repository root (keep `index.html` at root).
3. Open repository **Settings → Pages**.
4. Select **Deploy from a branch**, choose your main branch and `/ (root)`, then Save.
5. Open the published URL shown in the Pages settings.

GitHub Pages serves static HTML, CSS, JavaScript, images and JSON. It does not run server-side code. SuperProfile handles checkout and payment.
