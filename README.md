# IMI Global Marketplace — React starter

A responsive black-and-gold multi-category marketplace starter built with React and Vite.

## Requirements
- Node.js 18+ (Node.js 20+ recommended)
- npm

## Run locally
1. Extract the ZIP.
2. Open the `global-marketplace` folder in VS Code, Cursor, or another editor.
3. Open a terminal in that folder.
4. Run:
   ```bash
   npm install
   npm run dev
   ```
5. Open the local URL printed by Vite (normally `http://localhost:5173`).

## Production build
```bash
npm run build
npm run preview
```
The production website is generated in `dist/`.

## Included starter features
- Responsive marketplace home page and category browsing.
- Product search, category filtering and sample catalogue.
- Demo sign-in / registration screen with customer, seller and admin role selection.
- Customer dashboard and profile.
- Seller business profile creation.
- Shopping cart and demo order placement.
- Order list and delivery centre.
- Browser GPS permission request using the Geolocation API.
- Admin overview when signed in with the demo admin role.
- Browser localStorage persistence for demo data.

## Important: before a real public launch
This is a frontend starter, not a production commerce platform. Authentication is a local demonstration; the password is not securely stored or checked. Role selection is not authorization. LocalStorage data is device/browser-only and can be edited by users. Orders do not charge money and are not sent to a seller or courier.

Add a backend (for example Node.js/Express or a managed backend), database, server-side authorization, secure password hashing, email/phone verification, payment gateway, image storage, seller verification, fraud controls, order APIs, courier assignment and notifications. Use HTTPS for public deployment. GPS requires explicit user permission; obtain and use location only when necessary, explain why, and provide manual address entry. Add a map provider/API key if you need map display and routing.

## Suggested production architecture
- Frontend: React + Vite.
- Backend: Node.js + Express (or equivalent).
- Database: PostgreSQL.
- Authentication: secure server sessions or vetted auth provider.
- Payments: a supported payment provider for your country.
- Maps: a map/geocoding provider with a restricted API key.
- Media: object storage with upload validation.
- Deployment: static frontend hosting plus a secured backend and managed database.

## Main files
- `src/App.jsx` — screens and starter interactions.
- `src/data.js` — sample categories and products.
- `src/styles.css` — responsive black-and-gold design.
- `src/main.jsx` — React entry point.
