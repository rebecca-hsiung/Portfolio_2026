# Portfolio Site Handoff — Rebecca Hsiung

## Overview
Three-page portfolio site for Rebecca Hsiung (rh), a product designer based in Toronto. Built with plain HTML & CSS, no frameworks. All files are self-contained single-page HTML documents.

## Files
- `index.html` — Homepage
- `about.html` — About page
- `case-study.html` — Case study template (Meridian project)
- `star1-01.svg` — Starburst/asterisk SVG asset (terracotta, not currently used in pages but available)

---

## Design System

### Typography (2-font system via Google Fonts)
- **Display/Headings:** Instrument Serif (italic for logo)
- **Body/Labels/Everything else:** Instrument Sans (weights: Regular, Medium, Bold)
- Import: `Instrument+Serif:ital@0;1&family=Instrument+Sans:wght@400;500;700`

### Color Palette — "Clay on Bone"
| Token | Value | Usage |
|-------|-------|-------|
| `--bg` | `#f4f2ef` | Page background (warm near-white "Bone") |
| `--img-bg` | `#f0eeeb` | Image/surface backgrounds |
| `--text` | `#19191c` | Primary text |
| `--text-2` | `#62656e` | Secondary text |
| `--text-3` | `#686c75` | Muted/tertiary text |
| `--accent` | `#BB342F` | Red accent |

### Section Headings
- `15px`, font-weight 500, uppercase, `letter-spacing: 1.5px`, muted gray (`--text-3`)
- Consistent across about page (`.section-heading`) and case study (`.cs-section-label`)

---

## Navigation — Bar-to-Pill Scroll Transition

### Structure
```html
<nav>
  <div class="inner">
    <div class="nav-left">
      <a href="index.html" class="nav-name">rh<span class="dot">.</span></a>
    </div>
    <span class="nav-divider"></span>
    <div class="nav-right">
      <ul class="nav-links">
        <li><a href="#work" class="active">Work</a></li>
        <li><a href="about.html">About</a></li>
        <li><a href="mailto:hello@rebeccahsiung.com">Resume</a></li>
      </ul>
    </div>
  </div>
</nav>
```

### Default State (top of page)
- Full-width frosted glass bar, `max-width: 1060px` (aligned to page content)
- Logo "rh." at 2.25rem italic Instrument Serif, left-aligned
- Links right-aligned via `flex: 1` on `.nav-left` and `.nav-right`
- Divider hidden (`height: 0; opacity: 0`)
- Bottom border: `1px solid rgba(0,0,0,0.06)`

### Scrolled State (pill, triggers at 60px scroll)
- `.nav-left` and `.nav-right` collapse to `flex: 0`, causing items to converge to center
- `max-width: 280px`, `border-radius: 100px`, `height: 48px`
- Background: `#fefefe` (near-white), `border: 1px solid rgba(0,0,0,0.05)`, `box-shadow: 0 2px 12px rgba(0,0,0,0.06)`
- Logo shrinks to 1.4rem
- Divider fades in (1px tall, 18px height)
- Nav drops to `top: 14px`
- Pill padding: `0 20px`, gap: `14px`

### Transition Timing
- Collapse (scroll down): `1.8s cubic-bezier(0.22, 1, 0.36, 1)` — smooth deceleration
- Expand (scroll up): `2.2s cubic-bezier(0.25, 1, 0.5, 1)` — slower, gentler return
- Divider: `height 1.4s, opacity 1.2s`

### Hover Effects
- **Logo:** lifts 2px + dot scales 1.6x (`0.3s cubic-bezier(0.16, 1, 0.3, 1)`)
- **Nav links:** lift 2px + color darkens (same timing as logo)
- **Active page:** `font-weight: 500` + terracotta underline (`text-decoration-color: var(--accent)`, `text-underline-offset: 3px`, `text-decoration-thickness: 1.5px`)

### Active Pages
- Homepage: "Work" is active
- About: "About" is active
- Case study: No active link

### Logo Dot
- Absolutely positioned: `position: absolute; top: 0; right: -8px`
- `.nav-name` has `position: relative`
- `font-size: 10px`, terracotta color

### Scroll Script (required on all pages)
```javascript
const nav = document.querySelector('nav');
window.addEventListener('scroll', () => {
  nav.classList.toggle('scrolled', window.scrollY > 60);
}, {passive: true});
```
**IMPORTANT:** Cloudflare's email protection script (`/cdn-cgi/scripts/...`) repeatedly corrupted the scroll listener during development. When deploying, ensure mailto links use plain `mailto:` and no Cloudflare email obfuscation is active, OR place scripts before the closing `</body>` tag without any Cloudflare script tags preceding them.

---

## Homepage

### Hero
- Headline: placeholder "Designing products that feel *inevitable*" (italic word in terracotta)
- Description: placeholder text about product design
- "Currently at" line: DM Sans label + italic Instrument Serif linked company name
- Fade-up animations staggered: h1 (0.1s), desc (0.25s), currently (0.4s)

### Project Cards
- Full-width image (16:9, rounded 18px) + text below, no containers
- Staggered fade-in animations (0.3s, 0.45s, 0.6s)
- **Hover:** image zooms 3% + title turns terracotta + "Read case study" turns terracotta + arrow shifts `translate(2px, -2px)`
- Three placeholder projects (Meridian, Nucleus, Solace)

### Footer
- "© 2026 Rebecca Hsiung" + LinkedIn, Read.cv links
- Terracotta underline hover on links

---

## About Page

### Header
- Photo placeholder (200x250px, rounded 16px) + bio text in 2-column grid
- Headline in Instrument Serif, bio in DM Sans light

### Sections (separated by whitespace, no divider lines)
- **Experience** — timeline with serif role names, grid layout, top/bottom borders on items
- **Rebecca's camera roll** — alternating rhythm photo grid:
  - Row 1: `grid-template-columns: 2fr 1fr` (wide + narrow)
  - Row 2: `grid-template-columns: 1fr 2fr` (narrow + wide)
  - Fixed row height: 200px, 8px gap, 12px border-radius
  - Photo captions: absolute positioned, bottom-left, small text on frosted bg

### Removed
- Skills & Tools section (removed)
- Colophon "This site is set in..." (removed)

---

## Case Study Template

### Hero
- Title + subtitle + metadata grid (Timeline, Role, Team, Status)
- Full-width image placeholder below

### Body Layout
- Sticky sidebar TOC (180px) + content area, 4rem gap
- TOC uses IntersectionObserver to track active section
- Sections: Overview, Problem, Discovery, Design, Launch, Lessons

### Container Styles (Mixed approach)
- **Metrics:** horizontal lines (top/bottom border), no fill background
- **HMW Callout:** terracotta tint background (`rgba(168,90,58,0.05)`) + left border (`2px solid var(--accent)`) + rounded right corners
- **Lessons:** horizontal dividers between items, no cards/fill

### More Work Grid
- 2-column grid at bottom
- Same hover effects as homepage cards (image zoom + terracotta title + terracotta link + arrow shift)
- Uses `.more-card-img` inner div for zoom transform

---

## Content That Needs Replacing

### Homepage
- [ ] Headline (currently "Designing products that feel inevitable")
- [ ] Hero description
- [ ] "Currently at" company name and link
- [ ] Three project cards: titles, descriptions, tags, images, links
- [ ] Project placeholder visuals → real screenshots/images

### About Page
- [ ] Photo placeholder → real headshot
- [ ] Bio headline and paragraphs
- [ ] Experience entries (roles, companies, years)
- [ ] Camera roll photos (4 photos) and captions

### Case Study
- [ ] All written content (overview, problem, discovery, design, launch, lessons)
- [ ] Metrics (real numbers)
- [ ] HMW callout text
- [ ] Image placeholders → real project images
- [ ] More Work cards at bottom

### All Pages
- [ ] Footer links (LinkedIn URL, Read.cv URL)
- [ ] Resume link in nav (currently mailto — change to PDF or link)
- [ ] Meta tags (title, description, og:image)
- [ ] Favicon
- [ ] Real mailto email address

---

## Deployment Checklist
- [ ] SEO meta tags on all pages
- [ ] Open Graph / social sharing images
- [ ] Favicon (consider using the starburst SVG)
- [ ] robots.txt
- [ ] sitemap.xml
- [ ] 404 page
- [ ] Disable Cloudflare email protection (it breaks scroll scripts)
- [ ] Test mobile padding (currently 1.5rem on homepage, may need review)
- [ ] Test nav pill transition on real devices
- [ ] Verify all links work
- [ ] Performance: fonts are loaded via Google Fonts CDN with `display=swap`

---

## Known Quirks
1. **Cloudflare email obfuscation** — Repeatedly injected scripts that truncated the scroll listener. All `mailto:` links may get rewritten to `/cdn-cgi/l/email-protection#...`. Either disable this Cloudflare feature or avoid mailto links.
2. **IntersectionObserver in iframes** — The scroll-reveal animations use CSS `animation` with `fadeUp` keyframes instead of IntersectionObserver for the homepage, because observers don't fire reliably in iframe previews. The about and case study pages do use IntersectionObserver for `.reveal` elements.
3. **Font-size transitions** — The logo uses `font-size` transition which is technically expensive but works fine for this single element.

---

## File Sizes (approximate)
- index.html: ~8KB
- about.html: ~8KB  
- case-study.html: ~15KB
- loading.html: ~4KB (standalone loading screen)

All CSS is inline in `<style>` tags — no external stylesheets. All JS is inline in `<script>` tags at the bottom of each page.

---

## Loading Screen (`loading.html`)

A standalone loading screen that shows the starburst SVG spinning 180° and fading out, then the "rh." logo fading in. To integrate into the site:

1. Copy the `.loader` div and its styles into each page (right after `<body>`)
2. The loader covers the full viewport with `position: fixed; inset: 0; z-index: 9999`
3. After 2.2s (enough time for the animation), it adds `.done` which fades it out over 0.6s
4. The animation sequence: star spins 180° over 1.8s → star fades out → logo fades in at 1.2s delay → loader dismisses at 2.2s

You can adjust the dismiss timing. For a snappier feel, reduce to 1.8s. For a more luxurious entrance, increase to 2.8s. Only show the loading screen on first visit (use `sessionStorage` to track) so repeat navigation feels instant.
