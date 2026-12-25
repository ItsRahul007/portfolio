# Rahul Ghosh — portfolio

A single static page: [`index.html`](index.html). Each project floats around the page as pieces of its
own interface; click any piece to open the app and use it (billing, receiving, Spendsheet, the
video player, Chat Karo). The company apps are private, so they are shown as illustrations with
sample data.

No framework. Hand-written HTML, CSS and JavaScript, Geist from Google Fonts, and Lenis (from a
CDN) for smooth scrolling. Vite only serves and builds it.

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # → dist/
npm run preview  # serve the build
```

Files in [`public/`](public) (resume, favicon) are copied to the site root on build.
