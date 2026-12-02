# Design System: Sumems GitHub Profile & LinkedIn Visual Identity

## 1. Visual Theme & Atmosphere

A restrained, **Minimal Technical Pixel-Bento** aesthetic (*Density 6, Variance 6, Motion 5*). Built around a single framed `<table width="100%">` bento structure for GitHub Flavored Markdown, paired with a calm **Night Garden & AI Workshop** pixel-art world. The atmosphere is quiet, nocturnal, and technical — a moonlit cottage workshop with glowing server racks and a sleeping orange cat beside a garden lantern, without noise, emojis, or self-promotional clutter.

---

## 2. Color Palette & Roles

Every surface, pixel art layer, and badge draws strictly from the calibrated **Sumems Night Garden & Brutalist Ink** palette:

- **Brutalist Ink** (`#17150F`) — Uniform `flat-square` badge background, crisp pixel outlines, light-mode brand mark
- **Night Sky Deep** (`#0C0E1C`) — Upper sky zenith band
- **Night Sky Mid-Dark** (`#11142A`) — Secondary dithered sky band
- **Night Sky Horizon** (`#171B38`) — Lower-mid dithered sky band
- **Night Sky Glow** (`#1F2447`) — Horizon sky band behind hills
- **Distant Hill** (`#16213A`) — Far nocturnal hill silhouette
- **Near Hill** (`#142B33`) — Midground nocturnal hill silhouette
- **Paper Light / Moon Core** (`#F1EBDA`) — Moon body, bright stars, dark-mode brand mark
- **Paper Old / Cream** (`#DDD3B8`) — Cottage plaster infill, warm highlights
- **Coin Gold** (`#E8B931`) — Warm workshop window glow, lantern cores, GPU rack warm LEDs, dark-mode brand accent
- **Window Shine** (`#F8E08A`) — Specular lantern & window highlights
- **Life Red** (`#B3271A`) — Single dominant accent (light-mode brand accent, subtle workshop status LED)
- **Terracotta Roof** (`#6A231D`, `#7E2A22`, `#8A3A2A`, `#A34B38`, `#5A2218`) — Cottage roof tiles & mortar
- **Timber & Stone** (`#2E2418`, `#4A2F20`, `#5B3A29`, `#8E8068`, `#7C6F59`, `#2B2F45`, `#3B4060`) — Half-timber framing, door, stone walls, chimney
- **Fence & Lantern Aura** (`#6E5A3D`, `#A88F63`, `#8A7350`, `#5C4E26`, `#3A3628`) — Wooden garden fence and dithered lantern light pools
- **Night Garden Grass** (`#1E4232`, `#24503F`, `#2A5C45`, `#2F6455`, `#3E8068`) — Layered grass blades, bushes, and active status LEDs
- **Wildflowers & Server LEDs** (`#E0483A`, `#E58BB0`, `#6C8CFF`) — Small floral dots and cool server rack indicator lights
- **Server Rack Chassis** (`#2B2D3E`, `#4A4F63`) — Studio GPU/server rack silhouette inside the workshop window

**Hard Color Bans:**
- Never use pure black (`#000000`).
- Never use AI purple/blue neon gradients or outer glow blurs.
- Maximum 1 dominant accent (`#B3271A`); never use rainbow badge walls.

---

## 3. Typography & Badge Rules

- **Pixel Art Assets (`github-hero-banner.gif`, `linkedin-banner-1584x396.png`)**: **Zero baked-in typography.** Pure scenic pixel art only, ensuring crisp readability at every viewport and zero crop collisions.
- **README Header & Scope**: Clean GitHub system sans-serif hierarchy (`<b>` section labels in lowercase, concise `1-line` technical scope, `<i>` + `<sub>` colophon).
- **Badges**: Uniform `style=flat-square` with `#17150F` background (`color=17150F`) and authentic brand-colored Simple Icons logos (`logoColor=...`). Tools without an official Simple Icons glyph omit `logo=` cleanly rather than rendering broken boxes.

---

## 4. Component Stylings

- **Framed Bento Table (`<table width="100%">`)**: Clean row-separated technical profile (Header → Pure Scenic Hero GIF → Technical Scope → `languages` → `ai & model serving` → `backend & databases` → `infra, frontend & tooling` → Colophon + Cat Companion).
- **Light/Dark Adaptive Icons**: `<picture>` with `prefers-color-scheme: dark` switching between `sumems-mark-dark.svg` / `sumems-mark-light.svg` and monochrome Simple Icons social links.
- **Pixel Companion (`cat-companion.gif`)**: Transparent indexed `"P"` GIF (`transparency=0`, `disposal=2`) aligned cleanly on the right of the colophon cell.

---

## 5. Layout Principles

- **GitHub README**: Full-width responsive single-table bento (`width="100%"` hero GIF), zero multi-column card grids, zero horizontal overflow.
- **LinkedIn Cover (`1584×396`, 4:1)**: **Safe-Zone Engineered** — the bottom-left zone (`x: 0..460px, y: 168..396px`) is kept calm (nocturnal hills, meadow grass, subtle stars) so LinkedIn's circular profile avatar on both desktop and mobile never obscures any focal subject (moon, workshop cottage, lanterns, or cat).

---

## 6. Motion & Pixel-Art Standards

- **Integer Nearest-Neighbor Scaling Only**:
  - `github-hero-banner.gif`: `320×96` native → `3×` nearest → `960×288` px (`20` frames @ `140 ms`, seamless loop).
  - `cat-companion.gif`: `60×60` native → `3×` nearest → `180×180` px (`16` frames @ `120 ms`, transparent `"P"` mode).
  - `linkedin-banner-1584x396.png`: `396×99` native → `4×` nearest → `1584×396` px lossless PNG.
- **Asset-First Mascot Reuse**: Reuses the exact orange cat sprite sheets (`cat-sleeping.png`, `cat-purring.png`) from the portfolio rather than redrawing the character.
- **Master Sources**: `.ase` master files stored in `assets/sources/` via LibreSprite MCP, verified frame-by-frame with horizontal contact sheets.

---

## 7. Anti-Patterns (Strictly Banned)

- **No Unicode emojis** anywhere in `README.md` or `DESIGN.md`.
- **No personal face/portrait photos** anywhere.
- **No work experience, education, achievements, or project lists** in the GitHub README (strictly technical stack & focus; projects live in GitHub Pinned Repositories).
- **No external stats widgets** (`github-readme-stats`, streak cards, visitor counters).
- **No AI copywriting clichés** (*"Passionate"*, *"Elevate"*, *"Seamless"*, *"Next-Gen"*).
- **No pure black (`#000000`)**, **no neon/purple gradients**, **no `LABEL // YEAR` formatting**.
