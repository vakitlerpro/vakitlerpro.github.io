# Vakitler Pro — Official Web & Legal Pages

Official landing page and legal documents (Privacy Policy, Terms of Service, Account & Data Deletion) for **Vakitler Pro** (`com.vakitlerpro`), developed by **Hastürk Software**.

## Files

- `index.html` — Official app overview (EN / TR)
- `privacy-policy/index.html` — Privacy Policy (EN / TR)
- `terms/index.html` — Terms of Service (EN / TR)
- `delete-account/index.html` — Account & Data Deletion instructions for Google Play (EN / TR)
- `styles.css` — Shared responsive stylesheet
- `app-ads.txt` — AdMob verification template (update with real publisher ID before production ads)

## Publish on GitHub Pages (`vakitlerpro`)

1. Create a public repository named `vakitlerpro.github.io` under the `vakitlerpro` GitHub account.
2. Push the contents of this folder to the `main` branch.
3. Open **Settings → Pages** and select **Deploy from a branch → `main` / `/ (root)`**.
4. Live URLs:
   - Landing: `https://vakitlerpro.github.io/`
   - Privacy Policy: `https://vakitlerpro.github.io/privacy-policy/`
   - Terms of Service: `https://vakitlerpro.github.io/terms/`
   - Delete Account: `https://vakitlerpro.github.io/delete-account/`
   - `app-ads.txt`: `https://vakitlerpro.github.io/app-ads.txt`

## Notes

- **Git history:** If you ever rewrite/reset git history and force-push, keep the branch name matching **Settings → Pages** (e.g. `main`). GitHub Pages redeploys automatically with the same URLs.
- **Switching to `vakitlerpro.com` later:** Add `vakitlerpro.com` under **Settings → Pages → Custom domain**, configure DNS records, and update the URL in Google Play Console and the app's `AboutScreen.kt`. All internal links in this site use relative paths, so nothing inside the HTML needs to be rewritten.
