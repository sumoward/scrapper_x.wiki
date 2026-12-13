# Overview and Setup

## Repository Layout

- `main.py` — Connects via CDP to `127.0.0.1:9222` and exports rendered profile posts
- `launch_chrome.ps1` — PowerShell helper to start Chrome with a dedicated temporary profile and remote debugging port
- `tests/` — Automated checks
- `pyproject.toml` / `requirements.txt` — Python dependencies
- `plan.md` — Design and iteration notes

## Running Locally

1. Start Chrome with a dedicated profile and remote debugging enabled, then sign in manually to `x.com`:
   ```bash
   google-chrome --remote-debugging-port=9222 --user-data-dir="$PWD/chrome_temp_profile" &
   ```
2. Run the exporter:
   ```bash
   python3 main.py
   ```

> Use only for content you are authorized to access and in accordance with X's terms.
