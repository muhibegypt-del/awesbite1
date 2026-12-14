# a textured word — what changed, and why

The redesign on `implementation/atw-action-brief-visual-polish`, from audit to QA. The reasoning behind each decision is in `AUDIT.md` (code, components, typography, motion) and `BRAND-AUDIT.md` (brand and visual, with measurements). This file records what was done and what is still open.

**No copy was rewritten.** Every string on the site is the client's wording, moved out of the templates into JSON and checked byte for byte. The only changes to text are typesetting: curly apostrophes and quotes (applied at render time, the JSON is untouched), line breaks and letter case.

---

## 1. Direction

The client chose between two element collages. She picked **Direction B, "Printed Matter", with Direction A's portrait as the hub hero**.

- The page reads like a well-made printed object: warm uncoated paper, one serif, one sans, true small caps for labels, hairline rules and chapter numerals instead of cards.
- **Plum** is the second key (`--dark #5B3B4E`). It is used for the essay band and the footer only.
- The photographs are graded into the palette with an SVG duotone (plum-black shadows to paper highlights), so image and page are one material rather than stock photos dropped onto a background.
- No two pages open with the same photograph. The portrait leads the hub, the anthology photo leads Narration, and About shows the anthology photo cropped close and upright.

## 2. Typography

| Before | After | Why |
|---|---|---|
| Fraunces + Inter via Fontsource, JetBrains Mono for labels | **Literata** (serif) + **Instrument Sans** (sans), self-hosted | Literata was drawn for long reading: calm, bookish, with real small caps and an italic with character. Instrument Sans is narrow and quiet, so it never competes. Three families became two. |
| Monospace labels and prices | Literata true small caps; prices in the sans with tabular figures | Mono read as "developer template". Small caps read as print. |
| Sizes chosen per component | Nine type roles in `tokens.css` (display, title, h2, h3, entry, quote, lead, body, small), each fluid from 390px to 1440px | One ramp, one leading and one tracking per role, so every page sets type the same way. |
| Full-width paragraphs possible | Body measure 30em (64–68 characters); essay pages 28em | Measured on the rendered pages: no line now exceeds 67 characters. |

- The fonts are subset to Latin and instanced to the weights actually used (Literata roman 300–400, italic 300, Instrument Sans 400–500): about 200KB for all three files. OFL licences ship alongside.
- Each font has a **metric-matched fallback** (size and vertical metrics measured against Times New Roman and Arial). Small caps and italics each have their own fallback face, because the fallback's fake small caps and its italic differ in width from Literata's by about 10%. Before this, the content section's contents line re-wrapped when the font arrived (layout shift 0.207). It is now 0.005.

## 3. Colour, surface and photography

- The tokens were rewritten (`src/styles/tokens.css`): paper, band, lift, ink, soft ink, two clay accents, plum, the photographs' shadow colour, and the teal reserved for the audio scrubber.
- The **clay rule** still holds. `--clay` is used only for marks and text of 24px or more; `--clay-ink` for anything smaller. Every text/background pair on every page was measured at four widths and all pass WCAG AA.
- **The hub hero sets type on the photograph.** This works only because the portrait has open wall behind the headline. That side of the photo gets a lifted grade (`#duotone-lift`) and the italic word is set in ink rather than clay: about 6:1 contrast, measured on the graded pixels, from 1024px to 2560px.
- A fine grain overlay sits on the paper (multiply, 8.5%). There are no shadows anywhere: depth comes from tone and 1px rules.
- Every photograph goes through `astro:assets`: AVIF and WebP at five widths, with explicit dimensions. The source files moved to `src/assets/images`. One copy stays in `public/images` for the social-share image.

## 4. Layout

- **A 12-column grid with named lines and full-bleed rows** (`.bleed`), from 1024px. Every page has two left edges: the page edge, which carries the small-caps gutter labels, and the text edge (column 3), which carries headings and copy.
- **Section rhythm** is 64 / 96 / 128px (phone / tablet / desktop), with a minor rhythm of 48 / 64 / 96px for short sections. Two plain sections in a row share their padding rather than doubling it.
- **Services are chapters, not cards.** A numbered row per service has the large title, its small-caps line, the one-sentence description and a quiet link, and the whole row is clickable.
- **Tablet and laptop (768–1279px) got their own treatment where the desktop layout was cramped:**
  - prices sit on two lines (name and rate, then details and bundles);
  - "What you can expect" puts each heading beside its copy;
  - the credentials sit two across;
  - the footer puts the wordmark on its own row.

  The full desktop arrangements start at 1280px.

## 5. Pages and components

Every page was rebuilt on the new system. URLs and slugs are unchanged, and `/tuition` and `/writing` still redirect.

- **Hub (`/`):** portrait hero, the three services as chapters, the About teaser with credentials, the essay band ("The name") in plum with the reading photograph, the content teaser, and the close with the one filled button.
- **Service pages** (`/teaching`, `/repurposing`, `/narration`) share one layout, `layouts/Service.astro`. The old template branched on the service id; the new one renders a section only when its content exists in `site.json`. Narration puts the voice portfolio first, because producers listen before they read.
- **About, Contact, the content section (hub and five sub-pages), 404 and thank-you** use the same masthead, section heads and rules. The introduction is set as a printed essay: serif body, first-line indents, old-style figures.
- **Removed:** the review/specimen/direction prototype pages and the retired components (HomePage, ServicePage, AudioPlayer, Button, Tag, NavMenu, PillarCards, SectionMarker, ContentLayout, LibraryStrip). The two Fontsource packages were uninstalled. `package.json` now depends on Astro and Lenis only.
- **Retired, not deleted:** `src/content/home.json`, the pre-hub home page copy, kept as content.

## 6. Motion

The earlier complaint was "no fade-in". There were three causes:
1. the Vercel preview was an old build;
2. reduced-motion settings switched every animation off;
3. reveals fired only as blocks reached the bottom edge of the screen.

All three are fixed.

- **Smooth scrolling (Lenis):** mouse-wheel and trackpad scrolling glide to a stop instead of stepping; phones keep their native touch scrolling. In-page links glide to their target. About 6KB of JavaScript in total, bundled with the site. Lenis is the one dependency besides Astro, added at the owner's request.
- **Scroll reveals:** a 900ms fade with a 32px rise on a long, soft ease, staggered 90ms within a group, triggered once a block is about 12% up the screen rather than at the bottom edge, so it happens where the reader is looking. They apply only to blocks that start below the fold, so nothing on first screen ever waits to appear.
- **Everyone gets the motion.** At the owner's request the site no longer tones animation down for visitors whose device asks for reduced motion (iPhone/Mac "Reduce motion", Windows "Animation effects" off). This departs from WCAG 2.2 guidance (2.3.3, a AAA criterion) and can be reversed by restoring the `prefers-reduced-motion` blocks removed in this change.
- **The wordmark "inks in"** once per visit (a left-to-right wipe), and the pencil line under *textured* draws itself on the hub.
- **Cross-document view transitions** give a soft cross-fade between pages in browsers that support them. No router script is needed.
- **If JavaScript fails, nothing is hidden.** This was tested with JavaScript off: all 31 reveal blocks visible, and the phone menu opens (it is a `<details>` element).

## 7. Accessibility

- WCAG 2.2 AA contrast on every page at 390, 768, 1024 and 1440px: 56 page/width combinations, 0 failures.
- One `<h1>` per page. Every section is labelled by a heading; where a section has only a gutter label, that label is the `<h2>`.
- **Keyboard:** the skip link is the first stop on every page, and every stop shows a 2px focus ring (paper-coloured on plum). This was checked by tabbing through all 14 pages at two widths. Clickable service rows ring the whole row for keyboard focus only, not on mouse click.
- Menus and sub-menus work with no JavaScript, close on Escape and on an outside click, and have 44px targets.
- **Audio player:** a native range slider (keyboard and touch come free) with a spoken time readout. `preload="none"`, and one track plays at a time.
- `noindex` pages (404, thank-you) no longer declare a canonical URL.

## 8. Performance

Measured on the production build, phone viewport, throttled to slow 4G with a 4× slower CPU.

| | Budget | Result |
|---|---|---|
| Largest contentful paint | < 2.0s | 0.9–1.1s measured; Lighthouse's simulated estimate 2.1–2.3s |
| Cumulative layout shift | < 0.05 | 0.000–0.017 on every page |
| Home page weight | < 900KB | ~245KB transferred, fonts and images included |
| JavaScript | < 140KB gzipped | ~6KB gzipped, Lenis included; no framework |

Lighthouse (mobile), served with compression as Vercel serves it: **Performance 99, Accessibility 100, Best Practices 100, SEO 100** on the hub, all three services, About, Contact and the content pages.

- The stylesheet (6.6KB gzipped) is inlined into each page, which removes a render-blocking request. Screenshots before and after were pixel-identical.
- The hero image on each page loads eagerly at high priority; every other image loads lazily.
- A broken-link crawl of the build (790 links and anchors) found none broken.

---

## 9. Client review, October 2026

Changes from her approval PDF ("Website changes for your confirmation") and her notes, with her wording used verbatim (checked by script against her notes) and nothing written on her behalf.

| Her request | What changed |
|---|---|
| Make it immediately clear what she offers, on a phone first (01, 02) | Home opens with her greeting "Hello, I'm Aneesa, founder of a textured word." as the h1, her offer sentence, then **Teach / Repurpose / Voice** with who each is for. On a 390×750 phone all of it is visible before scrolling. |
| Use her Landing Page copy, spread through the page (02) | The rest follows in her order in short paragraphs, ending "Welcome.", with the qualifications beneath. |
| Move "Words aren't flat. They're textured." below the opening (02) | It now heads the plum band with the name story; the pencil line draws as it scrolls into view. |
| Don't repeat About and Content on Home (02) | Both sections removed from Home; they have their own pages. |
| About: her copy, "Cert TESOL", British Council caption (03) | Her About copy in full, in paragraphs; "Cert TESOL (Trinity College London)"; British Council: "Teacher Training Programme". |
| Teaching routes, packages only, training and DBS status (04) | Three routes, **KS3 - I/GCSE**, **I/A-Level**, **ESL / IELTS**, each with its descriptions and its 5- and 10-lesson packages; every hourly rate removed; jump links to each route on the first screen. "IELTS teacher training: In progress" and "Enhanced DBS: Application made". |
| Repurpose: no empty placeholders (05) | Portfolio and testimonials render only when real items exist. |
| Voice: label, further details, real samples, form (06) | "Voice" in the nav and labels; her "Back in 2015…" paragraph; the four supplied samples (Audiobook, Commercial, Explainer: health video, IVR) with their embedded name data removed; "Audiobook narration" removed from the enquiry form. |
| Content as one page (07) | One /content page: introduction and collaborations, with Substack, YouTube and socials appearing once their links exist; the old sub-page addresses redirect. |
| Simpler onward links and footer (08) | The three-service block at the foot of service pages became two clearly separate route links; header is services-first with no drop-downs and larger text; footer labels shortened. |
| "Boxes and margins a bit wonky" | Measured every page at eight widths: section spacing ranged 48–176px on phones. Four causes fixed in shared CSS; now 64px between same-coloured sections and 128px across a colour change (96/192 tablet, 128 desktop). Also fixed: the audio play and pause icons both showing. |

Checks after this round: 0 contrast, heading, overflow or console failures across 9 pages × 4 widths; every page passes the keyboard walk; 344 internal links, redirects and anchors, none broken; LCP 0.5–0.65s and CLS ≤ 0.013 on a throttled phone.

## 10. Waiting on the client

Nothing below is shown as a placeholder: each appears on the site once it exists.

- **Two more voice samples**, if she has them (she mentioned about six; four arrived).
- **Which alternate portrait** to use on About.
- **Font options and her handwriting** for "textured" (approval PDF section 01).
- **The highlighted passage** to move to the start of the Content introduction (section 07): not in the supplied material.
- ~~**Primary tuition (6 to 11)**~~: resolved in November 2026; she asked for all primary school content to be deleted (section 12).
- **Links:** Substack, YouTube, LinkedIn, Instagram, TikTok. Each appears on /content and in the footer once its URL is added.
- **Testimonials and Repurpose portfolio examples**, once approved.
- **Privacy and terms pages.** The footer links appear once their pages exist. A privacy notice is advisable before the form or any analytics go live.
- **Her copy as written:** "my extensive travels have only ever deep-rooted love for words" (About) looks like it is missing a word; it is shown exactly as she wrote it.

## 11. Recommended next, not done

- **A real form endpoint.** The enquiry form opens the visitor's email app with a prepared message. This works everywhere with no backend, but some visitors have no email app configured. A hosted form service would remove that step; it is a new dependency, so it needs a decision.
- **Scheduling on the contact page** (Calendly or similar), loaded only when someone clicks, as the brief requires.
- **Open Graph image.** It is currently the anthology photograph. A designed 1200×630 card with the wordmark would present better when links are shared.
- **Analytics** (privacy-friendly and cookieless, such as Vercel Web Analytics), if the client wants to know which service page is doing the work.

## 12. Client revisions, November 2026

Her round of revisions, applied as listed. Her own copy is unchanged: the About passage is checked by script against her notes (identical, 2,221 characters).

| Her request | What changed |
|---|---|
| Palette: purple, cream and a mid-depth forest green, text on green AA | New token `--forest` `#365E45`. Paper on it is 6.00:1 and the soft paper 5.13:1, so text of any size passes AA. Ink and clay are never set on it. |
| The homepage font on every page | Running copy is Instrument Sans everywhere, as in her Home introduction. The service pages' two opening paragraphs, About's first paragraph and the whole Content introduction were set in the larger Literata; they are now body text. Headings, labels and a single standfirst under a title keep Literata, as on Home. |
| Larger type on desktop, mobile unchanged | Body, small, lead, h3, h2, title, quote and display each grow on a second ramp from 1024px, starting exactly where the first ramp is at 1024 (no jump): body 19 → 21px, h2 52 → 58px, title 80 → 88px at 1440. Measured against the live build: identical at 390, 768 and 1023px. |
| 1.1 Delete all primary school content | The retired "Primary, 6 to 11" track, "From blending sounds together" (now "From Key Stage 3 through to A-Level…") and "primary" in the Teach meta description, which also now uses I/GCSE and I/A-Level. Her About biography still mentions primary schools she taught in; that is her history, not the Teach offer. |
| 1.2 British Council on Home: "ESL teacher" | Home has its own credentials list (`homeCredentials`). About keeps "Teacher Training Programme". |
| 1.3 "Speakers of Other Languages" capitalised | Under Cert TESOL, on Home and About. |
| 1.4 Enhanced DBS, DBS capitalised, italic expansion | "Enhanced DBS / *Disclosure and Barring Service*". The qualification line now uses small caps rather than all small caps, so acronyms (DBS, QTS, PGCE, TESOL, IELTS) stay full capitals. |
| 1.5 IELTS with International House, no status | "IELTS (International House) / *[IELTS full name, pending from client]*". The placeholder is visible until she sends the full name. |
| 1.6 Credentials from Teach to Home | Both now sit in Home's list, short form, six in two rows of three on desktop. The Credentials block is gone from Teach. |
| 2.1–2.2 Voice portfolio: no dashes, no numbers, "Voice" larger | The label is "Voice" at body size instead of "03 — VOICE". The 01–04 numbers are gone. "Explainer: health video" is now "Health explainer". |
| 2.3 A large font-size gap between sections | Measured per section: the portfolio heading was 52px (58px desktop) while no other section's heading passed 32px, and "The performance" ran its paragraphs at 26px serif. The portfolio heading is now on the h3 step and those paragraphs are body text. |
| 3.1–3.2 A forest green banner across the top, taller | The header is the green banner on every page: 80px on a phone (was 64) and 112px on desktop (was 88). Wordmark and links are paper, the current page is marked with a paper underline, and the theme colour is the green. The phone menu still drops onto paper. |
| 3.3 Colour depth, green restrained | A cream surface (`--lift`) for Home's introduction and credentials, each service page's "How it works" and the Content introduction. Green appears only in the banner. |
| 4.1–4.6 About: less beige, side by side, a picture, homepage font | Cream for her passage beside the portrait; the qualifications on a short plum band; "Beyond client work" on sand, beside a writing photograph (`aneesa-writing.webp`, also the Teach masthead; one path in `pages.json` to swap). |
| 4.7 The clients list | "Stationery brands" deleted. The list now leads with publishers, authors, literary festivals and education companies; panel moderation is last. |

Waiting on her from this round:
- **The IELTS full name** (the placeholder is live).
- **Teach packages**: she said both keep and delete. Nothing changed.
- **"Texture is fine actually, so I can get rid of that"**: probably no texture change is needed. Asked, nothing changed.
- **"Lead with … teaching" in the clients list**: no item names teaching, and none was written for her. Her wording is needed.
- **About's British Council caption**: still "Teacher Training Programme", because only Home was asked to change. Should About match?
- **A different picture for "Beyond client work"**, if she would rather it were not her writing photograph used twice.


## 13. Preview: Mulberry & Bottle, Square Peg, her offers (November 2026)

On the branch `preview/offerings-mulberry-bottle` for review before anything reaches the live branch.

- **Palette: Mulberry & Bottle** (her pick from the colour options), with a truer forest green for the banner (`#2E5A3C`, hue 139, in place of the sheet's bluer bottle green). Every text pairing passes WCAG AA; the banner is 7.38:1 (AAA). axe-core: no WCAG 2.2 AA violations on any of the 14 pages at 390 and 1440, header included in default, hover and open-menu states. Photographs are graded into the new mulberry and cream.
- **Square Peg** (her handwriting pick, 16) sets the whole name, *a textured word*, in the banner, in her greeting and in the footer. Self-hosted with its OFL licence, preloaded, `font-display: block`.
- **Her offers as cards** (`OfferCards.astro`, `offerings.json`), after the programme cards she sent: four on Teach (1:1 hourly £60, Package £500, Core Retainer £250, Premium Retainer £500) under her three types (KS3 English, I/GCSE, ESL & IELTS); three on Repurpose (The Content Starter £150, The Content Multiplier £500, The Thought Leadership Retainer £800) under her "Writing Strategy & Content Repurposing" copy.
- **A page for each offer** (`layouts/Package.astro`, `/teaching/<offer>`, `/repurposing/<offer>`): introduction beside a sticky buy card (1.15fr / 0.85fr), a pale mulberry glow behind; the card runs price, terms, summary, "Enquire now" (prefills the form with the offer's name), "Ask a question first", rule, what's included.
- The previous teaching routes and repurposing price list are kept in `site.json` (`routesRetired`, `tiers`) and not shown.

Waiting on her: lines marked DRAFT in `offerings.json`; I/A-Level (not in her new list); whether the Content Multiplier is a one-off project or monthly; that retainers are per month; a name for "Package"; the hourly rate (her October brief said no hourly clients, this one lists £60 per hour).

## 14. UI audit: magic numbers, margins, breakpoints, whitespace (November 2026)

On `preview/offerings-mulberry-bottle`. Measured with Playwright on 10 pages at 390, 767, 768, 1023, 1024, 1279, 1280 and 1440px, plus a scan of every literal value in `global.css`.

| Found | Fixed |
|---|---|
| Excess whitespace: every colour change on desktop left 256px of empty space between content (two 128px paddings), 192px on a tablet. With Mulberry & Bottle, paper and cream are 1.03:1 apart, so many of those gaps sat on what reads as one surface. About had 225px between its title and its content. | `--sec` 64/64/96 and `--sec-minor` 48/48/64 (were 64/96/128 and 48/64/96): colour changes now leave 128/128/192px. Where paper meets cream, one `--sec`, split evenly either side of the seam. Pages are about 6% shorter on tablet and laptop; phones are unchanged. |
| Magic numbers: fixed rem font sizes for price names, track titles, rates and options, with a duplicate desktop override; seven ad-hoc line-heights; 44px and 40px targets written out; unscaled z-indexes; `max-width: 1240px` on the offer page; `24em` where `--measure-lead` exists. | Tokens: `--t-name`, `--t-rate`, `--t-option` (with their desktop step in tokens.css), `--lh-tight`, `--lh-snug`, `--target`, `--z-header`, `--z-grain`, `--z-skip`; the 1240px cap removed (the grid already caps at `--max`); `--measure-lead` used. |
| Breakpoints: two ranges ended at 1023px and 1279px, so a zoomed, fractional width such as 1023.5px fell between ranges and got neither layout. | Ranges end at 1023.98px and 1279.98px; the breakpoints are documented in tokens.css. No overflow, no wrapping or crowded header at any of the eight widths. |
| Dead code: `.display`, `.entry__who`, `.level`, `.levels`, `.masthead__lead`, `.on-dark`, `.pending-quote`, the submenu (`.sub`, nested menu lists) and its markup in Header, and the unused `--t-entry` token. | Removed. |

After: axe-core reports no WCAG 2.2 AA violations on 14 pages at 390 and 1440, and the navbar is clean in all its states.

## 15. Banner: deep aubergine instead of forest green (November 2026)

On `preview/offerings-mulberry-bottle`. The green banner clashed with the mulberry. Four colours were mocked up on the home page (deep aubergine, mulberry, blush, cream); deep aubergine `#3D2236` was chosen as a darker shade of the mulberry, which keeps a coloured banner without a second hue. Paper on it is 13.18:1. The token is now `--banner` (was `--forest`); the browser theme colour follows. axe-core: no violations on 14 pages; the navbar is clean in all states. Runner-up, if she wants it lighter: a blush banner with the wordmark in clay.

## 16. Feedback 5, general points 1 to 17 (November 2026)

On `preview/feedback-5-general`. Her points 1 to 17 only (Teach, Write, Voice and About points are a later pass). Each point, how it was read, what changed and how it was checked: [`audit/client-feedback-2026-11/ssot-general.md`](audit/client-feedback-2026-11/ssot-general.md).

- **Type:** body 18px on phones (was 17); the second, smaller size 17px on phones and 18px on desktop (was 15 and 16). Nothing is set below 17px.
- **The name** in Reenie Beanie (her picture, option 09) in the banner, greeting, band and footer; Square Peg removed.
- **Labels** lowercase italic Literata, no letter-spaced small caps; the service-page labels are the service name only (no "01 —"); "the taught / written / spoken word" lowercase and in the same place on all three pages. Card numerals removed; card names and prices in Instrument Sans.
- **Credentials:** IELTS (International House) with no caption; English PGCE / University of Nottingham; Examiner (Summer, 2027).
- **Email** hello@atexturedword.com everywhere. **Nav** "start an enquiry" lowercase.
- **Discovery call:** a larger button (`.btn--lg`) in the first screen of Home, Teach, Repurpose, Voice, About and Content, opening the form with "Discovery call" chosen. Label is a draft.
- **Socials:** Substack, TikTok, Pinterest and LinkedIn as scalloped stamp badges in each platform's colour with a white symbol, as in her picture (footer and Content); the Substack section on Content now shows.
- **Voice:** four more samples from her Drive links (eight in all: a software explainer, a charity film, and a two-part social ad series), levelled to the others, tags stripped.
- **About, fuller and textured (#27):** ruled lines behind the title, pencil hatching on the plum band, halftone dots on the blush band (faint, palette only, About only); the portrait stays beside her passage on desktop.
- **Teach (#18, #19):** A-Level removed; one retainer, the Core Retainer at £280 a month with her six items; the Premium Retainer retired for now (its address redirects). 1:1 and the 10-lesson package unchanged.
- **Repurpose (#20 to #24, #5), from her client welcome pack:** 'You send' is video and audio only; 'What I take on' is her five products (SEO blog posts, email newsletters, social media posts, Pinterest pins, micro video clips), each with her own one-sentence why; the Content Repurposing line adds pins and micro clips; the Content Multiplier and the Thought Leadership Retainer become one monthly bundle 'starting at £600' (the Content Starter stays; the Multiplier's address redirects); no strategy or analytics; the DIY line is gone; 'How it works' is her Trello process in five one-line steps (Performance Analysis left out).
- **Footer (#24):** the tagline on three lines, no full stops.
- **Voice (#25):** prices unpublished; her 'priced per finished hour' message opens its own section with Request a custom audition as its button; her care-home reading added to the training paragraph in her own words.
- **Voice, 'voiced for' (#26, at the owner's request):** the industries she has voiced for, each with the client sites she listed, linked by web address. No logos.

Regression after all of it: axe-core reports no WCAG 2.2 AA violations on 16 pages at 390 and 1440 (two best-practice notes, both already on the live site); one `<h1>` per page; no horizontal overflow at 390, 768, 1024, 1280 or 1440; never more than one filled button in a screen; all 27 internal links resolve; Home about 250 to 280KB with 6KB of JS; no audio loads before play.

## 17. Performance and SEO audit (November 2026)

On `preview/feedback-5-general`. Lighthouse 12 on the Vercel preview, 8 pages, phone (throttled) and desktop, before and after. Full report: [`audit/performance-2026-11.md`](audit/performance-2026-11.md).

- Fonts trimmed with no visible change: Reenie Beanie 28 to 6KB (only the letters the name uses), Literata italic 68 to 31KB (fixed optical size; it is only used at 17 to 29px), Literata roman 96 to 79KB (optical sizes 12 to 72; nothing is set below 17px). Italic preloaded on Content only, which removes that page's layout shift without delaying the photographs elsewhere.
- Lenis starts after the page has loaded, so it no longer forces a layout during loading.
- The enquiry form no longer has a `mailto:` action (Chrome flagged it as mixed content); the script already builds the email, and the page shows the address for anyone without JavaScript.
- Fonts and audio cached for a year (`vercel.json`); they were revalidated on every visit.
- Security headers on every page (`vercel.json`): `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `X-Frame-Options: DENY`, and a `Permissions-Policy` turning off camera, microphone, location, payment and USB. HTTPS and HSTS were already in place (Vercel).
- A sitemap (`/sitemap.xml`, 14 pages) and robots.txt pointing to it.
- Share image: a 1200 x 630 JPEG with its size and alt text declared (it was a 2200px WebP, which LinkedIn and older WhatsApp do not reliably show).
- Photos gain a 1400px width, so 1280 to 1440px laptops no longer download the 1600px file.

## 18. Substack posts on the site, contact without the form (November 2026)

On `preview/feedback-5-general`, owner's requests.

- **Her Substack posts appear on the Content page automatically.** Substack's feed cannot be read from a visitor's browser, so a small Vercel Function (`api/substack.js`) reads it and Vercel caches the answer for 30 minutes: a new post shows within half an hour, with no rebuild. The latest three posts show under her Substack section (title, date, a short summary, opening in a new tab); with no posts yet, or if the feed cannot be read, nothing extra shows. No new dependencies.
- **The enquiry form is retired.** It opened a ready-made email in the visitor's email app and did nothing where none is set up (most work computers, many phones). Her address (Google Workspace, receiving mail) is now shown with Email me and a Copy button that confirms 'Copied'; without script the address and Email me still work. Every Book a free discovery call button goes to the contact page, or straight to her Calendly once `contact.calendly` is set in `global.json`, which also puts booking first on the contact page.


## 19. Revision 6 (November 2026)

On `preview/feedback-5-general`. Her sheet, her answers to our questions, and the owner's decisions; the record is [`audit/client-feedback-2026-11/feedback-6.md`](audit/client-feedback-2026-11/feedback-6.md).

- **Soft corners (#2):** one radius, `--radius` 12px, on buttons, fields, offer and package cards, credential tiles, video frames and the play button. Full-width bands and photographs stay square, as in her example.
- **About (#3, and her follow-up):** the ruled lines at the top and the hatching on the plum band are gone; the faint dots on the blush band stay.
- **Socials (#4, #5):** Instagram (her main account) added and first; Substack (for now; a blog comes later) and Pinterest removed. The Content page's Substack and Socials sections are gone; her badges sit under the Content masthead, named, from the same list as the footer, which now names them too. `api/substack.js` and `content-links.json` removed.
- **Teach (#6):** ESL dropped to focus on IELTS: the card is 'IELTS' with her line, 'Refine your reading, listening, speaking and writing skills for the IELTS exam.' The British Council ESL credential stays.
- **Repurpose (#7):** the packages sit straight under 'the raw material'; 'What I take on' moves to paper so two blush bands never touch.
- **Voice (#9 to #11):** the second social ad removed; the software explainer, charity film and social ad now play as their original videos (720p, no metadata, nothing loads until pressed), with 'Hello Paris' from YouTube loading only when pressed; the audio list keeps her four audio-only samples. 'How it works' removed. 'Larger projects' is now 'Projects'.
- **Credentials (#12, #13):** one list for Home and About, her four in her order and detail, then BA, Cert TESOL and Enhanced DBS, as soft tiles: the role, then one short line per detail.
- **Copy (#14):** Home, 'or an author looking to voice life into the written word'; About, her 'I can help students and small business owners…' sentence replaces 'Words have elevated people…' (with 'teaching them how to connect with their examiner' as a DRAFT clearer phrase, at her request), and 'deepened' for 'deep-rooted'.
- **Discovery calls:** every Book a free discovery call button opens her Calendly page in a new tab.
- **Google's business card:** structured data (WebSite, Organization, Person, with her social profiles) on every indexable page.

Not done: the enquiry box (#1) waits for the owner's choice of form service.

## 20. No em dashes anywhere (November 2026)

Owner's instruction. The inventory, with every place and what replaced it, is [`audit/emdash-inventory-2026-11.md`](audit/emdash-inventory-2026-11.md). 47 places on 14 built pages (mostly the page title separator, now ` · `) and 48 in the source, all rephrased with a comma, colon or semicolon; her copy included. CLAUDE.md carries the rule and a check command.

## 21. Muhib 7 (December 2026)

Her spreadsheet, Word notes and new About and Content copy; the record, with each point's status and what is DRAFT, is [`audit/client-feedback-2026-12/feedback-7.md`](audit/client-feedback-2026-12/feedback-7.md). Repurpose: her new top line and subheading, "Why repurposing" above the packages (her notes, tightened), her send/into lists as a card, GEO, LinkedIn and A/B subject lines in "What I take on", the booking button repeated through the page, "A focused working relationship" removed. Packages: her lists in full, no word count, "Minimum 3 month commitment" on the Retainer card, her Retainer headline and "How to get started" steps (the form link waits on her). About and Content: her new copy in short paragraphs, with her three service lines and pull lines. Voice: her portrait.
