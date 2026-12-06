# Roadmap

The build plan for V1 of the site described in [PROJECT_SPEC.md](PROJECT_SPEC.md), sized for
**4–8 hours of coding a week**. Words like Category, Gallery and Inquiry are defined in
[GLOSSARY.md](GLOSSARY.md); lasting decisions are in [docs/adr/](docs/adr/).

Last updated: 6 Dec 2026

## How we work

- **You write all the code and config**, setup included. Claude mentors: asks questions, gives
  hints when you're stuck, reviews your pull requests, and drafts issues and docs for you to check.
- **Tasks are 1–2 hours**, one sitting each. A 4 h week finishes 2–3 tasks; an 8 h week 4–6.
  No calendar dates: the launch range is re-projected at each milestone's retro.
- **Each task is a GitHub Issue** with acceptance criteria, under a GitHub Milestone. Issues for a
  milestone are written when that milestone starts, so earlier lessons shape them.
- **Flow per task:** issue → branch → code → pull request → Claude reviews → you fix and merge →
  main deploys.
- **Tests only where real logic lives:** the Romanian↔English slug mapping, the image URL helper,
  contact form validation.

## Definition of done (every milestone)

- [ ] Deployed to workers.dev from main
- [ ] Build, type check and tests pass
- [ ] Every task merged through a reviewed pull request
- [ ] Retro written in the [Retro log](#retro-log): what worked, what slowed you down, updated launch range
- [ ] From M3 on: Lighthouse mobile on Home and one Gallery: score 90+, LCP under 2.5 s, CLS under 0.1

## Projection

| Pace | V1 coding (≈ 60–81 h) |
| --- | --- |
| 4 h / week | 15–20 weeks |
| 6 h / week | 10–14 weeks |
| 8 h / week | 8–10 weeks |

Most likely launch: **March–April 2027**, with 21 Dec – 3 Jan as buffer. No outside deadline.

## Outside the coding budget

Content and admin happen on your own time. The code uses any of your photos during development;
only the launch waits for the curated set.

| When | What |
| --- | --- |
| Now | Ask everyone recognisable in photos you may publish for written permission (a parent for children, the owner for pets). Check what's allowed for street photos of recognisable strangers |
| Now | Check that firstnamelastname.ro is available |
| Before M2 | ~15 photos of one Category exported: JPEG, sRGB, 2048 px long edge, quality ≈ 85, copyright in the metadata. Any photos will do; they can be swapped later |
| Before M6 | Domain registered |
| Before M9 | 15–25 curated Photos per Category entered in Sanity, each with Romanian and English alt text; permissions in hand; About text; privacy policy text |

## V1 milestones

Task lists are outlines. Each becomes 1–2 h issues when its milestone starts.

### M0: Setup and walking skeleton (5–7 h)

**Goal:** an empty site you can change and redeploy in minutes.

- M0.1 Repo: git, `.gitignore`, Node version pin, GitHub repo, install and log in to `gh`, commit these docs
- M0.2 Scaffold Astro with strict TypeScript, React and the Cloudflare adapter
- M0.3 Quality scripts: format, lint, type check, a test runner with one trivial test
- M0.4 Romanian `/` and English `/en/` placeholder pages; first deploy to workers.dev
- M0.5 Close: review, retro, GitHub Milestone and issues for M1

### M1: Routing and layout (7–9 h)

**Goal:** every V1 page exists in both languages and you can switch between them.

- Romanian at the root, English under `/en/`, with translated slugs (see ADR 0003)
- Slug mapping between the two languages, with tests
- Placeholder pages for every V1 route
- Base layout: typography, light and dark Theme tokens, header, footer with copyright line
- Language switch that lands on the counterpart page; correct `lang` on every page

### M2: Sanity foundation (7–9 h)

**Goal:** one Category's Photos come from Sanity into the built site.
Needs: ~15 exported photos (content gate).

- Sanity project and local Studio; learn the Studio
- `photo` object: hotspot, required Romanian and English alt text, caption, location, date, Theme override
- `category` and `siteSettings` schemas
- Deploy the Studio; upload one Category
- Fetch Categories at build time with typed results; show the raw data on the Category page

### M3: First Gallery, end to end (9–12 h)

**Goal:** one Category page that looks and loads like the finished site.

- Image URL helper (responsive widths, automatic format, quality), with tests
- Responsive images: srcset and sizes, stored dimensions, blurred placeholder, first image eager, rest lazy
- Gallery grid in CSS
- Category Theme (light or dark) with per-Photo override
- First Lighthouse run and fixes

### M4: Lightbox (5–7 h)

**Goal:** open any Photo full screen, on a phone or with the keyboard only.

- Compare lightbox libraries and pick one
- React island connected to the Gallery
- Swipe, arrow keys, Escape, focus kept inside while open
- Lightbox background follows the Category's Theme

### M5: The rest of the site (6–8 h)

**Goal:** every V1 page has real content.

- Portfolio overview with Category covers
- All five Categories live, in sort order
- Home: hero Photos, intro, featured Categories
- About and the privacy policy (legal page)
- 404 page

### M6: Contact (8–10 h)

**Goal:** an Inquiry sent from the site reaches your inbox.
Needs: domain registered (content gate).

- Domain DNS on Cloudflare; Email Routing to your inbox
- Contact page with the form and the WhatsApp link
- `/api/contact` route with field validation, with tests
- Turnstile and the honeypot field
- Resend: verify the domain, email the Inquiry with the visitor as reply-to
- Thank-you page; send a test Inquiry from start to finish

### M7: SEO and analytics (6–8 h)

**Goal:** search engines understand every page and you can see what visitors do.

- Title, description and canonical URL per page and language
- hreflang links with x-default; sitemap with both languages; robots.txt
- Structured data: Person, ImageGallery, creator and copyright on images
- Open Graph image per page
- Umami and its events; verify Search Console and Bing; submit the sitemap

### M8: Publish pipeline (3–5 h)

**Goal:** publishing in Sanity updates the live site in about 2 minutes.

- Choose the rebuild trigger
- Sanity webhook starts a rebuild and deploy; time it

### M9: QA and launch (4–6 h)

**Goal:** the site is live on your domain.
Needs: curated content, permissions, About and privacy text (content gate).

- Work through the launch checklist in PROJECT_SPEC.md
- Point the domain at the site
- Fix what the checklist turns up
- Final retro and a plan for after launch

## After V1

Not scheduled. Each phase starts when its trigger happens (see PROJECT_SPEC.md).

- **Phase 2: going commercial**, when the business is registered. Services pages built and
  published, with starting prices in lei; Google Business Profile; testimonials; optional deposits
  and calendar booking.
- **Phase 3: growing the business**, when inquiries are steady. Journal, print shop, licensing page,
  shop terms.

## Retro log

Add one entry per milestone, newest at the bottom.

<!--
### M0: <date finished>
- Hours spent:
- What worked:
- What slowed me down:
- Updated launch range:
-->
