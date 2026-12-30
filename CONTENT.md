# Editing site content

This guide is for people updating text and images on the website. You don't need to know how to code.

## Homepage

All homepage text and images are in one file: **`src/content/home.yaml`**.

It is a plain-text file organized by section, in the same order as the page:

| Section in the file | What it controls on the page |
|---|---|
| `seo` | The page title and description that appear in Google and in link previews. Change these only on purpose. |
| `hero` | The big "THE COLUMBIA TECH STARTUP HUB" headline |
| `explore` | The "What are you looking for?" cards (Programs, Space, Events) |
| `spaces` | The coworking, office, conference room and event space cards, plus the Day Pass box |
| `events` | The dark "Tech Startup Events" section |
| `programs` | The "Programs for Columbia's Tech Founders" timeline |

### Rules for editing the file

- Keep the indentation (the spaces at the start of each line) exactly as it is. Indentation tells the site which items belong together.
- Keep text inside its quotation marks. If your text includes a double quote (`"`), write it as `\"`.
- Lines that start with `#` are notes for editors and don't appear on the site.
- In the hero headline, letters in `[square brackets]` are shown in green. Spaces at the start of a line push it to the right.

### Changing an image

1. Add the new image file to `src/assets/images/home/` (JPG or PNG; at least 1600px wide for large photos).
2. In `home.yaml`, change the image path to point to the new file, for example `../assets/images/home/new-photo.jpg`.
3. Update the matching `alt` text. It should describe what's in the picture for people who can't see it.

The site automatically creates smaller, faster versions of every image, so you don't need to resize or compress anything.

### Adding a program to the timeline

Copy an existing program under the right stage and change its text:

```yaml
          - title: "New Program Name"
            href: /programs
            description: "One or two sentences about the program."
```

## Programs page

Everything on the Programs page is in **`src/content/programs.yaml`**, including every program card. The same editing rules as the homepage apply.

- **Hero buttons**: `hero.applyCta` is the green APPLY FOR BIC PROGRAMMING button (opens the HubSpot Program Interest pop-up) and `hero.cta` is BOOK A TOUR beside it. Remove the `applyCta` line to go back to BOOK A TOUR alone, in green.

### Changing a program

Each program sits under its stage (Community Events, Ideation, Launch, Traction):

```yaml
        - title: "Product Jam"
          badge: "SPRING 2027"
          description:
            - "First paragraph."
            - "**Bold sentence.** Normal text."
          actions:
            - { label: "APPLY", hubspotCta: programInterest }
            - { label: "LEARN MORE", href: /some-page }
```

- **badge** is the small label in the card's corner, such as a date or "COMING SOON". Leave it out to show no badge.
- **description** is a list of paragraphs. Wrap words in `**double stars**` for bold or `*single stars*` for italic.
- **actions** are the buttons. Buttons whose label starts with "Apply" are shown as the main green button. Each button needs either:
  - `href:` a page to link to, or
  - `hubspotCta:` a HubSpot pop-up form: `programInterest`, `eventSpaceInquiry` or `carolinaVenturesApplication`.

To add a program, copy an existing one within its stage. Two programs per stage looks best on wide screens, but any number works.

The stage names in the `stages` list also fill the stage cards at the top of the page (one card per stage, all in one row on wider screens). Add `tagline:` to a stage to show a line under its name on that card. Each stage's `color` is one of green, blue, navy, navy-deep or black.

## Space page

Everything on the Space page is in **`src/content/space.yaml`**: prices, plan features, office availability, amenities, conference rooms, event venues and the virtual tour link.

Common edits:

- **Office availability:** change `availability` (for example `"1 Available"`) and `availabilityNote`. The note can be plain text (`"Starting Nov 1"`) or a link (`{ label: "JOIN WAITLIST", href: /contact }`).
- **Prices:** change `price` (the text shown on the page). Also update `amount` (the number only, such as `179`), which tells search engines the monthly price.
- **Features:** each line under `features` is one ">" bullet.
- **Amenity icons:** `icon` is the name of a file in `src/assets/images/icons/amenities` (without `.svg`). To add a new one, download it from Google's Material Symbols as SVG and put it in that folder.

## Member companies

Member logos are in **`src/content/members.yaml`**, one entry per company:

```yaml
- id: new-company
  name: "New Company"
  order: 9
  logo: ../assets/images/members/new-company.png
  url: "https://newcompany.com"
  description: "One sentence about what they do."
```

- Put the logo file in `src/assets/images/members/`. White logos on a transparent background look best on the dark tiles.
- `order` sets the position (lowest first).
- `url` and `description` are optional. With a `url`, the logo becomes a link to the company's site.

## Events

Each event on the Events page is its own file in **`src/content/events/`**. There are two kinds.

### Recurring series (Tech on Tap, Tech Beans, Silicon Swamp)

These always show in "Recurring Networking Events", even between sessions.

```yaml
section: recurring
order: 1                                   # position among the series
title: "Tech on Tap"
cadence: "MONTHLY · THIRD THURSDAY · EVENINGS"
next: { start: "2026-01-21T17:00" }        # the next session (optional)
description: "One or two sentences."
image: ../../assets/images/events/tech-on-tap.jpg
imageAlt: "Tech on Tap"
actions:
  - label: "Register"
    eventbrite: { id: "1234567890", url: "https://www.eventbrite.com/e/..." }
  - { label: "Learn more", href: /tech-on-tap }
```

The line at the bottom of the card updates itself:
- With a `next` date still ahead, it reads "Next: Wed, Jan 21 · 5 PM" and the first button turns green.
- Once that date passes, or with no `next` at all, it reads "Next date coming soon".
- For a series that meets on a fixed schedule with no single date (Tech Beans), set `ongoing: "Every Tuesday"` instead of `next`.

So when a series takes a break, there's nothing to remove. When it's back, add the new `next` date and Register link.

### Community events (Around Columbia)

```yaml
section: community
title: "Pitch Night"
start: "2027-01-14T18:00"     # Columbia time, 24-hour clock
end: "2027-01-14T20:00"       # optional; use a date alone for multi-day events
location: "The Boyd Innovation Center"
description: "One or two sentences."
image: ../../assets/images/events/pitch-night.jpg
imageAlt: "Pitch Night"
actions:
  - { label: "Register", href: "https://..." }
```

- The date block (for example "NOV 13 · –14 · FRI–SAT") is made from `start` and `end`, so there's no date text to type.
- Events appear in date order. They dim after they end and disappear 48 hours later; you can delete the file afterwards or leave it.
- To add one, copy an existing file and rename it (for example `pitch-night-2027.yaml`).

### Images and buttons

- Images go in `src/assets/images/events/`, ideally 16:9 (for example 1920×1080).
- A button is either `{ label, href }` (a link) or `{ label, eventbrite: { id, url } }`, which opens Eventbrite's checkout pop-up. The id is the number at the end of the Eventbrite link.

The hero, section headings, calendar links, "Host your event" box and photo strip are in `src/content/events-page.yaml`.

### Attendee numbers and quotes ("What attendees say")

These are under `proof:` in `src/content/events-page.yaml`:

```yaml
proof:
  heading: "What attendees say"
  stat: { value: "270+", label: "Unique tech entrepreneurs served" }
  quotes:
    - "The quote, without quotation marks."
```

- Each quote gets a blue quotation mark automatically. Quotes show in the order listed, so put the strongest first.
- Only use real quotes, worded as people wrote them. You can leave out whole sentences to shorten a quote, but don't reword it. The quotes don't show who said them, so note the source in a `#` comment above each one.
- Three quotes fit well; any number works. On desktop they stack beside the stat; on phones everything is one column.
- When you update the stat, also update "FOUNDERS SERVED" on the About page (`src/content/about.yaml`) so the two numbers match.

## Past event pages

Twenty past events from the old Squarespace calendar have their own page at `/event-calendar/<name>` (every Tech on Tap, both Launchpad COLA pitch nights, both Startup Sprints and a few one-off events). They're kept because other sites and search results link to them. Upcoming events don't go here: put those on the Events page (above).

Each one is a folder in **`src/content/event-calendar/`** holding `index.mdx` and the poster. The details sit between the two `---` lines at the top:

```yaml
---
title: "Tech on Tap Mar. 2026"              # shown on the page
seoTitle: "Laura Boccanfuso | Tech on Tap March 2026"   # browser tab and Google; optional
description: "One or two sentences for search results."
start: "2026-03-19T17:00"                   # Columbia time, 24-hour clock
end: "2026-03-19T18:30"
image: ./poster.jpg
imageAlt: "What the poster says, in a sentence."
---
```

Below that is the event description, written in Markdown like a blog post (see "Blog posts" for headings, bold and links). For an event away from the BIC, add `venue:` and `address:` lines.

- **Fixing a typo:** edit the text in `index.mdx`.
- **Removing a page:** delete its folder, then add a line to `public/_redirects` (for example `/event-calendar/old-name /events 301`) so old links still land somewhere. Ask a developer if unsure.
- The "Previous" and "Next" links at the bottom of each page update themselves.
- Old event pages that weren't kept (Tech Beans, Advisor Fridays, Silicon Swamp, Launchpad sessions and others) redirect to Events, Programs or Tech on Tap. Those rules are in `public/_redirects`.

## About page: team and board

- **Staff** are in **`src/content/team.yaml`**: name, role, order, photo, photo description, and optional email and LinkedIn link.
- **Board members** are in **`src/content/board.yaml`**: name, affiliation (title and organization), order and photo.
- Put photos in `src/assets/images/team/` or `src/assets/images/board/`. Square photos work best; they're shown in a circle.
- To add someone, copy an existing entry and give it a new `id` (for example `jane-doe`). To remove someone, delete their entry.
- Mission text and the four stats are in `src/content/about.yaml`.

## Book a Tour

The tour scheduler link is `meetingsUrl` in **`src/content/book-a-tour.yaml`**. To send tour bookings to a different HubSpot calendar, replace that link (keep `?embed=true` at the end).

## Tech on Tap page

Everything on the Tech on Tap page is in **`src/content/tech-on-tap.yaml`**.

For the next session, fill these in under `hero` (to switch them off when no session is scheduled, put a `#` at the start of each line):

- **`start` and `end`**: the date and times, in Columbia time on a 24-hour clock (`"2027-01-21T17:00"`). They aren't shown on the page; they tell search engines when the next session is. Leave them out when no session is scheduled, so Google isn't told about an event that isn't happening.
- **`start` and `end`** also fill in the date and time in the upcoming-session section.
- **`register`**: the Eventbrite event for the Register buttons (in the hero, the upcoming-session section and the "Tech on Tap is for you if" box). The `id` is the number at the end of the Eventbrite link. Without it, there are no Register buttons.
- **`next`**: the upcoming-session section under the hero. `heading` is its title (e.g. "January Tech on Tap"; change the month each time), and `image` / `imageAlt` are the photo beside it (put photos in `src/assets/images/tech-on-tap/`). Once a speaker is booked, add a `speaker:` line (e.g. `speaker: "Speaker Name, Company"`) and it shows under the date.

The hero's Register button and the upcoming-session section disappear on their own once `end` has passed. Everything else stays until you change it.

Otherwise the hero shows the title and button over a looping video (`hero.background`). The video files are `public/video/tech-on-tap-hero-1080.mp4` (desktop) and `tech-on-tap-hero-720.mp4` (phones), and `poster` is the still that shows while it loads. To swap the video, replace those files with short (about 20 seconds), silent, horizontal clips and ask a developer to compress them.

The **"Past Tech on Tap Events"** section is `past`: one entry per session with the `date`, the `speakers` (name and company), an optional `talk` title, and a photo (`image` and `imageAlt`). Sessions with more than one speaker show as a panel: the talk title, then the names. The page sorts by date, newest first, two across. The recap video (`past.video`) sits large above them; it plays only when clicked and has captions (`tech-on-tap.en.vtt`). Put photos in `src/assets/images/tech-on-tap/past/`; wide (landscape) photos work best.

The page doesn't hide itself when the date passes. It shows whatever is in the file. The Tech on Tap card on the Events page is a separate file (`src/content/events/tech-on-tap.yaml`), so update both.

## Startup Sprint page

Everything on the Startup Sprint page is in **`src/content/startup-sprint.yaml`**.

- **Dates** appear in the text in three places: the Day 1 and Day 2 paragraphs and the box beside them (`callout`). Also set `event` (start and end, Columbia time), which tells Google when the event is. Between Sprints, leave `event` out (put `#` in front of its lines).
- **Application form**: `application.hubspotFormId` is the HubSpot form. To use a different form, paste its ID from HubSpot. While applications are closed, the `application` section and the callout's `cta` (the APPLY NOW button) are switched off by putting `#` in front of their lines; remove the `#`s to bring them back. The Programs page card (`src/content/programs.yaml`) and the Links page button (`src/content/links.yaml`) have their own dates and APPLY button to update too.
- **Sponsors**: one entry each under `sponsors.items`, with name and logo (white on transparent; put the file in `src/assets/images/startup-sprint/sponsors/`). Add `url: "https://..."` to make a logo a link. Add `tall: true` for logos that are stacked over several lines, so they don't look small. If one logo still looks too big or too small next to the others, add `scale:` with a number. For example, `scale: 0.75` makes it a quarter smaller (Integer uses this). The logos scroll on their own; there's no speed or copy count to adjust.

## Blog posts

Each post is a folder in **`src/content/blog/`**. The folder name is the post's address: `src/content/blog/tech-on-tap-july-2026/` is boydinnovation.org/blog/tech-on-tap-july-2026. Inside the folder:

- **`index.mdx`**: the post, in Markdown (plain text with a few symbols for bold, links and headings).
- **`cover.jpg`**: the thumbnail on the blog page, also used when the post is shared on social media.
- Any other images in the post, and a **`gallery/`** folder for a photo slideshow.

The blog page, its "Older Posts" pages, the tag pages (such as /blog/tag/Tech+on+Tap), the "Related Posts" under each post and the RSS feed (/blog/rss.xml) all update by themselves from the posts.

### Adding a post

1. Copy **`src/content/blog/_template`**, and rename the copy to the new address (lowercase, words joined by dashes). Folders that start with `_` never appear on the site.
2. Add the images to the new folder. JPG or PNG, up to about 1500px wide. For a slideshow, put the photos in `gallery/` and name them `01.jpg`, `02.jpg`, … in the order they should appear.
3. Fill in the top of `index.mdx` (between the `---` lines): `title`, `description`, `date`, `tags` and `image`. Each line in the template explains itself.
   - **`description`** is what Google shows under the title. Copy the post's first sentence or two (150–200 characters).
   - **`tags`**: start with the topic (Tech on Tap, Startup Sprint, Launchpad COLA, Founder Spotlight, Marketing and SEO, Founder Wellbeing, Press Releases, BIC News). Spell them exactly as listed. Tags show as links under the post and decide its "Related Posts".
   - **`image`** is also the picture shown when the post is shared on social media.
4. Replace the example text with the post. The template shows headings, bold, links, lists, dividers, images and the slideshow.
5. Change `draft: true` to `draft: false` to publish.

**With Claude Code in the browser:** ask it to "add a blog post", then paste the text and give it the photos. Claude can't save images attached to a chat as files, so either upload them to the post's folder on GitHub first (**Add file → Upload files**), or send links it can download (for example a shared Google Drive folder). It follows the steps in `.claude/skills/new-blog-post/SKILL.md`.

### Images in a post

- `<Figure src={photo} alt="…" />` is a full-width image. Add `align="left"` or `align="right"` with `width={0.5}` to wrap the text around it, or `align="center"` with a `width` for a smaller centered image.
- Every image needs an `alt` that says what it shows, for people using screen readers and for Google. For graphics with words on them, type out the words.
- Each image used with `<Figure>` needs its own `import` line at the top of the post, as in the template.

### Headings

Pick the size you want, as in Squarespace: `##` large, `###` normal (most posts), `####` small. The site sets the heading order for search engines and screen readers automatically, so the size you choose is only about looks.

### Editing or removing a post

Edit its `index.mdx`. To take a post down without deleting it, set `draft: true`. If you delete a post or rename its folder, add a line to `public/_redirects` sending the old address to a new one, so links to it keep working.

## Contact, Deep Dive Workshops, Carolina Ventures, Event Guide and Links

Each of these pages has one content file in `src/content/`:

| Page | File | What's in it |
|---|---|---|
| /contact | `contact.yaml` | Heading, intro line, and the HubSpot form ID (`hubspotFormId`). |
| /deep-dive-workshops | `deep-dive-workshops.yaml` | Hero, the workshop text, the Apply button, the Past Workshops list and the five strip photos. To add a past workshop, add a `title` and `speaker` under `past.workshops`; they show in the order listed. |
| /programs/carolina-ventures | `carolina-ventures.yaml` | Hero, intro and photo, and the cohort schedule. Each session under `schedule.sessions` has a `date`, a `label` (the big line, e.g. "Cohort Meeting") and an optional `note` (the smaller line under it: time, place, what's on); add, remove or reorder lines for a new semester. Any number of boxes works; a box left alone on the last row is centered. Add `highlight: true` to a line to make that box stand out in green (used for Proving Ground). |
| /event-guide | `event-guide.yaml` | Quick facts (address, phone, Wi-Fi), parking options, arrival notes, AV and kitchen info. In parking options, `**bold**` and `[link text](https://…)` work. |
| /links | `links.yaml` | The buttons on the "link in bio" page, top to bottom. Each has a `label` and an `href`; links starting with `http` open in a new tab. Update the Startup Sprint button's date when the next one is announced. |

The Apply buttons on Deep Dive and Carolina Ventures open HubSpot pop-up forms. `hubspotCta` names which one (`programInterest`, `eventSpaceInquiry` or `carolinaVenturesApplication`). The pop-ups themselves are edited in HubSpot.

## Program landing pages (Customer Discovery Labs, Founder Jams, The Lighthouse)

Every program landing page uses the same dark template, so you only write the words. Each page is one file in **`src/content/program-landings/`**, and the file name is the address:

| Page | File |
|---|---|
| /customer-discovery-labs | `customer-discovery-labs.yaml` |
| /founder-jams | `founder-jams.yaml` |
| /startstak-lighthouse | `startstak-lighthouse.yaml` |

Each file lists the sections in page order. In any text you can use `**bold**`, `*italic*` and `[link text](/page)`.

| Section | What it is |
|---|---|
| `seo` | Search title and snippet. Not shown on the page. |
| `hero` | The glass card: small green `eyebrow`, the program `name`, an `intro` paragraph, and two buttons. `apply` is the green button. `secondary` is the glass button; `href: "#audience"` makes it jump to "Who should apply". Plus the photo (`image`, `alt`, `position`). |
| `statement` | The big centered sentence under the hero. Put the words to highlight in `**bold**`. |
| `highlights` | The short green labels under the statement (e.g. One day, Free). |
| `about` | The paragraphs beside the second photo. Optional `items` adds a bulleted list after them. On wide screens the photo moves down beside the text as you scroll. |
| `audience` | "Who should apply": a `heading`, an optional `intro` line, and one numbered box per entry under `columns`. A box can end with a bulleted list (`items`). Two, three or four boxes all lay out neatly. |
| `outcomes` | "What you'll leave with": a list beside the angled photo. An item can have its own sub-list: write it as `text:` plus `items:` (see The Lighthouse). |
| `faq` | Optional "Common questions" at the bottom. Each has a `question` and an `answer`. Google also reads these. Leave it out and the section disappears (as on Customer Discovery Labs). |
| `partner` | Optional. Shows "Offered in partnership with …" beside the questions. |

- **Photos:** put new photos in `src/assets/images/program-pages/` and point `image` at them. Always write `alt` text that says what's in the photo (no names needed). `position` picks which part of the photo stays in view when it's cropped: `"50% 50%"` is the center; lower the second number to show more of the top.
- **Apply buttons** open the HubSpot Program Interest pop-up (`hubspotCta: programInterest`). To link to a form instead, replace that with `href: "https://…"`.
- **Draft pages:** `draft: true` keeps a page out of Google and the sitemap. Change it to `draft: false` once the page is approved.

**To add a new program page:** copy one of the files in `src/content/program-landings/` and rename it to the new address (e.g. `new-program.yaml`), then copy `src/pages/founder-jams.astro` to `src/pages/new-program.astro` and change `founder-jams` inside it to `new-program`.

## Policy pages (Terms, Rules, Data and Communications, Privacy)

Each policy page is one file in **`src/content/legal/`**, and the file name is the address:

| Page | File |
|---|---|
| /terms-and-conditions | `terms-and-conditions.md` |
| /rules-and-regulations | `rules-and-regulations.md` |
| /data-communications-agreement | `data-communications-agreement.md` |
| /privacy | `privacy.md` |

**Never rename these files.** Signed membership agreements cite these exact addresses. All four are linked in the footer (the list is `legalLinks` in `src/config/site.ts`).

**Every time you change the text:**
1. First copy the current file into `src/content/legal/archive/`, adding the date that version went live to the name (`privacy_2027-01-15.md`). BIC has to be able to show which text a member agreed to. Files in `archive/` aren't published.
2. Make the change.
3. Change `updated:` at the top of the file to the day the change goes live. It shows as "Last updated" under the headline.

A line starting with `- ` is a bullet point, `**text**` is bold, and each section title starts with `## `. Paragraphs are separated by a blank line. The lines between the `---` marks at the top hold the headline, the browser-tab title, the search-result snippet and the `updated` date.

## Site-wide details

The navigation menu, footer links, address, phone number and social media links are in **`src/config/site.ts`**. Edit the text between the quotation marks and leave the rest alone.

## Checking your change

The site checks every content file when it builds. If a required field is missing or misspelled, the build stops with a message naming the file and the field, so a mistake can't reach the live site.

Editing these files currently requires Git. If the team needs to edit without Git, see the CMS note in MIGRATION-NOTES.md.
