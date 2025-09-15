# Kariandusi Hotsprings WRUA – Donation Site

A fast, single-page React site (Vite + Tailwind) ready for Vercel deployment and GoDaddy domain connection.

## Quick Start
```bash
npm install
npm run dev
npm run build
```
Build output goes to `dist/`.

## Deploy to Vercel
- Import the repo in Vercel or upload as a project.
- Build command: `npm run build`
- Output directory: `dist`
- Add domain: `kariandusihotsprings.org`
- Add DNS in GoDaddy per Vercel's instructions (A `@` → 76.76.21.21, CNAME `www` → cname.vercel-dns.com).

## Customization
- Update M-Pesa details in `src/App.jsx` (Donate section).
- Update contact info and registration numbers in About/Visit/Footer.
