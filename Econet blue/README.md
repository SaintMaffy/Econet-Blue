# Econet Blue Super App — Static Demo

A lightweight, mobile-first prototype for the E-Novate Expo 2026 concept. It uses only HTML, CSS and vanilla JavaScript. All balances, listings, weather, messages, maps, routes and integrations are sample data; no real payments, messaging, storage, bookings, browsing or media playback are connected.

## Open locally

Open `index.html` in a modern browser. The app does not require Node.js, npm, a build step, a server, or an internet connection. The local CSS and JavaScript are loaded through relative paths.

## Static hosting on Vercel

1. Put these files at the root of a GitHub repository and push them to GitHub.
2. In Vercel, choose **Add New → Project** and import that repository.
3. Choose **Other** as the framework preset, leave the build command blank, and set the output directory to `.` (the project root).
4. Deploy. No install command, environment variables, or server functions are required.

## Demo interactions

- Navigate through all sections using the sidebar or mobile menu.
- Search local sample businesses, products, and news.
- Chat with simulated assistant Alice; sample replies are generated in the browser.
- Explore EcoCash forms and transaction examples; all actions are simulated.
- Search the sample product catalogue, add items to the cart, and open a sample checkout.
- Use sample translation, local notes, document editing, calendar, map/ride, and media controls.

Notes and cart state remain in the current browser session or local browser storage. No entered information is sent to a service.
