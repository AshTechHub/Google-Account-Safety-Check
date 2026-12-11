# Account Safety Check

**Official site:** https://ashtechhub.github.io/Google-Account-Safety-Check/

This is the only official address. Copies elsewhere are not made or checked by AshMade.

A free, simple guide to help you check whether your Google account may be compromised.

**Important:** this is a guide, not a detector. Only Google can see real login activity, so no outside tool can prove an account is safe.

## What it does

1. **Password check:** tells you if a password appears in known data leaks, using the free Pwned Passwords service.
2. **Email breach lookup:** links to Have I Been Pwned and explains how to read the result.
3. **Google account audit:** a six-step checklist (recent activity, signed-in devices, 2-step verification, recovery details, connected apps, Gmail forwarding and filters).
4. **Summary and action plan:** a plain-language recap, copyable/printable summary, and a recovery checklist if anything looks wrong.

Also includes a **Helper mode** (for walking someone else through their own device) and an **Emergency steps** drawer for accounts that appear hacked right now.

## Privacy

- Nothing you type is stored.
- Passwords are hashed in your browser. Only the first 5 characters of the hash are sent (the k-anonymity method).
- There is no server, no login, and no tracking. It is a single static file, `index.html`, so you can read exactly what it does.

## Run it yourself

Download `index.html` and open it in a modern browser. No install or build step is needed. The password check requires an internet connection, and clipboard copy/API features work most reliably over HTTPS or a local static server rather than `file://`.

## Limitations

- "No breaches found" does not mean your account is safe.
- Google may change its settings page links over time.
- It does not scan for viruses or read your Gmail.

## Feedback & issues

Spotted a broken Google link or confusing wording? Open an issue in this repository.

## Disclaimer

Independent project by **AshMade**. Not affiliated with Google or Have I Been Pwned.
