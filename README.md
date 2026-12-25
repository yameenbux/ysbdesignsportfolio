# YSB Designs — portfolio

**Live at https://www.ysbdesigns.uk**

The portfolio site for YSB Designs: the production systems one engineer in
Greater Manchester builds and runs single-handed, written up for a hiring
audience. Every technical claim on it points at something public — a
repository, a workflow file, a live product — and the copy rules in
`CLAUDE.md` bar invented metrics, logos, ratings, testimonials and client
counts anywhere, placeholder text included.

`CLAUDE.md` is the spec. This file is the map.

## What is on the site

| Route | What it is |
|---|---|
| `/` | The claim, the project wheel, contact |
| `/work.html` | Work index in two groups: built for other people, and YSB Designs products |
| `/engineering.html` | Six principles, each with a working diagram and the public file behind it |
| `/about.html` | The candidate page: what I build, how I work, certifications, what I want |
| `/contact.html` | WhatsApp, phone, email |
| `/taiyabah.html` `/hairbychrissy.html` `/masjidone.html` `/tidemark.html` `/boltonvouched.html` `/bookedin.html` `/domi.html` | The seven written-up case studies |
| `/services.html` | Freelance process, prices and estimator — reachable from the footer, deliberately not in the nav |
| `/privacy.html` `/terms.html` `/404.html` | Legal and the custom 404 |
| `/ellash.html` `/peony.html` | Redirects to `/bookedin.html`: two superseded brand names whose indexed URLs stay alive |
| `/venetian.html` `/diamond.html` `/luxescent.html` `/buxtravel.html` | Retired case studies: unlisted and `noindex`, but every URL this site has ever published still resolves |

The seven projects, as of 25 December 2026:

| Project | What it is | Where it stands |
|---|---|---|
| Taiyabah Masjid | Community project: a React Native app, a website with an Admin Centre, two in-building screens and a home display, one timetable behind all of them | App on Google Play and the App Store; website live on the masjid's own domain since 24 December |
| Hair by Chrissy | Client: a booking system with live availability, Stripe deposits and a dashboard | Live |
| Booked In | Own product: booking pages for solo beauty professionals, with double-booking and patch-test rules enforced in Postgres | Live on booked-in.co.uk |
| Bolton Vouched | Own product: a local trade directory where the ranking cannot be bought and consent is a database constraint | Live on boltonvouched.co.uk since late October |
| MasjidOne | Own product: a masjid's madrasah and congregation on one record of one family | Pre-launch; the congregation side runs daily at one masjid |
| Tidemark | Own product: a weight tracker with no server and no account | Pre-launch; on neither store |
| Domi | Own product: a home-visit healthcare diary that refills a cancelled visit from the waiting list | Pre-launch; working demo, no practice on it |

## Stack

- **Astro 7**, static output, `build.format: 'file'` so URLs keep their `.html` extension. Changing that breaks every indexed URL.
- **Tailwind 4** through `@tailwindcss/vite`; design tokens live in `@theme` in `src/styles/global.css`. Layout is scoped CSS in each `.astro` file, not utility soup.
- **React** on the homepage hero only, via `@astrojs/react`. Everything else is vanilla Astro, including the project wheel and the engineering diagrams, which were ported from React by hand.
- **Fonts self-hosted** from `public/fonts/`: Space Grotesk for display, Inter for body. No third-party requests anywhere on the site, which is why the privacy page can say it collects nothing. No analytics, by decision.
- **GitHub Pages** with a custom domain. `public/CNAME` is copied into every build and the workflow fails if it goes missing.

## Repository

```
src/
  pages/            one .astro per route; sitemap.xml.js derives the case studies from the data
  layouts/          BaseLayout (head, nav, footer, contact numbers), CaseLayout, RedirectPage
  components/       Wheel, HeroFan, Mechanism (the six engineering diagrams), ShowcaseList, ui/
  data/
    projects.js     the one list of projects: name, line, stack, status, logo, layers, tech marks
    cases.js        the long-form case-study copy, problem → approach → outcome
    stack.js        simple-icons paths for the stack marks, unmodified; no Azure, on purpose
    certs.js        certifications; a booked exam is never rendered as a held one
    company.js      the statutory footer line; renders only when number and office are both set
    services.js     steps, prices and FAQs for the freelance page
  styles/global.css tokens, @font-face, the shared primitives
public/
  assets/brand/     the genuine product and client wordmarks, keyed to transparency
  assets/img/       screenshots, all on demonstration data where a product holds personal data
  fonts/ CNAME robots.txt
cv/
  cv.template.html  the CV, plus six variant templates (contract, Dubai, Singapore, KL, New York, integration)
  render.mjs        renders a template to PDF and exits non-zero if it spills past one page
  contact.json      gitignored: the CV carries a personal mobile, not the site's business number
.claude/skills/cv-watch/   the standing instruction that keeps the CV and its evidence log honest
.github/workflows/deploy.yml   builds and publishes dist/ to Pages on every push to main
```

## Commands

```bash
npm install
npm run dev        # localhost:4321
npm run build      # static output to dist/
npm run preview
node cv/render.mjs            # the CV, one page or it fails
node cv/render.mjs contract   # a variant
```

Run `npm run build` before claiming a change works. After any content change, check the built HTML rather than the source: a description is used three times in each page's head, and a stale one survives in the places you did not look.

## Rules that are easy to break

- **Status is binary.** A project either has no `status` (live) or exactly `'Pre-launch'`. Do not invent a third value.
- **Every claim points at a public file.** If a number changes in one place, grep the whole tree for the digits. The same figure has drifted between `projects.js`, `cases.js` and the engineering page four times.
- **Two files carry the same claim.** `projects.js` holds the short copy, `cases.js` the long; they are meant to differ in length, never in fact.
- **One phone number, everywhere.** WhatsApp, `tel:` and the display text are defined once in `BaseLayout.astro`. A second number anywhere is a bug.
- **Screenshots sit on a `plane` mat with a hairline border**, and anything that could hold a real person's data is captured from a demonstration build.
- **Port first, rebrand second, never both in one commit.** One concern per change.

## Deployment

Pushing to `main` builds and publishes. There is no fallback branch: a bad build is fixed forward or reverted in git. DNS for `ysbdesigns.uk` is at one.com and does not change.
