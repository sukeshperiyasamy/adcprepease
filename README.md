# adcprepease

Temporary "under construction" page for **adcprepease.in**, hosted on GitHub Pages.

Plain static site: `index.html`, `style.css`, `favicon.svg`. No build step.

## GitHub Pages
1. Repo → **Settings → Pages** → Source: *Deploy from a branch* → `main` / `/ (root)`.
2. Custom domain: `adcprepease.in` (already set via the `CNAME` file).
3. After DNS is live, tick **Enforce HTTPS**.

## DNS (at your domain registrar)
| Type  | Host | Value                     |
|-------|------|---------------------------|
| A     | @    | 185.199.108.153           |
| A     | @    | 185.199.109.153           |
| A     | @    | 185.199.110.153           |
| A     | @    | 185.199.111.153           |
| CNAME | www  | sukeshperiyasamy.github.io |

Remove any other A/AAAA/CNAME records for `@` and `www` (e.g. registrar parking pages).
