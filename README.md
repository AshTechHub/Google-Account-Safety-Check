# Account Safety Check

**Official site:** https://ashtechhub.github.io/Google-Account-Safety-Check/

This is the only official address. Copies elsewhere are not made or checked by AshMade. If the page is opened on any other address, it shows a red warning.

A free, simple guide to help you check whether your Google account may be compromised.

**Important:** this is a guide, not a detector. Only Google can see real login activity, so no outside tool can prove an account is safe.

## What it does

1. **Password check:** tells you if a password appears in known data leaks, using the free Pwned Passwords service. Google's own Password Checkup is offered first, so you can skip typing anything.
2. **Email breach lookup:** links to Have I Been Pwned and explains how to read the result.
3. **Google account audit:** a six-step checklist (recent activity, signed-in devices, 2-step verification, recovery email and phone, connected apps, Gmail forwarding, filters and delegates).
4. **Summary and action plan:** a plain-language recap, a copyable summary, a print view that shows only the results, and a recovery checklist if anything looks wrong.

Also includes a **Helper mode** (for walking someone else through their own device) and an **Emergency steps** drawer for accounts that appear hacked right now.

## Don't type passwords into sites you don't trust

As a general rule, never type a password into a website you don't fully trust. Whoever runs a site can capture what you type, and scammers copy real-looking pages to steal passwords. For Google itself, only type your password on `accounts.google.com`.

## Why this site can be trusted (and how to check)

- **Official address:** `ashtechhub.github.io/Google-Account-Safety-Check`, hosted by GitHub Pages under the AshTechHub account.
- **No server of its own:** one static file, no login, no database, nothing stored.
- **Readable:** open `index.html` (or View source in your browser) and read exactly what it does.
- **Enforced by your browser:** a Content-Security-Policy in the page limits it to contacting one outside service, `api.pwnedpasswords.com`. Passwords are hashed in your browser and only the first 5 characters of the hash are sent (the k-anonymity method).
- **You can skip typing:** the page offers Google's Password Checkup first, and steps 2 to 4 never ask for a password.

A website can't prove its own honesty, so don't rely on this page alone: check the address bar, and prefer the no-typing option if in doubt.

## Privacy

- Nothing you type is stored.
- There is no tracking and no analytics.

## Run it yourself

Download `index.html` and open it in a modern browser. No install or build step is needed. The password check needs an internet connection and a secure context, so it works most reliably over HTTPS or a local static server (for example `python3 -m http.server`) rather than `file://`.

If you host your own copy, change `OFFICIAL_HOST` and `OFFICIAL_URL` near the top of the script, or visitors will see the "not the official address" warning. The MIT license lets you copy and modify this, as long as the copyright notice stays.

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
