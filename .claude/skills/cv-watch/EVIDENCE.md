# CV evidence log

Append-only. Newest first. Every entry carries the claim as it would appear on
the CV, the measurement, and where a stranger can verify it.

**No personal contact details in this file.** The repo is public; the CV's
phone number lives only in gitignored `cv/contact.json`.

---

## Divergences to resolve

Tracked here because a mismatch between the CV, the site and LinkedIn is the
small inconsistency that makes a reader look harder at everything else.

| # | Divergence | Status |
|---|---|---|
| 1 | **CompTIA Security+ is on the CV but not on LinkedIn.** It is also a stronger pinned skill than at least two of the five currently there | open |
| 2 | **LinkedIn's YSB Designs entry** may still read `Aug 2026 – Nov 2026` with "I currently work here" unticked, which both ends in the future and contradicts the CV's `Aug 2026 – present` | open — needs confirming |
| 3 | **The case studies close with a freelance CTA** — "If this looks like your problem… tell me what it takes" over a WhatsApp button — written for a prospect, not a hiring manager. Last pre-pivot copy on the main reading path | open |
| 4 | **`og.png` is the pre-pivot services card.** Every link shared to LinkedIn renders with "the website you see, the software behind it, and the hosting it runs on" | open — replacement built, not deployed |

---

## Claims currently carried on the CV

The baseline, so a future session can tell what is new. Each already passed
the honesty gates.

| Claim | Measurement | Verifiable at |
|---|---|---|
| Windows 11 migration, 600+ practices | Nine-month programme, up to 120 sites/week, out of hours, no loss of opening-hours time | User-supplied, 19 Oct 2026 |
| Cisco switch and router refresh | Same 600+ site estate | User-supplied |
| Multi-tenant Postgres, access enforced in the database | RLS, role-checked functions, revoked default privileges | `ysbdesigns.uk/engineering.html`; project repos |
| CI release gates refusing an unproven commit | `native-release.yml` requires a successful smoke run at that exact `head_sha` | Taiyabah repo workflows |
| 564 database assertions, 329 unit tests | Measured by running the suites, not by summing `plan()` lines | Bolton Vouched repo |
| Apps on iOS and Android | React Native app on Google Play; signed iOS build on TestFlight | Play listing; App Store Connect |
| Eight years in IT, five running a 600+ site estate | Helpdesk from May 2017, Infrastructure Engineer from May 2020 | CV dates |

---

## Log

### 2026-12-30 — a scheduled cross-repo guard, and two claims not taken

MasjidOne work scrutinised. **One item passes, two are deliberately held, and
one source claim was found wrong by checking it.**

**Passes question 2** — proves a capability the CV cannot currently evidence.
The CV carries *"CI release gates refusing an unproven commit"*. This is a
different thing: a check on **data** that runs whether or not anybody pushes.

**The claim, in CV words:** *Cross-repository data-integrity checks that run on
a schedule rather than only on push, with a human gate before anything ships.*

**What it is.** One masjid's prayer timetable lives in three places — the app,
the website, and the televisions in the prayer hall, which bake the year into
their built HTML so a screen keeps working when the Wi-Fi does not. That is
correct for signage and is not changing. The cost is that the copies can drift,
and on 24 December 2026 they had: **eleven values across seven days**, with
Fajr jamāʿah out by half an hour for **six days** before anyone noticed.

**The schedule is the load-bearing part, and that is the engineering point.**
`tests/source.test.mjs` fetches each year from the app repository and compares
whole day records. `.github/workflows/checks.yml` runs it **daily at 06:43 UTC**
as well as on push and pull request. The daily run is the whole point, and the
workflow says so in its own comments: the change that causes the drift is made
in the *other* repository, so **a push-only check would have stayed green
through all six days**. The cron is deliberately off the hour, because
scheduled jobs queue at `:00`.

A second workflow, `sync-timetable.yml`, pulls the app's copy at 06:11 — before
the guard — and **opens a pull request rather than pushing**. These files decide
what a television in a prayer hall tells people about when to pray. A bot
pushing to `main` would put a mistake made in another repository onto the wall
at the next reload, with nobody awake.

**Verifiable at:** `yameenbux/taiyabah-mosque-interactive-screens` —
`tests/source.test.mjs`, `scripts/sync-timetable.mjs`,
`.github/workflows/checks.yml` (cron `43 6 * * *`) and
`.github/workflows/sync-timetable.yml`; commits `4cd5c20`, `08d3358` and
`1314c76`, all 24 December 2026. Verified by reading the cloned repository on
30 December 2026, not from memory of it.

**A source claim found wrong by checking it — the sixth recorded time.**
MasjidOne's `CLAUDE.md` names the guard as
`.github/workflows/timetable-source.yml`. **There is no such file.** The guard
lives in `checks.yml`, as one of two jobs, which is the better arrangement — but
a stranger sent to the named file finds nothing, and this log would have
inherited the error if the claim had been copied across instead of opened.
*A README is a claim, not evidence*, again.

**Also checked, and it changes nothing on the CV.** MasjidOne's own README
asserted that parent access and Hifz/sabaq progress were still in development,
while the foot of the same file said both were built. Queried against the live
database rather than either document: **16 parent functions, 6 progress
functions**, both tables present, and **zero screen tables** — so the one
feature still carrying an "in development" tag is correctly tagged. The README
is corrected (`bea9c4c` in `yameenbux/masjidone`). This supports the existing
*"multi-tenant Postgres, access enforced in the database"* claim rather than
adding to it, and it is logged because it is the fourth or fifth time a status
claim in this family of repositories has been found rotting in one file after
being corrected in another.

**Held — a second paying client, which is a pending readiness signal.** An
agreement is signed and a deposit invoiced for a second masjid. **Invoiced is
not paid**, the same way built is not running, so the engineering practice
subline stays at *"one with a paying customer"* until the money lands. When it
does, this is the entry to come back to: it closes the signal `CLAUDE.md` has
flagged three times, that a portfolio weighted to own products argues less well
that other people hire him. **The client and the figures are deliberately not
named here** — this repository is public, and a customer's commercial terms are
theirs.

**Held — the suite count.** The screens repository's own suite was measured at
192 tests, 191 passing, in a prior session, after an `npm install` that a
missing devDependency had made look like twelve real failures. Reproduce with
`npm ci && npm i --no-save playwright && npm run build && npm test` in that
repository. It is not carried here until it has been run again, because that is
the standard this log sets for a number.

**Added later the same day, having tried.** The suite does not run to completion
in a headless container: **three of the seven files finish, four hang on a
browser that will not launch** there. What did run is worth having, because it
includes the guard itself —

| File | tests | pass | fail |
|---|---|---|---|
| `build.test.mjs` | 11 | 11 | 0 |
| `logic.test.mjs` | 10 | 10 | 0 |
| `source.test.mjs` — **the drift guard** | 2 | 2 | 0 |
| `foyer`, `negative`, `screens`, `timetable` | — | — | timed out at 100s each, browser |

So **the guard passes today**: the televisions, the app and the website agree on
the timetable as of 30 December 2026, which is the thing it exists to assert.
The 192/191 total still needs a machine that can run the browser tests, and
remains uncarried until it has one. Reproduced with
`TZ=Europe/London node --test tests/<file>.test.mjs` per file.

### 2026-10-19 — the facts strip, and what it paid for

A design pass, not a claims pass. **Nothing new is claimed and nothing was
softened** — the figures below were already on the CV, inside sentences.

**The defect was hierarchy.** Six sections were weighted identically, so the
document's strongest assets — 600+ sites, a nine-month migration, apps on both
stores — were only findable by reading prose, on a page that gets scanned
before it gets read. A three-cell numeral strip now sits under the masthead.

**It cost 48px on a page that had 17px spare, and the space came from the
redundancy it created**, which is the part worth recording:

- The Experience bullet opened *"Led the Windows 11 migration across 600+
  dental practices — a nine-month programme"*. The strip says both of those
  one inch above it. The bullet keeps what the strip does not say: that the
  programme was owned from build through rollout, and the **120 sites a week**
  peak rate.
- The profile lede opened on *"five of them running a 600+ site estate"*.
  Same duplication, same fix.

**Two typographic defects found by looking rather than measuring**, both
already in the shipped CV:

- **"Postgres row-level security" was breaking at the hyphen** into "row-" /
  "level security", and "Cisco Meraki" split across lines. A skill is one
  term; each is atomic now and the row wraps only at its separators.
- The name was 22pt against a four-line contact block. 25pt costs nothing,
  because the header's height is set by the contact block, not the name.

**Checked:** one page, 13px spare. The PDF text layer still reads in document
order and every bullet, skill term and strip figure extracts — the strip is a
grid, so nothing is interleaved and an ATS parse is unaffected.

**Third strip cell:** carries the apps rather than *"1 paying customer"*. The
customer is a stronger fact but a weak hero numeral beside "600+", and it
already leads the Engineering practice subline — putting it in both would be
the duplication this pass exists to remove.

### 2026-10-19 — Domi, and a paying customer

**Passed scrutiny question 2** (proves a capability the CV could not evidence)
**and question 3** (changes a claim already on the CV).

`audiologydomi` — a home-visit healthcare diary that acts on a cancellation:
ranks the waiting list against the specific gap, texts whoever actually fits
it, books the first yes. Added to the portfolio as an own product,
pre-launch.

**The CV change is one line and it is the biggest single upgrade since the
rebuild.** The engineering practice subline now reads *"Production systems
built, deployed and operated end to end — **one with a paying customer**"*.
Before this, that whole section could be read as side projects. A product a
business pays for is a different claim, and it is a stronger one than
commissioned work: it says somebody chose to buy the thing rather than hiring
the person. It displaced nothing — it replaced existing text.

**Verifiable at:** `server/pilot.js` refers to *"the targets agreed at
signing"* and a thirteen-week pilot. The customer itself is the client's
business and is not named on the site or the CV.

**Two source claims found stale by checking, both in the same README:**

- The badge reads `npm dependencies: none`; `package.json` carries `pg`. The
  honest version is better — the **demo** loads nothing, and the Postgres
  client is required lazily only when a live database is configured.
- *"Domi has none yet, so no testimonials, logos or trusted-by lines"* — there
  is now one paying customer. **A README is a claim, not evidence**, for the
  fourth and fifth recorded time, both in one file.

**Not yet carried across, pending an answer:** whether the pilot is running
with real patients. The repository lists six things needed *before real
patients* (UK database with a tested restore, real accounts, encrypted offline
copies, secrets, contracted routing, DPIA/ICO/DSP Toolkit/Cyber Essentials).
If those are done the site's `Pre-launch` status is wrong; if the client has
signed but is not live yet, it is right. **Do not change the status without
that answer** — a Live chip over a case study saying no practice is using it
is the contradiction this spec exists to prevent, and Phase 23 records it
happening in the opposite direction.

**Candidate for the CV, not yet taken:** Domi's write-through architecture — a
live practice runs on the same in-memory SQLite the demo does, with Postgres
as the durable record, and the server answers only once the rows have landed.
It is the most distinctive engineering claim available, but the CV is full,
and it would have to displace the "564 assertions and 329 unit tests" bullet,
which is the weakest of the four (a number without a mechanism behind it).


### 2026-10-19 — baseline set

CV rebuilt from the 2023-era version. The old one carried none of the
engineering work, opened with "I'm a Computer Network Technology graduate" on
eight years of experience, and listed telephony, finance and facilities
administration at the same weight as two 600-site rollouts. Those were cut:
real experience, but helpdesk signals on a document arguing for platform work.

Three things surfaced that were not recorded anywhere before:

- **CompTIA Security+ (Nov 2023)** appeared on the old CV and in no other
  source — not `CLAUDE.md`, not the site, not LinkedIn. A genuine security
  credential that had been doing nothing.
- **The Windows 11 rollout had no figures.** Now nine months, up to 120 sites
  a week, out of hours, no opening-hours downtime.
- **The opening claim was soft.** "8+ years running hybrid estates" invited a
  probe, since the infrastructure role began May 2020. Split into "eight years
  in IT, five of them running a 600+ site estate" — more defensible *and* a
  bigger statement.

**Still missing, and asked for twice:** a measured outcome for the PowerShell
automation — minutes per user before and after, or provisioning tickets
removed per month. It is the difference between 9.5 and 10, and the page has
~33px held in reserve for it.

Rated 9.5/10, green to send.
