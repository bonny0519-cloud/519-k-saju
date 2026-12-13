# 519 PICK — 2027 K-Saju free web app

Free 30-second saju / compatibility web app for **519 PICK** (2027, the Year of the Red Goat).
Single `index.html` — everything (CSS, JS, saju calculation) is inline and runs in the browser.

- Live (GitHub Pages): https://bonny0519-cloud.github.io/519-k-saju/
- Mirrors the Netlify deployment `519-k-saju.netlify.app`.

## Updating

1. Edit `index.html` (Korean/English copy lives in the `I18N` object near the bottom of the file).
2. Replace `og-red-goat.jpg` if the share card changes.
3. Commit and push to `main`.

```bash
git add -A && git commit -m "Update K-Saju" && git push
```

Notes
- No analytics, no accounts, no server: birthdays never leave the visitor's browser.
- Keep personal information out of this repository; brand names only.
