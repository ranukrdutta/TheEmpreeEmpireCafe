# The Empress Empire Café — Phase 1 (website foundation)
React + TypeScript + Vite + Tailwind. No backend yet.

## Run (needs Node 18+)
    npm install
    npm run dev
    npm run build

## Pages
Home, Restaurants (search + filters), Restaurant profile (menu, cart, booking request), Christmas and New Year (countdowns), Celebrations enquiry, Partner With Us, Cart.

## Change the seasonal theme
Edit `ACTIVE_SEASON` in `src/theme.ts` ("christmas" or "valentine"; add more entries for Diwali, Holi, Eid).

## Status (honest)
- DEMO: all restaurants, menus, prices and offers in `src/data.ts`. No reviews are shown.
- MOCKED: cart works in memory only; ordering, booking, enquiry and partner forms validate but send nothing.
- NOT BUILT (later phases): Supabase, login, dashboards, payments, SEO sitemap, photos.
- NOT TESTED: install, TypeScript check, build, browser and mobile rendering (authoring sandbox had no network).

## Publish on Netlify
1. Upload this folder's contents to a GitHub repository (not the ZIP, not node_modules).
2. Netlify > Add new site > Import an existing project > GitHub > pick the repository.
3. Settings come from netlify.toml: build `npm run build`, publish `dist`, Node 20.
4. Deploy. Refreshing any page works because of the redirect in netlify.toml and public/_redirects.
5. Phase 2 only: Site configuration > Environment variables > add VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY (never service-role keys).
6. Custom domain: Domain management > Add a domain.
