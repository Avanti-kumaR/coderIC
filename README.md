# coderIC — Avanti Tech Hero Section

A React + TypeScript + Tailwind CSS project featuring the `HeroSection` component for the Avanti Tech landing page.

## Stack

- **Vite** — build tool & dev server
- **React 19** + **TypeScript**
- **Tailwind CSS v4** (via `@tailwindcss/vite`)
- **hls.js** — HLS video streaming for the background video

## Getting Started

```bash
pnpm install
pnpm dev
```

## Component: `src/components/HeroSection.tsx`

| Feature | Detail |
|---|---|
| Background video | HLS stream via hls.js (Mux CDN), fullscreen, autoplay, loop, muted |
| Headline | 3-line gradient text with inline circular video icons |
| VideoIcon | Circular `<video>` component, autoplay, loop, muted (CloudFront MP4) |
| Subheading | Responsive clamp font size |
| CTA Button | Dark bg, green glow shadow, hover/active scale transitions |

## Font

The headline uses `'YDYoonche L'` / `'YDYoonche M'`. Add the font via `@font-face` in `src/index.css` or a CDN `<link>` in `index.html`. Falls back to `sans-serif`.
