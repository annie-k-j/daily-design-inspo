# Sources (starter list)

*Researched December 2026; 🔍 entries checked 2026-12-09. Status key: ✅ feed or API confirmed · ⚠️ feed works but has a catch (see note) · 🔍 still to verify. Sites with no feed live on the Browse shelf below.*

Cut anything that doesn't feel right. 15 good sources beat 40 okay ones.

## Archives and collections (old work, endless variety)

These are pulled from at random each day, so there's always something.

| Source | What it is | How to pull | Status |
|---|---|---|---|
| The Met Collection API | Five thousand years of art and design, public-domain images (CC0) | Free API | ✅ |
| Cooper Hewitt API | Smithsonian design museum, 215,000+ objects, color data | Free GraphQL API, no registration (rate-limited; a key removes the limit) | ✅ |
| Library of Congress | Prints, photographs and posters (e.g. WPA posters) | Free JSON API; some images are small thumbnails | ✅ |
| People's Graphic Design Archive | Crowd-sourced, diverse graphic design history | RSS: `https://peoplesgdarchive.org/rss/home` (newest items added daily) | ✅ |

## Type and graphic design (new and recent)

| Source | What it is | How to pull | Status |
|---|---|---|---|
| Fonts In Use | Type at work in the real world | RSS: `https://fontsinuse.com/main.rss` (the old feedburner address redirects here). Staff Picks, better for curation: `https://feeds.feedburner.com/FontsInUseStaffPicks` | ✅ |

## Web and interface craft

| Source | What it is | How to pull | Status |
|---|---|---|---|
| Minimal Gallery | Curated website design, running since 2013 | RSS: `https://minimal.gallery/feed/` (updated daily) | ✅ |

## Podcasts and talks (every podcast has an RSS feed)

| Source | What it is | Status |
|---|---|---|
| Dive Club | Interviews with top product designers | ✅ `https://media.rss.com/diveclub/feed.xml` (new episodes weekly) |
| Design Details | Craft-focused, long-running | ⚠️ `https://feeds.simplecast.com/eew_vyNL` works, but the last episode was November 2023. Fine as an archive, nothing new. |
| Design Matters (Debbie Millman) | Long-form conversations with designers and artists | ✅ `https://feeds.acast.com/public/shows/67572f5f7205a5bc68e9792a` |

## Civic and public-service design

| Source | What it is | Status |
|---|---|---|
| GOV.UK design blogs | Design in government, Public Policy Design | ✅ `https://designnotes.blog.gov.uk/feed/` (monthly-ish) and `https://publicpolicydesign.blog.gov.uk/feed/` (slow, last post June 2026) |
| Civic Tech Field Guide | Tech for the common good | ⚠️ `https://civictech.guide/api/v1/feed.xml?kind=all` works, but it lists new directory entries (projects, orgs), not the weekly recaps |

## Candidates with feeds (checked 2026-12-09, not yet chosen)

| Source | What it is | How to pull | Status |
|---|---|---|---|
| Creative Boom | Art, design and illustration magazine | RSS: `https://www.creativeboom.com/feed/` (daily) | ✅ |
| Motionographer | Motion design and animation | RSS: `https://motionographer.com/feed/` (daily) | ✅ |
| DIELINE | Packaging design | RSS: `https://thedieline.com/feed/` (daily). Some articles are for paying members, so links may hit a paywall. | ⚠️ |
| Awwwards Sites of the Day | One standout website a day | RSS: `https://feeds.feedburner.com/awwwards-sites-of-the-day` (daily) | ✅ |
| UX Collective | UX and product design articles (on Medium) | RSS: `https://uxdesign.cc/feed` (daily). Mostly writing, not visuals, and some posts are behind Medium's paywall. | ⚠️ |
| Muzli blog | Design inspiration roundups (on Medium) | RSS: `https://medium.muz.li/feed` (several a week). Lately leans toward AI and tools; some posts paywalled. | ⚠️ |

## Browse shelf (no feed)

Good sites with no usable feed. We never fetch these. They're used two ways:

1. **The shelf:** a fixed list of links on the page, for when I want to browse myself.
2. **Daily spotlight:** each day, Claude picks one site from this list and adds a line on why it's worth a look today. Only the name, link and Claude's line are shown, so nothing is copied from the site.

| Site | What it is | Link |
|---|---|---|
| Letterform Archive | Lettering, type and graphic design history, incl. every issue of Emigre | https://oa.letterformarchive.org/ |
| Design Reviewed | Archive of 11,000+ graphic design artifacts (some paywalled) | https://designreviewed.com/ |
| It's Nice That | Design and visual culture magazine (its feed asks bots not to read it) | https://www.itsnicethat.com/ |
| AIGA Eye on Design | AIGA's design publication | https://eyeondesign.aiga.org/ |
| Brand New | Identity and branding reviews | https://www.underconsideration.com/brandnew/ |
| The Brand Identity | Identity design showcase | https://the-brandidentity.com/ |
| Visual Journal | Graphic design showcase | https://visualjournal.it/ |
| Visuelle | Creative showcase | https://visuelle.co.uk/ |
| SearchSystem | Graphic design image archive | https://www.searchsystem.co/ |
| Creative Exchange | Design showcase | https://www.creativeexchange.net/ |
| Artisan Global | Design showcase | https://www.artisanglobal.online/ |
| Design Dispatch | Design showcase | https://www.designdispatch.site/ |
| Godly | Web design gallery | https://godly.website |
| MaxiBestOf | Web design gallery | https://maxibestof.one |
| Land-book | Website gallery | https://land-book.com |
| Savee | Visual bookmarking and inspiration | https://savee.it |
| Motionographer Quickies | Short motion pieces | https://motionographer.com/quickie/ |
| Mobbin | Real app screens and flows (needs an account) | https://mobbin.com/ |
| Nicely Done | Screens and flows from real web apps | https://nicelydone.club/apps |
| SaaS Landing Page | SaaS landing page gallery | https://saaslandingpage.com/ |
| Dribbble | Designer community and shots | https://dribbble.com/ |
| Behance | Creative portfolios | https://www.behance.net/ |
| Lovers Magazine | Design magazine | https://spaces.is/loversmagazine |
| Staff Design | Profiles of senior individual-contributor designers | https://staff.design/ |
| Civic Service Design Brief | Newsletter on design in government | https://civicservicedesignbrief.beehiiv.com/ |
| Nava Insights | Government service design articles | https://www.navapbc.com/insights |

### Light daily check (checked 2026-12-09)

For a few shelf sites that publish often, we could read one "latest" page once a day, only where the site's `robots.txt` (its rules for automated visitors) allows it. Nothing is built yet. Site terms of use still need a read before we turn any of these on.

| Site | Allowed? | Practical? | Verdict |
|---|---|---|---|
| Brand New | Yes. Its rules don't block the listing page | Yes. `/brandnew/` lists posts under dated day headings, newest 2026-12-08 | ✅ Good candidate |
| It's Nice That | Technically yes for `/articles`, but they deliberately block bots from their feeds | Dates are relative ("8 days ago") | ⚠️ Allowed by the letter, against the spirit. Keep on the shelf unless you decide otherwise |
| Godly | Yes for general visitors, but it blocks ~40 AI bots and says `ai-train=no, use=reference` | Gallery pages, unclear | ⚠️ Our use isn't AI training, but sending its content to a model is close enough that I'd keep it on the shelf |
| AIGA Eye on Design | Unknown: its `robots.txt` couldn't be read | Unknown | ✋ Shelf |
| SearchSystem | Unknown: its `robots.txt` couldn't be read | Unknown | ✋ Shelf |

**Studios to study:** Obys (https://obys.agency), Holographik (https://www.holographik.co), Work & Co (https://work.co/), Fantasy (https://fantasy.co), Neither Nor (https://www.neithernor.studio/), MetaLab (https://metalab.co), Cuberto (https://cuberto.com), Basic/Dept (https://basicagency.com), ustwo (https://www.ustwo.com), Clay (https://clay.global), frog (https://www.frogdesign.com).

Left off the shelf: Academy UX, Inside Design, Toools, UX Tools and Figma Resources (career and tool resources rather than visual inspiration).

## Mine

| Source | What it is | How to pull | Status |
|---|---|---|---|
| My own Are.na channel | Things I save: glazes, collages, places, palettes | Are.na API; public channels need no login | ✅ |

## Evergreen seeds (for quotes and classics)

There's no good feed for quotes. Instead, keep a short hand-written list here of books, people and ideas Claude can draw from now and then. Starters:

- Josef Albers, *Interaction of Color*
- Sanzo Wada, *A Dictionary of Color Combinations*
- Anthony Hobday on the pillars of visual design (his Dive Club episode is a good start)

## Notes

- Respect rate limits and terms. Pull only what you need once a day, and always link back to the original.
