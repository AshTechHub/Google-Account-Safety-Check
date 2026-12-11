# Google Account Security Checkup

**Official website:** https://ashtechhub.github.io/Google-Account-Safety-Check/

A free, privacy-first, guided review that helps people inspect the security of their own Google Account. It is designed for non-technical users and works in modern mobile and desktop browsers.

> **Important:** This project is a guide, not an account scanner, monitoring service, or guarantee of safety. It does not connect to Google, inspect sign-in telemetry, or verify account settings. Only Google can show the account's actual security activity.

## What visitors can do

1. **Check password exposure (optional):** Uses the free Have I Been Pwned Pwned Passwords range API. The browser hashes the password locally with SHA-1, sends only the first five hash characters, requests response padding, and compares the returned suffixes locally. The password and complete hash are never sent by this site. As with any web request, the API provider can receive normal network metadata such as the visitor’s IP address.
2. **Check an email address:** Opens Have I Been Pwned so the visitor can search their own email address there. This project does not collect or submit email addresses.
3. **Review Google Account settings:** Links directly to Google's pages for recent security activity, signed-in devices, password/passkeys/2-Step Verification, recovery details, third-party connections, Gmail forwarding/filters/delegation, and app passwords.
4. **Understand the result:** Separates suspicious activity from security weaknesses, breach exposure, and checks that are incomplete or uncertain. It provides next steps and a copyable/printable report.
5. **Get urgent guidance:** Provides a focused recovery checklist for visitors who think their account has been compromised.

There is also a helper mode for people assisting someone else. The account owner should remain in control of their device and must never share passwords, verification codes, backup codes, or recovery links.

## Privacy and security design

- No backend, database, account sign-in, analytics, advertising, or tracking code.
- No Google OAuth or permission requests. The website never accesses a visitor's Google Account.
- Passwords are processed in browser memory only and cleared from the input after the check. They are not placed in local storage, cookies, URLs, or the report.
- The password lookup sends only a five-character SHA-1 prefix to the Pwned Passwords range API over HTTPS. The full hash comparison happens locally. `Add-Padding: true` is requested; padded entries with a count of zero are ignored.
- Email addresses are entered directly on Have I Been Pwned, not into this site.
- Answers and report content remain in the current page session. They are not saved for a later visit or transmitted to a server operated by this project.
- Dynamic text in the checklist and report is inserted with DOM text nodes rather than interpreting user input as HTML.
- External links that open new tabs use `rel="noopener noreferrer"`.

**Important password-check limitation:** SHA-1 is used because it is the format supported by the Pwned Passwords range endpoint. It is not being used to store passwords, authenticate users, or protect credentials. Do not enter a real password on a shared or untrusted device. Visitors can skip the check and use Google's Password Checkup instead.

## Architecture

This project intentionally uses a **static, client-side architecture**:

- `index.html` contains the page structure, responsive styles, and JavaScript.
- GitHub Pages serves the files over HTTPS.
- The only external data request initiated by the app is the optional Pwned Passwords range lookup.
- Google settings and recovery links are opened directly on Google's domains.
- Have I Been Pwned email lookup is performed directly on its website.

A backend would add operational cost and create a new place where sensitive information could be exposed, without giving this project permission to inspect a Google Account. Google OAuth is intentionally not used: a public checklist does not need account access.

## Run locally

Download `index.html` and open it in a modern browser. The password lookup requires HTTPS or localhost and an internet connection. The rest of the guide can be reviewed offline, although Google and Have I Been Pwned links require internet access.

For a local static server with Python:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Free hosting and costs

The project is designed to run on GitHub Pages and use free public resources. No paid hosting, API subscription, domain, analytics, or database is required. The Pwned Passwords range API is free and does not require an API key. Have I Been Pwned email search is opened in the visitor's browser; the project does not use its paid account-search API.

## Limitations

- A clean password or email breach lookup does not prove an account is safe.
- A password match or email breach indicates exposure, not necessarily Google Account compromise.
- Checklist answers are self-reported; this website cannot independently verify them.
- Google may change settings URLs or page layouts. If a link stops working, use Google's Security Checkup as the starting point.
- Some Gmail settings, especially forwarding, filters, and delegation, are easier to inspect on desktop.
- Work, school, family-managed, or otherwise managed accounts may have additional controls; contact the administrator when appropriate.
- The guide does not scan devices for malware, inspect Gmail messages, monitor accounts continuously, or send alerts.

## Maintenance checklist

Before publishing a change:

- Test the complete flow on a narrow mobile viewport and a desktop browser.
- Verify every Google and external service link.
- Confirm password inputs are cleared after success, failure, and reset.
- Confirm the report never contains passwords or email addresses.
- Test offline/API failure handling, keyboard navigation, screen-reader labels, reduced motion, and print/PDF output.
- Keep the privacy claims accurate whenever the code changes.

## Sources

- [Google: Secure a hacked or compromised Google Account](https://support.google.com/accounts/answer/6294825)
- [Google: Make your account more secure](https://support.google.com/accounts/answer/46526)
- [Google: Account recovery](https://support.google.com/accounts/answer/7682439)
- [Have I Been Pwned: Pwned Passwords API documentation](https://haveibeenpwned.com/API/v3#PwnedPasswords)

## Feedback

Report broken links, accessibility problems, or confusing instructions through [GitHub Issues](https://github.com/AshTechHub/Google-Account-Safety-Check/issues).

## Disclaimer

Independent project by **AshMade**. Not affiliated with Google or Have I Been Pwned. Their services and account settings are subject to their own terms and privacy policies.
