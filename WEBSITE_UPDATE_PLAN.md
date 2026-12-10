# Quicky Games website update — plan

## How to resume (for a new Claude session)
- This file lives at `/Users/susana/Documents/QuickyGames-web/WEBSITE_UPDATE_PLAN.md` (copied there in Task 0).
- Tick the checkbox in **Progress** when a task is done, and add a one-line note if anything changed from the plan.
- To continue: “Read WEBSITE_UPDATE_PLAN.md in QuickyGames-web and continue with the next unchecked task.”
- Key files:
  - Website: `/Users/susana/Documents/QuickyGames-web/` (`index.html`, `css/variables.css`, `css/styles.css`, `img/`)
  - Palette: `/Users/susana/Documents/Claude/Projects/Quicky Games/color-palette-v2`
  - Spec (game names, descriptions, theme): `/Users/susana/Documents/Claude/Projects/Quicky Games/design_spec.md` (Decisions Log 2026-12-03)
  - Mockups for screenshots: `/Users/susana/Documents/Claude/Projects/Quicky Games/mockups-v2/`
  - Sky gradient source: `/Users/susana/Documents/Claude/Projects/Quicky Games/QuickyGames/QuickyGames/Views/TumblingCrowScene.swift:75-76`
- Preview the site: run `npx serve .` in the website folder, or open it in the browser pane.

## Progress
- [x] 0. Copy this plan into the website folder
- [x] 1. Colour tokens
  - Note: subheadings (FAQ, info cards) use heading purple, not palette subheading grey; added derived `--color-heading-deep` #2B0A49 (header shadow, footer); hero gradient is temporary.

- [x] 2. Hero rebuild
  - Note: added a full-width yellow ground strip (#EDB808, sampled from the image) so the floor spans the page; eyebrow text changed to heading purple for contrast.
- [x] 3. Games + copy update
  - Note: added `.game-group` wrapper + `.game-group__title` CSS; piñata desc em-dash spacing fixed.
- [x] 4. Screenshots + image clean-up
- [x] 5. Responsive layout
  - Note: breakpoints ≤900px (tablet) and ≤600px (phone); hero scene sits below the copy with a fixed-px ground strip; screenshots scroll horizontally on phones.
- [x] 6. Check in browser + commit
  - Note: checked at 375, 768 and 1280: no overflow, all images load, no old game names. Open item: white hero title on the sky is ~2.3:1 contrast (below AA 3:1 for large text); decide whether to change.

## Context
The app was redesigned (design_spec.md, Decisions Log 2026-12-03): 2048 dropped, Tango → Salsa, Flappy Crow → Tumbling Crow, Piñata and Lotería Rush added, shared Mexican theme, palette v2. The website (`/Users/susana/Documents/QuickyGames-web`, plain HTML + CSS) still shows the old 3 games and old colours, and it isn't responsive. Goal: match the site to the new app.

Decisions made with you:
- Screenshots: crop light-mode mockups from `mockups-v2`
- Hero: blue→teal gradient + new hero image; old crow/bush art removed
- Light mode only; site must be responsive
- Commit locally at the end, don't push

## Tasks (run one after another — they edit the same 2 files)

| # | Task | Model | Why this model |
|---|------|-------|----------------|
| 0 | Copy plan into website folder | Haiku 5.5 | One file copy |
| 1 | Colour tokens | Sonnet 5.5 | Mapping a known list, some judgment |
| 2 | Hero rebuild | Opus 5.5 | Most visual judgment (layout, text over image) |
| 3 | Games + copy update | Sonnet 5.5 | Copy comes mostly from the spec |
| 4 | Screenshots + image clean-up | Haiku 5.5 | Mechanical: crop, rename, delete |
| 5 | Responsive layout | Sonnet 5.5 | Standard CSS breakpoints |
| 6 | Check in browser + commit | Opus 5.5 (me) | Final review against your intent |

### 0. Copy plan
- Copy this file to `/Users/susana/Documents/QuickyGames-web/WEBSITE_UPDATE_PLAN.md`. From then on, that copy is the one to update.

### 1. Colour tokens — `css/variables.css`, `css/styles.css`
- Replace old purple/orange/blue/cream scales with v2 light tokens from `color-palette-v2` (primary #7A1DCE, secondary #219FA2, tertiary #DE4590, heading #49117C, info yellow #F2CC3F, surfaces #F4F4F4 / #FFFFFF, page #D1D1D1, help text #444768, borders #333334 / #707071).
- Use role names (e.g. `--color-primary`, `--color-heading-text`) so styles read by purpose.
- Remap in styles.css: header → heading purple; buttons → primary action + hover; FAQ “+” → tertiary pink; terms box → info yellow; footer → dark heading purple; links → primary.
- Remove the unused orange `.btn--secondary` styles.

### 2. Hero — `index.html`, `css/styles.css`
- Rename `img/brand/hero-nackground.png` → `hero-background.png` (fix typo).
- Background: `linear-gradient(180deg, #69B4DC, #75C0C3)` (same as Tumbling Crow: `TumblingCrowScene.swift:75-76`) with the image layered on top, anchored bottom-right.
- Remove `.hero__art` crow and `.hero__scenery` bushes.
- Check the title/lede stay readable on the gradient (contrast).

### 3. Games + copy — `index.html`
- Games grid: 4 cards in 2 groups like the app — Dexterity (Piñata, Tumbling Crow), Mental Speed (Lotería Rush, Salsa) — using the new `thumbnail-*.png` and the card descriptions from design_spec.md lines 175-178.
- Mexican theme line in About, e.g. “…four hand-drawn games inspired by Mexican food, celebrations and traditional games — Lotería cards, piñatas, salsa and cacti.” (draft for your review).
- Update “three” → “four” everywhere: `<title>`, meta description, hero eyebrow, hero lede (“Flap, merge and puzzle…” → new verbs), FAQ offline answer.

### 4. Screenshots + clean-up — `img/`
- Crop 4 light mockups from `mockups-v2` (07 Piñata tapping, 11 Crow tapping, 15 Lotería, 19 Salsa) into `img/screenshots/` as JPGs sized for the 240×520 frames; update the 4 `<img>` tags and alt text.
- Delete assets no longer used: old screenshots (2048/flappy/tango.jpg), `thumbnail-2048/flappy/tango.png`, `flappy-scene`, `sun-*`, `bush-*`, `crow-flap-*`. Keep `fenix-glide.png` (header/footer logo). Git keeps the history.

### 5. Responsive — `css/styles.css`
- Breakpoints at ~900px (tablet) and ~600px (phone):
  - Hero: one column, smaller title (72 → ~44px), image scaled below/behind text.
  - Nav: tighter gaps; hide less important links on phones or wrap them.
  - Games grid: 2 columns → 1; screenshots: 4 → 2 → horizontal scroll or 1.
  - Reduce section spacing and big headings.
- Test widths: 375, 768, 1280.

### 6. Verify + commit
- Open the site in the browser pane at 375 / 768 / 1280 px; screenshot each.
- Check: no broken images, no old game names left (search for “2048”, “Tango”, “Flappy”, “three”), text contrast on hero passes WCAG AA.
- One local commit in the website repo; no push.

## Out of scope
- Dark mode; App Store / Play Store link URLs (still `#`); privacy/terms text (unchanged apart from game names if any).
