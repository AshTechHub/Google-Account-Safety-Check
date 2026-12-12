# Account Safety Check

**Official site:** https://ashtechhub.github.io/Google-Account-Safety-Check/

This is the only official address. Copies elsewhere are not made or checked by AshMade. If the page is opened on any other address, it shows a red warning.

A free, simple guide to help you check whether your Google account may be compromised.

**Important:** this is a guide, not a detector. Only Google can see real login activity, so no outside tool can prove an account is safe.

## What it does

1. **Password check:** offers Google's own Password Checkup first (no typing), and optionally checks a password against known data leaks using the free Pwned Passwords service. The manual field is hidden behind an "advanced" disclosure so most people never need to type anything.
2. **Email breach lookup:** links to Have I Been Pwned and explains how to read the result.
3. **Google account audit:** a six-step checklist (recent activity, signed-in devices, 2-step verification, recovery email and phone, connected apps, Gmail forwarding, filters and delegates). Each step shows what is normal before asking for a decision, and a "short on time" note points to the three items that catch most break-ins.
4. **Summary and action plan:** a plain-language recap, a copyable summary, a print view that shows only the results, a print-only blank checklist, and a recovery checklist if anything looks wrong.

Also includes a **Helper mode** (for walking someone else through their own device, with a short script per step), an **Emergency steps** drawer for accounts that appear hacked right now, a **Share button in the top bar** that opens a share sheet (the system share sheet where available, which includes Instagram, plus direct WhatsApp, Telegram, Facebook, X, email and text links, and a copy-link button; all share only the official URL), a **skip link**, and a `<noscript>` notice.

## Layout

- **Top bar:** the name on the left and a Share button on the right, always in reach. After the intro scrolls away, a compact 4-step tracker appears under it, with a thin overall progress line.
- **Calm intro:** one clear "Start the check" button, a quiet emergency button, and the extra notes tucked into "Before you start".
- **One step at a time:** the six account checks are collapsible rows. Marking one moves you to the next, so the page stays short.
- **Still one page:** one static page. The only extra file is `og-image.png`, the preview picture shown when the link is shared.

## Don't type passwords into sites you don't trust

As a general rule, never type a password into a website you don't fully trust. Whoever runs a site can capture what you type, and scammers copy real-looking pages to steal passwords. For Google itself, only type your password on `accounts.google.com`.

## Why this site can be trusted (and how to check)

- **Official address:** `ashtechhub.github.io/Google-Account-Safety-Check`, hosted by GitHub Pages under the AshTechHub account.
- **No server of its own:** one static file, no login, no database, nothing stored.
- **Readable:** open `index.html` (or View source in your browser) and read exactly what it does.
- **Enforced by your browser:** a Content-Security-Policy in the page limits it to contacting one outside service, `api.pwnedpasswords.com`. Passwords are hashed in your browser and only the first 5 characters of the hash are sent (the k-anonymity method).
- **You can skip typing:** the page offers Google's Password Checkup first, and steps 2 to 4 never ask for a password.
- **Share and copy are user-initiated:** nothing leaves the device until the Share or Copy buttons are pressed.

A website can't prove its own honesty, so don't rely on this page alone: check the address bar, and prefer the no-typing option if in doubt.

## Privacy

- Nothing you type is stored.
- There is no tracking and no analytics.

## Files

- `index.html`: the whole site (page, styles and script in one file).
- `og-image.png`: the 1200×630 preview image used by `og:image` when the link is shared. Keep it in the same folder as `index.html` on GitHub Pages.
- `README.md`, `SECURITY.md`, `LICENSE`: documentation and licence.

## Run it yourself

Download `index.html` and open it in a modern browser. No install or build step is needed. The password check needs an internet connection and a secure context, so it works most reliably over HTTPS or a local static server (for example `python3 -m http.server`) rather than `file://`.

If you host your own copy, also update the `og:image` and `twitter:image` addresses in the page head. Change `OFFICIAL_HOST` and `OFFICIAL_URL` near the top of the script, or visitors will see the "not the official address" warning. Also update `LINKS_REVIEWED` when you re-check Google's settings URLs (shown as "Links checked: …" in the trust section). The MIT license lets you copy and modify this, as long as the copyright notice stays.

## Limitations

- "No breaches found" does not mean your account is safe.
- Google may change its settings page links over time. Please report any that break.
- Work or school accounts are managed by an admin, so some pages may differ or be missing.
- It does not scan for viruses or read your Gmail.

## Feedback & issues

Spotted a broken Google link or confusing wording? Open an issue in this repository. To report a security problem privately, see [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE). Copyright (c) 2026 AshMade.

## Disclaimer

Independent project by **AshMade**. Not affiliated with Google or Have I Been Pwned.
