# Design and build extraction: dennissnellenberg.com

Extracted 2026-12-11. Purpose: let an engineer build an **original** site with a closely similar look, feel and interaction model. Do not reuse the site's code, copy, photographs, device mock-up PNGs or font files.

## 0. How to read this document

Every statement carries one of three evidence tags.

| Tag | Meaning |
|---|---|
| **[CSS]** / **[JS]** / **[HTML]** | Read directly from the site's own source: `assets/css/styleguide.css`, `components.css`, `style-new.css`, `assets/js/index-new.js`, or the rendered HTML of each page. Values are exact. |
| **[SHOT]** | Seen in a static screenshot. |
| **[INFER]** | My inference or recommendation. Not verified. |

Limits that apply throughout (details in section 9):

- **Motion was never observed.** All motion facts come from JS/CSS source. Static screenshots cannot show it.
- **Desktop full-page screenshots were not obtainable.** The site uses Locomotive Scroll (the page is a fixed-position container moved by transforms), so the capture service returned a blank frame for every desktop full-page request. Desktop evidence is: first-fold shots at 1920x1080 and 1440x900, plus "tall viewport" shots at 1440x4200-4320. In tall-viewport shots anything sized in `vh` is inflated (hero height, `-20vh` image offsets, the curved footer reveal), so treat those shots as layout evidence only, not as spacing evidence.
- **Home page below the hero on desktop was not seen in any screenshot.** It is described from CSS + HTML, and from the mobile screenshot.
- **The open menu overlay and all hover states were not seen.** CSS/JS only.
- Computed pixel values below are my arithmetic from the CSS `clamp()` rules, checked against screenshots where possible.

Screenshots saved in `reports/screenshots/dennis/`:

| File | Shows |
|---|---|
| `01_home_hero_desktop_1920x1080.jpg` | Home hero, 1920 first fold |
| `02_home_hero_desktop_1440x900.jpg` | Home hero, 1440 first fold |
| `03_work_list_filters_footer_desktop_1440.jpg` | /work complete: header, filters, list rows, Archive button, footer |
| `04_case_study_twice_desktop_1440_tall-viewport.jpg` | /work/twice: title, meta row, hero image, device blocks (vh inflated) |
| `05_about_desktop_1440_tall-viewport.jpg` | /about: header, globe, intro, services, Awwwards block (vh inflated) |
| `06_contact_form_desktop_1440.jpg` | /contact complete |
| `07_home_mobile_390_fullpage.jpg` | Home at 390 px (scroll-revealed text missing, see section 9) |
| `08_work_mobile_390_top.jpg` | /work at 390 px, tile view |

---

## 1. Tech stack signals

| Item | Finding | Evidence |
|---|---|---|
| CMS | Kirby CMS. Media URLs follow Kirby's `/media/pages/<page>/<hash>-<timestamp>/<file>` and `/media/site/...` pattern, and the about page copy names "Kirby CMS". No generator meta tag is present. | [HTML] pattern + [INFER] |
| Front end | Hand-written HTML/CSS, no framework, no build hashes. Three plain stylesheets plus `normalize.css` and `locomotive-scroll.css`. | [HTML] |
| jQuery | 3.5.1 (code.jquery.com) | [HTML] |
| GSAP | 3.9.1 core + ScrollTrigger 3.9.1 (cdnjs) | [HTML] |
| Barba.js | `@barba/core` 2.10.3 (jsDelivr), page transitions | [HTML][JS] |
| Locomotive Scroll | Self-hosted `locomotive-scroll.min.js`, v4-style API (`data-scroll-section`, `.c-scrollbar`, `has-scroll-smooth`). Initialised with only `{ el, smooth: true }`, so library defaults apply. | [JS]; version [INFER] |
| vanilla-lazyload | 17.6.1, selector `.lazy` (background images) | [HTML][JS] |
| js-cookie | 2.2.0, remembers list/grid view for 14 days | [HTML][JS] |
| Analytics | Google Analytics 4 via gtag | [HTML] |
| Form | Plain `<form>` with a honeypot field (`.website-field`, positioned off-screen) and reCAPTCHA badge styles | [HTML][CSS] |
| Page ids | `<main id="home|work|work-single|about|contact" data-barba-namespace="...">` | [HTML] |

A modern rebuild does not need jQuery or Locomotive. Lenis (smooth scroll) + GSAP ScrollTrigger reproduces everything here. [INFER]

---

## 2. Design tokens

### 2.1 Colour [CSS: `:root` in styleguide.css]

| Token | Value | Where it is used |
|---|---|---|
| `--color-dark` | `#1C1D20` | Body/html background, footer, contact page, dark pill buttons, hamburger, "Located" pill, menu panel, default text colour |
| `--color-dark-dark` | `#141517` | Preloader/transition screen, footer wrapper behind the parallaxing footer, video dark overlay |
| `--color-white` / `--color-light` | `#FFFFFF` | Page background (`main`), text on dark, curved section edge |
| `--color-blue` | `#455CE9` | The only accent: round CTA on dark, button hover fill, cursor follower circle, links, text selection, checked form controls, hamburger active |
| `--color-blue-dark` | `#334BD3` | Hover fill of the blue round button on dark sections |
| `--color-gray` | `#999D9E` | Home hero background (matches the portrait backdrop), Awwwards badge |
| `--color-lightgray` | `#E9EAEB` | About page tint, image placeholders (tile background), archive page |
| `--color-border` | `rgba(28,29,32,0.175)` (0.225 at <=540 px) | Hairlines and pill outlines on light |
| `--color-border-light` | `rgba(255,255,255,0.2)` (0.225 at <=540 px) | Hairlines and pill outlines on dark |
| `--color-border-solid` | `#D2D2D2` | Declared, solid equivalent of the light border |
| `--color-border-solid-light` | `#545557` | Declared, solid equivalent of the dark border |
| `--alert-error` | `#ff4444` | Form errors; also the mid-point of the globe ball's hover colour pulse |
| `--alert-success` | `#24C958` | Form success |
| Image placeholder | `rgba(100,100,100,0.1)` | Case-study image/video frames before load |
| Case block background | per block, inline, e.g. `rgb(192,202,201)` on /work/twice | Set per project in the CMS [HTML] |

Secondary text is never a separate grey token. It is the text colour at reduced opacity: `h5` labels 0.5, form placeholders and form index numbers 0.33, case sub-line 0.5. [CSS]

Light/dark rule: sections are white by default; adding class `theme-dark` flips headings/paragraphs to white, borders to the light variant, and swaps button colours. [CSS]

### 2.2 Typography [CSS]

**Loaded font.** The CSS family name is `'Dennis Sans'`, but the `@font-face` files are:

| Declared weight | File |
|---|---|
| 300 / 300 italic | `assets/fonts/NeueMontreal-Light.otf`, `NeueMontreal-LightItalic.otf` |
| 450 / 450 italic | `NeueMontreal-Regular.otf`, `NeueMontreal-Italic.otf` |
| 800 / 800 italic | `NeueMontreal-Bold.otf`, `NeueMontreal-BoldItalic.otf` |

So the typeface is **Neue Montreal (Pangram Pangram Foundry)**, read from the file names. It is a commercial face (free trial for personal use only), so do not copy the files. Only the Regular is preloaded, and in practice the whole site is set in Regular: every heading, paragraph, link and `strong`-less element is forced to `font-weight: 450`. Bold (800) is only reachable through `<strong>`. `font-display: auto`. Fallback is plain `sans-serif`.

**Free look-alikes** [INFER]:

1. **Inter Tight** (Google Fonts, OFL): closest overall proportions; use weight 400-450, add about `-0.02em` tracking on large headings.
2. **Geist** (Google Fonts, OFL): similar clean neo-grotesque, slightly more geometric.
3. **Hanken Grotesk** or **Host Grotesk** (Google Fonts, OFL): warmer alternatives that hold up at the giant marquee size.

**Base.** `body { font-size: clamp(16px, 1.2vw, 19px); line-height: 1.6; font-weight: 450; -webkit-font-smoothing: antialiased }`. Everything else is in `em`, so the whole UI scales with this one clamp. Letter-spacing is `normal` everywhere except `h5` and `p.small`.

**Scale** (px values computed):

| Element | Rule | 390 px | 1440 px | 1920 px | Line-height | Notes |
|---|---|---|---|---|---|---|
| body / `p` | `1em` | 16 | 17.3 | 19 | 1.66 (p), 1.6 (body) | margin-bottom 1em |
| `p.big` | `1.2em` | 19.2 | 20.7 | 22.8 | 1.66 | |
| `p.small` | `.8em` | 12.8 | 13.8 | 15.2 | 1.75 | letter-spacing .015em |
| `h5` (labels) | `.6em` | 9.6 | 10.4 | 11.4 | 1.065 | UPPERCASE, letter-spacing .05em, opacity .5 |
| `h4` | `clamp(1.55em, 2.3vw, 2.5em)` | 24.8 | 33.1 | 44.2 | 1.45 | hero role line, row titles, service titles |
| `h2` | `calc(clamp(3.25em, 5vw, 4.5em) * .75)` | 39 | 54 | 64.1 | 1.065 | margin-bottom .66em |
| `h3` | `clamp(2.66em, 4.65vw, 5.32em)` | 42.6 | 67 | 89.3 | 1.065 | rarely used |
| `h1` (page titles) | `calc(clamp(3.25em, 7vw, 8em) * .875)` | 45.5 | 88.2 | 117.6 | 1.065 | each line is a `display:block` span |
| Footer `h2` ("Let's work together") | same as `h1` | 45.5 | 88.2 | 117.6 | 1.065 | |
| Case-study `h1`, next-case `h2` | `clamp(3.25em, 7vw, 8em)` | 52 | 100.8 | 134.4 | 1.065 | |
| Home "Recent work" row titles | `calc(clamp(3.25em, 7vw, 8em) * .75)` | hidden | 75.6 | 100.8 | 1 | desktop only (>1024 px) |
| Menu overlay links | `calc(clamp(3.25em, 5vw, 4em) * .875)` | 45.5 | 60.5 | 66.5 | 1.4 | 3em / 1.25 when viewport height <= 680 px |
| Preloader word | `h2` size (Japanese variant x .65) | 39 | 54 | 64.1 | | white on `#141517` |
| **Giant name marquee** | `max(9em, 15vw)` | 144 | 216 | 288 | 1 | white, `white-space: nowrap`, home hero only |
| Form label / input | `1.33em` (1.15em <=720) | 18.4 | 23 | 25.3 | | |
| Bottom-footer text, social links | `.85em` (1em <=720) | 16 | 14.7 | 16.2 | | |
| Count superscript (`.count-nr`) | `.7em`, opacity .6, absolutely positioned up-right of the label | | | | | "More work 11", "Design 7" |

The giant marquee name appears **only** in the home hero, sitting across the lower chest of the portrait, 15vh above the hero's bottom edge. [CSS][SHOT]

### 2.3 Spacing scale [CSS]

Three variables drive almost all spacing. Everything else is a multiple or fraction of them.

| Token | Rule | 390x844 | 1440x900 | 1920x1080 |
|---|---|---|---|---|
| `--section-padding` (vertical rhythm) | `clamp(5em, 21vh, 12em)`; `12vh` at <=720; `max(2.5em, 12vh)` at <=540 | 101 px | 189 px | 227 px |
| `--container-padding` (page gutter) | `clamp(2.5em, 8vw, 8em)`; `6vw` at <=1200; `clamp(1.25em, 4vw, 2.5em)` at <=540 | 20 px | 115 px | 152 px |
| `--gap-padding` (component gap) | `clamp(1.5em, 4vw, 2.5em)` | 24 px | 43 px | 47.5 px |

Fractions actually used: section x 1.33, 1, .75, .66, .5, 1/3, 1/3.5, 1/4, 1/5, 1/6; container x 3, 2, 1.5, 1, .96, .75, .5, .25, .1; gap x 2, 1.5, 1.25, 1, .75, 1/1.33, 1/1.5, .5, 1/3, .25.

Containers:

| Class | Side padding | Content width at 1440 | Used for |
|---|---|---|---|
| `.container` | 1x container padding, `max-width: 100em` (1728 px at 1440, 1900 px at 1920) | 1210 px | Lists, images |
| `.container.medium` | 2x container padding | 979 px | Page titles, intro text, footer CTA, case meta row |
| `.container.small` | 3x | 749 px | Narrow text |
| `.container.large` | 1x gap padding | 1354 px | Near-full-bleed |
| `.container.no-padding` | 0 | 1440 px | Bottom footer bar |

At <=540 px `medium` and `small` collapse to the normal gutter (20 px). [CSS]

Grid: there is no CSS grid. Rows are `display:flex; flex-wrap:wrap` with columns given explicit percentage widths per section (listed in section 3). [CSS]

Breakpoints in use: 1200, 1024, 1000, 900, 840, 720, 620, 540, 460, 450, 390, 380 px, plus `max-height: 680px` for the menu. The important ones are **1024** (list view disappears, tiles take over; Locomotive container goes back to normal flow), **720** (columns stack, section padding switches to 12vh) and **540** (small gutter, top nav links replaced by "Menu", magnetic and cursor-follow effects off). [CSS][JS]

### 2.4 Shape, borders, effects [CSS]

- Radii: pill buttons `2.125em` (half of the 4.25em height); circles `50%`; images, tiles and form fields are square (0). Only device screens get radii (`5px 5px 0 0` laptop, `10%/5%` phone, `2.5%/4%` tablet).
- Borders: always 1 px hairlines. Pills use `box-shadow: inset 0 0 0 1px var(--color-border)` instead of `border`. Dividers are `.stripe` elements, 1 px tall.
- No drop shadows anywhere. The one gradient is a 0.75-opacity fade at the top of the footer.
- Selection: blue background, white text.
- Many elements carry `rotate(0.001deg)` and `will-change: transform` purely to force smooth sub-pixel GPU rendering.

---

## 3. Page-by-page structure

Light/dark sequence at a glance:

| Page | Sequence top to bottom |
|---|---|
| Home | grey photo hero (white text) -> white -> white -> curved edge -> dark footer |
| Work | white -> white -> white -> curved edge -> dark footer |
| Case study | white (or dark, per project) header -> project-coloured device blocks -> full-bleed media -> curved edge -> dark "next case" footer |
| About | white, tinting to light grey `#E9EAEB` as you scroll -> light grey services -> white -> curved edge -> dark footer |
| Contact | dark throughout, no curved edge, no CTA block |

### 3.1 Home (`/`)

**Section 1: hero** `header.home-header.theme-dark` [CSS][HTML][SHOT 01, 02]

- Height `min-height: 115vh` (more than one screen, so the image is still scrolling off as the next section arrives). Mobile: 110vh. Background `#999D9E`, `overflow: hidden`.
- **Portrait**: a single JPG shot on a plain grey studio backdrop. The `<img>` is `height: 100%; width: auto`, absolutely centred (`left: 50%; translateX(-50%)`), inside a wrapper that is `top: -10%; height: 110%` and whose background is the same grey as the photo backdrop. That colour match is what makes a centred, narrower photo read as a full-bleed image at any viewport width. Parallax `data-scroll-speed="-3"`.
- **Top bar** (absolute, over the photo): left "(c) Code by Dennis", right "Work / About / Contact". White text. Padding `gap/2` (about 22 px at 1440).
- **"Located in the Netherlands" pill**: left edge, vertically centred (`top: 50%` of a 100vh layer). Detail in section 4.2.
- **Role text block**: right-aligned column (`justify-content: flex-end`) inside the normal container, `h4` on two lines ("Freelance" / "Designer & Developer"), line-height 1.4, white. A small down-right arrow (width `clamp(1.1em, 1.3vw, 1.25em)`, about 19-24 px) sits 12.5vh above it. Block is vertically centred, then pushed up by `padding-bottom: 15vh`.
- **Name marquee**: absolute, `bottom: 15vh`, full width, padding-bottom `gap x 1.25`. Text "Name Surname" followed by a long dash spacer (`padding: 0 3vw`), duplicated so it loops. Detail in section 4.3.
- Mobile (<=720): content aligns to the bottom, role text moves left, marquee sits at 33% from the bottom, the pill collapses to just a 6em globe tab on the right edge at the bottom of the first screen, nav links collapse to a single "Menu" link. [CSS][SHOT 07]

**Section 2: intro** `section.home-intro` (white) [CSS][HTML]

- `.container.medium`, two columns: 70% (padding-right gap) and 30% (padding-left gap).
- Left: one `h4` statement of about 24 words, revealed word by word.
- Right: a short paragraph (`max-width: 14em`, padding-top .5em, margin-bottom 6em), then a dark round magnetic button "About me" positioned absolutely at `top: 80%` of the column, with its own parallax (`data-scroll-speed="2"`).
- Padding: top 1x section, bottom .66x section.
- Mobile: stacked; button hangs off the bottom right (`translate(-20%, 50%)`). [SHOT 07]

**Section 3: "Recent work" list** `section.work-grid.large-work-grid` (desktop >1024 only) [CSS][HTML]

- Label row: `h5` "RECENT WORK", indented by 1x container padding.
- 4 rows. Each row = hairline on top + a link that is a flex row: column 1 (70%, padding-left 1x container padding) holds the project name at 75.6 px (1440); column 2 (30%) holds the discipline in body size. **No year and no location on the home list**; those only appear on /work. Row padding `section/3.5` top and `section/3` bottom (54 / 63 px at 1440x900). A closing hairline after the last row.
- Hover behaviour: section 4.5.
- At <=1024 px this list is `display:none` and a 2-up tile grid (`.work-tiles-home`) shows instead, limited to the first 2 projects. [CSS][SHOT 07]

**Section 4: centred button** "More work" with superscript count; outlined pill, centred, padding-top `section/2`. [CSS][SHOT 07]

**Section 5: curved edge + footer** (section 4.9).

### 3.2 Work (`/work`) [SHOT 03, 08]

1. **Header** `.default-header`: padding-top 1.33x section, bottom .66x section (1.95x / .75x at <=720). `h1` in `.container.medium`, two lines. Top bar in dark text with a small dot under the active link.
2. **Filter row** `.work-filters`: pulled up by `margin-top: -.25x section`, padding-bottom `section/2`. Left: three pills "All", "Design 7", "Development 11" (0.5em apart). Right: two 4.25em circular icon buttons (list / grid). Active pill is filled dark with white text. The view toggle is hidden at <=1024 px.
3. **List view** (default) `.small-work-grid`:
   - Column header row of `h5` labels: CLIENT / LOCATION / SERVICES / YEAR.
   - Column widths **44% / 20% / 22% / 14%**. First column has padding-left 1x container padding; last column is right-aligned with padding-right 1x container padding. Hairlines span the full container, so they run wider than the text (visible in the screenshot: lines start at x=115, text at x=230).
   - Row: padding `2em 0`, client name in `h4` (33 px at 1440, line-height 1), other cells body size with `padding-top: .25em` to sit on the name's baseline. Row height about 109 px at 1440.
   - 11 rows on the live page.
4. **Grid view** `.work-tiles`: container padding .75x; 2 columns (50% each), 1 column at <=620 px. Each tile: square image area (`padding-top: 100%`, background `#E9EAEB`, image as a lazy-loaded cover background), gap, name in `h4`, hairline, then discipline (70%) and year (30%, right-aligned). Tile bottom padding 1x section. Image scales to 1.025 on hover over .5s.
5. **"Archive 66"** dark filled pill, centred.
6. Curved edge + footer.

### 3.3 Case study (`/work/twice`) [SHOT 04][CSS][HTML]

1. **Title**: default header with `padding-bottom: 0`; `h1` at the larger 100.8 px (1440). Optional one-line sub-paragraph at opacity .5.
2. **Meta row** `.case-intro` in `.container.medium`: three equal columns (`calc(33.333% - gap)` wide, `gap x 1.5` apart). Each: `h5` label, hairline (margin `1.75em 0 1.5em`), value in body text. Labels on the live page: ROLE / SERVICES, CREDITS, LOCATION & YEAR. Padding top `section/1.75`, bottom `section/1.25`. Stacks at <=720.
3. **Hero image** `.case-intro-image`: normal container; frame with `padding-top: 60%` (80% <=1000, 100% and full-bleed <=720), `overflow: hidden`; the image inside is 120% tall offset -10% for parallax. A blue round "Live site" button with an up-right arrow overlaps the frame's top-right corner (`top:0; right:0; translate(-50%, -50%)`), with parallax speed 2.
4. **Page-builder blocks** (each a section with optional bottom padding of 1x section, and a per-block background colour):
   - **Device block**: a laptop PNG frame (transparent screen) overlaid on a muted auto-playing video or image. Frame aspect `padding-top: 56.8%`; screen area 79.5% wide at `top: 45.3%`. Variants in the CSS for another laptop, a desktop display, a tablet, and "no device".
   - **No-device block**: plain screenshot/video in the container, 62.5% aspect.
   - **Full-width block**: edge to edge, 66% aspect (100% at <=540), parallax speed -3, optional centred `h2` overlay on a dark overlay.
   - **Mobile devices block**: 1, 2 or 3 phone screens in columns (33.333% each for 3; device 68% of its column; screen aspect 216%, radius `10%/5%`); outer two columns drift in opposite directions (speeds 1 and -1).
   - Videos play only while in view (section 5).
5. **Next-case footer** (dark): centred small "Next case" label, centred `h2` with the next project's name at 100.8 px, a thumbnail of it peeking up from behind the hairline (`width: clamp(10em, 27.5vw, 25em) x .9`, mostly hidden, slides up on hover while the title fades to .25), hairline, centred outlined pill "All work 11", then the standard bottom footer bar. The whole block is one link to the next case.

### 3.4 About (`/about`) [SHOT 05][CSS][HTML]

1. **Header**: `h1` two lines.
2. **Line + globe**: a hairline across the medium container with a 172.8 px (1440) blue circle containing an animated wireframe globe, sitting on the line near its right end (`translate(-50%, -50%)` from the right edge).
3. **Intro + image** `.about-image`: columns 35% / 65%. Left: a small arrow hanging in the gutter, a short paragraph, and a faded "Always exploring..." line with three dots that blink in sequence. Right: portrait-format image frame (`padding-top: 135%`), image 105% tall with parallax speed -2. Stacks at <=840.
4. **Services** `.about-services` (background `#E9EAEB`): `h2` "I can help you with ..." (animated dots), then **three numbered columns** at 33.333% with a gutter of `container/1.5`. Each: number `h5` ("01", "02", "03", .8em), hairline (margin-bottom 2em), `h4` title, paragraph. The third title has a small four-point star icon before it. On mobile the numbers are hidden and columns stack.
5. **Awwwards block** `.about-awwwards` (white): 50/50 split, vertically centred. Left: image frame 125% aspect. Right: a 6em circular rotating-text badge, `h2`, paragraph.
6. Curved edge + footer.

Note: there is **no multi-row awards list** on this page. The only awards content is the single "Awwwards judge" block. If you want an awards/credentials list, the natural pattern to reuse is the /work list row (name / issuer / year with hairlines). [HTML][INFER]

### 3.5 Contact (`/contact`) [SHOT 06][CSS][HTML]

- Entire page `#1C1D20`, white text.
- Header row: columns 73% / 27%. Left `h1` "Let's start a / project together". Right: 6.5vw circular avatar and a small down-right arrow.
- Second row (padding-top 1x section): same 73% / 27% split. Left = form (section 4.8). Right = three small stacks, each an `h5` label plus a vertical list of 2em-tall lines: CONTACT DETAILS (email, phone), BUSINESS DETAILS (company, registration numbers, location), SOCIALS.
- Footer is only the bottom bar (version / local time / socials); no "Let's work together" block and no curve.
- Mobile: avatar moves inline before the first word of the `h1`, details move above the form, socials list hidden.

### 3.6 Menu overlay and 3.7 footer

See sections 4.4 and 4.9.

---

## 4. Components

### 4.1 Top bar / nav [CSS][HTML][SHOT]

- `position: absolute` at the top of the first section (it scrolls away; it is not sticky). `display:flex; justify-content: space-between`. Padding `gap/2`.
- Text links (`.btn-link`): height 2.75em, horizontal padding `gap/2`, body size. Colour follows the section theme.
- Hover/active indicator: a dot `font-size/2.75` wide (about 6 px) appears centred `.5em` below the link, scaling 0 -> 1 in .3s `cubic-bezier(.7,0,.3,1)`. When the pointer is anywhere over the link group, the active link's dot hides and only the hovered link shows one.
- Left credit link: "(c) Code by Dennis". On hover the (c) rotates 360deg and "Code by" slides out left while the first name slides over to reveal the surname (all .5s, same easing). Disabled <=540.
- Each link is magnetic (strength 20, text 10).
- <=540 px: the three links hide and a "Menu" link with a leading dot shows instead.

### 4.2 "Located in ..." pill with globe [CSS][HTML][SHOT 01, 02]

- A dark `#1C1D20` SVG shape, viewBox 300x121, rendered at `height: 6em` (104 px at 1440, giving 257 px wide): a rectangle flush with the left viewport edge with a fully rounded right end, and a circular hole near the right end showing the hero grey through it.
- Text: three stacked lines, body size, line-height 1.2, white, left padding = gap.
- Globe: a 2em wireframe icon centred in the hole (the hole reads as a lighter grey disc, about 70 px at 1440), white strokes.
- Globe construction (pure CSS, no image): circle outline via inset box-shadow, three "meridian" ellipses whose box-shadow and width animate so they sweep sideways (`2.7s linear infinite`, offsets -1.8s / -.9s / 0), one horizontal ellipse and one horizontal line for latitudes. The whole globe rocks +-15deg (`5.4s cubic-bezier(.35,0,.65,1) infinite`) and additionally rotates 90deg scrubbed to page scroll.
- <=720 px: text and shape hidden; only the globe remains as a 6em tab on the right.

### 4.3 Hero portrait and name marquee [CSS][JS][SHOT]

- Portrait treatment as in 3.1. No filter, no blend mode, no gradient overlay; contrast for the white text comes from the dark sweater and mid-grey backdrop.
- Marquee: two identical `h1` copies in a flex row; a GSAP timeline moves both `xPercent: -100` over **18 s**, `ease: none`, infinite. A ScrollTrigger watches scroll direction and tweens the timeline's `timeScale` to +1 or -1, so the text reverses direction when the user scrolls the other way. On top of that the wrapper has Locomotive `data-scroll-direction="horizontal" data-scroll-speed="4"`, so scrolling also pushes it sideways.
- `pointer-events: none`, `user-select: none`.

### 4.4 Buttons [CSS][JS]

Shared anatomy: `.btn > .btn-click.magnetic > (.btn-fill + .btn-text > .btn-text-inner)`.

| Variant | Size | Resting | Hover |
|---|---|---|---|
| Pill, outlined (`.btn-normal`) | height 4.25em (73 px at 1440), padding `0 2.5em`, radius 2.125em | transparent, 1 px inset outline (dark or light variant), dark or white text | fill rises to cover, text turns white |
| Pill, filled (`.btn-normal.btn-dark` or `.active`) | same | `#1C1D20`, white text | blue fill rises |
| Icon circle (`.btn-icon`) | 4.25em x 4.25em | as pill | as pill |
| Round CTA (`.btn-round`) | `clamp(9em, 12vw, 11em)`: 144 / 173 / 209 px at 390 / 1440 / 1920 | on light: `#1C1D20` with white label; on dark: `#455CE9` | on light: fill `#455CE9`; on dark: fill `#334BD3` |
| Hamburger (`.btn-hamburger`) | `clamp(4em, 5.5vw, 5em)`: 64 / 79 / 95 px | `#1C1D20`, 1 px light inset outline, two 1 px white bars (28% wide) | blue fill; active state: blue background, bars cross to an X |
| Text link (`.btn-link`) | height 2.75em | text only | dot appears below |
| External text link (`.btn-link-external`) | height 2.25em | text only | 1 px underline scales in from the centre |

**Fill hover** [CSS][JS]: `.btn-fill` is an ellipse 150% wide and 200% tall, radius 50%, parked above the button at `translateY(-76%)`. On mouseenter GSAP sets it to `y: 76%` and animates to `0%` in **.6s Power2.inOut** (it rises from below with a curved leading edge); on mouseleave it continues upward to `-76%` in .6s. Label colour tweens `#1C1D20 -> #FFFFFF` in .3s (Power3.in), and back with a .3s delay.

**Magnetic effect** [JS]: on mousemove over any `.magnetic` element (only when viewport > 540 px), the element moves by `((pointerX - left) / width - 0.5) x strength` px on each axis, and its text by the same formula with a smaller `strength-text`, both over **1.5s Power4.out**. On mouseleave both return to 0 over **1.5s Elastic.out**. Strength values used: round CTAs 100 / text 50; hamburger 50 / 25; pills 25 / 15; menu links 24 / 12; nav and social links 20 / 10.

### 4.5 "Recent work" rows and the image-follow cursor [CSS][JS]

Row hover (pure CSS, .3s `cubic-bezier(.7,0,.3,1)`):

- Title shifts left by `container-padding x .1` (about 11 px at 1440); the meta text shifts right by the same amount.
- The hovered row fades to **opacity .33** (the hovered row dims, the others stay at 1).
- Disabled at <=1000 px.

Cursor follower: three `position: fixed`, `pointer-events: none` elements inside `<main>`:

| Element | Resting | Active (pointer over any row link) | Follow lag |
|---|---|---|---|
| Image window (`.mouse-pos-list-image`) | width 0 | square, `clamp(10em, 27.5vw, 25em)` = 396 px at 1440, 475 px at 1920, no radius, centred on the pointer (`translate(-50%, -52%)`) | position += (target - position) / 12 per tick |
| Blue circle (`.mouse-pos-list-btn`) | 0 x 0 | `clamp(3.75em, 5.5vw, 5em)` = 79 px at 1440, `#455CE9` | / 7 |
| Label (`.mouse-pos-list-span`) | font-size 0 | "View", white, body size | / 6 |

- Open: width/height transition **.4s `cubic-bezier(.34,1,.64,1)`**; close: .4s `cubic-bezier(.36,0,.66,0)`.
- The follow loop is a GSAP ticker at about 120 Hz (`duration 0.00833s, repeat -1`) setting `left`/`top`. The different divisors make the image trail furthest and the label least, which gives the layered, elastic feel.
- Image switching: all project thumbnails are stacked vertically in one strip inside the square window. Entering row *i* of *n* animates the strip to `y: -(i x 100 / n)%` over **.6s Power2.inOut**, so thumbnails slide vertically like a reel as the pointer moves down the list.
- On the grid view, archive rows and the next-case block, the circle grows to 1.66x and the label gains a small arrow. On mousedown it grows further (1.4x, or 2x in the big state).
- Hidden entirely at <=540 px.

### 4.6 Work filters and list/grid toggle [JS][CSS]

- Clicking a filter: all items get `.tile-fade-out` (opacity 0 in .25s); scrolling is paused; after 300 ms the `visible` class is reassigned (`li.design` / `li.development` / all) and the page scrolls to top over 700 ms with easing `[0.7, 0, 0.35, 1]`; items return with a 5em upward slide over 1s `cubic-bezier(.16,1,.3,1)` and opacity .3s ease-in delayed .4s; scroll resumes at 700 ms.
- Filtering is by CSS class on each `li` (`design`, `development`, `interaction`); hidden list rows use `max-height: 0`, hidden tiles `width/height: 0`.
- Toggle: the same fade on the two containers (`.grid-rows-part` / `.grid-columns-part`), choice stored in cookie `view` (`rows` or `columns`, 14 days) and reapplied on each page entry.

### 4.7 Slide-in menu button and menu overlay [CSS][JS] (not seen in any screenshot)

- **Hamburger**: `position: fixed`, top and right = `gap/1.5` (about 29 px at 1440), z-index 105. Starts at `scale(0)`. A ScrollTrigger with `start: 'top -30%'` adds `main.scrolled` once the page has scrolled 30% of a viewport; it then scales to 1 with an overshoot (**.4s `cubic-bezier(.34,1.5,.64,1)`**) and scales back out with `cubic-bezier(.36,0,.66,0)` on return. Near the footer its outline fades out (scrubbed).
- **Open**: clicking it (or the mobile "Menu" link) adds `nav-active` to `<main>` and stops scrolling. Escape, clicking the backdrop, or clicking again closes it.
- **Panel** `.fixed-nav`: fixed to the right, full height, `#1C1D20`, width set by content plus padding `15vh 7.5vw 10vh` (100% wide at <=540). Slides from `translateX(calc(100% + 6vw))` to 0 in **.8s `cubic-bezier(.7,0,.2,1)`**.
- **Curved leading edge**: a 6vw-wide strip on the panel's left containing a huge dark ellipse (775% wide, 150% tall). The strip's width animates 6vw -> 0 over .85s as the panel arrives, so the edge is bulged while moving and flat at rest (20vw on mobile).
- **Backdrop**: a left-to-right black gradient overlay fading to opacity .35 in .8s.
- **Content**: `h5` "NAVIGATION", hairline, then Home / Work / About / Contact stacked at about 60 px (1440). Items start offset `translateX(15vw)` and slide in with .03s staggers. A white dot marks the active/hovered item to its left. Bottom: `h5` "SOCIALS" and four external links in a row.

### 4.8 Contact form [CSS][HTML][SHOT 06]

- Five rows: name, email, organisation, services, message (textarea). Each row is a block with `font-size: 1.33em`, `border-bottom: 1px solid rgba(255,255,255,.2)` (first row also has a top border), `padding: 0 2.75em` (so the fields are indented and the index sits in the left padding).
- Index number ("01"-"05"): `h5`, absolute at `left: 0; top: 3.4em`, opacity .33.
- Label is the visible question (white, padding-top 1.66em). Field below it: transparent background, no border, no radius, `padding: 1em 0 2em`, white text; placeholder is an example answer at opacity .33.
- When a field has content its row gets `.not-empty` and the label dims to .33. [JS]
- No focus ring is defined (outline removed). A rebuild should add a visible focus style. [INFER]
- Submit: blue round CTA "Send it!" floating over the last hairline at the right (`float: right; translate(-20%, -60%)`), magnetic, parallax speed 2. The actual `<input type=submit>` is a transparent layer covering the circle.
- Errors: small red text with a red dot at the row's left; success in green.
- Custom checkbox/radio styles exist in the stylesheet (0.85em square or circle, 1 px light border, blue when checked) but are not used on the live form.

### 4.9 Footer [CSS][HTML][JS][SHOT 03]

Three layers:

1. **Curved edge** `.footer-rounded-div`: a zero-height wrapper holding a 10vh-tall clip (`7.5vh` <=720) with a 150%-wide, 750%-tall white ellipse positioned so only its bottom arc shows. It makes the white content end in a convex curve over the dark footer. Its height is scrubbed 10vh -> 0 as the footer scrolls into place, so the curve flattens.
2. **CTA block** `footer.footer` on `#1C1D20`, inside a `#141517` wrapper, with Locomotive `data-scroll-speed="-4" data-scroll-position="bottom"` so the footer appears to be uncovered from underneath the page rather than scrolling in with it:
   - Row 1: `h2` at page-title size, two lines, first line preceded by an inline circular avatar (`.85em`). A small arrow at the far right, bottom-aligned, which rotates 15deg -> 0 during the reveal. Padding-bottom `section/2`.
   - Row 2: hairline, with the blue round CTA "Get in touch" overlapping it at the right (`right: 0; translate(-50%, -50%)`), which also drifts horizontally with scroll (speed -1). Padding-bottom `section x .475`.
   - Row 3: two outlined pills side by side (email, phone), .5em apart; full-width and stacked <=720.
3. **Bottom bar** `.bottom-footer`: padding `section/1.3` top, about `gap` sides. Left: two small stacks, "VERSION" + "2022 (c) Edition" and "LOCAL TIME" + live clock. Right: "SOCIALS" + four external text links in a row. Text .85em. On mobile: socials first, hairline, then version and time on one row. [SHOT]

Local time [JS]: `Intl.DateTimeFormat([], { timeZone: 'Europe/Amsterdam', timeZoneName: 'short', hour: '2-digit', hour12: true, minute: 'numeric' })`, refreshed every second, uppercased in CSS (renders like "10:06 AM GMT+1").

---

## 5. Motion and interaction (all from source; none of this was observed)

Shared CSS easing: `cubic-bezier(.7, 0, .3, 1)` at four durations: fast .3s, primary .5s, smooth .7s, slow .9s. [CSS]

### 5.1 Preloader, first visit to home [JS `initLoaderHome`][CSS]

Full-screen `#141517` layer, z-index 800, with one centred white word preceded by a small white dot. Words in the markup: Hello, Bonjour, स्वागत हे, Ciao, Olá, おい, Hallå, Guten tag, Hallo (nine words; the Japanese one is set at .65x size). After them the markup lists every page and project name, used as the transition word.

| Step | What | Duration / ease |
|---|---|---|
| 0 | Scroll locked, cursor `wait`, page content pre-offset `y: 50vh` (10vh <=540) | |
| 1 | Word container fades in, 50 px above centre | .8s Power4.out, after .5s delay |
| 2 | Words hard-swap one after another (each shown for .15s, .01s switch, no cross-fade), starting .4s before step 1 ends | 8 swaps x .15s |
| 3 | Last word shown | .15s hold, then .2s delay |
| 4 | Screen slides up, `top: 0 -> -100%` | .8s Power4.inOut |
| 5 | At the same time a curved bottom edge (10vh ellipse clip, 5vh on mobile) flattens to 0, and the word fades out | 1s Power4.inOut; .3s linear |
| 6 | Page content (`.once-in` elements) rises from 50vh to 0 with stagger .07 | 1.5s Expo.out |
| 7 | Scroll unlocked | |

Total about 3.5-4 s [INFER from the timeline]. On a first visit to any other page the multilingual sequence is skipped: the screen shows the page name and lifts after .5s (`initLoader`, content rise 1s, stagger .05).

### 5.2 Page transitions [JS: Barba `default` transition]

1. Leave: the dark screen rises from below (`top: 100% -> 0`) in **.5s Power4.in**, with a convex top edge growing to 10vh over .4s. Old page removed after 495 ms.
2. The destination page's name (or project name) fades in at centre, moving up 50 px: .8s Power4.out.
3. The screen continues upward (`top -> -100%`) in **.8s Power3.inOut**; word fades .6s; bottom curve flattens .85s Power3.inOut.
4. New page content rises from 50vh (20vh mobile): **1s Expo.out**, stagger .05, delay .8.
5. On each transition: all ScrollTriggers killed, Locomotive destroyed and re-created, all init functions re-run, window scrolled to top.

### 5.3 Smooth scroll and parallax [JS][HTML]

- Locomotive Scroll with `smooth: true`, default inertia. ScrollTrigger is proxied to it. On touch devices and at <=1024 px the container returns to normal flow and native scrolling (CSS `main.touch`).
- Parallax is declared per element with `data-scroll-speed`:

| Element | Speed |
|---|---|
| Home portrait | -3 |
| Hero arrow | 1 |
| Name marquee wrapper | 4, horizontal |
| "About me" round button; "Live site" button; "Send it!" button | 2 |
| Footer block | -4, position bottom |
| Footer "Get in touch" button | -1, horizontal |
| About intro paragraphs | -1 |
| About image | -2 |
| Awwwards image | -1 |
| Case full-width media | -3 |
| Case phone columns | 1 and -1 |
| Next-case thumbnail | 2.5 |

### 5.4 Scroll-triggered reveals [JS]

| Effect | Target | Values |
|---|---|---|
| Text reveal | `.span-lines.animate` (home intro statement). Despite the name it splits into **words**, each wrapped in an `overflow:hidden` span | from `y: 100%`, 1s `power3.out`, stagger .01; replays each time it re-enters |
| Fade up | `.fade-in.animate` | from `y: 2em, opacity: 0`, 1.75s `expo.out` |
| Curved footer edge | `.footer-rounded-div .rounded-div-wrap` | height -> 0, scrubbed over the footer's entry |
| Section tint | About header, globe line, image and services sections | `#FFFFFF -> #E9EAEB`, scrubbed |
| Rotations (scrubbed) | hero arrow 90deg, globe 90deg, about arrow 60deg, footer arrow 15deg -> 0, Awwwards ring -90deg | linear |
| Hamburger appearance | see 4.7 | |
| Video play/pause | `.playpauze video` | play when within 20% of the viewport, pause outside |

### 5.5 Other

- Marquee: 4.3. Magnetic hover and button fill: 4.4. Cursor follower: 4.5. Menu: 4.7.
- Blinking dots ("...", `2s linear infinite`, staggered at 20% / 35% / 50% of the cycle). [CSS]
- Globe ball on the about page: on hover a colour overlay pulses blue -> `#ff4444` -> blue (6s loop, 1s fade-in). [CSS]
- No `prefers-reduced-motion` handling exists in the source. A rebuild should add it. [INFER]

---

## 6. Essential versus decorative [INFER, based on the above]

**Essential to the impact (keep):**

1. One typeface, one weight, large confident sizes, generous whitespace (189-227 px between sections).
2. A near-monochrome palette (`#1C1D20`, white, one grey) with a single saturated blue reserved for calls to action.
3. The hero composition: portrait colour-matched to its background, giant slow-moving name across it, small role line, small location pill.
4. Circular, magnetic buttons that overlap hairlines. These are the site's signature shape.
5. The list-row pattern (big name, small meta, hairlines) as the main way of presenting work.
6. Curved section edges on the preloader, page transition, menu panel and footer. The same motif repeated four times ties the motion together.
7. Smooth, slightly weighted scrolling with a handful of parallax elements.
8. The dark footer CTA with avatar, round button and live local time.

**Decorative (safe to simplify or drop):**

- Multilingual hello sequence (a single word or name works).
- Animated CSS globe (a static icon reads the same).
- Scroll-linked arrow rotations, the About background tint, blinking dots.
- Credit-link hover animation, "Version" label, list/grid cookie.
- Laptop/phone device frames in case studies.
- Horizontal drift on the footer button.

---

## 7. What breaks with ONE portrait and mostly text-based projects [INFER]

The reference site uses four different photos of the owner (hero, about intro, Awwwards block, avatar is a crop of the hero) and every project has a thumbnail plus videos.

| Component | Dependency | What breaks | Suggested substitute |
|---|---|---|---|
| Home hero | One strong portrait on a plain backdrop | Nothing, provided the photo has (or is given) a flat background and the section colour is sampled from it. A busy background breaks the full-bleed illusion and white-text legibility. | Cut out the subject or flatten the backdrop; set the section colour to match. |
| Footer + contact avatar | Same portrait, circular crop | Nothing | Reuse the crop. |
| About intro image (65% column, tall) | A second photo | Empty column | Drop the image and run the intro as a wide statement, or use a typographic block (key facts, large numerals), or a non-portrait image (workspace, sketch). Reusing the hero portrait again at this size looks repetitive. |
| About 50/50 awards block | A third photo | Empty half | Replace with a full-width credentials list in the work-row style. |
| **Hover image-follow cursor** | A thumbnail per project | The effect has nothing to show; an empty square following the pointer looks broken. | Keep the blue "View" circle only, or fill the square with a generated cover per project: solid project colour + project name or a large index number. |
| **Work grid (tile) view** | Square image per project | Rows of grey boxes | Remove the toggle and ship list view only, or use typographic/colour tiles. Note the site already shows tiles instead of the list at <=1024 px, so mobile needs a text-first list design of its own (the CSS has one: `.tiny-work-grid`, used for the archive, which stacks name over meta with a small arrow chip). |
| Home mobile "Recent work" | Tiles with images | Same | Use the stacked text list on mobile. |
| Case study hero image + device blocks | Screenshots and screen recordings | Page is empty below the meta row | Build case studies from text blocks: problem / approach / outcome, large pull-quotes at `h2`/`h3` size, numbered columns (the services pattern), metric call-outs, and at most one diagram. Keep the meta row and the next-case block. |
| Next-case block | Thumbnail peeking behind the line | Minor: missing peek image | Omit the thumbnail; title + label + button still work. |
| Filters by Design / Development | Enough projects per category | Thin lists look sparse | Filter only if there are roughly 8+ items. |
| Preloader/transition | None | Nothing | |

Net: the hero, navigation, buttons, list rows, services columns, contact form, footer and all motion survive intact. The parts that need redesign are the image-follow hover, the tile grid, and the case-study body.

---

## 8. Build notes for an original implementation [INFER]

- Tokens: copy the three spacing clamps and the type clamps from section 2; set colours as CSS variables; keep a single font weight.
- Smooth scroll: Lenis + GSAP ScrollTrigger; implement parallax as scrubbed `yPercent` tweens.
- Page transitions: any router with enter/leave hooks (Barba, Astro view transitions, Next.js with a transition layer). The overlay is one fixed div plus two ellipse clips.
- Curved edge: `clip-path: ellipse()` or an SVG path is simpler than the oversized-ellipse trick.
- Magnetic buttons: about 20 lines with `gsap.quickTo`.
- Accessibility gaps to fix rather than copy: no visible focus styles, `maximum-scale=1` in the viewport meta (blocks zoom), no reduced-motion fallback, hover-only affordances, low-contrast `.33` opacity text, the menu is not a focus-trapped dialog.
- Performance: the hero photo is a JPG `<img>`; thumbnails are lazy CSS backgrounds; videos use `preload="metadata"` and play only in view.

---

## 9. Verification limits

| Area | Status |
|---|---|
| CSS tokens, type scale, spacing, component dimensions | Read from source in full (styleguide.css, components.css, style-new.css). `normalize.css` and `locomotive-scroll.css` were not read (assumed stock). |
| JS timings and easings | Read from `index-new.js` in full. `locomotive-scroll.min.js` was not read; version is inferred. |
| Home hero desktop 1920 and 1440 | Seen. |
| Home below the hero, desktop | **Not seen.** From CSS/HTML only. |
| /work desktop | Seen in full (1440). Grid view not seen on desktop (seen on mobile). |
| /work/twice desktop | Seen to the second device block (vh inflated). Phone block and next-case footer seen on mobile only. |
| /about desktop | Seen (vh inflated; the page tint is shown in its end state). |
| /contact desktop + mobile | Seen in full. |
| Mobile 390 px | Home, work, case, about, contact captured full-page. Scroll-revealed elements (home intro statement and paragraph) and some lazy images are blank in those captures because the reveal never fired; the footer overlaps oddly for the same reason. |
| 1920 px layouts beyond the home hero | Not captured; values at 1920 are computed from the clamps. |
| Menu overlay, hover states, cursor follower, preloader, transitions, magnetic effect, marquee | **Not seen.** Source only. |
| CMS | Inferred from URL patterns and page copy; no generator tag. |
| Font identity | From `@font-face` file names; the binary files were not inspected. |
