# Morning Desk — v1 brief

*Working name. Draft, December 2026.*

## The idea

Three design-y things to look at today, picked for me by Claude.

## Why I'm building it

1. **There's too much, and it's scattered.** Design Twitter used to do the curating. Now good work is spread across newsletters, archives, podcasts and galleries, and I don't know what I don't know.
2. **I want to build my visual taste.** I'm very good at solving within constraints. I want to get better at making things look good and really *sing*. That takes a habit of looking closely at great work every day.
3. **I want something I built.** A small, real tool I can show and explain in interviews: the problem, the decisions, what I cut, how I iterated.

## Rules

- **Exactly three items a day.** Never more. Some days won't cover every stream, and that's fine.
- **Any format:** an image, a poster, a typeface in use, a website, an article, a podcast episode, a quote, an old project.
- **Old is as good as new.** A 1960s poster counts as much as last week's newsletter.
- **Variety:** the three should differ in format and era. No three podcasts in a row.
- **Each item gets a "what to notice" line.** One sentence pointing my eye at something specific (spacing, color, hierarchy, a type pairing), so looking turns into learning. This matters more than a summary.
- **No AI-generated imagery.**

## How it works

1. **Sources** (`SOURCES.md`): a list of feeds and open APIs I've approved. Claude picks from these, not the whole internet. RSS and official APIs only, no scraping.
2. **Taste profile** (`TASTE.md`): plain-language notes on what I'm into, what I want to learn, and what to avoid. Claude reads it every run.
3. **Daily run**: a scheduled GitHub Action on weekday mornings. It gathers recent candidates from the feeds plus a few random pulls from the archive APIs, asks Claude to pick three using the taste profile and the rules above, and writes the result to a small data file (e.g. `today.json`, with older days kept as history).
4. **The page**: a static site on GitHub Pages that shows today's three.

## The page is my canvas

The visual design (color, type, layout, how it changes day to day) is where I play. Not decided yet, on purpose. I'll figure it out by making things.

## Principles

- Accessible (WCAG AA), plain language, fast.
- No login, no accounts, no tracking.
- Small enough to finish.

## Not in v1

Saving or favoriting, notes, "more like this / less like this" feedback, email or notifications, job leads, a weekly reflection prompt. All good v2 ideas, and they make the "how I iterated" part of the case study.

## Accounts and costs

- GitHub (free): repo, Actions, Pages.
- GitHub Models (free tier) for the daily pick, using the workflow's built-in token. The provider stays swappable, so a paid API (e.g. Anthropic) is an option later. Any key lives in GitHub Actions secrets, never in the code.

## Writing it up as I go

Keep a running `NOTES.md` with decisions, dead ends and screenshots. That turns into the case study.
