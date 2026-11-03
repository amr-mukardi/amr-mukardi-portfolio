# Amr AL-Mukardi — Personal Portfolio

![Amr AL-Mukardi](src/assets/profile-preview.jpg)

A bilingual (Arabic / English) personal portfolio built with [Astro](https://astro.build) and Tailwind CSS.
Arabic is the default language and is served at `/` (RTL); English is served at `/en/`.

**Live site:** https://amr-mukardi-portfolio.vercel.app/

## Getting started

```bash
npm install
npm run dev      # start the dev server
npm run build    # build the static site into dist/
npm run preview  # preview the production build
```

## Where to edit

| What | File |
|---|---|
| Name, email, WhatsApp, social links | `src/utils/me.ts` |
| UI text (Arabic / English) | `src/i18n/ar.json`, `src/i18n/en.json` |
| Skills, projects, experience, education, certificates | `src/data/content.ts` |
| Site URL (`site`) | `astro.config.mjs`, `public/robots.txt`, `src/utils/me.ts` |

## Assets

- `public/downloads/certificates/` — certificate PDFs
- `src/assets/projects/` — project cover images (the file name must match the `cover` field in `content.ts`)
- `src/assets/resume.pdf` — résumé used by the "Download CV" button
- `src/assets/am_logo_black.svg`, `src/assets/am_logo_white.svg` — logo for light / dark mode
- `src/assets/profile.png` — hero portrait
- `public/og/og-ar.png`, `public/og/og-en.png` — social sharing images (1200×630)
- `public/favicon.ico`, `public/favicon-48.png`, `public/apple-touch-icon.png` — icons

## Features

- Arabic (default) and English with RTL / LTR support
- Typewriter effect for job titles, localized per language
- Project filtering by category
- Light / dark theme
- Downloadable certificates and résumé
- Open Graph and Twitter Card images per language

## Deployment

Deployed on [Vercel](https://vercel.com). Cache and security headers are configured in `vercel.json`.

## License

Built on [astro-multilingual-portfolio-template](https://github.com/nicremo/astro-multilingual-portfolio-template) by Fabian Bitzer, released under the MIT License. See `LICENSE.md`.
