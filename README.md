# harren.com

Static website of Scaden GmbH, served by GitHub Pages from `main` (root) under the custom domain `harren.com` (file `CNAME`).

- Pages: `index.html`, `imprint.html`, `privacy.html`; assets in `assets/` (Bootstrap 4, jQuery 3.4.1, Barlow fonts, all self-hosted).
- No cookies, no analytics, no third-party embeds. If you add any, update `privacy.html` first.
- Deploy: push to `main`; GitHub Pages publishes within ~1 minute.
- DNS (United Domains): `harren.com` A → 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153; `www` CNAME → `harren-com.github.io`. MX/SPF/DKIM (Google Workspace) are unrelated and must stay.
- History: until 12/2026 hosted on Google Cloud (bucket `gs://harren.com` behind an HTTPS load balancer, project `harrencom-webseite`). Moved to cut costs, see harren-com/Anlageplanung#20. Backup of the old setup: `gs://harren-archiv-legacy-backup/harrencom-webseite/`.
