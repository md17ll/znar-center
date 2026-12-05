# Znar Center — multilingual profile
Static website: Arabic (RTL), Kurmanji and English. No build step, account or paid dependencies.

## Local preview
Run `python3 -m http.server 8000` inside this directory, then open http://localhost:8000.

## Cloudflare Pages
Upload this directory or connect the GitHub repository. Framework preset: None. Build command: leave empty. Output directory: `.` (repository root). Add the custom domain `znarcenter.online` through Pages. Follow the DNS instructions Cloudflare shows; do not delete other DNS records.

## Content review before publication
- Arabic/English and Kurmanji spelling of owner name; have a native speaker review Kurmanji.
- Confirm publicly displaying the owner name and business photos with the recipient. No personal portrait was supplied.
- Confirm the 2016 career-start date, Facebook follower number (shown in supplied screenshot), official Instagram link, and business address. The map link searches the name, not a verified pin.
- No fabricated reviews, working hours, or customer counts.
- Contact links use the supplied number +963982536155 and supplied Facebook URL.
- Images are optimized copies of the provided logo and storefront only. Account screenshots are not included.

## Structure
`ar/`, `ku/`, `en/` contain fully translated HTML pages. `assets/` contains shared CSS, JS and WebP images. `_headers`, `robots.txt` and `sitemap.xml` support deployment.