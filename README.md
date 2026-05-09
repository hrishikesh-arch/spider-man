# 🕷 LEGO Spider-Man Universe

Single-file 3D fan site. No build step. Open in browser.

**[🚀 View Live Demo on Netlify](https://extraordinary-babka-3dc24f.netlify.app)**

## Stack

- **Three.js r128** — 3D LEGO figure + lighting
- **Vanilla JS/CSS** — nav, pages, cursor, animations
- **Google Fonts** — Bangers + Nunito
- Zero dependencies to install

## Run

```bash
open spiderman-lego-site.html
# or
npx serve . && open http://localhost:3000/spiderman-lego-site.html
```

## Pages

| # | Route | Content |
|---|-------|---------|
| 1 | Home | 3D LEGO Spider-Man, mouse-reactive, orbiting spiders |
| 2 | Origin | Comic timeline 1962–1973 + 4 panel cards |
| 3 | Powers | 6 ability cards with animated stat bars |
| 4 | Villains | Sinister Six + hand-drawn SVG LEGO minifigs |
| 5 | Multiverse | Peter · Miles · Gwen · Miguel O'Hara |

## 3D Figure Details

- Brick geometry: head, torso, hips, arms, legs, feet, studs
- White eye lenses, spider chest symbol
- Web line from right hand (opacity pulse)
- Red + blue point lights (intensity pulse)
- Head tracks mouse XY
- Arms + legs swing on sine cycle
- 5 mini spiders orbit at varying radii + speeds
- Golden studs float upward on home page

## Aesthetic

Dark base (`#0A0A0F`) · Red (`#CC1F1F`) + Blue (`#1A3A8F`) + Yellow (`#FFD700`) accent · Bangers display font · Custom dot cursor · Halftone/stud pattern overlays

## Notes

- Best at 1280px+ width (two-column layouts)
- No mobile breakpoints (desktop-first)
- All Marvel IP belongs to Marvel Entertainment
