# AI & Agent Lessons Learned (X Profile Scraper)

This page records what we learned about working with AI and autonomous coding agents while building **X Profile Scraper** (`sumoward/scrapper_x`).

## How AI & Agents Interacted with Browser Automation & CDP

- **CDP attachment keeps credentials completely out of code:** Having the user sign in manually inside an isolated Chrome profile (`--remote-debugging-port=9222`) eliminated password handling, 2FA automation, and secret-leakage risks from the codebase.
- **Explicit limitation docs prevent brittle over-engineering:** Clearly documenting what the tool does *not* guarantee (complete history, media downloads, truncated-post expansion, restricted tabs) kept agent iterations focused and honest instead of piling on fragile DOM hacks.
- **Dynamic SPA timelines resist naive selectors:** Virtualized feeds on X recycle DOM nodes as you scroll; deduplicating captured posts by stable IDs/links and logging progress to `scraper.log` made runs inspectable and resilient.

## Verification Boundaries

- **Offline syntax/unit checks vs. live authenticated sessions:** Python compilation (`py_compile`) and unit tests verify parsing and deduplication logic offline, while real CDP scrolling and DOM selectors depend on a live signed-in Chrome session.

## Practical Takeaways

- **Never put login credentials into browser automation scripts:** Attach to a dedicated, manually signed-in browser profile instead.
- **Write down known limitations in the README upfront:** Clear scope prevents agents from inventing unreliable workarounds.
- **Isolate DOM extraction from export/deduplication logic:** Pure Python helpers can be unit-tested offline even when the live site requires auth.
