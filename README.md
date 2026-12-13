# Account Safety Check

**Official site:** https://ashtechhub.github.io/Google-Account-Safety-Check/

This is the only official address. Copies elsewhere are not made or checked by AshMade. If the page is opened on any other address, it shows a red warning.

A free, simple guide to help you check whether your Google account may be compromised.

**Important:** this is a guide, not a detector. Only Google can see real login activity, so no outside tool can prove an account is safe.

## What it does

The page walks through eight checks. You can open any one, or let **Check everything** take you through them in order.

**Start here** (these three catch most break-ins):

1. **Who is signed in:** look for phones or computers you don't recognize.
2. **Sign-in alerts:** look for places or times you don't recognize.
3. **Extra lock:** make sure 2-Step Verification or a passkey is on and every phone or key listed is yours.

**Also check:**

4. **Password:** opens Google's Password Checkup first (no typing). Optionally checks a password against known leaks with the free Pwned Passwords service; the manual field is tucked away so most people never type anything.
5. **Email leak:** links to Have I Been Pwned and explains how to read the result.
6. **Backup email and phone:** confirm both recovery contacts are yours.
7. **Apps using your account:** remove third-party apps you don't recognize.
8. **Mail copying:** look for unknown forwarding, filters and delegates in Gmail.

Each check shows what is normal, links to the right Google page, and asks you to mark it as fine, wrong or not sure. A short tip then says what to do.

Also included:

- **Results page:** a plain-language verdict, a status for every check, a copyable summary, a print view that shows only the results, and a recovery list if anything looks wrong.
- **Print a blank checklist:** a printable paper version.
- **Helper mode:** for walking someone else through their own device, with a short line to say at each step.
- **Emergency steps:** an ordered list for an account that seems hacked right now (the "I think I'm hacked" link).
- **Share button:** opens a share sheet with WhatsApp, Telegram, Facebook, X, email and text links, a copy-link button, and (where the browser supports it) a **More** button for the system share sheet, which includes Instagram. Only the official URL is shared.
- A **skip link**, a `<noscript>` list of direct links, light and dark themes, and print styles.

## Layout

- **Top bar:** the name on the left and a Share button on the right, always in reach, with a thin progress line underneath.
- **Intro:** one clear "Check everything" button, a quiet "I think I'm hacked" link, a "For me / Helping someone" switch, then two short lists of checks and two folded notes ("Before you start", "After the check").
- **One check per screen:** each check opens on its own page, so nothing is long or crowded. A bottom bar shows how many are done and leads to the results.
- **Still one page:** one static file. The only extra file is `og-image.png`, the preview picture shown when the link is shared.

## Don't type passwords into sites you don't trust

As a general rule, never type a password into a website you don't fully trust. Whoever runs a site can capture what you type, and scammers copy real-looking pages to steal passwords. For Google itself, only type your password on `accounts.google.com`.

## Why this site can be trusted (and how to check)

- **Official address:** `ashtechhub.github.io/Google-Account-Safety-Check`, hosted by GitHub Pages under the AshTechHub account.
- **No server of its own:** one static file, no login, no database.
- **Readable:** open `index.html` (or View source in your browser) and read exactly what it does.
- **Enforced by your browser:** a Content-Security-Policy in the page limits it to contacting one outside service, `api.pwnedpasswords.com`. Passwords are hashed in your browser and only the first 5 characters of the hash are sent (the k-anonymity method).
- **You can skip typing:** the page offers Google's Password Checkup first, and the other checks never ask for a password.
- **Share and copy are user-initiated:** nothing leaves the device until the Share or Copy buttons are pressed.

A website can't prove its own honesty, so don't rely on this page alone: check the address bar, and prefer the no-typing option if in doubt.

## Privacy

- A password you type is never saved. It is cleared after the check.
- Your answers (fine, wrong, not sure) are kept only in your browser's session storage so a refresh doesn't lose them. They stay in that tab, are never sent anywhere, and are cleared when you press **Reset all answers** or close the tab.
- There is no tracking, no analytics and no cookies.

## Files

- `index.html`: the whole site (page, styles and script in one file).
- `og-image.png`: the 1200×630 dark preview image used by `og:image` and `twitter:image` when the link is shared. Keep it in the same folder as `index.html` on GitHub Pages.
- `README.md`, `SECURITY.md`, `LICENSE`: documentation and licence.

## Run it yourself

Download `index.html` and open it in a modern browser. No install or build step is needed. The password check needs an internet connection and a secure context, so it works most reliably over HTTPS or a local static server (for example `python3 -m http.server`) rather than `file://`.

If you host your own copy, also update the `og:image`, `twitter:image`, `og:url` and `canonical` addresses in the page head. Change `OFFICIAL_HOST` and `OFFICIAL_URL` near the top of the script, or visitors will see the "not the official address" warning. Also update `LINKS_REVIEWED` (format `YYYY-MM`) when you re-check Google's settings URLs; it is shown as "Links checked: …" in the trust section. The MIT license lets you copy and modify this, as long as the copyright notice stays.

## Limitations

- "No breaches found" does not mean your account is safe.
- Google may change its settings page links over time. Please report any that break.
- Work or school accounts are managed by an admin, so some pages may differ or be missing.
- It does not scan for viruses or read your Gmail.

## Feedback & issues

Spotted a broken Google link or confusing wording? Open an issue in this repository. To report a security problem privately, see [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE). Copyright (c) 2026 AshMade (AshTechHub).

## Disclaimer

Independent project by **AshMade**. Not affiliated with Google or Have I Been Pwned.
