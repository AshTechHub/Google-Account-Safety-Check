# Account Safety Check

**Official site:** https://ashtechhub.github.io/Google-Account-Safety-Check/

This is the **only official address**. Copies hosted elsewhere are unauthorized and are not created or checked by AshMade (AshTechHub). If this page is opened on another web address or inside another site, it displays a red warning (and local `file://` copies display a notice).

A free, private, mobile-friendly checklist to help both **non-technical** and **technical** users check whether their Google account may have been compromised.

> **Important:** This is a guided checklist, not a scanner. Only Google can see real login activity, so no outside tool can guarantee an account is safe.

## What it checks

You can open any single check in one tap, jump straight to Google via **Quick links**, or tap **Check everything** to walk through all eight checks in order.

**Start here** (these three catch most break-ins):

1. **Who is signed in?** — Check phones, tablets, and computers on the account.
2. **Any sign-in you don't recognize?** — Review recent security alerts for unfamiliar places or times.
3. **Extra lock when you sign in** — Confirm 2-Step Verification or a passkey is on and every listed device/app is yours.

**Also check:**

4. **Is my password in a leak?** — Opens Google's Password Checkup first (no typing needed). An optional, tucked-away *Advanced* check lets technical users test a reused password against Pwned Passwords using k-anonymity.
5. **Has this Gmail been leaked?** — Links to Have I Been Pwned and explains what a breach means.
6. **Backup email and phone** — Confirms both recovery email and recovery phone belong to you.
7. **Apps using your account** — Reviews and removes third-party apps you don't recognize.
8. **Is your mail being copied?** — Checks Gmail forwarding, filters, "Send mail as", and delegation (with phone "Desktop site" instructions and an option to check later on a computer).

Also included:

- **Direct domain hints:** Every external button shows the exact domain it opens (for example `myaccount.google.com` or `haveibeenpwned.com`) to build safe link-checking habits.
- **Quick links (direct to Google):** Collapsed shortcut list on the home screen for technical users who want 1-tap access without stepping through cards.
- **Bonus checks (optional):** Pointers for Google Photos Partner Sharing, browser extensions, and shared Google Drive files.
- **Helper mode:** Switch to **Helping someone** for short prompts to read aloud while walking someone else through their own device.
- **Emergency steps:** Ordered checklist behind **I think I'm hacked**.
- **Results, Copy & Print:** Clear verdict, per-check summary, copyable summary, printable results view, and a printable blank paper checklist.
- **Mobile & in-app browser friendly:** Responsive layout with safe-area insets, OS-aware `sms:` sharing, legacy WebView fallbacks, light/dark themes, and a gentle tip when opened inside an in-app browser (like Instagram or Facebook).
- **Accessibility:** Skip link, `<noscript>` fallback links, keyboard focus management, `aria-live` announcements, and WCAG AA contrast.

## Why this site can be trusted (and how to verify)

- **One official address:** `ashtechhub.github.io/Google-Account-Safety-Check` on GitHub Pages under `AshTechHub`.
- **No server, no login, no tracking:** One static HTML file with no cookies, analytics, or database.
- **Strict Content-Security-Policy:** Executable scripts are locked by a **SHA-256 hash** (no `script-src 'unsafe-inline'`), and network requests are restricted to `api.pwnedpasswords.com` only.
- **No password required:** Google's Password Checkup is always the primary option. Never type a Google password into a website you don't trust — only on `accounts.google.com`.
- **Inspectable source:** You can read `index.html` right here on GitHub (or via View Source) to confirm exactly what it runs.
- **User-initiated actions only:** Share and Copy run only when you press them.

## Privacy

- Passwords typed into the optional advanced check are hashed locally in your browser (SHA-1), sent only as the first 5 hex characters with `Add-Padding: true`, never saved, and cleared immediately after checking or when leaving/hiding the tab.
- Checklist answers stay only in your browser tab's `sessionStorage` and are never sent anywhere. They clear when you press **Reset all answers** or close the tab.
- There are no cookies, no tracking, and no analytics.

## Project files

- `index.html` — The complete single-file web app (HTML, CSS, JS).
- `og-image.png` — 1200x630 social preview image showing the unified name and official address.
- `README.md` — Project overview and setup instructions.
- `SECURITY.md` — Security promises, reporting instructions, and CSP hash maintenance guide.
- `LICENSE` — Source-available, all-rights-reserved license (auditable, not permitted for cloning/republishing).
- `.gitattributes` — Enforces LF line endings so the CSP script hash matches byte-for-byte on GitHub Pages.
- `.gitignore` — Excludes OS and editor temporary files.
- `.nojekyll` — Serves static files cleanly on GitHub Pages without Jekyll processing.

## Publishing to GitHub Pages

1. Initialize and push this folder to a **public** GitHub repository named `Google-Account-Safety-Check` under `AshTechHub`:
   ```bash
   git init
   git add .
   git commit -m "Initial release of Account Safety Check"
   git branch -M main
   git remote add origin https://github.com/AshTechHub/Google-Account-Safety-Check.git
   git push -u origin main
   ```
2. On GitHub, go to **Settings -> Pages**, select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
3. Wait a minute for the site to go live at `https://ashtechhub.github.io/Google-Account-Safety-Check/`.
4. Turn on private reporting: **Settings -> Code security -> Private vulnerability reporting -> Enable**.

## Local testing

Do not open `index.html` only via `file://` if testing the password breach check or clipboard API (they require a secure context). Run a quick local server instead:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Limitations

- "No problems found" does not prove an account is completely safe.
- Google occasionally moves settings URLs. Please open an issue if any link changes.
- Work or school accounts are managed by an administrator, so some pages may differ.
- This guide does not scan devices for malware or read Gmail messages.

## License

Copyright (c) 2026 AshMade (AshTechHub). All rights reserved. See [LICENSE](LICENSE).

## Disclaimer

Independent project by **AshMade (AshTechHub)**. Not affiliated with Google LLC or Have I Been Pwned.
