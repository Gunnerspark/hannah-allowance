# Hannah's Allowance Jar

A single-page web app hosted on GitHub Pages, with a Google Sheet (via Apps Script) as the shared backend so Mom and Dad can both edit the same jar from their phones.

Files:
- `index.html` — the app. One line to edit (`API_URL`).
- `Code.gs` — the Apps Script backend. One line to edit (`FAMILY_PIN`).

## Part 1 — Google Sheet backend (about 10 minutes, do this first)

1. Go to sheets.google.com and create a new blank sheet. Name it **Hannah Allowance**.
2. In the sheet: **Extensions → Apps Script**.
3. Delete whatever is in the editor, paste the full contents of `Code.gs`.
4. Change `FAMILY_PIN = 'CHANGE-ME'` to a PIN you and Kaki will share (e.g. `'7734'`). Save (Ctrl/Cmd+S).
5. Click **Deploy → New deployment**.
   - Click the gear next to "Select type" → **Web app**.
   - Description: `allowance v1`
   - Execute as: **Me**
   - Who has access: **Anyone**  ← required so the phones can reach it without a Google login. The PIN is what keeps strangers out.
   - Click **Deploy**, approve the permissions prompt (it will warn the app is unverified — that's normal for your own script; click Advanced → Go to project).
6. Copy the **Web app URL** (ends in `/exec`). You'll need it in Part 2.
7. Sanity check: open that URL in a browser tab. It should say `Allowance jar backend is running.`

The script creates three tabs in the sheet the first time it saves: **State** (the raw data — don't edit), **Ledger** (every add/take-away/withdraw, newest first), and **Weeks** (one row per finished week). Ledger and Weeks are rebuilt from State on every save, so treat them as read-only views.

### Changing the PIN or script later
Edit in Apps Script, then **Deploy → Manage deployments → pencil icon → Version: New version → Deploy**. The URL stays the same. (If you use "New deployment" instead, you get a new URL and have to update `index.html`.)

## Part 2 — Put it on GitHub Pages (with Claude Code)

1. Open `index.html`, find the line near the top of the `<script>`:
   ```js
   const API_URL = '';
   ```
   and paste the Web app URL between the quotes.
2. In Claude Code on the desktop, from a folder containing `index.html` and this README:
   ```
   Create a public GitHub repo called hannah-allowance, commit index.html and README.md
   to main, and enable GitHub Pages from the main branch root.
   ```
   (Claude Code will use `gh repo create` and `gh api` for the Pages setting. If `gh` isn't authenticated, run `gh auth login` first.)
3. After a minute, the site is live at `https://<your-github-username>.github.io/hannah-allowance/`.
4. Open it on each phone. It asks for the family PIN once and remembers it. Use **Share → Add to Home Screen** so it feels like an app.

Leave `Code.gs` out of the repo if you'd prefer the PIN not be public — or commit it with `CHANGE-ME` left in place. The PIN only lives in the script on Google's side.

## How the sync works

- Every save posts the whole state to the script with a revision number. If the other phone saved first, the app pulls the newer copy and asks you to redo the action (this is rare — it only bites if you both tap within the same couple of seconds).
- The app re-checks the sheet every 30 seconds and whenever you reopen it, so the other phone's changes show up without a refresh.
- If the phone is offline, it shows the last copy it saw and tells you saves didn't go through.
- If `API_URL` is left blank, the app still works, but each phone keeps its own private jar.

## Sunday ritual

The Monday rollover is automatic, but on Sundays a big yellow **"It's Sunday! Put it in the piggy bank"** button appears so Hannah can press it herself and watch the coins go in. The same action lives in Settings on any other day.
