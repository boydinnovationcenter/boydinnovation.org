# Migration notes

Running log of deviations, flagged tradeoffs, open questions and integrations, kept page by page. See [INTEGRATIONS.md](INTEGRATIONS.md) for third-party code.

## Homepage (`/`)

Reference: live site captured 2026-10-27 at 1440px and 390px.

### Rebuilt Squarespace workarounds

| Live workaround | Rebuild |
|---|---|
| Hero overlap cluster: 13 blocks moved with `translate: 0 500px` (`0 300px` on mobile), plus an empty white spacer section and `overflow: visible` overrides | One `explore` section pulled up over the hero with a negative margin ([Hero.astro](src/components/home/Hero.astro)). Same visual overlap, no transforms, no spacer section, no overflow at any width. |
| Day Pass: card hidden on mobile, a separate "BOOK A DAY PASS ▶" block hidden on desktop | Same behavior, done with one media query in [SpaceOptions.astro](src/components/home/SpaceOptions.astro). The link appears twice in the HTML, and the description is still hidden on phones. See open question 3. |
| Hero video: Squarespace HLS stream played at 0.75× by JavaScript, at 65% opacity over navy | **Re-edited from the original footage (approved by Kennedy, 2026-10-27);** see "Hero video edit" below. Silent MP4, 1080p (4.8 MB) and 720p for phones (2.5 MB), with any slow motion baked in so no JS is needed for speed. The 65% opacity is matched with a CSS overlay. A WebP poster loads first and is the LCP element. The video doesn't play for visitors with reduced motion or data saver turned on. |
| Gradient underline under the Programs heading: a 2253px PNG | CSS gradient in the brand colors |
| Swirl texture "Learn more" button: image block stacked under a button block, with a hover scale animation | One link with the texture as its background; the hover scale is kept and switched off under reduced motion |
| Image hover fade (`opacity: .75`) via block IDs in custom CSS | Same effect on the explore cards |

### Hero video edit

The live loop is a heavily compressed Squarespace stream. It was rebuilt from the originals in `~/Desktop/BIC Video`, which are not in the repo. The loop is 20.1 s at 24 fps, silent. Interviews, people talking to camera, name captions, title cards and slide text are left out because the video plays without sound behind the headline.

| # | Source | In–out (s) | Speed | Shot | Exposure trim |
|---|---|---|---|---|---|
| 1 | C1822.MP4 | 1.6–4.6 | 0.75× | Office hallway push-in | none |
| 2 | Launchpad Pitch Night Full Recap.mp4 | 73.2–74.4 | 0.75× | Shrihan Ganesh Babu on stage with the $5,000 check | none |
| 3 | Launchpad Pitch Night Full Recap.mp4 | 70.5–72.3 | 1× | Audience filming a pitch on a phone | gamma 0.62 |
| 4 | Alpha Boyd Innovation Center 2 copy.MP4 | 54.8–56.6 | 1× | Crowd at an event | none |
| 5 | C1820.MP4 | 2.0–5.2 | 0.75× | Coworking room | none |
| 6 | Alpha… | 68.0–70.6 | 1× | High-five while networking | gamma 0.60 |
| 7 | Launchpad… | 100.8–102.2 | 1× | Pitch-night food table | none |
| 8 | Alpha… | 123.7–126.0 | 1× | Full-house crowd | gamma 0.84 |

2026-11-19: shot 2 was the networking crowd at the drinks table (Alpha… 24.0–26.9); swapped for the check shot at Kennedy's request. Exposure trims are ffmpeg `eq=gamma`.

The exposure trims bring the bright daytime shots down to the brightness range of the old loop, so the white headline stays readable without making the overlay darker than live. The encode is H.264 at CRF 28 (1080p and 720p, `-movflags +faststart`); the poster is the first frame.

### Small-screen fixes (no approval needed per AGENTS.md)

| Widths | Problem on the live site | Change |
|---|---|---|
| 768–1023px | Programs timeline squeezes 4 columns into ~150px each, so titles break to one word per line | 2×2 grid from 768px; the 4-column staircase starts at 1024px |
| 768–1023px | Space cards and the Day Pass card share a row, so descriptions wrap to 5+ lines | Day Pass card sits below the list until 1024px |
| 768–1023px | "Tech Startup Events" text box and event series box side by side, cramped | Stacked until 1024px; the two event series stay side by side |

Checked at 320, 390, 768, 1024 and 1440px with no horizontal scroll.

### Technical and accessibility changes (no visible difference)

- One `<h1>`; heading levels run h1 → h2 → h3 with no skips. The newsletter subtitle was an `<h3>` on the live site and is now a `<p>` with the same style, because it isn't a heading.
- Footer column titles ("BIC Community", etc.) are now `<h2>`s instead of bold text, so screen-reader users can jump to them.
- Explore cards: the whole card is clickable as before, but the link text is now the card title instead of an unlabeled image link (Lighthouse flagged "Links do not have a discernible name" on the live site).
- "LEARN MORE ▶" links carry hidden text naming their target (e.g. "about Office Space") for screen readers.
- Links that open a new tab say so to screen readers.
- Mobile menu: a real `<button>` with `aria-expanded`. Escape closes it, and focus stays inside the menu while it's open.
- Added a "Skip to content" link, shown on keyboard focus.
- Phone number in the footer is now a `tel:` link.
- Footer logo has `alt="Boyd Innovation Center"` (it was empty on the live site).
- Images are served as responsive WebP with explicit dimensions. Everything below the hero lazy-loads.
- Fonts (Space Grotesk, Space Mono) are self-hosted by Astro with preload and metric-matched fallbacks, instead of the Google Fonts `@import` and Squarespace font loader.
- The HubSpot tracking script was loaded twice and the LinkedIn loader twice; each now loads once (same IDs).
- Preview builds output `noindex` and a `robots.txt` that blocks crawlers. Building with `PUBLIC_SITE_ENV=production` removes both.

### Structured data

The live site had a hand-written `LocalBusiness` JSON-LD block that claimed **24/7 opening hours** (not shown anywhere on the site), used `https://www.boydinnovation.org/` (www), and pointed `logo` at an image in a different Squarespace site's library. It has been replaced by an `@graph` with:

- `NGO` (`nonprofitStatus: Nonprofit501c3`), legal name GrowCo Columbia, Inc., alternate name BIC, logo, address, phone, and `sameAs` for the three footer social profiles
- `Place` for 711 Saluda Ave in Five Points (no hours)
- `WebSite`

It still needs a run through Google's Rich Results Test and the Schema.org validator once a public preview URL exists.

### Performance (Lighthouse, mobile, 2026-10-27)

| | Live (Squarespace) | Astro build (local preview) |
|---|---|---|
| Performance | 32 / 45 / 47 | 72 / 98 / 98 / 98 |
| LCP | 19.3–21.3 s | 1.8–1.9 s (one outlier run at 4.2 s) |
| FCP | 5.3–6.6 s | 0.9 s |
| Total blocking time | 430–1,290 ms | 130–160 ms (one run at 520 ms) |
| CLS | 0–0.039 | 0 |
| Page weight | 10.4 MB | 2.9 MB (1.2 MB of it is the hero video) |
| Accessibility | 96 | 96 (remaining issue: label contrast, open question 1) |

The Astro numbers come from a local server, so they will shift on real hosting. They will be re-measured on the preview deployment. Most of the remaining weight and blocking time is third-party scripts (HubSpot, Google, LinkedIn), whose timing is unchanged on purpose.

### Live-site issues noticed, not changed

- The HubSpot reCAPTCHA shows "This reCAPTCHA is for testing purposes only" on the live site too. This is a HubSpot account setting.
- `/home` returns a full duplicate of the homepage (HTTP 200) and is listed in the live sitemap. It is now a 301 to `/` (see Redirects).
- `og:image` / `twitter:image` point to an `http://static1.squarespace.com/...` URL. They are kept exactly as instructed, but **they will break when the Squarespace site is cancelled** (open question 4).

### Open questions

1. **Contrast:** the "ECOSYSTEM ENGAGEMENT" label (green `#59FF66` on `#ECF6F2`, about 1.3:1) and "IDEATION" (blue `#0099FF`, about 2.9:1) fail WCAG AA (4.5:1). Keep as live, or darken only the label text and keep the dots in the brand colors?
2. **Probable live-site mistakes, kept as-is for now:**
   - The Tech Beans "LEARN MORE" button links to `/tech-on-tap`.
   - In "Product Jam" and "Growth Jam", only the first word is linked.
3. **Mobile order and content:** on phones the live explore cards show Space, Programs, Events; the rebuild uses the desktop order (Programs, Space, Events) on every screen, per the "same order on every screen" rule. The Day Pass description is also hidden on phones on the live site, and that is preserved.
4. **og:image hosting:** keep the Squarespace URL until launch and switch to a self-hosted copy of the same image at launch?
5. ~~**Hosting:**~~ Answered: Cloudflare (Workers static assets, deployed from `main`). Redirects live in `public/_redirects` (see Redirects).
6. **Tracking:** does GTM already fire GA4 `G-PEHD1QDBW8`? Is LinkedIn partner `7841314` or `7872946` obsolete? (See INTEGRATIONS.md.)
7. **CMS:** editing `home.yaml` requires Git. If non-technical editors need a web UI, the Git-based options that fit this setup are Decap CMS (free), TinaCMS and CloudCannon. The choice can wait until more pages are migrated.

## Programs (`/programs`)

Reference: live site captured 2026-10-27 at 1440px and 390px. Title, meta description, canonical and social tags are copied exactly.

### Approved redesign of the program timeline (Kennedy, 2026-10-27)

The light "programs by stage" section was rebuilt as a **tidied timeline**. It keeps the same programs, copy, order, stage colors and color rail. What changed:

- Each stage is an even two-column grid with equal card heights. On the live site, card widths changed from row to row and the rows were ragged.
- Every card has the same layout: title and corner badge on one row, description, then buttons at the bottom. The live site had a large gap above each title and a two-line "Next cohort: Spring 2027" badge.
- **Apply is the main button** (filled green) and Learn more is outlined beside it. Apply now comes first; on the live site the two were identical outlined buttons stacked with Learn more on top.
- The rail runs continuously to the end of the Traction cards. On the live site it stopped partway, and it was made of five images; it's now CSS.
- Card text stays at the live size (about 12.5px), as chosen.
- **Hero stage cards now link** to their stage (`#ecosystem-engagement`, `#ideation`, `#launch`, `#traction`).
- **Hero "Book a Tour" fixed:** on the live site it had no link and no pop-up, so it did nothing. It now goes to `/book-a-tour`, like the header button.

### Fixes and technical changes

- **Mobile badge mix-up fixed:** on phones the live site showed Growth Jam as "Coming soon" and the Traction cohort as "Fall 2026", the reverse of desktop. Desktop is correct, and each badge now belongs to its card, so this can't happen again.
- HubSpot pop-ups are real `<button>`s carrying HubSpot's `hs-cta-trigger-button-<id>` class, set in content (`hubspotCta: programInterest`). The site-wide footer script that added those classes to Squarespace block IDs is no longer needed.
- Headings: h1 → h2 per stage → h3 per program, then h2 Recurring Programs. "Interested in upcoming programs at the BIC?" stays an h3, as on the live page. Lighthouse flagged a heading-order issue on the live page; the rebuild passes.
- The hero photo had `alt=""` on the live site; it now has a plain description.
- "Members only" cards no longer have a fixed height on phones (the live site left a large empty area under the text).
- Photo strip: same five photos edge to edge on desktop (2:3:3:3:2 widths); a two-column collage on phones.
- Structured data: `BreadcrumbList` (Home > Programs) and an `ItemList` of the ten programs with their visible descriptions.
- The hero's texture background is 800px wide on phones and 1920px on larger screens, so it doesn't slow the hero photo.

Small-screen check: 320, 390, 768, 1024 and 1440px with no horizontal scroll.

### Performance (Lighthouse, mobile, 2026-10-27)

| | Live | Astro (local preview) |
|---|---|---|
| Performance | 55 / 56 | 98 / 99 / 99 |
| LCP | 20.4–20.5 s | 1.7 s |
| FCP | 4.9 s | 0.9 s |
| Accessibility | 98 | 100 |
| Page weight | 3.3–4.0 MB | 2.1 MB |

### Open questions

8. **HubSpot "Program Interest" form names don't match the page:** the form offers "Product Seminar", "Growth Seminar", "Stage-Based Mastermind Groups" and "Advisor Office Hours", but the page says Product Jam, Growth Jam, Stage Based Peer Groups and Advisor Fridays. This needs updating in HubSpot.
9. **Stage label contrast** (see question 1): the green "ECOSYSTEM ENGAGEMENT" heading and the white-on-blue badges have the same contrast issue as the homepage labels.

## Policy pages (2026-12-23, from Sam's "BIC policy pages: text for the website", Dec 23, 2026)

**Not live. Nothing goes live until Sam approves the text, and all four go live together.**

- New text, word for word from Sam's doc, for /terms-and-conditions and /privacy (replacing the live text). Two new pages: /rules-and-regulations (the 301 to Terms & Conditions in `public/_redirects` is removed) and /data-communications-agreement. Same template as the existing legal pages ([legal].astro).
- "Last updated" sits directly under each headline (new `updated` field). Set to "December 23, 2026", the day all four went live.
- The "Address: boydinnovation.org/…" lines in the doc aren't shown on the pages; the address is the page's URL. Ask Sam if they should be shown.
- Addresses mentioned in the text (the other policy pages, community@) are links. The footer has a new row linking all four pages (`legalLinks` in site.ts), above the nonprofit lines; links are padded to 24px tall.
- Old versions kept in `src/content/legal/archive/` (not published): Terms as live from 2026-11-30, Privacy "Last updated May 28, 2026". The original Rules and Regulations text from before the redirect wasn't in this project, so there's no archived copy of it.
- **Ad tracking check (doc item 9), done 2026-12-23 by loading boydinnovation.org and recording network requests:** the **LinkedIn Insight Tag** runs (partner IDs 7841314 and 7872946; requests to px.ads.linkedin.com) and **Google Ads** runs (AW-18304813097: remarketing/view-through conversion requests to googleads.g.doubleclick.net, plus the newsletter conversion). HubSpot's ad pixel loader (js.hsadspixel.net) loads too. **Meta/Facebook does not run** (no requests to facebook.net, no `fbq`). The new Privacy Policy names neither LinkedIn nor Google Ads, and says BIC doesn't share information for marketing. **Sam must be told before the policy goes live**, per the doc.
- **Sam's reply (via Kennedy, 2026-12-23): "Go ahead and make changes as needed … please do fix anything that's off."** Changes made to Sam's text:
  - Privacy: "How We Collect It" now lists HubSpot tracking code, Google Ads and the LinkedIn Insight Tag; "How We Use It" adds measuring ads and showing BIC ads to past visitors; "Information Sharing" replaces "We do not sell or share your personal information with third parties for marketing or promotional purposes" with "We do not sell your personal information" plus a paragraph naming Google Ads and the LinkedIn Insight Tag; "Your Choices" adds a line on blocking cookies and managing ad settings. If a Meta Pixel is turned on later, add Meta to those spots.
  - Terms: the opening now names GrowCo Columbia, Inc. d/b/a Boyd Innovation Center (as the other pages do) and defines "Premises" and "Services", which the Terms used without defining.
  - Data and Communications: "the following Terms" → "the following terms" (so it isn't read as the Terms & Conditions page); "attorney’s fees" → "attorneys’ fees" to match the Terms.
  - Rules: "You"/"Your" in the middle of sentences made lowercase, as in the rest of the page (no defined term "You").
  - **Not changed, flagged:** the Data and Communications agreement names Richland County courts; the Terms name South Carolina law but no court. Adding a venue to the Terms would be a legal change for Sam to decide.

## Space (`/space`)

Reference: live site captured 2026-10-27 at 1440, 1024, 768 and 390px. Title, meta description, canonical and social tags are copied exactly. Section anchors are kept: `#coworkingplans`, `#officerentals`, `#conferencerooms`, `#eventspace`, `#virtualtour`. The homepage links to the first four.

### Layout fixes (Kennedy asked for layout issues to be fixed, 2026-10-27)

| Area | Problem on the live site | Rebuild |
|---|---|---|
| Office Space, 768px and up | The 3–6 Person card overlapped the 1–3 Person card; the zig-zag rows had different heights | **Approved:** alternating rows (details + photo, photo + details) of equal height that never overlap |
| Office Space, 768–1023px | The availability tags wrapped one letter per line ("Availab / le") | The tag sizes to its text |
| Office Space, phones | Large empty space under each card (fixed heights) | Cards size to their content; photo above each card |
| Coworking Plans, all widths | The "10 day per month" callout covered the last line of the Coworking Membership card (and two lines at 768px) | The callout still straddles the card's bottom edge, but space is reserved so it never covers text |
| Coworking Plans, 768–1023px | Three plan cards squeezed into narrow columns | Stacked until 1024px |
| Amenities, 768px | The heading broke as "Amenitie / s" | Fixed |
| Amenities icons | 35px PNGs, blurry on retina screens | The same Google Material Symbols as crisp inline SVG, in brand blue |
| Conference Rooms, 768–1023px | Rates box alone in a half-width row | Full width under the two rooms |
| Member logos | Tiles of different heights at some widths | Equal tiles |
| "Book a Tour" (plans and offices) | Two separate buttons, one shown on desktop and one on phones | One button that moves (beside the heading on desktop, after the list on phones) |

### Other changes

- **Member companies** are a content collection (`src/content/members.yaml`), one entry each with name, logo and order. Optional `url` makes the logo a link (labeled "website, opens in a new tab"); optional `description` is read by screen readers. Logo alt text is the company name, per AGENTS.md. No links yet, as on live (approved).
- **Event venue accordion** uses native `<details>`, so it works with the keyboard and screen readers without JavaScript.
- **Inquire** opens the HubSpot event space inquiry pop-up (CTA `217149021356`) from a real `<button>`.
- **Virtual tour** iframe (`3d.emrynvs.com`) is kept, loaded lazily, with the same title.
- **Images:** six photos were served as 5–8 MB PNG files named `.jpg`. They are converted to JPEG sources and served as responsive WebP. The duplicate large conference room photo is stored once.
- **Structured data:** `BreadcrumbList`; the building's `Place` with its amenities, two `MeetingRoom`s and two `EventVenue`s (capacities as shown); and an `OfferCatalog` of the three memberships and three offices with their monthly prices.
- Plan and office prices were `<h4>` headings on the live site; they're now plain text styled the same, so the heading order is h1 → h2 → h3 with no skips.

Small-screen check: 320, 390, 768, 1024 and 1440px with no horizontal scroll.

### Performance (Lighthouse, mobile, 2026-10-27)

| | Live | Astro (local preview) |
|---|---|---|
| Performance | Couldn't be scored (4 runs; no LCP recorded) | 97 / 98 |
| LCP | — | 2.1–2.2 s |
| FCP | 13.1–13.3 s | 0.9 s |
| Accessibility | 98 | 96 (contrast, open question 10) |
| Page weight | 5.0–5.2 MB | 2.4–2.8 MB |

### Open questions

10. **Contrast:** the white text on the blue availability tags and the blue office prices (`#0099FF` on light backgrounds, about 2.9:1) fail WCAG AA, the same issue as questions 1 and 9. One decision could cover all three pages: keep brand blue/green for shapes and fills, and use a darker shade for small text on light backgrounds.
11. **Office availability changes often** ("0/1 Available", "Starting Nov 1"). It's in `space.yaml` now. If it changes weekly, it may belong in the CMS (question 7).

## Events (`/events`)

Reference: live site captured 2026-10-27 at 1440, 768 and 390px. The title (`Events | Boyd Innovation`) and og:image are copied exactly. Anchors `#calendarfeed` and `#newsletter` are kept; the newsletter section on every page now has `id="newsletter"`, as on live.

### Events as content

Each event is one file in `src/content/events/` (title, date label, start/end time, location, description, image, buttons, and section: recurring or upcoming). This replaces two hand-edited Squarespace code blocks of HTML.

**Past events (approved, 2026-10-27):** the live page's script dims an event once it ends and removes it 48 hours later. Two events had malformed dates (`2026-010-10`), so Palmetto Hacks (Oct 10) and Speak Up Lab (Oct 12) were still showing. The rule now applies to every event:
- At build time, events more than 48 hours past are left out of the HTML.
- In the browser, a small script dims and removes events that pass after the last build. A section with nothing left disappears.
- Times are compared as Columbia, SC (Eastern) wall-clock time, as on live.
- The two past events' files stay in the repo so they can be reused or deleted. Tech on Tap (Oct 22) is also past and hidden; its file needs the next date and Eventbrite event.

The site should be **rebuilt daily** once hosted (a scheduled deploy), so the HTML stays current between edits.

### Fixes

- Image alt text: Palmetto Hacks was labeled "Speak Up Lab" and Startup Sprint "Next Venture Summit". Each now uses its event's name.
- Hero headline broke as "communit / y" on phones; fixed.
- Calendar section: the live page reserved a large empty area under the button for the dropdown. It's removed; the menu overlays the content instead.
- A lone event in a section is capped at two-column width instead of stretching across the page.
- The calendar dropdown is a disclosure button (`aria-expanded`) with a list of links. Escape closes it and returns focus; a click outside closes it. The live version used `role="menu"` without arrow-key support.

### Eventbrite

- Register buttons for Tech Beans and Tech on Tap open Eventbrite's checkout pop-up, as on live. They are real links to the Eventbrite event page, so they still work before the widget loads or without JavaScript. This replaces the live page's `<noscript>` fallback links.
- `eb_widgets.js` loads only on pages that have such a button, once the page is idle. On live it loaded synchronously and blocked rendering. This doesn't change tracking: Eventbrite isn't a tracking tag.
- **Testing note:** Eventbrite's checkout returns a 403 when the page is served from `localhost`. It works under a real hostname (tested with a mapped domain), so test it on the preview deployment.

### Structured data

`BreadcrumbList`, plus an `Event` for each dated event that hasn't happened yet: name, description, image, start and end with the Eastern UTC offset, in-person, scheduled. Location is the BIC `Place`, or the named venue. Recurring events without a date get no `Event`.

### Performance (Lighthouse, mobile, 2026-10-27)

| | Live | Astro (local preview) |
|---|---|---|
| Performance | 55 / 55 | 92–93 (one cold run at 76) |
| LCP | 30.9–31.2 s | 2.9 s |
| FCP | 3.7 s | 0.9 s |
| Accessibility | 96 | 96 (blue date labels, open question 10) |
| Page weight | 8.0–8.2 MB | 1.9 MB |

What's left of the LCP time is render delay from the site-wide third-party scripts (HubSpot analytics, reCAPTCHA, Google tag).

### Open questions

12. **Meta description is empty** on the live Events page. AGENTS.md says to keep meta tags exactly, so it's empty here too, but this is the one page where writing one would clearly help SEO. Want me to draft one for approval?
13. **Tech on Tap** needs its next date and Eventbrite event; until then it doesn't show (its Oct 22 date has passed). The live Tech on Tap page now has November 19; see question 16.

## About (`/about`)

Reference: live site captured 2026-10-27 at 1440, 768 and 390px. Title, meta description, canonical and social tags are copied exactly.

### Content

- **Team** (`src/content/team.yaml`) and **Board of Directors** (`src/content/board.yaml`) are content collections, one entry per person, as AGENTS.md asks. Each person's order on the page is set by `order`.
- Mission copy, stats and hero text are in `src/content/about.yaml`.

### Fixes and technical changes

- **One `<h1>`:** the live headline was three separate `<h1>` elements. It's now one heading with three styled lines; the hand-drawn green underline under "scalable tech companies" is redrawn as an inline SVG.
- **"OUR MISSION" was huge on phones** (Squarespace scaled text); it's now the same small label at every width.
- **Email and LinkedIn icons:** the live icons were unlabeled image links (Lighthouse flagged "Links do not have a discernible name"). They're now crisp SVG icons with labels such as "Email Sam Herskovitz (sam@boydinnovation.org)" and "Sam Herskovitz on LinkedIn (opens in a new tab)". The email links no longer end in a stray `?`.
- **Stats** (1000+, 120+, 1.80M+, 230+) are a description list, so screen readers read each number with its label.
- **Board grid:** the centered short last row is kept, built with flexbox so it adapts to any number of directors. On phones it's two per row, as on live.
- **Alt text:** Melissa Pegus's photo had none and now names her. Joe Wilczewski's placeholder is a stock silhouette, not his photo, so it's now decorative (`alt=""`); his name is right beside it.
- **Structured data:** `BreadcrumbList`, `AboutPage`, and a `Person` for each team member (job title, email, LinkedIn, works for BIC) and each board member (affiliation, board role).

### Performance (Lighthouse, mobile, 2026-10-27)

| | Live | Astro (local preview) |
|---|---|---|
| Performance | 23 / 23 | 97 / 98 |
| LCP | 25.5–26.1 s | 1.9 s |
| FCP | 12.8–13.0 s | 0.9 s |
| Accessibility | 96 | 100 |
| Page weight | 3.4 MB | 1.9–2.0 MB |

## Book a Tour (`/book-a-tour`)

Reference: live site captured 2026-10-27. Title, meta description, canonical and social tags are copied exactly.

- Same photo hero as Space; the two pages now share one `PhotoHero` component. The headline weight matches live (medium here, bold on Space).
- **HubSpot Meetings scheduler** (`meetings.hubspot.com/kennedy-marren`) is embedded the same way as live, with HubSpot's embed script. Its link is in `src/content/book-a-tour.yaml`. On desktop HubSpot shows a narrow list of times rather than a calendar; that's HubSpot's own layout and matches live.
- **Fixed:** at 320px the scheduler made the page scroll sideways (HubSpot sets a 312px minimum width). On the narrowest phones the scheduler now uses the side margins.
- Space for the scheduler is reserved before it loads, so the page doesn't jump.
- Without JavaScript, a link to the scheduling page appears instead.

| | Live | Astro (local preview) |
|---|---|---|
| Performance | 51 / 51 | 96 / 96 |
| LCP | 21.8–29.3 s | 2.0 s |
| Accessibility | 100 | 100 |
| Page weight | 4.4–4.8 MB | 2.7–3.3 MB (most of it is HubSpot's scheduler) |

### Open questions

14. **Tour bookings go to Kennedy's personal HubSpot meetings link.** If tours should rotate across the team or survive a staffing change, a HubSpot team (round-robin) meetings link would be sturdier. It's a one-line change in `book-a-tour.yaml`.

## Events redesign (approved by Kennedy, 2026-10-28)

The Events page was rebuilt from concept A ("Series + agenda") on the design canvas, replacing the straight recreation. Reason: the live layout of big image cards looked empty with only one or two dated events, and the recurring series vanished when they had no date.

- **Hero:** the crowd photo is now a faint texture behind the text (no translucent panel or flywheel). "Subscribe to our calendar" is the green main button; "Event rentals" stays as the glass button.
- **Recurring Networking Events:** Tech on Tap, Tech Beans and Silicon Swamp always show, each with its cadence, description and a status line: "Next: Thu, Nov 12 · 6 PM", "Every Tuesday" or "Next date coming soon". When a series' next date passes, the card falls back to "Next date coming soon" by itself, both at build time and in the browser. New subheading: "Hosted at the Boyd Innovation Center, 711 Saluda Ave".
- **Around Columbia** (was "Startup Workshops and Founder Networking Events around Columbia, SC"; that text is now the subheading): an agenda list of dated community events with a generated date block, image, details and button. Events still dim after they end and disappear 48 hours later.
- **Closing band:** the calendar feed ("Sign Up for Our Calendar Feed", live copy) beside a new "Host your event at the BIC" box. Its capacities come from the Space page.
- **Kept from live:** all copy except the new section heading and subheadings, every link and Eventbrite pop-up, the calendar options, the photo strip and the `#calendarfeed` anchor.
- **Accessibility:** the blue date labels that failed contrast are gone. Date blocks have full spoken dates for screen readers (for example "Friday, November 13 – Saturday, November 14, 2026"). Lighthouse accessibility is 100, and performance is 94–97 (LCP 2.2–2.4 s) on the local preview.
- **Content model:** recurring and community events are separate shapes in `src/content/events/`, documented in CONTENT.md.

Open question 15: **Silicon Swamp's cadence** is shown as "THURSDAY EVENINGS". The live site doesn't say how often it meets; confirm with its organizers (`src/content/events/silicon-swamp.yaml`).

## Site-wide fix: canonical and og:url (2026-10-29)

In the production build, every page's canonical link and `og:url` ended in `.html` (for example `https://boydinnovation.org/about.html`, and `/index.html` for the homepage), because the build writes one `.html` file per page. The dev server doesn't show this, which is why the earlier checks missed it. [BaseLayout.astro](src/layouts/BaseLayout.astro) now drops the `.html`, so all pages match live again (`https://boydinnovation.org`, `https://boydinnovation.org/about`, ...). The sitemap was already correct.

## Tech on Tap (`/tech-on-tap`)

Reference: live site captured 2026-10-29 at 1440 and 390px. Title, (empty) meta description, canonical and social tags are copied exactly.

**Kept as it is on live, at Kennedy's request (2026-10-29):** the "Recent Event: October Tech on Tap" recap is out of date. It will be the first thing updated after launch, as a trial of the editing workflow. Everything is in `src/content/tech-on-tap.yaml` (see CONTENT.md).

### Rebuilt and fixed

- **Video:** on live it was a Squarespace-hosted stream (2 min 20 s, with sound, click to play). It's now a self-hosted MP4 (`public/video/tech-on-tap.mp4`, 1080p, 23 MB, under the 25 MiB per-file limit some hosts set). It downloads only when someone presses play; until then only the poster loads. The poster now fills the frame as on live (it's a 3:2 photo in a 16:9 player).
- **Captions added (needs review):** the video is an interview with no captions on live, which fails WCAG 1.2.2. A captions track (`public/video/tech-on-tap.en.vtt`) was made from a machine transcript. It is off until a viewer turns on CC, so nothing looks different. **Someone should proofread it before launch**; in particular 0:33 reads "people led to hand", probably "people lent a hand".
- **Speakers:** photos link to LinkedIn and logos to each company, as on live. On live every one of those images had empty alt text, so the links had no names. They now read, for example, "Laura Boccanfuso on LinkedIn (opens in a new tab)" and "VAN Robotics website (opens in a new tab)". Speaker order is the visible order (Laura, Ben, Dan); the live HTML order was different.
- **Headings:** the recap heading was two `<h2>`s; it's now one heading on two lines. Speaker names are `<h3>`s, and "Tech on Tap is for you if:" and "Event Details" are `<h2>`s instead of bold paragraphs. The look doesn't change.
- **Register buttons:** both are real links to the Eventbrite event and open Eventbrite's checkout pop-up, as on live. On live the two buttons shared one element id and `eb_widgets.js` loaded twice, blocking rendering. Now the script loads once when the page is idle, and each button works on its own. The pop-up code is shared with the Events page ([EventbriteCheckout.astro](src/components/EventbriteCheckout.astro)).
- The ➡️ markers in Event Details are decorative, so screen readers skip them.
- In the right-hand box, the Register button lines up with the text. On live it was indented about 25px.
- **Hero Register button and next-session line (Kennedy's request, 2026-12-22):** for the January 2027 session, the hero shows a green Register button (Eventbrite checkout) above MORE EVENTS, which becomes the outlined glass style while there's a Register button. A new upcoming-session section between the hero and Past Events shows a photo from a past Tech on Tap (Kennedy's pick, 2026-12-22) beside the date, the heading "January Tech on Tap" (new wording), the time, the address (date, time and address in one plain style) and another Register button with a thin black border like READ THE RECAPS (`hero.next`; an optional `speaker` line can be added once one is booked). Both disappear on their own once the session's end time has passed. The photo is cropped to 4:3 above the text below 896px, and fills the left half of the card beside the text from there up. The supplied photo is 1024px wide, a little soft on 2× screens; swap in the full-size original if there is one. Checked at 1440, 1024, 768, 414, 375 and 320 with no horizontal scroll.

### Small-screen fixes

| Widths | Problem on the live site | Change |
|---|---|---|
| under 768px | Speaker photo and name cards zig-zagged in a cramped 2-column grid; the VAN Robotics logo was cut off and "Laura Boccanfuso" broke over two lines | Each speaker is a row of photo and card; three across from 576px |
| under 768px | The intro box had a fixed height with a large empty area below the text | Boxes fit their text |
| under 768px | The second Register button sat outside its box | Inside the box, as on desktop |
| 768–1023px | (Two boxes side by side would be cramped) | Boxes stacked until 1024px |

Checked every 8px from 320 to 1440 with no horizontal scroll; screenshots at 320, 390, 768, 1024 and 1440.

### Structured data

`BreadcrumbList`, plus an `Event` for the session in the hero (date, times, BIC as place and organizer, Eventbrite link) while that date is still ahead.

### Performance (Lighthouse, mobile, 2026-10-29)

| | Live | Astro (local preview) |
|---|---|---|
| Performance | 27 / 27 | 94 / 94 / 94 |
| LCP | 25.2–25.3 s | 2.7–2.8 s |
| FCP | 10.8–11.1 s | 1.1 s |
| Total blocking time | 2,610–2,640 ms | 120–150 ms |
| Accessibility | 97 (unnamed image links) | 97 (blue "Thank you" line, question 19) |
| Page weight | 56.7 MB | 1.8–2.0 MB |

On live, Squarespace's player downloads the whole video as soon as the page opens; that's most of the 56.7 MB. The LCP element is now the video poster (960px WebP, 84 KB, preloaded). What's left of its time is bandwidth shared with the site-wide Google scripts, as on the Events page.

### Open questions

16. **The two live pages disagree about the next Tech on Tap.** This page says Thursday, November 19 (Eventbrite event `2003836042545`). The live Events page still shows October 22 (`2001623057447`), so on the rebuilt Events page the card says "Next date coming soon". Each page is kept as it is on live. Should the Events card get November 19 too?
17. **The November Eventbrite event isn't live.** Its page returns 404, and the Register pop-up says "the page or event you are looking for was not found". This happens on the live site too. Publish the event on Eventbrite, or update the link.
18. **Empty band below the boxes:** on live there's about 290px of empty navy below the two boxes on desktop (left over from Squarespace's grid). It's kept for fidelity. Tighten it to match the space above (about 95px)?
19. **Contrast:** "Thank you to our panel speakers!" is brand blue on the light background (2.7:1; large text needs 3:1). It's the same issue as question 10.

## Startup Sprint (`/startup-sprint`)

Reference: live site captured 2026-10-29 at 1440 and 390px. Title, meta description, canonical and social tags are copied exactly.

### Rebuilt and fixed

- **Sponsor logos:** on live, a code block of JavaScript built the scrolling logos. They're now plain HTML with a CSS animation, at the same speed (35px per second), with no script.
  - **The live logo links were broken:** each pointed to placeholder text (`SWEETWATERS_SITE_URL`, `INTEGER_SITE_URL`, ...), which leads to a 404 page. Until real addresses are added, the logos aren't links. Add a `url` to each sponsor in `startup-sprint.yaml` to link them (see question 20).
  - The scroll pauses on mouse hover and when a keyboard user tabs into it. Visitors who have reduced motion turned on see one still, centered row. On live the animation simply stopped, leaving logos cut off at the edges.
  - Screen readers hear each sponsor once. The repeated copies that make the loop seamless are hidden from them.
- **Application form:** the same HubSpot form (`08b4d195-…`) at `#application`. Its height is reserved before it loads (882px on desktop, 1114px on phones, as measured on live), so the page doesn't jump. HubSpot's form script was loaded twice on live (in this embed and in the newsletter); it's now loaded once.
- **Apply Now** links to `#application`. On live it linked to `/startup-sprint#application`, which goes to the same place.
- **Alt text:** every image on live had empty alt text. The CIU × BIC logo now reads "Columbia International University × Boyd Innovation Center", and the photos are described. The flywheel graphic stays decorative.
- **Headings:** h1, then h2 for each section, with "Startup Sprint is for you if:" kept as an h3 as on live (no levels skipped).
- **Images:** the team photo was a 1.1 MB PNG; it's stored as a JPEG and served as responsive WebP like the rest of the site.

### Small-screen fixes

| Widths | Problem on the live site | Change |
|---|---|---|
| under 768px | The CIU × BIC logo was placed above the page title | Desktop order: title and tagline first, then the logo, with the flywheel in the bottom corner (same order on every screen, and the h1 comes first for screen readers) |
| 320px | (The title would break onto two lines) | Title size lowered at the narrowest widths so "Startup Sprint" stays on one line |

Checked every 8px from 320 to 1440 with no horizontal scroll; screenshots at 320, 390, 768, 1024 and 1440.

### Structured data

`BreadcrumbList`, plus an `Event` for November 13–14 (5:30 pm Friday to 5 pm Saturday, from the Day 1 and Day 2 text): description, team photo, BIC as place and organizer, and the four sponsors. The start and end are in `event` in `startup-sprint.yaml`; update them with the dates in the text (see CONTENT.md).

### Performance (Lighthouse, mobile, 2026-10-29)

| | Live | Astro (local preview) |
|---|---|---|
| Performance | 53 / 55 | 98 / 99 |
| LCP | 23.7–24.6 s | 1.1 s |
| FCP | 5.7–5.8 s | 1.1 s |
| Total blocking time | 190–230 ms | 120–130 ms |
| Accessibility | 100 | 100 |
| Page weight | 3.9–4.1 MB | 1.7–1.9 MB |

### Open questions

20. **Sponsor website addresses:** what are the links for Sweetwaters Coffee & Tea, Integer Technologies, Security Federal Bank and Snaply Sites? Their logos become links once these are added.
21. **Pausing the sponsor scroll (WCAG 2.2.2):** moving content that runs longer than 5 seconds needs a way to pause it. Hover and keyboard focus now pause it, but phone users have no way to. A small pause button beside the logos would fully meet the guideline. It would be a visible addition, so it needs approval.

## Redirects (2026-10-29)

All redirects are in [public/_redirects](public/_redirects), which Cloudflare reads at deploy time. 343 rules (as of 2026-10-30), tested against `wrangler dev`. Sources:

- **Squarespace URL Mappings** (export pasted by Kennedy, 2026-10-29): all 29 rules carried over unchanged, including the two external ones (`/showcase` to Eventbrite and `/friendsgiving` to a Google Sheet, which stays a 302). Squarespace redirected to `http://`; the new rules go to relative paths, so visitors stay on `https` with no extra hop.
- **Trailing slashes:** Squarespace matched `/about-us` and `/about-us/` alike, but Cloudflare matches exactly. Each mapping therefore has a second line with the slash, plus `/events/` to `/events`. Real pages need no rule, because `/about/` already redirects to `/about` (Cloudflare uses a 307 there).
- **Leftover duplicates:** `/home` to `/` and `/programs-1-1` to `/programs`. Live serves full copies of those pages at these URLs. `/programs-1` was already in the URL Mappings.
- **Search Console "Not found (404)" export** (last crawled through 2026-10-23): 149 rows, 111 unique paths once `www`, `http` and tracking parameters are removed.
  - 56 are event pages that moved from `/events/<slug>` to `/event-calendar/<slug>`. These are handled by a single `/events/*` pattern rule, which also catches old event links Google hasn't reported.
  - 42 have Squarespace duplicate suffixes (`-xxxxx`, sometimes chained). 16 blog ones were already in the URL Mappings. The 26 event ones were generated from the export, each pointing to the page that exists in the live sitemap.
  - `/events/startups-on-tap-july-22-2026` went to its renamed page, `/event-calendar/startups-on-tap-2026-07-22`. That page wasn't kept (see "Past event pages"), so it now goes to `/tech-on-tap`.
  - Unused event-page drafts (`/meetups`, `/trial-event-coworks`, per Kennedy) and four deleted events go to `/events`. Google may report these as soft 404s, which is harmless.
  - `/blog/category/*` goes to `/blog`.
  - The deleted sponsorship PDF `/s/startup-sprint-sponsorhsip-bic.pdf` goes to `/startup-sprint`. If the PDF turns up, host it at that path and remove the rule.
  - `/events/tech-`, `/office-` and `/new-dropdown` are half-typed drafts and are left as 404s on purpose.
  - Result: 109 of the 111 paths redirect to a URL in the live sitemap; the other 2 return 404.
- **Not handled here:** `www.boydinnovation.org` to `boydinnovation.org`. Squarespace does this today; on Cloudflare it is a domain-level redirect rule, set up at launch.
- **Old event pages (2026-10-30):** see "Past event pages" below. The 26 suffix rules that pointed at an event page that wasn't kept now go straight to its final target.
- **Sitemap address (2026-10-30):** Squarespace's sitemap was `/sitemap.xml`, which Search Console has on file. Astro writes `/sitemap-index.xml`, so `/sitemap.xml` serves the same file (a 200 rewrite, not a redirect).
- **Preview check (2026-10-30):** against the Cloudflare preview, all 147 live sitemap URLs work (82 directly, 65 retired event pages in one redirect), all 341 redirect rules land on a working page in one hop, and 109 of 112 unique Search Console 404 paths now redirect to working pages; the other 3 are the intentional 404s above.
- **Order matters:** the first matching rule wins, and Cloudflare checks plain rules before rules with `*`, so the two pattern rules stay at the bottom of the file.


## Blog (`/blog`, 44 posts, tag pages) (2026-10-29)

All 50 live blog URLs (the list, 44 posts and 5 tag pages) are rebuilt and return 200 on the Cloudflare build, with the live titles and canonicals. Descriptions, social images and some page structure were then changed on purpose for SEO (Kennedy approved, 2026-10-29; see "SEO changes" below).

### How it's built

- **One folder per post:** `src/content/blog/<slug>/index.mdx` (Markdown plus two components), with that post's images next to it. A new post is a copy of `src/content/blog/_template`. CONTENT.md explains this for the team, and `.claude/skills/new-blog-post/SKILL.md` tells Claude Code (including in the browser) how to add one.
- **Imported, not retyped:** a one-off script read Squarespace's JSON export of all 44 posts, converted the text to Markdown, and downloaded 205 images (at most 1500px wide). It also checked every computed `<title>` against live, with no differences. The script stays in the session scratchpad and isn't part of the site. **Don't re-run it**: the posts have since been edited by hand (typos, descriptions, tags), and new posts go through the template.
- **Post components:** `<Figure>` (full width, floated left or right, or centered at a set width, with the Squarespace crop and corner radius where live has them) and `<Gallery>` (the recap slideshows: 9 galleries, photo counts identical to live).
- **List pages:** 10 posts per page, as on Squarespace. Squarespace's "Older Posts" went to `/blog?offset=…`, which a static site can't serve, so later pages are now `/blog/page/2`…`/5`, and `/blog/tag/<Tag>/page/2` for tags. `?offset=` links still open `/blog`, which shows page 1.
- **Tag URLs with `+`** (`/blog/tag/Tech+Incubator`): Cloudflare would redirect these to `%2B`. A small build step (`src/lib/plus-sign-rewrites.mjs`) adds rewrites so they're served at the live address with a 200.
- **Markdown settings:** "smart" punctuation is off (it changed `--` in a press release to `—`), and so is automatic linking of plain email addresses and URLs (live shows several founder emails as plain text).

### Fixes (no visible change, or small-screen only)

- **Heading structure:** live posts jump from the title `<h1>` straight to `<h3>`, and some go back up to `<h2>` later. A build step renumbers each post's headings so they run 2, 3, 4 with no skipped levels. Each heading keeps the size the author chose, through a class. Blog list cards were each an `<h1>` on live; they're now `<h2>`.
- **Invisible text on live:** some headings and links use Squarespace's "dark accent" color, which is the same navy as the background. Examples are the seven "Sprint Block #1–7" headings in the Spring 2026 Startup Sprint recap, and the Bivvy and Pathly links in a press release. **They're shown in the normal text color in the rebuild.** This makes text visible that live hides by accident. Revert it if that was intentional (see question 22).
- **Alt text:** live has none on images inside posts. All 33 now have it, mostly the words in each "Founder Spotlight" graphic. Slideshows are labeled ("Photos: <post title>"), and each thumbnail is a button ("Show photo 3 of 15").
- **Links:** links to other sites open in a new tab, as on live, and now tell screen readers so. "Read More" links include the post title for screen readers. 22 internal links that went through a redirect (`/launchpad-cola`, `/membership`, `/donate`, old `/events/…` addresses) now go straight to the final page.
- **Small screens:**
  - Blog hero, about 320–414px: live breaks "Highlightin-g" across lines. The headline now shrinks just enough to keep its longest word whole.
  - Post titles at all widths: same rule, so long words never break mid-word.
  - Post pages at 320–360px: the previous/next links hyphenate long words instead of widening the page. One post's long URL link text now wraps.
  - All 59 blog pages were checked at 320, 360, 375, 414, 768 and 1024px. The ten most varied were also checked every 8px from 320 to 1440. No sideways scrolling.

### Deviations

- **Slideshow thumbnails** are equal-width squares in one strip, scrollable on phones. Live's strip sizes them unevenly.
- **Squarespace spacer blocks** (26, mostly between entries in the cohort posts) aren't carried over, so those posts are a little tighter vertically. Text, order and dividers are unchanged.
- **Scroll fade-in animations** on live aren't recreated, as on the other pages.

### Structured data

Posts: `BlogPosting` (headline, published and modified dates, image, tags, with BIC as author and publisher) and `BreadcrumbList`. List and tag pages: `Blog`, `CollectionPage` with an `ItemList` of the posts shown, and `BreadcrumbList`.

### Performance (Lighthouse, mobile, 2026-10-29)

| Page | Live | Astro (local Cloudflare) |
|---|---|---|
| `/blog` | 51 perf, LCP 24.0 s, 5.6 MB, a11y 96 | 96 perf, LCP 2.4 s, 1.9 MB, a11y 100 |
| `/blog/tech-on-tap-july-2026` | 48 perf, LCP 25.3 s, 3.8 MB, a11y 98 | 98 perf, LCP 1.9 s, 2.1 MB, a11y 100 |

### SEO changes (approved by Kennedy, 2026-10-29: "make the SEO improvements you think make the most sense")

- **Meta descriptions:** 5 posts had one on live, and those are kept word for word. The other 39 were blank on live, so Google wrote its own snippet. Each now has a description copied from the post's own opening sentences (150–200 characters). No new wording, except the Fall 2025 cohort post, whose description lists the first eight companies by name. These also become `og:description` and appear in the RSS feed.
- **Visible publish date** under each post title ("July 22, 2026"). Live showed dates only on the blog list.
- **Topic tags:** 8 new tags group the series: Tech on Tap, Startup Sprint, Launchpad COLA, Founder Spotlight, Marketing and SEO, Founder Wellbeing, Press Releases and BIC News. Each gets a tag page (for example `/blog/tag/Tech+on+Tap`). The 5 live tags are unchanged and still list the same posts. Tag pages show the tag above the headline ("BLOG / TECH ON TAP") and have a short description. Later list pages say "Page 2" in their titles, so no two pages share a title.
- **Tag links and "Related Posts" under each post:** two posts chosen by shared tags (rarer tags count more), never the two already linked by the previous/next links. Previously, older posts could only be reached through four or five "Older Posts" pages.
- **Social images:** posts now use their own cover image, served from this site at 1200px (`og:image`, `twitter:image`), with `summary_large_image` cards, instead of Squarespace CDN links that stop working when Squarespace is cancelled. They're absolute `https://boydinnovation.org/_astro/…` URLs, so they only resolve once the domain points at Cloudflare. The blog list and other pages still use the Squarespace URL (question 4).
- **RSS feed** at `/blog/rss.xml`, listed in every page's `<head>`. The old Squarespace feed (`/blog?format=rss`) can't be redirected, because Cloudflare redirects can't match on query strings.

### Typos fixed (2026-10-29, approved by Kennedy)

Found with a dictionary check plus checks for repeated words and common slips. Names and URLs weren't changed.

| Post | Was | Now |
|---|---|---|
| nautiq-ai-launchpad-spotlight | busienss; a valueable asset | business; a valuable asset |
| meet-launchpad-cola-fall-2025 | electromanetic | electromagnetic |
| tech-on-tap-july-2026 | from planing and establishing | from planning and establishing |
| tech-on-tap-july-2026, tech-on-tap-may-2026 | Our check out our events calendar | Or check out our events calendar |
| tech-on-tap-may-2026 | but but he can | but he can |
| launchpad-cola-halfway | 7 AM and and leave; Shriha Ganesh Babu | 7 AM and leave; Shrihan Ganesh Babu (as spelled in the cohort post) |
| startup-sprint-spring-2026 | Goruchos; helped contributed to | Groucho’s; helped contribute to |
| founder-spotlight-jade-pruett-of-helloseo | Linkedin | LinkedIn |

Left as-is: the misspelled URL `/blog/tech-on-tap-novemeber-2025`, which is live and indexed; and "Yuri", which is used throughout the NeedNoMore spotlight while the cohort list says "Yurii" (it may be a nickname).

### Decisions

22. **"Dark accent" text:** shown in the normal text color (not hidden as on live).
23. **Slideshow photos:** labeled per slideshow ("Photos: <post title>"). The 128 photos don't get individual descriptions (Kennedy, 2026-10-29).

### Testing note

On 320px phones, HubSpot's popup overlay (`#hs-interactives-modal-overlay`, injected on every page) is 3px wider than the window. That makes `scrollWidth` report up to 341px, but the page can't be scrolled sideways, because `body { overflow-x: clip }` contains it (checked by trying to scroll). No change is needed. Remember this when an automated width check flags a page only some of the time.

## Contact, Deep Dive Workshops, Carolina Ventures, Event Guide, Links (2026-10-29)

All five live URLs are rebuilt. Titles, canonicals and social images match live, as do descriptions where live has one. Copy lives in one YAML file per page (see CONTENT.md). `/5points` and `/uscqr`, the QR code landing pages, are no longer needed (Kennedy, 2026-10-29) and now redirect 301 to `/`.

### Rebuilt and fixed

- **Contact:** the same HubSpot form, with its rendered height (532px desktop) reserved so the page doesn't jump. Adds `ContactPage` and breadcrumb structured data.
- **Deep Dive Workshops:** the Apply button is a real `<button>` that opens the same HubSpot Program Interest pop-up. Live wires a link with an empty `href` through the footer script.
- **Carolina Ventures:** Apply Now opens the Carolina Ventures application pop-up, the same way. On live, "Faber Center for Entrepreneurship" is an `<h2>` above the page's `<h1>`; it's now a styled line with the same look, so the `<h1>` comes first. The six schedule boxes are an ordered list in date order. Live's markup has them out of order, though they display in order.
- **Carolina Ventures description:** live has none. It now has one taken from the page's own first two sentences, as with the blog.
- **Links:** a logo `<h1>`, the three social icons (from the site config) and eight buttons. The live page has no heading.
- **Event Guide:** the quick-facts tiles are a description list (`<dl>`), and the AV photos keep live's overlapping pair. The parking section's background is the brand light mint `#ECF6F2` instead of live's off-brand gray `#F1F5F9`; the two are nearly identical.
- **Typos fixed (Event Guide):** "heres everything" is now "here’s everything". "The BIC team will coordinator will confirm" is now "The BIC team coordinator will confirm".
- **Alt text** written for every photo and the parking map. The map's alt text lists the parking spots it shows.

### Small-screen fixes

- **Deep Dive, phones:** live leaves about 150px of empty space above the Apply button. It now follows the text directly.
- **Carolina Ventures, ≤414px:** the headline is sized to stay on one line, as on live's phone layout.
- **Event Guide, phones:** the hero starts below the flywheel mark, so the mark doesn't overlap the headline.
- All five pages checked every 8px from 320 to 1440: no sideways scrolling.

### Deviations

- **Links button order:** the phone layout on live shows the buttons in a different order (Tech on Tap first). The rebuild uses the desktop order on every screen, per "same order on every screen". The order is in `links.yaml`.
- **Event Guide reading order:** on wide screens the photo sits on the left as on live, but the HTML (and screen readers) has the text first, which also matches live's phone layout.

### Performance (Lighthouse, mobile, 2026-10-29)

| Page | Live | Astro (local Cloudflare) |
|---|---|---|
| /contact | 48 perf, LCP 24.8 s, 3.3 MB | 97 perf, LCP 1.3 s, 1.6 MB |
| /programs/carolina-ventures | 50 perf, LCP 21.7 s, 4.2 MB | 97 perf, LCP 2.1 s, 2.2 MB |
| /deep-dive-workshops | 53 perf, LCP 23.8 s, 3.4 MB | 98 perf, LCP 1.5 s, 2.1 MB |
| /event-guide | 53 perf, LCP 23.8 s, 3.5 MB, a11y 96 | 96 perf, LCP 2.5 s, 1.8 MB, a11y 97 |
| /links | (live run failed) | 98 perf, LCP 1.5 s, 1.7 MB |

Accessibility is 100 on all except the Event Guide (97). Its one failure is the brand blue `#0099FF` on the light background ("PARKING AND GETTING HERE", the Passport Parking link), at 2.7:1, the same as live. See open question 1.

### Open questions

24. **Event Guide blue text contrast (2.7:1):** darken it, as asked in question 1 for the homepage labels?
25. **Links page:** "STARTUP SPRINT NOV 13-14" will go out of date after November 14; update or remove that button then.



## Past event pages (`/event-calendar/<slug>`) (2026-10-30)

Squarespace's event calendar had 79 event pages, all for past events (May 2025 to August 2026; it shows 0 upcoming). Kennedy decided (2026-10-30) to rebuild the significant ones and redirect the rest, instead of migrating all 79 or none.

### Kept (20 pages)

- **Tech on Tap:** all 11 (July 2025 to August 2026, with no session in December, April or June). Each names its speaker.
- **Launchpad COLA:** Pitch Night (Dec 2025) and the Spring '26 Startup Showcase.
- **Startup Sprint:** Fall 2025 and Spring 2026.
- **One-off events:** Carolina Entrepreneurship Summit, Gridlock Hackathon, Finance Deep Dive (Lanford Holloway), SEO Power Hour (HelloSEO) and Seeds vs. Silos (Adina Maynard). The rule for these "your call" events was to keep the ones whose page names a speaker or member host.

### Redirected (59 pages)

Repeated sessions whose pages share the same description: Tech Beans (13), Silicon Swamp (8), the AI workshops, the AWS, WordPress and Coffee & Connections meetups, and the remaining one-offs (BIC intro webinar, Founder Friday, Nelson Mullins office hours, Pitch It for Filmmakers, the Veteran workshop, SCRA fundraising workshop and USC internship fair). These go to `/events`. Advisor Fridays (13) and the Launchpad COLA sessions, application and kickoff pages (10) go to `/programs`, where Advisor Fridays is listed. Startups on Tap goes to `/tech-on-tap`. `/event-calendar` itself goes to `/events`.

Each slug has four rules (`/event-calendar/x`, `/events/x`, and both with a trailing slash), so no old link takes two hops. All 387 old event URLs were tested on `wrangler dev`: 20 return 200, and the rest reach a 200 page in one redirect.

**Changed from the list agreed on 2026-10-29**, after reading the pages:
- **BCSIA Cohort 5 Demo Day:** redirected. Its live description is a copy of the AWS User Group text, so there's nothing about the demo day to rebuild. If the real description turns up, it can be added back.
- **Startups on Tap (July 22, 2026):** redirected to `/tech-on-tap`. Its page is 30 words of generic series copy with no speaker.
- **Launchpad COLA Cohort 1 Kickoff:** redirected to `/programs`. Its text is the same as the Launchpad application pages.

### How it's built

- One folder per event, `src/content/event-calendar/<slug>/` with `index.mdx` and the poster (see CONTENT.md, "Past event pages"). Imported by a one-off script from Squarespace's JSON, like the blog. Don't re-run it; the files have been edited since.
- Same layout as live: back link, then details, poster and description in three columns at 1024px and up. Previous/next links run through the kept events in date order.
- Titles, descriptions and canonicals match live exactly (checked against the live HTML).
- `Event` (with the date, the place and the poster) and `BreadcrumbList` structured data.
- The Markdown text styles moved from the blog post page into a shared `.prose` class in `global.css`, used by both. Blog posts render the same (checked with computed styles and page height).

### Deviations

- **Register buttons and Eventbrite checkouts removed:** the events are over. Two non-registration links stay: "See the Recap" (Startup Sprint Spring 2026, to the blog) and "Learn More" on the Carolina Entrepreneurship Summit, because its text refers to "the link below".
- **"Past event" label** under each title, so the removed Register buttons don't leave visitors wondering. It's new text, so remove it in `src/pages/event-calendar/[slug].astro` if unwanted.
- **Copy that still reads as upcoming** ("Space is limited. Reserve your spot now!", live meta descriptions ending "Register now") is kept word for word, as with all migrated copy.
- **Share image:** the event poster, self-hosted. Live's share image is a separate thumbnail that is sometimes wrong (Gridlock's is the internship fair image; July 2025's is August's).
- **"Dark accent" text** (labels like "Tech on Tap is for you if:"), which is navy on navy on live, is visible, as with the blog (decision 22).
- **Tags** (only the Spring '26 showcase has them) are plain text. On live they link to calendar filter pages that no longer exist.
- **Google Calendar / ICS links** are in live's HTML but hidden; not carried over.

### Typos fixed

- Startup Sprint Fall 2025: "build a start in 24 hours" is now "build a startup in 24 hours".
- Gridlock and SEO Power Hour: "inquires" is now "inquiries".
- Carolina Entrepreneurship Summit: "the university of South Carolina" is now "the University of South Carolina".
- Tech on Tap (6 pages): "successful companies ." is now "successful companies." (no space before the period).
- Gridlock: an empty link left over in the "Note" line is removed. Matt Vaadi's LinkedIn link no longer carries HubSpot email tracking parameters.

### Checks

- All 20 pages: one `<h1>`, no skipped heading levels, alt text on every poster (written from the poster text), valid JSON-LD, no sideways scrolling at any width from 320 to 1440 (every 8px).
- Lighthouse, mobile, `/event-calendar/tech-on-tap-mar-2026`: live 52 performance, LCP 17.0 s, CLS 0.12, 3.1 MB, accessibility 95. Astro: 99 performance, LCP 1.7 s, CLS 0, 1.6 MB, accessibility 100. (The preview's SEO score is 69 only because of its intentional `noindex`.)

### Open questions

26. **BCSIA Cohort 5 Demo Day:** is there real copy for this event? Live shows the AWS User Group description by mistake.
27. **Past speakers list:** nothing on the site links to these pages yet. A "Past speakers" list on `/tech-on-tap` would help visitors and search engines find them. It's new content, so it needs approval.

## 404 page (2026-10-30)

Any URL with no page and no redirect now gets `src/pages/404.astro` with a real 404 status (`not_found_handling: "404-page"` in `wrangler.jsonc`). Tested on `wrangler dev`: unknown paths return 404, real pages 200, and redirects still apply first. The page is left out of the sitemap and always has `noindex` and no canonical URL, even after launch (new `noindex` option on `BaseLayout`).

### Deviations

- **Header fixed:** live uses Squarespace's default 404 on a light background, where the white logo and menu are nearly invisible. The text now sits on the navy band used by the blog and event pages, so the header reads as on every other page.
- **Search link removed:** live ends "…or you can try searching for the content you are seeking by clicking here", linking to Squarespace's site search. This site has no search, so the sentence now ends after the homepage link.
- **Title:** "Page Not Found | Boyd Innovation" instead of live's bare "Boyd Innovation", so the browser tab says what happened. The page isn't indexed, so this has no SEO effect.
- **Headings:** live's 404 has none. A visually hidden `<h1>` ("Page not found") gives screen-reader users a heading; nothing visible changes.
- **Link text:** "clicking here" stays as on live, with hidden text added for screen readers ("to go to the homepage").

## Share images self-hosted (2026-10-30)

15 pages used Squarespace's CDN copy of the wide logo as their `og:image`/`twitter:image`. That file would disappear once the Squarespace subscription ends, so it's now served from this site at `/og/boyd-innovation-logo.png` (the same image, resized to the 1500 × 226 that live serves). The tags read `https://boydinnovation.org/og/boyd-innovation-logo.png`, so link previews from the preview domain won't show the image until DNS moves; after launch they work. The two blog links to the old `boydinnovationcenter.squarespace.com/launchpad-cola` address now go straight to `/programs`, where `/launchpad-cola` already redirects. The built site no longer references Squarespace anywhere.

## Pre-launch check (2026-10-30)

Run against the preview on Cloudflare before the DNS switch.

**Layout.** Checked 16 pages (home, About, Programs, Space, Events, Tech on Tap, Startup Sprint, Book a Tour, Contact, Deep Dive Workshops, Carolina Ventures, Event Guide, Links, Blog, one past event page, 404):
- At every 8px step from 320 to 1440px wide, no page scrolls sideways and nothing sticks out past the screen.
- At 320, 375, 414, 768, 1024, 1280 and 1440px, and in phone (844 × 390) and tablet (1180 × 820) landscape, there is no clipped text, no text under 12px, no broken images, and no overlapping text apart from the hero cluster, which overlaps by design.
- The mobile menu opens, keeps keyboard focus inside it, closes with Escape and returns focus to the menu button.

**Small fix: footer link tap targets.**
- Pages affected: all of them, at widths of 1024px and up.
- Problem: the footer links were 23px tall and stacked with no gap, 1px under the WCAG 2.5.8 minimum of 24px.
- Change: each link gets 1px of padding above and below, cancelled by a −1px margin, so the tap area is 25px. Footer height and text position are unchanged.

**Forms and embeds.** Tested on the preview without sending any submissions:
- **Newsletter (homepage and About):** renders with its 3 fields and shows errors on empty submit.
- **Contact and Startup Sprint application:** render with all their fields. Contact shows the same email-format error as live, and the same reCAPTCHA loads.
- **HubSpot pop-ups:** all four open their forms.
  - Program Interest: the 6 buttons on /programs and the button on /deep-dive-workshops.
  - Event space inquiry: /space.
  - Carolina Ventures application: /programs/carolina-ventures.
- **Eventbrite checkout:** opens on /events and /tech-on-tap.
- **HubSpot Meetings scheduler:** loads its calendar.
- **Google Calendar subscribe links:** all four point to the right calendar.
- **Tracking:** GTM, HubSpot, LinkedIn and gtag all load.

On the workers.dev preview, HubSpot's reCAPTCHA shows "for testing purposes only", because reCAPTCHA is tied to approved domains. On boydinnovation.org it runs as it does on live.

**Content issues, the same on live:**
- The November Tech on Tap Eventbrite event (`2003836042545`, used by both Register buttons on /tech-on-tap) returns 404 on Eventbrite itself, so its checkout says "event not found". It probably hasn't been published yet.
- The Tech on Tap card on /events still links to the October event (`2001623057447`), which ended on Oct 22, so its checkout says "This event has ended".

## Fixes requested by Kennedy (2026-11-02)

- **Programs, Tech on Tap "LEARN MORE":** now goes to `/tech-on-tap`. It went to `/events`, matching the live site.
- **Homepage "What are you looking for?" cards (all widths):** clicking the Programs, Space or Events image did nothing. The hover fade (`opacity: 0.75`) lifted the image above the card's full-size link, so clicks landed on the image. The link layer now has `z-index: 1`. Looks the same; tested with mouse clicks at 320–1440px.

## Footer copy change approved by Kennedy (2026-11-04)

- **Footer nonprofit line (all pages):** now reads "Boyd Innovation Center is a registered dba of GrowCo Columbia, Inc., a registered South Carolina 501(c)(3) nonprofit organization." It differs from the live Squarespace footer ("...a nonprofit organization officially recognized as a 501(c)(3).").

## Events page: attendee proof section (2026-11-05, post-launch)

Added at Kennedy's request, following an SEO audit that flagged "no trust signals" on /events. It sits after "Around Columbia" and above the photo strip; Kennedy moved it there from under "Recurring Networking Events", and the calendar and host band now follows the photos. Contents:
- The heading "What attendees say".
- The stat "270+ Unique tech entrepreneurs served", BIC's current figure.
- Three real quotes from BIC's anonymous post-event survey, all from Tech on Tap attendees.
  - They're shown without attribution, as in the chosen design. Each quote's source is noted in a comment in the content file.
  - The first quote leaves out its opening sentence ("It was the best event at the BIC thus far."), as Kennedy asked. Nothing else is reworded.

Design: "Option E · Dark console", chosen from the canvas https://claude.ai/artifact/M8AY7PMLSojp6hiM2bveZs.
- A near-black (`--color-black`) band, with the heading, a gradient rule and a large green 270+ on the left.
- The quotes are in outlined cards with blue quotation marks on the right.
- Below 64rem it stacks into one column. Between 40rem and 64rem, the stat sits to the right of the heading.
- Later the same day, Kennedy asked for smaller quote text, smaller quotation marks and a shorter section. It's now about two-thirds of its first height: 652 to 422px at 1440, 762 to 494px at 768 and 948 to 644px at 375. All three quotes are the same size; an earlier larger first quote looked like a mistake.

Deviations from the mockup:
- The mockup's label font, JetBrains Mono, is replaced by the device's own monospace font (SF Mono, Consolas and so on). That avoids loading a second web font outside the brand typeface.

Details:
- The content is in `proof:` in `src/content/events-page.yaml`. The component is `src/components/events/EventsProof.astro`, with each quote a `blockquote`.
- Checked with no overflow from 320 to 1440px.
- No Review or AggregateRating structured data was added. Google doesn't show review stars for an organization's reviews of itself, and marking them up anyway risks a manual action.
- The About page was updated from 230+ to 270+ founders served, in both the stat and the meta description, as Kennedy approved on 2026-11-05.


## Events page: calendar and host band moved below the photos (2026-11-05, post-launch)

As Kennedy requested, the navy band with "Sign Up for Our Calendar Feed" and "Host your event at the BIC" moved from above the attendee quotes to under the photo strip. It's unchanged otherwise: the same two boxes side by side, stacking on smaller screens.
- The page order is now: hero, recurring events, Around Columbia, attendee quotes, photo strip, the calendar and host band, then the site-wide newsletter.
- The hero's "Subscribe to our calendar" link (`#calendarfeed`) still lands on the calendar box.

## Events page: title and meta description (2026-11-05, post-launch)

Following the SEO audit, and approved by Kennedy:
- The title changed from "Events | Boyd Innovation" to "Tech Startup Events in Columbia, SC | Boyd Innovation".
- The page had no meta description on Squarespace or here. It now has "Free networking events for founders and tech builders in Columbia, SC. Tech on Tap, Tech Beans, Silicon Swamp and more at the Boyd Innovation Center." (149 characters), written from the page's existing copy.

Still to do from that audit, waiting on the team:
- A visible FAQ with question headings and FAQPage markup, which also covers "answer-shaped schema" and "extractable formatting".
- Concrete times and costs per event.
- Whether to change the H1 to include "events".
- /tech-on-tap, /event-guide and /links still have no meta description.

## Homepage: headline text for search engines (2026-11-05, post-launch)

The hero headline is built from separate lines with no space between them in the HTML. Search engines and SEO tools read it as "THECOLUMBIA TECHSTARTUP HUB"; screen readers were fine, because of an `aria-label`. Each line after the first now starts with a visually hidden space, so it reads "THE COLUMBIA TECH STARTUP HUB" everywhere, and the `aria-label` is gone. Nothing changes on screen: the headline is the same size at 375 and 1440px.

The same audit flagged "heading levels skipped", "images missing alt text" and "invalid structured data". All three are false positives:
- the headings go H1 → H2 → H3;
- the three flagged images are decorative, with `alt=""`;
- validator.schema.org reports zero errors.

## Startup Sprint sponsors: new logo, sizing, and a reduced-motion fix (2026-11-09, post-launch)

- Added Bang Back Pinball Lounge, the fifth sponsor, at the end of the list.
- Sweetwaters now has `scale: 1.3`. Its file has no empty space to crop; it's a stacked logo, so at the standard height its parts looked small.
- **Fix for visitors with reduced motion on.** These visitors see the logos as one still row that wraps, instead of the scrolling marquee.
  - **Problem:** the row couldn't wrap, because the flex track kept it as wide as all the logos together.
  - **Who it affected:** visitors with reduced motion on, at widths up to about 1024px.
  - **What they saw:** logos cut off at both edges and not visible at all.
  - **Change:** the track is now a block in reduced-motion mode. All five logos are fully visible at 320, 375, 768 and 1440px. The scrolling marquee is unchanged.

## Event Guide parking change requested by Sam (2026-11-06)

- **Event Guide, parking list:** removed the "**Free Parking** at 2221 Devine St. Lot (~2.5 blocks) or along Saluda Ave. in the Wales Garden neighborhood starting at the 600 block." item. This no longer matches the live page. File: [event-guide.yaml](src/content/event-guide.yaml).
- **Open:** the parking map image still marks the 2221 Devine St. lot and the free parking on Saluda Ave. Its alt text describes the image as it is. Replace the map, or keep it?

## Terms & Conditions page restored (2026-11-30, post-launch)

- **Problem:** /terms-and-conditions returned a 404 after launch. It wasn't in the Squarespace sitemap, so the migration's URL list missed it. The Squarespace site is gone and the Wayback Machine has no copy.
- **Fix:** rebuilt from text Kennedy supplied. It's in [terms-and-conditions.md](src/content/legal/terms-and-conditions.md) and laid out like a blog post: a navy column with one `<h1>` and a `<h2>` per section.
- **Formatting:** the supplied text ran "referenced herein.BIC may modify…" together, so it's split into two paragraphs. Everything else is word for word, including the missing period after "other work areas" in Guest Policy and the two sections both titled "Use of Premises".
- **Open:** the browser-tab title ("Terms & Conditions | Boyd Innovation") and the meta description (the first sentence, shortened) are new, because the live versions couldn't be recovered. The footer doesn't link to the page; whether it did on Squarespace is unknown.
- **Redirect:** /rules-and-regulations (also a 404 after launch) now 301s to /terms-and-conditions, at Kennedy's request.

## Privacy Policy page restored (2026-11-30, post-launch)

- **Problem:** /privacy returned a 404 after launch. Like the terms page, it wasn't in the Squarespace sitemap.
- **Fix:** rebuilt from text Kennedy supplied, in [privacy.md](src/content/legal/privacy.md). It shares one page template with Terms & Conditions ([[legal].astro](src/pages/[legal].astro)).
- **Formatting:** the lines under "We collect the following…", "We collect information through:", "We use your information to:" and "You may contact us at any time to:" are bullet lists, and the two community@ addresses link to email. The wording is unchanged, including the unmatched opening quote before "we may contact you" in SMS Communications.
- **Open:** the tab title "Privacy Policy | Boyd Innovation" and the meta description (the "Who we are" opening) are new, because the live versions couldn't be recovered.

## Program landing pages (draft branch `landing-pages`, started 2026-12-30)

- Kennedy asked for one template for every program landing page, styled after "I · Program page" on the template canvas, with copy from "Program landing page copy" (Dec 30, 2026). Three pages: /customer-discovery-labs, /founder-jams, /startstak-lighthouse. Copy is the doc's, word for word. Added only: the "Spring 2027" eyebrow, the hero "Apply" and "Find the right program" buttons, and a link on "Customer Discovery Labs" in a Founder Jams answer.
- Per Kennedy: cost Free on all three; Where is Boyd Innovation Center (Customer Discovery Labs, Founder Jams) and Virtual (The Lighthouse). Kennedy said "free, I think": confirm.
- Template: `src/components/program-page/ProgramPage.astro`; content in `src/content/program-pages/`; shared finder in `src/content/program-finder.yaml`. Structured data: BreadcrumbList and FAQPage (from the visible questions). No client JavaScript.
- Draft pages (`draft: true`) are noindex and left out of the sitemap (filter in astro.config.mjs).
- Photos are existing site photos (Startup Sprint strip 2 and 4, About community, Space main space) standing in until program photos exist. New asset: `src/assets/images/program-pages/glow.jpg` (background from the template canvas).
- Checked at 1440, 1024, 768, 375 and 320: one h1, no skipped heading levels, no sideways scrolling.
- Before publishing: everything in the copy doc's "Confirm before publishing" table, and set `draft: false` in each page's file.
- **Programs page links (on this branch):** the LEARN MORE buttons on the Customer Discovery Labs, Founder Jams and StartStak Lighthouse cards now go to /customer-discovery-labs, /founder-jams and /startstak-lighthouse (were innovatecharlotte.org and startstak.ai). Because this change is on the branch, the links go live with the pages.
- **Programs page, Spring 2027 (on this branch, Kennedy's request):** the Idea to Direction Workshop card is removed (Launch now has only StartStak Lighthouse, which has no APPLY button of its own). Every specific date is now "SPRING 2027": SPARK803 Cohort and StartStak Lighthouse badges (were FEBRUARY 2027), and the Lighthouse card's bold line, now "A 10-week program for 10 founders." (was "Kicks off February 8. A 10-week program for 10 founders selected from the workshop."; "selected from the workshop" dropped since the workshop card is gone). Still mentioning the workshop: the Lighthouse page's third paragraph and a Founder Jams answer.
- **Programs page, Customer Discovery Labs moved (on this branch, Kennedy's request):** CDL moves from Traction to Launch, after StartStak Lighthouse; Founder Jams is now alone in Traction. This matches the homepage "From idea to $100K" rows, which already list Customer Discovery under Launch.
- **Customer Discovery Labs length (on this branch):** Kennedy confirmed the page's "approximately nine weeks" is right. The Programs card and the homepage "From idea to $100K" Launch row said "6-week cohort program"; both now say "approximately nine-week cohort program".
- **Apply buttons (on this branch, Kennedy's request):** every program card after Community Events now has an APPLY button that opens the HubSpot Program Interest pop-up (Program Application form). New: Startup Sprint and StartStak Lighthouse. Changed: SPARK803 Cohort's APPLY opened spark803.com/apply in a new tab; it now opens the pop-up (the form lists SPARK803 Cohort as an option). **Bug fixed:** the landing pages' Apply buttons opened nothing, because the template passed the name "programInterest" instead of HubSpot's CTA id; they now use the same id as the Programs page, and the schema only accepts the three named pop-ups. Verified by clicking each button: the pop-up opens on all six. Note for HubSpot: the form still lists "Product Jam" and "Growth Jam" separately, not "Founder Jams".
- **Copy that disagrees between the Programs cards and the new pages (for Sam):** StartStak Lighthouse card says "10 founders", the page says "up to 10 founders"; the Founder Jams card names Claude and Lovable, the page doesn't.

- **Dark "glass" template (2026-12-30):** Kennedy sent a dark mockup for Customer Discovery Labs with new copy; /customer-discovery-labs now uses it (`src/components/program-page/ProgramLanding.astro`, copy in `src/content/program-landings/customer-discovery-labs.yaml`, typed word for word from the mockup). Kennedy approved it as the template; Founder Jams and The Lighthouse are to move to it. Changes from the mockup, all at Kennedy's direction unless noted:
  - Headline typo "Customer Discover Labs" fixed to "Discovery" (mine).
  - Hero card holds an intro paragraph Kennedy supplied; frosted glass is used on the hero card only. Flywheel graphics removed.
  - Hero buttons: green "Apply" (HubSpot Program Interest pop-up) and a glass "Who it’s for" that jumps to the audience boxes. "Who it’s for" is new wording (my suggestion, Kennedy agreed); it replaces the mockup's "All Programs".
  - The statement is regular weight with "Understand your customers" in bold. The four highlights are plain green labels, not buttons (they don't do anything; mine).
  - "Who CDL Is For" is three numbered boxes, with no background glow behind them.
  - Photos are Kennedy's (whiteboard session, interview, note-taking), in `src/assets/images/program-pages/`. The about photo stays beside the paragraphs as you scroll on side-by-side layouts (CSS `position: sticky`, no JavaScript); stacked on tablets and phones, it doesn't move. A fourth photo (`mentor-table.jpg`) is saved for Founder Jams.
  - Angled corners use CSS `corner-shape` (Chrome/Edge); other browsers show plain rounded corners.
  - The mockup has no program details, questions or program finder, so this version has none.
- **Founder Jams and The Lighthouse moved to the glass template (2026-12-30):** at Kennedy's request; Customer Discovery Labs is unchanged (pixel-compared before and after at 1366, 768 and 375). The earlier light template, its "Find the right program" band (`program-finder.yaml`) and its glow image were removed; they're in git history. Both pages keep the copy doc's words; what moved where:
  - Hero card intro: The Lighthouse uses a new paragraph Kennedy supplied ("Build a full business plan using The Lighthouse…"), replacing the doc's first intro paragraph (so "10-week" and "Columbia, SC" no longer appear in the hero). Founder Jams uses a new paragraph Kennedy supplied ("Founder Jam is an intensive, one-day working session…"), replacing the doc's intro.
  - Statement: the doc's tagline, with the first words in bold (bolding is mine): "**Bring one problem.** Spend the day working on it." / "**Turn your idea** into a business plan."
  - Highlights: the program details as short labels. Founder Jams: Modern AI tools / Structured exercises / Hands-on individual support (Kennedy's wording, replacing the details One day / In person, with a coach / Boyd Innovation Center / Free, which no longer appear). The Lighthouse: Clarify your problem / Refine your idea / Establish initial customer (Kennedy's wording, replacing the details; "Virtual", "Free" and "up to 10 founders" no longer appear on the page). The "When: Spring 2027, dates coming soon" row is covered by the "Spring 2027" eyebrow; "dates coming soon" no longer appears.
  - About paragraphs: Founder Jams uses three paragraphs Kennedy supplied ("Founder Jam brings founders together…"), replacing the doc's four "What you'll do" steps, which no longer appear on the page. The Lighthouse: three new paragraphs I drafted at Kennedy's request from facts in the copy doc (10 weeks, up to 10 founders, the four plan parts, weekly sessions, StartStak's experts, the workshop format, the plan outcomes) plus "virtual" from Kennedy; Kennedy approved them. They replace the workshop paragraph, the two step intros and the four-part list, whose content they fold in. The opening framing sentence is new wording.
  - Who should apply: Founder Jams' four points are four boxes under "A Founder Jam is a good fit if:"; The Lighthouse: three boxes, the cohort's three points (Kennedy removed the workshop option and the "Choose … if:" headings).
  - What you'll leave with, Common questions and the partner line: as in the doc. Kennedy later removed Common questions (and with it the "Offered in partnership with StartStak" line and FAQ structured data) from The Lighthouse.
  - Hero buttons: the existing "Apply for a Founder Jam" / "Apply Now", plus the glass "Who it’s for" as on CDL.
  - Photos: all three Founder Jams photos are Kennedy's, chosen to show small groups and one-on-one work rather than crowds (it's a small-group event). The Lighthouse uses Kennedy's networking photo in the hero and meeting-table photo in "What you'll leave with"; the waving photo beside the paragraphs is still a site stand-in.
  - New optional template parts (not used on CDL): an intro line under "Who should apply", a list after the about paragraphs, outcome sub-lists, and Common questions (FAQPage structured data) with the partner line. Two or four "Who" boxes go two across on tablets; four sit in one row on wide screens.
  - Checked both pages: 300–1920px in 20px steps, landscape phones and iPad, 200% zoom, text spacing. One h1, no skipped headings, no sideways scrolling. The only flag is the inline "Customer Discovery Labs" link in a Founder Jams answer (21px tall), which WCAG 2.5.8 exempts as a link within a sentence.
- **"What you leave with" restyled (all three pages, 2026-12-30):** Kennedy noted the list looked like an accordion (same ">" markers and divider lines as Common questions) but isn't one. It's now a checklist: a green check in a soft green circle beside each item, no dividers. The heading now sits with the list, both centered beside the photo (it was alone at the top with a large gap above the list). This is the one change to Customer Discovery Labs since its design was approved, made so the template stays consistent.
- **Responsive pass (CDL, 2026-12-30):** swept every width from 300 to 1920px in 20px steps, plus landscape phones (667×375, 844×390), iPad landscape (1180×820), 200% zoom and WCAG 1.4.12 text spacing. No sideways scrolling, clipped text, tiny text or tap targets under 24px. Photo `sizes` hints now match the real displayed widths so retina screens get sharp images and phones don't download desktop sizes.
- **Footer, site-wide (small-screen fix):** at 770–790px wide with increased text spacing (WCAG 1.4.12), the "Harbor Entrepreneurship Center" link pushed the footer wider than the screen. The footer columns can now shrink and wrap. At normal spacing every column sits in exactly the same place as before (measured at 768, 800, 1024, 1366 and 1440). This fix is on the `landing-pages` branch, so it goes live with it.

## Virtual tour updated (2026-12-02, post-launch)

- **Space page:** the tour iframe now loads `https://emryn3d.com/boyd-innovation-center` (was `3d.emrynvs.com/tour/…`), with the new embed's `allow="fullscreen; xr-spatial-tracking"`. The existing 4:3 rounded frame, lazy loading and iframe title are kept.

## Deep Dive Workshops: past workshops (2026-12-02, post-launch)

- **Removed** the "Returning Fall 2026!" line, at Kennedy's request.
- **Added** a Past Workshops section (titles and speakers supplied by Kennedy) between the intro and the photo strip.
- **Meta description:** "Apply now for Fall 2026!" is now "Apply now!", at Kennedy's request.

## Program order (2026-12-02, post-launch)

- **Product Jam** moves from Launch to Traction, next to Growth Jam, on the homepage and Programs page, so each stage still has two programs.
- **StartStak Cohort** replaces Traction Stage Accelerator Cohort on the homepage and Programs page, and moves from Traction to first in Launch so the order is StartStak, Customer Discovery, then the founder jams. Copy is from StartStak's Lighthouse PDF, supplied by Kennedy.
- **Badges:** StartStak is "COMING SPRING 2027"; both jams are "SPRING 2027" (were "FALL 2026"). StartStak keeps the accelerator's APPLY button (HubSpot Program Interest form).
- **Programs page, 320px:** long badges (Customer Discovery, StartStak) stuck out past the card's right edge. Badges can now shrink and wrap; wider screens are unchanged.
- **Customer Discovery (2026-12-02):** LEARN MORE button added on the Programs page, to innovatecharlotte.org/customer-discovery-labs, at Kennedy's request.
- **Product Jam and Growth Jam:** LEARN MORE buttons added, to innovatecharlotte.org/founderjam.
- **New-tab arrows (site-wide, at Kennedy's request):** every text link or button that opens in a new tab shows the arrow first used on Partnerships in the menu. It's one rule in [global.css](src/styles/global.css), so new links get it automatically. Image and icon links don't get it, nor do Eventbrite buttons, which open a pop-up. On the Day Pass links it replaces the "▶".
- **StartStak Cohort:** LEARN MORE button added on the Programs page, to startstak.ai.

## Programs page: "Where are you right now?" (2026-12-03, post-launch)

- A typed-out "> Where are you right now?" line with a blinking cursor now sits above the four stage cards, at Kennedy's request. The text is `hero.stagesPrompt` in programs.yaml. Visitors with reduced motion see the whole line at once, with a steady cursor.
- **Homepage:** "What are you looking for?" types out the same way, using the shared [TypedPrompt.astro](src/components/TypedPrompt.astro). At 320px it now fits on one line instead of wrapping onto two.

## Programs hero: Apply for BIC Programming (local, 2026-12-21)

- Kennedy asked for an "Apply for BIC Programming" button in the Programs page hero, opening the same HubSpot Program Interest pop-up as the program cards. It's the green button, first; BOOK A TOUR moves beside it as a lighter (glass) button so there aren't two green buttons. Content: `hero.applyCta` in programs.yaml. Checked at 320, 375, 768 and 1440 (no sideways scrolling; the buttons wrap onto two lines on narrow phones).

## Programs page: Traction dates and Founder Jams (2026-12-28, post-launch)

- Kennedy asked for Spring 2027 dates on Customer Discovery (was January 2027; then renamed "Customer Discovery Labs" in the card title and description) and the Jams (were March 2027), and for Product Jam and Growth Jam to be one "Founder Jams" card. No new wording: the card keeps both existing descriptions as two paragraphs (Product Jam first) with the same APPLY and LEARN MORE buttons. Checked at 320, 375, 768 and 1440 (one h1, no sideways scrolling).
- Not changed: the homepage "From idea to $100K" Traction row still lists Product Jam and Growth Jam separately (`home.yaml`).

## Carolina Ventures: spring 2027 schedule (2026-12-15, post-launch)

- Heading now "Carolina Ventures Spring Cohort Schedule", with 7 boxes from the Faber spring calendar, chosen with Kennedy: Jan 20 Spring Cohort Kickoff; Feb 3 Faber Speaker Series: Billy Paynter, EquiTrack; Feb 17 National Entrepreneurship Week; Mar 3 Cohort Meeting; Mar 5 Proving Ground Applications Due; Mar 17 AI Workshop, Part 1; Apr 23 Proving Ground. Date and label only (no times or places), as before.
- Left off: spring break, Masters Week, the Faber 30th anniversary dinner, the Feb 24 speaker series (speaker TBD), Proving Ground applications opening, the pitch workshop and semifinalist announcement, AI Workshop Part 2 (date not set) and the Apr 26 LDOC close-out (TBD). Add the last two once confirmed.
- Layout: with 7 boxes the last one sat alone at the left, so the boxes now wrap in centered rows (a lone last box sits in the middle). Six boxes look the same as before. Kennedy asked for wider boxes so labels don't wrap awkwardly: desktop boxes are now wider (the row is 60rem instead of 48rem, with a fluid gap), and phones under 416px show one full-width box per row instead of two narrow ones. Checked at 320, 375, 414, 768, 1024 and 1440.
- Updated the same day from Geoff's email listing the cohort dates (Jan 20, Feb 3, Feb 17, Mar 3, Mar 17, Apr 26): Feb 3 now reads "Cohort Meeting + Faber Speaker Series: Billy Paynter" so it's clearly a cohort meeting; Mar 5 Proving Ground deadline removed (not a cohort date). Apr 23 Proving Ground stays (Kennedy's call). Apr 26 LDOC close-out is still TBD, so it's left off until Geoff confirms. Now 6 boxes, two full rows on desktop.
- Kennedy then asked that every box say it's a cohort meeting, with a short note: each box reads date / "Cohort Meeting" / a smaller line (new optional `note` field): Spring Kickoff; Followed by Faber Speaker Series; National Entrepreneurship Week; (none for Mar 3); AI Workshop. Proving Ground keeps its own name, with "Pitch Competition" under it. Times and places were tried and dropped as too much. (This replaces the earlier "date and label only" choice.)
- Proving Ground, the semester's culminating event, is highlighted (Kennedy's request): green border, soft green glow, green date and bold label. Any session can use `highlight: true`.

## Programs page: stages from the programs slide (2026-12-08, post-launch)

Kennedy asked for the Programs page to follow the "From IDEA to $100,000 ARR" slide (SPARK803 graduation deck), then adjusted it the same day:

- **Stages:** Community Events (was Ecosystem Engagement) → Ideation → Launch → Traction, with the same colors as before. The old stage slogans were replaced on the hero cards by short milestones Kennedy chose: Exploring · Connecting / Idea · Defining the problem / MVP · Beta / Early Revenue. The hero's stage cards now size to however many stages there are (one row from 768px up; on phones two per row, with an odd last card full width).
- **Community Events:** Tech on Tap and Tech Beans, unchanged.
- **Ideation:** Startup Sprint (SPRING 2027) and new SPARK803 Cohort (FEBRUARY 2027). SPARK803 copy combines the slide ("10 week, in person cohort · Idea to MVP") with spark803.com's Cohort 1 blurb ("our" → "SPARK803’s"). APPLY → spark803.com/apply, LEARN MORE → spark803.com.
- **Launch:** Idea to Direction Workshop (JANUARY 2027) and StartStak Lighthouse (FEBRUARY 2027), replacing the StartStak Cohort card. Copy is from StartStak's landing page doc. The workshop keeps the Program Interest APPLY pop-up until /startstak is live; the Lighthouse has no APPLY, since its 10 founders are selected from the workshop. Both LEARN MORE → startstak.ai.
- **Traction:** Customer Discovery (JANUARY 2027, moved from Launch), Product Jam and Growth Jam (separate cards, MARCH 2027 per the slide).
- **Capital Ready / GrowCo Fund:** added from the slide, then removed the same day at Kennedy's request. (The `navy-deep` stage color added for it is still available.)
- **Removed:** Deep Dive Workshops (not on the slide; Kennedy's call). The /deep-dive-workshops page still exists but nothing on the site links to it now.
- **Not yet changed:** the homepage "Programs for Columbia’s Tech Founders At All Stages" section still shows the old four stages.
