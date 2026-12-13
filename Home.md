# X Profile Scraper (`scrapper_x`) — Wiki

Welcome to the documentation Wiki for **X Profile Scraper** (`sumoward/scrapper_x`), a local Python utility that connects to a dedicated, user-signed-in Chrome instance over CDP (`127.0.0.1:9222`) to export posts rendered for a single X (Twitter) profile without storing credentials.

Part of Brian Ward's open learning lab at **[sumoward.github.io](https://sumoward.github.io)** — exploring browser-automation ergonomics with strict credential boundaries.

## Quick Navigation

- **[Overview and Setup](Overview-and-Setup)** — Launching Chrome with remote debugging, running `main.py`, output layout (`tweets/`, `scraper.log`), and tests
- **[AI & Agent Lessons Learned](AI-Lessons-Learned)** — Credential-free CDP attachment, DOM volatility on X, and ethical/scope guardrails

## What Was Explored Here

- Attaching to a dedicated local Chrome profile via Chrome DevTools Protocol (`--remote-debugging-port=9222`) so the script never handles or stores user passwords
- Structuring local exports and logging (`tweets/`, `scraper.log`) with explicit documentation of limitations (no guaranteed complete history, no media extraction, no truncated-post expansion)
