# Design extraction: stevenbartlett.com

Captured 11 Dec 2026 through Firecrawl (rendered HTML, the theme stylesheet, both theme scripts, full-page screenshots at 1920, 1440 and 360 wide). Purpose: let an engineer build an original site with a closely similar look, feel and structure. Do not reuse the site's code, copy, photographs or logos; everything below is a description of the system, with values to re-implement.

## How to read the evidence tags

| Tag | Meaning |
|---|---|
| **[CSS]** | Read from the theme stylesheet `wp-content/themes/sb-2026/assets/css/sb.css` (v1.3.2.1, 831 lines, read in full) |
| **[MCSS]** | Read from the inline "motion layer" `<style>` block in the page head. Note: this was captured from the rendered DOM, so the browser re-serialised it; a few shorthand `transition` values that used `var()` came back blank (flagged where it matters) |
| **[JS]** | Read from `assets/js/site.js` and `assets/js/motion.js` (both read in full) |
| **[HTML]** | Read from rendered page markup |
| **[SHOT]** | Seen or pixel-measured in a screenshot |
| **[INF]** | Inferred; not directly confirmed |

Pages captured: `/` (1920, 1440, mobile 360), `/about` (1440, mobile), `/the-book` (1440), `/doac` (1440), `/news-and-stories/` (1440, mobile), one article `/steven-bartlett-powerlist-2027-top-ten/` (1440), `/enquiries` (1440).

Screenshots saved in `reports/screenshots/bartlett/`:

- `home_desktop1920_header_hero_clean-crop.jpg` - header and hero, cropped just above the cookie banner (bottom ~80px of the hero is cut)
- `home_desktop1920_logo-wall_work-cells_featured-cards.jpg` - lower logo rows, the four numbered work cells, Featured header, chips and cards
- `home_desktop1920_newsletter_enquiries_footer.jpg`
- `about_desktop1440_statements_timeline.jpg`
- `news-index_desktop1440_full_with-cookie-banner.jpg`
- `article_desktop1440_hero_body-top_with-cookie-banner.jpg`
- `enquiries_desktop1440_form_contact-list_with-cookie-banner.jpg`
- `home_mobile360_full-page_6-column-sheet.jpg` - the whole phone page laid out as six side-by-side columns

---

## 0. The system in one paragraph

A single light-grey page (`#f4f4f4`) holding one centred, framed column (max 1312px, 1440px on very wide screens) with a 1px `#dcdcdc` border left and right. Everything inside is a cell in a ruled grid: sections are separated by 1px hairlines, never by whitespace or shadows. Type is Geist (semibold, very tight tracking for headlines) with Geist Mono for small uppercase labels. The only "colour" is near-black `#151515`; white `#ffffff` is used as a second surface for the portrait bay, the logo wall, inputs and chips. Corners are square everywhere except pills (buttons, chips) and 8px controls (inputs, Menu button). Small "+" registration marks sit on two frame corners of selected sections. The stylesheet's own header comment calls it an `r10 "after Vercel" design system` [CSS], which is an accurate description of the lineage.

---

## 1. Layout

### 1.1 Frame and grid lines [CSS]

```
--max: 1312px            (1440px from viewport >= 1600px)
--hair: 1px solid #dcdcdc
--g (gutter): clamp(1.25rem, .78rem + 1.9vw, 2rem)   -> 20px on phones, 32px from ~1040px up
--cross: 13px
```

- `.wrap` is the frame: `max-width: var(--max); margin: 0 auto; border-left/right: var(--hair); background: #f4f4f4`. `main` and the footer are both inside it [HTML].
- The header `.hd` sits **outside** the frame, with the same max width and a bottom hairline, but no side borders. So the frame's vertical lines start at the header's bottom rule [SHOT].
- Measured: at 1440 viewport the frame runs x=64 to x=1375 (1312px); at 1920 it runs x=240 to 1680 (1440px) [SHOT].
- Hairlines between grid cells are not borders. The grid container has `display:grid; gap:1px; background:#dcdcdc` and each child has `background:#f4f4f4`, so the 1px gap shows through as a rule. Used by `.grid`, `.cards`, `.tiles`, `.feat`. Each also has `border-bottom: var(--hair)`.
- Other blocks (`.hero`, `.wall`, `.shd`, `.filters`, `.news`, `.enq`, `.split`, `.phero`, `.pager`) draw a `border-bottom` hairline and use `border-left`/`border-right` on inner columns.
- Short last rows: `.fill` grids add an `::after` filler cell in page grey so an odd count never stretches a card; non-`.fill` card grids instead let the last odd card span the full row and switch to image-left/text-right [CSS section 11, 13].

### 1.2 Crosshair "+" marks [CSS, SHOT]

```css
.x{position:relative}
.x::before,.x::after{content:"";position:absolute;width:13px;height:13px;z-index:1;
  background:linear-gradient(#151515,#151515) center/1px 100% no-repeat,
             linear-gradient(#151515,#151515) center/100% 1px no-repeat}
.x::before{left:-7px;top:-7px}
.x::after{right:-7px;bottom:-7px}
@media (max-width:1359px){.x::before,.x::after{display:none}}
```

- A 13x13px plus sign, 1px strokes, near-black, centred exactly on the frame corner (offset -7px so it straddles the 1px border).
- Each `.x` element gets two marks: top-left and bottom-right.
- On the home page `.x` is applied to the hero and to the work-cells grid `.feat` only [HTML]. Result: four marks down the page, alternating left edge / right edge (hero top-left at the header rule, hero bottom-right, work cells top-left, work cells bottom-right) [SHOT].
- Hidden below 1360px viewport. Not present on About, Books, DOAC, News, article or Enquiries in the captured markup [HTML].

### 1.3 Spacing scale [CSS]

`4, 8, 12, 16, 24, 32, 48, 64, 96` px (`--s1` to `--s9`). Recurrent paddings: cells `28px var(--g)` (36px vertical from 1024), section header bars `16px var(--g)`, card links `20px var(--g) 24px`, newsletter `32px var(--g)`, footer `32px var(--g) 24px`, text-only page hero `96px var(--g) 48px` at desktop.

### 1.4 Breakpoints [CSS]

768 / 1024 / 1360 (crosshairs only) / 1600 (frame widens to 1440, article text 18px). Nav tightening band 1024-1279.

### 1.5 Home page, top to bottom [HTML, CSS, SHOT]

| # | Section | Desktop (>=1024) | Mobile (<768) |
|---|---|---|---|
| 1 | Header | 72px tall. Wordmark left, 7 inline links centred, Menu button right | 64px. Wordmark + Menu only |
| 2 | Hero `.hero.x` | 2 columns `7fr 5fr`, `min-height:680px` (measured 728px at 1920). Left: text cell, vertically centred, padding `56px 32px`. Right: portrait "bay", white, left hairline, 40px padding | Stacks: text cell (28px 20px), then portrait edge to edge, 4:5 |
| 3 | Backed companies `.wall.n20` | White band. Label row, then 5 x 4 equal cells, 96px tall | 2 columns, 84px cells, first 8 shown then a centred "See all 20" outline button |
| 4 | Work cells `.feat.x` | Cell 01 full width (text 5fr, photo 7fr), then cells 02-04 three across | One column, each: label, title, text, link, photo |
| 5 | "Featured" header bar `.shd` | h2 left, "Show more stories" link right | same |
| 6 | Filter chips `.filters` | One row of 6 pills | Wraps to two rows |
| 7 | Cards `.cards.c3` | 3 columns x 3 rows (9 shown of 31 in the DOM) | 1 column |
| 8 | Newsletter `.news` | 2 columns `5fr 7fr`, bottom-aligned: heading + line left, label + input + button right | Stacks; button full width under input |
| 9 | Enquiries `.enq` | Heading bar, then 4 equal columns with vertical hairlines | Stacked rows with horizontal hairlines |
| 10 | Footer `.ft` | Wordmark, 2 link columns (grid is 3 columns, third empty), social row above a hairline, legal row in mono | Link groups 2-up; socials in a 3-column grid |

Tablet (768-1023): hero stays `7fr 5fr` with the portrait filling the column height; logo wall already 5 columns; work cells 2 x 2; cards 2 columns; enquiries 2 x 2.

Hero measurements at 1920 [SHOT]: header 0-72; hero 72-800; text column 840px wide, portrait column 600px wide; portrait image 520 x 650 inside the 40px white margin. At 1440 the split falls at x=829, i.e. 765px / 547px.

### 1.6 About (`/about`) [HTML, CSS, SHOT]

1. Page hero `.phero.has-media.side.portrait`: `7fr 5fr`. Left: mono label "ABOUT" + display h1, vertically centred. Right: a black-and-white cut-out portrait on white, edge to edge, `object-fit:cover`, max-height 780px.
2. Two `.split` rows (`4fr 8fr`, vertical hairline between): left a 36px semibold statement, right body prose (17px/1.7, max 70ch).
3. `.grid.g2.statements`: two cells, each a mono index ("01", "02") over a 22px medium-weight sentence.
4. Section header bar, then the timeline `.tl`: each row is a 3-column grid `minmax(120px,2fr) 6fr 4fr` with vertical hairlines: year (36px semibold) | title (24px semibold) + mono location label + paragraph | optional photo (max 480px wide, hairline border). Rows with no photo let the body span columns 2-3 (`:has(.ph:empty)`).
5. No newsletter block on this legacy page; footer follows.

Mobile: title, then photo, then the rest; timeline rows stack year / body / photo.

### 1.7 Section page: Books (`/the-book`) and The Diary Of A CEO (`/doac`)

Books [HTML, SHOT]: `.phero.has-media.side` (`6fr 6fr`, display h1 left, photo filling the right column) -> one `.split` (uppercase 36px statement left; prose + one filled pill button right) -> a `.band.pad` with a single centred image, max 640px wide. That is the whole page: three bands.

DOAC [HTML, SHOT]: `.phero.has-media.band` (display h1 in a text band, then a full-bleed photo below) -> `.intro` (content in the right 8 of 12 columns: an h2-size statement and a paragraph) -> `.tiles` photo mosaic, 4 columns x 3 rows, images edge to edge with 1px gaps -> header bar "Most popular episodes" -> `.cards.c3.fill` episode cards (16:9 still, 19px title, 15px summary, a mono "READ MORE +" `<details>` toggle, and small outline pills pinned to the card bottom) -> a band with a 24px heading and three outline pills (platform links) -> header bar + 3 latest story cards.

### 1.8 News & Stories index (`/news-and-stories/`) [HTML, CSS, SHOT]

Text-only page hero (display h1, padding `96px 32px 48px`) -> chips bar -> `.cards.c3.arch` with 12 cards (3 x 4) -> pager bar -> newsletter -> footer. No featured/lead card, no sidebar, no excerpts.

### 1.9 Article [HTML, CSS, SHOT]

1. `.phero.has-media.band.long`: breadcrumb (mono uppercase, "/" separators in `#a3a3a3`), category tags (mono uppercase, links), h1 at the h1 size (56px max, tracking -0.035em, max 24ch), meta line (mono uppercase: date · updated date · N min read).
2. Full-width cover image at natural ratio, then a caption/credit strip: mono 12.5px, white background, top hairline, padding `10px var(--g)`.
3. `.article`: one centred reading column, `max-width:68ch`, 17px/1.7 (18px from 1600), padding `48px var(--g) 64px`. Byline in italics, "In short:" and "Key facts:" bold lead-ins, h2 36px, a "Sources" list rendered as hairline-separated 44px rows.
4. "More stories" header bar + 3 cards.
5. Newsletter, footer.
6. A 2px near-black reading-progress bar fixed to the top of the viewport [JS, MCSS].

### 1.10 Enquiries (`/enquiries`) [HTML, CSS, SHOT]

Text-only page hero -> `.enqf` 2 columns `7fr 5fr`: left a form (first/last name and email/telephone in two 2-column rows, a 180px-min textarea, a filled pill "Submit"); right an `aside` listing four routes stacked, each a mono uppercase label over an underlined email link, rows separated by hairlines, left hairline against the form. On the home page the same four routes appear as a 4-column strip with no form.

Route labels used: Business & Speaking, PR & Podcast, Press, Events.

---

## 2. Typography

### 2.1 Families [CSS, HTML]

```css
@font-face{font-family:Geist;font-weight:400 600;font-display:swap;src:url(../fonts/geist-latin.woff2)}      /* variable, Latin subset */
@font-face{font-family:"Geist Mono";font-weight:400;font-display:swap;src:url(../fonts/geist-mono-latin.woff2)}
--sans: Geist, Inter, system-ui, sans-serif;
--mono: "Geist Mono", ui-monospace, SFMono-Regular, monospace;
```

Both are self-hosted, Latin-subset woff2 files, preloaded in the head. No Google Fonts or other font CDN. Weights actually used: 400, 500, 600 (sans); 400 and one 500 (mono). Geist and Geist Mono are open-source (SIL OFL), so an original build can use the same families.

### 2.2 Scale [CSS]

| Token | Size (390px -> 1440px viewport) | Weight | Line-height | Letter-spacing | Used for |
|---|---|---|---|---|---|
| `--fs-display` | 38 -> 64px `clamp(2.375rem,1.49rem + 3.64vw,4rem)` | 600 | 1.04 (1.02 in page heroes) | -0.055em | Home role headline, page-hero h1 |
| `--fs-h1` | 34 -> 56px `clamp(2.125rem,1.48rem + 2.67vw,3.5rem)` | 600 | 1.04 | -0.055em (-0.035em on long article titles) | Article h1 |
| `--fs-h2` | 26 -> 36px `clamp(1.625rem,1.39rem + .95vw,2.25rem)` | 600 | 1.12 | -0.04em | Section headings, cell titles, timeline years, "Newsletter", "Enquiries" |
| `--fs-h3` | 19 -> 24px `clamp(1.1875rem,1.07rem + .48vw,1.5rem)` | 600 | 1.2 | -0.03em | Timeline entry titles, sub-headings |
| h4 | 18px | 600 | 1.3 | -0.02em | FAQ questions |
| Card title `.ctitle` | 19px fixed | 600 | 1.25 | -0.025em | Story and episode cards |
| `--fs-lead` | 18 -> 22px | 400 (500 in About statements) | 1.5 (1.45) | -0.01em (-0.015em) | Lead paragraphs, statements, blockquotes |
| Body | 16px | 400 | 1.6 | -0.01em | Default |
| Prose | 17px (18px >=1600) | 400 | 1.7 | -0.01em | Articles, long copy; max 70ch / 68ch |
| Small | 15px | 400 | - | - | Episode summaries, notes |
| Mono label | 12.5px (`.78125rem`) | 400 | 1.3 | +0.02em, uppercase | Labels, kickers, dates, breadcrumbs, meta, footer headings, legal |
| Nav link | 14.5px (13.5px at 1024-1279) | 400 | - | inherits -0.01em | Header nav |
| Buttons | 15px (14px for chips, Menu, small buttons) | 500 | - | - | |
| Wordmark | 16px (13px at 1024-1279) | 600 | - | -0.02em, typed in capitals | Header |
| Footer wordmark | 18px | 600 | - | -0.03em, mixed case | Footer |
| Drawer links | 20px | 500 (600 current) | 1.2 | -0.025em | Menu overlay |

Other type rules [CSS]: `h1,h2,h3{text-wrap:balance}`; paragraphs, card titles and leads use `text-wrap:pretty`; `text-rendering:optimizeLegibility`; selection is white on `#151515`.

### 2.3 The role headline (home h1) [HTML, CSS, SHOT]

- It is a single `<h1 class="titles">` at display size (64px / 1.04 / -0.055em / 600), a run of eight short roles and affiliations in one flowing paragraph. The person's name is not the headline; it is the 12.5px mono label above it.
- Each item is a `<span class="t">`; the separator is a real middle-dot character placed inside the span after a non-breaking space: `<span class="sep" aria-hidden="true">&nbsp;·</span>`. Styled `color:#a3a3a3; font-weight:400`. In Geist the middle dot is drawn square, so at 64px it reads as a small grey square (about 9px) [SHOT zoom]. It is not an image or a CSS box.
- Because the dot is glued to the preceding word, no line can start with a dot. One-word items also carry `white-space:nowrap`.
- The h1 keeps `text-wrap:pretty` (overriding the heading default of `balance`), giving a ragged five-line block at 1920.

---

## 3. Colour tokens [CSS unless noted]

| Token | Hex | Where |
|---|---|---|
| `--bg` | `#f4f4f4` | Page, frame, all default cells, footer, drawer panel |
| `--paper` | `#ffffff` | Portrait bay, logo wall, inputs, Menu button, outline buttons, chips, image placeholders, caption strip, table and details backgrounds |
| `--hover` | `#efefef` | Card hover background, pager hover, link-list row hover |
| nav hover / current | `#e9e9e9` | Pill behind hovered or current header link |
| `--ink` / `--acc` | `#151515` | Headlines, filled buttons, active chips, crosshairs, focus ring, wordmark triangle, selection |
| `--text` | `#303030` | Body copy; also labels, kickers, dates and meta after a contrast pass |
| `--muted` | `#5f5f5f` | Nav links, header-bar links, footer headings and legal, logo-wall label, placeholders |
| `--faint` | `#a3a3a3` | Headline separator dots, breadcrumb slashes, resting link underlines, disabled pager |
| `--line` | `#dcdcdc` | Every hairline; chip border; 404 numeral |
| `--control` | `#707070` | Input borders, Menu and Close button borders, pager prev/next borders |
| `--acc-hover` | `#303030` | Filled button hover |
| `--acc-active` | `#000000` | Filled button pressed |
| `--acc-ink` | `#ffffff` | Text on filled buttons and active chips |
| error | `#9b1c1c` | Form error text (the only chromatic colour in the stylesheet) |
| matte | `#0e0e0e` | Backing for low-resolution hero images shown at native size |
| scrim | `rgba(21,21,21,.32)` | Menu overlay backdrop |
| fallback plate | `#151515` with `repeating-linear-gradient(90deg, transparent 0 47px, rgba(255,255,255,.07) 47px 48px)` | Dark placeholder for cards with no image (vertical pinstripes every 48px, mono caption bottom-left) |

Pixel-verified in screenshots: page `rgb(244,244,244)`, hairlines `rgb(220,220,220)`, ink `rgb(21,21,21)`, bay `rgb(255,255,255)` [SHOT]. No gradients, no shadows, no tints anywhere in the resting state. Photography supplies all colour; several page-hero photos are black-and-white.

Shape tokens: `--r-pill:999px`, `--r-ctl:8px`, minimum tap target 44px, button height 48px.

---

## 4. Components

### 4.1 Header [CSS, HTML, SHOT]

- `.hd`: flex, space-between, height 64px (72px >=1024), padding `0 var(--g)`, bottom hairline, max-width = frame, gap 12px. **Not sticky** (no `position:sticky/fixed` on it).
- Wordmark `.wm`: name in capitals, 16px/600, tracking -0.02em, preceded by a mark drawn in CSS: a 14x14px near-black right triangle, `clip-path: polygon(0 0,100% 0,100% 100%)` (right angle at top-right, hypotenuse from top-left to bottom-right), 10px gap. It reads as a corner arrowhead pointing up-right. Not an image.
- Inline nav `.nav` (hidden below 1024): 7 links centred with `margin:0 auto`, gap 2px. Each link: 44px min-height, padding `0 12px`, pill radius, 14.5px/400, colour `#5f5f5f`. Hover and `aria-current="page"`: text `#151515` on a `#e9e9e9` pill.
- Menu button `.menu`: 44px tall, 1px `#707070` border, 8px radius, white, padding `0 14px`, 14px/500. Contents: the word "Menu" then a two-line icon (two 16px x 1.5px bars, 4px apart), 10px gap. Present at every width, including desktop alongside the inline nav.

### 4.2 Menu overlay (drawer) [CSS, JS, HTML; not captured in a screenshot]

- `.drawer`: `position:fixed; inset:0; z-index:60; background:rgba(21,21,21,.32)` (scrim). Toggled with the `hidden` attribute.
- Panel `.drawer-p`: pinned right, full height, `width:min(420px,100%)`, background `#f4f4f4`, left hairline, scrolls internally.
- Top row (64px, bottom hairline): wordmark repeated left, "Close" text button right (same style as Menu).
- Two groups, each with a mono label ("Explore": Home, About, News & Stories, Enquiries; "Companies & Work": five items) and a list of 52px rows with top hairlines, links 20px/500 (600 for the current page), underline on hover.
- Social links row at the bottom (six text links, no icons).
- Behaviour: `role="dialog" aria-modal="true"`, focus moves to Close, focus trap on Tab, Escape or backdrop click closes, page scroll locked via `html{overflow:hidden}`, focus restored to the Menu button.
- No open/close animation is defined in either stylesheet: it appears and disappears instantly [CSS, MCSS].

### 4.3 Hero [CSS, HTML, SHOT]

- Text cell `.tx`: flex column, gap 22px: mono label -> role headline -> button row.
- Buttons `.acts`: flex, gap 10px.
  - Filled `.btn`: min-height 48px, padding `0 20px`, pill, `#151515` background, white 15px/500 text, 8px gap to an optional "↗" glyph at 13px. Hover `#303030`, active `#000000`.
  - Outline `.btn2`: same size, 1px `#151515` border, white background, ink text. Small variant `.btn2.sm`: 44px, padding `0 16px`, 14px.
- Portrait bay `.bay`: a `<figure>` with white background and a left hairline. From 1024: `padding:40px`, flex centred. Image: `aspect-ratio:4/5; object-fit:cover; object-position:55% 0`, **no radius, no border, no shadow**. `overflow:hidden` on the bay. The effect is a photograph "mounted" on a white card inside the grey grid.
- Served as responsive WebP (600/900/1200w), preloaded with `fetchpriority="high"`.

### 4.4 "Backed companies" logo wall [CSS, HTML, SHOT]

- `.wall`: white background, bottom hairline, `display:grid`, 2 columns on phones and 5 from 768. The `<ul class="logos">` uses `display:contents` so its `<li>`s are the grid cells.
- Label row `.walllab`: spans all columns, padding `14px var(--g)`, bottom hairline; the h2 inside is styled as a 12.5px mono uppercase label in `#5f5f5f`.
- Cells: each `li` has right and bottom hairlines (right removed on every 5th). `.plate` inside: flex centred, height 96px (84px on phones).
- Logos: monochrome SVGs, `filter:invert(1); opacity:.8`, each sized individually inline, e.g. `width:min(64%,110px)` (caps range 76-124px) so marks look optically equal.
- **Text fallback already exists**: the 20th cell is a linked text plate, 16px/600, tracking -0.02em, with a small "↗" in mono 13px `#5f5f5f` pinned at `top:10px; right:12px`. Logo cells that are not links have no arrow and no hover fill.
- Variants `.wall.n3` / `.wall.n4` for short lists put the label in the first (1.2fr) column and 3 or 4 plates beside it in a single row.
- Phones: first 8 cells, then a full-width row with a centred small outline pill "See all 20" that reveals the rest [JS].
- It is a static grid, not a marquee. There is no scrolling logo animation.

### 4.5 Numbered work cells `.feat` [CSS, HTML, SHOT]

- Content per cell, in order: mono label in the form `01 / Company` -> h2 (36px) -> one paragraph (16px, `#303030`) -> text link(s) -> image.
- `.cell`: padding `36px var(--g)` (28px below 1024), flex column, gap 12px.
- Images: `aspect-ratio:16/10; object-fit:cover`, 1px hairline border, square corners.
- Text link `.go`: 16px/500 ink, 44px min-height, 6px gap to a 13px "↗".
- Desktop: first cell spans the row as `5fr 7fr` (text left, image right, gap 32px); the next three sit three across. With CSS subgrid, the three cells share five row tracks so labels, titles, text, links and image tops align across the row regardless of copy length (flex fallback pushes the image to the bottom).
- These are the nearest thing to "credential blocks". There are **no stat counters or number tiles** on any captured page [HTML].

### 4.6 Section header bar `.shd` [CSS]

Flex row, space-between, centred, padding `16px var(--g)`, bottom hairline. h2 at 36px left; optional link right (15px/500, `#5f5f5f`, turns ink on hover, with "↗").

### 4.7 Story cards [CSS, HTML, SHOT]

```
<article class="card" data-chips="shows news">
  <a class="clink">  img.cimg -> div.cbody( p.kick , h3.ctitle , p.date > time )
```

- The whole card is one link. `.clink`: flex column, padding `20px var(--g) 24px`, full height. Hover: background `#efefef`.
- Image `.cimg`: full cell width, **3:2** (`aspect-ratio:3/2!important` overrides the original 16/9; sources are 768x504), `object-fit:cover; object-position:50% 30%`, 1px hairline border, square. Product grids use 1:1; episode cards use 16:9.
- Kicker `.kick` (category): mono 12.5px uppercase, `#303030`, margin `16px 0 8px`.
- Title: 19px/600/1.25, tracking -0.025em.
- Date: mono 12.5px uppercase, format `3 Dec 2026`, `margin-top:auto; padding-top:10px` so dates align along the bottom of each row.
- No excerpt, no author, no read time, no tag list on cards.
- With the 1440px frame (1920 viewport) each card cell is 480px wide, image about 416 x 277; with the 1312px frame it is about 437px wide. Three per row with hairlines between [SHOT].
- No-image fallback: a dark pinstriped plate with the site name as a mono caption.

### 4.8 Category filtering [HTML, JS, CSS]

- Chips `.chip`: 44px tall pill, padding `0 16px`, 1px `#dcdcdc` border, white, 14px/500, `#303030`. Hover: border and text darken, chip lifts 2px. Active (`aria-pressed="true"` or `aria-current`): `#151515` fill, white text. Bar `.filters`: flex-wrap, gap 8px, padding `16px var(--g)`, bottom hairline.
- Order: All, Companies, Shows, Investments, Speaking, News.
- **Home "Featured"**: client-side filter. All 31 cards are server-rendered; each has `data-chips` with one or more keys (`businesses`, `shows`, `investments`, `speaking`, `news`). `site.js` hides non-matching cards with the `hidden` attribute and caps the visible set at 9 (`data-per="9"`). No URL change except it honours a `#key` hash on load. Each chip is also a real link to the category archive, so it works without JavaScript.
- **News index**: chips are plain links. "All" is `/news-and-stories/`; the others go to WordPress category archives at `/category/companies/`, `/category/podcasts/` (labelled "Shows"), `/category/investments/`, `/category/speaking/`, `/category/news/`. Server-side filtering, full page loads.
- Index pagination: numbered pager (12 per page, "Page 1 of 8"). Category/tag archives instead render every card and reveal 12 at a time with a "more" button [JS]; not captured visually.
- Pager [CSS, SHOT]: bar with "← Previous" and "Next →" pills (1px `#707070` border), numbered 44px squares with 8px radius, white with hairline border, current page ink-filled, and a mono "PAGE 1 OF 8" label. Numbers hidden on phones.

### 4.9 Book and show presentation

- There is no multi-book grid. Books are handled as (a) one numbered work cell on the home page with a photo of the book in hand, and (b) the three-band Books page described in 1.7. The stylesheet does contain a `.books` hairline link list (56px rows, title left, arrow right) [CSS] but it is not used in the captured markup.
- Show/episode cards: see 1.7. Small outline pills (44px) for platform links; "READ MORE +" / "−" disclosure in mono.

### 4.10 Newsletter block `.news` [CSS, HTML, JS, SHOT]

- Padding `32px var(--g)`, bottom hairline. From 768: grid `5fr 7fr`, `align-items:end`.
- Left: h2 "Newsletter" (36px) and one 16px line.
- Right: mono label "EMAIL ADDRESS" above a row `grid-template-columns:1fr auto; gap:8px`: input (48px tall, 1px `#707070`, 8px radius, white, 16px text) and a filled pill "Subscribe". Status line below (15px; error colour `#9b1c1c`).
- Focus: 2px ink outline, 2px offset, plus a 2px white ring.
- Submits by `fetch` to Klaviyo's client subscriptions API; messages "Subscribing…", "Thanks for subscribing.", or an error [JS].
- Appears on home, news index, article. Absent on the legacy pages (About, Books, DOAC, Enquiries) [HTML].

### 4.11 Enquiries block [CSS, HTML, SHOT]

- Home strip: h2 bar (padding `16px var(--g)`, bottom hairline), then `.eq-l` grid: 1 column (phones), 2 (768), 4 (1024). Each item: padding `16px var(--g)`, mono label `.eq-k`, then the email as a 16px/500 link with a 1px underline in `#a3a3a3` (3px offset) that darkens on hover. Vertical hairlines between columns.
- Enquiries page: same list forced to one column beside the form (see 1.10). Form fields: mono uppercase labels in ink, inputs 48px, `1px #707070`, 8px radius, placeholders `#5f5f5f`, textarea min 180px, filled pill submit with padding `0 24px`.

### 4.12 Footer `.ft` [CSS, HTML, SHOT]

- Inside the frame; no top border of its own (the preceding section's bottom hairline separates it). Padding `32px var(--g) 24px`.
- Wordmark (18px/600, mixed case, no triangle).
- `.fgs`: grid, 2 columns on phones, 3 from 768, gap 16px. Two groups rendered ("Explore", "Companies & Work"), each a mono heading over 14.5px links in `#303030` with 44px row height.
- Social row `.soc`: text links only (LinkedIn, X, Instagram, YouTube, TikTok, Facebook), flex with 18px gaps, top hairline, `margin-top:16px`.
- Legal row: mono 12.5px `#5f5f5f`: "© Name Year" and three policy links.
- No back-to-top, no logo lockup, no large footer type.

### 4.13 Other components present in the stylesheet [CSS]

Breadcrumbs; FAQ accordion (`details` rows with "+" / "−"); link lists; tour-dates list (3-column mono date / city / title rows); tables that collapse to stacked rows on small screens; 404 page with a giant `#dcdcdc` numeral (up to 160px, tracking -0.07em); an "empty state" glyph (48px outlined square with a diagonal); legal-document layout with a sticky side nav of pills.

---

## 5. Motion and interaction

Static screenshots cannot show any of this. Everything in this section is read from `motion.js` [JS] and the inline motion stylesheet [MCSS]. I did not observe it running.

**Libraries: none.** Both scripts are dependency-free vanilla JS (`site.js` about 3 KB, `motion.js` about 7 KB by their own comments). No GSAP, Lenis, Swiper, jQuery or animation framework is loaded. Smooth scrolling is native. Animation is CSS keyframes/transitions plus `IntersectionObserver` and `requestAnimationFrame`.

Motion tokens [MCSS]:

```
--ease-out: cubic-bezier(.16,1,.3,1)     --ease-inout: cubic-bezier(.65,0,.35,1)     --ease-spring: cubic-bezier(.34,1.4,.64,1)
--dur-1: 180ms   --dur-2: 320ms   --dur-3: 700ms (520ms touch)   --dur-4: 1100ms (850ms touch)   --rise: 22px (12px touch)
```

A tiny head script adds class `sb-m` to `<html>` unless the visitor prefers reduced motion; with reduced motion nothing runs and all transitions/animations are disabled.

| Effect | Detail |
|---|---|
| Hero load-in (home) | Label rises 22px and fades (700ms). Headline block rises (1100ms, 60ms delay) while each role span fades in from `blur(10px)` over 900ms, staggered 70ms (120ms -> 610ms). Buttons rise at 620ms. Portrait settles from `scale:1.08` to 1 over 1.8s |
| Page-hero load-in | Each child of the text block rises/fades with 70ms stagger; hero photo settles from 1.08 over 1.6s |
| Scroll reveals | Elements that start below 90% of the first viewport (section bars, cells, cards, timeline rows, tiles, newsletter copy, enquiry items, FAQ rows, logo tiles, footer groups) get `.rv`: opacity 0 + 22px offset, then `.in` when 12% visible (root margin -8% bottom). Stagger 70ms per sibling (40ms touch), capped at 6 steps. Headings inside wipe up via `clip-path` with +90ms delay; images wipe down from `clip-path: inset(0 0 100%)` and `scale 1.08` with +60ms. Plays once. The transition duration for `.rv` itself was lost in serialisation [not verified; likely `--dur-3`] |
| Logo wall arrival | Tiles start `translateY(10px) scale(.96)` and arrive in a diagonal wave: delay = `((col) + (row % 4)) * 60ms`, max 480ms; a soft grey light band (40% wide, skewed -18deg) sweeps across each tile once (1.2s) |
| Chip filter | After filtering, visible cards re-run a 560ms rise with 60ms stagger |
| Reading progress | Articles only: fixed 2px ink bar at top, `scaleX` tied to scroll through the prose |
| Hero depth | >=1024 and fine pointer: portrait drifts up to 8px opposite the pointer (eased 0.08 per frame); home portrait also trails scroll by up to 32px (`scrollY * 0.14`) inside its 40px white frame |
| Pointer light | Logo plates, cards and work cells show a faint radial grey highlight that follows the pointer (`radial-gradient(220-520px circle at var(--mx) var(--my), rgba(21,21,21,.04-.075), transparent)`) |
| Magnetic buttons | `.btn` / `.btn2` lean up to 4px x / 3px y towards the pointer, spring back over 500ms (not inside forms) |
| Cursor ring | >=1024, fine pointer: a 32px ring (1px `rgba(21,21,21,.55)`) eases after the native cursor; scales 1.55 over links, 2.6 over cards/tiles/portrait, hides over inputs and article text, shrinks on press |
| Filled button hover | Background to `#303030` plus a white sheen sweeping left to right (900ms) |
| Outline button hover | Ink fill rises from the bottom (`scaleY` 0 -> 1, 450ms), text turns white |
| Press states | Buttons, chips, pager links, Menu: `scale .96`; logo image `.92`; card image `.985` |
| Card hover | Background `#efefef`; image scales 1.05 while its clip insets 2.381% (so the frame stays the same size, 900ms); title underline fades in and slides up; a "↗" slides into the right end of the kicker row |
| Work-cell hover | Image scales 1.04 with clip inset 1.923% (1s) |
| Logo hover | A 1px ink frame scales in around the tile; logo lifts 4px and scales 1.08 with a spring curve; all other logos dim to 34% opacity; linked plates turn white and their arrow nudges 3px up-right |
| Text links | Underline drawn as a 1px bar that grows from the left on hover and retracts to the right (450ms); "↗" arrows nudge 3px up-right |
| Header nav | Background/colour fade 320ms to the `#e9e9e9` pill |
| Page transitions | Native cross-document View Transitions: `@view-transition{navigation:auto}`; old page fades out 220ms, new page fades in and rises 10px over 420ms; the header has its own `view-transition-name` so it stays put. Only in browsers that support cross-document view transitions |
| Not present | No marquee, no carousel, no parallax backgrounds, no video, no sticky header, no drawer animation, no dark mode |

---

## 6. Tech stack signals (brief)

- **WordPress** [HTML]: `wp-content` / `wp-includes` paths, WordPress body classes, block-library inline CSS. Core asset query strings read `ver=7.1.4` (taken as the core version [INF]). No `<meta name="generator">` tag is output.
- **Custom theme `sb-2026`**, assets versioned 1.3.2.1: one stylesheet, two small scripts, self-hosted fonts.
- Older pages (About, Books, DOAC, Enquiries) are served by a companion plugin (`sb-legacy-assets-7`, body class `sb-legacy`) restyled with the same stylesheet; News and articles are native theme templates.
- Plugins/services seen: CookieYes consent (restyled to the site tokens in the theme CSS), Kit/ConvertKit plugin 3.3.4, Klaviyo for the newsletter form, a remote "leform" enquiry form, a custom favicon plugin, Rank Math-style SEO markup [INF from class names], two third-party tracking scripts.
- Images: WebP, `srcset`, lazy-loaded below the fold; hero image preloaded.
- Accessibility care is visible: skip link, 44px tap targets, focus-visible ring, `aria-pressed` chips, dialog semantics, reduced-motion handling, print styles.

---

## 7. What carries the impact, and how it holds up with less material

### Essential (remove any of these and it stops looking like this site)

1. **The ruled frame.** One centred column with side borders, and hairlines instead of whitespace between every section. This is the identity.
2. **Two near-identical neutrals** (`#f4f4f4` page, `#ffffff` for a few "mounted" surfaces) plus one ink. No accent colour.
3. **The type pairing and tracking**: Geist 600 at -0.055em for display, Geist Mono 12.5px uppercase for every label. The contrast between the two is most of the perceived polish.
4. **The role headline**: a paragraph of roles at display size with grey square dots, name demoted to a mono label. It makes the positioning statement the hero.
5. **The portrait on a white mount**: a 4:5 photo, square corners, inside 40px of white, in the 5/12 column.
6. **Square images with hairline borders; pills only for actions.**
7. **Section header bars and numbered mono labels** (`01 / Company`) that give a catalogue-like order.

### Supporting (cheap, worth keeping)

Crosshair marks; the CSS triangle in the wordmark; "↗" arrows on links; bottom-aligned dates on cards; underline-draw link hover; scroll reveals with small stagger; view transitions.

### Decorative (safe to drop)

Cursor ring, magnetic buttons, pointer-follow light, button sheen, logo light sweep, hero pointer drift and scroll parallax, blur-in of headline words. None change the layout, and they are the bulk of `motion.js`.

### Stress test: one good portrait, text names instead of logos, a handful of posts

- **One portrait**: the home hero needs exactly one portrait and is designed around it, so it works unchanged. The difficulty is elsewhere: the four work cells each use a 16:10 photo and the About hero uses a second (cut-out) portrait. Options within the system: (a) use the dark pinstriped fallback plate with a mono caption, which the system already defines for image-less cards; (b) make work cells text-only, which the grid handles because subgrid/flex already align rows; (c) reuse the portrait once more on About in black-and-white with a different crop. The About timeline already collapses the photo column when an entry has no image. Avoid repeating the same portrait more than twice. Text-only page heroes (as on News and Enquiries) already exist and look intentional.
- **Text names instead of logos**: already supported. The wall's 20th tile is a text plate (16px/600, -0.02em). A full wall of text plates will read as a table rather than a logo wall, so keep it honest: fewer, larger cells (the `.n3`/`.n4` single-row variants with the label in the first column suit 3-4 names), or 3-4 columns instead of 5, and consider a short mono descriptor under each name so the cells carry information rather than just words. The hover treatment (ink frame, others dim) still works on text.
- **A handful of posts**: the 3-column grid needs a multiple of three to look complete. With 3 posts: one clean row, and hide the chips (six categories over three posts looks empty) and the pager. With 4-5: use the built-in behaviours, either the grey filler cell (`.fill`) or the last-card-spans-row rule that turns the odd card into an image-left feature. With 1-2: use the 2-column variant (`.cards` without `.c3`) or the wide single card. The home "Featured" section can be cut to one row of 3 without changing anything else. Cards have no excerpt, so thin content is not exposed.
- **What suffers most with less content** is density. This site's authority comes partly from how full the grid is (20 logos, 9 cards, 15 timeline rows). With less, lean on the parts that do not depend on volume: the role headline, the numbered cells, a short timeline, the enquiries strip with contact routes by type, and the newsletter block. The hairline grid looks deliberate even when sparse, as the three-band Books page shows.

---

## 8. Limits of this extraction

- The cookie-consent dialog could not be removed from screenshots (the scraper's tag exclusion affects extracted content, not the rendered image). It covers part of the first viewport on every capture. Affected areas were cross-checked against markup and CSS.
- The Menu overlay was not captured visually (no click actions available); its description is from CSS, JS and markup only.
- Hover, focus, pressed, load-in and scroll effects are from source only.
- The inline motion stylesheet was read after browser serialisation; some `transition` shorthands on `.rv` elements came back empty, so reveal durations are not confirmed.
- Tablet widths (768-1023) and the 1024-1359 range are described from CSS, not screenshots. Desktop was checked at 1440 and 1920, mobile at 360.
- Pages not reviewed: Steven.com, Television (Dragons' Den), Social Chain, Flight Fund, category archives, legal pages, 404. Their components are described only as far as the shared stylesheet shows.
- WordPress version is inferred from asset query strings.
