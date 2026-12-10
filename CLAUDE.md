# Honoring Our Heroes — site notes

Plain HTML/CSS static site, deployed on Netlify (forms via Netlify Forms). Rebuild of an older single-page site; keep its navy/cream/gold/red theme.

## Goals
- Present Honoring Our Heroes as the organization (mission on the home page); events are listed under it, each with its own page (`/events/luncheon/`, `/events/vietnam-veterans/`).
- Next luncheon: Sunday, November 7, 2027; doors noon, program 1:00 PM. Venue not confirmed: don't name one until Camryn says so. Tickets, drawing and keynote still show 2026 info labelled as 2026.
- Promote the annual luncheon. Make it obvious how a veteran attends (tickets are free, picked up in person — no online sign-up) and how a sponsor gives.
- Home page must explain the organization within ~10 seconds; event details stay off the home page.
- Tickets: free for veterans + 1 guest; $10 for anyone else (sold at the same pickup locations). Picked up in person starting Sept 14; none at the door.
- $10 is the non-veteran ticket price, not a sponsorship. Don't use "sponsor a seat for $10". Sponsor tiers start at $100 (Friend = any amount).
- Welcome Home Vietnam Veterans: listed on Events, date TBD.
- HOH is a 501(c)(3); donations/sponsorships tax-deductible. Cash or check only, payable to "Honoring Our Heroes", memo "Veterans Event".
- Veterans-only drawing for a Bad Boy ZT Elite mower (sponsored by Choo Choo Lawn Equipment, 3206 Sydney Rd, Plant City, FL 33566); military ID required.
- 4 ticket locations: Bruton Library, YMCA, Walden Lake Car Wash, Choo Choo Lawn Equipment (3206 Sydney Rd).
- Event is hosted in Plant City but open to all veterans — don't say "Plant City's veterans".

## Accessibility (required on every page)
- WCAG 2.1 AA contrast. On cream backgrounds use `--gold-deep`, never `--gold` (fails at 1.97:1). `.btn-outline` is for navy backgrounds only.
- One `h1` per page; headings in order; each `section` has `aria-labelledby` pointing to its heading.
- Text ≥ 0.875rem; buttons/tap targets ≥ 44–48px; links say where they go.
- Every image gets meaningful `alt` (empty `alt=""` only if decorative). Placeholders use `role="img"` + `aria-label`.
- Check with axe-core (0 violations) at 1440px and 390px, no horizontal scroll.

## Structure
- Header and footer are copied into every page — keep them identical (only `aria-current="page"` moves).
- Pages: `/`, `/about/` (+ `/about/friends/`, `/about/partners/`), `/events/` (+ `/events/luncheon/`, `/events/vietnam-veterans/`), `/gallery/`, `/contact/`, `/support/` (+ `/support/sponsor/`, `/support/donate/`, `/support/volunteer/`).
- Footer: HOH logo, "Presented by Judy & Ed Wise", Veterans Crisis Line, © + "Website by Premium Media". No nav links in footer.
- Missing links/images are marked `TODO` in comments.
- New pages: `python3 tools/new-page.py` copies the header/footer from index.html.
- Photos live in `assets/photos/`. Convert uploads to RGB and resize to ~1400px wide before use (originals may be CMYK/large).
- Headings: no italics. Gold `.accent` words stay upright (italics were hard to read).
- Logo/favicon: `assets/photos/hoh-logo.webp` (footer), `hoh-logo-sm.webp` (header), `favicon-32.png`, `apple-touch-icon.png`.
- Batch changes and push once — each push triggers a Netlify deploy (limited credits).
- Check every page at 1440px, 390px, and 320px widths (mobile-friendly required).
- Sponsors sign up by emailing Judy (judywise45@gmail.com); sponsor buttons are mailto links.
- Domain: https://honoringourheroesfl.com. New pages via tools/new-page.py get canonical + share tags; add the page to sitemap.xml.
- Analytics: GA4 G-077SHX76VF in every <head>; custom events in assets/js/main.js (sponsor_email, volunteer_email, email_click, phone_call, crisis_line_call, map_click, tickets_info_click, generate_lead, slideshow_start, shop_click). Never send emails/phones as event params.
- SEO: titles ≤60 chars, descriptions ≤155 with 'veterans luncheon' + 'Plant City, FL'; inner pages carry BreadcrumbList JSON-LD (add one for new pages); update sitemap.xml lastmod when content changes.
- Home hero background: muted YouTube loop (id in `data-video-id` on `.hero-video`), loaded by main.js on all screen sizes (not with reduced motion or Save-Data); `assets/photos/hero-video-poster*.webp` is the thumbnail fallback (YouTube's hq720 thumbnail — maxresdefault is a stale frame for this video) (below 900px the video/photo sits at the top, untinted, fading into navy behind the text). Keep the navy tint (.86 on desktop) for text contrast. Keep the pause button (WCAG 2.2.2 requires a way to pause auto-playing motion); it is styled to be subtle on purpose — make it quieter if asked, never remove it.
- Gallery: one `section[data-set]` per event (newest first), photos in `assets/photos/<set>/NNN.webp` (1400w) + `thumbs/` (480w); add a matching `.ss-choice` button in the slideshow chooser (counts fill in from JS). Uploads dropped in the repo root must be moved there and the originals removed.
- Event schema endDate is an estimate (3:00 PM); update if the real end time is known.
