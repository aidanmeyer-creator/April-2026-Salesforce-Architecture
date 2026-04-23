# CES · Salesforce Automation Asks

Static site documenting the Salesforce automations needed for Vi's Commercial Execution System. Each page is a flow-chart spec for one object, intended for review by Salesforce admins.

**Confidential and proprietary. Copyrights © by VI. All rights reserved.**

## Pages

- `index.html` — overview and legend
- `opportunity.html` — Opportunity lifecycle router, creation flows, calculation rules
- `opportunity-product.html` — Opp Product auto-clone, cascade, MRR snapshot, usage connector

## Local preview

Open `index.html` in a browser. No build step — Mermaid renders client-side from CDN.

## Deploy to GitHub Pages

1. Create a new repo on GitHub (private recommended — see note below).
2. From this folder:
   ```sh
   git remote add origin git@github.com:<org>/<repo>.git
   git branch -M main
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)`**.
4. Wait ~1 min; the URL appears at the top of the Pages settings page.

## Privacy note

The site footer is labeled **Confidential**. GitHub Pages on a **public** repo exposes the site to anyone with the URL. To keep it private, use:

- A **private repo on GitHub Pro/Team/Enterprise** (Pages respects repo privacy), or
- Host on Netlify / Cloudflare Pages with access control, or
- Embed in a Google Site locked to the Vi Workspace.

## Update workflow

Edit the HTML files directly. Each diagram is Mermaid source inside a `<pre class="mermaid">` block — no compile step needed. Commit and push; GitHub Pages rebuilds automatically.
