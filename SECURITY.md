# Security Policy

## Reporting a problem

- **Security issue** (for example, a way the page could leak input or bypass CSP): use GitHub's private reporting. Open this repository's **Security** tab and choose **Report a vulnerability**. Please do not post exploit details publicly first.
- **Impersonation, scam copy, or phishing mirror:** report it via GitHub's **Security** tab (or open an issue with the suspicious URL — never share passwords or codes).
- **Broken Google link or confusing wording:** open a normal issue.

## What this project promises

- It is a single static page (`index.html`) with no backend server, login, database, analytics, or cookies.
- A Content-Security-Policy (`<meta http-equiv="Content-Security-Policy">`) restricts scripts by **SHA-256 hash** (no `script-src 'unsafe-inline'`) and restricts network connections to `https://api.pwnedpasswords.com` only.
- Passwords are never required. If you choose the optional advanced breach check, the password is hashed locally with SHA-1 in your browser and only the first 5 hex characters are sent (k-anonymity, with `Add-Padding: true`). The password field is cleared after the check and when the page is hidden/closed.
- Your answers are stored only in `sessionStorage` for the current browser tab and are never transmitted anywhere. They are cleared by **Reset all answers** or when the tab closes.
- Share and Copy actions run only when you press them and share only the official URL (or the summary text you explicitly choose to copy).
- **Note on hosting headers:** Because GitHub Pages does not allow custom HTTP response headers (like `X-Frame-Options` or `frame-ancestors`), the page uses a JavaScript frame check to display a red warning if embedded in another website. For HTTP-level HSTS/framing headers, deploy behind a custom domain with a proxy such as Cloudflare.

## Maintainer checklist

1. Enable private reporting: repository **Settings -> Code security -> Private vulnerability reporting -> Enable**.
2. Keep `.gitattributes` enforcing `eol=lf` on `index.html` so the CSP SHA-256 script hash matches byte-for-byte when served by GitHub Pages.
3. Whenever you edit the inline `<script>` block in `index.html`, recompute its SHA-256 hash and update `script-src 'sha256-...'` in the CSP `<meta>` tag:
   ```bash
   python3 -c "import re,hashlib,base64;h=open('index.html',encoding='utf-8').read();js=re.search(r'<script>([\s\S]*?)</script>',h).group(1);print('sha256-'+base64.b64encode(hashlib.sha256(js.encode('utf-8')).digest()).decode())"
   ```
   Or with Node.js:
   ```bash
   node -e "const fs=require('fs'),c=require('crypto');const h=fs.readFileSync('index.html','utf8');const m=h.match(/<script>([\s\S]*?)<\/script>/);console.log('sha256-'+c.createHash('sha256').update(m[1],'utf8').digest('base64'));"
   ```
4. Whenever you re-verify Google's settings links, update `LINKS_REVIEWED` (`YYYY-MM`) near the top of the `<script>` block in `index.html`.
