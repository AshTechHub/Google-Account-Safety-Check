# Security

## Reporting a problem

- **Security issue** (for example, a way the page could leak input): use GitHub's private reporting. Open this repository's **Security** tab and choose **Report a vulnerability**. Please don't post details publicly first.
- **Broken Google link or confusing wording:** open a normal issue.

## What this project promises

- It is a single static page with no server, login or database.
- A Content-Security-Policy limits the page to contacting `api.pwnedpasswords.com`.
- Passwords are hashed in your browser, and only the first 5 characters of the hash are sent. The password itself is never sent or saved.
- Your answers are kept only in your browser's session storage for that tab and are never sent anywhere. They are cleared by **Reset all answers** or by closing the tab.
- The Share and Copy buttons only run when you press them; nothing leaves the device otherwise.
- There is no tracking, analytics or cookies.

## Maintainer note

To turn on private reporting: repository **Settings → Code security → Private vulnerability reporting → Enable**.

When you review Google's settings links, update `LINKS_REVIEWED` (format `YYYY-MM`) near the top of the script in `index.html` so the "Links checked:" date stays accurate.
