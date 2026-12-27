# Arav Gupta — A Little Bit of Everything (Anime Edition)

A colorful, storytelling-first portfolio refresh based on the existing public site, personal project notes, and the November 2026 engineering archive. Designed to feel like a creative person's home on the internet, not an engineer's dashboard.

## What this version adds (anime edition, December 2026)

- An original anime / manga look: thick ink outlines, pop shadows, halftone dots, speed lines, speech bubbles, katakana and kanji accents, and falling sakura petals (turned off for visitors who prefer reduced motion).
- **Bit**, an original star-spirit mascot drawn as inline SVG (also the favicon). No characters or art from existing anime are used.
- Every chapter is an "episode": the seven-part journey now includes IF/GO (SEED Hackathon 2026), the Dishari comeback (GIFT 2026 Top 12) and Origin.
- 16 project cards with working filters, including IF/GO, Origin and the AI code review benchmark, plus a "next episode loading" card.
- A special IF/GO section and a new battle-scar note on agent safety.
- The résumé is `assets/Arav_Gupta_Resume.pdf` (December 2026).

## Colors

| Name | Hex |
|---|---|
| Sakura pink | `#FF6FB5` |
| Sky | `#38BDF8` |
| Lemon | `#FFD93D` |
| Lavender | `#A78BFA` |
| Mint | `#34D399` |
| Coral | `#FF8A5B` |
| Ink | `#1E1A3A` |
| Paper | `#FFF8FC` |

Fonts: Mochiy Pop One (headings) and M PLUS Rounded 1c (body), from Google Fonts.

## Run it

Open `index.html` in any modern browser, or run a local server:

```bash
python3 -m http.server 8080
```

Visit `http://localhost:8080`.

## Deploy to Vercel

This is a **static HTML/CSS/JS project**, so no Node/npm/Docker build is required.

1. Unzip the project and open this folder in your terminal.
2. Push the folder to a new GitHub repository, or replace the files in your existing portfolio repository after backing up its current version.
3. In Vercel, import that repository using **Framework Preset: Other** and **Output Directory: `.`**. No install/build command required.
4. Deploy and verify all anchor navigation and outbound links.

If your existing Vercel project is connected to a different repository, don't overwrite it without checking the repository/project linkage first.

## Photography note

Four photos are referenced from the **existing public portfolio** at `https://traveller-smoky.vercel.app/assets/...` because their original files were not available in this package. They will load when online and the original site is accessible. For a self-contained deployment, copy your originals to `assets/` and update the four image `src` attributes in `index.html` to relative paths. The rest of the site, including all text, works offline.

Google Fonts are optional; local system fallbacks are present.

## Story verification / accuracy

Project descriptions are based on prior documentation and the supplied engineering archive. Status labels intentionally distinguish reported builds, prototypes, ongoing work, demo behavior and research goals. No fabricated usage figures, customer counts, model improvements or official loan approvals are claimed. Some original external URLs were publicly visible on the prior portfolio; check them before final publication.

## Customization

- **Narrative and project descriptions:** edit `index.html`.
- **Colors, type, responsive layout:** edit `styles.css` (CSS variables at the start).
- **Navigation, filters, photo viewer:** edit `app.js`.
- **Social links:** search `linkedin.com`, `github.com`, and `mailto:` in `index.html`.
- **Photos:** replace remote image links with local assets.
- **Add projects:** copy a `.project-card` and adjust `data-category`; if the count changes, update the `All the things` pill in `index.html`.

## Original site

Live site observed at: https://traveller-smoky.vercel.app/ 

**This package is an editable replacement/refresh. It does not automatically update the existing live Vercel deployment.**
