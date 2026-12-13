# Table Selector Pro — Privacy Policy Website

A lightweight, responsive, single-page privacy policy website for Table Selector Pro by RishiVerse Labs.

## Files
- `index.html` — complete self-contained privacy policy page (HTML + CSS, no external dependencies).

## Deploy to GitHub Pages
1. Create a public GitHub repository, for example `table-selector-pro-privacy`.
2. Upload `index.html` to the repository root.
3. Open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site.
7. Open the published HTTPS URL and verify it loads.

## Deploy to Netlify
1. Sign in to Netlify.
2. Choose **Add new site → Deploy manually** (or drag-and-drop deployment).
3. Upload the extracted folder containing `index.html`.
4. Wait for deployment and open the generated HTTPS URL.
5. You may configure a custom domain later.

## Chrome Web Store
Paste the public HTTPS page URL into the **Privacy policy URL** field in the Chrome Web Store Developer Dashboard.

## Important publisher review before publishing
This policy is drafted from the documented Table Selector Pro project handoff. Before making it public, inspect the actual current source code and confirm that:
- no selected table content, settings, or Recent Copies history is sent to an external server;
- there are no analytics, tracking, advertising, telemetry, or remote logging integrations;
- the Recent Copies feature stores selected/copied content only locally;
- the listed permissions and context-menu behavior match the submitted Chrome build.

If implementation differs, revise the policy so it accurately describes the shipped build. Do not publish claims that have not been verified against the actual source code.
