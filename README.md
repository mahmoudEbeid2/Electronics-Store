## Electronics Store (Frontend)

A responsive single-page storefront built with HTML, CSS, Bootstrap, and vanilla JavaScript. It showcases product categories, a product slider, client-side authentication (local/session storage), dark mode, search, product details, and a cart flow powered by `fakestoreapi.in`.

### Live Preview
- Open `index.html` directly in a browser (no build step required).
- For best results, use a local server so relative paths work across pages.

### Tech Stack
- HTML5, CSS3, Bootstrap 5
- Vanilla JavaScript (ES6+)
- Icons: Font Awesome, Boxicons
- Fonts: Google Fonts (Manrope)
- Data: `https://fakestoreapi.in/`
- Storage: `localStorage` (cart, theme, cached products), `sessionStorage` (auth session)

### Features
- Category-based product slider (TV, Audio, Laptop, Mobile, Gaming, Appliances)
- Responsive layout with Bootstrap and custom CSS
- Dark mode with persisted preference
- Product search (client-side) on Products page
- Product details page with Add to Cart / Buy Now
- Cart page with quantity increment/decrement, remove, total calculation, and checkout gate (requires login)
- Simple auth: Register/Login stored in `localStorage`; active session in `sessionStorage`

### Project Structure
```
assets/              # icons, images (logos, category svgs)
css/                 # page styles (index, products, cart, auth, etc.)
imge/                # hero/slider images and person avatar
js/                  # page scripts (home, products, cart, auth, details)
pages/               # routed pages (products, cart, details, about, contact, auth)
index.html           # home page with category slider and entry points
```

Key files:
- `index.html` + `js/index.js`: Home with category slider, dark mode, nav, login/logout state
- `pages/products.html` + `js/products.js`: Search, category slider, theme/auth handling
- `pages/productdetails.html` + `js/productdetails.js`: Fetches single product data, add to cart
- `pages/cart.html` + `js/cart.js`: Renders cart items from storage, quantity controls, checkout
- `pages/logandreg.html` + `js/logandreg.js`: Register/Login with validation and session handling

### Getting Started
1) Clone or copy this folder.
2) Serve locally to avoid CORS/path issues. Examples:
   - VS Code Live Server
   - Python: `python -m http.server 5500` then open `http://localhost:5500/`
   - Node: `npx serve .`
3) Navigate to `index.html` and use the navbar to explore pages.

### Usage Notes
- API: The app calls `fakestoreapi.in` for categories, listings, and product details.
- Storage:
  - `localStorage.cartItems`: Array of `{ id, count }` plus merged details on cart page
  - `localStorage.allProducts`: Cached products used for search (Products page)
  - `localStorage.user`: Registered users (name, email, password)
  - `localStorage.theme`: `light` | `dark`
  - `sessionStorage.loggedAcc`: Current session `{ name, email }`
- Authentication: Purely client-side; do not use in production.

### Known Quirks
- Some navigation uses absolute/relative paths; a local server is recommended so assets resolve on all pages.
- Cart page performs synchronous requests when merging cart data; consider refactoring to async `fetch` for UX.
- File names have minor inconsistencies (e.g., `productDetails.css` vs references) depending on OS case sensitivity.

### Future Improvements
- Replace XHR calls with `fetch` and proper error handling
- Centralize API client and types
- Debounced search and empty-state UI for Products page
- Persist cart detail cache to reduce network calls
- Real authentication and server-side cart/checkout

### License
This project is for learning/demo purposes. No specific license declared.


