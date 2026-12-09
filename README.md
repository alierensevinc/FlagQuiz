# Flag Quiz — Website

Static landing page for the Flag Quiz iOS app (no build step). Served by GitHub Pages.

```
index.html                 Landing page (hero, features, screenshots, CTA)
privacy-policy.html        Privacy Policy (linked from the App Store listing)
terms-and-conditions.html  Terms & Conditions
app-ads.txt                AdMob seller verification — keep at the site root
site.webmanifest           Icons for "Add to Home Screen"
assets/
  css/site.css             Shared styles (light + dark mode)
  icons/                   favicon-16/32, apple-touch-icon (180), icon-192/512
  img/screen-*.jpg         App Store screenshots, resized to 600px wide
  flags/*.svg              Flags for the hero background (copied from the app)
  en/                      Original App Store screenshots
```

Local preview: `python3 -m http.server 8765` → http://localhost:8765

New screenshots: put them in `assets/en/`, then
`sips --resampleWidth 600 -s format jpeg -s formatOptions 80 <file> --out assets/img/screen-N.jpg`.
New icon: replace `assets/icon.png` (1024×1024) and regenerate `assets/icons/` with `sips -z <size> <size>`.
