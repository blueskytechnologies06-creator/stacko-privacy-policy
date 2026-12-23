# Stacko Privacy Policy & Landing Page (GitHub Pages)

Official Privacy Policy, Google Play Data Safety disclosure, and showcase site for **Stacko** (`com.stacko`) by **Blue Sky Technologies**.

## Contents
- `index.html` — Full landing + privacy policy page (matching the RaptorAI-PrivacyPolicy layout, themed in Stacko's dark navy `#151833` / yellow `#FFD166` / mint `#06D6A0` palette with Poppins font)
- `assets/images/` — Verified Android screenshots for the interactive gallery & lightbox
- `app-ads.txt` — Template ready for your real Google AdMob Publisher ID

## Before Publishing
1. Once you create your AdMob app, uncomment the line in `app-ads.txt` and replace `pub-XXXXXXXXXXXXXXXX` with your real AdMob Publisher ID.
2. Once Stacko is live on Google Play, replace the `.store-note` box in `index.html` with your live Google Play store button/link (`https://play.google.com/store/apps/details?id=com.stacko`).

## Publish to GitHub Pages
```bash
cd /Users/rajzadafiya/Projects/stacko-privacy-policy
git init
git add .
git commit -m "Add Stacko privacy policy site"
git branch -M main
git remote add origin https://github.com/blueskytechnologies06-creator/Stacko-PrivacyPolicy.git
git push -u origin main
```

Then in GitHub → **Settings → Pages**:
- **Source:** Deploy from a branch
- **Branch:** `main` / `/ (root)`
- **Live URL:** `https://blueskytechnologies06-creator.github.io/Stacko-PrivacyPolicy/`
