# CLAUDE.md

Context for Claude Code. Read this first, then `BRIEF.md`, `TASTE.md` and `SOURCES.md`.

## What this project is

**Morning Desk** (working name): a small personal site that shows me three design-y things to look at each weekday, picked by Claude from sources I've approved. Each pick comes with a one-line "what to notice", to help me build my visual taste.

The full brief is in `BRIEF.md`. The taste profile Claude uses to choose is in `TASTE.md`. The candidate sources are in `SOURCES.md`.

## About me, and how I want to work

- I'm an experienced product designer, not an engineer. I'm comfortable with design systems, HTML/CSS concepts and product thinking. I'm newer to git, the command line, APIs and deployment.
- **This is a learning project and a portfolio piece.** I'd rather understand what we're doing than have it done fast.
  - Explain what you're about to do, and why, before doing it. Keep explanations short and plain.
  - Work in small steps I can see and test. Show me the result before moving on.
  - When there's a real choice (a library, a structure, an approach), give me two or three options with tradeoffs and a recommendation, then let me decide.
  - Teach me the git basics as we go: commit, push, branch. Don't assume I know them.
- **I want to own the visual design.** The page's color, type and layout are my creative playground. Build plain, accessible scaffolding and leave the styling to me unless I ask. Don't add a design system, UI framework or theme on your own.

## Working agreements

- **Keep it simple.** Prefer plain HTML, CSS and a small amount of JavaScript for the page. For the daily script, pick whatever is simplest to read and maintain (propose an option and explain why). Avoid frameworks unless there's a clear reason.
- **AI provider:** use the GitHub Models free tier for the daily pick. Keep the provider swappable (one small module, model name in config) so we can move to the Anthropic API or another provider later. If a run fails or is rate-limited, leave yesterday's picks in place rather than showing an empty page.
- **Secrets:** in GitHub Actions, use the built-in `GITHUB_TOKEN` with `models: read` permission. For local runs, a personal access token lives only in a local `.env` that's in `.gitignore`. Any future provider key goes in GitHub Actions secrets. Never commit keys, never print them.
- **Sources:** RSS feeds and official APIs first. The one exception is a light daily check: for a site listed for it in `SOURCES.md`, read one "latest" page once a day, only if its `robots.txt` and terms allow it and it doesn't signal against automated or AI use. Take only titles and links. No other scraping. Respect rate limits and terms, and always link back to the original.
- **Accessibility:** WCAG AA from the start. Semantic HTML, alt text, real contrast, keyboard friendly, respects reduced motion.
- **Commit often**, with clear messages, so there's an easy way back.
- **Keep `NOTES.md` updated:** after each working session, add a short dated entry covering what we built, decisions made and why, what we cut, and open questions. This becomes my case study.
- This repo is public. Don't put personal details in code, comments or notes beyond what's already in these files.

## Rough architecture (a starting point, not a decision)

1. `SOURCES.md` → a machine-readable source list (e.g. `sources.json`) we create together.
2. A daily script, run by a scheduled GitHub Action on weekday mornings (Eastern time):
   - fetch recent items from the feeds, plus a few random items from the archive APIs
   - send the candidates, the rules from `BRIEF.md` and `TASTE.md` to the AI model (GitHub Models for now)
   - get back exactly three picks, each with title, link, source, format, an image if there is one, and a "what to notice" line
   - save them as `data/YYYY-MM-DD.json` and `data/today.json` (if the run fails, keep yesterday's `today.json`)
3. A static page on GitHub Pages (the free `github.io` address for now) that reads `today.json` and shows the three picks.

Build the pipeline with fake data first, so the page can be designed before the AI part exists.

## Suggested order for the first sessions

1. **Set up:** create the repo, `.gitignore`, a basic README, and the first commit and push. Explain each step.
2. **Verify sources:** check every 🔍 entry in `SOURCES.md`. Confirm the feed or API works, then update the file with the real URLs and statuses.
3. **Page skeleton:** an accessible static page that renders three picks from a hand-written `today.json`. Deploy it to GitHub Pages so there's a real URL early.
4. **Fetching:** a script that collects candidates from the verified sources into a local file. No AI yet.
5. **Picking:** add the AI call (GitHub Models) that chooses three and writes the "what to notice" lines. Test it locally.
6. **Automation:** a GitHub Action that runs it every weekday morning and commits the new data.
7. **Then I design the page.**

## Out of scope for v1

Accounts or login, saving or favoriting, feedback buttons, email or notifications, job leads, analytics or tracking. Note ideas for these in `NOTES.md` under "v2 ideas" and keep going.
