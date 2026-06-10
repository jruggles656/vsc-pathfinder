# CLAUDE.md

## What This Is

VSC Pathfinder — a quiz-style web app for the CSUSB Veterans Success Center that routes students (prospective / incoming / continuing × veteran / dependent) to a personalized benefits checklist. Currently an interactive mockup; production build will be a Vite + React + TypeScript PWA.

Planning docs live in the vault at `03-Work/VSC-Benefits-App/` (not in this repo).

## Project Structure

- `index.html` — self-contained interactive mockup. All content lives in the JS objects at the top of the script (`CONTACTS`, `LINKS`, `CTAS`, `Q1`–`Q3`, `RESULTS`) — this mirrors the future `quiz-content.json`.
- `deck.html` — self-contained flow-review slide deck.

## Development

No build system yet — open the HTML files directly in a browser. GitHub Pages serves `index.html` at the repo's Pages URL.

## Rules

- Security: never commit API keys, tokens, Tailscale IPs (100.x.x.x), or student IDs
- **No PII ever** — the app must stay anonymous: no logins, no form submissions, no analytics that identify students
- Benefit content is **draft until VSC staff sign off** — pages pending review carry a draft note; don't remove those notes without confirmed steps
- Keep everything self-contained/static — no backends, no databases
