# PATHS2FRDM Website Starter

A responsive, static website built for PATHS2FRDM with no paid website-builder dependency. It includes an original torch mark, mobile navigation, mission, learning tracks, featured programs, and an actual downloadable free PDF guide.

## Folder contents

- `index.html` — the site's text and structure
- `styles.css` — colors, layout, animations, and mobile appearance
- `script.js` — the mobile navigation and footer year
- `assets/torch.svg` — original starter torch mark (replace with approved official logo if desired)
- `assets/favicon.svg` — browser-tab icon
- `assets/learn-and-earn-2030.webp` — provided event visual, optimized for the web
- `resources/PATHS2FRDM_Data_Broker_Privacy_Opt_Out_Guide.pdf` — your existing free PDF

## Preview in VS Code

1. Unzip the download.
2. Open the `PATHS2FRDM_Website_Starter` folder in VS Code: `File` → `Open Folder`.
3. Open `index.html` in a web browser. For auto-refresh during editing, use a local development server such as VS Code's Live Server extension, or run `python -m http.server 8000` in the folder and browse to `http://localhost:8000`.
4. Change the copy in `index.html`. Change colors near the top of `styles.css`.

## Publish on GitHub Pages

1. Create a **new public repository** in GitHub, e.g. `paths2frdm-website`. Do not upload private files, passwords, ID documents, or financial records.
2. Upload the **contents** of this folder to the repository root, not the outer folder. `index.html` must be at the root.
3. In the repository, open `Settings` → `Pages`. Under `Build and deployment`, choose `Deploy from a branch`; select `main` and `/ (root)`; save.
4. GitHub will show a public `https://USERNAME.github.io/paths2frdm-website/` address for initial testing.
5. Review each link and the mobile layout before pointing your GoDaddy domain.

## Connect your GoDaddy domain later

1. In the repository's `Settings` → `Pages` → `Custom domain`, enter your owned domain exactly (e.g. `www.yourdomain.com`) and save **before changing DNS**.
2. For a `www` subdomain, in GoDaddy's DNS settings, configure `CNAME` host `www` pointing to `YOUR-GITHUB-USERNAME.github.io` (replace with your exact GitHub username). Do **not** add `https://` to a DNS record.
3. For a root/apex domain, GitHub officially documents four `A` records with `@` pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, and `185.199.111.153`. Check GitHub's current documentation when you make the change.
4. Do not change existing MX or other email authentication records. Remove or resolve conflicting website DNS records carefully. If the domain already hosts another site, back up its configuration first.
5. Wait for GitHub's DNS verification and SSL certificate provisioning, then enable **Enforce HTTPS** in Pages settings when available.
6. Consider verifying domain ownership under your GitHub account's Pages settings to prevent takeover of unclaimed subdomains.

Official docs: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site

## Before a public launch

- Review all text, program dates, and access descriptions. The December 12, 2026 class is labeled reserved-access and the older Learn & Earn flyer is labeled a past event.
- Replace the original starter torch with your approved PATHS2FRDM artwork if desired.
- Add your official contact information, policies, and verified signup destinations after review. **No email collection, accounts, payments, login, or registration backend is implemented in this starter.** This is intentional: GitHub Pages only hosts static files and should not be used as a database for student, financial, or identity records.
- Secure payments, user accounts, VIP learning, and AI assistants require separate authenticated services and an appropriate backend, not just browser JavaScript.
- Never commit API keys, passwords, private estate records, or member spreadsheets to a public GitHub repository.

© PATHS2FRDM. Website starter prepared for preview and customization.
