# Research Webapp

This project is a small React app scaffold for a research web application about investment perception and mutual fund selection behavior.

Setup

```powershell
cd "research-webapp"
npm install
npm run dev
```

Tailwind setup

Run these commands to install Tailwind and build CSS (once in project root):

```powershell
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

After installing, start the dev server with `npm run dev`. Vite will use PostCSS and Tailwind automatically.

Recommended UI notes

- The project uses the `Inter` font (added via Google Fonts in `index.html`) and a refined Tailwind theme declared in `tailwind.config.cjs`.
- Forms are styled using `@tailwindcss/forms`. Install dev dependencies and run `npm install` before starting.
- Run the dev server with:

```powershell
npm install
npm run dev
```

If you add more Tailwind plugins, re-run `npm install` and restart the dev server.

Pages

- Introduction
- Objectives
- Literature Review
- Methodology
- Data Collection Form
- Results Dashboard
- Conclusion

This is a minimal scaffold (Vite + React). Add charts, backend, and data persistence as needed.
