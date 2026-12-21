# plurao.com Static Site

Zero-dependency static site for Plurao (`https://plurao.com`), including Google Play required legal pages:

- `/` — Studio homepage & Block Cove showcase
- `/privacy` — Privacy Policy (`https://plurao.com/privacy`)
- `/terms` — Terms of Service (`https://plurao.com/terms`)
- `/app-ads.txt` — Placeholder for future ad network verification

## Free Deployment Option 1: GitHub Pages ($0/month, No Server Needed)

`CNAME` (`plurao.com`) and `.nojekyll` are already included in `site/`.

1. Create a **public** GitHub repository (e.g. `plurao-site`) and push the contents of `site/` to its `main` branch.
2. Open the repo **Settings → Pages**:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` / `/ (root)` → Save
   - **Custom domain**: `plurao.com` (auto-detected from `CNAME`)
3. In your domain registrar's DNS panel for `plurao.com`, add GitHub Pages DNS records:
   - 4 `A` records for `@` (root domain):
     - `185.199.108.153`
     - `185.199.109.153`
     - `185.199.110.153`
     - `185.199.111.153`
   - Optional `CNAME` record for `www` → `<your-github-username>.github.io`
4. Wait ~2–5 minutes for DNS propagation, then check **Enforce HTTPS** in GitHub Pages settings (free automatic SSL certificate).
5. Verify in a browser:
   - `https://plurao.com/`
   - `https://plurao.com/privacy`
   - `https://plurao.com/terms`
   - `https://plurao.com/app-ads.txt`

## Free Deployment Option 2: Cloudflare Pages (~3 minutes)

1. Log in to [Cloudflare Dashboard](https://dash.cloudflare.com/) and add `plurao.com` (skip if you already bought it on Cloudflare Registrar).
2. Go to **Workers & Pages → Create → Pages → Direct Upload** (or connect your Git repo with root directory `site`).
3. Upload this `site/` folder and deploy.
4. Open the Pages project → **Custom domains → Set up a custom domain** → enter `plurao.com` (and optionally `www.plurao.com`).
5. Verify in a browser:
   - `https://plurao.com/`
   - `https://plurao.com/privacy`
   - `https://plurao.com/terms`

## Free `support@plurao.com` Email Forwarding

1. In Cloudflare Dashboard for `plurao.com`, open **Email → Email Routing → Enable**.
2. Add your personal destination email (e.g., Gmail) and verify it.
3. Create a custom address route: `support@plurao.com` → forward to your verified email.
