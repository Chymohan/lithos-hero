# Lithos — Hero Section

A full-screen, dark-themed hero for the Lithos geology brand, built with React 18 + TypeScript + Vite + Tailwind CSS + lucide-react.

## Setup

```bash
npm install
npm run dev
```

Then open the printed local URL (typically http://localhost:5173).

## Build

```bash
npm run build
npm run preview
```

## Structure

- `src/App.tsx` — root wrapper, mounts Navigation + Hero
- `src/components/Hero.tsx` — section layout, cursor tracking (raw + eased/lerped position), heading, paragraphs, CTA
- `src/components/RevealLayer.tsx` — the spotlight mechanic: hidden canvas draws a radial-gradient mask trailing the cursor, converted to a data URL and applied via CSS `mask-image` to reveal the second background image
- `src/components/Navigation.tsx` — fixed nav with logo, center pill (desktop), Sign Up button, and mobile hamburger menu
- `src/index.css` — font imports, Tailwind directives, hero load-in keyframes (`heroReveal`, `heroFadeUp`, `heroZoom`) with `prefers-reduced-motion` fallback

## Notes

- Tailwind is pinned to v3 (not v4) since the brief specifies the classic `@tailwind base/components/utilities` directive syntax.
- The spotlight radius (`SPOTLIGHT_R = 260`) lives in `RevealLayer.tsx`, which is the component that actually draws the canvas gradient and arc.
