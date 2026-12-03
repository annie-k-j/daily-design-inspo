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

## v2 ideas

- "More like this / less like this" feedback that updates the taste profile
- An archive page of past days
- A weekly reflection question
- Pulling color from each day's picks
