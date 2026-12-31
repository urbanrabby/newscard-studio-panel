# NewsCard Studio — Setup Wizard & Control Panel (PWA)

A **completely standalone, white-label, zero-server** web app (installable PWA) that lets **any user** connect their own GitHub account, Facebook Page, optional Gemini AI key, and optional Telegram bot in minutes — directly from their browser.

## How It Works
1. Open the hosted panel (`index.html` via GitHub Pages).
2. Complete the guided **5-step Setup Wizard**:
   - **Step 1 (GitHub):** Enter a GitHub Personal Access Token (`repo` + `workflow` classic token recommended, or fine-grained token with `Administration`, `Actions`, `Contents`, `Issues`, `Secrets`, `Variables` Read/Write). Either generate a **brand-new private repository** in 1 click from the clean template (`urbanrabby/newscard-studio-bot`) or connect an existing one.
   - **Step 2 (Facebook Page):** Follow the concise Meta Developer guide and enter your `FB_PAGE_ID` and long-lived `FB_PAGE_TOKEN`.
   - **Step 3 (AI & Telegram — Optional):** Add `GEMINI_API_KEY`, `TELEGRAM_BOT_TOKEN`, and `TELEGRAM_CHAT_ID`, or skip for later.
   - **Step 4 (Branding):** Configure your page name (`site_text`), card size/ratio, color preset, default tag (`card_tag` + `auto_card_tag`), language mode, post mode (`approve`/`auto`), and optional `logo.png`.
   - **Step 5 (1-Click Auto Setup):** Creates your private repo (if new), enables Actions write permissions, encrypts every secret **client-side in your browser** using `libsodium` sealed-box (`libsodium-wrappers@0.9.0`), writes them to GitHub Actions Secrets, sets `POST_MODE`, updates `bot/config.json`, uploads `logo.png`, and dispatches `check-setup.yml` to verify everything.
3. Manage everything daily inside the full **Control Panel PWA** (`অনুমোদন`, `সব খবর`, `কন্ট্রোল`, `সেটিংস`, `অ্যাকাউন্ট`).

## Key Features
- **Zero-server & Privacy-first:** No backend server, no database. All tokens stay strictly inside the user's browser `localStorage` and their own private GitHub repository Secrets.
- **Full Control Panel:** Approval queue with private image Blob previews, crop/replace/caption modal, 1-click photocard download, WhatsApp-style long-press bulk delete, 22 quick BD news site chips + 1-click URL-to-card generator, `local_feed.json` viewer, BD peak-time banner, 37 source toggles, smart viral engine settings, and Secret Update / Re-run Wizard modal.

## Security Notes
- Never paste tokens, API keys, or secrets in chat messages or screenshots.
- This panel never sends your credentials anywhere except directly to `https://api.github.com`.
- Every GitHub Secret is encrypted client-side using the repository's public key (`crypto_box_seal`) before leaving the browser.
