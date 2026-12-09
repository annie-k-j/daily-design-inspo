# Notes

A running log of decisions, dead ends and what I learned. This becomes the case study.

## 2026-12-01: Planning

- **Problem:** too much design content, scattered everywhere since Twitter stopped doing the curating. I also want a daily habit of looking closely at good work, to build my visual taste.
- **Decision: three items a day, never more.** Kept deliberately small so it never feels overwhelming.
- **Decision: Claude curates, from sources I approve.** It doesn't search the whole internet. My taste profile guides the picks. I set the taste, Claude does the volume.
- **Decision: each pick gets a "what to notice" line**, so looking turns into learning. This is the main difference from a feed reader.
- **Decision: old work counts as much as new.** Museum and archive APIs supply older work.
- **Decision: RSS and official APIs only, no scraping.** It's more reliable, and it respects the sources.
- **Decision: no AI-generated imagery.**
- **Decision: the page's visual design is my playground**, kept open on purpose.
- **Cut from v1:** saving, feedback, notifications, job leads, weekly reflection.

## 2026-12-03: Repo setup

- **Built:** the GitHub repo, with these planning docs, a `.gitignore`, a short README, and the first commit.
- **Decision: host on the free GitHub Pages address** (`annie-k-j.github.io/daily-design-inspo`). A custom domain can come later; it's an easy add.
- **Decision: use the GitHub Models free tier for the AI step**, instead of the paid Anthropic API. Free is right for a learning project, and it runs on the token GitHub Actions already has, so there's no extra key to manage. The provider stays swappable, so moving to another model later is a small change.
- **Decision: a failed or rate-limited run keeps yesterday's picks.** The page never goes blank; it just shows the last good day.
- **Learned:** clone (copy the repo to a machine), commit (save a snapshot with a message), push (send commits to GitHub), branch (a parallel line of work that gets merged back via a pull request).
- **Open questions:** free-tier daily limits for the model we pick (check in step 5).

## 2026-12-09: Checking the sources

- **Built:** checked every 🔍 source in `SOURCES.md` and wrote down the real feed addresses.
- **Works (8 feeds):** People's Graphic Design Archive, Fonts In Use (main and Staff Picks), Minimal Gallery, Dive Club, Design Matters, two GOV.UK design blogs. Plus Civic Tech Field Guide and Design Details with caveats.
- **Dropped (no usable feed):** It's Nice That, AIGA Eye on Design, Brand New, Civic Service Design Brief, Nava Insights. It's Nice That does have a feed, but it asks bots not to read it, and "respect the sources" was a rule from day one.
- **Reddit thread:** checked 14 more sites from a list I found. Only Creative Boom, Motionographer and DIELINE have working feeds. Most galleries (Godly, Savee, Land-book) have none.
- **Second list:** about 50 more sites, including agency and designer portfolios. Awwwards Sites of the Day, UX Collective and Muzli have feeds. Portfolios don't, and they rarely change, so they're better as a browse list.
- **Decision: sites without a feed become a "Browse shelf", plus a daily spotlight.** We never fetch them. The page shows a fixed shelf of links, and each day Claude picks one shelf site with a line on why it's worth a look. This keeps the no-scraping rule and still uses sites I love. Build this into the page in step 3 and the picking step in step 5.
- **Decision: allow a light daily check as a middle path.** For shelf sites whose `robots.txt` allows it, a script may read one "latest" page once a day, link back, and copy nothing beyond titles and links. Checked five sites: only Brand New is a clean fit. It's Nice That and Godly are allowed on paper but signal they don't want automated use, so they stay on the shelf.
- **Learned:** a feed can exist and still be dead. Checking the newest item's date matters as much as checking that the address loads.
- **Decision: add Creative Boom, Motionographer, DIELINE and Awwwards Sites of the Day.** UX Collective and Muzli went to the shelf: their feeds work, but they're more writing and tools than visuals.
- **Open questions:** read Brand New's terms before turning on its daily check.

## v2 ideas

- "More like this / less like this" feedback that updates the taste profile
- An archive page of past days
- A weekly reflection question
- Pulling color from each day's picks
