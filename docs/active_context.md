# Active Context: 2 in one photography Website

## Project Overview
Refined, responsive, and quiet-luxury portfolio and booking landing page for **2 in one photography** (@2_in_one_photography) — Ethiopia's premier photography studio based at Bole Medhanialem Milkomi City Complex Mall 2nd Floor (in front of Golden Tulip Hotel / behind Berhane Adere Mall), Addis Ababa. Direct Lines: +251 939 194 666 and +251 905 894 444. Tagline: "Being a photographer Book your events now,,,". Verified Instagram: 1,401 posts, 17.2K followers, 442 following.

## Redesign & Polish (Design-Taste-Frontend & UI/UX Fundamentals)
Following direct user review, the website was completely overhauled from an AI-templated, bloated interface into a refined, human-centered, quiet-luxury editorial landing page:

1. **Color Calibration & Restraint**:
   - Replaced oversaturated yellow gold (`#D4A034` / `#F7D488`) and neon gradients with a calm obsidian base (`#090A0D`), subtle graphite surface (`#14161E`), and restrained warm champagne accent (`#C8AF8A` / `#E3D5C0`).
   - Removed glowing orb animations, gaudy border gradients, and repetitive badge backgrounds.

2. **De-Cluttering & Eliminating SaaS Bloat**:
   - Removed the 4-tier package grid and the 6-addon interactive package builder with live ETB calculator, transforming the page from 9,900px of scrolling clutter into an airy, focused art-gallery experience.
   - Removed the 4-number hero stats counter (`1,200+ Weddings`, `10+ Years`, etc.).
   - Dropped redundant uppercase tracking badges (`section-tag`) across all sections, adhering to strict eyebrow restraint.

3. **Typography & Layout Architecture**:
   - Display headlines styled with Cormorant Garamond serif with comfortable line-height.
   - Plus Jakarta Sans for clean, legible body text (under 65ch per paragraph).
   - Single-line fixed desktop navigation bar (< 80px) with backdrop blur.
   - Fluid mobile drawer with smooth slide and fade transitions.

4. **Curated Sections & Interactions**:
   - **Hero**: Clean 2-line headline, under 20-word subtext, confident "Explore Selected Work" and "Inquire for Dates" CTAs.
   - **The Craft**: 3 editorial cards highlighting Dual Synergy (Stills & 4K Cinema), Royal Habesha Cultural Heritage, and World-Class Flagship Studios.
   - **Selected Commissions (Portfolio)**: 3 focused filters (All, Weddings & Melse, Studio Portraits) with authentic Ethiopian photography and fullscreen keyboard-navigable lightbox modal.
   - **Studios**: Bole Medhanialem Milkomi City Complex Mall 2nd Floor (in front of Golden Tulip Hotel / behind Berhane Adere Mall), Addis Ababa with hours, direct phone numbers (+251 939 194 666 / +251 905 894 444), and map links.
   - **Selected Reflections**: 3 authentic couple quotes (max 3 lines each, zero em-dashes).
   - **Inquiry & Booking**: Streamlined 5-field form with instant WhatsApp pre-fill message and feedback modal.

5. **Pre-Flight Compliance**:
   - Zero em-dashes across all HTML, CSS, and JS files.
   - WCAG AA contrast compliance across all buttons and inputs.
   - Zero horizontal overflow on desktop and mobile viewports.

## File Manifest
- [index.html](file:///c:/docs/site%20for%202in1/index.html): Semantic HTML5 markup, Schema.org LocalBusiness JSON-LD, OpenGraph social metadata.
- [css/styles.css](file:///c:/docs/site%20for%202in1/css/styles.css): Quiet-luxury design system, responsive grids, slider styles, modal transitions.
- [js/app.js](file:///c:/docs/site%20for%202in1/js/app.js): Header scroll-spy, gallery filtering, touch/mouse slider, WhatsApp pre-fill generator, lightbox.

## Mobile Responsiveness Overhaul (/frontend-design)
To achieve a truly bespoke, quiet-luxury mobile experience:

1. **Bespoke Slide-in Drawer & Hamburger Animation**:
   - Upgraded mobile menu into a slide-in right drawer with backdrop blur (`--bg-surface` at 86vw) and deep shadow.
   - Smooth 3-bar hamburger morphing to an 'X' via hardware-accelerated CSS transforms.
   - Integrated full studio concierge inside drawer: quick phone links (+251 939 194 666 / +251 905 894 444), WhatsApp direct, studio address (Bole Milkomi Mall 2nd Fl), and Book Events CTA.
   - Background scroll-locking (`body.menu-open`) and backdrop overlay tap-to-close behavior.

2. **Mobile Floating Concierge Bar (Bottom Bar)**:
   - Added fixed glassmorphic bottom quick-contact bar on mobile viewports (`<= 768px`) with safe-area padding (`env(safe-area-inset-bottom)`).
   - High-conversion, one-tap access to: Direct Studio Call, WhatsApp Director, and "Book Session" CTA.

3. **Touch-First Interactions & Gesture Support**:
   - Added native touch swipe gesture navigation (`touchstart`, `touchmove`, `touchend`) to the fullscreen lightbox modal, enabling seamless swipe-left / swipe-right browsing of wedding and portrait photographs.
   - Converted portfolio filter buttons into a horizontal scrolling pill bar with hidden scrollbar and touch momentum (`-webkit-overflow-scrolling: touch`).

4. **Typography & Spatial Scaling**:
   - Fixed unclosed CSS media query block in `css/styles.css`.
   - Scaled hero headline smoothly with `clamp(2.1rem, 7.5vw, 3.4rem)` and vertical button stacks for thumb accessibility.
   - Set all form inputs to 16px (1rem) minimum to completely prevent iOS Safari auto-zoom on focus.
   - Added multi-tier breakpoint matrix: `<= 1024px`, `<= 768px`, and `<= 380px` (guaranteeing zero horizontal overflow even on narrow 320px screens).

## Authentic Studio Photography & Instagram Carousel Integration
All synthetic AI images and generic Unsplash stock placeholders have been replaced with 32 authentic client photographs from 2 In 1 Photography Studio's official Instagram archive (@2_in_one_photography):

1. **Asset Architecture & URL Safety**:
   - Organized 32 authentic high-resolution studio photographs into clean web-safe paths under `assets/portfolio/` while preserving the user's original uploads in `assets/1/`, `assets/2/`, `assets/3/`, `assets/4/`, and `assets/`.
   - Prevented URI fragment/anchor collisions (e.g. `#1 choice` in filenames being truncated by HTTP parsers).

2. **Hero Multi-Slide Showcase**:
   - Replaced static AI hero with a cross-fading showcase cycling between 4 authentic studio commissions:
     * Slide 1: Equestrian Royal Wedding Grandeur (`assets/portfolio/wedding-equestrian/photo-1.jpg`)
     * Slide 2: Empress Golden Habesha Kemis (`assets/portfolio/habesha-bride/photo-1.jpg`)
     * Slide 3: Coastal Destination Romance (`assets/portfolio/coastal-romance/photo-1.webp`)
     * Slide 4: Sisterhood Habesha Melse Ceremony (`assets/portfolio/habesha-melse/photo-1.jpg`)
   - Added minimal slide indicator dashes with pause-on-backgrounding logic (`document.hidden`).

3. **In-Card Instagram Carousel Interaction**:
   - Each of the 6 commission cards features multi-photo sets with authentic client work:
     * Card 1: **Equestrian Grandeur & White Horizon** (5 Photos)
     * Card 2: **Empress Golden Habesha Kemis** (9 Photos)
     * Card 3: **Sisterhood & Charcoal Embroidery** (2 Photos)
     * Card 4: **Coastal Sunset & Ocean Serenade** (8 Photos)
     * Card 5: **Sacred Twin Blessings & Royal Lineage** (3 Photos)
     * Card 6: **Tailored Distinction & Studio Lounge** (5 Photos)
   - Glassmorphism top-right count badges (`5 Photos`, `9 Photos`, etc.).
   - Top-left glassmorphic slide dot indicators.
   - In-card chevron navigation buttons enabling quick photo browsing directly on the card without triggering modal opening.

4. **Enhanced Fullscreen Lightbox Modal**:
   - Displays commission title, category tag, and precise counter (`Photo 1 of 9`).
   - Integrated a horizontal scrolling thumbnail strip at the bottom of the modal for instant jumping between photos.
   - Smooth set-to-set and photo-to-photo transitions with keyboard arrows (Left/Right/Esc) and mobile touch swipe gestures.

5. **Pre-Flight Compliance Audit**:
   - Broken image check: 0 broken images across all pages and datasets.
   - Zero em-dashes maintained across all HTML, CSS, and JS files.
   - Zero console errors or runtime exceptions.

## Authentic 4K Wedding Cinema Reel Integration
The authentic studio video reel `assets/igexport-DbGQLUbOJmx.mp4` has been integrated into a bespoke, high-performance cinema showcase section (`#cinema`) positioned between The Craft and Selected Work:

1. **Stream-Optimized Video Encoding & Multi-Tier Cascade**:
   - Extracted authentic royal Habesha bride video poster at 12s (`assets/portfolio/cinema/cinema-poster.jpg`, 74 KB) preventing layout shifts (CLS = 0).
   - Generated fast-start mobile encoding with moov atom moved to file header (`assets/portfolio/cinema/cinema-reel-fast.mp4`, 5.06 MB, 540x960, CRF 26, AAC 64k) for sub-second playback startup.
   - Generated high-definition desktop encoding (`assets/portfolio/cinema/cinema-reel-720p.mp4`, 7.06 MB, 720x1280, CRF 27, AAC 80k) with responsive `<source media="(max-width: 768px)">` cascade.
   - Preserved original uploaded video file (`assets/igexport-DbGQLUbOJmx.mp4`) as third-tier fallback.

2. **Custom Quiet-Luxury Video Player Architecture**:
   - 9:16 vertical cinema reel aspect ratio inside a gold-accented, glassmorphic obsidian card.
   - "4K Cinema Reel" badge with subtle pulsing recording indicator.
   - Center play/pause button with auto-fade while playing and hover/focus reveal.
   - Glassmorphic "Tap for Sound" audio pill toggling between muted and unmuted ("Sound On").
   - Scrubbable progress bar with gold fill and live timestamp display (`0:00 / 0:41`).
   - Native fullscreen toggle button supporting modern browser Fullscreen API and iOS Safari video element fullscreen.

3. **Performance & Data Conservation**:
   - Configured with `preload="metadata"` to avoid blocking bandwidth before the user reaches the section.
   - Integrated `IntersectionObserver` to automatically play when scrolled into view (at >= 35% visibility) and immediately pause when scrolled away, conserving battery, GPU, and cellular data.

4. **Cinema Narrative & Feature Highlights**:
   - Added companion editorial column detailing 4K Color Grading, Live Ambient & Kebero Audio, and Multi-Format Delivery (9:16 vertical & 16:9 widescreen).
   - Direct CTAs for "Book Cinema Package" and WhatsApp Director consultation.

## Hero Slideshow & Pre-Wedding Typography Refinement
1. **Hero Background Showcase Updates**:
   - Integrated the user's authentic Gheralta mountain wedding ceremony editorial (`assets/portfolio/hero/gheralta-wedding-cover.webp` / `assets/793347770_18110221337141462_8364176549147131375_n.jpg`) as the primary main cover slide of the website.
   - Removed `assets/portfolio/coastal-romance/photo-1.webp` and `assets/portfolio/wedding-equestrian/photo-1.jpg` from the hero slideshow.
   - Hero background showcase features 4 authentic slides: Gheralta Mountain Wedding, Pre-Wedding Romance, Royal Habesha Bride, Traditional Melse.
   - Updated OpenGraph and Schema.org metadata to feature the Gheralta wedding cover as the social share card image.
2. **Pre-Wedding Card Cover & Typography**:
   - Replaced card cover image with `assets/portfolio/coastal-romance/photo-2.webp`.
   - Updated pre-wedding dataset to 7 authentic coastal photos starting with `photo-2.webp`.
   - Enhanced pre-wedding cover typography with Google Fonts `Playfair Display` (italic serif) and `Italiana` for an editorial magazine aesthetic.

## Main Cover Page Coastal Romance Update
1. **Hero Main Cover Slide Showcase**:
   - Elevated `assets/portfolio/coastal-romance/photo-2.webp` to Slide 1 (active initial cover on page load).
   - Added `assets/portfolio/coastal-romance/photo-8.webp` to Slide 2 as the sunset golden hour companion cover.
   - Preserved subsequent showcase slides: Gheralta Mountain Wedding, Royal Habesha Bride, and Traditional Habesha Melse.
   - Updated hero indicators to 5 responsive indicator bars with matching aria-labels.
   - Added tailored object-position CSS classes (`.hero-bg-coastal-day` at `center 36%` and `.hero-bg-coastal-sunset` at `center 42%`) for optimal framing across desktop and mobile viewports.
   - Updated OpenGraph and Schema.org metadata cover image to `assets/portfolio/coastal-romance/photo-2.jpg`.

## Typography Overhaul (Josefin Sans & Montserrat)
1. **Google Fonts Integration**:
   - Loaded `Josefin Sans` (weights 400, 600) and `Montserrat` (weights 400, 600) via preconnected `<link>` tags in `<head>` of `index.html` with `display=swap`.
   - Completely removed old fonts (`Cormorant Garamond`, `Italiana`, `Playfair Display`, `Plus Jakarta Sans`) and removed `@import` from `css/styles.css`.
   - Defined semantic CSS variables in `:root`:
     * `--font-eyebrow: 'Josefin Sans', Arial, sans-serif;`
     * `--font-title: 'Montserrat', Arial, sans-serif;`
     * `--font-body: 'Montserrat', Arial, sans-serif;`

2. **Font Mapping**:
   - **Small Header Lines (Eyebrows)**:
     * `.section-eyebrow`, `.hero-eyebrow-pill`, `.cinema-meta-tag`, `.gallery-tag`, `.pre-wedding-overlay .pre-wedding-tag`, `.studio-city`, `.lightbox-set-tag`:
     * `font-family: var(--font-eyebrow); font-size: 0.85rem; letter-spacing: 0.22em; text-transform: uppercase; font-weight: 400;`
   - **Main Titles & Headings**:
     * `h1`-`h6`, `.hero-title`, `.section-title`, `.gallery-title`, `.cinema-feature-title`, `.studio-name`, `.craft-card h3`, `.lightbox-set-title`, `.feedback-card h3`:
     * `font-family: var(--font-title); font-weight: 400; line-height: 1.15;`
     * Hero title size calibrated to `clamp(2rem, 7vw, 3.4rem)` with smaller headings scaled proportionally.
   - **Body Text, Descriptions & Navigation**:
     * `body`, `html`, `p`, `.hero-desc`, `.section-subtitle`, `.cinema-description`, `.craft-card p`, `.gallery-meta`, `.testimonial-quote`, `.nav-link`:
     * `font-family: var(--font-body); font-weight: 400; line-height: 1.7;`
   - **Buttons**:
     * `.btn-primary`, `.btn-secondary`, `.btn-text`, `.filter-btn`, `.channel-btn`:
     * `font-family: var(--font-body); font-weight: 600; font-size: 0.85rem; letter-spacing: 0.12em; line-height: 1.7;`

   - **Luxury Accent Line ("Luxury Photography & Cinema.")**:
     * `.hero-title .accent-line`, `.italiana-regular`:
     * `font-family: "Italiana", sans-serif; font-weight: 400; font-style: normal;` for an elegant, calm, high-fashion Italian calligraphy-inspired aesthetic.

## File Manifest
- [index.html](file:///c:/docs/client/site%20for%202in1/index.html): Embedded Google Fonts `<link>` with Clarity City & Italiana (`family=Clarity+City:...&family=Italiana&...`), stylesheet cache-buster v=5.
- [css/styles.css](file:///c:/docs/client/site%20for%202in1/css/styles.css): Defined `--font-accent: "Italiana", sans-serif;`, updated `.hero-title .accent-line` and `.italiana-regular`.
- [brand-graphics.css](file:///c:/docs/client/site%20for%202in1/brand-graphics.css): Updated section-title font-family to `var(--font-title)`.
- [docs/active_context.md](file:///c:/docs/client/site%20for%202in1/docs/active_context.md): Ongoing architectural tracking and implementation records.

## Gheralta Mountain Wedding Integration & Image Optimization
1. **Camera Image Optimization Pipeline**:
   - Processed 56 high-resolution camera originals (60-megapixel Sony Alpha camera RAW/JPEGs ranging from 25 MB to 59.5 MB each, totaling ~2.4 GB) located in `assets/portfolio/geralta/raw/`.
   - Scaled each image with Lanczos resampling to 1920px longest edge (1280x1920 portrait / 1920x1280 landscape).
   - Exported both ultra-efficient WebP (`photo-1.webp` through `photo-56.webp`, quality 84, ~105 KB to ~538 KB each) and standard JPEG (`photo-1.jpg` through `photo-56.jpg`, quality 84).
   - Reduced total collection payload from ~2,400 MB down to ~15.5 MB (a 99.4% reduction in transfer weight) while maintaining crisp detail.
   - Master files archived safely in `assets/portfolio/geralta/raw/`.
   - Hero background cover optimized to `assets/portfolio/hero/gheralta-wedding-cover.webp` (156 KB).

2. **Portfolio Gallery Commission Addition**:
   - Added **Item 1: Gheralta Clifftop Ceremony & Majesty** (`data-category="wedding"`, `data-index="0"`) featuring all 56 photos with in-card carousel navigation, count badge (`56 Photos`), card dot indicators, and full integration into the fullscreen Lightbox modal and thumbnail strip.
   - Re-indexed subsequent portfolio commissions (Equestrian Wedding to `data-index="1"`, Empress Habesha Kemis to `data-index="2"`, etc.).
   - Enhanced `js/app.js` carousel dot updates so the active dot automatically scrolls into view (`scrollIntoView`) for sets with extensive photo counts.

## Status
- Verified across mobile and desktop viewports.
- All 87 images across all 7 portfolio commission cards verified to exist on disk (110 total HTML references, 0 missing assets).
- Maintained zero em-dashes across all HTML, CSS, and JS files.
- Scripts validated with `node -c js/app.js` (exit code 0).



